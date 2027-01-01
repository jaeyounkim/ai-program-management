# 🗂 按项目管理任务划分的 AI 资源

按 PM 要完成的工作而非供应商来组织的最佳公开资料。下表列出了每项任务的首选项；同一部分内的先后顺序并不代表排名。其他页面已经介绍过的条目只做链接，不重复介绍。不确定该把什么交给 AI？请参阅[委派地图](00-ai-era-project-management.md#-4-该交给-ai-做什么委派地图)。

下图说明该从哪里看起：沿着符合你需要的分支走即可。

```mermaid
flowchart TD
  Q{"你需要什么？"}
  Q -->|"某项任务的工具"| A["查看下表中的<br/>首选项"]
  Q -->|"实操方法"| B["打开第 02 页<br/>实践者工作流"]
  Q -->|"该把什么交给 AI"| C["查看第 00 页的<br/>委派地图"]
```

## 🎯 速览：每项任务的首选工具

| PM 任务 | 首选 |
|---|---|
| 📐 [规划与排期](#-1-规划与排期) | [Motion: AI Task Manager](https://www.usemotion.com/features/ai-task-manager) |
| 🔢 [估算](#-2-估算) | [EstimAI: AI Story Point Estimator (Atlassian Marketplace)](https://marketplace.atlassian.com/apps/2215915680/estimai-ai-story-point-estimator) |
| ⚠ [风险与 RAID 管理](#-3-风险与-raid-管理) | [RAIDLOG.com: AI-powered RAID log](https://raidlog.com/ai/) |
| 📣 [状态与高管汇报](#-4-状态与高管汇报) | [AI Prompt Library for Project Managers: Status Reporting](https://projectmanager.co/ai/prompts) |
| 🗣 [干系人沟通](#-5-干系人沟通) | [RACI for AI Agents: Why Nobody Uses the Veto](https://projectprofitsystem.substack.com/p/raci-gap-ai-agents) |
| 🎙 [会议：议程、纪要、待办事项](#-6-会议议程纪要待办事项) | [Copilot vs Gemini vs Zoom AI Companion: Who Sees Notes?](https://www.laxis.com/blog/built-in-ai-meeting-notes-compared/) |
| 📋 [需求与 PRD](#-7-需求与-prd) | [Productboard: The Best AI Tools for Writing Product Specs, Ranked and Tested](https://www.productboard.com/blog/ai-tools-for-writing-product-specs/) |
| 👥 [资源与产能规划](#-8-资源与产能规划) | [Smartsheet: The 9 Best Capacity Planning Software in 2026](https://www.smartsheet.com/content/best-capacity-planning-software) |
| 🔗 [依赖关系跟踪](#-9-依赖关系跟踪) | [Teamhood: 13 Best Dependency Management Tools in 2026](https://teamhood.com/project-management/project-management-software-with-dependencies/) |
| 🔁 [变更请求](#-10-变更请求) | [AI for Change Request Analysis and Impact Assessment](https://projectmanagementformula.com/ai-change-request-analysis-impact/) |
| 🔄 [复盘与经验总结](#-11-复盘与经验总结) | [TeamRetro: AI in Agile Project Management, What Teams Need to Know](https://www.teamretro.com/blog/ai-agile-project-management/) |
| 🎯 [OKR 与组合优先级排序](#-12-okr-与组合优先级排序) | [Planisware: Top 8 OKR and Strategy Execution Tools for 2026](https://planisware.com/resources/planisware-hub/okr-strategy-execution-software) |
| 📑 [采购、RFP 与供应商管理](#-13-采购rfp-与供应商管理) | [Glean: Top 7 AI Tools for Streamlining RFP Responses in 2026](https://www.glean.com/perspectives/top-7-ai-tools-for-streamlining-rfp-responses-in-2026) |
| 🛡 [PM 的治理与负责任 AI 规则](#-14-pm-的治理与负责任-ai-规则) | [PMI: The Standard for AI in Portfolio, Program and Project Management](https://www.globalprojectleader.co.uk/2026/06/pmi-releases-first-global-standard-for-applying-ai-in-project-management/) |
| ✍ [PM 的提示词库与模板](#-15-pm-的提示词库与模板) | [aj-geddes: Project Management AI Prompts](https://aj-geddes.github.io/useful-ai-prompts/categories/project-management/) |

## 📑 目录

1. [规划与排期](#-1-规划与排期)
2. [估算](#-2-估算)
3. [风险与 RAID 管理](#-3-风险与-raid-管理)
4. [状态与高管汇报](#-4-状态与高管汇报)
5. [干系人沟通](#-5-干系人沟通)
6. [会议：议程、纪要、待办事项](#-6-会议议程纪要待办事项)
7. [需求与 PRD](#-7-需求与-prd)
8. [资源与产能规划](#-8-资源与产能规划)
9. [依赖关系跟踪](#-9-依赖关系跟踪)
10. [变更请求](#-10-变更请求)
11. [复盘与经验总结](#-11-复盘与经验总结)
12. [OKR 与组合优先级排序](#-12-okr-与组合优先级排序)
13. [采购、RFP 与供应商管理](#-13-采购rfp-与供应商管理)
14. [PM 的治理与负责任 AI 规则](#-14-pm-的治理与负责任-ai-规则)
15. [PM 的提示词库与模板](#-15-pm-的提示词库与模板)

## 📐 1. 规划与排期

Microsoft 的 Planner Agent（倒排计划、状态报告、任务执行）已在 [03](03-built-in-agents.md) 中介绍，此处不再重复。

| 资源 | 关键信息 |
|---|---|
| [Atlassian: Team '26 founder update, Agents in Jira reaches general availability](https://www.atlassian.com/blog/company-news/founder-update-team-26) · 📅 5/6/26 | Agents in Jira 现已全面上线（GA）：AI 智能体可以被指派 Jira 问题，在评论中被 @提及，并在状态变更时自动介入，每一步操作都记录在完整的审计记录中<br>预置智能体包括 Work Item Planner（把 Epic 拆分为工作项）和 Blocker Checker（通过自动化规则标记被阻塞的工作）<br>Rovo 使用情况：财富 500 强企业中有 **75%**、Atlassian 企业客户中超过 **90%** 在使用，上个月共有 **1400 万次** Rovo 辅助操作 |
| [Atlassian: Usage-based pricing, AI value with predictability and control](https://www.atlassian.com/blog/company-news/expanded-usage-based-pricing) · 📅 9/1/26 | Rovo AI 智能体用量（包括 Agents in Jira）的按量计费已于 **12/3/26** 开始：每个组织每月有统一的额度池，超出部分按**每 Credit 0.01 美元**（每 1,000 个 10 美元）收费，除非管理员设置了消费上限<br>每位用户的每月额度因套餐而异：Standard **25 个 Credit**、Premium **70 个**、Enterprise **150 个**，在整个组织内汇总使用，每月刷新，不结转（[Atlassian: How Rovo credits work](https://support.atlassian.com/rovo/docs/rovo-usage-limits/)）<br>基础 AI 交互每次计费事件消耗 **10 个 Credit**；Rovo Search、行内摘要和连接器索引保持免费且不设上限 |
| [Asana: AI Teammates, Agents Ready to Work with Your Team](https://asana.com/resources/ai-teammates-overview) · 📅 3/17/26 | 专业智能体直接嵌入 Asana 工作流（而非侧边聊天窗口），通过读取 Work Graph 获取任务、依赖关系、审批和交接之间的共享上下文<br>面向市场营销、IT 和运营，截至 3/17/26 提供 **21 个开箱即用的智能体**（截至 10/22/26 已增至 **30 多个**，见 [03](03-built-in-agents.md#-1-工作管理)），另附一个无代码构建器用于自定义 Teammate<br>Morningstar 案例研究：一项人类需要**一到两周**才能完成的战略分析工作，AI Teammate 在**数小时**内即可完成 |
| [Motion: AI Task Manager](https://www.usemotion.com/features/ai-task-manager) · 📄 持续更新文档 | [定价](https://www.usemotion.com/pricing)：Pro AI 版**每座席每月 19 美元**，Business AI 版每座席每月 29 美元，均按年计费；提供免费试用<br>按优先级、截止日期和依赖关系自动排期，**每天重新优化数百次**<br>[把任务 A 设为任务 B 的阻塞项](https://www.usemotion.com/help/project-management/task/task-scheduling-faq)后，Motion 总会优先安排任务 A |
| [Reclaim.ai (from Dropbox): Smart Meetings and AI Tasks](https://reclaim.ai/features/smart-meetings) · 📄 持续更新文档 | [**免费至每席位每月 22 美元**](https://reclaim.ai/pricing)（按年计费）；[2024 年 8 月被 Dropbox 收购](https://reclaim.ai/blog/dropbox-acquires-reclaim)<br>[四级优先级系统](https://help.reclaim.ai/en/articles/4292868-using-priorities-to-control-how-tasks-get-scheduled)（P1 紧急到 P4 低）会在截止日期前自动占用日历时间，并[把较长的任务拆分为多个时段](https://reclaim.ai/features/tasks)<br>[支持 MCP](https://help.reclaim.ai/en/articles/17507556-mcp-overview-use-reclaim-in-your-ai-tools)，因此 Claude、ChatGPT 或任何 MCP 客户端都能读取和修改日程 |
| [PathHub AI: Critical Path Method, 2026 guide](https://pathhub.ai/en/knowledge/critical-path.html) · 📅 2/17/26 | 根据用自然语言写的项目描述计算依赖关系和各阶段工期，省去手动绘制网络图的步骤<br>仅凭描述即可生成阶段、任务和排序，并估算工期 |
| [monday.com: How project management teams use monday AI agents](https://monday.com/blog/ai-agents/how-project-management-teams-use-monday-ai-agents/) · 📅 8/30/26 | 面向 PM 工作的现成智能体包括依赖与风险映射智能体（映射依赖关系，在受阻链条拖慢进度前就发现它们）和项目规划智能体（根据团队产能生成完整计划，包括任务、负责人和里程碑）<br>每个智能体操作都会被记录、受权限控制，并可在上线前先在模拟模式中测试<br>这延续了 monday.com [3/11/26 的平台举措](https://monday.com/newsroom/announcements/welcomes-ai-agents)：让 AI 智能体直接注册并与人类并肩工作，而不仅仅通过集成接入 |
| [Critical path method (CPM): steps, float, examples](https://asana.com/resources/critical-path-method) · 📅 2/14/26 | 对浮时和关键路径计算的实操讲解，这正是 AI 排期工具如今自动完成的内容；可作为非 AI 基准，用来核查 AI 输出是否合理 |

## 🔢 2. 估算

| 资源 | 关键信息 |
|---|---|
| [EstimAI: AI Story Point Estimator (Atlassian Marketplace)](https://marketplace.atlassian.com/apps/2215915680/estimai-ai-story-point-estimator) · 📄 持续更新文档 | **免费**，需自备 OpenAI 或 Anthropic API 密钥<br>读取 Jira 问题、子任务、设计截图、Figma 画框（frame）、关联的 Confluence 规格和需求梳理记录，并给出带推理过程的估算<br>根据各团队自身已完成工作的历史记录进行校准，支持单任务和 Epic 两种估算模式，可一键写回 Jira |
| [LLMs for agile effort estimation: a post-mortem study](https://link.springer.com/article/10.1007/s00766-026-00463-y)（Requirements Engineering）· 📅 6/2/26 | 在 **12 个用户故事**上对比 **10 个 LLM 与 42 名开发者**：以实际工作量为准，人和若干 LLM 的准确度相近<br>一些小模型（40 亿到 80 亿参数）给出的结果模式不一致：模型规模比推理能力更重要 |
| [Story Point Estimation Using Large Language Models (arXiv)](https://arxiv.org/html/2603.06276v1) · 📅 3/6/26 | 在 4 个 LLM 和 16 个软件项目上，**零样本 LLM 的表现优于用 80% 数据训练的监督式深度学习模型**<br>少样本提示（给出少量示例）能进一步提升预测效果<br>比较判断（哪一项工作量更大）对 LLM 来说并不比直接预测故事点更容易 |
| [AI for Project Estimation: a 2026 guide](https://doitify.com/technology/ai-for-project-estimation/) · 📅 8/13/26 | 数十年的研究显示，即使估算工具在不断改进，**平均工作量超支约 30%** 的情况依然存在<br>最具价值的用法：基于历史数据的类比估算、基于速率的冲刺预测、蒙特卡洛工期区间<br>经验法则：好的 AI 估算是带明确假设的区间，而不是单一数字 |

## ⚠ 3. 风险与 RAID 管理

| 资源 | 关键信息 |
|---|---|
| [RAIDLOG.com: AI-powered RAID log](https://raidlog.com/ai/) · 📄 持续更新文档 | AI 风险生成器根据用自然语言写的项目描述提出建议风险清单，每条都附带可能的影响、概率和建议的补救措施<br>供应商明确表示，AI 生成的风险只是供团队扩展的起点，不能替代结构化的风险规划 |
| [Atlassian: Assess potential risks to your changes with Ops Expert](https://support.atlassian.com/jira-service-management-cloud/docs/assess-potential-risks-to-your-changes-with-rovo-ops/) · 📄 持续更新文档 | AI 风险评估（由 Rovo 驱动，原名 "Rovo Ops"）仅在 Jira Service Management 的**高级版和企业版**计划中提供<br>给出总体风险等级（**低、中或高**），附带叙述性摘要和置信度评分，涵盖技术和运营两个风险维度<br>将同一服务**过去 90 天内**被拒绝的变更标记为风险升高的信号 |
| [RAID in Project Management: Why It Matters and How AI Is Changing It](https://taskray.com/blog/raid-project-management-ai/) · 📅 5/31/26 | 认为 AI 正把 RAID 从静态的跟踪文档，转变为动态的运营智能层：AI 系统能实时发现问题，并增加传统 RAID 流程在大规模场景下从未能有效提供的预测能力 |

```mermaid
flowchart TD
  A["Jira Service Management 中的变更请求<br/>（高级版或企业版计划）"] --> B["Ops Expert 评估变更风险"]
  B --> C["技术风险"]
  B --> D["运营风险"]
  C --> E["总体风险等级：低 / 中 / 高，<br/>附带叙述性摘要和置信度评分"]
  D --> E
  E --> G["变更经理审核并决策"]
```

实操方法：[02 实践者工作流](02-practitioner-workflows.md)

## 📣 4. 状态与高管汇报

| 资源 | 关键信息 |
|---|---|
| [AI Prompt Library for Project Managers: Status Reporting](https://projectmanager.co/ai/prompts) · 📄 持续更新文档 | 可直接复制的"周状态报告"提示词：输入进度/预算偏差、里程碑、未解决问题和待决策事项，输出带 RAG 评级的结构化高管报告<br>报告包含以下部分：总体状态、已完成工作、进度/预算摘要、未解决问题、风险、待决策事项、下阶段优先事项<br>还涵盖风险识别、干系人沟通、范围文档、会议管理和资源分析方面的提示词 |
| [Smartsheet: new AI agents and Agentic Workflows at ENGAGE 2026](https://www.smartsheet.com/content-center/news/smartsheet-adds-new-ai-agents-integrations-and-security-advancements-engage) · 📅 11/4/26 | Agentic Workflows 把用自然语言提出的请求（例如每周项目摘要，或风险与依赖关系检查）变成自动交付结果的**定期任务**<br>Creation Agent 根据目标构建工作表、仪表板、报告和自动化；Integration Agent 仍处于早期访问阶段 |
| [SWARECO: Building an AI project manager on Claude Managed Agents](https://www.swareco.com/blog/ai-project-manager-claude-managed-agents) · 📅 9/17/26 | 一手搭建经验：该智能体更新 Jira 工单、回答交付相关问题，并在**每个工作日早上**发布状态更新，由 **536 行** Ruby 代码支撑<br>经验教训：让智能体自己阅读 Slack 讨论串，而不是给它一份摘要；为每个会话设置花费上限 |
| [ServiceNow: AI-Generated Project Status Reports](https://www.servicenow.com/community/spm-articles/ai-status-reports-generate-complete-project-status-report-with/ta-p/3517292) · 📅 3/31/26 | 分析实时的 Strategic Portfolio Management 项目数据，生成完整的状态报告<br>包含通过自定义计算得出的预测性 RAG 健康指标和一份高管摘要 |
| [Microsoft Support: Generate automatic status reports with Planner Agent](https://support.microsoft.com/en-us/planner/copilot/generate-automatic-status-reports-with-planner-agent) · 📄 持续更新文档 | 计划必须已与 Microsoft 365 群组共享，且至少有 **10 个任务**，"报告"标签页才会生成内容<br>报告部分包括高管摘要、风险与阻碍以及已完成事项；报告长度可选简明、标准或详细<br>输出内容会在 Loop 画布中打开供直接编辑，每个计划保留**最近生成的 10 份报告** |

实操方法：[02 实践者工作流](02-practitioner-workflows.md)

## 🗣 5. 干系人沟通

| 资源 | 关键信息 |
|---|---|
| [RACI for AI Agents: Why Nobody Uses the Veto](https://projectprofitsystem.substack.com/p/raci-gap-ai-agents)（Dieter Zibert）· 📅 9/1/26 | 以 PMI 的规则为基础，即智能体可以担任执行人（Responsible），但**绝不能担任问责人（Accountable）**：明确指出必须由人工批准的确切节点（对于干系人状态更新，是在**发送前**）<br>如果团队说不出由谁批准、在哪一步停下，智能体只在沙盒中起草，不在实际工作流中执行操作<br>按风险分级审核：对外或代价高的输出一律拦下审核，常规输出抽样检查，反复出错时扩大抽样 |

## 🎙 6. 会议：议程、纪要、待办事项

关于哪种模型最适合会议转录和纪要（说话人识别、本地与云端对比），请参阅 [08](08-models-for-program-management.md#-b11-会议纪要与记录)。

| 资源 | 关键信息 |
|---|---|
| [Copilot vs Gemini vs Zoom AI Companion: Who Sees Notes?](https://www.laxis.com/blog/built-in-ai-meeting-notes-compared/) · 📅 11/16/26 | Microsoft 365 Copilot 附加组件按年付费**每用户每月 30 美元**（商业版 21 美元，促销价 18 美元至 12/31/26）；Teams Premium（10 美元）即可获得会议回顾，但没有 Copilot 聊天；Zoom AI Companion 对付费 Workplace Pro 及以上版本免费<br>以设置为切入点的对比：Gemini 的纪要默认发给受邀的内部来宾，Zoom 的摘要始终发给主持人和指定收件人，Copilot 让你自己的聊天保持私密，但会向有许可证的受邀者开放共享的会议回顾<br>逐个平台说明了管理员的关闭入口：Teams 管理中心、Google 管理控制台、Zoom 管理中心 |
| [Google Workspace: "Take notes for me" and transcripts expand to 25 languages](https://workspaceupdates.googleblog.com/2026/12/take-notes-for-me-and-meeting-transcripts-in-Google-Meet-expand-to-25-languages.html) · 📅 12/8/26 | Google Meet 的纪要、转录和录制字幕在网页端、移动端和 Meet 硬件上从 **8 种扩展到 25 种语言**，前提是相应功能受支持<br>没有新增管理员控制项：对于启用了 Gemini for Meet 的符合条件的版本，"Take notes for me" 仍**默认开启**，请检查你的设置 |
| [Evaluating AI Meeting Summaries with a Reusable Cross-Domain Pipeline](https://arxiv.org/abs/2604.21345)（arXiv）· 📅 4/23/26 | **114 场会议**、三个模型：最高平均准确度为 **0.583**（gpt-4.1-mini），准确度差距在统计上不显著<br>gpt-5.1 在完整性（**0.886**）和覆盖度（**0.942**）上领先：审核摘要时要核对准确性，而不只是查遗漏 |
| [Granola vs Otter vs Fireflies for Meeting Notes in 2026](https://nemosapp.com/tools/granola-vs-otter-vs-fireflies-2026/) · 📅 5/22/26 | **Granola 每月 18 美元**：没有机器人加入通话，录音和转录都在本地设备上完成，你自己输入笔记，AI 负责补全空缺<br>**Otter.ai** 每月 300 分钟免费，付费套餐按月计费为 Pro 每用户 16.99 美元、Business 每用户 30 美元，按年计费为每用户每月 Pro 8.33 美元、Business 19.99 美元（[Otter pricing](https://otter.ai/pricing) · 📄 持续更新文档）：实时共享转录，付费版还带日历机器人<br>**Fireflies.ai** 有限免费，专业版每用户 10 美元，商业版每用户 19 美元：日历机器人会把摘要推送到 Salesforce、HubSpot、Notion、Slack |
| [Otter.ai product page](https://otter.ai/) · 📄 持续更新文档 | 将自己定位为超越记笔记的"对话式知识引擎"：Otter AI Chat 可以搜索所有历史会议和已连接的应用，回答问题并起草跟进内容和报告 |
| [Granola product page](https://www.granola.ai/) · 📄 持续更新文档 | 仅通过电脑音频录制（没有会议机器人），可在 Zoom、Google Meet、Teams 及其他任何会议应用中使用<br>新增 MCP 接口，让其他 AI 工具和智能体也能使用会议上下文 |

实操方法：[02 实践者工作流](02-practitioner-workflows.md)

## 📋 7. 需求与 PRD

| 资源 | 关键信息 |
|---|---|
| [Productboard: The Best AI Tools for Writing Product Specs, Ranked and Tested](https://www.productboard.com/blog/ai-tools-for-writing-product-specs/) · 📅 6/2/26 | 把这个领域分为三类：PRD 生成器（模板化、引导式）、通过提示词改造的通用 AI 写作助手，以及具备持久组织记忆的 PM 专用智能体<br>其自有工具 Productboard Spark 使用 "Guided Jobs"（引导式任务）一步步带领 PM 完成 PRD 创建，并展示每条生成需求背后的来源和推理过程<br>值得借鉴的评估标准：输出质量与 PM 专属结构、跨会话上下文保留、原生 Jira/Notion/Confluence 集成、SOC 2/SSO/数据训练政策、定价与团队可扩展性 |
| [Figr: 5 Best AI PRD Generators for Product Teams in 2026](https://figr.design/blog/ai-prd-generator) · 📅 4/5/26 | 快速推荐：灵活起草用 ChatGPT 或 Claude，专用 PRD 工作流用 ChatPRD，产品知识存放在 Notion 时用 Notion AI，PRD 需要与现有产品、用户流程和原型保持关联时用 Figr<br>推荐的五步工作流：先把证据和假设分开，在写正文前先让模型指出缺口，生成文档的同时生成流程，与设计和工程一起评审，让决策始终与 PRD 保持关联 |

- 上文的 Productboard Spark 和 Figr 是 PRD 专用的推荐；Jira 用户故事和 Backlog 条目请参阅 [03](03-built-in-agents.md)。

## 👥 8. 资源与产能规划

| 资源 | 关键信息 |
|---|---|
| [Resource Guru: Your AI can now make changes](https://resourceguruapp.com/blog/product-updates/mcp-write) · 📅 12/14/26 | ChatGPT、Claude 和其他 MCP 工具现在不仅能回答问题，还能预订、移动和拆分工作，并记录休假；**所有套餐均包含**（甘特图和工时记录需要更高级别套餐）<br>管理员可选择 Off、Read Only 或 Read and Make Changes；该版本发布后创建的账户**默认允许修改**<br>AI 只拥有你本人的权限，删除和发送邮件前会先预览，并记录预订变更 |
| [Smartsheet: The 9 Best Capacity Planning Software in 2026](https://www.smartsheet.com/content/best-capacity-planning-software) · 📅 4/14/26 | 定义了需要核查的功能集：产能规则（工时、时区、休假）、按百分比或工时分配/预订、能提前标出分配过多/不足的利用率视图、基于角色和技能的人员安排、场景规划<br>入围名单：Float（拖拽式，能感知休假）、Forecast（人员配置和工作量平衡）、Kantata 和 Scoro（利用率与利润挂钩）、Saviom（基于技能的场景测试） |
## 🔗 9. 依赖关系跟踪

| 资源 | 关键信息 |
|---|---|
| [Teamhood: 13 Best Dependency Management Tools in 2026](https://teamhood.com/project-management/project-management-software-with-dependencies/) · 📅 10/24/26 | Teamhood 和 ClickUp 都支持跨项目任务的依赖关系，当前置任务延迟时，后续任务的日期会自动变动（在 Teamhood 中，**一次撤销即可还原整个移动**）<br>monday.com 仅在企业版计划中支持跨项目依赖，并用红色标出日期冲突；Asana 支持跨项目的"被阻塞于"关系，但未说明日期是否会联动调整<br>逐一比较了滞后/提前时间、跳过周末/假期以及带浮时的关键路径，在相信任何 AI "自动重排"的说法之前，这份清单很有参考价值 |
| [Major: Governed AI agents for project management](https://www.major.build/blog/ai-agents-project-management)（供应商）· 📅 9/29/26 | 依赖关系检查：在**依赖它的工作开始前**标记尚未解决的前置条件，并写明涉及的任务<br>快照、差异和阈值交给普通代码处理；模型只用于处理可能暗示存在阻塞的评论以及撰写草稿<br>起步时只授予读取和起草权限；范围、日期和人员配置变更由指定的审批人签字确认 |
## 🔁 10. 变更请求

| 资源 | 关键信息 |
|---|---|
| [ONES: How to Use AI-Assisted Change-Impact Analysis While Keeping Approval With Human Reviewers](https://ones.com/blog/how-to-use-ai-assisted-change-impact-analysis-while-keeping-requirements-approval-decisions-with-human-reviewers-in-2026/) · 📅 12/2/26 | 可直接复制的 **8 步**评审工作流：设定已批准的基线、检查关联关系、由 AI 总结变更、生成候选影响清单、由专家逐一核实候选项、处理遗留问题、提交证据供人工审批者决定并记录理由，然后更新受影响的计划、任务和测试<br>附带一个以账户锁定需求变更为例的完整评审实例，以及常见失败模式的排查清单（总结了错误的版本、漏掉了依赖关系、让 AI 自行批准） |
| [ClickUp: A Major ClickUp Launch Brings Video Creation, Personal Software, and Workflows](https://clickup.com/news/clickup-epic-ai-release) · 📅 11/19/26 | Agent Workflows 功能让团队定义 Brain² 或 Super Agent 需要遵循的步骤，**包括必需的审核和人工批准**，之后流程才能继续<br>每次运行都会记录其输出结果、每个步骤耗费的时间，以及消耗的 AI Credits，方便团队查看以往的运行记录<br>工作流既可以从现成的模板开始，也可以针对具体任务单独搭建 |
| [AI for Change Request Analysis and Impact Assessment](https://projectmanagementformula.com/ai-change-request-analysis-impact/) · 📅 4/9/26 | 介绍了 AI 如何将拟议变更与当前预算和时间表进行交叉核对，自动估算成本/进度影响，而不是由 PM 手动重新计算后再提交给变更控制委员会 |
```mermaid
flowchart TD
  A[对比已批准版本和拟议版本] --> B[检查相关需求、设计、工作项和测试是否已关联]
  B --> C[AI 总结变更并提出候选影响]
  C --> D[专家对每个候选项标记为已确认、不受影响或待解决，并附证据]
  D --> E[为每个待解决项指定负责人]
  E --> F{人工审批人决策，并记录依据}
  F --> G[更新受影响的计划、任务和测试]
```

步骤依据 [ONES: AI-assisted change-impact analysis](https://ones.com/blog/how-to-use-ai-assisted-change-impact-analysis-while-keeping-requirements-approval-decisions-with-human-reviewers-in-2026/) · 📅 12/2/26

## 🔄 11. 复盘与经验总结

| 资源 | 关键信息 |
|---|---|
| [TeamRetro: AI in Agile Project Management, What Teams Need to Know](https://www.teamretro.com/blog/ai-agile-project-management/) · 📅 7/16/26 | 引用 AI4Agile Practitioners Report 2026：**83%** 的敏捷从业者如今都在使用 AI 工具，但 **55%** 的人用于 AI 的工作时间占比不超过 10%，只有 15% 的人接受过正式培训<br>指出了"速度悖论"：对照研究显示 AI 完成某些开发任务**快 55%**，但一项涵盖 2.11 亿行代码的研究发现，随着 AI 采用率上升，代码**重复率翻了两番**，METR 2025 年的试验发现，对经验丰富的开源开发者而言没有产出收益：使用 AI 的任务反而**多花了 19% 的时间**（见 [06](06-evidence-and-limits.md)）<br>借用 Dave West 在"Scrum Master 2.0"主题演讲中提出的四种参与模式：*with* AI（与 AI 协作）、*through* AI（通过 AI）、*to* AI（面向 AI）和 *of* AI（属于 AI） |
| [Glitter: Lessons Learned vs Retrospective, Complete Guide 2026](https://www.glitter.io/blog/knowledge-sharing/lessons-learned-retrospective) · 📅 1/12/26 | 引用 PMI 的研究，**78% 的高绩效组织报告项目成功率更高**，这些组织都正式记录项目知识，以此作为值得用 AI 辅助自动化经验总结记录的基准依据 |

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "各来源给出的比例与效应（%）"
  x-axis ["使用 AI 工具", "AI 时间占比低", "任务更快", "经验总结成功率"]
  y-axis "百分比" 0 --> 100
  bar [83, 55, 55, 78]
```

| 数据 | 来源 |
|---|---|
| 83% 使用 AI，55% 用于 AI 的时间占比不超过 10% | [TeamRetro](https://www.teamretro.com/blog/ai-agile-project-management/) |
| 某些开发任务快 55%；重复率翻两番（+300%，未列入图表） | [TeamRetro](https://www.teamretro.com/blog/ai-agile-project-management/) |
| 78% 的高绩效组织称记录经验总结后成功率更高 | [Glitter](https://www.glitter.io/blog/knowledge-sharing/lessons-learned-retrospective) |

## 🎯 12. OKR 与组合优先级排序

| 资源 | 关键信息 |
|---|---|
| [Planisware: Top 8 OKR and Strategy Execution Tools for 2026](https://planisware.com/resources/planisware-hub/okr-strategy-execution-software) · 📅 6/23/26 | Planisware 是自适应项目管理与报告领域的 **Gartner 魔力象限领导者**，约有 **600 家**机构在使用<br>将 AI 驱动的组合优先级排序、资源规划和场景分析内置于单租户架构中<br>Profit.co 的 AI 助手可在几秒内生成 OKR 草案，并另外与超过 **100 个**业务应用集成 |
| [monday.com: AI Project Portfolio Management Software](https://monday.com/w/use-cases/ai-portfolio-management-software) · 📄 持续更新文档 | 把每一项进行中的举措都关联到战略目标和 OKR，让管理者看清哪些项目创造的价值最大<br>AI Risk Analyzer 智能体会扫描整个组合，查找错过的里程碑、依赖冲突和分配过度的情况，并发出升级提醒<br>Portfolio Reporting Agent 定期生成高管状态报告；付费计划为每席位每月 **9 美元**、**12 美元**和 **19 美元**（基础版、标准版、专业版，按年计费） |
| [Profit.co: Athena AI, built into the OKR platform](https://www.profit.co/) · 📄 持续更新文档 | 把一句大白话的目标（"提高营收"、"按时交付"）转化为带负责人、目标值和检查节奏的可衡量目标<br>供应商引用的数据：**72% 的领导者**说不出公司三项战略优先事项，即便在高绩效机构中，也有 **43% 的项目**与战略不一致 |

关于企业级组合优先级排序供应商，请参阅 [8](#-8-资源与产能规划) 中的资源规划资料（Smartsheet）。

实操方法：[02 实践者工作流](02-practitioner-workflows.md)

## 📑 13. 采购、RFP 与供应商管理

| 资源 | 关键信息 |
|---|---|
| [Glean: Top 7 AI Tools for Streamlining RFP Responses in 2026](https://www.glean.com/perspectives/top-7-ai-tools-for-streamlining-rfp-responses-in-2026) · 📅 12/8/26 | 评测了 **7 个类别**的 AI RFP 工具：工作型 AI 平台、以检索为先的响应管理、以生成为先的标书撰写、政府专用平台、智能体式工作流平台、标书质检工具、轻量起草工具<br>建议用三项具体指标衡量 ROI，并在全面推广前先在一份真实的、已在进行中的 RFP 上试点<br>有依据（检索增强）的生成是减少标书内容幻觉的关键手段 |
| [Strutter AI: launch release notes](https://strutterai.com/releases/2026-02-28) · 📅 2/28/26 | 正式发布：AI 根据用自然语言描述的采购需求，起草完整 RFP（章节、加权问题、评分标准）<br>每份供应商回复都会**自动打出 1 到 5 分**，按问题重要性加权，评审人可一键覆盖评分，随后 AI 会推荐最佳供应商并说明其优缺点<br>供应商查看 RFP 无需账号（使用带令牌的链接），只有提交回复时才需要 |
| [AutogenAI: 10 Best RFP Software in 2026](https://autogenai.com/blog/10-best-rfp-software-to-save-time-win-more-deals-in-2026/) · 📅 3/13/26 | 从撰写质量、ROI、实施难易度、安全性、上线支持和协作能力几方面对比 **10 款**标书平台 |

## 🛡 14. PM 的治理与负责任 AI 规则

| 资源 | 关键信息 |
|---|---|
| [PMI: PMI Publishes World's First Global Standard for AI in Project Work](https://www.globalprojectleader.co.uk/2026/06/pmi-releases-first-global-standard-for-applying-ai-in-project-management/) · 📅 6/15/26 | PMI 发布的 **《项目组合、项目群与项目管理人工智能标准》（Standard for Artificial Intelligence in Portfolio, Program, and Project Management）**，是首个经 ANSI 批准的 AI 项目工作全球标准，提出 **8 项指导原则**和 **5 个绩效领域**，并涵盖完整的 AI 举措生命周期<br>围绕人类监督（human-in-the-loop）设计：人类判断、治理和问责制始终居于核心地位，而非把 AI 当作纯技术性工作<br>PMI 会员可免费下载电子版；非会员需支付 74.95 美元 |
| [Wrike Launches Workmates: Governed AI Colleagues That Coordinate Complex Work](https://aithority.com/ai-machine-learning-projects/wrike-launches-workmates-governed-ai-colleagues-that-coordinate-complex-work-across-teams-and-tools/)（AiThority）· 📅 12/16/26 | 每个 Workmate 都拥有自己的企业身份、受限权限范围和完整的审计记录，变更上线前可选择人工审批<br>Wrike 自己的研究显示：只有 **48%** 的 AI 输出无需额外补充业务背景即可直接使用；较早建立正式治理机制的组织，对 AI 投资回报的信心**几乎翻倍**<br>PMO 用例：跨项目收集实时里程碑、工作负载和依赖关系，以标记风险并自动起草高管状态报告 |
| [NIST: AI Risk Management Framework / draft SI RMF 2.0](https://www.nist.gov/itl/ai-risk-management-framework) · 📅 12/9/26 | NIST 于 **12/9/26** 发布了对其 2023 年 AI 风险管理框架的更新草案（现名为超级智能风险管理框架，SI RMF 2.0 草案）；公众意见征询期至 **2/8/27**<br>在定稿之前，原版 AI RMF 1.0（2023 年）及其配套 Playbook 仍是目前的自愿性参考依据，其围绕四项职能构建，PMO 可将其对应到风险登记册：治理（Govern）、梳理（Map）、度量（Measure）、管理（Manage） |
| [NIST AI RMF crosswalk documents](https://airc.nist.gov/airmf-resources/crosswalks/) · 📄 持续更新文档 | NIST 的对照表页面列出了一份由 **Microsoft** 编写的 AI RMF 到 ISO/IEC 42001 对照表，并非 NIST 自己编写；NIST 说明收录对照表并不代表背书<br>将 AI RMF 1.0 的 Govern、Map、Measure、Manage 各子类别映射到 ISO/IEC FDIS 42001（42001:2023 的最终草案）对应的条款，适用于同时运行这两套框架的项目 |
| [NIST CAISI: AI Agent Standards Initiative](https://www.nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure) · 📅 2/17/26 | 美国政府首个针对 **AI 智能体**标准的计划：聚焦互操作性和安全性 |

## ✍ 15. PM 的提示词库与模板

| 资源 | 关键信息 |
|---|---|
| [aj-geddes: Project Management AI Prompts](https://aj-geddes.github.io/useful-ai-prompts/categories/project-management/) · 📄 持续更新文档 | **15 条免费、经过测试的提示词**，对应 PMI/敏捷/PRINCE2 框架：项目章程生成器、风险登记册管理器、敏捷冲刺规划器、干系人沟通规划器、里程碑规划顾问、资源分配优化器、范围变更分析器、复盘引导器<br>每条提示词都列出了测试过的模型（Claude 3+、GPT-4+），复制使用前可先检查兼容性 |
| [ProjectManager.co: AI Prompt Library for Project Managers](https://projectmanager.co/ai/prompts) · 📄 持续更新文档 | 按任务分类（状态汇报、风险识别、干系人沟通、范围文档、会议管理、资源分析）<br>每条提示词都给出需要填写的具体输入字段，以及可直接复制的完整提示词文本 |
| [GitHub: aakashg/pm-prompt-library](https://github.com/aakashg/pm-prompt-library) · 📄 持续更新文档 | **25 条免费、经过测试的提示词**，覆盖核心 PM 工作流<br>可在 ChatGPT、Claude 及任何 LLM 中使用，采用复制、粘贴、再自定义的格式 |
| [APMIC: AI Project Manager Toolkit, 50 Prompts for RAID, Status, Risk and Stakeholders](https://apmic.org/blogs/ai-project-manager-toolkit-50-prompts-for-raid-status-risk-amp-stakeholders) · 📅 11/18/26 | **50 条免费、可直接复制的提示词**，无需注册<br>按 RAID 日志、状态汇报、风险分析和干系人更新分类 |
| [Project Management Formula: How to Build a Prompt Library for Your PM Team](https://projectmanagementformula.com/build-prompt-library-pm-team/) · 📅 4/9/26 | 介绍如何运营一个**共享的、带版本管理的团队提示词库**，而不是各自使用个人提示词<br>避免每个 PM 都重新发明状态、风险和干系人相关的提示词 |

⬅ [00 从这里开始](00-ai-era-project-management.md) · [返回目录](README.md) · [02 工作流](02-practitioner-workflows.md) ➡
