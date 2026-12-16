---
title: 学习笔记 · Task14 自测题（工程加固）
url: https://www.yuque.com/ehsuh/pggizs/dadm6hh7g1qlue6b
doc_id: 294401988
exported_at: 2026-12-16T22:42:34
---

## 一、唯一索引与异常（Q1–Q5）
**Q1（6 分）** 主键和唯一索引，说出**三处**不同。

**Q2（6 分）** 我们的 `addUser` 里第 65 行有 `selectCount` 查重。既然应用层已经拦了，为什么并发时还会撞到数据库的唯一索引？画出这两步之间的时间窗口，并说明窗口里发生了什么。

**Q3（6 分）** 单线程调 `POST /user/add` 插一个已存在的用户名，也会返回 409。为什么说这次 409 是「假阳性」？**怎么才能证明** handler 真的生效了？

**Q4（6 分）** 数据库报的是 `ERROR 1062`，Java 里 catch 到的是 `DuplicateKeyException`。说出中间的翻译过程：谁提供的规则、谁执行的翻译。

**Q5（6 分）**`DuplicateKeyException` 的 `e.getMessage()` 为什么不能直接返回给前端？说出**两个**理由。日志里应该改用什么？

---

## 二、AOP 代理（Q6–Q9）
**Q6（6 分）**`ToolLogAspect` 这个类本身，Spring 会不会给它造替身？为什么？

**Q7（6 分）** 容器里的 `userTools` 到底是什么对象？它和原来的 `UserTools` 实例是什么关系？用 `pjp` 的哪个方法能分别拿到这两个？

** Q8（6 分）** 一个**不带**`@Tool` 的普通方法被调用时：① 会不会经过替身？② 会不会经过你的通知？分别说明。

**Q9（7 分）**`@Around` 里 `proceed()` 和「切点外方法」走的 `super.xxx()`，分别站在哪个对象的角度执行？为什么这会导致「内存里有两份字段」？对无状态类和有状态类，影响有什么不同？

---

## 三、计数器与 Advisor（Q10–Q12）
**Q10（7 分）**`ToolCallCounter` 里的 `ThreadLocal` 为什么必须是 `static`？如果不 `remove()`，会发生什么？用「线程池复用」解释。

**Q11（7 分）** AOP 切面和 Advisor 都能"拦截"，为什么「工具调用次数」要用两个一起做？各自负责的边界是什么？

**Q12（7 分）** Advisor 有多个时，`before` 和 `after` 的调用顺序是什么？为什么是这样？

---

## 四、状态码与输出形态（Q13–Q14）
**Q13（7 分）**`@ResponseStatus` 为什么不能写成 `@ResponseStatus(e.getCode())`？这个限制来自编译期的什么机制？`BusinessException` 那条改用 `ResponseEntity` 之后，`status()` 和 `body()` 各返回什么？

**Q14（7 分）** 同一个 `User` 对象，为什么「给前端」和「给模型」的 `createTime` 形态不同？分别经过谁？我们为什么选择「改 DTO」而不是「去配两套 `ObjectMapper`」？

---

## 五、附加题（各 5 分）
**附加 A**`RagLoader` 里判断「要不要跳过构建」，为什么写 `file != null` 是错的，`file.exists()` 才对？如果存档文件是 0 字节，程序会发生什么？

**附加 B**`.gitignore` 为什么挡不住已经被 `git add` 过的 `data/rag-store.json`？正确的处理命令是什么（说出关键词即可）？

---

## 各题考察点对照（做完再看）
| 题号 | 考察点 |
| --- | --- |
| Q1 | 主键 vs 唯一索引（数量、NULL、是否可空） |
| Q2 | TOCTOU 窗口（检查与写入之间） |
| Q3 | 假阳性：结果对 ≠ 路径对；判据是日志 |
| Q4 | Spring 定规则（错误码表）、mybatis-spring 执行翻译 |
| Q5 | DBA 语言 vs 人话；异常信息会带真实数据；`getMostSpecificCause` |
| Q6 | `@Aspect` 是说明书，不是被代理对象；切点决定谁被代理 |
| Q7 | 替身是 CGLIB 子类；`getThis` / `getTarget` |
| Q8 | 调用永远进替身；只有切点内才进通知 |
| Q9 | `proceed` 走 target，`super` 走替身；两实例两份字段 |
| Q10 | ThreadLocal 的 key 是对象本身；线程池复用导致串档 |
| Q11 | AOP = 方法边界；Advisor = 请求边界 |
| Q12 | 洋葱模型：before 正序、after 逆序 |
| Q13 | 注解参数是编译期常量；`status` 返回 BodyBuilder，`body` 才返回 ResponseEntity |
| Q14 | 两条出口（Spring MVC 的 Jackson / Spring AI 的转换器）；注解只管认得它的那条路 |
| 附加 A | 引用非空 ≠ 文件存在；空存档导致 JSON 解析失败（启动失败） |
| 附加 B | `.gitignore` 只对未跟踪文件生效；`git rm --cached` |


---

