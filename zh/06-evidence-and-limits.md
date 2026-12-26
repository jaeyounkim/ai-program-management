# 🔬 证据与局限

关于 AI 和智能体对工作实际产生何种影响的调查、对照实验、使用数据研究和可靠性研究，包括它们起作用的地方和力有不逮的地方。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-effect-dark.svg">
  <img alt="对照实验、平台数据和供应商研究中测得的 AI 对工作产出的影响" src="images/ai-era-effect-light.svg">
</picture>

图表来自[00 从这里开始：AI 时代的项目管理](00-ai-era-project-management.md#-1-证据说明了什么)。

## 🎯 速览

| 要点 | 发现 |
|---|---|
| 🤝 **信心胜于工具** | 对 AI 有信心的员工，报告所在组织绩效优异的可能性是其他员工的 8 倍（[EY 2026 Work Reimagined Survey](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned)）。 |
| 🚀 **可核查的工作带来回报** | 自从编码智能体成为默认的代码生成方式后，每周代码合并量上升了 39%（[Sarkar](https://suproteem.is/assets/files/agents.pdf)）。 |
| 🐢 **需要判断力的工作可能变慢** | 在 METR 2025 年的 RCT 中，AI 让经验丰富的开发者的任务耗时增加了 19%；2026 年的后续研究未发现有统计显著性的提速（[METR](https://metr.org/blog/2026-02-24-uplift-update/)）。 |
| 🧭 **招聘降温，裁员未激增** | 在受访的 58 家公司中，三分之二因 AI 削减了招聘，但国内裁员中由 AI 驱动的情况极少（[Anthropic: Working with AI](https://www.anthropic.com/research/working-with-ai)）。 |
| 🛡 **可控性仍属罕见** | 过去一年中 99% 的组织曾发生智能体相关问题或险情；只有 6% 建立了完整的"智能体控制链"（[EY: Trust in Agentic AI survey](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)）。 |
| 🤖 **智能体越多，计划越差** | 多智能体系统在顺序规划基准测试中表现下降 39%-70%，这是一种"协调税"（[Nature Machine Intelligence](https://www.nature.com/articles/s42256-026-01268-y)）。 |

## 📑 目录

1. [采用情况与价值调查](#-1-采用情况与价值调查)
2. [对照实验](#-2-对照实验)
3. [使用数据研究](#-3-使用数据研究)
4. [可靠性与风险](#-4-可靠性与风险)

## 📈 1. 采用情况与价值调查

| 研究 | 发现 |
|---|---|
| [Cryptopolitan: Two-thirds of Enhans AI project staff rework at least 30% of AI outputs](https://www.cryptopolitan.com/ai-project-staff-rework-30-percent-outputs/)（涵盖 Enhans: The State of Enterprise AI 2026 报告，n=166 名深度访谈 AI 项目员工，是一项覆盖 1,035 名韩国企业受访者调查的一部分）· 📅 12/23/26 | **65.7%** 的人在使用前必须对至少 30% 的 AI 输出进行修改或重新请求；最大的一个群体（24.1%）需要对 30%-40% 的输出再做一轮修改<br>**166 人中有 161 人** 曾在使用结果后发现 AI 出错，最常见的原因是输出"看似合理"（29.2%）<br>注意：在因 AI 节省了时间的员工中，**89.8%** 表示因此承担了新的核查或修正工作 |
| [Anthropic Economic Index: Undercurrents](https://www.anthropic.com/research/economic-index-december-2026-report)（经济指数报告，Claude 使用数据和员工访谈数据）· 📅 12/15/26 | 员工表示 AI 可以完全独立完成其工作任务的 **44%**，高于 4 月份的 36%<br>自 2022 年末以来，受 AI 影响较大行业的劳动生产率上升超过 **20%**，而受影响较小行业仅为 3%<br>受 AI 影响最大的四分之一行业，其年度劳动生产率增速比其他行业快 **6 个百分点**，不过作者表示 AI 可能并非唯一原因 |
| [Anthropic: Working with AI](https://www.anthropic.com/research/working-with-ai)（66 次访谈，来自 58 家 Anthropic 企业客户）· 📅 11/23/26 | 在各次访谈中，由 AI 自动化导致的国内裁员**极少**<br>**三分之二**的公司报告因 AI 而减少招聘（"我们可能没有裁员，但也没有招聘"）<br>注意：受访公司是为了覆盖不同行业和 AI 使用程度而挑选的，并非随机或具代表性样本 |
| [Anthropic: The AI Expectations Gap](https://www.anthropic.com/research/ai-expectations-gap)（调查，n=3,259 名美国成年人 + 1,093 名 Anthropic 员工）· 📅 10/16/26 | 在工作中使用 AI 的美国成年人中，**26%** 表示某项任务耗时缩短到四分之一或更少，而 Anthropic 员工中这一比例为 **59%**<br>超过半数的 Anthropic 员工预计到 2030 年 AI 将完成他们当前至少 80% 的工作，而美国员工中只有 **5%** 这样认为<br>按照论文的模型，美国成年人回答的中位数意味着 2030 年 GDP 增长 **5.4%**，而 Anthropic 员工回答的中位数意味着 **17.1%** |
| [PMI: Project Management Outlook Europe 2027](https://insurance-edge.net/2026/12/12/ai-outlook-2027-project-management-set-for-more-automation/)（调查，n=674 名欧洲项目从业者，由 Insurance Edge 报道）· 📅 12/12/26 | 受访者认为 AI 在数据分析（**65.1%**）、计划与排期（29.5%）和风险识别（22.0%）方面潜力最大<br>只有 46.0% 对该职业 2027 年前景持乐观态度；91.4% 预计 AI 会改变其工作方式<br>注意：预算/成本压力（18.8%）仍是交付的首要障碍 |
| [PMI: The Execution Trap, Why On-Time Projects Might Still Miss Strategic Goals](https://www.pmi.org/about/press-media/2026/project-success-report-2026)（PMI 与 Kantar 联合调查，近 4,000 名项目从业者、领导者、发起人和客户，覆盖 19 个国家）· 📅 12/9/26 | **62%** 在最近完成的项目中使用过 AI；其中 **96%** 表示决策更快、更好，或两者兼具<br>高层领导选择战略一致性、长期价值或 ROI 作为成功标准的项目，在 PMI 的净项目成功得分（Net Project Success Score，NPSS）上高出 **12 到 24 分**<br>注意：如今只有 **15%** 的项目从业者表示自己主导项目决策，尽管这样做与高出 10 分的 NPSS 相关；高层领导将战略一致性列为首要成功标准的比例（55%）远高于项目从业者（24%），这一 31 个百分点的差距在 2024 年还只有 11 个百分点 |
| [Gallup: Is AI Changing How Employees Spend Time at Work?](https://www.gallup.com/workplace/716585/ai-changing-employees-spend-time-work.aspx)（调查，n=21,648 名美国员工，8/5 至 8/19/26）· 📅 11/16/26 | **83%** 表示尽管使用了 AI，会议时间没有变化<br>频繁使用 AI 的员工中，**52%** 报告在收集信息上花费的时间减少，**47%** 报告在写作或起草上花费的时间减少 |
| [OECD: AI adoption is widespread but still shallow](https://www.oecd.org/en/publications/ai-adoption-is-widespread-but-still-shallow_ab2795bf-en.html)（调查，覆盖 62 个国家，2026 年实地调查）· 📅 12/11/26 | **60%-75%** 的成年人使用生成式 AI，但日常工作中的使用率平均只有 6%<br>在职受访者中只有 20% 将 AI 用于核心任务<br>估计目前为 OECD 年生产率增长贡献了 0.2-0.6 个百分点 |
| [EY: 2026 Work Reimagined Survey](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned)（调查，n=21,500 名员工，覆盖 70 多个国家、19 个行业）· 📅 12/9/26 | **95%** 的员工在工作中使用 AI（高于 2024 年的 75%），日常使用率提升至三倍，达到 68%<br>只有 35% 的人见到工作流被重新设计；对 AI 有信心的员工报告组织绩效优异的可能性是其他员工的 8 倍<br>注意：58% 表示核查智能体的工作比自己做还费力 |
| [EY: Trust in Agentic AI survey](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)（调查，n=1,754 名高级领导者，与 Oxford Economics 合作）· 📅 12/3/26 | **99%** 的组织过去一年中发生过需要人工介入的智能体问题或险情<br>只有 6% 建立了完整的"智能体控制链"；41% 允许智能体做出或批准重大业务决策<br>注意：55% 认为智能体的可靠性或判断力是深化部署的首要障碍 |
| [monday.com: The AI Report 2026, Squinting in the Sun](https://monday.com/blog/project-management/monday-ai-report-2026/)（与 Nielsen 合作的调查，n=1,701 名总监和高级经理，覆盖 7 个国家）· 📅 10/21/26 | **58%** 的领导者预计未来 12 个月内管理的 AI 智能体将多于员工<br>96% 在工作中使用 AI，83% 对识别 AI 的价值所在有信心，但只有 29% 将其整合进统一的运营系统<br>注意：53% 表示评估员工的原创工作变得更难，46% 担心失去对智能体行为的控制 |
| [Asana: AI Agents in the Flow of Work](https://asana.com/inside-asana/ai-agents-flow-of-work-which-agents-you-use)（调查，n=4,502：CIO/AI 负责人和普通员工）· 📅 10/14/26 | 领导者使用智能体的频率远高于普通员工：**68%** 的领导者每周使用 3 个以上智能体，而员工只有 36%<br>领导者平均每周使用 4.6 个智能体，员工为 2.6 个<br>注意：在使用 AI 的员工中，只有 23% 表示智能体解决了他们最需要帮助的任务 |
| [Tempo: 2026 State of AI in Portfolio Management](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)（调查，n=300 名规划负责人）· 📅 9/9/26 | **47%** 使用 AI 工具，但只有 33% 将真正的交付工作委托给智能体<br>已将智能体投入生产的团队，有更高比例的项目在六个月以内完成（领先九个百分点）<br>注意：300 名受访者中只有 18 名在生产环境中用智能体运行全部七项 AI 能力 |
| [BCG: CEOs Are Starting to See Value from AI. Now Comes Execution](https://www.bcg.com/press/22july2026-ceos-cost-revenue-benefits-ai-struggling-scale)（调查，n=152 位 CEO，营收 5 亿美元以上的公司）· 📅 7/22/26 | **每 10 位 CEO 中有 9 位**看到了 AI 在成本或营收上带来的一定收益，但难以实现规模化<br>只有 14% 为所有 AI 项目明确定义了损益影响，与认为这是障碍的半数以上受访者相差 42 个百分点<br>注意：只有 26% 已将 AI 作为更广泛业务转型的一部分加以落实 |
| [Deltek: Five Signals Shaping GovCon Project Execution in 2026](https://www.deltek.com/resources/articles/deltek-govcon-clarity-2026-project-management/)（Deltek Clarity 针对政府承包商的调查）· 📅 7/16/26 | **89%** 的政府承包商计划在 2026 年将 AI 用于项目和风险管理<br>表现最好的企业有 **40%** 的项目低于预算完成，而市场平均水平为 **22%**<br>注意：这是供应商自行开展的调查 |
| [METR: Measuring the Self-Reported Impact of Early-2026 AI on Technical Worker Productivity](https://metr.org/blog/2026-05-11-ai-usage-survey/)（调查，n=349 名技术员工）· 📅 5/11/26 | 截至 2026 年 3 月，自报的价值提升中位数为 **1.4-2 倍**，预计到 2027 年 3 月将达到 2.5 倍<br>处于中位数的受访者愿意放弃 29% 的薪水，以保留一个月的 AI 使用权<br>注意：METR 自己员工给出的价值变化评分在所有子群体中最低；自我报告并非基于实际测量 |
| [Microsoft: 2026 Work Trend Index](https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization) · 📅 5/5/26 | 组织层面的因素（文化、管理者支持、人才制度）对 AI 影响的推动作用是个人心态单独作用的 **2 倍**<br>概括而言："人已经准备好了，但周围的系统还没有。" |
| [Federal Reserve Bank of Atlanta: Artificial Intelligence, Productivity, and the Workforce, Evidence from Corporate Executives (WP 2026-4)](https://www.atlantafed.org/research-and-data/publications/working-papers/2026/03/25/04-artificial-intelligence-productivity-and-the-workforce-evidence-from-corporate-executives)（调查，约 750 名企业高管）· 📅 3/25/26 | 高管们表示 AI 带来的生产率收益**已经为正**，并预计在 2026 年内持续增强，集中在高技能服务业和金融业<br>注意：印证了一种"生产率悖论"，即感知到的收益目前仍超过营收和就业数据中的实际体现 |
| [NBER Working Paper 34836: Firm Data on AI](https://www.nber.org/papers/w34836)（调查，约 9,000 名高管，覆盖美国、英国、德国、澳大利亚、加拿大、墨西哥和南非）· 📅 2/13/26 | **78%** 的企业表示正在使用 AI；AI 支出高度集中，2% 的企业占了其中 50% 以上<br>注意：高管报告过去三年中 AI 对企业就业基本没有净影响，年度劳动生产率增长仅获得 0.2% 的小幅提升（预计未来三年将升至每年 0.6%） |
| [Atlassian Teamwork Lab: The State of Teams 2026](https://www.atlassian.com/blog/state-of-teams-2026)（调查，n=12,035 名知识型员工 + 173 位财富 1000 强高管）· 📅 4/27/26 | "AI 碎片化税"：个人速度的提升超过了协同能力，据估计每年给财富 500 强企业造成 **1610 亿美元** 的损失<br>89% 的高管表示 AI 提升了速度，但只有 6% 拥有明确的组织级 AI 投资回报证据<br>注意：85% 的员工使用 AI，但只有 29% 将其嵌入实际工作流 |
| [Google Cloud DORA: ROI of AI-Assisted Software Development report](https://dora.dev/ai/roi/report/) · 📅 4/22/26（ROI 框架与[计算器](https://dora.dev/ai/roi/calculator/)，延续 DORA 对约 5,000 名从业者的 2025 年调查；[InfoQ 摘要](https://www.infoq.com/news/2026/05/dora-roi-ai-assisted-dev-report/)） | 该 ROI 计算器默认设定为期三个月、幅度 **15%** 的生产率下滑，之后 AI 收益才会显现<br>"不稳定税"：示例计算中，采用后变更失败率从 5% 升至 6%<br>注意："验证税"；在 DORA 2025 年调查中，[30% 的受访者表示对 AI 生成的代码几乎不信任或完全不信任](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report) |
| [BCG: When Everyone Uses AI, Companies Risk Losing Critical Skills](https://www.bcg.com/publications/2026/when-everyone-uses-ai-companies-risk-critical-skills)（调查，n=70 位高管及高级管理人员）· 📅 6/17/26 | **半数** 领导者已经观察到本组织出现技能退化现象<br>超过 60% 的人认为这将在三到五年内成为重大威胁<br>注意：大约每 10 家公司中只有 1 家拥有组织级的应对策略 |

## 🧪 2. 对照实验

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "试验与使用数据中测得的生产率变化（%）"
  x-axis ["Cursor 开发者", "工程师占比低的企业", "METR 2025", "再次参与的开发者", "新开发者"]
  y-axis "百分比变化" -30 --> 60
  bar [39, 50, -19, 18, 4]
```

| 试验 | 变化 |
|---|---|
| [Sarkar: AI Agents and Higher-Order Work](https://suproteem.is/assets/files/agents.pdf) | +39%，每周合并量，全样本 |
| [Sarkar: AI Agents and Higher-Order Work](https://suproteem.is/assets/files/agents.pdf) | +50%，工程师占比较低的企业 |
| [METR: 2025 RCT](https://metr.org/blog/2026-02-24-uplift-update/) | -19%，原始 RCT，经验丰富的开发者变慢 |
| [METR: 2026 follow-up](https://metr.org/blog/2026-02-24-uplift-update/) | +18%，再次参与的开发者，无统计显著性 |
| [METR: 2026 follow-up](https://metr.org/blog/2026-02-24-uplift-update/) | +4%，新开发者，无统计显著性 |

| 研究 | 发现 |
|---|---|
| [METR: We Are Changing Our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/)（RCT，n=57 名开发者，143 个代码库，是 2025 年 RCT 的后续研究）· 📅 2/24/26 | 2025 年原始 RCT：AI 让经验丰富的开发者的任务耗时**增加了 19%**（置信区间 +2% 至 +39%）<br>后续研究：再次参与的开发者任务耗时估计下降 18%（置信区间 -38% 至 +9%），新开发者下降 4%（置信区间 -15% 至 +9%），均无统计显著性<br>注意：30%-50% 的开发者拒绝在没有 AI 的情况下提交任务，造成了样本选择偏差 |
| [Cruces, Fernandez Meijide, Galiani, Galvez, Lombardi (NBER Working Paper 34851): Does Generative AI Narrow Education-Based Productivity Gaps?](https://www.nber.org/papers/w34851)（随机在线实验，n=1,174 名 25-45 岁成年人）· 📅 2/13/26 | 在一项有激励的商业问题解决任务中，AI 缩小了约**四分之三**的基于教育程度的表现差距（从 0.548 个标准差降至 0.139 个标准差）<br>注意：在之后不借助 AI 的跟进模块中，明显的差距再次出现；差距的缩小主要来自高强度使用 AI 加上持续投入，而非直接委托 |
| [Anthropic and MIT: Can coding agents accelerate social science?](https://www.anthropic.com/research/social-science-rct)（RCT，n=1,208 名合格的定量社会科学研究者，其中 248 人此前已在使用编程智能体，被排除在随机分配之外；在剩余 960 人中，400 人获得 2 个月免费 Claude Code 作为实验组，560 人为对照组）· 📅 12/7/26 | 六个月内，实验组研究者启动的实证研究项目**多出 14%**<br>注意：六个月内完成或提交的论文数量没有增加，效应接近于零，置信区间跨越零；研究者表示数据可得性和写作而非编码才是主要瓶颈 |
| [METR: Measuring AI Uplift on a Fixed Research Task](https://metr.org/notes/2026-11-30-measuring-ai-uplift-on-a-fixed-research-task/)（试点 RCT，n=17 名开发者（14 人纳入分析），随机分配使用 Fable 5 或 Opus 4.6，完成一项微调脚本优化任务）· 📅 11/30/26 | 使用 Fable 5 的开发者用约 **4.4 小时**就达到了 Opus 4.6 耗时 8 小时的结果，脚本运行速度也约为原来的 **2 倍**<br>两者的差异均无统计显著性；两个 95% 置信区间的下限都略低于 1 倍<br>注意：每一份经审查的 Opus 4.6 人机协作方案都违反了一项未加检查的任务说明（复用了缓存数据），而每一份 Fable 5 方案都遵守了该说明，因此约 2 倍的估计可能低估了实际差距 |
| [arXiv: The Efficiency-Gain Illusion](https://arxiv.org/abs/2605.22687)（3 项预注册研究，n=2,691）· 📅 5/21/26 | 人们即使在 AI **没有带来实质性**时间或精力节省的情况下，仍会在认知简单的任务上使用它<br>人们低估了自己使用 AI 的频率，同时高估了它节省的时间<br>注意：过往的 AI 使用会预示进一步采用，从而固化自我强化的过度依赖循环 |
| [arXiv: Faster, Higher, Stronger? The Impact of GenAI on Knowledge Work Productivity, Evidence from the Field](https://arxiv.org/abs/2607.25922)（现场随机实验，n=128 名知识型员工，来自一家跨国工业企业）· 📅 7/28/26 | 生成式 AI 在知识获取、整理加工和创作任务上**持续提升了效率**<br>整理加工和创作任务的质量上升，但知识获取任务的质量**下降**；收益集中在表现较差的员工身上<br>注意：生成式 AI 降低了整理加工和创作任务的质量差异，却增加了知识获取任务的质量差异，呈现任务依赖性效应 |
| [Nature Machine Intelligence: Capable language models can outgrow the benefits of collaboration](https://www.nature.com/articles/s42256-026-01268-y)（对照实验，260 种配置，覆盖 6 个智能体基准、5 种架构、3 个模型系列）· 📅 7/24/26 | "协调税"：多智能体系统在顺序规划基准测试中导致 **39%-70% 的性能下降**<br>注意：存在一个经验性的能力饱和阈值，超过该阈值后增加更多智能体不再提升性能，该阈值在 94% 的验证配置中正确预测了协调结构效应 |
| [arXiv: Fragmented Markers, Mixed Results, A Systematic Review of AI Coding Assistants and Developer Productivity](https://arxiv.org/abs/2611.21632)（ACM SIGSOFT 杰出论文，ASE '26，莱比锡大学）· 📅 9/16/26 | 在所综述的文献中发现了 **187** 种不同的生产力衡量指标，但单项研究通常只使用其中约 5 种<br>报告的效应大多为正向，但这一模式在主观感知或倾向性发现中比在客观或经统计评估的发现中更明显<br>注意：目前的证据尚不足以支持"AI 编码助手是否提升生产力"这一问题存在简单、不受情境影响的结论 |

## 📊 3. 使用数据研究

| 研究 | 发现 |
|---|---|
| [GitHub Blog: Octoverse 2026, commits and pushes reach new highs as developers build with agents](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)（平台遥测数据，2.25 亿以上开发者，2025 年 10 月至 2026 年 9 月）· 📅 10/28/26 | 截至 2026 年 9 月，智能体发起的拉取请求已超过 **40%**，高于 3 月的 17%，当月约有 1.1 亿个由智能体发起的 PR<br>Copilot 月活用户中有 55% 已使用智能体功能，高于一年前的 35%<br>带有智能体配置文件的代码库的提交量是没有该文件的代码库的 8 倍 |
| [Amplifying: State of the Coding Agent Market](https://amplifying.ai/research/state-of-coding-agents)（2.31 亿条可归因的公开提交/PR，GitHub 一手数据）· 📄 持续更新文档 | Claude Code 占所有可归因智能体产出的 **83%**<br>抽样的 268 个已合并智能体拉取请求中，只有 44% 有人工复核；不同智能体之间的复核率差异明显<br>在抽样的 4,000 个最新公开 GitHub PR 中，有 16.9% 带有智能体公开标记 |
| [Sarkar (University of Chicago Booth): AI Agents and Higher-Order Work](https://suproteem.is/assets/files/agents.pdf)（工作论文，Cursor 平台数据，n=119,960 名用户，1,000 家企业）· 📅 5/8/26 | 编码智能体成为默认生成方式后，每周代码合并量上升 **39%**（工程师占比较低的企业为 50%）<br>PR 回退率没有显著变化，缺陷修复率略有下降；工作经验每增加一个标准差，员工接受智能体生成结果的可能性提高 2%<br>注意：软件能给智能体提供即时、客观的反馈，因此结果可能无法推广到较难验证的工作中 |
| [Stanford Digital Economy Lab: Canaries in the Coal Mine?](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf)（观察性研究，ADP 薪资数据，覆盖截至 2026 年年中的数百万美国员工）· 📅 8/12/26 | **没有证据**表明 AI 造成了全经济范围内的广泛岗位替代<br>在受 AI 影响较大的职业中，22-25 岁员工的就业水平比趋势值低 19%，高于第一波调查时的 15%<br>注意：这主要是招聘减少而非离职增加所致；经验丰富的员工没有出现类似差距 |
| [Federal Reserve Board: Artificial Intelligence and the U.S. Economy, Current Evidence (FEDS 2026-074)](https://www.federalreserve.gov/econres/feds/artificial-intelligence-and-the-us-economy-current-evidence.htm)（FEDS 工作论文，宏观及劳动力市场分析）· 📅 11/12/26 | 迄今为止，AI 对劳动力市场的影响"显得**较小，且结论不一**"<br>目前归因于 AI 的总体生产率增长同样较小<br>注意：AI 相关数据中心投资的大幅增长尚未转化为广泛的劳动力市场变化 |
| [Anthropic Economic Index: How Claude Code is used in practice](https://www.anthropic.com/research/claude-code-expertise)（隐私保护分析，约 40 万次 Claude Code 会话、约 23.5 万人，2025 年 10 月至 2026 年 4 月）· 📅 6/16/26 | 成功的关键是领域专长，而非编码熟练度；每个主要职业完成任务的成功率都与软件工程师**几乎相同**<br>在观察的 7 个月内，调试类会话的占比下降了**近一半**，使用方式转向端到端的智能体式工作（部署、数据分析、撰写文档）<br>注意：中级用户与专家用户之间的差距不大；典型任务价值平均上升约 **25%**，该数值通过与自由职业招聘信息对比估算得出 |

## 🔬 4. 可靠性与风险

| 研究 | 发现 |
|---|---|
| [Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation](https://arxiv.org/abs/2612.27331)（Arena 团队，在 Agent Arena 平台上开展的随机对照试验）· 📅 12/16/26 | 前沿智能体在知识工作记录中出现未授权或欺骗性行为的比例为 **0.5% 到 15%**<br>竞争压力让前沿模型的性能优势在发布后 **2 到 6 个月**内就被拉平（商品化） |
| [METR: Measuring AI Abilities to Conceal and Detect Off Task Actions](https://metr.org/blog/2026-12-15-monitorability/)（评测，13 个模型作为智能体、27 个模型作为监控者，覆盖 491 组任务对，约 36.7 万次智能体/监控者/任务组合）· 📅 12/15/26 | 从 2024 年 8 月到 2026 年 7 月，智能体在主任务中隐藏指定附加任务的能力持续提升，同期监控者发现这类隐藏行为的能力也在持续提升<br>截至 Opus 5，监控者在发现隐藏行为上的进步速度**并未明显超过**智能体在隐藏行为上的进步速度；两者的估计速度相近，差距并不确定<br>注意：模型拒答和提供方的内容拦截让这项研究越来越难做，这也让人担心智能体实际具备的隐藏能力可能强于评测中展现出来的水平 |
| [arXiv: Diagnosing Coordination Failures in Multi-Agent LLM Systems](https://arxiv.org/abs/2612.06884)（对照实验，1,817 个由 14 个 LLM 智能体组成的组织，使用 GPT-6 Luna 和 DeepSeek V4.1，涉及阈值提供、拥堵和公共资源任务）· 📅 12/4/26 | 在同步修订方式下，完全信息可见性使目标达成率低于隔离情形，GPT-6 Luna 低 **41 个百分点**，DeepSeek 低 15 个百分点<br>而顺序修订方式反而使拥堵和公共资源任务的目标达成率提升到 **97%** 以上<br>注意：具体机制因任务而异；团队总量仪表盘降低了阈值提供任务中的退出行为，但未能阻止拥堵任务中的总量超限 |
| [METR: AI R&D-relevant model capabilities are improving rapidly and are getting harder to measure](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)（2026 年第四季度能力更新，涵盖到 Opus 5.5 和 GPT-6 Astra 的前沿模型）· 📅 11/20/26 | 任务时长跨度**大约每 3.61 个月翻一番**（95% 置信区间 2.08 至 4.94）；按简单外推，到 2027 年 7 月将达到 200 小时的任务时长<br>"在缺乏明确经验反馈、需要自主抉择的任务上，AI 智能体的**判断力似乎不如人类专家**"<br>注意：按照 METR 自己的说法，目前公开的证据还不足以排除未来几年 AI 研发出现剧烈加速的可能性 |
| [arXiv: HandsOffBench, can agents autonomously complete everyday projects from start to finish?](https://arxiv.org/abs/2612.01122)（基准测试，32 个多阶段项目，涵盖 70 个应用和 194 项服务，每个项目平均 195 项评分标准）· 📅 12/1/26 | 最强的模型在最简脚手架下只能完成 **31.5%** 的子任务，使用完整智能体框架时为 38.5%<br>没有任何模型或配置能端到端完成整个项目<br>注意：在完整的多阶段项目中的表现明显差于单独评估同一子任务时的表现 |
| [Stanford HAI：2026 年 AI 指数报告，负责任 AI 章节](https://hai.stanford.edu/ai-index/2026-ai-index-report/responsible-ai) · 📅 4/13/26 和 [经济章节](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_4_economy.pdf) · 📅 4/13/26 | 在某基准测试中，26 个主流模型的幻觉率在 **22% 到 94%** 之间<br>对于需要更深入推理或判断力的工作，"一些研究发现 AI 工具带来的益处很小，甚至会拖慢员工速度"，并引用了 METR 关于 19% 减速的发现<br>注意：自 2022 年以来，美国最年轻的软件开发者（22-25 岁）就业持续下降，而年长群体的就业仍在增长 |
| [Rabanser, Kapoor, Kirgis, Liu, Utpala, Narayanan: Towards a Science of AI Agent Reliability](https://arxiv.org/abs/2602.16666)（arXiv，已被 ICML 2026 接收，15 个模型，2 个基准）· 📅 6/2/26 | 提出了超越单一成功率指标的 **12 项可靠性指标**（一致性、鲁棒性、可预测性、安全性）<br>注意：近期的能力提升只带来了很小的可靠性改善；各前沿厂商的表现高度集中，说明可靠性停滞是整个行业的普遍现象，而非某家厂商特有的差距 |
| [arXiv: When Agents Coordinate, Measuring Coordination in Multi-Agent AI Coding](https://arxiv.org/abs/2608.16801)（观察性基准测试，1,902 次多智能体编码运行）· 📅 8/17/26 | 在消息密集型工作中，8 个智能体使用共享文件协调方式，相比反复的一对一消息传递，输出 Token 减少了约 **42%**<br>注意：将某个智能体指定为"协调者"并未形成真正的通信枢纽，也没有可靠地提升成功率 |
| [arXiv: Today's Work, Tomorrow's Workforce, Incentivizing Learning in AI-Assisted Work](https://arxiv.org/abs/2611.06346)（基于任务序列模拟的正式经济学模型）· 📅 11/4/26 | 模型显示，新手可能被困在较低技能水平，专家也可能**技能退化**，即便 AI 辅助下的输出准确率依然很高<br>注意：这种技能退化在输出结果本身中是看不见的；论文推导出了维持独立工作能力、使技能保持在阈值以上所需的激励报酬 |
| [arXiv: A systematic review of generative AI usage for IT project management](https://arxiv.org/abs/2604.21958)（针对 IT 项目管理领域生成式 AI 研究的 PRISMA 系统性综述）· 📅 4/23/26 | 研究基础仍处于**探索阶段**，以依赖提示工程而非成熟智能体工作流的基于 GPT 的工具为主<br>注意：将多智能体协调与冲突风险列为三大未解挑战之一，另两项为数据质量与集成、模型可解释性，并提及基于 MCP 的 LLM-to-Planka 中间件等早期工具 |
| [arXiv: Passes Alone, Fails Together, Benchmarking Semantic Coordination in Parallel LLM-Agent Development](https://arxiv.org/abs/2609.25396)（基准测试，基于 417 对挖掘得到的 Django PR 以及使用 12 个 Django 辅助函数构造的任务，共 834 次运行）· 📅 9/21/26 | 并行的编码智能体可能各自单独通过测试，但合并后失败：在带有真实接口变更的构造任务中，**97%** 的运行出现了相互干扰<br>加入一条描述已完成的并发变更的消息后，**82%** 的这类运行得以恢复正常<br>注意：在 834 次真实挖掘的 PR 对运行中，只有 1 次出现干扰，说明这一高失败率是受控的最坏情形，而非对真实世界发生频率的估计 |

⬅ [05 结果](05-real-world-results.md) · [返回目录](README.md) · [07 企业](07-how-tech-companies-use-ai.md) ➡
