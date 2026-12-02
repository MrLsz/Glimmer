# Matrix Android 卡顿监控方案详解

> 腾讯微信开源的 APM 框架 Matrix，其 `matrix-trace-canary` 模块通过「Looper 消息监控 + 编译期方法插桩 + 帧回调监控」三根支柱，在卡顿发生时精确回溯出「是哪个方法、耗时多少毫秒」，而不只是 dump 一份当前线程栈。本文基于源码逐层拆解其原理、数据编码、还原算法、上报链路与工程取舍。

## 目录

- [一、定位与整体架构](#一定位与整体架构)
- [二、核心监测机制：三大支柱](#二核心监测机制三大支柱)
  - [2.1 LooperMonitor：消息级监控](#21-loopermonitor消息级监控)
  - [2.2 AppMethodBeat：方法级心跳](#22-appmethodbeat方法级心跳)
  - [2.3 UIThreadMonitor：帧回调监控](#23-uithreadmonitor帧回调监控)
- [三、编译期插桩：methodId 分配与映射](#三编译期插桩methodid-分配与映射)
- [四、卡顿定位：EvilMethodTracer](#四卡顿定位evilmethodtracer)
- [五、帧率监控：FrameTracer](#五帧率监控frametracer)
- [六、ANR 监控：LooperAnrTracer 与 SignalAnrTracer](#六anr-监控looperanrtracer-与-signalanrtracer)
- [七、启动耗时：StartupTracer](#七启动耗时startuptracer)
- [八、其他专项：触摸 / IdleHandler / 线程](#八其他专项触摸--idlehandler--线程)
- [九、数据编码、还原与上报链路](#九数据编码还原与上报链路)
- [十、与 BlockCanary 对比](#十与-blockcanary-对比)
- [十一、优缺点与选型建议](#十一优缺点与选型建议)
- [附：高频速记](#附高频速记)

---

## 一、定位与整体架构

### 1.1 模块定位

Matrix 是微信团队开源的 APM 框架，Android 端按能力拆分为多个 canary 模块：

| 模块                       | 职责                               |
| ------------------------ | -------------------------------- |
| `matrix-trace-canary`    | **卡顿 / ANR / 掉帧 / 启动耗时监控**（本文主角） |
| `matrix-io-canary`       | IO 监控（文件 IO、Buffer 泄漏）           |
| `matrix-memory-canary`   | 内存监控                             |
| `matrix-resource-canary` | Activity 泄漏、重复 Bitmap            |
| `matrix-battery-canary`  | 电量 / 后台线程定位                      |

卡顿监控全部收敛在 `matrix-trace-canary` 模块内，对外入口只有一个 `TracePlugin`，内部文件结构：

```
matrix-trace-canary/src/main/java/com/tencent/matrix/trace/
├── TracePlugin.java              # 插件入口，装配所有 Tracer
├── config/
│   ├── TraceConfig.java          # 运行配置（Builder 模式 + 动态下发）
│   └── SharePluginInfo.java      # 上报字段常量
├── constants/Constants.java      # 阈值 / 缓冲 / 时间常量
├── core/
│   ├── LooperMonitor.java        # 支柱一：Looper 消息监控
│   ├── AppMethodBeat.java        # 支柱二：方法级心跳
│   └── UIThreadMonitor.java      # 支柱三：帧回调监控（@Deprecated）
├── hacker/ActivityThreadHacker.java  # 劫持系统 Handler
├── items/MethodItem.java         # 还原后的方法节点
├── tracer/                       # 八大 Tracer
│   ├── Tracer.java / ITracer.java
│   ├── EvilMethodTracer.java     # 卡顿定位
│   ├── FrameTracer.java          # 帧率
│   ├── LooperAnrTracer.java      # ANR（看门狗）
│   ├── SignalAnrTracer.java      # ANR（信号）
│   ├── StartupTracer.java        # 启动
│   ├── TouchEventLagTracer.java  # 触摸
│   ├── IdleHandlerLagTracer.java # IdleHandler
│   └── ThreadTracer.java         # 线程优先级
└── util/TraceDataUtils.java      # 心跳数据 → 方法栈还原
```

编译期插桩则在另一个模块 `matrix-gradle-plugin`：

```
matrix-gradle-plugin/src/main/java/com/tencent/matrix/trace/
├── MethodCollector.java          # 收集方法、分配 methodId、生成映射
├── MethodTracer.java             # ASM 字节码注入 i/o
├── TraceBuildConstants.java      # 插桩目标类 / 方法常量
├── item/TraceMethod.java         # 方法描述（id/access/类/名/描述符）
└── retrace/MappingCollector.java # 配合混淆 mapping 反解
```

### 1.2 TracePlugin：装配中心与状态机

`TracePlugin` 继承 Matrix 的 `Plugin` 基类。`Plugin` 是一个带状态机的抽象类：

```java
// Plugin 状态常量
public static final int PLUGIN_CREATE    = 0x00;
public static final int PLUGIN_INITED    = 0x01;
public static final int PLUGIN_STARTED   = 0x02;
public static final int PLUGIN_STOPPED   = 0x04;
public static final int PLUGIN_DESTROYED = 0x08;
```

`start()` / `stop()` / `destroy()` 都做了状态合法性校验（例如 `start` 前必须先 `init`，重复 `start` 会抛异常）。`TracePlugin` 本身不检测卡顿，只负责「按配置装配并启停各 Tracer」：

```java
// TracePlugin.init()：先 new 出各 Tracer 实例
looperAnrTracer = new LooperAnrTracer(traceConfig);
frameTracer      = new FrameTracer(traceConfig);
evilMethodTracer = new EvilMethodTracer(traceConfig);
startupTracer    = new StartupTracer(traceConfig);

// TracePlugin.start()：全部切到主线程执行，再按配置启动
if (sdkInt < Build.VERSION_CODES.N && willUiThreadMonitorRunning(traceConfig)) {
    if (!UIThreadMonitor.getMonitor().isInit()) {
        UIThreadMonitor.getMonitor().init(traceConfig);   // < N 需要反射 Choreographer
    }
}
if (traceConfig.isAppMethodBeatEnable()) AppMethodBeat.getInstance().onStart();
else AppMethodBeat.getInstance().forceStop();
UIThreadMonitor.getMonitor().onStart();

if (traceConfig.isAnrTraceEnable())       looperAnrTracer.onStartTrace();
if (traceConfig.isIdleHandlerTraceEnable()) idleHandlerLagTracer.onStartTrace();
if (traceConfig.isTouchEventTraceEnable())  touchEventLagTracer.onStartTrace();
if (traceConfig.isSignalAnrTraceEnable())   signalAnrTracer.onStartTrace();
if (traceConfig.isFPSEnable())            frameTracer.onStartTrace();
if (traceConfig.isEvilMethodTraceEnable()) evilMethodTracer.onStartTrace();
if (traceConfig.isStartupEnable())        startupTracer.onStartTrace();
```

每个 `Tracer` 实现统一的 `ITracer` 接口（`isAlive / onStartTrace / onCloseTrace`），基类 `Tracer` 用 `synchronized` 保证 `onAlive()` / `onDead()` 只触发一次。

### 1.3 整体架构图

![Matrix 卡顿监控整体架构](images/matrix-trace-overview.png)

从上图可见，整个方案分四层：

| 层     | 角色        | 关键类                                               |
| ----- | --------- | ------------------------------------------------- |
| 编译期   | 埋点 + 生成映射 | `MethodCollector`、`MethodTracer`                  |
| 运行时支柱 | 感知数据源     | `LooperMonitor`、`AppMethodBeat`、`UIThreadMonitor` |
| 监控场景  | 判定 + 定位   | 八大 `Tracer`                                       |
| 上报    | 归一化       | `Issue` → `plugin.onDetectIssue`                  |

**核心思想一句话**：`LooperMonitor` 负责「发现超时」，`AppMethodBeat` 负责「提供卡顿期间的方法耗时证据」，各 `Tracer` 负责「按场景把证据还原成人能看懂的问题」。

---

## 二、核心监测机制：三大支柱

### 2.1 LooperMonitor：消息级监控

#### 2.1.1 原理：劫持 Looper 的 Printer

Android 的 `Looper.loop()` 在 `dispatchMessage()` 前后会调用 `mLogging.println()` 各打一行日志：

```java
// android.os.Looper#loop() 内部（示意）
printer.println(">>>>> Dispatching to " + msg.target + " " + msg.callback);
msg.target.dispatchMessage(msg);
printer.println("<<<<< Finished to " + msg.target + " " + msg.callback);
```

Matrix 通过 `Looper.setMessageLogging()` 把默认 `Printer` 换成自己的 `LooperPrinter`，从而拿到每一条消息的精确起止时间戳：

```java
// LooperMonitor.LooperPrinter#println()
public void println(String x) {
    if (null != origin) origin.println(x);   // ① 转发给原 Printer，不影响系统行为
    if (!isHasChecked) {
        isValid = x.charAt(0) == '>' || x.charAt(0) == '<';  // ② 判断是开始还是结束
        isHasChecked = true;
    }
    if (isValid) {
        dispatch(x.charAt(0) == '>', x);     // ③ isBegin = 首字符是 '>'
    }
}
```

`dispatch(boolean isBegin, String log)` 会遍历所有注册的 `ILooperListener`，在 `isBegin` 时回调 `onDispatchBegin(log)`，否则回调 `onDispatchEnd(log, beginNs, endNs)`。`DispatchListenerWrapper` 负责记录 `beginNs` 并算出每条消息的耗时。

![LooperMonitor 原理](images/matrix-looper-printer.png)

#### 2.1.2 消息历史队列

`LooperMonitor` 在后台维护两个队列，用于 ANR 时还原「卡顿前都在处理哪些消息」：

| 队列             | 容量   | 用途                           |
| -------------- | ---- | ---------------------------- |
| `anrHistoryMQ` | 200  | 历史消息（log + 耗时），ANR 时回溯       |
| `recentMsgQ`   | 5000 | 密集消息记录（`denseMsgTracer` 开启时） |

每条消息记录为一个内部类 `M`，含消息日志 `l` 与耗时 `d`：

```java
public static class M {
    public String l;   // 消息日志（">>> Dispatching to ..." 原文）
    public long d;     // 耗时 ms
}
```

#### 2.1.3 对抗与兼容（工程细节）

1. **Printer 被替换对抗**：`LooperMonitor` 实现了 `MessageQueue.IdleHandler`，在 `queueIdle()` 里每 60s（`CHECK_TIME`）检查一次 `mLogging` 是否还是自己的 Printer，若被其他库替换则 `resetPrinter()` 重新抢占。
2. **跨 ClassLoader 场景**：若发现原 Printer 与自己的 Printer 是不同 ClassLoader 加载的同名类，会主动放弃（`return`），避免「转发 → 自己 → 转发」的死循环。
3. **低版本兼容**：API < M 时 `looper.getQueue()` 尚未公开，需要反射 `mQueue` 字段来 `addIdleHandler` / `removeIdleHandler`。

> 易错点：`Printer.println` 判断「开始 / 结束」依赖「首字符是 `>` 还是 `<`」。这是 Android `Looper` 的约定，但若有其他库也依赖同样的字符串格式，可能互相干扰——这正是 Matrix 做「60s 自检 + 抢占」的原因。


### 2.2 AppMethodBeat：方法级心跳

这是 Matrix 区别于 BlockCanary 的**核心武器**。它不实时 dump 线程栈，而是在每个方法进入 / 退出时打一个「心跳」到内存环形缓冲里，卡顿发生时再从缓冲里回溯。

#### 2.2.1 状态机与懒加载

`AppMethodBeat` 内部有一套状态机：

```java
private static final int STATUS_DEFAULT       = Integer.MAX_VALUE; // 未启动
private static final int STATUS_STARTED       = 2;                 // 运行中
private static final int STATUS_READY         = 1;                 // 就绪（插桩已注入但尚未 start）
private static final int STATUS_STOPPED       = -1;                // 已停止
private static final int STATUS_EXPIRED_START = -2;                // 启动超时
private static final int STATUS_OUT_RELEASE   = -3;                // 已释放
```

第一次被插桩代码调用 `i(id)` 时（`status == STATUS_DEFAULT`），会触发 `realExecute()`：注册 Looper 监听、hack 系统 Handler、启动后台计时线程，并把状态切到 `STATUS_READY`。这保证了**不启用卡顿监控时，插桩代码几乎是零开销的 return**。

#### 2.2.2 数据写入：一个 long 编码心跳

编译期注入的 `AppMethodBeat.i(id)` / `AppMethodBeat.o(id)` 只做「位运算 + 数组赋值」：

```java
// AppMethodBeat.i(int methodId) —— 方法进入
public static void i(int methodId) {
    if (status <= STATUS_STOPPED) return;      // 未启用，直接返回
    if (methodId >= METHOD_ID_MAX) return;
    if (status == STATUS_DEFAULT) { realExecute(); status = STATUS_READY; }  // 懒初始化

    long threadId = Thread.currentThread().getId();
    if (threadId == sMainThreadId) {           // 只记录主线程
        if (sIndex < BUFFER_SIZE) mergeData(methodId, sIndex, true);
        else { sIndex = 0; mergeData(methodId, sIndex, true); }  // 环形覆盖
        ++sIndex;
    }
}

// mergeData：把一个「事件」编码进一个 long
private static void mergeData(int methodId, int index, boolean isIn) {
    if (methodId == AppMethodBeat.METHOD_ID_DISPATCH) {
        sCurrentDiffTime = SystemClock.uptimeMillis() - sDiffTime;  // 消息边界强制校准
    }
    long trueId = 0L;
    if (isIn) trueId |= 1L << 63;                 // bit63：进入标志
    trueId |= (long) methodId << 43;              // bit43~62：methodId（20 位）
    trueId |= sCurrentDiffTime & 0x7FFFFFFFFFFL;  // bit0~42：相对时间（43 位）
    sBuffer[index] = trueId;
}
```

![AppMethodBeat 数据编码](images/matrix-methodbeat-encoding.png)

**一个 long 的编码布局**：

| 位段          | 含义                      | 取值范围                         |
| ----------- | ----------------------- | ---------------------------- |
| bit 63      | 进入（1）/ 退出（0）            | 1 bit                        |
| bit 43 ~ 62 | methodId                | 20 bit，最多 `0xFFFFF`（约 104 万） |
| bit 0 ~ 42  | 相对时间（距 `sDiffTime` 的偏移） | 43 bit                       |

#### 2.2.3 时间开销优化

`SystemClock.uptimeMillis()` 本身是一次系统调用，如果每个方法都调一次，插桩开销会很大。Matrix 的解法是：

1. **相对时间**：用后台线程每 5ms（`TIME_UPDATE_CYCLE_MS`）更新一次全局 `sCurrentDiffTime = uptimeMillis() - sDiffTime`，插桩点只需读一个 `volatile long`；
2. **主线程过滤**：非主线程调用直接 `return`；
3. **dispatch 边界校准**：`METHOD_ID_DISPATCH`（消息分发的 id）进入时强制刷新一次 `sCurrentDiffTime`，保证跨消息的时间不会漂移。

从而把单次插桩成本压到「一次内存读 + 几次位运算 + 一次数组写」。

#### 2.2.4 回溯机制（IndexRecord）

卡顿是「事后」才被发现的，所以需要在「发现卡顿的当下」回溯「卡顿期间」的数据。两个关键 API：

```java
IndexRecord maskIndex(String source)  // 记下「当前已写到的位置」，作为回溯起点
long[] copyData(IndexRecord start)    // 取出「起点 → 当前位置」这一段数据
```

**用一个具体例子说明「记录 → 回溯」全过程**（真实缓冲是 100 万，为方便举例简化为容量 8）：

编译期给 `Handler.dispatchMessage` 分配了固定 id，所以每条消息的方法心跳都被 `i(dispatch)` / `o(dispatch)` 包裹。假设主线程依次处理两条消息：

**第 1 步 · 记录**：消息 1（很快）调用 `loadData()`，其内部又调 `parseJson()`。AppMethodBeat 依次往环形缓冲 `sBuffer` 写：

```
index:  0             1             2          3           4             5
写入:  i(dispatch)  i(loadData)  i(parse)   o(parse)   o(loadData)  o(dispatch)
        └────────────────────── 消息1 的方法记录 ──────────────────────┘
```

消息 1 结束后，写入指针 `sIndex = 6`（下一个待写位置）。

**第 2 步 · 卡顿开始，记起点**：消息 2 的 `dispatchBegin` 时刻，`EvilMethodTracer` 调用 `maskIndex`，它记录的是 `index = sIndex - 1 = 5`（即消息 1 的末尾 `o(dispatch)`），把这个 `5` 存进一个 `IndexRecord`。

**第 3 步 · 卡顿发生，继续写**：消息 2（卡顿 900ms）调用 `drawView()`，其内部又调 `layout()`，继续往缓冲写：

```
index:  6             7             8             9            10
写入:  i(dispatch)  i(drawView)  i(layout)    o(layout)    o(drawView) ...
```

**第 4 步 · 卡顿结束，回溯**：消息 2 的 `dispatchEnd` 时刻，`900ms >= 700ms`，触发 `copyData(startRecord)`：

```java
public long[] copyData(IndexRecord startRecord) {
    return copyData(startRecord, new IndexRecord(sIndex - 1));  // 终点 = 当前最后写入位置
}
```

于是取出区间 `[5, 10]` 的 6 个 long，即 `{o(dispatch), i(dispatch), i(drawView), i(layout), o(layout), o(drawView)}`，交给 `structuredDataToStack` 还原。

**第 5 步 · 还原**：取出的数据混着消息 1 的尾巴（`o(dispatch)`），但 `structuredDataToStack` 以 `isStrict=true` 运行，会**跳过开头直到第一个 `i(dispatch)` 并把 `depth` 归零**，从而准确还原出消息 2 的方法栈和耗时：

```
drawView   900ms   ← 卡顿真凶
  └ layout  880ms  ← 真正的慢方法
```

**`IndexRecord` 链表 + `checkPileup` 防脏数据**：多个 Tracer（EvilMethod / LooperAnr / Startup）会各自 `maskIndex` 记起点，这些 `IndexRecord` 按 index 排序串成一条链表。缓冲是环形覆盖的，一旦 `sIndex` 归零追上了某个旧起点，`checkPileup` 会把它作废：

```java
private static void checkPileup(int index) {
    IndexRecord indexRecord = sIndexRecordHead;
    while (indexRecord != null) {
        if (indexRecord.index == index || ...) {
            indexRecord.isValid = false;              // 起点已被覆盖，作废
            sIndexRecordHead = indexRecord = indexRecord.next;
        } else break;
    }
}
```

`copyData` 在 `startRecord.isValid == false` 时直接返回空数组，避免用被覆盖的脏数据还原出错误的方法栈。

**`copyData` 对环形「回绕」的处理**（起点 index 比终点 index 大时，分两段拷贝）：

```java
private long[] copyData(IndexRecord startRecord, IndexRecord endRecord) {
    int start = Math.max(0, startRecord.index);
    int end   = Math.max(0, endRecord.index);
    if (end > start) {
        // 正常区间：直接一段拷贝
        System.arraycopy(sBuffer, start, data, 0, end - start + 1);
    } else if (end < start) {
        // 回绕：先拷贝 [start, 末尾]，再拷贝 [0, end]
        System.arraycopy(sBuffer, start, data, 0, sBuffer.length - start);
        System.arraycopy(sBuffer, 0, data, sBuffer.length - start, end + 1);
    }
}
```

> 易错点：缓冲是环形覆盖的（`sIndex` 到 `BUFFER_SIZE` 后归零），`copyData` 必须处理 `end < start` 的回绕情况（分两段拷贝）；`maskIndex` 通过 `checkPileup` 主动失效那些已被覆盖的 index（`isValid = false`），避免取到被覆盖的脏数据。

### 2.3 UIThreadMonitor：帧回调监控

`UIThreadMonitor` 已被标记 `@Deprecated`，是 API < N（24）的兼容方案。它通过反射 `Choreographer` 的内部字段，在 INPUT / ANIMATION / TRAVERSAL 三类回调队列里各塞进自己的「探针」callback：

```java
// init()：反射 Choreographer 的队列与锁
choreographer = Choreographer.getInstance();
frameIntervalNanos = ReflectUtils.reflectObject(choreographer, "mFrameIntervalNanos", 16666666);
callbackQueueLock = ReflectUtils.reflectObject(choreographer, "mLock", new Object());
callbackQueues = ReflectUtils.reflectObject(choreographer, "mCallbackQueues", null);

// 拿到三类队列的 addCallbackLocked 方法
addInputQueue     = ReflectUtils.reflectMethod(callbackQueues[CALLBACK_INPUT], "addCallbackLocked", long.class, Object.class, Object.class);
addAnimationQueue = ReflectUtils.reflectMethod(callbackQueues[CALLBACK_ANIMATION], "addCallbackLocked", ...);
addTraversalQueue = ReflectUtils.reflectMethod(callbackQueues[CALLBACK_TRAVERSAL], "addCallbackLocked", ...);
```

它的 `run()` 被 Choreographer 每次 vsync 调度执行，作为「探针」依次标记 input / animation / traversal 三个阶段的边界，从而测出这一帧三阶段的耗时：

```java
// UIThreadMonitor#run()：一帧开始
doFrameBegin(token);
doQueueBegin(CALLBACK_INPUT);
// 在 ANIMATION 队列头部塞一个探针：结束 INPUT、开始 ANIMATION
addFrameCallback(CALLBACK_ANIMATION, () -> { doQueueEnd(CALLBACK_INPUT); doQueueBegin(CALLBACK_ANIMATION); }, true);
// 在 TRAVERSAL 队列头部塞一个探针：结束 ANIMATION、开始 TRAVERSAL
addFrameCallback(CALLBACK_TRAVERSAL, () -> { doQueueEnd(CALLBACK_ANIMATION); doQueueBegin(CALLBACK_TRAVERSAL); }, true);
```

> API >= N 之后，`FrameTracer` 直接改用系统 `Window.addOnFrameMetricsAvailableListener`（见第五章），不再依赖这套反射，因此 `UIThreadMonitor` 仅作为兼容保留。

---

## 三、编译期插桩：methodId 分配与映射

`AppMethodBeat.i/o` 需要一个全局唯一的 `methodId`，且上报时要把 `methodId` 反解回「类名.方法名(描述符)」。这两件事都在编译期由 `matrix-gradle-plugin` 完成。

![编译期插桩流程](images/matrix-instrumentation.png)

### 3.1 MethodCollector：收集 + 分配 id + 生成映射

`MethodCollector` 在 transform 阶段扫描所有 class（源码目录 + 依赖 jar），为每个「值得插桩」的方法分配一个自增 id：

```java
// MethodCollector.CollectMethodNode#visitEnd()
if (isNeedTrace && !collectedMethodMap.containsKey(traceMethod.getMethodName())) {
    traceMethod.id = methodId.incrementAndGet();   // 自增分配 id
    collectedMethodMap.put(traceMethod.getMethodName(), traceMethod);
}
```

**过滤策略（降低插桩开销）**——以下方法**不插桩**，写进 `ignoreMethodMap`：

| 过滤条件          | 判断方法               | 目的                                  |
| ------------- | ------------------ | ----------------------------------- |
| 空方法           | `isEmptyMethod()`  | 无字节码指令                              |
| getter/setter | `isGetSetMethod()` | 只有 GETFIELD/PUTFIELD + RETURN       |
| 单语句方法         | `isSingleMethod()` | 无方法调用指令                             |
| 黑名单包          | `blockSet`         | 默认 `android/`、`com/tencent/matrix/` |
| 编译器生成类        | `UN_TRACE_CLASS`   | `R.class`、`BuildConfig`、`Manifest`  |

**额外插入**：强制给 `android.os.Handler.dispatchMessage` 分配固定 id：

```java
// MethodCollector.saveCollectedMethod()
TraceMethod extra = TraceMethod.create(
    TraceBuildConstants.METHOD_ID_DISPATCH,           // 0xFFFFF - 1
    Opcodes.ACC_PUBLIC, "android.os.Handler", "dispatchMessage", "(Landroid/os.Message;)V");
collectedMethodMap.put(extra.getMethodName(), extra);
```

这个固定 id 作为「一条消息处理」的边界标记，后文还原方法栈时依赖它重置 `depth`。

**映射文件**：`methodMapping.txt` 每行一个方法，格式 `id,access,className,methodName,desc`。`TraceMethod.toString()`：

```java
// id,accessFlag,className methodName desc
// 例：1234,1,com.example.MainActivity foo (Landroid/os/Bundle;)V
return id + "," + accessFlag + "," + className + " " + methodName + " " + desc;
```

`TraceMethod.revert(mappingCollector)` 会用混淆 mapping 把「混淆后的类名/方法名」反解回原始名，这样即使开了 ProGuard，上报时也能还原出真实方法名。

### 3.2 MethodTracer：ASM 字节码注入

**先回答「它到底有什么用」**：上一节的 `MethodCollector` 只是「扫描 + 登记」——它给每个方法编了号（methodId）、记进了 mapping，但**没有改动你的任何代码**。而 2.2 节的 `AppMethodBeat` 又必须「每个方法进入 / 退出时被调用一次」，才能记下方法级心跳。

问题来了：你不可能手写在每个方法里加 `AppMethodBeat.i(id)`。所以 `MethodTracer` 干的就是这件事——**在编译阶段，用 ASM 这个字节码框架，自动给你的每个方法「塞」进两行调用**：

```java
// 你的源码（不用改）
void foo() {
    bar();
}

// 编译产物（MethodTracer 改出来的 .class，你写代码时完全无感）
void foo() {
    AppMethodBeat.i(1234);   // 方法进入：打一个「进」的心跳
    bar();
    AppMethodBeat.o(1234);   // 方法退出：打一个「出」的心跳
}
```

运行时 i/o 一配对，就能算出 `foo()` 的耗时。**打个比方**：`MethodCollector` 是「门卫点名册」（给每个方法发号），`MethodTracer` 是「门口装的打卡机」（进刷一次 i、出刷一次 o），`AppMethodBeat` 是「后台存打卡记录的账本」——三者合起来，才能事后还原「谁在哪个方法里耗了多久」。

至于 ASM，就是一套读写 `.class` 字节码的 Java 库（Android 的 transform 机制会把所有 `.class` 交给插件，插件用 ASM 改完再打包）。`TraceMethodAdapter` 继承 ASM 的 `AdviceAdapter`，重写 `onMethodEnter` / `onMethodExit` 两个回调，分别往方法头尾插入指令：

```java
// TraceMethodAdapter#onMethodEnter()
TraceMethod traceMethod = collectedMethodMap.get(methodName);
if (traceMethod != null) {
    mv.visitLdcInsn(traceMethod.id);                             // 压入 methodId
    mv.visitMethodInsn(INVOKESTATIC, TraceBuildConstants.MATRIX_TRACE_CLASS, "i", "(I)V", false);
}

// TraceMethodAdapter#onMethodExit()
mv.visitLdcInsn(traceMethod.id);
mv.visitMethodInsn(INVOKESTATIC, TraceBuildConstants.MATRIX_TRACE_CLASS, "o", "(I)V", false);
```

其中 `MATRIX_TRACE_CLASS = "com/tencent/matrix/trace/core/AppMethodBeat"`。

**Activity 场景标记**：对 Activity 及其子类，`TraceClassAdapter` 会在 `onWindowFocusChanged` 里额外注入 `AppMethodBeat.at(activity, hasFocus)`，用于标记「当前可见的 Activity 场景」（上报时带上 `scene`）。若目标类没有 `onWindowFocusChanged`，`insertWindowFocusChangeMethod` 会动态补一个：

```java
private void insertWindowFocusChangeMethod(ClassVisitor cv, String classname, String superClassName) {
    MethodVisitor mv = cv.visitMethod(Opcodes.ACC_PUBLIC,
        "onWindowFocusChanged", "(Z)V", null, null);
    mv.visitCode();
    mv.visitVarInsn(Opcodes.ALOAD, 0);
    mv.visitVarInsn(Opcodes.ILOAD, 1);
    mv.visitMethodInsn(Opcodes.INVOKESTATIC, MATRIX_TRACE_CLASS, "at", "(Landroid/app/Activity;Z)V", false);
    mv.visitInsn(Opcodes.RETURN);
}
```

> 关键点：**插桩只对主线程有意义**。`AppMethodBeat.i/o` 内部用 `threadId == sMainThreadId` 过滤，非主线程调用直接返回，零成本。这是 Matrix 能全量插桩而不显著拖慢性能的原因之一。

---

## 四、卡顿定位：EvilMethodTracer

`EvilMethodTracer` 是「卡顿」的最终定位者，回答「这次卡顿到底慢在哪个方法」。

### 4.1 触发流程

```java
// EvilMethodTracer implements ILooperListener
public void onDispatchBegin(String log) {
    indexRecord = AppMethodBeat.getInstance().maskIndex("EvilMethodTracer#dispatchBegin");
}

public void onDispatchEnd(String log, long beginNs, long endNs) {
    long dispatchCost = (endNs - beginNs) / TIME_MILLIS_TO_NANO;
    try {
        if (dispatchCost >= evilThresholdMs) {                 // 默认 700ms
            long[] data = AppMethodBeat.getInstance().copyData(indexRecord);  // 回溯
            String scene = AppActiveMatrixDelegate.INSTANCE.getVisibleScene();
            MatrixHandlerThread.getDefaultHandler().post(new AnalyseTask(...)); // 后台分析
        }
    } finally {
        indexRecord.release();                                 // 释放 index 记录
    }
}
```

- `onDispatchBegin`：消息开始处理时，用 `maskIndex` 记下当前缓冲写入位置；
- `onDispatchEnd`：消息处理完，若耗时 `>= evilThresholdMs`（默认 **700ms**，可远程下发），用 `copyData` 取回这段区间内的全部方法心跳；
- 分析放在 Matrix 的后台 `HandlerThread` 上，避免阻塞主线程。

![卡顿回溯链路](images/matrix-backtrace-flow.png)


### 4.2 还原方法栈

`AnalyseTask` 里的核心是 `TraceDataUtils.structuredDataToStack`，它的还原算法分四步：

**① 进出配对**：用一个栈把 `i`（进入）压栈、`o`（退出）弹栈，匹配成功就算出 `耗时 = outTime - inTime`，同时记录嵌套深度：

```java
if (isIn(trueId)) {
    rawData.push(trueId);          // 进入：压栈
    depth++;
} else {
    long in = rawData.pop();       // 退出：弹栈配对
    long during = outTime - inTime;
    if (during < 0) {              // 时间戳异常：放弃本次还原
        rawData.clear(); result.clear(); return;
    }
    MethodItem methodItem = new MethodItem(outMethodId, (int) during, depth);
    addMethodItem(result, methodItem);
}
```

其中 `isIn/getMethodId/getTime` 是对 long 的位解码：

```java
private static boolean isIn(long trueId)       { return ((trueId >> 63) & 0x1) == 1; }
private static long    getTime(long trueId)    { return trueId & 0x7FFFFFFFFFFL; }
private static int     getMethodId(long trueId){ return (int) ((trueId >> 43) & 0xFFFFFL); }
```

**② 建树**：`stackToTree` 依据 `depth` 把扁平的 `MethodItem` 列表重建为调用树（`TreeNode`），处理了 `depth == 0` 的根节点与兄弟节点切换。

**③ 裁剪**：`trimStack` 按「耗时 < filterCount * 5ms」逐轮过滤，把栈压缩到 `TARGET_EVIL_METHOD_STACK = 30` 个以内：

```java
int filterCount = 1;
while (curStackSize > targetCount) {
    // 从栈底往上删掉「耗时 < filterCount * TIME_UPDATE_CYCLE_MS」的短方法
    if (filter.isFilter(item.durTime, filterCount)) { iterator.remove(); curStackSize--; }
    filterCount++;
    if (filter.getFilterMaxCount() < filterCount) break;   // 最多删 FILTER_STACK_MAX_COUNT 轮
}
```

**④ 聚合 key**：`getTreeKey` 取「耗时占比 >= 30%（`FILTER_STACK_KEY_ALL_PERCENT`）」的根方法作为 `stackKey`，用于把同一卡顿的多次上报归并。

还原后的每一行是 `depth,methodId,count,durTime`（嵌套深度、方法 id、执行次数、总耗时），`MethodItem.toString()`：

```java
return depth + "," + methodId + "," + count + "," + durTime;
```

### 4.3 上报内容

最终组装成一个 `Issue` 上报，关键字段：

| 字段                       | 含义                  |
| ------------------------ | ------------------- |
| `scene`                  | 卡顿发生的可见 Activity 场景 |
| `cost`                   | 整段卡顿耗时              |
| `stack`（`traceStack`）    | 还原出的方法调用栈（含每个方法耗时）  |
| `stackKey`               | 用于聚合去重的 key         |
| `processPriority / Nice` | 进程优先级（排除低优先级后台进程干扰） |

> 核心价值：普通方案卡顿时只能 dump「此刻」的栈，而此刻主线程恰好被卡住，栈顶往往是 `nativePollOnce` 之类的等待，**定位不到真凶**。Matrix 靠「心跳回溯」，拿到的是「卡顿期间完整的方法时序 + 每个方法精确耗时」，这才是它真正能帮开发者定位卡顿的原因。

---

## 五、帧率监控：FrameTracer

`FrameTracer` 分两条实现路线：

| 版本           | 机制                                          | 数据源                  |
| ------------ | ------------------------------------------- | -------------------- |
| API >= N（24） | `Window.addOnFrameMetricsAvailableListener` | 系统 `FrameMetrics`    |
| API < N      | `UIThreadMonitor` 的 `LooperObserver`        | 反射 Choreographer 三队列 |

### 5.1 FrameMetrics 各阶段耗时

API >= N 时，系统在每帧渲染完成后回调 `FrameMetrics`，能拿到一帧内 10 个阶段的耗时：

```java
// FrameDuration 枚举对应 FrameMetrics 的各个 index
UNKNOWN_DELAY_DURATION,  INPUT_HANDLING_DURATION,  ANIMATION_DURATION,
LAYOUT_MEASURE_DURATION, DRAW_DURATION,            SYNC_DURATION,
COMMAND_ISSUE_DURATION,  SWAP_BUFFERS_DURATION,    TOTAL_DURATION,  GPU_DURATION
```

由此可以精确判断「掉帧是 input 慢、布局慢、还是 draw 慢」，而不仅仅是一个笼统的 FPS 数字。

### 5.2 掉帧计算与分级

```java
// onFrameMetricsAvailable（节选）
long totalDuration = frameMetricsCopy.getMetric(FrameMetrics.TOTAL_DURATION);
float frameIntervalNanos = TIME_SECOND_TO_NANO / cachedRefreshRate;   // 刷新率适配
float droppedFrames = Math.max(0f, (totalDuration - frameIntervalNanos) / frameIntervalNanos);
```

掉帧按数量分级统计（阈值均可远程配置）：

| 等级               | 默认掉帧数 | 含义   |
| ---------------- | ----- | ---- |
| `DROPPED_BEST`   | 0 ~ 2 | 流畅   |
| `DROPPED_NORMAL` | 3     | 轻微掉帧 |
| `DROPPED_MIDDLE` | 9     | 明显掉帧 |
| `DROPPED_HIGH`   | 24    | 严重掉帧 |
| `DROPPED_FROZEN` | 42    | 卡死   |

`SceneFrameCollector` 按「场景 + 时间片（默认 10s）」聚合，`AllSceneFrameListener` 周期性把平均 FPS、各阶段平均耗时、各等级掉帧计数上报。

> 细节：`FrameTracer` 会自动适配高刷新率屏幕（`getRefreshRate` 动态读取），并按 `preferredDisplayModeId` 的变化更新缓存；同时对荣耀等机型的异常极值（`>= HALF_MAX` 的脏数据）做了过滤。

---

## 六、ANR 监控：LooperAnrTracer 与 SignalAnrTracer

Matrix 提供两套互补的 ANR 监控：

![ANR 双方案](images/matrix-anr-dual.png)

### 6.1 LooperAnrTracer：Looper 超时主动上报

在消息开始时挂两个「看门狗」定时任务：

```java
public void onDispatchBegin(String log) {
    anrTask.beginRecord = AppMethodBeat.getInstance().maskIndex("AnrTracer#dispatchBegin");
    anrHandler.postDelayed(anrTask, Constants.DEFAULT_ANR);          // 5s
    lagHandler.postDelayed(lagTask, Constants.DEFAULT_NORMAL_LAG);   // 2s
}
public void onDispatchEnd(String log, long beginNs, long endNs) {
    anrTask.getBeginRecord().release();
    anrHandler.removeCallbacks(anrTask);
    lagHandler.removeCallbacks(lagTask);
}
```

- 消息在 2s 内结束 → 正常，取消任务；
- **超过 2s 未结束** → `LagHandleTask` 触发，dump 主线程 Java 栈，上报为 `LAG`（卡顿）；
- **超过 5s 未结束** → `AnrHandleTask` 触发，上报为 `ANR`。

`AnrHandleTask` 上报的信息非常全：

| 类别       | 内容                                     |
| -------- | -------------------------------------- |
| Trace 栈  | `copyData` 回溯的方法栈（含耗时）                 |
| Thread 栈 | 主线程 Java 栈（栈样式可配：SIMPLE / WHOLE / RAW） |
| 内存       | Dalvik Heap / Native Heap / VmSize     |
| 进程       | Priority、Nice、前后台                      |
| 场景       | `scene`                                |

进程优先级通过读 `/proc/pid/stat` 的第 18、19 列拿到：

```java
public static int[] getProcessPriority(int pid) {
    String content = DeviceUtil.getStringFromFile("/proc/" + pid + "/stat").trim();
    String[] args = content.split(" ");
    if (args.length >= 19) {
        priority = Integer.parseInt(args[17]);  // 第 18 列
        nice     = Integer.parseInt(args[18]);  // 第 19 列
    }
}
```

> 注意 `DEFAULT_ANR_INVALID = 6s`：如果 `AnrHandleTask` 实际执行时间比预期晚太多（`stackCost >= 6s`），说明进程整体优先级过低、任务根本没被及时调度，这类「假 ANR」直接丢弃，避免误报。

#### 6.1.1 AnrHandleTask 的回溯还原链路（核心）

`AnrHandleTask.run()` 是 LooperAnrTracer 的心脏——它把「卡顿起点以来」的方法心跳还原成「谁耗时多少」的完整栈。上面表格里「Trace 栈」这一行，靠的就是这条链路：

```java
@Override
public void run() {
    long curTime = SystemClock.uptimeMillis();
    long[] data = AppMethodBeat.getInstance().copyData(beginRecord);   // ① 取起点→当前的方法心跳
    beginRecord.release();

    LinkedList<MethodItem> stack = new LinkedList<>();
    if (data.length > 0) {
        TraceDataUtils.structuredDataToStack(data, stack, true, curTime);  // ② i/o 配对还原方法栈
        TraceDataUtils.trimStack(stack, Constants.TARGET_EVIL_METHOD_STACK, filter);  // ③ 裁剪 + 去噪
    }

    long stackCost = Math.max(Constants.DEFAULT_ANR,
            TraceDataUtils.stackToString(stack, reportBuilder, logcatBuilder));  // ④ 渲染 + 求最长耗时

    String stackKey = TraceDataUtils.getTreeKey(stack, stackCost);   // ⑤ 聚合去重 key

    if (stackCost >= Constants.DEFAULT_ANR_INVALID) {
        return;   // ⑥ 假 ANR：看门狗任务自己都没被及时调度，直接丢弃
    }
    // ⑦ 组装 JSON（trace 栈 + 线程栈 + 内存 + 进程 + 场景）上报……
}
```

逐步拆解：

| 步骤 | 方法 | 作用 |
| --- | --- | --- |
| ① 取数 | `AppMethodBeat.copyData(beginRecord)` | 把 `onDispatchBegin` 时 `maskIndex` 记下的起点，到此刻之间全部 i/o 心跳取出（见 2.2.4 的回溯例子） |
| ② 配对 | `structuredDataToStack(data, stack, true, curTime)` | 按 i/o 配对 + 深度还原成 `MethodItem` 链表，每个节点带 `durTime` 耗时 |
| ③ 裁剪 | `trimStack(stack, 30, filter)` | 先按耗时阈值逐轮剔噪，再兜底截断到 30 帧 |
| ④ 求值 | `stackToString(...)` | 渲染成 `[id count cost]` 文本，返回栈内最长方法耗时 `stackCost`（下限 5000ms） |
| ⑤ 聚合 | `getTreeKey(stack, stackCost)` | 只保留耗时 ≥ `stackCost × 30%` 的方法拼成 key，跨设备聚合去重 |
| ⑥ 过滤 | `stackCost >= 6000ms` | 看门狗任务自身延迟执行 → 低优先级进程的「假 ANR」，丢弃 |

**③ 的过滤器是「逐轮加码」的精妙设计**——每轮把剔除阈值上浮 5ms，越耗时的帧越难被删：

```java
TraceDataUtils.trimStack(stack, Constants.TARGET_EVIL_METHOD_STACK, new IStructuredDataFilter() {
    public boolean isFilter(long during, int filterCount) {
        return during < (long) filterCount * Constants.TIME_UPDATE_CYCLE_MS;  // 5ms × 轮数
    }
    public int getFilterMaxCount() { return Constants.FILTER_STACK_MAX_COUNT; }  // 最多 60 轮
    public void fallback(List<MethodItem> stack, int size) { /* 仍超 30 帧 → 头部硬截断 */ }
});
```

- 第 1 轮剔除耗时 `< 5ms` 的帧、第 2 轮 `< 10ms`、第 3 轮 `< 15ms`……阈值逐轮上浮，**保证真正耗时的热点方法始终保留到最后**；
- 最多 60 轮（阈值封顶 300ms），若仍超过 30 帧，`fallback` 直接从头部硬截断。

#### 6.1.2 三种栈样式（getLooperPrinterStackStyle）

同一个 ANR，主线程 Java 栈可以按需裁剪，控制上报体积：

| 样式 | 常量 | 实现 | 特点 |
| --- | --- | --- | --- |
| SIMPLE | `STACK_STYLE_SIMPLE` | `Utils.getStack(..., 12)` | 只保留前 12 帧，最省流量 |
| WHOLE | `STACK_STYLE_WHOLE` | `Utils.getWholeStack(..., "|*\t\t")` | 完整 Java 栈，每帧加前缀 |
| RAW | `STACK_STYLE_RAW` | `Utils.getMainThreadJavaStackTrace()` | 最接近系统原始 dump 格式 |

> 易错点：`token` 字段当前版本已退化为 0。旧版每次 `onDispatchBegin` 会 `new AnrHandleTask(record, beginNs)`，用消息起点时间当 `issue.setKey` 的去重 key；新版改成复用成员 `anrTask`（无参构造，`token` 恒 0），去重能力实际已失效。跨版本对比源码时别被这个字段误导。

### 6.2 SignalAnrTracer：信号级真实 ANR 捕获

系统 ANR 时会向进程发 `SIGQUIT` 信号。`SignalAnrTracer` 通过 native 层（`trace-canary` so）捕获该信号，回调 `onANRDumped`。

**真 / 假 ANR 判定**（关键，避免误报）：

1. **`isMainThreadBlocked()`**：反射 `MessageQueue` 的 `mMessages`，判断队列头消息是否已延迟——前台延迟 `> 2s`（`FOREGROUND_MSG_THRESHOLD = -2000`）、后台 `> 10s`（`BACKGROUND_MSG_THRESHOLD = -10000`），才认定为真 ANR：

```java
MessageQueue mainQueue = Looper.getMainLooper().getQueue();
Field field = mainQueue.getClass().getDeclaredField("mMessages");
Message mMessage = (Message) field.get(mainQueue);
long time = mMessage.getWhen() - SystemClock.uptimeMillis();
return time < timeThreshold;   // 消息已超时排队
```

2. **`checkErrorStateCycle()`**：若不确定，起后台线程轮询 `ActivityManager.getProcessesInErrorState()`，确认本进程确实处于 `NOT_RESPONDING` 状态（详见 6.2.4）；
3. **死锁识别**：`SimpleDeadLockDetector` 解析 trace 文件，用 DFS 找「线程等锁」的有向环，额外区分「死锁型 ANR」（详见 6.2.3）。

> 价值：很多三方 ANR 上报会把「应用自己的 SIGQUIT 捕获」「系统 dump 其他进程」都当成 ANR，Matrix 用「消息延迟 + 系统错误状态 + 死锁检测」三重校验，显著降低误报率。

#### 6.2.1 native 层：如何「截胡」系统的 ANR trace

`SignalAnrTracer` 真正的巧思在 native 层（`trace-canary` so）。它不止「捕获」`SIGQUIT`，而是**抢在系统写完 trace 之前，把 ART 本要写到 `/data/anr/traces.txt` 的内容复制到自己指定的文件**，实现「系统 ANR 一发生、我第一个拿到全量 trace」：

![SignalAnrTracer native 信号捕获链路](images/matrix-signal-anr-native.png)

整条链路分四步：

**① 安装信号处理器（`SignalHandler.cc`）**

```cpp
sa.sa_sigaction = signalHandler;
sa.sa_flags = SA_ONSTACK | SA_SIGINFO | SA_RESTART;
sigaction(SIGQUIT, &sa, &sOldHandlers);   // 替换 SIGQUIT 处理器
// 同时 sigaltstack 装一块独立信号栈，防主线程栈溢出时信号无法处理
```

`AnrDumper` 构造时还要 `pthread_sigmask(SIG_UNBLOCK, SIGQUIT)` 把 SIGQUIT 解屏蔽（源码注释强调：不解屏蔽就捕获不到）。

**② 区分信号来源（`AnrDumper::handleSignal`）**

```cpp
int fromPid = info->_si_pad[3];           // siginfo 里记录的发送者 pid
bool fromMySelf = fromPid == getpid();
if (sig == SIGQUIT) {
    pthread_create(&thd, nullptr, fromMySelf ? siUserCallback : anrCallback, nullptr);
}
```

为什么要区分？因为 Matrix 自己也会转发 SIGQUIT 给 ART 的 Signal Catcher 线程，不判断来源就会无限递归。

**③ 真 ANR 的三步回调（`anrCallback`）**

```cpp
static void *anrCallback(void* arg) {
    anrDumpCallback();          // ① 回调 Java onANRDumped()：抢在系统 dump 前拿主线程真实 Java 栈
    hookAnrTraceWrite(false);   // ② 用 xhook 按 API level hook 掉 write/open/connect
    sendSigToSignalCatcher();   // ③ tgkill 给 ART 的 Signal Catcher 线程发 SIGQUIT，触发真实 dump
}
```

**④ 截胡 trace（`my_connect` / `my_open` / `my_write`）**

- ART 的 Signal Catcher 线程 dump 时会 `connect` 到 socket（API ≥ 27）或 `open` `/data/anr/traces.txt`（< 27），`my_connect`/`my_open` 借此识别出该线程并置 `isTraceWrite = true`；
- 紧接着同线程的 `my_write` 判断 `isTraceWrite && gettid() == signalCatcherTid`，把 `buf` 里的 trace 内容 `writeAnr()` 写到 Matrix 自己的 `anrTracePathString` 文件，再回调 Java `onANRDumpTrace()`。

其中 **Signal Catcher 线程怎么找**（`getSignalCatcherThreadId`）：扫 `/proc/<pid>/task/*/comm` 找名字为 `"Signal Catcher"` 的线程，再核对 `/proc/<pid>/task/<tid>/status` 的 `SigBlk == 0x1000`（它屏蔽了 SIGQUIT，对它 `tgkill` 不会死循环）。

> 关键点：第①步 `onANRDumped` 在系统真正 dump 前执行，此刻主线程栈还没被系统替换，能拿到**最真实的 Java 卡顿栈**；第④步又截胡了系统随后 dump 的全量 trace，喂给 Java 侧死锁检测器。两步各取所长。

#### 6.2.2 onANRDumped：限时采集，防二次卡死

`onANRDumped` 是 native 回调的 Java 入口，用 `CountDownLatch` 限时等待，避免采集过程本身又卡死：

```java
private synchronized static void onANRDumped() {
    final CountDownLatch anrDumpLatch = new CountDownLatch(1);
    new Thread(() -> {
        stackTrace = Utils.getMainThreadJavaStackTrace();            // ① 主线程 Java 栈
        cgroup = readCgroup();                                       // ② /proc/self/cgroup
        currentForeground = AppForegroundUtil.isInterestingToUser(); // ③ 前后台
        confirmRealAnr(true);                                        // ④ 判定真假 ANR
        anrDumpLatch.countDown();
    }, "ANR-Dump-Thread").start();
    anrDumpLatch.await(anrReportTimeout, TimeUnit.MILLISECONDS);      // 最多等 20s
}
```

`confirmRealAnr` 的二分决策：`isMainThreadBlocked()` 为真 → 立即 `report`；否则起 `Check-ANR-State-Thread` 后台线程轮询 `checkErrorState()`（见 6.2.4）。

#### 6.2.3 SimpleDeadLockDetector：DFS 找「等锁环」

这是 SignalAnrTracer 里最硬核的一段纯 Java 算法——不依赖系统判定，自己从 trace 文本里算出死锁环。两段正则先解析线程头和「持锁线程」：

```java
threadPattern   = Pattern.compile("^\"(.*?)\" .*? tid=(\\d+) \\w+$");
lockHeldPattern = Pattern.compile("^  - .*?\\(a (.*?)\\) held by thread (\\d+)$");
```

每条线程抽象成一个节点 `ThreadNode{threadId, peerId}`，其中 `peerId` = 「我等待的锁被哪个线程持有」。于是「线程 A 等 B 持的锁、B 又等 A 持的锁」就变成一张有向图上的环，用**三态 DFS** 找环：

```java
// visit：0 未访问 / 1 访问中(在路径上) / 2 已访问完
private ThreadNode dfsSearch(ThreadNode node) {
    waitingList.addLast(node);
    node.visit = 1;
    ThreadNode peer = threadsWaitingForHeldLock.get(node.peerId);  // 我要等的锁的持有者
    if (peer != null) {
        if (peer.visit == 1) return peer;                 // 回到路径上的点 → 发现环！
        if (peer.visit == 0 && (ret = dfsSearch(peer)) != null) return ret;
    }
    node.visit = 2;
    waitingList.removeLast();
    return null;
}
```

`checkDeadLock()` 遍历所有未访问节点跑 `dfsSearch`，一旦命中 `visit == 1` 的节点即存在「A 等 B、B 等 A」的环，`waitingList` 记录环上线程。随后分类上报：

| 判定 | 结论 | 回调 |
| --- | --- | --- |
| `hasDeadLock()` 为真 | 死锁型 ANR | `onDeadLockAnrDetected(main, t1, t2, waitingList)` |
| 主线程栈含 `android.os.MessageQueue.nativePollOnce` | 主线程卡在 native 轮询 | `onMainThreadStuckAtNativePollOnce(...)` |

#### 6.2.4 checkErrorState：向系统二次确认

当 `isMainThreadBlocked()` 不能立刻下结论时，`checkErrorState()` 直接问系统「我现在到底是不是 ANR」：

```java
for (ActivityManager.ProcessErrorStateInfo proc : am.getProcessesInErrorState()) {
    // 别的 app 的 ANR 信号，别误判成自己的
    if (proc.uid != Process.myUid() && proc.condition == NOT_RESPONDING) return false;
    if (proc.pid != Process.myPid()) continue;      // 只看本进程
    if (proc.condition != NOT_RESPONDING) continue;
    return true;                                     // 系统确认：本进程 NOT_RESPONDING
}
```

- `Check-ANR-State-Thread` 以 500ms 间隔轮询，最多 40 次（= 20s），命中即 `report(true, ...)`；
- `report` 里 `fromProcessErrorState = true` 会一并上报，标记该 ANR 是「系统已确认」的，可信度最高；
- 另外 `report` 末尾更新 `lastReportedTimeStamp`，配合 `onNativeBacktraceDumped` 里「20s 内已报过就不再重复报」的去重逻辑。

---

## 七、启动耗时：StartupTracer

`StartupTracer` 依赖 `ActivityThreadHacker` 完成的「系统 Handler 劫持」。

### 7.1 ActivityThreadHacker

通过反射拿到 `ActivityThread.mH`（主线程 Handler）的 `mCallback`，替换成 `HackCallback`，从而监听到 `LAUNCH_ACTIVITY / CREATE_SERVICE / RECEIVER` 等系统消息，精确定位 **Application 创建的起点与终点**：

```java
// ActivityThreadHacker.hackSysHandlerCallback()
Class<?> forName = Class.forName("android.app.ActivityThread");
Field field = forName.getDeclaredField("sCurrentActivityThread");
Object activityThreadValue = field.get(forName);
Field mH = forName.getDeclaredField("mH");
Object handler = mH.get(activityThreadValue);
Class<?> handlerClass = handler.getClass().getSuperclass();   // Handler 的父类
Field callbackField = handlerClass.getDeclaredField("mCallback");
Handler.Callback originalCallback = (Handler.Callback) callbackField.get(handler);
callbackField.set(handler, new HackCallback(originalCallback));  // 替换
```

`HackCallback.handleMessage()` 在识别到「首个 Activity/Service/Receiver 启动」时，记录 `sApplicationCreateEndTime` 并通知 `StartupTracer`。

### 7.2 冷 / 热启动指标

`StartupTracer` 定义了几个关键阶段指标（源码注释里画了一张时间轴）：

| 指标                | 含义                     | 默认上报阈值    |
| ----------------- | ---------------------- | --------- |
| `applicationCost` | Application 创建耗时       | —         |
| `firstScreenCost` | 冷启动到首个 Activity 获得焦点   | 冷启动整体 10s |
| `coldCost`        | 冷启动总耗时（含闪屏等）           | 10s       |
| `warmCost`        | 热启动（已有 Activity 后再次进入） | 4s        |

首屏判定靠插桩注入的 `onWindowFocusChanged` → `AppMethodBeat.at()`，从而把「首个 Activity 真正可见」作为 `firstScreenCost` 的终点。

> 细节：`splashActivities` 可配置闪屏页白名单，用于区分「闪屏页」与「真正主界面」，避免把闪屏耗时算进首屏。启动耗时超过阈值时，同样通过 `AppMethodBeat.copyData` 回溯启动阶段的方法耗时，定位是哪个初始化方法拖慢了启动。

---

## 八、其他专项：触摸 / IdleHandler / 线程

| Tracer                 | 监测对象                                 | 机制                                                 | 默认阈值 |
| ---------------------- | ------------------------------------ | -------------------------------------------------- | ---- |
| `TouchEventLagTracer`  | 触摸事件处理延迟                             | native hook InputDispatcher（`trace-canary` so）     | 2s   |
| `IdleHandlerLagTracer` | IdleHandler 执行过慢                     | 反射替换 `MessageQueue.mIdleHandlers`，包装每个 IdleHandler | 2s   |
| `ThreadTracer`         | 主线程优先级 / timerSlack / pthread key 泄漏 | native hook pthread                                | —    |

其中 `IdleHandlerLagTracer` 的思路值得借鉴：它用一个自定义 `MyArrayList` 替换 `mIdleHandlers`，`add` 时把真实 IdleHandler 包装成 `MyIdleHandler`：

```java
// MyIdleHandler.queueIdle()
idleHandlerLagHandler.postDelayed(idleHandlerLagRunnable, threshold); // 先挂探针
boolean ret = this.idleHandler.queueIdle();                            // 执行真实回调
idleHandlerLagHandler.removeCallbacks(idleHandlerLagRunnable);         // 及时结束则撤销
```

若真实 IdleHandler 执行超过阈值，探针线程里的 `idleHandlerLagRunnable` 就会 dump 主线程栈并上报。**核心思想与 LooperAnrTracer 一致：用「后台看门狗」检测「主线程某个执行单元是否超时」**。

---

## 九、数据编码、还原与上报链路

把前面零散的知识串成一条完整链路：

```
编译期：ASM 扫描 class → 过滤 → 分配 methodId → 注入 i/o → 生成 methodMapping.txt
                                    │
运行时：方法进入/退出 → AppMethodBeat.i/o → 环形缓冲（1 个 long 编码 id+时间+进出）
                                    │
检测：LooperMonitor 发现消息超时 → EvilMethodTracer / LooperAnrTracer 触发
                                    │
回溯：maskIndex（起点）+ copyData（终点）→ 取出卡顿区间数据
                                    │
还原：structuredDataToStack 配对 → stackToTree 建树 → treeToStack 展开
      → trimStack 裁剪 → getTreeKey 聚合
                                    │
上报：Issue + JSON → plugin.onDetectIssue → pluginListener.onReportIssue
```

### 9.1 上报链路的归一化

`Plugin.onDetectIssue()` 会对所有上报做统一归一化：

```java
// Plugin#onDetectIssue()
if (issue.getTag() == null) issue.setTag(getTag());          // 默认 tag
issue.setPlugin(this);
JSONObject content = issue.getContent();
content.put(Issue.ISSUE_REPORT_TAG, issue.getTag());
content.put(Issue.ISSUE_REPORT_PROCESS, MatrixUtil.getProcessName(application));
content.put(Issue.ISSUE_REPORT_TIME, System.currentTimeMillis());
pluginListener.onReportIssue(issue);                        // 交给 Matrix 框架处理
```

`Issue` 结构含 `type / tag / key / content / plugin` 五个字段。`SharePluginInfo` 定义了上报字段的 key：

```java
public static final String TAG_PLUGIN = "Trace";
public static final String TAG_PLUGIN_FPS = TAG_PLUGIN + "_FPS";          // "Trace_FPS"
public static final String TAG_PLUGIN_EVIL_METHOD = TAG_PLUGIN + "_EvilMethod"; // "Trace_EvilMethod"
public static final String TAG_PLUGIN_STARTUP = TAG_PLUGIN + "_StartUp";  // "Trace_StartUp"
// 字段 key：scene / stack / threadStack / stackKey / cost / processPriority / memory ...
```


### 9.2 关键编码常量速查

| 常量                                          | 值               | 含义             |
| ------------------------------------------- | --------------- | -------------- |
| `BUFFER_SIZE`                               | 100 万           | 环形缓冲容量（约 8M）   |
| `TIME_UPDATE_CYCLE_MS`                      | 5ms             | 相对时间更新周期       |
| `METHOD_ID_MAX`                             | `0xFFFFF`       | 最大方法 id（20 位）  |
| `DEFAULT_EVIL_METHOD_THRESHOLD_MS`          | 700             | 卡顿上报阈值         |
| `DEFAULT_ANR` / `DEFAULT_NORMAL_LAG`        | 5000 / 2000     | ANR / 卡顿看门狗阈值  |
| `DEFAULT_ANR_INVALID`                       | 6000            | 判定「假 ANR」的兜底阈值 |
| `TARGET_EVIL_METHOD_STACK`                  | 30              | 方法栈裁剪目标数       |
| `FILTER_STACK_MAX_COUNT`                    | 60              | 裁剪最大轮数         |
| `DEFAULT_DROPPED_NORMAL/MIDDLE/HIGH/FROZEN` | 3 / 9 / 24 / 42 | 掉帧分级           |
| `DEFAULT_STARTUP_THRESHOLD_MS_COLD/WARM`    | 10000 / 4000    | 启动阈值           |

---

## 十、与 BlockCanary 对比

BlockCanary 是卡顿监控领域最知名的轻量方案，Matrix 常被拿来与它对比：

| 维度     | BlockCanary           | Matrix                                     |
| ------ | --------------------- | ------------------------------------------ |
| 监测原理   | Looper Printer（相同）    | Looper Printer + 方法插桩 + 帧回调                |
| 卡顿定位能力 | 只能 dump 卡顿**瞬间**的主线程栈 | 回溯**卡顿期间**每个方法的精确耗时                        |
| 依赖     | 无需编译插桩，接入简单           | 需接入 gradle plugin 做字节码插桩                   |
| 性能开销   | 极低（仅 Printer）         | 插桩有固定开销（已用相对时间 + 主线程过滤压到很低）                |
| 覆盖场景   | 仅卡顿                   | 卡顿 + ANR + 掉帧/FPS + 启动 + 触摸/IdleHandler/线程 |
| 上报信息   | 线程栈                   | 方法栈 + 线程栈 + 内存 + 进程优先级 + 场景                |
| 混淆支持   | 无（栈需自行反混淆）            | methodMapping 自动反解，配合混淆 mapping            |

一句话：**BlockCanary 告诉你「卡住了」，Matrix 告诉你「卡在哪个方法的哪一次调用、耗时多少毫秒」**。

---

## 十一、优缺点与选型建议

### 11.1 优点

1. **定位精准**：方法级心跳回溯，是同类方案里定位能力最强的一档；
2. **覆盖全面**：卡顿 / ANR（双方案）/ 掉帧 / 启动 / 触摸 / IdleHandler / 线程一应俱全；
3. **开销可控**：相对时间（5ms 粒度）+ 主线程过滤 + 简单方法过滤 + 位运算编码，全量插桩的额外开销被压得很低；
4. **防误报**：ANR 三重校验、进程优先级过滤、异常极值过滤；
5. **可动态配置**：所有阈值经 `IDynamicConfig` 远程下发，无需发版即可调整。

### 11.2 缺点 / 成本

1. **接入重**：必须接入 gradle 插件做编译插桩，增量编译 / 多模块工程需要额外配置；
2. **插桩风险**：字节码注入对极端场景（热修复、其他 transform 冲突、加固）兼容性需自测；
3. **侵入性**：反射 `mLogging`、`mH.mCallback`、`mIdleHandlers`、native hook，随系统版本升级存在失效风险（需跟随适配）；
4. **只统计主线程**：后台线程卡顿不在 `AppMethodBeat` 覆盖范围内（需配合其他手段）。

### 11.3 选型建议

| 场景                          | 建议                           |
| --------------------------- | ---------------------------- |
| 轻量快速接入、只看「有没有卡」             | BlockCanary 等轻量方案即可          |
| 线上精细化定位卡顿根因、需要 ANR/掉帧/启动全链路 | Matrix                       |
| 无法接入编译插桩（如部分 SDK / 加固）      | 用 Looper Printer 类方案，牺牲方法级定位 |

---

## 附：高频速记

- **三大支柱**：`LooperMonitor`（消息起止）· `AppMethodBeat`（方法心跳）· `UIThreadMonitor`（帧回调，已废弃仅兼容低版本）。
- **一条消息的生命周期**：`println(">>>")` → `dispatchBegin`（maskIndex）→ 方法 i/o 心跳 → `dispatchEnd`（copyData）。
- **一个 long 的编码**：`bit63=进出` + `bit43~62=methodId(20位)` + `bit0~42=相对时间(43位)`。
- **性能三招**：相对时间（5ms 后台更新，免每方法调 `uptimeMillis`）· 只记主线程 · 过滤 get/set/空/单语句方法。
- **卡顿阈值**：EvilMethod 700ms；ANR 看门狗 5s、LAG 看门狗 2s；掉帧分级 3/9/24/42；启动冷 10s / 热 4s。
- **防误报三招**：ANR 用 `mMessages` 延迟 + `getProcessesInErrorState` + 死锁检测三重校验；`stackCost >= 6s` 判定「任务未被及时调度」直接丢弃；荣耀等机型 `>= HALF_MAX` 的脏 FrameMetrics 过滤。
- **回溯 vs dump**：Matrix 卡顿时刻 `copyData` 回溯方法耗时，BlockCanary 只能 dump 当前栈——这是两者定位能力的本质差异。
- **还原算法**：`structuredDataToStack`（i/o 配对 + depth）→ `stackToTree`（建树）→ `treeToStack`（展开）→ `trimStack`（裁剪到 30）→ `getTreeKey`（耗时占比 30% 聚合）。
- **关键类**：`TracePlugin`（装配）→ `Tracer`（基类）→ `EvilMethodTracer` / `FrameTracer` / `LooperAnrTracer` / `SignalAnrTracer` / `StartupTracer`；编译期 `MethodCollector` + `MethodTracer`。
