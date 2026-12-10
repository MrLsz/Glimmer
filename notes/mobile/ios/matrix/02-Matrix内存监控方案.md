# Matrix iOS 内存监控方案详解

> 腾讯微信开源的 APM 框架 Matrix，iOS 侧内存监控由 `WCMemoryStat` 插件承担，核心是用 libsystem 的 `malloc_logger` 钩子**全量拦截 malloc/free 事件**，把「每一个还活着的对象的分配地址、大小、类型、分配调用栈」实时记账到**内存映射文件**里；当 App 因内存暴涨被系统 Jetsam 杀掉（前台 OOM / FOOM），**下一次启动**再读回上一段生命的账本，还原出「到底是哪些类、哪几条分配栈吃掉了内存」。本文基于源码逐层拆解「如何零侵入拦截 → 如何无锁缓冲 → 如何不占堆内存地存下海量事件 → 如何把千万条事件归并成一张可读报告 → 如何判定 FOOM 并延迟上报」的完整链路，重点剖析 `malloc_logger` 回调、`allocation_event_db` 两级哈希、`stack_frames_db` 前缀共享去重、`NSObject alloc` 分类 hook、以及 `MatrixAppRebootAnalyzer` 排除法判 OOM 这几个最硬核的工程点。

## 目录

- [零、核心原理速览](#零核心原理速览)
- [一、定位与整体架构](#一定位与整体架构)
  - [1.1 它解决什么问题：FOOM 定位难](#11-它解决什么问题foom-定位难)
  - [1.2 与 Android 内存监控的路线差异](#12-与-android-内存监控的路线差异)
  - [1.3 源码结构](#13-源码结构)
  - [1.4 整体架构与五步链路](#14-整体架构与五步链路)
  - [1.5 触发方式总览：谁是主动、谁是被动](#15-触发方式总览谁是主动谁是被动)
- [二、前置概念](#二前置概念)
  - [2.1 malloc_logger：libsystem 预留的钩子](#21-malloc_loggerlibsystem-预留的钩子)
  - [2.2 malloc zone 与 inter_zone：监控自隔离](#22-malloc-zone-与-inter_zone监控自隔离)
  - [2.3 VM 分配 vs malloc 分配](#23-vm-分配-vs-malloc-分配)
  - [2.4 内存映射文件：数据不进堆](#24-内存映射文件数据不进堆)
- [三、核心机制：malloc_logger 拦截](#三核心机制malloc_logger-拦截)
  - [3.1 enable_memory_logging 装配](#31-enable_memory_logging-装配)
  - [3.2 __memory_event_callback 事件分类](#32-__memory_event_callback-事件分类)
  - [3.3 realloc 拆分与边界处理](#33-realloc-拆分与边界处理)
  - [3.4 三条过滤规则](#34-三条过滤规则)
- [四、事件缓冲：线程本地缓冲区 + 工作线程](#四事件缓冲线程本地缓冲区--工作线程)
  - [4.1 TLS 缓冲区：无锁的关键](#41-tls-缓冲区无锁的关键)
  - [4.2 compaction：alloc+free 配对消除](#42-compactionallocfree-配对消除)
  - [4.3 buffer 池与 buffer_list](#43-buffer-池与-buffer_list)
  - [4.4 工作线程消费循环](#44-工作线程消费循环)
  - [4.5 防死锁：ignore 线程](#45-防死锁ignore-线程)
- [五、数据存储：四大数据库](#五数据存储四大数据库)
  - [5.1 allocation_event_db：存活对象表（两级哈希）](#51-allocation_event_db存活对象表两级哈希)
  - [5.2 stack_frames_db：栈去重（父指针 + 前缀共享）](#52-stack_frames_db栈去重父指针--前缀共享)
  - [5.3 object_type_db：对象分类（sb_tree）](#53-object_type_db对象分类sb_tree)
  - [5.4 dyld_image_info_db：镜像信息（符号化基础）](#54-dyld_image_info_db镜像信息符号化基础)
- [六、对象分类：NSObject hook](#六对象分类nsobject-hook)
  - [6.1 交换 +[NSObject alloc]](#61-交换-nsobject-alloc)
  - [6.2 CF 私有 API（USE_PRIVATE_API）](#62-cf-私有-apiuse_private_api)
  - [6.3 EventType_Update 事件流](#63-eventtype_update-事件流)
- [七、栈获取：thread_stack_pcs 手工帧指针遍历](#七栈获取thread_stack_pcs-手工帧指针遍历)
  - [7.1 pthread_introspection：线程栈边界](#71-pthread_introspection线程栈边界)
  - [7.2 FP 遍历 + INSTACK/ISALIGNED + PAC 剥离](#72-fp-遍历--instackisaligned--pac-剥离)
  - [7.3 skip_max_stack_depth 过滤策略](#73-skip_max_stack_depth-过滤策略)
  - [7.4 THREAD_TERMINATE：线程栈的释放](#74-thread_terminate线程栈的释放)
- [八、报告生成：从海量事件到 JSON](#八报告生成从海量事件到-json)
  - [8.1 分类归并：object_type → category](#81-分类归并object_type--category)
  - [8.2 栈归并：stack_identifier → allocation_stack](#82-栈归并stack_identifier--allocation_stack)
  - [8.3 Responsible Caller 定位](#83-responsible-caller-定位)
  - [8.4 TOP N/M 裁剪与 JSON 输出](#84-top-nm-裁剪与-json-输出)
- [九、FOOM 检测与上报](#九foom-检测与上报)
  - [9.1 MatrixAppRebootAnalyzer：排除法判 OOM](#91-matrixapprebootanalyzer排除法判-oom)
  - [9.2 MemoryRecordInfo：一段生命的账本](#92-memoryrecordinfo一段生命的账本)
  - [9.3 延迟 2s 检查与上报](#93-延迟-2s-检查与上报)
  - [9.4 记录持久化与回收](#94-记录持久化与回收)
- [十、配置项与调优](#十配置项与调优)
- [十一、与 Android 内存监控对比](#十一与-android-内存监控对比)
- [十二、优缺点与易错点](#十二优缺点与易错点)
- [附：高频速记](#附高频速记)

---

## 零、核心原理速览

在进入源码前，先用一个类比把整套机制「一眼看懂」。Matrix iOS 内存监控做的事，本质是给 App 的每一次内存分配**装一个「全自动水表 + 账本」**：

1. **装水表（拦截）**：libsystem 里有一个全局函数指针 `malloc_logger`，它一旦非空，每次 `malloc/free/realloc/vm_allocate/vm_deallocate` 都会**同步回调**它。Matrix 把这个指针指向自己的回调 `__memory_event_callback`，于是 App 里每一笔内存的「进」和「出」都被拦了下来——**不用改业务一行代码**。
2. **记账（缓冲 + 入库）**：回调跑在每个调用 malloc 的线程上，为了不加锁，它先把事件写进**线程本地缓冲区**；后台一个专门的「记账线程」再把这些缓冲区的账目，落到四个**内存映射文件数据库**里。其中最核心的一张表 `allocation_event_db` 以「地址」为键，记录**当前还活着**的每个对象的 `地址 / 大小 / 类型 / 分配栈`——malloc 时写入、free 时删除，所以表里永远只有「还没释放」的对象。
3. **看账本（归因 + 上报）**：App 正常运行时不打扰你；只有当 App 因为内存太大被系统 **Jetsam 杀掉（前台 OOM）** 后，**下一次启动**时 Matrix 发现「上次是 OOM」，就打开上一段生命留下的账本，按「对象类型」分类、再按「分配栈」归并，取内存占用最大的 TOP 分类和 TOP 栈，生成一份 JSON 报告上报——于是你知道了「到底是哪个类、哪一行代码把内存吃爆了」。

![Matrix iOS 内存监控核心原理](images/matrix-ios-memory-overview.png)

一句话串起来：**`malloc_logger` 实时拦 → 线程本地缓冲无锁攒 → 记账线程落盘到内存映射文件 → OOM 后下次启动读账本 → 按类型×栈归并出 TOP 报告**。后面每一章都是在回答这条链路上的一个「具体怎么做」。

---

## 一、定位与整体架构

### 1.1 它解决什么问题：FOOM 定位难

> **宏观视角**：这一章回答「Matrix iOS 内存监控到底在解决什么问题、整体长什么样」。核心结论是——它监控的是**「内存用量的暴增与前台 OOM」**，而不是对象级「泄漏」，手段是「全量分配追踪 + 事后归因」。

在 iOS 上，「内存泄漏」远没有 Android 那么致命——ARC（自动引用计数）已经解决了绝大多数「对象忘了 release」的问题。真正让 iOS 开发者头疼的，是**另一种更难查的内存问题**：

| 问题 | 表现 | 传统手段为什么查不动 |
| --- | --- | --- |
| 前台 OOM（FOOM，Foreground Out-Of-Memory） | App 在前台突然被系统 Jetsam 杀掉，无崩溃日志 | 不是 crash，崩溃采集系统抓不到；用户侧只看到「闪退」 |
| 内存暴增（memory bloat） | 某次操作后内存从 200M 飙到 800M，OOM 风险剧增 | Instruments 需要现场复现、手动操作，线上无法覆盖 |
| 大对象/大缓存堆积 | 图片、数据缓存无上限增长 | 无法定位「是哪条分配路径在疯狂吃内存」 |

Matrix iOS 内存监控（`WCMemoryStat`）就是为这个问题设计的：**它在 App 存活期间全量记录「每一个还活着的对象是怎么分配出来的」，一旦发生 FOOM，下次启动时还原出「OOM 那一刻内存被谁占了」**。

> **监控边界澄清（重要）**：和 Android 的 `matrix-memory-canary` 一样，iOS 侧 **`WCMemoryStat` 并不检测「对象级泄漏」**——它不判断「哪个对象应该被释放却还活着」，它只回答「**当前还活着的对象里，哪些类型、哪些分配栈占的内存最多**」。这两个问题很容易混淆：
>
> - **泄漏** = 对象「不可达」却未被回收（iOS 上主要由 ARC 兜底，Matrix 不做运行时可达性分析）。
> - **内存占用** = 对象「可达」但总量太大（图片缓存、数据缓冲、无界数组……），这正是 FOOM 的直接原因，也是 `WCMemoryStat` 的目标。
>
> 换句话说，它监控的是「**内存花在哪**」，而不是「**谁该被回收却没被回收**」。

### 1.2 与 Android 内存监控的路线差异

Matrix 在 Android 和 iOS 上解决内存问题走了**两条完全不同的技术路线**，根源是两平台的机制差异：

| 维度 | Android（resource-canary + memory-canary） | iOS（WCMemoryStat） |
| --- | --- | --- |
| 核心问题 | ① Activity/对象泄漏 ② 内存用量超标 | 内存暴增 + 前台 OOM |
| 核心手段 | 弱引用监控 + Hprof dump + 引用链分析 | `malloc_logger` 全量分配追踪 |
| 触发时机 | Activity 销毁后定时扫描 | 每次 malloc/free 实时回调 |
| 产物 | Hprof（对象图快照）+ 泄漏引用链 | 存活对象账本 + 类型×栈归并报告 |
| 精度 | 精确到「GC Root → 泄漏对象」的最短强引用路径 | 精确到「类名 + 分配调用栈」 |
| 卡顿代价 | dump Hprof 会 suspend 运行时（fork 子进程缓解） | 回调是同步的、极轻量，几乎无感 |

> **一句话概括差异**：Android 是「**先判定泄漏、再 dump 现场找引用链**」（事后取证，但 dump 很重）；iOS 是「**实时记账、OOM 后读账本**」（边跑边记，轻量但需要落盘）。Android 靠 `fork` + Copy-on-Write 解决 dump 的卡顿，iOS 靠「内存映射文件 + 独立记账线程」解决记账的开销，两者都是「用工程手段把监控成本压到线上可用」。

### 1.3 源码结构

`WCMemoryStat` 由两大部分组成：

```
WCMemoryStat/
├── MemoryStatPlugin/          # OC 层：插件入口 + 记录管理
│   ├── WCMemoryStatPlugin.mm   # 插件入口：start/stop、FOOM 上报、内存 dump
│   ├── WCMemoryStatConfig.mm   # 配置：过滤策略、上报策略
│   └── Record/
│       ├── WCMemoryRecordManager.mm  # 记录管理：落盘/加载/回收
│       └── WCMemoryStatModel.mm      # MemoryRecordInfo：一段生命的账本
└── MemoryLogger/              # C/C++ 层：核心日志引擎
    ├── memory_logging.cpp      # 核心：malloc_logger 回调 + 工作线程
    ├── memory_report_generator.cpp  # 报告生成：归并 + JSON 序列化
    ├── logger_internal.cpp     # inter_malloc：绕过 logging 的内存分配
    ├── ObjectEvent/
    │   ├── memory_logging_event.h        # 事件结构
    │   ├── memory_logging_event_buffer.cpp  # 线程本地缓冲区
    │   ├── allocation_event_db.cpp       # 存活对象表（两级哈希）
    │   ├── nsobject_hook.mm              # NSObject alloc hook
    │   ├── object_event_handler.cpp      # 对象类型数据库
    │   └── pthread_introspection.cpp     # 线程栈边界 hook
    ├── StackFrames/
    │   ├── stack_frames_db.cpp           # 栈去重（父指针 + 前缀共享）
    │   └── dyld_image_info.cpp           # 镜像信息 + thread_stack_pcs
    ├── Tree/
    │   ├── sb_tree.h                     # 大小平衡树（SBT）
    │   └── buffer_source.h               # 内存映射文件抽象
    └── RapidJson/                        # 内置 JSON 库
```

分工清晰：**OC 层（MemoryStatPlugin）管「什么时候开始记、OOM 后怎么上报」，C/C++ 层（MemoryLogger）管「怎么拦、怎么存、怎么归并」**。

### 1.4 整体架构与五步链路

完整链路可概括为「五步」：

```
malloc/free 实时回调 → 线程本地缓冲区 → 记账线程落盘(四大数据库) → OOM 后读账本归并 → 生成 JSON 上报
```

从源码看，`__memory_event_callback`（拦截）、`memory_logging_event_buffer`（缓冲）、`__memory_event_writing_thread`（记账）、`allocation_event_db` / `stack_frames_db` / `object_type_db` / `dyld_image_info_db`（存储）、`generate_summary_report_i`（归并）、`WCMemoryStatPlugin` + `MatrixAppRebootAnalyzer`（FOOM 上报）各司其职，下面逐层拆解。

### 1.5 触发方式总览：谁是主动、谁是被动

读懂这套方案，关键是要搞清楚**每个机制是怎么被触发的**——是「事件回调」还是「定时轮询」还是「主动调用」。整张地图如下：

| 机制 | 触发方式 | 触发源 | 调用链（简化） |
| --- | --- | --- | --- |
| malloc/free 拦截（3.2） | **事件回调（被动）** | libsystem 每次分配/释放 | `malloc/free` → `__memory_event_callback` |
| 线程栈边界（7.1） | **事件回调（被动）** | pthread 创建/终止 | 线程 START/TERMINATE → `pthread_introspection` hook |
| 对象类型标注（6.1） | **事件回调（被动）** | 每次 `+[NSObject alloc]` | alloc → `event_logging_alloc` → `__memory_event_update_object` |
| 镜像加载监听（5.4） | **事件回调（被动）** | dyld 加载/卸载镜像 | `_dyld_register_func_for_add_image` → 记录镜像 |
| 记账线程消费（4.4） | **定时轮询（主动）** | 工作线程 `while` 循环 | `__memory_event_writing_thread` → pop 所有 buffer → 落库 |
| 报告生成（8.x） | **主动调用** | FOOM 后 / 业务手动 | `generate_summary_report` → 遍历账本归并 |
| FOOM 上报（9.3） | **主动调用（延迟）** | 启动后延迟 2s | `deplayTryReportOOMInfo` → 读上次账本 → `reportIssue` |

一句话总结：整套系统里**只有四类「被动」入口**——`malloc_logger`（拦分配）、`pthread_introspection`（拦线程）、`NSObject alloc`（拦对象类型）、`dyld`（拦镜像）；其余机制（记账、归并、上报）全部由**工作线程的定时轮询 + 启动后的主动调用**串联驱动。理解了这张表，后面每一章都是在回答「这一格具体怎么做的」。

---

## 二、前置概念

### 2.1 malloc_logger：libsystem 预留的钩子

`malloc_logger` 是 libsystem（`libsystem_malloc`）内部的一个**全局函数指针**，类型如下：

```c
typedef void(malloc_logger_t)(uint32_t type, uintptr_t arg1, uintptr_t arg2,
                              uintptr_t arg3, uintptr_t result, uint32_t num_hot_frames_to_skip);
extern malloc_logger_t *malloc_logger;
```

它的工作机制很朴素：**当 `malloc_logger` 非 NULL 时，每次内存操作完成前后，libsystem 都会同步调用它**，把本次操作的信息作为参数传进来。参数含义（与具体操作有关）：

| 操作 | `type`（type_flags） | `arg1`（zone） | `arg2` | `arg3` | `result` |
| --- | --- | --- | --- | --- | --- |
| malloc | `alloc` | zone 指针 | **size** | - | **返回的地址** |
| free | `dealloc` | zone 指针 | **被释放的地址** | size | - |
| realloc | `alloc\|dealloc` | zone 指针 | **旧地址** | **新 size** | **新地址** |
| vm_allocate/mmap | `vm_allocate` | - | **size** | - | **返回的地址** |
| vm_deallocate/munmap | `vm_deallocate` | - | **地址** | size | - |

关键点有三：

1. **同步、零侵入**：这是 libsystem 预留的官方机制（不是 method swizzle、不是 fishhook），Instruments 的 Leaks 工具其实也是靠它实现的。Matrix 只是「把这个指针指到自己函数」，不需要改业务代码，也不会影响其他 malloc 调用方。
2. **回调发生在「调用 malloc 的那个线程」上**：这一点直接决定了第四章的「线程本地缓冲」设计——既然回调天然分线程，那就没必要用全局锁。
3. **`num_hot_frames_to_skip`**：libsystem 会告诉你「前几帧是 malloc 内部的热帧」，采栈时直接跳过，省得每条栈都带上 `malloc` → `malloc_zone_malloc` 这一串无意义的前缀。

> **易错点**：`malloc_logger` 严格说是「公开导出但未文档化」的私有机制。它本身**不会**导致 App Store 审核被拒（Instruments 同源），但后文 6.2 的 `__CFObjectAllocSetLastAllocEventNameFunction` / `__syscall_logger` 是**真正的私有 API**，一旦开启就会被拒——所以 Matrix 默认用 `#ifdef USE_PRIVATE_API` 把它们关掉。

### 2.2 malloc zone 与 inter_zone：监控自隔离

`malloc zone` 是 macOS/iOS 内存分配器的分区概念：每个 zone 有自己独立的 `malloc/free/realloc` 实现，不同 zone 互不干扰。Matrix 用它解决一个「先有鸡还是先有蛋」的致命问题：

> **监控系统自己也要 malloc**——如果监控自己的内存分配也走 `malloc_logger`，就会陷入无限递归（记录日志 → malloc → 触发回调 → 又记录日志 → …），甚至死锁。

解法是**独立 zone**：

```objc
static malloc_zone_t *inter_zone = malloc_create_zone(1 << 20, 0);  // 1MB 的独立 zone

void *inter_malloc(size_t size) {
    if (is_thread_ignoring_logging()) {
        return inter_zone->malloc(inter_zone, size);   // 已在忽略态，直接用
    } else {
        set_curr_thread_ignore_logging(true);           // 置「忽略」标志
        void *newMem = inter_zone->malloc(inter_zone, size);  // 走独立 zone，不触发 logging
        set_curr_thread_ignore_logging(false);          // 恢复
        return newMem;
    }
}
```

这套 `inter_malloc / inter_calloc / inter_realloc / inter_free / inter_mmap / inter_munmap` 贯穿整个 MemoryLogger，**所有内部数据结构（缓冲区、哈希表、数据库上下文）都用它分配**。三层保险：

| 层 | 机制 | 作用 |
| --- | --- | --- |
| 独立 zone | `inter_zone` 与主 zone 分离 | 从源头避开主 zone 的 `malloc_logger` 回调 |
| 忽略标志 | `set_curr_thread_ignore_logging` | 即使误触发回调，回调里先查 `is_ignore` 直接 return |
| 线程 ID 白名单 | `log_internal_without_this_thread` | 记账线程的日志打印也跳过（防止打印再 malloc 再回调） |

> `inter_malloc_zone_statistics` 还能返回这个独立 zone 的 `size_in_use`，也就是「**监控系统自己占了多少内存**」，插件对外暴露 `pluginMemoryUsed` 接口，方便衡量监控自身的开销。

### 2.3 VM 分配 vs malloc 分配

`malloc_logger` 拦到的其实有**两大类**内存操作，Matrix 对它们的处理不同：

| 类型 | type_flags 标志 | 典型来源 | 归属 |
| --- | --- | --- | --- |
| malloc 分配 | `memory_logging_type_alloc` (2) | `malloc/calloc/realloc/new` | malloc zone 管理的堆 |
| VM 分配 | `memory_logging_type_vm_allocate` (16) | `vm_allocate/mmap` | 内核虚拟内存映射（大块、页对齐） |
| malloc 释放 | `memory_logging_type_dealloc` (4) | `free` | 同上 |
| VM 释放 | `memory_logging_type_vm_deallocate` (32) | `vm_deallocate/munmap` | 同上 |

区别对待的原因：**VM 分配通常是「大块、页对齐」的底层内存**（比如 `mmap` 读大文件、CoreGraphics 的像素缓冲、以及每个线程的栈），而 malloc 是「细粒度、任意大小」的堆分配。两者在 `type_flags` 里靠不同的 bit 区分，Matrix 在事件分类、数据库存储、报告命名时都会分别处理（详见 3.2 和 8.1）。

此外 `type_flags` 还带一个 `VM_FLAGS_ALIAS_MASK`（alias）字段，它给出 VM 区域的**语义标签**（如 `VM_MEMORY_MALLOC`、`VM_MEMORY_COREGRAPHICS`、`VM_MEMORY_IOKIT`），后文 8.1 的分类命名会用到。

### 2.4 内存映射文件：数据不进堆

这是整套方案「线上可用」的**最关键的存储决策**。思考一个问题：一个 App 可能有**几百万个存活对象**，每个对象的地址、大小、栈都要存下来——如果这些数据存在普通堆内存里，监控自己就会成为最大的内存消耗者，等于「为了查 OOM 先把自己撑 OOM」。

Matrix 的答案是：**把数据库直接建立在内存映射文件（mmap）上**。抽象成两个类：

| 类 | 底层 | 用途 |
| --- | --- | --- |
| `buffer_source_file` | `mmap` 一个文件 | sb_tree 的节点、splay_map 的节点都从这里分配 |
| `memory_pool_file` | `ftruncate` + `mmap` 按页追加 | allocation_event_db 的 key/value 页 |

```cpp
// buffer_source_file::realloc —— 文件增长就是 ftruncate + 重新 mmap
virtual void *realloc(size_t new_size) {
    new_size = round_page(new_size);          // 页对齐
    ftruncate(_fd, new_size);                 // ① 文件扩容
    void *new_mem = inter_mmap(NULL, new_size, PROT_READ | PROT_WRITE, MAP_SHARED, _fd, 0);  // ② 重新映射
    free();                                   // ③ 释放旧映射
    _buffer = new_mem;
    return _buffer;
}
```

好处：

1. **不占堆内存**：数据落在磁盘文件（由系统 page cache 缓存），不占用进程的 malloc 堆，避免「监控自我膨胀」。
2. **崩溃/被杀可恢复**：文件落盘了，所以 FOOM 被杀后，下一次启动还能打开这个文件读账本——这是整个 FOOM 归因方案成立的前提。
3. **`MAP_SHARED` + `msync`**：数据写进映射即写进文件，杀进程也不丢（至少能恢复大部分）。

代价是**速度**——mmap 文件比堆内存慢，所以 Matrix 又用「线程本地缓冲 + 后台记账线程」把高频的 malloc 回调与低频的落盘解耦（第四章），只在后台慢慢写。

---

## 三、核心机制：malloc_logger 拦截

### 3.1 enable_memory_logging 装配

> **宏观视角**：这一章是整套系统的「水表」——`__memory_event_callback` 是唯一拦在 malloc 路上的函数。整体策略是「**一个回调吃下所有分配/释放事件，就地分类、就地过滤、就地入缓冲**」。
> **触发方式**：事件回调（被动）——libsystem 每次 malloc/free 同步触发，回调跑在调用 malloc 的线程上。
> **本章结构**：3.1 装配 → 3.2 事件分类 → 3.3 realloc 边界 → 3.4 过滤规则。

`enable_memory_logging(root_dir, log_dir)` 是启动的总开关，`WCMemoryStatPlugin.start` 里调用。它的装配顺序值得逐行看，因为它决定了「监控能不能安全启动」：

```cpp
int enable_memory_logging(const char *root_dir, const char *log_dir) {
    if (logger_internal_init() == false) return MS_ERRC_WORKING_THREAD_CREATE_FAIL;  // ① 线程信息 TLS key
    if (is_analysis_tool_running()) return MS_ERRC_ANALYSIS_TOOL_RUNNING;             // ② 防冲突
    if (shared_memory_pool_file_init(root_dir) == false) return MS_ERRC_SF_TABLE_FILE_OPEN_FAIL;  // ③ 共享内存池

    s_allocation_event_writer = allocation_event_db_open_or_create(log_dir);   // ④ 存活对象表
    if (dump_call_stacks != 0) s_stack_frames_writer = stack_frames_db_open_or_create(log_dir);  // ⑤ 栈帧表
    s_dyld_image_info_writer = prepare_dyld_image_logger(log_dir);             // ⑥ 镜像表 + 注册 add/remove image 回调
    s_object_type_writer = prepare_object_event_logger(log_dir);              // ⑦ 类型表 + NSObject hook

    s_buffer_pool = memory_logging_event_buffer_pool_create();                 // ⑧ 缓冲区池
    s_buffer_list = memory_logging_event_buffer_list_create();
    pthread_key_create(&s_event_buffer_key, NULL);                             // ⑨ TLS key（每线程一个 buffer）
    __prepare_working_thread();                                                // ⑩ 启动记账线程

    malloc_logger = __memory_event_callback;   // ★ 最后一步：挂上钩子
    memory_logging_pthread_introspection_hook_install();  // ⑪ 线程生命周期 hook
    s_logging_is_enable = true;                 // ⑫ 打开总开关
    return MS_ERRC_SUCCESS;
}
```

几个关键设计：

| 步骤 | 设计意图 |
| --- | --- |
| ② `is_analysis_tool_running()` | 检查环境变量 `MallocStackLogging`/`MallocLogFile` 等，**若 Instruments 的 Leaks 已在用 malloc_logger，Matrix 主动退出**，避免两个工具抢同一个钩子 |
| ★ `malloc_logger = __memory_event_callback` 放最后 | 所有数据库、缓冲区、线程都就绪后，才把钩子挂上，中间任何一步失败都不会留下「半挂起的钩子」 |
| ⑫ `s_logging_is_enable` 总开关 | 回调第一行就查它，`disable_memory_logging` 只需把它置 false，就能瞬间「掐断」所有记账 |

> **易错点**：`enable_memory_logging` 必须在**主线程**调用——源码里 `if (pthread_main_np() == 0) abort();`。因为 `prepare_dyld_image_logger` 里的 `_dyld_register_func_for_add_image` 等 dyld 回调有线程要求。

### 3.2 __memory_event_callback 事件分类

`__memory_event_callback` 是核心回调，每次 malloc/free 都进这里。它的前半段是**事件分类 + 参数解析**。整段逻辑是一棵「决策树」——总开关 → 过滤 → realloc 拆分 → alloc/free 分流，先看流程图，再对照下面的代码：

![__memory_event_callback 事件分类决策流](images/matrix-ios-memory-eventflow.png)

```cpp
void __memory_event_callback(uint32_t type_flags, uintptr_t zone_ptr, uintptr_t arg2,
                             uintptr_t arg3, uintptr_t return_val, uint32_t num_hot_to_skip) {
    if (!s_logging_is_enable) return;               // 总开关

    // 跳过 malloc_zone 内部的 VM 分配事件（避免把 zone 自己记账进来）
    VM_GET_FLAGS_ALIAS(type_flags, alias);
    if (alias >= VM_MEMORY_MALLOC && alias <= VM_MEMORY_MALLOC_NANO) return;
    // 跳过 mmap 文件 / 共享内存
    if (type_flags & memory_logging_type_mapped_file_or_shared_mem) return;

    // 自己线程忽略（记账线程/归档线程），防死锁
    thread_info_for_logging_t thread_info;
    thread_info.value = current_thread_info_for_logging();
    if (thread_info.detail.is_ignore) return;

    uintptr_t size = 0, ptr_arg = 0;
    bool is_alloc = false;

    if ((type_flags & memory_logging_type_alloc) && (type_flags & memory_logging_type_dealloc)) {
        // realloc：特殊处理（见 3.3）
    }
    if ((type_flags & memory_logging_type_dealloc) || (type_flags & memory_logging_type_vm_deallocate)) {
        size = arg3; ptr_arg = arg2;
        if (ptr_arg == 0) return;                    // free(nil) 忽略
    }
    if ((type_flags & memory_logging_type_alloc) || (type_flags & memory_logging_type_vm_allocate)) {
        if (return_val == 0 || return_val == (uintptr_t)MAP_FAILED) return;  // 分配失败忽略
        size = arg2; is_alloc = true;
    }

    thread_id t_id = thread_info.detail.t_id;
    memory_logging_event_buffer *event_buffer = __curr_event_buffer_and_lock(t_id);  // 取线程本地 buffer

    if (is_alloc) {
        // …… 记录 alloc 事件（含采栈）……
    } else {
        // …… 记录 free 事件（含 compaction）……
    }
    memory_logging_event_buffer_unlock(event_buffer);
}
```

事件分三类写进缓冲区（`memory_logging_event`，见 4.x）：

| 事件 | `event_type` | 关键字段 | 大小 |
| --- | --- | --- | --- |
| 分配 | `EventType_Alloc` | address、size、stack[]、stack_hash、object_type | 变长（含栈） |
| 释放 | `EventType_Free` | address | 定长（simple） |
| 类型更新 | `EventType_Update` | address、object_type | 定长（simple） |

`alloc` 事件是**大头**（要带完整调用栈），`free`/`update` 是**小头**（只有地址/类型），这个「变长 + 定长」的区分直接决定了后面缓冲区和压缩策略的设计。

### 3.3 realloc 拆分与边界处理

`realloc` 是一个「alloc + dealloc」的复合操作（`type_flags` 同时带 alloc 和 dealloc 两个 bit），Matrix 做了精细的拆分：

```cpp
if ((type_flags & memory_logging_type_alloc) && (type_flags & memory_logging_type_dealloc)) {
    size = arg3; ptr_arg = arg2;              // arg2 = 旧地址, arg3 = 新 size
    if (ptr_arg == return_val) return;         // ① realloc 原地扩容，地址没变 → 不产生新事件
    if (ptr_arg == 0) {                        // ② realloc(NULL, size) 等价 malloc(size)
        type_flags ^= memory_logging_type_dealloc;   // 抹掉 dealloc bit，当纯 alloc 处理
    } else {
        // ③ 真 realloc：拆成 free(旧) + malloc(新) 两个事件，递归调用自己
        __memory_event_callback(memory_logging_type_dealloc, zone_ptr, ptr_arg, 0, 0, num_hot_to_skip + 1);
        __memory_event_callback(memory_logging_type_alloc, zone_ptr, size, 0, return_val, num_hot_to_skip + 1);
        return;
    }
}
```

三种情况对账本的正确性至关重要：如果 realloc 原地扩容（①）也记一笔「释放 + 分配」，账本里这个对象就会短暂消失又出现，栈信息也可能被清掉；拆成 free + malloc（③）则让账本经历「删旧地址 → 加新地址」，等价于「对象搬家」。

### 3.4 三条过滤规则

回调里在「入缓冲」之前做了三层过滤，把「不值得记的事件」挡在外面，从源头压低开销：

| 过滤 | 条件 | 目的 |
| --- | --- | --- |
| 跳过 malloc zone 内部 VM | `alias ∈ [VM_MEMORY_MALLOC, VM_MEMORY_MALLOC_NANO]` | 这些是 zone 自己为「小对象」批量向内核申请的底料，不是业务对象 |
| 跳过映射文件/共享内存 | `type_flags & memory_logging_type_mapped_file_or_shared_mem` | mmap 的只读文件、共享内存不是「可归因的堆内存」 |
| 跳过 ignore 线程 | `thread_info.detail.is_ignore` | 记账线程/归档线程自己，防死锁（见 4.5） |

> 注意：这三条是**回调内的第一层过滤**，针对的是「事件该不该进缓冲」。第二层过滤在采栈环节（7.3 的 `skip_min_malloc_size` / `skip_max_stack_depth`），针对的是「这个事件的栈值不值得存」，两层是不同维度的。

---

## 四、事件缓冲：线程本地缓冲区 + 工作线程

### 4.1 TLS 缓冲区：无锁的关键

> **宏观视角**：这一章解决「回调这么高频，怎么不卡」。整体策略是「**回调只写线程本地缓冲，绝不落盘；落盘交给唯一的后台线程慢慢做**」——用 TLS 消除锁竞争，用异步解耦高频回调与低频 IO。
> **触发方式**：回调写缓冲 = 事件回调（被动）；记账线程落盘 = 定时轮询（主动，`while` 循环 pop 缓冲）。
> **本章结构**：4.1 无锁缓冲 → 4.2 配对消除 → 4.3 池化 → 4.4 消费循环 → 4.5 防死锁。

`__memory_event_callback` 跑在「调用 malloc 的线程」上，这个线程可能是主线程、可能是任何业务线程。如果每次 malloc 都加一把全局锁，多线程高并发分配时会严重竞争。Matrix 的解法是**每个线程一个缓冲区**（Thread-Local Storage）：

```cpp
// 取当前线程的 buffer，没有就新建并挂到 TLS
memory_logging_event_buffer *__curr_event_buffer_and_lock(thread_id t_id) {
    memory_logging_event_buffer *event_buffer = (memory_logging_event_buffer *)pthread_getspecific(s_event_buffer_key);
    if (event_buffer == NULL || event_buffer->t_id != t_id) {
        event_buffer = __new_event_buffer_and_lock(t_id);   // 新建 + 挂 TLS + 入全局 list
    } else {
        memory_logging_event_buffer_lock(event_buffer);
    }
    return event_buffer;
}
```

缓冲区结构（`memory_logging_event_buffer`）：

```c
struct memory_logging_event_buffer {
    int16_t write_index;       // 当前写到哪里
    int16_t last_write_index;  // 上一个事件起点（compaction 回退用）
    int16_t buffer_size;       // 缓冲区容量
    malloc_lock_s lock;        // 本缓冲区的锁（粒度极小）
    volatile thread_id t_id;   // 归属线程
    uint8_t *buffer;           // 事件字节流
    memory_logging_event_buffer *next_event_buffer;  // 链到全局 list
};
```

> **「无锁」的真相**：严格说不是完全无锁——每个 buffer 有自己的 `lock`，但这是**线程私有缓冲**，正常情况只有「本线程写」和「记账线程消费」两方竞争，冲突概率极低；相比「全局一把锁」是天壤之别。`t_id` 用 `volatile`，写入方和消费方通过它判断归属。

### 4.2 compaction：alloc+free 配对消除

缓冲区的第一个优化叫 **compaction（压缩）**，在 `__memory_event_callback` 的 free 分支**就地**做：

```cpp
} else {  // free 分支
    memory_logging_event *last_event = memory_logging_event_buffer_last_event(event_buffer);
    if (last_event != NULL && last_event->address == ptr_arg) {
        if ((last_event->type_flags & memory_logging_type_alloc) && (type_flags & memory_logging_type_dealloc)) {
            // 上一个事件是对同一个地址的 alloc → 这一对「生下来就死」，直接双双抹掉
            memory_logging_event_buffer_update_to_last_write_index(event_buffer);  // 写指针回退
            memory_logging_event_buffer_unlock(event_buffer);
            return;
        }
    }
    // 否则正常记录 free 事件
}
```

逻辑是：**如果同一个地址在「同一个缓冲区」里刚 alloc 紧接着 free（短暂对象），这两个事件互相抵消，谁都不用记**——因为账本里「加了又删」等于没加。这是极高频场景（临时对象、`@autoreleasepool` 里的短命对象），能砍掉大量事件。

> **注意两个「配套」**：① 回退写指针时，如果那个 alloc 事件带栈，还要调 `memory_logging_pthread_stack_remove` 把栈哈希从缓存里清掉（见 7.x），保持一致性；② 这只能消除「同 buffer 内」的配对，跨 buffer 的短暂对象要等 `memory_logging_event_buffer_compress` 在消费阶段二次消除（见 4.4）。

### 4.3 buffer 池与 buffer_list

线程缓冲区的生命周期由**池 + 链表**管理：

- **`memory_logging_event_buffer_pool`**：缓冲区对象池。线程的 buffer 写满后，从池里拿新的；消费完的空 buffer 归还池复用，避免反复 malloc。
- **`memory_logging_event_buffer_list`**：全局链表，把所有「有数据待消费」的 buffer 串起来。线程写满一个 buffer，就 `push_back` 到链表，等记账线程来取。

```cpp
memory_logging_event_buffer *__new_event_buffer_and_lock(thread_id t_id) {
    memory_logging_event_buffer *event_buffer = memory_logging_event_buffer_pool_new_buffer(s_buffer_pool, t_id);  // 池里取
    memory_logging_event_buffer_lock(event_buffer);
    memory_logging_event_buffer_list_push_back(s_buffer_list, event_buffer);   // 入链表
    pthread_setspecific(s_event_buffer_key, event_buffer);                     // 挂 TLS
    return event_buffer;
}
```

判满的阈值还区分了「带栈 / 不带栈」：`is_full_for_alloc(event_buffer, dump_call_stacks == 1)`——带栈时一个 alloc 事件要装 48 个地址（最大 384 字节），留给它的余量更大，避免「栈写到一半发现满了」。

### 4.4 工作线程消费循环

`__memory_event_writing_thread` 是唯一的记账线程（线程名 "Memory Logging"），优先级被拉到最高（`SCHED_RR` + `sched_get_priority_max`）。它的主循环是一台「永不停歇的分拣机」——取缓冲 → 压缩 → 逐事件落库 → 归还 → 自适应睡眠，先看图再读代码：

![记账线程消费循环](images/matrix-ios-memory-consumer.png)

```cpp
void *__memory_event_writing_thread(void *param) {
    pthread_setname_np("Memory Logging");
    set_curr_thread_ignore_logging(true);       // ① 自己 malloc 不记账
    s_working_thread_id = current_thread_id();
    log_internal_without_this_thread(s_working_thread_id);

    while (s_logging_is_enable) {
        bool thread_is_woken = false;
        memory_logging_event_buffer *event_buffer = memory_logging_event_buffer_list_pop_all(s_buffer_list);  // ② 取走全部 buffer
        while (event_buffer != NULL) {
            memory_logging_event_buffer_compress(event_buffer);   // ③ 二次 compaction
            // ④ 逐个事件落库：Alloc→add / Free→del / Update→改类型 / Stack→check
            memory_logging_event *curr_event = ...;
            while (curr_event < event_buffer_end) {
                if (curr_event->event_type == EventType_Alloc) {
                    uint32_t stack_identifier = stack_frames_db_add_stack(...);   // 栈去重得 id
                    allocation_event_db_add(..., curr_event->address, ..., stack_identifier);  // 地址→事件
                } else if (curr_event->event_type == EventType_Free) {
                    allocation_event_db_del(..., curr_event->address, ...);
                } else if (curr_event->event_type == EventType_Update) {
                    allocation_event_db_update_object_type(..., curr_event->address, curr_event->object_type);
                }
                curr_event = next(curr_event);
            }
            // ⑤ buffer 归还池
            if (memory_logging_event_buffer_pool_free_buffer(s_buffer_pool, event_buffer)) thread_is_woken = true;
            event_buffer = event_buffer->next_event_buffer;
        }

        // ⑥ 若有人请求 dump 报告，在这里异步生成
        if (s_memory_dump_callback && s_memory_dump_data == NULL) {
            s_memory_dump_data = generate_summary_report_i(...);   // 归并（见第八章）
            __prepare_dumping_thread();                            // 起一个归档线程回调出去
        }

        // ⑦ 自适应睡眠：有活就快，没活就慢
        if (thread_is_woken == false) {
            if (usleep_time < 10000) usleep_time += 5000;   // 上限 10ms
            usleep(usleep_time);
        } else {
            usleep_time = 0;
        }
    }
    // …… 退出时关闭四个数据库、释放池与链表 ……
}
```

三个设计亮点：

| 设计 | 说明 |
| --- | --- |
| `pop_all` 一次取走全部 | 批量消费，减少锁的拿放次数 |
| 自适应 `usleep` | 没活干时睡眠时间从 0 逐步涨到 10ms，有活立即归零，兼顾响应与省电 |
| ③ `compress` 二次消除 | 线程缓冲区里的 compaction（4.2）只能消除「同 buffer」的 alloc+free 配对，这里对**整个 buffer**再做一遍，消除「同 buffer 但不相邻」的配对 |

### 4.5 防死锁：ignore 线程

这是最容易踩的坑，Matrix 用了多层防御（在 2.2 已有铺垫）：

```cpp
uint64_t current_thread_info_for_logging() {
    // 每个线程的 thread_info 存 TLS：{ t_id, is_ignore }
    // is_ignore = true 的线程，__memory_event_callback 第一关就 return
}
```

记账线程（Memory Logging）、归档线程（Memory Dumping）在启动时都会 `set_curr_thread_ignore_logging(true)`，于是：

> **它们自己 malloc → 触发回调 → 回调发现 `is_ignore=true` → 直接 return**，不会「记账时又记账」导致死锁或递归。

配套的还有 `log_internal_without_this_thread`：连日志打印这条链路也跳过当前记账线程，因为打印日志本身也会 malloc。这一整套「ignore 标志 + 独立 zone + 线程白名单」构成了内存监控的**自我免疫系统**。

---

## 五、数据存储：四大数据库

### 5.1 allocation_event_db：存活对象表（两级哈希）

> **宏观视角**：这一章是整套系统的「账本核心」。四个数据库分工明确——`allocation_event_db` 存「谁活着」、`stack_frames_db` 存「怎么分配」、`object_type_db` 存「是什么类型」、`dyld_image_info_db` 存「地址属于哪个镜像」。本章重点剖析 `allocation_event_db` 和 `stack_frames_db` 两个最难的数据结构。
> **触发方式**：都是被**记账线程**在消费事件时**主动读写**（无独立定时器）。

`allocation_event_db` 回答一个最核心的问题：**「地址 X 的对象现在是什么状态？」** 它是 alloc 时插入、free 时删除的「存活对象表」。

它的 key 是对象地址（64 位），value 是 `allocation_event`（16 字节：type_flags + object_type + stack_identifier + size）。**难点在于：地址空间是 64 位稀疏的，不能直接当数组下标**。Matrix 用**两级哈希**折中：

```cpp
// 地址拆成两段：lv0（20 bit）+ lv1（12 bit）
struct address_hash {
    union {
        uint64_t address;
        struct {
            uint64_t reserve : 4;
            uint64_t lv1 : 12;   // 一级桶内偏移
            uint64_t lv0 : 20;   // 一级桶编号
            uint64_t space : 28;
        } detail;
    };
};
#define ADDRESS_HASH_LV0_SIZE (1 << 20)   // 一级桶数量：1M 个

// 查一个地址：
uint32_t lv0 = ai.detail.lv0;
uint32_t lv1 = ai.detail.lv1;
uint32_t lv0_index = db_context->key_hash[lv0];   // 一级桶指针（存在内存映射文件里）
if (lv0_index == 0) { /* 这个桶还没建，说明对象不存在 */ }
uint32_t *lv0_ptr = EXPAND_KEY_POINTER(lv0_index);  // 解引用二级表
uint32_t val_index = lv0_ptr[lv1];                 // 二级表里的 value 索引
allocation_event *val = EXPAND_VAL_POINTER(val_index);  // 解引用 value
```

这个结构的精妙在于**按需分配 + 分级存储**：

![allocation_event_db 两级哈希结构](images/matrix-ios-memory-allocationdb.png)

| 设计点 | 说明 |
| --- | --- |
| 一级 `key_hash[1M]` 常驻 | 1M 个 uint32（4MB）常驻内存，直接当「桶指针数组」 |
| 二级桶按需建 | 某个 lv0 桶第一次被访问时才 `malloc` 一个 4096 项的二级表（`ADDRESS_HASH_LV1_SIZE * sizeof(uint32_t)`），稀疏地址空间不浪费 |
| value 池化 | value（`allocation_event`）从 `val_buffer_source0`（内存池文件）批量分配，删除时挂到 free 链表复用 |

**关键分流：小对象 vs 大对象**：

```cpp
void allocation_event_db_add(db_context, address, type_flags, object_type, size, stack_identifier) {
    if ((type_flags & memory_logging_type_alloc) && size <= 128) {
        __allocation_event_db_add(...);   // 小对象（≤128B）走两级哈希
    } else {
        db_context->allocation_event_list->insert(address, ...);  // 大对象走 splay_map
    }
}
```

> **为什么 128 字节是分界**：**绝大多数对象是小对象**（字符串、小数组、普通 objc 对象），用两级哈希 `O(1)` 定位最快；大对象（图片缓冲、大数组）数量少但单个大，用 `splay_map`（伸展树，节点存内存映射文件）来省哈希表的空间。`splay_map` 的「伸展」特性还能把刚访问过的热点节点转到树根，契合「刚 alloc 的对象很快会被 update/free 访问」的局部性。

### 5.2 stack_frames_db：栈去重（父指针 + 前缀共享）

> 如果 `allocation_event_db` 是「账本」，那 `stack_frames_db` 就是「账本里的『经手人签名册』」。它要解决一个更头疼的问题：**几百万个对象，每个都带一条 48 帧的调用栈，直接存会爆炸**。

`stack_frames_db` 的核心是 **backtrace_uniquing_table（回溯去重表）**，它把「栈」组织成一种**前缀共享的树形结构**：

```cpp
struct table_slot_t {
    union {
        uint64_t value;
        struct {
            slot_address address : 36;   // 本帧的地址（36 bit，iOS 地址空间上限 2^36）
            slot_parent uParent : 28;    // 父帧（更靠调用者）在表里的位置
        } detail;
    };
};
```

关键洞察：**不同的栈会共享相同的前缀**。比如 `foo()` 里分配了 100 个对象，那么这 100 条栈都包含 `malloc → operator new → foo` 这一段前缀——如果每条栈都完整存一遍，`malloc` 这一帧就重复了 100 次。用「父指针」组织后：

```
栈 A：malloc → operator new → foo → bar
栈 B：malloc → operator new → foo → baz
栈 C：malloc → operator new → qux

    在表里只需存：malloc(1次) → operator new(1次) → foo(1次) → bar(1次) → baz(1次) → qux(1次)
    共 6 个节点，而不是 4+4+3 = 11 个地址
```

插入逻辑 `__enter_frames_in_table`：

```cpp
uint32_t __enter_frames_in_table(uniquing_table, frames, count) {
    hash_index_t uParent = 0;
    while (--lcopy >= 0) {                       // 从栈底（最外层）往栈顶（最内层）逐帧插入
        uint64_t thisPC = frames[lcopy];
        hash_index_t bandIndex = __enter_address_in_band(uniquing_table, thisPC, uParent);  // 哈希定位
        uParent = bandIndex + baseIndex;         // 本帧的父指针 = 上一帧的位置
    }
    return uParent;   // 返回栈顶帧的位置 = 这条栈的 stack_identifier
}
```

而 `stack_frames_db_add_stack` 里，**先查 stack_hash 是否已存在，存在就直接复用 stack_identifier**：

```cpp
uint32_t stack_frames_db_add_stack(db_context, frames, frames_count, stack_hash) {
    if (db_context->table_index->exist(stack_hash)) {
        stack_identifier = db_context->table_index->find();   // ① hash 命中 → 复用，零成本
    } else {
        stack_identifier = __enter_frames_in_table(...);       // ② 真插入，父指针共享前缀
        db_context->table_index->insert(stack_hash, stack_identifier);  // hash → id 索引
    }
    return stack_identifier;
}
```

于是 `allocation_event_db` 里每个对象只存一个 `stack_identifier`（uint32），真正要还原栈时用 `stack_frames_db_unwind_stack` 沿 `uParent` 回溯即可。**两层去重**：

![stack_frames_db 前缀共享去重](images/matrix-ios-memory-stackframes.png)

| 层 | 机制 | 作用 |
| --- | --- | --- |
| 线程本地 | `stack_cache[hash % SIZE]`（7.x） | 同一线程连续分配合并重复栈，连回调都不往下走 |
| 全局 | `table_index`（stack_hash → id） | 跨线程、跨时间的相同栈只存一份 |

> **数据规模对比**：假设 100 万个存活对象、平均栈深 20 帧。朴素存储要 2000 万个地址（每个 8 字节 ≈ 160MB）；前缀共享后，实际唯一帧节点可能只有几十万个，叠加 hash 去重，存储量下降 1~2 个数量级。这是这套方案能「全量追踪」的内存基础。

### 5.3 object_type_db：对象分类（sb_tree）

`object_type_db` 回答「**对象是什么类型**」，用 `sb_tree`（size-balanced tree，陈启峰的 SBT 平衡二叉搜索树）存储「类名 → 类型 id」的映射：

```cpp
struct object_type_db {
    sb_tree<uintptr_t> *object_type_exists;   // 类名 hash → 是否已登记（内存 sb_tree）
    sb_tree<object_type> *object_type_list;   // 类型 id → {type, name, is_nsobject}（文件 sb_tree）
};

struct object_type { uint32_t type; char name[59]; bool is_nsobject; };
```

- 类型 id 是**递增分配**的（`size() + 1`），第一个登记的类是 id=1，以此类推。
- `object_type_list` 的节点存在**内存映射文件**里（`buffer_source_file`），所以类名不会吃掉堆内存。
- `is_nsobject` 标记这个类型是不是 objc 对象（决定了报告里要不要跳过 hook 帧，见 8.3）。

> `sb_tree` 相比红黑树/AVL 的优势：**实现简单、常数小**，且它天然支持「节点存在任意 `buffer_source`（内存或文件）上」——这正是 Matrix 需要的，因为节点要落在文件里。SBT 用「子树大小」维护平衡（`maintain` 函数），插入/删除均摊 O(log n)。

### 5.4 dyld_image_info_db：镜像信息（符号化基础）

`dyld_image_info_db` 记录「**每个镜像（dylib/可执行文件）的地址范围和 UUID**」，它是把「裸地址」变成「uuid@offset」的符号化基础：

```cpp
struct dyld_image_info_mem {
    uint64_t vm_str, vm_end;   // 镜像 __TEXT 段的起止地址
    char uuid[33];             // 镜像 UUID
    char image_name[30];       // 镜像文件名
    bool is_app_image;         // 是不是 App 自己的镜像（含内嵌 framework）
    const struct mach_header *header;
};
```

它通过 dyld 的注册回调**被动**维护：

```cpp
_dyld_register_func_for_add_image(__dyld_image_add_callback);     // 镜像加载 → 记录
_dyld_register_func_for_remove_image(__dyld_image_remove_callback); // 镜像卸载 → 移除
```

`__add_info_for_image` 解析 Mach-O 头（`LC_SEGMENT_64` 拿 `__TEXT` 段地址、`LC_UUID` 拿 UUID、`dladdr` 拿文件名），并按 `vm_str` 排序。查询时用**二分查找**（`__binary_search`）把地址定位到镜像，算出 offset：

```cpp
void dyld_image_info_db_transform_frames(db, src_frames, out_offsets, out_uuids, out_image_names, out_is_app_images, count) {
    // 对每个地址：二分查找所属镜像 → 算出 offset + uuid + image_name + 是否 App 镜像
}
```

报告里的 `caller` 就是 `uuid@offset` 格式（8.3），服务端拿到 UUID 和 offset 就能符号化成函数名。

---

## 六、对象分类：NSObject hook

### 6.1 交换 +[NSObject alloc]

> **宏观视角**：`malloc_logger` 只能告诉你「分配了一块多大内存、在哪分配的」，却**不知道这块内存是 `UIView` 还是 `NSData`**——因为 malloc 层根本不懂 objc 对象。这一章解决「给裸地址打上类名标签」。
> **触发方式**：事件回调（被动）——每次 `+[NSObject alloc]` 触发，alloc 后顺手标注类型。
> **本章结构**：6.1 alloc hook → 6.2 CF 私有 API → 6.3 Update 事件流。

Matrix 用 method swizzle 交换 `+[NSObject alloc]`（标准的三段式 swizzle：`class_addMethod` + `class_replaceMethod`/`method_exchangeImplementations`，此处略去），核心是替换后的实现：

```objc
@implementation NSObject (ObjectEventLogging)
+ (id)event_logging_alloc {
    id object = [self event_logging_alloc];      // 调原 alloc（实现已交换）
    if (is_thread_ignoring_logging()) return object;   // 记账线程自己的 alloc 不标注
    nsobject_set_last_allocation_event_name(object, class_getName(self.class));  // ★ 标注真实子类名
    return object;
}
@end
```

注意它 hook 的是 **`+[NSObject alloc]`（类方法）**——因为所有 objc 对象的 `alloc` 最终都会走到 `NSObject` 的 `alloc`（子类通常不重写 alloc，只重写 init）。所以这一个交换点就覆盖了**所有 objc 对象的分配**，`self.class` 拿到的是真实子类名（如 `UIView`、`NSData`）。

> 注意：这个文件必须用 **MRR（手动引用计数）编译**（源码里 `#if __has_feature(objc_arc) #error`），因为它在 `alloc` 里做 hook 相关操作，ARC 的自动插入 retain/release 会干扰。

### 6.2 CF 私有 API（USE_PRIVATE_API）

objc 对象能通过 alloc hook 分类，但** CoreFoundation 对象（`CFString`、`CFData`、`CGImage` 等）不走 objc 的 alloc**，上面那套就抓不到。CoreFoundation 内部预留了一个类似的钩子 `__CFObjectAllocSetLastAllocEventNameFunction`，Matrix 在 `USE_PRIVATE_API` 宏开启时才用它：

```cpp
#ifdef USE_PRIVATE_API
object_set_last_allocation_event_name_funcion =
    (void (**)(void *, const char *))dlsym(RTLD_DEFAULT, "__CFObjectAllocSetLastAllocEventNameFunction");
if (object_set_last_allocation_event_name_funcion != NULL) {
    *object_set_last_allocation_event_name_funcion = object_set_last_allocation_event_name;
}
object_record_allocation_event_enable = (bool *)dlsym(RTLD_DEFAULT, "__CFOASafe");
if (object_record_allocation_event_enable != NULL) {
    *object_record_allocation_event_enable = true;
}
#endif
```

> **易错点（重要）**：`USE_PRIVATE_API` **默认是关闭的**（`logger_internal.h` 里只在 DEBUG 下才可能手动打开，且源码注释明确写着 "APP will be REJECTED by Appstore"）。所以线上默认**只分类 objc 对象**，CF 对象会落入 8.1 的 `Malloc X Bytes` / `All Anonymous VM` 等「无类名」分类。这是 App Store 合规与分类精度之间的取舍。

### 6.3 EventType_Update 事件流

标注类型的动作（`nsobject_set_last_allocation_event_name`）最终落到 `__memory_event_update_object`，它往缓冲区写一个 `EventType_Update` 事件：

```cpp
void __memory_event_update_object(uint64_t address, uint32_t new_type) {
    ...
    memory_logging_event *update_event = memory_logging_event_buffer_new_event(event_buffer);
    update_event->address = address;
    update_event->object_type = new_type;
    update_event->event_type = EventType_Update;   // 类型更新事件
    ...
}
```

记账线程消费到 `Update` 事件时，调用 `allocation_event_db_update_object_type`，把 `allocation_event_db` 里该地址的 `object_type` 字段改掉。**时序上**：`alloc` 事件先到（记下地址+栈），`Update` 事件后到（补上类型）——因为 `alloc` 发生在 malloc 层，`event_logging_alloc` 的标注发生在 alloc 返回之后。

> 这就是为什么 `alloc` 事件里 `object_type` 初始为 0，要等 `Update` 事件补全。也解释了 3.2 里 `__memory_event_update_object` 的「compaction」：如果 update 的地址恰好是 buffer 里最后一个 alloc 事件，就直接改那个事件的 `object_type` 字段，省一个事件。

---

## 七、栈获取：thread_stack_pcs 手工帧指针遍历

### 7.1 pthread_introspection：线程栈边界

> **宏观视角**：这一章解决「怎么高效地拿到调用栈」。核心是**手工遍历帧指针（frame pointer）**，不用系统的 `backtrace()`（太慢、且 malloc 回调里不能调会 malloc 的函数）。
> **触发方式**：栈获取 = 事件回调（被动）——在 alloc 事件里同步采栈；线程边界 = 事件回调（被动）——线程 START/TERMINATE 时维护。
> **本章结构**：7.1 线程栈边界 → 7.2 FP 遍历 → 7.3 过滤策略 → 7.4 线程栈释放。

手工遍历帧指针的前提是**知道当前线程栈的起止地址**（否则会越界读到野指针）。Matrix 用 `pthread_introspection` hook 维护每个线程的栈边界：

```cpp
void memory_logging_pthread_introspection_hook(unsigned int event, pthread_t thread, void *addr, size_t size) {
    switch (event) {
        case PTHREAD_INTROSPECTION_THREAD_START:
            __pthread_stack_info_init();   // 记录 stacktop / stackbot 到 TLS
            break;
        case PTHREAD_INTROSPECTION_THREAD_TERMINATE:
            __memory_event_callback(memory_logging_type_vm_deallocate, 0, (uintptr_t)addr, size, 0, 0);  // ★ 线程栈释放
            break;
    }
}

pthread_stack_info *__pthread_stack_info_init(void) {
    pthread_stack_info *stack_info = inter_malloc(sizeof(pthread_stack_info));
    stack_info->p_self = pthread_self();
    stack_info->stacktop = (uintptr_t)pthread_get_stackaddr_np(stack_info->p_self);   // 栈顶（高地址）
    stack_info->stackbot = stack_info->stacktop - pthread_get_stacksize_np(stack_info->p_self);  // 栈底（低地址）
    pthread_setspecific(s_thread_stack_info_key, stack_info);   // 挂 TLS
    return stack_info;
}
```

主线程在 `enable_memory_logging` 里也会手动 `__pthread_stack_info_init()` 一次（因为主线程不会触发 THREAD_START 事件）。

### 7.2 FP 遍历 + INSTACK/ISALIGNED + PAC 剥离

核心函数 `thread_stack_pcs`，与卡顿监控里的 `__main_thread_stack_pcs` 是同一套技术。它靠「帧指针链」从当前帧一路回溯到栈底，每帧取出返回地址。先看内存里栈帧是怎么连起来的，再看代码：

![手工帧指针遍历](images/matrix-ios-memory-fp.png)

```cpp
__attribute__((noinline, not_tail_called)) unsigned
thread_stack_pcs(pthread_stack_info *stack_info, uintptr_t *buffer, unsigned max, int skip, bool should_check, uint64_t *out_hash) {
    uintptr_t frame, next;
    uintptr_t stacktop = stack_info->stacktop, stackbot = stack_info->stackbot;
    frame = (uintptr_t)__builtin_frame_address(1);   // 从 caller 的帧开始

#define INSTACK(a)  ((a) >= stackbot && (a) < stacktop)   // ① 必须在当前线程栈范围内
#define ISALIGNED(a) ((((uintptr_t)(a)) & 0xf) == 0)       // ② x86_64 帧指针 16 字节对齐（arm64 是 2 字节）

    if (!INSTACK(frame) || !ISALIGNED(frame)) goto fail;   // 帧指针不合法 → 放弃

    while (skip--) {                                       // 跳过 malloc 内部热帧 + 自身
        next = *(uintptr_t *)frame; frame = next;
        if (!INSTACK(frame)) goto fail;
    }

    while (max--) {
        next = *(uintptr_t *)frame;                        // 父帧指针
        uintptr_t retaddr = *((uintptr_t *)frame + 1);     // 返回地址（调用点）
        if (retaddr == 0) goto success;                    // 到头了

        buffer[nb++] = (retaddr & 0x0fffffffff);           // ③ PAC 剥离（arm64e）
        hash = hash * seed + retaddr;                      // ④ 顺便算栈 hash

        if (!INSTACK(next)) goto success;                  // 越界 → 结束
        frame = next;
    }
success: ...; fail: *out_hash = 0; return 0;
}
```

四重防御保证了「手工遍历」的安全性：

| 防御 | 宏/逻辑 | 防什么 |
| --- | --- | --- |
| 栈范围 | `INSTACK(a)` | 帧指针越界读野内存 |
| 对齐 | `ISALIGNED(a)` | 帧指针被破坏（如栈被踩） |
| 返回地址 | `retaddr == 0` | 栈底（终止条件） |
| PAC 剥离 | `retaddr & 0x0fffffffff` | arm64e 上返回地址带指针签名，高 24 位是 PAC 码，不剥掉就不是「裸地址」，无法符号化 |

> **为什么不直接调 `backtrace()`**：`backtrace()` 内部会 `malloc`（分配结果缓冲），而这里正处在 `malloc_logger` 回调里——调它会触发**递归回调 + 死锁**。手工 FP 遍历只读内存、不 malloc，是回调环境下的安全选择。这也解释了 2.2 里「独立 zone + ignore 标志」的必要性——整套内部函数都不能触发 logging。

### 7.3 skip_max_stack_depth 过滤策略

采栈不是「有栈就存」，而是按配置 `skipMinMallocSize` / `skipMaxStackDepth` 过滤，只存「值得分析」的栈：

```cpp
alloc_event->stack_size = thread_stack_pcs(stack_info, alloc_event->stacks, STACK_LOGGING_MAX_STACK_SIZE,
                                           num_hot_to_skip,
                                           size < skip_min_malloc_size,   // should_check：小对象才检查
                                           &stack_hash);
```

过滤逻辑在 `thread_stack_pcs` 的 `should_check` 分支：

```cpp
unsigned check_depth = (should_check ? skip_max_stack_depth : 0);
...
if (check_depth > 0 && nb >= 1) {
    check_depth--;
    if (retaddr >= app_image_info.vm_str && retaddr < app_image_info.vm_end) {
        check_depth = 0;     // 命中 App 符号 → 保留这条栈
    } else if (check_depth == 0) {
        goto fail;           // 栈最后 8 帧都不含 App 符号 → 放弃
    }
}
```

翻译成人话：

| 条件 | 结果 |
| --- | --- |
| `size >= skipMinMallocSize`（默认 4KB，一页） | **大分配无条件存栈**——大块内存本来就该重点关注 |
| `size < skipMinMallocSize` 且栈**最后 8 帧含 App 符号** | 存栈——小对象但分配路径来自业务代码 |
| `size < skipMinMallocSize` 且栈**最后 8 帧全是系统库** | **不存栈**——系统库内部的小分配（如 libdispatch 的小块）没有归因价值 |

> 这个设计的洞察：**小对象海量，如果全存栈会爆炸；但「业务代码里分配的小对象」往往才是泄漏/增长的元凶**（比如循环里 new 字符串）。所以用「大对象全存 + 小对象看归属」精准过滤。

### 7.4 THREAD_TERMINATE：线程栈的释放

一个极容易漏的细节：**线程退出时，它的栈内存（VM 分配）会被系统回收**。如果 `allocation_event_db` 里还留着这块栈的 alloc 记录，账本就会「虚增」——把已释放的线程栈当成未释放内存。

Matrix 的解法在 7.1 已经埋下伏笔：

```cpp
case PTHREAD_INTROSPECTION_THREAD_TERMINATE:
    __memory_event_callback(memory_logging_type_vm_deallocate, 0, (uintptr_t)addr, size, 0, 0);  // 线程栈按 VM 释放处理
```

线程终止时，主动注入一个 `vm_deallocate` 事件，让账本删掉该线程栈对应的 VM alloc 记录。这保证了「存活对象表」和「真实存活内存」一致。

---

## 八、报告生成：从海量事件到 JSON

### 8.1 分类归并：object_type → category

> **宏观视角**：这一章是「看账本」——把 `allocation_event_db` 里的**几百万条存活对象记录**，归并成一张「按类型 × 按栈」的 TOP 榜单。整体策略是「**两轮归并 + 两轮裁剪**」：先按 object_type 归并成 category，再按 stack 归并成 allocation_stack，最后取 TOP N 分类、每个分类 TOP M 栈。
> **触发方式**：主动调用——FOOM 后 / 业务手动触发 `generate_summary_report`，跑在记账线程上。

整个归并是一条四步流水线，先看全景图：

![报告生成归并流程](images/matrix-ios-memory-report.png)

`generate_summary_report_i` 先枚举 `allocation_event_db`（遍历所有存活对象），按 `object_type` 归并：

```cpp
allocation_event_db_enumerate(allocation_event_reader, ^(const uint64_t &address, const allocation_event &event) {
    uint64_t object_type = event.object_type;
    uint32_t event_size = (((event.size + 15) >> 4) << 4);   // 16 字节对齐

    // object_type == 0 说明没被 NSObject hook 标注过（非 objc 对象），按来源分类：
    if (object_type == 0) {
        if (org_address == 0)                    object_type = UINT32_MAX;          // 分配失败
        else if (event.alloca_type & memory_logging_type_alloc)  object_type = (1<<32 | event_size);  // malloc，按大小
        else if (event.alloca_type & memory_logging_type_vm_allocate) object_type = (2<<32);          // VM
        else                                     object_type = (3<<32);             // 未知
    }

    // 建 category（按 object_type），累加 size/count
    allocation_category *category = ...;
    category->size += event_size;
    category->count++;
});
```

分类命名规则（`name` 字段）：

| object_type 来源 | 分类名示例 | 说明 |
| --- | --- | --- |
| objc 对象（hook 标注） | `UIView`、`NSData`、`WCTimeLine` | 真实类名 |
| VM 分配（有 vm type） | `VM: CoreGraphics`、`VM: ImageIO` | 前缀 `VM:` + vm 语义标签 |
| malloc（无类名，按大小） | `Malloc 256 Bytes`、`Malloc 1.50 KiB`、`Malloc 2.00 MiB` | 按对齐后大小分桶 |
| VM 分配（无类型） | `All Anonymous VM` | 匿名 mmap |
| 分配失败 | `Alloc Fail` | address 为 0 |
| 其他 | `Unknow` | 兜底 |

> 看到 `Malloc X Bytes` 这种分类就明白了 6.2 的代价：**没被 NSObject hook 覆盖的 malloc（C++ 对象、CF 对象、裸 malloc）只能按「大小」粗分类**，无法精确到类名。`VM: CoreGraphics` 这类则靠 `type_flags` 的 alias 字段拿到系统语义标签。

### 8.2 栈归并：stack_identifier → allocation_stack

每个 category 内部，再按 `stack_identifier` 归并出「哪条分配栈贡献了多少内存」：

```cpp
// 在 category 内
if (event.stack_identifier > 0) {
    allocation_stack *stack = ...;   // 按 stack_identifier 归并
    stack->size += event_size;
    stack->count++;
}
```

归并结果：每个 category 得到一个 `stacks` 列表，每个 `allocation_stack` 记录 `size`（总内存）、`count`（对象数）、`stack_identifier`（还原栈用）。

还有一个巧妙的**合并策略**：

```cpp
// 如果一个 category 只有一种栈，尝试和其他「含相同栈」的 category 合并
if (iter->second->stacks.size() == 1) {
    for (auto category : category_list) {
        for (auto stack : category->stacks) {
            if (stack->stack_identifier == iter->second->stacks[0]->stack_identifier) {
                // 合并：两个「类型不同但分配栈相同」的 category 并到一起
            }
        }
    }
}
```

> 这个合并针对的场景：`WCTimeLine` 和 `WCTimeLineItem` 两个类，其实都是同一条 `createTimeline` 栈分配出来的——分开看每个都「很小」，合并后才知道「这条栈总共吃了 100M」。**本质是「按分配源头（栈）聚合」，而不是死板地「按类型聚合」**。

### 8.3 Responsible Caller 定位

每条栈要找一个「责任人」（caller），即**「这条内存到底该算在谁头上」**。`allocation_stack::Serialize` 里做了精心的定位：

```cpp
// 优先找 App 符号；若是 NSObject，跳过被 hook 的 +[NSObject event_logging_alloc]
bool shouldSkip = is_nsobject;
for (int i = 0; i < fcount - 2; ++i) {
    if (is_app_image[i]) {
        if (shouldSkip) { shouldSkip = false; }   // 跳过第一个 App 符号（那是 hook 帧）
        else { foundIndex = i; break; }           // 找到真正的业务调用点
    }
}
// 找不到 App 符号 → 找「第一个不同于栈顶镜像」的帧，且过滤系统库
if (foundIndex == -1) {
    for (foundIndex = 1; foundIndex < fcount - 1; ++foundIndex) {
        if (strcmp(uuids[foundIndex], uuids[0]) != 0
            && strstr(image_names[foundIndex], "CoreGraphics") == NULL
            && strstr(image_names[foundIndex], "ImageIO") == NULL
            && strstr(image_names[foundIndex], "AppleJPEG") == NULL
            && strstr(image_names[foundIndex], "Foundation") == NULL
            && strstr(image_names[foundIndex], "CoreFoundation") == NULL) {
            break;
        }
    }
}
char buff[128]; sprintf(buff, "%s@%u", uuids[foundIndex], (uint32_t)frames[foundIndex]);
writer.String("caller"); writer.String(buff);   // 形如 "7F3A...@123456"
```

两个关键过滤：

| 过滤 | 原因 |
| --- | --- |
| 跳过 `event_logging_alloc` | NSObject 的栈里第一帧 App 符号是被 hook 的 alloc，不是业务代码，要跳过 |
| 过滤 CoreGraphics/ImageIO/AppleJPEG/Foundation/CoreFoundation | 这些系统库是「图片解码」等高频中间层，把 caller 定位到它们没有归因意义，要往下找更具体的 |

### 8.4 TOP N/M 裁剪与 JSON 输出

最终序列化前做两轮裁剪（控制报告体积）：

```cpp
// category 内：取 TOP M 栈
if (size >= 1024 * 1024 || index < 15) {          // 大分类（>1M）或 TOP 15
    for (int i = 0; i < stacks.size(); ++i) {
        if (stack->size >= 128 * 1024 || i < 10)  // 取 TOP 10 或 >128K 的栈
            stack->Serialize(...);
    }
} else if (name 含 View/Image/Layer || count >= 1000) {  // UI 类或对象数超 1000
    for (int i = 0; i < stacks.size(); ++i) {
        if (i < 5 || stack->count >= 50)          // 取 TOP 5 或 count>50 的栈
            stack->Serialize(...);
    }
}
```

裁剪策略对比：

| 分类特征 | 栈裁剪规则 | 目的 |
| --- | --- | --- |
| 大分类（size>1M 或 TOP15） | TOP 10 或单栈 >128K | 内存大户看内存 |
| UI 类（View/Image/Layer）或对象数>1000 | TOP 5 或单栈 count>50 | 对象大户看数量 |

最终产出 JSON（`rapidjson` 序列化，`kFormatSingleLineArray` 紧凑格式）：

```json
{
  "head": { "protocol_ver": 1, "phone": "...", "os_ver": "...", "launch_time": 123, "report_time": 456, "app_uuid": "..." },
  "items": [{
      "tag": "iOS_MemStat",
      "scene": "WCTimeLine",
      "name": "NSData",
      "size": 123456, "count": 123,
      "stacks": [{
          "caller": "uuid@offset",
          "size": 21313, "count": 123,
          "frames": [{ "uuid": "uuid", "offset": 123456 }]
      }]
  }]
}
```

---

## 九、FOOM 检测与上报

### 9.1 MatrixAppRebootAnalyzer：排除法判 OOM

> **宏观视角**：这一章是「什么时候看账本」。整体策略是「**上一段生命持续记录生命周期标志，这一段生命启动时用排除法反推上一段是怎么死的**」——只有判定为「前台 OOM」，才去读上一段的账本并上报。
> **触发方式**：生命周期标志 = 事件回调（被动，App 前后台通知）；判定 = 主动调用（启动时 `checkRebootType`）；上报 = 主动调用（延迟 2s）。

`MatrixAppRebootAnalyzer` 是判定核心。它把 App 的**各种生命周期事件**持久化到 `AppReboot.dat`（`MatrixAppRebootInfo`，NSKeyedArchiver），下次启动时读出来反推：

```objc
+ (void)checkRebootType {
    MatrixAppRebootInfo *info = [MatrixAppRebootInfo sharedInstance];   // 读上次的持久化标志

    if (info.isAppCrashed)            s_rebootType = MatrixAppRebootTypeNormalCrash;         // ① 崩溃
    else if (info.isAppQuitByUser)    s_rebootType = MatrixAppRebootTypeQuitByUser;         // ② 用户主动杀
    else if (info.isAppQuitByExit)    s_rebootType = MatrixAppRebootTypeQuitByExit;         // ③ exit()
    else if (info.isAppWillSuspend || info.isAppBackgroundFetch) {
        if (info.isAppSuspendKilled)  s_rebootType = MatrixAppRebootTypeAppSuspendCrash;    // ④ 挂起被杀
        else                          s_rebootType = MatrixAppRebootTypeAppSuspendOOM;      // ⑤ 挂起 OOM
    }
    else if ([self isAppChange])      s_rebootType = MatrixAppRebootTypeAPPVersionChange;   // ⑥ 版本升级
    else if ([self isOSChange])       s_rebootType = MatrixAppRebootTypeOSVersionChange;    // ⑦ 系统升级
    else if ([self isOSReboot])       s_rebootType = MatrixAppRebootTypeOSReboot;           // ⑧ 设备重启
    else if (info.isAppEnterBackground) s_rebootType = MatrixAppRebootTypeAppBackgroundOOM; // ⑨ 后台 OOM
    else if (info.isAppEnterForeground) {
        if (info.isAppMainThreadBlocked) s_rebootType = MatrixAppRebootTypeAppForegroundDeadLoop;  // ⑩ 前台卡死循环
        else s_rebootType = MatrixAppRebootTypeAppForegroundOOM;                                 // ★⑪ 前台 OOM
    }
    else s_rebootType = MatrixAppRebootTypeOtherReason;
}
```

**「排除法」的精髓**：OOM 没有崩溃日志、没有主动退出回调，所以只能**排除掉所有「已知的正常退出/崩溃」，剩下的、且上次退时在前台的，就是「前台 OOM」**。判定优先级自上而下，一旦命中就不再往下：

![FOOM 检测与上报时序](images/matrix-ios-memory-foom.png)

关键的生命周期标志维护（`MatrixAppRebootAnalyzer` 里注册了前后台通知）：

| 标志 | 何时置位 | 含义 |
| --- | --- | --- |
| `isAppEnterForeground` | 进前台延迟 1s 后 | 上次退出时 App 在前台 |
| `isAppEnterBackground` | 进后台 | 上次退出时 App 在后台 |
| `isAppWillSuspend` | 将要挂起 | 上次退出前已挂起 |
| `isAppSuspendKilled` | 挂起后 18s 内被杀 | iOS 11 挂起后 20s 被 watchdog 杀的坑 |
| `isAppCrashed` | crash 回调 | 有崩溃（配合崩溃监控） |
| `isAppQuitByUser` | 用户上滑杀 App | 用户主动退出 |

> **`isOSReboot` 的判定很巧妙**：`systemUptime`（系统开机到现在的时长）反推出「系统启动时间戳」，若它大于上次 App 的 launchTime，说明中间设备重启过——设备重启也会导致 App「无征兆消失」，必须排除，否则会误判成 OOM。

### 9.2 MemoryRecordInfo：一段生命的账本

每次启动，`WCMemoryStatPlugin.start` 会创建一个 `MemoryRecordInfo`（一段生命的账本标识）：

```objc
m_currRecord = [[MemoryRecordInfo alloc] init];
m_currRecord.launchTime = [MatrixAppRebootAnalyzer appLaunchTime];   // 本次启动时间（即账本文件名）
m_currRecord.systemVersion = [MatrixDeviceInfo systemVersion];
m_currRecord.appUUID = @(app_uuid());
// 数据目录：cachePath/Data/<launchTime>/
NSString *dataPath = [m_currRecord recordDataPath];
enable_memory_logging(rootPath, dataPath);   // 四大数据库就建在这个目录下
[m_recordManager insertNewRecord:m_currRecord];
```

`launchTime` 是这段生命的**唯一标识**，也是账本目录名（`Data/<launchTime>/`）。所以「上一段生命的账本」就是 `Data/<lastLaunchTime>/` 下的那四个 `.dat` 文件。

### 9.3 延迟 2s 检查与上报

`WCMemoryStatPlugin.init` 里就埋了一个延迟上报的定时器：

```objc
- (void)deplayTryReportOOMInfo {
    dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(2 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
        if (self.pluginConfig.reportStrategy == EWCMemStatReportStrategy_Manual) return;  // 手动模式不上报
        dispatch_async(self.pluginReportQueue, ^{
            if ([MatrixAppRebootAnalyzer lastRebootType] == MatrixAppRebootTypeAppForegroundOOM) {  // ★ 判定
                MemoryRecordInfo *lastInfo = [self recordOfLastRun];   // 上一段生命的账本
                NSData *reportData = [lastInfo generateReportDataWithCustomInfo:customInfo];  // 读账本 + 归并
                MatrixIssue *issue = ...;
                issue.issueData = reportData;
                [self reportIssue:issue];   // 上报
            }
        });
    });
}
```

关键设计：

| 设计 | 说明 |
| --- | --- |
| **延迟 2s** | 等 App 稳定、等 `checkRebootType` 完成，且不阻塞启动主流程 |
| **下次启动才上报** | OOM 时进程被 Jetsam 秒杀，**根本来不及上报**，所以只能「这次启动上报上一次的账本」 |
| `generateReportDataWithCustomInfo` | 重新 `open_or_create` 上次的 `.dat` 文件，跑一遍第八章的归并，产出 JSON |

> **为什么 OOM 时不能当场上报**：Jetsam 杀进程是内核行为，不给你任何回调、不给你任何 CPU 时间做清理。所以「OOM 检测」本质是**事后判定**——Matrix 能做的，是「平时把账本落盘，下次启动再翻开」。

### 9.4 记录持久化与回收

记录列表 `RecordList.dat`（NSKeyedArchiver）持久化所有 `MemoryRecordInfo`，并做了**回收**：

```objc
#define RECORD_MAX_COUNT 2   // 最多保留 2 段生命的账本

// loadRecordList 里：
// ① 删除 appUUID 不匹配的记录（App 升级了，旧账本没意义）
// ② 超过 2 条时，按 launchTime 排序，删最旧的，并删对应数据目录
```

> 保留 2 条的原因：**当前这段生命正在写账本（第 1 条），上一段生命可能发生 OOM 需要读（第 2 条）**。再老的账本没有价值，删掉省磁盘。

---

## 十、配置项与调优

`WCMemoryStatConfig` 只有 4 个配置，但每个都直接影响监控的「开销 / 精度」平衡：

| 配置 | 默认值 | 含义 | 调优建议 |
| --- | --- | --- | --- |
| `skipMinMallocSize` | `vm_page_size`（4KB） | 小于此大小的分配，只有栈含 App 符号才存栈 | 调小 = 更多小对象归因，但栈量暴增 |
| `skipMaxStackDepth` | 8 | 小对象栈「最后 N 帧」含 App 符号才保留 | 调大 = 过滤更严，减少无价值栈 |
| `dumpCallStacks` | 1 | 0=不存栈；1=存所有对象栈；2=只存 objc 对象栈 | 2 最省，但丢 C++/CF 对象的栈 |
| `reportStrategy` | `Auto` | Auto=FOOM 后自动上报；Manual=业务手动 `uploadReport`/`memoryDumpAndGenerateReportData` | 线下排查用 Manual |

> **`dumpCallStacks` 三档的取舍**：0 完全不存栈，账本只剩「类型 + 大小」，无法归因到代码行，只适合「看内存总量分布」；1 最全，代价是栈数据最大；2 折中——objc 对象（业务大头）有栈，CF/C++ 对象没有。生产环境通常按「磁盘预算 + 归因需求」在这三档里选。

---

## 十一、与 Android 内存监控对比

| 维度 | Android（resource-canary + memory-canary） | iOS（WCMemoryStat） |
| --- | --- | --- |
| 监控目标 | Activity 泄漏 + 内存用量超标 | 内存暴增 + 前台 OOM 归因 |
| 核心机制 | 弱引用 + GC 判定 + Hprof dump | `malloc_logger` 全量分配追踪 |
| 数据采集时机 | Activity 销毁后，定时扫描 | 每次 malloc/free 实时回调 |
| 数据存储 | Hprof 文件（对象图快照） | 内存映射文件（存活对象表 + 去重栈） |
| 归因产物 | GC Root → 泄漏对象的最短引用链 | 类名 × 分配栈的 TOP 榜单 |
| 卡顿/开销 | dump Hprof 秒级卡顿（fork 缓解） | 回调极轻量，几乎无感 |
| 对象分类 | 靠 Hprof 里的类名 | 靠 NSObject alloc hook |
| OOM 检测 | 后台 PSS 阈值告警（实时） | 排除法判 FOOM（事后） |
| 平台差异根源 | 无 ARC，泄漏是主要矛盾 | 有 ARC，暴增/OOM 是主要矛盾 |

> **一句话**：Android 是「**判定泄漏 → dump 取证 → 找引用链**」的**事后快照**路线（重，但能精确到引用链）；iOS 是「**实时记账 → OOM 后读账本 → 归并 TOP 榜单**」的**全程流水**路线（轻，但只能归因到「类型 + 分配栈」，不能给出引用链）。两条路线都由各自平台的「内存问题形态」决定。

---

## 十二、优缺点与易错点

### 优点

1. **零侵入、同步拦截**：`malloc_logger` 是 libsystem 预留机制，无需改业务代码、无需 hook 第三方库。
2. **几乎无感的运行时开销**：回调只写线程本地缓冲，落盘交给后台线程，`usleep` 自适应，正常分配路径只多一次「写缓冲 + 偶尔采栈」。
3. **不占堆内存**：数据全在内存映射文件，监控不会「自我膨胀」成新的 OOM 源。
4. **精确到「类名 × 分配栈」**：FOOM 后能直接定位「哪个类、哪行代码吃掉了内存」，比只看总量高一个量级。
5. **可恢复**：账本落盘，即使被 Jetsam 秒杀，下次启动仍能还原现场。

### 缺点 / 局限

1. **不能给引用链**：它回答「内存花在哪」，不回答「谁该释放却还活着」——真正的对象级泄漏（可达性）不覆盖。
2. **栈只能到「分配栈」，看不到「持有关系」**：一个对象被谁持有、为什么没释放，账本里没有。
3. **分类精度依赖 hook**：CF/C++ 对象默认无类名（`Malloc X Bytes`），只有 objc 对象有精确类名。
4. **手工帧指针遍历有盲区**：`-fomit-frame-pointer` 优化、手写汇编、尾调用优化的代码，帧链可能断裂，栈采不全。
5. **OSSpinLock 已被 Apple 弃用**：源码 `USE_SPIN_LOCK` 用的 `OSSpinLock` 存在优先级反转问题（iOS 10 后被 `os_unfair_lock` 取代），虽在「短临界区 + 低竞争」场景影响小，但严格说已过时。

### 易错点清单

| 易错点 | 说明 |
| --- | --- |
| `enable_memory_logging` 必须主线程调用 | 否则 `abort()` |
| 监控自己不能走 `malloc_logger` | 必须用 `inter_malloc` + 独立 zone + ignore 标志，否则死锁/递归 |
| `realloc` 原地扩容不产生事件 | 拆成 free+malloc 时地址变化才算「搬家」 |
| 线程栈释放靠 `THREAD_TERMINATE` 注入 | 漏了它账本就虚增「已释放的线程栈」 |
| `USE_PRIVATE_API` 会导致 App Store 被拒 | 默认关闭，别为了 CF 对象分类而开 |
| 账本最多保留 2 段生命 | 超过自动删，别指望读很久以前的 OOM |
| FOOM 是「下次启动」才判定上报 | OOM 当次无法上报，这是机制决定的 |
| 手工 FP 遍历依赖 `-fno-omit-frame-pointer` | 编译优化会破坏帧链 |

---

## 附：高频速记

- **一句话**：`malloc_logger` 实时拦 → 线程本地缓冲无锁攒 → 记账线程落盘到内存映射文件 → OOM 后下次启动读账本 → 按「类型 × 栈」归并出 TOP 报告。
- **解决什么**：前台 OOM（FOOM）+ 内存暴增的归因，**不是对象级泄漏检测**（不判断可达性）。
- **零侵入拦截**：`malloc_logger = __memory_event_callback`，libsystem 预留钩子，Instruments Leaks 同源；每次 malloc/free 同步回调，跑在调用线程上。
- **自隔离**：`inter_malloc`（独立 `inter_zone`）+ `is_ignore` 标志 + 线程白名单，监控自己的内存不记账（防递归死锁）。
- **无锁缓冲**：每线程一个 TLS 缓冲区，写满入全局 `buffer_list`；`compaction` 把同地址 alloc+free 配对消除。
- **记账线程**：唯一后台线程 "Memory Logging"，`pop_all` 批量消费，`usleep` 自适应（0~10ms），优先级拉满。
- **四大数据库**（都在内存映射文件，不占堆内存）：`allocation_event_db`（存活对象表，两级哈希 lv0=20bit/lv1=12bit，≤128B 走哈希、>128B 走 splay_map）、`stack_frames_db`（栈去重，父指针 + 前缀共享 + hash 索引）、`object_type_db`（类名→id，sb_tree）、`dyld_image_info_db`（镜像地址范围 + UUID）。
- **对象分类**：swizzle `+[NSObject alloc]`（`event_logging_alloc`）标注类名；CF 私有 API（`__CFObjectAllocSetLastAllocEventNameFunction`）默认关闭（会拒审）。
- **栈获取**：`thread_stack_pcs` 手工 FP 遍历（INSTACK + ISALIGNED + PAC 剥离），不调 `backtrace()`（会递归 malloc）；`skipMinMallocSize`（默认 4KB）以下小对象只存「含 App 符号」的栈。
- **线程栈释放**：`pthread_introspection` 的 `THREAD_TERMINATE` 注入 `vm_deallocate`，防账本虚增。
- **报告生成**：枚举存活对象 → 按 object_type 归并 category → 按 stack_identifier 归并 stack → 取 TOP15 分类 × TOP10 栈 → `caller = uuid@offset`（跳过 hook 帧 + 过滤系统库）→ JSON。
- **FOOM 判定**：`MatrixAppRebootAnalyzer` 排除法——不是崩溃/用户退/exit/版本变化/系统变化/设备重启，且上次退出在前台 → `AppForegroundOOM`。
- **延迟上报**：OOM 当次无法上报，下次启动延迟 2s 读上次账本（`Data/<lastLaunchTime>/`），归并后上报；账本最多保留 2 段生命。
- **配置**：`skipMinMallocSize`（4KB）、`skipMaxStackDepth`（8）、`dumpCallStacks`（1=全栈/2=仅 objc）、`reportStrategy`（Auto/Manual）。
- **关键类**：`WCMemoryStatPlugin`（入口）→ `__memory_event_callback`（拦截）→ `memory_logging_event_buffer`（缓冲）→ `__memory_event_writing_thread`（记账）→ `allocation_event_db`/`stack_frames_db`/`object_type_db`/`dyld_image_info_db`（存储）→ `generate_summary_report_i`（归并）→ `MatrixAppRebootAnalyzer`（判 FOOM）。
