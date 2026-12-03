# Matrix Android 内存监控方案详解

> 腾讯微信开源的 APM 框架 Matrix，内存监控由两大模块组成：`matrix-resource-canary` 负责 **Activity / 对象泄漏检测**（弱引用监控 + Hprof dump + 引用链分析），`matrix-memory-canary` 负责 **内存用量监控**（后台 PSS 阈值告警）。本文基于源码逐层拆解「如何判定泄漏 → 如何无卡顿 dump → 如何从几 GB 的 Hprof 里抠出泄漏引用链 → 如何修复」的完整链路，重点剖析 `fork` 子进程 dump（Copy-on-Write）与 `HprofBufferShrinker` 裁剪这两个最硬核的工程点。

## 目录

- [一、定位与整体架构](#一定位与整体架构)
- [二、泄漏检测核心：ActivityRefWatcher 弱引用监控](#二泄漏检测核心activityrefwatcher-弱引用监控)
  - [2.1 ResourcePlugin：插件入口与主动修复](#21-resourceplugin插件入口与主动修复)
  - [2.2 弱引用判定：销毁 → GC → 多次确认](#22-弱引用判定销毁--gc--多次确认)
  - [2.3 关键字段与去重 key](#23-关键字段与去重-key)
- [三、Hprof dump 策略：七种 DumpMode](#三hprof-dump-策略七种-dumpmode)
  - [3.1 主进程 dump：Debug.dumpHprofData](#31-主进程-dumpdebugdumphprofdata)
  - [3.2 fork 子进程 dump：Copy-on-Write 无卡顿](#32-fork-子进程-dumpcopy-on-write-无卡顿)
  - [3.3 七种 DumpMode 对比](#33-七种-dumpmode-对比)
- [四、Hprof 分析：找到泄漏引用链](#四hprof-分析找到泄漏引用链)
  - [4.1 ActivityLeakAnalyzer：锚点定位](#41-activityleakanalyzer锚点定位)
  - [4.2 ShortestPathFinder：BFS 最短路径](#42-shortestpathfinderbfs-最短路径)
  - [4.3 ExcludedRefs：排除系统已知泄漏](#43-excludedrefs排除系统已知泄漏)
- [五、Hprof 裁剪：HprofBufferShrinker](#五hprof-裁剪hprofbuffershrinker)
- [六、泄漏后处理：ActivityLeakFixer](#六泄漏后处理activityleakfixer)
- [七、内存用量监控：matrix-memory-canary](#七内存用量监控matrix-memory-canary)
  - [7.1 三大采集器与装配](#71-三大采集器与装配)
  - [7.2 内存指标名词：VSS、RSS、PSS、USS](#72-内存指标名词vssrsspssuss)
  - [7.3 本进程监控：ProcessBgMemoryMonitor](#73-本进程监控processbgmemorymonitor)
  - [7.4 去抖算法：Threshold](#74-去抖算法threshold)
  - [7.5 多进程求和：AppBgSumPssMonitor](#75-多进程求和appbgsumpsmonitor)
  - [7.6 系统 trim 转发：TrimMemoryNotifier](#76-系统-trim-转发trimmemorynotifier)
- [八、上报链路](#八上报链路)
- [附：高频速记](#附高频速记)

---

## 一、定位与整体架构

Matrix 内存监控分两个维度，解决两类完全不同的问题：

| 维度 | 模块 | 解决的问题 | 核心技术 |
| --- | --- | --- | --- |
| 泄漏检测 | `matrix-resource-canary` | Activity/对象无法被 GC 回收 | 弱引用监控 + Hprof dump + 引用链分析 |
| 用量监控 | `matrix-memory-canary` | 进程/应用内存占用超标 | 后台 PSS 阈值告警 |

> **监控边界澄清（重要）**：Matrix 的**运行时"泄漏"监控只覆盖 Activity**——`Watcher` 接口的官方实现只有 `ActivityRefWatcher` 一个，`ResourcePlugin` 也只注册了 `onActivityDestroyed` 这一个生命周期回调，**并不直接监控** Bitmap / Service / Fragment / Dialog 等对象。
>
> Bitmap 出现在**分析阶段**而非监控阶段：`DuplicatedBitmapAnalyzer` 位于 `analyzer-cli`（离线命令行工具，Android 运行时**不调用**它），从 dump 出的 Hprof 里找「内容相同却重复加载」的 Bitmap；`HprofBufferShrinker` 裁剪时按 MD5 去重 Bitmap buffer（见第五章）。这属于**「内存浪费」检测，不是「泄漏」检测**——泄漏是"对象不可达却未回收"，重复 Bitmap 是"对象可达但冗余加载"。而 `matrix-memory-canary` 监控的是 java/native/PSS **用量**是否超标，同样不是对象级泄漏。

其中 `matrix-resource-canary` 是主体（移植自 LeakCanary，但做了大量工程化改造），由 4 个子模块组成：

| 子模块 | 职责 |
| --- | --- |
| `matrix-resource-canary-android` | Android 侧运行时：监控 + dump + 裁剪 + 修复 |
| `matrix-resource-canary-analyzer` | Hprof 分析器：找泄漏引用链（复用 `com.squareup.haha.perflib`） |
| `matrix-resource-canary-common` | 公共工具 |
| `matrix-resource-canary-analyzer-cli` | 命令行分析器 |

![Matrix 内存监控整体架构](images/matrix-memory-overview.png)

完整链路可概括为「五步」：

```
Activity 销毁 → 弱引用监控 + 主动 GC 判定泄漏 → 按策略 dump Hprof → 裁剪 Hprof → 分析最短引用链 → 上报 + 修复
```

从源码看，`ActivityRefWatcher`（监控）、`BaseLeakProcessor` 的七个子类（dump 策略）、`ActivityLeakAnalyzer` + `ShortestPathFinder`（分析）、`HprofBufferShrinker`（裁剪）、`ActivityLeakFixer`（修复）各司其职，下面逐层拆解。

---

## 二、泄漏检测核心：ActivityRefWatcher 弱引用监控

### 2.1 ResourcePlugin：插件入口与主动修复

`ResourcePlugin` 继承 Matrix 的 `Plugin`，`init` 时创建 `ActivityRefWatcher`，`start` 时启动监控。API < 14（ICS）直接标记 `unSupportPlugin`：

```java
public void init(Application app, PluginListener listener) {
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.ICE_CREAM_SANDWICH) {
        unSupportPlugin();   // API < 14 不支持
        return;
    }
    mWatcher = new ActivityRefWatcher(app, this);
}
```

它还提供一个**独立的主动修复入口** `activityLeakFixer`，注册 `ActivityLifecycleCallbacks`，在每次 `onActivityDestroyed` 时就地清理三类已知泄漏（详见第六章），与"检测-分析"链路解耦，即使不开启 dump 也能单独使用：

```java
public static void activityLeakFixer(Application application) {
    application.registerActivityLifecycleCallbacks(new EmptyActivityLifecycleCallbacks() {
        @Override public void onActivityDestroyed(Activity activity) {
            ActivityLeakFixer.fixInputMethodManagerLeak(activity);
            ActivityLeakFixer.unbindDrawables(activity);
            ActivityLeakFixer.fixViewLocationHolderLeakApi28(activity);
        }
    });
}
```

### 2.2 弱引用判定：销毁 → GC → 多次确认

`ActivityRefWatcher` 是泄漏检测的核心，核心思路与 LeakCanary 一致：**用一个 `WeakReference` 指向销毁的 Activity，主动触发 GC 后，弱引用还在说明对象没被回收，即疑似泄漏**。

![弱引用监控判定链路](images/matrix-memory-refwatcher.png)

第一步，`onActivityDestroyed` 时把销毁的 Activity 包装进队列：

```java
private final Application.ActivityLifecycleCallbacks mRemovedActivityMonitor = new EmptyActivityLifecycleCallbacks() {
    @Override public void onActivityDestroyed(Activity activity) {
        pushDestroyedActivityInfo(activity);
        mHandler.postDelayed(() -> triggerGc(), 2000);   // 2s 后主动 GC 一次
    }
};
```

第二步，后台线程 `mScanDestroyedActivitiesTask`（`RetryableTask`）循环扫描队列，做「GC + 多次确认」：

```java
public Status execute() {
    if (mDestroyedActivityInfos.isEmpty()) {
        synchronized (mDestroyedActivityInfos) { mDestroyedActivityInfos.wait(); }  // 空队列休眠省电
        return Status.RETRY;
    }
    if (Debug.isDebuggerConnected() && !config.getDetectDebugger()) {
        return Status.RETRY;   // debugger 连接会产生假泄漏，先不检测
    }
    triggerGc();

    while (infoIt.hasNext()) {
        DestroyedActivityInfo info = infoIt.next();
        if (isPublished(info.mActivityName)) { infoIt.remove(); continue; }  // 已上报过
        triggerGc();
        if (info.mActivityRef.get() == null) {
            infoIt.remove();   // 弱引用被清空 → 已被回收，非泄漏
            continue;
        }
        ++info.mDetectedCount;
        if (info.mDetectedCount < mMaxRedetectTimes && !config.getDetectDebugger()) {
            triggerGc();      // 还没到确认阈值，再 GC 等下次
            continue;
        }
        // 达到阈值（默认 10 次）→ 疑似泄漏，交给 processor 处理
        if (mLeakProcessor.process(info)) { infoIt.remove(); }
    }
    return Status.RETRY;
}
```

判定的精妙之处在于**「多次 GC + 多次确认」**：

| 环节 | 作用 | 源码依据 |
| --- | --- | --- |
| `Debug.isDebuggerConnected()` | debugger 会让对象存活，产生假泄漏 | 直接跳过检测 |
| `triggerGc()` | 主动 `Runtime.gc()` + `sleep(100)` + `runFinalization()` | 确保 GC 真的执行 |
| `mActivityRef.get() == null` | 弱引用被清空 = 对象已被回收 | 立即移除，非泄漏 |
| `mDetectedCount < 10` | 系统可能"忽略"本次 GC，需多次确认 | 默认 `mMaxRedetectTimes = 10` |
| `isPublished` | 同 Activity 已上报过不再重复 | 去重 |

`triggerGc` 的完整实现其实还带**频率限制**——避免"每个待检测 Activity 都触发一次 GC"变成高频抖动：

```java
private long lastTriggeredTime = 0;

public void triggerGc() {
    long current = System.currentTimeMillis();
    // NO_DUMP 模式下限制 GC 频率：两次 GC 间隔不得小于 scanInterval/2 - 100
    if (mDumpHprofMode == ResourceConfig.DumpMode.NO_DUMP
            && current - lastTriggeredTime < getScanIntervalMillis() / 2 - 100) {
        return;   // 频率未到，跳过本次 GC
    }
    lastTriggeredTime = current;
    Runtime.getRuntime().gc();
    try { Thread.sleep(100); } catch (InterruptedException e) {}
    Runtime.getRuntime().runFinalization();
}
```

`Thread.sleep(100)` + `runFinalization()` 是让 GC 更彻底（执行 finalize）。这里必须澄清一个常见误解：**主动 `Runtime.gc()` 是一次 stop-the-world 的全局暂停，主线程也会被一并冻结**——所以"GC 跑在后台线程就不卡"是不准确的。Matrix 能保证的只是"GC 的**调度与前后处理**（遍历队列、`sleep(100)`、`runFinalization()`）不占主线程，却**消不掉 GC 本身的 STW 停顿**。它真正做的是用四层手段，把这份停顿**挪到低敏感时刻 + 压低频率**：

| 机制 | 作用 |
| --- | --- |
| 低敏感时机 | `onActivityDestroyed` 后 `postDelayed(triggerGc, 2000)`——用户已离开该页面；扫描多在后台，此时帧率/交互不敏感 |
| 后台调度 | 触发逻辑跑在 `RetryableTaskExecutor` 的独立 `HandlerThread` 上，`sleep`/`runFinalization()`/队列遍历不占主线程 |
| 扫描频率 | `mScanDestroyedActivitiesTask` 按 `scanInterval`（前台 1 分钟/后台 20 分钟）调度，GC 只在扫描时触发 |
| 频率限制 | NO_DUMP 模式下两次 GC 间隔 ≥ `scanInterval/2 - 100`（约 30s），不会高频抖动 |

> **为什么这份 STW 仍可接受**：现代 ART 的常规回收已是并发 GC（大部分工作不在 STW 阶段）；显式 full GC 在堆不大（几百 MB）时，STW 通常只有几十~几百毫秒，配合"低敏感时机 + 限频"，肉眼基本无感。这是 LeakCanary 一脉相承的取舍——**用偶发、低敏感的短 STW，换取"对象到底有没有被回收"的准确判定**。
>
> 注意区分这里的**两种"卡顿"**：`triggerGc` 的 STW 是小的、所有 DumpMode 都绕不开的；真正秒级的大卡顿来自第三章的 `Debug.dumpHprofData`（suspend 运行时 + 全堆写盘），那才是 `FORK_DUMP` 要解决的问题。

> **易错点**：频率限制**只在 `NO_DUMP` 模式生效**——`AUTO_DUMP`/`FORK_DUMP` 等模式本来就是测试/调试场景，追求"快速复现泄漏"，宁可多 GC 几次也要尽快确认。生产环境推荐 `NO_DUMP` 或 `FORK_*`，其中 `NO_DUMP` 的 GC 频率被卡得最死。

此外，源码里还留着一个被注释掉的**「哨兵对象」设计**（LeakCanary 经典思路），值得了解：

```java
// final WeakReference<Object[]> sentinelRef = new WeakReference<>(new Object[1024 * 1024]);
// triggerGc();
// if (sentinelRef.get() != null) {
//     // System ignored our gc request, we will retry later.
//     return Status.RETRY;
// }
```

它用一个 1MB 的哨兵弱引用验证「GC 是否真的执行了」——若 GC 后哨兵还活着，说明系统忽略了这次 GC 请求，就重试而非误判。Matrix 注释掉了它，因为 `sleep(100) + runFinalization()` 通常已足够让 GC 生效，但这套「用哨兵验证 GC」的思路仍是理解泄漏检测准确率的关键。

除「GC + 多次确认」这条主线外，`ActivityRefWatcher` 还有三处容易被忽略、却决定了「监控本身是否划算」的设计——**上报去重、队列省电、动态频率**。

**① 上报去重：`FilePublisher` 24h 过期 + SharedPreferences 持久化**

`ActivityRefWatcher extends FilePublisher`，这个父类专门负责「同一个泄漏别反复上报」：

```java
public class FilePublisher extends IssuePublisher {
    private final long mExpiredTime;                    // 过期阈值
    private final HashMap<String, Long> mPublishedMap;  // 内存缓存：key -> 上报时间戳
    private final SharedPreferences.Editor mEditor;     // 落盘持久化

    public boolean isPublished(String key) {
        if (!mPublishedMap.containsKey(key)) return false;
        long start = mPublishedMap.get(key);
        if (start <= 0 || (System.currentTimeMillis() - start) > mExpiredTime) {
            mEditor.remove(key).apply();   // 超时 → 清除，允许再次上报
            mPublishedMap.remove(key);
            return false;
        }
        return true;
    }

    public void markPublished(String key, boolean persist) {
        if (mPublishedMap.containsKey(key)) return;
        long now = System.currentTimeMillis();
        mPublishedMap.put(key, now);
        if (persist) mEditor.putLong(key, now).apply();  // 写 SP，进程重启后仍记得
    }
}
```

`ActivityRefWatcher` 传入的过期时间 `FILE_CONFIG_EXPIRED_TIME_MILLIS = TimeUnit.DAYS.toMillis(1)`，即 **24 小时**。三个要点：

| 要点 | 说明 |
| --- | --- |
| 按**类名**去重 | `isPublished(info.mActivityName)` 用的是 Activity 类名，不是 2.3 里的 `mKey`。`mKey` 每次都带随机 UUID，天然不重复；按类名才能做到「同一类 Activity 的泄漏 24h 内只报一次」 |
| 入队前就去重 | `pushDestroyedActivityInfo` 里，`NO_DUMP`/`AUTO_DUMP` 模式命中已上报则直接 `return`，**连队列都不进**，省掉后续所有 GC 与扫描开销 |
| 24h 自动过期 | 防止「某个 Activity 泄漏因去过重一直不报」；超时后 `isPublished` 返回 false 并顺手清除，允许再次上报。持久化到 SharedPreferences，进程重启也不丢 |

**② 队列 wait/notify：空队列休眠省电**

扫描任务在 `execute()` 里发现队列为空时，不是空转轮询，而是 `wait()` 挂起，直到有 Activity 销毁才被唤醒：

```java
// pushDestroyedActivityInfo 末尾：
mDestroyedActivityInfos.add(destroyedActivityInfo);
synchronized (mDestroyedActivityInfos) {
    mDestroyedActivityInfos.notifyAll();   // 唤醒等待中的扫描任务
}

// execute() 开头：
if (mDestroyedActivityInfos.isEmpty()) {
    synchronized (mDestroyedActivityInfos) {
        while (mDestroyedActivityInfos.isEmpty()) {
            mDestroyedActivityInfos.wait();  // 队列为空，线程休眠，零 CPU 占用
        }
    }
    return Status.RETRY;
}
```

注意用的是 `while (isEmpty())` 而不是 `if (isEmpty())`——`wait()` 可能被**虚假唤醒**（spurious wakeup），`while` 保证被唤醒后重新检查队列，队列仍空就继续睡。这套 wait/notify 让监控在没有 Activity 销毁的时段几乎不耗电，有销毁又立即响应，兼顾省电与及时性。

**③ 前后台扫描频率动态切换**

扫描间隔不是固定的，而是随前后台状态切换：

```java
public void onForeground(boolean isForeground) {
    if (isForeground) {
        mDetectExecutor.clearTasks();
        mDetectExecutor.setDelayMillis(mFgScanTimes);   // 前台：默认 1 分钟
        mDetectExecutor.executeInBackground(mScanDestroyedActivitiesTask);
    } else {
        mDetectExecutor.setDelayMillis(mBgScanTimes);   // 后台：默认 20 分钟
    }
}
```

前台用户正在交互，泄漏要尽快发现，用 `mFgScanTimes`（默认 1 分钟）并立刻重新调度；退后台则放宽到 `mBgScanTimes`（默认 20 分钟），进一步压低后台开销。这也和上面「GC 只在扫描时触发」呼应——后台扫描少了，GC 也就更少。

### 2.3 关键字段与去重 key

每个销毁的 Activity 被包装成 `DestroyedActivityInfo`，这是贯穿"监控 → 分析"全链路的**锚点对象**：

```java
public class DestroyedActivityInfo {
    public final String mKey;                      // 唯一 key，用于在 Hprof 里定位
    public final String mActivityName;             // Activity 类名
    public final WeakReference<Activity> mActivityRef;  // 弱引用，指向销毁的 Activity
    public int mDetectedCount = 0;                 // 已被检测次数
}
```

key 的生成在 `pushDestroyedActivityInfo`：

```java
key = "MATRIX_RESCANARY_REFKEY_" + activityName + "@" + activity.hashCode()
      + "_" + Long.toHexString(uuid.getMostSignificantBits()) + Long.toHexString(uuid.getLeastSignificantBits());
```

> **关键易错点**：`DestroyedActivityInfo` 的类名和字段名是硬编码在分析器里的（`ActivityLeakAnalyzer.DESTROYED_ACTIVITY_INFO_CLASSNAME` 等），源码注释明确警告——**改类名/字段名必须同步改分析器**。因为 dump 出的 Hprof 里要按这个名字和 `mKey` 字段去反查泄漏 Activity，这是"监控阶段"和"分析阶段"之间的隐形契约。

---

## 三、Hprof dump 策略：七种 DumpMode

判定为疑似泄漏后，`mLeakProcessor.process(info)` 决定如何 dump。`ResourceConfig.DumpMode` 定义了 7 种策略，由 `ComponentFactory.createLeakProcess` 分发到不同 processor：

```java
switch (dumpMode) {
    case AUTO_DUMP:          return new AutoDumpProcessor(watcher);
    case MANUAL_DUMP:        return new ManualDumpProcessor(watcher, config.getTargetActivity());
    case SILENCE_ANALYSE:    return new SilenceAnalyseProcessor(watcher);
    case FORK_DUMP:          return new ForkDumpProcessor(watcher);
    case FORK_ANALYSE:       return new NativeForkAnalyzeProcessor(watcher);
    case LAZY_FORK_ANALYZE:  return new LazyForkAnalyzeProcessor(watcher);
    case NO_DUMP: default:   return new NoDumpProcessor(watcher);
}
```

7 种策略的核心差异，其实是「**在哪个进程 dump / 什么时候分析 / 是否卡顿**」的权衡。

### 3.1 主进程 dump：Debug.dumpHprofData

`AUTO_DUMP`、`MANUAL_DUMP`、`SILENCE_ANALYSE` 都走主进程的 `AndroidHeapDumper.dumpHeap`，底层是 Android 官方 API `Debug.dumpHprofData`：

```java
public File dumpHeap(boolean isShowToast) {
    File hprofFile = HprofFileManager.INSTANCE.prepareHprofFile("", false);
    if (hprofDir.getFreeSpace() < 1.5 * 1024 * 1024 * 1024) return null;  // 磁盘 < 1.5G 拒绝
    if (isShowToast) { /* 弹 Toast 提示，等 5s */ }
    Debug.dumpHprofData(hprofFile.getAbsolutePath());   // 关键：会 suspend ART 运行时
    return hprofFile;
}
```

**`Debug.dumpHprofData` 的代价**：它会暂停整个 ART 运行时（suspend 所有线程），把堆写盘，期间主线程完全卡死，几 GB 的堆可能要卡数秒——这就是 Matrix 引入 fork dump 的动机。

### 3.2 fork 子进程 dump：Copy-on-Write 无卡顿

`FORK_DUMP` / `FORK_ANALYSE` / `LAZY_FORK_ANALYZE` 走 `MemoryUtil`（native 库 `matrix_mem_util`），思路来自 **KOOM**，核心是利用 Linux 的 **Copy-on-Write**：

![fork 子进程 dump 机制](images/matrix-memory-forkdump.png)

native 层 `fork_task` 是关键：

```cpp
static int fork_task(const char *task_name, unsigned int timeout) {
    auto *thread = current_thread();
    suspend_runtime(thread);          // ① 暂停 ART 运行时，让堆处于一致快照
    int pid = fork();                  // ② fork：子进程 Copy-on-Write 共享父进程内存页
    if (pid == 0) {
        task_process = true;
        if (timeout != 0) alarm(timeout);   // ③ 子进程超时自杀
        prctl(PR_SET_NAME, task_name);
    } else {
        resume_runtime(thread);        // ④ 父进程立即恢复，几乎不卡顿
    }
    return pid;
}
```

逐步拆解这套机制为什么能"无卡顿 dump"：

| 步骤 | 动作 | 意义 |
| --- | --- | --- |
| ① `suspend_runtime` | 暂停 ART 运行时 | 让堆进入一致状态（此时所有线程已停） |
| ② `fork()` | 复制进程 | 子进程通过 Copy-on-Write **共享父进程的内存页**，相当于拿到一份"冻结"的堆快照，fork 本身只复制页表、极快 |
| ③ `alarm(timeout)` | 子进程超时自杀 | 防止子进程卡死变成僵尸 |
| ④ `resume_runtime` | 父进程恢复 | **父进程只 suspend 了 fork 这一瞬间**，dump 交给子进程异步做 |

对比两种 dump：

| 对比项 | `Debug.dumpHprofData` | fork 子进程 dump |
| --- | --- | --- |
| 卡顿 | 全 dump 期间 suspend 主线程（可能数秒） | 只 suspend fork 一瞬间（毫秒级） |
| 内存 | 无额外开销 | 子进程 Copy-on-Write，父进程多一份页表 |
| 产物 | 直接写文件 | 子进程写文件，父进程 `waitpid` 等待 |
| 限制 | 无 | 仅 API ≤ 31 支持（`FORK_DUMP_SUPPORTED_API_GUARD`） |

`MemoryUtil` 暴露三个 JNI 接口，对应不同 processor 的组合需求：

```kotlin
fun dump(hprofPath, timeout): Boolean          // fork 子进程只 dump（对应 FORK_DUMP）
fun analyze(hprofPath, refKey, timeout): ActivityLeakResult   // fork 子进程只分析
fun dumpAndAnalyze(hprofPath, refKey, timeout): ActivityLeakResult  // fork 子进程 dump+分析（对应 FORK_ANALYSE）
```

fork 后父子进程是隔离的，无法直接共享内存变量，因此**通过文件通信**：子进程用 `update_task_state` / `update_task_error` 把执行状态和错误写到磁盘文件，父进程 `waitTask(pid)`（native `waitpid`）等待退出后读回状态；分析结果则序列化到 result 文件，父进程再 `deserialize`。

> **边界点**：`FORK_DUMP_SUPPORTED_API_GUARD = 31`（Android 12/S）。API > 31 时 fork dump 不再可靠（Android 12 之后 Google 对 `Debug.dumpHprofData` 和 fork 的限制变化），`ForkDumpProcessor.process` 会先 `publishIssue(LEAK_FOUND, NO_DUMP, ...)` 上报"疑似泄漏但没 dump"，再因 API 不支持直接 `return false`。

### 3.3 七种 DumpMode 对比

| DumpMode | Processor | dump 方式 | 分析时机 | 用户感知 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| NO_DUMP | NoDumpProcessor | 不 dump | 不分析 | 无 | 只上报"疑似泄漏" |
| AUTO_DUMP | AutoDumpProcessor | 主进程 `Debug` | 裁剪后交分析器 | Toast + 卡顿 | 测试包 |
| MANUAL_DUMP | ManualDumpProcessor | 主进程 `Debug` | 立即分析 | 通知栏提示 | 日常开发 |
| SILENCE_ANALYSE | SilenceAnalyseProcessor | 主进程 `Debug` | **息屏后**分析 | 无（静默） | 线上静默 |
| FORK_DUMP | ForkDumpProcessor | fork 子进程 | 裁剪后交分析器 | 几乎无 | 线上 |
| FORK_ANALYSE | NativeForkAnalyzeProcessor | fork 子进程 | fork 内立即分析 | 几乎无 | 线上 |
| LAZY_FORK_ANALYZE | LazyForkAnalyzeProcessor | fork 子进程 | **息屏后**分析 | 几乎无 | 线上省电 |

> **易错点**：`ForkAnalyseProcessor` 这个类虽然存在于 `processor/` 包下，但**并未被 `ComponentFactory` 使用**（`FORK_ANALYSE` 走的是 `NativeForkAnalyzeProcessor`）。它是 fork dump 早期版本的遗留，阅读源码时别被误导。`LazyForkAnalyzeProcessor` 和 `SilenceAnalyseProcessor` 的"息屏后分析"是通过注册 `ACTION_SCREEN_OFF` 广播，把耗时的分析推迟到用户不感知的时机，避免前台卡顿。

---

## 四、Hprof 分析：找到泄漏引用链

dump 出 Hprof 后，关键是从"几 GB 的堆对象图"里，找出"GC Roots → 泄漏 Activity"的**最短强引用路径**，这才是开发者真正需要的东西。

### 4.1 ActivityLeakAnalyzer：锚点定位

`ActivityLeakAnalyzer` 不直接找 Activity，而是先找**锚点对象 `DestroyedActivityInfo`**：

```java
private ActivityLeakResult checkForLeak(HeapSnapshot heapSnapshot, String refKey) {
    Snapshot snapshot = heapSnapshot.getSnapshot();
    Instance leakingRef = findLeakingReference(refKey, snapshot);  // ① 锚点定位
    if (leakingRef == null) return ActivityLeakResult.noLeak(...); // 弱引用已被清空 → 假泄漏
    return findLeakTrace(analysisStartNanoTime, snapshot, leakingRef);  // ② 找引用链
}
```

`findLeakingReference` 的定位逻辑：

```java
private Instance findLeakingReference(String key, Snapshot snapshot) {
    ClassObj infoClass = snapshot.findClass("com.tencent.matrix.resource.analyzer.model.DestroyedActivityInfo");
    for (Instance infoInstance : infoClass.getInstancesList()) {
        String keyCandidate = asString(fieldValue(values, "mKey"));
        if (keyCandidate.equals(key)) {                    // ① 按 mKey 匹配
            Instance weakRefObj = fieldValue(values, "mActivityRef");   // ② 取 WeakReference
            return fieldValue(classInstanceValues(weakRefObj), "referent");  // ③ 取 referent = 泄漏 Activity
        }
    }
    throw new IllegalStateException("Could not find weak reference with key " + key);
}
```

**为什么能用这个锚点**：dump 时，`DestroyedActivityInfo` 对象本身还在内存里（它在 `ActivityRefWatcher` 的 `mDestroyedActivityInfos` 队列中被强引用），而它的 `mActivityRef`（弱引用）若 `referent` 仍指向 Activity，就说明这个 Activity 泄漏了。于是「按 `mKey` 在 Hprof 里找到 `DestroyedActivityInfo` → 取 `mActivityRef.referent`」就精准定位到了泄漏的 Activity 实例。

> 若 `leakingRef == null`，说明在"判定泄漏"和"真正 dump"之间，Activity 恰好被 GC 回收了——这是**假泄漏**（false alarm），直接 `noLeak` 返回。

### 4.2 ShortestPathFinder：BFS 最短路径

拿到泄漏 Activity 后，`ShortestPathFinder` 用 **BFS（广度优先搜索）** 从 GC Roots 出发，找第一条到达它的强引用路径——因为 BFS 按层扩展，找到的第一条天然就是最短路径：

```java
public Map<Instance, Result> findPath(Snapshot snapshot, Collection<Instance> targetReferences) {
    clearState();
    enqueueGcRoots(snapshot);          // ① 从所有 GC Roots 出发

    while (!toVisitQueue.isEmpty() || !toVisitIfNoPathQueue.isEmpty()) {
        ReferenceNode node = toVisitQueue.isEmpty() ? toVisitIfNoPathQueue.poll() : toVisitQueue.poll();
        if (targetRefSet.contains(node.instance)) {   // ② 命中目标 → 结束
            results.put(node.instance, new Result(node, node.exclusion != null));
            ...
        }
        if (checkSeen(node)) continue;               // ③ 去重
        // ④ 按节点类型遍历引用
        if (node.instance instanceof RootObj) visitRootObj(node);
        else if (node.instance instanceof ClassObj) visitClassObj(node);          // 静态字段
        else if (node.instance instanceof ClassInstance) visitClassInstance(node); // 实例字段
        else if (node.instance instanceof ArrayInstance) visitArrayInstance(node); // 数组元素
    }
    return results;
}
```

它用**两个队列**实现"先排除已知泄漏、找不到再放宽"的策略：

| 队列 | 含义 | 作用 |
| --- | --- | --- |
| `toVisitQueue` | 不含排除项的节点 | 优先遍历，找到的路径更"可信" |
| `toVisitIfNoPathQueue` | 带排除项的节点（`exclusion != null`） | 只在主队列找不到时兜底，保证总能出结果 |

`enqueue` 里做了多层剪枝，避免遍历爆炸：

```java
private void enqueue(...) {
    if (child == null) return;
    if (isPrimitiveOrWrapperArray(child) || isPrimitiveWrapper(child)) return;  // 跳过原始类型/包装类
    if (toVisitSet.contains(child) || visitedSet.contains(child)) return;       // 去重
    if (canIgnoreStrings && isString(child)) return;                            // 忽略 String
    ...
}
```

找到路径后 `buildReferenceChain` 从泄漏对象一路回溯 `parent` 到 GC Root，构建出人类可读的引用链（形如 `→ mContext → Activity`），每个节点带上引用类型（`INSTANCE_FIELD` / `STATIC_FIELD` / `ARRAY_ENTRY` / `LOCAL`）和持有者类型（`CLASS` / `ARRAY` / `OBJECT` / `THREAD`）。

### 4.3 ExcludedRefs：排除系统已知泄漏

很多"泄漏"其实是 Android 系统自身的 bug（如 `InputMethodManager.mCurRootView`、`AudioManager` 等持有 Activity），上报它们毫无价值。`ExcludedRefs` 维护一组排除规则：

```java
final ExcludedRefs excludedRefs = AndroidExcludedRefs.createAppDefaults(Build.VERSION.SDK_INT, manufacture).build();
```

规则按四个维度匹配（`ShortestPathFinder` 遍历时命中即"标记但不阻断"）：

| 维度 | 匹配目标 | 示例 |
| --- | --- | --- |
| `classNames` | 类名 | `android.view.inputmethod.InputMethodManager` |
| `fieldNameByClassName` | 类.字段 | `InputMethodManager.mCurRootView` |
| `staticFieldNameByClassName` | 类.静态字段 | 某些静态 holder |
| `threadNames` | 线程名 | 某些系统线程的局部变量 |

`Exclusion.alwaysExclude` 决定行为：`alwaysExclude = true` 的引用直接被跳过（不走该分支）；`false` 的进入 `toVisitIfNoPathQueue` 作为备选——**只有当真正找不到无排除路径时，才会把"已知泄漏"路径兜底返回**，并通过 `Result.excludingKnown` 标记出来。这样既排除了系统噪音，又不会因为排除规则太激进而漏报真实泄漏。

![Hprof 分析链路](images/matrix-memory-analyze.png)

---

## 五、Hprof 裁剪：HprofBufferShrinker

一个 Hprof 动辄几百 MB，直接上传/分析都不可行。`HprofBufferShrinker` 的核心洞察是：**分析泄漏引用链只需要"对象图"（引用关系 + 类名 + 字段名），不需要 Bitmap 的像素数据**。而 Android 应用里，Hprof 体积的大头正是 Bitmap 的像素数组（`byte[]`）。

`shrink` 通过**三遍扫描**完成裁剪：

```java
public void shrink(File hprofIn, File hprofOut) throws IOException {
    HprofReader reader = new HprofReader(new BufferedInputStream(is));
    reader.accept(new HprofInfoCollectVisitor());      // 第 1 遍：收集类/字段 ID
    is.getChannel().position(0);
    reader.accept(new HprofKeptBufferCollectVisitor()); // 第 2 遍：收集要保留的 buffer
    is.getChannel().position(0);
    reader.accept(new HprofBufferShrinkVisitor(new HprofWriter(os))); // 第 3 遍：写回裁剪结果
}
```

| 遍 | Visitor | 做什么 |
| --- | --- | --- |
| 1 | `HprofInfoCollectVisitor` | 找出 `Bitmap` 类、`mBuffer`/`mRecycled` 字段、`String` 类、`value` 字段的 ID |
| 2 | `HprofKeptBufferCollectVisitor` | 遍历所有 Bitmap 实例，收集"未回收"的 buffer ID；遍历 String 收集 value ID；所有 primitive array 的数据存 map，最后用 **MD5 去重**（相同内容的 Bitmap 只保留一份） |
| 3 | `HprofBufferShrinkVisitor` | 写回：**丢弃非 Bitmap 的 buffer、丢弃重复的 Bitmap buffer、保留 String 的 value** |

第 2 遍末尾的 MD5 去重逻辑：

```java
public void visitEnd() {
    for (Map.Entry<ID, byte[]> idDataPair : idDataSet) {
        if (!mBmpBufferIds.contains(bufferId)) continue;   // 非 Bitmap buffer 丢弃
        String buffMd5 = DigestUtil.getMD5String(elementData);
        if (mergedBufferId == null) duplicateBufferFilterMap.put(buffMd5, bufferId);
        else mBmpBufferIdToDeduplicatedIdMap.put(bufferId, mergedBufferId);  // 重复 → 指向首个
    }
    mBufferIdToElementDataMap.clear();   // 释放大内存
}
```

第 3 遍写回时，`visitHeapDumpPrimitiveArray` 只保留「去重后首次出现的 Bitmap buffer」和「String 的 value」；重复的 Bitmap 通过 `modifyIdInBuffer` 把 `mBuffer` 字段的引用改写为去重后的 ID，保证对象图不破。

> **为什么保留 String 的 value**：引用链分析需要还原字段名、类名（都是 String），所以 String 的字符数据必须保留。**为什么可以丢弃 Bitmap 像素**：分析引用链根本不需要像素内容，只需知道"这个对象是 Bitmap"即可。这就是裁剪后体积从几百 MB 缩到几 MB 的原理。

![Hprof 裁剪机制](images/matrix-memory-shrink.png)

裁剪后（`AUTO_DUMP` / `FORK_DUMP` 路径），`CanaryWorkerService` 把 `result.info`（含 `sdkVersion`、`manufacturer`、`leakedActivityKey`、`hprofEntry` 等元信息）和裁剪后的 hprof 打包成 zip，再交 `CanaryResultService` 上报。

---

## 六、泄漏后处理：ActivityLeakFixer

除了"检测 + 分析"，Matrix 还提供"**主动修复**"——在 Activity 销毁时就地切断已知的泄漏引用，从源头减少泄漏。`ActivityLeakFixer` 覆盖了四类高频系统泄漏：

| 修复方法 | 修复的泄漏 | 原理 |
| --- | --- | --- |
| `fixInputMethodManagerLeak` | `InputMethodManager` 持有 View 导致 Activity 无法回收 | 反射清空 `mCurRootView` / `mServedView` / `mNextServedView` |
| `fixViewLocationHolderLeakApi28` | Android P 的 `ViewLocationHolder.mRoot` 静态池 | 用 32 个 dummy View 填充静态池（规避反射限制） |
| `unbindDrawables` | Drawable 的 `callback` 反引用 Activity | 递归解绑 Drawable + 清空各类控件的监听/背景 |
| `fixTextWatcherLeak` | `EditText` 的 `mListeners` 持有 TextWatcher | 反射清空 `TextView.mListeners` |

其中 `fixInputMethodManagerLeak` 最典型，逐字段判断"是不是指向我"再切断：

```java
public static void fixInputMethodManagerLeak(Context destContext) {
    InputMethodManager imm = (InputMethodManager) destContext.getSystemService(Context.INPUT_METHOD_SERVICE);
    String[] viewFieldNames = {"mCurRootView", "mServedView", "mNextServedView"};
    for (String name : viewFieldNames) {
        Field f = imm.getClass().getDeclaredField(name);
        f.setAccessible(true);
        Object obj = f.get(imm);
        if (obj instanceof View && ((View) obj).getContext() == destContext) {
            f.set(imm, null);   // 断开 GC 路径
        }
    }
}
```

`unbindDrawables` 则是递归遍历整棵 View 树，对每个控件类型做针对性 recycle（清 listener、清 background、清 adapter、清 Drawable 的 callback），`recycleViewGroup` 里再递归处理子 View。这套"防御性清理"能显著减少日常泄漏，但代价是 Activity 销毁时的额外开销（源码里注释了 `cleanContextOfView` 因可能 crash 被注释掉）。

---

## 七、内存用量监控：matrix-memory-canary

与 resource-canary 的"找泄漏对象"不同，`matrix-memory-canary` 监控的是"**内存用量是否超标**"：在**进程/应用进入后台**（staged / deep background）后定时采样，连续超阈值才告警。它不 dump、不找引用链，只回答一个问题——「**这个进程/应用的内存是不是快爆了**」。

### 7.1 三大采集器与装配

`MemoryCanaryPlugin.start()` 按「是否 supervisor 进程」分发，共三类组件：

```kotlin
override fun start() {
    ...
    memoryCanaryConfig.apply {
        val isSupervisor = safeLet(tag, defVal = false) { ProcessSupervisor.isSupervisor }
        if (isSupervisor) {
            AppBgSumPssMonitor.init(appBgSumPssMonitorConfigs)   // 只有 supervisor 进程跑
        }
        processBgMemoryMonitorConfigs.forEach {
            ProcessBgMemoryMonitor(it).init()                      // 每个进程都跑
        }
        TrimMemoryNotifier.init(trimMemoryConfig)                  // 默认关闭
    }
}
```

| 采集器 | 运行位置 | 采集对象 | 默认是否开启 |
| --- | --- | --- | --- |
| `ProcessBgMemoryMonitor` | **每个进程** | 本进程 java / native / debugPss / amsPss 四维 | 是 |
| `AppBgSumPssMonitor` | **仅 supervisor 进程** | 本应用**所有进程**的 PSS 求和 | 是（阈值默认 `Long.MAX_VALUE` 不告警） |
| `TrimMemoryNotifier` | 每进程（可分四级） | 系统 `onTrimMemory`/`onLowMemory` 事件 | 否（`enable = false`） |

`supervisor` 是 Matrix 多进程架构下的「主进程」（负责汇总的那个进程，见 `ProcessSupervisor`）。多进程求和这种全局指标只能由它来做，所以 `AppBgSumPssMonitor` 只挂在 supervisor 上。

### 7.2 内存指标名词：VSS、RSS、PSS、USS

先厘清这几个高频名词，否则下面四维指标会看得一头雾水：

| 指标 | 全称 | 含义 | Android 里的用途 |
| --- | --- | --- | --- |
| VSS | Virtual Set Size | 进程申请的**虚拟地址空间**总量，含未真正占用的保留空间、共享库映射 | 数值虚高，基本不用于判断压力 |
| RSS | Resident Set Size | 进程实际占用的**物理内存**，含共享库物理页 | 多进程会重复计入同一份共享库，求和虚高 |
| PSS | Proportional Set Size | RSS 基础上，把**共享内存按共享进程数均摊** | **Android 判断内存占用的标准**，LMK 就看 PSS |
| USS | Unique Set Size | 进程**独占**的物理内存（不含任何共享） | 杀掉进程真正能释放的量，衡量私有泄漏最准 |

大小关系恒成立：`VSS ≥ RSS ≥ PSS ≥ USS`。

再区分两组容易混的：

| 指标 | 归属 | 采集方式 | 泄漏特征 |
| --- | --- | --- | --- |
| Java Heap | ART/Dalvik 虚拟机堆 | `Runtime.totalMemory() - freeMemory()` | GC 可回收，泄漏靠 resource-canary 找引用链 |
| Native Heap | C/C++ 层 `malloc/new` 堆 | `Debug.getNativeHeapAllocatedSize()` | **不受 Java GC 直接管理**，泄漏更难发现（JNI、OpenGL、API26+ 的 Bitmap 等） |

而 PSS 又有「**两个口径**」，是 Matrix 同时采两份的原因：

| 指标 | 采集方式 | 数据来源 | 用途 |
| --- | --- | --- | --- |
| `debugPss` | 进程自己调 `Debug.getMemoryInfo()` | 现读 `/proc/self/smaps` 计算，字段细（java/native/graphic/code/stack 各多少） | 自诊断，拆解"内存花在哪" |
| `amsPss` | Binder 问 `ActivityManager.getProcessMemoryInfo(pid)` | AMS 缓存的 `/proc/<pid>/smaps` | **系统 LMK 判死刑的依据**，与系统口径一致 |

两者统计口径、采样时机不同，数值可能略有差异。`PssInfo` 的细分字段来自 `Debug.MemoryInfo.memoryStats`：`totalPssK` 加 `pssJavaK / pssNativeK / pssGraphicK / pssSystemK / pssSwapK / pssCodeK / pssStackK / pssPrivateOtherK`，分别对应 `summary.java-heap / native-heap / graphics / system / total-swap / code / stack / private-other`。

### 7.3 本进程监控：ProcessBgMemoryMonitor

默认配置（`ProcessBgMemoryMonitorConfig`）：

```kotlin
class ProcessBgMemoryMonitorConfig(
    val enable: Boolean = true,
    val bgStatefulOwner: IBackgroundStatefulOwner = ProcessStagedBackgroundOwner,
    val checkInterval: Long = TimeUnit.MINUTES.toMillis(3),   // 3 分钟
    javaThresholdByte: Long = 250 * 1024 * 1024L,             // java 堆 250MB
    nativeThresholdByte: Long = 500 * 1024 * 1024L,           // native 500MB
    amsPssThresholdK: Long = 1024 * 1024,                     // amsPss 1GB
    debugPssThresholdK: Long = 1024 * 1024,                   // debugPss 1GB
    checkTimes: Int = 3,                                       // 连续 3 次
    val callback: (memInfo: MemInfo) -> Unit = { /* do report */ },
)
```

`MemoryCanaryConfig` 默认给 `ProcessBgMemoryMonitor` 配了**两个** bgStatefulOwner（`ProcessStagedBackgroundOwner` + `ProcessDeepBackgroundOwner`），即"阶段性后台"和"深度后台"两个阶段各自独立监控。

「**只在后台采样**」是关键省电设计——`observeForever` 监听后台状态，进入后台才 `postDelayed`，退出后台就 `removeCallbacks`：

```kotlin
fun init() {
    config.bgStatefulOwner.observeForever(object : IStateObserver {
        override fun on()  { runningHandler.postDelayed(delayCheckTask, config.checkInterval) }
        override fun off() { runningHandler.removeCallbacks(delayCheckTask) }
    })
}
```

`check()` 一次采样四维，任一连续超阈值即 `callback(memInfo)` 上报：

```kotlin
private fun check() {
    val memInfo = MemInfo.getCurrentProcessFullMemInfo()   // 一次拿全四维
    var shouldCallback = false
    val overThreshold = config.run {
        arrayOf(
            "java"     to javaThresholdByte.check(memInfo.javaMemInfo!!.usedByte) { shouldCallback = true },
            "native"   to nativeThresholdByte.check(memInfo.nativeMemInfo!!.usedByte) { shouldCallback = true },
            "debugPss" to debugPssThresholdK.check(memInfo.debugPssInfo!!.totalPssK.toLong()) { shouldCallback = true },
            "amsPss"   to amsPssThresholdK.check(memInfo.amsPssInfo!!.totalPssK.toLong()) { shouldCallback = true }
        ).any { it.second }
    }
    if (overThreshold && shouldCallback) config.callback.invoke(memInfo)
}
```

四维指标来源（`MemInfo.getCurrentProcessFullMemInfo()` → `MemInfoFactory`）：

| 字段 | 采集 | 含义 |
| --- | --- | --- |
| `javaMemInfo.usedByte` | `Runtime.totalMemory() - freeMemory()` | Java 堆已用 |
| `nativeMemInfo.usedByte` | `Debug.getNativeHeapAllocatedSize()` | Native 堆已分配 |
| `debugPssInfo.totalPssK` | `Debug.getMemoryInfo()` | 本进程 PSS（自诊断口径） |
| `amsPssInfo.totalPssK` | `ActivityManager.getProcessMemoryInfo(pid)` | 本进程 PSS（系统口径） |

### 7.4 去抖算法：Threshold

`Threshold.check` 是「连续 N 次超阈值才告警」的去抖核心。真实实现比"简单计数"多一个**最小采样间隔**（之前文档的简化版漏了这点）：

```kotlin
internal data class Threshold(
    private val size: Long,
    private val checkTimes: Int = 3,
    private val checkInterval: Long = 0,   // 两次采样最小间隔
) {
    private var check = 0
    private var lastCheckTime = 0L

    internal fun check(size: Long, cb: () -> Unit): Boolean {
        val current = System.currentTimeMillis()
        val lastCheckToNow = current - lastCheckTime
        lastCheckTime = current
        val over = size > this.size
        if (over && lastCheckToNow > checkInterval && check < checkTimes && ++check == checkTimes) {
            cb.invoke()   // 连续 checkTimes 次超阈值 → 才回调
        } else if (!over && lastCheckToNow > checkInterval && check < checkTimes) {
            check = 0     // 回落 → 清零
        }
        return over && lastCheckToNow > checkInterval
    }
}
```

三个机制：

| 机制 | 作用 |
| --- | --- |
| `checkTimes` | 连续 N 次超阈值才算，瞬时抖动不告警 |
| `checkInterval` | 两次采样间隔小于它时**不累加**，防止高频采样把"瞬间超"误判成"持续超" |
| 回落清零 | 一旦低于阈值，计数归零，重新累计 |

为什么 amsPss 专门设了 5 分钟间隔？看配置：

```kotlin
internal val amsPssThresholdK =
    amsPssThresholdK.asThreshold(checkTimes, TimeUnit.MINUTES.toMillis(5))  // 5min 最小间隔
internal val debugPssThresholdK = debugPssThresholdK.asThreshold(checkTimes) // 无间隔
```

因为 AMS 的 PSS 数据本身有**采样缓存/延迟**（不是实时值），短时间连读几次可能读到同一个旧值，导致"假连续"。加 5 分钟间隔，确保每次累加的都是"相隔足够久的新采样"，去抖更真实。

### 7.5 多进程求和：AppBgSumPssMonitor

只在 supervisor 进程执行，把本应用**所有进程**（含子进程）的 PSS 加起来判断整体内存：

```kotlin
private fun check() {
    val amsMemInfos   = MemInfo.getAllProcessPss()                            // AMS 批量查所有进程 PSS
    val debugMemInfos = ProcessSupervisor.getAllProcessMemInfo() ?: emptyArray() // IPC 汇总各子进程 debugPss
    val amsPssSum   = amsMemInfos.sumBy { it.amsPssInfo!!.totalPssK }
    val debugPssSum = debugMemInfos.filter { it.processInfo != null && it.debugPssInfo != null }
        .sumBy { it.debugPssInfo!!.totalPssK }
    configs.forEach { config ->
        val extraPssInfo = config.extraPssFactory()   // 补充额外进程（如 isolate）
        val extraPssSum  = extraPssInfo.sumBy { it.amsPssInfo!!.totalPssK }
        val over = arrayOf(
            "amsPss"   to config.amsPssThresholdKB.check((amsPssSum + extraPssSum).toLong()) { shouldCallback = true },
            "debugPss" to config.debugPssThresholdKB.check((debugPssSum + extraPssSum).toLong()) { shouldCallback = true }
        ).any { it.second }
        if (over && shouldCallback) config.callback.invoke(amsPssSum + extraPssSum, debugPssSum + extraPssSum, ...)
    }
}
```

两条采集链路对比：

| 链路 | 方法 | 原理 |
| --- | --- | --- |
| amsPss 求和 | `MemInfo.getAllProcessPss()` | `runningAppProcesses` 过滤出本 uid、本包名前缀的进程 → `ActivityManager.getProcessMemoryInfo(pidArray)` 批量查 |
| debugPss 求和 | `ProcessSupervisor.getAllProcessMemInfo()` | supervisor 通过 **IPC** 让每个子进程自己采 `Debug.getMemoryInfo()`，再汇总回传 |

`extraPssFactory` 是预留口（默认 `{ emptyArray() }`），用于把 AMS 查不到的特殊进程（如 `isolate` 隔离进程）的 PSS 手动补进来。默认两个阈值都是 `Long.MAX_VALUE`（不告警），需要业务方按自己 App 的多进程内存预算自定义。

### 7.6 系统 trim 转发：TrimMemoryNotifier

默认 `enable = false`。开启后，它把系统的内存紧张信号**转发**给注册的回调，并**主动触发一次 GC**：

```kotlin
private fun ArrayList<TrimCallback>.systemTrim(level: Int) {
    copy.forEach { it.systemTrim(level) }
    Runtime.getRuntime().gc()   // 系统告急 → 主动释放一波
}
```

- `ComponentCallbacks2.onTrimMemory(level)` / `onLowMemory()` → 转成 `systemTrim(level)`。
- 分级 `TrimTask`：`ProcessStagedBg` / `ProcessDeepBg` / `AppStagedBg` / `AppDeepBg`，进入相应后台阶段延迟 `delayMillis`（默认 1 分钟）后触发 `backgroundTrim()`。
- 带**频率限制**：`lastTrimTimeMillis` + `trimCounter`（最多 10 次），避免被系统高频 trim 反复打。

> 与 resource-canary 定位互补：一个回答「**哪个 Activity 泄漏了、引用链是什么**」，一个回答「**这个进程/应用内存是不是快爆了**」。两者都只在后台低频采样，符合线上可用的原则。

---

## 八、上报链路

`BaseLeakProcessor.publishIssue` 是统一的泄漏上报入口，把泄漏信息组装成 `Issue` 交给 `ResourcePlugin.onDetectIssue`：

```java
final protected void publishIssue(int issueType, DumpMode dumpMode, String activity, String refKey, String detail, String cost, int retryCount, String hprofPath) {
    Issue issue = new Issue(issueType);
    JSONObject content = new JSONObject();
    content.put(ISSUE_DUMP_MODE, dumpMode.name());
    content.put(ISSUE_ACTIVITY_NAME, activity);
    content.put(ISSUE_REF_KEY, refKey);        // 泄漏 Activity 的 key
    content.put(ISSUE_LEAK_DETAIL, detail);    // 引用链文本
    content.put(ISSUE_COST_MILLIS, cost);
    content.put(ISSUE_HPROF_PATH, hprofPath);
    issue.setContent(content);
    getWatcher().getResourcePlugin().onDetectIssue(issue);   // 汇入 Matrix 统一上报
}
```

Issue 类型（`SharePluginInfo.IssueType`）覆盖了全链路各环节：

| 类型 | 含义 |
| --- | --- |
| `LEAK_FOUND` | 找到泄漏（含引用链） |
| `ERR_FILE_NOT_FOUND` | Hprof 文件创建失败 |
| `ERR_UNSUPPORTED_API` | fork dump 不支持的 API |
| `ERR_ANALYSE_OOM` | 分析过程 OOM |
| `ERR_EXCEPTION` | 其他异常 |

`AUTO_DUMP` / `FORK_DUMP` 路径还要经过 `CanaryWorkerService`（`MatrixJobIntentService`）异步完成"裁剪 + 打包 + 上报"，避免在主线程/监控线程做重活。

---

## 附：高频速记

- **两大模块**：`matrix-resource-canary`（泄漏检测，主体）+ `matrix-memory-canary`（用量监控）。
- **用量监控三采集器**：`ProcessBgMemoryMonitor`（每进程，java/native/debugPss/amsPss 四维）+ `AppBgSumPssMonitor`（仅 supervisor，多进程 PSS 求和）+ `TrimMemoryNotifier`（默认关，转发系统 trim + 主动 GC）。
- **内存指标**：VSS≥RSS≥PSS≥USS，LMK 看 PSS；Java 堆（`Runtime.totalMemory-freeMemory`）vs Native 堆（`Debug.getNativeHeapAllocatedSize`）；debugPss 自诊断、amsPss 对齐系统口径。
- **判定泄漏**：`ActivityRefWatcher` 用 `WeakReference` 指向销毁的 Activity，`triggerGc` 后弱引用仍在 → 疑似泄漏；`Debug.isDebuggerConnected()` 时跳过；默认最多重检测 **10 次**确认。
- **GC 性能控制（注意 `Runtime.gc()` 是全局 STW）**：低敏感时机（销毁后 2s / 后台）+ 独立 `HandlerThread` 调度 + 限频（前台 1min/后台 20min 扫描，NO_DUMP 两次 GC ≥ 30s）；真正秒级卡顿是 `dumpHprofData`，由 fork dump 解决。
- **上报去重 + 省电**：`FilePublisher` 按 Activity 类名去重、24h 过期、SP 持久化；队列空时 `wait()` 休眠、销毁时 `notifyAll()` 唤醒。
- **锚点契约**：`DestroyedActivityInfo` 的类名 + `mKey`/`mActivityRef` 字段名硬编码在分析器里，改名字必须同步。
- **七种 DumpMode**：NO_DUMP / AUTO_DUMP / MANUAL_DUMP / SILENCE_ANALYSE / FORK_DUMP / FORK_ANALYSE(NativeForkAnalyzeProcessor) / LAZY_FORK_ANALYZE。
- **fork dump 精髓**：`suspend_runtime` → `fork`（Copy-on-Write）→ 父进程 `resume_runtime`，子进程异步 dump，父子通过文件通信；仅 API ≤ 31 支持。
- **分析引用链**：`ActivityLeakAnalyzer` 按 `mKey` 定位 `DestroyedActivityInfo` → 取 `mActivityRef.referent` 得泄漏 Activity；`ShortestPathFinder` BFS 从 GC Roots 找最短强引用路径，双队列实现"先排除已知泄漏、找不到再放宽"。
- **裁剪 Hprof**：`HprofBufferShrinker` 三遍扫描，丢弃非 Bitmap buffer + MD5 去重 Bitmap + 保留 String value，体积从几百 MB 缩到几 MB。
- **修复**：`ActivityLeakFixer` 清 InputMethodManager / ViewLocationHolder / unbindDrawables / TextWatcher 四类系统泄漏。
- **关键类**：`ResourcePlugin`（装配）→ `ActivityRefWatcher`（监控）→ `BaseLeakProcessor` 七子类（dump 策略）→ `ActivityLeakAnalyzer` + `ShortestPathFinder`（分析）→ `HprofBufferShrinker`（裁剪）→ `ActivityLeakFixer`（修复）。
