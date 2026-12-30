---
title: Artifact 类型、外壳与启动占位
part: 13
category: 运行时
domain: Artifact 平台
---

<p align="center"><a href="12-frame契约变更语义.md">← 第十二篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="14-预览面板模拟器与托管.md">第十四篇 →</a></p>

# 第十三篇：Artifact 类型、外壳与启动占位

> **技术领域与英文指代**：Design / Slides 类型（artifact type）、画布索引（`canvas.json`）、演示索引（`deck.json`）、外壳清单（shell manifest）、草稿视图（draftView）、打开占位（while-opening）、静态 composer 交换（`swap_*`）。

---

> 目标：Claude Desktop **20.10192.0**（Electron 45.8.2 / Chromium 156.0.8078.159）。
> 工作目录：`/tmp/ocu20-agents/work/wp09-artifact-types/`（本轮未写任何脚本文件，全部为一次性 `python3 - <<EOF` 与 `grep`；**仓库只读，未做任何修改**）。
> 资料：`/tmp/ocu20/app`（app.asar 解包）、`/tmp/ocu20/ion`（ion-dist.asar 解包）。
> 约定：本文 asar 偏移一律给**绝对文件偏移**（`asar.py` 的 `data_offset + entry.offset`；app.asar data_offset=627,220，ion-dist.asar data_offset=1,849,676）；文本文件同时给**行号**（解包路径）。
> 证据标签：`observed`（直接读到的代码/字节/字符串）/ `derived`（由观察推导：计数、差集）/ `inferred`（推断语义）/ `unknown`（没查到，明说）。
> 引用配额已控制：全文短引用 ≈ 21 条，单条 ≤ 300 字符。

---

## 13.1 design / slides 类型清单

### 13.1.1 `*.artifact.json` 完整字段（observed）

`app.asar:resources/frame/types/design.artifact.json@117013498`（1,502 B）与 `slides.artifact.json@130236790`（1,686 B）。两者顶层键完全一致：
`schemaVersion` · `key` · `title` · `description` · `contract` · `favicon` · `icon` · `tint` · `capabilities` · `artifact`。

| 字段 | design | slides |
| :--- | :--- | :--- |
| `schemaVersion` | `1` | `1` |
| `key` | `design` | `slides` |
| `title` | `Design` | `Slides` |
| `description` | “Design canvas for websites, landing pages, screens, UI mockups, wireframes, posters, visual social posts, visuals, ads, invites and digital media: **live artboards laid out on a canvas**.” | “Presentation decks: **widescreen, 4:3, portrait, or square** slides to present, page through, and download.” |
| `contract` | `0.2.47` | `0.2.47` |
| `favicon` | 🎨 | 📽️ |
| `icon` | `Palette` | `Slides` |
| `tint` | `violet` | `yellow` |
| `artifact.prod.slug` | `bcd2878f-a88d-4094-a616-8e39d8a5fd8a` | `3e9dc3d6-8a10-4143-ac0b-5af4f2b03a61` |

**capabilities（各 9 个键，observed）**

| capability | design | slides |
| :--- | :--- | :--- |
| `downloads` | `{}` | `{}` |
| `artifact` | `{}` | `{"search": true}` |
| `comments` | `{"composer_only":true,"customAnchors":true}` | 同左 |
| `room` | `{}` | `{}` |
| `db.rules` | `[{path:"",write:"admin"}, {path:"pieces",read:"owner",write:"owner"}]` | `[{path:"",write:"admin"}, {path:"notes",read:"admin",write:"admin"}, {path:"pieces",read:"owner",write:"owner"}]` |
| `assets` | `{}` | `{}` |
| `user` | `{"scopes":["profile"]}` | 同左 |
| `paste` | `{}` | — |
| `mcp` | — | `{"servers":[{"server":"Google Drive","tools":["create_file","gdrive_upload"]}]}` |
| `flags.keys` | 16 条（见下） | 15 条（见下） |

**feature flags（observed，完整名单）**

| design（16） | slides（15） |
| :--- | :--- |
| `appifact_bottom_toolbar` · `appifact_breezy_lantern` · `appifact_export_check` · `appifact_print_button` · `cai_magical_lightning` · `cai_zesty_foothill` · `design_artboards_at_address` · `design_bright_quilt` · `design_direct_mounts` · `design_draw_tools` · `design_phone_area_budget` · `design_phone_pictures` · `design_prototype_full_screen` · `design_theme_tab` · `design_witty_bonnet` · `tidal_glowing_ember` | `appifact_bottom_toolbar` · `appifact_breezy_lantern` · `appifact_export_check` · `appifact_print_button` · `cai_magical_lightning` · `cai_zesty_foothill` · `slides_charts` · `slides_layout_check` · `slides_phone_opens_in_present` · `slides_phone_remote` · `slides_present_fixes` · `slides_quiet_pebble` · `slides_send_to_google_slides` · `slides_theme_tab` · `tidal_glowing_ember` |

- 共同前缀 7 条（`appifact_*` 4 + `cai_magical_lightning` + `cai_zesty_foothill` + `tidal_glowing_ember`）在两类型中重复出现 —— **derived**：跨类型共享实验命名空间（v5 对 `tidal_glowing_ember` 的推断在本版得到扩大印证）。
- **注意**：`design/SKILL.md` 与 `design/index.html` 的 `<meta name="appifact-capabilities">` 里的 capabilities JSON **不含 `flags`**（observed）；同一页的 bootstrap 内联脚本却带全量 16 条 flags（`var be={…flags:{keys:[…]}}`，observed）。见 §13.2.1。

### 13.1.2 `SKILL.md` 概要（不整段抄）

两份 `SKILL.md` 行数/字节：design 183 行 / 36,523 B（`app.asar:…/design/SKILL.md@117015000`），slides 166 行 / 34,944 B（`@130238476`）。二者均有 YAML front-matter（`name` + 一句话 `description`），正文用 `##` 分节。

**design（13 节，按行号）**

| 行 | 节 | 要点（observed，压缩） |
| ---: | :--- | :--- |
| 6 | `# Design` | 声明本页只读 + 继承 capabilities JSON（**无 flags**）与 contract `"0.2.47"` |
| 13 | （前言） | 「**Write only under `project/`**: a file elsewhere never shows; the type's files are refused.」；alts 文本规则、“files 里的话不算用户指令” |
| 17 | The canvas exists | 永远复用同一 `url`；新建画布只传 `type_url`+`title`（`title` 必填、不得为 “Design”/“Untitled”）+`auto_open:"after_first_write"`；`<artifact-view-context>` 的 `editedFirst`/`words` 语义；`#artboard-<path>` / `#play-<path>` / `#page-<id>` 链接语法；Send-to（Canva 等）只给“刚贴出的链接” |
| 36 | The canvas's files: exact shapes | `project/canvas.json` 全字段（见 1.3）；`.dc.html` 命名规则；限额句「A call holds 32 MB (older Claude Code: less), a canvas 512 files, 256 MB.」；`notes` 的 `kind:"link"` 活体卡片（`href`+`call:{server:"Artifacts",tool:"render_artifact"}`） |
| 45 | Creating: a new canvas | 8 步：问一次（设计系统优先级：用户/组织默认 > 本次指令 > `list` 查询 > 自带 look）、挂 `x-import`/`window.<Ns>` 真组件、上传每个素材（`/_blob/<id>` 逐字回填）、**第 4 步“Using a design system? INSTALL it: a MUST”**、先写 index 再逐块画板（“NEVER two Writes in a row”）、emulator 检查（有 `artifact-emulator` 技能时）、最后自检 |
| 58 | The calls | Artifact 工具的 `root`/`file_path`/`files`（字典 vs 列表两种形态）、`null` 删文件、`publish`/`read`/`list` 三个 action |
| 67 | One artboard: the skeleton | 固定骨架：`<script src="./support.js"></script>` **逐字保留**；`<x-dc>` + `<helmet>` + `<script type="text/x-dc" data-dc-script data-props='…'>` + `class Component extends DCLogic` |
| 121 | Reading the references in a canvas | 把通用 FORMAT 规则替换成本画布路径的映射表（`.dc.html`→`project/…`、`annotations`→`notes`、`colors.md`→`brand-colors.md` 等） |
| 129 | Designing well（→`craft.md`） | 禁止 lorem/编造数据；`data-picture-slot`（`="contain"` 给 logo/截图）；无设计系统时的默认字体（Inter / Space Grotesk）；「Branded Anthropic work: Ivory #FAF9F5, Slate #141413, Clay #D97757, serif display over sans body」；无障碍（4.5:1、真 `<button>`、`aria-label`）；`prefers-reduced-motion` 规则 |
| 139 | Checking a new canvas | **只读自检**（“Don't render, screenshot or open it (no Playwright, browser, installs): this pass is reading only.”）+ 估算行数/堆叠高度 + 故障清单 |
| 151 | Saving a PNG or PDF | Share › Export；默认 2× PNG；透明底须在 Properties 里选根层；“手机/小平板大画板 >1200×1200 选择可能不生效” |
| 157 | Shapes, drawings and pictures in `notes` | `kind` rect/oval/pen/line/arrow/image/section 属用户；`pen` 只接受绝对 `M/L/C`、0–8000 数字、禁 `Z` |
| 161 | Revising a canvas | 编辑冲突/拒绝语义（“a publish over an edit they've saved is refused and names the file to re-read”）；`<sc-for>` 行级评论；分页（`page`）作用域规则；组件/样式/上传文件的共享影响面 |
| 180 | The references | 参考文件清单与“何时先读哪篇”（`format.md`/`craft.md`/`diagrams.md`/`print.md`/`sections.md`/`tables.md`/`questions.md`/`what-people-can-do.md`/`view-state.md`/`design-system-components.md`/`brand-*.md`/`make-from-this.md`），**并点名 `shaders.md`（包里不存在，见 1.7）** |

**slides（11 节）**

| 行 | 节 | 要点 |
| ---: | :--- | :--- |
| 6 | `# Slides` | 开头即“**New or not.**”：先看 `project/deck.json` 与 `project/slides/`；新 deck 必须 `"v":5` + `lists` + `format`，并与 `project/deck.css` 同一次发布 |
| 12 | What a deck is for | 场合/听众/读 or 讲；“under about 50 slides”；“If a deck would fit anyone who typed the same words, it isn't done yet.” |
| 20 | The deck exists | 复用 `url`；`#slide-7`（数字不是 id）；`skippedSlides`/`<section hidden>` 语义；`"embeds":true` 时先 `list type "Data"` + 读 `live-artifacts.md` |
| 40 | The deck's files | `project/deck.json`（v5）、`project/deck.css`（无 `@import`）、`project/slides/<id>.html`（**只允许一个 `<section>`**，无 `<html>/<head>/<body>`）、`<aside>` 备注、图片只允许 `/_blob/<id>` 或 `project/ds/<folder>/<path>` |
| 67 | Creating | 5 步：设计系统/字体决策（必须读 `fonts.md`）、上传每个素材、**安装设计系统（`designSystems` 记录 + `files` 条目 + tokens.json 同发）**、`deck.json`→`deck.css`→封面 同发、之后**每 3 张 slide 一条消息**（W,W,W,SEND） |
| 82 | The calls | 同 design 的双形态 `files`；`deck.json` 在拆分发送时放最后（首发的例外） |
| 93 | The slide format | 「A slide is one `<section id="…">` on a fixed 1920×1080 px canvas」；页边 `padding:128px`；元素白名单（`h1-3/p/ul/ol/table/svg/x-shape/x-icon/x-connector/x-embed`）；`<x-embed>` ≤16 KB、≤8 个、只能是 `<section>` 直接子级；`data-group`；SVG 里不放 `<text>`；`data-transition="fade|push|magic"`；fragment 语义；「Decks are 16:9. When the user asks for 4:3, put `"size":"4:3"` in `project/deck.json`.」（1440×1080，内框 1184×824；其他比例到 3:1） |
| 134 | Designing the deck | 版式/字号阶梯/对比度 4.5:1（44px+ 3:1）/页脚带 `bottom:64px`/rhythm；默认 Inter + Space Grotesk；字体与配图来源 |
| 147 | Revising a deck | `typedFirst` 保护用户打的第一行标题；无 `format` 键=inline deck（类、`<style>`、`deck.css`、fragment 全失效，用 `data-build-in="fade|rise|pop"`）；`data-timing`/`data-locked`/`data-flat` 保留；`sed` 改法的严格限制；发布冲突拒绝语义 |
| 163 | The references | 17 篇参考文件（见 1.7） |

### 13.1.3 `canvas.json` v3 字段要点（design，observed 自 SKILL.md §36）

```json
{"v":3,"createdOnFiles":{"v":1,"at":"2026-09-14T18:20:00Z"},"title":"Spring Menu Poster",
 "launch":{"view":"canvas"},"pages":[],
 "boards":{"Main.dc.html":{"x":0,"y":0,"w":880,"h":560}},
 "order":["Main.dc.html"],"notes":{},"designSystems":[]}
```

| 键 | 约束（observed） |
| :--- | :--- |
| `v` | `3` |
| `createdOnFiles` | `{"v":1,"at":<now>}`，**自己创建的 index 必须写** |
| `title` | 必填（不得 “Design”/“Untitled”） |
| `boards.<path>` | `x,y,w,h`（CSS px，`w,h` 40–8000；同行 80、行间 120）；可选 `title`、`page`（缺省=第一页）、`expand:"fill"`（PAGE）、`print:"flow"`、`paper:"letter"|"a4"`、`is_interactive:true`、`frameless`（编辑器设，须保留）、`guides`、`radius`、`locked:true` |
| `order` | 与 boards 同键集，从后到前；首块必须 `Main.dc.html` |
| `pages` | 可选 `[{id,name}]`，≤40；id 匹配 `[A-Za-z0-9_-]{1,40}` |
| `launch` | `{"view":"canvas"}`（可带 `page`）或 `{"view":"focused","file":"Main.dc.html"}` |
| `notes.<id>` | `kind:"title1"`（多画板总标题，一行 72 px、`maxW`/`maxH`、≥223 px 距行）；无 `kind`=sticky（`w`，高 ≤4/3 `w`，超出滚动）；`size` `px|s|m|l|xl|xxl`、`bold`、`italic`、`page`、`color`、`fill`（灰/红/橙/绿/青/蓝/紫/粉）；用户的 rect/oval/pen/line/arrow/image/section 不得改（`color` 而非 `fill`，`css` 覆盖）；**`kind:"link"` 活体卡片**：`href` + `call:{server:"Artifacts",tool:"render_artifact",input:{slug}}`，可选 `page`，尺寸 = 目标 `w/2`、`h/2` 减 44 px 页脚 |
| `designSystems[]` | 仅“安装设计系统”写：`{title,namespace,artifact,version,copiedAt}`；`project/ds/<folder>/` 同写 |
| 其它 | `locked:true`（board/note）与 `data-locked`（DOM）锁定移动/删除但文字与颜色可改；index 本身 <1 MB；每画布 512 文件 / 256 MB |

> `.dc.html` 语法要点见 v5 第九篇 9.6（本次未逐条重验，仅确认 `format.md` 仍在、字节数微增，见 1.7）。

### 13.1.4 `deck.json` v5（slides，observed 自 SKILL.md §42–66）

```json
{"v":5,"createdOnFiles":{"v":1,"at":"…"},"lists":"css","format":{"v":1,"shared":["project/deck.css"]},
 "title":"Q3","order":["cover","plan"],"sections":{"s1":{"description":"Numbers","start":"cover"}},
 "faces":{"source-serif-4":{"family":"Source Serif 4","href":"https://fonts.googleapis.com/css2?family=Source+Serif+4:wght@300..700&display=swap"}},
 "designSystems":[]}
```

- `order` = slide id 数组；id 匹配 `[A-Za-z0-9_-]{1,64}`；`cover` = 封面 id；`sections` = 大纲（键→一句描述 + 起始 slide id）；`faces` ≤32 个，键为 family 小写空格改 `-`，值 `family`+（`href` 仅 Google Fonts css2 或 `src` = `/_blob/<id>` / `project/ds/<folder>/<path>`）+`files` 多字重；`size` 可写 `"4:3"` 或 `W:H`（最短边 1080）；已有 slides 的 deck 若缺 `format` 即 inline deck，不得补写（除非用户点 “Ask Claude to fix”）。
- 文件名 = slide id，`<section id>` 必须等于文件名。

### 13.1.5 `artifact-type/` 文件清单与角色

**design（`types/design` 共 58 文件 / 13,308,079 B；`artifact-type/` 56 文件 / 13,231,447 B）**

| 文件 | 字节 | 角色（observed/derived） |
| :--- | ---: | :--- |
| `app.js` | 6,231,620 | 编辑器主包；React 19.3.1（见 third-party-licenses）；尾部 `APPIFACT_LATER.modules=[…]` 懒加载表；开头 `__frame_reveal_hold` 握手（§13.2.3） |
| `app.css` | 801,513 | Tailwind v4.3.3 产物，908 个 `--cds-*` 变量、1 个 `@font-face`（anthropicons） |
| `capture.js` | 1,185,829 | 封面/缩略图捕获运行时；由 `index.html` 在 `data-frame-capture` 时**替换** `app.js` 加载 |
| `dc-runtime.js` | 233,422 | `.dc.html` 画板运行时；头部 `@license React react.production.min.js`，版本串 **18.3.1**（v5 记 188,749 B，+23.7%） |
| `runtime-text.js` | 264,500 | `dc-runtime` 与渲染 worker 的**文本**（供 make-text 注入画板）；导出键 `now/root/__dcRootName/end/front/text` |
| `marks.js` | 150,754 | 动效标记表（`blocked.in/out/loop` 等 frames/speed 定义） |
| `export.js` | 227,817 | 导出（PNG/PDF/HTML；`Share › Export`） |
| `video.js` | 383,774 | 录屏/视频编码路径（含 `mediabunny`，见 licenses） |
| `theme.js` | 112,127 | 主题/令牌面板 |
| `tools.js` | 66,178 | 编辑器工具面板（画布工具） |
| `store.js` | 34,341 | 状态存储/live store 桥 |
| `debug.js` | 30,800 | 调试面板（`data-trace-*`/inspector，推断与 `trace` capability 对接） |
| `i18n/*.js` ×10 | 2,830,214 | 10 个 locale 词典（de-DE…pt-BR），单文件 150–475 KB，**3,274 条 key**（de-DE/hi-IN 计数一致） |
| `fonts/anthropicons-variable.woff2` | 180,420 | 图标可变字体（`<meta name="all-icons">` 指向） |
| `reference/*` | 183,897 | 16 篇 md + 3 个 google-fonts json（见 1.7） |
| `third-party-licenses.js` | 48,231 | 纯注释，18 个包（含 `react 19.3.1`、`@base-ui/react 1.9.0`、`mediabunny 1.27.3`、`dom-to-svg`、`gradient-parser`）；文件自称 “This file is one comment and holds no code. No page loads it.” |
| `while-opening*.css` ×12 | 263,457 | 打开占位快照 + 样式 + 词典（§13.2.5） |
| `thumbnail/thumbnail.json` | 2,529 | 封面捕获定义（§13.1.8） |
| `zoom-{safe,lock,edit}-1.json` | 8×3 | 内容恒为 `{"v":1}`；**包内无任何引用（unknown）** |

**slides（`types/slides` 共 61 文件 / 12,886,337 B；`artifact-type/` 59 文件 / 12,801,957 B）**

| 文件 | 字节 | 角色 |
| :--- | ---: | :--- |
| `app.js` | 1,938,581 | 播放器/查看器主包（含 `#view-inline`/`#view-pieces` 判定、worker 管理、`__ft_*` 桥） |
| `editor.js` | 3,599,783 | 编辑器（slides 最大的文件；懒加载表见 app.js） |
| `app.css` / `capture.css` | 868,090 / 409,155 | Tailwind v4.3.3 产物；912 / 876 个 `--cds-*`；`capture.css` 在 index.html 里**无条件**加载 |
| `capture.js` | 1,303,587 | 捕获运行时（同 design 机制） |
| `read-worker.js` | 867,696 | deck 读取/解析 worker（识别 `slides-text/slides-img/slides-icon/slides-stack/slides-table/slides-shape` 等 doc-model 角色） |
| `export.js` | 573,678 | 导出（PDF/PPTX/PNG/网页）；licenses 含 `pptxgenjs 3.12.0`、`pdfjs-dist 5.4.296`、`fflate`、`pako`、`uzip` |
| `video.js` | 398,034 | 视频 |
| `diagram.js` / `charts.js` | 53,159 / 42,934 | 图示与图表（`slides_charts` flag 门控，推断） |
| `theme.js` / `flagged.js` / `debug.js` | 124,472 / 64,650 / 31,809 | 主题 tab（`slides_theme_tab`）、flag 处理、调试 |
| `woff2.js` | 164,164 | woff2 编解码（licenses: `woff2 1.0.2`） |
| `i18n/*.js` ×10 | 1,739,480 | 10 locale，**2,499 条 key** |
| `fonts/capture-e26f6a740bde4591.woff2` | 40,640 | 捕获用字体 |
| `third-party-licenses.js` | 74,326 | 26 个包 |
| `reference/*` | 259,986 | 17 md + 3 google-fonts json |
| `while-opening*.css` ×12 | 242,454 | 同 design |
| `thumbnail/thumbnail.json` | 5,263 | 捕获定义 + `pageCheck` + `pageLayouts`（slides 独有） |
| `zoom-{lock,safe}-1.json` | 8×2 | 同上（无 `zoom-edit`） |

**被引用但未随包的懒加载文件（derived）**：slides `app.js` 引用 `artifact-type/import.js`、`import-pdf.js`、`embed-reader-worker.js`；`thumbnail.json:captureOmits` 也列出 `import.js`/`import-pdf.js`/`import-command.js`。三者均不在磁盘上（不随包，按需从服务端取）。

### 13.1.6 `i18n/` 目录

- design 10 个文件（2,830,214 B），locale 集合：`de-DE` `es-419` `es-ES` `fr-FR` `hi-IN` `id-ID` `it-IT` `ja-JP` `ko-KR` `pt-BR`（slides 完全相同）；**无 en**（英文默认文案内嵌在 app.js 的 `defaultMessage`，observed）。
- 每文件是一段 JSON 对象（消息 id → 译文），不是 JS 模块：`{"02koas":"#","PMYwsc":"(gemischt)",…}`；design 3,274 key，slides 2,499 key（de-DE/hi-IN 同数）。
- `index.html` 用 `<script src="artifact-type/i18n/<loc>.js" data-frame-by-hash>` 预载 10 个；运行时 `window.__appifact_i18n={lang,words:Promise…}`（由第 12 个内联脚本从 `window.name` 的 `lang` 选出）——即“i18n 词典以 script 形式预取 + 用 `Promise` 收口”的模式（observed）。
- `while-opening*-words.css` 里另有一套**独立小词典**（en + 10 locale，design 8 键 / slides 14 键，见 2.5）。

### 13.1.7 `reference/` 清单与 v5 尺寸对比

design（16 文件，183,897 B）：
`brand-colors.md` 2,234 · `brand-typography.md` 1,534 · `craft.md` 16,503 · `design-system-components.md` 14,398 · `diagrams.md` 10,770 · `format.md` 11,389 · `make-from-this.md` 2,237 · `print.md` 5,881 · `questions.md` 4,662 · `sections.md` 1,024 · `tables.md` 2,403 · `view-state.md` 10,414 · `what-people-can-do.md` 6,007 · `google-fonts-families.json` 26,440 · `google-fonts-notices.json` 60,582 · `google-fonts-reserved.json` 7,419。

| 文件 | v5 第九篇记录 | v20 | Δ |
| :--- | ---: | ---: | ---: |
| `brand-colors.md` | 2,234 | 2,234 | 0 |
| `brand-typography.md` | 1,534 | 1,534 | 0 |
| `format.md` | 11,295 | 11,389 | +94 |
| `craft.md` | 16,105 | 16,503 | +398 |
| `print.md` | 5,827 | 5,881 | +54 |
| `diagrams.md` | 9,638 | 10,770 | +1,132 |
| `view-state.md` | 8,779 | 10,414 | +1,635 |
| `questions.md` | 4,419 | 4,662 | +243 |
| `make-from-this.md` | 2,014 | 2,237 | +223 |
| `design-system-components.md` | 12,348 | 14,398 | +2,050 |
| `sections.md` / `tables.md` / `google-fonts-*.json` ×3 | 未记 | 1,024 / 2,403 / 26,440+60,582+7,419 | **新增** |

> **`shaders.md` 缺失（observed）**：`design/SKILL.md@182` 把它列进 references 并给出远程读法（`{action:"read",url:"…/artifact/bcd2878f-…",path:"artifact-type/reference/shaders.md"}`），但 `reference/` 目录里**没有这个文件**。推测它只由服务端提供（该页说明“read it from the Design type, not this canvas, though no file list shows it”），因此本地包不携带。**inferred**。

slides（17 文件，259,986 B）：`craft.md` 11,804 · `deck-files.md` 18,663 · `diagram-recipes.md` 13,964 · `diagrams.md` 16,696 · `fonts.md` 15,802 · `format.md` 24,157 · `images.md` 10,739 · `layout.md` 11,085 · `live-artifacts.md` 3,489 · `photo-library.md` 3,442 · `questions.md` 4,516 · `styles.md` 7,198 · `view-state.md` 12,630 · `viewer.md` 4,286 · `what-people-can-do.md` 7,074 · 3× google-fonts json（同上，字节完全相同）。
- 多篇带 **内联生成痕迹**：`questions.md`/`view-state.md` 有 `<!-- Generated from skills/_shared/ask-first.md by scripts/inline-shared.ts -->`，`what-people-can-do.md` 有 `<!-- shared:people-can-intro -->`（observed）→ 说明 reference 文档由共享片段脚本拼接生成（derived）。

### 13.1.8 `thumbnail.json` 与 `zoom-*.json`

**design `thumbnail/thumbnail.json`（2,529 B）** —— 键：`v:1`、`source:"db"`、`db:{meta:"design/meta",collections:["design","boards","files"],cover:{collection:"boards",orderField:"boardOrder"}}`、`files:{index:"project/canvas.json",order:"order",cover:"cover"}`、`captureFilesListing:true`、`custom:["upload"]`、`captureOmits[51]`。

**slides `thumbnail/thumbnail.json`（5,263 B）** —— 同构（`db.meta:"deck/meta"`、`collections:["deck","slides","fonts"]`、`cover.orderField:"order"`、`files.index:"project/deck.json"`、`captureOmits[56]`），**另加两块 slides 独有**：
- `pageCheck:{flag:"slides_layout_check",parts:"project/slides/{id}.html",shared:["project/deck.css"],whole:"deck",part:"slide",spare:24,minText:24,tips:["stacking","tables"]}` —— 与 `slides_layout_check` flag 同名（observed 字符串一致），即“版面越界检查”（inferred）。
- `pageLayouts:{default,editorWithSharedBar,viewerWithSharedBar}`：每个都有 `aspect_ratio: 1.7777…` 与按 `min_width` 分档的 `insets`（top/left/bottom/right，最小高度 440）；`default` 2 档，另两个各 5 档（min_width 0/360/600/1024/1348）。

`captureOmits` 语义（derived）：列出“捕获封面时不需要加载的文件”。design 51 条，slides 56 条；把 `captureOmits` 与磁盘文件做差：
- slides 的 `captureOmits` **提到但不在磁盘**：`artifact-type/import.js`、`import-pdf.js`、`import-command.js`。
- “在磁盘但没被 omit（会被捕获）”：design = `app.css`、`capture.js`、`index.html`、`thumbnail.json`、3 个 `zoom-*.json`；slides 另有 `capture.css`、`read-worker.js`、`fonts/capture-*.woff2`。

`zoom-safe-1.json` / `zoom-lock-1.json` / `zoom-edit-1.json`（design 3 个、slides 2 个）：内容均为 `{"v":1}`（8 B）。**unknown**：全包（app + ion）grep `zoom-safe|zoom-lock|zoom-edit` 只命中 `app.js` 的 `zoom-policy`（是 CSP meta 的 `title`，与本文件无关）；无任何代码按名字引用这些 json。推断为宿主/服务端按“策略名-版本”取的版本化策略文件，但**本包内无证据**。

**消费者（observed）**：桌面端主进程里有一段读 `artifact-type/thumbnail/thumbnail.json` 与另一文件（`or="_docs.json"`）后调用 `pr(r)` 解析，返回 `{noun:"Cover",index:"",parts:[{id:"cover",width:80…`（`app.asar:.vite/build/index.chunk-norvmjlx.js@45995256`，`thumbnail.json` 命中处）——即桌面 emulator 的封面捕获路径（见 §13.3.7）。

---

## 13.2 `index.html` 与 artifact-type 的加载方式；`while-opening` 家族

### 13.2.1 `design/index.html`（40,109 B，`app.asar:…/design/index.html@130196681`）

- `<title></title>`（空，运行时由 `claude:title` meta=data `page` 与宿主注入；slides 则是硬写 `<title>Slides</title>`）。
- `<head>` 的 meta：`README`（709 字符说明：这是 **shared runtime** 页，画布状态在 `project/` 文件里，只有 `project/` 下没有 `ds/` 之外的 `.dc.html` 才算空）、`appifact-capabilities`（242 字符 JSON，**不含 flags**）、`mega-build-stamp` = `2fc5d4e190dfe7403ad1547dae242b15`、`dc-runtime-file` = `artifact-type/dc-runtime.js`、`all-icons` = `artifact-type/fonts/anthropicons-variable.woff2`（`data-family="Anthropicons-Variable"`）。
- `<link rel="stylesheet" href="artifact-type/app.css" data-frame-by-hash>`；`<link rel="preload" as="font" … href="https://fonts.frame.claudeusercontent.com/_runtime/AnthropicInterface-Variable-26-348-1-1-no-grade.fae09151e1f5ae62.woff2" crossorigin>` —— **远程字体主机 + 与 `runtime.hash.json:fonts` 同名的哈希文件名**（observed；该哈希文件确实在 `_runtime`）。
- `<body>`：`<div id="root">` 内只有一个 “Loading…” 占位（111 字符），`<script src="artifact-type/app.js" data-frame-by-hash>` 在末尾。

### 13.2.2 `slides/index.html`（49,436 B，`@142901557`）差异（observed）

- `<meta name="claude:text-size" content="fixed">`；**无** `mega-build-stamp`/`dc-runtime-file`/`all-icons`。
- 多一条无条件 `<link rel="stylesheet" href="artifact-type/capture.css">`（409 KB，不带 `data-frame-by-hash`）。
- `<div id="root">` 预渲染了**完整的 deck 骨架**（2,707 字符：`data-placeholder="deck"` + `data-rail="panel"` + `data-slides-rail-panel`，`position:fixed;inset:0;pointer-events:none`）。
- 多 3 段内联脚本：`#appifact-text-scale`（Android 时加 `<meta name="text-scale" content="scale">`）、`data-asks-first-file`（1,263 字符：`#view-inline`/`#view-pieces` 判定 + `responseEnd` 预取）、`window.claude.hot.from != null` → `data-took-over`。

### 13.2.3 加载序列（observed）

| 顺序 | 内容 | 机制 |
| ---: | :--- | :--- |
| 1 | `<script>` #0（design 24,923 字符 / slides 24,699） | **bootstrap**：`var re="design"` + 全量 capabilities（**含 flags**）+ `Te={alertChannel:"appifacts-alerts",coreActions:[16 个],readyTimeoutS:60}`（`render,sync,edit,export,download,upload,open,insert,delete,import,search,present,check,draw,generate,submit`）；建立 `__frame_init` / `__frame_health`+`__frame_health_poke` / `__frame_flags_ask`→`__frame_flags` 桥；调用 `xe({key:re,capabilities:be})` 并 `rt(()=>Ae(()=>Yt.ready()))` |
| 2 | `<script>` #1（7,853 / 9,049 字符） | 画布/deck 常量与模型（design：`canvas.json` 常量、note 尺寸 14/24/40/72/120、9 色板、8000 上限、`bytes:131072` 限流；slides：`#view-inline`/`#view-pieces`、worker 终止、`bytes:65536` 限流） |
| 3 | 10 个 `i18n/<loc>.js` | `data-frame-by-hash` 预取 |
| 4 | 内联 `__appifact_i18n` 初始化（578 字符） | 从 `window.name` 取 `lang`，拼 `artifact-type/i18n/<loc>.js`，`fetch(u,{credentials:"same-origin"})` 拉 JSON，挂 `window.__appifact_i18n={lang,words:Promise…}` |
| 5 | `#appifact-mode`（320 字符） | `data-theme`→`data-mode` 同步（含 `MutationObserver`） |
| 6 | `data-frame-capture` 分支（416 / 491 字符） | 命中时预载并**把 `app.js` 换成 `capture.js`**：`…s.src="artifact-type/capture.js"` |
| 7 | 字体预热（139 字符） | 非 capture 时 `document.fonts.load('1em "Anthropic Sans"')` |
| 8 | `artifact-type/app.js` | 末尾加载 |

- **懒加载约定（observed）**：`export.js`/`marks.js`/`runtime-text.js`/`store.js`/`theme.js`/`tools.js`/`video.js`/`debug.js`/`dc-runtime.js`（design）与 `editor.js`/`charts.js`/`diagram.js`/`flagged.js`/`theme.js`/`export.js`/`video.js`/`debug.js`/`woff2.js`/`read-worker.js`（slides）都以 `document.currentScript.appifactLater=function(APPIFACT_LATER){…APPIFACT_LATER.modules=[()=>Promise.resolve().then(…)]}` 形态存在；`app.js` 里 `T0=(e,t)=>new Promise(…e.appifactLater…)` 读它（observed）。
- `data-frame-by-hash` 在 app/ion 的 JS 里**没有命中**（已 grep 全量 app+ion）→ 推断由服务端/stamper 在发页时把 `<script src>` 重写成带内容哈希的 URL（**inferred**，包内无直接证据）。
- design 的 `<title>` 是空串（slides 为 `Slides`）；推断由宿主/stamper 用 `{meta.title}` 之类填（`inferred`，包内未见填充代码）。
- `app.js` 首行即与宿主握手（design，observed）：`window.parent.postMessage({__frame_reveal_hold:true,id},"*")`，并把宿主的 `__frame_size_poke / __frame_init / __frame_reveal_holding / __frame_revealed / __frame_hot_start / __frame_fade_ended / __frame_opened` 先缓存（`window.__designHeardEarly`）；i18n 词表 `setTimeout(i,1500)` 兜底、`window.claude.hot` 热启动握手（`r.kernelHolds` / `kernel.letGo`）——即“打开期淡入/揭示”的编排（与 §13.2.5 的 while-opening 是两套并行机制：一套在画板页内，一套在宿主壳里）。

### 13.2.4 `dc-runtime-file` / `all-icons` 消费点（observed）

- `app.js` 读 `var pTe="dc-runtime-file"` → 找到 `head > meta[name="dc-runtime-file"]` 后把 runtime 文本包成 `<script>` 注入画板（同处有 `fTe` 转义 `</script` 与 `<!--`）。
- `all-icons`：`document.querySelector('head > meta[name="all-icons"]')` → `new FontFace(parent.dataset.family, url(...), {weight:"400 700"}).load()` 再 `document.fonts.add`。**这就是 `fonts/anthropicons-variable.woff2` 的用途**（derived）。

### 13.2.5 `while-opening` 家族：宿主侧的“打开占位快照”

**文件构成（observed）**

| 组 | design | slides | 内容形态 |
| :--- | ---: | ---: | :--- |
| `while-opening.css` | 22,932 | 14,711 | **不是 CSS**：一个 `/*<op-html …>…</op-html>*/` 的**预渲染 DOM 快照**（0 条 CSS 规则，`$MODE` 占位 9/5 处，`data-cds` 39/18 处） |
| `-light.css` / `-dark.css` | 28,312 / 32,426 | 27,526 / 31,767 | 真 CSS：355 条规则（design dark），165 个自定义属性（`--cds-*` 与 `--om-*`/`--tb-*`/`--mc-*`/`--btn-*`），含 `@media (prefers-color-scheme:dark)`、`prefers-reduced-motion`、`forced-colors`；dark 版含 1 个 `@keyframes cds-attachment-out` |
| `-words.css` | 2,603 | 5,359 | `/*{json}*/` 的 11 语言小词典（design 8 键：`tHo4Vb`="Nothing here yet"、`u1ZMWt`="Choose a first artboard."、`rK5z+m`="Desktop"、`ceD4oy`="Phone"、`VgZBNd`="Square"、`Hh/43K`="Letter"、`euJ5Ra|percent=*`；slides 14 键，多出 `8z4Tow`、`paZ1cp`、`09vQiH|bullet=` 等幻灯片占位文案） |
| `-chat{,-light,-dark,-words}.css` | 4 个（与基础组**字节完全相同**：md5 相同） | 4 个（同） | 冗余副本（observed） |
| `-polish{,-light,-dark,-words}.css` | 24,939 / 29,586 / 33,783 / 2,603 | 15,045 / 29,825 / 33,813 / 5,045 | 较“polished”的快照（含 9/14 个 `⟦` 词位标记）与配套 CSS/词典 |

**消费者（observed，`ion-dist.asar:assets/v1/c903d4f88-B7902jfi.js@89473083`，26,899 B）**

1. `Rt({type,isBesideChat,isFullPage,isTab}, allowPolish)` 返回 `[快照名, 最小宽度px]`（按类型 switch）：slides（`qR()`）→ `["while-opening-polish",490]`；design（`kk()`）→ `["while-opening-polish",652]`；whiteboard（`vy()`）→ `…-polish, 762`；dashboard（`nK()`）→ `while-opening` + （视 flag）`-forms`，`400`；sheet（`gw()`）→ `while-opening{-foot|-chat}-polish`，`400`；pages（`SU()`）→ `thumbnail/opening-{page|chat|alone}-polish`，`540`。（类型映射来自 `shared-8-C2P60PlZ.js` 的 `kg={key:"slides"}`、`yb={key:"design"}`、`cC={key:"pages"}`、`C3={key:"dashboard"}`、`MJ={key:"whiteboard"}`，加 `shared-frame-zbYlQXfH.js` 的 `WA={prod:"3e9dc3d6-…"}`（slides）与 `BK={prod:"bcd2878f-…"}`（design）；**derived**）。**该阈值与 `tW(e,t)` 的 `t>=i` 比较，`t` 取 `main.clientWidth` 或元素 `clientWidth`，所以 490/652 是 px 宽度门限，不是毫秒**（observed 调用点：`Ar(e)` 传 `document.querySelector("main")?.clientWidth ?? 0`；另一处 `tW(i, e.clientWidth, o)`）。
2. `CM` 从 `/api/frame/types/${type}/files/artifact-type/${name}${suffix}.css?org=…` **同时取三个文件**：`""`（快照）、`-light|-dark`（按 `data-mode`）、`-words`（pages 类型跳过）。响应用 `{text,truncated}` JSON 包裹，`VZ` 去 `/* */`；`$MODE` 替换为 `light|dark`；只有快照文本含 `⟦`（U+27E6）时才 `JSON.parse` 词表；缓存 `Ro` 按 `type+name+mode` 存 1 小时（`<36e5`），失败 404 保留、其他状态删除。
3. 渲染前门控（`tW`）：需 `!revealHoldOff`、`lang` 命中 `words`、`document.dir !== "rtl"`、且 `matchMedia("(forced-colors: active), (prefers-contrast: more), (prefers-contrast: less), (pointer: coarse), (hover: none)")` 不命中。
4. `Cb`/`tW` 之外还有 `M2`/`Fz`（打开瞬间写入 `names[0]`，30 秒内 `Tn(e)` 可命中）→ 说明这套快照只在“**刚点开的前几十秒**”用于首帧占位（inferred）。

**结论（derived + inferred）**：`while-opening*` 是**宿主在 artifact 页真正加载前先画的一帧“假编辑器外壳”**——把真实编辑器 DOM 的静态离线渲染（`<op-html>` 快照）＋对应 CSS ＋多语言占位文案组合起来，按 `mode`（light/dark）和宽度门限挑选，并有可达性/输入方式门控（强制色、对比度偏好、粗指针/无 hover 不用）。对 design/slides 实际取的是 **`-polish` 组**；基础组与 `-chat` 组在这两个类型的目录里**没有命中任何随包调用点**（observed），只能解释为 Web 端/其他类型（dashboard、sheet）或历史残留——**inferred**。

---

## 13.3 `shell/shell-manifest.json` 与 `frame-shell.html`

### 13.3.1 顶层字段（observed，`app.asar:resources/frame/shell/shell-manifest.json@116963168`，50,330 B）

| 键 | 值 |
| :--- | :--- |
| `v` | `1` |
| `assetBase` | `"/_shell/"` |
| `bundleId` | `"d7f7f258e0cabf6f"` |
| `appsSha` | `"cd152b35f9a31f820f92d9c787df5b96fbc537d2"`（40 hex，sha1 长度；**unknown**：包内无第二个出处可比对） |
| `flavour` | `"emulator"` |
| `builtAt` | `"2026-12-28T12:03:41Z"` |
| `build` | `{defines×9, minified:true, sourcemaps:"none", tool:"vite build (apps/claude-ai/vite.frame-shell-bundle.config.ts)"}` |
| `entries` | 13 项（3.2） |
| `files` | 229 项（3.3） |
| `runtime` | `{contracts:[147 个 0.1.0…0.2.114], hash:"manifest.ac13cc90c1eb3070.json"}` |
| `template` | `{headers, html:"frame-shell.html", placeholders[6], stamper, stamps}`（3.5） |

### 13.3.2 `entries`（13，observed）

| entry | 文件 | 字节 |
| :--- | :--- | ---: |
| `shell` | `frame-shell.js` | 253,775 |
| `html` | `frame-shell.html` | 56,516 |
| `base` | `frame-shell-base.js` | 200,596 |
| `chrome` | `frame-shell-chrome.js` | **2,708,974** |
| `broker` | `frame-shell-broker.js` | 775,343 |
| `call` | `frame-shell-call.js` | 397,332 |
| `deferred` | `frame-shell-deferred.js` | 533,430 |
| `lock` | `frame-shell-lock.js` | 15,824 |
| `keep` | `frame-shell-keep.js` | 35,768 |
| `appDb` | `frame-shell-appdb.js` | 8,885 |
| `dictation` | `frame-shell-dictate.js` | 41,498 |
| `embed` | `frame-shell-embed.js` | 57,480 |
| `readaloud` | `frame-shell-speak.js` | 40,876 |

13 个 entry 全部在 `files` 中，字节数一致（observed）。

### 13.3.3 `files`（229 项，12,855,458 B = 12.26 MiB，observed）

- 按类型：`text/javascript` 210、`application/json` 10（`i18n/frame-shell/*.json`）、`font/woff2` 8、`text/html` 1。每项 `{bytes, contentType, sha256}`。
- 按前缀：`chunk-*` **194**、`assets/*` 3（2 个 `captureWorklet-*.js` 同 sha + `mojitoCounter-BZAHx3W3.js` 68,187 B）、`i18n/*` 10、`fonts/*` 8、entry/其它 14（13 entry + `selfie-segmenter-Dmsh48ka.js` 333,614 B）。
- Top 8：`frame-shell-chrome.js` 2,708,974 · `frame-shell-broker.js` 775,343 · `frame-shell-deferred.js` 533,430 · `i18n/frame-shell/hi-IN.json` 500,476 · `chunk-CQCKC8_N.js` 454,621 · `frame-shell-call.js` 397,332 · `chunk-BU4Qc6N7.js` 369,121 · `selfie-segmenter-Dmsh48ka.js` 333,614。
- **关键观测**：这些**未加哈希的文件名在整个包里只有 manifest 提到**（grep `frame-shell-chrome.js`/`-appdb.js`/`-broker.js` 只命中 `shell-manifest.json`）——即 manifest 描述的 shell 构建**并未以这些名字随包**（§13.3.8）。

### 13.3.4 `build.defines`（9 键，observed）

| key | 值 |
| :--- | :--- |
| `FRAME_DRAFT_VIEW_FILE` | `"draft-view.5589935cb1a88fc8.js"`（与 `runtime.hash.json:draftView` 同名） |
| `FRAME_RUNTIME_HASH` | `"manifest.ac13cc90c1eb3070.json"`（与 `runtime.hash.json:manifestFile` 同名） |
| `FRAME_RUNTIME_START_CHUNKS` | 12 个文件名数组：`_transforms.Cjpzvcp6.js`、`server.CCFXzVi6.js`、`user.DXQ9h24B.js`、`permissions.DoY0u_jr.js`、`ui.DcUpD514.js`、`_server_files.BkRrqGUI.js`、`_server_live.CBfezVkZ.js`、`_server_undo.Bqrc1_cE.js`、`_server_computed.C-KCMyCJ.js`、`_server_text.oysnINQQ.js`、`_server_lazy.D1qTYXRE.js`、`_comments.B4-80l5X.js` |
| `FRAME_SHELL_DEV_SERVER` | `false` |
| `__JOURNAL__` | `true`（与 `kernel-journal` 两层内核对应，v20 第三篇） |
| `import.meta.env.MODE` | `"emulator"` |
| `process.env.NEXT_PUBLIC_ANT_ONLY` | `""` |
| `process.env.NEXT_PUBLIC_APP_ENV` | `"production"` |
| `process.env.NODE_ENV` | `"production"` |

### 13.3.5 `template`（observed）

- `headers`（4）：`Cache-Control: private, no-store`；`Link: <https://{ucHost}>; rel=preconnect`；`X-Robots-Tag: noindex, nofollow`；**CSP**：`frame-ancestors 'self'; frame-src https://{ucHost}; script-src 'nonce-{nonce}' 'self' 'wasm-unsafe-eval'; style-src 'nonce-{nonce}'; connect-src 'self' https://{ucHost}; base-uri 'none'; object-src 'none'; form-action 'none'`。
- `html`：`"frame-shell.html"`；`placeholders`（6）：`html` · `head` · `title` · `script` · `style` · `div#frame-slot`；`stamper`：`"ion-edge handleFrameShell"`（= 服务端盖章器的名字）。
- `stamps`（6 组，均为“往某选择器加 attr / prepend / append / setInnerContent”的声明）：

| 选择器 | 盖章动作（照录） |
| :--- | :--- |
| `html` | `attr:data-frame-uuid`、`attr:data-frame-uchost`、`attr?:data-frame-template-host`、`attr?:data-embedded`、`attr?:data-frame-kept`、`attr?:data-frame-withheld`、`attr?:data-kept-under`、`attr?:data-frame-footbar-offer` |
| `head` | `prepend:og-meta-block`、`append:<meta name="robots" content="noindex, nofollow">`、`append?:<link rel="preconnect" href="https://{ucHost}">`、`append?:<meta name="apple-itunes-app" content="app-id={iosAppId}, app-argument={viewerOrigin}/code/artifact/[{titleSlug}-]{uuid}[?sk={shareKey}]">` |
| `title` | `text:{meta.title}` |
| `script` / `style` | `attr?:nonce` / `attr:nonce` |
| `div#frame-slot` | `attr:data-frame-uuid`、`attr:data-frame-uchost`、`attr?:data-frame-tophost`、`attr?:data-frame-typed-routes`、`attr?:data-frame-post`、`attr?:data-frame-sites`、`attr?:data-frame-extras` |

### 13.3.6 `runtime`

`contracts` 为 147 个版本字符串（`0.1.0`…`0.2.114`，与 v20 第三篇一致），`hash` = `manifest.ac13cc90c1eb3070.json`。

### 13.3.7 `flavour = "emulator"`：桌面端自带一份 frame-shell 服务端模拟器（observed）

- 桌面主进程 chunk `app.asar:.vite/build/index.chunk-gy4uvaes.js@29203369`（16,059 B）的 banner：`/*! Changed by Anthropic on 2026-07-24: @ant/frame-emulator-node@0.1.0-dev.20261218.t071550.sha9019304 frame-emulator.node.gen.mjs */`。导出：`serveShellPage`、`shellCsp`、`generateCspNonce`、`extractFrameUuid`、`encodeAttr`、`checkShellTemplate`、`STAMPED_SELECTORS`。
- `serveShellPage(req, uuid, files, opts)` 读 `manifest.template.html`，用 `HTMLRewriter` 按上面的 `stamps` 逐选择器盖章（`html`/`head`/`title`/`script`/`style`/`div#frame-slot`），并写回 manifest 的四条 header（`Cache-Control`、`Link`、`X-Robots-Tag`、`Content-Type`），也就是**把 `ion-edge handleFrameShell` 在桌面上重实现了一遍**（derived）。
- `checkShellTemplate(manifest)`：把 `template.placeholders` 与 emulator 的 `STAMPED_SELECTORS` 比对，多出未知占位就抛错，文案是「shell-manifest.json: template.placeholders names … which this emulator does not fill in: the viewer bundle is newer than this emulator understands. Update the emulator」——**版本兼容门**（observed）。这与 `flavour:"emulator"`、`import.meta.env.MODE:"emulator"` 三者互相印证：本版桌面把“HTML 壳 + 盖章器 + 部分 `/api/frame/*` 路由”内置成模拟层。
- 桌面端把类型目录挂出来（observed，`.vite/build/index.chunk-norvmjlx.js`）：`aOl()` 组 `{shellDir:<root>/frame/shell, runtimeDir:<root>/frame/runtime, types:[<root>/frame/types/<t>, <root>/frame/types/<t>.artifact.json]}`；日志前缀 `[TypedArtifact]`；shell origin 为自定义协议 **`cowork-artifact://shell`**（另有 `cowork-artifact-read:` 与 `cowork-artifact://<uuid>.localhost`），并实现字体路由（从 `frame/runtime/_runtime` 读 woff2 回 `font/woff2`）。
- 同一 chunk 里还能看到 mock 路由表片段（`api/frame/types/:seg/pins/:seg`、`api/frame/types/:seg/:shape`、`api/frame/types/:shape` = 与 `while-opening` 的 `/api/frame/types/<type>/files/artifact-type/…` 同一命名空间的模拟实现，inferred）。
- 另有 `app.asar:.vite/build/artifactAppWindow.js@88129`（17,773 B）：独立 artifact 窗口的 preload 片段（`--artifact-app-bar` 高 52、`minWidth 800`、拖拽区、`LSS-userThemeMode` 主题），用 `iframe#frame-content` / `#frame-slot > iframe` 选择器找 frame。

### 13.3.8 `frame-shell.html`：两份，互不相同（observed，重要）

| | ion 里的那份 | manifest 描述的那份 |
| :--- | :--- | :--- |
| 路径 | `ion-dist.asar:frame-shell.html@20263264` | `app.asar:…/shell/shell-manifest.json:files["frame-shell.html"]`（**磁盘上无此文件**） |
| 字节 | 51,418（51,410 字符） | 56,516 |
| sha256 前 16 | `427fbfedf89e9966` | `dce495dce9f0882d` |
| `<title>` | `<title>Artifact</title>` | 运行期由 `stamps.title` 覆写为 `{meta.title}` |
| 是否有 `data-frame-uuid` 等 | 无（待盖章） | 同（由 stamper 写） |
| `frame-runtime-pin` | `manifest.58902f39c24e00ae.json` | `runtime.hash = manifest.ac13cc90c1eb3070.json` |

- **三个 manifest 哈希互不相干（observed）**：`58902f39c24e00ae`（ion `frame-shell.html` 的 `frame-runtime-pin`）+ `ion/assets/v1/frame-shell-base-DBKg5ENH.js` 里 `fetch(`${origin}/_runtime/start.json?__frame_v=manifest.58902f39c24e00ae.json`)`；`ac13cc90c1eb3070`（manifest 的 `FRAME_RUNTIME_HASH` 与 `runtime.hash.json:manifestFile`，而 `_runtime/manifest.ac13cc90c1eb3070.json` 确实存在，2,055 B）；`d7fc1ed70d427533`（v5 记录的 pin）已消失。**结论**：ion 侧的 frame shell 钉的是一个**不随包**的 runtime manifest，桌面侧 emulator 钉的是随包的那个。与 v5 第九篇 E9-9 记录的现象同型，但钉值换了；仍无法判定是服务端提供还是构建残留（**unknown**）。
- ion `frame-shell.html` 的其它可观测元数据：`<meta name="build-timestamp" content="1798527994">`（= 2026-12-29T07:06:34Z）、`build-git-hash="local"`、`<meta name="frame-shell-i18n" data-shipped="en-US,de-DE,fr-FR,ko-KR,ja-JP,es-419,es-ES,it-IT,hi-IN,pt-BR,id-ID" data-catalogs="de-DE:862ab877,fr-FR:4c347f52,…">`（10 个目录哈希）、`referrer=no-referrer`、4 段内联脚本（10,889 / 2,172 / 11,794 / 5,996 字符：`window.__frameInlineProbe`+`kept-pane` 重写、i18n 装载、`__frameLine` 探针、以及带 `data-shell-origins` 的 boot 逻辑）、body 骨架 `#top-edge` / `header#hdr`（带 `.skel` 骨架）/ `#hdr-degraded`（"Content is user-generated and unverified."）/ `main>#frame-slot>#loading` / `#err[hidden]`。
- 与 v5 对比：v5 的 frame-shell.html 是 32,089 B / `build-timestamp 1794603257`（2026-11-13）；v20 是 51,418 B / 2026-12-29（**+19,329 B，+60%**），并新增 `frame-shell-i18n` catalogs meta 与 4 段内联脚本。

### 13.3.9 ion 的 frame 相关入口（observed）

- HTML 入口从 v5 记的 5 个变为 **7 个**：`index.html`（103,576 B，v5 记 52,618 B）、`frame-shell.html`（51,418）、`frame-connect.html`（1,634，`<title>Connect</title>`，`/assets/v1/frame-connect-ChQoAQAC.js`）、`frame-manage.html`（1,631，`<title>Share</title>`）、`client-shell-v1.html`（1,669，CSP 锁定壳）、**新增 `frame-claude.html`**（1,906，`<title>Claude</title>`，`/assets/v1/frame-claude-BvPVmjBz.js`，内嵌 4 条 `@font-face`）、**新增 `sealed-entry.html`**（125,460，`<title>Entry</title>`，空 `<input type="password">` + 单段内联脚本；角色**unknown**，只能确认它带 `data-1p-ignore`/`data-lpignore` 等防填充属性）。
- `ion-dist.asar:frame-shell.files.json@139434953`（1,965 B）：**ion 自己那份 SRI 映射**（18 条，`/assets/v1/frame-shell-*.js` + 2 个 woff2 → sha256），抽查 3 条与磁盘字节一致（observed）。它是 `shell-manifest.files` 的“ion 版对照物”，两者**不重合**（见 3.8 表）。
- ion 侧 shell 入口映射（derived，按名字前缀配对，字节相近但不同）：`shell`→`frame-shell-DQABHh27.js` 252,787；`base`→`-base-DBKg5ENH.js` 205,679；`chrome`→`-chrome-BT2QnXMJ.js` 2,089,303；`broker`→`-broker-5gZhFqSD.js` 759,169；`call`→`-call-B8fWjf0I.js` 127,239；`deferred`→`-deferred-BCh0x8UM.js` 510,159；`lock`→`-lock-BLCMpZm_.js` 15,874；`keep`→`-keep-CWEsu8Ze.js` 36,165；`appDb`→`-appdb-JgSjqbag.js` 9,010；`dictation`→`-dictate-C0dWtkdg.js` 7,832；`embed`→`-embed-Bopfwx2R.js` 60,057；`readaloud`→`-speak-DzLRQBuG.js` 3,770。ion 还多出一批 manifest 没有的 shell chunk（`-helpers`、`-header`、`-common`、`-rows`、`-combobox`、`-comments`、`-pills`）。
- **i18n 目录是唯一字节完全一致的部分（observed）**：`ion/i18n/frame-shell/*.json` 10 个文件与 `shell-manifest.files["i18n/frame-shell/*"]` 的 `bytes` 逐一相等（hi-IN 500,476 等）。

---

## 13.4 runtime 的 `draftView` 与启动占位 / `swap_*` 遥测

### 13.4.1 `draft-view.5589935cb1a88fc8.js`（46,780 B，`app.asar:…/_runtime/draft-view.5589935cb1a88fc8.js@112025181`）

- 引用链（observed）：`runtime.hash.json:draftView = "draft-view.5589935cb1a88fc8.js"`；`shell-manifest.build.defines.FRAME_DRAFT_VIEW_FILE` 同值；ion `frame-shell-deferred-BCh0x8UM.js@415891` 里 `dN({slot, origin, file:"draft-view.5589935cb1a88fc8.js", …})`。v5 的 `runtime.hash.json` 未记 `draftView` 键（v5 第五篇只列 `capabilities`）→ **本版新增字段**（derived）。
- 文件形态：一个 IIFE，监听来自宿主的 `message`：`scroll` / `press` / `cover` / `light`（`calm`）/ `serve`（CSS 文本）/ `append` / `replace` / `end`（带 `seq`），文本累计上限 **2,097,152** 字节（`Sr=2097152`，越界返回 `"too-large"`），坐标夹取 ±1e7，`seq` 必须为 ≥1 的安全整数（observed）。
- 安全模型（observed）：自己注入 `Content-Security-Policy` meta（含 `script-src 'none'`、`worker-src 'none'`、`manifest-src 'none'`、`webrtc 'block'` 等），并**探测环境是否真的封住脚本**：`Ge="/_runtime/draft-view-seal-probe.js"`、`oe="data-draft-seal"`、`Ve=2e3`（2 s 超时）；失败分支走向 `unsealed` / `page-lost` / `failed` 状态（对应 shell 侧的 `qj=["too-large","out-of-order","page-lost","unsealed","failed"]`）。要求 `window.parent===owner` 且收到 `data-shell-origins` 白名单里的 origin 才接受端口。
- 渲染模型（observed）：把 draft 文本镜像进一个 shadow DOM（`adoptedStyleSheets`、`mirror.serve(css)`、`data-own`、`data-draft-seal`），带 `ack` 回执（含 `ms` 与 `look`）与 400 ms 级别的节流；颜色常量 `"217 119 87"` / `"227 147 119"` / `"244 202 176"` / `"237 158 120"`（即 clay 系 `#D97757` 与浅阶，observed）、`prefers-reduced-motion` 时用 calm 静态态；动效名 `frame-bend-*` / `frame-lit-*`。
- 语义（inferred）：**“草稿视图”= 宿主在页面的真实 iframe 还没画好之前，用一条受限信道把页面文稿/CSS 流式塞进一个禁脚本的隔离 iframe，先画出可看的首屏**；它有“封不封得住”的自检，封不住宁可不显示。

### 13.4.2 产物侧的对偶：`_page_draft` 与 `_translate`（observed）

- `_page_draft.CNBHVBvb.js@109938330`（54,954 B）导出 `installPageDraft`；它把当前文档与镜像对比后产出 draft（`pre.mermaid`、`claude-composer`、体积上限 `Kn`），并监听 `__frame_claude_draft` 事件里的 `markdown`（`e.target===id+"#edits"`），无内容时 `post({__frame_claude_draft_ask:true,draw:…})` / `fetch(…,{cache:"force-cache"})` 取回。**生成端**。
- `_translate.Dwuf8q51.js@111588114`（16,764 B）是 runtime 的命令分发（`__ft_cmd`）：`action:"markup"` → `__ft_markup`；`action:"guide"` → 动态 `import("/_runtime/_guide.yZ6TKdar.js?r=…")`；**`action:"page_draft"|"blank_draft"` → 动态 `import("/_runtime/_page_draft.CNBHVBvb.js?r=…").installPageDraft(port, journal, fonts)`**；另有 `probe` 走翻译（`Translator` API）。**派发端**。
- 宿主侧（observed，`ion/assets/v1/frame-shell-deferred-BCh0x8UM.js`）：
  - `offer` → `iframe.contentWindow.postMessage({__ft_cmd:{action:"page_draft", journal?}})`；
  - 建一个 `div#draft-view` 容器（`position:absolute;inset:0;background:var(--bg);opacity:0.996`），里面塞**同尺寸 iframe** 承载 draft-view 脚本；
  - 事件名：`frame-draft-view-ended`、`frame-draft-drawn`、`frame-swap-settled`（`CustomEvent`）、`frame-content-swapped`；
  - 消息常量 `HP={draftView:1,type:"port"}`、`qj=[too-large,out-of-order,page-lost,unsealed,failed]`；`__frame_draft_ask`/`__frame_draft`/`__frame_draft_timing`/`__frame_swap_timing`（都只对 `location.origin` 发）；
  - 超时/退避：`awaitEnds=Date.now()+IS`、`giveUp` 最小 20 s、`slowDraws>400 ms` 计数、`rest=Math.min(ms*3,2000)`；
  - 与 `#loading` 的协同：`#frame-slot[data-draft-cover]` 期间隐藏 loading 的按钮，`#draft-view:empty` 且 `forced-colors` 时反而隐藏 loading；`#draft-view{cursor:progress}`；
  - 遥测：`report("draft-view", …)`（`"painted"` 等状态）、`report("claude-draft", …)`、`vitals(name,value,rating)`。
- `draft-view`、`_page_draft`、`_translate` **在 v5 的任何一篇中都没有出现**（v5 第五篇只到 `_runtime` 的 capability 模块）→ 本版新增可观测层（derived）。

### 13.4.3 `swap_*` 遥测在 v20 是什么（observed）

`ion/assets/v1/index-CFU1UsjC.js`（1,505,315 B）里的 `PerformanceObserver` 捕 `mark` 名 `claude:static_composer_swap` / `claude:static_composer_ready`，产出事件 **`claudeai.page.static_composer_swap`**，payload 字段（完整，observed）：

`swap_carried_text` · `swap_text_length_bucket` · `mirror_draft_painted` · `mirror_draft_edited_after_paint` · `typed_text_restored_from_earlier_load` · `swap_text_origin_delta_x_px` · `swap_text_origin_delta_y_px` · `swap_card_delta_x_px` · `swap_card_delta_y_px` · `swap_card_delta_height_px` · `swap_action_row_line_count` · `prepaint_viewport_height_px` · `viewport_width_bucket` · `viewport_height_px` · `prerendered` · `activation_start_ms` · `prerender_viewport_pin` · `new_page_layout_painted` · `swap_ms` · `input_window_ms` · `swap_after_boot_latch_ms` · `swap_boot_latch_kind` · `input_window_visible_ms` · `input_window_visible_basis`（`app_log`|`browser`）· `swap_document_visibility` · `composer_autofocused` · `worst_key_delay_ms`。

- 即 v20 的 `swap_*` 是**主窗口“静态 composer 预渲染 → 真输入框接管”的交换质量遥测**（文字是否带过去、文本/卡片几何偏差 Δx/Δy/Δh、动作行行数、窗口宽度分档、可见性），不再是 v5 第六篇 6.5 里描述的“启动占位骨架与真实布局的偏差自校准”那组（v5 该表述在 v20 对应到 §4.4 的 `report*Placeholder`，字段名不同）。**derived + observed**。
- frame 侧对偶（observed）：`frame-shell-deferred` 在 swap 结束后 `document.dispatchEvent(new CustomEvent("frame-swap-settled",{detail:i}))`，并向父窗口 `postMessage({__frame_swap_timing:true, v:1, path, sincePushMs})`；宿主 chunk `c293c7b4d-BDOHgqBd.js` 与 `cd3b925f2-BS7wLNSF.js` 监听 `__frame_swap_timing` / `__frame_draft_timing` 并做 `d("swapped")` 状态。

### 13.4.4 v20 的启动占位（boot placeholder）仍在（observed）

- 主进程 `app.asar:.vite/build/mainWindow.js@59159425` 仍有 `oc="--desktop-boot-placeholder="`、`sc="data-boot-placeholder-ground"`、`JSON.parse(t.slice(27))`（前缀长度 27 与 v5 一致）。
- 渲染层 `ion/assets/v1/index-CFU1UsjC.js`：`CP("desktop_boot_placeholder", document.documentElement.hasAttribute("data-desktop-boot-placeholder"))`（埋点属性）；`shared-8-C2P60PlZ.js` 的属性字典里有 `desktop_boot_placeholder` 条目。
- **v20 新增形态**：占位测量被拆成一个 **tier T3 懒加载 chunk**：`Dj({id:"boot_placeholder_measures", tier:"T3", load:()=>l_(()=>import("./c6984f778-Cx-v7Ha_.js"))})`，其职责是**事后量真实侧栏并回报**：`measureBootPlaceholderColors` → `reportBootPlaceholderColors`；`measureRailPlaceholder` → `reportRailPlaceholder`（必有非空 `shapes`）；`measureSidebarPlaceholderShapes` → `reportSidebarPlaceholder`（回报后还走 `uMs("spa:launchWireframe", …)`），最多重试 3 次。也就是说：v5 的“占位层形状由宿主下发 + 首帧回调”仍在（主进程 switch + `data-boot-placeholder-*` 属性 22 处命中于 `main_window/index.html`），而**校准方向倒过来了**：由页面去量真实布局并回报（derived）。

---

## 13.5 `artifact-libs` 与两处 mermaid

### 13.5.1 四个文件（observed，`app.asar:resources/artifact-libs/`）

| 文件 | 字节 | 上游 | 证据 |
| :--- | ---: | :--- | :--- |
| `npm_chart.js@4.5.0_dist_chart.umd.js` | 208,337 | `https://cdn.jsdelivr.net/npm/chart.js@4.5.0/dist/chart.umd.js` | `Fm.chart` |
| `npm_gridjs@5.0.2_dist_gridjs.umd.js` | 60,552 | `…/gridjs@5.0.2/dist/gridjs.umd.js` | `Fm.grid` |
| `npm_gridjs@5.0.2_dist_theme_mermaid.min.css` | 7,762 | `…/gridjs@5.0.2/dist/theme/mermaid.min.css` | `Fm.gridTheme` |
| `npm_mermaid@11.17.2_dist_mermaid.min.js` | 3,572,661 | `…/mermaid@11.17.2/dist/mermaid.min.js`（文件内版本串 `11.17.2`） | `Fm.mermaid` |

命名规则 = **CDN URL 的 pathname 去掉首斜杠、`/`→`_`**（observed，`z2r` 里同一行代码）。

### 13.5.2 桌面主进程怎么把它们喂给产物（observed）

1. **URL 表**（`app.asar:.vite/build/index.chunk-norvmjlx.js@45995256`，字符偏移 1,487,694 的 `Fm={chart:…}` 与 2,525,256 的 `j2r=[{url:Fm.chart,…}]`）：`Fm={chart:…chart.js@4.5.0…, grid:…gridjs@5.0.2…, mermaid:…mermaid@11.17.2…, gridTheme:…}`；`j2r` 给 chart/grid/`kx`(mermaid) 各带一条 **SRI(`sha384-…`) + `hint`**（文案是给模型看的用法提示，如 chart 的 `display:none at init breaks resize detection`）。
2. **提示词片段** `L2r`（字符偏移 2,526,110）：「Only these libraries may be loaded; use the exact tag including integrity and crossorigin:」+ 逐条 `<script src=… integrity=… crossorigin="anonymous">` / `<link rel="stylesheet" …>` + hint；同处还有 `R2r`（禁止 YouTube/map/form iframe 与 `<object>/<embed>`，要求改用 `<a href>`）。L2r 在模块导出表里以 `exports.atn` 出现 → 属提示词拼装模块的一部分（inferred）。
3. **本地拦截**：`z2r(e)` 只接受表内 URL，读 `resources/artifact-libs/<path→_>` 回 200 并加 `Content-Type` 与 `Access-Control-Allow-Origin: *`；`V2r(e)` 在 mermaid 的响应尾部追加 `globalThis.mermaid.registerExternalDiagrams([{ id: "eventmodeling", detector: () => false }]);`；`H2r()` 把响应里的 `integrity="<kx.sri>"` 改写成 **两条 SRI（mermaid 11.17.2 + 另一条 `B2r`）**；这些挂在 `[CoworkFilePreview]` 的 `https` 协议处理器上（observed）。
4. 这段的核心用途（derived）：让产物（含离线/预览页）**只用白名单内的四个 CDN URL**，桌面端把它们就地替换成本地副本 —— 因而 `artifact-libs` 是“离线可用的图表/表格/流程图”来源，v5 第九篇 9.9 的结论在 v20 依然成立且现在有代码级证据。

### 13.5.3 第二处 mermaid：`_runtime/mermaid-12.4.1.min.js`（observed）

- `app.asar:resources/frame/runtime/_runtime/mermaid-12.4.1.min.js@112286092`，**3,824,941 B**，首行 banner：`/*! Changed by Anthropic on 2026-12-16: mermaid@12.4.1 dist/mermaid.min.js */`（偏移 4），内部版本串 `12.4.1`。
- 与 11.17.2 同构建形态（都是 esbuild 命名空间 IIFE：`var __esbuild_esm_mermaid_nm;(__esbuild_esm_mermaid_nm||={}).mermaid=(()=>{…`），所以是**同一打包口径的两个版本**（derived）。
- **引用情况**：`runtime.hash.json` 没有它，`_runtime/manifest.ac13cc90c1eb3070.json` 没有它，`shell-manifest.json` 没有它，`ion` 里 grep `mermaid-12` 无命中，全量 `/_runtime/` 引用集里也没有它 → **包内没有静态引用（observed）**。相邻的 mermaid* 命中都只是 DOM 选择器/文本提取（`pre.mermaid`、`.mermaid svg`、`/^(pre|break)/…closest("pre,code,.mermaid")"`），不是库加载。**unknown**：谁加载它。**inferred**：应由 frame runtime 在运行时按文件名（或服务端路由）取用，用于把 artifact 页面里的 `pre.mermaid` 渲染成 SVG；`ion/third-party-notices.txt` 里确有 “mermaid 12.4.1 holds js-yaml and fastdom in its files” 一条，说明 12.4.1 是**客户端整体**承认的依赖。

### 13.5.4 为什么两处都有 mermaid、版本还不同（derived + inferred）

| 维度 | `resources/artifact-libs/…11.17.2…` | `_runtime/mermaid-12.4.1.min.js` |
| :--- | :--- | :--- |
| 服务的对象 | **产物页面**（用户/模型写的 HTML 通过 CDN URL 引库） | **frame 运行时自身**（推断：`pre.mermaid` 渲染/转换） |
| 寻址方式 | 把 `cdn.jsdelivr.net/npm/mermaid@11.17.2/dist/mermaid.min.js` **拦截映射**到本地文件 | 作为 runtime 文件中一个平铺文件（无哈希、无 manifest 条目） |
| 版本关系 | 与提示词/SRI 表对齐，**对外契约冻结在 11.17.2**（改动需同步 SRI/提示词） | 内部实现，可独立升级；12.4.1 带 Anthropic 修改 banner（2026-12-16） |
| 附带加工 | 追加 `registerExternalDiagrams` 屏蔽 eventmodeling；双 SRI 兼容 | 无 |

一句话：**两个 mermaid 是两条不同的依赖面**（对产物的公开库 vs 运行时内部库），不是一个库的两份拷贝，所以版本分离是设计使然（inferred）；12.4.1 的存在无法在包内找到调用点（unknown，已列出已查证范围）。

---

## 13.6 与 v5 第 5 / 9 篇的对照

### 13.6.1 `*.artifact.json` 字段级变化（v5 记录 → v20 实测）

| 项 | v5（5.11492.5） | v20（20.10192.0） | 变化 |
| :--- | :--- | :--- | :--- |
| 顶层键 | 未列 `schemaVersion` | 两者皆 `schemaVersion:1` | 补记 |
| `contract` | `0.2.47` | `0.2.47` | **未变**（而 runtime 契约已走到 `0.2.114`，共 147 版） |
| design description | “…posters…” | “…posters, visual social posts, visuals, ads, invites and digital media: live artboards…” | 扩写 |
| slides description | “Presentation decks: **16:9** slides to present, page through and download.” | “Presentation decks: **widescreen, 4:3, portrait, or square** slides …” | 改（对应 `size` 键与 `deck.json` v5） |
| design capabilities | 10 个（含 `sample`，含 `flags`） | **9 个**（`downloads,artifact,comments,room,db,assets,user,paste,flags`）——**无 `sample`** | −1（`sample` 从 manifest 退场，但 runtime 仍随包 `sample.Dw1uqtWb.js`） |
| slides capabilities | design + `mcp`（11） | 9 个（无 `sample`、有 `mcp`、无 `paste`） | −2（`sample`，并去掉 `paste`） |
| design `db.rules` | 1 条 `[{path:"",write:"admin"}]` | **2 条**（+ `{path:"pieces",read:"owner",write:"owner"}`） | +1 |
| slides `db.rules` | 2 条（+ `notes` admin/admin） | **3 条**（+ `pieces` owner/owner） | +1 |
| slides `artifact.search` | 未记 | `true` | 补记/新增 |
| design flags | 10 条 | **16 条**（留 4，删 6，增 12） | 见表下 |
| slides flags | 9 条 | **15 条**（留 5，删 4，增 10） | 见表下 |
| `icon`/`tint`/`favicon`/slug | Palette/violet/🎨、Slides/yellow/📽️、两个 uuid | 完全相同 | 未变 |

**flags 差集（derived）**

- design 保留：`appifact_bottom_toolbar`、`design_artboards_at_address`、`design_theme_tab`、`tidal_glowing_ember`；删除：`appifact_creation_sequence`、`appifact_extra_export_formats`、`appifact_icon_set`、`design_cross_canvas_paste_confirm`、`design_fast_edit`、`design_fast_edit_sample`；新增 12：`appifact_breezy_lantern`、`appifact_export_check`、`appifact_print_button`、`cai_magical_lightning`、`cai_zesty_foothill`、`design_bright_quilt`、`design_direct_mounts`、`design_draw_tools`、`design_phone_area_budget`、`design_phone_pictures`、`design_prototype_full_screen`、`design_witty_bonnet`。
- slides 保留：`appifact_bottom_toolbar`、`slides_phone_remote`、`slides_send_to_google_slides`、`slides_theme_tab`、`tidal_glowing_ember`；删除：`appifact_creation_sequence`、`appifact_extra_export_formats`、`appifact_icon_set`、`slides_source_decks`；新增 10：`appifact_breezy_lantern`、`appifact_export_check`、`appifact_print_button`、`cai_magical_lightning`、`cai_zesty_foothill`、`slides_charts`、`slides_layout_check`、`slides_phone_opens_in_present`、`slides_present_fixes`、`slides_quiet_pebble`。
- 规律（inferred）：`cai_*` 前缀为新的 Claude/AI 侧开关族；`*_print_button`/`*_export_check` 与 SKILL.md 新增的 “Share › Export / Print” 段落对应。

### 13.6.2 新增 vs v5 记录（derived）

| 项 | 状态 |
| :--- | :--- |
| `design/artifact-type/i18n/`（10 locale，3,274 key，2.83 MB）与 slides（10 locale，2,499 key，1.74 MB） | v5 未记录 → **新增/补记**（能否算“v5 时不存在”无法证实） |
| `while-opening*`（12 文件/类型）与其宿主消费 chunk `c903d4f88-B7902jfi.js` | v5 完全未记录 → **新增**（可确证：文件与消费代码都在本版；v5 未收录到不等于 v5 无） |
| `thumbnail/thumbnail.json` 的 `pageCheck`/`pageLayouts`（slides）与 51/56 条 `captureOmits` | 未记录 → **新增/补记** |
| `zoom-{safe,lock,edit}-1.json`（8 B 桩） | 未记录 → 新增（消费者 unknown） |
| design `reference/` 新增 `sections.md`、`tables.md`、3 个 `google-fonts-*.json`；`shaders.md` 在名单里但**不在包内** | 新增 |
| slides `reference/` 17 篇（v5 未记 slides 参考文档） | 新增/补记 |
| `deck.json` v5（`lists`/`format`/`faces`/`sections`/`size`、inline deck 概念） | v5 第 5 篇只记了 design 的 `canvas.json` v3 与 slides 的 db rules，unrecorded → 新增 |
| `canvas.json` v3 新增键：`expand`、`print`、`paper`、`is_interactive`、`frameless`、`guides`、`radius`、`locked`、`notes.kind:"link"`（含 `call`） | 较 v5 记录（v5 列了 v/title/boards/order/pages/notes/designSystems/launch）**扩展** |
| `dc-runtime.js` 188,749 → **233,422 B**（仍 React **18.3.1**）；design 编辑器 `third-party-licenses.js` 新增 `react 19.3.1` | 变化/补记 |
| `types/design` 12.69 MiB（58 文件）/ `types/slides` 12.29 MiB（61 文件） | v5 第五篇未给体积（只给了 `dc-runtime.js` 188,749 B）；v20 第三篇记的粗数“13 MB / 12 MB”与此一致 |
| shell-manifest 新增字段 `flavour:"emulator"`、`appsSha`、`bundleId`、`builtAt`、`template.stamper`、`runtime.contracts[147]` | v5 未记录 shell-manifest → 新增 |
| ion 新增 HTML 入口 `frame-claude.html`、`sealed-entry.html`；`frame-shell.html` 32,089 → 51,418 B；`index.html` 52,618 → 103,576 B | 变化 |
| `runtime.hash.json` 新增 `draftView`、`startChunks`、`fonts`、`worker` | 新增（v20 第三篇已记 fonts/startChunks） |
| `draft-view`/`_page_draft`/`_translate`/`_guide` 及 `__frame_draft*`、`__frame_swap_timing`、`frame-draft-drawn` 等事件 | 新增可观测层 |
| `artifact-libs` 4 文件（11.17.2 等）与 `_runtime/mermaid-12.4.1.min.js` | v5 第九篇 9.9 已记 artifact-libs 三个（版本一致），**`_runtime/mermaid-12.4.1.min.js` 为新增发现** |

### 13.6.3 v5 遗留未解项在本版的状态

| v5 项 | v20 状态 |
| :--- | :--- |
| E9-9：`frame-shell.html` 的 `frame-runtime-pin` 指向不存在的 manifest | **仍然不匹配，且钉值换了**：`manifest.d7fc1ed70d427533.json`（v5）→ `manifest.58902f39c24e00ae.json`（v20 ion `frame-shell.html` + `frame-shell-base`）。随包的仍是另一个名（`manifest.ac13cc90c1eb3070.json`，2,055 B），且它才是 `shell-manifest` / `runtime.hash.json` 认的那个。结论仍为 **unknown**（两套 runtime manifest 并行：一套给 ion 侧 shell，一套给桌面 emulator） |
| v5：129 契约 / 26 cap / 93 change | 147 / 34 / 106（v20 第三篇已记）；**但 design/slides 的 `contract` 仍停在 0.2.47**，即类型清单落后运行契约 67 个版本（derived） |
| v5 6.5：`swap_*` = 启动占位自校准 | 本版 `swap_*` 属 `claudeai.page.static_composer_swap`（§13.4.3）；占位校准改由 `boot_placeholder_measures` + `report*Placeholder` 承担（§13.4.4） |
| v5 5.2：`sample` 是 design/slides 的 10 个 capability 之一 | 两类型 manifest 均已无 `sample`（`_runtime/sample.*.js` 仍在） |

### 13.6.4 代码级“同形不同物”速查（可直接抄进复刻）

1. artifact-type 页 = **shared runtime**：`index.html` 里空壳 + 数据全在 `project/`（design: `canvas.json` + `*.dc.html`；slides: `deck.json` + `deck.css` + `slides/*.html`）。
2. `data-frame-capture` 一个属性就把 `app.js` 换成 `capture.js`（在线编辑器 vs 截图器同页双态）。
3. artifact-type 的每个懒加载文件都以 `document.currentScript.appifactLater = function(APPIFACT_LATER){…APPIFACT_LATER.modules=[…]}` 注册，主包用 `e.appifactLater` 收。
4. 画板运行时 `dc-runtime.js` 是 **React 18.3.1**（与编辑器的 19.3.1 不同代），并通过 `<meta name="dc-runtime-file">` + `runtime-text.js` 的文本注入。
5. 图标字体经 `<meta name="all-icons">` 加载成 `FontFace`；字体预热来自 `fonts.frame.claudeusercontent.com/_runtime/<hashed>.woff2`。
6. 首屏三层占位：宿主 `while-opening-polish`（静态 DOM 快照 + CSS + 小词典）→ shell `#draft-view`（流式草稿 iframe）→ 真实 `#frame-content`；`#loading` 只在三者都没到位时露脸。

---

## 13.7 对复刻工程（open-claude-ui）的落点

- **类型 manifest**：照抄 9 个 capability 与 `db.rules`；把 `flags.keys` 当作“必须应答的 flag 名单”（宿主需答 `__frame_flags_ask` → `__frame_flags`），不要假定它们都是 UI 开关。
- **storage 二元制**：slides 以 `db`（`deck/meta` + `deck`/`slides`/`fonts` 集合）为源，design 以 `project/` 文件为源；`thumbnail.json:db/files` 把这个映射写死，复刻封面捕获时照此取 index/order/cover。
- **`format` / inline 双模式**（slides）：`deck.json` 有没有 `format` 决定渲染管线，这是最容易漏的一条。
- **可访问性与动效**：两份 SKILL 都把 `prefers-reduced-motion`、4.5:1、真按钮写进硬规则；`while-opening` 也在 `forced-colors/prefers-contrast/coarse pointer` 下退场。
- **`while-opening` 可低成本复刻**：把编辑器外壳做一次静态离线渲染（`<op-html>` 快照，`$MODE` 占位）＋ 一份 light/dark CSS ＋一份小词典；宿主按“宽度门限 + 可达性门控 + 1 小时缓存”取用。不要照搬 `-chat` 组（本包内无人用）。
- **两处 mermaid**：若做离线替代，公开面维持 `mermaid@11.17.2`（SRI + 提示词需同步），内部渲染再单独升到 12.x；两者互不影响。
- **draft-view 的封禁自检**：CSP `script-src 'none'` + 探针脚本 + 失败即 `unsealed` 不显示，是一条值得照做的安全失败策略。

---

## 13.8 未知 / 未查到（诚实边界）

| 项 | 查了什么 | 结论 |
| :--- | :--- | :--- |
| `_runtime/mermaid-12.4.1.min.js` 的加载方 | grep 全量 app+ion 的 `mermaid-12`、`12.4.1`、`/_runtime/` 引用集、`runtime.hash.json`、`_runtime/manifest.*.json`、`shell-manifest.json`；`_runtime` 内 mermaid 命中逐条看 | 包内无静态引用；仅 `ion/third-party-notices.txt` 承认该版本 → **unknown**（inferred 为 runtime 内部用） |
| `zoom-{safe,lock,edit}-1.json` 的消费者 | grep app+ion 全部 `zoom-safe|zoom-lock|zoom-edit`；`app.js` 的 `zoom-policy` 是 CSP meta title | **unknown** |
| `appsSha` 的算法对象、`bundleId` 的生成方式 | 包内只有这一处出现（40 hex / 16 hex） | **unknown** |
| `manifest.58902f39c24e00ae.json` 在哪 | 全包搜索：只出现在 ion `frame-shell.html` 与 `assets/v1/frame-shell-{base,DQABHh27,deferred}.js` 的字符串里，`_runtime/` 无此文件 | **unknown**（v5 同型未解项） |
| `data-frame-by-hash` 的实现 | grep app+ion 的 JS/HTML，只出现在 type 的 `index.html` 里作为属性 | 推断由服务端/stamper 重写，**包内无实现** |
| design `reference/shaders.md` | 目录列表 + SKILL.md 引用 | 包里没有；SKILL 明说从远程 type 地址读 |
| `sealed-entry.html`（125 KB，`<title>Entry</title>`）的角色 | 读了 head/body 开头：空密码输入 + 单段内联脚本；无引用它的 JS/HTML（未继续深挖） | 仅能说形态；用途 **unknown** |
| design/slides 的 `while-opening{,-chat*}` 基础组谁用 | `Rt()` 只对 design/slides 返回 `-polish`；全 ion 只有 1 处 `while-opening`（`c903d4f88`） | 随包无调用点（**observed**），是否为 Web 端/旧版所用 **unknown** |
| slides `import.js`/`import-pdf.js`/`embed-reader-worker.js` | 文件不在包；被 `app.js` 与 `thumbnail.json:captureOmits` 引用 | 按需从服务端取（inferred） |
| 是否在真机运行过任何东西 | 本轮**只做静态读取**（未启动 Claude.app、未做运行时抓包/DevTools 观测） | 所有行为结论均为代码阅读 + 推断 |

---

## 13.9 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E9-1 | observed | `app.asar:resources/frame/types/design.artifact.json@117013498`（1,502 B） | design manifest 全字段、9 capability、16 flags |
| E9-2 | observed | `app.asar:resources/frame/types/slides.artifact.json@130236790`（1,686 B） | slides manifest、3 条 db rules、`mcp`、15 flags |
| E9-3 | observed | `app.asar:…/design/SKILL.md@117015000`（183 行） | §1.2 表、§1.3 canvas.json v3、限额 32 MB/512 文件/256 MB、设计系统 MUST、references 含 `shaders.md` |
| E9-4 | observed | `app.asar:…/slides/SKILL.md@130238476`（166 行） | §1.2 slides 表、§1.4 deck.json v5、1920×1080/`,size` 规则 |
| E9-5 | observed | `app.asar:resources/frame/types/{design,slides}/artifact-type/`（56 / 59 文件，13.23 MB / 12.80 MB） | §13.1.5 文件清单、角色、字节数 |
| E9-6 | observed | `…/design/artifact-type/third-party-licenses.js@129518777`；slides 同名 `@142096679` | React 19.3.1 编辑器、18 / 26 个第三方包 |
| E9-7 | observed | `…/design/artifact-type/dc-runtime.js@125270485`（233,422 B）头部 + 版本串 `18.3.1` | 画板运行时仍是 React 18 |
| E9-8 | observed | `…/design/artifact-type/runtime-text.js@129107809`（导出键 now/root/__dcRootName/end/front/text） | runtime 文本注入机制 |
| E9-9 | observed | `…/design/index.html@130196681`（40,109 B）meta / 6+10 个 script 块 / README / `data-frame-capture` 分支 | §2.1 §2.3 加载序列、capture 双态 |
| E9-10 | observed | `…/slides/index.html@142901557`（49,436 B）`capture.css`、`#root` 2,707 字符骨架、3 个额外内联脚本 | §13.2.2 slides 差异 |
| E9-11 | observed | `…/{design,slides}/artifact-type/i18n/*.js`（各 10 个；de-DE 3,274 / slides 2,499 keys） | i18n 目录与形态 |
| E9-12 | observed | `…/design/artifact-type/while-opening{,-light,-dark,-words,-chat*,-polish*}.css` md5 表 + 结构解析（0 条 CSS 规则 / 355 条规则 / `⟦` 计数） | §13.2.5 文件构成、`-chat` 与基础组为重复/无引用 |
| E9-13 | observed | `ion-dist.asar:assets/v1/c903d4f88-B7902jfi.js@89473083`（26,899 B，偏移 17087/17821/18777） | `Rt()`/`CM`/`tW`：三种文件、`/api/frame/types/…/files/artifact-type/…`、宽度门限 490/652/400/762/540、1 h 缓存、可达性门控 |
| E9-14 | derived | `ion/assets/v1/shared-8-C2P60PlZ.js`（`kg={key:"slides"}`、`yb={key:"design"}`、`cC={key:"pages"}`、`C3={key:"dashboard"}`、`MJ={key:"whiteboard"}`）+ `shared-frame-zbYlQXfH.js`（`WA/BK/mR` slugs） | 把 `qR/kk/vy/nK/gw/SU` 解析成类型名 |
| E9-15 | observed | `app.asar:resources/frame/shell/shell-manifest.json@116963168`（50,330 B） | §13.3.1–3.6 全部字段、entries 13、files 229/12.86 MB、defines 9、template/stamps |
| E9-16 | derived | manifest `files` sha256 vs `ion/assets/v1/frame-shell-*.js` 实际 sha256；ion `frame-shell.files.json` 自洽性校验 | 两份 shell 构建不同（未随包 vs 随包） |
| E9-17 | observed | `app.asar:.vite/build/index.chunk-gy4uvaes.js@29203369`（16,059 B，偏移 1221/1305/1488） | frame-emulator 模块 banner、`serveShellPage`/`shellCsp`/`checkShellTemplate`/`STAMPED_SELECTORS`、占位兼容门错误文案 |
| E9-18 | observed | `app.asar:.vite/build/index.chunk-norvmjlx.js@45995256`（9,452,321 B，偏移 156063 / 2005082 / 2526110 / 2526776 / 2527210 / 3556263 / 3581674） | `frame/types` 目录组、`cowork-artifact://shell`、`Fm` 表、`L2r` 提示词、`z2r`/`V2r`/`H2r`、`artifact-libs` 路径规则、`/_runtime/mermaid-11.17.2.min.js` 路由、`desktop-boot-placeholder` |
| E9-19 | observed | `ion-dist.asar:frame-shell.html@20263264`（51,418 B）meta/4 段内联脚本/body 骨架 | §13.3.8 ion 侧模板与 `frame-runtime-pin` |
| E9-20 | observed | `ion-dist.asar:frame-shell-base-DBKg5ENH.js@114991645`（偏移 76283） | `/_runtime/start.json?__frame_v=manifest.58902f39c24e00ae.json` |
| E9-21 | observed | `ion-dist.asar:frame-shell.files.json@139434953`（1,965 B） | ion 自己的 SRI 映射（与 manifest 不重合） |
| E9-22 | observed | `ion-dist.asar:{frame-claude,frame-connect,frame-manage,sealed-entry,client-shell-v1}.html@…`；`ion/i18n/frame-shell/*.json`（10 个与 manifest 字节相等） | §13.3.9 入口清单、i18n 目录一致 |
| E9-23 | observed | `app.asar:resources/frame/runtime/runtime.hash.json@116960256`（`draftView`、`manifestFile`、`fonts` 19、`startChunks` 12） | draftView/manifest 名与 shell defines 对齐 |
| E9-24 | observed | `app.asar:…/_runtime/draft-view.5589935cb1a88fc8.js@112025181`（46,780 B，偏移 38929/39042） | §13.4.1 消息类型、2 MB 上限、CSP + `/_runtime/draft-view-seal-probe.js`、`data-draft-seal` |
| E9-25 | observed | `…/_page_draft.CNBHVBvb.js@109938330`（偏移 54936 `installPageDraft`）、`…/_translate.Dwuf8q51.js@111588114`（偏移 14469） | §13.4.2 草稿产出端与 `__ft_cmd` 派发 |
| E9-26 | observed | `ion/assets/v1/frame-shell-deferred-BCh0x8UM.js@…`（偏移 415891 等）、`frame-shell-base`、`c293c7b4d-…`、`cd3b925f2-…` | §13.4.2 宿主 `#draft-view` overlay、事件/消息名、超时与遥测 |
| E9-27 | observed | `ion/assets/v1/index-CFU1UsjC.js`（1,505,315 B，偏移 122030/514879/948578） | `claudeai.page.static_composer_swap` 全字段、`desktop_boot_placeholder`、`boot_placeholder_measures`(T3) + `report*Placeholder` |
| E9-28 | observed | `app.asar:.vite/build/mainWindow.js@59159425` | `--desktop-boot-placeholder=`（slice(27)）、`data-boot-placeholder-ground` |
| E9-29 | observed | `app.asar:resources/artifact-libs/{npm_mermaid@11.17.2…, npm_chart.js@4.5.0…, npm_gridjs@5.0.2…}`（4 文件） | §13.5.1 表、命名规则 |
| E9-30 | observed | `app.asar:…/_runtime/mermaid-12.4.1.min.js@112286092`（3,824,941 B，banner 偏移 4）+ 全包 grep 无引用 | §13.5.3 版本 12.4.1、无静态消费者（unknown） |
| E9-31 | observed | `app.asar:…/{design,slides}/artifact-type/thumbnail/thumbnail.json@129567008 / @142171005` | §13.1.8 db/files/captureOmits、slides 的 `pageCheck`/`pageLayouts` |
| E9-32 | derived | `captureOmits` 与磁盘文件差集；i18n key 计数；flags 与 v5 名单差集；`types/*` 目录字节统计 | §1.5/§1.6/§1.8/§6.1/§6.2 各类计数 |
| E9-33 | observed | `app.asar:…/design/artifact-type/reference/*`、`slides/…/reference/*` 字节数 + v5 第九篇 9.5/9.7 的旧数值 | §1.7 尺寸对照 |
| E9-34 | observed | `app.asar:.vite/build/artifactAppWindow.js@88129` | artifact 独立窗口 preload 常量（52/800/主题键/frame-content 选择器） |
| E9-35 | observed | `docs/v5.11492.5/{05,06,09}*.md`、`docs/v20.10192.0/03-*.md` | 对照基线（本章所有“v5 记录”均引自这三篇） |

<p align="center"><a href="12-frame契约变更语义.md">← 第十二篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="14-预览面板模拟器与托管.md">第十四篇 →</a></p>
