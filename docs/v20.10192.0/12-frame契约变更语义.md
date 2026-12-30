---
title: frame 契约 0.2.100–0.2.114 的变更语义
part: 12
category: 运行时
domain: Artifact 平台
---

<p align="center"><a href="11-frame运行时与内核.md">← 第十一篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="13-artifact类型外壳与启动占位.md">第十三篇 →</a></p>

# 第十二篇：frame 契约 0.2.100–0.2.114 的变更语义

> **技术领域与英文指代**：契约版本（contract version）、能力（capability）、变更（change）、惰性变更（inertChange）、数据驱动门控（data-driven gating）、版本闸门（version gate）。

---

> 对象：Claude Desktop 20.10192.0（Electron 45.8.2 / Chromium 156.0.8078.159）
> 只读分析，仓库未写入。所有路径以 `/tmp/ocu20/...` 解包树为准；asar 内字节偏移由 `/tmp/ocu20/asar.py` 复算（`data_offset`，基于 `/Applications/Claude.app/Contents/Resources/app.asar`）。
> 标记：**observed** = 直接读到的字节/代码；**derived** = 由观察做计数/差集/比对；**inferred** = 语义推断（无直接调用证据）；**unknown** = 查不到。

---

## 12.0 结论速览

- 契约目录共 **147** 个版本（`0.1.0` → `0.2.114`），每目录仅 1 个 `index.json`；全部 JSON 合计 **363,602 B**。
- 终版 `0.2.114`：**34 capabilities / 106 changes / 83 inertChanges / `claude: true` / `core: ["permissions"]`**。
- `0.2.99` → `0.2.114` 共 16 个版本（99–114，连续编号无缺号）：**+7 capabilities、+9 changes、+10 inertChanges、0 删除**；`core`/`claude` 字段全程未变。
- 全历史唯一一条删除记录：能力 `notifications` 在 **0.2.37** 被移除（`changes` 里保留 `notifications` 与 `notifications-removed` 两个名字）。`changes`/`inertChanges` 从未删除过条目。
- 字段存在性：`claude: true` 自 **0.2.0** 起出现（115 版）；`core: ["permissions"]` 自 **0.1.11** 起出现（137 版）；值从未变化。`inertChanges` 键自 0.1.1 起存在（146/147 版，0.1.0 无此键）。
- `inertChanges` **只存在于 `runtime/contracts/*/index.json`**：整棵解包树（app、ion、types、shell，共扫 7,610 个 js/json/html）非 contracts 路径命中 **0**；客户端 JS 无任何消费者。
- change 名的真实消费方式是"**数据驱动门控**"：宿主把 `changes` 数组注入 artifact 状态/`__FRAME_PREAMBLE`，运行时包成 `Set`，用 `.has(name)`/`.includes(name)` 判断，并可用 `FRAME_RUNTIME_DISABLE`（逗号分隔名）逐项关掉。除 contracts 外，全包只在 6 个名字上出现 change 门控字面量：`db-path-call-site`、`comments-limit-codes`、`user-can`、`user-profile-access`、`capability-imports`、`call-more-hosts`（后两个**不在** 106 条 minted changes 里，属宿主额外 token）。
- `types/design.artifact.json` / `types/slides.artifact.json` 的 `"contract": "0.2.47"` 只是**引用一个已铸造的契约版本号**：`0.2.47` 是 147 版之一（14 caps / 64 changes / 27 inert），代码里没有对 `0.2.47` 的特判；它被当作 `--contract` 传给 frame 运行/校验，决定该 type 的 `changes` 基线与 `artifact`/`self` 拼写选择。
- 任务描述里举的两个"新增 inert" `user-avatar-photos`、`speech-speak-desktop` **不在本区间**：首见分别为 **0.2.38** / **0.2.82**（v18 基线已存在）。本区间实际新增 inert 为 10 条，见 5.2。

---

## 12.1 方法

- 读取 `app/resources/frame/runtime/contracts/<v>/index.json` × 147，按语义版本排序，逐版做 4 个字段（`capabilities`/`changes`/`inertChanges`/`core`）差集与首见版本统计（脚本：`/tmp/ocu20-agents/work/wp04-contracts/analyze2.py`）。
- 全树扫描 106 changes + 83 inertChanges + 34 caps 的带引号字面量，排除 contracts 目录（`scan_names.py`）。
- 语义代码追踪：`resources/frame/runtime/_runtime/*.js`、`app/.vite/build/frame-local-worker/frameLocalWorker.js`、`app/.vite/build/*.js`、`ion/assets/v1/frame-shell*.js`。
- 契约版本字面量扫描（`scan_vers.py`）：`0.2.47` 在 frame 内只出现在 3 类位置：`types/*.artifact.json`、`types/*/SKILL.md`、`shell/shell-manifest.json` 的版本清单，以及 `_use.*.js` 的版本数组。

---

## 12.2 契约版本全量时间线（0.1.0 → 0.2.114）

### 12.2.1 字段结构演变（observed）

| 键集合 | 版本数 | 首版 | 末版 |
| :--- | ---: | :--- | :--- |
| `capabilities, changes` | 1 | 0.1.0 | 0.1.0 |
| `+ inertChanges` | 10 | 0.1.1 | 0.1.10 |
| `+ core` | 21 | 0.1.11 | 0.1.31 |
| `+ claude` | 115 | 0.2.0 | 0.2.114 |

### 12.2.2 0.2.99 → 0.2.114 逐版本新增/删除（observed/derived）

`0.2.99` 基线：27 caps / 97 changes / 73 inert。本段 16 个版本**无任何删除**。

| 版本 | caps | changes | inert | `core`/`claude` | 本版新增（+） |
| :--- | ---: | ---: | ---: | :--- | :--- |
| 0.2.99 | 27 | 97 | 73 | 未变 | （基线；本版新增 `downloads-save-on-press`, `user-profile-access`） |
| 0.2.100 | **28** | 98 | 73 | 未变 | cap+change **`server`** |
| 0.2.101 | 28 | 98 | **75** | 未变 | inert `device-public-link-docs`, `private-captures-docs` |
| 0.2.102 | **29** | 99 | 75 | 未变 | cap+change **`ui`** |
| 0.2.103 | **30** | 100 | 75 | 未变 | cap+change **`trace`** |
| 0.2.104 | 30 | 100 | **76** | 未变 | inert `mcp-host-name-placeholder` |
| 0.2.105 | 30 | 100 | **77** | 未变 | inert `use-wait-docs` |
| 0.2.106 | **31** | 100 | **78** | 未变 | cap **`midi`** + inert `midi`（无 change） |
| 0.2.107 | 31 | 100 | **79** | 未变 | inert `db-read-snapshot-docs` |
| 0.2.108 | **32** | **102** | 79 | 未变 | cap **`session`**；changes **`session`, `ui-composer`** |
| 0.2.109 | 32 | **103** | **80** | 未变 | change `mcp-held-export`；inert `downloads-press-save-budget-docs` |
| 0.2.110 | 32 | **104** | 80 | 未变 | change `comments-limit-codes` |
| 0.2.111 | **33** | **105** | 80 | 未变 | cap+change **`push`** |
| 0.2.112 | 33 | 105 | **81** | 未变 | inert `server-document-users-diff-docs` |
| 0.2.113 | 33 | 105 | **83** | 未变 | inert `server-sql-query-key-docs`, `session-undo-docs` |
| 0.2.114 | **34** | **106** | 83 | 未变 | cap+change **`scratch`** |

差集汇总（0.2.114 相对 0.2.99）：

- caps +7：`server`, `ui`, `trace`, `midi`, `session`, `push`, `scratch`
- changes +9：`server`, `ui`, `trace`, `session`, `ui-composer`, `mcp-held-export`, `comments-limit-codes`, `push`, `scratch`
- inertChanges +10：`device-public-link-docs`, `private-captures-docs`, `mcp-host-name-placeholder`, `use-wait-docs`, `midi`, `db-read-snapshot-docs`, `downloads-press-save-budget-docs`, `server-document-users-diff-docs`, `server-sql-query-key-docs`, `session-undo-docs`

### 12.2.3 每条 capabilities 的首见版本（全量，observed/derived）

```
0.1.0: mcp            0.1.5: self           0.1.7: downloads       0.1.11: permissions
0.1.14: user          0.1.16: db            0.1.18: comments       0.1.20: sample
0.1.23: assets        0.1.28: room          0.2.0: artifact        0.2.5: embed
0.2.21: network       0.2.30: notifications 0.2.36: endpoints      0.2.54: files
0.2.59: camera, geolocation, microphone, motion, screenshare, speech
0.2.68: reads         0.2.70: dictation     0.2.81: paste          0.2.84: tts
0.2.90: desktop       0.2.97: call          0.2.100: server        0.2.102: ui
0.2.103: trace        0.2.106: midi         0.2.108: session       0.2.111: push
0.2.114: scratch
```

注：`capabilities` 首见 30 个版本、35 个名字；唯一删除是 `0.2.37` 移除 `notifications`，所以 0.2.114 的 34 个名字不含它。

### 12.2.4 每条 change 的首见版本（全量，observed/derived）

```
0.1.0: mcp
0.1.3: mcp-selection-required
0.1.5: self
0.1.7: downloads
0.1.9: mcp-call-cache
0.1.11: permissions
0.1.12: mcp-v2
0.1.13: scroll-keep
0.1.14: user
0.1.15: downloads-extended-types
0.1.16: db
0.1.18: comments
0.1.20: sample
0.1.21: db-realtime
0.1.22: self-edit-live-docs
0.1.23: assets
0.1.24: comments-open-composer
0.1.25: assets-fonts
0.1.26: db-snake-codes
0.1.28: room
0.1.29: self-edit-in-place
0.1.30: self-sync-regions
0.1.31: user-directory
0.2.0: artifact, claude
0.2.2: assets-list-delete, assets-svg
0.2.3: sample-incomplete-codes
0.2.4: downloads-pdf, sample-images
0.2.5: embed
0.2.6: sample-cache
0.2.8: artifact-sync-off-scope
0.2.9: artifact-sync-body-default
0.2.10: artifact-files
0.2.11: artifact-sync-reconcile
0.2.13: embed-base
0.2.14: db-quota-exceeded
0.2.15: room-presence-to-claude
0.2.18: sample-streaming, sample-tools
0.2.19: assets-root-url
0.2.20: assets-text-types
0.2.21: network
0.2.22: mcp-host-servers
0.2.24: room-presence-to-claude-removed
0.2.25: artifact-sync-dropped-event
0.2.26: top-level
0.2.27: room-send-to-claude-session
0.2.28: db-path-call-site
0.2.30: notifications
0.2.33: room-send-deliver
0.2.34: downloads-xlsx
0.2.36: endpoints
0.2.37: notifications-removed
0.2.39: downloads-export-request
0.2.40: kernel-alive
0.2.41: downloads-no-size-limit
0.2.42: mcp-lazy-consent
0.2.43: mcp-artifact-servers
0.2.44: focus-keep
0.2.45: assets-css-js-types
0.2.46: user-can
0.2.47: artifact-publish-preconditions
0.2.48: mcp-file-argument
0.2.50: comments-custom-anchors
0.2.51: room-send-starts-session
0.2.53: room-guest-sender, user-guest-ids
0.2.54: files
0.2.60: room-join
0.2.61: mcp-describe-connectors
0.2.62: sample-prompt-256k
0.2.67: permissions-manage
0.2.68: reads
0.2.70: dictation
0.2.72: comments-fast-track
0.2.74: user-can-add-people
0.2.75: sample-model
0.2.77: speech-speak
0.2.79: room-send-attach-presence, room-send-opens-chat
0.2.81: paste
0.2.83: artifact-metadata
0.2.84: speech-speak-removed, tts
0.2.85: tts-rate
0.2.87: room-follow-removed
0.2.89: sample-fast
0.2.90: desktop
0.2.91: comments-placed-composer
0.2.94: comments-send-model-removed
0.2.96: tts-language
0.2.97: artifact-file-limit, call
0.2.99: downloads-save-on-press, user-profile-access
0.2.100: server
0.2.102: ui
0.2.103: trace
0.2.108: session, ui-composer
0.2.109: mcp-held-export
0.2.110: comments-limit-codes
0.2.111: push
0.2.114: scratch
```

### 12.2.5 每条 inertChange 的首见版本（全量，observed/derived）

```
0.1.1: mcp-prompt-section
0.1.2: mcp-reauth-docs
0.1.4: mcp-resilience-guidance
0.1.6: mcp-observed-call-rule
0.1.8: downloads-doc-trim
0.1.10: mcp-no-public-guidance
0.1.17: user-private-subtree-docs
0.1.19: self-consent-retired
0.1.21: db-self-steer
0.1.27: self-prompt-reframe
0.2.1: artifact-public-share-docs
0.2.7: embed-use
0.2.8: room-agent-peer-docs
0.2.12: db-rules, room-levels
0.2.16: artifact-prompt-classic-save
0.2.17: use-only-docs
0.2.21: network-permissions-declare-docs
0.2.23: claude-timing-framed
0.2.25: artifact-edit-script-style-text-docs
0.2.27: db-capacity-docs
0.2.28: capability-recipes-docs
0.2.29: artifact-local-minimal
0.2.31: artifact-edit-anchors
0.2.32: artifact-live-doc-budgets
0.2.35: db-server-side-data
0.2.38: user-avatar-photos
0.2.49: db-usage-guidance
0.2.52: db-share-levels-docs
0.2.55: room-send-non-editors
0.2.56: room-send-view-only
0.2.57: db-own-subtree-level-docs
0.2.58: db-room-share-menu-names-docs
0.2.59: camera, geolocation, microphone, motion, screenshare, speech
0.2.63: db-comments-sharing-docs
0.2.64: user-search-commenters
0.2.65: db-prompt-parity-docs
0.2.66: db-capacity-25k-docs, db-quota-exceeded-size-docs
0.2.69: db-owner-first-row-docs
0.2.71: sample-images-declared
0.2.73: mcp-approval-required-docs, mcp-self-only-docs
0.2.76: assets-upload-level
0.2.78: mcp-docs-create
0.2.80: comments-post-folds
0.2.82: camera-desktop-docs, microphone-desktop-docs, speech-speak-desktop
0.2.86: mcp-public-share-docs
0.2.87: room-follow-withheld
0.2.88: mcp-cache-week-caps
0.2.91: tts-escape-and-own-stop-docs
0.2.92: db-rules-self-level
0.2.93: desktop-docs-href-and-reasks
0.2.94: db-listener-unreachable-docs, desktop-docs-null-cases-and-org, reads-listener-unreachable-docs
0.2.95: dictation-availability-docs
0.2.97: db-outside-editor-public-docs, desktop-docs-any-desktop-system, desktop-docs-full-access-covers, desktop-docs-full-access-outside, room-who-color-docs
0.2.98: call-controls, call-share, call-tools, call-typed
0.2.101: device-public-link-docs, private-captures-docs
0.2.104: mcp-host-name-placeholder
0.2.105: use-wait-docs
0.2.106: midi
0.2.107: db-read-snapshot-docs
0.2.109: downloads-press-save-budget-docs
0.2.112: server-document-users-diff-docs
0.2.113: server-sql-query-key-docs, session-undo-docs
```

### 12.2.6 一致性检查（derived）

- `changes ∩ inertChanges = ∅`（0.2.114）。
- `capabilities ∩ inertChanges = {camera, geolocation, microphone, midi, motion, screenshare, speech}`：7 个设备能力同时登记在能力表与惰性表（0.2.59 六个 + 0.2.106 `midi`）。推断：设备能力以"能力声明 + 宿主权限"方式落地，本身不引入 change 级行为开关。
- 每个版本都是前一版的严格超集（除 `0.2.37` 移除能力 `notifications`）；没有名字在各版本间反复。

---

## 12.3 字段语义：`claude: true` 与 `core: ["permissions"]`

### 12.3.1 出现/变化版本（observed）

| 字段 | 首见 | 范围 | 取值集合 |
| :--- | :--- | :--- | :--- |
| `core` | **0.1.11**（`"core": [` 在第 16 行） | 0.1.11–0.2.114（137 版，连续） | 恒为 `["permissions"]` |
| `claude` | **0.2.0**（`"claude": true` 在第 42 行） | 0.2.0–0.2.114（115 版，连续） | 恒为 `true` |
| `inertChanges` | **0.1.1** | 0.1.1–0.2.114（146 版；0.1.0 缺键） | 列表，只增不删 |

- `0.1.11` 同一版首次加入能力 `permissions`；`0.2.0` 同一版首次加入能力 `artifact` 与 changes `artifact`、`claude`。三者分别与字段出现点重合（observed/derived）。
- 0.2.99 → 0.2.114 两字段均无任何变化（observed）。

### 12.3.2 `core: ["permissions"]` 的代码对应（observed + inferred）

- `_holder_data.CPKKLeCP.js@110312`：`Tl=[["permissions","0.1.11"]]`；`ql`（@115287）为 `El[e]?.(n)!==!1 && Al(contract, "0.1.11")`，命中就在未声明时也补 `r.permissions` 配置（@113930 `for(let[n,i]of Tl)ql(n,i,e,t)&&(r[n]??={})`）。
- `Al` 是版本比较（`Al(contract,"0.1.11")` 等价 `contract >= 0.1.11`）；`tl="0.0.0"` 是缺省占位契约，`Kl(e)` 取 `e.runtime?.contract ?? e.contract`。
- 宿主 `ion/assets/v1/frame-shell-DQABHh27.js@12858` 有同样的 `p6=[["permissions","0.1.11"]]` 与阈值镜像（@13397 `SX(t,"0.1.14")` 同构比较）。
- `frameLocalWorker.js@74935` 的能力分类表 `wa` 把 `permissions`（以及 `consent/readaloud/session/messages/artifact_metadata`）标为 `"core"`，`Rs` 对 `core` 能力拒绝作者声明。
- **结论**：`core` = 该契约下"无需 artifact 声明即自动启用"的核心能力白名单；本版只有 `permissions`，且运行时用硬编码阈值 `0.1.11` 实现，并未真的读取 `index.json` 的 `core` 字段（observed 见 3.4）。

### 12.3.3 `claude: true` 的代码对应（observed + inferred）

- `_use.Cz2VUvFH.js` 通过全局 `globalThis.claude` 桥工作：`journal: ce in Object(F.claude) && /^(db|room|server)$/.test(e)`（@17821，`ce=Symbol.for("early")`）；`se()` 末尾以 `F.claude?.use(e, Ce)` 兜底（`Ce=Object.freeze({direct:!0})`）。
- `kernel-journal.Dl5MPIj1.js@23910`：`Object.defineProperty(e,"use",...)` 给 `window.claude` 装 `use`；`@23993` `$.has("server")` 时额外装 `window.claude.scope`；`@1280` 定义 `Symbol.for("early")`；顶部 `@23574` 用 `Object.getOwnPropertyDescriptor(window,"claude")` 与 `Se(window,"claude",e)` 安装/补全桥对象。
- `kernel.DdVKs7TV.js@7450` 同样读取 `Object.getOwnPropertyDescriptor(window,"claude")` 判断桥是否可用。
- **结论**：`claude: true` 标记该契约版本提供 `window.claude` SDK 桥（`claude.use(...)` 等），自 0.2.0 与 change `claude` 同版出现；运行时把桥存在性当作能力（不是读字段），`index.json` 字段本身只做声明。

### 12.3.4 字段是否被读取（observed）

- `frameLocalWorker.js` 的 `lr(e)` 读 `index.json` 后，仅 `dr(e)` 取 `.changes`、`fr(e)` 取 `.capabilities`（@39681/@39731）；`core`/`claude`/`inertChanges` 未被读取。
- 全树 grep `inertChanges` 非 contracts 命中 0；`runtime?.claude` / `.core` 字段读取也未在 frame/ion 找到。
- **结论**：`core`/`claude`/`inertChanges` 在当前客户端代码中是"铸造元数据"；对应行为被硬编码阈值或内核安装逻辑实现（inferred: 也可能供服务端铸造/提示词生成使用，包内无证据 → unknown）。

---

## 12.4 change / inertChange 在运行时代码里的消费方式

### 12.4.1 数据流（observed）

1. 宿主产物状态带上 `contract`、`changes`（数组）与 `flags`；`_holder_data.CPKKLeCP.js` 的 `$l`（@116188）构造 preamble：`y={contract:g, changes:v.filter(e=>!hl.has(e)), flags:wl(e), capabilities:_, usable:...}`（@116515）。
2. 运行时内核把 `changes` 包成 `Set`：`_transforms.Cjpzvcp6.js@249432` / `_transforms.B5larrWZ.js@72494` / `kernel.DdVKs7TV.js` 的 `Ut` / `kernel-0.1.x.Cuno4hho.js` 的 `wt`：`new Set(e.changes??[])`；`kernel-journal-top@` 也 `new Set(t.changes)`。
3. 需要门控的模块/宿主用统一模式：

```js
// ion/assets/v1/frame-shell-header-Dndwkgea.js@156426 (jL) — 短引
function jL(e,t){
  if((FRAME_RUNTIME_DISABLE||"").split(",").map(x=>x.trim()).includes(t)) return false;
  let n=e.runtime?.changes??e.changes;
  return Array.isArray(n)&&n.includes(t)
}
```

  相同模式出现在 `_holder_user.DAIroICt.js@393`（`n(e,t)`）、`ion/.../frame-shell-DQABHh27.js`（`user-can`，@10484，`CB=`@12018 同样解析 `FRAME_RUNTIME_DISABLE`）、`_holder_data.CPKKLeCP.js@109460`（`hl` 集合来自同一环境变量，`Jl` 取 `changes` @115340）。
4. `FRAME_RUNTIME_DISABLE` 是 host shell 的逐项回滚/灰度开关（环境变量或构建 define，逗号分隔 change 名）；`$l` 过滤时也剔除（`changes:v.filter(e=>!hl.has(e))`）。

### 12.4.2 全包 change 名字面量消费者清单（observed；扫 7,610 文件）

| change 名 | 位置 | 观测到的行为 | 状态 |
| :--- | :--- | :--- | :--- |
| `db-path-call-site` | `_runtime/db.BznODvS1.js@6509` | `e.changes.has("db-path-call-site")` 决定 query 路径/缓存分支 | observed |
| `comments-limit-codes` | `ion/assets/v1/frame-shell-header-Dndwkgea.js@156731`（`vA`） | 门控函数，返回 `jL(e,"comments-limit-codes")`；经 `vA as N6`/`vA as I` 导出给其它 shell chunk（跨 chunk 调用点被压缩别名遮蔽） | observed（定义/导出）；用途 inferred |
| `user-profile-access` | `ion/.../frame-shell-header-Dndwkgea.js@161173`；`_runtime/_holder_user.DAIroICt.js@582` | 写入 user 能力配置 `access: n(e,r)`；决定是否允许 user profile 访问字段 | observed |
| `user-can` | `_runtime/_holder_data.CPKKLeCP.js@107931`；`ion/.../frame-shell-DQABHh27.js@10484` | 未声明该 change 时忽略 `viewer.can` 自定义能力列表；同时受 `FRAME_RUNTIME_DISABLE` 关断 | observed |
| `capability-imports` | `_runtime/permissions.DoY0u_jr.js@4061`（`b="capability-imports"`，@4821 `e.changes.has(b)`） | 许可 broker 重新接线（`brokerGen` 变化时置 `p=!0`） | observed |
| `call-more-hosts` | `ion/.../frame-shell-header-Dndwkgea.js@156685`（`Y_`） | 门控 helper；不在 106 条 minted changes 中 | observed 定义；用途 unknown |
| `db-realtime` / `artifact-files` | ion `frame-shell-broker@548825`、`frame-shell-header@123689`；app `index.chunk-1vcillyh.js@259017` | 前者是报表事件名/延迟表键，后者是落盘目录名——**不是** change 门控 | observed（排除） |
| 其余 101 个 minted change 名 | 非 contracts 路径 0 命中 | — | observed |

> 说明：名字搜索只在带引号字面量下对这些变量名生效；跨 chunk 压缩别名（如 `vA as N6`）之外没有其它动态拼名门控证据（扫过 `changes.has(...)` / `changes.includes(...)` 模式）。`frameLocalWorker.js` 仅作为 emulator 读取 `.changes`/`.capabilities`，不硬编码任何 change 名。

### 12.4.3 能力门控（与 change 门控并行，observed）

- `_use.Cz2VUvFH.js@14152`：`ne` = 35 个能力名静态表（含已移除的 `notifications`、设备能力与 7 个新能力）；`@14488` `_e` = 无随包模块列表 `["camera","geolocation","microphone","midi","motion","screenshare","speech"]`；`@14568` `Re=["sample"]`（可调用）；`@14582` `Ne=["desktop"]`（host）；`@15919` `Z={self:"artifact"}`；`@15939` `Q` = 同步成员表（新增 `session.open` builder 与 `trace` 8 个成员）。
- `Be(e)`（@17164）：能力是否可用 = 在 `ne` 静态表 **或** `window.name` 的 `usable` 列表（@15919 `pe` 解析）**或** `__FRAME_PREAMBLE.capabilities` 自有的键。
- `se(e,t)`（@17469）：`use(cap,{contract})` 校验 `cap ∈ Be`，并校验 contract：`There is no contract version "..."`（@17655）；`z`（@14597）= 147 个版本字符串数组，`qe(s)` 允许已铸造版本或大于最新版 0.2.114 的未来版本。
- 新能力在运行时包内均有模块或宿主语义（manifest 见 4.4）：`server/ui/trace/session/push/scratch` 已随包；`midi` 无模块，只在 `permissions.DoY0u_jr.js@3294` 包裹 `navigator.requestMIDIAccess` 并在 `_holder_data` 设备映射 `Nl` 中登记 `midi`。
- `_holder_data.CPKKLeCP.js`：`Gl`（@112624）跳过 `server`（@112791 `t==="server"`）与 `reads` 等特殊能力另行装配；当页面有 bars/sessionBox/`pageDraws`/`cai_zesty_foothill` 时补 `ui` 能力配置：`r.ui??={config:e.sessionBox&&t?{composer:!0}:{}}`（@115110）；`$l` 中 `usable` 里 `session` 可用会顺带置 `ui:true`（@116705 `.session&&{ui:!0}`）。
- `_holder_user.DAIroICt.js@270` 的可自动安装能力集合 `Xl` 中 `push:!0`、`session:!0`；而 `_holder_data@115552` 的 `Xl` 中 `push:!1`（两处是不同用途的白名单，push 不被自动补装到 frame 侧）。
- `kernel-journal.Dl5MPIj1.js@23993`：`$.has("server")` 时安装 `claude.scope`（内部走 `claude.use("db")[Symbol.for("scope")]`）；`_use` 的 `journal` 标志只在 `claude` 带 `Symbol.for("early")` 且能力 ∈ `{db,room,server}` 时成立（@17821）。

### 12.4.4 随包模块对应（observed）

`runtime/_runtime/manifest.ac13cc90c1eb3070.json`（2,055 B）里 `capabilities` 新增 6 个条目：`push→push.B5N7EOpW.js`（1,300 B）、`scratch→scratch.DpwXWdLF.js`（6,446 B）、`server→server.CCFXzVi6.js`（363,425 B）、`session→session.WG9JM_LJ.js`（3,464 B）、`trace→trace.DZ52jvak.js`（3,398 B）、`ui→ui.DcUpD514.js`（22,567 B）；无 `midi`。`startChunks` 12 项含 `_transforms.Cjpzvcp6.js`、`server`、`ui` 等。`runtime.hash.json` 同一映射 + 4 个 kernel。

---

## 12.5 9 个新 change 与 10 个新 inertChange 的逐条语义

### 12.5.1 9 条新 change（0.2.99→0.2.114）

| 版本 | change | 同版能力 | 代码证据（observed） | 语义解释 | 置信度 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 0.2.100 | `server` | `server` | 363 KB `server.CCFXzVi6.js`（导出 `hosted`/`install`）；`_holder_data@112791` 跳过通用装配；`kernel-journal@23993` 启用 `claude.scope`；`_server_*` 12 个块（lazy/files/computed/undo/text/live/capture/digest/unsent/follow 等）；`_server_computed@11415` 有 `keys()` 过滤 `\0@{"sql":` 缓存键；`_server_lazy@33604` "too many differences to compare" | 新增"服务端文档/集合/SQL/文件/实时查询"能力（行/文档、查询、版本 diff、撤销、SQL 缓存、附件），`server` change 是其行为变更开关 | observed（能力与代码）；change 开关用途 inferred |
| 0.2.102 | `ui` | `ui` | `ui.DcUpD514.js` 末尾 `n.mount("ui",{...C,composer:w})`（@22481），`j=["share","comment","people"]`（@18816）；`_holder_data@115110` 在 `sessionBox` 等条件下生成 `ui.config`；宿主 `ion/c733ae4f8...js` 有 `/artifact-tray` iframe 路径 | 宿主 UI 控制面：share/comment/people 锚点与菜单、标题栏按钮、composer 挂载；让 artifact 请求宿主弹层/按钮 | observed |
| 0.2.103 | `trace` | `trace` | `trace.DZ52jvak.js`：读 `<html data-inspecting>`（@684）、写 `data-trace-*` 属性，受 `Symbol.for("traces")`/`Symbol.for("claude.traced")` 标记；`_use` 的 `Q.trace` 有 8 个 builder，`A` 代理对 `trace` 特判 `Symbol.toPrimitive`；`mount("trace", ...)` @3356 | 元素检查/写入追踪 SDK：`trace.on(el)`、`shows/from/writes/with/onInspect/canvas`，配合宿主检查模式 | observed |
| 0.2.106 | （无 change，仅能力 + inert `midi`） | `midi` | `_use` 把 `midi` 列入无模块列表 `_e`@14488；`permissions.DoY0u_jr.js@3294` 包裹 `navigator.requestMIDIAccess` 先要 `midi` 设备许可；`_holder_data` `Nl` 设备映射 `["midi",["midi"]]`、`Pl` 含 `midi` | Web MIDI 设备能力：仅契约+权限门控，运行时代理到宿主/浏览器 API，无独立模块 | observed（权限路径）；change 无 |
| 0.2.108 | `session` | `session` | `session.WG9JM_LJ.js`：`mount("session", {open})`，返回 `{send, warm, onMessages, stop, undo}`（`undo`@3413），经 `cap:"session"` 的 `send/warm/watch/stop/undo/cancelCall` 与宿主通信，事件 `__frame_session_ev`，90 s ack 计时、70 s 超时；`_use` `Q.session={open:{builder:!0}}`；宿主侧 `ui` 发 `cap:"session"` 的 `tray` 方法；宿主测试分类 `wa` 把 `session` 标 `core` | artifact 驱动的会话通道：按 thread 打开，向 Claude 会话发消息/暖连接/停止/撤销，并订阅消息流；`ui.composer` 借它挂载 tray | observed |
| 0.2.108 | `ui-composer` | `session` | `ui.DcUpD514.js@4603`：`S=e.capabilities?.ui?.config?.composer===!0`；结尾 `k=m(E,D,async e=>e&&S||!!await O?.use("session")); return k.composer`（@~6200）；`_holder_data` 仅在 `sessionBox&&t` 时给 `ui.config={composer:true}`（@115110） | ui 能力的 composer 子功能（在 artifact 页面内嵌/挂载聊天 composer，走 `/artifact-tray` + `cap:"session"` tray）；与 `session` 能力同版，条件=ui.config.composer 或 `claude.use("session")` | observed（代码路径）；名字映射 inferred（全包无 `ui-composer` 字面量） |
| 0.2.109 | `mcp-held-export` | — | `mcp.CtRXenCX.js`：`b(e)` 把 `not_held` 映射为 `"shared"`（@2137）；调用带 `holds:!0,survivesPause:!0`（@13029）；`i.held=!0` 与 900 s 计时、`pagehide` 取消 held 调用；方法 `get_live_results`/`share_live_queries`/`unshare_live_queries`（@3071）；`saved(c)`/`check()` 复用缓存；ion `c432d56b4...js` 有 `heldExport`（远端导出保持状态）但字段名不同 | 与 MCP 工具调用"保持（held）/跨暂停存活"及 live 结果导出/共享语义相关（`not_held`→shared、`holds/survivesPause`、share/unshare live queries）。但包内**没有** `mcp-held-export` 字面量，无法证明该 change 直接控制哪条分支 | 部分 observed；精确开关作用 inferred/unknown |
| 0.2.110 | `comments-limit-codes` | — | `ion/.../frame-shell-header-Dndwkgea.js@156731` 定义 `vA(e){return jL(e,"comments-limit-codes")}`，@194959 `vA as I`、@~560 `vA as N6` 导出；代码里存在评论限额原因码：`frameLocalWorker.js@197050` 返回 `409` + `"reply_limit"`/`"thread_limit"`；`ion/frame-shell-broker@582441` 把 `thread_limit`/`reply_limit` 映射为提示文案；`frame-shell-chrome@682067` 的 `L8` 错误表含 `thread_limit`/`reply_limit`/`storage_limit` 等 | 评论接口在超限时返回结构化限额**错误码**（`thread_limit`/`reply_limit` 等），该 change 作为宿主侧开关；注入点由 `jL`（`runtime.changes` + `FRAME_RUNTIME_DISABLE`）控制 | observed（helper、原因码）；具体拒绝/展示分支 inferred |
| 0.2.111 | `push` | `push` | `push.B5N7EOpW.js`：`mount("push", {request, setTopic, nameTopics})`（@1151）；post `cap:"push"` 的 `setTopic`/`nameTopics`/`request`；`_holder_data` `Xl.push=false`、`_holder_user` `Xl.push=true`；宿主 `frame-shell-header@158444` `Zh(e)` 检查 `capabilities?.push` 存在且非 optional；`_holder_data` 顶部 `cap:"push"` 消息处理/`routes` 里出现 `push` 字样 | 宿主→frame 的最小推送/话题命名通道：artifact 注册 topic 名称、请求宿主推送，宿主侧以 `capabilities.push` 判定是否展示/启用 | observed |
| 0.2.114 | `scratch` | `scratch` | `scratch.DpwXWdLF.js`：IndexedDB `"frame-scratch"`（@2783）、store `"rows"`，密钥来自 `e.capabilities.server?.config`（@4936）经 `cap:"journals"` 的 `scratch` 方法 `{op:"open"}` 取 secret；HKDF-SHA256 派生 AES-GCM/HMAC 密钥；值加密 + key 签名（base64）；64 MiB 配额 `67108864`（@597，`quota_exceeded`@614）；30 天（2,592,000,000 ms）过期；key ≤1024 字符；支持 JSON/Blob/File 序列化（10 字节前缀）；`_holder_data@74794`、`ion/frame-shell-base@158800`、`ion/shared-12@455969` 都有宿主侧 `frame-scratch` 存储/清理实现（`shared-12` 在账号切换/登出时清空） | 会话级/托管加密 KV 暂存（配额 64 MiB，可存文件）；"scratch" 同时是能力与 change，宿主 shell 持有 secret，frame 侧只做加解密与本地 IDB 缓存；依赖 `server.config.key` 做密钥材料 | observed |

### 12.5.2 本区间新增的 10 条 inertChange

> `inertChanges` 无客户端代码消费者（4.3），因此除少数能在代码里找到对应实现/常量外，语义均为按名字与相邻 change/代码推断（inferred）。共同点：名字带 `-docs` 的几乎都是"文档/提示词文本变更"登记（doc-only），登记为 inert 表示不引入运行时行为开关。

| 版本 | inert | 对应代码/上下文（observed） | 语义解释（inferred，除注明外） |
| :--- | :--- | :--- | :--- |
| 0.2.101 | `device-public-link-docs` | 全树无字面量；同月附近设备能力（0.2.59）与 `_use` `_e` 无模块表 | 设备类能力（相机/麦克风/位置等）在公开/匿名链接下的文档说明更新（doc-only） |
| 0.2.101 | `private-captures-docs` | `_server_capture.DSdBb5yK.js` 存在（`__thumb/data.json`、`capabilities.server.config.documents=true`）；无 `private-captures` 字面量 | 关于"私有捕获/缩略快照"的文档更新（doc-only；与 server 捕获面相关） |
| 0.2.104 | `mcp-host-name-placeholder` | `mcp.CtRXenCX.js` 有宿主名常量 `u="Claude Data"`；无 `placeholder` 字面量 | MCP 宿主名称占位符文案/文档调整（doc-only） |
| 0.2.105 | `use-wait-docs` | `_use.Cz2VUvFH.js@4691` 报错 `"has no value until <cap> has loaded: await use(\"<cap>\") first."`；@11976 `Too many calls are waiting for <cap> to load (the limit is 16)`（队列上限 V=16）；`Se` 代理在能力未加载时用 `Promise` 排队 | 文档说明 `use(cap)` 的异步加载/等待与排队上限行为（doc-only） |
| 0.2.106 | `midi` | 见 5.1 `midi` 行（`requestMIDIAccess` 包裹、`Nl`/`Pl` 设备表）；同时出现在 capabilities 与 inertChanges | 与 0.2.59 六个设备能力同模式：新增设备能力 `midi` 的 inert 登记（无 change，行为由权限协议承载） |
| 0.2.107 | `db-read-snapshot-docs` | `db.BznODvS1.js` / `_server_computed` 有 `onSnapshot`/`snapshot` 机制；无 `read-snapshot` 字面量 | 文档说明 db 读取快照（read snapshot）语义（doc-only） |
| 0.2.109 | `downloads-press-save-budget-docs` | `downloads.D9AWD1BK.js@3078` `T=15e4,E=9e5,D=3e4`；@5765 `stepsLeft=E/D`、`setInterval(...,D)` 轮询，ack 时重置 `stepsLeft=E/D`；超时错误 `"no reply - saves are unavailable here"`（@5767）；post 带 `activation:"userActivation" in MessageEvent.prototype`；`downloads-save-on-press` change 首见 0.2.99 | 文档说明"用户手势触发保存（press-save）"的等待预算：初始 5 步 × 30 s = 150 s，ack 后重置（`E/D`），上限 `T/E=900 s`；doc-only（代码常量已存在） |
| 0.2.112 | `server-document-users-diff-docs` | `server` 模块及 `_server_lazy@33604` 有版本 diff（`too many differences to compare`）；`users` 字段见于 `_server_lazy@132465`（`users:n.people`）；无该短语字面量 | 文档说明 server 文档的用户/差异（users/diff）行为（doc-only） |
| 0.2.113 | `server-sql-query-key-docs` | `_server_computed.C-KCMyCJ.js@11415` 缓存键以 `\0@{"sql":` 开头并 `JSON.parse(e.slice(2))` 取 `{of,where}`；`server` 模块 `sql` 关键词 24 处 | 文档说明 server SQL 查询缓存键（query key）语义（doc-only；代码中确有以 SQL 为前缀的缓存键） |
| 0.2.113 | `session-undo-docs` | `session.WG9JM_LJ.js@3413-3426` 公开 `undo` 方法并 `v("undo", [e])` 发往 `cap:"session"`；`_server_undo` 是 server 侧撤销块 | 文档说明 `session.undo()`（撤销会话中上一步/消息）的语义（doc-only；代码中 `undo` 已存在） |

### 12.5.3 对任务描述里两个名字的更正（observed）

- `user-avatar-photos`：首见 **0.2.38**（不在 0.2.99→0.2.114）；`speech-speak-desktop`：首见 **0.2.82**。二者在 0.2.99 基线 `inertChanges` 中已存在，不属本轮新增。

---

## 12.6 `types/*.artifact.json` 的 `"contract": "0.2.47"` 与主契约的关系

### 12.6.1 观测到的 JSON（observed）

| 文件 | 大小 / asar `data_offset` | 行 6 | 其它要点 |
| :--- | :--- | :--- | :--- |
| `app/resources/frame/types/design.artifact.json` | 1,502 B / `116386278` | `"contract": "0.2.47",`（字节偏移 270） | `schemaVersion:1`、`key:"design"`、`icon:"Palette"`、`tint:"violet"`、`artifact.prod.slug="bcd2878f-a88d-4094-a616-8e39d8a5fd8a"`；capabilities: downloads/artifact/comments/room/db/assets/user/paste/flags（16 个 flag key） |
| `app/resources/frame/types/slides.artifact.json` | 1,686 B / `129609570` | `"contract": "0.2.47",`（字节偏移 190） | `key:"slides"`、`icon:"Slides"`、`tint:"yellow"`、`artifact.prod.slug="3e9dc3d6-8a10-4143-ac0b-5af4f2b03a61"`；capabilities 同 design 另加 `mcp.servers=["Google Drive"]` |

- `types/design/SKILL.md`、`types/slides/SKILL.md` 也提到 `0.2.47`；`shell/shell-manifest.json:1266` 的 `runtime.contracts` 是 147 版全清单（与 contracts 目录逐一相等），所以 `0.2.47` 的其余命中只是"清单里的一项"。

### 12.6.2 契约 `0.2.47` 是什么（observed）

- `runtime/contracts/0.2.47/index.json`（2,526 B / asar `data_offset=116140467`，117 行）：**14 caps / 64 changes / 27 inert / `claude:true` / `core:["permissions"]`**。
- 相对 0.2.46 只多一条 change：`artifact-publish-preconditions`（0.2.47 首见）；caps 与 inert 无变化。
- 它的 14 个能力：`artifact, assets, comments, db, downloads, embed, endpoints, mcp, network, permissions, room, sample, self, user`。
- 它是 147 个版本中的普通一员：没有独立文件、没有代码特判（`0.2.47` 字面量只出现在数据文件与版本清单数组 `_use@14597` / `shell-manifest` 中）。

### 12.6.3 代码里 contract 字段如何被使用（observed）

- `frameLocalWorker.js@473524`：emulator 的 typed-artifact 启动把 type JSON 的 contract 原样传为命令行参数：`["contract",[e.type.contract]]`（同一个 flags 里还有 `caps-from-meta=true`、`typeFiles=...`）。`Ad`（@180534）随后 `let p=ur(Cd(e.flags,"contract"))`。
- `ur`（@39448）：`latest`/未指定 → 取最新铸造版；否则要求版本号已铸造（`contract ${e} is not minted under ...`）。
- `dr(e)`（@39681）= `lr(e).changes ?? []`，`fr(e)`（@39731）= `lr(e).capabilities ?? []`；artifact 状态里 `m={contract:e.contract, changes:dr(e.contract), ...}`（@140380），即**该 artifact 的 changes 集合由它引用的契约版本决定**。
- `zs`（@107102）：对 `artifact`/`self` 两个拼写统一时用 `fr(t).includes("artifact")` 决定规范名（0.2.47 的 caps 含 `artifact`，所以规范名为 `artifact`）。
- 生成虚拟模块（`si/ci` @48167/@48325）：`import use from "..."; export default (n,o)=>use(n,{contract:"<ver>",...o})` / `at("<name>",{contract:"<ver>"})`；`_use.Cz2VUvFH.js@17469 se(e,t)` 校验 `t.contract`（`There is no contract version`，允许已知 147 版或大于 0.2.114 的未来版）。这就是 `{contract}` 选项在 SDK 层的含义：把能力句柄钉在指定契约版本。
- 宿主/运行时按版本阈值的行为：`_holder_data` 的 `Al(contract,"0.1.11")`（core permissions）、`Al(contract,"0.1.14")`（user 配置）、`Al(contract,"0.2.43")`（mcp artifactServers）；宿主 `frame-shell-DQABHh27` 镜像 `["permissions","0.1.11"]` 与 `"0.1.14"`。
- 宿主 preamble 的 `contract` 字段注入有版本门槛：`frameLocalWorker@59899 ga(e,t)` 只在 `ar(t)`（`t >= "0.3.0"`）时才往 `__FRAME_PREAMBLE` 塞 `"contract"`；当前 0.2.x 契约不注 `contract`，靠 `changes` 数组。

### 12.6.4 结论与一处"看似矛盾"的澄清（observed + derived）

- **结论**：`"contract": "0.2.47"` 是**引用一个已铸造的契约版本号**（数据 pin），不是特殊常量、也不携带内联规则；它决定该类型 artifact 运行的 `changes` 集合（0.2.47 的 64 条）与 `artifact`/`self` 规范名，并保证版本号能通过 `ur` 的"已铸造"校验。
- 表面矛盾：design 声明了 `paste`（0.2.81 才有的能力）与 `comments.customAnchors`（相关 change `comments-custom-anchors` 0.2.50 首见），都不在 0.2.47 的 caps/changes 里。核查：能力声明校验 `Na`（@76520）用的是**调用方/查看器**的 `callerCaps`（`ka(n.version,t)`，`callerCaps:c?.contract??null` @Ad 头部），不是 type 自己的 0.2.47；而 `comments.customAnchors` 的运行时门控是 `g=f?.customAnchors===!0 && e.flags.has(de)`（`comments.2w2TXaWu.js@10900`、@25400），不走 change。因此 type 的 `contract` 目前主要管 change 基线/拼写，不构成对 paste/customAnchors 的拒绝。
- 未证实：生产宿主（非 emulator）是否也把 type.contract 原样用作 typed artifact 的有效契约；包内只观测到 emulator 的 `Ad`/`d8` 路径显式传递它，宿主侧 `Kl(e)` 读 `e.runtime?.contract ?? e.contract` 说明它确实会进入 preamble 构造。→ 生产数据面是否与 emulator 完全一致 **unknown**。

---

## 12.7 Unknown / 未查到

1. `inertChanges` 的消费者：客户端 JS 0 命中（除 contracts 的 146 个 index.json）；用途应为铸造/文档/提示词侧元数据（inferred），服务端怎么用查不到（unknown）。
2. `mcp-held-export`：全包无此字面量；mcp 模块确有 `not_held`→`"shared"`、`holds:!0,survivesPause:!0`、`held` 计时、`get_live_results/share_live_queries` 等"保持/共享"机制，但 change 名与哪条分支对应无法直接证明（unknown/inferred）。
3. `comments-limit-codes`：只找到默认导出定义与跨 chunk 导出别名（`vA as I` / `vA as N6`）；真实调用点在压缩别名里未逐个还原；相关原因码 `thread_limit`/`reply_limit` 在 emulator 与 host broker 中可证（observed），change 开关后的确切行为 inferred。
4. `ui-composer`：无字面量；由 `ui` 模块 `.composer` + `ui.config.composer` + 与 `session` 同版（0.2.108）+ `/artifact-tray` 端口推断（inferred）。
5. `device-public-link-docs`、`private-captures-docs`、`mcp-host-name-placeholder`、`db-read-snapshot-docs`、`server-document-users-diff-docs`：无代码字面量，按命名与相邻模块/change 推定为 doc-only（inferred）。
6. `use-wait-docs`：`use()` 的加载等待/排队上限（16）在代码中可证；该 inert 是否专指这一行为属推断。
7. 生产宿主是否把 `types/*.artifact.json` 的 `0.2.47` 当作 typed artifact 生效契约（emulator 已证实传递；生产本地服务未在包内找到对应读取代码）→ unknown。

---

## 12.8 证据索引

| ID | 类型 | 位置（解包路径 + 偏移/行；asar `data_offset` 可复算） | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E1 | observed | `app/resources/frame/runtime/contracts/` 147 目录、每目录仅 `index.json`；合计 363,602 B | 版本数/体量 |
| E2 | observed | `app.asar:resources/frame/runtime/contracts/0.2.114/index.json`（5,325 B，`data_offset=116062094`，235 行；`"claude": true` L146、`"core": [` L147、`"inertChanges": [` L150） | 终版 34/106/83 与字段 |
| E3 | observed | `.../0.2.99/index.json`（4,793 B，`data_offset=116328243`，209 行） | 基线 27/97/73 |
| E4 | observed/derived | `contracts/*/index.json` 逐版差集（analyze2.py 输出） | 2.2–2.6 全量时间线；唯一删除 `notifications`@0.2.37 |
| E5 | observed | `.../0.1.10/index.json`（无 core/claude）vs `0.1.11/index.json`（`"core": [` L16）vs `0.2.0/index.json`（`"claude": true` L42） | core@0.1.11、claude@0.2.0 |
| E6 | observed | `.../0.2.47/index.json`（2,526 B，`data_offset=116140467`，117 行） | 0.2.47 = 14/64/27；仅比 0.2.46 多 `artifact-publish-preconditions` |
| E7 | observed | `app/resources/frame/types/design.artifact.json`（1,502 B，`contract`@byte270，L6）；`slides.artifact.json`（1,686 B，byte190，L6） | `contract: "0.2.47"` 是 JSON 数据引用 |
| E8 | observed | `app/.vite/build/frame-local-worker/frameLocalWorker.js@473524`（`["contract",[e.type.contract]]`）、`@180534`(`Ad`)、`@39448`(`ur`)、`@39681`(`dr`)、`@39731`(`fr`)、`@140380`(`changes:dr(e.contract)`) | type.contract → 契约解析 → changes 集合 |
| E9 | observed | 同上 `@107102 zs`、`@76117 ka`、`@76520 Na`、`@74935 wa` | 能力声明校验用 callerCaps；核心分类表 |
| E10 | observed | 同上 `@38887–@39780`（`nr/rr/ir/sr/cr/lr/ur/dr/fr`）、`@59899 ga` | 契约版本读取/枚举；preamble 仅 ≥0.3.0 注 `contract` |
| E11 | observed | 同上 `@48167 si`、`@48325 ci` | `use(cap,{contract})`/`at(cap,{contract})` 生成，contract 选项语义 |
| E12 | observed | `app/resources/frame/runtime/_runtime/_use.Cz2VUvFH.js`：`ne`@14152、`_e`@14488、`Re`@14568、`Ne`@14582、`z`(147 版)@14597、`Z`@15919、`Q`@15939、`Be`@17164、`se`@17469（报错@17655）、`journal`@17821、`__FRAME_PREAMBLE.capabilities`@17189、队列报错@11976、加载报错@4691 | 能力/SDK/契约校验与 preamble 门控 |
| E13 | observed | `_runtime/_holder_data.CPKKLeCP.js`：`FRAME_RUNTIME_DISABLE`@109460、`Tl=[["permissions","0.1.11"]]`@110312、`Gl`@112624、`t==="server"`@112791、`r.ui` composer@115110、`ql`@115287、`Jl`@115340、`Kl`@115199、`$l`@116188、`changes:v.filter`@116515、`.session&&{ui:!0}`@116705、`Xl`@115552、`frame-scratch` 宿主存储@74794、`user-can`@107931 | preamble 装配、core 阈值、ui/session/scratch 宿主语义 |
| E14 | observed | `_runtime/_holder_user.DAIroICt.js@393`（`FRAME_RUNTIME_DISABLE`+`changes.includes`）、`@582 user-profile-access`、`@1704 access:n(e,r)`、`@270 push:!0` | user-profile-access 门控；push/session 可用集 |
| E15 | observed | `_runtime/db.BznODvS1.js@6509` `changes.has("db-path-call-site")` | change 集 `.has()` 消费实例 |
| E16 | observed | `_runtime/permissions.DoY0u_jr.js@4061 b="capability-imports"`、`@4821 changes.has(b)`、`@3294 requestMIDIAccess` | change 门控实例；midi 权限路径 |
| E17 | observed | `ion/assets/v1/frame-shell-header-Dndwkgea.js@156426 jL`、`@156636 PO`、`@156685 Y_`、`@156731 vA`、`@156759 comments-limit-codes`、`@158444 capabilities?.push`、`@161173 user-profile-access`、`@194959 vA as I`、`@123689 db-realtime 延迟表` | 宿主 change 门控模式与已用名字；push 存在性检查 |
| E18 | observed | `ion/assets/v1/frame-shell-DQABHh27.js@10484 user-can`、`@12018 CB=FRAME_RUNTIME_DISABLE`、`@12858 ["permissions","0.1.11"]`、`@13397 "0.1.14"` | 宿主侧 change 门控与 core 阈值镜像 |
| E19 | observed | `_runtime/manifest.ac13cc90c1eb3070.json`（2,055 B，`data_offset=111639031`）；`runtime.hash.json`（2,912 B） | 新能力模块映射（server/ui/trace/session/push/scratch，无 midi） |
| E20 | observed | `_runtime/ui.DcUpD514.js@18816 j=["share","comment","people"]`、`@4603 ui.config.composer`、`@~6200 k=m(...,await O?.use("session"))`、`@22481 mount("ui")`；`ion/assets/v1/c733ae4f8-Cx_OyT3h.js@~` `/artifact-tray` 路径 | ui 能力面与 composer/session 关系 |
| E21 | observed | `_runtime/session.WG9JM_LJ.js@3413/3426 undo`、`mount("session")` 在文件尾 | session 方法面（send/warm/onMessages/stop/undo） |
| E22 | observed | `_runtime/push.B5N7EOpW.js@1151 mount("push")`；`_runtime/trace.DZ52jvak.js@684 data-inspecting`、`@3356 mount("trace")` | push/trace 方法面 |
| E23 | observed | `_runtime/scratch.DpwXWdLF.js@597 67108864`、`@614 quota_exceeded`、`@2783 frame-scratch`、`@4936 capabilities.server?.config`；`ion/assets/v1/frame-shell-base-DBKg5ENH.js@158800 frame-scratch`；`ion/assets/v1/shared-12-Djs6IjgU.js@455969` | scratch 配额/加密/宿主 secret 与清理 |
| E24 | observed | `_runtime/mcp.CtRXenCX.js@2137 not_held`、`@3071 get_live_results`、`@13029 holds:!0,survivesPause:!0` | mcp-held-export 的相邻"held/share"机制 |
| E25 | observed | `_transforms.Cjpzvcp6.js@249432` / `_transforms.B5larrWZ.js@72494` / `kernel.DdVKs7TV.js Ut` / `kernel-journal-top` `new Set(e.changes??[])` | changes 包装为 Set |
| E26 | observed | `kernel-journal.Dl5MPIj1.js@1280 Symbol.for("early")`、`@23910 Object.defineProperty(e,"use")`、`@23993 $.has("server")`、`@23574 window "claude"` | claude 桥与 `claude: true` 对应实现 |
| E27 | observed | `kernel-journal-top.CI1WHNkX.js` `changes:new Set(t.changes)`；`_holder_data` `FRAME_RUNTIME_DISABLE` | 宿主/内核级 Set 与 kill-switch |
| E28 | observed | `_runtime/downloads.D9AWD1BK.js@3078 T=15e4...D=3e4`、`@5765 stepsLeft=E/D`、`@5903 holds/survivesPause` | `downloads-press-save-budget-docs` 对应 5×30s 预算与 press 手势 |
| E29 | observed | `_runtime/_server_computed.C-KCMyCJ.js@11415` SQL 缓存键 `\0@{"sql":`；`_server_lazy.D1qTYXRE.js@33604` diff 上限报错；`_server_capture.DSdBb5yK.js` 尾 `capabilities.server.config.documents=true` | server-sql-query-key/server-document-users-diff/private-captures 的相邻代码面 |
| E30 | observed | `frameLocalWorker.js@197050` `409 "reply_limit"/"thread_limit"`；`ion/assets/v1/frame-shell-broker-5gZhFqSD.js@582441` 限额文案映射；`frame-shell-chrome-BT2QnXMJ.js@682067` 错误码表 | comments-limit-codes 的相邻原因码 |
| E31 | observed | `permissions.DoY0u_jr.js@3294` 包裹 `requestMIDIAccess`；`_holder_data Nl/Pl` 设备映射含 `midi`；`_use _e` 含 `midi`；manifest 无 midi | midi 能力语义（仅权限/宿主） |
| E32 | observed | `shell/shell-manifest.json` `runtime.contracts` 147 项（L~1266 起含 0.2.47）；`runtime/hash.json` capabilities 27 条 | shell 清单/随包模块一致性 |
| E33 | derived | 全树扫描 `scan_names.py`（7,610 文件）与 `inertChanges` 全树 grep（非 contracts 0 命中） | 名字消费清单与 inert 无消费者 |
| E34 | derived | `contracts` 首见表与差集（2.3–2.6），`user-avatar-photos`@0.2.38、`speech-speak-desktop`@0.2.82 | 全量首见；对任务示例的更正 |

---

<p align="center"><a href="11-frame运行时与内核.md">← 第十一篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="13-artifact类型外壳与启动占位.md">第十三篇 →</a></p>
