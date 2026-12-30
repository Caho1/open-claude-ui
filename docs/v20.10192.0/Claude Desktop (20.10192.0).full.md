# Claude Desktop 20.10192.0 · 增量技术文档库（合并阅读版）

> 本文件由本卷 6 篇按功能点顺序合并生成，供离线全文档阅读；分篇导航见 [README.md](README.md)。

> 载体：`app.asar` 165,770,540 B / SHA-256 `8fb47401e4889b1312335a1f7ab742024c5a3aecb1dc14372f7395eef5bd75bf`；`ion-dist.asar` 187,458,669 B / SHA-256 `90bae52ee752ba20bb2026dc175fb5d0c1243b0d6bcd915177adb016df27b02c`。Electron `45.8.2` / Chromium `156.0.8078.159`。

> 基线：[docs/v18.19841.1](../v18.19841.1/README.md)（历史基线，字节已被升级覆盖，对比口径见 6.4）。

---


---

---
title: 版本边界与构建指纹
part: 1
category: 架构
domain: 宿主与运行时
---

<p align="center"><a href="README.md">📚 本卷索引</a> · <b>第一篇</b> · <a href="02-令牌与字体.md">第二篇 →</a></p>

# 第一篇：版本边界与构建指纹

> **技术领域与英文指代**：构建指纹（build fingerprint）、版本基（`versionBase`）、构建戳（build stamp）、载体摘要（carrier digest）、渲染层资产（renderer assets）、三层分层（three-layer split）。

---

## 1.1 身份与指纹

| 事实 | 值 | 证据 |
| :--- | :--- | :--- |
| 短版本号 | `20.10192.0` | `Contents/Info.plist` `CFBundleShortVersionString` |
| 构建版本号 | `20.10192.0` | 同上 `CFBundleVersion` |
| 包名 / 版本 | `@ant/desktop` / `20.10192.0` | `app.asar:package.json@94169809` |
| `versionBase` | `{ major: 18, commit: e39988533c099a52f02cf83550ac92a3e16125b0, depth: 247126, roll: 60000 }` | 同上 |
| 构建戳 `build-stamp.json` | `{ commitHash: 35bae62d8dfb7e99f3f7794e6d95be862c94a78d, commitTimestamp: 2026-12-29T06:59:47.000Z }` | `app.asar:.vite/build/build-stamp.json@738519`（102 B） |
| Electron | `45.8.2` | `Electron Framework.framework` `Info.plist` `CFBundleVersion` |
| Chromium | `156.0.8078.159` | `Electron Framework` 二进制字符串 `45.8.2/156.0.8078.159` |
| `app.asar` | 165,770,540 B · `8fb47401e4889b1312335a1f7ab742024c5a3aecb1dc14372f7395eef5bd75bf` | `Contents/Resources/app.asar` |
| `ion-dist.asar` | 187,458,669 B · `90bae52ee752ba20bb2026dc175fb5d0c1243b0d6bcd915177adb016df27b02c` | 同上 |

> ⚠️ **两个构建指纹互相矛盾（观测）**：
> 1. `package.json:versionBase.commit` 与 v18.19841.1 **完全相同**（`e39988533c…`），`depth` 也仍是 `247126`，只新增了 `roll: 60000`；`versionBase.major` 仍是 `18`。
> 2. `.vite/build/build-stamp.json` 的 `commitHash` 是另一个值 `35bae62d8dfb…`，时间戳为应用更新当天 `2026-12-29T06:59:47Z`。
>
> 也就是说：版本号已经跳到 `20.10192.0`，而 `versionBase` 这次**没有随版本更新**（只有 `roll` 是新的）。`versionBase` 在构建产物（`.vite/build`、`.vite/renderer`）里检不到引用（`grep versionBase` 命中 0），更像包元数据而非运行时读取的指纹；`build-stamp.json` 是本次构建真正写入的提交戳。两条都按 observed 记录，**未取得**二者为何不一致的证据。

> **与 v18 的差异**：v18 记录"`mainWindow.js` 已不含 `commitHash`"；v20 的 `.vite/build/build-stamp.json` 又出现了 `commitHash` + `commitTimestamp` 两个字段（v18 卷未记录该文件是否存在）。`20.10192.0` 字符串在 `mainWindow.js`、`aboutWindow.js`、`configTemplateWindow.js`、`quickWindow.js`、`index.chunk-norvmjlx.js` 里都有命中。

---

## 1.2 三层载体与体积变化

| 层 | v18.19841.1 | v20.10192.0 | 变化 |
| :--- | ---: | ---: | ---: |
| `app.asar` | 112.8 MB | **165.8 MB** | +53.0 MB（**+47.0%**） |
| `ion-dist.asar` | 224.4 MB | **187.5 MB** | −37.0 MB（**−16.5%**） |
| `.vite`（主进程 + 本地窗口） | 49 MB | **76 MB**（`build` 60 MB + `renderer` 16 MB） | +27 MB |
| `resources/frame` | 32 MB | **44 MB**（`runtime` 19 MB / `types` 25 MB / `shell` 52 KB） | +12 MB |
| `compile-cache` | 18 MB | **23 MB**（6 个顶层条目 + `launch-chunks/` **539** 个文件 12 MB） | +5 MB |
| `resources/github-mcp` | 23 MB | 23 MB | 不变 |
| `resources/office365-mcp` | 15 MB | 16 MB | +1 MB |
| `resources/i18n` | （未记录） | 13 MB / 43 个 JSON | — |
| `resources/artifact-libs` | （未记录） | 3.7 MB | — |
| `resources/bundled-skills` | （未记录） | 648 KB / 7 个 `.skill` + `manifest.json` | — |
| `node_modules` | （未记录） | 21 MB | — |

**目录结构未变**：`.vite/{build,renderer}`、`resources/{frame,artifact-libs,bundled-skills,github-mcp,office365-mcp,quick-actions,i18n}`。

> **两个方向相反的变化**：`app.asar` 涨了 47%，`ion-dist.asar` 反而缩了 16.5%。`app.asar` 里 `resources/frame`（+12 MB，其中 `types/` 25 MB，是 Design / Slides 两个 artifact-type 自带的编辑器 bundle）和 `.vite`（+27 MB）是主要增量；`ion-dist.asar` 的渲染层资产文件数也在减少（见 1.3）。**推断**：渲染层代码继续向主进程 `.vite/build` 与 frame 运行时搬迁，而非单纯增长——本卷第四篇的 visualize 服务器迁移是一个直接例证。

---

## 1.3 渲染层资产与窗口

| 指标 | v5.11492.5 | v18.19841.1 | v20.10192.0 | 变化（对 v18） |
| :--- | ---: | ---: | ---: | ---: |
| `ion-dist.asar:assets/v1` 文件数 | 5,255 | 7,564 | **6,731** | −833（−11.0%） |
| `ion-dist.asar` 总文件数 | （未记录） | — | **6,952** | — |
| `app.asar` 总文件数 | （未记录） | — | **2,306** | — |
| `app.asar:.vite/build` 文件数 | 643 | 889 | **1,080** | +191（+21.5%） |
| 8 个本地渲染窗口 | 8 | 8 | **8** | 不变 |

本地窗口的文件数（v20，`find -type f`）：

| 窗口 | 文件数 | v18 记录 |
| :--- | ---: | ---: |
| `main_window` | **21** | 14 |
| `about_window` | 18 | 11 |
| `buddy_window` | 17 | 10 |
| `config_template_window` | 17 | 16 |
| `find_in_page` | 17 | 16 |
| `quick_window` | 10 | 9 |
| `file_viewer` | 6 | 6 |
| `local_exec_consent` | 2 | 2 |

`main_window/assets` 的 21 个文件里包含 **8 个 `.woff2` 字体**（见第二篇）与一个 1.4 MB 的 `clawdQuestEngine` chunk；CSS 拆成 `style-CKs8f5HY.css`（394,381 B，主样式）与 `style-D2dbTUTE.css`（10,491 B，`--cq-*` 独立命名空间，0 个 CDS token）。

> **`.vite/build` 的 1,080 个文件**：含 `launcher.js`（6,813 B，`package.json:main`）、`mainWindow.js`（90,766 B）、若干窗口入口与 worker 目录（`heavy-work-worker`、`file-index-worker`、`frame-local-worker`、`emulator-grpc-worker`、`transcript-search-worker`、`shell-path-worker`），最大的单个 JS chunk 为 `index.chunk-norvmjlx.js`（9,452,321 B）。

---

## 1.4 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E1-1 | 观测 | `Contents/Info.plist` `CFBundleShortVersionString` / `CFBundleVersion` | 版本 20.10192.0 |
| E1-2 | 观测 | `app.asar:package.json@94169809`（1,266 B） | `@ant/desktop`、`versionBase`（含 `roll: 60000`） |
| E1-3 | 观测 | `app.asar:.vite/build/build-stamp.json@738519`（102 B） | `commitHash 35bae62d…` / `commitTimestamp 2026-12-29T06:59:47Z` |
| E1-4 | 观测 | `Electron Framework` `Info.plist` + 二进制字符串 | Electron 45.8.2 / Chromium 156.0.8078.159 |
| E1-5 | 观测 | `shasum -a 256` 两个 asar | 载体摘要与字节数 |
| E1-6 | 观测 | 解包后 `du -sh` 各目录 | 三层体积（1.2 表） |
| E1-7 | 观测 | `find <dir> -type f \| wc -l` | 资产/窗口/构建文件计数（1.3 表） |
| E1-8 | 观测 | `grep -rn versionBase app/.vite`（0 命中） | `versionBase` 未被构建产物引用 |

<p align="center"><a href="README.md">📚 本卷索引</a> · <b>第一篇</b> · <a href="02-令牌与字体.md">第二篇 →</a></p>

---

---
title: 令牌、关键帧与字体
part: 2
category: 设计令牌
domain: 视觉系统
---

<p align="center"><a href="01-版本边界与构建指纹.md">← 第一篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="03-frame契约与能力扩容.md">第三篇 →</a></p>

# 第二篇：令牌、关键帧与字体

> **技术领域与英文指代**：令牌密度（token density）、双段值（two-part value）、底色层（ground）、涂料层（fill）、关键帧族（keyframe family）、弹簧采样（spring sampling）、随包字体（bundled fonts）。

---

## 2.1 令牌计数回升，两份主样式表方向相反

| 指标 | v18.19841.1 | v20.10192.0 | 变化 |
| :--- | ---: | ---: | ---: |
| 主窗口主样式表 | `MainWindowPage-Bw1opVyC.css` 338,641 B / **868** token | **`style-CKs8f5HY.css` 394,381 B / 915 token** | 体积 +16.5%，token **+47** |
| 主窗口副样式表 | `clawdQuestEngine-C2Z1JudX.css` 10,425 B / 0 token | `style-D2dbTUTE.css` 10,491 B / 0 token | 换名，同为 0 token |
| `ion-dist` 主样式表 | `c6a992d55-zG31He7P.css` 2,240,714 B / **1,002** token | **`c6a992d55-sZ__P-Z7.css` 1,746,815 B / 969 token** | 体积 −22.0%，token **−33** |
| `--cds-theme-api` | `1` | **`1`** | 未变 |

> **口径**：沿用 v18 的计数命令——`grep -o -- "--cds-[a-z0-9-]*" <file> | sort -u | wc -l`，即**样式表里出现过的去重 `--cds-*` 名字**（含定义与引用），不是只数定义。若只数定义（`--cds-x:` 形式），v20 主窗口 899 个、ion 主样式表 931 个。
>
> 方向分化：主窗口样式表**增长**（文件从 `MainWindowPage-*` 改名为 `style-*`），ion 主样式表**缩小** 22%。v18 的"令牌收缩"在 v20 不再单向。

---

## 2.2 `--mix`、`--cds-ground-*` 与 `ground-fill-*`：涂料模型站住了

v18 新引入的三件套在 v20 **全部保留**，并且工具类集合发生了变化：

| 家族 | v18.19841.1（记录） | v20.10192.0（实测） |
| :--- | :--- | :--- |
| `--cds-*-mix`（颜色 + 位置双段值） | 10 个 | **10 个，同名**（如 `--cds-alpha-2--mix`、`--cds-bg-neutral--mix`、`--cds-fill-card--mix`） |
| `--cds-ground-*` | 6 个 | **7 个名字**：`--cds-ground`、`--cds-ground-fill`、`--cds-ground-fill-keeps-line`、`--cds-ground-keeps-line`、`--cds-ground-line`、`--cds-ground-line-kept`、`--cds-ground-next` |
| `--cds-wash-ink` | 1 个 | **仍在**（`var(--cds-neutral-900)`，暗色另覆写） |
| `.ground-fill-*` 工具类 | 7 个（none/neutral/surface/accent/danger/success/warning） | **9 个**：`.ground-fill-card`、`.ground-fill-neutral`、`.ground-fill-none`、`.ground-fill-surface-0/1/2/3`、`.ground-fill-surface-panel`、`.ground-fill-surface-popover` |

v20 里 `.ground-fill-*` 的**语义变了**：不再按"角色（accent/danger/…）"给涂料，而是按"卡片 / 中性 / 六个表面"给涂料，且 `-surface-N` 会同时把"是否保留分割线"重置为 `initial`：

```css
.ground-fill-card{--cds-ground-fill:var(--cds-fill-card--mix,var(--cds-bg-neutral--mix));--cds-ground-fill-keeps-line:var(--cds-ground-keeps-line)}
.ground-fill-surface-0{--cds-ground-fill:var(--cds-surface-0) 100%;--cds-ground-fill-keeps-line:initial}
```

地面声明也比 v18 多写了一个 `--cds-scroll-fade-strip-color`：

```css
:where(.bg-surface-0){--cds-ground:var(--cds-surface-0);--cds-scroll-fade-strip-color:var(--cds-surface-0);--cds-ground-line:var(--cds-surface-0)}
```

> **判断**：v18 的"地面 / 涂料 / 分割线"三层在 v20 不是补丁而是**已落地**——`-card` 与六个 `-surface-*` 把"涂料段"与"表面等级"直接绑定，滚动渐隐条带色也和地面一起被声明。v18 记录的角色涂料类（accent/danger/success/warning）在 v20 两份样式表里均已检不到。

---

## 2.3 组件属性、关键帧与弹簧

| 指标 | v5.11492.5（记录） | v20.10192.0 主窗口 CSS | v20.10192.0 ion 主 CSS |
| :--- | ---: | ---: | ---: |
| `data-cds=<Component>` 组件值 | 48 | **55** | **81** |
| `@keyframes` 总数 | 56 | **53** | 125 |
| 其中 `cds-*` 前缀 | 56 | 52 | 53 |
| `@property` 注册 | 24（4.x 记录） | **110** | 155 |
| 命名缓动令牌 | 3 条 | **4 条**（多出一条 v5 未记录的 --cds-ease-fade，`cubic-bezier(.1, 1.18, 0, 1)`） | 同 |
| `--cds-btn-spring`（CSS `linear()` 弹簧） | 有（15 个采样点） | **无** | **无** |

**关键帧的增删（对 v5 记录的 56 个名字做集合差）**：

* v5 有、v20 主窗口已无：`cds-shimmer-text-band-strong`、`cds-shimmer-text-band-strong-rtl`、`cds-shimmer-text-shine-strong`、`cds-shimmer-text-shine-strong-rtl`、`cds-skeleton-sweep`
* v5 无、v20 新增：`cds-arrive`、`cds-progress-shimmer`
* ion 主 CSS 比主窗口 CSS 多一个 `cds-um-enter`（53 vs 52）

**CSS 里唯一一条 `linear()`** 是 `.message-fade-up` 的 `animation-timing-function`，**110 个采样点**（v5 的 `--cds-btn-spring` 是 15 点）。`--cds-btn-spring` 在 v20 两份样式表、以及整个 `app`/`ion` 的 JS 里都检不到。

**JS 侧弹簧（帧运动 `stiffness`/`damping`）**：

| 指标 | v5.11492.5（记录） | v20.10192.0（实测） |
| :--- | ---: | ---: |
| 去重弹簧元组 | 22 组 | **15 组** |
| 四套规范预设原样出现 | `600/30`、`320/28`、`420/28`、`1200/80/mass .1` | 只有 `420/28` 出现 1 次；`600/30`、`320/28`、`1200/80` **均未检出** |

v20 检出的 15 组里，仓库 `AGENTS.md` 那四套规范预设只有 `420/28` 仍原样出现；`600/30`、`320/28`、`1200/80/mass .1` 都没有原样出现。这解释了 `--cds-btn-spring` 的消失：**推断**（未取得调用点）按压/释放这类交互已进一步改为纯 CSS 关键帧驱动，JS 侧只保留少量业务弹簧。`AGENTS.md` 里的四套预设仍是 v1/v2 的历史契约，不应视作 v20 客户端实测。

---

## 2.4 字体：从"系统回退栈"变成"随包 woff2"

| 事实 | v20.10192.0 观测 | 证据 |
| :--- | :--- | :--- |
| 主窗口 `@font-face` | **8 条**，引用 `./*.woff2` | `style-CKs8f5HY.css` 开头 |
| 主窗口字体文件 | **8 个 `.woff2`**（AnthropicInterface / AnthropicSans / AnthropicSansMicro / AnthropicSerif / Anthropicons） | `.vite/renderer/main_window/assets/` |
| 声明的 font-family | `Anthropicons-Variable`、`anthropic-sans`（含 `anthropic-sans-roman-fallback`）、`anthropic-sans-display`、`anthropic-serif` | 同上 |
| `--cds-font-sans` | 首选项改为随包的 `--font-anthropic-sans`：`var(--font-anthropic-sans,var(--cds-font-system)), var(--cds-font-system)` | 同上 |
| `--cds-font-voice` | `var(--font-anthropic-serif,ui-serif), ui-serif, Georgia, …` | 同上 |
| frame 运行时字体 | `runtime.hash.json` 的 `fonts` 列表 **19 项**；`_runtime/` 另有 **16 个 OFL 字体家族**（BebasNeue、Caveat、DMSans、Inter、Lato、Lora、Manrope、Montserrat、Nunito、OpenSans、PlayfairDisplay、Poppins、Raleway、Roboto、SpaceGrotesk、WorkSans，每个带 `*-OFL.md`） | `resources/frame/runtime/runtime.hash.json`、`_runtime/` |
| `ion-dist` 字体 | `assets/v1` 中 **43 个 `.woff2`**；主 CSS 内 **67 条 @font-face**（含 OpenDyslexic、Atkinson Hyperlegible Next 等） | `ion/assets/v1/` |

> **对仓库的含义**：客户端现在**随包分发** Anthropic 的 `Anthropic Interface` / `Anthropic Sans` / `Anthropic Serif` / `Anthropic Mono` / `anthropicons` 字体（woff2，变量字体），以及 16 个 OFL 授权字体给 artifact 画布用。这些字体**不进入本仓库**（`AGENTS.md` 的无二进制资产规则不变，`assets/README.md` 的合规策略不变）；`code-examples/cds-theme.css` 继续用系统回退栈。只是"官方客户端也走系统回退"这句话在 v20 已不成立。

---

## 2.5 官方 CDS 规范文档：从 294 行缩到 236 行

`ion/assets/v1/cde7c3a92-BfPNnLiB.js` 内嵌的 `# CDS tokens — vanilla` 规范（read_me 的 mockup/interactive 模块文档）在 v20 **缩短**了：

| 文档 | v18.19841.1 | v20.10192.0 | 变化 |
| :--- | ---: | ---: | ---: |
| `# CDS tokens — vanilla` | 26,372 字符 / 294 行 | **22,328 字符 / 236 行** | **−4,044 字符（−15.3%）/ −58 行** |
| `# Imagine — Visual Creation Suite` | 10,789 字符 / 92 行 | **11,539 字符 / 93 行** | +750 字符（+7.0%）/ +1 行 |

生成戳不变（仍是 `gen-cds-skill.mjs from packages/cds/{CLAUDE.md,docs/**}`）。文档结构仍是 23 个一至三级标题（`## Rules` 六个子规则 / `## CDS principles` / `## CDS tokens` / `## The layer model` / 四层表），正文变短，文中引用了 `./utilities.md` 等外部文件（这些文件是否随包未取证）。

### 一个历史疑问关闭：**35 档，不是 36 档**

v5 卷 README 的"后续分析入口"第 8 条记录了"CDS 规范文档 36-stop grid vs 实测 35 档"的冲突。v20 的规范原文直接写：

> Nine hues share one **35-stop grid** (0, 10–100 by 10, 150–800 by 50, 810–900 by 10)

实测枚举 `--cds-{gray,neutral,red,orange,yellow,green,aqua,blue,violet,magenta}-N` 每个族正好 **35 档**。两者一致，v5 的 36 是旧口径；此条**关闭**。

---

## 2.6 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E2-1 | 观测 | `app.asar:.vite/renderer/main_window/assets/style-CKs8f5HY.css@69916436`（394,381 B） | 主窗口 915 个 `--cds-*` 名字；899 个定义 |
| E2-2 | 观测 | `ion-dist.asar:assets/v1/c6a992d55-sZ__P-Z7.css@18256450`（1,746,815 B） | ion 主样式表 969 个名字；931 个定义 |
| E2-3 | 观测 | 同上，`--cds-theme-api:1` | 令牌 API 版本仍为 1 |
| E2-4 | 观测 | 两份样式表：10 个 `--cds-*-mix`、7 个 `--cds-ground-*`、`--cds-wash-ink` | 涂料模型仍在 |
| E2-5 | 观测 | 主 CSS `@123361` 起 `.ground-fill-*` 9 条规则 | 工具类集合变化（按表面而非角色） |
| E2-6 | 观测 | 主 CSS `:where(.bg-surface-0)` 规则 | 地面声明追加 `--cds-scroll-fade-strip-color` |
| E2-7 | 观测 | 主 CSS `data-cds=` 值枚举 55 个；ion 81 个 | 组件属性增长（v5 记 48） |
| E2-8 | 观测 | 主 CSS `@keyframes` 枚举（52 个 `cds-*` + `spin`） | 关键帧 53；与 v5 的 56 做集合差 |
| E2-9 | 观测 | 主 CSS/ion 主 CSS `@property` 计数 110 / 155 | 注册属性增加 |
| E2-10 | 观测 | 主窗口 `@font-face` 8 条 + assets 下 8 个 `.woff2` | 随包字体 |
| E2-11 | 观测 | `app.asar:resources/frame/runtime/runtime.hash.json@116960256` `fonts` 19 项 | frame 字体清单 |
| E2-12 | 观测 | `ion-dist.asar:assets/v1/cde7c3a92-BfPNnLiB.js@108694667`（字符偏移 80003 / 143787） | CDS 规范 22,328 字符；Imagine 11,539 字符 |
| E2-13 | 观测 | 同上 CDS 规范第 121 行 | "35-stop grid" 原文，关闭 v5 疑问 |
| E2-14 | 观测 | 全仓 `grep -o "stiffness..."`（app/ion/renderer） | 15 组弹簧元组，四套规范预设仅剩 `420/28` |

<p align="center"><a href="01-版本边界与构建指纹.md">← 第一篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="03-frame契约与能力扩容.md">第三篇 →</a></p>

---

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

---

---
title: 本地工具链与 visualize 服务器
part: 4
category: 本地工具
domain: 工具与运行时
---

<p align="center"><a href="03-frame契约与能力扩容.md">← 第三篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="05-系统提示词的分段重构.md">第五篇 →</a></p>

# 第四篇：本地工具链与 visualize 服务器

> **技术领域与英文指代**：页内 MCP 服务器（page MCP server）、内存传输（in-memory transport）、模块映射（module map）、内联文档（inline doc）、转义陷阱（escape trap）、镜像构建（mirrored build）。

---

## 4.1 visualize 服务器：SDK 的 `InMemoryTransport` 没了

v18 时 visualize 服务器用 MCP SDK 的 `InMemoryTransport.createLinkedPair()` 连接；v20 全量扫描 `app` 与 `ion` 的解包内容，**`InMemoryTransport` 命中 0 次**，取而代之的是客户端自己写的 `createPageMcpServer`。

| 项 | v18.19841.1 | v20.10192.0 |
| :--- | :--- | :--- |
| 服务器模块 | `ion-dist:assets/v1/cde7c3a92-BSbvRWuu.js` | `ion-dist:assets/v1/cde7c3a92-BfPNnLiB.js@108694667`（159,409 B） |
| 入口导出 | `getMcpVisualizeServerInstance` | **同**（字符偏移 157,778） |
| 传输 | MCP SDK `InMemoryTransport.createLinkedPair()` | **`createPageMcpServer`**（自带，1,333 B） |
| 服务器对象形态 | SDK `McpServer` | **`{ name, answer, transport }`** |
| 工具 | `show_widget` / `read_me` + resources | 同 |
| 注册 | `visualize` + 总开关 + web 禁用 | 同 |

`createPageMcpServer` 在 `ion-dist:assets/v1/cbb8b9f24-CxA7e4uy.js@67520637`（1,333 B，压缩后 2 行；下面按结构重排展开）：

```js
function Pj({name:e, instructions:t, tools:n, callTool:r, resources:i}) {
  async function a(a, o) {
    switch (M8.parse(a).method) {
      case "initialize":  return { protocolVersion: vw.find(e => e === a.params?.protocolVersion) ?? vw[0], capabilities: { tools: {}, ...i && { resources: {} } }, serverInfo: { name: e, version: "1.0.0" }, ...t && { instructions: t } };
      case "ping":        return {};
      case "tools/list":  return { tools: n };
      case "tools/call":  { let p = fJ.parse(a).params; return Qj.parse(await r(p.name, p.arguments ?? {}, p._meta, o)); }
      case "resources/list": return i && { resources: i.list };
      case "resources/read": return i?.read(String(a.params?.uri));
      default: return;
    }
  }
  // transport: { start, close, send(msg) → onmessage(answer(msg)) }
  return { name: e, answer: o, transport: s };
}
```

| 观察 | 含义 |
| :--- | :--- |
| 协议版本表 `vw = ["2025-11-25","2025-06-18","2025-03-26","2024-11-05"]` | 自己维护 MCP 协议版本协商，不再走 SDK 的版本表 |
| 只实现 6 个方法（initialize/ping/tools/list/tools/call/resources/list/resources/read） | visualize 所需子集，其余返回 `-32601 Method not found` |
| 传输是一个 `{start, close, send}` 对象，`send` 直接同步调 `onmessage(answer(msg))` | 进程内/页内直连的极简实现，绕开 SDK 的流与队列 |

> **判断**：v18 的客户端依赖 MCP SDK 进行页内传输；v20 把它替换为约 40 行的自研 page MCP server。`app/.vite/build` 里唯一还带 `createLinkedPair` 的地方是内置 websearch 服务器（`index.chunk-n2yzaz36.js`，字符偏移 12,746），与 visualize 无关。

**开关与注册仍在**（`ion-dist:assets/v1/shared-31-C5l9_3DL.js@32357122`，字符偏移 298,049）：

```js
Z9R("visualize", zj, "claudeai_mcp_apps_visualize", !$y("claudeai_visualize_remote_web") && e)
```

* `claudeai_mcp_apps_visualize` 全仓 3 处（shared-31 / ceb474d44 / shared-0）
* `claudeai_visualize_remote_web` 1 处（shared-31）
* `claudeai_imagine_http` 继续**不存在**（v18 已移除）

---

## 4.2 `read_me` 载荷与两份规范文档

`read_me` 的模块表仍是 7 个：**`diagram` / `mockup` / `interactive` / `data_viz` / `art` / `chart` / `elicitation`**（`Lm=["diagram","mockup","interactive","data_viz","art","chart","elicitation"]`）。载荷拼装方式与 v18 相同：

```js
function TA(e){ /* 模块映射 */ return {
  diagram:     [Kt, t, n],
  mockup:      [r, Kt, "<!-- @generated by apps/cds-docs/scripts/gen-cds-skill.mjs … -->\n\n# CDS tokens — vanilla\n…"],
  interactive: [r, Kt, "<!-- @generated by apps/cds-docs/scripts/gen-cds-skill.mjs … -->\n\n# CDS tokens — vanilla\n…"],
  data_viz:    [r, Kt, y, b],
  art:         [t, x],
  chart:       [r, Kt, y, b],
  elicitation: [h],
}}
```

`read_me` 的 handler 里 Imagine 总纲仍是**内联**的字符串（`s=['# Imagine \u2014 Visual Creation Suite\n\n## Modules\n…']`）。

| 文档 | 位置 | 实测 | 对 v18 |
| :--- | :--- | :--- | :--- |
| `# CDS tokens — vanilla` | `cde7c3a92-BfPNnLiB.js` 字符偏移 80,003（第二份镜像在 103,041） | **22,328 字符 / 236 行** | −4,044 / −58（详见 2.5） |
| `# Imagine — Visual Creation Suite` | 同文件字符偏移 143,787 | **11,539 字符 / 93 行** | +750 / +1 |

> ⚠️ **转义陷阱仍在**（v18 第四篇记录过）：Imagine 文档在 JS 字符串里写成 `# Imagine \u2014 Visual Creation Suite`，字面 `—` 搜索命中 0。本次先解码再测量，因此数字可信；后续任何"某字符串不存在"的结论都必须先解码确认。
>
> 另外 CDS 文档在 `app.asar:.vite/build/index.chunk-ls3tghgg.js@41147161`（137,049 B，被 `index.chunk-n5pw8lvw.js` 导入）里也有一份**镜像**：长度同为 22,328 字符 / 236 行，Imagine 同为 11,539 字符。也就是说同一套 visualize/规范文档同时打进渲染层与主进程构建，本卷只把它当同一份文档的两个副本，不重复计数。

---

## 4.3 本地工具链的其余观察

| 项 | v18 | v20 |
| :--- | :--- | :--- |
| `visualize` 服务器实现位置 | `ion-dist:assets/v1`（渲染层） | **渲染层 `cde7c3a92-BfPNnLiB.js` + 主进程 `.vite/build/index.chunk-ls3tghgg.js` 双份** |
| `resources/artifact-libs` | （未记录） | 4 个文件：`chart.js@4.5.0`、`gridjs@5.0.2`（+主题 CSS）、`mermaid@11.17.2` |
| `resources/bundled-skills` | （未记录） | 7 个 `.skill`：`docx`、`pdf`、`pdf-reading`、`pptx`、`xlsx`、`frontend-design`、`draft-design-system` |
| `resources/i18n` | （未记录） | 43 个语言 JSON |
| `resources/frame/types` | 两种 artifact 类型 | `design` / `slides` 各带完整编辑器 bundle（见 3.3） |

> `bundled-skills` 的 7 个技能与 v5 第十三篇记录的 7 个一致（`draft-design-system` 是名字里带设计系统的那一个）；`artifact-libs` 里 mermaid 11.17.2 / gridjs 5.0.2 / chart.js 4.5.0 是 v20 观测值，v18 卷未记录版本号，不能断言是否升级。

---

## 4.4 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E4-1 | 观测 | `ion-dist:assets/v1/cbb8b9f24-CxA7e4uy.js@67520637`（1,333 B，`function Pj(` 字符偏移 222） | `createPageMcpServer` 全文；协议版本表与方法集 |
| E4-2 | 观测 | `ion-dist:assets/v1/cde7c3a92-BfPNnLiB.js@108694667` 字符偏移 157,778 / 156,800–159,409 | `return Pj({name:"visualize",tools:eQ,resources:{list:U5,read:d0},callTool:…})`；导出 `getMcpVisualizeServerInstance` |
| E4-3 | 观测 | 全量 `grep -r InMemoryTransport app ion` 0 命中；`createLinkedPair` 仅 `app/.vite/build/index.chunk-n2yzaz36.js@12746`（websearch） | 传输替换 |
| E4-4 | 观测 | `ion-dist:assets/v1/shared-31-C5l9_3DL.js@32357122` 字符偏移 298,049 | 注册语句与两个 flag |
| E4-5 | 观测 | 全仓 flag 计数 `claudeai_mcp_apps_visualize` ×3 / `claudeai_visualize_remote_web` ×1 / `claudeai_imagine_http` ×0 | 开关不变，HTTP 变体仍缺席 |
| E4-6 | 观测 | `cde7c3a92-BfPNnLiB.js` 字符偏移 80,003 / 103,041 / 143,787 | 两份规范长度；Imagine 内联；`\u2014` 转义 |
| E4-7 | 观测 | `app.asar:.vite/build/index.chunk-ls3tghgg.js@41147161`（137,049 B） | 主进程镜像副本 |
| E4-8 | 观测 | `resources/artifact-libs`、`resources/bundled-skills` 清单 | 本地工具链附件 |

<p align="center"><a href="03-frame契约与能力扩容.md">← 第三篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="05-系统提示词的分段重构.md">第五篇 →</a></p>

---

---
title: 系统提示词的分段重构
part: 5
category: 提示词
domain: 提示词与工具
---

<p align="center"><a href="04-本地工具链与可视化服务器.md">← 第四篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="06-差异总表.md">第六篇 →</a></p>

# 第五篇：系统提示词的分段重构

> **技术领域与英文指代**：基础系统提示词（base system prompt）、段落库（section library）、模型族组合表（model-family composition table）、插槽（slot）、缓存边界（prompt cache boundary）、聊天模式（Chat mode）。

---

## 5.1 从一条模板变成"段落库 + 模型组合表"

v18 的桌面端基础提示词是一条名为 `DESKTOP_3P_BASE_PROMPT` 的单体模板（38,987 字符 / 443 行 / 34 个顶层标签）。v20 里 **`DESKTOP_3P_BASE_PROMPT` 还在，但只覆盖原来的一部分**：

| 指标 | v18.19841.1（记录） | v20.10192.0（实测） | 说明 |
| :--- | ---: | ---: | :--- |
| `DESKTOP_3P_BASE_PROMPT` 字符数 | 38,987 | **18,313** | −53.0% |
| 行数 | 443 | **186** | −58.0% |
| 顶层标签 | 34（v18 记录口径） | **16**（本卷按行首 `<tag>` 统计） | −52.9% |
| `{{…}}` 插槽 | 8（代码块列举） | **16** | +8 |
| 所在文件 | `.vite/build/index.chunk-BLMAxoB7.js` | **`.vite/build/index.chunk-o96uwg5l.js@56148309`**（23,708 B，模板字节偏移 4,614） | 换分片 |

> ⚠️ **口径不同，不能直接相减**：v20 把整篇提示词拆开了。`DESKTOP_3P_BASE_PROMPT` 只剩 `<application_details>…</application_details>` 这一段骨架（16 个顶层标签），而 `<claude_behavior>` 及其子段（`product_information` / `refusal_handling` / `tone_and_formatting` / `search_instructions` …）搬到了同目录另一个分片的**段落库**里，运行时按模型拼接。因此"18,313"不是"提示词缩了一半"，而是"单体模板变成了分段模板里的一段"。

v20 `DESKTOP_3P_BASE_PROMPT` 的 16 个顶层标签（按出现顺序）：

```
application_details → user_wellbeing → tool_result_safety → ask_user_question_tool →
todo_list_tool → citation_requirements → computer_use → creating_outputs →
web_content_restrictions → suggesting_claude_actions → artifacts → skills →
high_level_computer_use_explanation → file_handling_rules → sharing_files → env
```

嵌套标签还有 `<available_skills>`、`<artifact>`（`<antartifact>` 出现在字面串里）、`<when_to_use_a_browser>`。

---

## 5.2 段落库：94 段 / 560,205 字符 / 17 个模型族

`app.asar:.vite/build/index.chunk-hfjia915.js@30091446`（819,955 B，字节偏移 133,854）里：

```js
var xi = {
  sections: JSON.parse(`{ "opening any": "...", "product_information any": "...", … }`),
  models: {
    any:          { start: ["opening any", "product_information any", …], end: […], search: "search_instructions any", elections: "elections" },
    "fable-5-1":  { start: […], end: […], search: "search_instructions fable-5-1" },
    …
  }
}
```

| 事实 | 观测值 |
| :--- | :--- |
| 段落数（`sections` 的键） | **94** |
| 段落正文总字符 | **560,205**（JSON 源串 567,927 字符） |
| 最大的段落 | `search_instructions fable-5-1` 27,486 字符；`search_instructions haiku-5-5` 26,354；`refusal_handling opus-5-5` 13,929 |
| 模型族（`models` 的键） | **17**：`any`、`fable-5-1`、`fable-5-2`、`fable-5`、`haiku-4-5`、`haiku-5-5`、`opus-4-5`、`opus-4-6`、`opus-4-7`、`opus-4-8`、`opus-5-5`、`opus-5-6`、`opus-5`、`sonnet-4-6`、`sonnet-5-5`、`sonnet-5-6`、`sonnet-5` |
| 每族字段 | `start[]` / `end[]`（段落名数组）、`search`、`elections`（部分族） |

段落键名是 `"<段名> <模型族后缀>"`：`any`、`fable-5-1`、`opus-4-7`、`sonnet-5` 等后缀与 `models` 的键一一对应。94 个键去重后是 **25 个段名**，**同一个段按模型族有不同措辞**——`product_information` 16 个变体、`refusal_handling` 16 个、`tone_and_formatting` 11 个、`knowledge_cutoff` 9 个、`search_instructions` 9 个。

### 拼装函数（观测到的代码）

| 函数 | 作用（按代码与命名推断） |
| :--- | :--- |
| `wi(model, named)` | 模型 → 名字表：按 `family`+`version` 匹配，回退到 `any`；比 `any` 新的大版本回退到最高版本；把 `product_information x` / `knowledge_cutoff x` 归一为 `… any` |
| `Ti(model, {first, medicine, named})` | 用名字表的 `start`/`end` 数组从 `Si`（= `xi.sections`）取段，拼成 `<claude_behavior>…</claude_behavior>`（`medical_guidance` 单独注入） |
| `Ei(model)` | 拼 `search` 段（+ 政治/选举时的 `elections` 拼接） |
| `Di(model)` | 返回 browser 指引段（`when_to_use_a_browser`） |
| `bi(list)` | 在 `<user_preferences>` 相邻处补一段 `yi` |

### 聊天模式（Chat mode）的组合模板

同一分片里另有一个 `function Gi({advancedFileAnalysisEnabled, canSaveSkill, canProposeSkills, shellNetwork, model})`，它拼出另一条 `<application_details>`（开头是 `Claude is powering Chat mode, a feature of the Claude desktop app…`），把四个子模板插进 `${o}` `${O.o}` `${O.i.replace("{{settingsOfThisApp}}", …)}` `${O.c}`，后面紧跟 `<scratch_directory>` 等段落：

```js
return `<application_details>
Claude is powering Chat mode, a feature of the Claude desktop app. …
${o}
${O.o}
${O.i.replace("{{settingsOfThisApp}}", () => O.a())}
${O.c}
</application_details>

<scratch_directory>
Claude has a session-scoped scratch directory it can Read, Write, and Edit; …
```

> **推断（未做运行时观测）**：v20 的提示词是**按模型族 + 功能开关在运行时组装**的：同一个 `Gi(...)` 会根据 `advancedFileAnalysisEnabled`、`canSaveSkill`、`canProposeSkills`、`shellNetwork` 四个开关选择不同子模板与 `<shell_access>` 文案。这也解释了为什么段落库里有 560,205 字符，而任一模型、任一开关组合实际发出的提示词只是其中一小部分——本卷**没有**把任一组合的最终字符串跑出来，因此不给"实际提示词总长"的数字。

---

## 5.3 插槽：8 → 16，`{{skillsDir}}` 消失

v20 `DESKTOP_3P_BASE_PROMPT` 里的 16 个插槽（解码后提取）：

```
{{accountName}} {{claudeBehaviorEnd}} {{claudeBehaviorStart}} {{currentTimezone}} {{cwd}}
{{emptyFetchSection}} {{folderSelected}} {{modelIdentity}} {{modelName}} {{promptCacheBoundary}}
{{siteRefusalSection}} {{taskListRule}} {{webSearchRules}} {{whenToUseABrowser}}
{{workspaceContext}} {{workspaceFolder}}
```

| 插槽 | v18（8 个代码块） | v20 |
| :--- | :--- | :--- |
| `{{accountName}}` `{{currentTimezone}}` `{{cwd}}` `{{folderSelected}}` `{{modelIdentity}}` `{{modelName}}` `{{promptCacheBoundary}}` | ✅ | ✅ |
| `{{workspaceFolder}}` | v18 表里提到 | ✅ |
| `{{skillsDir}}` | ✅ | **已不在基础模板中** |
| `{{claudeBehaviorStart}}` / `{{claudeBehaviorEnd}}` | ❌ | **新增**——段落库里 `<claude_behavior>` 的插入位 |
| `{{emptyFetchSection}}` `{{siteRefusalSection}}` `{{taskListRule}}` `{{webSearchRules}}` `{{whenToUseABrowser}}` `{{workspaceContext}}` | ❌ | **新增**——把原先写死的段落变成可开关的插槽 |

> **含义**：v18 的 `{{promptCacheBoundary}}` 仍在；v20 又把"哪些段可以缺席"显式化（`emptyFetchSection`、`siteRefusalSection`、`webSearchRules`、`whenToUseABrowser`、`taskListRule`、`workspaceContext`）。v20 卷不再给出"最终提示词 38,987 字符"这类单一数字——**那条口径已经不存在了**。

---

## 5.4 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E5-1 | 观测 | `app.asar:.vite/build/index.chunk-o96uwg5l.js@56148309`（23,708 B），模板起始字节偏移 4,614 | `DESKTOP_3P_BASE_PROMPT` 18,313 字符 / 186 行 / 16 顶层标签 / 16 插槽；导出 `exports.t=c`、`DESKTOP_3P_BASE_PROMPT:()=>c` |
| E5-2 | 观测 | 同上，顶层标签枚举与嵌套标签枚举 | 16 个顶层段与 v18 记录一致与否见 5.1 |
| E5-3 | 观测 | `app.asar:.vite/build/index.chunk-hfjia915.js@30091446`，字节偏移 133,854 | `var xi={sections:JSON.parse(…)`：94 段 / 560,205 字符；`models` 17 族 |
| E5-4 | 观测 | 同上，`wi()` / `Ti()` / `Ei()` / `Di()` / `bi()` 函数体 | 分段拼装规则 |
| E5-5 | 观测 | 同上，字节偏移 755,086 起 `function Gi({…})` | Chat mode 组合模板与四个开关参数 |
| E5-6 | 观测 | 逐插槽正则 `\{\{[a-zA-Z]+\}\}`（解码后） | 16 个插槽与 v18 对比 |
| E5-7 | 观测 | v5 卷 13 篇 + v18 卷第五篇记录 | 旧口径 38,695 / 38,987 字符，仅作参照 |

<p align="center"><a href="04-本地工具链与可视化服务器.md">← 第四篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="06-差异总表.md">第六篇 →</a></p>

---

---
title: 与 18.19841.1 的差异总表
part: 6
category: 对比
domain: 版本对比
---

<p align="center"><a href="05-系统提示词的分段重构.md">← 第五篇</a> · <a href="README.md">📚 本卷索引</a></p>

# 第六篇：与 18.19841.1 的差异总表

> **技术领域与英文指代**：版本差异（version delta）、基线（baseline）、口径（measurement basis）、复验（re-verification）、未解项（open question）。

---

## 6.1 一张表看完

| 维度 | 18.19841.1 | 20.10192.0 | 判定 |
| :--- | :--- | :--- | :--- |
| 短版本 | `18.19841.1` | `20.10192.0` | 大版本 +2 |
| `versionBase` | `major 18 / commit e3998853… / depth 247126` | **同值 + `roll: 60000`** | **未随版本更新（observed）** |
| `build-stamp.json` | （未记录） | `commitHash 35bae62d… / 2026-12-29T06:59:47Z` | 与 `versionBase.commit` 不一致 |
| Electron / Chromium | 45.4.1 / 156.0.8078.100 | **45.8.2 / 156.0.8078.159** | 小版本升级 |
| `app.asar` | 112,753,888 B | **165,770,540 B** | **+47.0%** |
| `ion-dist.asar` | 224,430,253 B | **187,458,669 B** | **−16.5%** |
| `ion-dist:assets/v1` 文件数 | 7,564 | **6,731** | −11.0% |
| `.vite/build` 文件数 | 889 | **1,080** | +21.5% |
| `.vite` 体积 | 49 MB | **76 MB** | +27 MB |
| `resources/frame` | 32 MB | **44 MB** | +12 MB |
| `compile-cache` | 18 MB | **23 MB / `launch-chunks` 539 文件** | +5 MB |
| 主窗口主样式表 | 338,641 B / 868 token | **394,381 B / 915 token** | +16.5% / +47 |
| `ion` 主样式表 | 2,240,714 B / 1,002 token | **1,746,815 B / 969 token** | −22.0% / −33 |
| `--cds-theme-api` | 1 | **1** | 未变 |
| 涂料三件套 | `--mix`(10) / `--cds-ground-*` / `--cds-wash-ink` | **仍在**；`.ground-fill-*` 7 → **9**（按表面重编） | 已落地并改码 |
| `data-cds` 组件属性 | 48（v5 记录） | **55（主 CSS）/ 81（ion 主 CSS）** | 增长 |
| `@keyframes`（主 CSS） | 56（v5 记录） | **53**（52 个 `cds-*` + `spin`） | −5 老 / +2 新 |
| CSS `linear()` 弹簧 | `--cds-btn-spring`（15 采样） | **消失**；唯一 `linear()` 是 110 点 easing | 结构变化 |
| JS 弹簧元组 | 22（v5 记录） | **15**；四套预设仅剩 `420/28` | 减少 |
| 随包字体 | 系统回退栈（v5 口径） | **8 个 woff2 随主窗口打包**；frame 另有 19 字体 + 16 OFL 家族 | **方向反转** |
| frame 契约 | 132 版 / `0.2.99` | **147 版 / `0.2.114`** | +15 |
| frame 能力 | 27 | **34** | **+7**（server/ui/trace/midi/session/push/scratch） |
| `changes` / `inertChanges` | 97 / 73 | **106 / 83** | +9 / +10 |
| 随包模块 | 21 | **27 条目 / 26 文件** | **+6**（+push/scratch/server/session/trace/ui，零移除） |
| 内核 | kernel + kernel-0.1.x | **4 个**（+kernel-journal / kernel-journal-top） | +2 |
| CDS 规范文档 | 26,372 字符 / 294 行 | **22,328 字符 / 236 行** | **−15.3%**（35 档疑问关闭） |
| Imagine 总纲 | 10,789 字符 / 92 行 | **11,539 字符 / 93 行** | +7.0% |
| `DESKTOP_3P_BASE_PROMPT` | 38,987 字符 / 443 行 / 34 标签 | **18,313 字符 / 186 行 / 16 标签** | **口径变了**（拆分） |
| 段落库 | 无（单体模板） | **94 段 / 560,205 字符 / 17 模型族** | 新增结构 |
| 插槽 | 8 | **16** | `{{skillsDir}}` 消失，+9 |
| visualize 传输 | SDK `InMemoryTransport.createLinkedPair()` | **自研 `createPageMcpServer`**（1,333 B） | **替换** |
| visualize 开关 | 总开关 + web 禁用；`claudeai_imagine_http` 无 | **同**（×3 / ×1 / 0） | 未变 |
| `resources/artifact-libs` | （未记录） | chart.js 4.5.0 / gridjs 5.0.2 / mermaid 11.17.2 | 观测 |
| Electron fuses | 9 条、`--inspect` 关闭（v5 记录） | **9 条、`EnableNodeCliInspectArguments: disabled`** | 复验通过 |

---

## 6.2 本轮对旧卷结论做的复验

| 旧卷结论 | 来源 | v20 复验 |
| :--- | :--- | :--- |
| 0.2.99 = 27 能力 / 97 changes / 73 inert | v18 §3.1 | ✅ 与 `0.2.99/index.json` 完全一致，基线可自洽 |
| 6 个设备能力未随包 | v18 §6.2 | ✅ v20 仍只有契约、无 runtime.hash 模块 |
| `claudeai_imagine_http` 已移除 | v18 §4.1 | ✅ 0 命中 |
| `read_me` 7 个模块 | v18 §4.1 | ✅ 同名 7 个 |
| 9 条 Electron fuse、`--inspect` 关闭 | v5 第 15 篇 | ✅ REA `inspect_electron_fuses`：9 条 fuse，`EnableNodeCliInspectArguments=disabled`、`RunAsNode=disabled`、`EnableEmbeddedAsarIntegrityValidation=enabled`、`OnlyLoadAppFromAsar=enabled` |
| `data-cds` 48 个组件属性 | v5 第 3 篇 | ✅→ 实测**主 CSS 55 / ion 主 CSS 81**，仅记录增量，未做逐名 diff |
| 56 个 `@keyframes`（含 `spin`） | v5 第 4 篇 | 实测主窗口 CSS **53**（−5 老 +2 新）；ion 主 CSS 125（含 72 个非 `cds-`） |
| 22 组弹簧 | v5 第 4 篇 | 实测 **15 组**（扫描 `app/.vite/build`、`ion/assets/v1`、`app/.vite/renderer` 三处 JS）；四套规范预设仅 `420/28` 仍在原位检到 |
| 35 vs 36 档冲突 | v5 README 后续入口 #8 | ✅ **关闭**：v20 官方规范原文 "35-stop grid" 与实测 35 档一致（见 2.5） |

> 本轮**新增**的复验项：Electron fuses 用 REA 做了独立读取（evidence `ev_70a3ecf0…`），结论与 v5 一致，`--inspect` 仍被禁用——因此本卷同样**没有**活体观测，全部结论为静态分析。

---

## 6.3 仍未解决 / 尚未在 v20 复验

1. **运行时行为一律未观测**：`server` / `scratch` / `session` / `trace` / `ui` / `push` / `midi` 六个新能力只有静态证据（文件大小、字符串、契约版本）；`kernel-journal*` 的读写路径未跑通。
2. **版本指纹矛盾**：`versionBase` 停在 v18 的 commit/depth（`major` 18）而 `build-stamp.json` 是新的 `35bae62d…`——未找到生成/校验版本基的代码，不能判断是打包疏漏还是设计如此。
3. **提示词的实际拼装结果未产出**：94 段库 + 17 模型族的组合没有在 Node 里执行求值；`Gi()` 各开关组合的最终字符数未知。
4. **v18 未解清单未闭合的部分**：`AskUserQuestion` 完整 schema（ELF 内）、33 个钩子事件的 CLI 派发点、`W8o()` 来源分类器值域、升级前旧包的系统提示词 diff、`visualize` 引入版本、18 处运行时计算的 `webPreferences`、1803 个运行时拼装的 IPC 通道名——本轮都**没有**重新取证。
5. **字体策略**：随包 woff2 的加载路径（`file://` / asar 内）、是否按主题切换 `--font-*`、是否影响启动时间，未取证。

---

## 6.4 方法学限制

1. **v5 / v18 的载体都不在磁盘上**。应用是原地升级，更新前没有留存 asar。本卷所有"旧值"来自 [`docs/v18.19841.1/`](../v18.19841.1/README.md) 与 [`docs/v5.11492.5/`](../v5.11492.5/README.md) 的**记录值**，对比都是"记录值 vs 实测值"，不是逐字节 diff。
2. **令牌计数口径**：沿用 v18 会话里的命令（去重 `--cds-*` 名字，含引用）。另在 2.1 注明了"只数定义"的替代口径（主窗口 899 / ion 931），两者都给出以免误读。
3. **提示词口径变化**：v18 的单模板数字与 v20 的段落库不可直接相减（见 5.1 的说明框）。
4. **`\u2014` 转义陷阱**：em dash 在 JS 字符串里以 `\u2014` 存储，字面搜索会漏；本卷先解码后检索。
5. **只用静态证据**：fuse 关闭了 `--inspect`，本轮未做任何活体运行观测。

---

## 6.5 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E6-1 | 观测 | 本卷 01–05 篇全部证据项 | 差异表全部行 |
| E6-2 | 观测 | `REA inspect_electron_fuses`，evidence `ev_70a3ecf0…`（Electron Framework，207,142,528 B，sentinel@162,278,444） | 9 条 fuse 状态 |
| E6-3 | 观测 | `contracts/0.2.99/index.json`（27/97/73）与 v18 卷记录比对 | 基线自洽 |
| E6-4 | 观测 | v18 卷 §1.2 / §2.1 / §3.1 / §4 / §5；v5 卷 04 / README 入口表 | 旧值来源（记录值，非重测） |

<p align="center"><a href="05-系统提示词的分段重构.md">← 第五篇</a> · <a href="README.md">📚 本卷索引</a></p>
