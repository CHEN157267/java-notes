---
title: 六、HTTP 状态码 B 方案
url: https://www.yuque.com/ehsuh/pggizs/wsyvo6g6qnlyktka
doc_id: 295237802
exported_at: 2026-12-17T16:21:10
---

### 6.1 从"全 200"改成真状态码
原来：所有 handler 都返回 HTTP 200，错误码放在 body 的 `code` 里。

问题：前端 `if (resp.ok)` 会把 401/409 当成成功；网关按状态码统计错误率永远是 0%。

**为什么改**：前端还没写，这是**唯一零成本改口的时机**。

### 6.2 映射表
| 异常 | HTTP | body code |
| --- | --- | --- |
| `MethodArgumentNotValidException` | 400 | 400 |
| `BusinessException` | `**e.getCode()**` | 同左 |
| `DuplicateKeyException` | 409 | 409 |
| `HttpMessageNotReadableException` | 400 | 400 |
| `NonTransientAiException` | 503 | 503 |
| `ResourceAccessException` | 503 | 503 |
| `MissingServletRequestParameterException` | 400 | 400 |
| `NoResourceFoundException` | 404 | 404 |
| `Exception`（兜底） | 500 | 500 |


### 6.3 为什么 BusinessException 不能用 @ResponseStatus
**注解的参数在编译期就要定下来**（写进 class 文件的常量池），不能放运行时才有的值。`e.getCode()` 是运行时读的。

改用 `ResponseEntity`——它不是一个注解，是**一个完整的响应对象**：

```plain
public ResponseEntity<Result<Void>> handleBusinessException(BusinessException e) {
    log.warn("业务异常，{}", e.getMessage());
    return ResponseEntity.status(e.getCode())
                         .body(Result.error(e.getCode(), e.getMessage()));
}
```

`**status()**`** 返回的不是 ResponseEntity**，是一个中间对象（`BodyBuilder`）；`.body(...)` 才返回完整的 `ResponseEntity`。

顺序不能反——因为 `body()` 是 `BodyBuilder` 上的方法，`ResponseEntity` 上没有。

`**status(int)**`** 只是把这个数字直接写进响应第一行**，不去 `HttpStatus` 里查表，也不校验（`status(999)` 也能发）。`HttpStatus.UNAUTHORIZED` 只是等价常量（`value() == 401`）。

### 6.4 例外：Agent 接口保持 200
`/ai/chat` 不回真状态码，这是**有意为之**：

| | CRUD 接口 | Agent 接口 |
| --- | --- | --- |
| 状态码表示 | 业务结果 | 这次对话**有没有送达** |
| 部分失败 | 算失败 | **仍然成功**（对话完成了） |


一次对话里"5 次成功 + 2 次被拦 + 模型如实总结"——对话完成了，200 没有说谎。

如果回 429，前 5 次查到的结果全部丢失。

### 6.5 两个校验关：反序列化在前，`@Valid` 在后
```plain
HTTP 请求体字节
   ↓ ① Jackson 反序列化成对象 —— 失败 → HttpMessageNotReadableException（400）
   ↓ ② 拿到了对象，才做 @Valid 字段校验 —— 失败 → MethodArgumentNotValidException（400）
```

**第一步失败，第二步根本不会开始。** 所以"坏 JSON / 空 body"必须有自己的 handler——`MethodArgumentNotValidException` 顶不了它。我们原来漏了这个 handler，导致坏 JSON 走兜底 500（把用户的输入错误报成"系统繁忙"），commit `aac5bfd` 补上了。

实测：

| 请求 | HTTP | body |
| --- | --- | --- |
| 坏 JSON（`{bad json`） | 400 | 请求体为空或格式错误 |
| 空 body | 400 | 同上 |
| 合法 JSON 但 `username` 为空 | 400 | 用户名不能为空（走 `@Valid` 那个 handler） |


`**@PathVariable**`** 为什么不需要单独 handler**：路径里必须带 `{id}`，不带就直接匹配不到接口 → 404，压根进不了方法，**没有"路径参数缺失"这种异常**（和 `@RequestParam(required=true)` 不同）。

### 6.6 三层码 + "HTTP 层说谎"
| 层 | 给谁看 | 例子 |
| --- | --- | --- |
| **HTTP 状态码** | 网关 / 监控 / 浏览器 / `fetch` 的 `resp.ok` | 401 |
| **body.code** | 前端**业务代码**（`if (code === 401) 跳登录`） | 401 |
| **body.message** | **用户** | 「用户名或密码错误」 |


**"HTTP 层说谎"** = HTTP 状态码给出的结论和真实业务结果不一致。我们撞到的两个现场：

1. 改之前：body 里 401，HTTP 回 200 → 前端 `resp.ok` 把失败当成功；
2. 缺 `HttpMessageNotReadableException` handler 时：坏 JSON 本该 400，HTTP 回 500 → 监控以为服务器挂了。

下游只看状态码、不看 body，所以状态码和 body 的 code 必须一致（Agent 那个接口的 200 是有意例外，见 7.4）。

### 6.7 三个形参注解与请求体
| 注解 | 从哪取 | 需要 body 吗 | 需要 Content-Type 吗 |
| --- | --- | --- | --- |
| `@RequestBody` | 请求体 | **要** | **要**（告诉服务端 body 是什么格式） |
| `@RequestParam` | URL 的 `?key=value` | 不要 | 不要 |
| `@PathVariable` | URL 的路径段（`/user/1`） | 不要 | 不要 |


**GET 和 body 没有必然关系，取决于形参注解**：写了 `@RequestBody` 就需要 body，没写就不需要。只是 GET 的语义是"取"，行业约定不带 body；没有 body 的请求就**不需要写 **`**Content-Type**`（这个头描述的是 body 的格式）。

