---
title: 五、AOP 与 Advisor：两种边界
url: https://www.yuque.com/ehsuh/pggizs/ggstp1b5g1bpfurw
doc_id: 295237728
exported_at: 2026-12-17T16:21:10
---

### 5.1 各自管什么
| | AOP 切面 | Advisor |
| --- | --- | --- |
| 边界 | **一次方法调用** | **一次 **`**chatClient...call()**` |
| 能回答 | "getUser 这次多久？" | "这次提问一共调了几个工具？" |
| 看不见 | 请求什么时候结束 | 中间调了几次工具 |


### 5.2 时间轴
```plain
chatClient.prompt().user(q).call()
 ├─ Advisor.before()    ← 请求开始（还没发给模型），清零计数
 │
 ├─ 模型第 1 轮：要调 getUser
 │    └─ AOP.around      ← 每次工具调用都经过，+1
 ├─ 模型第 2 轮：要调 test
 │    └─ AOP.around      ← +1
 ├─ 模型给出最终回答
 │
 └─ Advisor.after()     ← 请求结束，汇总 + 清理
```

**Advisor 只在入口刷一次、出口刷一次**，中间那一大段不介入。

类比：机场安检口——进候机楼刷一次、出候机楼刷一次，你在里面逛了几家店它不管。

### 5.3 为什么两个都要
+ 只有 AOP：数得出"调了 7 次"，但不知道"这是第几个请求的"——因为没有"请求开始"这个事件来清零
+ 只有 Advisor：知道开始和结束，但看不见中间调了几次

### 5.4 Advisor 是单例，链是"一次调用"的
+ `@Component` 的 Advisor 是**单例 bean，全局一个**，所有请求共用。但它**无状态**（只有 logger），所以共享没问题。
+ 但**一条 advisor 链**属于**一次 **`**call()**`，不是"全局的链"。
+ 一个 ChatClient 可以注册**多个** advisor：`defaultAdvisors(a, b, c)`。

### 5.5 洋葱顺序
```plain
A.before → B.before → 模型 → B.after → A.after
```

**before 正序进，after 逆序出。** 原因：before 里开的资源必须在 after 里关，**谁后开谁先关**。

类比：穿衣服先内衣后外衣，脱的时候必须反过来。不是"某些情况要反"，是**天生如此**。

这跟多线程无关——它是**同一次调用里的嵌套**，形状像栈（先进后出）。正常流程是**内层先结束、先关自己的东西**；只有顺序写错时，才会出现"外层先结束、把内层还在用的东西关了"。



