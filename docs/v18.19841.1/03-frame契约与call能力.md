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
