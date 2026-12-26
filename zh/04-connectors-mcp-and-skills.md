# 🔌 连接器：面向项目群管理的 MCP 服务器和技能

MCP（Model Context Protocol）服务器让 AI 助手可以读写你的 PM 工具，而技能（Skill）则将可复用的工作流（指令加脚本）打包起来，供助手按需加载。

## 🎯 速览

| 要点 | 来源 |
| --- | --- |
| Claude 拥有 **10,000+** 个 MCP 连接器；MCP SDK 月下载量超过 **7 亿** 次 | [Anthropic: MCP servers can now ship skills, run tasks, and more](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · 📅 11/24/26 |
| 官方 MCP 注册表（Official MCP Registry）中列出 **86,973** 个服务器，高于两个月前的 40,565 个，仍标记为预览版 | [DEV: I read all 86,973 servers in the MCP Registry](https://dev.to/vsynary/i-read-all-86973-servers-in-the-mcp-registry-it-doubled-in-two-months-i77) · 📅 12/9/26 |
| 已发布 **100 万** 个技能，在 **70+** 个智能体平台上安装量接近 **2.8 亿** 次 | [Anthropic: Donating Agent Skills to the Agentic AI Foundation](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) · 📅 10/22/26 |
| 自上线以来，Miro MCP 的工具调用量已达 **1,900 万+** 次；四分之三的用户来自工程以外的团队 | [Miro: 19 million tool calls and counting](https://miro.com/blog/miro-mcp-server/) · 📅 10/7/26 |
| Atlassian Rovo MCP v2：**220+** 个工具，在相同的 Jira/Confluence 工作中比 v1 最多少用 **25%** 的 Token | [Atlassian MCP brings more of your work within reach of any AI agent](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) · 📅 10/6/26 |
| GitHub Agentic Workflows（`gh aw`）于 [**10/28/26** 正式发布（GA）](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/)；GitHub 自己的 `gh-aw` 仓库在其上运行着 [**360+** 个活跃的智能体式工作流](https://github.github.com/gh-aw/blog/2026-11-18-agent-of-the-day/) | [GitHub Changelog: GitHub Agentic Workflows generally available](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/) · 📅 10/28/26 |

## 📑 目录

1. [背景](#-1-背景)
2. [官方服务器](#-2-官方服务器)
3. [Jira、Confluence 和 GitHub：自动化能走多远](#-3-jiraconfluence-和-github自动化能走多远)
4. [社区服务器](#-4-社区服务器)
5. [技能库](#-5-技能库)
6. [CLI 扩展](#-6-cli-扩展)
7. [示例](#-7-示例)

```mermaid
flowchart TD
    AI["AI 助手<br>（Claude、ChatGPT、Copilot、Gemini）"] --> MCP[MCP]
    MCP --> Jira
    MCP --> Confluence
    MCP --> Planner["Microsoft Planner"]
    MCP --> Slack
    MCP --> GitHub
    MCP --> Asana
    MCP --> Monday["monday.com"]
    AI --> Skills["技能：可复用的指令"]
```

## 🗒 1. 背景

| 来源 | 事实 |
| --- | --- |
| [Model Context Protocol: introduction](https://modelcontextprotocol.io/docs/getting-started/intro) · 📄 持续更新文档 | Anthropic 推出的开放协议，用于将 AI 助手连接到外部工具和数据 |
| [Anthropic: Agent Skills overview](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) · 📄 持续更新文档 | SKILL.md 格式：指令加脚本，助手仅在需要时加载 |
| [anthropics/skills](https://github.com/anthropics/skills) · 📄 持续更新文档 | 官方示例技能，也是编写自己技能的模板 |
| [Anthropic: MCP servers can now ship skills, run tasks, and more with Claude](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · 📅 11/24/26 | “Skills over MCP” 于 11/24/26 进入公测（在 Claude Code 中自 v2.1.353 起正式可用，12/18/26）：服务器可以在工具之外同时发布技能，按需加载；Atlassian 是早期采用者<br>Tasks 和 Elicitation（后台任务、任务中途确认）现已正式发布（GA）<br>MCP SDK 月下载量超过 **7 亿** 次（[7/28/26](https://claude.com/resources/articles/bringing-mcp-2026-07-28-to-claude) 时为 4 亿次），Claude 拥有 **10,000+** 个 MCP 连接器 |
| [Anthropic: Donating Agent Skills to the Agentic AI Foundation](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) · 📅 10/22/26 | Agent Skills 从 Anthropic 专有标准转为 Linux 基金会旗下 Agentic AI Foundation 的标准，与 MCP 并列<br>**70+** 个智能体平台已完成集成<br>已发布 **100 万** 个技能，安装量接近 **2.8 亿** 次 |
| [Official MCP Registry](https://registry.modelcontextprotocol.io/) · 📅 12/9/26 | 社区运营（并非 Anthropic 的产品，但 Anthropic 有参与贡献）的集中式元数据索引，收录公开列出的 MCP 服务器<br>截至 12/9/26，共有 **86,973** 个服务器，高于两个月前的 40,565 个（[DEV：完整抓取注册表](https://dev.to/vsynary/i-read-all-86973-servers-in-the-mcp-registry-it-doubled-in-two-months-i77)），仍标记为预览版<br>Anthropic 另行维护自己经过审核的 Claude 连接器目录（位于 Claude 应用内，需要登录），收录经审查的官方服务器 |
| [VS Code 1.147](https://code.visualstudio.com/updates/v1_147) · 📅 12/3/26 | “Skills over MCP”（SEP-2640）默认启用：MCP 服务器的技能会以斜杠命令的形式呈现，VS Code 加载前会有一次性的按服务器批准提示<br>可通过 `chat.agentHost.mcpSkills.enabled` 选择退出；需要 Copilot harness（Local harness 已弃用，计划 2027 年 2 月移除）<br>印证 Agent Skills 已不再局限于 Claude：Anthropic、Microsoft 和 MCP 服务器厂商共用同一套技能格式 |

## 🧰 2. 官方服务器

| 工具 | 托管与认证 | 云端 / 数据中心 | 说明 |
| --- | --- | --- | --- |
| [Atlassian Rovo MCP server](https://github.com/atlassian/atlassian-mcp-server)（Jira、Confluence、JSM、Compass）· 📄 持续更新文档 | 托管，OAuth（`mcp.atlassian.com/v2/mcp`）；[设置指南](https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/) | 仅云端（Server/Data Center 可通过下方社区服务器使用） | [更新日志](https://developer.atlassian.com/cloud/rovo-mcp/changelog/) · 📅 12/9/26<br>[v2 版本公告](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) · 📅 10/6/26 · **220+** 个工具，比 v1 最多少用 **25%** 的 Token<br>[额度](https://support.atlassian.com/rovo/docs/rovo-usage-limits/)：Standard 每用户 25，Premium 70，Enterprise 150；超额自 12/3/26 起每额度 $0.01<br>12/1/26：管理员可选择是否允许单个连接访问多个站点和工作区（将于 2026 年 12 月初逐步上线）<br>[`generate-status-report`](https://github.com/atlassian/atlassian-mcp-server/tree/main/skills/generate-status-report) 技能；另见 [Atlassian + Anthropic 合作指南](https://www.atlassian.com/partnerships/anthropic/guide) |
| [Trello MCP server](https://trello.com/mcp) · 📄 持续更新文档 | 托管，OAuth 2.0（`mcp.trello.com/v1`）；与 Atlassian Rovo MCP 分开列出，Atlassian 计划将其扩展到 Trello | 仅云端 | 看板、列表和卡片，权限与你在 Trello 中的权限相同<br>不支持永久删除（仅归档） |
| [Microsoft Planner MCP server](https://techcommunity.microsoft.com/blog/plannerblog/enable-agentic-work-management-with-microsoft-planner-mcp-server/4529339) · 📅 6/16/26 | 属于 Microsoft Work IQ API 的一部分 | 仅云端 | 于 6/16/26 正式发布（GA）<br>仅支持基础版计划；高级功能（依赖关系、自定义字段）尚不支持<br>[官方 Microsoft MCP 服务器目录](https://github.com/microsoft/mcp) |
| [Slack MCP server](https://docs.slack.dev/ai/slack-mcp-server/) · 📅 11/6/26 | 托管，需要管理员批准 | 仅云端 | [于 2/17/26 正式发布（GA）](https://slack.com/blog/news/mcp-real-time-search-api-now-available)，与 Real-Time Search API 一同推出<br>搜索、读取和发布消息<br>[Slackbot MCP Client](https://docs.slack.dev/changelog/2026/06/18/slackbot-mcp-client)（6/18/26）让 Slack 可以调用外部 MCP 服务器的工具 |
| [GitHub MCP server](https://github.com/github/github-mcp-server) · 📅 12/17/26 | 托管远程（OAuth）或自托管/本地部署，可用只读模式 | GitHub.com 和 Enterprise | Issue、PR、项目<br>[v2.2.0 "The one with Skills"](https://github.com/github/github-mcp-server/releases/tag/v2.2.0) 📅 11/16/26 通过 `--features=skills` 用筛选后的 MCP 技能取代服务器指令<br>[另有 17 个服务（如 Azure DevOps、Trello）现已通过 GitHub 验证的 MCP 服务器接入 Copilot，加入已有的 30+ 个服务](https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/) · 📅 12/3/26<br>[v2.4.1](https://github.com/github/github-mcp-server/releases/tag/v2.4.1) 📅 12/17/26 新增 [`list_code_quality_findings`](https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/) 📅 12/17/26 （需启用 Code Quality，GitHub Enterprise Server 不支持）、一个 PR 自动合并工具，以及 Issue 规划状态（包括 Draft） |
| [GitHub Noodles](https://blog.github.com/changelog/2026-12-15-github-noodles-in-technical-preview/) · 📅 12/15/26 | 技术预览版，仅限邀请/候补名单 | GitHub.com | 面向人类和编码智能体的、与代码仓库并列的共享工作区：文档、白板、可点击的 HTML 原型，以及带责任人和截止日期的决策<br>本地智能体（包括 Claude）通过 Noodles 插件连接，该插件打包了 MCP 服务器、工具和技能，用于读取工作区并发布进展<br>尚未给出正式发布（GA）日期；Noodles 中的 Copilot 功能按 GitHub AI Credits 计费 |
| [GitHub Copilot 应用中的 MCP Apps](https://blog.github.com/changelog/2026-12-16-mcp-apps-in-ghcp-app-public-preview/) · 📅 12/16/26 | 公开预览版，当已连接的 MCP 服务器返回 MCP App 时触发 | GitHub.com（Copilot 应用） | 工具的输出可以在对话内或会话侧边栏中以交互式 UI（图表、仪表盘、表单）的形式呈现，例如 Datadog MCP 服务器呈现延迟图表，或 Excalidraw MCP 服务器呈现架构图<br>没有交互式视图的工具照常工作，不受影响 |
| [Copilot Automations：更简便的分享与新工具](https://blog.github.com/changelog/2026-12-15-copilot-automations-easier-sharing-and-new-tools/) · 📅 12/15/26 | 托管的云端运行自动化（提示词 + 触发器 + 工具） | GitHub.com | 自动化现在可以复制到其他仓库，或通过链接分享，该链接会捕获该自动化的触发器、工具和提示词的快照<br>可以读取、创建和管理工单/PR 产物，例如复现一个报告的 Bug 并附上复现步骤，或在浏览器中测试一个 PR 并附上结果 |
| [GitHub Copilot for Jira](https://docs.github.com/en/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-jira)（云端智能体）· 📅 6/25/26 | 需要同时安装 Atlassian Forge 应用和 GitHub App | 已激活 Rovo 的 Jira Cloud + GitHub | 于 6/25/26 正式发布（GA，[更新日志](https://github.blog/changelog/2026-06-25-github-copilot-for-jira-is-now-generally-available/)）；通过指派/@提及/Jira 自动化规则触发，会打开一个草稿 PR，并**将进度实时推送到 Jira 工单中**<br>预览期内已上线通过 MCP 获取 Confluence 上下文；在关联的 GitHub 智能体面板中追加指令可更新同一个 PR |
| [Asana MCP server](https://developers.asana.com/docs/using-asanas-mcp-server) · 📅 6/4/26 | 托管，OAuth，Streamable HTTP（`mcp.asana.com/v2/mcp`） | 仅云端 | [v2 于 2/4/26 正式发布（GA），并于 8/5/26 完全取代 v1](https://forum.asana.com/t/new-v2-mcp-server-now-generally-available/1122647)<br>新增 [`create_tasks`、`add_comment`、`create_project_status_update`](https://developers.asana.com/docs/mcp-tools-reference) |
| [monday.com MCP](https://developer.monday.com/api-reference/docs/mondaycom-mcp) · 📄 持续更新文档 | 托管，[所有账户和套餐均预装，不额外收费](https://www.usecarly.com/blog/monday-mcp/) | 仅云端 | 基于 GraphQL API 的 **60+** 个工具，每次调用都计入账户的每日 GraphQL 限额（Free 版 200 次，Basic/Standard 版 1,000 次，Pro 版 10,000 次，Enterprise 版 25,000 次）<br>[SSE 已完全停用，仅保留 Streamable HTTP](https://developer.monday.com/api-reference/docs/integrate-with-monday-mcp)（`mcp.monday.com/mcp`）<br>另有独立的 Apps MCP 用于应用开发 |
| [Linear MCP server](https://linear.app/docs/mcp) · 📅 12/3/26 | 托管，OAuth 2.1，Streamable HTTP（SSE 已弃用，但仍可作为回退使用） | 仅云端 | 于 2/5/26 新增[举措（initiative）/里程碑/项目更新工具](https://linear.app/changelog/2026-02-05-linear-mcp-for-product-management)<br>于 2/26/26 [将创建与更新合并为 `save_issue`](https://linear.app/changelog/2026-02-26-deeplink-to-ai-coding-tools)<br>[Linear Documents](https://linear.app/changelog/2026-12-03-linear-documents) 📅 12/3/26 将规格文档与项目放在一起管理，Linear Agent 或任何接入 MCP 的智能体均可编辑 |
| [Notion MCP](https://developers.notion.com/guides/mcp/get-started-with-mcp) · 📄 持续更新文档 | 托管，OAuth，Streamable HTTP（`mcp.notion.com/mcp`）；自托管仓库已不再积极维护 | 仅云端 | 旧版 SSE 端点将于 2/23/27 停用<br>[Notion 3.8 Skills API](https://www.notion.com/releases/2026-10-13) · 📅 10/13/26 · 通过 GitHub 将 SKILL.md 页面同步给 Claude、ChatGPT 和其他智能体<br>[makenotion/claude-code-notion-plugin](https://github.com/makenotion/claude-code-notion-plugin) 一键安装 MCP 服务器及 Cookbook 技能 |
| [Smartsheet MCP server](https://developers.smartsheet.com/ai-mcp/smartsheet/mcp-server) · 📄 持续更新文档 | 托管 | 仅云端 | 也可从 ChatGPT、Microsoft 365 Copilot 和 Gemini Enterprise 访问<br>新增情景规划/项目组合工具（`list_portfolios`、`get_portfolio`）<br>开源 CLI 工具 Agent Power Tools，用于站会准备和风险扫描 |
| [ClickUp MCP server](https://developer.clickup.com/docs/connect-an-ai-assistant-to-clickups-mcp-server) · 📅 10/27/26 | 托管，仅支持 OAuth 2.1（`mcp.clickup.com/mcp`） | 仅云端 | 已正式发布（GA），**73** 个工具：任务、文档、时间跟踪、评论<br>[`clickup_delete_task`/`clickup_delete_comment`](https://developer.clickup.com/docs/mcp-tools) 被列为敏感删除工具 |
| [ProjectManager MCP server](https://www.projectmanager.com/blog/mcp-server) · 📅 12/7/26 | 托管 | 仅云端 | 对实时项目、任务和团队工作量具有读写权限<br>可与 Claude、ChatGPT、GitHub Copilot 和 Cursor 配合使用 |
| [Celoxis MCP](https://www.celoxis.com/kb/latest/mcp/concepts/overview) · 📄 持续更新文档（测试版） | 访问令牌，适用于 SaaS 和本地部署账户 | 两者皆可 | 通过自然语言访问项目、任务、人员和报表，遵循用户自身的权限<br>仅限桌面应用（ChatGPT Desktop、Claude Desktop、Cursor），不支持基于浏览器的客户端 |
| [Wrike MCP server](https://developers.wrike.com/docs/wrike-mcp-server-overview) · 📄 持续更新文档 | 托管，Streamable HTTP（`mcp.wrike.com/v2`），已在所有套餐上结束测试版 | 仅云端 | [**34** 个工具](https://developers.wrike.com/docs/available-tools-on-wrike-mcp)：搜索、创建任务/项目、最多 20 项的批量更新、审批、申请表单<br>尚无删除、时间跟踪或 Webhook 工具<br>同时内置于 Claude、ChatGPT 和 Gemini 中；v1 已弃用，支持将于 2/28/27 结束 |
| [Azure DevOps MCP server](https://github.com/microsoft/azure-devops-mcp) · 📅 8/5/26 | 推荐使用托管的远程服务器（Streamable HTTP，Microsoft Entra 认证），优于较旧的本地/stdio 服务器 | 仅 Azure DevOps Services（云端），不支持本地部署 | [于 8/5/26 正式发布（GA）](https://devblogs.microsoft.com/devops/azure-devops-remote-mcp-server-ga/)<br>工作项、拉取请求、构建、测试计划<br>专用的 Boards 工具集：查询、创建、更新、关联、评论工作项 |
| [Airtable MCP server](https://airtable.com/developers/agents/mcp/getting-started) · 📄 持续更新文档 | 托管（`mcp.airtable.com/mcp`），所有套餐均包含 | 仅云端 | 于 2026 年 8 月新增技能库，包含一个用于发布协调和路线图的 product-ops 技能<br>非构建者仅可通过表单/界面访问<br>[自动化](https://community.airtable.com/announcements-6/new-build-and-manage-automations-with-ai-agents-48471)创建后处于暂停状态，需人工启用；完整支持的触发条件包括记录创建、更新或符合条件，定时触发，表单提交，以及记录进入某个视图 |
| [Basecamp MCP](https://github.com/basecamp/basecamp-cli) · 📄 持续更新文档 | 仅支持本地 stdio，内置于官方 Basecamp CLI 中（`basecamp mcp`） | 不适用 | **16** 个领域网关工具，支持 `--read-only` 模式<br>该本地服务器不服务网页客户端；ChatGPT、Claude 和 Grok 使用 Basecamp 的官方连接器（11/3/26，参见 [03](03-built-in-agents.md#-1-工作管理)） |
| [Superhuman Docs MCP](https://help.superhuman.com/hc/en-us/articles/46210076980365-Connect-to-the-Superhuman-Docs-MCP) · 📄 持续更新文档 | 托管，自 7/8/26 起正式发布（GA）（`docs.superhuman.com/apis/mcp`） | 仅云端 | Coda 已于 2026 年 7 月更名为 Superhuman Docs；旧的 Coda MCP 连接目前仍可使用，但新连接应使用此服务器<br>[**39** 个工具](https://docs.superhuman.com/@bharat-batra/tools-and-endpoints)，涵盖文档、页面、表格、内容和公式，包含删除<br>完整访问权限需要付费的 Doc Maker 席位 |
| [Plane MCP server](https://github.com/makeplane/plane-mcp-server) · 📄 持续更新文档 | 托管（`mcp.plane.so/http/mcp`）或自托管，MIT 许可 | 两者皆可（开源） | **33** 个工具：工作项、周期、模块、发布、客户 |
| [Aha! Software MCP server](https://www.aha.io/blog/introducing-the-aha-software-mcp-server) · 📄 持续更新文档 | 官方 | 云端 | 举措、功能、需求、路线图<br>在账户的 AI 控制项中启用编辑权限后可创建/更新记录（不支持删除） |
| [Miro MCP server](https://developers.miro.com/docs/miro-mcp) · 📅 2/2/26 | 官方（`mcp.miro.com`） | 云端 | 自 2026 年 2 月上线以来，[工具调用量已超过 **1,900 万** 次](https://miro.com/blog/miro-mcp-server/)；四分之三的用户来自工程以外（产品、运营、PM）<br>读取/构建看板、图表、文档和表格；根据代码或拉取请求生成图表；解决评论串 |
| [Lucid MCP server](https://help.lucid.co/hc/en-us/articles/42578801807508) · 📄 持续更新文档 | 官方（`mcp.lucid.app/mcp`） | 云端 | 根据提示搜索并生成 Lucidchart/Lucidspark 图表和流程文档<br>提供 Edit Document API 用于就地编辑图表，并有 ChatGPT Apps SDK 集成（[于 3/26/26 宣布](https://www.prnewswire.com/news-releases/lucid-software-advances-mcp-server-offering-and-lucid-ai-capabilities-debuts-process-agent-to-boost-speed-and-clarity-across-teams-302725846.html)） |
| [Figma MCP server](https://developers.figma.com/docs/figma-mcp-server/) · 📄 持续更新文档 | 官方远程服务器（`mcp.figma.com/mcp`） | 云端 | 读取设计上下文（组件、变量、布局）用于代码生成<br>可写回 Figma Design、FigJam 和 Slides<br>通过 FigJam 路线图/复盘以及公测中的 Figma Specs 功能，与 PM 工作相关 |
| [Zoom MCP servers](https://developers.zoom.us/docs/mcp/) · 📄 持续更新文档 | 官方系列服务器（`mcp.zoom.us`） | 云端 | 会议、录制、转录文本、My Notes、Canvas，跨 Zoom 及已连接的第三方应用（如 Google Drive 和 Salesforce）的智能体式搜索<br>内置 Claude、ChatGPT、Codex 和 Microsoft 365 Copilot 的连接器 |
| [Google Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers) · 📅 11/24/26 | 官方，Google 托管 | 云端 | 于 11/24/26 正式发布（GA）：Calendar、Drive、Docs、Sheets、Slides、Chat、Tasks<br>通过 MCP 表单征询实现人工审批，为敏感操作（发送、分享、删除、放入回收站）设置关卡<br>免费 [Standard Tier](https://developers.google.com/workspace/guides/quota-usage-tiers) 每天每个项目/产品 **5,000** 次 MCP 请求；[AI 智能体必须使用 MCP 或 Workspace CLI，而非直接调用 REST API](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html)，自 2/1/27 起强制执行 |
| [Microsoft Agent 365 / Work IQ MCP servers](https://github.com/microsoft/mcp) · 📅 11/3/26 | 预先认证的官方服务器，需要 Microsoft 365 Copilot 许可证和租户管理员批准 | 云端 | Outlook 邮件/日历、Teams、SharePoint、OneDrive、Word<br>[Work IQ 中的 SharePoint 工具](https://techcommunity.microsoft.com/blog/spblog/introducing-sharepoint-tools-in-work-iq/4569917)（**60+** 项操作，与 SharePoint 中 Copilot 使用的相同）于 11/3/26 进入公测，按 Copilot Credits 计费，与 Microsoft 365 Copilot 许可证无关 |
| [Box MCP server](https://developer.box.com/guides/box-mcp) · 📄 持续更新文档 | 官方托管网关；管理员必须在 Admin Console 中启用 MCP | 云端 | 保留 Box 的安全策略<br>较旧的自托管社区服务器现已弃用，转为使用这个托管版本 |
| [Dropbox MCP servers](https://help.dropbox.com/integrations/connect-dropbox-mcp-server) · 📄 持续更新文档 | 两个官方服务器 | 云端 | 读写文件服务器（`mcp.dropbox.com/mcp`，测试版）：文件、Dropbox Sign、Paper<br>只读的 Dash 搜索服务器覆盖已连接的工具（Google Workspace、Slack、GitHub） |
| [Salesforce Hosted MCP Servers](https://developer.salesforce.com/blogs/2026/04/salesforce-hosted-mcp-servers-are-now-generally-available) · 📅 4/29/26 | 官方托管，自 4/29/26 起 GA | 云端 | 开放组织数据、流程和 Apex 操作<br>按每个已认证用户强制执行现有的 CRUD/字段级安全/共享权限<br>[生产环境组织需要按用量计费](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/hosted-mcp-servers-overview.html)；沙盒及其他非生产环境组织无需计费即可运行 |
| [ServiceNow MCP Server Console](https://www.servicenow.com/community/servicenow-otto-articles/action-fabric-mcp-server-mcp-client-and-a2a-explained/ta-p/3557794) · 📅 6/16/26 | 实例托管，由 ServiceNow 的 AI Control Tower 管理 | 云端（实例托管） | 属于 ServiceNow “Action Fabric” 的一部分<br>面向 ITSM、ITOM、CMDB、SPM 的[开箱即用服务器](https://www.servicenow.com/community/itsm-blog/servicenow-launches-out-of-the-box-mcp-servers-for-claude/ba-p/3596376)已于 9/10/26 针对 Claude、Copilot 和 Gemini 正式发布（GA）<br>需要 Zurich Patch 9 或 Australia Patch 2 及以上版本 |
| [Workday Agent-Ready Tools](https://www.workday.com/en-us/ai-platform/agent-tools-mcp.html) · 📅 10/23/26 | 基于 MCP 的连接器，自 [Workday Rising 2026](https://newsroom.workday.com/2026-10-13-Workdays-Trusted-Agent-Platform-Now-Delivers-Headless-Access-to-HR-and-Finance%2C-Letting-Customers-Build-and-Run-Lawful-AI-Agents)（10/13/26）起对外部智能体正式发布（GA） | 云端 | HR 和财务数据<br>独立的 [Adaptive Planning MCP 服务器](https://doc.workday.com/adaptive-planning/en-us/what-s-new/releases/2026r2-release-notes/2026r2-planning-for-hcm-and-financials/adaptive-planning-mcp-server.html)于 10/23/26 进入限量可用<br>[需要 Extend Professional](https://doc.workday.com/admin-guide/en-us/workday-ai/agents/external-agents/connect-an-external-agent-with-workday-mcp.html) 许可证 |

## 🔗 3. Jira、Confluence 和 GitHub：自动化能走多远

如今端到端的 PM 流水线会将托管的 Atlassian 服务器、GitHub 服务器和 CI 系统串联起来，在写操作跨越信任边界的每一处都设有人工审批关卡。

```mermaid
flowchart TD
    A["会议纪要或<br>Slack 消息串"] --> B["智能体<br>（Claude Code、Copilot）"]
    B --> C["创建/更新工单<br>（Atlassian Rovo MCP）"]
    C --> D["打开 PR，关联工单<br>（GitHub MCP、gh CLI）"]
    D --> E["运行 CI<br>（GitHub Actions、gh aw）"]
    D --> I["列出/分流 Code Quality 发现项<br>（GitHub MCP list_code_quality_findings）"]
    E --> H["证据附加到工单/PR<br>（Copilot Automations 产物）"]
    I --> H
    H --> F["状态页/发布说明<br>（Rovo MCP：Confluence）"]
    F --> G["周报<br>（generate-status-report 技能）"]
    E -.->|"审批关卡"| D
    C -.->|"审批关卡"| B
```

**能力矩阵**，整理自各服务器自己的文档：

| PM 操作 | Atlassian Rovo MCP | sooperset mcp-atlassian | GitHub MCP | gh CLI / Actions |
| --- | --- | --- | --- | --- |
| 按 JQL 搜索工单 | ✅ | ✅ | ❌ | ❌ |
| 创建/流转工单 | ✅ | ✅ | ❌（仅 GitHub Issue） | ❌ |
| 更新 Sprint | ✅ 通过 v2 discover 工具 | ✅ 专用 Sprint 工具 | ❌ | ❌ |
| 创建/更新 Confluence 页面 | ✅ | ✅ | ❌ | ❌ |
| 将 PR 关联到工单 | ❌ | ❌ | ✅ | ✅ 原生 `gh pr`/`gh issue` |
| 触发/读取 CI | ❌ | ❌ | ✅ `actions` 工具集 | ✅ `gh run`、`gh workflow` |
| 撰写发布说明 | ⚠️ 通过 status-report 技能实现，并非专用于发布 | ❌ | ⚠️ 尚无专用的发布工具集 | ✅ `gh release create --generate-notes` |
| 项目组合/Epic 汇总（Jira Align） | ✅ `read_jira_align` / `write_jira_align` 工具集，于 11/2/26 新增（[更新日志](https://developer.atlassian.com/cloud/rovo-mcp/changelog/) · 📅 12/9/26） | ❌ | ❌ | ❌ |

| 矩阵来源 | 标记 |
| --- | --- |
| [Atlassian Rovo MCP changelog](https://developer.atlassian.com/cloud/rovo-mcp/changelog/) | 📅 12/9/26 |
| [Atlassian MCP brings more of your work within reach of any AI agent](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) | 📅 10/6/26 |
| [generate-status-report 技能](https://github.com/atlassian/atlassian-mcp-server/blob/main/skills/generate-status-report/SKILL.md) | 📄 持续更新文档 |
| [sooperset/mcp-atlassian 工具参考](https://mcp-atlassian.soomiles.com/docs/tools-reference) | 📄 持续更新文档 |
| [GitHub MCP 服务器工具集](https://github.com/github/github-mcp-server/blob/main/docs/server-configuration.md) | 📄 持续更新文档 |
| [GitHub CLI release 文档](https://cli.github.com/manual/gh_release_create) | 📄 持续更新文档 |
| [GitHub Copilot server-to-server authentication GA](https://github.blog/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/) | 📅 12/3/26 |

此处省略工具数量对比图：官方 Rovo 的工具数（**220+** 个）与 GitHub MCP 服务器的 **5** 个默认加 **18** 个可选工具集所用的计量单位不同，而 sooperset/mcp-atlassian 自己的文档、DeepWiki 和 mcp.so 针对同一个仓库各自报告了不同的工具总数（**98**、**72**、**77**），因为该仓库仍在持续整合中，所以目前还无法做出公允的单一维度对比。

**自动化级别**：

| 级别 | 无人值守运行的内容 | 实现方式 | 需要人工参与的部分 |
| --- | --- | --- | --- |
| 0：手动 | 无；PM 在 Jira/Confluence/GitHub 界面中操作 | 不适用 | 每个操作 |
| 1：辅助读取 | 智能体搜索/读取（JQL、CI 状态、页面内容） | 上述任一 MCP 服务器，只读模式 | 所有写操作 |
| 2：草拟写入 | 智能体起草工单、PR 或状态页供审核 | Rovo MCP、mcp-atlassian、GitHub MCP（已申请写权限范围） | 审批/发布草稿 |
| 3：限定范围写入 | 智能体在预先授予的 OAuth/PAT 范围内创建/流转工单、打开 PR、编辑 Confluence 页面 | Rovo MCP v2 的写入/执行层级，GitHub MCP（非锁定模式） | 具有破坏性的“执行”操作、合并 |
| 4：无人值守流水线 | 定时或触发式的智能体运行从纪要到报告的完整链路，每一步都无需人工提示 | `gh aw`（safe-outputs、威胁检测、AI 额度上限）；[GitHub Copilot 服务器间认证（已 GA）](https://github.blog/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/) 📅 12/3/26 让 Copilot SDK 智能体可以使用自己的 GitHub App 安装令牌行动，无需任何已登录用户的凭据；下一个 gh aw 版本会用声明式连接器运行时取代其原生的 Jira、Linear 和 Azure DevOps 工具（[更新日志，未发布](https://raw.githubusercontent.com/github/gh-aw/main/CHANGELOG.md) · 📄 持续更新文档） | 仅限 frontmatter 中声明的审批关卡和支出上限 |

**GitHub Copilot for Jira** 无需配置 MCP 即可达到相同效果：PM 在 Jira 工作项上指派智能体，它便会打开拉取请求，全程无需任何人手动传递上下文。步骤来自 GitHub 的[集成指南](https://docs.github.com/en/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-jira)（📄 持续更新文档）：

```mermaid
sequenceDiagram
    participant PM
    participant Jira
    participant Copilot as Copilot 云端智能体
    participant GitHub
    PM->>Jira: 指派 @GitHub Copilot 或 Jira 自动化规则
    Jira->>Copilot: 工作项上下文
    Copilot->>GitHub: 打开草稿拉取请求
    Copilot-->>Jira: 将进度实时推送到聊天面板
    PM->>GitHub: 在智能体面板中追加后续指令（从 Jira 链接）
    GitHub->>Copilot: 更新同一个拉取请求
```

## 🌐 4. 社区服务器

| 来源 | 事实 |
| --- | --- |
| [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) · 📅 12/10/26 | 由于官方 Rovo 服务器仅支持云端，这是 Jira/Confluence Server 和 Data Center（8.14+/6.0+）的实际默认选择<br>**6,209** 个 star，MIT 许可，PyPI 版本发布于 12/10/26；支持 PAT、mTLS 和 OAuth 2.0<br>在 v0.17.0 中修复了 [CVE-2026-27825](https://github.com/sooperset/mcp-atlassian/security/advisories/GHSA-xjgw-4wvw-rgm4)（文件写入导致代码执行，CVSS 9.0）和 [CVE-2026-27826](https://github.com/sooperset/mcp-atlassian/security/advisories/GHSA-7r34-79r5-rcc9)（请求头 SSRF，CVSS 8.2）<br>2026 年已发布 [74 份安全通告](https://github.com/sooperset/mcp-atlassian/security/advisories)，最新一份已在 v0.24.9 中修复 |
| [Softeria ms-365-mcp-server](https://github.com/softeria/ms-365-mcp-server) · 📄 持续更新文档 | 通过 Graph API 覆盖 Outlook、Teams、SharePoint 和 OneDrive<br>与上文官方的 Microsoft Agent 365 / Work IQ 服务器不同，无需 Microsoft 365 Copilot 许可证 |
| [ankitpokhrel/jira-cli](https://github.com/ankitpokhrel/jira-cli) · 📄 持续更新文档 | 交互式终端 Jira 客户端（并非 MCP）：提供工单流转、关联、克隆、CSV/JSON 输出的 TUI<br>支持 PAT/bearer、basic 或 mTLS 认证；最新版本 v1.7.0，仍在持续收到活跃的 PR（分页、工作日志 CRUD） |

## 📚 5. 技能库

| 来源 | 事实 |
| --- | --- |
| [alirezarezvani/claude-skills: project-management](https://github.com/alirezarezvani/claude-skills/tree/main/project-management) · 📄 持续更新文档 | senior-pm（项目组合健康度、风险、资源配置）、scrum-master、jira-expert、confluence-expert、meeting-analyzer<br>使用蒙特卡洛预测而非固定日期 |
| [langpingxue/atlassian-skills](https://github.com/langpingxue/atlassian-skills) · 📄 持续更新文档 | 面向 Cloud 和 Data Center 的专注型 Jira、Confluence 和 Bitbucket 技能<br>包含只读变体 |
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) · 📄 持续更新文档 | **72** 个技能（另加 9 个插件中的 42 个串联工作流），更偏向产品管理方向（探索、优先级排序、战略、上市策略） |
| [SpillwaveSolutions/jira](https://github.com/SpillwaveSolutions/jira) · 📄 持续更新文档 | 基于 Atlassian MCP 服务器构建的专注型 JIRA 技能<br>覆盖工单、Epic、Sprint，以及为跨客户工作的顾问提供的多实例配置 |
| [numal-ai/project-manager-skills](https://github.com/numal-ai/project-manager-skills) · 📄 持续更新文档 | 面向 Claude Code、Claude Cowork、claude.ai 和 OpenAI Codex 的 **17** 个免费技能<br>状态报告、RAID 日志、决策日志、会议纪要/议程、RACI 矩阵、干系人地图与沟通计划、变更控制、经验教训登记册<br>按技能单独安装，例如 `/plugin install raid-log --marketplace numal-ai/project-manager-skills` |
| [Claude Code Playbooks: project management skills](https://www.claudecodehq.com/playbooks/project-management-bootstrapper) · 📅 7/24/26（社区，[来源](https://github.com/chrisblattman/claudeblattman)） | 4 个技能，覆盖反复出现的 PM 环境搭建流程：项目脚手架工具（文件夹、README、TODO 追踪、干系人模板）、史诗拆解为用户故事、优先级框架选择器、评分式风险缓解规划器<br>通过 `npx ccplaybooks add project-management-bootstrapper` 安装，或复制页面中展示的 CLAUDE.md 模板 |

## 💻 6. CLI 扩展

| 来源 | 事实 |
| --- | --- |
| [Codex for (almost) everything](https://openai.com/index/codex-for-almost-everything/)（OpenAI） · 📅 4/16/26 | 新增 **90+** 个 Codex 插件，结合技能、应用集成和 MCP 服务器<br>包含 Atlassian Rovo（协助管理 Jira）、GitLab Issues 和 Microsoft Suite 插件 |
| [Conductor for Gemini CLI](https://www.scriptbyai.com/project-manager-gemini-cli-conductor/) · 📄 持续更新文档 | 免费、开源的 Gemini CLI 扩展<br>将一份 Markdown 计划（`workflow.md`/`plan.md`，通过 `/conductor:setup` 和 `/conductor:implement` 编辑）转化为受管理的实现过程<br>于 2/13/26 新增[自动化的规范、测试和安全审查关卡](https://developers.googleblog.com/conductor-update-introducing-automated-reviews/) |
| [GitHub Agentic Workflows (`gh aw`)](https://github.github.com/gh-aw/) · 📄 持续更新文档 | [于 **10/28/26** 正式发布（GA）](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/)；一个 `gh` CLI 扩展，将 Markdown 工作流加 frontmatter 编译为 `.lock.yml` GitHub Actions 文件<br>可使用 Copilot、Claude Code、Codex、Gemini 或 Pi 作为引擎；默认只读，任何写操作均通过 “safe outputs” 实现<br>以 AI Credits 跟踪支出，提供 `gh aw forecast`/`gh aw audit`，默认上限为每次运行 **1,000** AIC |
| [Copilot CLI v1.0.129](https://github.com/github/copilot-cli/blob/main/changelog.md) · 📅 12/18/26 | 在受信任的工作区中自动加载 `.copilot/skills/` 下的项目技能和 `.copilot/mcp-config.json` 中的 MCP 服务器，无需手动注册<br>建立在 [v1.0.128](https://github.com/github/copilot-cli/releases/tag/v1.0.128) 的 Agent Plugins 1.1 支持（📅 12/16/26）之上：便携式 hook 和技能，以及 MCP 配置文件和扩展 |
| [Claude Code changelog](https://code.claude.com/docs/en/changelog) · 📄 持续更新文档 | v2.1.353（12/18/26）：MCP 服务器提供的技能现已正式发布（GA），结束了自 11/24/26 起的公测<br>同一版本让 `$.mcp.call` 可以调用仅应用可用的 MCP 工具（`asApp: true`），并让 `mcp_tool` hook 在服务器连接断开时阻断操作，除非设置了 `onFailure: "continue"`<br>v2.1.349（12/16/26）：会话现在可以订阅 MCP 服务器推送的事件（Pro/Max/Ultra，需手动开启的公测版）；默认并发子智能体上限从 20 提升到 64 |

GitHub 的 [Automated issue triage gallery example](https://github.github.com/gh-aw/gallery/ai-issue-triage/)（📄 持续更新文档）展示了一个 `gh aw` 工作流，它会在每个新建或重新打开的 Issue 上运行（`gh aw add-wizard githubnext/agentics/issue-triage`）：

```mermaid
flowchart TD
    A["Issue 已创建或重新打开"] --> B["智能体读取 Issue 和仓库，<br>只读权限"]
    B --> C["检查完整性，<br>搜索相关和重复 Issue"]
    C --> D["选择 Issue 类型<br>和优先级标签"]
    D --> E["Safe outputs 仅写入允许的标签<br>（最多 4 个）和一条评论"]
    E --> F["分诊报告或<br>有针对性的澄清问题"]
```

## 🧪 7. 示例

| 来源 | 事实 |
| --- | --- |
| [Ready Solutions AI: Connecting Claude to Jira, GitHub, and Confluence](https://readysolutions.ai/blog/2026-03-29-connecting-claude-jira-github-confluence-mcp/) · 📅 7/1/26 | 同时接入全部三个 MCP 服务器；让 Claude 调研一个工单时，会同时拉取该工单、其评论、关联工单和关联的 Confluence 页面<br>原本“我手动整理要花两个小时”的工作，现在“大约两分钟”就能完成 |
| [Code With Seb: Claude Code + Jira/Linear issue-driven development](https://www.codewithseb.com/blog/claude-code-jira-linear-issue-driven-dev-guide) · 📅 4/20/26 | 一句话引用工单，就能拉取工单、定位文件、修复、测试、提交并更新状态 |
| [DEV: Automating Jira ticket investigation with Claude Code and MCP](https://dev.to/__f4d90f1f20b8/how-i-automate-jira-tickets-investigation-using-claude-code-mcp-5haj) · 📅 4/19/26 | Jira + Confluence + Slack<br>为受阻工单自动起草澄清请求 |
| [mySecond: Connect Claude Code to Linear, Jira, Slack, and your PM stack](https://mysecond.ai/blog/mcp-integrations-product-management) · 📅 3/26/26 | 在一个会话中拉取 Sprint 数据、起草干系人更新并发布到 Slack |
| [Irtiza Hafiz: 6 useful MCPs for engineering managers using Claude Code](https://irtizahafiz.com/blog/6-useful-mcps-for-engineering-managers) · 📅 5/16/26 | 组合使用 Sourcegraph、Slack、Confluence 和 Jira MCP，根据 Slack 上下文创建工单、汇总工单健康状况并评估 Sprint 工作量 |
| [Swarmia: the GitHub and Jira MCP servers are great until you ask them about the whole org](https://www.swarmia.com/blog/github-jira-mcp-servers-engineering-reporting/) · 📅 11/16/26 | 单个工单/PR 的问题几秒钟就能回答；而针对一个公开 GitHub 组织（Grafana，**72,208** 个已合并 PR）查询一整年“按团队统计的周期时间（cycle time by team）”，需要约 **217,000** 次调用，按 5,000 次/小时的用户令牌速率限制计算约需 **43** 小时（按 15,000 次/小时的 GitHub App 令牌计算为 **14.5** 小时）<br>默认一页 `list_pull_requests` 返回的 JSON 约为 **106,000** 个 Token；裁剪到所需字段后降至约 **6,000** 个<br>Atlassian 的 MCP 服务器未公布速率限制；用户在约 20 个并行调用后就会遇到 429 错误 |

⬅ [03 内置智能体](03-built-in-agents.md) · [返回目录](README.md) · [05 成果](05-real-world-results.md) ➡
