---
title: 三、异常链：从 ERROR 1062 到 DuplicateKeyException
url: https://www.yuque.com/ehsuh/pggizs/cgy0lr9xv3svn14e
doc_id: 295237514
exported_at: 2026-12-16T22:42:29
---

### 3.1 三层
| 层 | 谁 | 干了什么 |
| --- | --- | --- |
| ① 数据库 | MySQL | 唯一索引冲突，报 **ERROR 1062**（SQLState 23000） |
| ② 驱动 | `mysql-connector-j`（JDBC 驱动，MySQL 官方，**不是** mybatis 的一部分） | 把错误码和 message 装进 `SQLIntegrityConstraintViolationException`（`SQLException` 的子类） |
| ③ 翻译 | `MyBatisExceptionTranslator`（**mybatis-spring** 提供） | 拆开包装、取错误码、查**Spring 的码表**，造出 `org.springframework.dao.DuplicateKeyException` |


### 3.2 谁出词典，谁查词典
+ **Spring 出词典**：`spring-jdbc` 的 `SQLErrorCodes`，其中 MySQL 的 `duplicateKeyCodes = 1062`（资源文件 `sql-error-codes.xml`）
+ **mybatis-spring 查词典**：它实现的接口是 Spring 定义的 `PersistenceExceptionTranslator`

**翻译器负责执行，但规则表不是它写的。**

### 3.3 驱动要不要查表？不要
驱动不需要"码表"——错误码是数据库**直接给它**的（`SQLException.getErrorCode()` 就是 1062）。

需要码表的是 **Spring**：它得知道"MySQL 的 1062"该翻译成"哪种 Spring 异常"。跨数据库统一，才需要一张表。

### 3.4 两个包别混
| 类 | 包 | 层 |
| --- | --- | --- |
| `SQLException` | `java.sql` | JDBC |
| `DuplicateKeyException` | `org.springframework.dao` | Spring |


### 3.5 handler 怎么写：日志看根因，响应说人话
```plain
import org.springframework.dao.DuplicateKeyException;

@ExceptionHandler(DuplicateKeyException.class)
@ResponseStatus(HttpStatus.CONFLICT)
public Result<Void> handleDuplicateKeyException(DuplicateKeyException e) {
    log.warn("数据库唯一索引冲突，{}", e.getMostSpecificCause().getMessage());
    return Result.error(409, "Username already exists");
}
```

两个容易写错的点：

| 位置 | 用什么 | 为什么 |
| --- | --- | --- |
| **日志** | `e.getMostSpecificCause().getMessage()` | 拿到最里层的根因，一句 `Duplicate entry 'zhangsan' for key 'user.uk_username'`（带索引名） |
| **响应 message** | **固定一句人话** | `e.getMessage()` 是 MyBatis 的**多行** SQL 结构文本，既是给 DBA 排障用的，又会把实际字段值/表结构回吐给前端 |


**日志与响应必须分开看**：日志要"全、准（根因 + 索引名）"，响应要"短、稳（不泄库结构）"。

**单线程测 409 是假阳性**：应用层第 65 行 `selectCount` 已经先拦下并抛 `BusinessException`（也返回 409），并发时才会真正走到 `DuplicateKeyException` handler。两条路径响应体可以一样，**只有日志能区分**：

| 场景 | 谁拦的 | 日志 |
| --- | --- | --- |
| 单线程重复 | 应用层 `selectCount` → `BusinessException` | `业务异常，Username already exists` |
| 并发 | MySQL 唯一索引 → 翻译器 → `DuplicateKeyException` | `数据库唯一索引冲突，Duplicate entry ... uk_username` |


### 3.6 多个 `@RestControllerAdvice` 才需要 `@Order`
+ **单个 advice 内部**：按"异常类型到 handler 声明类型的继承距离"选最近的 handler，距离唯一，不会平手；同一个 advice 里对同一异常写两个 handler 会在**启动时**报 `Ambiguous @ExceptionHandler`（编译能过）。
+ **多个 advice 之间**：`@Order` 决定先问谁，**先到先得**（第一个能匹配的接手，后面的没机会）。所以兜底 `Exception` 的 advice 应该 order 最大（最后被问）。
+ 我们项目只有一个 `GlobalExceptionHandler`，所以 `@Order` 无事可做——**不用写**。

---

