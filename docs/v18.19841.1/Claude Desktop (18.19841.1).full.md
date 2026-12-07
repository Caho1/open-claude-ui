# Claude Desktop 18.19841.1 · 增量技术文档库（合并阅读版）

> 本文件由本卷 6 篇按功能点顺序合并生成，供离线全文档阅读；分篇导航见 [README.md](README.md)。

> 载体：`app.asar` 112,753,888 B / SHA-256 `fb3c229492743c4585f8320af8acd36424f50d85ab5b6035d79acbb6f10394c9`；`ion-dist.asar` 224,430,253 B / SHA-256 `d09506eb9b0211d5e6b22011d37702f29312d7e93cbf40264ebd913aa4139fe2`。Electron `45.4.1` / Chromium `156.0.8078.100`。

> 基线：[docs/v5.11492.5](../v5.11492.5/README.md)（历史基线，字节已被升级覆盖，对比口径见 6.3）。

---

---

---
title: 版本边界与构建指纹
part: 1
category: 架构
domain: 宿主与运行时
---

<p align="center"><a href="README.md">📚 本卷索引</a> · <b>第一篇</b> · <a href="02-令牌收缩与涂料模型.md">第二篇 →</a></p>

# 第一篇：版本边界与构建指纹

> **技术领域与英文指代**：构建指纹（build fingerprint）、版本基（`versionBase`）、载体摘要（carrier digest）、渲染层资产（renderer assets）、三层分层（three-layer split）。

---

## 1.1 身份与指纹

| 事实 | 值 | 证据 |
| :--- | :--- | :--- |
| 短版本号 | `18.19841.1` | `Contents/Info.plist` `CFBundleShortVersionString` |
| 构建版本号 | `18.19841.1` | 同上 `CFBundleVersion` |
| 包名 / 版本 | `@ant/desktop` / `18.19841.1` | `app.asar:package.json` |
| `versionBase` | `{ major: 18, commit: e39988533c099a52f02cf83550ac92a3e16125b0, depth: 247126 }` | 同上 |
| Electron | `45.4.1` | `Electron Framework` 二进制字符串 |
| Chromium | `156.0.8078.100` | 同上 |
| `app.asar` | 112,753,888 B · `fb3c229492743c4585f8320af8acd36424f50d85ab5b6035d79acbb6f10394c9` | `Contents/Resources/app.asar` |
| `ion-dist.asar` | 224,430,253 B · `d09506eb9b0211d5e6b22011d37702f29312d7e93cbf40264ebd913aa4139fe2` | 同上 |

> **与 v5 的差异**：`package.json` 新增 `versionBase` 字段——把"大版本号 / 提交 / 提交深度"写进包描述，而不再只靠渲染层里的构建戳字符串。v5 的构建戳在 `.vite/build/mainWindow.js`，v18 的 `mainWindow.js` 已不含 `commitHash` 字段，改由 `versionBase` 承担。

---

## 1.2 三层载体与体积变化

| 层 | v5.11492.5 | v18.19841.1 | 变化 |
| :--- | :--- | :--- | :--- |
| `app.asar` | 88.8 MB | **112.8 MB** | +24.0 MB（+27%） |
| `ion-dist.asar` | 208.0 MB | **224.4 MB** | +16.4 MB（+7.9%） |
| `.vite`（主进程 + 本地窗口） | 44 MB | **49 MB** | +5 MB |
| `resources/frame` | 28 MB | **32 MB** | +4 MB |
| `compile-cache` | 3 个 `.jsc` | **18 MB / 6 项** | 预编译缓存大幅增加 |
| `resources/github-mcp` | 23 MB | 23 MB | 不变 |
| `resources/office365-mcp` | 15 MB | 15 MB | 不变 |

**目录结构未变**：`.vite/{build,renderer}`、`resources/{frame,artifact-libs,bundled-skills,github-mcp,office365-mcp,quick-actions,i18n}` 与 v5 一致。

> **`compile-cache` 值得注意**：v5 只有 3 个 `.jsc`（V8 字节码缓存），v18 变成 18 MB、含 `launch-chunks/` 子目录。这是"启动路径预编译"的扩容，与冷启动优化相关（推断，未取得调用点）。

---

## 1.3 渲染层资产增长

| 指标 | v5 | v18 | 变化 |
| :--- | ---: | ---: | ---: |
| `ion-dist.asar:assets/v1` 文件数 | 5,255 | **7,564** | **+2,309（+44%）** |
| `app.asar:.vite/build` 文件数 | 643 | **889** | +246 |
| 8 个本地渲染窗口 | 8 | 8 | 不变 |

本地窗口的文件数（v18）：

| 窗口 | 文件数 |
| :--- | ---: |
| `config_template_window` | 16 |
| `find_in_page` | 16 |
| `main_window` | 14 |
| `about_window` | 11 |
| `buddy_window` | 10 |
| `quick_window` | 9 |
| `file_viewer` | 6 |
| `local_exec_consent` | 2 |

> 资产 +44% 而 `ion-dist.asar` 只 +7.9%，说明**新增的是小文件**（代码分片、样式、图标），不是大二进制。

---

## 1.4 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E1-1 | 观测 | `Contents/Info.plist` | 版本 18.19841.1 |
| E1-2 | 观测 | `app.asar:package.json`（含 `versionBase`） | 包名、版本、提交、深度 |
| E1-3 | 观测 | `Electron Framework` 二进制字符串 | Electron 45.4.1 / Chrome 156.0.8078.100 |
| E1-4 | 观测 | `shasum -a 256` 两个 asar | 载体摘要 |
| E1-5 | 观测 | `du -sh` 各目录 | 三层体积 |
| E1-6 | 观测 | `ls assets/v1 \| wc -l` | 7,564 个资产 |
| E1-7 | 观测 | `.vite/build` 计数 / `.vite/renderer/*/` 计数 | 889 与 8 个窗口的文件分布 |

<p align="center"><a href="README.md">📚 本卷索引</a> · <b>第一篇</b> · <a href="02-令牌收缩与涂料模型.md">第二篇 →</a></p>


---

---
title: 令牌收缩与新的"涂料"模型
part: 2
category: 设计令牌
domain: 视觉系统
---

<p align="center"><a href="01-版本边界与构建指纹.md">← 第一篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="03-frame契约与call能力.md">第三篇 →</a></p>

# 第二篇：令牌收缩与新的"涂料"模型

> **技术领域与英文指代**：令牌密度（token density）、双段值（two-part value：颜色 + 位置）、底色层（ground）、涂料层（fill）、保留分割线（keeps line）、涂层混合（`color-mix`）。

---

## 2.1 令牌总数下降，样式表变大

| 指标 | v5.11492.5 | v18.19841.1 | 变化 |
| :--- | ---: | ---: | ---: |
| 主窗口样式表（`MainWindowPage-*.css`） | 251,161 B / **934** 令牌 | **338,641 B / 868** 令牌 | 体积 **+35%**，令牌 **−66** |
| `ion-dist` 主样式表（`c6a992d55-*.css`） | 1,903,926 B / **1,080** 令牌 | **2,240,714 B / 1,002** 令牌 | 体积 **+18%**，令牌 **−78** |
| `--cds-theme-api` | `1` | **`1`** | 未变 |

> **这不是"减法"**：样式表变大、令牌变少，说明**令牌被合并复用**，而组件级样式（Tailwind 工具类）在增长。
>
> **口径说明**：v5 的数字取自 [`docs/v5.11492.5/02`](../v5.11492.5/02-CDS设计令牌总谱.md) 的实测记录；v5 的字节已不在磁盘上（应用原地升级），因此这是"记录值 vs 实测值"的对比，不是同口径重测。

---

## 2.2 新的 `--mix` 双段值

v18 新增 10 个 `--cds-*-mix` 令牌，它们的值是**"颜色 + 位置"两段**，而不是单一颜色：

```css
--cds-alpha-2--mix:          var(--cds-neutral-900) 10%;
--cds-bg-neutral--mix:       var(--cds-neutral-900) 5%;
--cds-fill-card--mix:        var(--cds-wash-ink) 3%;
--cds-bg-accent--mix:        …（同构）
--cds-bg-danger--mix / --cds-bg-success--mix / --cds-bg-warning--mix
--cds-fill-ghost-hover--mix / --cds-fill-ghost-selected--mix
--cds-banner-tint-danger--mix
```

| 观察 | 含义 |
| :--- | :--- |
| 值是 `颜色 百分比%` | 这是**渐变色标（colour stop）**语法，不是颜色本身 |
| 命名 `--{原令牌}--mix` | 与同名纯色令牌一一对应：`--cds-bg-neutral` 是纯色，`--cds-bg-neutral--mix` 是"同色 5% 的涂料段" |
| 双连字符分隔 | 明确标出"这是派生段，不是新颜色" |

> **为什么需要两段值**：把"一个颜色的 5% 覆盖层"表达成**可以直接塞进 `background-image` 的一段**，就不必在每个组件里写 `linear-gradient(color-mix(...))`。**令牌从"颜色"升级为"可拼接的涂料段"**。

---

## 2.3 `--cds-ground-*` 与 `ground-fill-*` 工具类

v18 新增 **6 个** `--cds-ground-*` 令牌，配 7 个工具类：

```css
/* 6 个令牌 */
--cds-ground            /* 元素所在的"地面"色（由 .bg-* 工具类写入） */
--cds-ground-fill       /* 可选的涂料段（默认 transparent 0%） */
--cds-ground-fill-keeps-line   /* 涂料是否保留分割线 */
--cds-ground-line       /* 分割线颜色 */
--cds-ground-line-kept  /* 合成值：<是否保留> <线色> */
--cds-ground-next       /* 下一行/下一个"地面"（用于 sticky、选中行） */

/* 7 个工具类 */
.ground-fill-none / -neutral / -surface / -accent / -danger / -success / -warning
```

### 地面色由 `bg-*` 工具类写入

```css
:where(.bg-surface-0){ --cds-ground: var(--cds-surface-0); --cds-ground-line: var(--cds-surface-0); }
:where(.bg-page){ --cds-ground: initial; --cds-ground-line: initial; }
```

**任何用了 `bg-surface-N` 的元素，同时就把自己的"地面"声明出来了**——子元素与相邻元素据此决定涂料与分割线。

### 涂料工具类只写两件事

```css
.ground-fill-accent{
  --cds-ground-fill: var(--cds-bg-accent--mix);
  --cds-ground-fill-keeps-line: var(--cds-ground-keeps-line);
}
.ground-fill-none{
  --cds-ground-fill: transparent 0%;
  --cds-ground-fill-keeps-line: var(--cds-ground-keeps-line);
}
```

### 分割线的合成

```css
.ground-next, tr:is([data-selected=true],[data-active=true]) > .ground-next-cell:not(.sticky) {
  --cds-ground: var(--cds-ground-next, var(--cds-page-bg));
  --cds-scroll-fade-strip-color: var(--cds-ground-next, var(--cds-page-bg));
  --cds-ground-line: var(--cds-ground-line-kept, var(--cds-ground-next, var(--cds-page-bg)));
}
/* 合成：<是否保留> <线色> —— 两段值直接作为 background/border 的简写 */
--cds-ground-line-kept: var(--cds-ground-fill-keeps-line) var(--cds-ground-line, var(--cds-page-bg));
```

| 机制 | 解决什么 |
| :--- | :--- |
| `--cds-ground` 由 `bg-*` 写入 | 组件不必知道"我在什么底色上"——底色自己声明 |
| `--cds-ground-fill` 是涂料段 | 覆盖层可叠加、可关闭（`ground-fill-none`） |
| `--cds-ground-line-kept` 是**两段合成值** | 把"是否保留发丝线 + 线色"打包成一个值，用一处声明同时控制视觉与分割 |
| `--cds-ground-next` | 选中行/sticky 行可以用"下一层地面"，避免与容器底色打架 |

> **这是 v18 最有分量的设计系统变化**：从"每个组件自己写背景 + 边框"，变成**声明式的地面/涂料/分割线三层**。v5 里靠 `--cds-page-bg` 重定向（第十一篇 11.2 提到过）解决同类问题，v18 把它正规化成一套令牌。

---

## 2.4 `--cds-wash-ink`

```css
--cds-wash-ink: var(--cds-neutral-900);
```

一个单独的"墨色水洗"基色，被 `--cds-fill-card--mix`（`var(--cds-wash-ink) 3%`）等引用。

> **作用**：把"卡片上那层极淡的墨"抽成独立令牌，换主题时只改一处。命名用 `wash` 而不是 `alpha`，是为了与 `--cds-alpha-*`（整层不透明度）区分——**`alpha` 是整层透明，`wash` 是水洗涂料**。

---

## 2.5 官方规范文档增长

| 文档 | v5 | v18 | 变化 |
| :--- | ---: | ---: | ---: |
| `# CDS tokens — vanilla` | 23,443 字符 / 288 行 | **26,372 字符 / 294 行** | **+2,929 字符** |
| `# Imagine — Visual Creation Suite` | 10,702 字符 | **不存在** | 见第四篇 |

生成戳不变：

```
<!-- @generated by apps/cds-docs/scripts/gen-cds-skill.mjs from
     packages/cds/{CLAUDE.md,docs/**}. … -->
```

标题与 Rules 段结构不变（`## Rules` / `## CDS principles` / `## The layer model` …），增长集中在正文细则。

---

## 2.6 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E2-1 | 观测 | `.vite/renderer/main_window/assets/MainWindowPage-Bw1opVyC.css` | 338,641 B / 868 令牌 |
| E2-2 | 观测 | `ion-dist.asar:assets/v1/c6a992d55-zG31He7P.css` | 2,240,714 B / 1,002 令牌 / `--cds-theme-api:1` |
| E2-3 | 观测 | 同上，10 个 `--cds-*-mix` 定义 | 双段值（颜色 + 位置） |
| E2-4 | 观测 | 同上，6 个 `--cds-ground-*` + 7 个 `.ground-fill-*` | 地面/涂料/分割线三层 |
| E2-5 | 观测 | 同上，`--cds-ground-line-kept` 合成规则 | 两段合成值 |
| E2-6 | 观测 | 同上，`--cds-wash-ink` | 水洗墨基色 |
| E2-7 | 观测 | `cde7c3a92-BSbvRWuu.js` 内规范文档 | 26,372 字符 / 294 行，生成戳不变 |

<p align="center"><a href="01-版本边界与构建指纹.md">← 第一篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="03-frame契约与call能力.md">第三篇 →</a></p>


---

---
title: frame 契约与新的 call 能力
part: 3
category: 运行时
domain: Artifact 平台
---

<p align="center"><a href="02-令牌收缩与涂料模型.md">← 第二篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="04-本地工具链演进.md">第四篇 →</a></p>

# 第三篇：frame 契约与新的 `call` 能力

> **技术领域与英文指代**：契约版本（contract version）、能力（capability）、惰性变更（inert change）、随包模块（shipped module）、语音通话（`call`）。

---

## 3.1 契约版本 0.2.96 → 0.2.99

| 指标 | v5.11492.5 | v18.19841.1 | 变化 |
| :--- | ---: | ---: | ---: |
| 契约版本数 | 129 | **132** | +3 |
| 最新版本 | `0.2.96` | **`0.2.99`** | `0.2.97` / `0.2.98` / `0.2.99` |
| 最新能力数 | 26 | **27** | +1 |
| `changes` 条数 | 93 | **97** | +4 |
| `inertChanges` 条数 | 65 | **73** | +8 |
| 随包模块（`runtime.hash.json`） | 20 | **21** | +1 |

> **`inertChanges` 增长快于 `changes`**（+8 vs +4）：契约仍在"先登记、后生效"，新能力的铺开受惰性列表控制。这与 v5 第五篇记录的机制一致。

---

## 3.2 新增能力 `call`

`call` 在 **`0.2.97`** 引入（即三个新版本中的第一个）：

| 版本 | 新增能力 |
| :--- | :--- |
| `0.2.90` | `desktop` |
| `0.2.97` | **`call`** |
| `0.2.98` / `0.2.99` | （无新增能力，只有 change） |

v18 的 27 个能力全表：

```
artifact · assets · call · camera · comments · db · desktop · dictation ·
downloads · embed · endpoints · files · geolocation · mcp · microphone ·
motion · network · paste · permissions · reads · room · sample ·
screenshare · self · speech · tts · user
```

`runtime.hash.json` 里的 21 个模块同样包含 `call`（对应 `call.*.js`），说明它**不只是契约登记，而是已随包实现**。

> **`call` 的语义未在本轮取得**：没有拆 `call.*.js` 的 `mount()/wrap()` 方法表，也没有在提示词/文档里找到对应说明。按命名与相邻能力（`microphone` / `screenshare` / `speech` / `tts` / `room`）推断与**实时语音/视频会话**相关——**这是推断，不是观测**。

---

## 3.3 模块与 inert 变化

| 项 | 观测 |
| :--- | :--- |
| `resources/frame/runtime/_runtime/` | 与 v5 同构：`kernel` + `kernel-0.1.x` 双内核仍在 |
| 新增模块 | `call` |
| 能力首见时间线 | 只有 `call` 是新条目，其余 26 个的首见版本与 v5 完全一致 |

首见时间线（与 v5 对比，**只有最后一行是新的**）：

| 版本 | 能力 |
| :--- | :--- |
| 0.1.0 | `mcp` |
| 0.1.5 → 0.1.28 | `self` `downloads` `permissions` `user` `db` `comments` `sample` `assets` `room` |
| 0.2.0 → 0.2.5 | `artifact` `embed` |
| 0.2.21 → 0.2.36 | `network` `notifications` `endpoints` |
| 0.2.54 | `files` |
| 0.2.59 | `camera` `geolocation` `microphone` `motion` `screenshare` `speech` |
| 0.2.68 / 0.2.70 / 0.2.81 / 0.2.84 / 0.2.90 | `reads` `dictation` `paste` `tts` `desktop` |
| **0.2.97** | **`call`** |

> `notifications` 仍不在最终能力表里（v5 第五篇已记录它被移除），v18 未恢复。

---

## 3.4 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E3-1 | 观测 | `app.asar:resources/frame/runtime/contracts/` 目录计数 | 132 个版本，末版 `0.2.99` |
| E3-2 | 观测 | `contracts/0.2.99/index.json` | 27 个能力 / 97 changes / 73 inert |
| E3-3 | 观测 | 逐版本 `capabilities` 差集 | `call` 首见于 `0.2.97` |
| E3-4 | 观测 | `resources/frame/runtime/runtime.hash.json` | 21 个模块，含 `call` |
| E3-5 | 观测 | `resources/frame/runtime/_runtime/` 文件清单 | 双内核仍在 |

<p align="center"><a href="02-令牌收缩与涂料模型.md">← 第二篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="04-本地工具链演进.md">第四篇 →</a></p>


---

---
title: 本地工具链的演进
part: 4
category: 本地工具
domain: 工具与运行时
---

<p align="center"><a href="03-frame契约与call能力.md">← 第三篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="05-系统提示词.md">第五篇 →</a></p>

# 第四篇：本地工具链的演进

> **技术领域与英文指代**：进程内 MCP（in-process MCP）、内存传输（`InMemoryTransport`）、模块映射（module map）、内联文档（inline doc）、转义陷阱（escape trap）。

---

## 4.1 visualize 仍是进程内服务器

| 项 | v5.11492.5 | v18.19841.1 |
| :--- | :--- | :--- |
| 服务器名 | `visualize` | `visualize` |
| 注册方式 | `InMemoryTransport.createLinkedPair()` | **同** |
| 总开关 flag | `claudeai_mcp_apps_visualize` | **同** |
| web 端禁用 flag | `claudeai_visualize_remote_web` | **同** |
| HTTP 变体 flag | `claudeai_imagine_http` | **已不存在** |
| UI 资源 | `ui://imagine/show-widget.html` | 同 |
| `read_me` 模块 | 7 个 | **7 个**（`diagram` `mockup` `interactive` `data_viz` `art` `chart` `elicitation`） |

> **`claudeai_imagine_http` 消失**：v5 里它用于切到远程 `StreamableHTTPClientTransport`，v18 只剩本地路径与 web 禁用开关。**推断**远程变体已下线（未取得替代路径）。

---

## 4.2 `read_me` 的载荷变了组装方式

**载荷内容没变**，变的是代码组织。

### v5：文档是变量，先塞总纲

```js
let s = [f];                       // f = Imagine 总纲，永远第一份
for (let t of e) for (let e of a[t] ?? []) { … s.push(e) }
```

### v18：总纲内联，CDS 文档进了模块映射

```js
function v(e) {
  let t = f(e), n = p(e), r = u(e);
  return {
    diagram:     [d, t, n],
    mockup:      [r, d, '<!-- CDS tokens — vanilla … -->'],
    interactive: [r, d, '<!-- CDS tokens — vanilla … -->'],
    data_viz:    [r, d, y, b],
    art:         [t, x],
    chart:       [r, d, y, b],
    elicitation: [h],
  };
}

function x(e, t, n, r) {
  if (e === "show_widget") return { content: [{ type: "text", text: "Content rendered and shown…" }] };
  if (e === "read_me") {
    let a = v(n ?? l(i));
    let o = new Set;
    let s = ['# Imagine — Visual Creation Suite\n\n## Modules\n…'];   // 总纲内联
    …
  }
}
```

| 变化 | 说明 |
| :--- | :--- |
| Imagine 总纲 | 从变量 `f` 改为**内联在 handler 里**，内容仍在（10,789 字符 / 92 行） |
| CDS 规范 | 从变量 `u` 改为**直接写进 `mockup` / `interactive` 的模块数组** |
| 拼接逻辑 | 仍是"总纲 + 各模块文档去重拼接" |

> **实测长度对比**：Imagine 总纲 10,702 → **10,789 字符**（+87）；CDS 规范 23,443 → **26,372 字符**（+2,929）。两份文档都还在，只是 CDS 的那份涨得更多。

### ⚠️ 一个容易误判的陷阱

用 `rg -F "Imagine — Visual Creation Suite"` 在 v18 里搜**命中 0 个文件**——因为文件里存的是转义形式 `\u2014`（em dash 的 unicode 转义），而不是字面的 `—`。

```js
'# Imagine \u2014 Visual Creation Suite\n\n## Modules\n…'
```

**必须先解码再判断存在性**，否则会得出"文档被删了"的错误结论。本卷第一轮扫描就踩了这个坑，随后用解码脚本纠正。

---

## 4.3 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E4-1 | 观测 | `ion-dist.asar:assets/v1` 中 `InMemoryTransport` 命中文件 | 仍是进程内传输 |
| E4-2 | 观测 | 全量 flag 统计：`claudeai_mcp_apps_visualize` ×5、`claudeai_visualize_remote_web` ×1 | 总开关与 web 禁用仍在，`imagine_http` 消失 |
| E4-3 | 观测 | `cde7c3a92-BSbvRWuu.js`（`v(e)` 模块映射） | CDS 文档进入 `mockup`/`interactive` 数组 |
| E4-4 | 观测 | 同上（`x()` 的 `read_me` 分支） | Imagine 总纲内联，10,789 字符 |
| E4-5 | 观测 | 同上（CDS 文档解码） | 26,372 字符 / 294 行 |
| E4-6 | 观测 | `rg -F "—"` 命中 0 vs 解码后命中 1 | `\u2014` 转义陷阱 |

<p align="center"><a href="03-frame契约与call能力.md">← 第三篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="05-系统提示词.md">第五篇 →</a></p>


---

---
title: 系统提示词
part: 5
category: 提示词
domain: 提示词与工具
---

<p align="center"><a href="04-本地工具链演进.md">← 第四篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="06-差异总表.md">第六篇 →</a></p>

# 第五篇：系统提示词

> **技术领域与英文指代**：基础系统提示词（base system prompt）、插槽（slot）、段（section）、缓存边界（prompt cache boundary）。

---

## 5.1 仍在，结构未变，长度微增

| 指标 | v5.11492.5 | v18.19841.1 | 变化 |
| :--- | ---: | ---: | ---: |
| 常量名 | `DESKTOP_3P_BASE_PROMPT` | **同** | — |
| 字符数（解码后） | 38,695 | **38,987** | **+292** |
| 行数 | 443 | **443** | 不变 |
| 顶层标签数 | 34 | **34** | 不变 |
| 所在文件 | `.vite/build/index.chunk-BrH_s8Zu.js` | **`.vite/build/index.chunk-BLMAxoB7.js`** | 换分片 |

**34 个顶层标签的集合未变**（顺序一致）：`application_details` → `claude_behavior` → `product_information` → `refusal_handling` → … → `artifacts` → `skills` → … → `env`。

> **含义**：v18 没有增删段落，只改了正文措辞。行数与标签数完全一致说明**结构是稳定的契约**，改的是细则。v5 第十三篇的分段解剖（`<skills>` / `<computer_use>` / `<package_management>`）在 v18 上仍适用。

---

## 5.2 插槽增加 `{{promptCacheBoundary}}`

v18 的插槽集合（解码后提取）：

```
{{accountName}} {{currentTimezone}} {{cwd}} {{folderSelected}}
{{modelIdentity}} {{modelName}} {{promptCacheBoundary}} {{skillsDir}}
```

| 插槽 | v5 | v18 |
| :--- | :--- | :--- |
| `{{folderSelected}}` / `{{modelIdentity}}` | ✅ | ✅ |
| `{{cwd}}` / `{{workspaceFolder}}` / `{{skillsDir}}` | ✅ | ✅ |
| **`{{promptCacheBoundary}}`** | ❌ | **新增** |

> **`{{promptCacheBoundary}}` 的用途是推断**：命名指向"提示词缓存边界"——服务端在拼接时用一个标记把"稳定前缀"与"每轮变化部分"分开，以便命中 prompt cache。本轮未取得该标记的替换值或使用位置。

---

## 5.3 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E5-1 | 观测 | `app.asar:.vite/build/index.chunk-BLMAxoB7.js`，`DESKTOP_3P_BASE_PROMPT` 模板字面量 | 38,987 字符 / 443 行 / 34 标签 |
| E5-2 | 观测 | 同上，顶层标签枚举 | 段集合与顺序未变 |
| E5-3 | 观测 | 同上，`{{…}}` 插槽枚举 | 新增 `{{promptCacheBoundary}}` |
| E5-4 | 观测 | v5 记录（`docs/v5.11492.5/13`） | 38,695 字符基线 |

<p align="center"><a href="04-本地工具链演进.md">← 第四篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="06-差异总表.md">第六篇 →</a></p>


---

---
title: 与 5.11492.5 的差异总表
part: 6
category: 对比
domain: 版本对比
---

<p align="center"><a href="05-系统提示词.md">← 第五篇</a> · <a href="README.md">📚 本卷索引</a></p>

# 第六篇：与 5.11492.5 的差异总表

> **技术领域与英文指代**：版本差异（version delta）、基线（baseline）、口径（measurement basis）、未复验项（unverified）。

---

## 6.1 一张表看完

| 维度 | 5.11492.5 | 18.19841.1 | 判定 |
| :--- | :--- | :--- | :--- |
| 短版本 | `5.11492.5` | `18.19841.1` | 大版本跳跃（`versionBase.major = 18`） |
| Electron / Chromium | 45.2.1 / 152.0.7977.167 | **45.4.1 / 156.0.8078.100** | 小版本升级 |
| 构建戳位置 | `.vite/build/mainWindow.js` 内 `commitHash` | **`package.json:versionBase`** | 载体变化 |
| `app.asar` | 88,833,670 B | **112,753,888 B** | +27% |
| `ion-dist.asar` | 208,001,845 B | **224,430,253 B** | +7.9% |
| 渲染层资产 | 5,255 | **7,564** | +44% |
| 主窗口令牌 | 934 | **868** | −66 |
| 全量令牌 | 1,080 | **1,002** | −78 |
| 主窗口样式表体积 | 251,161 B | **338,641 B** | +35% |
| `--cds-theme-api` | 1 | **1** | 未变 |
| 新令牌族 | — | `--cds-*-mix`（10）· `--cds-ground-*`（6）· `--cds-wash-ink`（1） | **新增涂料模型** |
| frame 契约 | 129 版 / `0.2.96` | **132 版 / `0.2.99`** | +3 |
| frame 能力 | 26 | **27**（新增 `call` @ `0.2.97`） | +1 |
| 随包模块 | 20 | **21** | +1 |
| CDS 规范文档 | 23,443 字符 | **26,372 字符** | +2,929 |
| Imagine 总纲 | 10,702 字符 | **10,789 字符** | +87 |
| 系统提示词 | 38,695 字符 / 34 段 | **38,987 字符 / 34 段** | 结构不变 |
| 提示词插槽 | 7 个 | **8 个**（+`{{promptCacheBoundary}}`） | 新增 |
| visualize 工具 | 进程内 `InMemoryTransport` | **同** | 未变 |
| HTTP 变体 flag | `claudeai_imagine_http` | **不存在** | 移除 |
| `resources/frame` | 28 MB | **32 MB** | +4 MB |
| `compile-cache` | 3 个 `.jsc` | **18 MB / 6 项 + `launch-chunks/`** | 扩容 |

---

## 6.2 需要在 v18 上重新验证的

本卷只做了**增量取证**。下列 v5 结论在 v18 上**未复验**，不应默认仍然成立：

| v5 结论 | 位置 | 风险 |
| :--- | :--- | :--- |
| 9 个 Electron session 全部默认拒绝、`q8o()` 只放行 clipboard/fullscreen | v5 第 15 篇 | 权限策略可能随版本调整 |
| 34 处 `BrowserWindow` / `WebContentsView` 构造 | v5 第 7 篇 | 窗口数量与 preload 可能变化 |
| 102 个 IPC 通道 / 19 个接口 | v5 第 7 篇 | 接口可能增删 |
| 9 条 fuse、`--inspect` 关闭 | v5 第 15 篇 | 需重新读 fuse wire |
| `data-cds` 48 个组件属性 | v5 第 3 篇 | 令牌收缩可能伴随组件属性变化 |
| 22 组弹簧、56 个关键帧 | v5 第 4 篇 | 需重跑全量提取 |
| 6 个未随包的设备能力 | v5 第 5 篇 | `call` 加入后模块清单变了 |
| 侧边浏览器/预览面板状态机 | v5 第 8 篇 | 未复验 |
| 移动模拟器面 | v5 第 10 篇 | 未复验 |
| UI 系列（ch16–21） | v5 第 16–21 篇 | 未复验 |

---

## 6.3 方法学限制

**这一条最重要，后续分析必须遵守**：

1. **v5 的字节已不在磁盘上**。应用是原地升级（`/Applications/Claude.app` 被覆盖），`/tmp` 里的抽取物被系统清理，更新缓存（ShipIt）只剩日志。因此：
   - 本卷所有"v5 基线"取自 [`docs/v5.11492.5/`](../v5.11492.5/README.md) 中**已记录的观测值**；
   - 令牌数、文档长度等是"记录值 vs 实测值"的对比，**不是同口径重测**；
   - 任何需要"逐字节 diff"的结论（例如"哪个令牌被删了"）本卷**没有**给出。
2. **`\u2014` 转义陷阱**：字符串里的 em dash 以 `\u2014` 存储，字面搜索会漏。本卷第一轮扫描因此误判"Imagine 文档被删"，解码后纠正。后续任何"某字符串不存在"的结论都必须先解码。
3. **静态分析不等于运行时**：`call` 能力、`{{promptCacheBoundary}}`、`compile-cache` 扩容均只有静态证据，行为未观测。

---

## 6.4 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E6-1 | 观测 | 本卷 01–05 篇全部证据项 | 差异表全部行 |
| E6-2 | 观测 | `/Applications/Claude.app` 升级时间（2026-12-02 15:48） | v5 载体被覆盖 |
| E6-3 | 观测 | `~/Library/Caches/com.anthropic.claudefordesktop.ShipIt`（仅日志） | 无旧版缓存可回滚 |

<p align="center"><a href="05-系统提示词.md">← 第五篇</a> · <a href="README.md">📚 本卷索引</a></p>

