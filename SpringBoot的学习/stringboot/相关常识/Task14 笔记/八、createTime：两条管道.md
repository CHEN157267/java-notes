---
title: 八、createTime：两条管道
url: https://www.yuque.com/ehsuh/pggizs/digmlkcd4kpohhn8
doc_id: 295237897
exported_at: 2026-12-16T22:42:32
---

### 8.1 同一个对象，两个出口，两种形态
| 出口 | 经过谁 | 输出 |
| --- | --- | --- |
| 给前端 | Spring MVC → **Spring Boot 自动配置的 ObjectMapper** | `"2026-09-10T19:05:31"` |
| 给模型 | **Spring AI 自己的转换器** | `[2026,9,10,19,5,31]` |


**根因**：Spring Boot 在自动配置时把 `WRITE_DATES_AS_TIMESTAMPS`**关掉**了；Spring AI 那套没跟着关。

注意：**Jackson 自己的默认是"写成数组"**，是 Spring Boot 关的。这个因果别记反。

### 8.2 为什么改 DTO 而不是配两套 ObjectMapper
配 ObjectMapper 的问题：注解只对**认得它的那条路**生效。`@JsonFormat` 是 Jackson 的注解，Spring AI 那条路用不用它，不保证。

改 DTO 的做法：`UserView` 里 `createTime`**本来就是 String**，出门前就定了格式。任何转换器都变不出数组，因为它不是日期类型了。

**实测（用 Spring AI 自己的转换器跑出来的原文）**：

```plain
改造前：[{"id":1,"username":"zhangsan","createTime":[2026,9,10,19,5,31]}]
改造后：[{"id":1,"username":"zhangsan","createTime":"2026-09-10 19:05:31"}]
```

顺带证明：序列化发生在**我们自己的进程里**（这两行是本机跑出来的，没走网络），所以能修、也只能在我们这边修。

### 8.3 转换方法放哪
放在 `UserTools` 里（`toView`），不放 `UserView` 里。

判断标准：**"从实体搬到视图"是出门时的加工，属于工具；**`**UserView**`** 只是那个包裹。**

`UserView` 里写 `toView` 会变成 `UserView → String`，那是 `toString` 的活，而 record 自带 `toString`。

