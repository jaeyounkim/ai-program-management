# 📈 真实案例结果

以下列出了有实测或预测数据的具名组织。大多数数据为自我披露，仅作方向性参考。

下图按来源说明看待本页数字时要注意什么；无论哪种来源，都仅作方向性参考。

```mermaid
flowchart TD
    Q{"数字从<br/>哪里来？"} -->|"供应商或客户<br/>案例、问卷调查"| V["供应商自述<br/>或自我披露"]
    Q -->|"赞助研究"| S["仅采访早期采用者，<br/>是总价值而非净 ROI"]
    Q -->|"政府报告"| G["自我报告<br/>或估算"]
    V --> D["仅作方向性参考"]
    S --> D
    G --> D
```

## 🎯 速览

| 结果 | 来源 |
|---|---|
| 4 个月内实现 **13 倍 ROI**（$596,230）；人工任务减少 90% | [Aetna (CVS Health) portfolio governance](https://asana.com/case-study/aetna) · 📅 9/28/26 |
| 软件工程团队平均节省 **46.7%** 的时间 | [IDC business value study of Claude Code](https://claude.com/resources/articles/understanding-the-business-value-of-claude-code) · 📅 12/3/26 |
| 已总结 **1,600,000+** 次缓刑会议，估计共节省约 266,667 小时 | [UK Ministry of Justice: Justice Transcribe](https://www.gov.uk/government/publications/justice-transcribe/justice-transcribe-data-7-october-2025-to-14-september-2026) · 📅 9/16/26 |
| 清理重复缺陷节省 **85%** 时间，质量提升 90% | [Atlassian Team '26: Mercedes-Benz](https://www.atlassian.com/blog/company-news/rovo-studio-team-26) · 📅 5/6/26 |
| 随机抽选的员工中，每个全职当量每周节省约 **85 分钟**（自我报告） | [UK HMRC Copilot evaluation, phase 4](https://www.gov.uk/government/publications/evaluation-report-phase-4-trial-of-microsoft-copilot/evaluating-the-impact-of-microsoft-copilot-in-hmrc) · 📅 12/10/26 |
| 3 个月内实现 **€2.8M+** 的年化节省 | [Duvo: Rohlik Group with Claude Agent SDK](https://claude.com/customers/duvo) · 📄 持续更新文档 |

## 📑 目录

1. [披露的节省时间或精力](#-1-披露的节省时间或精力)
2. [企业级落地](#-2-企业级落地)
3. [PMO 与规划](#-3-pmo-与规划)
4. [公共部门](#-4-公共部门)

## 📊 1. 披露的节省时间或精力

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "披露的节省时间或精力百分比"
  x-axis ["IDC", "Duvo", "Mercedes", "Aetna", "COS"]
  y-axis "百分比" 0 --> 100
  bar [46.7, 40, 85, 90, 90]
```

| 组织 | 来源及百分比含义 |
|---|---|
| IDC | [Business value of Claude Code](https://claude.com/resources/articles/understanding-the-business-value-of-claude-code)：4 家企业中软件工程团队的平均节省时间 |
| Duvo | [Rohlik Group with Claude](https://claude.com/customers/duvo)：采购、供应链和零售团队释放的产能 |
| Mercedes | [Atlassian Team '26](https://www.atlassian.com/blog/company-news/rovo-studio-team-26)：员工清理重复缺陷节省的时间 |
| Aetna | [Asana AI Studio case study](https://asana.com/case-study/aetna)：自动化状态报告后减少的人工任务 |
| COS | [Asana AI Studio case study](https://asana.com/case-study/cos)：营销活动搭建时间，从近 2 天缩短到几分钟 |

## 🏢 2. 企业级落地

| 组织 | 实测结果 |
|---|---|
| **DoorDash** · [Landing projects 3 to 5x faster with Claude Code and Cowork](https://claude.com/customers/doordash-boris-office-hours)（Anthropic Office Hours，CTO Andy Fang）· 📄 持续更新文档 | 项目交付速度达到原来的 **3 到 5 倍**<br>Claude Code 和 Cowork 已在全公司推广，全部 4,000 名员工都已配备 Cowork<br>自我披露，无独立基准测试 |
| **Duvo** · [€2.8M+ annualized savings automating enterprise operations with Claude](https://claude.com/customers/duvo)（Anthropic，Claude Agent SDK）· 📄 持续更新文档 | 3 个月内实现 **€2.8M+** 的年化节省（Rohlik Group，零售）<br>供应商谈判周期缩短一个月，端到端自动化程度约 80%<br>采购、供应链、零售团队释放了 40%+ 的产能 |
| **Pictet** · [Wealth manager equips 1,500-person tech arm with Claude Code](https://claude.com/customers/pictet)（Anthropic 客户案例）· 📄 持续更新文档 | **以小时计，而非以周计**：涵盖 50 多项指令的差距分析在数小时内完成，原计划需要 3 人耗时 2 周<br>PM 原型几分钟内搭建完成，原本需要 1 到 2 周<br>供应商自述 |
| **Advantage Solutions** · [Advantage Solutions gives frontline managers 70,000 hours back with Claude](https://claude.com/customers/advantage-solutions)（Anthropic 客户案例）· 📄 持续更新文档 | 预计每年有 **70,000+** 个工时从人工合规检查转向培训和增加在一线工作现场的时间<br>每周一次、耗时 **10 小时**的财务预测验证现在不到 30 分钟即可完成<br>150 人的试点已扩展到数千名用户；供应商自述 |
| **IDC** · [Understanding the business value of Claude Code](https://claude.com/resources/articles/understanding-the-business-value-of-claude-code)（Anthropic，IDC Business Value Solution Brief #US54962226-BVSB）· 📅 12/3/26 | 4 家企业中软件工程团队平均节省 **46.7%** 的时间<br>相当于每周多出 18.7 小时开发人员工时；按模型估算，每个组织每年的人员时间价值约为 $49.6M<br>赞助研究，仅采访早期采用者，为总价值而非净 ROI |
| **Jamf** · [89% active usage in 8 weeks with Claude Enterprise](https://claude.com/customers/jamf)（Anthropic 客户案例）· 📅 11/20/26 | 8 周内活跃使用率达到 **89%**<br>全部 16 个部门共有 285 个 AI 应用场景，其中 98 个已全面落地<br>Enterprise Transformation 团队（15 人 PM 团队）的技能（Skill）创建者占其授权用户的 60% |
| **KPMG UK** · [AI transformation with ServiceNow](https://www.servicenow.com/customers/kpmg-uk-ai.html)（ServiceNow 客户案例）· 📅 8/20/26 | **4 倍 ROI**；85 个工作日内上线 22 个 AI 应用场景<br>目标工单分流率 30%，每月处理约 8,000 起事件<br>由此前没有 AI 经验的团队搭建；节省下来的资金为重新谈妥的合同提供了经费 |
| **Thrive** · [Thrive scales customer experience with ServiceNow AI, achieving 73% first-contact resolution](https://newsroom.servicenow.com/press-releases/details/2026/Thrive-scales-customer-experience-with-ServiceNow-AI-achieving-73-first-contact-resolution/default.aspx)（ServiceNow Newsroom）· 📅 10/22/26 | 节省 **21,000 小时** 人工工作量<br>首次联系解决率 73%；每 6 个月通过 AI 智能体分派 315,000+ 项任务<br>供应商新闻稿 |
| **The Weather Company** · [The Weather Company reclaims thousands of productive hours with AI Studio](https://asana.com/case-study/the-weather-company)（Asana，2026 Asana Innovation Awards）· 📄 持续更新文档 | 通过 AI 驱动的标签和自动化，每年回收 **2,000+** 小时生产时间<br>通过复用常青解释性内容，每年节省 **45** 个生产日<br>按时完成首次发布截止日期的比例提升 **67%** |
| **Capitec** · [How Capitec uses Claude to safely serve 26 million bank clients](https://claude.com/customers/capitec)（Anthropic 客户案例）· 📄 持续更新文档 | 呼叫中心处理时间减少**约 30%**，客户满意度提升约 35%：Capitec Pulse 在接听之前就判断出客户来电的原因<br>一名工程师用 Claude Code 在 4 个月内重建了网上银行（员工试点），经 6 名工程师加固后于 2026 年 11 月上线<br>提交/PR 数量增至约 10 倍；每个提交先由 Claude 筛查，再进行人工审核 |
| **SAP** · [Accelerating SAP consulting projects with SAP Joule using Anthropic Claude models on Amazon Bedrock](https://aws.amazon.com/blogs/awsforsap/accelerating-sap-consulting-projects-with-sap-joule-using-anthropic-claude-models-on-amazon-bedrock/)（AWS for SAP 博客，与 SAP 联合撰写）· 📅 1/22/26 | 使用 Joule for Consultants，SAP 咨询项目交付速度**最多提升 14%**<br>Claude（通过 Bedrock）以 2,500 万+ 份文档和 12TB 的 SAP 知识库为依据<br>AWS/SAP 联合博客，无独立基准测试 |
| **TELUS** · [TELUS drives enterprise-wide innovation with a Claude-powered AI platform](https://claude.com/customers/telus)（Anthropic 客户案例）· 📄 持续更新文档 | 57,000 名员工共节省 **500,000+ 小时**，每次 AI 交互约节省 40 分钟<br>内部构建了 13,000+ 个定制 AI 方案；工程团队交付代码的速度提升 30%<br>47 个大规模生成式 AI 方案迄今带来 $90M+ 的收益；供应商自述 |

## 🧭 3. PMO 与规划

| 组织 | 实测结果 |
|---|---|
| **Asana** · [AI use is accelerating. So is the gap between companies.](https://openai.com/index/enterprise-ai-in-2027/)（OpenAI 企业 AI 报告）· 📅 12/15/26 | Asana 工程师最多并行使用 **4** 个 Codex 智能体，替换了一套使公司代码更难升级的老旧测试系统<br>按此前节奏预计需要约 **5 年**才能完成切换；借助 Codex 约 **2 周**就完成了迁移<br>供应商（OpenAI）报告，引用具名客户 |
| **Pyl.Tech** · [How Pyl.Tech automated its project delivery governance with the Gemini agent](https://cloud.google.com/blog/products/ai-machine-learning/how-pyltech-automated-its-project-delivery-governance-with-the-gemini-agent)（Google Cloud 博客）· 📅 12/14/26 | 前 3 周保住了项目利润率的 **6%**<br>工程总监每周在交付追踪和工时催收上节省约 8 小时<br>连接了 20 个数据源，包括 BigQuery、Jira 和 Google Workspace |
| **Cognizant** · [Agile delivery with an AI agent built in Microsoft 365 Copilot](https://www.microsoft.com/en/customers/story/27802-cognizant-microsoft-copilot-studio)（Microsoft 客户案例）· 📄 持续更新文档 | 在冲刺（Sprint）报告环节为一名从业者省回 **3 到 5 小时**（早期使用）<br>会议跟进和行动摘要耗时从约 45 分钟缩短到约 10 分钟<br>智能体读取 Azure DevOps 或 Jira 数据，揭示风险和阻碍项；供应商发布 |
| **Aetna (CVS Health)** · [13x ROI with AI-powered portfolio governance](https://asana.com/case-study/aetna)（Asana AI Studio）· 📅 9/28/26 | 4 个月内实现 **13 倍 ROI**（$596,230）<br>自动化状态报告每年节省 468 小时；人工任务减少 90%<br>Medicaid Strategic PMO 在未增加人手的情况下，承接了规模扩大到原来 4 倍的团队 |
| **Bristol Myers Squibb** · [Bristol Myers Squibb accelerates life-changing scientific pursuits with Microsoft AI](https://www.microsoft.com/en/customers/story/27424-bristol-myers-squibb-microsoft-365-copilot)（Microsoft 客户案例）· 📄 持续更新文档 | 使用 RABIT 智能体的项目经理节省**预计最多 20%** 的时间<br>由一位项目组合治理总监在 Copilot Studio 中构建：读取会议转录文本，标记风险和待办事项<br>供应商发布的单个智能体估算值，并非全公司平均值 |
| **COS (H&M Group)** · [Accelerated campaign production by 90% with an AI-powered workflow in Asana](https://asana.com/case-study/cos)（Asana AI Studio）· 📄 持续更新文档 | 营销活动搭建时间减少 **90%**（从近 2 天缩短到几分钟）<br>每年消除 2,936 小时人工工作量；释放 £84,100 年度产能<br>供应商案例研究 |
| **Morningstar** · [Saves $600K annually with AI-powered workflows in Asana AI Studio](https://asana.com/case-study/morningstar)（Asana 案例研究，2025 Work Innovation Award 获奖者）· 📄 持续更新文档 | Research 团队的 AI 内容流水线每年节省 **约 14,976 小时**（约 $600K）<br>Central Technology 团队每年节省 1,972 个工作日（约 $758,600）<br>Retirement 产品团队的需求审核周期缩短 2 周 |
| **Faire** · [How Faire connected their work with AI so agents can deliver](https://www.notion.com/customers/faire)（Notion 客户案例）· 📄 持续更新文档 | 关联工作流速度提升 **30%+**<br>团队平均每周节省 9 小时<br>供应商案例研究；引用了一位负责市场推广（GTM）与赋能的项目经理的发言 |
| **Smartsheet 客户** · [Five customers show what AI-driven planning looks like in practice](https://www.smartsheet.com/content/engage-2026-ai-customer-stories)（Smartsheet，ENGAGE 2026 综述）· 📅 11/6/26 | 每人每天节省 **约 30 到 35 分钟**（Lilly 位于爱尔兰金塞尔的工作地点）<br>5 套系统和口头状态更新被一个在晨会前刷新的实时视图取代<br>Compassion International：跨项目时间线搭建从 2 周缩短到约 30 分钟 |
| **Globo** · [Gemini at Work 2026: Globo speeds up software planning with PlanejaAI](https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026)（Google Cloud 博客）· 📅 10/8/26 | 单季度在史诗（epic）细化和季度规划上节省 **127 小时**<br>开发前计划准确率提升 33%；验证时间从 20 分钟缩短到 6 秒<br>PlanejaAI 智能体基于 Gemini Enterprise 构建；拉丁美洲最大的媒体公司，供应商自述 |
| **252 名 TPM** · [State of AI for TPMs: what 252 practitioners told us](https://michigoetz.substack.com/p/252-tpms-how-they-use-ai)（TPM Breakdowns 调查）· 📅 7/29/26 | **70%** 的人使用 AI 每周节省 2 小时以上，15% 节省一整天甚至更多<br>83% 使用会议总结功能<br>38% 使用跨项目群依赖管理，但有 57% 希望使用该功能 |
| **Atlassian Team '26 客户** · [Rovo Studio customer results](https://www.atlassian.com/blog/company-news/rovo-studio-team-26) · 📅 5/6/26 | 时间节省 **85%**，质量提升 90%（Mercedes-Benz，清理重复缺陷）<br>HarperCollins：人工项目工作量减少到原来的四分之一；Intermedia：每月节省 50+ 小时<br>供应商大会总结 |
| **Confluence Agents 客户** · [How customers are using Confluence Agents to turn knowledge into action](https://www.atlassian.com/blog/confluence/how-confluence-agents-transform-your-business)（Atlassian）· 📅 5/12/26 | 仅 2026 年 2 月，Confluence Agents 就节省了 **200K+ 小时**（每月智能体调用量超过 500 万次）<br>Sprout Social 的入职智能体能回答约 80% 的新员工问题<br>Pythian 的 "Progress Tracker" 智能体根据 Jira 和 Confluence 数据起草 PM 状态更新邮件 |
| **Jira/Rovo 研究** · [How Rovo helps teams start work 30% faster](https://www.atlassian.com/blog/rovo/jira-ai-productivity-how-rovo-helps-teams-start-work-30-percent-faster) · 📅 3/9/26 | 工作项启动前置时间缩短 **35%**<br>进入 In Progress 状态的工作项增加 30%；典型用户每 28 天约节省 1 天<br>为期 45 天的准实验；供应商对自家产品的研究 |
| **Rovo Dev SDLC 研究** · [The AI-native SDLC is paying off: 19% more PRs and 2 to 3 hours saved per developer per week](https://www.atlassian.com/blog/ai-at-work/ai-native-sdlc-paying-off-per-developer-per-week)（Inside Atlassian）· 📅 5/31/26 | 采用 Rovo Dev 的代码仓库与未采用的同类仓库相比，每月合并的 PR 多 **19%**<br>开发者在编码和评审上每周节省 **2 到 3 小时**（约占 40 小时工作周的 5% 到 7.5%）<br>收益随采用率提升：当仓库中有 3 到 5 名用户使用该工具时，PR 吞吐量提升 59% 到 87% |
| **Indeed** · [Indeed saves $300,000 annually with an AI-powered Global Creative Operations engine](https://asana.com/case-study/indeed)（Asana AI Studio，2026 Global AI Innovation Partner Award）· 📄 持续更新文档 | 通过节省的时间和释放的产能，每年节省 **$300,000**<br>自动化项目章程和调研工作，每年回收 **1,400+** 小时高级别工时<br>制作人此前每月要花 13 小时手动整理数据以撰写状态更新 |
| **FedEx** · [FedEx achieves 9x faster speed-to-market with AI-powered work orchestration](https://asana.com/case-study/fedex)（Asana，2026 Global Work Innovation Award）· 📄 持续更新文档 | 用一套由 AI 管理的系统取代 24+ 个分散的需求接收表单，产品上市速度提升至原先的 **9 倍**<br>销售赋能简报每年节省 1,200+ 小时；高管报告每年回收 300+ 小时<br>供应商案例研究 |
| **E.ON Next** · [E.ON Next increases request capacity by 465% with Asana](https://asana.com/case-study/eon-next)（Asana，EMEA Work Innovation Award）· 📄 持续更新文档 | Go-to-Market 需求处理产能提升 **465%**<br>使用 AI Studio 自动化需求分流和项目简报初稿，每月节省 £5.5K<br>随着 AI Studio 的推广，公司预计早期工作时间和成本还将进一步削减 96%（为预测数据，尚未实测） |
| **RBC（加拿大皇家银行）** · [RBC cuts campaign cycle time with an AI-powered intake engine](https://asana.com/case-study/royal-bank-of-canada)（Asana，2026 Work Innovation Award，AI Breakthrough）· 📄 持续更新文档 | 营销活动周期**最多缩短 20%**，需求受理处理速度最多提升 50%<br>10+ 个分散的受理表单整合为一个工作流，覆盖 5 条业务线的 800 名用户<br>受监管行业（银行业）落地；AI 规则自动将逾期任务上报给经理 |
| **FTMO** · [FTMO saves \$150,000 annually with agentic workflows for fintech operations](https://asana.com/case-study/ftmo)（Asana AI Studio 案例研究）· 📄 持续更新文档 | 每年节省 **\$150,000**；每年回收 **2,800 小时**<br>350 人规模的金融科技团队（350 万客户，覆盖 140 个国家），工作节奏达到“规模为自身十倍的公司”的水平<br>AI Studio 自动分类并分派缺陷报告，实现应付账款发票处理自动化 |

## 🏛 4. 公共部门

下图展示表中四份政府报告的数字是怎样得出的，以及每种方式需要核查的一点。

```mermaid
flowchart TD
    A["四份政府报告中的<br/>节省时间"] --> S["使用者自我报告：<br/>内政部、HMRC、DWP"]
    A --> E["按每次会议估算：<br/>英国司法部"]
    S --> S2["HMRC 为随机抽选，<br/>另外两家不是"]
    E --> E2["未公布错误率<br/>或质量指标"]
```

| 组织 | 实测结果 |
|---|---|
| **英国内政部** · [M365 Copilot evaluation report](https://www.gov.uk/government/publications/m365-copilot-evaluation-report/m365-copilot-evaluation-report)（官方政府报告）· 📅 12/15/26 | 最终调查中每周节省 **1 小时 42 分钟**；36% 的人节省超过 2 小时（10,000 个许可证的试点，数据截至 2025 年 12 月中旬）<br>日志研究：规划任务平均节省 46 分钟，演示文稿平均节省 58 分钟<br>数据为自我报告；仅四分之一的许可证持有者回答过任一调查，且许可证并非随机分配 |
| **英国 HMRC** · [Evaluating the impact of Microsoft Copilot in HMRC, phase 4](https://www.gov.uk/government/publications/evaluation-report-phase-4-trial-of-microsoft-copilot/evaluating-the-impact-of-microsoft-copilot-in-hmrc)（官方政府报告）· 📅 12/10/26 | **67%** 受过培训的员工表示节省了时间，33% 每周至少节省 2 小时；每个全职当量约 **85 分钟**（占一周的 3% 到 4%）<br>约 4,500 名运营员工经随机抽选参与，2026 年 2 月至 4 月；收到 2,170 份调查回复，数据为自我报告<br>[第 3 阶段](https://www.gov.uk/government/publications/evaluation-report-phase-3-trial-of-microsoft-copilot/evaluating-the-impact-of-microsoft-copilot-in-hmrc) · 📅 7/9/26 · 以 HMRC 内部职能岗位为主，每周约 60 分钟 |
| **英国司法部** · [Justice Transcribe meeting-summarization data](https://www.gov.uk/government/publications/justice-transcribe/justice-transcribe-data-7-october-2025-to-14-september-2026)（官方政府透明度数据，HMPPS 缓刑服务）· 📅 9/16/26 | 已总结 **1,600,000+** 次缓刑会议（2025 年 10 月 7 日至 2026 年 9 月 14 日）<br>每次会议估计节省约 10 分钟，估计总计节省约 266,667 小时<br>为说明性估算，并非正式的统计估算；未公布错误率或质量指标 |
| **英国 DWP** · [Evaluation of the Microsoft 365 Copilot trial](https://www.gov.uk/government/publications/an-evaluation-of-dwps-microsoft-copilot-365-trial/an-evaluation-of-dwps-microsoft-365-copilot-trial)（官方政府报告）· 📅 1/29/26 | 平均每天节省 **19 分钟**（3,549 名总部员工，2024 年 10 月至 2025 年 3 月）<br>节省最多的场景：查找信息（26 分钟）、撰写邮件（25 分钟）<br>比供应商自述更具独立性，但许可证并非随机分配，时间数据为自我报告 |

⬅ [04 连接器](04-connectors-mcp-and-skills.md) · [返回目录](README.md) · [06 证据](06-evidence-and-limits.md) ➡
