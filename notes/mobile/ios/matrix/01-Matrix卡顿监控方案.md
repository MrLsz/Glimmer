# Matrix iOS 卡顿监控方案详解

> 腾讯微信开源的 APM 框架 Matrix，在 iOS 端通过 `WCCrashBlockMonitor` 插件实现卡顿监控。它的核心思路和 Android 端不同：Android 靠「Looper 消息监控 + 编译期插桩」精确还原每个方法耗时，而 iOS 端靠「RunLoop 看门狗 + 主线程持续采样」——先判定主线程卡了，再回溯出「卡顿这段时间主线程最常停在哪个调用栈上」。本文基于 `matrix-iOS` 源码逐层拆解其 RunLoop 检测、堆栈采样与聚类、CPU 高占用检测、退火过滤、FPS 监控与上报链路，并和 Android 方案做对比。

## 目录

- [零、核心原理速览](#零核心原理速览)
- [一、定位与整体架构](#一定位与整体架构)
  - [1.1 模块定位](#11-模块定位)
  - [1.2 与 Android 卡顿监控的差异](#12-与-android-卡顿监控的差异)
  - [1.3 源码文件结构](#13-源码文件结构)
  - [1.4 触发方式总览](#14-触发方式总览)
- [二、前置概念](#二前置概念)
  - [2.1 RunLoop 与 CFRunLoopObserver](#21-runloop-与-cfrunloopobserver)
  - [2.2 卡顿的两种本质：卡住不动 vs CPU 打满](#22-卡顿的两种本质卡住不动-vs-cpu-打满)
  - [2.3 mach 线程与 task_threads](#23-mach-线程与-task_threads)
  - [2.4 堆栈回溯与符号化](#24-堆栈回溯与符号化)
  - [2.5 CADisplayLink 与帧率](#25-cadisplaylink-与帧率)
- [三、核心机制：RunLoop 看门狗](#三核心机制runloop-看门狗)
  - [3.1 双 Observer 心跳](#31-双-observer-心跳)
  - [3.2 检测线程与 check()](#32-检测线程与-check)
  - [3.3 启动阶段卡顿](#33-启动阶段卡顿)
  - [3.4 敏感卡顿检测](#34-敏感卡顿检测)
- [四、持续采样：还原「最耗时堆栈」](#四持续采样还原最耗时堆栈)
  - [4.1 为什么只 dump 瞬间栈不够](#41-为什么只-dump-瞬间栈不够)
  - [4.2 循环队列采样](#42-循环队列采样)
  - [4.3 point stack：最耗时栈](#43-point-stack最耗时栈)
  - [4.4 call tree：聚类 profile](#44-call-tree聚类-profile)
  - [4.5 性能开销：50ms 采样贵不贵](#45-性能开销50ms-采样贵不贵)
- [五、CPU 高占用检测](#五cpu-高占用检测)
  - [5.1 两种 CPU 判定](#51-两种-cpu-判定)
  - [5.2 CPU 高占用线程堆栈采集](#52-cpu-高占用线程堆栈采集)
  - [5.3 耗电堆栈与调用树](#53-耗电堆栈与调用树)
- [六、过滤机制：退火算法](#六过滤机制退火算法)
- [七、FPS 掉帧监控](#七fps-掉帧监控)
  - [7.1 帧回调与掉帧判定](#71-帧回调与掉帧判定)
  - [7.2 幂放大与场景化](#72-幂放大与场景化)
  - [7.3 采样线程：thread_get_state + 帧指针遍历](#73-采样线程thread_get_state--帧指针遍历)
- [八、dump 与上报链路](#八dump-与上报链路)
  - [8.1 KSCrash 报告生成](#81-kscrash-报告生成)
  - [8.2 文件存储与命名](#82-文件存储与命名)
  - [8.3 上报策略](#83-上报策略)
- [九、配置项与调优](#九配置项与调优)
- [十、与 Android 卡顿监控对比](#十与-android-卡顿监控对比)
- [十一、优缺点与易错点](#十一优缺点与易错点)
- [附：高频速记](#附高频速记)

---

## 零、核心原理速览

这一节先用最直白的话讲清整套方案的原理，后面每一章都是对这里的展开。你可以把它当成「三句话看懂 Matrix iOS 卡顿监控」。

**一句话总纲**：Matrix iOS 卡顿监控，本质是「**先判定卡没卡，再反推卡在哪**」——它回答三个递进的问题：卡没卡？卡在哪？是谁（哪个线程）把机器拖慢的？

![三步原理](images/matrix-ios-principle.png)

### 第一步：怎么知道「卡了」？—— 给主线程装个门铃

主线程的 RunLoop 是个「有活就干、没活就睡」的循环（详见第二章前置概念）。Matrix 在它身上挂了两个 Observer，相当于装了个**门铃**：

- 主线程「开始干活」→ 门铃按响一次（全局标志 `g_bRun = YES`，记录时间戳）；
- 主线程「干完了、准备睡觉」→ 门铃再按一次（`g_bRun = NO`）。

再派一个**子线程当看门狗**，每隔一会儿看一次门铃：如果发现 `g_bRun` 一直是 YES、超过 2 秒都没翻回 NO，就说明主线程「进去之后没出来」——卡死了。这就是「RunLoop 看门狗」，它只能回答「卡没卡、卡了多久」，回答不了「卡在哪」。

### 第二步：怎么知道「卡在哪」？—— 平时偷偷拍快照

光知道卡了没用，得知道主线程卡在哪个方法。iOS 没有 Android 那种「方法插桩」的钩子，Matrix 用了个「笨但有效」的办法：**持续拍快照**。

平时（不卡的时候）就每 50ms 挂起主线程、拍一张它的「调用栈快照」，存进一个循环队列。卡顿发生时，从队列里挑出「**重复出现次数最多的那张快照**」——主线程如果一直卡在某个方法里，这个方法就会在连续几十张快照里反复出现。**重复次数越多 = 耗在这里越久**。这张快照就叫 point stack，是写进报告的核心证据。

### 第三步：如果是「CPU 被打满」呢？—— 挨个查电表

前两步抓的是「主线程自己卡住」。还有一种卡顿：主线程没卡，是**别的线程把 CPU 抢光了**，导致整体变慢。这时候主线程的门铃是正常响的，看门狗抓不到，得换一个思路——**查电表**。

Mach 内核给每个线程都记了「CPU 占用」（`cpu_usage`），Matrix 挨个读一遍，找出占用最高的前 3 个线程，再挂起它们回溯调用栈。这样 CPU 元凶连同它的栈就一起被揪出来了。

### 和 Android 的区别（一句话）

Android 靠「编译期插桩」精确记录每个方法耗时，是**先记录、后归因**；iOS 没有执行钩子，只能「持续采样 + 统计频率」，是**先判定、后反推**。这是平台机制决定的路线差异，第十章会详细对比。

---

## 一、定位与整体架构

> **宏观视角**：这一章先建立全貌——Matrix iOS 有哪些插件、卡顿监控收敛在哪、与 Android 方案有何不同、源码如何组织。它是后面所有机制拆解的「地图」。
> **本章结构**：1.1 模块定位 → 1.2 与 Android 卡顿监控的差异 → 1.3 源码文件结构。

### 1.1 模块定位

Matrix 在 iOS 端按能力拆分为多个插件（Plugin），卡顿监控收敛在两个插件里：

| 插件                          | Tag               | 职责                                   |
| ----------------------------- | ----------------- | -------------------------------------- |
| `WCCrashBlockMonitorPlugin`   | `MatrixCrashBlock` | **崩溃（KSCrash）+ 卡顿（Block Monitor）**（本文主角） |
| `WCFPSMonitorPlugin`          | `FPSMonitor`       | **FPS 掉帧监控**（滚动 / 转场场景）           |

两个插件都基于 Matrix 的插件体系：继承 `MatrixPlugin`，实现 `start / stop / reportIssue` 等生命周期方法，产出 `MatrixIssue` 交给上层统一上报。卡顿监控的底层堆栈采集与报告符号化能力，复用 KSCrash（Apple 社区主流的崩溃捕获框架，源码整体被内置在 `WCCrashBlockMonitor/KSCrash/` 目录里）。

`WCCrashBlockMonitorPlugin` 对外是一个「崩溃 + 卡顿」二合一插件，内部核心是 `WCCrashBlockMonitor` 单例，它再持有 `WCBlockMonitorMgr`（卡顿管理器）来完成真正的检测工作：

```
WCCrashBlockMonitorPlugin  (插件入口，上报/策略)
        │ 持有
        ▼
WCCrashBlockMonitor        (对外的门面，delegate 转发)
        │ 持有
        ▼
WCBlockMonitorMgr          (卡顿核心：RunLoop 看门狗 + 检测线程 + dump)
   ├── WCMainThreadHandler    (主线程堆栈循环队列 + point stack)
   ├── WCCPUHandler           (CPU 区间累计检测，退火)
   ├── WCFilterStackHandler   (单日上报计数过滤)
   ├── WCPowerConsumeStackCollector (CPU 高占用线程堆栈采集 + 调用树)
   └── WCDumpInterface        (调 KSCrash 生成报告)
```

![Matrix iOS 卡顿监控整体架构](images/matrix-ios-overview.png)

### 1.2 与 Android 卡顿监控的差异

一句话概括：**Android 追求「精确到方法的耗时」，iOS 追求「卡顿期间主线程在忙什么」**。

| 维度       | Android（matrix-trace-canary）             | iOS（WCCrashBlockMonitor）                  |
| ---------- | ------------------------------------------ | ------------------------------------------- |
| 卡顿判定   | Looper 消息耗时超过阈值（`LooperMonitor`）  | RunLoop 心跳超时（`CFRunLoopObserver` 看门狗） |
| 耗时归因   | 编译期插桩（`AppMethodBeat`）精确到方法      | 持续采样堆栈（50ms 一次），聚类出「最耗时栈」 |
| 采集方式   | 主动记录心跳（每方法 i/o 打点）             | 被动挂起主线程回溯栈（mach `thread_suspend`） |
| CPU 高占用 | 无（归因到具体方法）                        | 有独立检测 + 高占用线程堆栈采集               |
| 帧率监控   | `FrameTracer`（Choreographer）              | `WCFPSMonitorPlugin`（CADisplayLink）        |
| 符号化     | 混淆 mapping 反解                            | 运行时 `dladdr` + 内置 KSCrash 符号化        |

核心差异的根源在平台机制：Android 有 `Looper` 消息队列可以精确算出「每一条消息处理了多久」，iOS 的 RunLoop 没有暴露「当前正在执行哪个 block」的钩子，所以只能退而求其次——**持续采样 + 统计**，用「这个栈被采到的次数最多」来近似「主线程耗在这里的时间最长」。

### 1.3 源码文件结构

```
matrix-iOS/Matrix/WCCrashBlockMonitor/
├── CrashBlockPlugin/
│   ├── WCCrashBlockMonitorPlugin.mm      # 插件入口，上报策略
│   ├── WCCrashBlockMonitorConfig.mm      # 插件配置（enableCrash/enableBlockMonitor/上报策略）
│   └── Main/
│       ├── WCCrashBlockMonitor.mm        # 门面，delegate 转发
│       └── BlockMonitor/
│           ├── WCBlockMonitorMgr.mm      # ★ 核心：RunLoop 看门狗 + 检测线程
│           ├── WCBlockMonitorConfiguration.mm  # 默认配置（阈值常量）
│           ├── WCBlockMonitorConfigHandler.mm  # 配置读取
│           ├── WCBlockTypeDef.h          # EDumpType / EFilterType 枚举
│           ├── Handler/
│           │   ├── WCMainThreadHandler.mm     # 主线程堆栈循环队列
│           │   ├── WCCPUHandler.mm            # CPU 累计检测
│           │   ├── WCFilterStackHandler.mm    # 单日计数过滤
│           │   ├── WCGetMainThreadUtil.mm     # 挂起主线程回溯栈
│           │   ├── WCPowerConsumeStackCollector.mm  # CPU 高占用堆栈 + 调用树
│           │   └── WCLagStackTracePoolUtil.m  # 堆栈池 → 调用树
│           ├── Model/WCMatrixModel.mm    # WCAddressFrame 调用树节点
│           ├── Report/
│           │   ├── WCDumpInterface.mm         # 调 KSCrash 写报告
│           │   └── WCGetCallStackReportHandler.mm  # 上报 JSON 组装
│           └── File/                     # 文件读写、上报数据提供
└── KSCrash/                              # 内置 KSCrash：堆栈回溯、符号化、报告生成

matrix-iOS/Matrix/WCFPSMonitor/
├── Plugin/WCFPSMonitorPlugin.mm          # CADisplayLink 掉帧监控
├── Logger/WCFPSRecorder.mm               # 掉帧堆栈采样 + 调用树
└── Logger/WCFPSLogger.mm                 # FPS 采集线程
```

### 1.4 触发方式总览：谁是主动、谁是被动

读懂这套方案，一个关键问题是搞清楚**每个机制是怎么被触发的**——是「定时轮询」还是「事件/通知触发」。整张地图如下：

| 机制 | 触发方式 | 触发源 | 调用链（简化） |
| ---- | -------- | ------ | -------------- |
| RunLoop 心跳（3.1） | **事件回调（被动）** | RunLoop activity 变化 | activity 切换 → Observer 回调 → 更新 `g_bRun`/`g_tvRun` |
| 卡顿判定（3.2） | **定时轮询（主动）** | 检测线程 `while` 循环 | `threadProc` → `check()` → 读 `g_bRun`/`g_tvRun` |
| 持续采样（4.2） | **定时轮询（主动）** | 检测线程每轮末尾 | `threadProc` → `recordCurrentStack` → 挂起主线程回溯 |
| CPU 检测（5） | **定时轮询（主动）** | `check()` 内部 | `check()` → `getCPUUsageAndPowerConsumeStack` / `isCPUHighBlock` |
| 过滤（6） | **卡顿后调用（主动）** | 检测线程 | `check` 判卡顿 → `threadProc` 调 `needFilter` |
| FPS 帧检测（7.1） | **事件回调（被动）** | `CADisplayLink` | 每帧 → `onFrameCallback` |
| FPS 采样（7.3） | **定时轮询（主动）** | 独立 `fps_dumping_thread` | `thread_get_state` + FP 遍历 |
| dump（8.1） | **卡顿后调用（主动）** | 检测线程 | `dumpFileWithType` → `WCDumpInterface` → KSCrash |
| 上报（8.3） | **通知触发（被动）** | 进前台通知 | `DidBecomeActive` → 延迟 3s → `reportIssue` |

一句话总结：整套系统里**只有三个「被动」入口**——RunLoop Observer（打心跳）、CADisplayLink（测帧）、进前台通知（上报）；其余机制（判定、采样、CPU、过滤、dump）全部由**检测线程的定时轮询**串联驱动。理解了这张表，后面每一章都是在回答「这一格具体怎么做的」。

---

## 二、前置概念

> **宏观视角**：这一章是「地基」——后面所有机制都建立在 5 个概念之上。整体策略是先用生活化类比建立直觉，再落到具体源码接口。
> **本章结构**：2.1 RunLoop 与 Observer（平台机制）→ 2.2 卡顿两种本质（问题分类）→ 2.3 mach 线程（采集手段）→ 2.4 回溯与符号化（地址→函数名）→ 2.5 CADisplayLink（帧率）。

### 2.1 RunLoop 与 CFRunLoopObserver

**RunLoop 是 iOS 主线程的「事件循环 + 休眠唤醒」机制**。它让主线程「有活就干、没活就睡」：处理完一个事件后，如果没有新事件，就调 `mach_msg` 在内核里挂起，彻底不占 CPU；等触摸、定时器、网络回调来了，内核再把它唤醒。

RunLoop 每次循环会依次经过几个固定的状态（`CFRunLoopActivity`）：

```
Entry → BeforeTimers → BeforeSources → BeforeWaiting → AfterWaiting → BeforeTimers → ...
                        ↑ 干活               ↑ 睡觉          ↑ 醒来
```

- `BeforeTimers` / `BeforeSources`：准备处理定时器 / 输入源，**代表「要开始干活了」**。
- `BeforeWaiting`：处理完所有事件准备休眠，**代表「活干完了」**。
- `AfterWaiting`：从休眠中被唤醒，准备干活。

**CFRunLoopObserver 是挂在 RunLoop 上的「观察者」**，可以指定「在哪个 activity 状态切换时回调我」，并且有一个 `order` 优先级（越小越先被调用）。Matrix 就是在这里做文章的：挂两个 observer，一个在最前（`LONG_MIN`）标记「开始干活」，一个在最后（`LONG_MAX`）标记「干完了」。如果「开始干活」之后很久都没等到「干完了」，说明主线程卡住了。类比：**给主线程装了一个门铃**——进门（开始干活）按一下、出门（干完）按一下，看门狗发现「进去了 2 秒还没出来」，就报警。

### 2.2 卡顿的两种本质：卡住不动 vs CPU 打满

这是理解 iOS 卡顿监控设计的关键。用户感受到的「卡顿」其实有两种截然不同的成因：

| 类型       | 成因                                   | 表现                       | 检测手段                     |
| ---------- | -------------------------------------- | -------------------------- | ---------------------------- |
| 主线程卡住 | 主线程执行了耗时操作（大循环、同步 IO、死锁） | 主线程长时间不响应           | RunLoop 看门狗（心跳超时）     |
| CPU 被打满 | 某个后台线程疯狂占用 CPU，挤占主线程调度 | 主线程「能跑但很慢」，整体掉帧 | CPU 占用检测 + 高占用线程堆栈 |

第一种卡顿，主线程的 RunLoop 会停在某个 activity 上不动，看门狗能抓到。第二种卡顿，主线程 RunLoop 本身没「卡住」，只是被抢占、跑得慢，所以**还需要一套独立的 CPU 检测**。Matrix iOS 同时做了这两套（第三章和第五章），这是它和很多「只做 RunLoop 卡顿」的第三方库（如早期的卡顿检测 demo）的区别。

### 2.3 mach 线程与 task_threads

iOS 上「拿到另一个线程的调用栈」靠的是 **Mach 内核接口**。Mach 是 iOS/macOS 的微内核，线程在内核里就是一个 `thread_t`（mach port）。

```objc
// WCGetMainThreadUtil.mm —— 核心三件套
const task_t thisTask = mach_task_self();          // 拿到当前进程（task）
thread_act_array_t threads;
mach_msg_type_number_t thread_count;
task_threads(thisTask, &threads, &thread_count);   // 枚举进程内所有线程

thread_t mainThread = threads[0];                   // threads[0] 就是主线程
thread_suspend(mainThread);                          // ① 挂起主线程
kssc_backtraceCurrentThread(mainThread, buffer, n);  // ② 回溯它的调用栈
thread_resume(mainThread);                           // ③ 恢复主线程
```

要点：

- `task_threads` 返回的 `threads[0]` 就是主线程（Mach 保证主线程是第一个创建的线程）。
- **回溯栈前必须先 `thread_suspend` 挂起目标线程**，否则边跑边读栈会拿到错乱的数据；读完后必须 `thread_resume`，否则线程被永久冻结。
- 挂起主线程是有代价的（会短暂打断主线程执行），所以 Matrix **每隔 50ms 才采样一次**，而不是连续采集。

类比：Mach 提供的是「进程内窥镜」——你能看到这个进程里有哪些线程，把某个线程「定住」，然后拍一张它此刻调用栈的「快照」。

### 2.4 堆栈回溯与符号化

采回来的是一串**裸地址**（`uintptr_t`，如 `0x104a3b2c0`），人类看不懂，需要两步：

1. **回溯（backtrace）**：KSCrash 提供的 `kssc_backtraceCurrentThread`，从当前线程的栈帧指针（FP）一路往上找返回地址，得到一串调用者地址。这是纯内存遍历，不需要符号表。
2. **符号化（symbolicate）**：把地址翻译成「函数名」。Matrix 在运行时用 `dladdr` 查动态符号：

```objc
// WCMatrixModel.mm —— WCAddressFrame::symbolicate
Dl_info symbolsBuffer;
if (ksdl_dladdr_use_cache(CALL_INSTRUCTION_FROM_RETURN_ADDRESS(self.address), &symbolsBuffer)) {
    m_symbolName = symbolsBuffer.dli_sname;   // 拿到函数名
}
```

注意 `CALL_INSTRUCTION_FROM_RETURN_ADDRESS`：回溯拿到的地址是「返回地址」，要往前减一点才是「调用指令地址」，否则 `dladdr` 可能定位到下一行。符号化只对「导出的、未被 strip 的符号」有效；系统框架符号能解析，App 自己的符号需要二进制没被符号裁剪。

### 2.5 CADisplayLink 与帧率

`CADisplayLink` 是和屏幕刷新率同步的定时器，每刷新一帧就回调一次（60Hz 屏约 16.67ms 一次）。因此**两次回调的间隔就约等于一帧的时长**：

- 间隔 ≈ 16.67ms → 正常 60fps；
- 间隔 = 40ms → 掉到 25fps，说明中间有帧被丢弃。

Matrix 的 FPS 监控就靠这个：`CADisplayLink` 回调里算 `diff = now - lastTime`，超过 `maxFrameInterval`（默认 40ms，即低于 25fps）就算一次掉帧。它不追求「每秒精确多少帧」，而是抓「连续掉帧累计了多久」，因为掉帧的**累计时长**才最能反映用户感知的卡顿。

---

## 三、核心机制：RunLoop 看门狗

> **宏观视角**：这一章回答卡顿监控的第一个问题——「**主线程卡没卡**」。整体策略是「主线程被动打点 + 子线程主动判定」两条线并行，靠全局变量 `g_bRun` / `g_tvRun` 通信。
> **触发方式**：心跳 = 事件回调（RunLoop activity 变化被动触发）；判定 = 定时轮询（检测线程 `while` 循环主动查）。
> **本章结构**：3.1 双 Observer 心跳（怎么打点）→ 3.2 检测线程与 check（怎么判定）→ 3.3 启动期特判 → 3.4 敏感卡顿检测（250ms 轻量档）。

这是 iOS 卡顿监控的**灵魂**。整体分两部分：主线程挂 Observer 打「心跳」，子线程定时看「心跳是否超时」。

**两条线的调用链**：这个机制是「主线程被动打点」和「子线程主动判定」两条线的配合，二者**没有直接函数调用关系**，只通过全局变量 `g_bRun` / `g_tvRun` 通信：

```
线一（主线程，被动）：RunLoop activity 变化 → CFRunLoop 自动回调 Observer
        → myRunLoopBeginCallback / myRunLoopEndCallback → 写 g_bRun / g_tvRun

线二（检测线程，主动）：start() → addMonitorThread() → threadProc() while 循环
        → check() → 读 g_bRun / g_tvRun → 判超时
```

注意 `g_bRun` / `g_tvRun` 是普通 C 全局变量（非锁保护的共享内存），主线程写、检测线程读，靠「写是单次赋值、读是单次快照」的约定避免加锁开销——这也解释了为什么 `check()` 里要先把它们拷进 `tmp_g_bRun` / `tmp_g_tvRun` 局部变量再判断，而不是边读边判。

![RunLoop 卡顿检测](images/matrix-ios-runloop-watchdog.png)

### 3.1 双 Observer 心跳

`WCBlockMonitorMgr` 在 `addRunLoopObserver` 里往主线程 RunLoop 挂 observer。源码里其实是 **4 个 observer、两组**——普通运行态一组，启动态一组：

```objc
// WCBlockMonitorMgr.mm —— addRunLoopObserver
CFRunLoopObserverContext context = { 0, (__bridge void *)self, NULL, NULL, NULL };

// 第一组：普通模式（kCFRunLoopCommonModes）
CFRunLoopObserverRef beginObserver = CFRunLoopObserverCreate(
    kCFAllocatorDefault, kCFRunLoopAllActivities, YES, LONG_MIN, &myRunLoopBeginCallback, &context);
CFRunLoopObserverRef endObserver = CFRunLoopObserverCreate(
    kCFAllocatorDefault, kCFRunLoopAllActivities, YES, LONG_MAX, &myRunLoopEndCallback, &context);
CFRunLoopRef runloop = [[NSRunLoop currentRunLoop] getCFRunLoop];
CFRunLoopAddObserver(runloop, beginObserver, kCFRunLoopCommonModes);
CFRunLoopAddObserver(runloop, endObserver, kCFRunLoopCommonModes);

// 第二组：启动模式（UIInitializationRunLoopMode），额外维护 g_bLaunchOver 标志
m_initializationBeginRunloopObserver = CFRunLoopObserverCreate(
    kCFAllocatorDefault, kCFRunLoopAllActivities, YES, LONG_MIN, &myInitializetionRunLoopBeginCallback, &context);
m_initializationEndRunloopObserver = CFRunLoopObserverCreate(
    kCFAllocatorDefault, kCFRunLoopAllActivities, YES, LONG_MAX, &myInitializetionRunLoopEndCallback, &context);
CFRunLoopAddObserver(runloop, m_initializationBeginRunloopObserver, (CFRunLoopMode)@"UIInitializationRunLoopMode");
CFRunLoopAddObserver(runloop, m_initializationEndRunloopObserver, (CFRunLoopMode)@"UIInitializationRunLoopMode");
```

要点：

- **`LONG_MIN` / `LONG_MAX`**：CFRunLoop 在每次 activity 切换时按 `order` 从小到大回调 observer，所以 `LONG_MIN` 的「begin」最先执行、`LONG_MAX` 的「end」最后执行，恰好把「主线程在干嘛」夹在中间。
- **`kCFRunLoopAllActivities`**：监听所有 activity 变化，具体到哪个状态由回调里的 `switch (activity)` 自己区分。
- **`CFRetain` 保持**：observer 创建后源码里还做了 `CFRetain`，防止被提前释放（`dealloc` 时再 `CFRelease`）。
- **两个 Mode 分开**：`kCFRunLoopCommonModes` 覆盖日常运行态，`UIInitializationRunLoopMode` 只在 App 启动初期生效——启动阶段的 RunLoop 不在 CommonModes 里，所以要单独挂一组。

两个回调各自维护一组**全局变量**（`g_bRun`、`g_tvRun`），它们就是主线程与检测线程之间共享的「心跳信号」：

```objc
// 开始干活（BeforeTimers / BeforeSources / AfterWaiting）
void myRunLoopBeginCallback(...) {
    switch (activity) {
        case kCFRunLoopEntry:
            g_bRun = YES;
            break;
        case kCFRunLoopBeforeTimers:
        case kCFRunLoopBeforeSources:
        case kCFRunLoopAfterWaiting:
            if (g_bRun == NO) {           // 从「睡觉」醒来，记录开始时间
                gettimeofday(&g_tvRun, NULL);
            }
            g_bRun = YES;
            break;
    }
}

// 干完了（BeforeWaiting / Exit）
void myRunLoopEndCallback(...) {
    switch (activity) {
        case kCFRunLoopBeforeWaiting:
            gettimeofday(&g_tvRun, NULL); // 记录结束时间
            g_bRun = NO;                   // 活干完了
            break;
        case kCFRunLoopExit:
            g_bRun = NO;
            break;
    }
}
```

**信号语义**：

| 变量        | 含义                                   |
| ----------- | -------------------------------------- |
| `g_bRun`    | 主线程此刻是否处于「干活」状态         |
| `g_tvRun`   | 最近一次「开始/结束干活」的时间戳      |

一个 RunLoop 循环的正常轨迹是：`BeforeTimers`（`g_bRun=YES`）→ `BeforeWaiting`（`g_bRun=NO`）→ 休眠 → `AfterWaiting`（`g_bRun=YES`）…… 所以 `g_bRun` 在「干活」和「睡觉」之间来回翻转。**如果主线程卡在一个耗时方法里，就会一直停在 `g_bRun=YES` 不回翻**，这正是看门狗要抓的信号。

> 补充一个细节：`begin` 回调里是 `if (g_bRun == NO)` 才更新时间戳，避免主线程在处理多个 Source 期间反复覆盖 `g_tvRun`；而 `end` 回调是无条件更新时间。这样 `g_tvRun` 始终是「最近一次状态翻转」的时间，检测线程用它做超时基准。

### 3.2 检测线程与 check()

`WCBlockMonitorMgr` 在 `start` 时另起一个**检测子线程**（`m_monitorThread`），跑一个 `while(YES)` 循环。完整源码：

```objc
- (void)threadProc {
    if (m_firstSleepTime) {                    // 启动先睡 5s，等 App 稳定
        sleep(m_firstSleepTime);
        m_firstSleepTime = 0;
    }
    m_stackHandler = [[WCFilterStackHandler alloc] init];
    set_curr_thread_ignore_logging(true);      // 检测线程自身不参与日志采样

    while (YES) {
        @autoreleasepool {
            EDumpType dumpType = [self check];                       // ① 判定
            if (m_bStop) break;
            [_delegate onBlockMonitor:self enterNextCheckWithDumpType:dumpType];  // ② 通知上层

            if (dumpType != EDumpType_Unlag) {                       // ③ 卡顿了
                if (dumpType == EDumpType_MainThreadBlock ||
                    dumpType == EDumpType_BackgroundMainThreadBlock) {
                    EFilterType filterType = [self needFilter];      // 过滤（第六章）
                    if (filterType == EFilterType_None) {
                        if (g_MainThreadHandle) {                    // ④ 先取最耗时栈再 dump
                            g_PointMainThreadProfile = [m_pointMainThreadHandler getStackProfile];
                            g_PointMainThreadArray = [m_pointMainThreadHandler getPointStackCursor];
                            g_PointMainThreadRepeatCountArray = [m_pointMainThreadHandler getPointStackRepeatCount];
                            m_potenHandledLagFile = [self dumpFileWithType:dumpType];
                            // dump 完释放 point stack 内存（KSStackCursor + backtrace + profile）
                        } else {
                            m_potenHandledLagFile = [self dumpFileWithType:dumpType];  // 未开采样，直接 dump
                        }
                    } else {
                        [_delegate onBlockMonitor:self dumpType:dumpType filter:filterType];  // 被过滤，不上报
                    }
                } else if (dumpType == EDumpType_CPUBlock) {         // ⑤ CPU 卡顿
                    g_PointCPUHighThreadArray = [m_powerConsumeStackCollector getCPUStackCursor];
                    g_PointCpuHighThreadCount = [m_powerConsumeStackCollector getCurrentCpuHighStackNumber];
                    g_PointCpuHighThreadValueArray = [m_powerConsumeStackCollector getCpuHighThreadValueArray];
                    m_potenHandledLagFile = [self dumpFileWithType:dumpType];
                    [self freeCpuHighThreadArray];                   // dump 完释放
                } else {
                    m_potenHandledLagFile = [self dumpFileWithType:dumpType];  // 其他类型
                }
            } else {
                [self resetStatus];                                   // ⑥ 没卡，复位状态
            }

            [self recordCurrentStack];                                // ⑦ 记录一轮堆栈（第四章）
            if (m_bStop) break;
        }
    }
}
```

这个主循环把整个卡顿监控串了起来，几个关键点：

- **三种 dump 分支**：主线程卡顿（走 `needFilter` + point stack）、CPU 卡顿（取 CPU 高占用线程栈）、其他类型（直接 dump）。
- **point stack 的生命周期**：`g_PointMainThreadArray` 是全局变量，dump 前赋值给 KSCrash 用，dump 后手动 `free`（连同 `KSStackCursor_Backtrace_Context` 里的 `backtrace` 和 profile），防止内存泄漏。
- **`resetStatus`**：没卡顿时复位 `m_nIntervalTime`（退火间隔）、清空上一轮栈记录，并在阈值被动态调整后重建采样队列。
- **`set_curr_thread_ignore_logging(true)`**：让检测线程自己不被当成「被监控的普通线程」采样，避免自举。

检测线程由 `addMonitorThread` 启动，但真正装配整套监控的是 `start()`：

```objc
- (void)start {
    if (!m_bStop) return;
    g_MainThreadHandle = [_monitorConfigHandler getMainThreadHandle];       // 是否开持续采样
    g_MainThreadProfile = [_monitorConfigHandler getMainThreadProfile];     // 是否开聚类 profile
    [self setRunloopThreshold:[_monitorConfigHandler getRunloopTimeOut] isFirstTime:YES];  // 阈值（默认 2s）
    [self setCPUUsagePercent:[_monitorConfigHandler getCPUUsagePercent]];   // CPU 阈值
    [self setPerStackInterval:[_monitorConfigHandler getPerStackInterval]]; // 采样间隔 50ms

    m_nIntervalTime = g_CheckPeriodTime;      // 检查间隔（默认 1s）
    m_nLastTimeInterval = m_nIntervalTime;    // 退火算法用的「上一轮间隔」
    m_firstSleepTime = 5;                     // 检测线程先睡 5s

    // 循环队列容量 = 检查周期 / 采样间隔（默认 1s / 50ms = 20）
    g_MainThreadCount = g_CheckPeriodTime / g_PerStackInterval;
    m_pointMainThreadHandler = [[WCMainThreadHandler alloc] initWithCycleArrayCount:g_MainThreadCount];
    g_StackMaxCount = [m_pointMainThreadHandler getStackMaxCount];  // 单条栈最多 100 个地址

    m_cpuHandler = [[WCCPUHandler alloc] initWithCPULimit:[_monitorConfigHandler getPowerConsumeCPULimit]];
    if ([_monitorConfigHandler getShouldGetPowerConsumeStack]) {
        m_powerConsumeStackCollector = [[WCPowerConsumeStackCollector alloc] initWithCPULimit:...];
        m_powerConsumeStackCollector.delegate = self;
    }
    // ... 注册前后台 / thermal / willTerminate 通知，atexit(exitCallBack)

    [self addRunLoopObserver];   // 挂 Observer（3.1）
    [self addMonitorThread];     // 起检测线程
}
```

要点：

- **循环队列容量 `g_MainThreadCount` 不是写死的**，而是由「检查周期 ÷ 采样间隔」推导（默认 `1s / 50ms = 20`），保证一轮检查恰好填满队列。
- **`m_nIntervalTime` 是「检查间隔」**，初始 = `g_CheckPeriodTime`，但会随退火算法动态翻倍（见第六章），它反过来决定「每轮采几组栈」。
- 各种通知注册（前后台、thermal、willTerminate）让监控能感知 App 状态，`atexit(exitCallBack)` 保证进程退出时停掉监控线程，避免残留。

判定逻辑在 `check()` 里，第一步就是看心跳：

```objc
- (EDumpType)check {
    // 0. suspend 防误报：如果 App 在「开始干活」之后又被系统挂起（退后台 suspend），
    //    说明这段「超时」其实混入了 App 被挂起的时长，不是真正的卡顿，直接过滤
    struct timeval tmp_g_tvSuspend = g_tvSuspend;
    if (__timercmp(&tmp_g_tvSuspend, &tmp_g_tvRun, >)) {
        return EDumpType_Unlag;
    }

    // 1. runloop 超时
    BOOL tmp_g_bRun = g_bRun;
    struct timeval tmp_g_tvRun = g_tvRun;
    struct timeval tvCur;
    gettimeofday(&tvCur, NULL);
    unsigned long long diff = [WCBlockMonitorMgr diffTime:&tmp_g_tvRun endTime:&tvCur];

    if (tmp_g_bRun && tmp_g_tvRun.tv_sec && tmp_g_tvRun.tv_usec
        && __timercmp(&tmp_g_tvRun, &tvCur, <) && diff > g_RunLoopTimeOut) {
        m_blockDiffTime = diff;
        if (m_currentState == UIApplicationStateBackground) {
            return EDumpType_BackgroundMainThreadBlock;   // 后台卡顿
        }
        return EDumpType_MainThreadBlock;                 // 前台卡顿
    }
    // 2. cpu usage 检测（第五章）
    // 3~4. 打印内存 / CPU 频率
    return EDumpType_Unlag;                               // 没卡
}
```

> **`g_tvSuspend` 防误报机制**：App 退后台时系统会 `handleSuspend` 记录 `g_tvSuspend`。如果一次「卡顿」的起点 `g_tvRun` 早于挂起时刻 `g_tvSuspend`，说明这段时间里 App 其实被系统挂起了（比如退后台），主线程根本没在跑，却被算成了「卡了 2 秒」——这是误报。所以 `check()` 第一步就把它过滤掉。这是看门狗方案里很容易被忽略、但线上很重要的一层防御。

判定条件拆开看：

| 条件                            | 作用                                         |
| ------------------------------- | -------------------------------------------- |
| `tmp_g_bRun == YES`             | 主线程还在「干活」状态，没回翻到「睡觉」      |
| `tmp_g_tvRun.tv_sec && tv_usec` | 时间戳有效（防止未初始化）                    |
| `tmp_g_tvRun < tvCur`           | 时间没倒流（防御）                            |
| `diff > g_RunLoopTimeOut`       | **超时**（默认 `g_RunLoopTimeOut = 2s`）      |

满足全部条件，判定卡顿，并根据当前前台/后台状态返回对应的 `EDumpType`。

**为什么说这是「看门狗（watchdog）」，不是「精确计时」**：它只能回答「主线程卡了超过 2 秒」这个二值问题，无法直接告诉你「卡在哪个方法、耗时多少毫秒」。要回答后者，还得靠第四章的「持续采样」。

### 3.3 启动阶段卡顿

启动阶段（`main` 之前到首屏渲染）主线程跑的是 `UIInitializationRunLoopMode`，不在常见的 `kCFRunLoopCommonModes` 里，所以 Matrix 额外挂了**一组专门监听这个 Mode 的 observer**：

```objc
CFRunLoopAddObserver(runloop, m_initializationBeginRunloopObserver,
                     (CFRunLoopMode) @"UIInitializationRunLoopMode");
```

这组 observer 的回调里会额外维护 `g_bLaunchOver`（启动是否结束）标志，完整源码：

```objc
// 启动模式 begin 回调
void myInitializetionRunLoopBeginCallback(CFRunLoopObserverRef observer, CFRunLoopActivity activity, void *info) {
    switch (activity) {
        case kCFRunLoopEntry:
            g_bRun = YES;
            g_bLaunchOver = NO;           // 进入启动态 RunLoop，标记启动未结束
            break;
        case kCFRunLoopBeforeTimers:
        case kCFRunLoopBeforeSources:
        case kCFRunLoopAfterWaiting:
            gettimeofday(&g_tvRun, NULL); // 无条件记录（见下方说明）
            g_bRun = YES;
            g_bLaunchOver = NO;
            break;
    }
}
// 启动模式 end 回调
void myInitializetionRunLoopEndCallback(...) {
    switch (activity) {
        case kCFRunLoopBeforeWaiting:
        case kCFRunLoopExit:
            g_bRun = NO;
            g_bLaunchOver = YES;          // 启动态 RunLoop 休眠/退出，标记启动结束
            break;
    }
}
```

注意一个和普通模式（3.1）的差异：启动模式的 `begin` 回调是**无条件** `gettimeofday(&g_tvRun)`，而普通模式是 `if (g_bRun == NO)` 才记录。原因是启动阶段主线程会在多个 activity 之间快速切换，每一段都要精确计时，不能用「只在醒来时记一次」的惰性策略。

这样 `dumpFileWithType` 在写文件时就能区分：启动还没结束（`g_bLaunchOver == NO`）时的卡顿，dump 类型改写为 `EDumpType_LaunchBlock`：

```objc
if (g_bLaunchOver) {
    dumpFileName = [WCDumpInterface dumpReportWithReportType:dumpType ...];
} else {
    dumpFileName = [WCDumpInterface dumpReportWithReportType:EDumpType_LaunchBlock ...];
    // 同时把启动卡顿文件名记录到本地，等启动结束后清理
}
```

启动卡顿单独成型的意义：**启动期的卡顿往往不是「某个方法慢」，而是「初始化项太多」**，需要单独的归类和统计维度。

### 3.4 敏感卡顿检测

默认的看门狗阈值是 2s，只能抓到「明显卡死」。对于「掉帧级别的轻微卡顿」（比如 300ms 的一次抖动），2s 的阈值是抓不到的。Matrix 提供了 `bSensitiveRunloopHangDetection`（默认关闭）来补这个盲区：

```objc
// 在 end 回调里，主线程即将休眠前同步检查
case kCFRunLoopBeforeWaiting:
    if (g_bSensitiveRunloopHangDetection && g_bRun) {
        [WCBlockMonitorMgr checkRunloopDuration];
    }
    gettimeofday(&g_tvRun, NULL);
    g_bRun = NO;
    break;
```

`checkRunloopDuration` 直接在**主线程**上算 `now - g_tvRun`，超过 Apple HangTracer 的 250ms 阈值（且小于 60s）就异步上报：

```objc
+ (void)checkRunloopDuration {
    unsigned long long duration = [WCBlockMonitorMgr diffTime:&g_tvRun endTime:&tvCur];
    if ((duration > 250 * BM_MicroFormat_MillSecond) && (duration < 60 * BM_MicroFormat_Second)) {
        dispatch_async(dispatch_get_global_queue(...), ^{
            [delegate onBlockMonitor:blockMonitorMgr runloopHangDetected:duration];
        });
    }
}
```

要点：这个检查跑在**主线程**，所以只能「检测到」但不能「在主线程里回溯主线程的栈」（那会死锁），它只是轻量地把「卡顿了多久」报出去，由上层决定是否再做进一步处理。这是「轻量实时卡顿上报」和「2s 重卡顿 dump」两个档位的配合。

---

## 四、持续采样：还原「最耗时堆栈」

> **宏观视角**：这一章回答第二个问题——「**卡在哪**」。整体策略是「不等到卡顿才抓栈，而是平时每 50ms 持续采样，卡顿时取重复次数最多的栈」，用空间换归因精度。
> **触发方式**：定时轮询——检测线程每轮循环末尾主动调用 `recordCurrentStack`，`check` 判定在前、采样在后。
> **本章结构**：4.1 为什么瞬间栈不够 → 4.2 循环队列采样 → 4.3 point stack（最热点）→ 4.4 call tree（全景）→ 4.5 性能开销。

RunLoop 看门狗解决了「**有没有卡**」，但没解决「**卡在哪**」。这一章是 Matrix iOS 卡顿监控的**第二根支柱**，也是它区别于「只 dump 一份栈」的关键。

**触发链路（谁调谁）**：采样没有独立定时器，它挂在检测线程主循环的**末尾**，和 `check()` 在同一条线程里**串行**执行——`check()` 判定在前、`recordCurrentStack` 采样在后，没有 CADisplayLink、没有通知驱动：

```
检测线程 threadProc() while 循环
        → check()（先判卡顿，见第三章）
        → recordCurrentStack()（每轮末尾，主动采样）
                → WCGetMainThreadUtil getCurrentMainThreadStack（挂起主线程回溯）
                → WCMainThreadHandler addThreadStack（写入循环队列）
```

关键理解：采样的「动力源」就是检测线程这个 `while` 循环本身——它每跑完一圈判定，就顺手采一批栈；如果这轮判定出卡顿，队列里已经攒好的历史栈立刻能拿来归因。所以采样和「有没有卡顿」无关，**平时就在默默采**。

### 4.1 为什么只 dump 瞬间栈不够

一个朴素的做法是：检测到卡顿后，挂起主线程，回溯一份当前栈，dump 出来。但问题在于——**卡顿不是「停在某一个方法」**。2 秒的卡顿期间，主线程可能依次执行了 A、B、C、D 四个方法，等看门狗报警时，它可能恰好卡在 D 上，你 dump 到的只是 D，而真正耗时 1.5 秒的 A 早就不在栈上了。

Matrix 的解法是「**提前持续采样**」：不等到卡顿发生才去回溯，而是**平时就每隔 50ms 悄悄采一份主线程栈，存进一个循环队列**。卡顿发生时，直接从这个队列里挑出「出现次数最多」的栈——那就是卡顿期间主线程「最常停靠」的地方，等价于「耗时最长」的栈。

### 4.2 循环队列采样

![持续采样与最耗时堆栈](images/matrix-ios-sampling.png)

采样发生在检测线程的 `recordCurrentStack`，由配置 `bMainThreadHandle`（默认关闭）控制：

```objc
- (void)recordCurrentStack {
    // nTotalCnt：这一轮要采几「组」栈。m_nIntervalTime 是退火后的检查间隔，
    // g_CheckPeriodTime 是一组的时长，所以间隔被退火翻倍时，采的组数也翻倍
    unsigned long nTotalCnt = m_nIntervalTime / g_CheckPeriodTime;
    for (int nCnt = 0; nCnt < nTotalCnt && !m_bStop; nCnt++) {
        gettimeofday(&m_recordStackTime, NULL);
        if (g_MainThreadHandle) {
            int intervalCount = g_CheckPeriodTime / g_PerStackInterval; // 1s/50ms = 20 次
            for (int index = 0; index < intervalCount && !m_bStop; index++) {
                usleep(g_PerStackInterval);                    // 睡 50ms
                size_t stackBytes = sizeof(uintptr_t) * g_StackMaxCount;
                uintptr_t *stackArray = (uintptr_t *)malloc(stackBytes);
                memset(stackArray, 0, stackBytes);
                __block size_t nSum = 0;
                [WCGetMainThreadUtil getCurrentMainThreadStack:^(NSUInteger pc) {
                    stackArray[nSum] = (uintptr_t)pc; nSum++;
                } withMaxEntries:g_StackMaxCount withThreadCount:g_CurrentThreadCount];
                [m_pointMainThreadHandler addThreadStack:stackArray andStackCount:nSum];
            }
        } else {
            usleep(g_CheckPeriodTime);     // 没开采样，纯空转一组的时间
        }

        // 关键防御：这一组采样是否跨过了「App 被挂起」的时段
        struct timeval tvCur;
        gettimeofday(&tvCur, NULL);
        unsigned long long diff = [WCBlockMonitorMgr diffTime:&m_recordStackTime endTime:&tvCur];
        if (diff > DETECTION_THREAD_JUDGE_SUSPEND_THRESHOLD) {  // 10s
            gettimeofday(&g_tvRun, NULL);   // 重置心跳时间，避免误报
            MatrixInfo(@"running after suspend, diff %llu", diff);
            return;
        }
    }
}
```

每一轮「检查周期」（`g_CheckPeriodTime`，默认 1s）内，每隔 `g_PerStackInterval`（默认 50ms）采一次，共 `1s / 50ms = 20` 次。采样靠 `WCGetMainThreadUtil` 的三件套（`task_threads` → `thread_suspend` → `backtrace` → `thread_resume`），把主线程此刻的调用栈存成 `uintptr_t` 数组。

两处值得注意的源码细节：

1. **`nTotalCnt = m_nIntervalTime / g_CheckPeriodTime`**：退火算法（第六章）把 `m_nIntervalTime` 翻倍后，这里采的组数也会翻倍。也就是说「检查间隔拉长」和「采样总量」是绑定的——间隔越长，攒的栈越多，归因越准，代价也越大。
2. **`DETECTION_THREAD_JUDGE_SUSPEND_THRESHOLD`（10s）挂起判断**：正常采一组只要 1s，如果实测耗时超过 10s，说明检测线程自己在这期间被系统挂起过（App 退后台 suspend）。这时攒下的栈和心跳时间戳都不可信，所以直接重置 `g_tvRun` 并 `return`，避免把「挂起时长」误判成「卡顿时长」。这是和 `check()` 里 `g_tvSuspend` 过滤（3.2）配套的又一重防误报。

采到的栈交给 `WCMainThreadHandler` 的**循环队列**：

```objc
- (void)addThreadStack:(uintptr_t *)stackArray andStackCount:(size_t)stackCount {
    pthread_mutex_lock(&m_threadLock);
    m_mainThreadStackCycleArray[m_tailPoint] = stackArray;  // 存入当前位置
    m_mainThreadStackCount[m_tailPoint] = stackCount;

    // 记录「栈顶地址连续重复次数」，用于找出最耗时栈
    uintptr_t lastTopStack = m_mainThreadStackCycleArray[lastTailPoint][0];
    uintptr_t currentTopStackAddr = stackArray[0];
    if (lastTopStack == currentTopStackAddr) {
        m_topStackAddressRepeatArray[m_tailPoint] = lastRepeatCount + 1;
    } else {
        m_topStackAddressRepeatArray[m_tailPoint] = 0;
    }
    m_tailPoint = (m_tailPoint + 1) % m_cycleArrayCount;     // 环形前进
}
```

队列容量 `g_MainThreadCount = g_CheckPeriodTime / g_PerStackInterval`（默认 20）。除栈数组外，还额外维护了一个 `m_topStackAddressRepeatArray`，记录「当前这份栈的栈顶地址，和上一份栈顶地址连续相同的次数」——这是后面挑「最耗时栈」的依据。

### 4.3 point stack：最耗时栈

卡顿发生时（`needFilter` 返回 `EFilterType_None`），检测线程调 `getPointStackCursor` 从循环队列里挑出「**最耗时的一份栈**」：

```objc
- (KSStackCursor *)getPointStackCursor {
    // ① 找出「栈顶重复次数最多」的那份栈的索引
    size_t maxValue = 0;
    for (int i = 0; i < m_cycleArrayCount; i++) {
        if (m_topStackAddressRepeatArray[i] >= maxValue) {
            maxValue = m_topStackAddressRepeatArray[i];
            trueStack = YES;
        }
    }
    // ② 取最后一份达到 maxValue 的栈（时间上最靠后）
    size_t currentIndex = (m_tailPoint + m_cycleArrayCount - 1) % m_cycleArrayCount;
    for (int i = 0; i < m_cycleArrayCount; i++) {
        int trueIndex = (m_tailPoint + m_cycleArrayCount - i - 1) % m_cycleArrayCount;
        if (m_topStackAddressRepeatArray[trueIndex] == maxValue) {
            currentIndex = trueIndex;
            break;
        }
    }
    // ③ 算出这份栈里每个地址在整轮采样中「出现过的总次数」，作为权重
    for (size_t i = 0; i < stackCount; i++) {
        for (innerIndex...) for (idx...) {
            if (stack[currentIndex][i] == stack[innerIndex][idx]) {
                m_mainThreadStackRepeatCountArray[i] += 1;
            }
        }
    }
    // ④ 包装成 KSStackCursor 返回，供 KSCrash 符号化写入报告
    kssc_initWithBacktrace(pointCursor, pointThreadStack, stackCount, 0);
}
```

「栈顶地址重复次数最多」的含义：如果主线程卡在一个耗时循环里，连续多次采样（每 50ms 一次）都会采到同一个栈顶（比如 `-[Foo doHeavyWork]`），那么这个栈顶地址的重复次数就会很高。**重复次数越高，说明主线程停在这里的时间越长**。Matrix 把这份「重复次数最多」的栈称为 **point stack（指向性栈 / 最耗时栈）**，它就是要写进报告的核心证据。

同时还会算出这份栈里**每一个地址的重复计数**（`m_mainThreadStackRepeatCountArray`），作为每个栈帧的「采样命中次数」，方便定位「这条调用链上到底是哪一层最热」。

### 4.4 call tree：聚类 profile

`point stack` 只给了一条「最热的链」，但有时候用户想知道「整个卡顿期间主线程的调用分布全景」。配置 `bMainThreadProfile`（默认关闭）开启后，`getStackProfile` 会把循环队列里的**所有 20 份栈合并成一颗调用树**：

```objc
- (char *)getStackProfile {
    NSArray *callTree = [WCLagStackTracePoolUtil makeCallTreeWithStackCyclePool:
                         m_mainThreadStackCycleArray stackCount:m_mainThreadStackCount
                         maxStackTraceCount:m_cycleArrayCount];
    NSData *callTreeData = [WCGetCallStackReportHandler getReportJsonDataWithLagProfileStack:callTree];
    ...
}
```

调用树的生成逻辑和「CPU 高占用堆栈」复用同一套 `WCAddressFrame` 树结构（见 5.3）。它的价值在于：**point stack 告诉你「最热的点」，call tree 告诉你「整体分布」**，两者配合，既能快速定位，又能看清全貌。

### 4.5 性能开销：50ms 采样贵不贵？

「每 50ms 挂起一次主线程」，直觉上很吓人——监控卡顿的工具会不会自己造成卡顿？答案是：**有开销，但三个设计让它可接受**。

**第一，默认是关的。** `bMainThreadHandle` 默认 `NO`，默认情况下 Matrix iOS 根本不做持续采样，只做「2s 看门狗 + 卡顿发生后一次性 dump」。只有明确需要「方法级归因」时才手动打开，所以对没开这个开关的 App，这个问题根本不存在。

**第二，纯 CPU 开销很小。** 一次采样拆成四步：

| 步骤 | 操作 | 量级 |
| ---- | ---- | ---- |
| `task_threads` | 枚举所有线程 | 几十微秒（内核往返） |
| `thread_suspend` | 挂起主线程 | 几微秒（内核调用） |
| `kssc_backtraceCurrentThread` | 遍历栈帧 | 微秒级（纯内存读） |
| `thread_resume` | 恢复主线程 | 几微秒 |

一次合计约几十到一百微秒；50ms 一次 = 每秒 20 次，合计每秒约 1~2ms，占 1 秒的 **0.1%~0.2%**。从 CPU 占用看几乎可忽略。

**第三，真正的代价不是 CPU，是「打断主线程」。** 挂起主线程会暂停它正在做的事。如果主线程此刻正在 commit 一帧 UI、跑动画，被打断几十微秒可能让它错过 VSync，造成一次掉帧抖动——这才是持续采样的核心顾虑。所以 Matrix 做了几个取舍：

- **50ms 是经验权衡值**：太密（10ms）抖动明显，太疏（500ms）会漏掉短耗时方法；
- **退火算法兜底**：连续同栈时采样间隔翻倍（见第六章），进一步压低开销；
- **只在子线程采**：挂起/回溯全程在检测线程做，不额外占用主线程时间片。

三种方案横向对比：

| 方案 | 运行时开销 | 归因能力 |
| ---- | ---------- | -------- |
| 一次性 dump（多数第三方库） | 几乎为零 | 只能拿卡顿瞬间栈，可能不是真凶 |
| Matrix 持续采样 | 低频、可控、默认关 | 还原「最耗时栈」 |
| Android 编译期插桩 | 每方法几指令，极低 | 精确到方法+耗时 |

一句话总结：iOS 的 50ms 挂起采样，是「**用可控、且默认关闭的开销，换更准的归因**」。对滚动、动画这类流畅度敏感的场景要慎开，普通场景开启后影响也很小。

> **易错点提醒**：很多用 Matrix iOS 的人发现「只报卡顿、看不到方法」，其实就是没开 `bMainThreadHandle`——为了省这点开销，默认只给了「是否卡顿」，把「卡在哪」留给了需要的人手动开启。

---

## 五、CPU 高占用检测

> **宏观视角**：这一章回答第三个问题——「**是谁把机器拖慢的**」。整体策略是「枚举线程查 CPU 电表，超阈值才回溯堆栈」，分瞬时（CPUBlock）和累计（PowerConsume）两档。
> **触发方式**：定时轮询——由检测线程 `check()` 每轮主动读 CPU，超阈值才回溯堆栈（**不是监听通知**，通知只维护前后台标志）。
> **本章结构**：5.1 两种 CPU 判定 → 5.2 高占用线程堆栈采集 → 5.3 耗电堆栈与调用树。

**触发链路（完整调用链）**：CPU 检测不是独立运行的任务，而是**嵌在检测线程的主循环里**，每轮 `check()` 都会走到。没有任何独立定时器或通知触发它，链路如下：

```
检测线程 threadProc（while 循环）
   └─ check()
        └─ 第二步：CPU 检测
             ├─ getCPUUsageAndPowerConsumeStack()        // 读 App 总 CPU
             │    ├─ getTotCpuWithCostCpuThreadArray()   // task_threads 枚举 + thread_info 读 cpu_usage
             │    └─ 总 CPU > 80% → getStackInfoWithThreadCount() 回溯高占用线程栈 → 存 WCStackTracePool
             │
             ├─ cultivateCpuUsage()                       // 区间累计检测（WCCPUHandler 退火）
             │
             └─ appCpuUsage > g_CPUUsagePercent(80%×核数) 时
                  └─ isCPUHighBlock() → getCPUUsageAndCPUBlockStack()   // top3 回溯 → 返回 CPUBlock
```

三个关键点：

1. **唯一入口是 `check()`**：CPU 检测只是 `check()` 里的一段代码，被检测线程的 `while` 循环带动，没有独立的驱动源。
2. **读 CPU 是「每次必做」，回溯堆栈是「超阈值才做」**：`task_threads` + `thread_info` 枚举读 `cpu_usage` 是轻量操作、每轮都跑；只有总 CPU 超过 80% 才挂起线程回溯栈（重操作）。
3. **通知不触发采集**：`WCCPUHandler` / `WCPowerConsumeStackCollector` 监听的前后台通知，只更新 `g_isInBackground` / `m_background` 标志，用于给栈打前后台标记、判断后台偷跑，**不触发任何回溯**。

前文（2.2）说过，卡顿有两种：主线程卡住、CPU 被打满。RunLoop 看门狗只能抓第一种，第二种交给这一章的 CPU 检测。

### 5.1 两种 CPU 判定

`check()` 的第二步是 CPU 检测，分两个粒度：

```objc
float appCpuUsage = [m_powerConsumeStackCollector getCPUUsageAndPowerConsumeStack]; // App 总 CPU 占用
...
// ① 区间 CPU 过高：累计检测
if ([m_cpuHandler cultivateCpuUsage:appCpuUsage periodTime:checkPeriod/1000000]) {
    [delegate onBlockMonitorIntervalCPUTooHigh:self];
}
// ② 当前 CPU 过高：瞬时检测
if (appCpuUsage > g_CPUUsagePercent) {
    [delegate onBlockMonitorCurrentCPUTooHigh:self];
    if (getShouldGetCPUHighLog && isCPUHighBlock) return EDumpType_CPUBlock;
}
```

**① 区间检测（`WCCPUHandler`，退火累计）**：

```objc
- (BOOL)cultivateCpuUsage:(float)cpuUsage periodTime:(float)periodSec {
    if (m_tickTok > 0) {              // 冷却期，退火
        m_tickTok -= periodSec;
        return NO;
    }
    if (cpuUsage > kOverCPULimit && m_bTracking == NO) {  // 超过 80% 才开始跟踪
        m_bTracking = YES;
    }
    if (m_bTracking == NO) return NO;
    m_totalTrackingTime += periodSec;
    m_totalCPUCost += periodSec * cpuUsage;               // 累计「CPU 面积」
    float halfCPUZone = kOverCPULimit * m_totalTrackingTime / 2.;
    if (m_totalCPUCost < halfCPUZone) {                   // 掉下去了，放弃跟踪
        m_bTracking = NO;
        return NO;
    }
    if (m_totalTrackingTime >= kOverCPULimitSecLimit) {   // 持续 60s
        if (m_totalCPUCost > halfCPUZone * 2) {           // 平均超过 80%
            m_tickTok += TICK_TOCK_COUNT;                  // 冷却 60s
            return YES;                                    // 区间 CPU 过高！
        }
    }
    return NO;
}
```

这套逻辑是个**带冷却的积分器**：CPU 连续超过 80% 且累计满 60s，判定「区间 CPU 过高」并进入 60s 冷却期（`tickTok`），避免频繁上报。本质和第六章的「退火」同一思想——**用时间换准确率，避免瞬时毛刺误报**。

**② 瞬时检测**：`appCpuUsage > g_CPUUsagePercent` 就立即回调 `onBlockMonitorCurrentCPUTooHigh`。注意 `g_CPUUsagePercent` 不是字面的 80，而是 `limitCPUPercent × cpuCount`：

```objc
- (float)getCPUUsagePercent {
    return m_currentConfiguration.limitCPUPercent * [MatrixDeviceInfo cpuCount];
}
```

因为 `appCpuUsage` 是所有线程 `cpu_usage` 之和（相对单核的百分比，多核机器上可以 > 100%），所以阈值要乘核数，语义是「**App 整体 CPU 占用超过总能力的 80%**」。

### 5.2 CPU 高占用线程堆栈采集

![CPU 高占用线程定位](images/matrix-ios-cpu.png)

当瞬时 CPU 过高、且配置了 `bGetCPUHighLog`，就触发 `EDumpType_CPUBlock`，这时需要回答「**是哪个线程把 CPU 打满的**」。工作由 `WCPowerConsumeStackCollector` 完成：

> **触发时机：定时采集，不是通知监听。** CPU 检测由检测线程 `threadProc` 主循环驱动——每轮（约 `g_CheckPeriodTime`，默认 1s，退火可拉长）调用一次 `check()`，`check()` 里定时读一次 CPU 占用，**超过阈值才回溯堆栈**。`WCCPUHandler` / `WCPowerConsumeStackCollector` 里确实监听了前后台通知（`UIApplicationDidEnterBackgroundNotification` 等），但那**只用于维护 `g_isInBackground` / `m_background` 标志**——给采到的栈打前后台标记、判断后台是否偷跑（`m_backgroundCPUTooSmall`），并不触发任何堆栈回溯。

```objc
- (float)getTotCpuWithCostCpuThreadArray:(NSMutableArray **)cost_cpu_thread_array ... {
    task_threads(thisTask, &thread_list, thread_count);        // 枚举所有线程
    float tot_cpu = 0.0;
    for (int j = 0; j < *thread_count; j++) {
        thread_t current_thread = thread_list[j];
        thread_info(current_thread, THREAD_BASIC_INFO, thinfo, ...);  // 读线程 CPU 信息
        thread_basic_info_t basic_info_th = (thread_basic_info_t)thinfo;
        float cur_cpu = basic_info_th->cpu_usage / (float)TH_USAGE_SCALE * 100.0;
        tot_cpu += cur_cpu;
        if (cur_cpu > 5. && current_thread != thisThread) {    // 单线程 > 5% 记下来
            [*cost_cpu_thread_array addObject:...];
        }
    }
    return tot_cpu;                                             // 返回 App 总 CPU
}
```

关键步骤：

1. `task_threads` 枚举所有线程，逐个 `thread_info(THREAD_BASIC_INFO)` 读 `cpu_usage`（Mach 内核维护的该线程 CPU 占用，相对单核）。
2. 找出「CPU 占用 > 5%」的线程（排除检测线程自己）。
3. **按 CPU 占用从高到低排序，取 top 3**（`getCPUUsageAndCPUBlockStack` 里 `i < 3`）。
4. 挂起整个环境（`ksmc_suspendEnvironment`），对这 3 个线程逐个 `kssc_backtraceCurrentThread` 回溯栈，恢复环境。

回溯结果包装成 `KSStackCursor` 数组（`g_cpuHighThreadArray`），连同每个线程的 CPU 占比（`g_cpuHighThreadValueArray`）一起，供 dump 时写进报告。这样最终报告里就是「**CPU 最高的前 3 个线程 + 它们的调用栈 + 各自 CPU 占比**」，一眼定位元凶。

### 5.3 耗电堆栈与调用树

CPU 高占用还有个长期视角：**有些线程不是「瞬间打满」，而是「持续高占用」**，这本质是耗电问题。所以 `WCPowerConsumeStackCollector` 还有一条「耗电堆栈」链路（对应 `EDumpType_PowerConsume`）：

```objc
- (float)getCPUUsageAndPowerConsumeStack {
    ...
    if (result > g_kGetPowerStackCPULimit && cost_cpu_thread_count > 0) {  // 总 CPU > 80%
        StackInfo stackInfo = [self getStackInfoWithThreadCount:...];
        for (int i = 0; i < cost_cpu_thread_count; i++) {
            [_stackTracePool addThreadStack:stack_matrix[i] ... andCPU:cost_cpu_value_list[i] ...];
        }
    }
}
```

每次检测，只要 App 总 CPU > 80%，就把「所有高占用线程的栈 + 各自 CPU 占比」存进 `WCStackTracePool`（容量 100）。累积到一定时间后，`makeConclusion` 把它聚类成**调用树**：

```objc
- (void)makeConclusion {
    WCStackTracePool *handlePool = _stackTracePool;
    _stackTracePool = [[WCStackTracePool alloc] init];   // 换新池，旧池异步处理
    dispatch_async(global_queue, ^{
        NSArray *stackTree = [handlePool makeCallTree];
        [delegate powerConsumeStackCollectorConclude:stackTree];
    });
}
```

调用树的构建核心是 `WCAddressFrame`（`WCMatrixModel.mm`）：

- 每条栈从栈底到栈顶（或栈顶到栈底）串成一条 `WCAddressFrame` 链；
- 每个节点的权重 `repeatCount = stackCPU / 5`（把 CPU 占比除以 5 换算成「命中次数」）；
- 相同地址的节点合并，`repeatCount` 累加；
- 符号化后输出嵌套 JSON（`child` 字段），形如：

```
main (repeat: 120)
 └─ -[AppDelegate application:didFinishLaunching:] (repeat: 80)
     └─ -[SomeHeavyTask run] (repeat: 60)
```

这个「调用树 + 采样命中次数」的结构，和 Android 端 `AppMethodBeat` 还原出的「方法调用树 + 耗时」异曲同工，是定位「持续高占用」的核心产物。FPS 监控（第七章）也复用了完全相同的 `WCAddressFrame` 树结构。

---

## 六、过滤机制：退火算法

> **宏观视角**：这一章解决「别刷屏」——同一个卡顿点反复上报毫无价值。整体策略是「三层过滤 + 退火算法」，用时间换准确率。
> **触发方式**：卡顿后调用——`check()` 判定卡顿后，`threadProc` 里紧接着主动调 `needFilter`，返回结果决定 dump 还是跳过。
> **本章结构**：`Meaningless`（栈太浅）→ `Annealing`（同栈翻倍间隔）→ `TrigerByTooMuch`（单日限额），三者统一在 `needFilter` 里。

卡顿检测有个现实问题：**同一个卡顿点会反复触发，刷屏式上报毫无价值**。Matrix 在 `needFilter` 里做了三层过滤。

**触发链路（谁调谁）**：过滤也不是独立任务，`check()` 判定「确实卡顿」后，检测线程紧接着在 `threadProc` 里主动调 `needFilter`，拿它的返回值决定「dump / 跳过」。三个分支只有 `None` 会继续往下走：

```
threadProc() → check() 判定卡顿
        → needFilter()（本章三层过滤）
                ├─ Meaningless      → 不 dump
                ├─ Annealing        → 检查间隔翻倍，不 dump
                ├─ TrigerByTooMuch  → 超单日限额，不 dump
                └─ None             → 通过 → dumpFileWithType()（见第八章）
```

也就是说，`needFilter` **每次卡顿必走**，它是 dump 之前的唯一闸口；它只做「放行 / 拦截」两件事，真正回溯落盘在第八章的 `dumpFileWithType`。

```objc
- (EFilterType)needFilter {
    // 拿到当前卡顿的主线程栈
    ...
    if (nSum <= 1) {
        return EFilterType_Meaningless;    // ① 栈太浅，无意义
    }
    if (nSum == m_lastMainThreadStackCount) {
        // 逐帧比较，是否和上一轮完全相同
        for (index...) if (vecCallStack[index] != m_vecLastMainThreadCallStack[index]) break;
        if (index == nSum) bIsSame = YES;
    }
    if (bIsSame) {
        // ② 退火：检查间隔翻倍
        m_nIntervalTime = m_nLastTimeInterval + m_nIntervalTime;
        m_nLastTimeInterval = lastTimeInterval;
        return EFilterType_Annealing;
    } else {
        m_nIntervalTime = g_CheckPeriodTime;   // 恢复默认间隔
        // ③ 单日上报次数过滤
        NSUInteger reportCount = [m_stackHandler addStackFeat:0];
        if (reportCount > [self getDumpDailyLimit]) {
            return EFilterType_TrigerByTooMuch;
        }
        return EFilterType_None;               // 通过，正常 dump
    }
}
```

三层过滤的对比：

| 过滤类型              | 触发条件                 | 处理方式                             | 目的               |
| --------------------- | ------------------------ | ------------------------------------ | ------------------ |
| `Meaningless`         | 栈帧数 `nSum <= 1`       | 不 dump                               | 过滤无效栈（地址太少） |
| `Annealing`（退火）   | 当前栈与上一轮完全相同    | 检查间隔 `m_nIntervalTime` 翻倍        | 同类卡顿降低采样频率 |
| `TrigerByTooMuch`     | 单日上报超 `dumpDailyLimit` | 不 dump                               | 控制单日上报总量   |

**退火算法的精妙之处**：`m_nIntervalTime` 既是「检查间隔」，又通过 `recordCurrentStack` 里的 `nTotalCnt = m_nIntervalTime / g_CheckPeriodTime` 决定了「每一轮采多少栈」。当连续卡在同一个栈时，间隔从 1s → 2s → 4s → … 逐步拉长，直到栈发生变化才恢复 1s。这样既不会漏掉「新的卡顿点」，又不会对「老卡顿点」重复采样浪费性能。类比：**遇到重复报警，自动降低关注频率，出现新情况立刻恢复警惕**。

单日计数用 `WCStackFeatPool`（`WCFilterStackHandler`）实现，它把「栈特征 → 出现次数」字典归档到本地文件，且每天（超过 86400s）自动重置。

---

## 七、FPS 掉帧监控

> **宏观视角**：这一章解决「流畅度敏感场景的掉帧」。整体策略是「CADisplayLink 测帧间隔 + 掉帧累计 + 独立采样线程」，和第三~五章的「卡顿」是两套独立机制。
> **触发方式**：帧检测 = 事件回调（CADisplayLink 每帧被动回调）；堆栈采样 = 定时轮询（独立 `fps_dumping_thread` 循环采样）。
> **本章结构**：7.1 帧回调与掉帧判定 → 7.2 幂放大与场景化 → 7.3 采样线程（thread_get_state + 帧指针遍历）。

FPS 监控是独立插件 `WCFPSMonitorPlugin`，抓的是「滚动 / 转场」这种对流畅度敏感的场景。

**两条线的调用链**：FPS 监控由「帧检测」和「堆栈采样」两条线组成，分别由不同的东西驱动：

```
线一（主线程，被动帧检测）：startDisplayLink 把 CADisplayLink 挂到 RunLoop
        → 每帧自动回调 onFrameCallback → 算帧间隔 diff → 累计掉帧 dumpTimeTotal

线二（独立线程，主动采样）：createFPSThread → create_fps_dumping_thread
        → fps_dumping_thread while 循环 → thread_get_state + FP 遍历 → 存栈
```

两条线通过 `WCFPSRecorder` 通信：`onFrameCallback` 发现掉帧累计超标后置 `recorder.shouldDump = YES`，采样线程据此把时间窗口内的栈聚类成调用树，交给 `fps_writing_thread` 落盘。

### 7.1 帧回调与掉帧判定

```objc
- (void)onFrameCallback:(id)sender {
    double nowTime = CFAbsoluteTimeGetCurrent();
    double diff = (nowTime - m_lastTime) * 1000;   // 两帧间隔（毫秒）

    if (diff > self.pluginConfig.maxFrameInterval) {   // 掉帧（>40ms，即 <25fps）
        m_currRecorder.dumpTimeTotal += diff;          // 累计掉帧时长
        m_dropTime += self.pluginConfig.maxFrameInterval
                    * pow(diff / self.pluginConfig.maxFrameInterval,
                          self.pluginConfig.powFactor);  // 幂放大
        if (m_currRecorder.dumpTimeTotal > dumpInterval * dumpMaxCount) {
            m_currRecorder.shouldDump = YES;           // 连续掉帧过多，触发 dump
        }
    } else {
        if (m_currRecorder.dumpTimeTotal > maxDumpTimestamp) {
            m_currRecorder.shouldDump = YES;           // 正常帧来了但累计已超标
        } else {
            m_currRecorder.dumpTimeTotal = 0;          // 恢复正常，清零
            m_currRecorder.dumpTimeBegin = nowTime + 0.0001;
        }
    }
    m_lastTime = nowTime;
}
```

判定思路是「**掉帧的累计时长 + 幂放大**」，而不是「精确 FPS 值」：

- 帧间隔 `diff > maxFrameInterval`（默认 `1000/25 = 40ms`）算掉帧，累加进 `dumpTimeTotal`。
- 累计掉帧时长超过阈值（滚动 120ms / 转场 800ms）就 dump。
- 一旦出现正常帧，`dumpTimeTotal` 清零，避免「很久之前的掉帧」和「现在的掉帧」混在一起。

### 7.2 幂放大与场景化

```objc
m_dropTime += maxFrameInterval * pow(diff / maxFrameInterval, powFactor);
// powFactor = 2.5
```

`powFactor = 2.5` 的幂放大，让「**严重的掉帧**」比「轻微掉帧」得到更高的权重：一帧卡 120ms（掉 3 帧）的权重远大于 3 次各掉 1 帧。因为用户对「一次长时间卡顿」的体感，远差于「几次轻微抖动」。

场景分两种（`WCFPSMonitorConfig`）：

| 场景         | `maxFrameInterval` | `maxDumpTimestamp` | `dumpInterval` | `autoUpload` |
| ------------ | ------------------ | ------------------ | -------------- | ------------ |
| `Scroll`（滚动） | 40ms（25fps）      | 120ms              | 1s             | YES          |
| `Transition`（转场） | 40ms（25fps）      | 800ms              | 2s             | NO           |

滚动场景阈值严（120ms 就 dump）、自动上报；转场场景阈值宽（800ms）、不自动上报（转场掉帧通常由开发者主动埋点分析）。dump 时由 `WCFPSRecorder` 采样堆栈、聚成调用树（复用 `WCAddressFrame` 结构），上报 `EDumpType_FPS`。

### 7.3 采样线程：thread_get_state + 帧指针遍历

FPS 的堆栈采样和卡顿监控（第四章）用的是**两套完全不同的技术**。卡顿监控是「`thread_suspend` 挂起 + backtrace」，而 FPS 监控用的是更轻量的「`thread_get_state` 读寄存器快照 + 手工帧指针遍历」——因为 FPS 采样频率更高（滚动场景 1s 内持续采），挂起主线程的开销承受不起。

`fps_dumping_thread` 是采样的主体（`WCFPSLogger.mm`）：

```objc
void *fps_dumping_thread(void *param) {
    uintptr_t stacks[MAX_STACKS][STACK_SIZE];   // 固定数组：500 x 100
    double timestamps[MAX_STACKS];
    _STRUCT_MCONTEXT machine_context;
    mach_msg_type_number_t state_count = BS_THREAD_STATE_COUNT;
    useconds_t usleep_time = recorder.dumpInterval * 1000 - 50;  // 采样间隔略小于 dumpInterval

    while (recorder.shouldExit == false) {
        usleep(usleep_time);
        int index = (current_index % MAX_STACKS);
        // ★ 关键：thread_get_state 读主线程寄存器快照，不挂起、不打断主线程
        kern_return_t kr = thread_get_state(s_main_thread_port, BS_THREAD_STATE,
                                            (thread_state_t)&(machine_context.__ss), &state_count);
        if (kr == KERN_SUCCESS) {
            // 从帧指针 FP 出发，纯手工遍历栈帧链
            stack_size[index] = __main_thread_stack_pcs((uintptr_t)machine_context.__ss.BS_FRAME_POINTER,
                                                        &(stacks[index][0]), STACK_SIZE);
        } else {
            stack_size[index] = 0;
        }
        timestamps[index] = CFAbsoluteTimeGetCurrent();
        ++current_index;
    }
    // 掉帧确认后，按 [dumpBegin, dumpEnd] 时间窗口把栈喂给 recorder 聚类
    ...
}
```

`thread_get_state` 只读取主线程当前的 CPU 寄存器（PC、SP、FP），**不会挂起线程**，开销远低于 `thread_suspend`。拿到帧指针 FP 后，`__main_thread_stack_pcs` 靠「栈帧链」手动回溯：

```objc
__attribute__((noinline, not_tail_called))
static unsigned __main_thread_stack_pcs(uintptr_t fp, uintptr_t *buffer, unsigned max) {
    uintptr_t frame = fp;
    while (max--) {
        uintptr_t next = *(uintptr_t *)frame;          // 上一帧的 FP
        uintptr_t retaddr = *((uintptr_t *)frame + 1); // 返回地址（FP 上面一格）
        if (retaddr == 0) return nb;
        buffer[nb++] = (retaddr & 0x0fffffffff);       // PAC 剥离（arm64e）
        // 三重安全校验：栈范围内 + 对齐 + 单调递增，防止越界/死循环
        if (!INSTACK(next) || !ISALIGNED(next) || next <= frame) return nb;
        frame = next;
    }
    return nb;
}
```

这个手工遍历非常严谨，处处是防御：

- **`INSTACK`**：校验 `next` 必须在主线程栈的 `[bot, top)` 范围内（启动时用 `pthread_get_stackaddr_np` / `pthread_get_stacksize_np` 算出来），防止读野指针。
- **`ISALIGNED`**：校验帧指针对齐（arm64 要求 2 字节对齐，x86_64 要求 16 字节），过滤非法帧。
- **`next <= frame`**：栈是向下增长的，上一帧地址必须更大，防止成环死循环。
- **PAC 剥离**：arm64e 上返回地址带指针认证（PAC），要 `& 0x0fffffffff` 剥掉 PAC 位才能符号化。
- **`noinline, not_tail_called`**：保证这个函数自身不被内联/尾调用优化，确保「调用者的栈帧是空的」，帧遍历的起点才是可靠的。

采样数据先存进固定大小的环形数组 `stacks[500][100]`（最多 500 次采样，每次最多 100 帧）+ 时间戳 `timestamps[500]`。等掉帧被确认后，按 `[dumpBegin, dumpEnd]` 时间窗口把窗口内的栈喂给 `WCFPSRecorder` 聚类成调用树，交给 `fps_writing_thread`（独立的写线程，SCHED_RR 最高优先级）落盘上报。

和卡顿采样对比：

| 维度 | 卡顿监控（第四章） | FPS 监控（本章） |
| ---- | ------------------ | ---------------- |
| 采样接口 | `thread_suspend` + `kssc_backtraceCurrentThread` | `thread_get_state` + 手工 FP 遍历 |
| 是否挂起主线程 | 是（有打断开销） | 否（只读寄存器快照） |
| 采样频率 | 50ms（低频） | 1s 内持续（高频） |
| 适用场景 | 卡顿归因（点状） | 掉帧归因（连续） |

一句话：**FPS 采样用「读寄存器 + 手工遍历」换来了更低的开销，代价是代码更底层、要做一堆安全校验**；卡顿采样用「挂起 + backtrace」换来了更省事、更可靠，代价是轻微打断主线程。两者各取所需。

---

## 八、dump 与上报链路

> **宏观视角**：这一章是「收尾」——卡顿判定后的落盘与上报。整体策略是「KSCrash 生成报告 → 按类型落盘 → 进前台打包上报 → 成功后删文件」。
> **触发方式**：dump = 卡顿后主动调用；上报 = 通知触发（监听 `UIApplicationDidBecomeActiveNotification` 进前台才上报）。
> **本章结构**：8.1 KSCrash 报告生成 → 8.2 文件存储与命名 → 8.3 上报策略。

**两条链的调用关系**：dump 和上报是**两个阶段、两条独立链路**，中间隔着「落盘的文件」：

```
dump 链（卡顿后，主动）：threadProc → dumpFileWithType() → WCDumpInterface
        → KSCrash reportUserException（不 abort）→ 写文件到缓存目录

上报链（进前台，通知触发）：UIApplicationDidBecomeActiveNotification
        → notifyAppEnterForeground（延迟 3s）→ reportAllLagFile / autoReportLag
        → 读文件打包成 MatrixIssue → reportIssue → 成功后删文件
```

关键设计：**dump 和上报被「时间」和「文件」解耦**——dump 在卡顿现场立即做（保证栈是新鲜的），上报等进前台、系统空闲时才做（避免在卡顿现场再加重负担）。这也是为什么「落盘成功」不等于「已上报」，中间可能隔很久、甚至隔一次冷启动。

### 8.1 KSCrash 报告生成

检测到卡顿且通过过滤后，`dumpFileWithType` 调 `WCDumpInterface` 生成报告。关键在 `WCDumpInterface`：

```objc
+ (NSString *)dumpReportWithReportType:(EDumpType)dumpType ... {
    KSCrash *handler = [KSCrash sharedInstance];
    NSString *name = [NSString stringWithFormat:@"%lu", (unsigned long)dumpType];
    [handler reportUserException:name
                          reason:exceptionReason
                        language:@""
                      lineOfCode:NULL
                      stackTrace:NULL
                   logAllThreads:suspendAllThreads     // 是否挂起所有线程
                  enableSnapshot:enableSnapshot         // 是否快照
                terminateProgram:false                   // ★ 不 abort！
                   writeCpuUsage:writeCpuUsage
                    dumpFilePath:crashReportPath
                        dumpType:(int)dumpType];
    return crashReportPath;
}
```

要点：

- 复用 KSCrash 的 `reportUserException` 接口，**`terminateProgram:false`**——卡顿不是崩溃，dump 完 App 继续跑，不能退出。
- `logAllThreads`（=`suspendAllThreads`，默认 YES）：挂起所有线程，dump 出**全部线程**的栈，而不仅是主线程（配合 snapshot 快速恢复）。
- `enableSnapshot`（默认 YES）：先对挂起的线程做快照，尽快恢复它们，减少 dump 对运行的影响。

报告内容包括：主线程 point stack（`g_PointMainThreadArray`，由第四章的 `getPointStackCursor` 写入）、全线程栈、系统信息、二进制镜像表（用于服务端符号化）、自定义用户信息（`onAppendAdditionalInfoCallBack`）。

### 8.2 文件存储与命名

dump 文件写到 Matrix 的缓存目录 `crashBlockPluginCachePath` 下，按「类型目录 + 日期 + 类型」命名：

```objc
// 文件名形如：<reportID>-2026-12-03-2001.json
// reportID 是 UUID，2001 是 EDumpType_MainThreadBlock
NSString *name = [NSString stringWithFormat:@"%lu", (unsigned long)dumpType];
NSString *reportTypeDumpDir = [WCCrashBlockFileHandler diretoryOfUserDumpWithType:dumpType];
NSString *path = [[KSCrash sharedInstance] pathToCrashReportWithID:reportID withStorePath:reportTypeDumpDir];
```

`EDumpType` 枚举（`WCBlockTypeDef.h`）定义了所有 dump 类型，核心几种：

| EDumpType                      | 值   | 含义                         |
| ------------------------------ | ---- | ---------------------------- |
| `MainThreadBlock`              | 2001 | 前台主线程卡顿               |
| `BackgroundMainThreadBlock`    | 2002 | 后台主线程卡顿               |
| `CPUBlock`                     | 2003 | CPU 过高                     |
| `LaunchBlock`                  | 2007 | 启动阶段卡顿                 |
| `PowerConsume`                 | 2011 | 耗电堆栈                     |
| `FPS`                          | 2014 | FPS 掉帧                     |

### 8.3 上报策略

文件落盘后，由 `WCCrashBlockMonitorPlugin` 在上报时机把文件读出来打包成 `MatrixIssue`。上报策略 `reportStrategy` 三档：

| 策略     | 行为                                                                 |
| -------- | -------------------------------------------------------------------- |
| `Auto`   | 自动上报（受上报限额、网络、开关控制），进入前台 3s 后上报卡顿文件      |
| `All`    | 进入前台后全量上报所有卡顿文件（默认）                                  |
| `Manual` | 不自动上报，由业务手动调接口                                          |

上报时机是**进入前台**（`UIApplicationDidBecomeActiveNotification` 延迟 3s），崩溃文件则是启动后延迟 2s 上报。这样设计的考量：**卡顿 dump 是性能敏感操作，放在前台空闲时段做，避免在卡顿现场再加重负担**。

`reportIssueCompleteWithIssue` 在上报成功后**删除本地文件**，并维护一个「正在上传的 reportID 数组」防止重复上报。另有 `autoClean` 每 10 天清理一次超期的 dump 文件。

---

## 九、配置项与调优

> **宏观视角**：前面几章讲「机制怎么跑」，这一章讲「怎么调」。整体策略是先吃透默认值，再针对「抓更轻的卡顿 / 拿方法级归因 / 定位 CPU 元凶 / 减少上报」四个目标做定向调整。
> **本章结构**：默认配置表 → 调优建议 → 9.2 动态阈值调整（setRunloopThreshold 源码）。

`WCBlockMonitorConfiguration` 的默认值（`defaultConfig`）：

| 配置项                        | 默认值        | 说明                                         |
| ----------------------------- | ------------- | -------------------------------------------- |
| `runloopTimeOut`              | 2s            | RunLoop 卡顿阈值（核心）                       |
| `checkPeriodTime`             | 1s            | 检查周期（= 阈值的一半，已废弃由阈值推导）      |
| `perStackInterval`            | 50ms          | 主线程堆栈采样间隔                              |
| `limitCPUPercent`             | 80            | CPU 瞬时过高阈值（× 核数）                      |
| `powerConsumeStackCPULimit`   | 80            | 区间 CPU / 耗电堆栈阈值（单核百分比）            |
| `bMainThreadHandle`           | **NO**        | 是否开启持续采样（还原最耗时栈）                 |
| `bMainThreadProfile`          | **NO**        | 是否开启聚类 profile                           |
| `bGetCPUHighLog`              | **NO**        | 是否采集 CPU 高占用线程堆栈                      |
| `bGetPowerConsumeStack`       | **NO**        | 是否采集耗电堆栈                                |
| `bSensitiveRunloopHangDetection` | **NO**     | 是否开启 250ms 敏感卡顿检测                      |
| `dumpDailyLimit`              | 100           | 单日上报上限                                   |
| `bSuspendAllThreads`          | YES           | dump 时挂起所有线程                             |
| `bEnableSnapshot`             | YES           | dump 时快照并快速恢复                           |
| `memoryWarningThresholdInMB`  | 1024          | 内存告警阈值                                   |

调优建议（结合源码语义）：

| 目标                     | 调整                                          |
| ------------------------ | --------------------------------------------- |
| 抓更轻的卡顿             | 调低 `runloopTimeOut`（动态阈值支持 400ms~2s）   |
| 拿到卡顿方法级归因       | 打开 `bMainThreadHandle`（必要）、`bMainThreadProfile` |
| 定位 CPU 打满的元凶      | 打开 `bGetCPUHighLog`、`bGetPowerConsumeStack`   |
| 减少上报量               | 调低 `dumpDailyLimit`，用 `reportStrategy=Auto` |

### 9.2 动态阈值调整：setRunloopThreshold 源码

Matrix 支持运行期动态调整卡顿阈值（比如进入某个重度场景前调低阈值、抓更细的卡顿）。`setRunloopThreshold` 是这条链路的入口，完整校验逻辑：

```objc
- (BOOL)setRunloopThreshold:(useconds_t)threshold isFirstTime:(BOOL)isFirstTime {
    // ① 动态调整开关：非首次设置必须开启 bRunloopDynamicThreshold
    if (!isFirstTime && ![_monitorConfigHandler getRunloopDynamicThresholdEnabled]) {
        return NO;
    }
    // ② 范围校验：[400ms, 2s]
    if (threshold < 400 * BM_MicroFormat_MillSecond || threshold > 2 * BM_MicroFormat_Second) {
        return NO;
    }
    // ③ 粒度校验：必须是 100ms 的整数倍
    if (threshold % (100 * BM_MicroFormat_MillSecond) != 0) {
        return NO;
    }
    if (threshold == g_RunLoopTimeOut) return YES;   // 没变，直接返回

    // ④ 检查周期 = 阈值的一半，且必须是采样间隔 50ms 的整数倍
    useconds_t checkPeriodTime = threshold / 2;
    assert(checkPeriodTime % g_PerStackInterval == 0);

    g_RunLoopTimeOut = threshold;
    g_CheckPeriodTime = checkPeriodTime;

    // ⑤ 非首次：标记待重建，下一轮 resetStatus 时重建采样队列
    if (!isFirstTime) {
        g_runloopThresholdUpdated = YES;
    }
    return YES;
}
```

配套的 `resetStatus` 会在检测线程空闲时安全重建采样队列：

```objc
- (void)resetStatus {
    m_nIntervalTime = g_CheckPeriodTime;       // 复位退火间隔
    m_nLastTimeInterval = m_nIntervalTime;
    ...
    if (g_runloopThresholdUpdated) {           // 阈值被动态改过，重建队列
        g_runloopThresholdUpdated = NO;
        g_MainThreadCount = g_CheckPeriodTime / g_PerStackInterval;  // 队列容量跟着变
        m_pointMainThreadHandler = [[WCMainThreadHandler alloc] initWithCycleArrayCount:g_MainThreadCount];
    }
}
```

三个要点：

- **阈值和采样容量联动**：调低阈值 → `g_CheckPeriodTime`（= 阈值/2）变小 → `g_MainThreadCount`（= 周期/50ms）跟着变小。三者不是独立的。
- **为什么卡 [400ms, 2s]**：400ms 是下限，再低检查周期 < 200ms，采样开销和误报率明显上升；2s 是上限，再高就失去「卡顿监控」的意义了。
- **`g_runloopThresholdUpdated` 延迟重建**：不在设置阈值的瞬间（可能在主线程）重建队列，而是等检测线程跑到 `resetStatus` 时重建，避免跨线程竞争 `m_pointMainThreadHandler`。

---

## 十、与 Android 卡顿监控对比

| 维度             | Android                                 | iOS                                           |
| ---------------- | --------------------------------------- | --------------------------------------------- |
| 卡顿判定         | Looper 消息耗时 > 阈值（`LooperMonitor`）  | RunLoop 心跳超时（双 `CFRunLoopObserver` 看门狗） |
| 方法级归因       | 编译期插桩 `AppMethodBeat`，精确到方法+耗时 | 持续采样 50ms + 循环队列 + 「重复次数最多」近似  |
| 归因产物         | `MethodItem` 方法调用树（`EvilMethodTracer`） | `point stack` + `call tree`（`WCAddressFrame`） |
| 堆栈采集         | 主动心跳（每方法打点）                    | 被动 `thread_suspend` + backtrace               |
| CPU 高占用       | 无独立检测                               | 独立检测 + top3 线程堆栈 + 耗电调用树            |
| 帧率             | `FrameTracer`（Choreographer 回调）        | `WCFPSMonitorPlugin`（CADisplayLink）           |
| ANR/卡顿检测档位 | Looper 看门狗 + Signal 双方案             | 2s 看门狗 + 250ms 敏感检测双档                   |
| 过滤             | 无（精确计时天然去重）                    | 退火算法 + 单日计数                              |
| 符号化           | 离线 mapping 反解                          | 运行时 `dladdr` + KSCrash                        |
| 上报             | `TracePlugin` → `MatrixIssue`              | `WCCrashBlockMonitorPlugin` → `MatrixIssue`     |

一句话总结差异：**Android 是「先记录、后归因」，iOS 是「先判定、后反推」**。Android 因为能 hook 到消息循环 + 编译期插桩，可以精确记录每个方法的耗时；iOS 受限于没有暴露执行钩子，只能靠「持续采样 + 统计出现频率」来近似「耗时最长的栈」。

---

## 十一、优缺点与易错点

### 优点

1. **零侵入、无编译期改造**：不需要插桩、不需要改动业务代码，运行时挂 Observer + mach 采样即可。
2. **双场景覆盖**：既抓「主线程卡住」（RunLoop 看门狗），又抓「CPU 被打满」（CPU 检测 + 高占用线程堆栈），比只做 RunLoop 检测的方案更全面。
3. **归因有深度**：`point stack` + `call tree` 能还原「卡顿期间主线程最常停在哪个栈」，不是只 dump 一份瞬间栈。
4. **工程化完善**：退火过滤、单日限额、前后台区分、启动期单独归类、快照恢复、自动清理，考虑了线上大规模使用的各种现实问题。
5. **复用 KSCrash**：堆栈回溯、符号化、报告生成直接复用成熟的崩溃框架，质量有保障。

### 缺点 / 代价

1. **归因是「近似」而非「精确」**：50ms 采样的粒度，无法像 Android 插桩那样精确到「某方法耗时 1.234s」，只能得到「出现频率最高的栈」。
2. **默认能力受限**：`bMainThreadHandle`、`bGetCPUHighLog` 等默认关闭，开箱只得到「是否卡顿」，拿不到方法级归因，容易让接入者误解。
3. **挂起主线程有开销**：`thread_suspend` 会短暂打断主线程，采样频率和卡顿阈值之间需要权衡。
4. **符号化依赖运行时符号**：`dladdr` 对 strip 过的符号、Swift 符号、内联函数无能为力，App 自身符号解析能力有限。

### 易错点（高频踩坑）

1. **`g_CheckPeriodTime = runloopTimeOut / 2`**：检查周期是阈值的一半，`g_PerStackInterval = 50ms` 固定。调阈值时三者联动，`setRunloopThreshold` 会 `assert(checkPeriodTime % g_PerStackInterval == 0)`，所以阈值必须是 100ms 的整数倍（400ms~2s）。
2. **默认不采样**：忘开 `bMainThreadHandle`，导致报告里只有「卡顿」没有「方法栈」，排查无门。这是最常见的「为什么我的 Matrix 卡顿没有堆栈」的原因。
3. **CPU 阈值是两个数**：瞬时判定用 `limitCPUPercent × cpuCount`（App 总 CPU），区间判定用 `powerConsumeStackCPULimit`（单核），别混为一谈。
4. **主线程取 `threads[0]`**：Mach 保证主线程是进程第一个被创建的线程，所以 `task_threads` 返回数组的 `threads[0]` 就是主线程。但**仅主线程有这个保证**，其余线程的数组顺序不可依赖，别假设 `threads[1]` 是某个特定线程。
5. **挂起/恢复必须成对**：`thread_suspend` 后没 `thread_resume` 会永久冻结线程；`ksmc_suspendEnvironment` / `ksmc_resumeEnvironment` 同理。
6. **退火会「漏报」**：连续相同栈时检查间隔翻倍，如果业务期望「每次都报」，需要理解这是有意为之的去重，而非 bug。
7. **dump 不能 abort**：`terminateProgram:false` 是关键，卡顿 dump 完必须让 App 继续跑，改错会导致「卡顿一次就闪退」。

---

## 附：高频速记

- **两个插件**：`WCCrashBlockMonitorPlugin`（崩溃+卡顿，Tag `MatrixCrashBlock`）、`WCFPSMonitorPlugin`（FPS，Tag `FPSMonitor`）。
- **灵魂机制 = RunLoop 看门狗**：主线程挂双 Observer（`LONG_MIN` 标「开始干活」`g_bRun=YES`、`LONG_MAX` 标「干完」`g_bRun=NO`），检测线程 `check()` 发现 `g_bRun` 持续超 `runloopTimeOut`（默认 2s）即卡顿。
- **卡顿类型三态**：前台 `MainThreadBlock(2001)`、后台 `BackgroundMainThreadBlock(2002)`、启动期 `LaunchBlock(2007)`。
- **归因 = 持续采样**：每 50ms 挂起主线程采一次栈，存循环队列（20 个），卡顿时取「栈顶重复次数最多」的栈作为 `point stack`。
- **采样三件套**：`task_threads` 枚举 → `thread_suspend` 挂起 → `kssc_backtraceCurrentThread` 回溯 → `thread_resume` 恢复；`threads[0]` 是主线程。
- **CPU 检测两档**：瞬时 `appCpuUsage > limitCPUPercent×cpuCount`（默认 80%×核数）；区间 `WCCPUHandler` 累计 60s 超 `powerConsumeStackCPULimit`（80%）+ 60s 冷却退火。
- **CPU 高占用定位**：枚举线程读 `THREAD_BASIC_INFO.cpu_usage`，取 >5% 的 top3 线程回溯栈。
- **调用树**：`WCAddressFrame` 树，`repeatCount = stackCPU/5` 加权，同地址合并，`dladdr` 符号化，嵌套 JSON（`child`）。
- **退火过滤三层**：`Meaningless`（栈太浅）、`Annealing`（同栈翻倍检查间隔）、`TrigerByTooMuch`（单日超 `dumpDailyLimit=100`）。
- **FPS**：`CADisplayLink` 帧间隔 > 40ms（<25fps）算掉帧，累计超 120ms（滚动）/ 800ms（转场）dump，`powFactor=2.5` 幂放大严重掉帧。
- **dump**：复用 KSCrash `reportUserException`，`terminateProgram:false`（不 abort）、`suspendAllThreads` + `enableSnapshot` 默认开。
- **默认开关都是 NO**：`bMainThreadHandle` / `bMainThreadProfile` / `bGetCPUHighLog` / `bGetPowerConsumeStack` / `bSensitiveRunloopHangDetection`，要方法级归因必须手动打开。
- **一句话**：Android「先记录后归因」精确到方法，iOS「先判定后反推」靠采样频率近似，二者是平台机制差异导致的路线分化。
