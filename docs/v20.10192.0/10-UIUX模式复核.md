---
title: UI/UX 模式复核（v5 第 16–21 篇）
part: 10
category: UI 与交互
domain: 交互模式
---

<p align="center"><a href="09-令牌组件与动效全量复核.md">← 第九篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="11-frame运行时与内核.md">第十一篇 →</a></p>

# 第十篇：UI/UX 模式复核（v5 第 16–21 篇）

> **技术领域与英文指代**：滚动驱动贴边（sticky-edge）、dock 布局仲裁（dock arbitration）、row 原语（row primitive）、NUX 队列、揭示编排（reveal）、按压涂层（press paint）、扫光（shimmer）、促销门控（promo gates）。

---

> 目标：把 `docs/v5.11492.5/16..21` 记录过的 UI/UX 做法，逐条在 **Claude Desktop 20.10192.0**（Electron 45.8.2 / Chromium 156）解包产物上找证据，判定 **在 / 变 / 无 / 新**。
> 仓库 `/Users/jiahao/Desktop/PythonProject/open-claude-ui` 全程只读；所有脚本与中间产物写在 `/tmp/ocu20-agents/work/wp07-ui-patterns/`。

---

## 10.0 方法与口径

### 10.0.1 取证范围

| 根 | 内容 | 备注 |
| :--- | :--- | :--- |
| `/tmp/ocu20/ion/assets/v1/` | 6,323 个 `.js` + 31 个 `.css` | SPA（ion-dist.asar）主体 |
| `/tmp/ocu20/ion/assets/v1/c6a992d55-sZ__P-Z7.css` | **1,746,815 B** | v20 主 CDS 样式表（v5 同名 chunk：`c6a992d55-k2XF_vDB.css`，9 位前缀相同、内容 hash 换了） |
| `/tmp/ocu20/ion/assets/v1/shared-styles-CLnmyBzU.css` | 229,697 B | frame / 桌面壳样式（含 `[data-window-active=false]` 的壳层规则） |
| `/tmp/ocu20/ion/assets/v1/c0d1f1ea0-By5o5ze-.css` | 21,699 B | 输入条 `fc-*` 模块样式（dock 语义的第一现场） |
| `/tmp/ocu20/app/.vite/build/*.js` | 主进程 | 含 `index.chunk-hus14ukr.js`（= 同一份 widget 模板，见 1.6） |
| `/tmp/ocu20/app/.vite/renderer/main_window/assets/` | 主窗口渲染层 | `clawdQuestEngine-HDl1WZ2B.js`、`MainWindowPage-*.js`、`style-D2dbTUTE.css`（`--cq-*`） |
| `/tmp/ocu20/app/resources/frame/` | frame 产物 | 含内联副本的 `sticky-edge` / `cds-arrive` 等 |

### 10.0.2 口径（重要）

- **v5 载体字节已不可得**：16–21 篇里所有"v5 是怎么写的"都只能引用**文档文字**，一律标 `doc-derived`。凡是 v5 文档与 v20 观测**selector 形状相反**的地方（见 2.6），我只陈述两侧事实，不下"v5 记错了"的断言。
- 证据类型：`observed`（直接读到字节/字符串）/ `derived`（计数、差集、并集）/ `inferred`（语义推断，无直接调用证据）/ `unknown`（查了但没查到）。
- 偏移均为解包文件的**字节偏移**（`@数字`）或具体字节区间。
- 统计脚本：`/tmp/ocu20-agents/work/wp07-ui-patterns/g.py`、`frag.py`。

### 10.0.3 v5 → v20 chunk 迁移对照（derived）

| 职责 | v5（文档所载 chunk） | v20（观测 chunk） | 判据 |
| :--- | :--- | :--- | :--- |
| 主 CDS CSS | `c6a992d55-k2XF_vDB.css` | `c6a992d55-sZ__P-Z7.css` | `@keyframes`/`@property` 同名同构 |
| dock 常量 + Group + 观察器 | `shared-1-DtdFVPvn.js` | `shared-3-BfenJk3e.js` | `F41`/`FV`/`TAu`/`W4r`/`Cv` 同名语义 |
| TurnStatus / row 原语 | `c734f318c-DVbhpVUM.js` | `shared-21-D_O7kA_7.js`（854,668 B） | `data-cds="TurnStatus"`、`data-cds-findable` |
| NUX 队列 | `shared-33-CTzZG30c.js` | `shared-31-C5l9_3DL.js`（421,904 B） | `useNux` 字面量仍在 |
| `startedAt` / `useStartedAt` | `ce187ccc8-Bit_gHq6.js` | `c28a655db-DCoaZ2BZ.js` | `??=performance.now()` 同一写法 |
| 促销三重门控 | `cae5cdd4d-BNjTOLMN.js` | `cae5cdd4d-LeReGGob.js`（前缀相同） | `mpp-d0seen`、`getClientRects()` 同构 |
| MessageActions | `shared-26-DT-n37lD.js` | `shared-8-C2P60PlZ.js`（680,974 B） | `role:"toolbar"` + `data-reveal` |
| 附件 hook / 实体开关 | `c82492f2c-ClkNDsFq.js`、`c54bf5722-Dc304oLm.js` | `c1a801e51-au8jxnry.js`、`c54bf5722-DZBdpJ21.js` | `quotesAsRows` / `restoredIds` |
| widget 运行时 elicitation | `~/Desktop/claude-widget-runtime/src/scripts/elicitation.js`（815 行） | `c1bda80f2-BWJJAitW.js` 内联 HTML 模板（`<title>Visualize Widget</title>`） | `form.elicit` ×264 |

---

## 10.1 ch16 · 六个没见过的 UI/UX 做法

### 10.1.1 sticky-edge —— **在（实现位置与方向有变）**

| 事实 | 证据 | 类型 |
| :--- | :--- | :--- |
| 3 个 `@property` 仍在 | `c6a992d55-sZ__P-Z7.css@369451`：`@property --cds-sticky-edge-start{syntax:"<number>";inherits:true;initial-value:0}`（`-end` / `-active` 紧随） | observed |
| 3 个 `@keyframes` 仍在 | 同文件 `@369711/@369803/@369889`：`cds-sticky-edge-start` / `-end` / `-active` | observed |
| **`-end` 方向与 v5 文档相反** | v20：`@keyframes cds-sticky-edge-end{0%{--cds-sticky-edge-end:1}to{--cds-sticky-edge-end:0}}`（`@369803`）；v5 文档写的是 `0%→0`、`to→1` | observed（v20）／doc-derived（v5） |
| 伪元素本体仍在 | `.sticky-edge-start:after{@500172}` / `.sticky-edge-end:after{@496678}`：`1px` 宽、`height:100%`、`border-block-end-width:inherit`、`background:var(--cds-alpha-2)`、`background-clip:padding-box` | observed |
| 乘法门控仍在，但包进 `@supports` | `@500520`：`@supports (animation-timeline:scroll()){.sticky-edge-start:after{opacity:calc(var(--cds-sticky-edge-start) * var(--cds-sticky-edge-active))}}` | observed |
| **时间轴从伪元素搬到独立工具类** | `.sticky-edge-timeline{@1016480}`：`animation-name:cds-sticky-edge-start,cds-sticky-edge-end,cds-sticky-edge-active; animation-timeline:scroll(inline); animation-range:0px calc(var(--spacing) * 4), calc(100% - var(--spacing) * 4) 100%, 0px 101%`（v5 文档：`animation-timeline: scroll(), scroll()` + `calc(100% - var(--cds-scroll-fade-size)) 100%, 0px 101%` 直接写在伪元素上） | observed |
| **新增第二引擎渐进分支** | `@1016560`：`@supports (animation-range:scroll) and (animation-trigger:none) and (not (color:alpha(from red / 1))){.sticky-edge-timeline{view-timeline:--cds-sticky-edge inline; animation-timeline:--cds-sticky-edge; animation-range:scroll 0px scroll calc(var(--spacing) * 4), …}}` | observed |
| 该双分支模式被复制到其它滚动效果 | `@496890`（`.scroll-fade-strip-top`）同样有 `@supports (animation-range:scroll) … view-timeline` 分支 | observed |

> 结论：做法**在**；门控语义不变（`opacity: calc(A*B)`），但 ① 时间轴解耦成 `.sticky-edge-timeline`，② 阈值从 `--cds-scroll-fade-size` 改成 `4 × --spacing`，③ `-end` 关键帧方向反转，④ 多了一层 `view-timeline` 的引擎探测分支。

### 10.1.2 flipbook —— **在（选择器改了；用途被 JS 侧定性）**

| 事实 | 证据 | 类型 |
| :--- | :--- | :--- |
| 关键帧与 `steps(..., jump-none)` 仍在 | `@205741`：`@keyframes cds-flipbook{0%{transform:translate(0)}to{transform:translateX(var(--cds-flipbook-span))}}`；`@205765`：`animation-timing-function:steps(var(--cds-flipbook-steps), jump-none)` | observed |
| `transform-box:view-box` 仍在 | 同一规则内 | observed |
| **选择器由 `.cds-root .cds-flipbook` 改为 `.cds-flipbook:is(*,._)`** | `@205719`：`.cds-flipbook:is(*,._){--cds-flipbook-steps:2;--cds-flipbook-span:0%;…}` —— 不再依赖 `.cds-root` 祖先，改用零内容 `:is(*,._)` 抬特异性 | observed |
| 双通道降级仍在 | `@205847`：`@media (prefers-reduced-motion:reduce){…{animation:none}}`；`@206005`：`.cds-root:where([data-reduce-motion=true]) .cds-flipbook,…{animation:none}` | observed |
| **用途定性（v20 新证据）**：`flipbook` 是**图片资产类型**（雪碧图动画） | `ccce67208-CH_mseyl.js@36`：`function bT(e,t){…return{kind:"flipbook",name:e,parse(){return n??=JSON.parse(t)}}}`；`cc8fbca95-Cl0X8o-k.js@1219`：`let _=d>1?"cds-flipbook":void 0,v=\`${-(d-1)*2*100}%\`,y=\`${d/l}s\`…{"--cds-flipbook-steps":d,"--cds-flipbook-span":v,…}` → `d`=帧数、`l`=frameRate、`animationIterationCount`/`FillMode:"forwards"` | observed+inferred |

> v5 把它读成"图标/指示器一帧帧跳"；v20 有直接调用证据：**帧数/帧率驱动的资产（雪碧图）播放器**，位移跨度 = `-(帧数-1)*200%`，时长 = `帧数/帧率`。

### 10.1.3 TurnStatus 的作用域级联 —— **变（删掉嵌套排除，改成显式 opt-in）**

| 事实 | 证据 | 类型 |
| :--- | :--- | :--- |
| **`…:not(:where([data-cds=TurnStatusStep] *))` 系列规则已不在** | 主 CSS 中 `TurnStatusStep` 仅剩 3 处（`@1199042` 是 `:where([data-cds=TurnStatusStep])` 容器工具类；`@1734880` 是 epitaxy 排版表），**没有任何** `:not(:where([data-cds=TurnStatusStep] *))` 的 hover/focus 级联 | observed（负结果，derived） |
| 取而代之：opt-in 属性 + `.cds-row-reveal` 基类 | `.cds-row-reveal{opacity:0;pointer-events:none}`（`@520453` 前），随后 `@media (hover:hover){:where(.group\/status):hover .cds-row-reveal:where([data-cds-reveal-on-hover=status]),:where(.group\/step):hover .cds-row-reveal:where([data-cds-reveal-on-hover=step]){opacity:1;pointer-events:auto}}` | observed |
| `:has(:focus-visible)` 分支仍在 | 紧随其后：`:where(.group\/status):has(:focus-visible) .cds-row-reveal:where([data-cds-reveal-on-hover=status]) {…}` | observed |
| **颜色部分变成普通后代级联** | `@943234`：`@media (hover:hover){:where(.group\/status):hover .cds-row-subject{color:var(--cds-text-primary)}}`，无嵌套排除 | observed |
| 新值域 `status` / `step`，并新增无值形式 | CSS 有 `=status` / `=step`；JS 侧另有 `"data-cds-reveal-on-hover":""`（`c39f31ec0-CiIT4nkN.js@210528`、`c3c850925-CQCoqA5D.js@56588`） | observed |

> 从"全局规则减去嵌套同名后代"改成"**只有显式打了 `data-cds-reveal-on-hover` 的元素才参与揭示**"——嵌套安全由"默认不参与"保证，而不是靠 `:not(:where(...))`。v5 文档强调的"通用嵌套解法"在本仓库 v20 里**只剩 1 处**仍在用（`derived`：主 CSS 全量匹配 `:not(:where([data-cds=X] *))` 仅 1 命中，`@1734788` 的 `:not(:where([data-cds=Reactions] *))`）。

### 10.1.4 CoachMark 失焦令牌中和 —— **在（覆盖面扩大）**

| 事实 | 证据 | 类型 |
| :--- | :--- | :--- |
| 规则仍在，`inherit` 让位不变 | `@241125`：`[data-window-active=false] [data-cds=CoachMark][data-variant=accent] … {--cds-fill-primary:inherit;--cds-fill-primary-hover:inherit}` | observed |
| `:is()` 收的组件由 3 个变 4 个（Button 拆成两种壳） | 选择器枚举：`[data-cds=Button]:where(.group\/btn)`、`[data-cds=Button]:where(.shell-button)`、`[data-cds=ButtonGroup]`、`[data-cds=SplitDropdownButton]` | observed |

### 10.1.5 dock 属性（ch16.5 的六态） —— **变（8 → 16，见 §10.2.1）**

`data-cds-dock-{group,item,card,static,masked,host-fade}` 六态全在；`host-fade` 与 `masked` 的组合互斥规则仍在：`@189275`
`[data-cds=ChatComposerDock][data-cds-dock-masked][data-cds-dock-host-fade] [data-cds-dock-item]:is(*,._):before{content:none}`（`:is(*,._)` 替代了 v5 的 `:is([data-cds-dock-item],[data-cds-dock-card])` 内层 `:where`）。完整清单见 §10.2.1。

### 10.1.6 elicitation 步骤化表单 —— **在（规模大幅增长）**

载体变了：v5 是 `claude-widget-runtime/src/scripts/elicitation.js`（815 行）；v20 是 **`c1bda80f2-BWJJAitW.js`（432,577 B）里内联的一段 HTML 模板**（字节 62 → 431,699，`<title>Visualize Widget</title>` @218），同一份副本也在 `app/.vite/build/index.chunk-hus14ukr.js`（432,730 B）。

| v5 记录项 | v20 证据（`c1bda80f2-BWJJAitW.js`） | 判据 |
| :--- | :--- | :--- |
| `:root[data-steps]` 根标记 | 108 处 `data-steps`；例 `@55465`：`:root[data-steps] form.elicit{position:relative}` / `:root[data-steps] form.elicit:not(.elicit-submitted) .elicit-header{display:none}` | 在 |
| `.elicit-pill` + `aria-pressed` | `elicit-pill` ×95；`@55222` forced-colors 分支用 `[aria-pressed=true]`；31 处 `aria-pressed` | 在 |
| `.elicit-pager > button` | `elicit-pager` ×28；`@334065` 焦点链：`n.querySelectorAll(".elicit-skip, .elicit-submit")` 后再 `n.querySelectorAll(".elicit-pager > button")` | 在 |
| `.elicit-skip` / `.elicit-submit` 双出口 | `@318546`：`Yt("button","elicit-submit",…S.sendMany/S.sendOne)` 与 `Yt("button","elicit-skip",S.cancel)` | 在 |
| 焦点交给 `.elicit-skip ?? .elicit-submit` | `@337329`：`K&&(n.querySelector(".elicit-skip")??n.querySelector(".elicit-submit"))?.focus();` | 在（同写法） |
| 焦点环 `outline:2px solid var(--fill-accent);outline-offset:2px` | `@73852`：`form.elicit .elicit-skip:focus-visible,form.elicit .elicit-submit:focus-visible{outline:2px solid var(--fill-accent);outline-offset:2px}` | 在 |
| `.elicit-submitted` / `.elicit-restored` / `[data-resting]` | 18 / 8 / 13 处 | 在 |
| `data-host-no-files` | 2 处；`@319304`：`vh.toggleAttribute("data-host-no-files",!Xn())`，`Xn()`=`gh ?? Pt().platform!=="mobile"` | 在（语义补充：默认由 platform≠mobile 推导） |

**v20 增量（derived）**：`elicit-*` 类名 **66 个**（v5 文档点到的只有 8 个左右），其中新的语义组：
- `elicit-swap-pick` / `-swap-option` / `-swap-was` / `-swap-foot` / `-swap`（选项交换/替换）
- `elicit-summary` / `-summary-q` / `-summary-a` / `-summary-row` / `-summary-cut` / `-summary-open` / `-summary-picture` / `-summary-more`（提交后的问答摘要）
- `elicit-refused` / `elicit-submit-refused` / `elicit-went-ahead` / `elicit-held` / `elicit-draft` + 根挂 `data-forms-come-back`（`@319304` 上方）
- `elicit-optout` / `elicit-footer-stacked`（`@75179`：`…>.elicit-skip{order:-1}`、`…>.elicit-optout{order:-2}`）
- `elicit-cover` / `elicit-card` / `elicit-file-tile` / `elicit-dropzone` / `elicit-date` / `elicit-choice-size`
- 其它根属性：`data-accent`/`data-artifact`/`data-browse`/`data-drag-over`/`data-hushed`/`data-idle`/`data-multi`/`data-no-design-system`/`data-paged`/`data-source`/`data-wired`

### 10.1.7 窗口级降饱和（失焦降灰） —— **在**

`@240024`（主 CSS，`@media screen` 内）：
`.cds-root[data-window-active=false],[data-window-active=false] .cds-root{--cds-focus-halo:initial;--cds-inactive-dot:var(--cds-fill-dot);--cds-role-accent-50:var(--cds-gray-50);…}` —— role-accent 全家（50/100/250/300/400/450/600/700/800/850 + fill/fill-hover）映射到 gray 系，共 13 个变量（derived 计数）。
壳层另有一套：`shared-styles-CLnmyBzU.css@172131`（`@media screen and (prefers-contrast:no-preference)` 下把 `.dframe-root :is(aside,nav)…` 的 ink 换成 `--df-inactive-ink`），以及 `@70835` 的 `filter:opacity(.4)`（`[data-motion-rest][data-window-active=false]` 的呼吸点）。

---

## 10.2 ch17 · 输入条 dock 的布局仲裁

### 10.2.1 dock 属性：v5 8 个 → v20 **16 个**

`derived`（在 CSS + 全部 JS 中统计 `data-cds-dock-[a-z-]+`，共 16 个名字，命中合计 768 次）：

| 属性 | v5 | v20 | 说明（v20 观测） |
| :--- | :---: | :---: | :--- |
| `data-cds-dock-group` | ✔ | ✔ | dock 根；`shared-3@316839` `{ref,"data-cds":"ChatComposerDock",…,"data-cds-dock-group":""}` |
| `data-cds-dock-item` | ✔ | ✔ | 单项；`shared-3@317339`（`hidden` prop → `hidden` 属性） |
| `data-cds-dock-card` | ✔ | ✔ | 卡片型项 |
| `data-cds-dock-static` | ✔ | ✔ | 静态项；**v20 出现取值 `=opaque`**（§2.1.1） |
| `data-cds-dock-masked` | ✔ | ✔ | 178 次命中 |
| `data-cds-dock-host-fade` | ✔ | ✔ | 由 `masked && !fade` 推导（§10.2.2） |
| `data-cds-dock-leaving` | ✔ | ✔ | `shared-3@316101` `EHE`：`{"data-cds-dock-leaving": i}` |
| `data-cds-dock-promotion` | ✔ | ✔ | `shared-3@314356` `Vg` 同时打 `dock-promotion` + `dock-group` |
| `data-cds-dock-late` | — | **新** | `shared-3@316009`：`iNO(e){…e.setAttribute("data-cds-dock-late", t ? "" : "card")}`（含 `[data-cds="Banner"]` 则空值，否则 `card`） |
| `data-cds-dock-drawn` | — | **新** | 11 处；CSS `@213072` 用 `[data-cds-dock-drawn] [data-cds-dock-card]{--_cds-reveal-from:.3}` 调淡入起点 |
| `data-cds-dock-composer-follows` | — | **新** | `shared-3@316839`；Group 新 prop `composerFollows` |
| `data-cds-dock-stage` | — | **新** | CSS `@1631106`：`>\[data-cds-dock-stage\]\]\:-mb-2` 等 |
| `data-cds-dock-next` | — | **新** | `cae5cdd4d@6913`：`[data-cds-dock-next] + [data-testid="held-composer-line"]` |
| `data-cds-dock-message` | — | **新** | 6 处（仅 JS） |
| `data-cds-dock-rests` | — | **新** | 2 处（仅 JS） |
| `data-cds-dock-tip` | — | **新** | 3 处（仅 JS） |

#### 10.2.1.1 `data-cds-dock-static=opaque`（v5 的 `x_="opaque"` 终于落成变量值）

`@186191`：`[data-cds=ChatComposerDock][data-cds-dock-masked] [data-cds-dock-static=opaque]:not([hidden]):not(:empty)~[data-cds-dock-item]:is(*,._):before{content:none}`（同段还有 `~[data-cds-dock-card]`、`~[data-cds-dock-group] [data-cds-dock-item]` 变体，8 处）。**v5 文档误记为"取值，不是属性"，v20 证实它是 `data-cds-dock-static` 的取值。**

### 10.2.2 Group 组件推导 —— **在（多两个 prop，多一个 context）**

`shared-3-BfenJk3e.js@316536`（`Cv`）：
`{children, masked:r=!1, fade:i=!0, composerFollows:a=!1, className:o, "data-testid":s}` →
`f = r?"":void 0`（masked）、`p = r&&!i?"":void 0`（host-fade）、`h = a?"":void 0`（composer-follows），
`attrs = {"data-cds-dock-group":"","data-cds-dock-masked":f,"data-cds-dock-host-fade":p}`，
类串 `"pointer-events-none flex w-full min-w-0 flex-col *:pointer-events-auto"`（与 v5 逐字相同），
并新包一层 `Kv.Provider`（dock context）+ `Xs`（`docked:!0, startInset`）。

### 10.2.3 masked 视觉 —— **变（`bg-page` → `bg-ground`；工具串 → 具名类）**

| 项 | v5 文档 | v20 观测 |
| :--- | :--- | :--- |
| 每项挂的类 | `relative z-0 bg-page` + `before: … h-10 content-[''] page-fade-b-soft` | `shared-3@317306`：`in-data-cds-dock-masked:relative in-data-cds-dock-masked:z-0 in-data-cds-dock-masked:bg-ground in-data-cds-dock-masked:cds-dock-fade` |
| 渐隐带本体 | `page-fade-b-soft` 工具类 | `.cds-dock-fade:before{@481236}`：`linear-gradient(to top, var(--cds-ground,var(--cds-page-bg)), color-mix(…84%…) 25%, …50%… 50%, …16%…) 75%, transparent)` + `height:calc(var(--spacing,.25rem) * 10)` + `inset:auto 0 100%` + `z-index:-1` |
| 四个变体常量（`D_`/`O_`/`k_`/`A_`） | 有 | 未逐一比对（`derived`：`in-data-cds-dock-masked:` 前缀族在 CSS 里 4 个工具：`relative`/`z-0`/`bg-ground`/`cds-dock-fade`，见 `@1183634`） |

### 10.2.4 "dock 有没有内容" 三条排除规则 —— **在（逐字同构）**

`shared-3-BfenJk3e.js@314356`：

- `Cg3='[data-cds="ChatComposerDock"]'`，`F41=\`${Cg3} [data-cds-dock-item],${Cg3} [data-cds-dock-card]\``
- `NsT(e,t){let n=t.closest("[hidden]");return n!==null&&e.contains(n)}`（= v5 `isHiddenInside`）
- `FV(e){for(let t of e.querySelectorAll(F41)){let n=t.closest("[data-cds-dock-promotion]");if(!(n!==null&&e.contains(n))&&!NsT(e,t))return!0}return!1}`（= v5 `hasContent`）

### 10.2.5 共享观察器 —— **在（逐字同构）**

`shared-3@314869`：`var TAu={childList:!0,subtree:!0,attributes:!0,attributeFilter:["hidden"],...0};`
`W4r()` → `new Set` + `MutationObserver` + `disconnect` 引用计数；消费侧 `shared-3@316009`：
`o=N2($,2,i,e,()=>i!==null&&((i.read()??!0)||e&&i.motion.isBusy?.()===!0))` —— **`read() ?? true` 保守默认仍在**，并新增 `motion.isBusy?.()` 作为"算有内容"的附加条件（新）。

### 10.2.6 垂直节奏规则 —— **变（枚举取反 + 加根限定 + 只算直接子）**

| 侧 | 选择器 |
| :--- | :--- |
| v5 文档 | `:is([data-cds-dock-item],[data-cds=ChatComposerNotices],[data-cds=ChatComposerQueuedMessages],[data-cds-dock-group],[data-cds-dock-static],[hidden],:last-child){margin-bottom:var(--cds-gap-xs)}` |
| v20 观测（`@189579`） | `[data-cds=ChatComposerDock]:where([data-cds-dock-group])>:not([data-cds-dock-item],[data-cds=ChatComposerNotices],[data-cds=ChatComposerQueuedMessages],[data-cds-dock-group],[data-cds-dock-static],[hidden],:last-child):is(*,._){margin-bottom:var(--cds-gap-xs)}` |

两侧的枚举列表一模一样，但 v20 外层是 `:not(...)`（**取反**）、且限定 `ChatComposerDock > [data-cds-dock-group]` 的直接子代。语义互补，无法用 v5 字节复核谁对，标记为**文档不一致风险**（见 §10）。

### 10.2.7 进出场 —— **在（参数化）**

- `shared-3@317306`：`l = !o && "motion-safe:animate-[cds-reveal-in_var(--cds-dur-base)_var(--cds-ease-out)_both]"`（与 v5 同串）；`u = r && "hidden"`。
- `cds-reveal-in` / `cds-reveal-out` 关键帧都在（`@212930` / `@213634`），但**参数化**：`@keyframes cds-reveal-in{0%{opacity:var(--_cds-reveal-from,0);transform:translateY(var(--_cds-reveal-rise,4px))}…}`。
- `data-cds-dock-leaving` 语义保留；新增联动：`@213280` `@media (hover:hover) and (pointer:fine),(hover:hover) and (pointer:none){[data-cds-dock-late]:not([data-cds-dock-leaving]){animation:cds-reveal-in var(--cds-dur-base) var(--cds-ease-out) backwards}}`。
- `cds-reveal-out` 在 ion 的 JS 里只剩 3 个文件命中（`shared-18-BtL_wPNP.js` ×1、`frame-shell-chrome`/`frame-window` 各几处，后者应为内联样式串），不再用于 dock 项（`derived`）。

### 10.2.8 路由白名单 —— **变（8 → 7，删 `/admin-settings/chat`）**

`shared-3@223150`：`PU0=["/new","/chat","/task/new","/analytics/chat","/analytics/overview","/comparison","/cic"]`
`Zx(e)`（= v5 `showsDock`）：同一 `PROJECT` / `SPACE` 正则（`^\/(?:cowork\/|code\/|epitaxy\/)?project\/[^/]+\/?$`、`^\/space\/[^/]+\/?$`）逐字相同。

### 10.2.9 输入就绪竞速闸门 —— **在（同构）**

`cb1e253a0-CNTWiRk2.js@16820`：

- `A0(e,t)`（= v5 `typeableOrCap`）：`if(yf>e){zX(()=>n("typeable"));return}` … `setTimeout(… n("cap"),t)`，waiter 集合 `Cx`。
- `g4(e,t)`：`_O()?aL().then(()=>"live"):A0(e,t)` —— 三态 `"live"`/`"typeable"`/`"cap"` 全在。
- `zX(n)`（= `settleAfterPaint`，`shared-3@223499`）：`if(document.visibilityState==="hidden"){setTimeout(n,0);return}let r=setTimeout(n,1e3);typeof requestAnimationFrame=="function"&&requestAnimationFrame(()=>{clearTimeout(r),setTimeout(n,0)})` —— 逐字同构。
- `s4(e="composer")`（= `markComposerPresent`，`shared-3@223499` 后）：`yf+=1; … for(let t of sm)t(e); sm.clear()` —— 同构。

### 10.2.10 `stacks:` variant 与 `--cds-outset-x/y`

| 项 | 结论 | 证据 |
| :--- | :--- | :--- |
| `stacks:` Tailwind variant（编译成 `[data-cds-fizzy-lake~=color]` 门控） | **无** | 全部 `/tmp/ocu20` 中 `fizzy-lake` **0 命中**；`.stacks\:` **0 命中**；主 CSS 里 `~=` 共 68 处，其中 57 处是 `[class~=…]` 形式（Tailwind 类选择器语义，如 `[class~=ms-outset]`），`[data-*~=]` 只剩 `[data-link-continues~=]`(6)、`[data-optional-css-missing~=]`(4)、`[data-phase~=]`(1) —— **没有任何实验开关属性** |
| `stacks` 字面量仍在，但已变成**组件 prop** | 变 | `shared-32-C-qa5qCI.js@16499`：`{locale,target,rtl,text,isAgentRoute,layout="inline",stacks:s,spark:c,minHeight:l,oneLine:u,font:d}` → `v = s && "touch:max-sm:min-h-0 touch:max-sm:flex-col touch:max-sm:justify-end"` |
| `data-stacks`（新属性，dock 卡片堆叠） | 新 | `c0d1f1ea0-By5o5ze-.css@12740`：`[data-stack-card],[data-stack-over],[data-stacks] [data-stack-front],[data-stack-reply]{…}` |
| `--cds-outset-x` / `-y` 注册 | 在（更严） | `@243514`/`@243715`：`@property --cds-outset-x{syntax:"<length-percentage>";inherits:false;initial-value:0}`，并加 `@supports (background:-webkit-named-image(i)){@property …{syntax:"*";initial-value:0px}}` |
| 取值集合 | 变（扩） | 工具类 `@1027694..`：`0px`、`var(--spacing)`、`calc(var(--spacing)*2)`、`calc(var(--spacing)*2.5)`、`.75rem`、`1rem`、`inherit`、`var(--cds-message-bubble-pad-x)`；另有 `.cds-row-line{--cds-outset-x:var(--cds-pad-xs)}`（`@75156`） |
| `ms-outset` / `me-outset` / `mx-outset` | 变（成为真类） | CSS `@72247`：`.cds-btn-wraps:where([class~=justify-start],[class~=ms-outset]){text-align:start}`；用法：`{"--cds-outset-x":"var(--cds-pad-md)"}` + `className:"… ms-outset"`（`c66fd7208-BDWQsVFl.js@1012` 等多处） |
| `stacks:ms-outset stacks:max-w-[calc(100%_+_var(--cds-outset-x))]` 这组搭配 | 在（去掉 `stacks:` 前缀） | `shared-21-D_O7kA_7.js@796161`：`Ht?"ms-outset max-w-[calc(100%_+_var(--cds-outset-x))]":"max-w-full"`，同时 `style:he` 注入 `--cds-outset-x` |

---

## 10.3 ch18 · TurnStatus 与 row 原语

### 10.3.1 结构与状态 —— **在**

- 根：`shared-21@802056` 后 `Pk("div",{…ref:t,…f,"data-cds":"TurnStatus",…Bn,"data-state":ie,"data-unframed":Vn,…})` —— `data-state` 仍在，**新增 `data-unframed`**。
- 子件导出：`shared-21@809066` `ED({…,StatusMark:zW,Phrases:dH,…_R,…fI})` —— `Step`（`xf={stamp:{"data-cds":"TurnStatusStep"},…}`）与 `Phrases` 都在。
- `data-state="busy"` 判断仍在去重键函数里：`shared-21@802056` 后 `function Jp(e,t){…if(r.props.state==="busy"){let e=String(r.key);n=n===void 0?e:n+"\0"+e}}` —— **多了一个过滤谓词参数 `t`**（`mkU(r,t)`），并新增排序版 `jLE(e){…return[...e].sort().join("\0")}`。

### 10.3.2 row 原语属性 —— **13 → 15（新增 2 个），1 个属性丢了 CSS 消费**

`derived`（CSS + JS 全量统计 `data-cds-row[a-z-]*`）：`row`(42) / `row-level`(8) / `row-cut`(16) / `row-mark`(1, 仅 JS) / `row-media`(7) / `row-subject`(2) / `row-action`(4) / `row-navigate`(19) / `row-toggle`(45) / `row-toggle-stretched`(3, 仅 JS) / `row-panel`(41) / `row-slides-transform`(6) / `row-slides-translate`(8) + **新** `row-title`(1) / `row-title-when-cut`(1)。

| 变化点 | 证据 | 类型 |
| :--- | :--- | :--- |
| **新** `data-cds-row-title` / `-title-when-cut` | `shared-21@762686`：`function BXk(e,t,n){return{"data-cds-row-title":t,"data-cds-row-title-when-cut":t===void 0?void 0:n,...e}}` | observed |
| `data-cds-row-toggle` 有了**取值** | `shared-21@800729`：`"data-cds-row-toggle":qe?"":"text"`（v5 只记录布尔式属性） | observed |
| `data-cds-row-mark` 的 `order:-9999` 不再是属性选择器规则 | 主 CSS 中 `[data-cds-row-mark]` **0 命中**；等价物移到元素 class `order-first`：`shared-21@785637` `…"data-cds-row-mark":"",className:"relative order-first flex h-[1lh]…"`，而 `.order-first{order:-9999}` 在 `@584819` | observed |
| `data-cds-row-toggle-stretched` 仅剩 JS 发射方 | 3 处全在 `shared-21`；CSS 中 **0 命中**（改由 `stretch` prop + `reach` 类表达） | observed |
| 透明焦点环 | 仍在，且拆成两个 `@supports` 分支：`@29649` `@supports not ((font:-apple-system-body) and (not (appearance:base-select)))` 与 `@29867` `@supports (font:-apple-system-body) and (not (appearance:base-select))`，内容同为 `outline-offset:-2px;outline:2px solid #0000` | observed |

### 10.3.3 折叠 + 浏览器查找 —— **在（逐字同构）**

`shared-21-D_O7kA_7.js`：

- `@794370`：`lt=()=>{st&&!Ze&&ct.current?.setAttribute("hidden","until-found")}`
- `@794570`：`e.addEventListener("beforematch",t)`，`t=()=>{m3(()=>it(!0)),He(!0)}`
- `@802056` 后：`st&&qZ("div",{ref:ct,"aria-hidden":!0,"data-cds-findable":"","data-find-omitted":"",className:"h-0 select-none overflow-hidden whitespace-pre-line",children:a})`
- CSS 重置里配套：`@47961` `[hidden]:where(:not([hidden=until-found])){display:none!important}`

### 10.3.4 焦点跟踪 —— **在（抽成对象，加两个新方法）**

`shared-21@782691`：`var o8={entered(e,t,n){…n.current=e.target.closest('[data-cds="TurnStatusStep"]')},left(e,t,n){…e.relatedTarget===null?queueMicrotask(…):(t.current=null,n.current=null)},watchPresses:(e,t)=>NsI(e,t),reseat:({root,line,focusedInRow,focusedInStep,lastPress})=>{…}}`
—— `relatedTarget===null` → `queueMicrotask` 二次确认（同 v5）；**新增** `watchPresses`（长按判定，附近 `n.clock.now()-n.at<=5e3`）与 `reseat`（焦点重定位）。

### 10.3.5 嵌套隔离 —— **变**（见 §10.1.3）

### 10.3.6 `--cds-outset-x` 与缩进补偿 —— **变**

- v5 的 `TurnStatus > [data-cds-row-panel]{margin-inline-start: calc(var(--msg-block-inset,.5rem) - var(--msg-text-inset,.5rem))}` 在 v20 主 CSS **0 命中**（`derived`，负结果）。
- 取而代之：面板 padding 直接吃单一缩进量 —— `shared-21@805046`：`panel:"ps-[var(--cds-assistant-message-text-inset,0px)]"`，同行还有 `jo={paddingInlineStart:"calc(var(--cds-assistant-message-text-inset,0px) + 20px + 12px)"}`。
- `--msg-block-inset` / `--msg-text-inset` 仍在别处使用（19 / 23 处命中），只是不再做那一条相减补偿。

### 10.3.7 `stacks:` 实验门控（ch18.6） —— **无**

见 §10.2.10：`data-cds-fizzy-lake` 全树 0 命中；v5 文档记的 `~=color` 631 处 / `~=type` 104 处 / `~=panels` 39 处 在 v20 无对应物。

---

## 10.4 ch19 · 引导、暂存与短语

### 10.4.1 NUX 单槽队列 —— **在（同写法 + 新选项 `silent`）**

`shared-31-C5l9_3DL.js@241191`：`function B2(e,t,n){let{dateAdded:r,priority:i,showAfterOthersDismiss:a}=t,{enabled:o,silent:s}=…,{dismiss:d,isDismissed:f}=YsF(u),…if(!l)throw XC(Error(lQ("useNux must be used within a NuxProvider")));let{registerNux:_,unregisterNux:v,currentlyShowing:y}=l;…d(e),v(e),dg.removeItem(e)…return{shouldShow:x,dismiss:b}}`
—— `registerNux(key,{dateAdded,priority,showAfterOthersDismiss},account)`、`currentlyShowing===key`、`localStorage.removeItem(key)`（`dg`）全部保留；新增 `{enabled, silent}` 选项与 `isDismissed` 预查。
另在 `shared-31@87150` 观测到一个"`currentlyShowing` 为 **Set**"的 store（`hlN.getState().currentlyShowing.size>0`）。

### 10.4.2 引导位注册表 —— **变（v5 记录的 22 名 → 12 在 / 10 无；v20 目录共 738 项）**

`cdfdddcfa-BbNMkzXN.js`：字节 35,572 → 49,203 是一个**点分隔 id 串**，`len=13,631`，`split('.')` 得 **738 项**（`derived`）。同一文件头部（offset 49 起）是这份目录的**字段 schema**：`category/class/zone/kind/owner/countsLater/loggable/tier/refusedOnlyBy/asksAhead/waitsForPromos/judgedAtOnce…`（即 v5 只观察到 `dateAdded/priority/showAfterOthersDismiss` 的调度面在 v20 已有完整元数据表）。

| v5 文档名 | v20 | v5 文档名 | v20 |
| :--- | :---: | :--- | :---: |
| ef_coachmark | ✔ | ema_setup_coach_mark | ✔ |
| ef_chat_tooltip | ✔ | routine_code_surface_coachmark | ✘ |
| ef_admin_capability_tooltip | ✔ | cheeky_fountain_intro | ✔ |
| ef_usage_menu_banner | ✔ | cowork_tamarin_coachmark | ✔ |
| chorus_onboarding_tour | ✘ | fancy_lollipop_callout | ✘ |
| hub_preview_tour | ✘ | scheduled_run_settings_tip | ✔ |
| hub_preview_panel_callout | ✘ | hub_optout_reset_notice | ✘ |
| verdant_coach | ✔ | cedar_wren_unread_callout | ✘ |
| epitaxy_simulator_nux | ✘ | github_setup_coach_mark | ✘（但 `github_setup_coach_mark` 仍在 `c10b46121-CRCDZB-2.js` 出现，未进该 738 串） |
| epitaxy_files_tree_nux | ✔ | | |
| epitaxy_diff_file_list_nux | ✔ | | |
| epitaxy_thimble_nux | ✔ | | |
| first_skill_nux | ✘ | | |

（注：v5 文档只列了 22 个键名，可能本身是抽样；"738 项"是 v20 目录的实测规模，两侧不可直接比规模。）

### 10.4.3 成对遥测 —— **变（原键对已消失）**

v5 文档的 `chorus.nux.surface_select_coachmark.displayed/dismissed` 在 v20 **0 命中**；`chorus.*` 命名空间仍在（如 `chorus.cowork_upsell_modal.displayed/dismissed`，`shared-18-BtL_wPNP.js`）；全树 `*.shown/.displayed/.dismissed` 事件键共 **399 个**（`derived`）；`*coachmark*` 事件键 8 个（如 `ccd_rc_onboarding_coachmark`、`projects_nav_coachmark`）。
促销侧换成 `claudeai.meadow_pipit.*`：`shown_1/shown_2/shown_3`、`action_upgrade`、`action_see_plans`、`action_dismiss`、`action_ignored`、`eligible`（`cae5cdd4d@7654` 后 `I_(e,t){return{event_key:\`claudeai.meadow_pipit.${e}\`,…}}`）。

### 10.4.4 `startedAt` / `useStartedAt` —— **在（同写法）**

`c28a655db-DCoaZ2BZ.js@952`：`function Dv(e){return e.startedAt??=performance.now(),e.startedAt} function X9(){let e=ak(bb),{0:t}=Q$(()=>e===null?void 0:Dv(e));return t}` —— 惰性 `??=`、读 context、返回同一时间戳；下一行 `TG(n?.scope)` 仍是 scope 校验位。

### 10.4.5 `holdStash`（发送中扣住附件） —— **无（语义被 `heldForSendUpTo` + `messageWaitsForFiles` 取代）**

- 全树 `holdStash` / `machineSendActive` / `sendActive` **0 命中**（`derived`）。
- v20 附件选项对象（`c33aef3f6-DrCZVzlk.js@34504` `OV`）解构出：
  `{maxFiles, uploadOnAttach, maxImageSide, storeAsIs, pdfTextFallback, wholePdfFirst, maxTotalBytes, attachTiming, takeUnfit, sayOverCount, largeFiles, heldForSendUpTo, messageWaitsForFiles, sendsAhead, deletesRemoved, deleteRefused, keepsAllRestaged}`
  并在 `cc7f2561a-UtNkMetx.js@96998` 组装同一份对象（`y=v?16:void 0`、`b=v&&p===void 0?67108864:void 0` → `heldForSendUpTo` 缺省时 `maxTotalBytes=64 MiB`）。
- 即："忙时扣住"由布尔信号演化为**带字节预算的 `heldForSendUpTo` + `messageWaitsForFiles` + `sendsAhead`** 三件套（`inferred`：命名与并列关系推断；未见 `machineSendActive` 的直接替代调用点）。

### 10.4.6 `quotesAsRows` / `restoredIds` —— **在**

`c1a801e51-au8jxnry.js@19714`（输入条实体解构）：`{…,isDraftPhase:c,quotesAsRows:l,replyEditorMarks:u,draftOnThisComputer:d,allowRemoteFiles:f,sendsAhead:p,largeFiles:m,sshAttachmentsEnabled:h,…}`；
`@28222`：`I_( {images,fileAttachments,uploadingFile,failedFileIds,retryableFileIds,onRetryFile,cannotGoIds,snippets,restoredIds,freshPastes,quotesAsRows,replyEditorMarks,cardsSessionId,draftOnThisComputer,annotations,…,onEditSnippetText,onEditReply,…} )`。
`c33aef3f6-DrCZVzlk.js@279011` 侧：`restoredIds:h,…,quotesAsRows:v=!1,draftOnThisComputer:y=!1,…,freshPastes:g,everydayPastes:_`。
v5 的"`quotesAsRows` 语义为推断"在 v20 仍只能推断（`inferred`）；`restoredIds` 用途不变但与更多同级开关并列（新增 `freshPastes`/`everydayPastes`/`pictureEdits`/`dragOut`/`fileLane`）。

### 10.4.7 `Phrases` 座位模型 —— **变（seat / spare 消失，改成单行省略）**

| v5 | v20 |
| :--- | :--- |
| `data-cds-phrases-seat`（默认 / `after-mark`）+ `data-cds-phrases-spare`（`h-0 min-w-0 flex-1` 零高占位） | 全树 `phrases-seat` / `phrases-spare` **0 命中**（`derived`） |
| — | `shared-21@804477`：`t0("span",{"data-cds-phrases":"",className:"block min-w-0 max-w-full",children:Oq("bdi",o,"block overflow-x-clip text-ellipsis whitespace-nowrap",r)})` |

新模型：一个 `max-w-full` 的块 + 内部 `bdi` 单行 `text-ellipsis whitespace-nowrap overflow-x-clip`；仍是"布局不因文案长短跳变"，但靠**省略号截断**而不是零高占位器（`inferred` 语义，`observed` 结构）。

---

## 10.5 ch20 · 揭示、按压与扫光

### 10.5.1 MessageActions 的 9 个变量 —— **在（数值全同 + 多一条 @property）**

`c6a992d55@193426`（`.cds-root`）：
`--cds-message-actions-reveal-in-duration:var(--cds-dur-snap); …-in-ease:var(--cds-ease-snap); …-in-delay:.1s; …-out-duration:var(--cds-dur-fast); …-out-ease:var(--cds-ease-snap); …-out-delay:0s; …-scale:none; …-origin:top`
（8 个 + `--cds-message-actions-opacity` = 9）。依赖的令牌值未变：`--cds-dur-snap:.12s`、`--cds-dur-fast:60ms`、`--cds-ease-snap:cubic-bezier(.32, .72, 0, 1)`。

v20 增量：
- `@193790` 后新增 `@property --cds-message-actions-opacity{syntax:"<number>";inherits:false;initial-value:1}`，并有 `@supports (-webkit-nbsp-mode:normal){@property …{inherits:true}}` 覆盖。
- 应用处从 `[data-cds=MessageActions][data-reveal]` 变为 `[data-reveal][data-cds=MessageActions]:is(*,._)`（属性顺序无关，`:is` 抬特异性），编排属性同 v5。
- 新增 `:has([data-popup-open])` 保持显示（`@197113`/`@198474`）、`@media (hover:none)` 强制常显且 `transition-property:none;scale:none`（`@200389`）、`@starting-style` 起始态（`@195710` 附近）、`[data-cds-own-fade]` 让位子层。

### 10.5.2 按压物理：`cds-btn-squish` —— **无（换成涂层面按压）**

| 项 | 结论 | 证据 |
| :--- | :--- | :--- |
| `cds-btn-squish` | **无** | 全树 0 命中 |
| `--cds-btn-press-sx/-sy` | **无** | 0 命中 |
| `--cds-btn-spring`（15 点 `linear()` 弹簧） | **无** | 0 命中；主 CSS 里 `linear(` 仅剩 1 处（`@398512` 的 `.message-fade-up` 缓动表） |
| Card 挤压 `[data-cds=Card]:has([data-cds=CardLink]:active)` + `clip-path: inset(0 round …)` | **无** | `data-cds-card-press-s` 0 命中；`[data-cds=Card]:has([data-cds=CardLink]:active)` 未在 CSS 找到 |
| 替代物 | 新 | `@483473/483650/483866`：`.cds-btn:where(:active)>*>.cds-btn-paint:where([data-cds-press=layer]){background-image:var(--_btn-layer), var(--_btn-layer)}`、`…[data-cds-press=box]{background-color:var(--_btn-hover)}`、`…[data-cds-press=box]:after{box-shadow:inherit;background-color:var(--button-held-layer-override,var(--_btn-held))}`；同样的"held 层"给 `.press-states:active`（`@782207`）与 `.cds-list-row-press`（`@1179099`） |

> 结论：v20 的按压反馈是**颜色层/涂层**（`data-cds-press=box|layer` + `--_btn-held`），不再缩放、不再用弹簧回位。`CardLink` 组件仍在（≥6 文件），但无卡片级缩放裁剪。

### 10.5.3 ShimmerText 钟形 9 档扫光 —— **变（9 档钟形 → 3 档线性；新增双模式）**

| 项 | v5 文档 | v20 观测 |
| :--- | :--- | :--- |
| `--cds-shimmer-text-bell-stops`（9 色标，`color-mix` 16/46/83/100/83/46/16） | 有 | **无**（`bell-stops` 0 命中） |
| `--cds-shimmer-text-bell-band-stops` | 有 | **无** |
| `--cds-shimmer-text-keyframes-rtl` | 有 | **无**（RTL 改为 `--cds-shimmer-text-angle:240deg` + `animation-name:…-rtl`，`@556685` 段） |
| `--cds-shimmer-text-delay` / `-play-state` | 有 | **仍在**（`-delay`、`-play-state` + 新增 `-far-play-state`） |
| 渐变本体 | 9 档钟形 | `@556685` 后：`.cds-shimmer-text:where([data-cds-shimmer-mode=fallback]){background-image:linear-gradient(var(--cds-shimmer-text-angle,120deg), var(--cds-shimmer-text-ink) 37.5%, var(--cds-shimmer-text-peak) 50%, var(--cds-shimmer-text-ink) 62.5%);…}`，`-peak:color-mix(in srgb, var(--cds-shimmer-text-ink) 30%, white)` |
| strong 变体（只换 `cubic-bezier(.45,0,.55,1)`） | 有 | **无**（`cds-shimmer-text-strong` 0 命中；该曲线仍出现在 `cds-page-tabs-arrive`，`@214280`） |
| 新机制 | — | ① `data-cds-shimmer-mode=composited|fallback`（`@556685`）；② `data-cds-shimmer-tone=default`（换 ink/peak，暗色模式另给）；③ `[data-cds-shimmer-clone]` + `-webkit-mask-clip:text` + `@supports ((-webkit-mask-clip:text)) and (-webkit-app-region:drag)` 的克隆层（`@211838` 段） |

---

## 10.6 ch21 · 扫光两套实现、促销三重门控、MessageActions 契约

### 10.6.1 band / shine 两套实现 + 15% 双端驻留 —— **在（多两条 RTL 关键帧）**

`c6a992d55@210644` 起 4 条关键帧，位移/驻留/曲线与 v5 一致：

- `cds-shimmer-text-shine{0%,15%{background-position:83.333% 0;animation-timing-function:cubic-bezier(.714,.121,.211,.888)}85%,to{background-position:16.667% 0}}`
- `cds-shimmer-text-shine-rtl`（16.667% → 83.333%）
- `cds-shimmer-text-band{0%,15%{animation-timing-function:cubic-bezier(…);translate:-62.5%}85%,to{translate:-12.5%}}`
- `cds-shimmer-text-band-rtl`（-12.5% → -62.5%）

新用法：`band` 用在 `[data-cds-shimmer-clone]:after`（`@211838`：`background-image:linear-gradient(120deg in srgb, transparent 37.5%, var(--cds-shimmer-text-peak,transparent) 50%, transparent 62.5%)` + `animation:3s linear infinite cds-shimmer-text-band`）；`shine` 用在 `fallback` 模式的元素本体（`background-clip:text`）。RTL 走 `[dir=rtl] :dir(rtl)` 分支（`@212299`）。

### 10.6.2 促销：时间闸 —— **在（同四态 + 新增多步/封顶/点击冷却状态机）**

`cae5cdd4d-LeReGGob.js@9452`：

- `PD="mpp-d0seen"`；`cY(e){return[PD,\`${PD}-d${ye(e)}\`]}`，`ye(e)`=`new Date(e).toISOString().slice(0,10).replaceAll("-","")`（**日戳是明文 YYYYMMDD，不再是 hash**）。
- `Fr(e,t,n,r,i,a)`（= v5 `day0State`）：`[t,n,r].find(e)` 无命中 → `"no_day0_marker"`；有 `markedAtMs` → `a-s>=14*Cg?"cleared":"too_recent"`；无 `PD` → `"unsighted"`；否则 `for(let t=0;t<=14;t+=1){…ye(c-t*Cg)…}` → `"too_recent"` / `"cleared"`。四态与 14 天回看逻辑同构（14*Cg = `864e5*14`）。
- **新增**：`Kg=TR(()=>RegExp("^mpp-(?:s[123](?:d\\d{8})?|closed|clickd\\d{8}|d0seen(?:-d\\d{8})?)$"))`（标记键白名单校验）与 `T7(e,t)` 多步状态机：`/closed|cap_reached|shown_today|cooldown|click_cooldown/`，三步 `_v=[1,2,3]`（`mpp-s1/s2/s3`），shownOn 冷却 31 天 / click 冷却 30 天 / 回看 120 天。

### 10.6.3 促销：空间闸 —— **在（选择器扩了）**

`cae5cdd4d@6913`：`Ck(e,t){let n=t.closest('[hidden], [aria-hidden="true"]');return(n===null||!e.contains(n))&&t.getClientRects().length>0}`（= v5 `isVisible`）；
`mj(e)`：`…let n=t.contains(e)?null:e.closest("[data-composer-card-holder]"),r=n?.parentElement??t; if(n$(r)||r.querySelector('[data-cds-dock-next] + [data-testid="held-composer-line"]'))return!0; for(let e of r.querySelectorAll("[data-cds-dock-item], [data-cds-dock-card], [data-band] [data-notice]")) if(!n?.contains(e)&&!e.closest("[data-account-notice-region],[data-next-steps-seat]")&&Ck(r,e))return!0`。
—— 仍是"dock 有内容 → 忙"，排除集从 `[data-account-notice-region]` 扩到 `[data-account-notice-region],[data-next-steps-seat]`，并新增 `[data-cds-dock-next] + held-composer-line` 与 `[data-band] [data-notice]` 两类占用源。

### 10.6.4 促销：视口闸 —— **在（8px 容差内联）**

`cae5cdd4d@7654`：`hI(e){let t=ln(e);…let n=e.ownerDocument.querySelectorAll("[data-turn-key], [data-cds='AssistantMessage'], [data-is-streaming]"),r=n.item(n.length-1);…let{bottom:i}=r.getBoundingClientRect();return i>=0&&i<=t.innerHeight+8}` —— 选择器列表、`+8` 容差与 v5 逐字相同（`TOLERANCE` 常量名消失）。

### 10.6.5 MessageActions 属性契约 —— **在（+2 属性，触屏尺寸迁到 CSS）**

`shared-8-C2P60PlZ.js@377117`：
`uZ("div",{ref:w,"data-cds":"MessageActions","data-reveal":m,"data-always-visible":A,"data-placement":j,role:"toolbar","aria-label":M,"data-size":N,tabIndex:-1,onKeyDown:D,onFocus:O,"data-cds-wrap":P,className:F,…u,children:I})`

| 项 | v5 | v20 |
| :--- | :---: | :---: |
| `data-reveal` / `data-always-visible` / `data-placement` | ✔ | ✔（`j = x ? "beside" : void 0`，仍只有 `beside`；但**主 CSS 里 `[data-placement=beside]` 0 命中**，由 `.cds-message-actions` 类承担样式） |
| `role="toolbar"` + `tabIndex:-1` | ✔ | ✔ |
| `data-size`（`xs`/`base`→省略） | — | **新** |
| `data-cds-wrap` | — | **新** |
| `DeferredMessageActions` / `RovingMessageActions`（`defer && !alwaysVisible` 走延迟版） | — | **新** |
| 触屏尺寸（`TOUCH_XS`/`TOUCH_H`/`TOUCH_WRAP` 常量） | 有 | **常量 0 命中**；等价规则迁进 CSS：`@604404` `@media (pointer:coarse),(hover:none){.cds-message-actions:where([data-cds-wrap]){flex-wrap:wrap}.cds-message-actions[data-size=xs]{--cds-h-control--xs:calc(2rem * var(--cds-rem-scale,1));height:calc(1.5rem * var(--cds-rem-scale,1))}…}` |
| 运行时注入的私有样式（新机制） | — | `cd220076c-DNelLYVv.js@91214`：`("c5eced487", "._tucked_w2pwn [data-turn-key]>*>[data-cds=MessageActions]{…}")` —— 通过 `<style data-inline-css>` 运行时插表，与 `[data-always-visible]` 组合决定 `pointer-events` |

### 10.6.6 `fateVariant` —— **无（v5 未解项之一：直接消失）**

全树 `fateVariant` **0 命中**（v5 载体 `c54bf5722-*` / `cc43287c9-*` 在 v20 都还存在：`c54bf5722-DZBdpJ21.js`、`cc43287c9-D7gzL62E.js`）。同层的 `heldForSendUpTo`/`wholePdfFirst`/`sayOverCount`/`largeFiles`/`sendsAhead`/`deletesRemoved`/`deleteRefused`/`keepsAllRestaged` 是新增开关。→ v5 的"值域未定"问题在 v20 **作废**（不复存在）。

### 10.6.7 snippet 编辑 —— **部分变（写路径已观测，编辑器 UI 仍 unknown）**

- 引擎侧新增/确认写路径：`c33aef3f6-DrCZVzlk.js@78644`：`updateSnippetText(t,r){pH(e.now).includes(t)||gZ(e,[{id:t,kind:"text",text:r}]);Mb(e,t,{text:r});n()}`（另见 `restoreSnippets`）。
- 装配：`cc7f2561a-UtNkMetx.js@240706` `onEditSnippetText:Z.updateSnippetText`；`c1a801e51-au8jxnry.js@26328` `updateSnippetText:re.updateSnippetText`；`c10f0af0c-oL8vPR0g.js@1168485` `onEditSnippetText:s.updateSnippetText`。
- 消费处：`c33aef3f6@279184` 附件条解构出 `onEditSnippetText:k`，但**未能定位编辑器形态**（内联/弹层/保存时机）→ `unknown`。

---

## 10.7 `clawdQuestEngine` 与 `clawdQuest` 家族

| 事实 | 证据 | 类型 |
| :--- | :--- | :--- |
| v20 的 1.4 MB chunk 是**游戏引擎包**（`packages/clawd-quest`） | `app/.vite/renderer/main_window/assets/clawdQuestEngine-HDl1WZ2B.js`（1,423,971 B），尾部 `export{Be as createClawdQuest,Ve as soundUrls}` | observed |
| 内嵌 SFX 资源（base64 data URI） | 头 `var e="data:audio/mpeg;base64,…"`；尾部映射表含 `results-good-v001.mp3`、`story-card-{short,medium,long}-v001.mp3`、`ui-click-v001.mp3`、`ui-sound-on-v001.mp3`、`ultra-transform-v001.mp3`，路径前缀 `packages/clawd-quest/assets/sfx/…` | observed |
| **消费点 = 离线小游戏（启动/加载失败浮层）** | `MainWindowPage-Ceq-1Lhk.js@47400` 起 `fi=()=>l(()=>import("./clawdQuestEngine-HDl1WZ2B.js"),__vite__mapDeps([6,7]),…)`；`mi({onPlayingChange,clearRef})` 调 `t.createClawdQuest(e,{theme,sounds:{urls:t.soundUrls},topInset,reducedMotion,storage,clearRects,onModeChange})`，渲染 `div{"data-offline-game":!0,role:"application",tabIndex:0,"aria-label":"Press Space to play"}`；仅当 `e.offlineGame===!0` 时挂载（`@53569` 附近），失败上报 tag `shellBoot:"offline-game"` | observed |
| 独立 CSS 命名空间 `--cq-*` | `style-D2dbTUTE.css`（10,491 B）内 `#cq-story/#cq-storyWrap/#cq-topBar/#cq-questChips/#cq-ultraChip/#cq-controls`、`.cq-root`；`[data-offline-game] .cq-root` 覆盖三套字体变量、`[data-offline-game] #cq-topBar,#cq-controls{pointer-events:auto;-webkit-app-region:no-drag}`；`--cq-*` 共 18 个（`derived`：bg/bg-rgb/btn/btn-active/chip/font-{mono,sans,serif}/ink/ink-faint/ink-soft/line/line-2/line-3/panel/shadow/slip-shadow/top-inset） | observed |
| 与 v18 同名 CSS 的关系 | v18 时代同址文件为 `clawdQuestEngine-C2Z1JudX.css`（v4/v18 文档记载，10,425 B，`cq-fadeIn`/`cq-slipIn`）；v20 该 CSS 已并入 `style-D2dbTUTE.css`（10,491 B，仍 0 个 CDS token） | doc-derived + observed |

**判定**：不是 v20 新增功能（v4/v18 已存在同名 chunk+CSS），但 v20 有**新的可见落点**：`offlineGame` → `[data-offline-game]` 的 `Press Space to play` 覆盖层（`observed`），即"离线时的 Clawd Quest 小游戏"。
旁边还有一个同属 Clawd 家族的独立彩蛋：`ce78157a2-D5Uj_nyH.js`（`claude-code-celebration`，含 `/images/spotlights/claude-code-celebration/Clawd-Dancing.gif` 与 `/images/clawd/core/Clawd-Still.png`，遥测 `cc_celebration.shown/dismissed`）。

---

## 10.8 v20 相对 v5 文档**新增/消失**的可视模式

### 10.8.1 关键帧清单（derived）

主 CSS `@keyframes` 共 **125** 个（全唯一），其中 `cds-` 前缀 **53** 个。
与 **v5 全部 21 篇文档**（`grep -rl`）比对：

| 仅出现在 v20（v5 文档 0 命中） | 定义/消费证据 |
| :--- | :--- |
| `cds-arrive` | `@213765` `@keyframes cds-arrive{0%{opacity:.25}}` + `[data-cds-arrived]>:not([data-cds-stays]){animation:cds-arrive var(--cds-dur-snap) var(--cds-ease-out)}`；JS `cefd85bad-CBr--ai5.js`（整包 782 B）：`r.setAttribute("data-cds-arrived","")`，`animationend` 且 `animationName==="cds-arrive"` 且目标为直接子代时 `removeAttribute`，开关是 frame 能力 `fadeOnArrival` |
| `cds-progress-shimmer` | `@206902` 段：`.cds-progress-shimmer:is(*,._):after{…linear-gradient(90deg, transparent, color-mix(in srgb, var(--cds-on-accent) 30%, transparent), transparent)…;animation:3s steps(63,end) infinite cds-progress-shimmer}` + `.cds-progress-shimmer-track`；消费 `c46b5f8c5-LZoKROLO.js@5043`：`u&&t0("div",{hidden:o>0,className:uo("cds-progress-shimmer-track",lD[c])})`、`d=c&&a!==null&&a>0&&a<1&&"cds-progress-shimmer"`（`XP("Indicator")` 的 `shimmer` prop） |
| `cds-um-enter` | `@385619` `@keyframes cds-um-enter{0%{transform:scale(.92)translateY(6px)}to{transform:none}}` + `.cds-um-enter{transform-origin:100%;animation:.45s cubic-bezier(.34,1.3,.64,1) cds-um-enter}` + RTL `transform-origin:0` + reduced-motion 关闭；消费 `cfad05426-Tr862Khl.js@104724`（`Ee=y&&b&&"cds-um-enter"`，同段有 `t.delivery?.stopped?"stopped":…`） |

其余曾在 v5 文档出现的名字（`cds-progress-sweep`、`cds-pill-*`、`cds-placeholder-reveal`、`cds-resolve-*`、`cds-working-dot-*`、`cds-page-tabs-arrive`、`cds-page-title-leaves`、`cds-skeleton-breathe`、`cds-grid-rows-in`、`cds-morph-in`、`cds-dot-pulse`、`cds-chip-in`）在 v20 主 CSS **都还在**（对照 `@keyframes` 提取结果）。

### 10.8.2 新的属性/机制（非 v5 文档记载）

| 新名字 | 位置 | 作用 |
| :--- | :--- | :--- |
| `:is(*,._)` 特异性把戏（282 处） | 主 CSS 各处 | 取代 `:where(.cds-root) …`（`.cds-root` 仍 233 处、`:where(.cds-root)` 13 处，两者并存）——组件样式自带"1 个类"的特异性 |
| `[data-cds-press=box|layer]` + `--_btn-held` / `--button-held-layer-override` | `@483473`+ | 按压的涂层模型（取代 squish） |
| `data-cds-reveal-on-hover`（`status`/`step`/无值）+ `data-cds-own-fade` + `.cds-row-reveal` | `@520453`、`shared-8@377117` | hover 揭示的 opt-in 机制（取代嵌套排除） |
| `data-cds-shimmer-mode` / `-tone` / `[data-cds-shimmer-clone]` | `@211838`、`@556685` | 扫光的合成层/回退层双模式 |
| `data-cds-title-leaves` / `[data-cds-part=page-title-motion]` | `@214280` 段 | 页面标题离场 + `view-timeline` 分支 |
| `data-cds-actions-scope` / `data-cds-fade-cut` / `data-cds-ground` / `data-cds-arrived` / `data-cds-stays` | `@196411`、`@225587`、`@47961`、`@213765` | 各类作用域/裁切/地表/到达标记 |
| `<style data-inline-css>` 运行时插表 | `cd220076c@91214`、`ce78157a2@1661` | 组件私有 CSS 走 JS 字符串 + CSP nonce，而非构建期 CSS |
| `@starting-style` 20 处 / `animation-trigger` 17 处 / `view-timeline` 5 处 | 主 CSS（`derived`） | 新引擎特性探测面（v5 文档未记） |
| `data-cds-dock-{late,drawn,composer-follows,stage,next,message,rests,tip}` | §10.2.1 | dock 语义扩容 |

`@property` 计数（v20 度量）：**168 条声明 / 155 个唯一名**；`@supports` 297 个。

---

## 10.9 差异汇总表

| # | v5 篇 | 条目 | 判定 | 关键变化（v20） | 主证据 |
| :-: | :-: | :--- | :-: | :--- | :--- |
| 1 | 16.1 | sticky-edge 3×`@property` + 3×关键帧 | **在/变** | 时间轴搬到 `.sticky-edge-timeline`；阈值 `4×spacing`；`-end` 方向反转；加 `view-timeline` 分支 | `c6a992d55@369451/369803/500172/1016480` |
| 2 | 16.2 | flipbook `steps(n, jump-none)` | **在/变** | 选择器 `.cds-flipbook:is(*,._)`（不再挂 `.cds-root`）；证据表明是雪碧图资产播放器 | `@205650`、`cc8fbca95@1219` |
| 3 | 16.3 | TurnStatus 作用域级联 `:not(:where([data-cds=TurnStatusStep] *))` | **变** | guard 删除 → 改 `data-cds-reveal-on-hover` opt-in + `.cds-row-reveal`；颜色改普通后代级联 | `@520453`、`@943234` |
| 4 | 16.4 | CoachMark 失焦 `inherit` 中和 | **在** | 覆盖组件 3→4（多 `.shell-button`） | `@241125` |
| 5 | 16.5 | dock 六态掩码 + masked/host-fade 互斥 | **在/变** | 属性 8→16；`bg-page`→`bg-ground`；`page-fade-b-soft`→`cds-dock-fade` | `@189275`、`@481236` |
| 6 | 16.6 | elicitation 步骤化表单 | **在（扩）** | 同逻辑同焦点序；`elicit-*` 类 66 个；载体改为内联 HTML 模板 | `c1bda80f2@337329/73852/318546` |
| 7 | 16.x | 窗口级降饱和 | **在** | role-accent×13 → gray；壳层另有 `--df-inactive-ink`/`filter:opacity(.4)` | `@240024`、`shared-styles@172131` |
| 8 | 17.1 | dock 7+2 属性 | **变** | 16 个；新增 late/drawn/composer-follows/stage/next/message/rests/tip | §10.2.1 表 |
| 9 | 17.1 | `x_="opaque"`（文档称"不是属性"） | **纠正** | v20 明确是 `data-cds-dock-static=opaque` 的取值（8 处规则） | `@186191` |
| 10 | 17.2 | Group 推导 host-fade=`masked&&!fade` | **在** | 另加 `composerFollows` → `data-cds-dock-composer-follows`、`Kv.Provider` | `shared-3@316536` |
| 11 | 17.3 | 逐项铺底 + 40px 上渐隐 | **在/变** | `bg-ground` + `.cds-dock-fade:before`（同为 `height:10×spacing`=40px，4 段 `color-mix`） | `@481236`、`shared-3@317306` |
| 12 | 17.4 | hasContent 三排除 | **在** | 逐字同构（`FV`/`NsT`） | `shared-3@314356` |
| 13 | 17.5 | 共享观察器 `attributeFilter:["hidden"]` | **在** | 同构；消费侧多 `motion.isBusy?.()` | `shared-3@314869/316009` |
| 14 | 17.6 | 统一 `margin-bottom: gap-xs` | **变** | 枚举列表不变，但 v20 是 `:not(...)`（取反）+ root/group 限定 | `@189579`（与 v5 文档不一致，见 §10） |
| 15 | 17.7 | reveal-in/out + `leaving` | **在/变** | `cds-reveal-in` 参数化（`--_cds-reveal-from/-rise`）；`cds-reveal-out` 不再用于 dock | `@212930` |
| 16 | 17.8 | dock 路由白名单 | **变** | 8→7，删 `/admin-settings/chat` | `shared-3@223150` |
| 17 | 17.9 | `live`/`typeable`/`cap` 竞速 | **在** | 逐字同构（`A0`/`zX`/`s4`） | `cb1e253a0@16820`、`shared-3@223499` |
| 18 | 18.1 | TurnStatus/Step/Phrases 子件 | **在/变** | 根新增 `data-unframed`；`Phrases` 改单行省略（见 §19） | `shared-21@802056/809066` |
| 19 | 18.2 | row 原语（13 属性） | **在/变** | +`row-title`/`-when-cut`；`row-toggle` 有值 `text`；`row-mark`/`-stretched` 丢 CSS 消费 | `shared-21@762686/800729/785637` |
| 20 | 18.3 | busy 去重键 `\0` | **在** | 多过滤谓词参数；新增排序版 `jLE` | `shared-21@802056` 后 |
| 21 | 18.4 | `hidden="until-found"` + `beforematch` | **在** | 逐字同构（含 `data-cds-findable`/`data-find-omitted`） | `shared-21@794370/794570/802056` |
| 22 | 18.5 | 焦点按 Step 聚合 + 微任务复查 | **在** | 抽成 `o8{entered,left,watchPresses,reseat}` | `shared-21@782691` |
| 23 | 18.6 | `stacks:` + `fizzy-lake~=color` 门控 | **无** | 0 命中；`stacks` 退化为组件 prop | §10.2.10 |
| 24 | 18.7 | `--cds-outset-x/y` + 双缩进相减补偿 | **变** | 变量/@property 在、取值扩容；相减补偿规则没了，改 `ps-[var(--cds-assistant-message-text-inset)]` | `@243514`、`shared-21@805046` |
| 25 | 19.1 | `useNux` 单槽队列 | **在** | 同写法；+`{enabled,silent}`、`isDismissed`；另有 Set 版 store | `shared-31@241191/87150` |
| 26 | 19.2 | 22 个命名引导位 | **变** | v5 22 名：12 在 / 10 无；v20 目录 738 项 + 元数据 schema | `cdfdddcfa@35572` |
| 27 | 19.3 | 成对遥测 displayed/dismissed | **变** | `chorus.nux.surface_select_coachmark.*` 0 命中；促销用 `claudeai.meadow_pipit.*` | `cae5cdd4d@7654` |
| 28 | 19.4 | `startedAt ??= performance.now()` | **在** | 逐字同构 | `c28a655db@952` |
| 29 | 19.5 | `holdStash` + `machineSendActive()` | **无** | 0 命中；→ `heldForSendUpTo`(+64 MiB 缺省) / `messageWaitsForFiles` / `sendsAhead` | `c33aef3f6@34504`、`cc7f2561a@96998` |
| 30 | 19.6 | `quotesAsRows` / `restoredIds` | **在** | 仍在（+`freshPastes`/`everydayPastes`/`pictureEdits`/`dragOut`） | `c1a801e51@19714/28222` |
| 31 | 19.7 | Phrases 座位 + 零高占位 | **无/变** | `phrases-seat`/`-spare` 0 命中；改 `[data-cds-phrases]` + `bdi` 单行省略 | `shared-21@804477` |
| 32 | 20.1 | MessageActions 9 变量揭示编排 | **在** | 8 个值全同；+`@property --cds-message-actions-opacity`、`@starting-style`、`:has([data-popup-open])` | `@193426`、`@197113` |
| 33 | 20.2 | `cds-btn-squish` + 弹簧 + Card 挤压 | **无** | 全部 0 命中；→ `[data-cds-press=box|layer]` 涂层按压 | `@483473` |
| 34 | 20.3 | ShimmerText 9 档钟形 | **变** | 9 档 → 3 档（`ink 37.5% / peak 50% / ink 62.5%`）；`-strong` 无；+composited/fallback 双模式与 clone 层 | `@210644`、`@556685`、`@211838` |
| 35 | 21.1 | band vs shine + 15% 双端驻留 | **在** | 4 条关键帧（含 RTL）；band 用于克隆层、shine 用于 fallback | `@210644` |
| 36 | 21.2 | 促销时间闸（`mpp-d0seen` 日戳 + 14 天） | **在/变** | 四态同构；日戳从 hash 改明文 `YYYYMMDD`；+`mpp-s1/s2/s3` 多步与 5 种 blocked | `cae5cdd4d@9452` |
| 37 | 21.2 | 促销空间闸 | **在/变** | `getClientRects()` 判可见不变；排除集 +`[data-next-steps-seat]`，占用源 +2 类 | `cae5cdd4d@6913/7306` |
| 38 | 21.2 | 促销视口闸 8px | **在** | 选择器与 `+8` 同构 | `cae5cdd4d@7654` |
| 39 | 21.4 | MessageActions 属性契约 | **在/变** | +`data-size`、`data-cds-wrap`、Deferred/Roving；触屏常量迁进 CSS；运行时插 `_tucked_w2pwn` | `shared-8@377117`、`@604404`、`cd220076c@91214` |
| 40 | 21.5 | `fateVariant` | **无** | 0 命中 → v5 未解项作废 | 全树检索 |
| 41 | 21.5 | snippet 编辑 | **部分** | 写路径 `updateSnippetText`(id,text) 已观测；编辑器 UI unknown | `c33aef3f6@78644` |
| 42 | — | clawdQuest | **在（新落点）** | 1.42 MB 引擎 + `--cq-*` CSS；`offlineGame` 覆盖层 `Press Space to play` | `clawdQuestEngine-HDl1WZ2B.js`、`MainWindowPage@48651` |
| 43 | — | 新关键帧 | **新** | `cds-arrive` / `cds-progress-shimmer` / `cds-um-enter` | §10.8.1 |

---

## 10.10 未解与 unknown（明确列出查了什么）

| 项 | 查了什么 | 结论 |
| :--- | :--- | :--- |
| §10.2.6 节奏规则的 v5 原文 | v5 载体字节不可得；只有文档文字 `:is(...)` | 无法判定是 v5 文档记错（把 `:not` 写成 `:is`）还是 v20 真的取反 → 标"文档不一致风险"，`unknown` |
| §10.1.1 `-end` 关键帧方向 | 同上 | v5 文档 `0→1`、v20 观测 `1→0`；方向差异是 observed，但"v5 是否本为 1→0"`unknown` |
| snippet 编辑器形态（内联/弹层/保存时机） | 在 `c33aef3f6`/`cc7f2561a`/`c10f0af0c` 找 `onEditSnippetText`、`updateSnippetText`、`data-snippet*`、`snippet-edit*` 均无 UI 侧命中 | 写路径 observed，UI 形态 `unknown` |
| `data-cds-dock-{message,rests,tip}` 语义 | CSS 无规则，仅 JS 有 2–6 处引用，位置在大型 chunk 的传参表里 | 只知道存在，语义 `unknown`（`inferred` 仅为命名猜测，故不下断言） |
| `holdStash` 的直接替代调用点 | 全树 `holdStash`/`machineSendActive`/`sendActive` 0 命中；只在选项表里看到 `heldForSendUpTo`/`messageWaitsForFiles` | 改名/重构是 `observed`，调用链 `inferred` |
| `v5` 的 22 个 NUX 键是否为全集 | v5 文档只列 22；v20 是 738 项点串 | 不能断言"v5 只有 22 个"，只能说"v5 文档列出的 22 个里 12 在 / 10 无"（`derived`） |
| `quotesAsRows` 语义（胶囊↔行切换） | v20 仍只见 prop 贯穿（5 文件 6 处） | 仍为 `inferred`，未升级 |
| `data-placement=beside` 的样式落点 | 主 CSS / 壳 CSS / app CSS 全无 `[data-placement` | 由 JS 输出但 CSS 无消费者（可能被类名替代），`unknown` |
| v5 的 `fizzy-lake` 实验开关是否有 JS 替代 | 全树 `fizzy-lake`/`data-cds-flag` 0 命中；CSS `~=` 仅剩 3 个无关属性 | 判定该机制"无"；是否有别的实验门控未追（`unknown`） |

---

## 10.11 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E01 | observed | `c6a992d55-sZ__P-Z7.css@369451..369920` | sticky-edge 3×`@property` + 3×`@keyframes`（`-end` 为 1→0） |
| E02 | observed | `…css@500172/500520/496678/497026` | `.sticky-edge-{start,end}:after` 几何与 `@supports` 内乘法门控 |
| E03 | observed | `…css@1016480/1016560` | `.sticky-edge-timeline` 的 `animation-range`（4×spacing）与 `view-timeline` 第二分支 |
| E04 | observed | `…css@205650..206087` | flipbook 关键帧/`steps(jump-none)`/`transform-box`/`:is(*,._)`/双降级 |
| E05 | observed | `cc8fbca95-Cl0X8o-k.js@1219`、`ccce67208-CH_mseyl.js@36` | flipbook = 帧数/帧率资产（雪碧图）播放器 |
| E06 | observed | `…css@520453`、`@943234` | hover 揭示改 opt-in（`data-cds-reveal-on-hover`）+ 颜色变后代级联；`TurnStatusStep` 排除 guard 不在 |
| E07 | observed | `…css@241125/240024`、`shared-styles@172131` | CoachMark `inherit` 中和（4 组件）与窗口级降饱和 |
| E08 | observed | `…css@186191/189579/189275/481236` | dock `static=opaque`、节奏规则取反、masked+host-fade 互斥、`cds-dock-fade` |
| E09 | observed | `shared-3-BfenJk3e.js@316536/316101/316009` | dock Group 推导（masked/host-fade/composerFollows）、`leaving`、`late` 写值 |
| E10 | observed | `shared-3@314356/314869`、`@223150/223499` | hasContent 三排除、共享观察器、路由 7 项、`settleAfterPaint` |
| E11 | observed | `cb1e253a0-CNTWiRk2.js@16820`、`shared-3@223499` | `typeableOrCap`/`live|typeable|cap` 与 `markComposerPresent` |
| E12 | observed | `c1bda80f2-BWJJAitW.js@52556/55465/55222/334065/337329/73852/318546/69243/319304` | elicitation 全部记录项在（含 focus-visible 与 `.elicit-skip ?? .elicit-submit`） |
| E13 | derived | `c1bda80f2` 全文件 | `elicit-*` 66 个类名 / `data-steps` 108 处 / 模板区间 62–431,699 |
| E14 | observed | `shared-21-D_O7kA_7.js@794370/794570/802056`、`…css@47961` | `hidden="until-found"` + `beforematch` + `data-cds-findable` + `data-find-omitted` |
| E15 | observed | `shared-21@782691`、`@802056`（`Jp`/`jLE`）、`@762686`、`@785637`、`@800729` | 焦点对象 `o8`、busy 去重键、`row-title*` 新属性、`order-first`、`row-toggle="text"` |
| E16 | observed | `shared-21@804477`、`…css@943234/520453` | `Phrases` 改 `data-cds-phrases` 单行省略；`cds-row-subject` 颜色规则 |
| E17 | observed | `shared-31-C5l9_3DL.js@241191`、`cdfdddcfa-BbNMkzXN.js@49/35572` | `useNux` 同构；NUX 目录 738 项 + 字段 schema |
| E18 | derived | `cdfdddcfa` 点串 | v5 22 名 → 12 在 / 10 无 |
| E19 | observed | `c28a655db-DCoaZ2BZ.js@952` | `startedAt??=performance.now()` / `useStartedAt` |
| E20 | observed | `c33aef3f6-DrCZVzlk.js@34504/279011/78644`、`cc7f2561a-UtNkMetx.js@96998`、`c1a801e51-au8jxnry.js@19714/28222` | `holdStash` 缺位、`heldForSendUpTo` 族、`quotesAsRows/restoredIds`、`updateSnippetText` |
| E21 | observed | `…css@193426/193790/194564/197113/200389` | MessageActions 9 变量 + `@property` + popup 保持 + hover:none 常显 |
| E22 | observed | `…css@483473/483650/483866/782207/1179099` | 按压改涂层（`data-cds-press=box|layer`）；`squish`/`btn-spring` 0 命中 |
| E23 | observed | `…css@210644/211838/212299/556685` | band/shine(+rtl) 15% 驻留、clone 层、3 档渐变与 `data-cds-shimmer-mode/tone` |
| E24 | observed | `cae5cdd4d-LeReGGob.js@9452/6913/7306/7654` | 促销三重门控（日戳明文、四态、空间闸、8px 视口闸）+ `meadow_pipit` 遥测 |
| E25 | observed | `shared-8-C2P60PlZ.js@377117`、`…css@604404`、`cd220076c-DNelLYVv.js@91214` | MessageActions JS 契约（+`data-size`/`data-cds-wrap`）、触屏规则迁 CSS、`_tucked_w2pwn` 运行时插表 |
| E26 | observed | `cefd85bad-CBr--ai5.js`（782 B）、`…css@213765` | `cds-arrive` + `data-cds-arrived`/`data-cds-stays` + `fadeOnArrival` 能力 |
| E27 | observed | `c46b5f8c5-LZoKROLO.js@5043`、`…css@206902` | `cds-progress-shimmer`（`steps(63,end)`）与 `Indicator` 的 `shimmer` prop |
| E28 | observed | `cfad05426-Tr862Khl.js@104724`、`…css@385619` | `cds-um-enter` 进场（`.45s cubic-bezier(.34,1.3,.64,1)`，RTL origin 0） |
| E29 | observed | `app/.vite/renderer/main_window/assets/clawdQuestEngine-HDl1WZ2B.js`（1,423,971 B） | `createClawdQuest`/`soundUrls`、内嵌 SFX、`packages/clawd-quest` 路径 |
| E30 | observed | `MainWindowPage-Ceq-1Lhk.js@47400..48942`、`style-D2dbTUTE.css@10130..10411` | `offlineGame` → `[data-offline-game]` 小游戏覆盖层；`--cq-*` 18 个命名空间变量 |
| E31 | derived | 主 CSS 全量 | `@keyframes` 125（`cds-` 53）、`@property` 168/155、`@supports` 297、`:is(*,._)` 282、`.cds-root` 233 |
| E32 | derived | 全树检索 | `fizzy-lake`/`stacks\:`/`cds-btn-squish`/`btn-spring`/`fateVariant`/`holdStash`/`phrases-seat`/`phrases-spare`/`cds-shimmer-text-bell-stops`/`cds-shimmer-text-strong` 全部 0 命中 |
| E33 | observed | `…css@243514/243715/1027694`、`shared-21@796161`、`c66fd7208@1012` | `--cds-outset-x/y` 的 `@property`、取值扩容、`ms-outset` 类化与同款搭配用法 |
| E34 | observed | `cae5cdd4d@6913/7654`、`shared-21@805046` | 促销空间/视口闸选择器；面板 padding 改 `ps-[var(--cds-assistant-message-text-inset)]` |

<p align="center"><a href="09-令牌组件与动效全量复核.md">← 第九篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="11-frame运行时与内核.md">第十一篇 →</a></p>
