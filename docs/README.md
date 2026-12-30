# Claude Design System (CDS) 全量技术文档库

欢迎查阅 Claude 桌面端与 CDS 设计系统的全量逆向分析与工程实现文档。

> 📐 **文档版本卷约定**（完整规则见 [`AGENTS.md` §7](../AGENTS.md#-7-documentation-versioning-convention-文档版本卷约定)）：每次 Claude Desktop 版本更新新建 `docs/v<版本号>/`，卷内**按功能点分篇**（沿用 `docs/v1/` 体例），不按取证流程编章；新卷必须在 `README.md` / `README-en.md` / `docs/README.md` / `AGENTS.md` 四处登记并把上一卷标为历史基线。

| 卷 | 适用版本 | 状态 | 体例 |
| :--- | :--- | :--- | :--- |
| **[`v20.10192.0/`](v20.10192.0/README.md)** | `@ant/desktop 20.10192.0` | **当前版本卷（全量）** | 18 篇（6 增量 + 12 全量复核）+ 合并版 |
| [`v18.19841.1/`](v18.19841.1/README.md) | `@ant/desktop 18.19841.1` | 历史基线 | 6 篇增量 + 合并版 |
| [`v5.11492.5/`](v5.11492.5/README.md) | `@ant/desktop 5.11492.5` | 历史基线 | 21 篇按功能点 + 合并版 |
| [`v4.16336.0/`](v4.16336.0/README.md) | `@ant/desktop 4.16336.0` | 历史基线 | 8 篇按功能点 + 合并版 |
| [`v4.29.0-4.4212.0/`](v4.29.0-4.4212.0/README.md) | `4.29.0 → 4.4212.0`（主基线 `3.6556.2`） | 历史基线 | 7 章 + 合并版 |
| [`v2/`](v2/README.md) | `2.37337.1` | 历史快照 | 6 章 |
| [`v1/`](v1/README.md) | `1.x` | 历史快照 | 8 篇 |

---

## 🔎 [20.10192.0 专项：增量卷](v20.10192.0/README.md)
> **适用版本**：Claude Desktop `@ant/desktop 20.10192.0`（Electron `45.8.2` / Chromium `156.0.8078.159`；`build-stamp.json` `commitHash 35bae62d…`；上一卷 `docs/v18.19841.1/` 转为历史基线）。
> **体例**：**全量卷，18 篇** = 6 篇增量（版本边界与构建指纹 / 令牌关键帧与字体 / frame 契约与能力扩容 / 本地工具链与 visualize 服务器 / 系统提示词的分段重构 / 差异总表）+ 12 篇对 v5 主题的全量复核（窗口 IPC 与上下文桥 / 权限会话与安全 / 令牌组件与动效全量复核 / UIUX 模式复核 / frame 运行时与内核 / 契约变更语义 / Artifact 类型外壳与启动占位 / 预览面板模拟器与托管 / 技能设计系统与官方规范 / 系统提示词实测拼装 / 旧未解项核查与构建指纹 / 全量复核总表）。
> **核心焦点**：`app.asar` +47% 与 `ion-dist.asar` −16.5%；窗口 34→52 逻辑站、IPC 19 接口/102 通道→**130 接口/2210 通道**、权限处理器 9→18 对、`contextBridge` 改命名空间对象、MCP App 改 Hosted Frames、fuse 7 收紧；令牌逐名 diff（主窗口 868→915、ion 1,002→969）、随包 8 个 woff2 字体、涂层按压取代 squish、ShimmerText 3 档线性；frame 契约 147 版 `0.2.114` / 34 能力 / 27 随包模块 / 4 内核；`visualize` 自研 `createPageMcpServer`；CDS 规范 22,328 字符（35 档疑问关闭）；系统提示词 Node 实跑（模板导出 23,370 字符、实测 50,479–131,343 字符、94 段 / 17 模型族）；旧未解项 8 条关闭。

---

## 🔎 [18.19841.1 专项：增量卷](v18.19841.1/README.md)（历史基线）
> **适用版本**：Claude Desktop `@ant/desktop 18.19841.1`（Electron `45.4.1` / Chromium `156.0.8078.100`；上一卷 `docs/v5.11492.5/` 转为历史基线）。
> **体例**：**增量卷**，按功能点分 6 篇：版本边界与构建指纹 / 令牌收缩与涂料模型 / frame 契约与 call 能力 / 本地工具链演进 / 系统提示词 / 差异总表。未变部分不重复叙述。
> **核心焦点**：`versionBase` 构建指纹、令牌 934→868 / 1080→1002 的收缩、新增 `--cds-*-mix`（10）与 `--cds-ground-*`（6）涂料模型、frame 契约 132 版 `0.2.99` 与新增 `call` 能力、CDS 规范文档 23,443→26,372 字符、`{{promptCacheBoundary}}` 插槽，以及 v5 载体的方法学限制。

---

## 🔎 [5.11492.5 专项：CDS 令牌契约与 Artifact 运行时](v5.11492.5/README.md)（历史基线）
> **适用版本**：Claude Desktop `@ant/desktop 5.11492.5`（当前本机实测版本，Electron `45.2.1`；上一卷 `docs/v4.16336.0/` 转为历史基线）。
> **体例**：按功能点分 21 篇：版本边界与三层架构 / CDS 设计令牌总谱 / 作用域与组件属性契约 / 动效令牌与弹簧线性化 / Artifact 类型系统与契约协商 / 设计系统技能与复刻工程 / 窗口、IPC 与上下文桥全量清单 / 预览面板、元素选择与占位校准 / 官方品牌规范与画布产物契约 / 移动模拟器、元素上下文与托管策略 / CDS 官方规范文档 / 本地 MCP 工具链 / 系统提示词解剖 / 工具与钩子面 / 运行时本体 / 六个没见过的 UI/UX 做法 / 输入条 dock 布局仲裁 / TurnStatus 与 row 原语 / 引导、暂存与短语 / 揭示、按压与扫光 / 扫光与促销门控。
> **核心焦点**：`--cds-theme-api: 1` 四层令牌（原始阶 9×35 / 角色层 / 语义层 / 组件层，主窗口样式表 934 个令牌、全量 1080 个）、`data-mode` / `data-density` / `data-size` / `data-step` / `data-window-active` 作用域矩阵、48 个 `data-cds` 组件属性、`--cds-btn-spring` 的 CSS `linear()` 15 点弹簧采样、`frame` 运行时 129 个契约版本与 26 个 capability、`design`/`slides` 两种 artifact 类型与 `canvas.json` v3、`draft-design-system` 的 tokens.json 契约与启动占位协议。

---

## 🔎 [4.16336.0 专项：侧边浏览器全量技术文档库](v4.16336.0/README.md)（历史基线）
> **适用版本**：Claude Desktop `@ant/desktop 4.16336.0`（当前本机实测版本；上一卷 `docs/v4.29.0-4.4212.0/` 的 `4.4212.0` 是历史基线，版本沿革见卷 README）。
> **体例**：与 v1 一致，**按功能点分 8 篇**（不是按取证流程）：架构与令牌 / 导航与标签页 / 预览与开发服务器 / 权限与浏览数据 / 元素选择与上下文注入 / 标注与截图 / 动效物理学 / 宿主与工程复刻。
> **核心焦点**：Browser / Preview pane 全量功能与样式、`180ms cubic-bezier(0.16, 1, 0.3, 1)` 几何插值与节点复用 morph、React Fiber 组件名采集链路（含 VLQ sourcemap 反查）、`<Button />` 上下文胶囊、**hover 详情卡的 600/200ms 意图状态机 + Props/owner 链/来源字段构造（第五篇 5.7）**、**文件拖拽上传的三套 drop overlay / badge 视觉规格 / 附件 View Transitions 动效（第五篇 5.8–5.11）**、`Launch` 服务 100+ API 契约、9229 活体只读观测与 519 帧逐帧 / 像素级验证。参考实现 `code-examples/ElementInspectHighlight.ts`。

---

## 🚀 [第二版 (v2.0)：Claude Desktop 2.0 全量架构升级与演进报告](v2/README.md)
> **适用版本**：Claude Desktop v2.37337.1（2026-10-15 最新发布）  
> **核心焦点**：多窗口独立聊天架构、输入框 12px 扁平化圆角、左侧边栏 28px 高密状态列、离线三大可视化引擎随包内联、十大并发隔离缺陷清洗与 47 项纯 CSS 合成器动效参数。

* **[第 1 章：综述与版本边界](v2/01-综述与版本边界.md)**：桌面端与 CLI 独立发布边界界定、三层演进血缘图谱与全局设计契约。
* **[第 2 章：新增特性深度逆向](v2/02-新增特性深度逆向.md)**：独立多窗口架构、离线看板资产内联、离线消息重试机制、5 阶推理算力调节器、现代 CSS 动效系统、卡片微光浮空与企业托管迁移。
* **[第 3 章：架构重构与对比分析](v2/03-架构重构与对比分析.md)**：会话侧边栏环境收敛、画布底色冷调演进、基础圆角与密度系统、模型选择用量感知、骨架屏双模、并发缺陷修复与动效纯 CSS 合成器化。
* **[第 4 章：系统底座全景解密](v2/04-系统底座全景解密.md)**：47 项纯 CSS 动效参数全景、40 大原生组件命名空间契约、5 阶时间 Token 矩阵与 3 大贝塞尔曲线。
* **[第 5 章：生产级参考实现代码](v2/05-生产级参考实现代码.md)**：`ModelSelectorEffort.tsx`、`ChatComposerChin.tsx`、`CdsMotionEngine.tsx` 独立组件代码。
* **[第 6 章：总结与升格意义](v2/06-总结与升格意义.md)**：结构规范化、动效物理化与架构安全化三大工程跃迁总结。

---

## 🏛️ [第一版 (v1.0)：Claude Design System 1.0 逆向工程与完整组件规范](v1/README.md)
> **适用版本**：Claude Desktop v1.x 经典稳定版  
> **核心焦点**：八大基础规范、30 个生产级独立组件、4 套经典物理弹簧预设、Web Audio API 纯代码合成与 AI Agent 前端开发指南。

* **[第一篇：设计哲学与设计令牌体系](v1/01-设计哲学与设计令牌体系.md)**：Surface 0-3 色彩令牌、Clay 陶土阶梯、双环弥散投影。
* **[第二篇：基础原子组件与交互控件](v1/02-基础原子组件与交互控件.md)**：CdsButton、SegmentedControl、StatusIndicators、ConfirmationDialog 等基础控件。
* **[第三篇：会话核心流与指令交互引擎](v1/03-会话核心流与指令交互引擎.md)**：ChatMessageBubbles、ThinkingAccordion、RichComposerWithMentions、ModelSwitcher 等输入终端。
* **[第四篇：动效物理学、着色器与环境光影](v1/04-动效物理学、着色器与环境光影.md)**：二阶阻尼谐振子弹簧算法、7 档非线性 Alpha 渐隐遮罩、光场着色器。
* **[第五篇：视听多媒体与产物交互物理学](v1/05-视听多媒体与产物交互物理学.md)**：Web Audio 无损和弦合成、MediaLightboxViewer、StreamingDiffViewer 等。
* **[第六篇：系统级桌面架构与协作拓扑](v1/06-系统级桌面架构与协作拓扑.md)**：macOS Vibrancy 毛玻璃、DraggableSessionList、CoworkAgentCanvas、容器查询防挤压。
* **[第七篇：工程配置与资产代码库总览](v1/07-工程配置与资产代码库总览.md)**：Tailwind 全局样式配置、30 个生产级模块源码清单与系统级资产规范。
* **[第八篇：AI Agent 前端 UI 与动效开发指南](v1/08-AI-Agent-前端-UI-与动效开发指南.md)**：AI Agent 前端设计契约、弹簧决策树与质量门禁清单。

---

## 🎨 交互式组件故事书 (Storybook)

在本地离线体验全量生产级组件的动态交互、物理弹簧阻尼与环境光影：

```bash
npm run storybook
# 或直接双击打开:
open docs/claude-components-storybook.html
```
