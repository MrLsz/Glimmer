# Matrix Android 耗电监控方案详解

> 腾讯微信开源的 APM 框架 Matrix，其 `matrix-battery-canary` 模块的目标不是「精确测量电池电量」，而是**揪出 App 里导致耗电的元凶**——谁在后台长时间持有 WakeLock、谁在疯狂设 Alarm 唤醒、哪个线程在空转烧 CPU、谁在后台偷偷扫描定位。它靠「**Hook 系统服务 Binder + 读取 /proc 的 CPU 时间（Jiffies）+ PowerProfile 功耗模型**」三根支柱，把耗电问题还原成「哪段代码、消耗了多少 mAh」。本文基于源码逐层拆解其原理、Hook 机制、电量换算算法与上报链路。

## 目录

- [一、定位与整体架构](#一定位与整体架构)
  - [1.1 模块定位](#11-模块定位)
  - [1.2 三大支柱](#12-三大支柱)
  - [1.3 类结构](#13-类结构)
- [二、插件装配与前后台调度](#二插件装配与前后台调度)
  - [2.1 BatteryMonitorPlugin：插件入口](#21-batterymonitorplugin插件入口)
  - [2.2 BatteryMonitorCore：核心调度](#22-batterymonitorcore核心调度)
  - [2.3 前后台 trace 机制](#23-前后台-trace-机制)
  - [2.4 BatteryMonitorConfig：配置](#24-batterymonitorconfig配置)
- [三、Feature 体系与数据模型](#三feature-体系与数据模型)
  - [3.1 MonitorFeature 接口](#31-monitorfeature-接口)
  - [3.2 Snapshot / Delta / Entry](#32-snapshot--delta--entry)
  - [3.3 各 Feature 一览](#33-各-feature-一览)
- [四、Binder Hook：拦截系统服务调用](#四binder-hook拦截系统服务调用)
  - [4.1 为什么要 Hook 系统服务](#41-为什么要-hook-系统服务)
  - [4.2 SystemServiceBinderHooker 原理](#42-systemservicebinderhooker-原理)
  - [4.3 各 ServiceHooker](#43-各-servicehooker)
- [五、Jiffies：CPU 时间采集](#五jiffiescpu-时间采集)
  - [5.1 jiffies 是什么](#51-jiffies-是什么)
  - [5.2 读 /proc/<pid>/task/<tid>/stat](#52-读-procpidtasktidstat)
  - [5.3 ProcStatUtil 解析](#53-procstatutil-解析)
- [六、PowerProfile：功耗模型与电量换算](#六powerprofile功耗模型与电量换算)
  - [6.1 power_profile.xml 是什么](#61-power_profilexml-是什么)
  - [6.2 功耗 × 时间 = 电量](#62-功耗--时间--电量)
  - [6.3 CPU 耗电换算](#63-cpu-耗电换算)
- [七、核心监控项](#七核心监控项)
  - [7.1 WakeLock 监控](#71-wakelock-监控)
  - [7.2 Alarm 监控](#72-alarm-监控)
  - [7.3 Looper 任务监控](#73-looper-任务监控)
  - [7.4 线程看门狗](#74-线程看门狗)
  - [7.5 前台服务泄漏](#75-前台服务泄漏)
  - [7.6 定位 / WiFi / 蓝牙扫描](#76-定位--wifi--蓝牙扫描)
- [八、上报与统计](#八上报与统计)
- [附：高频速记](#附高频速记)

---

## 一、定位与整体架构

### 1.1 模块定位

Android 的耗电监控有两类截然不同的思路：

| 思路 | 代表 | 能回答的问题 | 局限 |
| --- | --- | --- | --- |
| **行为监控**（Matrix 采用） | battery-canary、LeakCanary 的 WorkManager | 「谁在后台干了耗电的坏事」 | 无法给出精确的 mAh 数值 |
| **电量账本** | 系统 BatteryStats、`dumpsys batterystats` | 「每个 UID 精确耗了多少电」 | 需要系统权限，App 侧拿不到 |

`matrix-battery-canary` 属于前者：它**不追求精确电量**，而是监控一系列「耗电行为」——WakeLock 超时未释放、Alarm 高频重复、后台线程空转、后台偷偷扫描定位/WiFi/蓝牙、前台服务泄漏等，并在行为发生时**顺带采集调用栈**，直接定位到罪魁祸首的代码。

### 1.2 三大支柱

整个模块的地基是三样东西，缺一不可：

| 支柱 | 是什么 | 解决什么问题 | 核心类 |
| --- | --- | --- | --- |
| **Binder Hook** | 反射替换 `ServiceManager.sCache` 里的系统服务 Binder，用动态代理拦截调用 | 拦截 App 对 WakeLock/Alarm/定位/WiFi/蓝牙等系统服务的调用 | `SystemServiceBinderHooker` |
| **Jiffies** | 读 `/proc/<pid>/task/<tid>/stat` 的 CPU 时间片 | 量化「谁、占用了多少 CPU 时间」 | `ProcStatUtil` / `ProcStatReader` |
| **PowerProfile** | 读系统 `power_profile.xml` 得到各硬件的功耗参数 | 把「CPU 时间」换算成「耗电 mAh」 | `PowerProfile` |

三者配合的链路：**Hook 捕获耗电行为 → Jiffies 量化 CPU 占用 → PowerProfile 换算成电量**。

下面把三个支柱的**含义**与**作用**各用一句话讲透——它们分别回答监控链路里的三个子问题：

**① Binder Hook —— 解决「怎么知道 App 干了什么耗电的事」**

- **含义**：Android 里 App 与系统服务（`PowerManagerService`、`AlarmManagerService`、`LocationManagerService` 等）之间靠 **Binder** 做跨进程通信。App 拿 WakeLock、设 Alarm、请求定位，本质都是「通过 Binder 调系统服务的某个方法」；而 **Hook（钩子）** 就是"在半路把这个调用拦下来"。Matrix 的做法是：把系统服务缓存在 `ServiceManager.sCache` 里的那个 Binder 对象，**偷换成自己写的动态代理**——此后 App 每次调系统服务，都会先经过这个代理，Matrix 就能在代理里"偷听"到「谁、在什么时刻、调了什么方法」。
- **作用**：这是唯一能**直接拿到"耗电行为"本身**的手段。因为拿 WakeLock、设 Alarm 这类动作没有生命周期回调，不 Hook 就完全看不见。Hook 之后才能拦截 `acquireWakeLock`、`set`、`requestLocationUpdates` 等调用，并**顺带采集调用栈**，把耗电行为定位到具体代码行。

**② Jiffies —— 解决「怎么量化 CPU 被占用了多少」**

- **含义**：**jiffy 是 Linux 内核的 CPU 时间片单位**。Android 上 `JIFFY_HZ = 100`，即内核每秒产生 100 个 tick，**1 jiffy = 10ms**。每个线程"真正在 CPU 上跑了多久"就按 jiffies 累加，内核把这个累计值写进 `/proc/<pid>/task/<tid>/stat` 文件。所以 jiffies 的本质就是"**CPU 用了多少时间**"的计数器（用户态 `utime` + 内核态 `stime` + 子进程 `cutime`/`cstime`）。
- **作用**：耗电最大的来源是 CPU，要算耗电必须先知道"CPU 被占了多久"。jiffies 提供了**进程级、线程级**的精确 CPU 时间——既能知道"整个 App 用了多少 CPU"，也能定位"具体是哪个线程在后台空转烧 CPU"。它是 PowerProfile 换算电量时"时间"这一项的唯一输入。

**③ PowerProfile —— 解决「怎么把 CPU 时间换成电量」**

- **含义**：Android 设备出厂时，厂商会标定一份**功耗表** `power_profile.xml`，记录"每个硬件在每种状态下每小时消耗多少电"——例如 CPU 在 2.0GHz 档每小时多少 mAh、WiFi 扫描每小时多少 mAh、GPS 开启每小时多少 mAh。`PowerProfile` 就是负责把这张表读进内存、按需查询的类。
- **作用**：有了它，才能把 jiffies 得到的"时间"乘以"功耗"得到"电量"：**电量(mAh) = 功耗(mAh/h) × 时间(h)**。没有这张表，jiffies 只能告诉你"CPU 跑了 100 万 tick"，却无法回答"这值多少电"。

> **一句话串起来**：Hook 告诉你"发生了什么耗电行为"，Jiffies 告诉你"花了多少 CPU 时间"，PowerProfile 告诉你"这些时间值多少电量"——三者合起来，才能从"发现行为"一路走到"算出耗电"。

![Matrix 耗电监控整体架构](images/matrix-battery-overview.png)

### 1.3 类结构

```
matrix-battery-canary/src/main/java/com/tencent/matrix/batterycanary/
├── BatteryMonitorPlugin.java     # 插件入口，装配 Core
├── BatteryCanary.java            # 对外门面（Facade），静态 API
├── BatteryEventDelegate.java     # 电池状态事件分发
├── monitor/
│   ├── BatteryMonitorCore.java   # 核心调度：前后台 trace + Handler 驱动
│   ├── BatteryMonitorConfig.java # 运行配置（Builder 模式）
│   ├── BatteryMonitorCallback.java # 上报回调接口（定义所有告警类型）
│   ├── AppStats.java             # 一次 trace 期间的应用状态统计
│   └── feature/                  # 监控 Feature 体系（每个耗电维度一个）
│       ├── MonitorFeature.java   # Feature 接口 + Snapshot/Delta/Entry 数据模型
│       ├── AbsMonitorFeature.java
│       ├── JiffiesMonitorFeature.java    # CPU 时间（jiffies）
│       ├── WakeLockMonitorFeature.java   # WakeLock
│       ├── AlarmMonitorFeature.java      # Alarm
│       ├── LooperTaskMonitorFeature.java # Looper 任务
│       ├── LocationMonitorFeature.java   # 定位
│       ├── WifiMonitorFeature.java       # WiFi
│       ├── BlueToothMonitorFeature.java  # 蓝牙
│       ├── NotificationMonitorFeature.java # 通知
│       ├── CpuStatFeature.java           # CPU 状态/频率（电量换算）
│       └── ...
├── stats/                        # 统计与持久化
│   ├── BatteryStats.java / BatteryStatsFeature.java
│   ├── BatteryRecorder.java / BatteryRecord.java
├── utils/                        # Hook 与采集工具
│   ├── SystemServiceBinderHooker.java    # Binder Hook 基类
│   ├── PowerManagerServiceHooker.java    # WakeLock Hook
│   ├── AlarmManagerServiceHooker.java    # Alarm Hook
│   ├── LocationManagerServiceHooker.java # 定位 Hook
│   ├── WifiManagerServiceHooker.java     # WiFi Hook
│   ├── BluetoothManagerServiceHooker.java # 蓝牙 Hook
│   ├── ProcStatUtil.java / ProcStatReader.java # /proc 解析
│   ├── PowerProfile.java         # 功耗模型
│   └── CallStackCollector.java   # 调用栈采集
```

---

## 二、插件装配与前后台调度

### 2.1 BatteryMonitorPlugin：插件入口

`BatteryMonitorPlugin` 继承 Matrix 的 `Plugin`，职责极薄——只负责把 `BatteryMonitorCore` 包装起来，把生命周期事件转发给它：

```java
public class BatteryMonitorPlugin extends Plugin {
    final BatteryMonitorCore mDelegate;

    public BatteryMonitorPlugin(BatteryMonitorConfig config) {
        mDelegate = new BatteryMonitorCore(config);
    }

    @Override public void start() { super.start(); mDelegate.start(); }
    @Override public void stop()  { super.stop();  mDelegate.stop(); }
    @Override public void onForeground(boolean isForeground) { mDelegate.onForeground(isForeground); }
}
```

真正的逻辑全在 `BatteryMonitorCore` 里。另一个类 `BatteryCanary` 是对外门面，提供静态 API 给业务方取 feature、读当前 jiffies、注册电池状态监听：

```java
final public class BatteryCanary {
    // 拿某个 feature（如 JiffiesMonitorFeature）
    public static <T extends MonitorFeature> T getMonitorFeature(Class<T> clazz) { ... }
    // 读当前 jiffies 快照
    public static void currentJiffies(@NonNull final Callback<JiffiesSnapshot> callback) { ... }
}
```

### 2.2 BatteryMonitorCore：核心调度

`BatteryMonitorCore` 是大脑，它做了三件事：

1. **持有所有 Feature**，通过 `configure` 把自身注入每个 Feature；
2. **在独立 HandlerThread 上驱动调度**（`mHandler` / `mCanaryHandler`）；
3. **实现所有 Feature 的 Listener 接口**，把各 Feature 的告警统一转给 `config.callback` 上报。

```java
public class BatteryMonitorCore implements
        LooperTaskMonitorFeature.LooperTaskListener,
        WakeLockMonitorFeature.WakeLockListener,
        AlarmMonitorFeature.AlarmListener,
        JiffiesMonitorFeature.JiffiesListener, ... {

    public BatteryMonitorCore(BatteryMonitorConfig config) {
        mConfig = config;
        // 独立线程：默认用 MatrixHandlerThread，可自定义 canaryThread
        HandlerThread thread = config.canaryThread != null
                ? config.canaryThread : MatrixHandlerThread.getDefaultHandlerThread();
        mHandler = new Handler(thread.getLooper(), this);
        ...
        for (MonitorFeature plugin : config.features) {
            plugin.configure(this);   // 注入自身
        }
    }
}
```

> **易错点**：`BatteryMonitorCore` 同时实现了一堆 `*Listener` 接口，但接口方法默认是空实现（如 `onTaskTrace`、`onAlarmDuplicated`），真正的行为在 `config.callback` 里。这意味着**如果你不设置 callback，默认的 `BatteryPrinter` 只会把结果打印到日志，什么也不上报**。

### 2.3 前后台 trace 机制

耗电监控的「采样窗口」是**前后台切换**驱动的，这是理解整个模块的关键：

- **退后台**：开始一次 trace（`notifyTraceBegin`），之后每 `backgroundLoopCheckTime`（默认 10 分钟）做一次后台检查；
- **回前台**：结束这次 trace（`notifyTraceEnd`），把这段时间内累积的 delta 汇总上报。

```java
public void onForeground(boolean isForeground) {
    mAppForeground = isForeground;
    if (!isForeground) {
        // 退后台：
        // 1. 清掉所有挂起的检查
        mHandler.removeCallbacksAndMessages(null);
        // 2. 延迟 greyTime(默认 30s) 后开始一次 jiffies trace
        mHandler.sendMessageDelayed(obtainMsg(MSG_ID_JIFFIES_START), mMonitorDelayMillis);
        // 3. 启动后台循环检查
        if (mBackgroundModeEnabled) {
            mBgLooperTask = new BackgroundLoopCheckTask();
            mHandler.postDelayed(mBgLooperTask, mBgLooperMillis);
        }
    } else {
        // 回前台：
        // 1. 停掉后台循环检查
        // 2. 立即结束 jiffies trace（插到队首）
        mHandler.sendMessageAtFrontOfQueue(obtainMsg(MSG_ID_JIFFIES_END));
        // 3. 启动前台循环检查
        if (mForegroundModeEnabled) { ... }
    }
    for (MonitorFeature plugin : mConfig.features) {
        plugin.onForeground(isForeground);
    }
}
```

![前后台 trace 调度流程](images/matrix-battery-trace.png)

这个设计有几个精妙点：

| 设计点 | 作用 |
| --- | --- |
| `greyTime`（默认 30s 延迟） | 退后台后延迟 30s 才开始 trace，**跳过退后台瞬间的收尾工作**，避免把「退后台本身的开销」算进后台耗电 |
| trace 开始/结束由消息驱动 | `MSG_ID_JIFFIES_START` / `MSG_ID_JIFFIES_END`，前台的 END 用 `sendMessageAtFrontOfQueue` 抢占，保证及时 |
| 前台/后台独立 loop | `ForegroundLoopCheckTask` 和 `BackgroundLoopCheckTask` 各自按不同周期驱动 |

### 2.4 BatteryMonitorConfig：配置

`BatteryMonitorConfig` 用 Builder 模式装配，核心可调项：

```java
public static final long DEF_WAKELOCK_TIMEOUT = 2 * 60 * 1000L; // WakeLock 超时 2min
public static final long DEF_JIFFIES_DELAY = 30 * 1000L;        // 退后台延迟 30s
public static final long DEF_FOREGROUND_SCHEDULE_TIME = 20 * 60 * 1000L; // 前台 20min
public static final long DEF_BACKGROUND_SCHEDULE_TIME = 10 * 60 * 1000L; // 后台 10min

public BatteryMonitorConfig build() {
    // 按 weight 从大到小排序 features，决定执行顺序
    Collections.sort(config.features, (o1, o2) -> Integer.compare(o2.weight(), o1.weight()));
    if (config.batteryStats == null) config.batteryStats = new BatteryStats.BatteryStatsImpl();
    if (config.callStackCollector == null) config.callStackCollector = new CallStackCollector();
    return config;
}
```

关键开关与阈值一览：

| 配置项 | 默认值 | 含义 |
| --- | --- | --- |
| `wakelockTimeout` | 2 min | WakeLock 持有超时阈值 |
| `wakelockWarnCount` | 30 | 单个 WakeLock 超时告警次数上限 |
| `greyTime` | 30 s | 退后台到开始 trace 的延迟 |
| `foregroundLoopCheckTime` | 20 min | 前台循环检查周期 |
| `backgroundLoopCheckTime` | 10 min | 后台循环检查周期 |
| `fgThreadWatchingLimit` / `bgThreadWatchingLimit` | 10000 / 5000 | 线程看门狗的 jiffies/min 阈值 |
| `isAmsHookEnabled` | DEBUG | 是否开启系统服务 Binder Hook（默认只在 debug 包开） |

> **易错点**：`isAmsHookEnabled` 默认是 `BuildConfig.DEBUG`，即**只有 debug 包才开启 Binder Hook**。生产包若要监控 WakeLock/Alarm，必须显式 `enableAmsHook(true)`——因为反射替换系统服务 Binder 属于高危操作，官方默认关掉。

---

## 三、Feature 体系与数据模型

### 3.1 MonitorFeature 接口

每个耗电维度都是一个 `MonitorFeature`，接口只定义 6 个生命周期方法：

```java
public interface MonitorFeature {
    void configure(BatteryMonitorCore monitor);  // 注入 Core
    void onTurnOn();                             // 插件 start 时
    void onTurnOff();                            // 插件 stop 时
    void onForeground(boolean isForeground);     // 前后台切换时
    void onBackgroundCheck(long duringMillis);   // 后台循环检查时（duringMillis = 退后台时长）
    int weight();                                // 排序权重（决定执行顺序）
}
```

`AbsMonitorFeature` 提供了默认实现，`AbsTaskMonitorFeature` 则扩展出「任务型」Feature（LooperTask / CpuStat 等）。

### 3.2 Snapshot / Delta / Entry

这是 battery-canary 最精巧的**数据模型设计**，用于「两次采样做差」：

- **`Snapshot`**：一次采样快照，记录时间戳 `time = SystemClock.uptimeMillis()`，以及若干 `Entry`；
- **`Entry`**：数据容器，分 `DigitEntry`（数字）、`BeanEntry`（对象）、`ListEntry`（列表）三种，统一了「差值的计算」；
- **`Delta`**：两次 Snapshot 的差值，`computeDelta()` 由各 Snapshot 自定义。

```java
public abstract class Snapshot<RECORD extends Snapshot> {
    public final long time;
    public abstract Delta<RECORD> diff(RECORD bgn);   // 和更早的快照做差

    public abstract static class Delta<RECORD extends Snapshot> {
        public final RECORD bgn, end, dlt;
        public final long during;                      // end.time - bgn.time
    }
}
```

为什么这么设计？因为耗电监控本质是「**算增量**」：CPU jiffies 是单调递增的计数器，Alarm/WakeLock 是累加的事件数，只有做差才能得到「这段时间内」的变化量。`DigitEntry.diff` / `ListDiffer` / `BeanDiffer` 把「做差」抽象成通用逻辑，每个 Feature 只需定义自己的 Snapshot 字段，diff 自动完成。

### 3.3 各 Feature 一览

按 `weight()` 排序（越大越先执行），`JiffiesMonitorFeature` 的 `weight = Integer.MAX_VALUE` 排第一：

| Feature | 监控对象 | 核心数据来源 |
| --- | --- | --- |
| `JiffiesMonitorFeature` | 进程/线程 CPU 时间 | `/proc/<pid>/task/<tid>/stat` |
| `CpuStatFeature` | CPU 各核各频率档时间分布 | `/proc/stat` + PowerProfile |
| `WakeLockMonitorFeature` | WakeLock 获取/释放/超时 | Hook PowerManagerService |
| `AlarmMonitorFeature` | Alarm 设置/重复 | Hook AlarmManagerService |
| `LooperTaskMonitorFeature` | Looper 任务耗时/过热 | Hook Looper |
| `LocationMonitorFeature` | 定位请求 | Hook LocationManagerService |
| `WifiMonitorFeature` | WiFi 扫描 | Hook WifiManagerService |
| `BlueToothMonitorFeature` | 蓝牙扫描 | Hook BluetoothManagerService |
| `NotificationMonitorFeature` | 通知（坏通知） | Hook NotificationManagerService |
| `DeviceStatMonitorFeature` | 电池温度、CPU 频率 | 系统广播 + `/sys` |
| `AppStatMonitorFeature` | 应用前后台状态占比 | 生命周期 Owner |

---

## 四、Binder Hook：拦截系统服务调用

### 4.1 为什么要 Hook 系统服务

App 拿 WakeLock、设 Alarm、请求定位，最终都走 **Binder 跨进程调用**到系统服务（`PowerManagerService`、`AlarmManagerService` 等）。常规手段（如 `ActivityLifecycleCallbacks`）**拿不到这些调用**——它们没有生命周期回调。所以 Matrix 直接在 Binder 层做文章：**把系统服务的 Binder 换成自己的代理**，在代理里拦截每一个方法调用。

### 4.2 SystemServiceBinderHooker 原理

核心类是 `SystemServiceBinderHooker`，套路是「**反射偷换 ServiceManager 缓存里的 Binder**」：

```java
public boolean doHook() {
    BinderProxyHandler binderProxyHandler = new BinderProxyHandler(mServiceName, mServiceClass, mHookCallback);
    IBinder delegateBinder = binderProxyHandler.createProxyBinder();

    // 反射拿到 ServiceManager 的静态缓存 sCache（Map<String, IBinder>）
    Class<?> serviceManagerCls = Class.forName("android.os.ServiceManager");
    Field cacheField = serviceManagerCls.getDeclaredField("sCache");
    cacheField.setAccessible(true);
    Map<String, IBinder> cache = (Map) cacheField.get(null);
    cache.put(mServiceName, delegateBinder);   // 用代理 Binder 替换原 Binder

    mOriginServiceBinder = binderProxyHandler.getOriginBinder(); // 保留原 Binder 用于还原
    return true;
}
```

替换进去的 `delegateBinder` 是一个 `java.lang.reflect.Proxy` 动态代理，它的 `InvocationHandler` 拦截了 `queryLocalInterface`：

```java
public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
    if ("queryLocalInterface".equals(method.getName())) {
        return mServiceManagerProxy;   // 返回真正的业务代理
    }
    return method.invoke(mOriginBinder, args); // 其余调用透传给原 Binder
}
```

`mServiceManagerProxy` 是另一层代理，实现了 `IBinder` + `IInterface` + 具体服务接口（如 `IAlarmManager`），在它里面做真正的拦截：

```java
return Proxy.newProxyInstance(classLoader,
        new Class[]{IBinder.class, IInterface.class, serviceManagerCls},
        new InvocationHandler() {
            public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
                callback.onServiceMethodInvoke(method, args);                    // ① 通知：方法被调用了
                Object result = callback.onServiceMethodIntercept(origin, method, args); // ② 拦截：可选替换返回
                if (result != null) return result;
                return method.invoke(originManagerService, args);                // ③ 透传：继续执行原方法
            }
        });
```

![Binder Hook 拦截链路](images/matrix-battery-hook.png)

三层结构梳理：

| 层 | 角色 | 作用 |
| --- | --- | --- |
| 原 Binder | `ServiceManager.sCache` 里原本的 `IBinder` | 真正通向系统服务的通道 |
| 代理 Binder（外层） | 替换进 sCache 的 `Proxy` | 拦截 `queryLocalInterface`，返回业务代理 |
| 业务代理（内层） | 实现 `IAlarmManager` 等的 `Proxy` | 拦截每个业务方法，做监控 + 透传 |

### 4.3 各 ServiceHooker

基类之上，每个系统服务对应一个 Hooker，实现具体的「拦截什么方法」：

| Hooker | 拦截的服务 | 拦截的方法 |
| --- | --- | --- |
| `PowerManagerServiceHooker` | PowerManagerService | `acquireWakeLock` / `releaseWakeLock` |
| `AlarmManagerServiceHooker` | AlarmManagerService | `set` / `setRepeating` / `remove` |
| `LocationManagerServiceHooker` | LocationManagerService | `requestLocationUpdates` / `removeUpdates` |
| `WifiManagerServiceHooker` | WifiManagerService | `startScan` |
| `BluetoothManagerServiceHooker` | BluetoothManagerService | `startDiscovery` / `registerScanner` |
| `NotificationManagerServiceHooker` | NotificationManagerService | `enqueueNotification` |

以 `PowerManagerServiceHooker` 为例，它解析 `acquireWakeLock` 的参数（token / flags / tag / WorkSource），转成 `IListener.onAcquireWakeLock` 回调：

```java
// PowerManagerServiceHooker 内部，拦截 acquireWakeLock：
if (method.getName().equals("acquireWakeLock")) {
    IBinder token = (IBinder) args[0];
    int flags = (int) args[1];
    String tag = (String) args[2];
    WorkSource workSource = (WorkSource) args[4];
    listener.onAcquireWakeLock(token, flags, tag, packageName, workSource, historyTag);
}
```

> **易错点**：`doUnHook` 还原 Binder 时有一个「**一致性检查**」——只有当 `sCache` 里当前的 Binder 还是自己的 `mDelegateServiceBinder` 时才还原。这是防止「别的 hook 框架又把 Binder 换走了，我们却把人家换掉」的防御。

---

## 五、Jiffies：CPU 时间采集

### 5.1 jiffies 是什么

**jiffy 是 Linux 内核的 CPU 时间片单位**。Android 上 `JIFFY_HZ = 100`，即**内核每秒产生 100 个 tick，1 jiffy = 10ms**。进程/线程累计消耗的 CPU 时间就用 jiffies 计数，记录在 `/proc` 文件系统里。

```java
public static final int JIFFY_HZ = 100;          // 1 秒 = 100 jiffies
public static final int JIFFY_MILLIS = 1000 / JIFFY_HZ; // 1 jiffy = 10ms
```

Matrix 用它来回答两个问题：**「这段时间这个进程/线程占用了多少 CPU」** 和 **「CPU 占用是否异常（后台空转）」**。

### 5.2 读 /proc/<pid>/task/<tid>/stat

Linux 把每个线程的调度信息暴露在 `/proc/<pid>/task/<tid>/stat`，格式形如：

```
166114 (main) R 128 128 0 0 ... 166114 129684 0 0 ...
                         ↑utime  ↑stime
```

其中第 14、15 字段是关键：

| 字段 | 位置 | 含义 |
| --- | --- | --- |
| `utime` | 第 14 字段 | 该线程**用户态** CPU 时间（jiffies） |
| `stime` | 第 15 字段 | 该线程**内核态** CPU 时间（jiffies） |
| `cutime` | 第 16 字段 | 已等待子进程的用户态时间 |
| `cstime` | 第 17 字段 | 已等待子进程的内核态时间 |

`JiffiesMonitorFeature` 枚举 `/proc/<pid>/task/` 下所有子目录（每个线程一个 tid 目录），逐个解析：

```java
private static List<ThreadInfo> parseThreadsInfo(int pid) {
    File taskDir = new File("/proc/" + pid + "/task/");
    for (File file : taskDir.listFiles()) {
        if (file.isDirectory()) {
            ThreadInfo threadInfo = of(pid, Integer.parseInt(file.getName()));
            threadInfoList.add(threadInfo);   // 每个线程一个 ThreadInfo
        }
    }
}
```

### 5.3 ProcStatUtil 解析

`ProcStatUtil.ProcStat` 解析出 utime/stime/cutime/cstime，`getJiffies()` 把它们相加：

```java
public static class ProcStat {
    public long utime, stime, cutime, cstime;
    public long getJiffies() {
        return utime + stime + cutime + cstime;  // 一个线程/进程的总 CPU 时间
    }
}
```

进程级 jiffies 读 `/proc/<pid>/stat`（不含 `/task`），线程级读 `/proc/<pid>/task/<tid>/stat`。`ProcStatReader`（来自 Facebook 开源）是一个高性能的字符流解析器，避免 `String.split` 的开销。

> **易错点**：jiffies 是**单调递增的累计值**，不是「当前 CPU 占用率」。所以电池监控里所有 jiffies 都必须「**两次快照做差**」（对应 3.2 的 Delta 机制），差值才代表「这段时间的 CPU 消耗」。单个快照的绝对值没有意义。

---

## 六、PowerProfile：功耗模型与电量换算

### 6.1 power_profile.xml 是什么

Android 系统内置了一张「功耗表」`power_profile.xml`，记录设备每个硬件的平均功耗参数（单位 mA 或 mAh），由厂商在出厂时标定。`PowerProfile` 负责把它读出来：

```java
public void readPowerValuesFromRes(Context context, String fileName) {
    int id = context.getResources().getIdentifier("power_profile", "xml", "android");
    parser = resources.getXml(id);   // 读系统的 framework 资源
    readPowerValuesFromXml(context, parser);
}
```

读取有**三级回退**（对应三种来源）：

| 优先级 | 来源 | 说明 |
| --- | --- | --- |
| 1 | framework 资源 `power_profile.xml` | 系统 `android` 包的资源 |
| 2 | 厂商定制目录 | `$CUST_POLICY_DIRS/xml/power_profile.xml`（如 `/hw_product/etc/xml/`） |
| 3 | 测试文件 `power_profile_test.xml` | debug 兜底 |

读完还要 `smoke()` 自检——校验 CPU 簇数、频率档数、核数与实际设备匹配，不匹配就抛异常并回退下一级。

### 6.2 功耗 × 时间 = 电量

`power_profile.xml` 里的关键项（`PowerProfile` 中都有对应常量）：

| 常量 | 含义 |
| --- | --- |
| `cpu.active` / `cpu.idle` / `cpu.suspend` | CPU 各状态功耗 |
| `cpu.core_power.cluster0`（数组） | 每个 CPU 频率档的功耗（mAh） |
| `wifi.scan` / `wifi.on` / `wifi.active` | WiFi 各状态功耗 |
| `gps.on` | GPS 功耗 |
| `bluetooth.on` / `bluetooth.active` | 蓝牙功耗 |
| `radio.on` / `radio.active` / `radio.scanning` | 蜂窝网络功耗 |
| `battery.capacity` | 电池容量（mAh） |

换算公式是**「功耗 × 时间 = 电量」**：`电量(mAh) = 功耗(mA) × 时间(h)`。

### 6.3 CPU 耗电换算

CPU 是最大的耗电头，Matrix 用 `CpuStatFeature` 精确到「每个核 × 每个频率档」的耗电。核心方法 `configureCpuSip`：

```java
public double configureCpuSip(PowerProfile powerProfile) {
    double sipSum = 0;
    for (int i = 0; i < cpuCoreStates.size(); i++) {          // 遍历每个 CPU 核
        List<DigitEntry<Long>> stepJiffies = cpuCoreStates.get(i).getList();
        for (int j = 0; j < stepJiffies.size(); j++) {        // 遍历每个频率档
            double jiffy = stepJiffies.get(j).get();
            int cluster = powerProfile.getClusterByCpuNum(i);
            double power = powerProfile.getAveragePowerForCpuCore(cluster, j); // 该档功耗 mAh
            double sip = power * (jiffy * JIFFY_MILLIS / ONE_HOR);   // 功耗 × 时间
            sipSum += sip;
        }
    }
    return sipSum;
}
```

拆解这个公式（关键）：

```
sip(mAh) = power(mAh) × (jiffy × 10ms / 3600000ms)
         = power × jiffy × 10 / 3600000
```

| 变量 | 含义 |
| --- | --- |
| `jiffy` | 该核在该频率档累计的 jiffies 数 |
| `jiffy × JIFFY_MILLIS` | jiffies 换算成毫秒（1 jiffy = 10ms） |
| `÷ ONE_HOR` | 换算成小时（1 小时 = 3600000ms） |
| `power` | 该频率档的每小时功耗（mAh，来自 power_profile） |

`configureProcSip` 则是把**进程**的总 jiffies，按「各核各频率档的时间占比」分摊，算出这个进程的 CPU 耗电：

```java
public double configureProcSip(PowerProfile powerProfile, long procJiffies) {
    // 先算出全核各档总 jiffies，再按占比把 procJiffies 分摊到各档，乘以对应功耗
    double figuredJiffies = ((double) jiffy / jiffySum) * procJiffies;
    double power = powerProfile.getAveragePowerForCpuCore(i, j);
    double sip = power * (figuredJiffies * JIFFY_MILLIS / ONE_HOR);
}
```

![Jiffies 采集与电量换算](images/matrix-battery-jiffies.png)

> **易错点**：这是**估算，不是实测**。`power_profile.xml` 是厂商出厂标定的「平均」功耗，实际耗电随电压、温度、负载波动。所以文档里的 `cpu_sip`（如 `12.34(mAh)/min`）只能用于**横向对比**（这个版本比上个版本多耗了多少电），不能当作精确电量账本。真正的精确值只有系统 `BatteryStats` 才有。

---

## 七、核心监控项

### 7.1 WakeLock 监控

**WakeLock**（`PowerManager.WakeLock`）是「阻止 CPU/屏幕休眠」的锁，后台长期持有会持续唤醒设备，是 Android 耗电的头号元凶。`WakeLockMonitorFeature` 通过 Hook `PowerManagerService` 拦截 `acquireWakeLock` / `releaseWakeLock`：

```java
public void onAcquireWakeLock(IBinder token, int flags, String tag, String packageName, ...) {
    String stack = shouldTracing(tag) ? callStackCollector.collectCurr() : "";  // 采集调用栈
    WakeLockTrace wakeLockTrace = new WakeLockTrace(token, tag, flags, packageName, stack);
    wakeLockTrace.setListener(new OverTimeListener() {
        public void onWakeLockOvertime(int warningCount, WakeLockRecord record) {
            getListener().onWakeLockTimeout(warningCount, record);  // 超时告警
        }
    });
    wakeLockTrace.start(mHandler, mOverTimeMillis);   // 启动超时计时（默认 2min）
    mWorkingWakeLocks.put(token, wakeLockTrace);      // 记录在案
}
```

监控逻辑三要点：

| 场景 | 判定 | 处理 |
| --- | --- | --- |
| 正常释放 | `onReleaseWakeLock` 匹配到 token | 结束 trace，记录一次 `WakeLockRecord` |
| 超时未释放 | `WakeLockTrace` 计时到期 | 回调 `onWakeLockTimeout`，最多告警 `wakelockWarnCount`(30) 次 |
| 后台仍持有 | `onBackgroundCheck` 发现未释放 | 回调 `onWakeLockTimeout(record, backgroundMillis)` |

「后台仍持有」是重点：`onBackgroundCheck` 在退后台后每 10 分钟跑一次，发现还有 WakeLock 没释放，说明 App 在后台阻止设备休眠，直接定位。

### 7.2 Alarm 监控

**Alarm**（`AlarmManager`）会定时唤醒设备执行任务，`setRepeating` 或高频 `set` 会让系统频繁从休眠中醒来。`AlarmMonitorFeature` 拦截 `set` / `setRepeating` / `remove`：

```java
public void onAlarmSet(int type, long triggerAtMillis, long windowMillis,
                       long intervalMillis, int flags, PendingIntent operation, ...) {
    AlarmRecord alarmRecord = new AlarmRecord(type, triggerAtMillis, windowMillis, intervalMillis, flags, stack);
    if (operation != null || onAlarmListener != null) {
        int traceKey = operation.hashCode();     // 用 PendingIntent 的 hashCode 作为 key
        mAlarmTracing.onSet(traceKey, alarmRecord);   // 记录 + 去重
    }
}
```

`AlarmTracing` 的核心是**重复检测**——同一个 `PendingIntent`（相同 key）被多次 set 而未 remove，就是「重复闹钟」，回调 `onAlarmDuplicated(duplicatedCount, record)`。上报里会区分 `inc_dupli_group`（重复的组数）和 `inc_dupli_count`（重复次数）。

### 7.3 Looper 任务监控

`LooperTaskMonitorFeature` 监控 **Looper 消息的耗时与并发**，用于定位「主线程被哪些消息持续占满」。它把每个 Message 当作一个「任务」，记录其执行耗时，产出 `TaskJiffiesSnapshot`，超阈值时回调 `onLooperTaskOverHeat`（任务过热）和 `onLooperConcurrentOverHeat`（并发过热）。

### 7.4 线程看门狗

`JiffiesMonitorFeature` 内置 `ThreadWatchDog`，专门抓「**后台线程长时间空转烧 CPU**」。判定逻辑在 `BatteryPrinter.checkBadThreads` 里：

```java
for (ThreadJiffiesEntry threadJiffies : delta.dlt.threadEntries.getList()) {
    if (!threadJiffies.stat.toUpperCase().contains("R")) continue;  // 只看还在 Running 的线程
    long avgJiffies = threadJiffies.get() / minute;                  // 平均每分钟 jiffies
    if (appStats.isForeground()) {
        if (minute > 10 && avgJiffies > fgThreadWatchingLimit) {     // 前台阈值 10000
            feature.watchBackThreadSate(true, pid, tid);            // 拉进看门狗盯梢
        }
    } else {
        if (minute > 10 && avgJiffies > bgThreadWatchingLimit) {     // 后台阈值 5000
            feature.watchBackThreadSate(false, pid, tid);
        }
    }
}
```

判定条件：**状态是 R（Running）+ 运行超过 10 分钟 + 平均 jiffies/min 超阈值**。命中后看门狗会持续盯这个线程，必要时 dump 出它的调用栈（`Thread.getAllStackTraces`）。

> **换算**：10000 jiffies/min ≈ 10000 × 10ms / 60s ≈ **167% CPU**（多核）。后台线程若持续这个量级，基本可以断定在空转。

### 7.5 前台服务泄漏

`AppStatMonitorFeature` 监控**前台服务（Foreground Service）**：App 退到后台后，如果还挂着前台服务不关，系统会判定 App 仍在前台，从而放行更多后台行为（变相耗电）。回调 `onForegroundServiceLeak(isMyself, appImportance, ...)` 上报。

### 7.6 定位 / WiFi / 蓝牙扫描

三个 Feature 思路一致——Hook 对应系统服务，统计「**扫描/请求次数**」：

| Feature | 拦截的调用 | 上报的 delta 字段 |
| --- | --- | --- |
| `LocationMonitorFeature` | `requestLocationUpdates` | `scanCount`（定位请求次数） |
| `WifiMonitorFeature` | `startScan` | `scanCount`（扫描次数）+ `queryCount` |
| `BlueToothMonitorFeature` | `startDiscovery` / `registerScanner` | `regsCount` / `discCount` / `scanCount` |

定位、WiFi 扫描、蓝牙扫描都是「硬件级耗电」，后台偷偷扫描尤其致命，这类监控能直接暴露「哪个 App 在后台不停扫描」。

---

## 八、上报与统计

### 8.1 BatteryMonitorCallback

所有告警都收敛到 `BatteryMonitorCallback` 接口，业务方实现它来接收：

```java
public interface BatteryMonitorCallback extends ... {
    void onTraceBegin();                                    // trace 开始
    void onTraceEnd(boolean isForeground);                  // trace 结束（上报时机）
    void onWakeLockTimeout(int warningCount, WakeLockRecord record);
    void onWakeLockTimeout(WakeLockRecord record, long backgroundMillis);
    void onAlarmDuplicated(int duplicatedCount, AlarmRecord record);
    void onLooperTaskOverHeat(List<Delta<TaskJiffiesSnapshot>> deltas);
    void onForegroundServiceLeak(boolean isMyself, int appImportance, ...);
    void onAppSateLeak(boolean isMyself, int appImportance, ...);
    ...
}
```

默认实现 `BatteryPrinter` 只是把结果格式化打印到 logcat（`PowerTest` 字样的大段日志），**不真正上报**。业务方要接自己的上报通道，就覆盖这些方法。

### 8.2 BatteryStatsFeature

`BatteryStatsFeature` 负责把 `CompositeMonitors` 汇总的数据落库/上报。`CompositeMonitors` 是「一次 trace 的所有 Feature 快照的聚合」，它把 jiffies、Alarm、WakeLock、CPU 状态等统一管理，并提供 `getCpuLoad()`（CPU 负载）、`computeAvgJiffies()`（平均 jiffies）等聚合计算。

### 8.3 BatteryRecorder

`BatteryRecorder` / `BatteryRecord` 用于把监控数据**持久化**（写文件），支持跨进程/跨启动累积，适合做「长时间的电量趋势分析」。

---

## 附：高频速记

- **三大支柱**：Binder Hook（拦截系统服务调用）+ Jiffies（/proc 读 CPU 时间）+ PowerProfile（功耗模型换算电量）。
- **定位**：不测精确电量，而是「揪出耗电元凶」——谁超时持 WakeLock、谁疯狂设 Alarm、哪个线程空转烧 CPU、谁后台偷偷扫描定位。
- **Binder Hook 原理**：反射替换 `ServiceManager.sCache` 里的 Binder 为动态代理，拦截 `queryLocalInterface` 返回业务代理，再拦截每个业务方法后透传原 Binder。
- **Jiffies**：1 jiffy = 10ms（`JIFFY_HZ=100`）；读 `/proc/<pid>/task/<tid>/stat` 的 `utime+stime+cutime+cstime`；是单调累计值，必须做差才有意义。
- **电量换算**：`电量(mAh) = power(mAh) × (jiffy × 10ms / 3600000ms)`，power 来自 `power_profile.xml`；这是估算，只能横向对比。
- **前后台 trace**：退后台延迟 `greyTime`(30s) 开始 trace，回前台结束；前台 20min/后台 10min 循环检查。
- **核心监控项**：WakeLock（超时/后台持有）、Alarm（重复）、Looper 任务（过热）、线程看门狗（R 状态 + 超阈值）、前台服务泄漏、定位/WiFi/蓝牙扫描次数。
- **关键开关**：`isAmsHookEnabled` 默认仅 DEBUG 开启，生产要 Hook 必须显式 `enableAmsHook(true)`。
- **关键类**：`BatteryMonitorPlugin`（入口）→ `BatteryMonitorCore`（调度）→ `MonitorFeature` 各子类（监控）→ `SystemServiceBinderHooker`（Hook）→ `ProcStatUtil` + `PowerProfile`（采集/换算）→ `BatteryMonitorCallback`（上报）。
