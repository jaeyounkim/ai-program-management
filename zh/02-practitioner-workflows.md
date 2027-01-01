# 🛠 实践者工作流

真实实践者记录的端到端实操方案：他们实际使用的具体提示词、仓库、排期和防护机制，而不仅仅是工具列表。

想按任务查找工具而非完整方案？参见 [01 按 PM 任务查找 AI](01-ai-by-pm-task.md)。

## 🎯 速览

| 发现 | 来源 |
|---|---|
| 智能体式 Jira 分诊流水线每周处理**数十个**工单，将分诊时间从**数小时**缩短到**数分钟** | [Red Hat](https://www.redhat.com/en/blog/taming-agent-beast-monolithic-prompt-modular-agentic-workflow) · 📅 8/26/26 |
| 一次 Claude Tag 请求在约 **26 分钟**内汇总了约 **24** 个正在等待某项即将发布功能的客户账户，并附上每个原始请求的链接 | [Anthropic](https://claude.com/resources/articles/how-anthropic-employees-use-claude-tag) · 📅 8/28/26 |
| 手动编写 CI/CD 变更日志（changelog）条目的时间从 **2 分钟**缩短到 **10 秒** | [Aftab Bashir](https://dev.to/aftabkh4n/i-added-ai-generated-release-notes-to-my-cicd-pipeline-using-claude-and-github-actions-3940) · 📅 4/15/26 |
| AI 项目经理 "Clara" 运行在 **128 行**系统提示词和 **969 行**技能（Skill）之上 | [SWARECO](https://www.swareco.com/blog/ai-project-manager-claude-managed-agents) · 📅 9/17/26 |
| 一周由智能体驱动的缺陷修复在 **5 天**内关闭了 **267 个**清理工单中的 **217 个** | [Customer.io](https://customer.io/learn/how-we-work/ai-agents-fix-bugs) · 📅 5/28/26 |
| **15** 名现场部署工程师（forward deployed engineer）中有 **14** 名表示，项目启动时所需的基础设施尚未到位 | [Anthropic](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build) · 📅 12/14/26 |

## 📑 目录
1. [状态报告与简报](#-1-状态报告与简报)
2. [分诊与待办事项整理](#-2-分诊与待办事项整理)
3. [会议与后续跟进](#-3-会议与后续跟进)
4. [项目组合与项目群视图](#-4-项目组合与项目群视图)
5. [个人 PM 系统与工具包](#-5-个人-pm-系统与工具包)
6. [技能与构建模块](#-6-技能与构建模块)

```mermaid
flowchart TD
  A[数据来源：Jira、GitHub、Slack、会议记录] --> B[智能体起草：状态报告、分诊建议或 KR]
  B --> C{人工审核}
  C -->|批准| D[发布：Slack、Jira、Confluence]
  C -->|修改或升级| B
```

## 🗒 1. 状态报告与简报

| 条目 | 他们构建了什么 |
|---|---|
| **状态报告** · [Let your coding agent draft the weekly status report](https://dev.to/sapph1re/let-your-coding-agent-draft-the-weekly-status-report-2jjk)（Roman V，dev.to）· 📅 11/24/26 | 每周一个文件（`status/2026-w48.md`），采用固定结构：总体情况（绿/黄/红 + 一句话说明）、已完成、下一步、受阻事项、待决策事项<br>**技术栈：** 编码智能体（coding agent）+ 已合并的 PR 历史<br>智能体根据已合并的 PR 起草内容；实践者仍掌控最终发布的内容 |
| **状态报告** · [How to build a weekly product status report in Claude](https://www.devplan.com/resources/blog/how-to-build-a-weekly-product-status-report-in-claude/)（Devplan）· 📅 8/12/26 | `weekly-product-status` 技能审阅 **1** 个 GitHub 仓库、**1** 个 Linear/Jira 项目和 2-3 个 Slack 频道，每周一早上 7 点运行<br>**技术栈：** Claude Code 技能 + GitHub + Linear/Jira + Slack<br>每条结论都链接回其来源；一份状态日志承载记忆，避免重复运行时重复旧消息 |
| **周报** · [How Anthropic's marketing operations team uses Claude to automate reporting and campaign builds](https://claude.com/resources/articles/how-anthropics-marketing-operations-team-uses-claude-to-automate-reporting-and-campaign-builds)（Anthropic）· 📅 7/8/26 | 原本最长需要**两天**的每周报告流程，现在最长只需**两小时**<br>**技术栈：** 三个持续更新的技能：报告准备、校对（对照经过验证的来源核查每个数字）、将待办事项转为 Asana 任务<br>每次会话结束时，都会询问 Claude 哪些内容应回写到技能中 |
| **发布说明** · [I added AI-generated release notes to my CI/CD pipeline](https://dev.to/aftabkh4n/i-added-ai-generated-release-notes-to-my-cicd-pipeline-using-claude-and-github-actions-3940)（Aftab Bashir，dev.to）· 📅 4/15/26 | 每次合并 PR 后手动编写变更日志条目的时间从 **2 分钟**降到 **10 秒**；该工作流仅在实际合并时触发，而非仅仅关闭<br>**技术栈：** Claude Haiku API（当时价格为每百万输入 Token $0.80，约 500 Token 的 PR 负载）+ GitHub Actions<br>条目直接提交到 `CHANGELOG.md`，流水线中没有人工环节 |
| **状态报告** · [What MCP can and cannot do for project managers today](https://medium.com/@marc.bara.iniesta/what-mcp-can-and-cannot-do-for-project-managers-today-b1ce7ccc804a)（Marc Bara）· 📅 2/20/26 | 一旦由 LLM 负责内容整合和按受众调整语气，原本需要 45 分钟、面向三类受众的状态报告可缩短到几分钟<br>PM 每周在文档和书面沟通上总共花费 **10 到 15 小时**<br>MCP 大体上只是把 n8n、Make 和 Zapier 已经提供的相同 CRUD 操作标准化；定期报告仍然更适合固定工作流，而非对话 |

## 🧹 2. 分诊与待办事项整理

| 条目 | 他们构建了什么 |
|---|---|
| **工单起草** · [Jira Ticket Skill for Claude Code and Cursor: Free SKILL.md](https://simplify-software.org/blog/jira-ticket-skill)（Simplify）· 📅 11/24/26 | 一条原始聊天记录在 **12 项**就绪检查中只通过了 **2 项**；该技能起草的工单通过了其中 **11 项**，唯一的差距是工作量估算<br>**技术栈：** 免费 MIT 许可的 `SKILL.md`（约 **140 行**，**1,340** Token），位于 `.claude/skills/write-agent-ready-jira-tickets/`，可选配 Atlassian MCP 服务器<br>会剥离粘贴记录中遗留的密码并标记需要轮换；在用户确认前绝不会保存到 Jira |
| **Jira 连接方式** · [Claude Jira Integration: 5 Ways, and 3 Real Claude Code Runs](https://simplify-software.org/blog/claude-jira)（Simplify）· 📅 11/18/26 | 三次针对真实 Jira 工单的 Claude Code 2.1.319 实际运行，通过 Atlassian MCP 服务器，每次花费 **$0.17 至 $0.37**<br>**技术栈：** 本地工作用 `claude mcp add` + Atlassian MCP 服务器（OAuth），相对于 Claude Agent for Jira（仅限 GitHub，无 Zero Data Retention，测试版）<br>面对一个验收标准只是占位符的工单，Claude 拒绝将其标记为完成，而不是假装执行一次它根本无权完成的凭据轮换 |
| **待办事项整理** · [Weekly Update, November 16, 2026](https://github.github.com/gh-aw/blog/2026-11-16-weekly-update/)（GitHub Agentic Workflows）· 📅 11/16/26 | 定时运行的 "Sub-Issue Closer" 工作流在最近 **3** 次定时运行中关闭了 **30 个父 Issue** 并对每个都做了评论<br>**技术栈：** 基于 Copilot/GPT-5 引擎的 gh-aw 定时工作流，每天运行<br>每次运行耗时 **7 到 8.5 分钟**；三次运行全部成功 |
| **工单分诊** · [Taming the agent beast: from monolithic prompt to modular agentic workflow](https://www.redhat.com/en/blog/taming-agent-beast-monolithic-prompt-modular-agentic-workflow)（Red Hat）· 📅 8/26/26 | 一个基于分区（zone）的流水线发现 Jira 工单，用源代码管理（source control）上下文丰富工单信息，并在无需人工干预的情况下生成结构化摘要，每周处理**数十个**工单，将分诊时间从**数小时**缩短到**数分钟**<br>**技术栈：** Agor 编排框架，每个工单一个智能体会话，各阶段之间以 YAML frontmatter 输出契约衔接<br>将单一的整体式提示词拆分为一个 Discover 智能体（负责编排）和一个 Triage 智能体（负责执行单个工单）修复了整体式版本中的大多数问题 |
| **待办事项整理** · [My agents work my backlog when I'm not watching](https://benoitslab.substack.com/p/my-agents-work-my-backlog-when-i-m-not-watching)（Benoît Devilliers）· 📅 7/15/26 | 一个每日运行的智能体对照代码检查每个未关闭的缺陷工单，并将真实缺陷标记为 "agent ready"；Claude Code 每天两次修复这些缺陷，Codex 进行审查，PR 等待人工合并<br>另有两个工作流将已合并的工单标记为完成，并每周提醒受阻或被遗忘的工单<br>**技术栈：** Linear + Codex + Claude Code；未测量节省的时间 |
| **冲刺规划** · [AI-assisted sprint planning for product teams using Claude Code and Jira](https://interworks.com/blog/2026/07/08/ai-assisted-sprint-planning-for-product-teams-using-claude-code-and-jira/)（InterWorks）· 📅 7/8/26 | 将缺陷待办、团队产能、剩余开发时间和新功能空间整合为一份草案计划，几分钟内即可供 PM 审阅<br>**技术栈：** Claude Code MCP 集成 + GitHub + Jira<br>一家 K-12 教育软件公司；优先级决策仍由 PM 做出 |
| **待办事项整理** · [How We Cut up to 80% of Engineering "Chores" Using AI Agents in Jira](https://www.atlassian.com/blog/development/ai-agents-jira-engineering-maintenance)（Atlassian）· 📅 6/1/26 | 仅过时功能开关（feature flag）清理一项，在过去 **70 天**内就促成了**超过 500 个**已合并 PR<br>**技术栈：** 每日定时任务（cron job）编写 Jira 工作项（开关名称/类型、仓库/文件/行号引用、期望的最终状态）+ 按仓库配置的智能体技能<br>工程师通过修改工单状态来委派任务；若没有特定仓库的技能，智能体会回退使用通用技能 |
| **缺陷流水线** · [We gave AI agents our bug backlog](https://customer.io/learn/how-we-work/ai-agents-fix-bugs)（Josh Simmons，Customer.io）· 📅 5/28/26 | 在为期五天的集中攻坚中，**267 个**清理工单中有 **217 个**被关闭<br>**技术栈：** "Baloo" 智能体（Claude + Devin）每 **10 分钟**检查一次分诊，为工单附加上下文，并在置信度高于 **80%** 时发起 **3** 个草稿 PR 并推荐其中一个<br>不足之处：在产品判断没有书面依据的地方，智能体只能猜测；一些一行即可解决的修复，返回的却是涉及五个文件的重构 |

Jira 工单技能如何将一条原始记录转化为智能体可用的工单：

```mermaid
flowchart TD
  A["聊天记录或缺陷报告粘贴给智能体"] --> B["智能体检查仓库中的相关代码和测试；若连接 MCP，则在 Jira 中搜索重复项"]
  B --> C["智能体起草工单：背景、步骤、验收标准"]
  C --> E{"人工审阅并确认？"}
  E -->|是，已连接 MCP| F["在 Jira 中创建工单"]
  E -->|是，未连接 MCP| G["将 Markdown 交给用户粘贴"]
  E -->|否| C
```

Atlassian 的过时功能开关清理流程，逐步说明：

```mermaid
flowchart TD
  A["每日定时任务扫描代码中的过时开关"] --> B["创建/更新 Jira 工作项：开关名称/类型、仓库/文件/行号引用、期望的最终状态"]
  B --> C["工程师审阅工作项"]
  C --> D["工程师修改状态以委派给智能体"]
  D --> E{"是否存在特定仓库的清理技能？"}
  E -->|是| F["智能体使用仓库技能"]
  E -->|否，但值得新建| G["智能体标记该仓库需要专属技能"]
  E -->|否| H["智能体使用通用清理技能"]
  F --> I["智能体发起草稿 PR"]
  G --> I
  H --> I
  I --> J["工程师审阅并合并 PR"]
```

## 🕒 3. 会议与后续跟进

| 条目 | 他们构建了什么 |
|---|---|
| **每日简报** · [My Chief of Staff, powered by Claude](https://www.adammattis.com/p/my-chief-of-staff-powered-by-claude)（Adam Mattis）· 📅 12/1/26 | 一个在工作日 **6:45am** 定时运行的智能体读取 Outlook 邮件、日历、Teams 聊天和会议纪要，然后以草稿形式留下一份按优先级排序的简报；完整提示词已公开<br>它只能写入**两样**东西（该草稿和它的记忆文件），并将邮件和纪要视为数据，绝不视为指令<br>作者称其为可运行的原型，节省的时间尚未测量；仅在笔记本电脑处于唤醒状态时运行 |
| **跟进草稿** · [How an Anthropic Japan BDR runs his day with a fleet of Claude agents](https://claude.com/resources/articles/how-an-anthropic-japan-business-development-representative-runs-his-day)（Anthropic）· 📅 10/16/26 | 一个在每天结束时运行的智能体读取日历和会议转录文本，总结每场会议并起草跟进内容供审阅<br>**技术栈：** Claude Managed Agents，每个智能体只负责一项工作，通过共享记忆让一次纠正可被重复利用<br>作者根据其每周任务日志估计，整个智能体集群节省了约 **60 小时**的手动工作 |
| **发布跟进** · [How Anthropic employees use Claude Tag](https://claude.com/resources/articles/how-anthropic-employees-use-claude-tag)（Anthropic）· 📅 8/28/26 | 约 **24** 个曾请求某项功能的客户账户在约 **26 分钟**内完成汇总，每个账户一行，并附原始请求链接<br>对事件和支持频道的一次排查耗时约 **50 分钟**：从约 **120** 条原始发现中得出 **23** 个未解决和 **14** 个已解决的问题<br>**技术栈：** Slack 中的 Claude Tag；请求中写明搜索目标、匹配标准和一个示例输出 |
| **会议转待办** · [From meeting notes to Jira, docs, and decisions with Claude Code, step by step](https://secondaxis.ai/workflows/meeting-actions-router-with-claude-code)（Second Axis）· 📅 7/6/26 | 每日定时运行从新的会议转录文本中提取 4 类条目：待办事项（跟踪器）、决策（日志）、问题（摘要）、客户承诺（始终需人工审核）<br>**技术栈：** Claude Code `/schedule` 或自托管的 `claude -p` 定时任务 + Slack Stop 钩子<br>每条提取的内容都带有逐字引用和时间戳；`quote_is_verbatim` 标记用于捕捉改写内容 |

下图说明表中 Second Axis 的会议转待办流程如何对提取到的条目分类，从上往下看。

```mermaid
flowchart TD
  R["每日从新的会议转录文本中<br/>提取条目，<br/>每条都带有逐字引用<br/>和时间戳"] --> X{"是哪类条目？"}
  X -->|"客户承诺"| G["始终需<br/>人工审核"]
  X -->|"其他三类"| S["待办事项进入跟踪器，<br/>决策进入日志，<br/>问题进入摘要"]
```

## 📊 4. 项目组合与项目群视图

| 条目 | 他们构建了什么 |
|---|---|
| **项目群协调** · [Claude projects now in beta on Team and Enterprise plans](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise)（Anthropic）· 📅 11/30/26 | 一个协调器聊天将每个请求分派到各自的并行线程；Owner 在组织设置中开启项目功能<br>不适用于采用 HIPAA 就绪配置、零数据保留、客户自管加密密钥，或通过 Amazon Bedrock 等第三方访问的组织<br>项目对套餐用量上限的消耗速度快于单个聊天 |
| **项目群协调** · [Claude Code Projects update: proactive coordinator, sharing, thread controls](https://explainx.ai/blog/claude-code-projects-proactive-coordinator-november-2026)（explainx.ai）· 📅 11/14/26 | 截至 11/13/26，项目协调器会主动在主项目聊天中发布状态更新，而不再等待被询问<br>**技术栈：** Claude Code Projects、只读线程链接、提醒<br>同一版本在项目内新增了 `/btw` 和 `/fork` |
| **OKR 跟踪** · [What an agentic OKR actually looks like, with Claude, Rovo, and Tability MCP](https://www.tability.io/odt/articles/agentic-okr-claude-rovo-tability-mcp)（Tability）· 📅 10/18/26 | Claude 通过 Rovo 读取一份 **240 项**的 Confluence 迁移规格文档，并在一次确认后于**不到一分钟**内针对正在使用的 Q2 计划提出了一个新的关键结果（Key Result）<br>**技术栈：** Claude + Rovo（Confluence）+ Tability MCP<br>同样的模式可推广到以 Sentry、Amplitude、Stripe 或 GitHub 作为进度更新（check-in）数据来源的场景 |
| **项目群协调** · [Projects redesigned: from folder to conversation](https://claude.com/resources/articles/projects-redesigned)（Anthropic）· 📅 9/17/26 | 协调器聊天界定一个目标，将其拆分到多个并行的云端会话线程中执行，并汇总结果<br>每个线程各自处理自己的分支和仓库副本；重叠的修改会以普通 PR 合并冲突的形式出现<br>示例：一个项目群目标（"下线已弃用的 v1 接口"）横跨 API、Web 和移动端三个仓库，每个仓库对应一个线程 |
| **AI 项目经理** · [How we built an AI project manager on Claude Managed Agents](https://www.swareco.com/blog/ai-project-manager-claude-managed-agents)（SWARECO）· 📅 9/17/26 | "Clara" 运行在跨 8 个文件的 **128 行**系统提示词、跨 7 个文件的 **969 行**技能，以及一个 **536 行**的 Rails 支持应用之上<br>**技术栈：** Claude Managed Agents + Slack（使用自己的用户令牌，而非机器人账号）+ Jira（仅 4 个写操作，其余为只读）<br>作为定时的 Claude 平台部署运行，每个会话的花费上限以美分计 |

## 🧰 5. 个人 PM 系统与工具包

| 条目 | 他们构建了什么 |
|---|---|
| **决策日志** · [Decide: a decision-workflow and decision-log skill](https://maker-skills.com/skills/decide)（Corey Haines）· 📅 11/11/26 | 将 38 个问题（37signals 决策指南，外加一个关于机会成本的自定义 Q39）分诊精简到与当前决策匹配的 **6-8** 个，逐一提问<br>**技术栈：** 纯 SKILL.md，`npx skills add coreyhaines31/makerskills --skill decide`（在 Codex 中也可加载）<br>每项决策都归档为一个 Markdown 文件加一个 `INDEX.md`，各自带有复查日期 |
| **书籍配套工具包** · [Companion repo: The Technical Program Manager's Guide to Practical AI](https://github.com/PacktPublishing/The-Technical-Program-Manager-s-Guide-to-Practical-AI)（Packt）· 📅 10/26/26 | 书中的每一条提示词都可以按章节在虚构示例数据（NovaGrid, Inc.）上运行，无需账号或 API 密钥<br>**技术栈：** `example-agentic-os/`，一套包含 **60 多个**技能、工作流和智能体的可用 Claude Code 配置<br>第 6-8 章工具包涵盖干系人情况汇报、风险日志、项目群知识库、复盘和项目组合报告 |
| **项目组合简报** · [I don't read my portfolio anymore, it reports to me every hour](https://michigoetz.substack.com/p/tpm-portfolio-management-operating-system)（Michi Goetz，TPM Breakdowns）· 📅 7/7/26 | "The Daily 360"：每天早上启动一次，把 **7** 个项目群汇总到一页<br>**技术栈：** 定时智能体会话 + 已完结事项的记忆推送<br>已完结事项会持续保留并输送给下一次会话，因此第二天读取时已知哪些事项已处理 |
| **项目组合扩展** · [How to scale a TPM portfolio with Claude Code across breadth and depth](https://medium.com/@paul.gedeon/how-to-scale-a-tpm-portfolio-with-claude-code-across-breadth-and-depth-58cf637773fc)（Paul Gedeon，Medium）· 📅 4/29/26 | 项目状态保留在 Google Suite、Slack、Notion、GitHub、Glean、Jira 中；智能体就地读取，无需集中重新录入<br>**技术栈：** 机械性技能用 Haiku，规则约束的判断用 Sonnet，质量门控的写作用 Opus<br>每日项目组合简报，外加定时的 OKR 提醒和每周组织摘要 |
| **冲刺规划** · [Building a Sprint Planning System That Claude Can't Forget](https://medium.com/@brentwpeterson/building-a-sprint-planning-system-that-claude-cant-forget-c04801e02c1e)（Brent W. Peterson，Medium）· 📅 1/13/26 | 通过由小型待办事项 API 支持的自定义 `/add-backlog` Claude 命令，为一个冲刺规划了 **50** 个故事点<br>通过 MCP 丰富了 **14** 个 HubSpot 联系人，并在同一流程中新增了 **6** 个待办事项<br>可复用的点数到时间映射：1 点 = 15 到 30 分钟，最多 13 点 = 多天 |

## 🧩 6. 技能与构建模块

| 条目 | 他们构建了什么 |
|---|---|
| **TPM 产出物** · [TPM Playbook](https://github.com/raghuramrnair4u/tpm-playbook)（Raghuram Nair）· 📅 12/14/26 | **20** 个带模板和完整示例的技能：项目章程、倒排计划、RAID 日志、状态邮件、继续/终止（go/no-go）决策、事后复盘<br>**技术栈：** Claude Code 或 Claude 应用，外加用于计算浮动时间和关键路径的纯标准库 Python；MIT 许可<br>示例项目群为虚构；仓库较新，目前外部使用很少 |
| **工具包** · [TPM-Agent: a multi-tool TPM automation toolkit](https://github.com/colt23x/TPM-Agent)（colt23x）· 📅 12/12/26 | `tpm-command-center`：通过 MCP 连接 Jira 和日历视图，具备确定性风险检测（受阻、延期、停滞、待兑现）和会议准备上下文包<br>`sprint-report-agent`：基于 GitHub Actions 定时任务，从 GitHub（可选 Jira/Linear）生成冲刺摘要、干系人更新和每周汇总，并发布到 Slack<br>附带一份依托编码智能体运作**约 50 名工程师**组织的操作手册（playbook），含 30/60/90 天采用计划 |
| **技能工具包** · [Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills)（deanpeters）· 📅 12/10/26 | **97** 个久经考验的技能，外加 **6** 个命令工作流，版本号 v0.87<br>**技术栈：** Claude Code、Cursor、Codex、n8n、OpenClaw<br>采用 CC BY-NC-SA 4.0 许可 |
| **技能工具包** · [pm-skills](https://github.com/product-on-purpose/pm-skills)（product-on-purpose）· 📅 12/10/26 | **68** 个即插即用的 PM 技能：按 Triple Diamond 生命周期分为 30 个阶段技能、11 个基础技能、12 个实用工具技能和 15 个工具技能<br>外加 **10** 个 `/workflow-*` 编排命令和 **200+** 个示例输出<br>最新版本 v2.36.1；采用 Apache 2.0 许可 |
| **智能体投产手册** · [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents)（Anthropic，Notes from the Field）· 📅 12/7/26 | 一套现场部署工程师与客户共同执行的 5 阶段、13 步方法：确定用例优先级、发现与设计、在生产环境中构建/评估/验证、继续/终止（go/no-go）决策签核，再到维持上线运行<br>配套文章（[Don't let infrastructure slow down your agent build](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build)）：受访的 **15** 名 FDE 中有 **14** 名表示，项目启动时所需基础设施尚未就绪；有一个项目仅在数据访问上就花费了**约 5 个月**<br>构建前的就绪检查清单：先排除普通代码、机器学习模型、求解器或单次 API 调用即可解决的情况；真正的智能体候选场景需要多步编排、模糊情况下的判断，以及通过书面 SOP（标准作业流程）实现的可操控性 |
| **技能包** · [claude-skills: 9 production project-management skills on the Atlassian Remote MCP](https://github.com/alirezarezvani/claude-skills/blob/main/project-management/CLAUDE.md)（alirezarezvani）· 📅 10/21/26 | 提供 **9** 个技能：`pm-skills`（编排器）、`senior-pm`、`scrum-master`、`jira-expert`、`confluence-expert`、`atlassian-admin`、`atlassian-templates`、`meeting-analyzer`、`team-communications`，共带 **15** 个 Python 自动化工具（`meeting-analyzer` 由提示词驱动，`team-communications` 由参考资料驱动）<br>**技术栈：** 打包在 `.mcp.json` 中的 Atlassian Remote MCP，OAuth 由 Claude Code 处理，无需配置环境变量 |
| **技能包** · [Claude Skills for Project Managers: Plan Sprints and Track Risk with AI](https://www.claudecodehq.com/blog/claude-skills-project-managers)（Claude Code Playbooks）· 📅 7/24/26 | 四个针对常见 PM 痛点的 Claude Skills：Bootstrapper（文件夹层级结构、README、TODO 跟踪器、资源目录、干系人模板）可在约 **15 分钟**内搭建一个新项目<br>Epic Breakdown Advisor 依次应用 Humanizing Work 的 INVEST 检查法，外加 **9** 种拆分模式<br>当缺少 Reach 数据时，Prioritization Advisor 会默认使用 ICE 或 Value/Effort 而非 RICE，耗时约 **30 分钟**<br>第四个技能通过风险评分来制定风险缓解计划 |
| **Jira 智能体** · [Building an AI Agent Inside Jira: A Jira Copilot Implementation Guide](https://shenxianpeng.dev/posts/2026/jira-ai-agent/)（Xianpeng Shen）· 📅 5/12/26 | 机器人账号加上一个接入 Jenkins 的 Jira Automation Webhook，由基于技能的后端负责推理<br>经验法则：逻辑少于 **50 行**脚本就跳过 LLM 调用<br>单次请求的 Token 记录将一个示例从 **2,000 降到 1,200** Token |
| **技能市场** · [PM Skills Marketplace (phuryn/pm-skills)](https://github.com/phuryn/pm-skills)（Paweł Huryn）· 📄 持续更新文档 · [发布文章](https://www.productcompass.pm/p/pm-skills-marketplace-claude) · 📅 3/2/26 | **72** 个 PM 技能和 **42** 个链式工作流，分布在 **9** 个插件中（发布时为 **65** 个技能、**36** 个工作流、**8** 个插件）<br>**技术栈：** MIT 许可；为 Claude Code 和 Cowork 设计，技能兼容其他 AI 助手<br>命令可串联多个技能，新想法以 `/discover` 作为起点 |
| **技能仓库** · [anthropics/skills: public Agent Skills repository](https://github.com/anthropics/skills)（Anthropic）· 📄 持续更新文档 | 一个技能就是一个包含 `SKILL.md`（必须包含名称和描述）的文件夹，Claude 仅在相关时才加载它，从而保持系统提示词简短<br>面向 PM 的现成技能：`internal-comms`（状态报告、简讯、常见问题）、`pdf`/`docx`/`pptx`、`mcp-builder`<br>在 Claude Code 中安装：先运行 `/plugin marketplace add anthropics/skills`，再运行 `/plugin install document-skills@anthropic-agent-skills`（`pdf`/`docx`/`pptx`）或 `/plugin install example-skills@anthropic-agent-skills`（`internal-comms`、`mcp-builder`），或通过 Claude API 上传自定义技能 |

这些工作流的视频演示（例如 CharlieCowanAI 讲解用 Claude Agent SDK 构建的 AI 项目经理）收录在 [09：Claude 与 MCP](09-learn-videos-and-courses.md#-claude-和-mcp)。

⬅ [01 按 PM 任务查找 AI](01-ai-by-pm-task.md) · [返回目录](README.md) · [03 内置智能体](03-built-in-agents.md) ➡
