# Matrix Android 耗电监控方案详解

> 手机耗电快，90% 的元凶是 App 的「坏习惯」：后台偷偷拿着 WakeLock 不让 CPU 睡觉、频繁设 Alarm 唤醒系统、某个线程空转烧 CPU、后台不停扫描定位。腾讯微信开源的 APM 框架 Matrix，其 `matrix-battery-canary` 模块就是用来**揪出这些坏习惯的**——它不追求精确测电量，而是找出「是谁、在什么代码、干了什么耗电的事」。本文先补基础概念，再逐层拆解它的原理、Hook 机制、CPU 时间采集与电量换算算法。

## 目录

- [一、App 为什么会耗电：先看清问题](#一app-为什么会耗电先看清问题)
  - [1.1 六大耗电元凶](#11-六大耗电元凶)
  - [1.2 两类监控思路](#12-两类监控思路)
- [二、前置概念：看懂本文需要的 6 个基础](#二前置概念看懂本文需要的-6-个基础)
  - [2.1 Binder：App 与系统服务的「电话线」](#21-binderapp-与系统服务的电话线)
  - [2.2 Hook / 反射 / 动态代理：怎么「偷听」电话](#22-hook--反射--动态代理怎么偷听电话)
  - [2.3 CPU 时间与 jiffies：CPU 干了多少活](#23-cpu-时间与-jiffiescpu-干了多少活)
  - [2.4 /proc：Linux 把运行状态写成「文件」](#24-proclinux-把运行状态写成文件)
  - [2.5 WakeLock 与 Alarm：两大耗电元凶](#25-wakelock-与-alarm两大耗电元凶)
  - [2.6 mAh 与功耗模型：电量怎么算](#26-mah-与功耗模型电量怎么算)
- [三、整体架构：一张图看懂全貌](#三整体架构一张图看懂全貌)
  - [3.1 三大支柱](#31-三大支柱)
  - [3.2 完整链路](#32-完整链路)
  - [3.3 类结构](#33-类结构)
- [四、支柱一：Binder Hook（拦截耗电行为）](#四支柱一binder-hook拦截耗电行为)
  - [4.1 为什么要 Hook 系统服务](#41-为什么要-hook-系统服务)
  - [4.2 双层动态代理](#42-双层动态代理)
  - [4.3 各 ServiceHooker](#43-各-servicehooker)
- [五、支柱二：Jiffies（量化 CPU 时间）](#五支柱二jiffies量化-cpu-时间)
  - [5.1 读 /proc 拿 CPU 时间](#51-读-proc-拿-cpu-时间)
  - [5.2 两次快照做差](#52-两次快照做差)
- [六、支柱三：PowerProfile（换算电量）](#六支柱三powerprofile换算电量)
  - [6.1 power_profile.xml 是什么](#61-power_profilexml-是什么)
  - [6.2 功耗 × 时间 = 电量](#62-功耗--时间--电量)
  - [6.3 CPU 耗电换算](#63-cpu-耗电换算)
- [七、调度机制：前后台 trace](#七调度机制前后台-trace)
  - [7.1 为什么按前后台划分](#71-为什么按前后台划分)
  - [7.2 完整调度流程](#72-完整调度流程)
- [八、监控项详解：六大元凶怎么抓](#八监控项详解六大元凶怎么抓)
  - [8.1 WakeLock 监控](#81-wakelock-监控)
  - [8.2 Alarm 监控](#82-alarm-监控)
  - [8.3 Looper 任务监控](#83-looper-任务监控)
  - [8.4 线程看门狗](#84-线程看门狗)
  - [8.5 前台服务泄漏](#85-前台服务泄漏)
  - [8.6 定位 / WiFi / 蓝牙扫描](#86-定位--wifi--蓝牙扫描)
- [九、数据模型与上报](#九数据模型与上报)
  - [9.1 Snapshot / Delta：两次采样做差](#91-snapshot--delta两次采样做差)
  - [9.2 Feature 体系](#92-feature-体系)
  - [9.3 上报链路](#93-上报链路)
- [附：高频速记](#附高频速记)

---

## 一、App 为什么会耗电：先看清问题

### 1.1 六大耗电元凶

在讲 Matrix 怎么做之前，先要知道「问题是什么」。一个 App 的电量，绝大多数不是"正常用掉"的，而是被下面这些**坏习惯**偷偷吃掉的：

| 元凶 | 干什么坏事 | 为什么耗电 |
| --- | --- | --- |
| **WakeLock 泄漏** | 申请了唤醒锁却忘了释放 | 锁住 CPU/屏幕不让休眠，设备一直醒着 |
| **Alarm 滥用** | 频繁设闹钟、`setRepeating` 不取消 | 每次闹钟都唤醒系统，频繁打断休眠 |
| **后台线程空转** | 线程在后台死循环 / 忙等 | 持续占满 CPU，CPU 是最大耗电源 |
| **前台服务不关** | 退后台还挂着前台服务 | 系统误以为 App 在前台，放行更多后台行为 |
| **后台扫描** | 后台不停扫定位 / WiFi / 蓝牙 | 定位、无线扫描都是硬件级耗电 |
| **Looper 消息过热** | 主线程消息持续塞满 | 消息处理本身也要烧 CPU |

Matrix 的目标，就是**监控这些行为，并在行为发生时抓取调用栈**，直接告诉开发者"哪行代码在耗电"。

### 1.2 两类监控思路

Android 上「耗电监控」其实有两条路：

| 思路 | 代表 | 能回答 | 局限 |
| --- | --- | --- | --- |
| **行为监控**（Matrix 采用） | battery-canary | 「谁在后台干了耗电的坏事」 | 给不出精确 mAh 数值 |
| **电量账本** | 系统 BatteryStats、`dumpsys batterystats` | 「每个 UID 精确耗了多少电」 | 要系统权限，App 拿不到 |

Matrix 走第一条路：**不追求精确电量，而是监控耗电行为本身**。这决定了它后面的所有技术选型。

---

## 二、前置概念：看懂本文需要的 6 个基础

这一章是全文的「地基」。后面的 Binder Hook、Jiffies、PowerProfile，都建立在这些基础概念上。如果已经熟悉，可以跳过。

### 2.1 Binder：App 与系统服务的「电话线」

Android 里，**App（普通进程）和系统服务（System Server 进程）是两个独立的进程**，内存互不相通，App 不能直接调用系统服务里的方法。那 App 拿 WakeLock、设 Alarm 是怎么做到的？靠 **Binder**。

**Binder 是 Android 的跨进程通信（IPC）机制**，让 App 能"像调本地方法一样"调用另一个进程里的方法。

> **类比**：App 和系统服务是**两个房间的人**，中间隔着墙。App 想让人家办事，只能通过墙上那根 **Binder 电话线**——拨号（调方法）→ 对方接听（执行）→ 回话（返回结果）。

关键结论：**App 拿 WakeLock、设 Alarm、请求定位，本质都是"通过 Binder 打电话给系统服务"**。理解了这一点，就理解了后面「Hook 系统服务」的动机。

### 2.2 Hook / 反射 / 动态代理：怎么「偷听」电话

既然所有耗电行为都要"打 Binder 电话"，那监控思路就很自然了：**在电话线上装个窃听器**。这就是 Hook。

三个递进的概念：

| 概念 | 一句话解释 |
| --- | --- |
| **反射** | Java 允许在运行时"绕过封装"读写 private 字段、调用 private 方法（`setAccessible(true)`） |
| **动态代理** | `Proxy.newProxyInstance` 能在运行时生成一个"假对象"，它实现同样的接口，但每个方法调用都会被拦到你的 handler 里 |
| **Hook** | 把系统里的"真对象"换成"假对象（代理）"，从而在调用真对象前后插入自己的逻辑 |

> **类比**：Hook = 把电话线接到一个"**录音中转盒**"上。别人打电话，先经过中转盒——你能"偷听"到对方说了什么（参数），可以选择记录、甚至拦截，然后再放行给真正的接听方。

Matrix 的 Binder Hook 就是：**把系统服务在 `ServiceManager` 里登记的那个 Binder 对象，偷换成自己写的动态代理**。此后 App 每次调系统服务，都会先经过代理，Matrix 就能"偷听"到所有耗电行为（详见第四章）。

### 2.3 CPU 时间与 jiffies：CPU 干了多少活

要判断"谁在烧 CPU"，得有个**量化 CPU 占用的单位**。Linux 内核用 **jiffy**：

- 内核像一个**节拍器**，每秒跳 `JIFFY_HZ` 次（Android 上是 100 次，即 **1 jiffy = 10ms**）；
- 每个线程"真正在 CPU 上跑了多久"，内核就按 jiffies 给它**记账**；
- 这个账本写进 `/proc` 文件系统（见 2.4）。

```java
public static final int JIFFY_HZ = 100;             // 1 秒 = 100 jiffies
public static final int JIFFY_MILLIS = 1000 / JIFFY_HZ; // 1 jiffy = 10ms
```

> **类比**：jiffies 就像每个线程的"**CPU 电表**"。线程在 CPU 上跑 1 秒，电表就走 100 个字；跑 10 秒走 1000 个字。读电表就知道它"总共用了多少 CPU"。

注意一个关键点：**jiffies 是单调累加的"总字数"，不是"当前占用率"**。要算"某段时间用了多少"，必须"后一次读数 − 前一次读数"（两次快照做差，见第五章）。

### 2.4 /proc：Linux 把运行状态写成「文件」

那 jiffies 这个"电表读数"在哪读？答案是 **`/proc` 虚拟文件系统**。

Linux 有个巧妙设计：**把内核和每个进程的运行状态"伪装成文件"**，读文件就等于读运行状态。比如：

| 文件 | 内容 |
| --- | --- |
| `/proc/<pid>/stat` | 进程的状态、CPU 时间（jiffies）等 |
| `/proc/<pid>/task/<tid>/stat` | **某个线程**的状态、CPU 时间 |
| `/proc/stat` | 整机 CPU 各核的时间分布 |
| `/sys/devices/system/cpu/...` | CPU 当前频率等 |

> **类比**：/proc 就是每个进程的"**仪表盘**"。想看某个线程用了多少 CPU，不用调任何 API，直接"读仪表盘文件"就行。

Matrix 读 `/proc/<pid>/task/` 目录，就能枚举出这个进程的**所有线程**，逐个读它们的 jiffies（第五章）。

### 2.5 WakeLock 与 Alarm：两大耗电元凶

这两个是 Android 耗电监控里最常提的名词，先搞懂它们为什么耗电：

**WakeLock（唤醒锁）**：

- 手机为了省电，屏幕熄灭后 CPU 会进入**休眠**；
- App 如果需要"屏幕灭了还继续干活"（比如下载、播放），就申请一个 WakeLock，**锁住 CPU 不让它睡**；
- 用完应该 `release()` 释放；**如果忘了释放（泄漏），CPU 就一直醒着空耗电**。

> **类比**：WakeLock 像"**离开房间不关灯**"。正常是"开灯→用完→关灯"，泄漏就是"开了灯人就走了"，灯一直亮着。

**Alarm（闹钟）**：

- App 可以设闹钟，让系统**到点唤醒**执行任务（`AlarmManager.set`）；
- 设得太频繁，系统就被**频繁唤醒**，睡不踏实。

> **类比**：Alarm 像"**半夜每隔几分钟设个闹钟**"，系统刚睡着就被叫醒。

### 2.6 mAh 与功耗模型：电量怎么算

最后是"电量"本身怎么量化：

- **mAh（毫安时）**：电量单位。一块 4000mAh 的电池，表示能以 4000mA 的电流放电 1 小时（或 2000mA 放电 2 小时）。
- **功耗模型**：设备出厂时，厂商会**实测标定**一份表 `power_profile.xml`，记录"每个硬件在每种状态下每小时耗多少电"——例如 CPU 在 2.0GHz 档每小时多少 mAh、GPS 开启每小时多少 mAh。
- **算电量的公式**：`电量(mAh) = 功耗(mAh/h) × 时间(h)`。

> **类比**：功耗模型就是"**家电铭牌**"——"这台冰箱每小时耗 0.5 度电"。知道了功率，再知道开了几小时，就能算出耗了多少电。Matrix 的 PowerProfile 就是读这张"铭牌"（第六章）。

---

## 三、整体架构：一张图看懂全貌

### 3.1 三大支柱

基础概念讲完，Matrix 的整套方案可以用**三根支柱**概括，它们分别回答三个问题：

| 支柱 | 回答的问题 | 是什么 | 核心类 |
| --- | --- | --- | --- |
| **Binder Hook** | 怎么知道 App 干了什么耗电的事 | 反射替换系统服务 Binder 为动态代理，拦截调用 | `SystemServiceBinderHooker` |
| **Jiffies** | 怎么量化 CPU 被占用了多少 | 读 `/proc` 拿 CPU 时间片 | `ProcStatUtil` |
| **PowerProfile** | 怎么把 CPU 时间换成电量 | 读功耗表，功耗×时间算 mAh | `PowerProfile` |

三者串成一条链：**Hook 捕获耗电行为 → Jiffies 量化 CPU 占用 → PowerProfile 换算成电量**。

![Matrix 耗电监控整体架构](images/matrix-battery-overview.png)

### 3.2 完整链路

一次完整的监控，从"发现问题"到"算出耗电"共五步：

```
① 前后台 trace 开始 ──► ② Hook 捕获耗电行为 ──► ③ Jiffies 采集 CPU 时间 ──► ④ PowerProfile 换算电量 ──► ⑤ 超阈值上报
```

### 3.3 类结构

```
matrix-battery-canary/src/main/java/com/tencent/matrix/batterycanary/
├── BatteryMonitorPlugin.java     # 插件入口，装配 Core
├── BatteryCanary.java            # 对外门面（静态 API）
├── monitor/
│   ├── BatteryMonitorCore.java   # 核心调度：前后台 trace + Handler 驱动
│   ├── BatteryMonitorConfig.java # 运行配置（Builder 模式）
│   ├── BatteryMonitorCallback.java # 上报回调接口（定义所有告警类型）
│   └── feature/                  # 监控 Feature 体系（每个耗电维度一个）
│       ├── MonitorFeature.java   # Feature 接口 + Snapshot/Delta/Entry 数据模型
│       ├── JiffiesMonitorFeature.java    # CPU 时间（jiffies）
│       ├── WakeLockMonitorFeature.java   # WakeLock
│       ├── AlarmMonitorFeature.java      # Alarm
│       ├── LooperTaskMonitorFeature.java # Looper 任务
│       ├── CpuStatFeature.java           # CPU 状态/频率（电量换算）
│       └── ...
├── stats/                        # 统计与持久化
└── utils/                        # Hook 与采集工具
    ├── SystemServiceBinderHooker.java    # Binder Hook 基类
    ├── PowerManagerServiceHooker.java    # WakeLock Hook
    ├── AlarmManagerServiceHooker.java    # Alarm Hook
    ├── ProcStatUtil.java / ProcStatReader.java # /proc 解析
    └── PowerProfile.java         # 功耗模型
```

---

## 四、支柱一：Binder Hook（拦截耗电行为）

### 4.1 为什么要 Hook 系统服务

回顾 2.1 和 2.2：App 拿 WakeLock、设 Alarm，都是"打 Binder 电话"给系统服务。这类调用**没有生命周期回调**——不像 Activity 有 `onDestroy`，`acquireWakeLock` 调用完就没了，App 侧常规手段根本"看不见"。

所以 Matrix 直接在 Binder 层动手脚：**把系统服务的 Binder 换成自己的代理**，拦截每一个调用。

### 4.2 双层动态代理

核心类是 `SystemServiceBinderHooker`，套路是「**反射偷换 `ServiceManager.sCache` 里的 Binder**」：

```java
public boolean doHook() {
    BinderProxyHandler handler = new BinderProxyHandler(mServiceName, mServiceClass, mHookCallback);
    IBinder delegateBinder = handler.createProxyBinder();

    // 反射拿到 ServiceManager 的静态缓存 sCache（Map<String, IBinder>）
    Class<?> serviceManagerCls = Class.forName("android.os.ServiceManager");
    Field cacheField = serviceManagerCls.getDeclaredField("sCache");
    cacheField.setAccessible(true);
    Map<String, IBinder> cache = (Map) cacheField.get(null);
    cache.put(mServiceName, delegateBinder);   // 用代理 Binder 替换原 Binder

    mOriginServiceBinder = handler.getOriginBinder(); // 保留原 Binder 用于还原
    return true;
}
```

`ServiceManager.sCache` 是系统服务的"**电话簿**"——里面登记了每个系统服务的 Binder。Matrix 把电话簿里"PowerManagerService"那一栏，从真号码换成了自己的"中转盒"号码。

换进去的代理是**两层**的：

| 层 | 角色 | 拦截什么 |
| --- | --- | --- |
| 外层代理 Binder | 替换进 sCache 的 `Proxy` | 拦截 `queryLocalInterface`，返回内层业务代理 |
| 内层业务代理 | 实现 `IAlarmManager` 等的 `Proxy` | 拦截每个业务方法（`set`、`acquireWakeLock`...），做监控后透传 |

内层代理的核心逻辑：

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

> **一句话**：Hook = 把"电话簿"里的真号码换成"录音中转盒"，中转盒偷听（①）、可选拦截（②）、再放行给真服务（③）。

### 4.3 各 ServiceHooker

基类之上，每个系统服务对应一个 Hooker，实现"具体拦截什么方法"：

| Hooker | 拦截的服务 | 拦截的方法 |
| --- | --- | --- |
| `PowerManagerServiceHooker` | PowerManagerService | `acquireWakeLock` / `releaseWakeLock` |
| `AlarmManagerServiceHooker` | AlarmManagerService | `set` / `setRepeating` / `remove` |
| `LocationManagerServiceHooker` | LocationManagerService | `requestLocationUpdates` / `removeUpdates` |
| `WifiManagerServiceHooker` | WifiManagerService | `startScan` |
| `BluetoothManagerServiceHooker` | BluetoothManagerService | `startDiscovery` / `registerScanner` |
| `NotificationManagerServiceHooker` | NotificationManagerService | `enqueueNotification` |

> **易错点**：`isAmsHookEnabled` 默认是 `BuildConfig.DEBUG`，即**只有 debug 包才开启 Binder Hook**。因为反射替换系统服务 Binder 是高危操作，生产包要监控 WakeLock/Alarm 必须显式 `enableAmsHook(true)`。

---

## 五、支柱二：Jiffies（量化 CPU 时间）

### 5.1 读 /proc 拿 CPU 时间

Hook 解决了"知道 App 干了什么"，但要算 CPU 耗电，还得知道"CPU 被占用了多久"。答案在 2.4 说的 `/proc` 里。

每个线程的调度信息在 `/proc/<pid>/task/<tid>/stat`，形如：

```
166114 (main) R 128 128 0 0 ... 166114 129684 0 0 ...
                         ↑utime  ↑stime
```

关键字段（第 14~17 字段）：

| 字段 | 位置 | 含义 |
| --- | --- | --- |
| `utime` | 14 | 线程**用户态** CPU 时间（jiffies） |
| `stime` | 15 | 线程**内核态** CPU 时间（jiffies） |
| `cutime` | 16 | 已等待子进程的用户态时间 |
| `cstime` | 17 | 已等待子进程的内核态时间 |

`JiffiesMonitorFeature` 枚举 `/proc/<pid>/task/` 下所有子目录（每个线程一个 tid 目录），逐个解析出 jiffies。`ProcStatUtil.ProcStat` 的 `getJiffies()` 把它们相加：

```java
public static class ProcStat {
    public long utime, stime, cutime, cstime;
    public long getJiffies() {
        return utime + stime + cutime + cstime;  // 一个线程/进程的总 CPU 时间
    }
}
```

### 5.2 两次快照做差

关键点（回顾 2.3）：**jiffies 是单调累加的"总字数"，不是"当前占用率"**。所以必须"两次读数相减"：

```
这段时间的 CPU 占用 = 后一次快照的 jiffies − 前一次快照的 jiffies
```

这正是 Matrix 的 trace 机制（第七章）：**退后台时记一次快照（起点），回前台时再记一次（终点），两者做差，就是"后台这段时间"的 CPU 消耗**。

> **易错点**：单个快照的 jiffies 绝对值**没有意义**（它可能是进程启动以来累计了 10 亿），只有差值才有意义。

---

## 六、支柱三：PowerProfile（换算电量）

### 6.1 power_profile.xml 是什么

有了 jiffies（时间），还差"**每单位时间耗多少电**"这个系数，才能算出电量。这个系数来自系统的**功耗表** `power_profile.xml`（回顾 2.6 的"家电铭牌"）。

`PowerProfile` 负责把它读出来，有**三级回退**：

| 优先级 | 来源 | 说明 |
| --- | --- | --- |
| 1 | framework 资源 `power_profile.xml` | 系统 `android` 包的资源 |
| 2 | 厂商定制目录 | `$CUST_POLICY_DIRS/xml/power_profile.xml` |
| 3 | 测试文件 `power_profile_test.xml` | debug 兜底 |

读完还会 `smoke()` 自检——校验 CPU 簇数、频率档数、核数与实际设备是否匹配，不匹配就回退下一级。

### 6.2 功耗 × 时间 = 电量

表里的关键项（`PowerProfile` 都有对应常量）：

| 常量 | 含义 |
| --- | --- |
| `cpu.core_power.cluster0`（数组） | 每个 CPU 频率档的功耗（mAh） |
| `cpu.active` / `cpu.idle` | CPU 各状态功耗 |
| `wifi.scan` / `gps.on` / `bluetooth.active` | WiFi/GPS/蓝牙功耗 |
| `radio.active` | 蜂窝网络功耗 |
| `battery.capacity` | 电池容量（mAh） |

换算公式是「**功耗 × 时间 = 电量**」：`电量(mAh) = 功耗(mA) × 时间(h)`。

### 6.3 CPU 耗电换算

CPU 是最大耗电源，Matrix 精确到「每个核 × 每个频率档」。核心方法 `configureCpuSip`：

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

拆解公式：

```
sip(mAh) = power(mAh) × (jiffy × 10ms / 3600000ms)
         = power × jiffy × 10 / 3600000
```

| 变量 | 含义 |
| --- | --- |
| `jiffy` | 该核在该频率档累计的 jiffies |
| `jiffy × 10ms` | jiffies 换算成毫秒 |
| `÷ 3600000ms` | 换算成小时 |
| `power` | 该频率档每小时功耗（mAh） |

![Jiffies 采集与电量换算](images/matrix-battery-jiffies.png)

> **易错点**：这是**估算，不是实测**。`power_profile.xml` 是厂商标定的"平均"功耗，实际耗电随温度、电压、负载波动。所以 `cpu_sip`（如 `12.34(mAh)/min`）只能**横向对比**（这个版本比上个版本多耗多少），不能当精确账本。

---

## 七、调度机制：前后台 trace

### 7.1 为什么按前后台划分

Matrix 的采样窗口不是"定时器"，而是**前后台切换**驱动的。原因很简单：

- **前台**：用户在主动用 App，耗电是"正常开销"，重点看有没有异常（如线程过热）；
- **后台**：用户已经离开，App 还在耗电就是"偷电"，是监控的重点。

所以"**退后台到回前台**"这一整段，就是一次完整的监控窗口（trace）。

### 7.2 完整调度流程

`BatteryMonitorCore.onForeground` 是核心调度入口：

```java
public void onForeground(boolean isForeground) {
    if (!isForeground) {
        // 退后台：
        mHandler.removeCallbacksAndMessages(null);
        // 延迟 greyTime(默认 30s) 后开始一次 jiffies trace
        mHandler.sendMessageDelayed(obtainMsg(MSG_ID_JIFFIES_START), mMonitorDelayMillis);
        // 启动后台循环检查（每 10min 一次）
        if (mBackgroundModeEnabled) { ... }
    } else {
        // 回前台：
        // 立即结束 jiffies trace（插队首，保证及时）
        mHandler.sendMessageAtFrontOfQueue(obtainMsg(MSG_ID_JIFFIES_END));
        // 启动前台循环检查（每 20min 一次）
        if (mForegroundModeEnabled) { ... }
    }
    for (MonitorFeature plugin : mConfig.features) {
        plugin.onForeground(isForeground);
    }
}
```

![前后台 trace 调度流程](images/matrix-battery-trace.png)

几个精妙设计：

| 设计点 | 作用 |
| --- | --- |
| `greyTime`（30s 延迟） | 退后台后延迟 30s 才开始 trace，**跳过退后台瞬间的收尾工作**，避免把"退后台本身"算进后台耗电 |
| trace 起止由消息驱动 | `MSG_ID_JIFFIES_START` / `MSG_ID_JIFFIES_END`，回前台的 END 用 `sendMessageAtFrontOfQueue` 抢占保证及时 |
| 前台/后台独立循环 | 前台 20min、后台 10min 各自循环检查 |

---

## 八、监控项详解：六大元凶怎么抓

前面讲清了三大支柱和调度，现在看它们如何**配合起来**抓 1.1 里的六大元凶。

### 8.1 WakeLock 监控

`WakeLockMonitorFeature` 通过 Hook `PowerManagerService`（第四章）拦截 `acquireWakeLock` / `releaseWakeLock`：

```java
public void onAcquireWakeLock(IBinder token, int flags, String tag, String packageName, ...) {
    String stack = shouldTracing(tag) ? callStackCollector.collectCurr() : "";  // 采调用栈
    WakeLockTrace trace = new WakeLockTrace(token, tag, flags, packageName, stack);
    trace.setListener((warningCount, record) -> {
        getListener().onWakeLockTimeout(warningCount, record);  // 超时告警
    });
    trace.start(mHandler, mOverTimeMillis);   // 启动超时计时（默认 2min）
    mWorkingWakeLocks.put(token, trace);      // 记录在案
}
```

三种判定：

| 场景 | 判定 | 处理 |
| --- | --- | --- |
| 正常释放 | `onReleaseWakeLock` 匹配到 token | 结束 trace，记录一次 `WakeLockRecord` |
| 超时未释放 | 计时到期（默认 2min） | 回调 `onWakeLockTimeout`，最多告警 30 次 |
| 后台仍持有 | `onBackgroundCheck` 发现未释放 | 回调 `onWakeLockTimeout(record, backgroundMillis)` |

「后台仍持有」最关键：退后台后每 10min 检查一次，还有 WakeLock 没释放，就是"后台不让 CPU 睡觉"，直接定位。

### 8.2 Alarm 监控

`AlarmMonitorFeature` 拦截 `set` / `setRepeating` / `remove`，核心是**重复检测**：

```java
public void onAlarmSet(int type, long triggerAtMillis, long windowMillis,
                       long intervalMillis, int flags, PendingIntent operation, ...) {
    if (operation != null || onAlarmListener != null) {
        int traceKey = operation.hashCode();   // 用 PendingIntent 的 hashCode 当 key
        mAlarmTracing.onSet(traceKey, alarmRecord);   // 记录 + 去重
    }
}
```

同一个 `PendingIntent`（相同 key）被反复 set 而不 remove，就是"重复闹钟"，回调 `onAlarmDuplicated(duplicatedCount, record)`。上报区分 `inc_dupli_group`（重复组数）和 `inc_dupli_count`（重复次数）。

### 8.3 Looper 任务监控

`LooperTaskMonitorFeature` 监控 **Looper 消息的耗时与并发**——把每个 Message 当一个"任务"，记录执行耗时。超阈值回调 `onLooperTaskOverHeat`（任务过热）和 `onLooperConcurrentOverHeat`（并发过热）。

### 8.4 线程看门狗

`JiffiesMonitorFeature` 内置 `ThreadWatchDog`，专抓"**后台线程长时间空转烧 CPU**"：

```java
for (ThreadJiffiesEntry threadJiffies : delta.dlt.threadEntries.getList()) {
    if (!threadJiffies.stat.toUpperCase().contains("R")) continue;  // 只看 Running 状态
    long avgJiffies = threadJiffies.get() / minute;                  // 平均每分钟 jiffies
    if (appStats.isForeground()) {
        if (minute > 10 && avgJiffies > fgThreadWatchingLimit) {     // 前台阈值 10000
            feature.watchBackThreadSate(true, pid, tid);
        }
    } else {
        if (minute > 10 && avgJiffies > bgThreadWatchingLimit) {     // 后台阈值 5000
            feature.watchBackThreadSate(false, pid, tid);
        }
    }
}
```

判定条件：**状态 R（Running）+ 运行超 10 分钟 + 平均 jiffies/min 超阈值**。命中后看门狗持续盯梢，必要时 dump 出该线程的调用栈。

> **换算**：10000 jiffies/min ≈ 10000×10ms/60s ≈ **167% CPU**（多核）。后台线程持续这个量级，基本是空转无疑。

### 8.5 前台服务泄漏

`AppStatMonitorFeature` 监控**前台服务**：App 退后台后还挂着前台服务不关，系统会误判 App 仍在前台，放行更多后台行为。回调 `onForegroundServiceLeak(...)` 上报。

### 8.6 定位 / WiFi / 蓝牙扫描

三个 Feature 思路一致——Hook 对应系统服务，统计"**扫描/请求次数**"：

| Feature | 拦截的调用 | 上报字段 |
| --- | --- | --- |
| `LocationMonitorFeature` | `requestLocationUpdates` | `scanCount`（定位请求次数） |
| `WifiMonitorFeature` | `startScan` | `scanCount` + `queryCount` |
| `BlueToothMonitorFeature` | `startDiscovery` / `registerScanner` | `regsCount` / `discCount` / `scanCount` |

这些是"硬件级耗电"，后台偷偷扫描尤其致命。

---

## 九、数据模型与上报

### 9.1 Snapshot / Delta：两次采样做差

贯穿全文的"做差"逻辑，被抽象成统一的数据模型：

- **`Snapshot`**：一次采样快照，记录时间戳 `time = uptimeMillis()` 和若干 `Entry`；
- **`Entry`**：数据容器，分 `DigitEntry`（数字）、`BeanEntry`（对象）、`ListEntry`（列表）；
- **`Delta`**：两次 Snapshot 的差值。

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

为什么这么设计？因为 jiffies 是累加值、Alarm/WakeLock 是累加事件数，**只有做差才能得到"这段时间"的变化量**。把"做差"抽象成通用逻辑，每个 Feature 只需定义自己的字段。

### 9.2 Feature 体系

每个耗电维度都是一个 `MonitorFeature`，只定义 6 个生命周期方法：

```java
public interface MonitorFeature {
    void configure(BatteryMonitorCore monitor);  // 注入 Core
    void onTurnOn();                             // 插件 start
    void onTurnOff();                            // 插件 stop
    void onForeground(boolean isForeground);     // 前后台切换
    void onBackgroundCheck(long duringMillis);   // 后台循环检查
    int weight();                                // 排序权重
}
```

`BatteryMonitorCore` 持有所有 Feature，把它们的告警统一转给 callback 上报。

### 9.3 上报链路

所有告警收敛到 `BatteryMonitorCallback` 接口：

```java
public interface BatteryMonitorCallback extends ... {
    void onTraceEnd(boolean isForeground);                  // trace 结束（上报时机）
    void onWakeLockTimeout(int warningCount, WakeLockRecord record);
    void onAlarmDuplicated(int duplicatedCount, AlarmRecord record);
    void onLooperTaskOverHeat(List<Delta<TaskJiffiesSnapshot>> deltas);
    void onForegroundServiceLeak(boolean isMyself, int appImportance, ...);
    ...
}
```

默认实现 `BatteryPrinter` 只把结果打印到 logcat（`PowerTest` 字样的大段日志），**不真正上报**——业务方要接自己的上报通道，就覆盖这些方法。`BatteryStatsFeature` 负责落库统计，`BatteryRecorder` 负责持久化。

---

## 附：高频速记

- **三大支柱**：Binder Hook（拦截行为）+ Jiffies（量化 CPU）+ PowerProfile（换算电量），串成「捕获行为 → 量化 CPU → 换算 mAh」。
- **基础概念**：Binder 是跨进程通信（App 调系统服务都走它）；Hook 是反射替换系统服务 Binder 为动态代理；1 jiffy = 10ms；jiffies 是单调累加值必须做差；电量 = 功耗 × 时间。
- **Binder Hook**：反射替换 `ServiceManager.sCache` 里的 Binder，双层代理（外层拦截 `queryLocalInterface`、内层拦截业务方法）后透传。
- **Jiffies**：读 `/proc/<pid>/task/<tid>/stat` 的 `utime+stime+cutime+cstime`。
- **电量换算**：`sip(mAh) = power × (jiffy × 10ms / 3600000ms)`，power 来自 `power_profile.xml`；是估算，只能横向对比。
- **前后台 trace**：退后台延迟 30s 开始、回前台结束；前台 20min/后台 10min 循环检查。
- **六大元凶**：WakeLock 超时、Alarm 重复、Looper 过热、线程空转（看门狗）、前台服务泄漏、后台扫描。
- **关键开关**：`isAmsHookEnabled` 默认仅 DEBUG 开启，生产要 Hook 必须显式 `enableAmsHook(true)`。
- **关键类**：`BatteryMonitorPlugin`（入口）→ `BatteryMonitorCore`（调度）→ `MonitorFeature` 各子类（监控）→ `SystemServiceBinderHooker`（Hook）→ `ProcStatUtil` + `PowerProfile`（采集/换算）→ `BatteryMonitorCallback`（上报）。
