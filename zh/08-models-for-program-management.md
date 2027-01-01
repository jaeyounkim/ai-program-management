# 🧭 项目群管理工作可用的模型

哪些模型和工具适合报告撰写、状态报告、总结、会议纪要、字幕和文档阅读。A 部分介绍云端模型，B 部分按硬件（Mac、AMD、NVIDIA 或无 GPU）分类介绍本地模型，C 部分介绍两者协同使用。模型阵容每月都在变化，每个条目都链接到厂商页面以便重新核实。

## 🎯 速览

| 问题 | 答案 |
|---|---|
| 可直接套用的一套方案 | 一台 **64 GB 以上统一内存**的机器，或配备 **48 GB GPU** 的 PC，运行本地模型处理批量和隐私工作，Claude Code 路由到云端前沿模型处理高难度推理，并通过 MCP 连接器对接 Jira、Confluence 和 GitHub。参见[推荐方案](#-推荐方案) |
| 云端默认选择 | 日常 PM 写作用 **Claude Sonnet 5.6**，需要真正推理时用 **Claude Opus 5.6**（[A1](#-a1-每项-pm-任务的最佳云端模型)） |
| 本地默认选择 | **Qwen4-35B-A3B** 用于 64 GB Mac 或 48 GB 以上的 PC，**Muse Glimmer 1.5** 用于 32 GB Mac 或 24 GB GPU（[B1](#-b1-按你的硬件挑选)） |
| 在 Mac 上运行 | 安装 Ollama 或 LM Studio，然后在 64 GB Mac 上运行 `ollama run qwen4`：M5 Pro 上为 75 tokens/s（[B3](#-b3-macapple-silicon)） |
| 何时选本地 | 机密文件、离线工作，或每 Token 零成本比顶级质量更重要时 |
| 何时选云端 | 需要最好的综合能力、很长的上下文窗口，或没有合适的本地硬件时 |
| 何时选混合 | 本地处理敏感或批量步骤，云端只看到经过浓缩、非敏感的摘要（[C 部分](#-c-部分混合云端与本地协同)） |

## 📑 目录

1. [速览](#-速览)
2. [云端、本地，还是两者皆用？](#-云端本地还是两者皆用)
3. [推荐方案](#-推荐方案)
4. [A 部分：云端前沿模型](#-a-部分云端前沿模型)
   - [A1. 每项 PM 任务的最佳云端模型](#-a1-每项-pm-任务的最佳云端模型)
   - [A2. 云端成本与质量](#-a2-云端成本与质量)
   - [A3. 降低云端成本](#-a3-降低云端成本)
   - [A4. Anthropic Claude](#-a4-anthropic-claudeclaude-code)
   - [A5. OpenAI GPT](#-a5-openai-gptcodexchatgpt)
   - [A6. Google Gemini](#-a6-google-geminiantigravity-cli-agy)
5. [B 部分：本地模型](#-b-部分本地模型在自己的机器上运行)
   - 按硬件：[B1. 按你的硬件挑选](#-b1-按你的硬件挑选) · [B2. 各硬件的速度](#-b2-各硬件的速度) · [B3. Mac](#-b3-macapple-silicon) · [B4. AMD](#-b4-amdryzen-ai-maxradeon) · [B5. NVIDIA](#-b5-nvidiageforce-rtxdgx-spark) · [B6. 无 GPU](#-b6-无-gpu-的笔记本或-pc)
   - 按模型：[B7. 每项 PM 任务的最佳模型](#-b7-每项-pm-任务的最佳本地模型) · [B8. 模型目录](#-b8-本地模型目录)
   - 按任务：[B9. 语音转文字](#-b9-语音转文字与字幕) · [B10. 说话人识别](#-b10-说话人识别说话人分离) · [B11. 会议纪要](#-b11-会议纪要与记录) · [B12. 阅读 PDF](#-b12-本地阅读-pdf快速隐私) · [B13. 排行榜](#-b13-排行榜按任务划分的本地模型排名)
6. [C 部分：混合，云端与本地协同](#-c-部分混合云端与本地协同)

## 🚦 云端、本地，还是两者皆用？

```mermaid
flowchart TD
    Q[新的 PM 任务] --> S{是否涉及敏感数据，<br>或必须离线？}
    S -- 是 --> L[本地，B 部分]
    S -- 否 --> V{是否大批量、<br>低预算？}
    V -- 是 --> H{是否也需要<br>前沿级推理？}
    H -- 否 --> L
    H -- 是 --> B[混合，C 部分]
    V -- 否 --> R{内存或 GPU<br>是否足以支持本地？}
    R -- 否 --> C[云端，A 部分]
    R -- 是 --> Qty{质量需求}
    Qty -- "本地已足够好" --> L
    Qty -- "需要前沿质量" --> C
```

| 何时选云端 | 何时选本地 |
|---|---|
| 顶级质量的综合能力、长周期智能体工作，或最宽的上下文窗口 | 机密的转录文本或文档、离线工作，或每 Token 零成本 |
| 没有适合该任务的本地硬件 | 硬件已经能支撑该模型（见 [B1](#-b1-按你的硬件挑选)） |
| 一次性或用量小的工作，每 Token 成本不高 | 持续的大批量工作，本地可省去经常性账单 |
| 多模态输入（音频、视频、扫描件）超出本地模型的擅长范围 | 任务可接受较低质量（批量初筛、初稿草拟） |

需要两者同时使用：见 [C 部分，混合](#-c-部分混合云端与本地协同)，由本地处理敏感或批量步骤，只把浓缩后的摘要发给云端。

## ⭐ 推荐方案

我们最先向大多数 PM 推荐的一套方案。每项选择都链接回本页其他位置附有来源的对应行。

| 层级 | 推荐选择及理由 |
|---|---|
| 机器 | **64 GB 以上统一内存**（AMD Ryzen AI Max+ 395、Apple M5 Pro/Max 或 NVIDIA DGX Spark）**或配备 48 GB GPU 的 PC**：这一档位能跑动更大的本地模型（[硬件矩阵](#-b2-各硬件的速度)） |
| 本地模型 | **Qwen4-35B-A3B**，用于草拟、初筛及任何机密内容（[B7](#-b7-每项-pm-任务的最佳本地模型)、[B8](#-b8-本地模型目录)） |
| 云端模型，高难度推理 | **Claude Opus 5.6**（每 MTok **$4**/**$20**），用于综合与智能体式自动化（[A1](#-a1-每项-pm-任务的最佳云端模型)、[A4](#-a4-anthropic-claudeclaude-code)） |
| 云端模型，大批量 | **Claude Haiku 5.5**（每 MTok **$0.10**/**$0.50**），通过 Batch API 处理批量初筛（[A3](#-a3-降低云端成本)） |
| 智能体 / CLI | **Claude Code**，`/model opusplan` 用 Opus 规划、用 Sonnet 执行（[A4](#-a4-anthropic-claudeclaude-code)） |
| 连接器 | Jira、Confluence 和 GitHub 的 MCP 服务器（[04-connectors-mcp-and-skills.md](04-connectors-mcp-and-skills.md#-3-jiraconfluence-和-github自动化能走多远)） |
| 路由器，本地与云端 | 在两者之前放一个网关，例如 LiteLLM，按敏感度和难度路由（[C 部分](#-c-部分混合云端与本地协同)） |
| 成本控制 | Batch API、提示词缓存，以及按任务分配模型（[A3](#-a3-降低云端成本)） |
| 预算版方案 | 16 GB 笔记本本地跑 **Ternary Bonsai 2 27B**，云端批量工作用 **Claude Haiku 5.5**（提示词低于 100K Token 时每 MTok **$0.10**/**$0.50**）（[B7](#-b7-每项-pm-任务的最佳本地模型)、[A1](#-a1-每项-pm-任务的最佳云端模型)） |

```mermaid
flowchart TD
    M["64 GB 以上统一内存 /<br/>48 GB GPU：<br/>本地模型"] --> Rt{"路由器：LiteLLM"}
    Rt -- "敏感或批量" --> M
    Rt -- "高难度推理" --> Cl["Claude Opus 5.6"]
    Rt -- "本地处理不过来的批量，<br/>非敏感" --> Hk["Claude Haiku 5.5：<br/>Batch API"]
    Cl --> Ag["Claude Code"]
    M --> Ag
    Ag --> Mcp["MCP：<br/>Jira、Confluence、GitHub"]
```

## 🌐 A 部分：云端前沿模型

本部分的所有内容都不需要本地硬件或内存；每个模型都运行在厂商的服务器上，按 Token 计费。

本部分的命令中，以 `/` 开头的在工具内输入，其余（`codex`、`agy`）在终端输入。Windows、macOS 和 Linux 上都一样。

## 🌐 A1. 每项 PM 任务的最佳云端模型

| PM 任务 | 最佳质量选择 | 最佳性价比选择 | 原因（有据可查） |
|---|---|---|---|
| 汇总多来源（Jira、Confluence、邮件）的状态报告 | Claude Opus 5.6 | Claude Sonnet 5.6 | Anthropic 将 Opus 5.6 定位为知识工作模型，Sonnet 5.6 定位为"速度与智能的最佳结合"，每 MTok **$2**/**$10**，相对 Opus 的 **$4**/**$20**<br>[模型概览](https://platform.claude.com/docs/en/models/overview) · [定价](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 持续更新文档 |
| 会议纪要和待办事项 | Gemini 4 Neon | Gemini Helium | 两者都能在 **1M Token** 窗口内接受表格、PDF、音频和视频，无需单独的转录步骤<br>Neon **$3**/**$15**；Helium 于 12/18/26 取代 Hydrogen，价格不变，每 MTok **$1.50**/**$7.50**，长上下文处理大幅提升（GraphWalks 256K-1M：**86.8%**，Hydrogen 为 58.5%）<br>[Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [Gemini 定价](https://ai.google.dev/gemini-api/docs/pricing) · 📅 12/18/26 |
| 长篇 PDF、合同或 RFP 阅读 | Gemini 4 Neon | Claude Sonnet 5.6 | 两者都能以标准定价处理 **1M Token** 的上下文，因此一份 900K Token 的合同和一份短合同每 Token 成本相同<br>[Gemini 模型](https://ai.google.dev/gemini-api/docs/models) · [定价](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 持续更新文档 |
| 路线图与规划 | Claude Opus 5.6 | GPT-6.2 Sol | Opus 5.6 发布时在 Artificial Analysis 上排名**第一**（**65**，领先 Fable 5.2 的 **62**）；Sol 是 OpenAI 的日常工作默认选择，每 MTok **$2**/**$10**<br>[Claude Opus 5.6 takes the #1 spot](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) · [API 模型](https://developers.openai.com/api/docs/models) · 📅 12/21/26 |
| 风险与 RAID 分析 | Claude Opus 5.6 | Claude Sonnet 5.6 | Anthropic 的默认选择适用于大多数工作负载，专为长时间运行的智能体式编码和知识工作打造，例如跨多份文档的 RAID 审查<br>[模型概览](https://platform.claude.com/docs/en/models/overview) · 📄 持续更新文档 |
| Jira、Confluence、GitHub 智能体自动化 | Claude Opus 5.6 | Claude Sonnet 5.6 | 为 Claude Code 的智能体式工具调用而打造；在全新的 AutomationBench 1.5 业务流程自动化测试中，Opus 5.6 的得分是 Opus 5.5 的两倍多（**63.0%**，此前为 27%），不过 Gemini 4 Neon 仍以 **71.0%** 领先<br>[Anthropic launches Claude Opus 5.6 and Sonnet 5.6, debuts multi-agent Constitution](https://venturebeat.com/technology/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-at-flat-api-prices-debuts-claude-3d-builds-and-new-multi-agent-constitution) · 📅 12/21/26<br>[BFCL V4](https://gorilla.cs.berkeley.edu/leaderboard.html) · [SWE-bench](https://www.swebench.com/) · 📄 持续更新文档 |
| 幻灯片与高管摘要 | Claude Opus 5.6 | Gemini Helium | Opus 5.6 如今在 Artificial Analysis 上于最难的写作与综合任务中排名**第一**（**65**，领先 Fable 5.2 的 **62**）；Helium 是 Google 又快又便宜的日常档位，**$1.50**/**$7.50**，于 12/18/26 取代 Hydrogen<br>[Claude Opus 5.6 takes the #1 spot](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) · [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · 📅 12/21/26 |
| 电子表格与数据分析 | GPT-6.3 Astra | GPT-6.2 Sol | Astra 是 OpenAI 应对最难任务的旗舰模型；Sol 是日常工作默认选择，每 Token 价格仅为 Astra 的四分之一<br>[API 模型](https://developers.openai.com/api/docs/models) · 📄 持续更新文档 |
| 快速草拟与邮件 | Claude Sonnet 5.6 | Claude Haiku 5.5 | Haiku 5.5 在提示词低于 100K Token 时每 MTok 仅 **$0.10**/**$0.50**，是 Anthropic 最便宜的档位<br>[定价](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 持续更新文档 |
| 大批量初筛与分类 | Claude Haiku 5.5 | Claude Haiku 5.5 | 提示词低于 100K Token 时，Haiku 5.5 与 GPT-6 Luna 价格相同，均为每 MTok **$0.10**/**$0.50**，但 Haiku 5.5 得分更高（**34** 对 **24**，Artificial Analysis Index v5.1）；两者都支持 Batch API，享 **50% 折扣**<br>[API 模型](https://developers.openai.com/api/docs/models) · [定价](https://platform.claude.com/docs/en/about-claude/pricing) · [Artificial Analysis](https://artificialanalysis.ai/) · 📅 12/21/26 |
| PM 工具的编码智能体 | Claude Opus 5.6 | Claude Sonnet 5.6 | Anthropic 将 Opus 5.6 定位为"长时间运行的智能体式编码与知识工作"；公开的 SWE-bench 排行榜跨厂商追踪这项能力<br>[模型概览](https://platform.claude.com/docs/en/models/overview) · [SWE-bench](https://www.swebench.com/) · 📄 持续更新文档 |
| 多语言工作 | Gemini 4 Neon | GPT-6.2 Sol | 两家厂商都在其模型页面上公布了广泛的语言支持；根据项目所需的具体语言来选择<br>[Gemini 模型](https://ai.google.dev/gemini-api/docs/models) · [API 模型](https://developers.openai.com/api/docs/models) · 📄 持续更新文档 |

- 需要一次处理大量报告：用同一个模型跑 **Batch API，享 50% 折扣**，而不是切换模型（[A3](#-a3-降低云端成本)）。
- 以上所有任务中最难的综合工作（多来源项目群审查、战略备忘录、超长智能体运行）：**Claude Opus 5.6** 发布时在 Artificial Analysis Intelligence Index 上排名**第一**（**65**，高于 Opus 5.5 的 59），超过 Claude Fable 5.2（**62**），且每任务成本**不到** Fable 5.2 的一半，GPT-6.3 Astra（**61**）和 Gemini 4 Carbon（**55**）紧随其后（[Claude Opus 5.6 takes the #1 spot](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) · 📅 12/21/26）。

## 📈 A2. 云端成本与质量

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
    title "每百万 Token 输入价格（美元）"
    x-axis ["Haiku 5.5", "Luna", "Sonnet 5.6", "Sol", "Neon", "Opus 5.6", "Fable 5.2", "Astra"]
    y-axis "美元/MTok" 0 --> 8
    bar [0.10, 0.10, 2, 2, 3, 4, 8, 8]
```

```mermaid
quadrantChart
    title 质量与输入价格
    x-axis "更便宜" --> "更贵"
    y-axis "较低 AA 指数" --> "较高 AA 指数"
    quadrant-1 "高端"
    quadrant-2 "最佳性价比"
    quadrant-3 "入门"
    quadrant-4 "偏贵"
    Haiku 5.5: [0.06, 0.24]
    Luna: [0.06, 0.00]
    Sonnet 5.6: [0.25, 0.85]
    Sol: [0.25, 0.73]
    Neon: [0.35, 0.85]
    Opus 5.6: [0.45, 1]
    Astra: [0.85, 0.90]
    Fable 5.2: [0.85, 0.93]
```

纵轴：Artificial Analysis 指数，从 **24**（底部）到 **65**（顶部）缩放；横轴：每 MTok 输入价格，**$0.10** 到 **$8**。Anthropic 于 12/21/26 发布 Opus 5.6 和 Sonnet 5.6，Artificial Analysis 同日将其 Intelligence Index 升级为 v5.1，对以下所有模型重新评分；Opus 5.6 登顶整体**第一**。

| 模型 | 输入价格（$/MTok） | Artificial Analysis 指数 | 来源 |
|---|---|---|---|
| GPT-6 Luna | **$0.10** | 24 | [API 模型](https://developers.openai.com/api/docs/models) · [Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-luna) · 📅 12/21/26 |
| Claude Haiku 5.5 | **$0.10** | 34 | [定价](https://platform.claude.com/docs/en/about-claude/pricing) · [Artificial Analysis](https://artificialanalysis.ai/models/claude-haiku-5-5) · 📅 12/21/26 |
| GPT-6.2 Sol | **$2** | 54 | [API 模型](https://developers.openai.com/api/docs/models) · [Artificial Analysis](https://artificialanalysis.ai/) · 📅 12/21/26 |
| Claude Sonnet 5.6 | **$2** | 59 | [定价](https://platform.claude.com/docs/en/about-claude/pricing) · [Artificial Analysis](https://artificialanalysis.ai/models/comparisons/claude-opus-5-6-vs-claude-sonnet-5-6) · 📅 12/21/26 |
| Gemini 4 Carbon | **$4** | 55 | [Gemini 定价](https://ai.google.dev/gemini-api/docs/pricing) · [Artificial Analysis](https://artificialanalysis.ai/models/gemini-4-carbon) · 📅 12/21/26 |
| Gemini 4 Neon | **$3** | 59 | [Gemini 定价](https://ai.google.dev/gemini-api/docs/pricing) · [Artificial Analysis](https://artificialanalysis.ai/) · 📅 12/21/26 |
| 🏆 Claude Opus 5.6 | **$4** | **65**（#1） | [定价](https://platform.claude.com/docs/en/about-claude/pricing) · [Artificial Analysis](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) · 📅 12/21/26 |
| GPT-6.3 Astra | **$8** | 61 | [API 模型](https://developers.openai.com/api/docs/models) · [Artificial Analysis](https://artificialanalysis.ai/) · 📅 12/21/26 |
| Claude Fable 5.2 | **$8** | 62 | [定价](https://platform.claude.com/docs/en/about-claude/pricing) · [Artificial Analysis](https://artificialanalysis.ai/) · 📅 12/21/26 |

## 💰 A3. 降低云端成本

四种降低费用的策略，每一项都链接到 Anthropic 官方文档。

| 策略 | 作用 |
|---|---|
| 按任务分配模型 | 日常工作使用 [A1](#-a1-每项-pm-任务的最佳云端模型) 中的性价比选择，把质量选择留给高难度场景（[Models overview](https://platform.claude.com/docs/en/models/overview)） · 📄 持续更新文档 |
| Batch API | 非紧急任务（例如一批周报）的输入和输出享 **50% 折扣**（[Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)） · 📄 持续更新文档 |
| 提示词缓存 | 重复使用的系统提示词和文档从缓存读取，价格为输入价格的 **0.025 倍**（Fable 5.2）、**0.05 倍**（Opus 5.6、Sonnet 5.6）或 **0.1 倍**（Haiku 5.5）（[Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)） · 📄 持续更新文档 |
| 推理强度 | 日常任务降低推理强度：模型思考更少，工具调用也更少、更短（[Effort](https://platform.claude.com/docs/en/build-with-claude/effort)） · 📄 持续更新文档 |

## 🟠 A4. Anthropic Claude（Claude Code）

全部支持 1M Token 上下文，最大输出 128K Token，支持文本和图片输入。云端模型：不需要本地内存。

| # | 模型 | 适用场景 | [Artificial Analysis](https://artificialanalysis.ai/) ⬆️ | [LMArena Text](https://lmarena.ai/leaderboard/text) ⬆️ |
|---|---|---|---|---|
| 1 | **Opus 5.6** | 报告草拟和综合的默认选择；发布时在 Artificial Analysis 上排名**第一**，每任务成本**不到** Fable 5.2 的一半 | **65**（#1） | 尚未上榜 |
| 2 | **Fable 5.2** | 最难的推理和长周期智能体工作 | 62 | 1,502（第 8 名） |
| 3 | **Sonnet 5.6** | 以更低成本完成日常周报总结 | 59 | 尚未上榜 |
| 4 | **Haiku 5.5** | 批量打标和查询，通常通过 Batch API | 34 | 1,421（第 139 名） |

- 📅 Artificial Analysis 核实于 12/21/26（对推理、知识和智能体测试的独立综合评分，0 到 100；与 Opus 5.6 和 Sonnet 5.6 发布同日升级为 Index v5.1，对所有模型重新评分，因此这些分数不能与 12/21/26 之前的评分结果直接比较）。LMArena 快照 11/22/26（人工在两个匿名答案间投票；Elo 评分）；尚未针对 Opus 5.6 或 Sonnet 5.6 更新。
- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)（Anthropic）：价格与 Opus 5.5 / Sonnet 5.5 相同；Opus 5.6 在视觉、空间推理和前端/3D 方面明显更强；Sonnet 5.6 现已成为 claude.ai 免费版的默认模型 · 📅 12/21/26
- [Claude Opus 5.6 takes the #1 spot on the Artificial Analysis Intelligence Index](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6)（Artificial Analysis）：**65** 对 Fable 5.2 的 62，每任务成本不到 Fable 5.2 的一半 · 📅 12/21/26
- [模型概览](https://platform.claude.com/docs/en/models/overview) · 📄 持续更新文档
- [定价](https://platform.claude.com/docs/en/about-claude/pricing)：Batch API 和提示词缓存折扣可叠加。 · 📄 持续更新文档
- 在 Claude Code 中：`/model opusplan`（用 Opus 规划、用 Sonnet 执行），按任务用 `/effort`；见 [Model configuration](https://code.claude.com/docs/en/model-config) · 📄 持续更新文档
- [Skills over MCP, Tasks, and more](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more)（Anthropic）：MCP 服务器现在可以随工具一起提供技能（Skill），在 Claude 和 Claude Code 中公测；Atlassian 是早期合作伙伴，借此让 Claude 在 PM 工作中利用更深入的 Jira/Confluence 组织上下文。 · 📅 11/24/26
- [Claude projects now in beta on Team and Enterprise plans](https://claude.com/changelog/claude-projects-beta-team-enterprise)（Anthropic）：交给 Claude 一项大任务，例如回复 RFP 或完成代码迁移，协调对话会将其拆分为多个并行运行的独立线程（各自拥有独立的上下文窗口），并向用户反馈结果；Team 版组织从 **12/9/26** 起默认开启，除非 Owner 主动关闭，Enterprise 版仍需手动开启。 · 📅 11/30/26
- [Multiagent orchestration](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration)（Anthropic 文档）：一个会话可以定义一个主导智能体（例如 Opus 5.6），由它把工作委派给子智能体、顾问（advisor）或工作流运行，支持预定义的智能体配置、基于保管库（vault）的凭据和并行工作流执行，适用于把合同审查拆分给多个智能体这类 PM 任务。 · 📄 持续更新文档
- [Anthropic launches Claude Opus 5.6 and Sonnet 5.6, debuts multi-agent Constitution](https://venturebeat.com/technology/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-at-flat-api-prices-debuts-claude-3d-builds-and-new-multi-agent-constitution)（VentureBeat）：修订后的 Constitution 现在为 Claude 与其他 AI 智能体（包括自身的其他副本）协作时的行为设定了规范：标记可疑指令，在执行破坏性操作前寻求人工批准；对任何串联多个 Claude 智能体做 PM 自动化的人都有参考价值。 · 📅 12/21/26

## 🟢 A5. OpenAI GPT（Codex、ChatGPT）

Codex 默认上下文因模型而异：GPT-6.2 Sol 为 **500,000 Token**，GPT-6.3 Astra 为 **272,000**；用 `codex -m gpt-6.2-sol` 或 `/model` 切换模型。云端模型：不需要本地内存。

| # | 模型 | 适用场景 | [Artificial Analysis](https://artificialanalysis.ai/) ⬆️ | [LMArena Text](https://lmarena.ai/leaderboard/text) ⬆️ |
|---|---|---|---|---|
| 1 | **GPT-6.2 Sol** | 周报的默认选择；在智能与成本间取得平衡 | 54 | 1,464（第 64 名） |
| 2 | **GPT-6.3 Astra** | 最难的跨团队调查（发布于 12/11/26，每百万 Token $8/$40） | 61 | 尚未上榜 |
| 3 | **GPT-6 Luna** | 重复性格式化、大批量、成本敏感的工作 | 24 | 1,443（第 99 名） |

- 📅 Artificial Analysis 核实于 12/21/26，Index v5.1（与 Claude Opus 5.6 发布同日重新评分，并登顶整体**第一**；见 [A4](#-a4-anthropic-claudeclaude-code)）。LMArena 快照 11/22/26。
- [API 模型](https://developers.openai.com/api/docs/models) · 📄 持续更新文档
- [Codex 模型](https://developers.openai.com/codex/models) · 📄 持续更新文档

## 🔵 A6. Google Gemini（Antigravity CLI `agy`）

全部支持 1M Token 上下文，以及文本、图片、音频、视频和 PDF 输入：非常适合长篇 PDF、幻灯片和录制的会议。云端模型：不需要本地内存。

| # | 模型 | 适用场景 | [Artificial Analysis](https://artificialanalysis.ai/) ⬆️ | [LMArena Text](https://lmarena.ai/leaderboard/text) ⬆️ |
|---|---|---|---|---|
| 1 | **Gemini 4 Neon** | 深度推理的最佳默认选择；每 MTok **$3**/**$15**，比 Carbon 的 **$4**/**$20** 低 **25%**（[Gemini 定价](https://ai.google.dev/gemini-api/docs/pricing)） | 59 | 1,512（第 3 名） |
| 2 | **Gemini Helium** | 快速的日常工作、批量任务和大量调用工具的智能体运行；于 **12/18/26** 取代 Hydrogen，价格不变，每 MTok **$1.50**/**$7.50**，Agents' Last Exam 升至 **74.3%**（原为 67.3%），GraphWalks 长上下文升至 **86.8%**（原为 58.5%） | 尚未上榜 | 尚未上榜 |
| 3 | **Gemini 4 Carbon** | 仅用于最难的长周期和安全工作 | 55 | 1,527（第 1 名） |

- 📅 Artificial Analysis 核实于 12/21/26，Index v5.1（与 Claude Opus 5.6 发布同日重新评分；见 [A4](#-a4-anthropic-claudeclaude-code)）。LMArena 快照 11/22/26。Gemini Helium 在快照之后发布；上面的基准数字来自 Google 自己的发布文章。
- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · 📅 12/18/26
- [Gemini 模型](https://ai.google.dev/gemini-api/docs/models) · 📄 持续更新文档
- [Antigravity CLI 参考](https://antigravity.google/docs/cli/reference/)：`agy models` 列出模型，`--model` 选择模型，`--effort` 设置推理强度。 · 📄 持续更新文档
- [Introducing Antigravity CLI](https://antigravity.google/blog/introducing-google-antigravity-cli/)：Google 的终端智能体，Gemini CLI 的继任者。 · 📅 5/19/26

## 💻 B 部分：本地模型（在自己的机器上运行）

本部分的一切都运行在你自己的硬件上：没有按 Token 计费的账单，但在最难的综合工作上，质量明显低于 A 部分的云端选择。

- **按硬件（B1 到 B6）：** 在 [B1](#-b1-按你的硬件挑选) 中找到你的机器，再阅读对应小节获取安装步骤和命令。
- **按模型（B7、B8）：** 每项 PM 任务该用哪个模型，以及每个模型的大小和许可证。
- **按任务（B9 到 B13）：** 语音、说话人、会议纪要、PDF 和排行榜。

## 🧭 B1. 按你的硬件挑选

找到你的机器，再打开对应小节获取安装步骤和可直接复制粘贴的命令。内存是限制因素：模型必须能装下，还要留出处理文本的空间。

| 如果你拥有 | 运行这个 |
|---|---|
| 🍎 16 到 24 GB 的 Mac | Ternary Bonsai 2 27B 用于草拟，Gemma 4 12B 用于幻灯片和音频（[B3](#-b3-macapple-silicon)） |
| 🍎 32 到 48 GB 的 Mac | 🏆 Muse Glimmer 1.5，或 Qwen3.8-27B 用于智能体工作（[B3](#-b3-macapple-silicon)） |
| 🍎 64 GB 以上的 Mac | 🏆 Qwen4-35B-A3B，速度快，这一档位 BenchLM 得分最高；Muse Glimmer 1.5 在 Artificial Analysis 上得分更高（[B3](#-b3-macapple-silicon)） |
| 🔴 AMD Ryzen AI Max+ 395（64 到 128 GB） | 🏆 Qwen4-35B-A3B，运行在内置的 Radeon GPU 上（[B4](#-b4-amdryzen-ai-maxradeon)） |
| 🟢 24 GB 的 NVIDIA GPU（例如 RTX 4090） | 🏆 Muse Glimmer 1.5，或占用最小、适合智能体的 GLM-4.7-Flash（[B5](#-b5-nvidiageforce-rtxdgx-spark)） |
| 🟢 NVIDIA DGX Spark（128 GB） | Qwen4-35B-A3B；Nemotron 3.5 Super VL 用于整个档案的 1M Token 处理（[B5](#-b5-nvidiageforce-rtxdgx-spark)） |
| 💻 笔记本，无 GPU | 8 GB：Gemma 4 E4B；16 GB：Ternary Bonsai 2 27B 用于草拟，或 LFM2.5-8B-A1B 用于更快的初筛；Cohere Transcribe 2 Nano 用于音频（[B6](#-b6-无-gpu-的笔记本或-pc)） |

- 各芯片的速度：[B2](#-b2-各硬件的速度)。每项 PM 任务该用哪个模型：[B7](#-b7-每项-pm-任务的最佳本地模型)。每个模型及其下载大小：[B8](#-b8-本地模型目录)。

## 🔌 B2. 各硬件的速度

每个推荐本地模型的汇总表：能否在各芯片上运行，速度多快。✅ 可运行（优化构建） · ⚠️ 社区构建或部分支持 · ❌ 该芯片无构建版本。数字为我们于 12/13/26 实测的速度（Vein 于 12/27/26 实测），NVIDIA DGX Spark 和 Apple M5 Max 列除外，这两列为估算值（~）。

<!-- hw-chart:start -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/hw-speed-dark.svg">
  <img alt="下表的条形图：各本地模型在 NVIDIA DGX Spark（估算）、AMD Radeon 8060S GPU、仅用 AMD Ryzen AI Max+ 395 CPU、Apple M5 Pro 和 Apple M5 Max（估算）上的速度；条越长速度越快" src="images/hw-speed-light.svg">
</picture>

<!-- hw-chart:end -->

| 模型 | ![NVIDIA](images/badge-nvidia-gpu.svg)<br>DGX&nbsp;Spark<br>GB10（估算） | ![AMD GPU](images/badge-amd-gpu.svg)<br>Radeon&nbsp;8060S<br>（Ryzen AI Max+ 395 内置） | ![AMD CPU](images/badge-amd-cpu.svg)<br>Ryzen&nbsp;AI&nbsp;Max+ 395<br>（16 核，GPU 关闭） | ![Apple GPU](images/badge-apple-gpu.svg)<br>M5 Pro<br>MacBook&nbsp;Pro<br>（20 核 GPU） | ![Apple GPU](images/badge-apple-gpu.svg)<br>M5 Max<br>Mac&nbsp;Studio<br>（40 核 GPU，估算） |
|---|:-:|:-:|:-:|:-:|:-:|
| **💻 本地 LLM**（tokens/s ⬆️） | | | | | |
| Qwen4-35B-A3B | ✅ ~52 | ✅ 49 | ✅ 14 | ✅ 75 | ✅ ~150 |
| Inkling 2 Mini | ✅ ~45 | ✅ 42 | ✅ 9 | ✅ 90 | ✅ ~180 |
| Ternary Bonsai 2 27B | ✅ ~21 | ✅ 20 | ✅ 8 | ✅ 27 | ✅ ~54 |
| LFM2.5-8B-A1B | ✅ ~125 | ✅ 117 | ✅ 47 | ✅ 172 | ✅ ~340 |
| **🎤 语音转文字**（相对实时倍速 ⬆️） | | | | | |
| Cohere Transcribe 2 | ✅ | ✅ 18x | ✅ 17x | ✅ 108x | ✅ ~220x |
| Vein 应用中的 Cohere Transcribe 2 | ❌ | ❌ | ❌ | ✅ 345x | ✅ 未计时 |
| Cohere Transcribe 2 Nano | ✅ | ✅ 117x | ✅ 43x | ✅ 218x | ✅ ~440x |
| VibeVoice-ASR | ✅ | ❌ | ⚠️ 低于 0.11x | ✅ 3.7x | ✅ ~7x |
| Whisper large-v3 | ✅ | ✅ 9.6x | ✅ 2.2x | ✅ 20x | ✅ ~40x |
| Voxtral Mini 4B Realtime | ✅ | ❌ | ❌ | ✅ 4.2x | ✅ ~8x |
| pyannote community-1 | ✅ | ❌ | ✅ 未计时 | ⚠️ CPU | ⚠️ CPU |
| **📄 阅读 PDF**（秒/页 ⬇️） | | | | | |
| PaddleOCR-VL-1.8 | ✅ | ⚠️ 6.3 [^read] | ✅ 290 | ⚠️ 2.1 [^read] | ⚠️ ~1.1 [^read] |
| Granite Docling V2 | ✅ | ❌ | ✅ 82 | ✅ 7.6 | ✅ ~3.8 |

- **测量方式：**
  - 两台机器使用相同输入：一份 3,100 Token 的状态报告用于总结、一段 8.4 分钟的录音，以及 10 页 OmniDocBench 扫描件。
  - AMD：约 123 GB 可用内存，ROCm 上的 Ollama 0.40，Vulkan 上的 llama.cpp 和 whisper.cpp；AMD CPU 为 PaddleOCR-VL 跑了 8 页，为 Granite Docling V2 跑了 3 页。
  - Apple：64 GB 内存的 MacBook Pro，Ollama、mlx-audio、mlx-whisper、mlx-vlm。
- **Vein 应用，在 Mac 上更快：** 一款免费的开源应用（[Vein](https://github.com/AidenGeunGeun/Vein) · 📄 持续更新文档），运行压缩程度更高的 Cohere Transcribe 2 构建版本，并可同时使用 Neural Engine 和 GPU。它需要 Apple Silicon、macOS 26 或更高版本，以及 7 GB 可用磁盘空间。
  - 速度：在同一台 M5 Pro 上对比 Vein 0.1.5 与 mlx-audio（8-bit 模型），两者都使用 `clean` 文本模式，且模型已预先加载。8.4 分钟的录音在 Vein 中用时 1.5 秒，在 mlx-audio 中用时 4.6 秒；一场 60 分钟的财报电话会议分别用时 7.3 秒和 28.5 秒（分别为 5 次和 3 次运行的中位数）。
  - 质量：实际上相同。各项测试的错误率相差均不到 0.1 个百分点：8 场财报电话会议（8.3 小时）、646 段英语短音频和 382 段韩语短音频。
  - 限制：该应用使用 `clean` 模式，可能会去掉填充词和说到一半放弃或重新起头的片段。如需更贴近原话的转录，请用 `verbatim` 模式的 mlx-audio。Vein 输出 Markdown，每段附一个时间点，不输出 SRT 或 VTT 字幕。
  - M5 Max 未计时：GPU 核心数翻倍未必意味着速度翻倍，因为 Vein 还使用 Neural Engine。
- **NVIDIA DGX Spark 估算：** LLM 写作速度受内存带宽限制，DGX Spark 为 273 GB/s（[NVIDIA](https://docs.nvidia.com/dgx/dgx-spark/hardware.html)），对比 Ryzen AI Max+ 395 的 256 GB/s（[AMD](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html)），因此其 LLM 数字为我们 AMD GPU 数字的 1.07 倍。语音和 PDF 工作更依赖原始算力，DGX Spark 在这方面强得多，且没有公开的同模型测试可供估算，因此这些单元格只标注是否支持。
- **Apple M5 Max 估算：** 配备 40 核 GPU M5 Max 的 Mac Studio，其内存带宽（614 对 307 GB/s）和 GPU 核心数（40 对 20）都是我们测试的 M5 Pro 的两倍（[Apple Mac Studio 规格](https://www.apple.com/mac-studio/specs/)、[MacBook Pro 规格](https://www.apple.com/macbook-pro/specs/)），因此其数字为我们 M5 Pro 数字的两倍；实际提升通常会略低。
- **阅读速度：** 人的阅读速度约为 5 tokens/s，因此这里的每个 LLM 在流式输出时都比阅读速度更快。仅用 AMD CPU 时，速度比用其 GPU 慢 2.5 到 5 倍。
- 各芯片的安装步骤与构建版本：[Mac](#-b3-macapple-silicon) · [AMD](#-b4-amdryzen-ai-maxradeon) · [NVIDIA](#-b5-nvidiageforce-rtxdgx-spark) · [无 GPU](#-b6-无-gpu-的笔记本或-pc)。

[^read]: 只运行了阅读模型，针对整页；PaddleOCR-VL 通常先找出版面布局，再逐块阅读。290 秒的 AMD CPU 数字来自 8 页样本的完整两步流程；下方更大规模的 60 页测试在同一 AMD CPU 上测得每页 958 秒，因此这一小样本数字应视为初步结果。

## 🍎 B3. Mac（Apple Silicon）

Mac 的 CPU 和 GPU 共享同一块内存，因此 64 GB 的 Mac 能跑动在 PC 上需要 48 GB 显卡的模型。速度取决于内存带宽。

**哪款模型适合你的 Mac**

| 你 Mac 的内存 | 运行这个（速度测于 M5 Pro MacBook Pro） |
|---|---|
| 16 到 24 GB（MacBook Air、入门款 Mac mini） | Ternary Bonsai 2 27B，27 tokens/s；LFM2.5-8B-A1B，172 tokens/s；Gemma 4 12B 用于幻灯片、截图和音频 |
| 32 到 48 GB | 🏆 Muse Glimmer 1.5（12/18/26 新发布，Artificial Analysis 指数 **31.0**，以更小的占用超过 Qwen4-35B-A3B 的 24.7）；Inkling 2 Mini，90 tokens/s；Qwen3.8-27B 用于智能体和工具调用工作 |
| 64 到 96 GB（MacBook Pro M5 Pro/Max、Mac mini、Mac Studio） | 🏆 Qwen4-35B-A3B，75 tokens/s |
| 128 GB 以上（MacBook Pro M5 Max、Mac Studio） | Nemotron 3.5 Super VL，用于对整个项目档案做 1M Token 处理 |

**各款 Mac 的内存带宽**（数字越大越快；来自 Apple 的规格页面：[MacBook Air](https://www.apple.com/macbook-air/specs/)、[MacBook Pro](https://www.apple.com/macbook-pro/specs/)、[Mac mini](https://www.apple.com/mac-mini/specs/)、[Mac Studio](https://www.apple.com/mac-studio/specs/) · 📄 持续更新文档）

| Mac | 内存带宽，最大内存 |
|---|---|
| MacBook Air（M5） | 153 GB/s，最高 32 GB |
| Mac mini（M5、M5 Pro） | 153 到 307 GB/s，最高 64 GB |
| MacBook Pro（M5、M5 Pro、M5 Max） | 153 到 614 GB/s，最高 128 GB |
| Mac Studio（M5 Max、M5 Ultra） | 460 GB/s 到 1.2 TB/s，最高 512 GB |

**安装并运行**（三选一）

| 应用 | 最适合 |
|---|---|
| [Ollama](https://ollama.com/download) · 📄 持续更新文档 | 最简单的入门方式；每个模型一条命令。已在 Apple Silicon 上加入 Apple 的 MLX 引擎（[Ollama 博客](https://ollama.com/blog/mlx) · 📅 3/30/26） |
| [LM Studio](https://lmstudio.ai/docs/app) · 📄 持续更新文档 | 带聊天窗口的桌面应用；运行 MLX 模型，并为 Claude Code 或 Codex 提供兼容 OpenAI 的端点 |
| [mlx-lm](https://github.com/ml-explore/mlx-lm) · 📄 持续更新文档 | Apple 自己的 MLX 命令行库；最新的 MLX 构建版本最先发布在这里 |

```bash
# Ollama: install from https://ollama.com/download, then
ollama run qwen4            # 64 GB Mac
ollama run muse-glimmer-1.5 # 32 GB Mac: Ollama v0.40.25+, 4-bit KV cache
ollama run bonsai-2:27b     # 16 GB Mac

# mlx-lm: Python 3 required
python3 -m venv ~/mlx && source ~/mlx/bin/activate
pip install mlx-lm
mlx_lm.chat --model mlx-community/Qwen4-35B-A3B-4bit
```

**推荐模型的 Mac 构建版本**
- Qwen4-35B-A3B：[MLX 4-bit](https://huggingface.co/mlx-community/Qwen4-35B-A3B-4bit)。
- Ternary Bonsai 2.5 27B（比上面推荐的 Bonsai 2 更新，尚无评分）：[官方 MLX 2-bit](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-mlx-2bit)。
- LFM2.5-8B-A1B：[官方 MLX 8-bit](https://huggingface.co/LiquidAI/LFM2.5-8B-A1B-MLX-8bit)。
- Qwen3.8-27B：[官方 MLX 构建](https://ollama.com/library/qwen3.8)（`qwen3.8:27b-mlx`）。
- Inkling 2 Mini：通过 Ollama（Metal）。
- Gemma 4 12B：[Unsloth GGUF 构建](https://huggingface.co/unsloth/gemma-4-12b-it-GGUF)。
- Mac 上的语音与 PDF：mlx-whisper、mlx-audio 和 MLX-VLM（[B9](#-b9-语音转文字与字幕)、[B12](#-b12-本地阅读-pdf快速隐私)）。

**小技巧**
- 要提高 64 GB Mac 上临时 GPU 固定内存上限，运行 `sudo sysctl iogpu.wired_limit_mb=57344`。这最多允许 56 GB 的固定 GPU 内存；请为 macOS 和其他应用留出额外空间。该设置会在重启后重置（[llama.cpp 讨论](https://github.com/ggml-org/llama.cpp/discussions/2182) · 📄 持续更新文档）。
- 加载大模型前先退出浏览器和其他占用较大的应用；它们共享同一块内存。

**Apple 内置的端侧模型（Mac、iPhone、iPad）**

| 工具 | 作用 | 内存需求 |
|---|---|---|
| [Foundation Models framework](https://developer.apple.com/foundation-models-framework/) · 📄 持续更新文档 | 访问 Apple 端侧模型和 Private Cloud Compute 的 Swift API，以及第三方模型（Claude、Gemini、MLX）；为摘要和应用内智能体而打造。需要支持 Apple Intelligence 的设备 | **8 GB** |
| [MLX-VLM](https://github.com/Neywa-Labs/mlx-vlm) · 📄 持续更新文档 | 在 Apple Silicon 上本地运行视觉语言模型（截图、幻灯片、扫描页面） | 取决于模型（[B8](#-b8-本地模型目录)） |

**公开基准测试结果**
- [Apple Foundation Models, third generation](https://machinelearning.apple.com/research/introducing-third-generation-of-apple-foundation-models)（Apple 自己的人类偏好评测，非独立测试） · 📅 6/8/26
  - 服务器端模型被评测者偏好的比例为 64.7%，高于 2025 年模型的 8.7%。
  - 目前没有独立排行榜为 Apple 的端侧模型评分。

## 🔴 B4. AMD（Ryzen AI Max、Radeon）

Ryzen AI Max+ 395 与其内置的 Radeon 8060S GPU 最多共享 128 GB 内存，因此它能运行与 64 GB Mac 相同的 48 GB 以上模型。

**哪款模型适合你的 AMD 机器**

| 你的 AMD 机器 | 运行这个（按内存匹配；参考速度来自 Ryzen AI Max+ 395 的 Radeon 8060S / 其 16 核 CPU） |
|---|---|
| Ryzen AI Max+ 395，64 到 128 GB | 🏆 Qwen4-35B-A3B，49 / 14 tokens/s；128 GB 时用 Nemotron 3.5 Super VL |
| 24 GB 的 Radeon GPU | Inkling 2 Mini，42 / 9 tokens/s；GLM-4.7-Flash 用于智能体工作；Muse Glimmer 1.5 也能装下，但尚未在 Radeon 上测速 |
| 12 到 16 GB 的 Radeon GPU | Ternary Bonsai 2 27B，20 / 8 tokens/s；Gemma 4 12B |
| 8 GB 的 Radeon GPU | LFM2.5-8B-A1B，117 / 47 tokens/s |

**安装并运行**（三选一）

| 应用 | 最适合 |
|---|---|
| [Ollama](https://ollama.com/download) · 📄 持续更新文档 | 在 Linux 和 Windows 上最简单的入门方式；运行在 ROCm 上 |
| [LM Studio](https://developer.amd.com/playbooks/lmstudio-rocm-llms/) · 📄 持续更新文档 | 桌面应用；按 Ctrl+Shift+R，再选择 ROCm 或 Vulkan 运行时（AMD 的实战手册） |
| [llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) · 📄 持续更新文档 | 命令行；Vulkan 构建版本可在任何较新的 Radeon GPU 上运行 |

```bash
# Ollama on Linux (Windows: installer from https://ollama.com/download)
curl -fsSL https://ollama.com/install.sh | sh
ollama run qwen4
```

**推荐模型的 AMD 构建版本**
- Qwen4-35B-A3B：AMD [MXFP4 构建](https://huggingface.co/amd/Qwen4-35B-A3B-Quark-MXFP4)。
- Inkling 2 Mini：[社区 FP8 ROCm 构建](https://huggingface.co/seekr-org/Inkling-2-Mini-FP8-ROCm)。
- Ternary Bonsai 27B（第一代 Bonsai，不是 Bonsai 2）：[社区 ROCm 构建](https://huggingface.co/ciruai/Ternary-Bonsai-27B-AMD-Strix-Halo)（仅限 Strix Halo）。
- LFM2.5-8B-A1B：通过通用的 llama.cpp Vulkan（仅较小的 LFM2 模型有专门的 AMD 构建）。
- Gemma 4 12B 和 E4B：通过 llama.cpp 或 Ollama。

**小技巧**
- Linux 上的 Ryzen AI Max+ 395：AMD 建议在 BIOS 中固定一个较小的显存值（0.5 GB），其余部分让 GPU 按需借用（[AMD ROCm 文档](https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html) · 📄 持续更新文档）。
- 在 Ryzen AI Max（Strix Halo）上运行本地模型的视频：[09](09-learn-videos-and-courses.md#-amd-硬件上的本地-airyzen-ai-maxstrix-halo)。

## 🟢 B5. NVIDIA（GeForce RTX、DGX Spark）

对于能装进其内存的模型，GeForce RTX 显卡速度最快；DGX Spark 为更大的模型额外提供 128 GB 共享内存。

**哪款模型适合你的 NVIDIA 机器**

| 你的 NVIDIA 机器 | 运行这个 |
|---|---|
| DGX Spark（128 GB） | 🏆 Qwen4-35B-A3B，约 52 tokens/s（估算）；Nemotron 3.5 Super VL 用于 1M Token 处理 |
| 24 GB GPU（例如 RTX 4090） | 🏆 Muse Glimmer 1.5；Inkling 2 Mini；GLM-4.7-Flash 或 Qwen3.8-27B 用于智能体工作 |
| 12 到 16 GB GPU | Ternary Bonsai 2 27B；Gemma 4 12B |
| 8 GB GPU | LFM2.5-8B-A1B |
| 16 GB 的 Blackwell GPU | Nemotron 3.5 Decision 8B 用于路由和初筛（NVFP4 构建） |

**安装并运行**（任选其一）

| 应用 | 最适合 |
|---|---|
| [Ollama](https://docs.ollama.com/gpu) · 📄 持续更新文档 | 最简单的入门方式；自动检测支持的 NVIDIA GPU。查看 Ollama 当前的 GPU 表以确认你的 RTX 世代所需驱动；DGX Spark 使用其 NVIDIA 提供的软件栈 |
| [LM Studio](https://lmstudio.ai/docs/app) · 📄 持续更新文档 | 带聊天窗口和兼容 OpenAI 端点的桌面应用 |
| [vLLM](https://docs.vllm.ai/en/latest/getting_started/quickstart/) · 📄 持续更新文档 | 面向团队的共享服务器：`pip install vllm`，然后 `vllm serve <model>` |
| [NVIDIA NIM](https://www.nvidia.com/en-us/ai-data-science/products/nim-microservices/) · 📄 持续更新文档 | 现成的模型容器，包括面向 RTX AI PC 的 NIM |
| [DGX Spark 实战手册](https://build.nvidia.com/spark) · 📄 持续更新文档 | NVIDIA 为 DGX Spark 提供的分步设置指南 |

```bash
# Ollama on Linux (Windows: installer from https://ollama.com/download)
curl -fsSL https://ollama.com/install.sh | sh
ollama run muse-glimmer-1.5 # 24 GB GPU (Ollama v0.40.25+)
```

**推荐模型的 NVIDIA 构建版本**
- Muse Glimmer 1.5：[Ollama](https://ollama.com/library/muse-glimmer-1.5)（`ollama run muse-glimmer-1.5`，需要 v0.40.25+）；用于 llama.cpp 的 Unsloth GGUF；vLLM 和 SGLang 支持正在开发中。
- Qwen4-35B-A3B：vLLM 和 Ollama（CUDA）。
- Inkling 2 Mini：vLLM 和 NIM。
- Ternary Bonsai 2 27B：llama.cpp 和 Ollama（CUDA）。
- LFM2.5-8B-A1B：vLLM、SGLang、llama.cpp。
- Gemma 4 12B 和 E4B：通过 llama.cpp 或 Ollama（CUDA）。
- Qwen3.8-27B：[NVFP4 构建](https://huggingface.co/nvidia/Qwen3.8-27B-NVFP4)。
- GLM-4.7-Flash：vLLM 和 SGLang（主分支）；其他场景用标准 Hugging Face Transformers。
- Nemotron 3.5 Super VL：面向数据中心 GPU 的 NVFP4；面向 llama.cpp 的 [Unsloth GGUF 量化版](https://huggingface.co/unsloth/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-GGUF)。

## 💻 B6. 无 GPU 的笔记本或 PC

小模型仅靠处理器就能运行。预期能获得草稿和简短摘要，而非长篇报告。

| 你的内存 | 运行这个 |
|---|---|
| 8 GB | Gemma 4 E4B（单模型支持文本、图片和音频）；约 3B 参数的小模型（[GPT4All 系统要求](https://github.com/nomic-ai/gpt4all/blob/main/gpt4all-chat/system_requirements.md) · 📄 持续更新文档） |
| 16 GB | Ternary Bonsai 2 27B 用于草拟，或 LFM2.5-8B-A1B 用于更快的初筛；常规 4-bit 模型最高约 8B 参数 |
| 音频与 PDF | Cohere Transcribe 2 Nano 用于录音（[B9](#-b9-语音转文字与字幕)）；Docling 无需大型模型即可复制数字版 PDF 的文本层（首次使用时会下载小型版面与表格模型）（[B12](#-b12-本地阅读-pdf快速隐私)） |

```bash
# Ollama uses the processor when there is no GPU
curl -fsSL https://ollama.com/install.sh | sh   # Windows: irm https://ollama.com/install.ps1 | iex
ollama run lfm2.5:8b
```

- 在速度较快的 16 核桌面处理器上（Ryzen AI Max+ 395，GPU 关闭）的速度，见 [B2](#-b2-各硬件的速度) 中的 CPU 列：LFM2.5-8B-A1B 达到 47 tokens/s。普通笔记本会更慢。
- 当任务需求超出这个范围时，非敏感工作可用云端模型（[A 部分](#-a-部分云端前沿模型)），或采用混合拆分（[C 部分](#-c-部分混合云端与本地协同)）。

## 📋 B7. 每项 PM 任务的最佳本地模型

选择与你内存匹配的列。完整的模型详情、下载和许可证见 [B8](#-b8-本地模型目录)。

| PM 任务 | 8 到 16 GB | 24 到 32 GB | 48 GB 以上的 GPU 或 64 GB 以上的 Mac |
|---|---|---|---|
| 从本地笔记草拟状态报告 | Ternary Bonsai 2 27B | 🏆 Muse Glimmer 1.5 | Qwen4-35B-A3B |
| 大批量初筛与分类 | LFM2.5-8B-A1B | Inkling 2 Mini | Qwen4-35B-A3B |
| 智能体与工具调用自动化（Jira、Confluence、GitHub） | 24 GB 以下不推荐 | Muse Glimmer 1.5 或 GLM-4.7-Flash | Qwen4-35B-A3B |
| 超长输入（一整个 wiki 空间、一个季度的转录文本） | 24 GB 以下不推荐 | Qwen3.8-27B | Qwen4-35B-A3B；128 GB 时用 Nemotron 3.5 Super VL 做 1M Token 的多模态处理 |
| 会议纪要与转录 | Cohere Transcribe 2（8 GB）+ Meetily | VibeVoice-ASR（24 GB，说话人与文本同时输出） | VibeVoice-ASR，速度更快 |
| 转录与字幕（SRT） | Cohere Transcribe 2 Nano（4 GB） | Cohere Transcribe 2 + pyannote | VibeVoice-ASR |
| 阅读 PDF 与扫描件 | PaddleOCR-VL-1.8（4 GB） | PaddleOCR-VL-1.8 | PaddleOCR-VL-1.8 |
| 必须留在设备上的机密数据 | Gemma 4 E4B 或 LFM2.5-8B-A1B | Inkling 2 Mini | Qwen4-35B-A3B |

- 韩语录音：Whisper large-v3 在韩语排行榜上排名第一（[B9](#-b9-语音转文字与字幕)）；Cohere 尚未在该榜单上测试。
- 数字版 PDF 和 Office 文件：[Docling](https://github.com/docling-project/docling)（运行 [Granite Docling V2](https://huggingface.co/ibm-granite/granite-docling-v2-2b) 的工具）仅靠首次使用时下载的小型版面与表格模型，每页只需几秒即可复制文本层（[B12](#-b12-本地阅读-pdf快速隐私)）。
- 最难的综合工作（多来源项目群审查、战略备忘录、长时间智能体运行）：不建议本地处理，本地模型得分远低于 A 部分的选择（[B13](#-b13-排行榜按任务划分的本地模型排名)）。
- 分数来自下方各节的公开基准测试（📅 核实于 12/15/26）；每月都会变化，请用自己的文件测试。

## 🧰 B8. 本地模型目录

**如何阅读这些表格**

- **下载大小** = 模型文件在磁盘上的大小。
- **内存** = 运行所需的内存。整个文件会被加载，再加上处理你文本所需的工作内存，所以内存需求通常大于磁盘占用（Qwen4-35B-A3B 的文件为 36 GB，需要 48 GB GPU 或 64 GB Mac）。Mac 使用统一内存；拥有同等内存的 GPU 速度最快。
- **硬件支持与速度：** 见[上方表格](#-b2-各硬件的速度)。
- **基准测试：** ⬆️ 越高越好，⬇️ 越低越好。🏆 标记我们在某个排名中的推荐。

选择能装进你内存的最靠前一行。下载大小 = Ollama 默认 4-bit 下载。内存需求 = 下载大小加上上下文空间，向上取整到常见内存规格。

| # | 模型 | 最适合 | 发布日期 | 下载大小 | 内存需求 |
|---|---|---|---|---|---|
| 1 | 🏆 [Qwen4-35B-A3B (Alibaba)](https://huggingface.co/Qwen/Qwen4-35B-A3B)<br>[Ollama `qwen4`](https://ollama.com/library/qwen4) | 适合总结与草拟的快速本地全能模型，这一规模中 BenchLM 得分最高；支持文本、图片、视频输入 | 12/4/26 · Apache 2.0 | **36 GB** | **48 GB**<br>64 GB Mac |
| 1b | 🏆 [Muse Glimmer 1.5 (Meta)](https://research.meta.ai/blog/muse-glimmer-1-5)<br>[Ollama `muse-glimmer-1.5`](https://ollama.com/library/muse-glimmer-1.5) | 24 GB GPU 或 32 GB Mac；稠密 30B 模型，**1M Token** 上下文，支持文本/图片/视频输入，在编码和智能体基准测试中为同规模最佳（DeepSWE、Terminal-Bench 领先 Qwen4-35B-A3B） | 12/18/26 · Apache 2.0 | **约 19 GB**（INT4/NVFP4） | **24 GB GPU**<br>32 GB Mac（4-bit KV 缓存） |
| 2 | [Inkling 2 Mini (Thinking Machines)](https://huggingface.co/thinkingmachines/Inkling-2-Mini)<br>[Ollama `inkling-2-mini`](https://ollama.com/library/inkling-2-mini) | 32 GB Mac 或单张 24 GB GPU；26.4B 混合专家模型，激活参数约 3.4B，因此速度快 | 11/20/26 · Apache 2.0 | **19 GB** | **32 GB**<br>24 GB GPU |
| 3 | [Ternary Bonsai 2 27B (Prism ML)](https://prismml.com/news/bonsai-2-27b)<br>[Ollama `bonsai-2:27b`](https://ollama.com/library/bonsai-2) | 16 GB 笔记本；27B 模型在磁盘上压缩至每权重约 2.5 bit；支持文本和图片输入 | 9/17/26 · Apache 2.0 | **8.3 GB** | **16 GB**<br>12 GB GPU |
| 4 | [LFM2.5-8B-A1B (Liquid AI)](https://huggingface.co/LiquidAI/LFM2.5-8B-A1B)<br>`ollama pull lfm2.5:8b` | 8 GB GPU；混合专家模型，激活参数 1.5B，因此速度快；仅文本 | 5/28/26 · LFM 开放许可证（商用有限制） | **5.2 GB** | **8 GB**<br>16 GB Mac |
| 5 | [Qwen3.8-27B (Alibaba)](https://huggingface.co/Qwen/Qwen3.8-27B)<br>[Ollama `qwen3.8:27b`](https://ollama.com/library/qwen3.8) | 24 到 32 GB 档位的智能体工作；稠密视觉语言模型，带专用工具调用解析器，函数调用和 JSON 输出可靠；支持文本、图片、视频输入 | 8/14/26 · Apache 2.0 | **18 GB** | **24 GB**<br>32 GB Mac |
| 6 | [GLM-4.7-Flash (Z.ai)](https://huggingface.co/zai-org/GLM-4.7-Flash)<br>[Ollama `glm-4.7-flash`](https://ollama.com/library/glm-4.7-flash) | 24 GB 档位；适合轻量级智能体与工具调用部署的 30B 级模型；MIT 许可证 | 1/19/26 · MIT | **19 GB** | **24 GB** |
| 7 | [Gemma 4 12B (Google)](https://huggingface.co/google/gemma-4-12B-it) | 12 到 16 GB 档位；原生读取会议音频、幻灯片和截图（无需单独转录步骤），还支持工具调用 | 6/3/26 · Apache 2.0 | **6.7 GB** | **12 GB**<br>16 GB Mac |
| 8 | [Gemma 4 E4B (Google)](https://huggingface.co/google/gemma-4-E4B) | 最小的笔记本选择，单模型支持文本、图片和音频输入，完整支持 128K 上下文 | 4/2/26 · Apache 2.0 | **4.5 GB** | **8 GB** |
| 9 | [Nemotron 3.5 Super VL (NVIDIA)](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16)<br>[GGUF 构建](https://huggingface.co/unsloth/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-GGUF) | 仅限工作站；一次 1M Token 处理即可读取文本、图片、PDF 和短视频，适合整个项目或整季度的档案 | 10/15/26 · OpenMDW-1.1 | **86.9 GB** | **128 GB**<br>1-bit 时为 64 GB |
| 10 | [Nemotron 3.5 Decision 8B (NVIDIA)](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) | 不用于撰写：进行路由与分类（是否调用工具、工单分诊、文档判定）；在 Artificial Analysis Decision Index v2.1 上得分 **66**，128K 上下文 | 12/15/26 · OpenMDW 1.1 | **7.1 GB**（NVFP4） | **16 GB**<br>Blackwell GPU；BF16 构建需 Ampere 及以上架构 |
| 11 | [Mistral 5 Nano (Mistral AI，与 NVIDIA 合作)](https://mistral.ai/news/mistral-5/)<br>[Hugging Face](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | 单张数据中心 GPU 档位，非消费级显卡：95B 混合专家模型，激活参数 7B；根据 Mistral 自身测试，在恶意任务和网络防御任务上的拒答率为业内最高，如果你的审查内容涉及攻击或防御，请先自行测试；预览版，侧重智能体式编程与知识工作 | 12/17/26 · Mistral Ecosystem Open-Weight 5（修改版 MIT，营收低于 10 亿美元免费） | **约 63 GB**（MXFP4） | **80 GB 以上**<br>1 张 NVIDIA H100/H200 |

- 各芯片的构建版本：[Mac](#-b3-macapple-silicon) · [AMD](#-b4-amdryzen-ai-maxradeon) · [NVIDIA](#-b5-nvidiageforce-rtxdgx-spark)。
- 何时使用本地模型：机密的转录文本或文档、离线工作、每 Token 零成本。预期在复杂综合任务上的质量远低于前沿云端模型。
- 提示：以 `cloud` 结尾的 Ollama 标签运行在 Ollama 的服务器上，而非本地。

**🏟️ 按内存大小排名**（[BenchLM 最佳 Ollama 模型](https://benchlm.ai/best/ollama-models)，⬆️ 越高越好） · 📅 核实于 12/15/26

| 你拥有的内存 | 排名靠前的本地模型（BenchLM 得分） |
|---|---|
| 48 GB GPU 或 64 GB Mac | 🏆 Qwen4-35B-A3B 57.7 · Nemotron 3.5 Bolt 43.2 · Qwen3.6-35B-A3B 37.7 |
| 24 GB GPU 或 32 GB Mac | 🏆 Inkling 2 Mini 56 · Qwen3.8-27B 53.6 · Muse Glimmer 1.0 45.2（1.5 尚未重新评分，见下文） |
| 12 GB GPU 或 16 GB Mac | 🏆 Ternary Bonsai 2 27B 45.7 · Phi-4 42.2 · Gemma 4 12B 27.3 |
| 8 GB GPU | 🏆 LFM2.5-8B-A1B 35.8 · Ornith-1.5-9B 35.5 · Gemma 4 E2B 33.9 · Gemma 4 E4B 33.8 |

**我们所选模型的其他公开分数**

| 模型 | [Artificial Analysis](https://artificialanalysis.ai/models/open-source) ⬆️ | [LMArena Text](https://lmarena.ai/leaderboard/text) ⬆️ |
|---|---|---|
| 🏆 Muse Glimmer 1.5 | **31.0**（[modelgrep](https://modelgrep.com/best-models-for/ollama)，其 Ollama 最佳模型榜首，📅 12/19/26），高于 4 个月前首版 Muse Glimmer 的 6 | 尚未上榜 |
| Qwen4-35B-A3B | 24.7（能装进 64 GB 的模型中得分最高，如今在 24 GB 的 Muse Glimmer 1.5 面前屈居第二） | 尚未上榜 |
| Inkling 2 Mini | 20.1 | 1,367（第 210 名） |
| Ternary Bonsai 2 27B、LFM2.5-8B-A1B | 尚未评分 | 尚未上榜 |

- Muse Glimmer 1.5（[Meta 的发布文章](https://research.meta.ai/blog/muse-glimmer-1-5) · 📅 12/18/26）在 4-bit 下可装进单张 24 GB 消费级 GPU 或 32 GB Mac，在 Artificial Analysis Intelligence Index 上的得分却高于 48 GB 档的 Qwen4-35B-A3B；它是稠密模型而非混合专家模型，因此预计 tokens/s 低于参数量相近、激活参数仅 3B 的 Qwen4-35B-A3B。
- 更新版 Ternary Bonsai 2.5 27B（11/24/26，[Hugging Face](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)）尚未评分；运行方式：`ollama run hf.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF:Q2_0`。
- 📅 Artificial Analysis 核实于 12/21/26（Index v5.1）；LMArena 快照 11/22/26。对比 [A4 到 A6](#-a4-anthropic-claudeclaude-code)：最好的云端模型得分在 54 到 65 之间。

## 🎤 B9. 语音转文字与字幕

下载大小 = 16-bit 模型权重。内存需求 = 下载大小加约 2 GB，向上取整到常见规格（经验法则）；量化构建所需更少。

| # | 模型 | 最适合 | 发布日期 | 下载大小 | 内存需求 |
|---|---|---|---|---|---|
| 1 | 🏆 [Cohere Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | 字幕和转录；在此处列出的模型中，英语短录音和长录音的转录准确度均为最高；支持 14 种语言含韩语；10 毫秒级单词时间戳；无说话人标签（可配合 pyannote，[B10](#-b10-说话人识别说话人分离)） | 12/7/26 · Apache 2.0 · 2B | **4.3 GB** | **8 GB** |
| 1b | Cohere Transcribe 2 Nano | 同上，适用于笔记本 | 12/7/26 · 450M | **0.9 GB** | **4 GB** |
| 2 | 🏆 [Microsoft VibeVoice-ASR](https://huggingface.co/microsoft/VibeVoice-ASR) | 会议场景：一次最长处理 60 分钟，输出说话人、时间戳和文本；支持自定义热词；50 多种语言含韩语 | 1/21/26 · MIT · 9B | **17 GB** | **24 GB** |
| 3 | [OpenAI Whisper large-v3](https://huggingface.co/openai/whisper-large-v3) | 韩语录音：尽管发布于 2023 年，仍在下方韩语排行榜上排名第一；支持 99 种语言。运行时：[whisper.cpp](https://github.com/ggml-org/whisper.cpp)、[WhisperX](https://github.com/m-bain/whisperx)（说话人标签、SRT/VTT） | Apache 2.0 · 1.55B | **3.1 GB** | **8 GB** |
| 4 | [Mistral Voxtral Mini 4B Realtime](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) | 仅限实时字幕（延迟低于 500 毫秒）；准确度低于以上三个；支持 13 种语言含韩语 | 2/4/26 · Apache 2.0 | **8.9 GB** | **16 GB** |

**优化构建**（[硬件矩阵](#-b2-各硬件的速度)）
- Cohere Transcribe 2：Apple [MLX 构建](https://huggingface.co/mlx-community/cohere-transcribe-2.0-8bit)（在 M5 Pro 上测试）、[Vein](https://github.com/AidenGeunGeun/Vein) 应用（在 M5 Pro 上测试，速度是 mlx-audio 的 3 到 4 倍；不生成 SRT 文件）、[Core ML](https://huggingface.co/FluidInference/cohere-transcribe-2.0-coreml)、[llama.cpp Metal](https://huggingface.co/ggml-org/cohere-transcribe-2.0-GGUF)；CPU [transcribe.cpp GGUF](https://huggingface.co/handy-computer/cohere-transcribe-2.0-gguf)、[ONNX](https://huggingface.co/onnx-community/cohere-transcribe-2.0-ONNX)；AMD GPU 通过 [GGUF 构建](https://huggingface.co/ggml-org/cohere-transcribe-2.0-GGUF) 在 llama.cpp Vulkan 上运行（已测试）；NVIDIA vLLM 和 transformers。
- VibeVoice-ASR：NVIDIA transformers；Apple mlx-audio（已测试）；CPU 太慢不实用（AMD Ryzen AI Max+ 395 上低于 0.11x 实时速度）。
- Whisper large-v3：Apple [MLX 构建](https://huggingface.co/mlx-community/whisper-large-v3-mlx)、whisper.cpp（Metal、Core ML）；AMD whisper.cpp（Vulkan 已测试、ROCm）、vLLM ROCm；NVIDIA whisper.cpp、vLLM。
- Voxtral Mini 4B Realtime：Apple MLX（4-bit 和 16-bit，已测试）；NVIDIA vLLM。无 AMD 构建：官方仅支持 vLLM，llama.cpp 尚不支持。

**字幕应用（无需编程）**

| 应用 | 平台 | 备注 |
|---|---|---|
| [Subtitle Edit](https://subtitleedit.github.io/subtitleedit/features/speech-to-text.html) · 📄 持续更新文档 | Windows、macOS、Linux | 免费；支持 Whisper、Cohere 等 |
| [MacWhisper](https://goodsnooze.gumroad.com/l/macwhisper) · 📄 持续更新文档 | Mac | 支持 Whisper 及其他模型；内置说话人识别 |
| [Buzz](https://github.com/chidiwilliams/buzz) · 📄 持续更新文档 | Windows、macOS、Linux | 免费开源；支持说话人识别；可导出 TXT、SRT、VTT |

**🏟️ 英语：[Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)**（Hugging Face，独立；平均词错误率，⬇️ 越低越好） · 📅 核实于 12/15/26

| 模型 | 词错误率 ⬇️ | 总排名 |
|---|---|---|
| 🏆 Cohere Transcribe 2 | 4.97% | 第 5 名（最佳开放模型；第 1 名为 yoob-asr-pro-v1，4.47%） |
| ishiki-asr-1.0 | 5.02% | 次佳开放模型 |
| 🏆 Cohere Transcribe 2 Nano | 5.77% | 第 21 名 |
| Whisper large-v3 | 8.24% | 第 67 名 |
| 🏆 VibeVoice-ASR | 9.54% | 第 77 名 |
| Voxtral Mini 4B Realtime | 9.72% | 第 78 名 |

- 长篇赛道（财报电话会议、长对话）：Cohere Transcribe 2 9.0%（第 3 名）；Whisper large-v3 13.1%（第 18 名）。

**🏟️ 韩语：[OpenKoASR](https://gt-kim.github.io/open-korean-automatic-speech-recognition/)**（独立；字符错误率，⬇️ 越低越好） · 📅 核实于 12/15/26

| 排名 | 模型 | 字符错误率 ⬇️ |
|---|---|---|
| 1 | 🏆 Whisper large-v3 | 15.03% |
| 2 | Whisper large-v3 turbo | 15.84% |
| 3 | Qwen3-ASR 1.7B | 16.81% |
| 4 | Qwen3-ASR 0.6B | 19.77% |
| 5 | Whisper medium | 23.39% |

- Cohere Transcribe 2、VibeVoice-ASR 和 Voxtral 尚未在该榜单测试；请用自己的录音测试。

## 👥 B10. 说话人识别（说话人分离）

大多数语音模型只写文字，不区分说话人。

| # | 模型 | 最适合 | 要求 | 内存需求 |
|---|---|---|---|---|
| 1 | 🏆 VibeVoice-ASR（[B9](#-b9-语音转文字与字幕)） | 一次处理最长 60 分钟，同时输出说话人、时间戳和文本 | 24 GB GPU 或 32 GB Mac | **24 GB** |
| 2 | 🏆 [pyannote community-1](https://huggingface.co/pyannote/speaker-diarization-community-1) · 📄 持续更新文档 | 为 Cohere 或 Whisper 的输出添加说话人标签；标准开放流程（被 WhisperX 使用）；无说话人数量上限 | CC-BY-4.0 · 需免费 Hugging Face 令牌并接受模型条款 · 可在 CPU 上运行 | **4 GB** |

- 硬件（[矩阵](#-b2-各硬件的速度)）：pyannote 可在 NVIDIA（CUDA）和 CPU 上运行；在 Mac 上默认使用 CPU，仅分段步骤有社区 MLX 移植版。
- 提示：做纪要时，先在开头一次性把"说话人 0/1/2"对应到姓名，再让 LLM 用姓名撰写纪要。

下图展示从会议录音到带姓名的会议纪要的两条路径。

```mermaid
flowchart TD
    A["会议录音"] --> Q{"用哪个语音模型？"}
    Q -->|"VibeVoice-ASR"| V["一次得到说话人和文本<br/>（最长 60 分钟）"]
    Q -->|"Cohere 或 Whisper"| T["转录文本"]
    T --> P["用 pyannote<br/>添加说话人标签"]
    V --> N["一次性把说话人 0、1、2<br/>对应到姓名"]
    P --> N
    N --> M["LLM 用姓名<br/>撰写纪要"]
```

**🏟️ 说话人分离错误率**（[pyannote community-1 模型卡](https://huggingface.co/pyannote/speaker-diarization-community-1)，公开数据集上的已发布分数，⬇️ 越低越好） · 📅 核实于 12/15/26

| 数据集 | 🏆 community-1（免费） | precision-2（付费 API） | 3.1（上一代免费版） |
|---|---|---|---|
| AMI 会议，耳机麦克风 | 17.0% | 12.9% | 18.8% |
| DIHARD 3 | 20.2% | 14.7% | 21.4% |
| VoxConverse | 11.2% | 8.5% | 11.2% |

- VibeVoice-ASR 没有公开的说话人错误率分数。

## 📝 B11. 会议纪要与记录

| 工具 | 作用 |
|---|---|
| [Recap in Microsoft Teams](https://support.microsoft.com/en-us/teams/meetings/recap-in-microsoft-teams) · 📄 持续更新文档 | 需要 Teams Premium 或 Microsoft 365 Copilot 许可证的智能回顾；总结、后续任务。自 2026 年 10 月下旬起，针对限制数据保留的合规策略，可在不保留转录文本或会议录制内容的情况下生成 AI 回顾 |
| [Google Meet: Take notes for me](https://support.google.com/meet/answer/14754931) · 📄 持续更新文档 | Gemini 将笔记写入 Google Doc |
| [Zoom: Meeting summary with AI](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0058013) · 📄 持续更新文档 | 内置于 Zoom Workplace；提供站会、一对一、项目更新纪要模板；独立的 Zoom AI 参会者也可加入 Teams 和 Meet 通话 |
| [Meetily](https://github.com/Zackriya-Solutions/meetily) · 📄 持续更新文档 | 开源（MIT）笔记工具：面向 Windows 和 macOS（Apple Silicon）的原生打包应用，Linux 通过一行安装脚本安装；端侧 Whisper 或 NVIDIA Parakeet，通过本地 Ollama 模型总结（内存见 [B8](#-b8-本地模型目录) 和 [B9](#-b9-语音转文字与字幕)） |

- 务必告知参会者 AI 笔记功能已开启；向任何云端模型发送转录前，先核查公司政策。
- 目前没有标准公开基准测试为会议回顾质量评分；转录步骤见 [B9](#-b9-语音转文字与字幕)。

## 📄 B12. 本地阅读 PDF（快速、隐私）

下载大小 = 模型文件大小。内存需求 = 下载大小加约 2 GB 工作空间，向上取整到常见规格（经验法则）。

| # | 模型或工具 | 最适合 | 发布日期 | 下载大小 | 内存需求 |
|---|---|---|---|---|---|
| 1 | 🏆 [PaddleOCR-VL-1.8 (Baidu)](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) | 扫描件、照片、复杂表格；在独立的 OmniDocBench 排行榜排名第一 | 12/3/26 · Apache 2.0 · 0.9B | **1.9 GB** | **4 GB** |
| 2 | [Granite Docling V2 (IBM)](https://huggingface.co/ibm-granite/granite-docling-v2-2b)，运行于 [Docling](https://github.com/docling-project/docling) 内 | IBM 最新的文档模型；一个工具处理扫描件、数字版 PDF 和 Office 文件（DOCX、PPTX、XLSX）。扫描件：`docling --pipeline vlm --vlm-model granite_docling_v2_2b file.pdf`。数字版 PDF：直接 `docling file.pdf` 每页几秒即可复制文本层。另有适合小型机器的 500M 版本 | 11/30/26 · Apache 2.0 · 2B | **5.4 GB** | **8 GB** |
| 3 | 通过 Ollama 使用 Qwen4 或 Bonsai 2 视觉模型（[B8](#-b8-本地模型目录)），或 Gemini 4 / Claude | 针对 PDF 或幻灯片提问，而不仅是提取内容 | | | |

**优化构建**（[硬件矩阵](#-b2-各硬件的速度)）
- PaddleOCR-VL-1.8：NVIDIA 官方 vLLM Docker 镜像；AMD GPU：[官方 GGUF](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8-GGUF) 在 llama.cpp Vulkan 上运行阅读步骤；Apple [社区 MLX 6-bit](https://huggingface.co/mlx-community/PaddleOCR-VL-1.8-6bit)；CPU paddleocr（每页数分钟）。
- Granite Docling V2：Apple [官方 MLX 构建](https://huggingface.co/ibm-granite/granite-docling-v2-2b-mlx)；NVIDIA transformers（CUDA）；CPU transformers（每页数分钟）；Docling 本身也使用 NVIDIA CUDA、Apple MLX 和 Intel XPU，不支持 AMD GPU。

**🏟️ [OmniDocBench v1.6 排行榜](https://github.com/opendatalab/OmniDocBench)**（OpenDataLab，独立；总分，⬆️ 越高越好） · 📅 核实于 12/14/26

| 模型 | 总分 ⬆️ | 来源 |
|---|---|---|
| 🏆 PaddleOCR-VL-1.8 | 97.43（43 个模型中第 1 名，12/7/26 加入） | 独立排行榜 |
| Granite Docling V2 2B | 95.6 | IBM 自己在[模型卡](https://huggingface.co/ibm-granite/granite-docling-v2-2b)中的表格（同一表格显示 MinerU 为 97.2）；尚未上排行榜 |

**🧪 我们的测试：来自 [OmniDocBench](https://github.com/opendatalab/OmniDocBench) 的 60 页扫描件**（文本和阅读顺序用官方 OmniDocBench 评分器评分，表格用 TEDS） · 📅 12/13/26

| 模型 | 文本错误 ⬇️ | 阅读顺序错误 ⬇️ | 表格准确率 ⬆️ |
|---|---|---|---|
| 🏆 PaddleOCR-VL-1.8 | **0.035** | **0.131** | **94.4%** |
| Granite Docling V2 2B | 0.047 | 0.149 | 84.9% |

- PaddleOCR-VL-1.8 在每一项指标上都胜出，与排行榜一致；Granite Docling V2 在文本上接近，但表格较弱。
- 60 页英文文档，涵盖 7 种文档类型（书籍、教科书、试卷、杂志、报纸、科学论文、幻灯片），其中 24 页含表格，共 30 张表格；全精度模型；公式未计分。

**我们自己的测试**（PaddleOCR-VL-1.8 对比 Docling 和 Granite Docling V2 2B，我们自己运行，非照搬厂商数据） · 📅 12/13/26
- 页面：来自公开 [OmniDocBench 数据集](https://huggingface.co/datasets/opendatalab/OmniDocBench)（Hugging Face；[论文](https://arxiv.org/abs/2412.07626)、[评测代码](https://github.com/opendatalab/OmniDocBench)）的 60 页分层抽样，涵盖书籍、教科书、试卷、杂志、报纸、科学论文和幻灯片。
- 方法：相同的 60 张页面图片输入三款工具，仅用 CPU（该机器无 GPU），用 OmniDocBench 自带的真值和官方评测器对文本和阅读顺序评分（Edit_dist，越低越好）；表格结构使用我们自己的 TEDS 评分器，因为官方表格指标只解析 HTML 或 LaTeX 表格，而这三款工具都输出 Markdown 表格。

| 系统 | 文本（Edit_dist ⬇️） | 阅读顺序（Edit_dist ⬇️） | 表格（TEDS ⬆️） | 秒/页，CPU |
|---|---|---|---|---|
| 🏆 PaddleOCR-VL-1.8 | 0.035 | 0.131 | 0.944 | 958 |
| Granite Docling V2 2B | 0.047 | 0.149 | 0.849 | 366 |
| Docling（默认流程，OCR 开启） | 0.130 | 0.350 | 0.788 | 11 |

- **结论：不，对于扫描件而言 Docling 并不比 PaddleOCR-VL-1.8 更好。** 在这些扫描和拍摄页面上，PaddleOCR-VL-1.8 在每项指标上都是三者中最准确的，与上方独立排行榜一致；Granite Docling V2 位居第二。Docling 在此得分最低，因为面对扫描或拍摄页面时，它必须运行自己的 OCR 步骤，而不能直接复制文本层，而复制文本层才是它真正的强项。不过它的速度仍然遥遥领先：每页 11 秒，而 PaddleOCR-VL-1.8 需要 958 秒。对于带有真实文本层的原生数字版 PDF、DOCX、PPTX 和 XLSX，Docling 完全跳过 OCR，速度和准确率都会提升；本测试未涵盖这种情况。
- 注意事项：本机仅有 CPU，若用 GPU 三者的秒/页都会缩短，速度排名也可能改变；仅测试了 OmniDocBench 1,651 页中的 60 页，而非完整数据集；表格分数是我们自己的 TEDS 评分器，而非基准测试官方的评分器（见上方方法）。

## 📊 B13. 排行榜：按任务划分的本地模型排名

按任务对开放权重（本地）模型排名的公开网站。挑选或更换模型前先查看这些榜单。

| 任务 | 排行榜 | 排名内容 | 更新 |
|---|---|---|---|
| 综合 | [Artificial Analysis，开放权重模型](https://artificialanalysis.ai/models/open-source) | 仅限开放权重模型的智能指数；还有一个编码智能体指数 | 📄 持续更新文档 |
| 综合 | [LMArena Text，开放许可证筛选](https://arena.ai/leaderboard/chat/text?license=open-source) | 人工在两个匿名答案间投票（Elo） | 📄 持续更新文档 |
| 你的硬件 | [BenchLM：最佳 Ollama 模型](https://benchlm.ai/best/ollama-models) | 按内存档位划分的 Ollama 模型，附拉取命令和下载大小 | 📅 12/13/26 |
| 你的硬件 | [BenchLM：LLM 显存计算器](https://benchlm.ai/tools/llm-vram-calculator) | 根据参数量和量化方式计算最低内存需求 | 📄 持续更新文档 |
| 你的硬件 | [modelgrep：Ollama 最佳模型](https://modelgrep.com/best-models-for/ollama) | 适合 64 GB 机器在 4-bit 下运行的开放模型的 Artificial Analysis 分数 | 📅 12/19/26 |
| 你的硬件 | [LLM Explorer](https://llm-explorer.com/) | 70,000 多个开放模型，可按"适合 4 GB / 8 GB"、量化方式、上下文和许可证筛选 | 📄 持续更新文档 |
| 你的硬件 | [Ollama 库](https://ollama.com/search) | 按下载大小筛选、按最新排序；反映受欢迎程度，非质量 | 📄 持续更新文档 |
| 写作 | [EQ-Bench Longform Creative Writing](https://eqbench.com/creative_writing_longform.html) | 由 LLM 评判的规划式多章节写作；涵盖开放和闭源模型 | 📅 12/8/26 |
| 写作 | [EQ-Bench Creative Writing v3](https://eqbench.com/creative_writing.html) | 同一网站的较短篇幅作品 | 📄 持续更新文档 |
| 长上下文 | [Fiction.LiveBench（Epoch AI 版）](https://epoch.ai/benchmarks/fictionlivebench) | 在长度逐步增加的长篇故事上进行理解测验 | 📄 持续更新文档 |
| 长上下文 | [RULER (llm-stats)](https://llm-stats.com/benchmarks/ruler) | 合成的长上下文检索任务 | 📄 持续更新文档 |
| 编码 | [SWE-bench](https://www.swebench.com/) | 真实的 GitHub issue，执行验证；可筛选开放权重模型 | 📄 持续更新文档 |
| 编码 | [LiveBench](https://livebench.ai/) | 抗污染任务，编码类别（自 11/6/26 起为 v2.0） | 📄 持续更新文档 |
| 工具使用与智能体 | [Berkeley Function Calling Leaderboard (BFCL) V4](https://gorilla.cs.berkeley.edu/leaderboard.html) | 工具调用、网络搜索和记忆任务 | 📅 4/12/26 |
| 视觉 | [LMArena Vision](https://huggingface.co/spaces/lmarena-ai/arena-leaderboard) | 针对图像问题的人工投票；可筛选开放许可证 | 📄 持续更新文档 |
| 视觉 | [OpenCompass 多模态排行榜](https://rank.opencompass.org.cn/leaderboard-multimodal) | 8 项视觉基准测试（含 OCRBench）的平均分；逐行标注许可证 | 📅 9/3/26 |
| OCR 与 PDF 解析 | [OmniDocBench](https://github.com/opendatalab/OmniDocBench) | 端到端文档解析（文本、表格、公式、阅读顺序） | 📅 12/7/26 |
| 语音转文字 | [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) | 词错误率和速度；英语、多语言、长篇 | 📅 12/12/26 |
| 语音转文字 | [OpenKoASR](https://gt-kim.github.io/open-korean-automatic-speech-recognition/) | 韩语语音，字符错误率和延迟 | 📄 持续更新文档 |
| 说话人识别 | [pyannoteAI 基准](https://www.pyannote.ai/benchmark) | 开放与商业系统的说话人分离错误率（由厂商运营，其自身数字需谨慎看待） | 📄 持续更新文档 |
| 韩语 | [BenchLM 韩语 LLM 排行榜](https://benchlm.ai/leaderboards/korean-llm) | KMMLU、KMMLU-Pro、CLIcK；混合了开放和闭源模型，请逐一核查许可证 | 📅 12/13/26 |
| 嵌入（搜索你的文档） | [MTEB 排行榜](https://huggingface.co/spaces/mteb/leaderboard) | 检索和嵌入任务，可筛选开放权重模型 | 📄 持续更新文档 |

## 🔀 C 部分：混合，云端与本地协同

同时运行云端和本地，而不是二选一，是一种实用的模式：本地处理任何敏感或大批量内容，云端只接收非敏感材料：浓缩的摘要、脱敏后的摘录，或需要深度推理的小型公开输入。

```mermaid
flowchart TD
    A[会议音频、内部文档、大量工单] --> R{路由器：敏感度、<br>规模、难度}
    R -- "敏感或大批量" --> L[本地模型：转录、<br>脱敏、总结、分类]
    R -- "小规模、公开、高难度推理" --> C[云端前沿模型：推理、<br>规划、高管初稿]
    L -- "浓缩的非敏感摘要" --> C
    L -- "日常输出，无需云端" --> O[结果返回给用户]
    C --> O
```

| PM 任务 | 混合拆分（本地步骤 -> 云端步骤） |
|---|---|
| 会议纪要 | VibeVoice-ASR 或 Cohere Transcribe 2 + pyannote 在本地转录并标注说话人 -> Claude Sonnet 5.6 起草纪要和待办事项 |
| 周度状态报告 | Qwen4-35B-A3B 在本地提取并总结 Jira、Confluence 和邮件原始文本 -> Claude Opus 5.6 将浓缩后的摘要综合成最终报告 |
| RFP 或合同审查 | PaddleOCR-VL-1.8 或 Granite Docling V2 在本地提取并脱敏文档 -> Gemini 4 Neon 分析脱敏后的文本，标出潜在风险和合规问题 |
| 工单初筛 | Inkling 2 Mini 在本地对大批量工单分类打标 -> 仅将升级、含糊的工单发给 GPT-6.2 Sol 生成可供人工阅读的说明 |
| 风险与 RAID 审查 | 本地模型从私有项目文件起草初版风险清单 -> Claude Fable 5.2 对照项目群目标进行压力测试和优先级排序 |
| 高管摘要 | 本地模型将冗长的内部讨论串浓缩为要点事实 -> Claude Sonnet 5.6 或 Gemini 4 Neon 撰写打磨后的高管版本 |
| Jira、Confluence、GitHub 自动化 | 本地模型在本地预筛选和分类工单或页面 -> Claude Opus 5.6（Claude Code）执行智能体式编辑和 PR |

| 工具 | 作用 |
|---|---|
| [LiteLLM](https://docs.litellm.ai/) · 📄 持续更新文档 | 开源代理和网关，可将本地（Ollama、vLLM）和云端模型 API 都置于同一个兼容 OpenAI 的端点之后，支持路由和回退规则 |
| [OpenRouter](https://openrouter.ai/) · 📄 持续更新文档 | 面向众多云端厂商的托管路由器；当某个厂商宕机或不可用时，可作为 LiteLLM 之后的云端回退层 |
| [Ollama Cloud](https://docs.ollama.com/cloud) · 📄 持续更新文档 | 与本地模型相同的 `ollama run` 工作流程，当本地硬件不够用时可选用云端档位运行更大模型 |
| [LM Studio](https://lmstudio.ai/) · 📄 持续更新文档 | 带兼容 OpenAI 端点的本地模型服务器；把 Claude Code、Codex 或任何云端风格客户端指向它即可实现本地优先调用 |
| [A LiteLLM gateway for the homelab: one endpoint, many models, hard cost caps](https://blog.zolty.systems/posts/2026-06-12-litellm-gateway-homelab/)（zolty.systems） · 📅 6/12/26 | 实战混合方案：本地 Ollama 模型做批量分类，前沿模型通过 OpenRouter 做真正的推理，统一一个兼容 OpenAI 的端点<br>按密钥设定预算和每日花费提醒，防止成本失控；网关开销约 **50 毫秒** |

⬅ [07 公司实践](07-how-tech-companies-use-ai.md) · [返回目录](README.md) · [09 学习](09-learn-videos-and-courses.md) ➡
