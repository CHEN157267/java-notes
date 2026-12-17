---
title: 八、RagLoader：把 embedding 存下来
url: https://www.yuque.com/ehsuh/pggizs/iwgf8slpbtzcdsud
doc_id: 295238028
exported_at: 2026-12-17T16:21:11
---

### 8.1 问题
`RagLoader implements CommandLineRunner`，每次启动都把 `docs/` 重新切块、**调一遍 embedding API**（138 块），花钱又慢。

### 8.2 解法
`SimpleVectorStore` 自带两个方法：

```plain
save(File)   —— 把当前向量库存成文件
load(File)   —— 从文件读回来
```

逻辑：

```plain
run() 一开始：file.exists() ?
    是 → vectorStore.load(file) → return（跳过构建）
    否 → 走原流程 → add() → 父目录 mkdirs() → save()
```

### 8.3 两个坑
**① **`**file != null**`** 判断的是"引用有没有指向对象"，不是"文件在不在"**

`new File(...)` 出来永远不是 null。要用 `file.exists()`。

**② 空存档不等于没存档**

一个 0 字节的 `rag-store.json` 会让 `exists()` 返回 true，然后 `load` 去解析空内容：

```plain
MismatchedInputException: No content to map due to end-of-input
→ Application run failed
```

**启动直接失败**，不是"空库"。

成熟做法：`load` 包在 try 里，失败就删掉坏存档、走重建——**存档损坏不该等于程序起不来**。

### 8.4 验收（两次启动对比）
| | 第一次 | 第二次 |
| --- | --- | --- |
| 日志 | `Task6→32 块 / Task8→54 块 / Task9→52 块` | **没有块数** |
| 存档 | 生成 `data/rag-store.json`（2.0 MB） | 直接读 |
| 检索 | — | `/rag/search` 能返回命中（证明 load 的向量可用） |


### 8.5 配套
+ `data/` 放**项目根**（不是 `resources`，那里会被原样复制到 `target/classes`，打包时进 jar）
+ `.gitignore` 加 `/data/`（开头的 `/` 锚定项目根；只写 `data/` 则任意层级的同名目录都会被忽略）
+ ⚠️ `.gitignore`**只管未跟踪文件**；已经 `git add` 过的要用 `git rm --cached <文件>`
+ 目录约定：`src/main/java` 编译成 `.class`、`src/main/resources` 原样复制，二者都进 `target/classes`；`target/` 是构建产物，`mvn clean` 会清掉。**Maven 定规矩，IDEA 按规矩执行**。

### 8.6 `File` vs `FileInputStream`（为什么前者不用 close）
| 类型 | 是什么 | 占系统资源吗 | 要 close 吗 |
| --- | --- | --- | --- |
| `java.io.File` | 一个**路径**的表示（可以指向不存在的文件） | 不占 | **不用** |
| `FileInputStream` / `FileReader` | 一条**打开的文件通道**（占文件句柄） | 占 | **必须 close** |


真正搬字节的是 `read()` 方法，不是流对象本身。`vectorStore.save(file)/load(file)` 内部自己开关流，我们只传路径。

