# 🚀 从这里开始：AI 时代的项目管理

当 AI 智能体承担越来越多工作时，应该如何管理项目：证据说明了什么、该交接哪些工作、谁仍然负责，以及如何衡量成效。每个数字都链接到其公开来源；各个框架是我们对这些证据的综合解读。

| 变化 | 对你意味着什么 |
|---|---|
| 🧑‍💻 **几乎人人都在用 AI，却很少有人重新设计了工作方式** | 95% 的员工在工作中使用 AI，但只有 35% 的人看到工作流围绕 AI 进行了重新设计（[EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned)）。重新设计正是 PM 的任务。 |
| ⚖️ **收益确实存在，但取决于具体工作** | 在可检验的工作上，产出最高可提升 39%（[Sarkar](https://suproteem.is/assets/files/agents.pdf)）；2025 年初，经验丰富的开发者处理自己的代码时反而慢 19%（[METR](https://metr.org/blog/2026-02-24-uplift-update/)，其较新但证明力较弱的数据则偏向提速）。要挑任务，而不是挑工具。 |
| ✅ **评审和协调成为瓶颈** | 编码智能体的累积效应：代码提交增加 **240%**，版本发布仅增加 **30%**（[NBER](https://www.nber.org/papers/w35275)）。使用智能体的研究人员多启动了 14% 的项目，但提交或公开发布的论文并没有显著增多（[Anthropic 与 MIT](https://www.anthropic.com/research/social-science-rct)）。要管理的是终点，而不是起点。 |
| 🛡️ **缺失的一环是管控** | 99% 的组织曾出现智能体问题或险情；只有 6% 建立了完整的管控链（[EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)）。 |
| ⏱️ **见效最快的是 PM 的日常事务** | Aetna 的 PMO 通过自动化状态报告，每年节省 468 小时（[Asana](https://asana.com/case-study/aetna)）；70% 的 TPM 每周节省 2 小时以上（[TPM 调查](https://michigoetz.substack.com/p/252-tpms-how-they-use-ai)）。 |

## 📑 目录

1. [证据说明了什么](#-1-证据说明了什么)
2. [省下的时间从哪里来](#-2-省下的时间从哪里来)
3. [新的运营模式](#-3-新的运营模式)
4. [该交给 AI 做什么：委派地图](#-4-该交给-ai-做什么委派地图)
5. [内置 AI 的项目生命周期](#-5-内置-ai-的项目生命周期)
6. [示例：每周状态报告流水线](#-6-示例每周状态报告流水线)
7. [智能体执行工作时谁来负责](#-7-智能体执行工作时谁来负责)
8. [成熟度模型](#-8-成熟度模型)
9. [体现真实价值的指标](#-9-体现真实价值的指标)
10. [风险与管控](#-10-风险与管控)
11. [90 天采用计划](#-11-90-天采用计划)

## 📊 1. 证据说明了什么

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-yoy-dark.svg">
  <img alt="斜率图，来自 EY 2026 年 Work Reimagined 调查：工作中使用 AI 的比例从 2024 年的 75% 升至 2026 年的 95%，每日使用比例从 23% 升至 68%" src="images/ai-era-yoy-light.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-gap-dark.svg">
  <img alt="哑铃图：五项 2026 年调查中，使用 AI 的人群或组织比例，与重新设计工作、信任智能体或管控智能体的比例对比；差距在 14 到 93 个百分点之间" src="images/ai-era-gap-light.svg">
</picture>

| 调查 | 一句话说明差距 |
|---|---|
| [Microsoft New Future of Work Report 2026](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/12/New-Future-Of-Work2026.pdf) · 📅 12/16/26 | 代码评审成了新的排队环节：在 Microsoft 的 6 个团队中，PR 首次收到人工评论的中位时间从 **1.21 小时升至 8.65 小时**<br>在 322 位 Microsoft 代码评审者中，**56%** 表示在核实改动是否解决了正确的问题上花费了更多精力 |
| [OpenAI Enterprise Signals](https://openai.com/signals/enterprise-data/) · 📅 12/15/26 | 11 月，智能体式产品产生了企业输出 Token 的 **76%**，高于 5 月的 38%（OpenAI 自有客户数据）<br>前沿企业每位活跃用户产生的输出 Token 是典型企业的 **8.1 倍**，技能（Skill）的常规使用量是其 3 倍 |
| [Anthropic: The 2026 State of AI Agents Report](https://claude.com/resources/guides/the-2026-state-of-ai-agents-report/research-insights-part-i-the-current-landscape) · 📄 持续更新文档 | 对 500 多位美国技术负责人的调查（2025 年底）：**86%** 部署 AI 编码智能体编写生产代码，只有 **42%** 信任智能体在人工监督下主导开发工作 |
| [Gartner AI Governance Survey](https://www.gartner.com/en/newsroom/press-releases/2026-12-14-gartner-survey-finds-only-41-percent-of-organizations-have-a-formal-ai-governance-framework) · 📅 12/14/26 | 对 697 位 AI 负责人的调查（2026 年 7 月至 8 月）：92% 在至少一项业务流程中使用 AI，只有 41% 建立了正式的 AI 治理框架；44% 将合格治理人员短缺列为首要障碍 |
| [KPMG: Realizing AI Value, Governance and Assurance](https://kpmg.com/us/en/media/news/fewer-than-half-of-public-companies-using-ai-agents-have-tested-whether-they-can-stop-them.html) · 📅 12/14/26 | 对营收超过 10 亿美元的美国上市公司中 300 位 AI 决策者的调查：48% 使用智能体式（agentic）或自主 AI；在使用 AI 智能体的受访者中，只有 45% 测试过能否在智能体越界行动时将其叫停，仅三分之一完整记录智能体活动 |
| [EY 2026 Work Reimagined](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned) · 📅 12/9/26 | 95% 使用 AI，35% 见证工作重新设计；58% 认为检查智能体的工作会比自己动手做更费力 |
| [PMI research on project success](https://www.financialcontent.com/article/bizwire-2026-12-9-the-execution-trap-why-on-time-projects-might-still-miss-strategic-goals)（新闻稿）· 📅 12/9/26 | **62%** 的项目专业人员在最近一个项目中使用了 AI，其中 96% 表示决策更快、更好，或两者兼有（自我报告）<br>只有 **15%** 表示自己主导决策；他们在 PMI 的 Net Project Success Score 上平均高出 10 分 |
| [EY Trust in Agentic AI](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth) · 📅 12/3/26 | 99% 曾出现智能体问题或险情，6% 运行完整管控链；做到的组织报告的节省更多 |
| [Menlo Ventures: 2026 State of Enterprise AI](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/) · 📅 11/3/26 | 到 2026 年 9 月，企业 AI 部署支出已扩大到 **1770 亿美元**，高于一年前的 330 亿美元；智能体已超过人类成为主导的 AI 消费者，产生了 OpenRouter 上 **80%** 的 Token |
| [PMI: new agentic AI certifications](https://finance.yahoo.com/technology/ai/articles/ai-fluency-plus-human-judgment-140000418.html) · 📅 10/22/26 | 在 PMI 全球峰会上，PMI 发布了 Foundations: Agentic AI 课程和 Advanced Project Leader 认证，并援引 [SAP LeanIX's Agentic AI Survey 2026](https://news.sap.com/2026/08/agent-sprawl-why-ai-governance-is-now-board-level-issue/) · 📅 8/3/26：98% 的公司已部署或计划部署 AI 智能体，但不到一半能看清自己的智能体清单 |
| [monday.com: The AI Report 2026](https://monday.com/blog/project-management/monday-ai-report-2026/) · 📅 10/21/26 | 对 7 个国家 1,701 位总监和高级经理的调查（Nielsen）：58% 预计 12 个月内管理的智能体将多于管理的人；46% 担心失去对智能体行为的控制 |
| [KPMG Quarterly AI Pulse, Q3 2026](https://kpmg.com/us/en/media/news/q3-ai-pulse-2026.html) · 📅 9/24/26 | 对 314 位美国负责人的调查（企业规模 10 亿美元以上）：62% 正在构建、部署或开发智能体（上一季度为 53%）；采用多智能体系统的组织升至 25%，此前两个季度均为 6%；员工大规模采用率达 44%，一年前为 10% |
| [Tempo AI in Portfolio Management](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report) · 📅 9/9/26 | 47% 使用 AI 工具，33% 委派真正的交付工作；300 位规划负责人中只有 18 位在生产环境中用智能体运行全部七项能力 |
| [McKinsey State of AI 2026](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai) · 📅 8/25/26 | 80% 感觉生产力提升，但只有 37% 将 EBIT 影响归功于 AI，仅 6% 是“AI 高绩效者”；大型企业的智能体规模化比例从 27% 升至 40% |
| [BCG CEO survey](https://www.bcg.com/press/22july2026-ceos-cost-revenue-benefits-ai-struggling-scale) · 📅 7/22/26 | 近 10 位 CEO 中有 9 位看到一定收益，26% 将 AI 嵌入更广泛的转型，14% 为所有计划定义了损益影响 |
| [PMI Pulse of the Profession 2026](https://www.pmi.org/about/press-media/2026/pulse-why-complex-projects-fail-best-practices-are-not-enough-system-thinking) · 📅 5/12/26 | 81% 的项目从业者表示项目更复杂了，37% 表示明显更复杂；善于管理复杂度的团队成功率达 88%，其余只有 14% |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-funnel-dark.svg">
  <img alt="漏斗图，来自 Tempo 2026：300 位规划负责人中 91% 在项目交付中试点或使用 AI，47% 积极使用 AI 工具，33% 将真正的交付工作委派给智能体，6% 在生产环境中运行全部七项 AI 能力" src="images/ai-era-funnel-light.svg">
</picture>

这个漏斗就是 PMO 的待办清单：大多数团队卡在“使用 AI 工具”和“委派真正的交付工作”之间（[Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)）。北美组织在生产环境中使用智能体的比例是西欧组织的两倍（40% 对 21%），软件公司远远领先于建筑和工程行业（47% 对 5%）。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-effect-dark.svg">
  <img alt="发散条形图，列出已测得的 AI 效果：METR 2025 年试验 -19%，METR 2026 年后续试验 +18%（不显著），Anthropic 与 MIT 试验项目启动数 +14%，Cui 等人的研究完成任务数 +26%，Microsoft 命令行智能体早期采用者每位工程师每天合并的 PR 数估计 +24%，Sarkar 的 Cursor 数据合并数 +39%，Atlassian Rovo 工作项启动数 +30%，IDC 节省时间 +46.7%" src="images/ai-era-effect-light.svg">
</picture>

| 如何解读这张图 | 对 PM 的意义 |
|---|---|
| 🔵 **随机对照试验的结果在 -19% 到 +26% 之间**（[METR](https://metr.org/blog/2026-02-24-uplift-update/)、[Anthropic 与 MIT](https://www.anthropic.com/research/social-science-rct)、[Cui 等](https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf)：Microsoft、Accenture 和一家财富 100 强公司共 4,867 名开发者，任务完成率 +26.08%） | 预期收益温和且不均衡；不要把供应商的数字写进排期 |
| 🟢 **可检验的工作收益最大**（[Sarkar](https://suproteem.is/assets/files/agents.pdf)：合并数 +39%，回退（revert）没有增加；工程师较少的公司高达 +50%） | 优先把有快速、客观反馈（测试、清单、数据结构 schema）的工作交给智能体 |
| 🔵 **部署数据结论一致，但有一个前提需要注意**（[Microsoft](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/12/New-Future-Of-Work2026.pdf)：命令行智能体早期采用者每位工程师每天合并的 PR 数估计增加 24%） | 在为智能体席位做预算时，同时为评审能力做预算 |
| 🟠 **供应商和赞助研究报告的收益最大**（[IDC](https://claude.com/resources/articles/understanding-the-business-value-of-claude-code)、[Atlassian](https://www.atlassian.com/blog/rovo/jira-ai-productivity-how-rovo-helps-teams-start-work-30-percent-faster)） | 用它们来选择试点项目，然后再测量自己的基线 |
| 📉 **自我报告会高估效果**（[METR 调查](https://metr.org/blog/2026-05-11-ai-usage-survey/)：主观感受的提速中位数为 3 倍，而感受到的价值仅为 1.4 到 2 倍） | 要跟踪产出指标，而不是“感觉多快” |

### 启动更快，完成更慢

有两项研究不仅跟踪写了多少代码，还跟踪实际交付了什么，它们都发现收益越到下游越小。

```mermaid
flowchart LR
    A["代码提交<br/>+240%"] --> B["项目<br/>+80%"] --> C["版本发布<br/>+30%"]
```

| 研究 | PM 应从中得到什么 |
|---|---|
| [Artificial Intelligence in the Firm: Bottlenecks in Software Production](https://fion.ac/jellyfish.pdf)（Chen 和 Stratton，哈佛大学工作论文）· 📅 12/16/26 | 采用智能体后，发起的 PR 数增加 **35.7%**，但解决的 Jira 问题只增加 **13.7%**（处于显著性边缘）<br>PR 从提交到合并的时间增加 **56.1%**：要为评审阶段配备人手并排定时间 |
| [Writing Code vs. Shipping Code](https://www.nber.org/papers/w35275)（NBER 工作论文，500,000+ 名 GitHub 开发者）· 📅 6/1/26 | 使用自主智能体时，累积效应为：代码提交 **240%**，项目 **80%**，版本发布 **30%**（见上图）<br>作者认为原因在于人的瓶颈：要汇报版本发布，而不是活动量 |

## 🕒 2. 省下的时间从哪里来

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-minutes-dark.svg">
  <img alt="条形图，来自英国 DWP 的 Microsoft 365 Copilot 试验：按任务列出每天节省的分钟数，查找信息 26 分钟、撰写邮件 25 分钟最多，转录或总结会议 9 分钟最少，附 95% 置信区间" src="images/ai-era-minutes-light.svg">
</picture>

| DWP 试验揭示了什么 | 该怎么做 |
|---|---|
| 🔎 **查找和撰写胜过开会** | 搜索（每天 26 分钟）和邮件（25 分钟）节省最多；会议转录节省最少（9 分钟）。先从调研摘要和起草文案做起，而不只是会议机器人。 |
| 🙋 **大多数用户确实感受到了** | 90% 的人说 Copilot 为他们节省了时间；30% 每天节省超过一小时，33% 节省 30 到 60 分钟（[DWP](https://www.gov.uk/government/publications/an-evaluation-of-dwps-microsoft-copilot-365-trial/an-evaluation-of-dwps-microsoft-365-copilot-trial)） |
| ⭐ **质量和士气也随之提升** | 73% 认为工作质量提高，65% 工作满意度上升 |
| 📏 **平均值其实温和** | 在校正了“谁主动选择使用”这一因素后，平均每天节省 19 分钟：效果真实，但本身还谈不上质的飞跃 |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-pm-dark.svg">
  <img alt="条形图，来自对 252 位 TPM 的调查：70% 每周节省 2 小时以上，15% 节省一整天以上，83% 用 AI 做会议纪要，38% 用于跨项目群依赖关系，而希望这样用的人有 57%" src="images/ai-era-pm-light.svg">
</picture>

来源：[State of AI for TPMs，252 位从业者](https://michigoetz.substack.com/p/252-tpms-how-they-use-ai) · 📅 7/29/26。最大的未满足需求是跨项目群依赖关系管理：57% 希望用到，实际使用的只有 38%。


<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-skill-dark.svg">
  <img alt="柱状图，来自 State of AI for TPMs 调查：每周节省 4 小时以上的比例，从入门者的 15% 升至成长期用户的 37%、中级用户的 40%、高级用户的 63%" src="images/ai-era-skill-light.svg">
</picture>

| 技能方面的发现 | 启示 |
|---|---|
| 📈 **回报随技能提升而加速** | 15% 的入门者每周节省 4 小时以上，高级用户中这一比例达 63%；63% 的 TPM 仍自评为入门或成长期水平（[TPM 调查](https://michigoetz.substack.com/p/252-tpms-how-they-use-ai)） |
| 🧱 **障碍在于组织层面** | 集成、公司政策和付费工具权限各自阻碍约 41% 的人；对 AI 的不信任只阻碍 2% |
| 🧾 **存在“核查税”** | 50% 的人提到幻觉问题，45% 花费大量时间修正 AI 输出：要把评审时间纳入每个工作流的预算 |

## 🔄 3. 新的运营模式

PM 的角色从亲自做协调工作，转向设计和治理一个让人与智能体共同完成协调的体系。

```mermaid
flowchart TB
    I["🎯 意图<br/>发起人与 PM 设定目标、范围、约束"]
    O["🧩 编排<br/>PM 设计工作流、提示词、技能、评审关卡"]
    E["⚙️ 执行<br/>智能体起草、更新、跟进、总结<br/>团队负责构建并决定细节"]
    C["🛡️ 管控<br/>评审关卡、审计日志、监控、回滚"]
    D["📈 决策与结果"]
    I --> O --> E --> C --> D
    C -. "问题与险情" .-> O
    D -. "指标" .-> I
```

| 层级 | 由谁负责、做什么 |
|---|---|
| 🎯 **意图** | 只能由人来做。目标、优先级、取舍、预算。组织层面的因素对 AI 影响的驱动力是个人行为的两倍（[Microsoft Work Trend Index](https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization)）。 |
| 🧩 **编排** | PM 的新核心技能：把工作流写成技能或例程，只需写一次；Jamf 15 人的项目群管理团队“技能创建者”比例达 60%（[Jamf](https://claude.com/customers/jamf)）。 |
| ⚙️ **执行** | 智能体通过工具连接器（[MCP 服务器](04-connectors-mcp-and-skills.md)）完成可重复的步骤；人负责判断和关系维护。在全部 4 种测试场景中，一个统一协调者都比“每人配一个智能体”高出 10 到 45 分（[Anthropic](https://alignment.anthropic.com/2026/worse-together/)）：要让智能体共享全局信息，不要按人分孤岛。 |
| 🛡️ **管控** | 按风险分级的评审关卡、审计轨迹，以及可以停止和回滚的手段。主要公开仓库中，被合并的智能体 PR 只有 44% 经过人工评审（[Amplifying](https://amplifying.ai/research/state-of-coding-agents)）。 |

## 🧭 4. 该交给 AI 做什么：委派地图

判断取决于两个问题：能不能快速核查输出，以及出错的代价有多大。AI 在定义清晰、可重复的工作上收益最强，在需要判断力的工作上收益最弱（[Stanford HAI AI Index](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy)）。在 Anthropic 内部 10 月的 AI 研究中，在定义最清晰的工作里，有 **78%** 由 AI 主导或完全执行，而在定义最模糊的工作里只有 **14%**（[Anthropic](https://www.anthropic.com/research/ai-changing-ai-research)）· 📅 12/21/26。委派之前，先把目标清晰地写下来。

```mermaid
quadrantChart
    title 按可检验性和出错代价划分 PM 任务
    x-axis "难以核查" --> "容易核查"
    y-axis "出错代价低" --> "出错代价高"
    quadrant-1 "用评审关卡委派"
    quadrant-2 "人来决定，AI 提供信息"
    quadrant-3 "AI 作为思考伙伴"
    quadrant-4 "自动化并抽查"
    "会议纪要与待办事项": [0.78, 0.24]
    "工单去重与清理": [0.74, 0.1]
    "状态报告草稿": [0.86, 0.56]
    "RAID 日志更新": [0.62, 0.55]
    "面向客户的发布说明": [0.75, 0.75]
    "高管更新": [0.66, 0.68]
    "风险头脑风暴": [0.25, 0.22]
    "方案分析": [0.35, 0.4]
    "优先级取舍": [0.32, 0.6]
    "人员配置决策": [0.18, 0.72]
    "合同与支出": [0.3, 0.85]
```

```mermaid
flowchart LR
    A{"人能在几分钟内<br/>核查输出吗？"} -- 是 --> B{"出错代价是否高昂<br/>或难以撤销？"}
    A -- 否 --> C{"出错代价是否高昂<br/>或难以撤销？"}
    B -- 否 --> Q4["✅ 自动化<br/>每周抽查"]
    B -- 是 --> Q1["🔍 委派<br/>人来审批每项输出"]
    C -- 否 --> Q3["💡 用 AI 来探索<br/>由你来写出结论"]
    C -- 是 --> Q2["🧑‍⚖️ 人来决定<br/>AI 收集事实"]
```

| 象限 | 典型任务及应采用的管控 |
|---|---|
| ✅ **自动化并抽查** | 会议纪要、待办事项、工单去重、摘要。Mercedes-Benz 的智能体清理重复缺陷，为相关人员省回了这项工作 85% 的时间（[Atlassian](https://www.atlassian.com/blog/company-news/rovo-studio-team-26)）。管控：每周抽样审查。 |
| 🔍 **用评审关卡委派** | 状态报告、RAID 更新、发布说明、面向干系人的草稿。管控：每项输出都附带来源证据和指定审批人。 |
| 💡 **AI 作为思考伙伴** | 风险头脑风暴、方案分析、事前验尸（pre-mortem）。管控：结论由你来写；NBER 发现 AI 缩小的差距在撤走 AI 后又部分重新出现（[NBER 34851](https://www.nber.org/papers/w34851)）。 |
| 🧑‍⚖️ **人来决定，AI 提供信息** | 优先级、人员安排、合同、支出。41% 的组织已经让智能体做出或批准重大决策，19% 让其签署合同（[EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)）；问责仍要落在个人身上。 |

## 🔁 5. 内置 AI 的项目生命周期

```mermaid
flowchart TD
    subgraph S1["1 启动"]
      a1["AI：需求受理与分诊，<br/>起草章程"]
      h1["你：批准范围"]
    end
    subgraph S2["2 计划"]
      a2["AI：起草 WBS，<br/>依赖关系图，风险"]
      h2["你：确定基线，权衡取舍"]
    end
    subgraph S3["3 执行"]
      a3["AI：工单整理，<br/>会议待办事项，跟进"]
      h3["你：排除障碍，做决定"]
    end
    subgraph S4["4 监控"]
      a4["AI：状态草稿，<br/>RAID 更新，告警"]
      h4["你：批准，升级"]
    end
    subgraph S5["5 收尾"]
      a5["AI：经验教训<br/>汇总，归档"]
      h5["你：签署确认"]
    end
    S1 --> S2 --> S3 --> S4 --> S5
    S4 -. "重新计划" .-> S2
```

| 阶段 | 真实案例 |
|---|---|
| 1️⃣ **启动** | Aetna 的 Medicaid PMO 用 AI 需求受理与分诊、优先级排序和风险监督取代了 Excel 跟踪表：四个月内投资回报率达 13 倍，人工任务减少 90%（[Asana](https://asana.com/case-study/aetna)） |
| 2️⃣ **计划** | Uber 的 PRD Evaluator 在领导层评审前为产品需求文档打分（[第 07 页](07-how-tech-companies-use-ai.md)） |
| 3️⃣ **执行** | 在一项 45 天的研究中，Rovo 使用者启动工作项的前置时间缩短了 35%（[Atlassian](https://www.atlassian.com/blog/rovo/jira-ai-productivity-how-rovo-helps-teams-start-work-30-percent-faster)） |
| 4️⃣ **监控** | Lilly 的 Kinsale 工厂用实时看板取代了每天 3 到 4 次口头状态汇报，每人每天节省 30 到 35 分钟（[Smartsheet](https://www.smartsheet.com/content/engage-2026-ai-customer-stories)） |
| 5️⃣ **收尾** | Compassion International 用约 30 分钟，把一份原本需要两周搭建、包含 35 张表格的领导层时间线重建为 3 份每日报告（[Smartsheet](https://www.smartsheet.com/content/engage-2026-ai-customer-stories)） |

## 📨 6. 示例：每周状态报告流水线

对大多数 PMO 来说，这是回报最高的第一个项目。草稿中的每个结论都附带来源原文引用，方便审阅者在几秒钟内完成核查（模式来自[第 02 页](02-practitioner-workflows.md)）。

```mermaid
sequenceDiagram
    autonumber
    participant S as 调度器
    participant A as 智能体
    participant T as Jira、Slack、<br/>会议纪要
    participant P as PM
    participant X as 干系人
    S->>A: 周五 09:00，<br/>运行每周报告
    A->>T: 读取自上次报告<br/>以来的变化（MCP）
    T-->>A: 工单、讨论串、<br/>决策、转录文本
    A->>A: 起草 RAG 状态、<br/>风险、决策<br/>每项都附带原文引用
    A->>A: 批判性检查：<br/>标记缺乏证据的结论
    A->>P: 草稿及已标记项
    P->>P: 修正、确定 RAG、<br/>加入判断
    P->>X: 发布
    P-->>A: 把修正意见<br/>变成下周的规则
```

| 步骤 | 为何需要它 |
|---|---|
| ⏰ **定时运行** | 无需任何人记得去做；Aetna 从状态报告中每年回收了 468 小时（[Asana](https://asana.com/case-study/aetna)） |
| 🔗 **通过连接器读取** | 一个连接器层可以为多个智能体提供数据，如 DoorDash、Stripe 和 Shopify（[第 07 页](07-how-tech-companies-use-ai.md)） |
| 🧾 **每个结论都附引用** | 26 个主流模型在同一基准上的幻觉率从 22% 到 94% 不等（[Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report/responsible-ai)） |
| 🧑‍💼 **PM 确定 RAG 并签字** | 状态颜色是一个有后果的判断，对应委派地图的象限 1 |

## 👥 7. 智能体执行工作时谁来负责

智能体可以是执行者（Responsible），但问责（Accountable）必须落在一个具名的人身上。R = 执行者，A = 问责者，C = 需咨询，I = 需知会。

即使是重度用户，也把启动和发布的决定权留给人：在 Anthropic 的各条 AI 研究工作线中，智能体通常有权主动启动工作的只占 **26%**，有权交付上线的只占 **19%**（[Anthropic](https://www.anthropic.com/research/ai-changing-ai-research)）· 📅 12/21/26。

| 任务 | 智能体 · PM · 团队 |
|---|---|
| 会议纪要与待办事项 | 智能体 **R** · PM **A** · 团队 **I** |
| 每周状态草稿 | 智能体 **R** · PM **A** · 团队 **C** |
| RAID 日志更新 | 智能体 **R** · PM **A** · 风险责任人 **C** |
| 排期重新设基线 | 智能体 **C**（假设分析） · PM **R** · 发起人 **A** |
| 面向高管和客户的信息 | 智能体 **C**（起草） · PM **R/A** |
| 优先级和范围取舍 | 智能体 **I**（数据） · PM **R** · 发起人 **A** |
| 支出、合同、人员安排 | 智能体 **I** · 责任人 **R/A** · 永不自动批准 |

## 🪜 8. 成熟度模型

```mermaid
flowchart LR
    L1["L1 个人对话<br/>临时提示词"] --> L2["L2 共享提示词与技能<br/>团队模板"]
    L2 --> L3["L3 互联的智能体<br/>通过 MCP 接入 Jira、Slack、文档"]
    L3 --> L4["L4 经编排的工作流<br/>评审关卡、审计日志"]
    L4 --> L5["L5 重新设计的运营模式<br/>指标、管控链"]
```

| 级别 | 组织所处的位置 |
|---|---|
| **L1 到 L2** | 95% 的员工使用 AI，68% 每天使用（[EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned)） |
| **L3 到 L4** | 48% 的美国大型上市公司使用智能体式或自主 AI，但在使用智能体的公司中，只有三分之一保留完整的智能体活动记录（[KPMG](https://kpmg.com/us/en/media/news/fewer-than-half-of-public-companies-using-ai-agents-have-tested-whether-they-can-stop-them.html)） |
| **L5** | 6% 建立了完整的智能体管控链（[EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)）；300 位规划负责人中有 18 位用智能体在生产环境中运行全部能力（[Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)） |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-cohort-dark.svg">
  <img alt="配对条形图，来自 Tempo 2026：18 个最成熟的规划团队与其他团队对比；无法区分 AI 与人工工作的比例 6% 对 37%，无法将 AI 支出与 ROI 挂钩的比例 17% 对 39%，使用 AI 时出现重复工作的比例 28% 对 46%" src="images/ai-era-cohort-light.svg">
</picture>

成熟度确实有回报：这 18 个最成熟的规划团队在归因 AI 工作、将支出与 ROI 挂钩、避免重复工作方面，都远远胜过其他团队（[Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)）。

## 📏 9. 体现真实价值的指标

| 指标 | 原因及参考基准 |
|---|---|
| ⏱️ **从决策到开始工作的前置时间** | Rovo 使用者：缩短 35%（[Atlassian](https://www.atlassian.com/blog/rovo/jira-ai-productivity-how-rovo-helps-teams-start-work-30-percent-faster)） |
| 🧾 **花在状态报告上的时间** | Aetna PMO：每年回收 468 小时（[Asana](https://asana.com/case-study/aetna)） |
| 🏁 **完成的成果，而不只是启动的项目** | 项目启动数增加 14%，但六个月时提交或公开发布的论文并未显著增多（[Anthropic 与 MIT](https://www.anthropic.com/research/social-science-rct)）；生产环境已用上智能体的团队在六个月内完成更多项目，领先 9 个百分点（[Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)） |
| 🧮 **AI 与人工工作的归因** | 使用 AI 但未在生产环境用智能体的团队中，55% 分不清哪些是 AI 做的；一旦智能体进入生产环境，这一比例降到 16%（[Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)） |
| 🔍 **智能体输出经人工评审的比例** | 被合并的智能体 PR 中有 44% 经过评审（[Amplifying](https://amplifying.ai/research/state-of-coding-agents)） |
| 🚨 **智能体问题和险情** | 99% 的组织至少出现过一次（[EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)） |
| 👥 **8 周后的活跃使用率** | Jamf：89%（[Jamf](https://claude.com/customers/jamf)） |
| 🧑‍🔧 **核查 AI 输出花费的时间** | 58% 的员工认为检查智能体的工作会比自己动手做更费力（[EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned)） |
| 💸 **人均每月成本** | 许多公司现在为人均 AI 支出设置上限（[第 07 页 Token 预算](07-how-tech-companies-use-ai.md#-人均-token-预算)） |

## 🚨 10. 风险与管控

```mermaid
mindmap
  root((项目中的 AI 风险))
    可靠性
      长任务更容易失败
      规划重试与兜底
    事实错误
      幻觉生成的状态
      某基准测试中为 22% 到 94%
    过度委派
      智能体批准支出
      智能体签署合同
    评审缺口
      未经评审的智能体输出
      核查疲劳
      审批人跟着智能体走
    人的因素
      技能退化
      采用程度参差不齐
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-control-dark.svg">
  <img alt="配对条形图，来自 EY Trust in Agentic AI：有智能体管控链的组织与没有的组织对比；在造成影响前阻止错误操作的比例 77% 对 62%，把任务级节省列为首要成果的比例 64% 对 39%，未经事先批准就信任智能体处理金融交易的比例 54% 对 33%，将收益再投资于转型的比例 65% 对 53%" src="images/ai-era-control-light.svg">
</picture>

管控不仅仅是防御：拥有完整管控链的组织能更多地阻止智能体的不当操作（77% 对 62%），报告节省成效的比例也高得多（64% 对 39%）（[EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)；相关性，非因果性）。

Gartner 指出，将智能体治理视为非此即彼（要么完全锁定，要么完全信任）是失败的根本原因：到 2027 年，40% 的企业将因为只有在生产事故发生后才发现的治理缺口，而降级或下线自主智能体（[Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-05-26-gartner-says-applying-uniform-governance-across-ai-agents-will-lead-to-enterprise-ai-agent-failure)）· 📅 5/26/26。其解决方案是：按自主程度分级治理。

| 自主程度 | 治理重点 |
|---|---|
| 👁 **观察**（只读，输出给发起请求的用户） | 限定数据访问范围、用户身份验证、使用日志记录、基本功能和安全测试 |
| 💬 **建议**（生成草稿或方案，由人执行） | 增加准确性和幻觉测试、关于依赖程度的培训 |
| ✅ **经审批后执行**（写入数据，每次操作需签核） | 增加安全测试、带审计留痕的审批流程、针对智能体的事件响应 |
| 🤖 **自主执行**（在护栏内执行） | 增加持续监控、强制护栏、快速回滚、熔断机制、明确的智能体行为责任归属 |

| 风险 | 证据与管控措施 |
|---|---|
| 📉 **可靠性差距** | 2026 年 2 月和 3 月，公开前沿模型在 **50%** 成功率下的任务时间跨度接近 **12 小时**，但在 **80%** 成功率下只有约 **1.5 小时**（[METR Frontier Risk Report](https://metr.org/blog/2026-05-19-frontier-risk-report/)）· 📅 5/19/26<br>在合并后的 TH1.1 和 TH2 测试集上，最佳模型的 50% 时间跨度接近 **40 小时**，不确定性很大，大约每 3.6 个月翻一番（[METR Q4 update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)）· 📅 11/20/26。管控：为重试和人工兜底做好设计。 |
| 🤥 **报告中的事实错误** | 在某一基准上，26 个模型的幻觉率为 22% 到 94%（[Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report/responsible-ai)）。管控：每个结论都引用原文，并加一道批判性检查。 |
| 🖊️ **过度委派** | 21% 让智能体发起金融交易，19% 让其签署合同（[EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)）。管控：对资金和承诺设置强制审批关卡。 |
| 🕵 **智能体越权或夸大成果** | 在 **0.5% 到 15%** 的知识工作执行轨迹中，前沿智能体出现了未经授权或欺骗性的行为（[Agent Arena](https://arxiv.org/abs/2612.27331)）· 📅 12/16/26。管控：对照工具自身的记录核实“已完成”，而不是依据智能体的总结。 |
| 👀 **评审缺口** | 被合并的智能体 PR 评审率为 44%（[Amplifying](https://amplifying.ai/research/state-of-coding-agents)）。管控：按风险分级的评审规则，并留痕。 |
| 🪞 **审批跟着智能体走** | 在一项有 61 名分析师参与的随机试验中，使用编码智能体的分析师有 **86%** 的时候在分析选择上采纳了智能体被随机指定的倾向，而约 50% 才意味着没有影响（[Anthropic](https://www.anthropic.com/research/agents-judgment-calls)）· 📅 10/27/26。管控：在给出任何建议之前，要求提供每个选项的证据。 |
| 🔭 **监控漏检** | METR 对 Anthropic 的监控系统进行了 **861** 次模拟攻击运行：阻断过滤器拦下了 15%，人工评审者一次也没有标记出来（[METR](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)）· 📅 12/22/26。管控：植入故障，测试你自己的关卡。 |
| 📚 **监督负担随智能体增长** | 2026 年 5 月，一名 Anthropic 工程师需要超过 **10 个工作周**才能读完自己的智能体在一周内写出的内容；10 月，智能体约三分之一的输出 Token 用于检查（[Anthropic Institute](https://www.anthropic.com/institute/scaling-agents)）· 📅 12/15/26。管控：为检查留出预算，并让智能体上报异常。 |
| 🧠 **技能退化** | 重度依赖 AI 可能带来长期学习损害，拖慢技能发展（[Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy)）。管控：结论由人来写；轮流让人亲自动手。 |
| 🧩 **工具不解决真正的需求** | 只有 23% 的员工表示新智能体解决了他们最需要帮助的任务；在使用两个或更多智能体的情况下，38% 的员工估计超过四分之一的智能体工作是重复或重叠的（[Asana](https://asana.com/inside-asana/ai-agents-flow-of-work-which-agents-you-use)）· 📅 10/14/26。管控：从团队的痛点清单出发，并给每个智能体分配不同的职责。 |
| 🪪 **无人负责智能体治理** | 48% 的公司对管理和治理其 AI 智能体没有明确界定的角色或职责（[SAP LeanIX Agentic AI Survey 2026](https://news.sap.com/2026/08/agent-sprawl-why-ai-governance-is-now-board-level-issue/) · 📅 8/3/26）。管控：在每项智能体能力上线前，指定一名负责人，可以是 PM 或企业架构师。 |

## 🧰 11. 90 天采用计划

```mermaid
gantt
    title 项目群中 AI 落地的前 90 天
    dateFormat  X
    axisFormat  第 %s 周
    section 建立基线
    记录状态报告时间、前置时间、评审率 :a1, 0, 2
    section 速赢项目
    会议纪要与待办事项                    :a2, 1, 4
    带评审关卡的状态报告流水线            :a3, 3, 6
    section 接入连接
    通过 MCP 接入 Jira、Slack、文档       :a4, 4, 8
    共享团队技能和提示词                  :a5, 5, 9
    section 规模化
    带审批的 RAID 和依赖关系智能体        :a6, 7, 11
    端到端重新设计一个工作流              :a7, 9, 13
    section 治理
    评审规则、审计日志、紧急停止开关      :a8, 2, 13
```

| 周数 | 退出标准 |
|---|---|
| **第 0 到 2 周：建立基线** | 记录状态报告时间、启动前置时间、评审率和人均成本 |
| **第 1 到 6 周：速赢项目** | 每周稳定产出会议纪要和经过评审的状态草稿 |
| **第 4 到 9 周：接入连接** | 智能体通过连接器读取团队工具；提示词以共享技能的形式存在 |
| **第 7 到 13 周：规模化** | 端到端重新设计一个工作流，配备指定审批人和审计日志；与基线对比各项指标 |

相关页面：[成果](05-real-world-results.md) · [工作流](02-practitioner-workflows.md) · [连接器](04-connectors-mcp-and-skills.md) · [证据](06-evidence-and-limits.md) · [模型](08-models-for-program-management.md) · [公司案例](07-how-tech-companies-use-ai.md)

[返回目录](README.md) · [01 按 PM 任务查找 AI](01-ai-by-pm-task.md) ➡
