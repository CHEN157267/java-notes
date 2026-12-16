---
title: 四、AOP：说明书、替身、真身
url: https://www.yuque.com/ehsuh/pggizs/nx4l7yk1ag377aez
doc_id: 295237573
exported_at: 2026-12-16T22:42:30
---

### 4.1 三个角色，别混
| 角色 | 是谁 | 存在时间 |
| --- | --- | --- |
| **真身** | `UserTools`（你写的类） | 编译期就有 |
| **说明书** | `ToolLogAspect`（`@Aspect`） | 编译期就有，**但不参与调用** |
| **替身** | `UserTools$$SpringCGLIB$$0` | **运行时生成，没有源码** |


`@Aspect` 类的作用是告诉 Spring："给 `UserTools` 造替身时，按我写的插代码"。它自己从头到尾没被调用过。

**判据**：谁被代理，由**切点**决定。切点是"带 `@Tool` 的方法"，`ToolLogAspect` 身上没有 `@Tool`，所以不被代理。

（反证：如果它也被代理，会拦自己 → 无限递归。）

### 4.2 替身是怎么造出来的
Spring 用 **CGLIB**（Code Generation Library，第三方字节码生成库）在运行时**生成一个子类**：

```plain
class UserTools$$SpringCGLIB$$0 extends UserTools { ... }
```

CGLIB 会重写父类所有**非 final、非 private** 的方法。重写体分两种：

| 情况 | 生成的重写体 |
| --- | --- |
| 匹配切点 | 调拦截器链 → 你的通知 → `proceed()` |
| 不匹配切点 | 一句 `super.xxx()` |


**这就是为什么"切点外的方法"也会进替身，但不进通知。**

（`toView` 是 `private`，CGLIB 不重写它——private 方法不能被继承重写。）

**CGLIB 的对照项**：JDK 动态代理，要求目标类**实现接口**，只能代理接口方法。`UserTools` 没接口，所以用 CGLIB。

**Spring Boot 默认一律用 CGLIB**：默认配置 `spring.aop.proxy-target-class=true`，即使类实现了接口（如 `UserServiceImpl` 实现了 `UserService`），注入进来的也大概率是 `$$SpringCGLIB$$0`。想退回 JDK 动态代理要显式把它设成 `false`。

`**@Aspect**`** 不是"造替身的工具"**：造替身是 Spring 的代理机制（CGLIB / JDK）干的；`@Aspect` 只是**说明书**（拦谁 + 拦住后做什么）。用 JDK 动态代理也照样要写切面——没有切面，替身拦了也什么都不做。

**AOP 的典型产物**：`@Transactional`、`@Cacheable` 都由 AOP 实现。⚠️ 但我们项目**一个都没用**——Task11 的缓存是手写 `StringRedisTemplate` + 手动 `evictCache`，别说成"项目已经在用"。

### 4.3 替身和真身是两个对象
```plain
内存里：
  替身 UserTools$$SpringCGLIB$$0
    ├─ 字段（继承自 UserTools 的那一份）
    └─ 内部持有 target
  target UserTools（原始实例）
    └─ 字段（它自己的那一份）
```

+ `pjp.getThis()` → 替身
+ `pjp.getTarget()` → target

**实测证据**（日志原文）：

```plain
this=com.example.demo.agent.UserTools$$SpringCGLIB$$0
target=com.example.demo.agent.UserTools
```

### 4.4 proceed 与 super 站在不同对象上
| 写法 | 执行的是谁的方法 | 用的是谁的字段 |
| --- | --- | --- |
| `pjp.proceed()` | **target 实例** | target 的字段 |
| 切点外的 `super.xxx()` | 替身继承的那份实现 | **替身的**字段 |


**后果**：如果类里有可变字段（`private int count`），两边各算各的——改了一边，另一边读出来还是旧值。这就是 CGLIB 代理的经典坑。

我们的 `UserTools` 无状态（只有 `final` 的 service、`FMT`、`logger`），所以看不出差别。

### 4.5 通知类型
| 注解 | 位置 | 能阻止目标方法执行吗 |
| --- | --- | --- |
| `@Around` | 前后都有 | **能**（不调 `proceed` 就不执行） |
| `@Before` | 只在前面 | 不能 |
| `@After` | 只在后面 | 不能 |
| `@AfterThrowing` | 抛异常后 | 不能 |


`@Around` 方法体里，`**proceed()**`** 是分界线**：

```plain
proceed() 之前 = 开始前那一段（日志、计数、超限判断、startTime）
proceed()      = 放行
proceed() 之后 = 结束后那一段（endTime、算条数、打日志）
```

**纪律**：`proceed()` 只能调一次（调两次目标方法就执行两遍）；返回值必须原样 `return`（否则调用方拿到 null）。

### 4.6 三个词：切面 / 切点 / 通知
| 词 | 是什么 | 在我们项目里 |
| --- | --- | --- |
| **切面**（aspect） | 整个 `@Aspect` 类 | `ToolLogAspect` |
| **切点**（pointcut） | `@Around(...)` 括号里的表达式（拦谁） | `@annotation(org.springframework.ai.tool.annotation.Tool)` |
| **通知**（advice） | 被拦之后执行的那段代码 = 方法体 | `log(ProceedingJoinPoint pjp)` 的方法体 |


一个切面 = 若干切点 + 若干通知。`@Around` 这个词本身是**通知类型**（前后都能插、能不调 `proceed`）；"圈定对象"的是括号里的切点表达式。

### 4.7 `ProceedingJoinPoint pjp` 是"现场记录"，不是目标对象
它由 **Spring 的代理**在拦截的那一刻构造好、塞进方法参数，代表**这一次被拦下的调用**。调用方完全不知道有它。

+ `pjp.getSignature().getName()` → 方法名
+ `pjp.getArgs()` → 本次调用实参（`Object[]`，直接打印是 `[Ljava.lang.Object;@...`，要 `Arrays.toString()`）
+ `pjp.getTarget()` → 真身 target
+ `pjp.getThis()` → 替身
+ `pjp.proceed()` → 放行，执行 target 上的目标方法

### 4.8 代理的代价：不是零成本
多一层调用，纳秒到微秒级开销；换来的是横切逻辑只写一份、新增工具自动获得。真实项目里接受它，是因为相对于一次查库（毫秒）或一次模型调用（秒），这点开销可以忽略——这是**权衡**，不是"没有成本"。

---

