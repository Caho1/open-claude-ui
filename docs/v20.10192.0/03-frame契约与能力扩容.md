---
title: frame 契约与能力扩容
part: 3
category: 运行时
domain: Artifact 平台
---

<p align="center"><a href="02-令牌与字体.md">← 第二篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="04-本地工具链与可视化服务器.md">第四篇 →</a></p>

# 第三篇：frame 契约与能力扩容

> **技术领域与英文指代**：契约版本（contract version）、能力（capability）、惰性变更（inert change）、随包模块（shipped module）、内核（kernel）、日志内核（journal kernel）。

---

## 3.1 契约版本 0.2.99 → 0.2.114

| 指标 | v5.11492.5 | v18.19841.1 | v20.10192.0 | 变化（对 v18） |
| :--- | ---: | ---: | ---: | ---: |
| 契约版本数 | 129 | 132 | **147** | +15 |
| 最新版本 | `0.2.96` | `0.2.99` | **`0.2.114`** | `0.2.100` → `0.2.114` |
| 最新能力数 | 26 | 27 | **34** | **+7** |
| `changes` 条数 | 93 | 97 | **106** | +9 |
| `inertChanges` 条数 | 65 | 73 | **83** | +10 |
| `core` | — | `["permissions"]` | `["permissions"]` | 未变 |

逐版本变化（取有增量的版本）：

| 版本 | 能力 | changes | inertChanges | 备注 |
| :--- | ---: | ---: | ---: | :--- |
| `0.2.99` | 27 | 97 | 73 | v18 基线 |
| `0.2.100` | **28** | 98 | 73 | 新增能力 `server` |
| `0.2.102` | **29** | 99 | 75 | 新增能力 `ui` |
| `0.2.103` | **30** | 100 | 75 | 新增能力 `trace` |
| `0.2.106` | **31** | 100 | 78 | 新增能力 `midi` |
| `0.2.108` | **32** | 102 | 79 | 新增能力 `session`；change `ui-composer` |
| `0.2.109` | 32 | 103 | 80 | change `mcp-held-export` |
| `0.2.110` | 32 | 104 | 80 | change `comments-limit-codes` |
| `0.2.111` | **33** | 105 | 80 | 新增能力 `push` |
| `0.2.114` | **34** | 106 | 83 | 新增能力 `scratch` |

> 0.2.101 / 0.2.104 / 0.2.105 / 0.2.107 / 0.2.112 / 0.2.113 也有目录，但没有新增能力或 change（只有 inert 或文档性更新）。

---

## 3.2 新增能力：7 个，其中 6 个已随包

v20 的 34 个能力全表：

```
artifact · assets · call · camera · comments · db · desktop · dictation ·
downloads · embed · endpoints · files · geolocation · mcp · microphone · midi ·
motion · network · paste · permissions · push · reads · room · sample · scratch ·
screenshare · self · server · session · speech · trace · tts · ui · user
```

相对 v18 的 27 个能力，**新增 7 个**：`server`、`ui`、`trace`、`midi`、`session`、`push`、`scratch`。`notifications` 仍不在表中（v5 已记录它被移除）。

`midi` 只在契约里出现，`runtime.hash.json` 没有对应模块（见 3.3）；`camera` / `geolocation` / `microphone` / `motion` / `screenshare` / `speech` 六个设备能力延续 v18 的状态：**契约有、模块未随包**。

---

## 3.3 随包模块 21 → 27，内核 2 → 4

| 项 | v18.19841.1 | v20.10192.0 |
| :--- | ---: | ---: |
| `runtime.hash.json:capabilities` 条目 | 21 | **27**（26 个不同文件；`self` 指向 `artifact` 同一个文件） |
| 新增随包模块 | — | **`push`、`scratch`、`server`、`session`、`trace`、`ui`** |
| 移除的随包模块 | — | **无**（契约里 7 个未随包能力继续缺席） |
| `kernels` | `kernel`、`kernel-0.1.x` | **`kernel`、`kernel-0.1.x`、`kernel-journal`、`kernel-journal-top`** |
| `fonts` | （未记录） | 19 项 |
| `startChunks` | （未记录） | 12 项 |
| `manifestFile` | — | `manifest.ac13cc90c1eb3070.json` |

随包 27 个名字与文件：`artifact` `assets` `call` `comments` `db` `desktop` `dictation` `downloads` `embed` `endpoints` `files` `mcp` `network` `paste` `permissions` `push` `reads` `room` `sample` `scratch` `self`(→artifact) `server` `session` `trace` `tts` `ui` `user`。

### 新模块的体量（`resources/frame/runtime/_runtime/`）

| 模块 | 文件 | 字节 | 观测到的语义（字符串 / 关键字，用途为推断） |
| :--- | :--- | ---: | :--- |
| `server` | `server.CCFXzVi6.js` | **363,425** | 关键字 `live`/`offline`/`file`/`overwrite`/`create`/`update`/`delete`/`not_found`/`denied` —— 六个新模块里最大，像一套带 CRUD 的本地服务端存储 |
| `ui` | `ui.DcUpD514.js` | 22,567 | 关键字 `menu`/`comment`/`share`/`people`/`slot`/`claude-header`/`blur` —— 宿主 UI 控制面（菜单、标题栏、blur） |
| `scratch` | `scratch.DpwXWdLF.js` | 6,446 | 关键字 `rows`/`values`/`readwrite`/`readonly`/`quota_exceeded`/`encrypt`/`decrypt`/`sign` —— IndexedDB 支撑的会话级暂存，带 64 MB 配额与加解密 |
| `session` | `session.WG9JM_LJ.js` | 3,464 | 关键字 `warm`/`stop`/`undo`/`watch`/`upstream_error` —— 会话生命周期（热启动/停止/撤销/监听） |
| `trace` | `trace.DZ52jvak.js` | 3,398 | 关键字 `from`/`writes`/`label`/`value`/`props`/`code`/`draft`/`data-inspecting`/`data-trace-` —— 元素反射与写入追踪 |
| `push` | `push.B5N7EOpW.js` | 1,300 | 关键字 `push`/`message`/`request` —— 宿主 → frame 的最小推送通道 |
| `kernel-journal` | `kernel-journal.Dl5MPIj1.js` | 28,030 | 关键字 `click`/`auxclick`/`pagehide`/`navigation`/`scope`/`focus`/`submit` —— 事件日志层 |
| `kernel-journal-top` | `kernel-journal-top.CI1WHNkX.js` | 39,623 | 关键字 `restart`/`hard-reload`/`snapshot_error`/`unclonable`/`pointerdown` —— 顶层日志/快照层 |

> **推断（未做运行时观测）**：`kernel-journal` 与 `kernel-journal-top` 是把内核事件流（点击、导航、提交、重放快照、错误）记录下来的两层内核；`server`/`scratch` 让 artifact 从"渲染页面"走向"带可写状态的小应用"。两者的组合与 `ui`（宿主菜单/标题栏）一起，说明 frame 正在长成**可独立运行、可被宿主门控的微应用沙箱**。这是对命名与字符串的推断，不是行为观测。

`resources/frame` 的结构未变（`runtime/{_runtime,contracts,runtime.hash.json}`、`shell/shell-manifest.json`、`types/{design,slides}`），其中 `types/design` 13 MB、`types/slides` 12 MB——两个 artifact-type 各自携带了完整的打包编辑器（`artifact-type/app.js` 最大 5.9 MB、`capture.js` 1.1 MB、`i18n/` 2.7 MB 等），`design.artifact.json` / `slides.artifact.json` 的 `contract` 字段都是 `"0.2.47"`。

---

## 3.4 新增的 change 名单（0.2.99 之后）

从 0.2.114 与 0.2.99 的 `changes` 做差集，新增 **9** 条，按首见版本：

| 版本 | change |
| :--- | :--- |
| `0.2.100` | `server` |
| `0.2.102` | `ui` |
| `0.2.103` | `trace` |
| `0.2.108` | `session`、`ui-composer` |
| `0.2.109` | `mcp-held-export` |
| `0.2.110` | `comments-limit-codes` |
| `0.2.111` | `push` |
| `0.2.114` | `scratch` |

`inertChanges` 从 73 涨到 83（+10），尾部可见的新 inert 包括 `server-sql-query-key-docs`、`session-undo-docs`、`use-wait-docs`、`user-avatar-photos`、`speech-speak-desktop` 等——与 `server` / `session` 的落地同步登记。

---

## 3.5 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E3-1 | 观测 | `app.asar:resources/frame/runtime/contracts/` 目录计数 147，末版 `0.2.114` | 契约版本 +15 |
| E3-2 | 观测 | `app.asar:resources/frame/runtime/contracts/0.2.114/index.json@116689314`（5,325 B） | 34 能力 / 106 changes / 83 inert / core `permissions` |
| E3-3 | 观测 | `app.asar:resources/frame/runtime/contracts/0.2.99/index.json@116955463`（4,793 B） | v18 基线 27 / 97 / 73（与 v18 记录一致） |
| E3-4 | 观测 | 逐版本 `capabilities` 差集 | 7 个新能力的首见版本（3.1 表） |
| E3-5 | 观测 | `app.asar:resources/frame/runtime/runtime.hash.json@116960256` | 27 条目 / 26 文件；kernels 4；fonts 19；startChunks 12 |
| E3-6 | 观测 | `resources/frame/runtime/_runtime/` 模块文件大小与字符串 | 六个新模块 + 两个 journal 内核 |
| E3-7 | 观测 | `resources/frame/shell/shell-manifest.json`（50,330 B，`builtAt 2026-12-28T12:03:41Z`） | 外壳清单；`FRAME_DRAFT_VIEW_FILE` 等 defines |
| E3-8 | 观测 | `resources/frame/types/{design,slides}.artifact.json` | contract `0.2.47`；捆绑编辑器体积 |

<p align="center"><a href="02-令牌与字体.md">← 第二篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="04-本地工具链与可视化服务器.md">第四篇 →</a></p>
