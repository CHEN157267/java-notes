---
title: 四、计数器：ThreadLocal
url: https://www.yuque.com/ehsuh/pggizs/pflk3hf9rahpa7pk
doc_id: 295237690
exported_at: 2026-12-17T16:21:09
---

### 4.1 ThreadLocal 是什么
`java.lang.ThreadLocal` 是一个 **JDK 自带的类**，`new` 出来是普通对象——不是 Spring bean。

**它自己不存值。** 值是存在**当前线程**内部的 Map 里，ThreadLocal 对象只是那把**钥匙（key）**。

```plain
COUNTER.set(3);   // 找到当前线程的 Map，用 COUNTER 当 key，存 3
```

**初始化为什么要 **`**withInitial(() -> 0)**`：`new ThreadLocal<>()` 没有初始值，第一次 `get()` 返回 **null**，`null + 1` 拆箱直接 NPE。`withInitial` 是静态工厂方法，传一个 `Supplier`（无参有返回的函数），**第一次 **`**get()**`** 且还没有值时才调用 lambda 生成初始值**，之后一直用存着的那份。

**为什么 **`**ThreadLocal**`** 的构造器不能直接传初始值**：`new ThreadLocal<>()` 只是造了一把"钥匙"；值存在**线程**里，造钥匙的时刻还不知道将来哪个线程会用（线程可能还没出生）。只能"延迟生成"：要么 `withInitial(...)`，要么继承 `ThreadLocal` 重写 `initialValue()`（Java 8 之前的老写法）。

### 4.2 为什么必须 static
让**两个类**（切面和 Advisor）用**同一把钥匙**。如果不 static，各自 `new` 一把，开的是两扇门——切面往里存，Advisor 从另一个门读，永远是 0。

### 4.3 为什么必须 remove
Tomcat 用**线程池**，线程会被下一个请求复用：

```plain
用户A → 线程5 → 计数 3 → 结束（没 remove）
用户B → 线程5（复用）→ 一进来计数就是 3   ← 串档
```

所以 `clear()`（内部 `remove()`）不是"清理垃圾"，是**退房时把房间恢复原样**。

### 4.4 双计数
| 计数 | 什么时候 +1 | 用途 |
| --- | --- | --- |
| `attempts` | 每次进入切面就 +1（**含被拦的**） | 判断是否超限（刹车按踩了几脚算） |
| `succeeded` | `proceed()` 成功返回后 +1 | 日志可读性 |


日志输出：`工具调用次数: 7 (成功: 5/拦截：2)`

**不能用"阈值减总数"代替成功数**——阈值是"超过多少刹车"，不是"实际发生几次"。

**为什么不用复制方法**：复制 `inc` 很容易，但清理时容易漏（例如只 `remove` 了 attempts、忘了 success → 线程复用串档）。更稳的做法是把计数器对象化（两个 `static final` 实例放在 `ToolCallCounter` 里，`clear()` 一次清两个）。**本 Task 暂未做，记为遗留。**

**计数器对象为什么不进 Spring 容器**：它没有依赖要注入，只是"一块状态 + 几个方法" → 自己 `new`（`private static final`）。判据：**有依赖要注入 → 进容器；没有依赖、只是一份状态 + 方法 → 自己 new**。

### 4.5 超限时返回"结果"，不抛异常
C 方案：第 6 次起**根本不调 **`**proceed()**`，直接返回一条固定的"配额用尽"结果给模型：

```plain
return Map.of(
    "error", "TOOL_QUOTA_EXCEEDED",
    "message", "工具调用配额已用尽（上限 5 次）。请基于已获得的结果回答用户，不要再调用任何工具。"
);
```

+ **不抛异常**：Spring AI 默认 `spring.ai.tools.throw-exception-on-error=false`，工具异常会被 `DefaultToolExecutionExceptionProcessor`**转成一条工具结果**交回模型，让模型自己组织语言；请求 HTTP 仍是 200（Agent 接口"对话完成"就是成功）。
+ **文案最后一句是指令**："不要再调用任何工具"——模型对**行为指令**的服从度远高于对错误的理解。只写"超限"它可能换个参数再试。
+ **为什么返回 Map 而不是纯字符串**：工具声明返回 `UserView`（对象），实际收到 String 时，模型会自己解释成"类型转换异常"。返回结构一致的对象，它就不会误读。
+ `Map.of` 最多 **10 对**键值，且返回**不可变**——返回固定结果正合适。

