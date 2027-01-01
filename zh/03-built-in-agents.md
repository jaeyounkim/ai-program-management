# 🤖 PM 工具中的内置 AI 智能体

智能体已经内置在 PM 工具本身中，而不是后期外挂：每家厂商的原生智能体为 PM 做了什么，需要什么套餐，以及局限在哪里。

下图说明你用的工具在本页哪一部分介绍，每部分举几个例子。

```mermaid
flowchart LR
    A["你的团队<br/>用哪款工具？"]
    A --> W["第 1 部分：工作管理<br/>Jira、Asana、Linear、Wrike"]
    A --> O["第 2 部分：办公套件<br/>Microsoft 365、Google、Zoom"]
    A --> P["第 3 部分：企业级 PPM<br/>Planview、Clarity、ServiceNow"]
    A --> C["第 4 部分：协作<br/>GitHub、Teams、Miro"]
```

## 🎯 速览

| 发现 | 来源 |
|---|---|
| 所有 Notion 页面中约 **50%** 现在由智能体创建，今年 AI 使用量增长 **9 倍**，MCP 调用量增长约 **60 倍** | [The next era of Notion](https://www.notion.com/blog/the-next-era-of-notion) · 📅 11/5/26 |
| 有 Asana AI Teammate 参与的任务，明确负责人的可能性是其他任务的 **3.2 倍**，设定截止日期的可能性是其他任务的 **2.6 倍** | [Asana AI Teammates overview](https://asana.com/resources/ai-teammates-overview) · 📅 3/17/26 |
| Linear 的 Review Agent 在 **3,913** 个客户 PR 中（2026 年 11 月基准测试）发现了其他智能体遗漏的 **85%** 问题，其中 **97%** 得到确认属实 | [Linear Reviews](https://linear.app/reviews) · 📄 持续更新文档 |
| 一项独立测试发现，Jira 中 Rovo 智能体的 **7 次运行中有 2 次**编造了事实，包括虚构的姓名和被篡改的百分比 | [Independent test: Rovo agents in Jira](https://simplify-software.org/blog/rovo-agents-jira) · 📅 11/14/26 |
| 在一项针对含阻塞任务的小项目、覆盖 6 款工具的实测中，**Wrike 的定时智能体漏掉了** Wrike Copilot 发现的**阻塞项**（由厂商开展的测试） | [11 AI PM tools, tested](https://www.zite.com/blog/ai-project-management-tools) · 📅 12/20/26 |

## 📊 对比矩阵

| 工具 | PM 智能体 | 状态/报告智能体 | 官方 MCP | 所需套餐 |
|---|---|---|---|---|
| [Planview](#-3-企业级-ppm) | Anvi、PM Agent、Backlog Agent | ✅ PM Agent（状态、阻塞项、站会） | ✅ Anvi MCP 服务器 | ❌ 未说明 |
| [Wrike](#-1-工作管理) | Risk Status Reporter、Triaging、Intake、Agent Builder | ✅ Risk Status Reporter | ✅ Wrike MCP 服务器 | External Workmates：Business 及以上套餐 |
| [Teamwork.com](#-1-工作管理) | Scout、Flo | ✅ Flo（面向客户的状态报告） | ❌ 未说明 | ❌ 未说明 |
| [Zoom](#-2-办公套件) | Custom AI Companion 智能体和工作流构建器 | ⚠ 工作流可生成报告，没有专门命名的状态智能体 | ✅ Zoom MCP 服务器 | ❌ 未说明 |
| [Atlassian Rovo](#-1-工作管理) | Jira Delivery Agent、Triage Agent、Release Notes Drafter、OKR Generator、Coding Agent | ✅ Release Notes Drafter / Decision Director | ✅ Atlassian Rovo MCP | Standard/Premium/Enterprise 已正式发布；自 12/3/26 起按使用量计费额度 |
| [Asana](#-1-工作管理) | Status Reporter、Workflow Optimizer、Sprint Coach、Decision Tracker、Data Quality Manager、30+ 个预构建 Teammate | ✅ Status Reporter | ✅ Asana MCP 服务器 | Starter **$10.99**/Advanced **$24.99** 每用户/月，含 5 次 AI 请求；超出部分按量计费每次 **$0.60** |
| [ClickUp](#-1-工作管理) | Brain²（Artifacts、仪表板、语音） | ✅ Project Status Reporter（智能体模板） | ✅ 通过 MCP 提供的 Live Artifacts | Status Reporter：付费版 ClickUp Brain |
| [Smartsheet](#-1-工作管理) | Creation、Data Quality、Automations、Integration（早期访问）、Smart Assist | ❌ 没有专门命名的状态智能体 | ✅ Smartsheet MCP 服务器 | ❌ 未说明 |
| [Notion](#-1-工作管理) | Notion Agent、Notetaker | ❌ 没有专门命名的状态智能体 | ✅（MCP 调用量增长约 60 倍） | ❌ 未说明 |
| [Linear](#-1-工作管理) | Workbench、Review Agent、Signals、Autopilot、Linear Agent | ⚠ Autopilot 涵盖项目跟踪，但不是专门的状态智能体 | ✅（通过 MCP 提供的 Linear Agent） | Review Agent 按次付费 |
| [monday.com](#-1-工作管理) | Expert Agents、Agent Builder、智能体目录 | ❌ 未说明 | ✅ monday.com MCP | ❌ 未说明 |
| [Microsoft 365](#-2-办公套件) | Planner Agent、Autopilot | ✅ Planner Agent 状态报告 | ✅ Planner MCP 服务器（Work IQ API） | 已正式发布，包括基础版 Planner 套餐；状态报告需要 Microsoft 365 Copilot 许可证 |
| [Microsoft Teams](#-4-协作) | Agentic Users、Facilitator、Teams Phone Agent | ⚠ Facilitator 总结会议内容，而非项目状态 | ✅ Facilitator 通过 MCP 连接 | ❌ 未说明 |
| [Google Workspace Gemini](#-2-办公套件) | Gemini agent、团队自建的"minis" | ❌ 没有专门命名的状态智能体 | ✅ Google Workspace MCP 服务器 | 符合条件的 Business Starter、Business Standard 或 Business Plus 套餐（须由管理员启用） |
| [ServiceNow SPM](#-3-企业级-ppm) | Otto for SPM、Demand Management AI Specialist | ❌ 未说明 | ✅ ServiceNow MCP 服务器 | Foundation、Advanced 或 Prime AI 层级（功能因层级而异） |
| [Workday](#-3-企业级-ppm) | Workforce Management Agent（人员配置/排班，非 PM 资源调配） | ❌ 未说明 | ✅ Workday Agent-Ready Tools（MCP） | ❌ 未说明 |
| [Salesforce Agentforce](#-3-企业级-ppm) | 项目群管理智能体（Nonprofit Cloud） | ❌ 未说明 | ✅ Salesforce Hosted MCP Servers | Agentforce for Nonprofit |
| [Broadcom Clarity](#-3-企业级-ppm) | 可配置 AI 智能体、将 Saved Views 用作 AI 数据来源 | ⚠ Saved Views 可用于生成报告 | ✅ Clarity MCP 服务器 | ❌ 未说明 |
| [GitHub Copilot](#-4-协作) | Coding agent、Agent Merge | ❌ 面向开发，而非 PM 状态 | ✅ GitHub MCP 服务器 | Copilot Pro、Pro+、Business 或 Enterprise（适用于 Linear 的云端智能体） |
| [Azure DevOps](#-4-协作) | Copilot Cowork 待办事项列表分诊 | ❌ 未说明 | ✅ Azure DevOps MCP 服务器 | ❌ 未说明 |
| [Miro](#-4-协作) | Flows、Sidekicks、Connectors | ❌ 未说明 | ✅ 扩展版 MCP | ❌ 未说明 |
| [Lucid](#-4-协作) | Process Agent | ❌ 未说明 | ✅ MCP 服务器 | ❌ 未说明 |

## 📑 目录

1. [🗂 工作管理](#-1-工作管理)
2. [🏢 办公套件](#-2-办公套件)
3. [📈 企业级 PPM](#-3-企业级-ppm)
4. [💬 协作](#-4-协作)

## 🗂 1. 工作管理

| 来源 | 智能体为 PM 做了什么 |
|---|---|
| **monday.com** · [Introducing partner plugins and 300+ connectors for Gemini agent](https://cloud.google.com/blog/topics/partners/introducing-partner-plugins) (Google Cloud) · 📅 12/9/26 | monday.com 是 Google Gemini 智能体的 20 多家发布合作伙伴插件之一（与 Atlassian、Linear、Smartsheet、ServiceNow、Workday 并列）<br>让 Gemini 可以搭建看板、创建/分配任务、提取项目状态报告、构建表单，范围限定在用户本身可见的内容内（[UC Today](https://uctoday.com/in-brief/monday-com-plugs-into-google-s-gemini-agent-as-a-launch-partner)，📅 12/9/26）<br>延续 monday.com 此前推出的 [Gemini Enterprise 智能体](https://cloud.google.com/blog/products/ai-machine-learning/partner-built-agents-available-in-gemini-enterprise)（📅 4/22/26），可搭建看板、汇总更新并触发自动化 |
| **Linear** · [The new Linear](https://linear.app/releases/2026) · 📅 12/9/26<br>[Linear Reviews](https://linear.app/reviews) · 📄 持续更新文档<br>[Review Agent docs](https://linear.app/docs/review-agent) · 📄 持续更新文档 | Workbench（需手动开启的测试版）是一个云端 IDE，可用于启动、引导和审查 Linear Code、Codex、Cursor、Devin 或自定义智能体<br>Review Agent（测试版）根据产品意图和既往决策检查 PR，按每次审查计费（Standard 版 **$0.98**，Deep 版 **$2.60**）；其 2026 年 11 月基准测试覆盖 **3,913** 个客户 PR，发现了其他智能体遗漏的 **85%** 问题，其中 **97%** 得到确认属实，**72%** 在合并前被修复<br>Signals（候补名单）从反馈中发现反复出现的客户问题；Autopilot（分诊、项目、PR 跟进）仍处于"即将推出"阶段，尚未正式发布 |
| **Linear** · [Linear Documents](https://linear.app/changelog/2026-12-03-linear-documents) · 📅 12/3/26 | Linear Agent（或通过 MCP 连接的智能体）起草、整理并持续更新公司文档<br>Loops 更名为 Automations，新增试运行以及 Slack/webhook 触发器 |
| **Linear** · [Introducing Linear Agent](https://linear.app/changelog/2026-03-24-introducing-linear-agent) · 📅 3/24/26 | 直接内置于 Linear、随处可用的原生助手<br>回答问题，创建/更新 Issue<br>将重复性工作流保存为可复用的技能 |
| **Linear** · [Linear Agent docs](https://linear.app/docs/linear-agent) · 📄 持续更新文档 | 被委派的 Issue 仍以人类为主要负责人，智能体作为协作者加入<br>编码会话会从安全的云端沙箱中返回一个草稿 Pull Request |
| **Smartsheet** · [Smartsheet Launches Plugin for Gemini Agent](https://www.smartsheet.com/content-center/news/smartsheet-launches-plugin-google-clouds-gemini-agent) · 📅 12/9/26 | 基于 Smartsheet MCP 服务器构建<br>加入 Execution Graph 上下文和内置技能，使 Gemini 能够起草报告、标记有风险的项目并更新实时表格<br>保留基于角色的权限和操作日志 |
| **Smartsheet** · [Smartsheet adds new AI agents](https://www.smartsheet.com/content-center/news/smartsheet-adds-new-ai-agents-integrations-and-security-advancements-engage) · 📅 11/4/26 | 新的 AI 智能体正式发布：Creation Agent 和 Data Quality Agent<br>Integration Agent 处于早期访问阶段 |
| **Smartsheet** · [AI Vision](https://www.smartsheet.com/ai) · 📄 持续更新文档 | Smart Assist 对话式智能体可以在掌握你全部工作上下文的情况下回答问题、标记风险，并构建新的表格和工作流 |
| **ClickUp** · [Project Status Reporter agent](https://clickup.com/brain/agents/templates/listings/project-status-reporter) · 📄 持续更新文档 | 现成的 Super Agent 模板，可根据实时工作区数据撰写可直接发给干系人的状态报告<br>需要付费版 ClickUp Brain |
| **ClickUp** · [ClickUp Release 4.11: Artifacts](https://feedback.clickup.com/changelog) · 📅 12/4/26 | Brain 可以根据提示词或文件构建可运行的应用、仪表板、落地页或演示文稿<br>Live Artifacts 通过 MCP 与 ClickUp 及已连接的应用保持同步<br>支持评论、版本恢复、发布和可复用模板 |
| **ClickUp** · [Independent review: ClickUp Brain limits](https://www.eesel.ai/blog/clickup-brain) · 📅 9/27/26 | 知识库高度集中在项目相关文件上，缺少来自支持工单或 wiki 的上下文<br>用户反映性能延迟、界面笨拙，AI 功能偶有故障<br>由竞争性 AI 客户支持厂商 eesel AI 发布 |
| **ClickUp** · [ClickUp gives Brain agentic capabilities](https://siliconangle.com/2026/05/12/exclusive-clickup-endows-brain-assistant-agentic-capabilities/) · 📅 5/12/26 | Brain² 在一个订阅下自动在 Claude、ChatGPT 和 Gemini 之间路由<br>新增跨会话的持久记忆<br>专有压缩技术将每用户运营成本降至约 **$0.91**（文章未说明对应的时间段） |
| **ClickUp** · [Talk to Brain²](https://clickup.com/brain/voice) · 📄 持续更新文档 | 与 Brain² 工作区助手进行免提双向语音对话，内容基于当前打开的列表、任务和文档 |
| **Teamwork.com** · [Meet Scout and Flo](https://www.teamwork.com/blog/ai-teammates/) · 📅 12/3/26 | Scout 减少跨项目的噪音信息，参加会议，生成摘要和行动要点<br>Flo 自动生成面向客户的项目健康状态报告 |
| **Notion** · [Now in beta: Custom Blocks](https://www.notion.com/releases/2026-12-16) · 📅 12/16/26 | Notion Agent（或已连接的编码智能体）根据提示词，基于实时工作区数据构建自定义区块、数据库视图或全屏交互页面<br>目前处于测试版 |
| **Notion** · [Introducing: Notion Notetaker](https://www.notion.com/releases) · 📅 12/1/26 | 内置会议记录助手可转写通话、总结并提取待办事项，在 Zoom/Google Meet 上标注发言人<br>将这些上下文提供给用户已连接的智能体 |
| **Notion** · [The next era of Notion](https://www.notion.com/blog/the-next-era-of-notion) · 📅 11/5/26 | CEO Ivan Zhao 表示：所有 Notion 页面中约**一半**现在由智能体创建<br>今年 AI 使用量增长 **9 倍**，MCP 调用量增长约 **60 倍** |
| **Notion** · [Agents, rebuilt to do more for less](https://www.notion.com/releases/2026-10-19) · 📅 10/19/26 | Notion Agents 获得了自己的计算机和浏览器，上下文管理更智能<br>新增"Review for me"安全检查模式<br>可以持续处理一项任务长达 **24 小时** |
| **Notion** · [Notion Agent](https://www.notion.com/help/notion-agent) · 📄 持续更新文档 | 按需调用的个人 AI 队友，权限范围限定在用户本人权限内，可根据工作区和已连接应用的上下文创建/编辑页面和数据库 |
| **Airtable** · [Introducing Airtable's Fall Release](https://www.airtable.com/articles/fall-release) · 📅 10/21/26 | Airtable Canvas（公开测试版）：智能体读取实时 Base，提出方案，并以品牌主题为基础，围绕该数据构建自定义应用、仪表板和演示文稿<br>Omni 2.0（第一方智能体）已在所有套餐上正式发布<br>Omni 可导入杂乱文件（电子表格、图片、PDF），构建数据模型，并一次性配置自动化和 AI 字段 |
| **Atlassian Rovo** · [Introducing the Jira Triage Agent](https://www.atlassian.com/blog/jira/introducing-jira-triage-agent) · 📅 12/16/26 | 利用 Teamwork Graph 和团队自定义规则，把非结构化的传入请求（Slack 消息、Loom 缺陷报告、收到的工单）转化为结构化、带优先级并已路由的工作项<br>可在单个工作项或看板列上运行，24/7 处理新流入的请求<br>对已启用 Rovo 的 Jira Cloud 客户开箱即用；管理员设置自主程度以及哪些操作需要人工审批 |
| **Atlassian Rovo** · [What's new in Atlassian, week of 7 December](https://www.gocapable.com/blog/whats-new-atlassian-7-december-2026)（Capable） · 📅 12/7/26 | Rovo 智能体现在可以**按计划或由事件触发**运行，自 12 月起陆续推出（在 Studio 中添加触发器），适用于每周一汇总某个空间的变更等任务<br>无人值守运行会消耗 Rovo 额度，且大多数组织默认开启按量付费 |
| **Atlassian Rovo** · [Independent test: Rovo agents in Jira](https://simplify-software.org/blog/rovo-agents-jira) · 📅 11/14/26 | **7 次独立测试运行中有 2 次**编造了事实，包括虚构的姓名和被篡改的百分比 |
| **Atlassian Rovo** · [Jira launch notes: Agents in Space Settings](https://jirareleases.atlassian.com/) · 📄 持续更新文档 | 空间管理员可在同一页面查找并启用 Atlassian、自定义 Studio 和 Marketplace 智能体，并查看每个智能体的触发条件<br>管理员可添加空间专属上下文，并设置自主控制和自动审批规则 |
| **Atlassian Rovo** · [Factory brings autonomous coding work into Jira](https://www.atlassian.com/blog/jira/factory-in-jira) · 📅 10/27/26 | Jira 工作项可以交给 Factory 的 Droid 编码智能体处理<br>通过 Atlassian MCP 拉取 Jira/Confluence 上下文，在已配置的环境中执行任务，并将结果写回 Issue |
| **Atlassian Rovo** · [The Atlassian platform is for multiplayer human-agent work](https://www.atlassian.com/blog/company-news/team26-europe-ai-platform) · 📅 10/6/26<br>[Atlassian MCP brings more of your work within reach of any AI agent](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) · 📅 10/6/26 | 在 Team '26 Europe 上发布的 AMP（Agentic Multiplayer Protocol）为 Jira/Confluence/Loom/Bitbucket 中的每个智能体提供归属明确的身份、限定范围的权限、共享上下文和可审查的审计记录<br>重建后的 Atlassian MCP 拥有 **220+** 个工具，在相同的 Jira/Confluence 工作上，相比上一版本最多可节省 **25%** 的 Token（Atlassian 使用 Claude 模型进行的自有基准测试）<br>MCP 现在每天的调用量超过 **1500 万**次；Teamwork Graph 包含 **2,500 亿+** 条连接 |
| **Atlassian Rovo** · [Atlassian's usage-based pricing: AI value with predictability and control](https://www.atlassian.com/blog/company-news/expanded-usage-based-pricing) · 📅 9/1/26 | 新的 Rovo 额度计量（Chat、Jira Coding Agent、Teamwork Graph 查询）自 **12/3/26** 起改为按使用量计费<br>大多数付费云端套餐已内置额度；需要更多的团队可以升级、预付额度或按量付费<br>内联摘要、改写和 Rovo Search 保持免费 |
| **Atlassian Rovo** · [How Rovo credits work](https://support.atlassian.com/rovo/docs/rovo-usage-limits/) · 📄 持续更新文档 | 每用户每月包含的额度：Standard 为 **25** 个，Premium 为 **70** 个，Enterprise 为 **150** 个（Jira/Confluence）；Service 和 Teamwork Collection 的额度是上述的 10 倍<br>额度在组织层面汇总，不会结转；自 12/3/26 按使用量计费生效后，超出部分按每额度 **$0.01** 计费<br>Rovo Search、摘要和单产品查询保持免费 |
| **Atlassian Rovo** · [Agents are in Confluence](https://www.atlassian.com/blog/confluence/new-agents-in-confluence) · 📅 8/10/26 | 在任意 Confluence 页面中 @ 某个智能体，即可让它创建、编辑、评论、打标签、设置状态、构建白板或数据库<br>同样的智能体可以通过 Atlassian Rovo MCP，从 Claude、Cursor、ChatGPT 或 IDE 中对实时页面进行读写 |
| **Atlassian Rovo** · [Agents in Jira reaches GA](https://community.atlassian.com/forums/Jira-articles/Introducing-Agents-in-Jira/ba-p/3194583) · 📅 5/6/26 | 在 Jira 中可以将工作项分配给 Rovo 或第三方智能体<br>遵循现有的项目权限和审批流程<br>已对所有 Jira Cloud 的 Standard、Premium、Enterprise 套餐正式发布 |
| **Atlassian Rovo** · [From agent sprawl to seamless alignment](https://www.atlassian.com/blog/rovo/ai-agents-in-jira) · 📅 2/25/26 | 智能体常驻在 Jira 中，拥有和团队成员相同的上下文<br>在被分配、被 @ 提及，或由工作流状态变化自动触发时接手任务 |
| **Atlassian Rovo** · [Out-of-the-box agents](https://support.atlassian.com/rovo/docs/atlassian-agents/) · 📄 持续更新文档 | Jira Delivery Agent、Release Notes Drafter、Content Reviewer、Decision Director、OKR Generator，另有一个 Coding Agent 可从云端沙箱中发起 Pull Request |
| **Atlassian Rovo** · [Automate Rovo agents](https://support.atlassian.com/rovo/docs/agents-in-automations/) · 📄 持续更新文档 | 在 Jira 自动化规则中运行智能体 |
| **Asana** · [Bring AI Teammates into your rules](https://forum.asana.com/t/bring-ai-teammates-into-your-rules/1164142) · 📅 12/16/26<br>[Find and reference AI Meeting recaps](https://forum.asana.com/t/find-and-reference-ai-meeting-recaps-more-easily/1164396) · 📅 12/17/26 | 规则现在可以将某个步骤交给现有的 AI Teammate，任务描述在规则中可见<br>AI Meeting recaps 可按会议名称搜索（不支持按转录文本搜索），并可在任务、评论或 Dash 聊天中 @ 提及 |
| **Asana** · [Asana pricing](https://asana.com/pricing) · 📄 持续更新文档<br>[Asana's agents now work outside Asana, and every request is billed](https://theinference.org/article/asana-s-agents-now-work-outside-asana-and-every-request-is-billed) · 📅 12/7/26 | Starter（**$10.99**/用户/月）和 Advanced（**$24.99**/用户/月）现每用户每月附带 5 次 AI 请求，每个账户上限 50 次（Enterprise 为 250 次）<br>一次 AI 请求指 Teammate 或 Asana Dash 成功完成的一个工作单元；失败、超时或取消的工作不计费<br>超出部分预付费每次 **$0.50**，或按量付费每次 **$0.60** |
| **Asana** · [Asana Q3 2026 Release](https://asana.com/inside-asana/asana-q3-2026-release-ai-teammates) · 📅 10/22/26<br>[Asana AI Teammates overview](https://asana.com/resources/ai-teammates-overview) · 📅 3/17/26 | AI Teammate 库扩展到 **30+** 个预构建 Teammate<br>预构建的 Status Reporter、Data Quality Manager、Workflow Optimizer、Decision Tracker 和 Sprint Coach 以具名团队成员的身份存在于项目中<br>有 Teammate 参与的任务，明确负责人的可能性是其他任务的 **3.2 倍**，设定截止日期的可能性是其他任务的 **2.6 倍** |
| **Asana** · [AI Studio](https://asana.com/product/ai/ai-studio) · 📄 持续更新文档 | 面向需求分诊、优先级排序和资源建议的无代码 AI 工作流 |
| **Asana** · [Project Analyzer](https://forum.asana.com/t/ai-teammates-project-analyzer-find-the-right-teammate-for-the-work-already-in-your-project/1150477) · 📅 9/21/26 | 分析项目中已有的工作内容，推荐合适的现有 AI Teammate，或提议一个围绕该项目上下文配置的新 AI Teammate |
| **Asana** · [AI Teammates: collaborative AI agents](https://help.asana.com/s/article/ai-teammates?language=en_US) · 📄 持续更新文档 | 在 Starter、Advanced、Enterprise 和 Enterprise+ 套餐中作为附加项提供；管理员可通过 AI-requests 许可开关按用户开启或关闭 AI Teammates |
| **monday.com** · [Updates from Elevate '26](https://monday.com/blog/product/elevate-26-ai-workspace-updates/) · 📅 11/3/26 | 组织级智能体目录：任何团队构建的智能体都对组织内所有人开放，从任意平台引入的智能体会与 monday.com 自有智能体一起被管理，并像其他用户一样工作 |
| **monday.com** · [AI Agents on monday.com](https://support.monday.com/hc/en-us/articles/33347027353746-AI-Agents-on-monday-com) · 📄 持续更新文档 | 预构建的 Expert Agents（CRM 线索/销售）以及一个无代码的 Agent Builder |
| **Basecamp** · [Connect Basecamp with AI tools](https://basecamp.com/updates) · 📅 11/3/26 | 官方的 ChatGPT、Claude、Grok 连接器让用户自己的助手可以在现有权限范围内搜索项目、总结对话、创建待办事项、填充卡片表 |
| **Trello** · [The Board Should Work For You](https://www.atlassian.com/blog/trello/the-board-should-work-for-you) · 📅 7/30/26 | AI 可以根据一句自然语言目标，构建一整块包含列表和卡片的看板（默认私密）<br>读取卡片标题/描述，自动生成可编辑的步骤清单<br>支持自然语言截止日期，并由日历联动的 AI 为 5 天内到期的卡片自动预留专注时间 |
| **Wrike** · [Wrike 推出 Workmates：协调跨团队、跨工具复杂工作的受治理 AI 同事](https://www.wrike.com/newsroom/wrike-launches-workmates-governed-ai-colleagues-that-coordinate-complex-work-across-teams-and-tools/) · 📅 12/16/26<br>[Wrike research: one-third of AI time savings go to review](https://www.wrike.com/newsroom/wrike-research-finds-one-third-of-ai-time-savings-go-to-reviewing-and-correcting-generated-work/) · 📅 12/2/26 | Workmates 是拥有自身企业身份的受治理 AI 智能体（具名档案、Wrike 席位、受限权限，每个操作都有日志记录），团队中任何人都可以像指派同事一样给它们分配工作<br>面向制造、专业服务、营销和 PMO 提供预构建 Workmates，另有对话式构建器可创建自定义版本<br>可跨 Wrike、CRM、ERP 及其他应用承接工作<br>Wrike 委托开展的一项针对 700 名领导者的调查显示：**48%** 的 AI 产出无需大幅返工即可使用，节省时间中的 **34%** 耗费在检查和修正上 |
| **Wrike** · [What's New in Wrike: November 2026](https://help.wrike.com/hc/en-us/articles/40857339401362-What-s-New-in-Wrike-November-2026) · 📅 11/23/26 | External Workmates（Wrike Labs，Business 及以上套餐）以拥有专属账户的同事身份加入工作区，可跨空间读取上下文<br>评估项目风险，将会议纪要总结为结构化任务，把创意简报转化为项目<br>在 Labs 阶段，需要 Claude Managed Agents |
| **Wrike** · [Wrike Launches AI Agents](https://www.wrike.com/newsroom/wrike-launches-ai-agents-delivering-six-days-of-output-in-a-five-day-work-week/) · 📅 2/5/26 | 三个开箱即用的智能体正式发布：Risk Status Reporter、Triaging、Intake<br>无代码的 Wrike Agent Builder<br>治理机制将部署权限限定给空间管理员，并允许用户查看智能体的推理过程 |
| **Wrike** · [Wrike Introduces Conversational AI Agent Builder](https://www.wrike.com/newsroom/wrike-introduces-conversational-ai-agent-builder-alongside-a-series-of-platform-updates/) · 📅 7/9/26 | 任何用户都可以用自然语言描述来构建并部署端到端的自定义工作流自动化，无需提示词工程经验 |
| **Coda** · [Coda becomes Superhuman Docs](https://www.edtechinnovationhub.com/news/coda-becomes-superhuman-docs-as-ai-collaboration-features-roll-out) · 📅 7/9/26 | Docs AI 在掌握团队上下文的情况下直接在文档内操作：总结迭代进展、创建项目追踪表、根据会议纪要起草决策记录、构建请求受理工作流<br>[Superhuman Docs 中的智能体](https://blog.superhuman.com/introducing-agents-in-superhuman-docs/)（📅 12/2/26）在新页面或表格变更等触发条件下自动唤醒，承接 @ 提及的任务，并在无人打开文档时继续工作 |

**同一个阻塞任务测试，六款工具。**[Zite's hands-on test](https://www.zite.com/blog/ai-project-management-tools)（📅 12/20/26）在一个包含三项任务的项目中放入一项正在等待 API 密钥的任务，并让每款 AI 做一次状态或阻塞项检查。Zite 销售竞争产品，并将自己排在第一位。

| 工具 | 实际表现 |
|---|---|
| ClickUp Brain | 标记出了阻塞项，但前提是它已写入任务描述（首次尝试一个也没发现） |
| Asana Dash | 起草了一份**有风险**状态更新，标记出被阻塞且未分配的任务以及负责人缺口 |
| monday.com Sidekick | 标记出了该问题；还添加了一个没人要求的 AI 列 |
| Notion AI | 将该任务列为因等待 API 密钥而阻塞 |
| Wrike | Copilot 标记出了该问题；新的每周智能体在一次模拟运行中**漏掉了它**（读取了状态，跳过了描述） |
| Jira Rovo | 经过 **2** 次停下等待审批后标记出了该问题；起初不顾所要求的状态，将所有任务都创建在 To Do 中 |

下图概括表中这项由厂商进行的测试：同一个阻塞任务，各工具分别如何处理。

```mermaid
flowchart TD
    A["三项任务，其中一项<br/>在等待 API 密钥"] --> B["让每款 AI 做一次<br/>状态或阻塞项检查"]
    B --> F["标出了阻塞：Asana、Notion、<br/>monday.com、Jira Rovo<br/>（经过 2 次审批停顿后）"]
    B --> L["ClickUp：写进任务描述后<br/>才标出"]
    B --> W["Wrike：Copilot 标出了，<br/>每周智能体在模拟运行中漏掉了"]
```

## 🏢 2. 办公套件

| 来源 | 智能体为 PM 做了什么 |
|---|---|
| **Google Workspace Gemini** · [Bringing the Gemini agent and new admin controls to Google Workspace Business plans](https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html) · 📅 12/16/26 | 面向企业的 Gemini（即该智能体，配合新的管理控制）现已在管理员完成一次性启用后，纳入符合条件的 Business Starter/Standard/Plus 套餐，无需单独购买许可证（12/16/26 至 2027 年 1 月分批上线）<br>Business Standard/Plus 用户可在 Gmail、Docs、Drive、Calendar、Chat 私信、Workspace Studio 中使用该智能体，共享上下文并支持计划任务<br>发布时 Google Vault、数据驻留（Data Regions）和自助式 Takeout 尚不支持该功能 |
| **Google Workspace Gemini** · [Welcome to the agentic workspace](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace) · 📅 12/9/26 | Gemini 智能体接收一个目标（而非一步步的指令），并跨 Gmail、Docs、Sheets、Slides、Drive 完成多步骤工作<br>"Minis"是由团队自建的智能体，拥有自己的 Workspace 身份、邮箱、Drive 和日历<br>新的管理控制台让 IT 部门可以在一个控制面上管理智能体、模型和支出 |
| **Microsoft 365** · [What can you do with Planner Agent in Copilot?](https://support.microsoft.com/en-us/planner/what-can-you-do-with-planner-agent-in-copilot) · 📄 持续更新文档<br>[Status reports with Planner Agent](https://support.microsoft.com/en-us/planner/copilot/generate-automatic-status-reports-with-planner-agent) · 📄 持续更新文档 | **计划任务跟进提醒**可找出你在电子邮件、聊天和会议中可能遗漏的工作，注明来源，并且只将你选择的内容保存到 Planner<br>**状态报告**适用于至少包含 **10** 个任务的共享基础版和高级版计划；生成报告需要 Microsoft 365 Copilot 许可证 || **Microsoft 365** · [Introducing unified tasks and plans for Copilot and Microsoft 365](https://techcommunity.microsoft.com/blog/plannerblog/introducing-unified-tasks-and-plans-for-copilot-and-microsoft-365/4573958) · 📅 11/18/26 | 在一个基于 Azure 的统一底座上，将 Outlook、Teams、Planner、Loop 和 Copilot 中的计划统一起来，定价不变<br>新增 Planner MCP 服务器（Work IQ API）以及面向 Microsoft Cowork 的 Planner 插件；该服务器仅覆盖统一后的计划，不含依赖关系、任务历史记录和自定义字段（[新增功能](https://support.microsoft.com/en-us/planner/whats-new-in-microsoft-planner)，📄 持续更新文档）<br>请提前规划：**To Do 应用将于 6/30/27 停用**，Microsoft 也将停止对基于 Dataverse 的计划的投入 |
| **Microsoft 365** · [Planner Agent task assignment, catch-up, and memory](https://mc.merill.net/message/MC1539002)（Message Center 存档） · 📅 11/5/26 | 已宣布于 2026 年 12 月推出：在共享基础版计划中将任务分配给人员，设置定期跟进提醒，以及保存或删除 Copilot 记忆<br>需要 Copilot 许可证，默认开启，无需管理员操作<br>不足之处：不支持高级版计划，且无法删除任务或撤销更改 |
| **Microsoft 365** · [Planner Agent adds task assignment and memory](https://techcommunity.microsoft.com/blog/plannerblog/whats-new-in-microsoft-planner--september-2026/4560866) · 📅 9/30/26 | 基于聊天的任务创建和筛选功能已面向基础版（非高级版）Planner 套餐开放<br>取消了此前 **30 个任务**的生成上限 |
| **Microsoft 365** · [Introducing the new Copilot with Home, Code and Autopilot](https://blogs.microsoft.com/blog/2026/09/25/introducing-the-new-copilot-with-home-code-and-autopilot/) · 📅 9/25/26 | Autopilot 是一个始终在线的持久性智能体，拥有自己的身份、记忆、计算机和工作区<br>在两次人工检查之间，无需人工看管即可持续推进多步骤工作，包括项目和任务的跟进 |
| **Microsoft 365** · [Planner Agent reaches general availability](https://techcommunity.microsoft.com/blog/plannerblog/planner-agent-in-microsoft-365-copilot-is-now-generally-available/4527629) · 📅 6/15/26 | AI 生成的计划、任务和更新默认以草稿形式呈现，需经人工审阅后才会最终确定 |
| **Zoom** · [AI Companion drives conversations to completion](https://news.zoom.com/ec26-zoom-ai/) · 📅 3/10/26<br>[Zoom MCP servers](https://developers.zoom.us/docs/mcp/) · 📄 持续更新文档 | Custom AI Companion 新增智能体和工作流构建器及模板，可自动化更新 CRM 或生成报告等任务<br>工作流可完成会后交付物，例如起草感谢信或将客户备注录入 Salesforce；连接器还覆盖 ServiceNow、Box、Google Drive 等<br>官方 Zoom MCP 服务器让外部 AI 客户端可以连接到 Zoom |

Planner Agent 的工作流程如 Microsoft [正式发布文章](https://techcommunity.microsoft.com/blog/plannerblog/planner-agent-in-microsoft-365-copilot-is-now-generally-available/4527629)（📅 6/15/26）所述：每一个 AI 生成的计划、任务和更新都是草稿，直到有人批准为止。

```mermaid
flowchart TD
    A["用户在 Microsoft 365 Copilot Chat 中输入的提示"] --> B["Planner Agent 解析请求"]
    B --> C["复杂指令自动路由到高级推理"]
    C --> D["默认以草稿模式生成计划、任务或更新"]
    D --> E["用户审阅并编辑草稿"]
    E --> F["用户批准后更改才最终生效"]
```

## 📈 3. 企业级 PPM

| 来源 | 智能体为 PM 做了什么 |
|---|---|
| **Planview** · [14 Ways Organizations Are Managing Portfolios with Planview Anvi](https://blog.planview.com/14-ways-organizations-are-managing-portfolios-with-planview-anvi/) · 📅 10/30/26 | 用户已经构建出可以**按计划自动生成每周项目组合状态报告**的智能体，将报告邮件发送给分发列表，并主动添加标记出新出现风险项的执行摘要<br>一条诸如"找出该项目组合中的所有项目并更新项目经理"这样的单一指令，就能在整个项目组合范围内生成一份拟议的批量变更 |
| **Planview** · [Planview Closes the Gap Between Strategic Intent and Business Outcomes](https://newsroom.planview.com/planview-closes-the-gap-between-strategic-intent-and-business-outcomes-in-the-age-of-ai/) · 📅 6/16/26 | Outcome Intelligence Graph 和 Anvi MCP 服务器让 Copilot、Claude 或 ChatGPT 可以直接调用 Planview 的 Anvi 智能体<br>由 Anvi 驱动的 Scenario Planning 把原本基于电子表格的建模工作缩短为几分钟即可完成的任务<br>Anvi Home 让团队构建、测试和部署智能体，并提供精选提示词库和面向全组织分发的管理员控制项 |
| **Planview** · [Planview Launches Agent Resource Management](https://newsroom.planview.com/planview-launches-agent-resource-management-redefining-portfolio-resource-management-for-the-ai-era/) · 📅 5/4/26 | Agent Resource Management 新增一个 PM Agent（状态更新、阻塞项和站会报告）以及一个 Backlog Agent（针对卡片的就绪定义评分）<br>经过审计的 AI 智能体治理机制可以通过运行时策略叫停失控的智能体 |
| **Broadcom Clarity** · [General Availability Announcement for Clarity Release 16.4.3](https://community.broadcom.com/discussion/general-availability-announcement-for-clarity-release-1643) · 📅 8/10/26 | MCP 服务器可读取、创建和更新 Clarity 内容<br>AI 智能体可在子对象以及 Staffing 和 Page 工作区中定义，并可在智能体内部启用 MCP 工具<br>当前的 Saved View 可用作 AI 智能体的数据来源 |
| **ServiceNow SPM** · [ServiceNow Otto for Strategic Portfolio Management](https://www.servicenow.com/docs/r/it-business-management/now-assist-for-strategic-portfolio-management-spm/now-assist-spm.html) · 📅 9/10/26 | Otto for SPM 可汇总反馈、通过对话式体验创建需求、生成项目洞察，并从史诗生成故事<br>[Demand Management AI Specialist](https://www.servicenow.com/ai/use-cases/demand-management-ai-specialist.html) 对每条传入需求进行评分、排序和路由<br>具体功能取决于 Foundation、Advanced 或 Prime AI 授权层级 |
| **Workday** · [Workday Delivers Next Wave of Agentic AI](https://blog.workday.com/en-us/workday-delivers-next-wave-agentic-ai-power-new-work-day.html) · 📅 3/26/26 | 新的 HR 智能体包括 Payroll Agent、Job Architecture Agent（早期访问）和 Performance Agent（早期访问）<br>[Workforce Management Agent](https://www.workday.com/en-us/ai-agents/hr/workforce-management.html) 处理排班变更、工时记录和换班<br>侧重于人员配置/排班而非项目资源分配，是 Workday 目前在 PM 资源规划方面能提供的最接近方案 |
| **Salesforce Agentforce** · [FY26 Q4 Product Releases](https://www.salesforce.com/news/stories/fy26-q4-highlights/) · 📅 2/24/26 | Agentforce for Nonprofit 正式发布，除了项目群管理智能体外，还包括筹款、志愿者协调和捐赠者支持智能体，用于自动化项目和案例工作流 |

## 💬 4. 协作

| 来源 | 智能体为 PM 做了什么 |
|---|---|
| **GitHub Copilot coding agent** · [GitHub Copilot weekly releases: November 2](https://github.blog/changelog/2026-11-06-github-copilot-weekly-releases-november-2/) · 📅 11/6/26 | Copilot 应用可以直接从一个 Pull Request 设置 Agent Merge，让 Copilot 在条件就绪后自动合并，并在检查或规则待处理期间保持启用<br>新增应用内审查状态检查，以及针对长时间智能体会话的上下文上限压缩 |
| **GitHub Copilot cloud agent for Linear** · [Copilot cloud agent for Linear is now generally available](https://blog.github.com/changelog/2026-07-23-copilot-cloud-agent-for-linear-is-now-generally-available/) · 📅 7/23/26 | 可以把 Linear Issue 直接分配给 Copilot 的云端智能体，该智能体会对其进行分析，在自己专属的临时 GitHub Actions 环境中工作，把进度实时同步到 Linear 活动时间线，并打开一个草稿 PR 供审阅<br>GA 版本新增模型选择、自定义仓库智能体，以及可按 Issue 单独设置或按团队统一设置的基础/工作分支控制<br>需要 GitHub 组织所有者安装，并具备 Linear 工作区管理员权限；Copilot Pro、Pro+、Business、Enterprise 套餐均包含 |
| **Microsoft Teams** · [What's New in Microsoft Teams \| October - December 2026](https://techcommunity.microsoft.com/blog/microsoftteamsblog/whats-new-in-microsoft-teams--october---december-2026/4572650) · 📅 12/4/26 | Agentic Users **以数字队友的身份加入聊天、频道和会议**<br>Facilitator 通过 MCP 连接更多工具，并可在 Teams 移动端做笔记，标注发言人<br>Teams 可以生成由 AI 撰写的决策、待办事项和要点摘要，**无需保留逐字转录** |
| **Azure DevOps** · [Azure DevOps comes to Copilot Cowork](https://learn.microsoft.com/en-us/azure/devops/release-notes/2026/sprint-282-update) · 📅 11/17/26 | 面向 Microsoft Copilot Cowork 的 Azure DevOps 插件让用户无需离开 Copilot，即可查看待办事项列表、分诊缺陷，并将功能需求转化为结构化的工作项 |
| **Miro** · [Miro Takes Aim at the Gap Between AI Potential and Organizational Reality](https://miro.com/newsroom/miro-takes-aim-at-the-gap-between-ai-potential-and-organizational-reality/) · 📅 5/19/26 | Canvas 26 通过扩展版 MCP（画框、评论、图形、Mermaid/Markdown/HTML）让看板可被第三方智能体读写<br>新增 Slack、Atlassian、GitHub、Granola 连接器（Connectors）<br>原型功能可以直接把 Claude Code 等工具中的上下文拉取到画布上 |
| **Miro** · [Miro Launches Collaborative AI Workflows](https://miro.com/newsroom/miro-launches-ai-workflows/) · 📅 1/12/26 | Flows（可视化多步骤 AI 自动化）和 Sidekicks（带有自定义上下文和技能的对话式智能体）与 Visual Context Processing 一同发布 |
| **Lucid** · [Lucid Software advances MCP Server offering, debuts Process Agent](https://www.prnewswire.com/news-releases/lucid-software-advances-mcp-server-offering-and-lucid-ai-capabilities-debuts-process-agent-to-boost-speed-and-clarity-across-teams-302725846.html) · 📅 3/26/26 | Process Agent 在生成图表之前，先就范围、风险分析和审批交接提出澄清性问题，再把文字或语音提示转化为图表<br>MCP 服务器支持在任意 MCP 客户端（ChatGPT、Claude、Copilot、Cursor）中创建图表，并提供一个可应用 LLM 所述编辑的 Edit Document API |

## 🎬 视频

这些智能体的厂商演示视频见 [09: 内置智能体演示](09-learn-videos-and-courses.md#-内置智能体演示)。

⬅ [02 工作流](02-practitioner-workflows.md) · [返回目录](README.md) · [04 连接器](04-connectors-mcp-and-skills.md) ➡
