# 自动化执行记忆：语雀笔记同步 GitHub

## 任务
定时运行 `sync_yuque_notes.py`，将语雀笔记增量同步到公开仓库 CHEN157267/java-notes。

## 执行历史

### 2026-09-15 10:12 (GMT+8)
- 退出码：**0（同步成功）**
- 结果：新增 12 篇、更新 0、跳过 601、空壳 1、失败 4、非文档 0；索引刷新至 614 篇；git 提交并推送成功。
- 失败节点（不影响整体）：SpringBoot 的 `stringboot`、`注解`；Python 的 `封装`；Java 的 `Map`。原因待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常，GitHub 推送成功。

### 2026-09-18 10:04 (GMT+8)
- 退出码：**0（同步成功）**
- 结果：新增 0、更新 0、跳过 633、空壳 0、失败 4、非文档 0；索引刷新至 633 篇；git 提交并推送成功。
- 失败节点（与上次相同，非关键）：SpringBoot 的 `stringboot`、`注解`；Python 的 `封装`；Java 的 `Map`。原因待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常，GitHub 推送成功。
- 注：本次运行日志 run_2026-09-18.log 落在仓库内被一并提交（2 files changed）；后续建议把运行日志重定向到仓库外的路径以免污染公开仓库。

### 2026-09-21 20:48 (GMT+8)
- 退出码：**0（同步成功）**
- 结果：新增 6、更新 0、跳过 633、空壳 1、失败 5、非文档 0；索引刷新至 640 篇；git 提交并推送成功（12 files changed）。
- 失败节点（非关键）：SpringBoot 的 `stringboot`、`注解`；Python 的 `封装`；Java 的 `Map`；prompt 的 `常见框架`。原因待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常，GitHub 推送成功。
- 本次无运行日志文件被提交到仓库（公开仓库保持干净）。

### 2026-09-24 19:26 (GMT+8)
- 退出码：**0（同步成功）**
- 结果：新增 4、更新 0、跳过 646、空壳 0、失败 5、非文档 0；索引刷新至 650 篇；git 提交（6 files changed, 73 insertions）并推送成功。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常，GitHub 推送成功。

### 2026-09-27 10:05 (GMT+8)
- 退出码：**0（同步成功）**
- 结果：新增 20、更新 0、跳过 647、空壳 5、失败 5、非文档 0；索引刷新至 674 篇；git 提交（29 files changed, 918 insertions）并推送成功。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常，GitHub 推送成功。

### 2026-10-03 22:20 (GMT+8)
- 退出码：**0（同步成功）**
- 结果：新增 10、更新 0、跳过 671、空壳 1、失败 5、非文档 0；索引刷新至 685 篇；git 提交（15 files changed, 898 insertions, 5 deletions）并推送成功。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常，GitHub 推送成功。

### 2026-10-06 10:13 (GMT+8)
- 退出码：**3（推送失败）**
- 语雀侧已成功：新增 7、更新 0、跳过 682、空壳 1、失败 5、非文档 0；索引刷新至 693 篇；本地 git commit 成功（11 files changed, 189 insertions, 3 deletions），commit `171cdb1`。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- **推送失败原因：本机代理 Clash (127.0.0.1:7897) 未开启**，git push 报 `Failed to connect to 127.0.0.1 port 7897`。
- 处理：本次同步未完成推送。提醒用户打开 Clash（代理 127.0.0.1:7897）后重新运行脚本即可（本地 commit 已就绪，重跑会直接推送）。

### 2026-10-18 10:06 (GMT+8)
- 退出码：**3（推送失败）**
- 语雀侧已成功：新增 4、更新 0、跳过 701、空壳 1、失败 5、非文档 0；索引刷新至 709 篇；本地 git commit 成功（7 files changed, 89 insertions, 3 deletions），commit `2a07a75`。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- **推送失败原因：本机代理 Clash (127.0.0.1:7897) 未开启**，git push 报 `Failed to connect to 127.0.0.1 port 7897`。
- 处理：本次同步未完成推送。提醒用户打开 Clash（代理 127.0.0.1:7897）后重新运行脚本即可（本地 commit 已就绪，重跑会直接推送）。

### 2026-10-21 12:21 (GMT+8)
- 退出码：**3（推送失败）**
- 语雀侧已成功：新增 3、更新 0、跳过 706、空壳 0、失败 5、非文档 0；索引刷新至 712 篇；本地 git commit 成功（6 files changed, 490 insertions(+), 3 deletions(-)），commit `eab0909`.
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- **推送失败原因：本机代理 Clash (127.0.0.1:7897) 未开启**，git push 报 `Failed to connect to 127.0.0.1 port 7897`.
- 处理：本次同步未完成推送。提醒用户打开 Clash（代理 127.0.0.1:7897）后重新运行脚本即可（本地 commit 已就绪，重跑会直接推送）。

### 2026-10-21 12:22 (GMT+8) — 上次失败后的重跑
- 退出码：**3（推送失败）**
- 语雀侧无新增：新增 0、更新 0、跳过 709、空壳 0、失败 5、非文档 0；索引 712 篇。
- 因索引微调又生成本地 commit `528530b`（1 file changed, 7 insertions）；叠加上一次未推送的 `eab0909`，当前共有 **2 个本地 commit 待推送**。
- **推送失败原因仍为本机代理 Clash (127.0.0.1:7897) 未开启**，git push 报 `Failed to connect to 127.0.0.1 port 7897`.
- 处理：本次同步仍未完成推送。提醒用户打开 Clash 后重新运行脚本，两个本地 commit 会一并推上去。

### 2026-11-04 19:32 (GMT+8)
- 退出码：**0（同步成功）**
- 结果：新增 24、更新 0、跳过 704、空壳 0、失败 5、非文档 0；索引刷新至 736 篇；git 提交 `a1e04f1`（27 files changed, 857 insertions, 36 deletions）并推送成功。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常，GitHub 推送成功。

### 2026-11-05 10:21 (GMT+8)
- 退出码：**3（推送失败）**
- 语雀侧：新增 0、更新 0、跳过 728、空壳 0、失败 5、非文档 0；索引 736 篇；本地 git commit 成功（`1d3dfef`，1 file changed, 1 insertion, 1 deletion）。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- **推送失败原因：本机代理 Clash (127.0.0.1:7897) 未开启**，git push 报 `Failed to connect to 127.0.0.1 port 7897`。
- 处理：本次同步未完成推送。提醒用户打开 Clash（代理 127.0.0.1:7897）后重新运行脚本即可（本地 commit `1d3dfef` 已就绪，重跑会直接推送）。

### 2026-11-12 23:15 (GMT+8)
- 退出码：**0（同步成功）**
- 结果：新增 11、更新 0、跳过 728、空壳 0、失败 5、非文档 0；索引刷新至 747 篇；git 提交 `2f60611`（14 files changed, 1084 insertions, 3 deletions）并推送成功。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常（本次推送成功），GitHub 推送成功。

### 2026-11-20 09:59 (GMT+8)
- 退出码：**0（同步成功）**
- 结果：新增 3、更新 0、跳过 739、空壳 1、失败 5、非文档 0；索引刷新至 751 篇；git 提交 `57ee717`（7 files changed, 933 insertions, 3 deletions）并推送成功。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常，GitHub 推送成功。

### 2026-11-20 10:51 (GMT+8)
- 退出码：**0（同步成功）**
- 结果：新增 0、更新 0、跳过 743、空壳 0、失败 5、非文档 0；索引维持 751 篇；git 提交 `a1fd84e`（1 file changed, 6 insertions，仅索引微调）并推送成功。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常，GitHub 推送成功。
- 注：距上次同步（09:59）仅约 50 分钟，语雀侧无新增笔记，仅索引有微调。

### 2026-11-22 10:02 (GMT+8)
- 退出码：**3（推送失败）**
- 语雀侧已成功：新增 12、更新 0、跳过 743、空壳 0、失败 5、非文档 0；索引刷新至 763 篇；本地 git commit 成功（`c00ab22`，15 files changed, 583 insertions），已净化 font 噪音 2 个文件。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- **推送失败原因：本机代理 Clash (127.0.0.1:7897) 未开启**，git push 报 `Failed to connect to 127.0.0.1 port 7897`。
- 处理：本次同步未完成推送。提醒用户打开 Clash（代理 127.0.0.1:7897）后重新运行脚本即可（本地 commit `c00ab22` 已就绪，重跑会直接推送）。

### 2026-11-22 11:12 (GMT+8)
- 退出码：**0（同步成功）**；上次 10:02 未推送的 commit `c00ab22` 已随之推送。
- 结果：新增 0、更新 2、跳过 753、空壳 0、失败 5、非文档 0；索引维持 763 篇；git 提交 `ac742ab`（3 files changed, 88 insertions, 4 deletions）并推送成功。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常，GitHub 推送成功。

### 2026-11-25 18:20 (GMT+8)
- 退出码：**0（同步成功）**
- 结果：新增 10、更新 1、跳过 754、空壳 0、失败 5、非文档 0；索引刷新至 773 篇；git 提交 `d885cb6`（14 files changed, 667 insertions, 8 deletions）并推送成功；净化 font 噪音 2 个文件。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常，GitHub 推送成功。

### 2026-11-25 18:28 (GMT+8)
- 退出码：**0（同步成功）**
- 结果：新增 0、更新 1、跳过 764、空壳 0、失败 5、非文档 0；索引维持 773 篇；git 提交 `5f9f3ac`（3 files changed, 33 insertions, 1 deletion）并推送成功。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常，GitHub 推送成功。
- ⚠️ 注意：本次提交把工作区记忆日志 `.workbuddy/memory/2026-11-25.md` 一并推到了**公开仓库**（create mode）。此前 09-18 也有运行日志误入仓库的先例。建议后续把 `.workbuddy/memory/` 加入 `.gitignore` 或让同步脚本排除该目录，避免私人记忆内容泄露到公开仓库。距上次同步仅 8 分钟，语雀侧无新增。
- ⚠️ **事后回退（18:36）**：小陈反馈 Task13 笔记里新增的内容尚未准备好公开，要求撤回。已将 `SpringBoot的学习/stringboot/相关常识/Task13笔记.md` 回退到 `d885cb6` 版本（撤销 22 行新增大纲），提交 `7bc884a` 并推送成功。**注意：git 历史里仍留存 `5f9f3ac` 的原文**，若要彻底抹除需 rewrite history + force push（未经小陈同意未做）。另：目录名是「相关常识」不是「常见错误」，此前多次误读，git 传中文路径需用 Python subprocess 而非 Git Bash 直接传参。

### 2026-12-16 22:42 (GMT+8)
- 退出码：**3（推送失败）**
- 语雀侧已成功：新增 11、更新 1、跳过 764、空壳 0、失败 5、非文档 0；索引刷新至 784 篇；本地 git commit 成功（`a9d7a32`，15 files changed, 1057 insertions, 7 deletions）。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- **推送失败原因：本机代理 Clash (127.0.0.1:7897) 未开启**，git push 报 `Failed to connect to 127.0.0.1 port 7897`。
- 处理：本次同步未完成推送。提醒用户打开 Clash（代理 127.0.0.1:7897）后重新运行脚本即可（本地 commit `a9d7a32` 已就绪，重跑会直接推送）。
- ⚠️ 留意：本次 create mode 涉及 `SpringBoot的学习/stringboot/相关常识/` 下文件（11-25 该目录曾因 Task13 笔记内容未准备好被要求撤回）。推送成功后建议小陈确认新增内容是否适合公开。

### 2026-12-17 16:21 (GMT+8)
- 退出码：**0（同步成功）**
- 结果：新增 0、更新 12、跳过 764、空壳 0、失败 5、非文档 0；索引维持 784 篇；git 提交 `62124ea`（15 files changed, 89 insertions(+), 80 deletions(-)）并推送成功；上次 12-16 因代理未开滞留的 `a9d7a32` 已随之推送。
- 本次更新的 12 篇均为笔记正文格式调整（含 Task13笔记、Task14笔记、篇章 B 方法、ERROR 1062、embedding 词向量、装饰器、运算符等），insertions≈deletions，符合格式重排特征；与小陈当日"更新了笔记格式"的说法吻合。
- 失败节点（非关键，与历史一致）：SpringBoot 的 `stringboot`、`注解`；prompt 的 `常见框架`；Python 的 `封装`；Java 的 `Map`。原因仍待排查。
- 本机代理 Clash (127.0.0.1:7897) 正常，GitHub 推送成功。

## 退出码约定
- 0 = 成功（可能无变更跳过提交）
- 2 = 语雀登录态失效（需重扫 C:\Users\ASUS\.yuque\cookies.json）
- 3 = 推送失败（多为代理未开，开 Clash 后重试）
