---
title: 窗口、IPC 与上下文桥全量清单
part: 7
category: 宿主与运行时
domain: 宿主与运行时
---

<p align="center"><a href="06-差异总表.md">← 第六篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="08-权限会话与安全姿态.md">第八篇 →</a></p>

# 第七篇：窗口、IPC 与上下文桥全量清单

> **技术领域与英文指代**：窗口与视图构造（BrowserWindow / WebContentsView / BaseWindow）、偏好项（webPreferences）、预加载脚本（preload）、上下文桥（contextBridge）、生成式 IPC 通道（`$eipc_message$`）、传输工厂（`si()`）、发送方校验（sender guard）。

---

> **目标**：在 Claude Desktop **20.10192.0**（Electron 45.8.2 / Chromium 156.0.8078.159）的 `app.asar` 解包产物上重建「宿主面清单」（窗口/视图构造、webPreferences、preload、contextBridge、IPC 通道与接口家族），并与 `docs/v5.11492.5/07-窗口、IPC与上下文桥全量清单.md` 的记录值对比。
> **仓库只读**，全部临时脚本与中间结果在 `/tmp/ocu20-agents/work/wp01-ipc-windows/`。

---

## 7.0 关键数字一览（v20 观测/推导值）

| 指标 | v5.11492.5（基线记录） | v20.10192.0（本轮） | 变化 |
| :--- | ---: | ---: | ---: |
| 窗口/视图构造（出现次数） | 34（18 BW + 16 WCV） | **53**（25 BW + 25 WCV + 3 BaseWindow） | +19 |
| 去重后逻辑站点 | — | **52**（1 对三元分支合 1 站） | — |
| 含对象字面量 webPreferences 的站点 | 16 | **36**（31 纯字面量 + 5 带 spread） | +20 |
| 运行时计算 / 变量化 / 缺失 | 18 | **16**（7 动态 expr + 6 options 变量 + 3 BaseWindow 无 wp） | −2（另有 1 个 BrowserWindow 无 wp） |
| 本地渲染窗口目录 | 8 | **8**（同名同序） | 0 |
| preload 脚本 | 8 | **16**（13 个被 `preload:` 字段引用 + 1 个 registerPreloadScript frame preload + 1 个扩展宿主脚本 + 1 个孤立） | +8 |
| contextBridge 暴露（按文件累计行） | 65 | **84** | +19 |
| contextBridge 全局 key（去重） | — | **61** | — |
| IPC 传输 uuid | 2 | **2**（值全换） | 0 |
| IPC 接口（interface） | 19 | **130** | +111 |
| IPC 方法/通道 | 95 方法 / 102 通道 | **2210 条生成式通道**（1867 请求 + 229 事件 + 114 store） | ≈ ×21.7 |
| 完整字面量出现的 `$eipc_message$` 通道 | 11（4 claude.* + 7 electron_window.*） | **10**（7 electron_window + 3 claude.*），24 处出现 | −1 |
| 遗留（非生成式）通道名 | 7 | **22**（不含 Sentry 内部 6 条、不含 MessagePort 名 9 个） | +15 |
| 运行时拼装的通道名 | 1803（图谱口径） | **2210 全部按「前缀 + 字面量尾段」拼装**（其中前缀本身也是字面量） | — |

---

## 7.1 方法与证据边界

| 项 | 值 |
| :--- | :--- |
| 输入 | `/tmp/ocu20/app`（app.asar 解包，`.vite/build` **1076** 个 `.js`、`.vite/renderer` 8 目录）；`/tmp/ocu20/ion`（只做 `$eipc_message$` 检索） |
| 方法 | 自写 Python 静态扫描（不执行任何代码）：括号配平的迷你 JS 词法、对象字面量顶层键解析、正则定位。脚本见 `work/wp01-ipc-windows/*.py` |
| 偏移口径 | **解题文件内的字符偏移（Python `str` 索引）**，非 asar 字节偏移；文件均为已解包路径 `.vite/build/<file>@<offset>` |
| 源映射 | `.vite/build` 下 `.map` 文件 **0** 个；但 `mainView.js` 等 preload 结尾带 `//# sourceMappingURL=xxx.js.map` 注释（悬空，同 v5 结论「不发布 source map」） |
| 未做 | 无活体观测（本版 fuse 关闭 `--inspect`，沿用 v5 7.5 的边界）；未解析 wasm/原生模块内部 |

**证据等级**：`observed`=直接读到的字节/字面量；`derived`=由观测做集合运算/计数；`inferred`=语义推断（无调用证据）；`unknown`=查了但没查到。

---

## 7.2 窗口 / 视图构造

### 7.2.1 计数（derived）

扫描式：`new <alias>(BrowserWindow|WebContentsView|BaseWindow)(`，覆盖 `.vite/build` 全部 1076 个 `.js`。

| 构造 | 出现次数 | 去重后逻辑站点 | v5 记录 |
| :--- | ---: | ---: | ---: |
| `BrowserWindow` | 25 | 25 | 18 |
| `WebContentsView` | 25 | 24 | 16 |
| `BaseWindow` | 3 | 3 | （v5 未记录，0） |
| **合计** | **53** | **52** | 34 |

- 去重说明：`index.chunk-norvmjlx.js@7009473` 与 `@7009529` 是同一三元的两个分支（`new u.WebContentsView({webContents:t,webPreferences:e}):new u.WebContentsView({webPreferences:e})`），计 1 站。
- **v20 新增 `BaseWindow` 3 处**（v5 无记录）：macOS sheet 宿主、Preview 离屏停放 helper（64×64）、隐藏音频承载窗（`setAudioMuted(true)`）。`BaseWindow` 不接 `webPreferences`，这也是「无 webPreferences 站点」的一部分。
- 其他引用形态：`BrowserWindow.fromId` **0** 次；`BrowserWindow.getFocusedWindow` 124、`BrowserWindow.getAllWindows` 51、`BrowserWindow.fromWebContents` 32（均为出现次数，observed）。
- 分布：**23 个文件**。`index.chunk-norvmjlx.js` 22 处、`index.chunk-ejqtk83z.js` 6 处、`index.chunk-emkaiykf.js` / `i6ag7jrx.js` / `9ubt21ry.js` / `nb9toqrj.js` 各 2 处，其余 17 个文件各 1 处。
- **没有任何构造点在 `node_modules` 或 `.vite/renderer` 内**（derived：扫描范围仅 `.vite/build`，其下无 `node_modules`）。

### 7.2.2 webPreferences 的静态可读性（derived）

| 档 | 站点数 | 说明 |
| :--- | ---: | :--- |
| 静态对象（纯字面量） | **31** | `webPreferences:{...}`，全部键值可直接读出 |
| 对象 + spread | **5** | 字面量里含 `...` 展开（前缀来自变量） |
| 动态表达式 | **7** | `webPreferences:<标识符/函数调用>` |
| 整份 options 变量 | **6** | 构造参数是变量，`webPreferences` 在别处组装 |
| 无 `webPreferences` 字面量 | **4** | 3 处 `BaseWindow` + 1 处 `BrowserWindow`（`k99d0wvp@1063`，Electron 默认值） |

**键 / 值频次**（对 36 个含对象字面量的站点统计，`!0`=`true`、`!1`=`false`）：

| 键 | 次数 | 取值 |
| :--- | ---: | :--- |
| `sandbox` | 28 | 全 `!0` |
| `contextIsolation` | 26 | 全 `!0` |
| `nodeIntegration` | 26 | 全 `!1` |
| `devTools` | 11 | 全 `!1` |
| `partition` | 11 | 8 个字面量（见下表）+ 3 个变量 |
| `backgroundThrottling` | 10 | 全 `!1` |
| `preload` | 10 | 见 2.3 表 |
| `session` | 9 | 变量/表达式 |
| `disableDialogs` | 9 | 全 `!0` |
| `spellcheck` | 9 | 全 `!1` |
| `focusOnNavigation` | 8 | 全 `!1` |
| `webviewTag` | 6 | 全 `!1` |
| `additionalArguments` | 6 | 数组，元素为变量/模板串 |
| `draggableRegions` | 4 | 全 `!0` |
| `javascript` | 3 | 全 `!1` |
| `enableBlinkFeatures` | 2 | 变量 |
| `nodeIntegrationInSubFrames` | 2 | 1×`!1`（`ejqtk83z@31307`）、1×`!0`（`ejqtk83z@49594` 的 `d()`） |
| `enablePreferredSizeMode` | 1 | `!0` |
| `plugins` | 1 | `t?.pdf??!e` |
| `images` / `webgl` | 各 1 | 同一条 `!1 / !1`（`n7xiwp1y@17356`） |

**`partition` 字面量表**（8 个值，observed）：

| partition | 站点 | 用途（推断） |
| :--- | :--- | :--- |
| `cu-overlay` | 2（`epo5fr6m@401855`、`mdo6p09k@1939`） | computer-use 覆盖层（与 v5 同名） |
| `artifact-app-icon-draw` | 1 | artifact-app 图标绘制 |
| `artifact-app-strip` | 1 | artifact-app 顶/底条（`javascript:false`） |
| `artifact-app-materialize` | 1 | artifact-app 离屏实体化 |
| `artifact-app-dialog` | 1 | artifact-app 对话框 |
| `mellow-quay-window` | 2 | mellow-quay 窗口 + 子 view |
| `opal-newt-progress` | 1 | 进度面板 |
| （变量）`i` / `T` / `simulator-maple-*` | 3 | 运行时拼接 |

### 7.2.3 53 处构造点全表（observed，身份为 inferred）

| # | 位置（文件@字符偏移） | 构造 | webPreferences 档 | preload | partition | 身份（由邻近字符串推断） |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `index.chunk-emkaiykf.js@22886` | BrowserWindow | 对象+spread | — | — | 扩展/弹窗宿主窗（通用工厂，parent 挂靠） |
| 2 | `index.chunk-emkaiykf.js@262581` | BrowserWindow | 整份 options 变量 | — | — | 标签页/弹窗容器类（constructor，makeWindow 可替换） |
| 3 | `index.chunk-h3j96xzu.js@12297` | WebContentsView | 动态表达式 | — | — | preview 标签页 view（openHostPageTab） |
| 4 | `index.chunk-d8145e9f.js@1580` | WebContentsView | 静态对象（纯字面量） | — | — | OAuth/登录弹窗 view（redirect_uri + allowedOrigins 校验） |
| 5 | `index.chunk-k99d0wvp.js@1063` | BrowserWindow | 无 webPreferences 字面量 | — | — | “Approve Claude”审批窗（openApproveWindow，无 webPreferences） |
| 6 | `index.chunk-ejqtk83z.js@31307` | WebContentsView | 静态对象（纯字面量） | — | — | artifact-app 主 view（defaultSession） |
| 7 | `index.chunk-ejqtk83z.js@34021` | WebContentsView | 静态对象（纯字面量） | — | artifact-app-icon-draw | artifact-app 图标绘制 view（无 JS 权限，partition artifact-app-icon-draw） |
| 8 | `index.chunk-ejqtk83z.js@39400` | WebContentsView | 静态对象（纯字面量） | — | artifact-app-strip | artifact-app strip view（javascript:false，partition artifact-app-strip） |
| 9 | `index.chunk-ejqtk83z.js@49537` | BrowserWindow | 整份 options 变量 | artifactAppWindow.js | — | artifact-app 窗口 BrowserWindow（options 变量 w） |
| 10 | `index.chunk-ejqtk83z.js@49594` | WebContentsView | 对象+spread | artifactAppWindow.js | — | artifact-app 内容 view（preload artifactAppWindow.js） |
| 11 | `index.chunk-ejqtk83z.js@93102` | BrowserWindow | 静态对象（纯字面量） | — | artifact-app-materialize | artifact-app 离屏实体化窗（1×1 隐身，partition artifact-app-materialize） |
| 12 | `index.chunk-norvmjlx.js@702016` | WebContentsView | 对象+spread | — | — | 主视图 view（rBe，preload mainView.js 经 spread） |
| 13 | `index.chunk-norvmjlx.js@703559` | WebContentsView | 整份 options 变量 | — | — | 页内查找 view（cBe，options 变量） |
| 14 | `index.chunk-norvmjlx.js@1963445` | BaseWindow | 无 webPreferences 字面量 | — | — | macOS sheet 宿主 BaseWindow（附加 owner） |
| 15 | `index.chunk-norvmjlx.js@1964498` | WebContentsView | 静态对象（纯字面量） | — | — | sheet 内容 view（webPreferences 仅 {sandbox:true}） |
| 16 | `index.chunk-norvmjlx.js@2677644` | BrowserWindow | 静态对象（纯字面量） | — | — | 浮层窗 W5（透明/置顶/focusable:false，hide/showInactive 控制） |
| 17 | `index.chunk-norvmjlx.js@3674493` | WebContentsView | 动态表达式 | — | — | artifact 弹窗 view（webPreferences:_ta()） |
| 18 | `index.chunk-norvmjlx.js@3678617` | BrowserWindow | 整份 options 变量 | — | — | artifact 弹窗 BrowserWindow（options 变量 Hta(...)） |
| 19 | `index.chunk-norvmjlx.js@3678679` | WebContentsView | 动态表达式 | — | — | artifact 弹窗内容 view（复用 guest webContents:n，_ta()） |
| 20 | `index.chunk-norvmjlx.js@5101487` | BrowserWindow | 动态表达式 | — | — | “Sign in to Claude”登录窗（webPreferences:n 变量） |
| 21 | `index.chunk-norvmjlx.js@5150741` | BrowserWindow | 对象+spread | — | — | Claude Code 窗（title “Code”，spread t.webPreferences） |
| 22 | `index.chunk-norvmjlx.js@6046503` | BrowserWindow | 静态对象（纯字面量） | mainView.js | — | “Configure Third-Party Inference…”窗（preload mainView.js） |
| 23 | `index.chunk-norvmjlx.js@6341353` | WebContentsView | 静态对象（纯字面量） | — | — | 透明叠层 view（words/glide 动画，backgroundColor #00000000） |
| 24 | `index.chunk-norvmjlx.js@6679123` | WebContentsView | 静态对象（纯字面量） | — | — | 无 JS 内容抓取 view（session + javascript:false） |
| 25 | `index.chunk-norvmjlx.js@6783814` | BaseWindow | 无 webPreferences 字面量 | — | — | Preview “hidden park helper” BaseWindow（64×64，离屏停放） |
| 26 | `index.chunk-norvmjlx.js@7009473` | WebContentsView | 动态表达式 | — | — | Preview 弹窗标签 view（三元分支 A：复用 guest） |
| 27 | `index.chunk-norvmjlx.js@7009529` | WebContentsView | 动态表达式 | — | — | Preview 弹窗标签 view（三元分支 B：新建） |
| 28 | `index.chunk-norvmjlx.js@7171252` | WebContentsView | 动态表达式 | — | — | artifact 页面预览面板 view（iDo(...additionalArguments)） |
| 29 | `index.chunk-norvmjlx.js@7942128` | WebContentsView | 静态对象（纯字面量） | — | — | CoworkFilePreview view（plugins/session，无 preload） |
| 30 | `index.chunk-norvmjlx.js@8091586` | BrowserWindow | 静态对象（纯字面量） | quickWindow.js | — | Quick Entry 窗（preload quickWindow.js） |
| 31 | `index.chunk-norvmjlx.js@8101040` | BrowserWindow | 静态对象（纯字面量） | aboutWindow.js | — | About Claude 窗（preload aboutWindow.js） |
| 32 | `index.chunk-norvmjlx.js@8871564` | BrowserWindow | 整份 options 变量 | mainView.js | — | 主窗口 BrowserWindow（sLr 生成，preload mainWindow.js） |
| 33 | `index.chunk-norvmjlx.js@8885386` | WebContentsView | 对象+spread | mainView.js | — | 主窗口内容 view（继承主窗 webPreferences + draggableRegions） |
| 34 | `index.chunk-ip2z4don.js@30329` | BrowserWindow | 静态对象（纯字面量） | — | opal-newt-progress | opal-newt 进度面板窗（partition opal-newt-progress） |
| 35 | `index.chunk-ouztudm6.js@677` | BrowserWindow | 静态对象（纯字面量） | configTemplateWindow.js | — | “Export configuration template”窗（preload configTemplateWindow.js） |
| 36 | `index.chunk-epo5fr6m.js@401855` | BrowserWindow | 静态对象（纯字面量） | — | cu-overlay | computer-use 覆盖层窗（partition cu-overlay） |
| 37 | `index.chunk-mjap046h.js@1138` | WebContentsView | 静态对象（纯字面量） | — | — | PDF 阅读/绘制 view（readPdf / drawPdf） |
| 38 | `index.chunk-o07wcayk.js@150399` | WebContentsView | 静态对象（纯字面量） | — | — | 设备页测速/网络检查 view（deviceServerDefinitions） |
| 39 | `index.chunk-ccjxzy06.js@11563` | WebContentsView | 静态对象（纯字面量） | — | — | 模拟器设备页 view（partition simulator-maple-*） |
| 40 | `index.chunk-mdo6p09k.js@1939` | BrowserWindow | 静态对象（纯字面量） | — | cu-overlay | computer-use 覆盖层窗之二（partition cu-overlay，1×1 隐藏） |
| 41 | `index.chunk-i6ag7jrx.js@11072` | BrowserWindow | 静态对象（纯字面量） | b() | — | “Record a skill”窗（preload b()→watchRecordChooser.js） |
| 42 | `index.chunk-i6ag7jrx.js@29385` | BrowserWindow | 静态对象（纯字面量） | qe() | — | 录音提示条窗（preload qe()→computerUseWatchRecord.js） |
| 43 | `index.chunk-9ubt21ry.js@2640` | BaseWindow | 无 webPreferences 字面量 | — | — | 隐藏音频 BaseWindow（setAudioMuted(true)） |
| 44 | `index.chunk-9ubt21ry.js@2805` | WebContentsView | 静态对象（纯字面量） | — | — | 隐藏音频 view（与上条配对） |
| 45 | `index.chunk-n9idp4h2.js@878` | BrowserWindow | 静态对象（纯字面量） | mainView.js | — | “Verify sign-in code”窗（preload mainView.js） |
| 46 | `index.chunk-ky4gpw1v.js@2412` | BrowserWindow | 整份 options 变量 | — | — | 通用窗口工厂（t.M0t 包一层 new BrowserWindow(e)） |
| 47 | `index.chunk-mdpb87c9.js@325469` | WebContentsView | 静态对象（纯字面量） | — | — | GLSL 主题背景 view（partition T + 自定义协议） |
| 48 | `index.chunk-nb9toqrj.js@57379` | WebContentsView | 静态对象（纯字面量） | — | mellow-quay-window | mellow-quay 子 view（partition mellow-quay-window） |
| 49 | `index.chunk-nb9toqrj.js@61998` | BrowserWindow | 静态对象（纯字面量） | — | mellow-quay-window | mellow-quay 窗口 BrowserWindow（partition mellow-quay-window） |
| 50 | `index.chunk-gekjn2ag.js@11949` | BrowserWindow | 静态对象（纯字面量） | N() | — | “Allow connector access”窗（preload N()→localExecConsent.js） |
| 51 | `index.chunk-no52auvi.js@11714` | BrowserWindow | 静态对象（纯字面量） | buddy.js | — | “Choose Data Folder”窗（preload buddy.js） |
| 52 | `index.chunk-n7xiwp1y.js@17356` | WebContentsView | 静态对象（纯字面量） | — | — | 存储种子注入 view（DOMStorage.setDOMStorageItem；js/images/webgl 全关） |
| 53 | `index.chunk-bz650q3d.js@12625` | BrowserWindow | 静态对象（纯字面量） | — | artifact-app-dialog | artifact-app 对话框窗（partition artifact-app-dialog） |

### 7.2.4 运行时计算 / 变量化 webPreferences 归类（derived + inferred）

| 类别 | 站点 | `webPreferences` 实际来源（读到的原文片段，均 ≤300 字符） |
| :--- | :--- | :--- |
| 动态表达式 | `h3j96xzu@12297` | 工厂 `d=e=>new i.WebContentsView({webPreferences:e})`，调用侧传 `{...sandbox默认, ...e.Imt(p,...)}` |
| 动态表达式 | `norvmjlx@3674493`、`@3678679` | `webPreferences:_ta()`（同一函数调用，弹窗与弹窗 view 共用） |
| 动态表达式 | `norvmjlx@5101487` | 登录窗 `webPreferences:n`（调用点组装） |
| 动态表达式 | `norvmjlx@7009473`/`@7009529` | `webPreferences:e`（PreviewContext 由 `rac(session, jitlessAtConstruct...)` 生成） |
| 动态表达式 | `norvmjlx@7171252` | `webPreferences:iDo(n, e?{additionalArguments:[UFc]}:void 0)` |
| 整份 options 变量 | `emkaiykf@262581` | 类构造函数里 `n={...,webPreferences:{...Se(e.session,e.preload),...t.zW(e.jitless,e.session)}}` 后 `new s.BrowserWindow(n)` |
| 整份 options 变量 | `ejqtk83z@49537` | 变量 `w={...,webPreferences:{sandbox:!0,contextIsolation:!0,nodeIntegration:!1,devTools:!1,spellcheck:!1}}`（可读出，但不在 `new` 字面量上） |
| 整份 options 变量 | `norvmjlx@703559` | `cBe(e){return il=new u.WebContentsView(e)}`，`e` 由调用点构造（FindInPage） |
| 整份 options 变量 | `norvmjlx@3678617` | `new u.BrowserWindow(Hta(e.options,e.hostWindow))`（artifact 弹窗） |
| 整份 options 变量 | `norvmjlx@8871564` | 主窗 `nBe(new u.BrowserWindow(e))`，`e` 来自 `sLr(...)` |
| 整份 options 变量 | `ky4gpw1v@2412` | `y(e){return t.M0t(e,e=>new n.BrowserWindow(e))}`（通用工厂） |
| 对象 + spread | `emkaiykf@22886` | `...this.#R(mt)` + `webPreferences:{...Se(e.session,e.preload),enablePreferredSizeMode:!0}` |
| 对象 + spread | `ejqtk83z@49594` | `...,...d("artifactAppGlobals"),webviewTag:!1,focusOnNavigation:!1,draggableRegions:!0,...ee?{...}:...` |
| 对象 + spread | `norvmjlx@702016` | `webPreferences:{...t,focusOnNavigation:!1,draggableRegions:!0,sandbox:!0,...}`（主视图 `rBe`，`t` 由 `rBe` 调用点传 `{...vLu(),...cNr(),...}`） |
| 对象 + spread | `norvmjlx@5150741` | `webPreferences:{...t.webPreferences,sandbox:!0,contextIsolation:!0,nodeIntegration:!1}` |
| 对象 + spread | `norvmjlx@8885386` | `webPreferences:{...v.webPreferences,draggableRegions:!0}` |

> **主窗 + 主视图的两段式**（observed）：主 `BrowserWindow` 的 `webPreferences` 由 `sLr()` 生成，含 `preload: .../mainWindow.js`（`norvmjlx@2718100`）；`mainView.js` 由 `vLu()` 提供给主视图 `WebContentsView`（`rBe`，`norvmjlx@702016`）与 `@J$.setupWindowManager` 的 `defaultWindowOptions`（`norvmjlx@8882579` 一带）。同一份 `mainView.js` 在 v20 被 **6 处** 字面量引用（见 3.1）。

### 7.2.5 8 个本地渲染窗口（observed）

| 目录 | 入口 HTML（字节） | preload | 主进程载入证据 |
| :--- | :--- | :--- | :--- |
| `main_window` | `index.html`（13,405） | `mainWindow.js` | `norvmjlx@2718338`（`cLr`→`gTn(...,"main_window/index.html")`） |
| `about_window` | `about.html`（391,436） | `aboutWindow.js` | `norvmjlx@8101473` |
| `buddy_window` | `buddy.html`（391,436） | `buddy.js` | `index.chunk-no52auvi.js@12297` |
| `config_template_window` | `configTemplate.html`（391,527） | `configTemplateWindow.js` | `index.chunk-ouztudm6.js@1349` |
| `find_in_page` | `find-in-page.html`（391,475） | `findInPage.js` | `norvmjlx@1955924` |
| `quick_window` | `quick-window.html`（395,772） | `quickWindow.js` | `norvmjlx@8092664` |
| `file_viewer` | `fileViewer.html`（310） | **无 preload**（`index.chunk-l2lug8u6.js@800` 起，CSP `default-src 'none'`） | CoworkFilePreview 的 `WebContentsView`（`norvmjlx@7942128`） |
| `local_exec_consent` | `localExecConsent.html`（7,168） | **`localExecConsent.js`（v5 记录为无 preload）** | `index.chunk-gekjn2ag.js@7087`（`y="localExecConsent.html"`） |

> 8 个目录、8 个 HTML 与 v5 完全一致；**唯一结构变化是 `local_exec_consent` 从「无 preload」变成有独立 preload**，`file_viewer` 仍无 preload。

### 7.2.6 其它窗口相关事实（observed）

- `.loadURL("about:blank")` **17** 处（v5 记录 6 处「`loads: ["about:blank"]`」，口径不同：v20 的 17 是代码里 `loadURL("about:blank")` 的出现次数）。
- 自定义协议/URL 来源：`app://localhost`（30 处）、`claude-ui://bundle`（10）、`cowork-artifact://shell`、`cowork-artifact-read:`、`artifact-app:port`、`artifact-app:drag-regions`、`app://shell`、`app://page`。`/setup-desktop-3p` 仍存在（`norvmjlx@570239` 起 `Wje="/setup-desktop-3p"`），但**不再有独立的 `app://localhost/setup-desktop-3p` 窗口构造**——它现在是主视图路由之一（`mainView.js` 用 `mainView` preload 载入）。
- 主进程入口 `launcher.js`（6,813 B；`package.json:main`）。`.vite/build` 顶层 1,062 个 `.js`，递归 1,076 个。

---

## 7.3 preload 脚本与 contextBridge

### 7.3.1 preload 清单（observed）

**A. 被 `preload:` 字段引用的 13 个**（`.vite/build/<name>.js`；字面量直写 15 处 + 经 `b()`/`qe()`/`N()` 三个函数返回 3 处 = **18 处**）：

| preload | 字节 | 引用次数 | 被谁引用（文件@偏移） |
| :--- | ---: | ---: | :--- |
| `mainView.js` | 286,733 | **6** | `norvmjlx@6046775`（Configure 3p 窗）、`@8870805`（`vLu()`→主视图/窗口管理器默认）、`@8882579`、`@8883305`（`openOwnPageWindow`）、`@8884494`（window.open 新窗）、`n9idp4h2@1268`（Verify sign-in code） |
| `mainWindow.js` | 90,766 | 1 | `norvmjlx@2718338`（主窗 `sLr()`） |
| `aboutWindow.js` | 88,129 | 1 | `norvmjlx@8101473` |
| `quickWindow.js` | 88,129 | 1 | `norvmjlx@8092664` |
| `findInPage.js` | 87,541 | 1 | `norvmjlx@1955454`（`AOn` 内 `preload:...findInPage.js`） |
| `artifactAppWindow.js` | 17,773 | 1 | `ejqtk83z@49594` |
| `coworkArtifact.js` | 14,624 | 1 | `norvmjlx@5035968`（cowork-artifact 协议 view） |
| `configTemplateWindow.js` | 6,677 | 1 | `ouztudm6@~677` |
| `buddy.js` | 5,397 | 1 | `no52auvi@~11714` |
| `watchRecordChooser.js` | 3,059 | 1（经 `b()`） | `i6ag7jrx@11072`（"Record a skill"） |
| `computerUseWatchRecord.js` | 3,063 | 1（经 `qe()`） | `i6ag7jrx@29385` |
| `localExecConsent.js` | 1,235 | 1（经 `N()`） | `gekjn2ag@11949` |
| `claudePagePreview.js` | 1,162 | 1（三元） | `norvmjlx@6941922`：`preload:this.isClaudePage?...claudePagePreview.js:void 0` |

**B. 非 `preload:` 字段加载的 frame/host 脚本（2 个）+ 孤立脚本（1 个）**：

| 脚本 | 字节 | 加载方式（observed） |
| :--- | ---: | :--- |
| `extensionWindow.js` | 34,069 | `Sg("extensionWindow.js")`（`emkaiykf` 内 `Dg()` 校验存在性后注入扩展会话）；无 `exposeInMainWorld`，改走 `extension-host:` 通道 + MessagePort |
| `webStorePage.js` | 7,946 | `emkaiykf@~407991` 的 `Z2=...webStorePage.js`，经 `registerPreloadScript({type:"frame",id:re,filePath:Z2,...})`（`@419302`）注入浏览器 pane 会话 |
| `computerUseTeach.js`（C 组，孤立） | 2,890 | **孤立**：全 `app.asar` 只有它自己提到自己（`grep -rl computerUseTeach` 仅命中自身）；其 main 侧 handler 在 `.vite/build` 未检出（见 4.9） |

### 7.3.2 暴露方式：**命名空间对象**（observed，与 v5 的扁平全局名不同）

v20 的 preload 统一用「先按命名空间建对象，再循环暴露」：

```js
// aboutWindow.js@3237 附近（≤300 字符）
d=e=>{r()&&(e["claude.internal.ui"]=e["claude.internal.ui"]||{},e["claude.internal.ui"].MainWindowTitleBar=u)},f={};a(f),s(f),l(f),d(f);
for(let[t,n]of Object.entries(f))e.contextBridge.exposeInMainWorld(t,n);
```

- 全局 key = **命名空间**（如 `claude.internal.ui`），值 = `{ 接口名: { 方法… } }`。
- 每个 preload 另有 Sentry 的 `__SENTRY_IPC__`（6 个带 Sentry 的 preload）与 `process` / `desktopEssentialTelemetryDisabled`（经 `Object.entries(process)` 过滤后暴露的进程信息）。
- `exposeInMainWorld` 调用点合计 **91** 处：首参为字面量的 43 处、首参为变量/循环的 48 处（命名空间对象循环 + `__claudeAppWorker` 等条件开关）；其中 6 处属 Sentry SDK 自身的 `__SENTRY_IPC__` / `sentry-ipc` / `history` 暴露（不计入应用面）。

### 7.3.3 每文件暴露的全局 key（observed，84 行 / 去重 61）

| preload | 暴露 key（数量） |
| :--- | :--- |
| `aboutWindow.js` | `claude.hybrid`、`claude.internal.ui`、`process`、`desktopEssentialTelemetryDisabled`（4） |
| `configTemplateWindow.js` | 同上（4） |
| `quickWindow.js` | 同上（4） |
| `mainWindow.js` | `claude.hybrid`、`claude.internal.ui`、`process`、`desktopEssentialTelemetryDisabled`、`desktopBootPlaceholder`（5） |
| `findInPage.js` | `claude.hybrid`、`claude.internal.findInPage`、`process`、`desktopEssentialTelemetryDisabled`（4） |
| `buddy.js` | `claude.buddy`、`claude.hybrid`、`buddy`、`process`、`desktopEssentialTelemetryDisabled`（5） |
| `computerUseTeach.js` | `claude.internal.sableOtter`（1） |
| `computerUseWatchRecord.js` | `claude.internal.computerUse`（1） |
| `watchRecordChooser.js` | `claude.internal.computerUse`（1） |
| `localExecConsent.js` | `claude.internal.localExecConsent`（1） |
| `artifactAppWindow.js` | `claudeDesktopArtifactPane`（1） |
| `claudePagePreview.js` | `claudeDesktopArtifactPane`（1） |
| `coworkArtifact.js` | `cowork`（1） |
| `mainView.js` | **51**（25 个 `claude.*` 命名空间 + `electron_window` + 20 个字面量 + 5 个变量赋值的开关） |

**`mainView.js` 的 51 个 key**（observed）：

- 25 个命名空间对象：`claude.settings`、`claude.web`、`claude.simulator`、`claude.skills`、`claude.officeAddin`、`claude.quietLantern`、`claude.softHarbor`、`claude.engineSurface`、`claude.hushedHeron`、`claude.artifactApps`、`claude.windowVibrancy`、`claude.mossyFerry`、`claude.paneExtensions`、`claude.pluginResources`、`claude.opalNewt`、`claude.mellowQuay`、`claude.fizzyFrost`、`claude.foamyTrinket`、`claude.dapperFinch`、`claude.frolickingQuilt`、`claude.diffOverview`、`claude.valiantForest`、`claude.hybrid`、`claude.buddy`、`claude.goofyStar`
- 1 个 `electron_window`（`e.electron_window.WindowManager=Qs`，`mainView.js@264910` 附近）
- 20 个字面量：`buddyBle`、`desktopEarlyKeys`、`claudeAppBindings`、`claudeAppSettings`、`process`、`desktopBootFeatures`、`desktopStartArms`、`desktopHttpCacheTest`、`desktopHttpCacheSize`、`desktopProcessStart`、`desktopScrollDraw`、`desktopManagedConfig`、`desktopEnterpriseConfig`、`desktopTelemetryConfig`、`desktopDeviceClass`、`desktopPreferredLanguages`、`desktopHomePath`、`desktopUpdateRelaunchAt`、`electronWindowControl`、`electronIntl`
- 5 个变量赋值：`__claudeAppWorker`、`__claudeKeptLaunch`、`__claudeKeptLaunchNoNetwork`、`__claudeLeanReload`、`claudeDesktopArtifactWindowOpenGate`

**去重后的 61 个全局 key** = 上表并集（v5 记录 65 行 / 8 个 preload）。

> **同名不同面** 仍成立：`claudeDesktopArtifactPane` 在 `artifactAppWindow.js` 与 `claudePagePreview.js` 各暴露一次，形状都为 `{embedded, platform:"desktop", chrome, ...hostcaps, ...asksBeforeLeave, ...opensSignIn, ...takesPort, ...{topInset}, ...mode}`（由位置参数拼装，observed）。

---

## 7.4 IPC

### 7.4.1 生成式通道公式（observed）

```
$eipc_message$_<transport-uuid>_$_<namespace>_$_<Interface>_$_<method>
```

| transport uuid | 覆盖 | 与本版出现次数 |
| :--- | :--- | ---: |
| `5e0e9dbe-2c2f-61f4-327e-13d4c1cb5fe7` | `claude.*` 全部（33 个 namespace） | 大量 |
| `3d907eb2-8775-49f9-ae12-5401824e5919` | `electron_window.WindowManager`（7 通道） | 7 |

> **两个 uuid 与 v5 完全不同**（v5：`d063083e-d780-4836-89a4-59ba1b156bb8` / `fcb91d11-972d-4fd6-b90b-72739699bff5`）。说明 uuid 是每次构建重新生成/派生的。

### 7.4.2 传输工厂与 store 通道（observed）

主进程用一个通用工厂注册接口（`index.chunk-norvmjlx.js@326173`；其他 chunk 里别名是 `t.Oqn`）：

```js
// index.chunk-norvmjlx.js@326173（节选，≤300 字符）
function si(e,t,n,r){let{methods:i=[],stores:a=[],events:o=[]}=r,s=e+t+"_$_",c=new WeakMap,l=e=>n(e)&&vye(e);return{...for(e){return{setImplementation:n=>{...}}}}} 
```

每个 store 派生 **3 条**通道、每个 event 派生 **1 条**单通通道（同一函数体内可见 `...getState` / `...getStateSync` / `..._$store$_update`，`observed`）。因此：

```
通道数 = methods + 3×stores + events
```

主侧注册示例（`norvmjlx@328454` 一带）：`ci="$eipc_message$_5e0e9dbe-…_$_claude.settings_$_"` + `si(ci,"MCP",li,{methods:[…],events:[…]})`。

### 7.4.3 命名空间表（34 个，observed/derived）

| namespace | 接口 | 方法 | store | 事件 | 通道 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `claude.web` | 67 | 1335 | 24 | 135 | 1542 |
| `claude.settings` | 20 | 165 | 3 | 20 | 194 |
| `claude.simulator` | 1 | 132 | 5 | 18 | 165 |
| `claude.engineSurface` | 1 | 19 | 0 | 6 | 25 |
| `claude.paneExtensions` | 1 | 18 | 0 | 4 | 22 |
| `claude.internal.ui` | 4 | 18 | 0 | 3 | 21 |
| `claude.quietLantern` | 1 | 19 | 0 | 0 | 19 |
| `claude.buddy` | 2 | 15 | 0 | 3 | 18 |
| `claude.frolickingQuilt` | 1 | 16 | 0 | 2 | 18 |
| `claude.internal.computerUse` | 2 | 8 | 0 | 9 | 17 |
| `claude.fizzyFrost` | 1 | 7 | 3 | 0 | 16 |
| `claude.internal.findInPage` | 1 | 6 | 1 | 6 | 15 |
| `claude.telemetry` | 5 | 9 | 0 | 4 | 13 |
| `claude.softHarbor` | 1 | 11 | 0 | 0 | 11 |
| `claude.opalNewt` | 1 | 6 | 1 | 1 | 10 |
| `claude.artifactAppWindow` | 1 | 8 | 0 | 1 | 9 |
| `claude.officeAddin` | 1 | 5 | 1 | 1 | 9 |
| `claude.pluginResources` | 3 | 9 | 0 | 0 | 9 |
| `claude.windowVibrancy` | 1 | 9 | 0 | 0 | 9 |
| `claude.coworkArtifact` | 1 | 7 | 0 | 0 | 7 |
| `claude.artifactApps` | 1 | 5 | 0 | 2 | 7 |
| `claude.valiantForest` | 1 | 6 | 0 | 0 | 6 |
| `claude.diffOverview` | 1 | 2 | 0 | 2 | 4 |
| `claude.hybrid` | 1 | 2 | 0 | 1 | 3 |
| `claude.foamyTrinket` | 1 | 2 | 0 | 1 | 3 |
| `claude.mellowQuay` | 1 | 3 | 0 | 0 | 3 |
| `claude.dapperFinch` | 1 | 2 | 0 | 0 | 2 |
| `claude.hushedHeron` | 1 | 1 | 0 | 1 | 2 |
| `claude.mossyFerry` | 1 | 2 | 0 | 0 | 2 |
| `claude.internal.localExecConsent` | 1 | 1 | 0 | 0 | 1 |
| `claude.skills` | 1 | 0 | 0 | 1 | 1 |
| `claude.goofyStar` | 1 | 1 | 0 | 0 | 1 |
| `claude.internal.sableOtter` | 1 | 12 | 0 | 7 | 19（**仅客户端**，见 4.9） |
| `electron_window` | 1 | 6 | 0 | 1 | 7（**字面量写死**，见 4.8） |

- 命名空间分四类（inferred）：**两个大桶** `claude.web` / `claude.settings`（占 78.6% 通道）；**功能面**（`simulator`、`engineSurface`、`paneExtensions`、`telemetry`、`officeAddin`、`artifactApps`、`pluginResources`、`skills`、`coworkArtifact`、`artifactAppWindow` 等）；**5 个 `claude.internal.*`**（ui / computerUse / findInPage / localExecConsent / sableOtter）；**12 个随机词组命名空间**（`valiantForest`、`softHarbor`、`quietLantern`、`opalNewt`、`mellowQuay`、`hushedHeron`、`goofyStar`、`frolickingQuilt`、`foamyTrinket`、`fizzyFrost`、`dapperFinch`、`mossyFerry`），其中 `mellowQuay`/`opalNewt` 与本版新增的 `mellow-quay-window`/`opal-newt-progress` 分区同名（inferred：一个功能一个命名空间）。

### 7.4.4 接口清单（130 个；主侧 128 + WindowManager + SableOtterHud）

> 括号内为 `方法数/store数/事件数`。主侧解析自 `si(...)`/`t.Oqn(...)` 的注册表（`norvmjlx.js` 124、`i6ag7jrx.js` 2、`ejqtk83z.js` 1、`gekjn2ag.js` 1）。

- **`claude.web`（67）**：Account(4/0/0)、AgentModeFeedback(2/0/0)、Auth(8/0/0)、AutoUpdater(12/1/0)、BrowserNavigation(4/1/1)、BuddyRemoteFeed(1/0/1)、CCDScheduledTasks(13/0/1)、CedarLedger(13/0/0)、ChromeExtension(8/0/1)、ClaudeCode(23/0/1)、ClaudeVM(15/4/4)、CliSessionImport(4/1/1)、CloudMove(2/0/1)、ComputerUseLivePreview(4/2/0)、ComputerUseTcc(16/0/0)、ContentStampReporter(1/0/0)、CoworkArtifacts(33/0/4)、CoworkFeedback(5/0/0)、CoworkFilePreview(20/0/0)、CoworkMemory(6/0/0)、CoworkScheduledTasks(15/0/2)、CoworkSpaces(32/0/2)、CoworkStorage(11/0/2)、CoworkUserFiles(4/0/0)、CustomPlugins(20/0/1)、DeepLink(0/0/2)、DesktopNotifications(13/0/1)、DeviceRegistry(22/0/2)、DeviceStorage(14/0/4)、Dictation(2/0/0)、DocumentFunnel(6/0/0)、FileSystem(23/0/0)、FindInPageProvider(5/0/2)、ForgeState(3/0/1)、FramebufferPreview(11/0/4)、GitState(1/0/1)、Gorse(7/0/0)、GrandPrix(5/1/0)、LateBranchHint(2/0/0)、Launch(128/1/26)、LimitAutoResume(6/0/1)、LocalAgentModeSessions(148/2/12)、LocalPlugins(22/0/2)、LocalSessionEnvironment(6/0/0)、LocalSessionPresets(2/0/0)、LocalSessions(520/0/10)、ManagedConfig(1/1/0)、MenuEvents(9/0/27)、Navigation(0/0/1)、OsEntryPlaces(1/0/0)、OsEntrySessions(1/0/0)、OsOpenHandlers(1/0/0)、PlanUsage(1/0/0)、PluginBridgeMcp(1/0/1)、PurringThimble(3/0/2)、QuickEntry(3/0/1)、RemoteControlServing(15/2/0)、Resources(18/0/2)、SessionPopouts(5/0/0)、SourceBranchPrefetch(1/0/0)、TidyLantern(1/1/0)、Toast(0/0/2)、ViolinFret(2/1/0)、WebBuild(1/0/0)、WindowControl(33/0/0)、WindowLayout(2/0/1)、WindowState(14/6/8)
- **`claude.settings`（20）**：AppConfig(3/0/0)、AppFeatures(1/0/1)、AppPreferences(3/0/2)、ClaudeAiImport(22/0/6)、Custom3pApiKeySignIn(3/0/0)、Custom3pGatewaySpendLimits(13/0/0)、Custom3pHelperRun(4/0/1)、Custom3pSetup(39/2/0)、Custom3pUsage(4/0/0)、DesignSystems(7/0/1)、DesktopInfo(4/0/0)、Extensions(22/0/4)、FilePickers(2/0/0)、GlobalShortcut(3/0/0)、HistoryImport(19/0/3)、MCP(7/0/2)、SessionStatusText(1/0/0)、Startup(5/0/0)、SupportBundle(1/1/0)、WakeScheduler(2/0/0)
- **`claude.simulator`（1）**：Simulator(132/5/18)
- **`claude.engineSurface`**：EngineSurface(19/0/6)
- **`claude.paneExtensions`**：PaneExtensions(18/0/4)
- **`claude.internal.ui`（4）**：AboutWindow(5/0/0)、ConfigTemplateExport(1/0/0)、MainWindowTitleBar(8/0/2)、QuickWindow(4/0/1)
- **`claude.internal.computerUse`（2）**：CuWatchRecordChooser(4/0/2)、CuWatchRecordPill(4/0/7)
- **`claude.internal.findInPage`**：FindInPage(6/1/6)
- **`claude.internal.localExecConsent`**：LocalExecConsent(1/0/0)
- **`claude.internal.sableOtter`**：SableOtterHud(12/0/7)（客户端 19 通道）
- **`electron_window`**：WindowManager(6/0/1)
- **其余 23 个命名空间**：`quietLantern`→QuietLantern(19/0/0)、`buddy`→Buddy(12/0/2)+BuddyBleTransport(3/0/1)、`frolickingQuilt`→FrolickingQuilt(16/0/2)、`fizzyFrost`→FizzyFrost(7/3/0)、`telemetry`→EarlyIncognitoQuery(2/0/1)+EarlyKeysQuery(2/0/1)+LeanReloadQuery(1/0/0)+PrintCallReporter(1/0/0)+RendererMemoryReporter(3/0/2)、`softHarbor`→SoftHarbor(11/0/0)、`opalNewt`→OpalNewt(6/1/1)、`artifactAppWindow`→ArtifactAppPage(8/0/1)、`officeAddin`→OfficeAddinFiles(5/1/1)、`pluginResources`→PackageMirrorLogins(3/0/0)+PlacedPlugins(5/0/0)+PluginResources(1/0/0)、`windowVibrancy`→WindowVibrancy(9/0/0)、`coworkArtifact`→CoworkArtifactBridge(7/0/0)、`artifactApps`→ArtifactApps(5/0/2)、`valiantForest`→ValiantForest(6/0/0)、`diffOverview`→DiffOverview(2/0/2)、`hybrid`→DesktopIntl(2/0/1)、`foamyTrinket`→FoamyTrinket(2/0/1)、`mellowQuay`→MellowQuay(3/0/0)、`dapperFinch`→DapperFinch(2/0/0)、`hushedHeron`→HushedHeron(1/0/1)、`mossyFerry`→MossyFerry(2/0/0)、`skills`→Skills(0/0/1)、`goofyStar`→GoofyStar(1/0/0)

> **与 v5 的 19 个接口对照**：**15 个保留同名接口**（`Buddy`、`SableOtterHud`、`CuWatchRecordPill`、`MainWindowTitleBar`、`CoworkArtifactBridge`、`FindInPage`、`WindowManager`、`CuWatchRecordChooser`、`AboutWindow`、`DesktopIntl`、`QuickWindow`、`LocalExecConsent`、`ConfigTemplateExport`、`PluginResources`、`Skills`），**4 个消失**：`CuTeach`、`ArtifactShellTransport`、`McpAppViewBridge`、`DesignPdf`；对应的 3 个命名空间也消失（`claude.artifactShell`、`claude.mcpAppView`、`claude.designPdf`；observed：全库检索 `artifactShell`、`mcpAppView`、`designPdf`、`printFrameToPdf` 均 0 命中）。`CuTeach` 的功能面推测由 `claude.internal.computerUse`（CuWatchRecord*）+ `claude.internal.sableOtter`（SableOtterHud）接替（inferred）。
> 另外 v5 的 `SableOtterHud` 8 个方法在 v20 变成 19 个通道（12 方法 + 7 事件），且新增 `leave`/`pack`/`packEnd`/`packEnded`/`packet`/`page`/`render`/`resultFollows`/`scrolls`/`removeChip` 等（observed）。

### 7.4.5 总数与闭合校验（derived）

| 口径 | 数值 |
| :--- | ---: |
| 主侧接口定义（`si`/`t.Oqn`） | **128** |
| 主侧 methods / stores / events | **1849 / 38 / 221** |
| 主侧派生通道 | **2184**（=1849 + 3×38 + 221） |
| + WindowManager（7 字面量） | 2191 |
| + SableOtterHud（19 客户端） | **2210** |
| 客户端（preload，`$eipc_message$` 前缀 + 尾段字面量）可解析通道 | **2210** |
| 客户端独有（不在主侧派生集合） | **26** = WindowManager 7 + SableOtterHud 19 |
| 主侧独有（客户端无） | **0** |

> **闭合**：客户端 2210 = 主侧 2184 + 7 + 19，无孤儿、无缺边。接口总数 **130**（128 + WindowManager + SableOtterHud）。

### 7.4.6 字面量 vs 拼装（observed）

- **完整字面量通道 10 条 / 24 处**：`electron_window.WindowManager` 7 条（`index.chunk-e9eam8hj.js@16746…@21538`，每条 3 处：`removeHandler`+`handle`+校验文案），`claude.internal.localExecConsent_$_LocalExecConsent_$_choose`（`localExecConsent.js@835`）、`claude.skills_$_Skills_$_previewSkillFile`（`mainView.js@45196`）、`claude.goofyStar_$_GoofyStar_$_read`（`mainView.js@75861`）。
- **前缀字面量 + 尾段字面量 = 主装配模式**：`<prefix>` 是 `$eipc_message$…_$_<ns>_$_` 形式的字面量（共 70 处赋值：`index.chunk-norvmjlx.js` 29、`mainView.js` 24、其余 12 个文件各 1–2），尾段是 `"<Interface>_$_<method>"` 字面量；含 `_$_` 的字符串字面量共 **2409** 处出现、**2246** 个不同字符串。
- 客户端调用点（derived）：`ipcRenderer.invoke` **1999**、`ipcRenderer.on` **307**、`ipcRenderer.sendSync` **42**、`ipcRenderer.send` **41**；主侧 `e.ipc.handle` 11 + `removeHandler` 11 + `ipcMain.handle` 3 + `ipcMain.on` 8 + `webContents.send` 6。
- **渲染层（ion-dist.asar）`$eipc_message$` 命中 0**（复验 v5 结论）：`ion/assets/v1` 全量检索 0；`claude-page:host-tools-hello/port` 在 ion 也为 0 —— 渲染层仍通过 MessagePort 与 `claude-page:*` 握手，不拼生成式通道。

### 7.4.7 遗留（非生成式）通道（observed）

| 通道 | 侧 | 位置（证据） | 备注 |
| :--- | :--- | :--- | :--- |
| `claude-page:host-tools-hello` | 主 + preload | `norvmjlx@6294217`（`oKs`）、`mainView.js@265350`、`artifactAppWindow.js@15337`、`claudePagePreview.js@391` | 端口交接（`__frame_host` postMessage + MessagePort） |
| `claude-page:host-tools-port` | 同上 | `norvmjlx@6294257`（`sKs`）、`mainView.js@265384`、`artifactAppWindow.js@15371`、`claudePagePreview.js@424` |  |
| `web-store:call` | 主 + frame preload | `emkaiykf@3543`（`ne`）+ `ipcMain.handle(ne)` @356623；`webStorePage.js@429` | Chrome 应用店 preload |
| `electron-store-get-data` | 主 + 渲染 | `norvmjlx@633192`（`ipcMain.on`）、`@8897500`（`removeAllListeners`）；`ipcRenderer.sendSync` @633389 | electron-store 桥（v5 同名） |
| `kept-launch-claim` | 主 + preload | `norvmjlx@6270608`（`_Us`）、`@6273436`（`ipcMain.on`）；`mainView.js@278680` 附近 `sendSync` | v20 新增 |
| `artifact-window-open-gate:state` | 主 + preload | `norvmjlx@3703656`（`Mra`）、`@3703713` `e.ipc.handle(Mra,()=>({active:!1}))`；`mainView.js@267834` | v20 新增；对应全局 `claudeDesktopArtifactWindowOpenGate` |
| `extension-host:invoke` | 主 + preload | `emkaiykf@50053`、`extensionWindow.js@399`、`extensionWorker.js@26479` | 扩展宿主族（9 条） |
| `extension-host:serves-page` | 同上 | `ipcMain.on(B.servesPage)` @197145 |  |
| `extension-host:listen` / `:event` / `:event-ack` / `:installed` / `:report-again` / `:port-to-host` / `:port-to-context` | 同上 | `extensionWindow.js@399`（对象字面量 9 个值） | 端口交接 + 事件确认 |
| `list-mcp-servers` | 主 + preload | `norvmjlx@339115`（`bi` 枚举）、`vEu(bi.ListMcpServers,...)` @8708111 | v5「7 个遗留」中的 `claudeAppBindings` 族 |
| `connect-to-mcp-server` | 同上 | `vEu(bi.ConnectToMcpServer,...)` @8708158 |  |
| `mcp-server-connected` | 同上 | 枚举 `bi` |  |
| `request-open-mcp-settings` | 同上 | 枚举 `bi` |  |
| `mcp-server-auto-reconnect` | 主 → 渲染 | `webContents.send(bi.McpServerAutoReconnect,...)`（`ejbl8g1v@1952/@2781`、`norvmjlx@4814831/@6158021`） |  |
| `cowork-session-folders-updated` | 主 → 渲染 | `rarohuil@64880` |  |
| `cowork-session-directories-staged` | 主 → 渲染 | `bujealge@45719` |  |

**合计 22 条应用级遗留通道**（2 + 1 + 1 + 1 + 1 + 9 + 7 = 22）。**已消失的 v5 遗留通道**：`claude-page:subframe-pointerdown`、`claude-page:subframe-exit-pointer-lock`、`artifact-shell:transport-port`（全库 0 命中）。

**不计入通道的端口名 / 协议名**（observed，走 MessagePort / 自定义协议而非 ipcMain/ipcRenderer）：`artifact-app:port`（`ejqtk83z@1264`）、`artifact-app:drag-regions`（`ejqtk83z@1228`）、`frame-local:events-port`（`norvmjlx@2379692` + `frame-local-worker/frameLocalWorker.js@651996`）、`framebuffer:port`（`mainView.js@81732`）、`simulator:frame-port`（`mainView.js@262689`、`dl0txcue@972`）、`transcript:port`（`mainView.js@262841`、`jmfx8guf@2681805`）、`artifact-popup:hit-test-request/-result`（`norvmjlx@3510648`、`mainView.js@266442`）、`cowork-artifact-read:`（协议）。Sentry Electron SDK 另占 6 个 `sentry-ipc.*` 通道 + `__SENTRY_IPC__`（`index.pre.js@228067` 起，observed，不计入应用面）。

### 7.4.8 发送方校验与事件白名单（observed）

- 每接口的校验函数在 `si(prefix, "Iface", <validator>, …)` 第 3 参数，典型形态 `e.senderFrame?.parent===null && (origin 白名单)`（`norvmjlx@328454` 之后 `li(e)`：`senderFrame?.parent===null && (origin==="https://claude.ai" || "https://preview.claude.ai" || "https://preview.claude.com" || localhost(仅 isDeveloperApprovedDevUrlOverrideEnabled) || "app://localhost" || …endsWith(".ant.dev")`）。共 **34 个不同的 sender 校验函数**（derived：128 条接口定义里 `md` 一个函数覆盖 `claude.web` 的 67 个接口、`li` 覆盖 `claude.settings` 的 13 个、`ui` 覆盖 `claude.settings` 的 7 个…；其余多为每命名空间一个，如 `Rwn`=FindInPage 只查 `parent===null`、`ZFc`=CoworkArtifactBridge 查协议 `cowork-artifact:`、`g`=LocalExecConsent 查 `claude-ui://bundle` + packaged）。
- `WindowManager` 的校验集中在 `index.chunk-e9eam8hj.js@16510` 的 `B(e)`：`e.senderFrame?.parent===null && y(url) && globalThis.__electronWindowAnswersSender?.(e)===!0`（v5 只记录到前两段；v20 多了一个全局回答器钩子 `observed`）。
- 事件枚举 `var L=new Set([...])`（`e9eam8hj@16134`，15 个值）：`closed, focused, blurred, maximized, unmaximized, minimized, restored, enterFullscreen, leaveFullscreen, boundsChanged, userCloseRequested, displayChanged, ready, shown, hidden`（v5 记录了 8 个，v20 实为 15 个）。

### 7.4.9 客户端独有接口 `SableOtterHud`（observed + unknown）

- `computerUseTeach.js`（2,890 B）用命名空间 `claude.internal.sableOtter` 暴露 `SableOtterHud`：12 个 `ipcRenderer.invoke`（button, submit, fieldChanged, paste, escape, tab, removeChip, settings, resize, scrolls, packet, packEnded）+ 7 个 `ipcRenderer.on`（page, render, leave, resultFollows, levels, pack, packEnd）。
- **main 侧未知**：全 `app.asar`（`.vite/build`、`resources`）、`ion-dist.asar` 检索 `SableOtterHud` / `fieldChanged` / `packEnded` 只命中 `computerUseTeach.js` 自身；文件名 `computerUseTeach.js` 也无任何引用点。`unknown`：主侧 handler 可能在原生 Swift 侧（`@ant/claude-swift`）或运行时动态注册，本轮未取得证据。
- 相关命名 `sableOtter*` 确实存在于主进程设置键与 dictation 逻辑（`index.chunk-nj06s3j3.js@551` 的 `sableOtterHold/HoldExpected/TransformRequested/...`，`index.chunk-n5v3yaih.js@6804` 的 `[sableOtter] request`），但**没有通道级注册证据**。

---

## 7.5 与 v5 记录对比（重点）

| 维度 | v5.11492.5 | v20.10192.0 | 结论 |
| :--- | :--- | :--- | :--- |
| 窗口/视图构造 | 34（18 BW + 16 WCV） | **52 逻辑站**（25 BW + 24 WCV + 3 BaseWindow） | 数量 +53%；**新增 `BaseWindow` 类别**（Sheet 宿主 / 离屏停放 / 隐藏音频） |
| `webPreferences` 静态可读 | 16 站（`sandbox/contextIsolation/nodeIntegration` 全 16 次） | **36 站含对象字面量**（31 纯 + 5 spread）；`sandbox` 28 / `contextIsolation` 26 / `nodeIntegration` 26 | 静态可读面翻倍；三件套仍是最常见组合且取值不变（`true/true/false`） |
| 运行时计算 | 18 站 | 16 站（7 动态 + 6 options 变量 + 3 BaseWindow）+ 1 无 wp | 仍存在，但相对占比从 53% 降到 31% |
| 极端沙箱档 | `images/javascript/webgl` 全 false ×1；`devTools:false` ×1；`partition:"cu-overlay"` ×1 | `images/javascript/webgl` 全 false ×1（`n7xiwp1y@17356`）；`devTools:false` **11**；`cu-overlay` **2** | 极端档保留；`devTools:false`/`partition` 使用面扩大（新增 6 个 artifact-app 系列分区 + `mellow-quay-window` + `opal-newt-progress`） |
| 本地渲染窗口 | 8 目录 | **8 目录、同名同序** | 不变；**local_exec_consent 新增了 preload**（v5 为无） |
| preload | 8（mainView, configTemplateWindow, buddy, quickWindow, aboutWindow, designWindow, artifactShell, mcpAppView） | **16**（13 个 `preload:` 字段引用 + `webStorePage.js`/`extensionWindow.js` 两个 frame preload + 1 个孤立 `computerUseTeach.js`） | **`designWindow.js`/`artifactShell.js`/`mcpAppView.js` 已不存在**（0 命中）；新增 `mainWindow.js`、`artifactAppWindow.js`、`claudePagePreview.js`、`coworkArtifact.js`、`findInPage.js`、`localExecConsent.js`、`computerUseTeach.js`、`computerUseWatchRecord.js`、`watchRecordChooser.js`、`extensionWindow.js`、`webStorePage.js` |
| `mainView.js` 复用 | 2 次（主视图 + setup-desktop-3p） | **6 次**（主视图/窗口管理器默认 + Configure 3p 窗 + Verify sign-in code 窗 + openOwnPageWindow + window.open 新窗） | 「同一套桥接口给所有承载 Claude 网页的窗口」的模式延续并扩大 |
| contextBridge 暴露 | 65 行 / 8 preload，扁平全局名（`claudeAppBindings`、`electronWindowControl`…） | **84 行 / 14 preload，61 个去重 key**；**主形态改为命名空间对象**（`claude.web`、`claude.settings`、`claude.internal.ui`…），旧扁平名只在 `mainView.js` 保留 | **形态改变**：从 8 个 preload 各暴露数十个扁平全局，变成「命名空间 → 接口 → 方法」三层；旧的 `process`/`desktopEssentialTelemetryDisabled`/`desktopBootFeatures` 等仍在 |
| IPC 传输 | 2 uuid（d063083e… / fcb91d11…） | 2 uuid（**5e0e9dbe… / 3d907eb2…**） | 机制不变、uuid 全换 |
| IPC 规模 | 19 接口 / 95 方法 / 102 通道 | **130 接口 / 2210 通道**（1867 + 229 + 114） | ×21.7；**新增 store 通道族**（38 store × 3 = 114，v5 未记录 `_$store$` 二级分隔符） |
| 接口分布 | `claude.*` 18 + `electron_window` 1 | `claude.web` 67 + `claude.settings` 20 + 其余 31 个命名空间 | **两个巨型命名空间**吸收绝大多数接口（87/128 主侧接口） |
| 完整字面量通道 | 11 条（4 `claude.*` + 7 `electron_window.*`） | **10 条**（7 `electron_window.*` + 3 `claude.*`：LocalExecConsent.choose、Skills.previewSkillFile、GoofyStar.read） | 数量相近；`electron_window.WindowManager` 仍写死 |
| 遗留通道 | 7（claude-page ×4、artifact-shell、web-store、electron-store） | **22**（`claude-page` ×2、`web-store:call`、`electron-store-get-data`、`kept-launch-claim`、`artifact-window-open-gate:state`、`extension-host:` ×9、`bi` 枚举 ×7） | 净增 +15；**`claude-page:subframe-*` 与 `artifact-shell:transport-port` 消失** |
| 渲染层 `$eipc_message$` | 0 | **0** | 复验成立 |

### 结论

1. **窗口面是「加法」而非重构**：三件套（`sandbox/contextIsolation/nodeIntegration`）取值未变；增长来自 artifact-app（5 处）、computer-use（6 处）、simulator/preview 与 3 个 `BaseWindow`。
2. **桥面是「形态变更」**：contextBridge 从扁平全局名改为「命名空间对象」，暴露 key 语义与 IPC 命名空间一一对应（`claude.web` 全局 ↔ `claude.web` IPC 命名空间）；旧扁平名（`claudeAppBindings`、`electronWindowControl`、`electronIntl`、`desktop*`）仅在 `mainView.js` 保留。
3. **IPC 面是「量级跃迁 + 结构不变」**：公式、uuid 双轨、`_$_` 分隔符、`si()`/`Oqn()` 传输工厂、senderFrame 校验都延续 v5 形态；规模从 19 接口/102 通道涨到 130 接口/2210 通道，并引入 `_$store$`（store 三通道）这一新次级约定。
4. **删除面很小**：3 个 preload（`designWindow.js`/`artifactShell.js`/`mcpAppView.js`）与 3 条遗留通道消失；对应接口 `ArtifactShellTransport`/`McpAppViewBridge`/`DesignPdf`/`CuTeach` 一并消失（`CuTeach` → 由 `CuWatchRecord*` + `SableOtterHud` 取代，inferred）。
5. **唯一明确未知项**：`SableOtterHud` 19 条客户端通道的主侧注册点（4.9）。

---

## 7.6 证据索引

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| EW-1 | 观测 | `.vite/build/**/*.js`（1,076 个）正则 `new …(BrowserWindow\|WebContentsView\|BaseWindow)(` | 53 处 / 52 逻辑站；23 个文件；`fromId` 0、`getFocusedWindow` 124、`getAllWindows` 51、`fromWebContents` 32 |
| EW-2 | 推导 | `work/wp01-ipc-windows/ctors_parsed.json`（括号配平 + 对象键解析） | webPreferences 五档 31/5/7/6/4；键值频次表；8 个 partition 字面量 |
| EW-3 | 观测 | `.vite/build/index.chunk-norvmjlx.js@702016`（`rBe`）、`@8871564`（主窗）、`@8885386`、`@2718100`（`sLr`）、`@2681225`（`lNr`）、`@8870805`（`vLu`） | 主窗 `mainWindow.js` preload + 主视图 `mainView.js` preload 两段式；`mainView.js` 6 处引用 |
| EW-4 | 观测 | `.vite/build/index.chunk-norvmjlx.js@8101473/@8092664/@1955924/@2718338`、`ouztudm6@1349`、`no52auvi@12297`、`l2lug8u6@800`、`gekjn2ag@7087` | 8 个渲染窗口入口与 preload 对应表 |
| EW-5 | 观测 | `.vite/build/**` 各 preload 文件（16 个） | 16 个 preload 脚本；18 处 `preload:` 字段引用（字面量 15 + 函数 3）；`registerPreloadScript({type:"frame",…webStorePage.js})`（`emkaiykf@419302`） |
| EW-6 | 观测 | `aboutWindow.js@3237`、`computerUseTeach.js@~2000`、`mainView.js@25981/@256796/@264910/@265149…` | 命名空间对象暴露模式；91 处 `exposeInMainWorld`；61 个去重 key（84 行） |
| EW-7 | 推导 | `work/…/exposed_per_file_final.json`、`exposed_keys.json` | 每文件 key 表；mainView 51 key 构成（25 ns + 1 + 20 + 5） |
| EW-8 | 观测 | `index.chunk-norvmjlx.js@326173`（`function si`）、`@328454`（`claude.settings` 前缀 + validator `li`）、`@1090161`（`claude.web` 前缀） | 传输工厂签名 `si(prefix,"Iface",validator,{methods,stores,events})`；store 三通道约定 |
| EW-9 | 推导 | `work/…/si_records.json`（128 条接口定义）+ `resolved_channels.json`（客户端 2210 条） | 130 接口 / 1849 方法 / 38 store / 221 事件 / 2184 主侧派生通道；客户端 2210 = 2184+7+19 闭合 |
| EW-10 | 观测 | `index.chunk-e9eam8hj.js@16134`（事件枚举 15）、`@16510`（`B(e)` 校验）、`@16746…@21538`（7 条字面量通道）；`mainView.js@263541…@264492` | `WindowManager` 全字面量 + 第三个校验钩子 `__electronWindowAnswersSender` |
| EW-11 | 观测 | `work/…/ipc_dollar_occ.json`（2409 处含 `_$_` 字面量、2246 个不同串） | 10 条完整字面量通道 / 24 处；前缀+尾段装配模式 |
| EW-12 | 观测 | `norvmjlx@6294217/@6294257`、`emkaiykf@3543/@356623`、`norvmjlx@633192/@8897500`、`norvmjlx@6270608/@6273436`、`norvmjlx@3703656/@3703713`、`emkaiykf@50053/@197145`、`extensionWindow.js@399`、`norvmjlx@339115` | 22 条应用级遗留通道（7 族） |
| EW-13 | 观测 | `grep` `claude-page:subframe-*`、`artifact-shell`、`designWindow`、`mcpAppView`、`designPdf` = 0 命中 | v5 项消失 |
| EW-14 | 观测 | `ion/assets/v1` 检索 `$eipc_message$` = 0、`claude-page:host-tools` = 0 | 渲染层不拼生成式通道（复验 v5 7.3） |
| EW-15 | 观测 | `.vite/build/**` 全量检索 `SableOtterHud`/`fieldChanged`/`packEnded`/`computerUseTeach` | 仅 `computerUseTeach.js` 命中；主侧 unknown |
| EW-16 | 观测 | `find .vite/build -name '*.js' \| wc -l`=1076；`.map` 文件 0；`mainView.js` 尾 `//# sourceMappingURL=mainView.js.map` | 无非源映射；悬空注释 |
| EW-17 | 观测 | `index.pre.js@228067`、`@260735…`（`ipcNamespace:"sentry-ipc"`、`createKey`） | Sentry 内部 6 条 `sentry-ipc.*` 通道，不计入应用面 |

<p align="center"><a href="06-差异总表.md">← 第六篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="08-权限会话与安全姿态.md">第八篇 →</a></p>
