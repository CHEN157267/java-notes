---
title: Task14笔记
url: https://www.yuque.com/ehsuh/pggizs/pnxk6n0yo6mtdl4w
doc_id: 294401974
exported_at: 2026-12-25T15:41:12
---

## Task14 工程加固
## 内容分八节 + 两篇自测题，见下方子文档：
## 前 13 个 Task 是"往上加功能"，Task14 反过来：**把已经跑起来的东西理顺**。
四个具体的病：

| # | 病 | 症状 |
| --- | --- | --- |
| 1 | 并发撞唯一索引时走兜底 500 | 前端拿到"系统繁忙"，其实该说"用户名已被使用" |
| 2 | 每个工具方法里手写计时代码 | 2 个工具还行，加到第 5 个必漏 |
| 3 | 模型可以无限调工具 | 一次提问可能连调二十次，每次都烧 token |
| 4 | `createTime` 两种形态 | 前端拿到字符串，模型拿到 `[2026,9,10,19,5,31]` |


修完这四条，再加上一项"顺手做对的事"：HTTP 状态码从"全 200"改成真状态码。



## 踩过的坑（清单）
| # | 坑 | 教训 |
| --- | --- | --- |
| 1 | `pom.xml` 里 `artifactId` 尾随空格 + 一行裸文字 | XML 里不能有裸文本；**看不见的字符**最难查 |
| 2 | 切面里 `proceed()` 被调了两次 | 目标方法执行两遍；`proceed` 只能一次 |
| 3 | `count == 0` 时 `return null` | 把空列表变成了 null，语义变了；每条出口都必须 `return ret` |
| 4 | `ToolCallCounter` 用 `new ThreadLocal<>()` | 没有初始值 → `get()` 返回 null → 拆箱 NPE |
| 5 | `clear()` 只清了一个计数器 | 复制方法时忘了复制清理 → 串档 |
| 6 | 自己 `new` 了一个 `ResponseEntity` 类 | 同包同名会遮蔽框架类；**先 **`**Ctrl+N**`** 搜一下** |
| 7 | `data/rag-store.json` 被 `git add` 过 | `.gitignore` 对已跟踪文件无效 |
| 8 | 空存档导致启动失败 | 判"存在"不等于判"有效" |
| 9 | `.http` 里 GET 带 body、缺空行 | 空行分隔头与体；GET 不需要 Content-Type |
| 10 | 测试数据 `testuser` 留在库里 | 测试数据要带时间戳或跑完就删 |
| 11 | "不是唯一索引就不走树" | **普通索引也走自己的树、也回表**；只有该列完全没索引才全表扫描 |
| 12 | 坏 JSON / 空 body 走兜底 500 | `HttpMessageNotReadableException` 要单独 handler；反序列化在 `@Valid` 之前 |
| 13 | 把 `@Aspect` 当成"造替身的工具" | 造替身是 Spring 代理（CGLIB/JDK）；`@Aspect` 只是切面说明书 |
| 14 | 以为 AOP 零成本 / 以为项目用了 `@Transactional` | 多一层调用的开销是真实代价；本项目没加 `@Transactional`/`@Cacheable`，缓存是手写 Redis |
| 15 | 把 system prompt 写成 `prompt("...").user(q)` | `prompt(String)` 是 user 的简写；system 要 `.prompt().system(...).user(q)` |
| 16 | 想给 `getUserById` 加 `@Valid` / `@NotBlank` 偷懒 | 工具方法不走 Spring MVC，校验不触发；`@NotBlank` 也不认 `Long` |
| 17 | 以为 `@Valid` 是按名字全局找字段 | 绑定的是传进来的**对象实例**；同名字段各校验各的 |
| 18 | 说 clone 后"什么都不用配" | 还要 JDK/Maven、三个环境变量、MySQL(3307)/Redis(6379)；只有语料和向量库是自动的 |


---

## 验收记录
| # | 验收项 | 结果 |
| --- | --- | --- |
| 1 | 唯一索引冲突 → 409 | ✅ 并发实测（日志：`Duplicate entry 'race_t14_113011' for key 'user.uk_username'`） |
| 2 | 新增第 3 个工具零日志代码 | ✅ `[工具] test 返回 1 条` 自动出现 |
| 3 | `UserTools` 手写计时全删 | ✅ `grep currentTimeMillis` = 0 |
| 4 | 超 5 次明确报错、不继续执行 | ✅ 第 6、7 次未执行，模型停止；`7 (成功: 5/拦截：2)` |
| 5 | 模型看到 `createTime` 是字符串 | ✅ `"2026-09-10 19:05:31"` |
| 6 | 9 个 handler 状态码 | ✅ 400/409/400/404/401/400/200/404 + 坏 JSON/空 body 400（`aac5bfd`） |


---

## 三句话总结
1. **查重是礼貌，唯一索引是法律。** 礼貌有窗口（TOCTOU），法律没有。
2. **AOP 数数，Advisor 划回合。** 一个看得见每次调用，一个看得见开始和结束。
3. **让出门的东西没有歧义**，比"让每个接收方都配对"更稳。

