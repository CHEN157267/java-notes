---
title: 学习笔记 · Task14 自测题知识点总结
url: https://www.yuque.com/ehsuh/pggizs/ormpptf7spsogvfu
doc_id: 294734824
exported_at: 2026-12-17T16:21:12
---

76/100



满分四题：Q6（@Aspect 不被代理）、Q7（getThis/getTarget）、Q8（切点外仍进替身）、Q10（static + remove）、Q13（编译期常量 + BodyBuilder）

## 一、主键和唯一索引，到底差在哪（Q1 补第三点）
**参照系**：以「数据库怎么用它」为参照，不是以「写 SQL 时怎么写」为参照。

| 维度 | 主键 | 唯一索引 |
| --- | --- | --- |
| 数量 | 一张表**有且只有一个** | 可以有多个，也可以一个都没有 |
| 是否允许 NULL | **不允许** | 允许，而且允许多行都是 NULL（MySQL 里 `NULL != NULL`） |
| **物理存储** | InnoDB 里主键就是**聚簇索引**——数据行按主键顺序**存在一起** | 是独立的二级索引，只存「索引列 + 主键值」，要回表才能拿到整行 |
| 常见用途 | 标识「这一行是谁」 | 保证「这一列不重复」 |


第三条差异是这题真正的考点：**主键决定了数据在磁盘上怎么摆**，唯一索引只是在旁边多了一个「查得快、还能挡重复」的目录。

**容易混的地方**：以为「唯一索引 = 不能为空」。不是——唯一索引允许 NULL，因为 SQL 标准把 NULL 定义为「未知」，两个未知不算相等。

---

## 二、并发为什么会撞，单线程为什么不撞（Q2 / Q3）
### 2.1 我们的代码长这样
```plain
public void addUser(User user) {
    if (selectCount(username) != 0L) throw new BusinessException("...", 409);  // 第 65 行：查重
    user.setPassword(bCrypt.encode(user.getPassword()));                        // 第 68 行：47ms
    insert(user);                                                              // 第 70 行：写入
}
```

### 2.2 时间窗口在哪
```plain
线程A: [查重 0]------------------------[encode 47ms]-------[insert 成功]
线程B:        [查重 0]---  ← B 在 A 还没写库时查的，所以也是 0
                      ↓
                  B 也通过了查重 → B 去 insert → 撞唯一索引 → DuplicateKeyException
```

**查重通过 ≠ 已经写入。** 两步之间那段空隙就是窗口，术语叫 **TOCTOU**（Time-of-Check to Time-of-Use，检查到使用之间的时间差）。

我们这段窗口特别宽——中间夹着 **47ms 的 BCrypt encode**。这就是为什么「两个 curl 同时打」几乎必然能撞出来。

### 2.3 单线程为什么不撞
单线程时第二步（insert）发生在第一次查重之后、第二次查重之前。第二次请求 `selectCount` 时，第一行**已经在库里了**，于是被应用层拦住 → 抛 `BusinessException` → 返回 409。

**结果一样（409），路径不同（BusinessException ≠ DuplicateKeyException）。** 这就是「假阳性」：结论对，证据假。

### 2.4 怎么证明 handler 真的生效
**只能看日志，不能看响应体。**

| 路径 | 日志内容 |
| --- | --- |
| 应用层拦 | `业务异常，Username already exists` |
| 数据库拦 | `数据库唯一索引冲突，Duplicate entry 'zhangsan' for key 'uk_username'` |


因为两条路径的**响应体一字不差**（都是 `{"code":409,"message":"Username already exists"}`），光看响应永远分不出来。

---

## 三、异常是怎么从 1062 变成 DuplicateKeyException 的（Q4）
三层，别混：

| 层 | 谁 | 干了什么 |
| --- | --- | --- |
| ① 数据库 | MySQL | 检查唯一索引，冲突时报 **ERROR 1062**（SQLState 23000），这只是一串错误码 |
| ② 驱动 | `mysql-connector-j` | 把 ERROR 1062 变成 Java 的 `SQLIntegrityConstraintViolationException`（`SQLException` 的子类） |
| ③ 翻译 | `**MyBatisExceptionTranslator**`（mybatis-spring 提供） | 拿到 `PersistenceException`，查 **Spring 提供的错误码表**，造出 `org.springframework.dao.DuplicateKeyException` |


**关键分工**：

+ **Spring 出词典**：`spring-jdbc` 里的 `SQLErrorCodes`，其中 MySQL 的 `duplicateKeyCodes = 1062`
+ **mybatis-spring 查词典**：它实现的接口是 Spring 定义的 `PersistenceExceptionTranslator`

一句话：**翻译器负责执行，但规则表不是它写的。**

**对照项**：`SQLException`（JDBC 层，`java.sql`）≠ `DuplicateKeyException`（Spring 层，`org.springframework.dao`）。你 catch 到的是后者。

---

## 四、日志和响应，是两种读者（Q5 的方向）
同一件事，两个出口，两个写法：

| 出口 | 给谁看 | 该写什么 |
| --- | --- | --- |
| **响应 message** | 前端 / 用户 | **固定人话**：`该用户名已被使用` |
| **日志** | 开发者 / 运维 | **根因**：`e.getMostSpecificCause().getMessage()` → `Duplicate entry 'zhangsan' for key 'uk_username'` |


为什么日志要根因而不要 `e.getMessage()`：

1. 外层 message 是 MyBatis 的多行格式（`### Error updating database... ### SQL: ...`），把日志撑成十几行
2. 真正有用的信息在最里层（索引名 `uk_username`）

为什么响应不能直出 message：

1. 用户看不懂 DBA 语言
2. 里面带**真实数据**（`Duplicate entry 'zhangsan'`），等于告诉对方「这个名字存在」

---

## 五、proceed 和 super，站在两个不同的对象上（Q9）
### 5.1 两个对象是真的存在
```plain
内存里：
  替身对象  UserTools$$SpringCGLIB$$0   ← 容器里的那个 bean
    ├─ 字段（继承自 UserTools 的那一份）
    └─ 内部持有 target
  target 对象  UserTools                ← 原始实例
    └─ 字段（它自己的那一份）
```

`pjp.getThis()` → 替身；`pjp.getTarget()` → target。

### 5.2 两条路走的是不同对象
| 写法 | 执行的是谁的方法 | 用的是谁的字段 |
| --- | --- | --- |
| `pjp.proceed()` | **target 实例** | target 的字段 |
| 切点外的 `super.xxx()` | 替身里继承的那份实现 | **替身的**字段 |


### 5.3 为什么这件事有后果
`UserTools` 是无状态的（只有 `final` 的 service、`FMT`、`logger`），两份字段指向同一批对象，看不出差别。

但如果类里有可变字段：

```plain
private int count = 0;
```

替身调 `super.method()` 把 `count` 改成 1，`target.count`**还是 0**——两边各算各的。这就是 CGLIB 代理的经典坑：「我明明改了，怎么读出来还是旧值」。

所以「站在谁的角度」不是学究式的严谨，它决定了**你改的是哪一份数据**。

---

## 六、AOP 和 Advisor：两种边界（Q11 / Q12）
### 6.1 各自的参照系
| | AOP 切面 | Advisor |
| --- | --- | --- |
| 边界 | **一次方法调用** | **一次 **`**chatClient...call()**` |
| 能回答 | 「getUser 这次调了多久？」 | 「这次提问一共调了几个工具？」 |
| 看不见 | 请求什么时候结束 | 中间调了几次工具 |


### 6.2 一条时间轴
```plain
chatClient.prompt().user(q).call()
 ├─ Advisor.before()   ← ① 请求开始（还没发给模型），清零计数
 │
 ├─ 模型第 1 轮：要调 getUser
 │    └─ AOP.around     ← ② 每次工具调用都经过，+1
 ├─ 模型第 2 轮：要调 test
 │    └─ AOP.around     ← ② 再一次，+1
 ├─ 模型给出最终回答
 │
 └─ Advisor.after()    ← ③ 请求结束，汇总 + 清理
```

**Advisor 的拦截点只有 ①③ 两处**，中间那一大段它不介入。

类比：机场安检口——**进候机楼刷一次、出候机楼刷一次**，你在候机楼里逛了几家店，安检口不管。

### 6.3 为什么必须两个一起
+ 只有 AOP：数得出「调了 7 次」，但不知道「这是第几个请求的次数」——因为没有「请求开始」这个事件可以去清零。
+ 只有 Advisor：知道「请求开始了、结束了」，但看不见中间调了几次。

### 6.4 多个 Advisor 的顺序
洋葱模型：**before 按 order 正序进入，after 逆序退出**。

```plain
order 小的在外层：  1.before → 2.before → 模型 → 2.after → 1.after
```

为什么逆序：因为 after 要「收拾自己 before 里开的东西」，必须按相反顺序收（后开的先关）。

---

## 七、附加两题
### 7.1 `file != null` 为什么没用
| 判断 | 问的问题 |
| --- | --- |
| `file != ·····null` | 这个变量有没有指向一个 `File` 对象（`new` 出来就一定有） |
| `file.exists()` | 这个路径上**磁盘里有没有文件** |


两件事毫无关系。

**空存档的后果不是「空库」，是启动直接失败**：

```plain
MismatchedInputException: No content to map due to end-of-input
→ Application run failed
```

因为 `load()` 会去解析 JSON，0 字节没有任何内容可解析，异常直接冒到启动流程。

**正确做法**：`load` 包在 try 里，失败就删掉坏存档、走重建——存档损坏不该等于程序起不来。

### 7.2 `.gitignore` 管不管已跟踪文件
**不管。**`.gitignore` 只在「决定要不要把这个未跟踪文件加进来」时起作用；已经被 `git add` 过的文件，规则对它无效。

处理命令：`git rm --cached <文件>`（只从索引移除，本地文件保留）。

---

## 八、自测时的两个追问（补充）
### 8.1 并发时数据库怎么判断谁先
不是「判断」，是**排队**。

InnoDB 往唯一索引插入时会加锁。后到的事务必须**等**前一个事务结束（提交或回滚），才知道这个名字到底占没占。所以：

+ 「谁先」= 谁先拿到锁
+ 「结果」= 确定的：一个成功，一个 1062

**和 Java 线程优先级有关系吗？没有。**`Thread.setPriority` 连 Java 层面都不保证生效，数据库更看不到它。真正决定先后的是「事务到达 InnoDB 的瞬间」。

### 8.2 死锁和银行家算法
+ **死锁**（结果）：两个事务**各持一把锁、又都在等对方那一把**，谁也动不了。
+ **银行家算法**（预防手段）：分配前先判断「给了之后系统还安不安全」，不安全就不给。它是**避免**死锁的算法，不是死锁的定义。

**Redis 会不会死锁？** Redis 本身不会——它单线程执行命令，命令之间不存在「持锁等锁」。但**业务层**可能造出死锁：两个客户端用 `SETNX` 抢两个 key，顺序相反，就会互相等。

**MySQL 会死锁**：InnoDB 有死锁检测，发现后回滚「代价小」的那个事务，报 `Deadlock found`。Spring 把它翻译成 `DeadlockLoserDataAccessException`。

---

## 九、这次要记住的三句话
1. **查重是礼貌，唯一索引是法律。** 礼貌有窗口（TOCTOU），法律没有。
2. **日志看根因，响应用人话。** 两种读者，两种写法。
3. **AOP 数数，Advisor 划回合。** 一个看得见每一次调用，一个看得见开始和结束。

