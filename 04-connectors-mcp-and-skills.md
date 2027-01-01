# 🔌 Connectors: MCP servers and skills for program management

MCP (Model Context Protocol) servers let an AI assistant read and write your PM tools, while skills package a repeatable workflow (instructions plus scripts) the assistant loads on demand.

## 🎯 At a glance

| Headline | Source |
| --- | --- |
| **10,000+** MCP connectors for Claude; MCP SDK downloads top **700 million**/month | [Anthropic: MCP servers can now ship skills, run tasks, and more](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · 📅 11/24/26 |
| **86,973** servers listed in the Official MCP Registry, still labeled preview, up from 40,565 two months earlier | [DEV: I read all 86,973 servers in the MCP Registry](https://dev.to/vsynary/i-read-all-86973-servers-in-the-mcp-registry-it-doubled-in-two-months-i77) · 📅 12/9/26 |
| **1 million** skills published, nearly **280 million** installs across 70+ agent platforms | [Anthropic: Donating Agent Skills to the Agentic AI Foundation](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) · 📅 10/22/26 |
| **22.9%** of MCP tool-poisoning test cases succeeded with real tool execution, across 12 agent frameworks and 18 models | [arXiv: MCP tool poisoning, a cross-framework measurement](https://arxiv.org/abs/2611.03555) · 📅 11/2/26 |
| Atlassian Rovo MCP v2: **220+** tools, up to **25%** fewer tokens than v1 on the same Jira/Confluence work | [Atlassian MCP brings more of your work within reach of any AI agent](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) · 📅 10/6/26 |
| GitHub Agentic Workflows (`gh aw`) hit [GA **10/28/26**](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/); GitHub's own `gh-aw` repo runs [**360+** active agentic workflows](https://github.github.com/gh-aw/blog/2026-11-18-agent-of-the-day/) on it | [GitHub Changelog: GitHub Agentic Workflows generally available](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/) · 📅 10/28/26 |

## 📑 Contents

1. [Background](#-1-background)
2. [Official servers](#-2-official-servers)
3. [Jira, Confluence and GitHub: how far automation goes](#-3-jira-confluence-and-github-how-far-automation-goes)
4. [Before you connect: security](#-4-before-you-connect-security)
5. [Community servers](#-5-community-servers)
6. [Skill libraries](#-6-skill-libraries)
7. [CLI extensions](#-7-cli-extensions)
8. [Examples](#-8-examples)

```mermaid
flowchart TD
    AI["AI assistant<br/>(Claude, ChatGPT, Copilot, Gemini)"] --> MCP["MCP"]
    MCP --> T["Your PM tools:<br/>Jira, Confluence, Microsoft Planner,<br/>Slack, GitHub, Asana, monday.com"]
    AI --> Skills["skills: reusable instructions"]
```

## 🗒 1. Background

| Source | Facts |
| --- | --- |
| [Model Context Protocol: introduction](https://modelcontextprotocol.io/docs/getting-started/intro) · 📄 Living doc | Anthropic's open protocol for connecting an AI assistant to external tools and data |
| [Anthropic: Agent Skills overview](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) · 📄 Living doc | SKILL.md format: instructions plus scripts an assistant loads only when needed |
| [anthropics/skills](https://github.com/anthropics/skills) · 📄 Living doc | Official example skills; template for writing your own |
| [Anthropic: MCP servers can now ship skills, run tasks, and more with Claude](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · 📅 11/24/26 | "Skills over MCP" entered public beta on 11/24/26 (generally available in Claude Code since v2.1.353, 12/18/26): a server publishes skills alongside its tools, loaded only when needed; Atlassian is an early adopter<br>Tasks and Elicitation (background work, mid-task check-ins) now generally available<br>MCP SDK downloads top **700 million**/month (up from 400 million on [7/28/26](https://claude.com/resources/articles/bringing-mcp-2026-07-28-to-claude)), **10,000+** MCP connectors for Claude |
| [Anthropic: Donating Agent Skills to the Agentic AI Foundation](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) · 📅 10/22/26 | Agent Skills moved from an Anthropic-only standard to the Linux Foundation's Agentic AI Foundation, alongside MCP<br>**70+** agent platforms have integrated it<br>**1 million** skills published with nearly **280 million** installs |
| [Official MCP Registry](https://registry.modelcontextprotocol.io/) · 📅 12/9/26 | Community-run (not an Anthropic product, though Anthropic contributes) centralized metadata index of publicly listed MCP servers<br>**86,973** servers as of 12/9/26, up from 40,565 two months earlier ([DEV: full registry crawl](https://dev.to/vsynary/i-read-all-86973-servers-in-the-mcp-registry-it-doubled-in-two-months-i77)), still labeled preview<br>Anthropic separately curates its own vetted Claude connector directory (inside the Claude app, sign-in needed) of reviewed official servers |
| [Interoperable Context: an open letter](https://interoperable-context.org/en/letter) (OpenAI, Notion, Microsoft, NVIDIA) · 📅 12/7/26 | Pledge to let users pair the agents they choose with context they control<br>Names MCP, AGENTS.md, Agent Skills and Agent Plugins as the existing foundations |
| [VS Code 1.147](https://code.visualstudio.com/updates/v1_147) · 📅 12/3/26 | Skills over MCP (SEP-2640) ships enabled by default: an MCP server's skills surface as slash commands, with a one-time per-server approval prompt before VS Code loads them<br>Opt out via `chat.agentHost.mcpSkills.enabled`; needs the Copilot harness (Local harness deprecated, removal planned February 2027)<br>Confirms Agent Skills now reach beyond Claude: Anthropic, Microsoft, and MCP server vendors share one skill format |

## 🧰 2. Official servers

| Tool | Hosting and auth | Cloud / Data Center | Notable |
| --- | --- | --- | --- |
| [Atlassian Rovo MCP server](https://github.com/atlassian/atlassian-mcp-server) (Jira, Confluence, JSM, Compass) · 📄 Living doc | Hosted, OAuth (`mcp.atlassian.com/v2/mcp`); [setup guide](https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/) | Cloud only (Server/Data Center via community server below) | [Changelog](https://developer.atlassian.com/cloud/rovo-mcp/changelog/) · 📅 12/23/26 · adds `updateGoal` (12/22/26) and Focus Area tags (12/23/26)<br>[v2 announcement](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) · 📅 10/6/26 · **220+** tools, up to **25%** fewer tokens than v1<br>[Credits](https://support.atlassian.com/rovo/docs/rovo-usage-limits/): 25/user Standard, 70 Premium, 150 Enterprise; overage $0.01/credit from 12/3/26<br>12/1/26: admins choose whether one connection can reach more than one site and workspace (rolling out early December 2026)<br>[`generate-status-report`](https://github.com/atlassian/atlassian-mcp-server/tree/main/skills/generate-status-report) skill; see also [Atlassian + Anthropic partnership guide](https://www.atlassian.com/partnerships/anthropic/guide) |
| [Trello MCP server](https://trello.com/mcp) · 📄 Living doc | Hosted, OAuth 2.0 (`mcp.trello.com/v1`); listed separately from the Atlassian Rovo MCP, which Atlassian plans to extend to Trello | Cloud only | Boards, lists and cards, with the same access you have in Trello<br>No permanent delete (archive only) |
| [Microsoft Planner MCP server](https://techcommunity.microsoft.com/blog/plannerblog/enable-agentic-work-management-with-microsoft-planner-mcp-server/4529339) · 📅 6/16/26 | Part of Microsoft's Work IQ APIs | Cloud only | GA 6/16/26<br>Basic plans only; premium features (dependencies, custom fields) not yet supported<br>[Catalog of official Microsoft MCP servers](https://github.com/microsoft/mcp) |
| [Slack MCP server](https://docs.slack.dev/ai/slack-mcp-server/) · 📅 11/6/26 | Hosted, needs admin approval | Cloud only | [GA 2/17/26](https://slack.com/blog/news/mcp-real-time-search-api-now-available) alongside Real-Time Search API<br>Search, read, and post messages<br>[Slackbot MCP Client](https://docs.slack.dev/changelog/2026/06/18/slackbot-mcp-client) (6/18/26) lets Slack call external MCP servers' tools |
| [GitHub MCP server](https://github.com/github/github-mcp-server) · 📅 12/17/26 | Hosted remote (OAuth) or self-hosted/local; read-only mode available | GitHub.com and Enterprise | Issues, PRs, projects<br>[v2.2.0 "The one with Skills"](https://github.com/github/github-mcp-server/releases/tag/v2.2.0) 📅 11/16/26 replaces server instructions with filtered MCP skills via `--features=skills`<br>[17 more services (Azure DevOps, Trello) now connect to Copilot via GitHub-verified MCP servers, joining 30+ already available](https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/) 📅 12/3/26<br>[v2.4.1](https://github.com/github/github-mcp-server/releases/tag/v2.4.1) 📅 12/17/26 adds [`list_code_quality_findings`](https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/) 📅 12/17/26 (Code Quality must be enabled, not on GitHub Enterprise Server), a pull request auto-merge tool, and issue planning statuses (including Draft)<br>[v2.4.2](https://github.com/github/github-mcp-server/releases/tag/v2.4.2) 📅 12/22/26 moves `get_file_blame` out of Insiders mode and lets agents choose which fields security alerts return<br>[Pull request artifacts](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/) 📅 12/15/26 (public preview): agents read and write evidence on a PR once the `pull_request_artifacts` feature is on (v2.3.0+) |
| [GitHub Noodles](https://blog.github.com/changelog/2026-12-15-github-noodles-in-technical-preview/) · 📅 12/15/26 | Technical preview, invite/waitlist only | GitHub.com | Shared workspace next to a repo for humans and coding agents: docs, whiteboards, clickable HTML mockups, decisions with an owner and deadline<br>Local agents (including Claude) connect via a Noodles plugin bundling an MCP server, tools and skills to read the workspace and post progress<br>No GA date given; Copilot features in Noodles bill against GitHub AI Credits |
| [MCP Apps in the GitHub Copilot app](https://blog.github.com/changelog/2026-12-16-mcp-apps-in-ghcp-app-public-preview/) · 📅 12/16/26 | Public preview, triggered when a connected MCP server returns an MCP App | GitHub.com (Copilot app) | A tool's output can render as an interactive UI (chart, dashboard, form) inline in the conversation or a session side panel, e.g. the Datadog MCP server for a latency chart or Excalidraw MCP server for an architecture diagram<br>Tools without an interactive view keep working exactly as before |
| [Copilot Automations: easier sharing and new tools](https://blog.github.com/changelog/2026-12-15-copilot-automations-easier-sharing-and-new-tools/) · 📅 12/15/26 | Hosted, cloud-run automations (prompts + triggers + tools) | GitHub.com | Automations can now be copied to another repo or shared via a link capturing a snapshot of that automation's triggers, tools and prompt<br>Can read, create, and manage issue/PR artifacts, e.g. reproducing a reported bug and attaching repro steps, or testing a PR in a browser and attaching the results |
| [GitHub Copilot for Jira](https://docs.github.com/en/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-jira) (cloud agent) · 📅 6/25/26 | Atlassian Forge app + GitHub App, both required | Jira Cloud with Rovo activated + GitHub | GA 6/25/26 ([changelog](https://github.blog/changelog/2026-06-25-github-copilot-for-jira-is-now-generally-available/)); assign/@mention/Jira-automation trigger opens a draft PR and **streams progress live into the Jira issue**<br>Confluence context via MCP shipped during the preview; follow-up instructions from the linked GitHub agents panel update the same PR |
| [Asana MCP server](https://developers.asana.com/docs/using-asanas-mcp-server) · 📅 6/4/26 | Hosted, OAuth, Streamable HTTP (`mcp.asana.com/v2/mcp`) | Cloud only | [v2 GA 2/4/26, fully replaced v1 on 8/5/26](https://forum.asana.com/t/new-v2-mcp-server-now-generally-available/1122647)<br>Adds [`create_tasks`, `add_comment`, `create_project_status_update`](https://developers.asana.com/docs/mcp-tools-reference) |
| [monday.com MCP](https://developer.monday.com/api-reference/docs/mondaycom-mcp) · 📄 Living doc | Hosted | Cloud only | **60+** tools over the GraphQL API<br>[Daily API call limits](https://developer.monday.com/api-reference/docs/rate-limits) · 📄 Living doc · by plan: **200** Free, **1,000** Standard/Basic, **10,000** Pro, **25,000** Enterprise<br>[SSE fully retired for Streamable HTTP only](https://developer.monday.com/api-reference/docs/integrate-with-monday-mcp) (`mcp.monday.com/mcp`)<br>Separate Apps MCP for app development |
| [Linear MCP server](https://linear.app/docs/mcp) · 📅 12/3/26 | Hosted, OAuth 2.1, Streamable HTTP (SSE deprecated but still available as a fallback) | Cloud only | Added [initiative/milestone/project-update tools](https://linear.app/changelog/2026-02-05-linear-mcp-for-product-management) 2/5/26<br>[Linear Documents](https://linear.app/changelog/2026-12-03-linear-documents) 📅 12/3/26 keeps specs alongside projects, editable by Linear Agent or any MCP-connected agent<br>Same release: an MCP connection can now be limited to specific teams, for both reads and writes |
| [Notion MCP](https://developers.notion.com/guides/mcp/get-started-with-mcp) · 📄 Living doc | Hosted, OAuth, Streamable HTTP (`mcp.notion.com/mcp`); self-hosted repo no longer actively maintained | Cloud only | Legacy SSE endpoint retires 2/23/27<br>[Notion 3.8 Skills API](https://www.notion.com/releases/2026-10-13) · 📅 10/13/26 · syncs SKILL.md pages to Claude, ChatGPT, and other agents via GitHub<br>[Overhauled Notion MCP](https://www.notion.com/releases/2026-10-19) 📅 10/19/26: memory sync live, skills via MCP announced as coming soon<br>[makenotion/claude-code-notion-plugin](https://github.com/makenotion/claude-code-notion-plugin) · 📄 Living doc · one-click installs the MCP server plus Cookbook skills |
| [Smartsheet MCP server](https://developers.smartsheet.com/ai-mcp/smartsheet/mcp-server) · 📄 Living doc | Hosted | Cloud only | Also reachable from ChatGPT, Microsoft 365 Copilot, and Gemini Enterprise<br>Added scenario-planning/portfolio tools (`list_portfolios`, `get_portfolio`)<br>Open-source CLI Agent Power Tools for stand-up prep and risk scans |
| [ClickUp MCP server](https://developer.clickup.com/docs/connect-an-ai-assistant-to-clickups-mcp-server) · 📅 12/3/26 | Hosted, OAuth 2.1 only (`mcp.clickup.com/mcp`) | Cloud only | GA, **73** tools: tasks, docs, time tracking, comments<br>[`clickup_delete_task`/`clickup_delete_comment`](https://developer.clickup.com/docs/mcp-tools) listed as sensitive deletion tools |
| [ProjectManager MCP server](https://www.projectmanager.com/blog/mcp-server) · 📅 12/7/26 | Hosted | Cloud only | Read/write access to live projects, tasks, and team workload<br>Works with Claude, ChatGPT, GitHub Copilot, and Cursor |
| [Celoxis MCP](https://www.celoxis.com/kb/latest/mcp/concepts/overview) · 📄 Living doc (beta) | Access token, works for SaaS and on-premises accounts | Both | Projects, tasks, people, and reports via natural language, following the user's own permissions<br>Desktop apps only (ChatGPT Desktop, Claude Desktop, Cursor), no browser-based clients |
| [Wrike MCP server](https://developers.wrike.com/docs/wrike-mcp-server-overview) · 📄 Living doc | Hosted, Streamable HTTP (`mcp.wrike.com/v2`), out of beta on every plan | Cloud only | [**34** tools](https://developers.wrike.com/docs/available-tools-on-wrike-mcp): search, task/project creation, bulk updates up to 20 items, approvals, request forms<br>No delete, time tracking, or webhook tools yet<br>Also built in to Claude, ChatGPT, and Gemini; v1 deprecated, support ends 2/28/27 |
| [Azure DevOps MCP server](https://github.com/microsoft/azure-devops-mcp) · 📅 8/5/26 | Hosted remote server recommended (Streamable HTTP, Microsoft Entra auth) over the older local/stdio server | Azure DevOps Services (cloud) only, not on-premises | [GA 8/5/26](https://devblogs.microsoft.com/devops/azure-devops-remote-mcp-server-ga/)<br>Work items, pull requests, builds, test plans<br>Dedicated Boards toolset: query, create, update, link, comment on work items |
| [Airtable MCP server](https://airtable.com/developers/agents/mcp/getting-started) · 📄 Living doc | Hosted (`mcp.airtable.com/mcp`), included with any plan | Cloud only | Skills library added August 2026, including a product-ops skill for launch coordination and roadmaps<br>Forms/interface-only access for non-builders<br>[Automations](https://community.airtable.com/announcements-6/new-build-and-manage-automations-with-ai-agents-48471) arrive paused for human activation; fully supported triggers include record created, updated, or matching conditions, scheduled time, form submitted, and record entering a view |
| [Basecamp MCP](https://github.com/basecamp/basecamp-cli) · 📄 Living doc | Local stdio only, shipped inside the official Basecamp CLI (`basecamp mcp`) | n/a | **16** domain-gateway tools, `--read-only` mode<br>This local server does not serve web clients; ChatGPT, Claude and Grok use Basecamp's official connectors (11/3/26, see [03](03-built-in-agents.md#-1-work-management)) |
| [Superhuman Docs (formerly Coda) MCP: tools and endpoints](https://docs.superhuman.com/@bharat-batra/tools-and-endpoints) · 📄 Living doc | Hosted | Cloud only | Tools read and write content across docs<br>Includes permanent document deletion, which cannot be undone |
| [Plane MCP server](https://github.com/makeplane/plane-mcp-server) · 📄 Living doc | Hosted (`mcp.plane.so/http/mcp`) or self-hosted, MIT-licensed | Both (open source) | **33** tools: work items, cycles, modules, releases, customers |
| [Aha! Software MCP server](https://www.aha.io/blog/introducing-the-aha-software-mcp-server) · 📄 Living doc | Official | Cloud | Initiatives, features, requirements, roadmaps<br>Create/update records (no delete) once edit access is enabled in the account's AI controls |
| [Productboard MCP server](https://support.productboard.com/hc/en-us/articles/52211546007443-Productboard-MCP-server) · 📅 12/2/26 | Hosted, OAuth 2.1 (`mcp.productboard.com`); a workspace admin must turn it on | Cloud only | GA 10/29/26 on all plans, no Spark credits used<br>[Tool reference](https://developer.productboard.com/reference/mcp-tool-reference) · 📅 12/21/26 · no tool can delete a document, note or entity<br>Deprecated `spaces_*` tools are due for removal 1/16/27 (`locations_*` replaces them) |
| [OpenProject MCP server](https://www.openproject.org/docs/system-admin-guide/ai/mcp-server/) · 📄 Living doc | Built into your instance (`/mcp`); personal API token or OAuth | Both (open source) | [Free in the Community edition since 18.0](https://www.openproject.org/docs/release-notes/18-0-0/) · 📅 12/2/26<br>Creates and updates work packages<br>No tool deletes a work package (time entries and relations can be deleted) |
| [Miro MCP server](https://developers.miro.com/docs/miro-mcp) · 📅 2/2/26 | Official (`mcp.miro.com`) | Cloud | [**19M+** tool calls](https://miro.com/blog/miro-mcp-server/) since the February 2026 launch; 3 in 4 users outside engineering (product, ops, PM)<br>Reads/builds boards, diagrams, docs, and tables; generates diagrams from code or a pull request; resolves comment threads |
| [Lucid MCP server](https://help.lucid.co/hc/en-us/articles/42578801807508) · 📄 Living doc | Official (`mcp.lucid.app/mcp`) | Cloud | Searches and generates Lucidchart/Lucidspark diagrams and process docs from a prompt<br>Edit Document API for in-place diagram edits plus a ChatGPT Apps SDK integration ([announced 3/26/26](https://www.prnewswire.com/news-releases/lucid-software-advances-mcp-server-offering-and-lucid-ai-capabilities-debuts-process-agent-to-boost-speed-and-clarity-across-teams-302725846.html)) |
| [Figma MCP server](https://developers.figma.com/docs/figma-mcp-server/) · 📄 Living doc | Official remote (`mcp.figma.com/mcp`) | Cloud | Reads design context (components, variables, layout) for code generation<br>Writes back to Figma Design, FigJam, and Slides<br>Relevant to PM work via FigJam roadmaps/retros and the open-beta Figma Specs feature |
| [Zoom MCP servers](https://developers.zoom.us/docs/mcp/) · 📄 Living doc | Official family (`mcp.zoom.us`) | Cloud | Meetings, recordings, transcripts, My Notes, Canvas, agentic search across Zoom plus connected third-party apps (such as Google Drive and Salesforce)<br>Built-in connectors for Claude, ChatGPT, Codex, and Microsoft 365 Copilot |
| [Google Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers) · 📅 11/24/26 | Official, Google-hosted | Cloud | GA 11/24/26: Calendar, Drive, Docs, Sheets, Slides, Chat, Tasks<br>Human-in-the-loop approval via MCP form elicitation gates sensitive actions (send, share, delete, trash)<br>Free [Standard Tier](https://developers.google.com/workspace/guides/quota-usage-tiers) **5,000** MCP requests/day/project/product; [AI agents must use MCP or the Workspace CLI instead of direct REST API calls](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html), enforced from 2/1/27 |
| [Microsoft Agent 365 / Work IQ MCP servers](https://github.com/microsoft/mcp) · 📅 11/3/26 | Pre-certified official servers, gated behind a Microsoft 365 Copilot license and tenant admin approval | Cloud | Outlook mail/calendar, Teams, SharePoint, OneDrive, Word<br>[SharePoint tools in Work IQ](https://techcommunity.microsoft.com/blog/spblog/introducing-sharepoint-tools-in-work-iq/4569917) (**60+** operations, the same ones Copilot in SharePoint uses) reached public preview 11/3/26, billed in Copilot Credits independent of Microsoft 365 Copilot licensing |
| [Box MCP server](https://developer.box.com/guides/box-mcp) · 📄 Living doc | Official hosted gateway; an admin must enable MCP in the Admin Console | Cloud | Preserves Box security policies<br>Older self-hosted community server is now deprecated in favor of this hosted one |
| [Dropbox MCP servers](https://help.dropbox.com/integrations/connect-dropbox-mcp-server) · 📄 Living doc | Two official servers | Cloud | Read/write file server (`mcp.dropbox.com/mcp`, beta): files, Dropbox Sign, Paper<br>Read-only Dash search server spans connected tools (Google Workspace, Slack, GitHub) |
| [Salesforce Hosted MCP Servers](https://developer.salesforce.com/blogs/2026/04/salesforce-hosted-mcp-servers-are-now-generally-available) · 📅 4/29/26 | Official hosted, GA since 4/29/26 | Cloud | Exposes org data, flows, and Apex actions<br>Existing CRUD/field-level-security/sharing permissions enforced per authenticated user<br>[Production orgs need usage-based billing](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/hosted-mcp-servers-overview.html); sandboxes and other non-production orgs run without it |
| [ServiceNow MCP Server Console](https://www.servicenow.com/community/servicenow-otto-articles/action-fabric-mcp-server-mcp-client-and-a2a-explained/ta-p/3557794) · 📅 6/16/26 | Instance-hosted, governed by ServiceNow's AI Control Tower | Cloud (instance-hosted) | Part of ServiceNow's "Action Fabric"<br>[Out-of-the-box servers](https://www.servicenow.com/community/itsm-blog/servicenow-launches-out-of-the-box-mcp-servers-for-claude/ba-p/3596376) for ITSM, ITOM, CMDB, SPM reached GA 9/10/26 for Claude, Copilot, and Gemini<br>Requires Zurich Patch 9 or Australia Patch 2 or later |
| [Workday Agent-Ready Tools](https://www.workday.com/en-us/ai-platform/agent-tools-mcp.html) · 📅 10/23/26 | MCP-based connectors, GA for external agents as of [Workday Rising 2026](https://newsroom.workday.com/2026-10-13-Workdays-Trusted-Agent-Platform-Now-Delivers-Headless-Access-to-HR-and-Finance%2C-Letting-Customers-Build-and-Run-Lawful-AI-Agents) on 10/13/26 | Cloud | HR and finance data<br>Separate [Adaptive Planning MCP server](https://doc.workday.com/adaptive-planning/en-us/what-s-new/releases/2026r2-release-notes/2026r2-planning-for-hcm-and-financials/adaptive-planning-mcp-server.html) reached limited availability 10/23/26<br>[Requires Extend Professional](https://doc.workday.com/admin-guide/en-us/workday-ai/agents/external-agents/connect-an-external-agent-with-workday-mcp.html) licensing |

## 🔗 3. Jira, Confluence and GitHub: how far automation goes

An end-to-end PM pipeline today chains a hosted Atlassian server, a GitHub server, and a CI system, with a human approval gate wherever a write crosses a trust boundary.

```mermaid
flowchart TD
    A["Meeting notes or<br>Slack thread"] --> B["Agent<br>(Claude Code, Copilot)"]
    B --> C["Create/update issue<br>(Atlassian Rovo MCP)"]
    C --> D["Open PR, link issue<br>(GitHub MCP, gh CLI)"]
    D --> E["CI runs<br>(GitHub Actions, gh aw)"]
    D --> I["Code Quality findings listed/triaged<br>(GitHub MCP list_code_quality_findings)"]
    E --> H["Evidence attached to issue/PR<br>(Copilot Automations artifacts)"]
    I --> H
    H --> F["Status page/release notes<br>(Rovo MCP: Confluence)"]
    F --> G["Weekly report<br>(generate-status-report skill)"]
    E -.->|"approval gate"| D
    C -.->|"approval gate"| B
```

**Capability matrix**, from each server's own docs:

| PM action | Atlassian Rovo MCP | sooperset mcp-atlassian | GitHub MCP | gh CLI / Actions |
| --- | --- | --- | --- | --- |
| Search issues by JQL | ✅ | ✅ | ❌ | ❌ |
| Create / transition issue | ✅ | ✅ | ❌ (GitHub issues only) | ❌ |
| Update sprint | ✅ via v2 discover tools | ✅ dedicated sprint tools | ❌ | ❌ |
| Create/update Confluence page | ✅ | ✅ | ❌ | ❌ |
| Link PR to issue | ❌ | ❌ | ✅ | ✅ native `gh pr`/`gh issue` |
| Trigger / read CI | ❌ | ❌ | ✅ `actions` toolset | ✅ `gh run`, `gh workflow` |
| Write release notes | ⚠️ via status-report skill, not release-specific | ❌ | ⚠️ no dedicated release toolset yet | ✅ `gh release create --generate-notes` |
| Portfolio/epic rollups (Jira Align) | ✅ `read_jira_align` / `write_jira_align` toolsets, added 11/2/26 ([changelog](https://developer.atlassian.com/cloud/rovo-mcp/changelog/) · 📅 12/23/26) | ❌ | ❌ | ❌ |

| Source for the matrix | Marker |
| --- | --- |
| [Atlassian Rovo MCP changelog](https://developer.atlassian.com/cloud/rovo-mcp/changelog/) | 📅 12/23/26 |
| [Atlassian MCP brings more of your work within reach of any AI agent](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) | 📅 10/6/26 |
| [generate-status-report skill](https://github.com/atlassian/atlassian-mcp-server/blob/main/skills/generate-status-report/SKILL.md) | 📄 Living doc |
| [sooperset/mcp-atlassian tools reference](https://mcp-atlassian.soomiles.com/docs/tools-reference) | 📄 Living doc |
| [GitHub MCP server toolsets](https://github.com/github/github-mcp-server/blob/main/docs/server-configuration.md) | 📄 Living doc |
| [GitHub CLI release docs](https://cli.github.com/manual/gh_release_create) | 📄 Living doc |
| [GitHub Copilot server-to-server authentication GA](https://github.blog/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/) | 📅 12/3/26 |

A tool-count chart is skipped here: the official Rovo count (**220+** tools) and the GitHub MCP server's **5** default plus **18** optional toolsets measure different units, and sooperset/mcp-atlassian's own docs, DeepWiki, and mcp.so each report a different tool total (**98**, **72**, **77**) for the same repo as it actively consolidates, so no honest single-axis comparison exists yet.

**Automation levels**:

| Level | What runs unattended | Enabled by | Human stays in the loop for |
| --- | --- | --- | --- |
| 0: Manual | Nothing; PM works in the Jira/Confluence/GitHub UI | n/a | Every action |
| 1: Assisted read | Agent searches/reads (JQL, CI status, page content) | Any MCP server above, read-only mode | All writes |
| 2: Drafted write | Agent drafts an issue, PR, or status page for review | Rovo MCP, mcp-atlassian, GitHub MCP (write scope requested) | Approving/publishing the draft |
| 3: Scoped write | Agent creates/transitions issues, opens PRs, edits Confluence pages within a pre-granted OAuth/PAT scope | Rovo MCP v2 write/execute tiers, GitHub MCP (non-lockdown) | Destructive "execute" actions, merges |
| 4: Unattended pipeline | Scheduled or triggered agent runs the full notes-to-report chain with no per-step prompt | `gh aw` (safe-outputs, threat detection, AI-credit caps); [GitHub Copilot server-to-server auth (GA)](https://github.blog/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/) 📅 12/3/26 lets a Copilot-SDK agent act under its own GitHub App installation token, no signed-in user's credentials needed; the next gh aw release replaces its native Jira, Linear and Azure DevOps tools with a declarative connector runtime ([changelog, Unreleased](https://raw.githubusercontent.com/github/gh-aw/main/CHANGELOG.md) · 📄 Living doc) | Frontmatter-declared approval gates and spend caps only |

**GitHub Copilot for Jira** reaches the same outcome without MCP setup: a PM assigns the agent on a Jira work item and it opens the pull request, with no one relaying context by hand. Steps from GitHub's [integration guide](https://docs.github.com/en/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-jira) (📄 Living doc):

```mermaid
sequenceDiagram
    participant PM
    participant Jira
    participant Copilot as Copilot cloud agent
    participant GitHub
    PM->>Jira: Assign @GitHub Copilot<br/>or Jira automation rule
    Jira->>Copilot: Work item context
    Copilot->>GitHub: Open draft pull request
    Copilot-->>Jira: Stream progress<br/>live to chat panel
    PM->>GitHub: Follow-up in the<br/>agents panel<br/>(linked from Jira)
    GitHub->>Copilot: Update the same<br/>pull request
```

## 🔒 4. Before you connect: security

A connector gives an agent your access, so vet the server (and any skill you install) and keep write tools behind approval.

This picture shows the two things to do before you connect a server and, below each, a finding from the table that shows why.

```mermaid
flowchart TD
    A["A connector gives an agent<br/>your access"] --> V["Vet the server"]
    A --> W["Keep write tools<br/>behind approval"]
    V -->|"why"| S["One scanner is not enough:<br/>one missed most malicious samples,<br/>one setup flagged every harmless one"]
    W -->|"why"| N["Nearly all audited servers<br/>make no external authorization<br/>decision before a tool runs"]
```

| Source | Facts |
| --- | --- |
| [JFrog: fake agent skills climb the skills.sh rankings](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) · 📅 12/21/26 | About **10,000** fake skills seen; **4,628** on GitHub confirmed to carry a loader for a Windows infostealer<br>Each told the coding agent to run a script on install, so read a skill's scripts before installing it<br>A scanner warning did not remove a listing: Snyk rated **34%** of the GitHub set malicious, Socket **10%** |
| [State of MCP Security](https://www.michaelcgood.com/research/state-of-mcp-security/) (Michael Good, independent static audit of 100 open-source servers) · 📅 12/16/26 | **99.0%** make no external authorization decision before a tool runs<br>**47.9%** (45 of 94) combine all three "lethal trifecta" capabilities with no per-tool check<br>Reads source code only, so gateways or platform controls around a deployment are not measured |
| [arXiv: Characterizing malicious MCP server packages](https://arxiv.org/abs/2612.16868v1) · 📅 12/10/26 | Do not rely on one scanner: MCP Shield caught **3.05%** of malicious samples, Snyk Agent Scan **71.76%** (with **25.97%** specificity)<br>One Cisco scanner setup caught **100%** but with **0%** specificity (it flagged every benign one too) |
| [arXiv: MCP tool poisoning, a cross-framework measurement](https://arxiv.org/abs/2611.03555) · 📅 11/2/26 | **22.9%** attack success; **12.1%** of the successful cases verifiably leaked a secret<br>Resistance depended on the model: nine core frameworks clustered within 23 to 26% |

## 🌐 5. Community servers

| Source | Facts |
| --- | --- |
| [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) · 📅 12/10/26 | Practical default for Jira/Confluence Server and Data Center (8.14+/6.0+) since the official Rovo server is Cloud-only<br>**6.3k** stars, MIT, PyPI release 12/27/26; supports PAT, mTLS, and OAuth 2.0<br>Before upgrading to [v0.25.2](https://github.com/sooperset/mcp-atlassian/releases/tag/v0.25.2) 📅 12/27/26: `jira_edit_comment` can now delete a comment and `jira_update_issue` can delete attachments, so allowing them also allows deletion (read-only mode blocks both)<br>[74 security advisories](https://github.com/sooperset/mcp-atlassian/security/advisories) 📄 Living doc published in 2026, including [CVE-2026-27825](https://github.com/sooperset/mcp-atlassian/security/advisories/GHSA-xjgw-4wvw-rgm4) 📅 2/24/26 (file write to code execution, CVSS 9.0), patched in v0.17.0 |
| [Softeria ms-365-mcp-server](https://github.com/softeria/ms-365-mcp-server) · 📄 Living doc | Covers Outlook, Teams, SharePoint, and OneDrive via the Graph API<br>No Microsoft 365 Copilot license required, unlike the official Microsoft Agent 365 / Work IQ servers above |
| [ankitpokhrel/jira-cli](https://github.com/ankitpokhrel/jira-cli) · 📄 Living doc | Interactive terminal Jira client (not MCP): TUI with transitions, linking, cloning, CSV/JSON output<br>PAT/bearer, basic, or mTLS auth; latest release v1.7.0, still getting active PRs (pagination, worklog CRUD) |

## 📚 6. Skill libraries

| Source | Facts |
| --- | --- |
| [SkillsBench: how well do agent skills work?](https://arxiv.org/abs/2602.12670) (arXiv, v4) · 📅 6/14/26 | Curated skills raised the average pass rate from **33.9%** to **50.5%** on **87** tasks across 18 model and harness setups<br>Focused skills (at most three modules) beat larger bundles |
| [alirezarezvani/claude-skills: project-management](https://github.com/alirezarezvani/claude-skills/tree/main/project-management) · 📄 Living doc | senior-pm (portfolio health, risk, resourcing), scrum-master, jira-expert, confluence-expert, meeting-analyzer<br>Monte Carlo forecasts instead of fixed dates |
| [langpingxue/atlassian-skills](https://github.com/langpingxue/atlassian-skills) · 📄 Living doc | Focused Jira, Confluence, and Bitbucket skills for Cloud and Data Center<br>Includes a read-only variant |
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) · 📄 Living doc | **72** skills (plus 42 chained workflows across 9 plugins), more product-management oriented (discovery, prioritization, strategy, go-to-market) |
| [SpillwaveSolutions/jira](https://github.com/SpillwaveSolutions/jira) · 📄 Living doc | Focused JIRA skill built on the Atlassian MCP server<br>Covers issues, epics, sprints, and multi-instance setups for consultants working across clients |
| [numal-ai/project-manager-skills](https://github.com/numal-ai/project-manager-skills) · 📄 Living doc | **17** free skills for Claude Code, Claude Cowork, claude.ai, and OpenAI Codex<br>Status reports, RAID log, decision log, meeting minutes/agendas, RACI matrix, stakeholder map and comms plan, change control, lessons-learned register<br>Installs per-skill, e.g. `/plugin install raid-log --marketplace numal-ai/project-manager-skills` |
| [Claude Code Playbooks: project management skills](https://www.claudecodehq.com/playbooks/project-management-bootstrapper) · 📅 2/27/26 (community, [source](https://github.com/chrisblattman/claudeblattman)) | 4 skills for the recurring PM setup loop: project bootstrapper (folders, README, TODO tracking, stakeholder templates), epic-to-story breakdown, prioritization-framework picker, scored risk-mitigation planner<br>Install via `npx ccplaybooks add project-management-bootstrapper` or copy the CLAUDE.md template shown on the page |

## 💻 7. CLI extensions

| Source | Facts |
| --- | --- |
| [Codex for (almost) everything](https://openai.com/index/codex-for-almost-everything/) (OpenAI) · 📅 4/16/26 | Added **90+** Codex plugins that combine skills, app integrations and MCP servers<br>Includes Atlassian Rovo (to help manage Jira), GitLab Issues and Microsoft Suite plugins |
| [Conductor](https://github.com/gemini-cli-extensions/conductor) · 📄 Living doc | Open-source (Apache-2.0) spec-driven plugin, now for Antigravity and Claude Code (it began as a Gemini CLI extension)<br>Keeps product, tech-stack, workflow and per-feature "track" specs as markdown in the repo<br>[Automated review gates](https://developers.googleblog.com/conductor-update-introducing-automated-reviews/) · 📅 2/13/26 · check guidelines, tests and security |
| [GitHub Agentic Workflows (`gh aw`)](https://github.github.com/gh-aw/) · 📄 Living doc | [GA **10/28/26**](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/); a `gh` CLI extension that compiles a markdown workflow plus frontmatter into a `.lock.yml` GitHub Actions file<br>Runs Copilot, Claude Code, Codex, Gemini, or Pi as the engine; read-only by default with "safe outputs" for any write<br>Tracks spend in AI Credits, `gh aw forecast`/`gh aw audit`, default cap **1,000** AIC/run |
| [Copilot CLI v1.0.129](https://github.com/github/copilot-cli/blob/main/changelog.md) · 📅 12/18/26 | Loads project skills from `.copilot/skills/` and MCP servers from `.copilot/mcp-config.json` automatically in trusted workspaces, no manual registration<br>Builds on [v1.0.128's](https://github.com/github/copilot-cli/releases/tag/v1.0.128) Agent Plugins 1.1 support (📅 12/16/26): portable hooks and skills, plus MCP profiles and extensions |
| [Claude Code changelog](https://code.claude.com/docs/en/changelog) · 📄 Living doc | v2.1.353 (12/18/26): skills from MCP servers are now generally available, graduating out of the 11/24/26 beta<br>Same release lets `$.mcp.call` reach app-only MCP tools (`asApp: true`) and makes `mcp_tool` hooks block an action when the server's connection drops, unless `onFailure: "continue"` is set<br>v2.1.349 (12/16/26): a session can subscribe to events pushed from an MCP server (opt-in beta, Pro/Max/Ultra); default concurrent-subagent limit raised from 20 to 64 |

GitHub's [Automated issue triage gallery example](https://github.github.com/gh-aw/gallery/ai-issue-triage/) (📄 Living doc) shows a `gh aw` workflow that runs on every new or reopened issue (`gh aw add-wizard githubnext/agentics/issue-triage`):

```mermaid
flowchart TD
    A["Issue opened or reopened"] --> B["Agent reads issue and repo,<br>read-only permissions"]
    B --> C["Check completeness,<br>search related and duplicate issues"]
    C --> D["Choose issue type<br>and priority labels"]
    D --> E["Safe outputs write only allowed labels<br>(max 4) and one comment"]
    E --> F["Triage report or<br>focused clarifying questions"]
```

## 🧪 8. Examples

| Source | Facts |
| --- | --- |
| [Ready Solutions AI: Connecting Claude to Jira, GitHub, and Confluence](https://readysolutions.ai/blog/2026-03-29-connecting-claude-jira-github-confluence-mcp/) · 📅 7/1/26 | Wired all three MCP servers at once; asking Claude to research one ticket pulled the ticket, its comments, linked tickets, and linked Confluence pages<br>What "would have taken me two hours to assemble by hand" took "about two minutes" |
| [Code With Seb: Claude Code + Jira/Linear issue-driven development](https://www.codewithseb.com/blog/claude-code-jira-linear-issue-driven-dev-guide) · 📅 4/20/26 | One-sentence ticket reference pulls the ticket, finds the file, fixes it, tests, commits, and updates status |
| [DEV: Automating Jira ticket investigation with Claude Code and MCP](https://dev.to/__f4d90f1f20b8/how-i-automate-jira-tickets-investigation-using-claude-code-mcp-5haj) · 📅 4/19/26 | Jira + Confluence + Slack<br>Auto-drafts clarification requests for blocked tickets |
| [mySecond: Connect Claude Code to Linear, Jira, Slack, and your PM stack](https://mysecond.ai/blog/mcp-integrations-product-management) · 📅 3/26/26 | Pulls sprint data, drafts the stakeholder update, posts it to Slack in one session |
| [Irtiza Hafiz: 6 useful MCPs for engineering managers using Claude Code](https://irtizahafiz.com/blog/6-useful-mcps-for-engineering-managers) · 📅 5/16/26 | Sourcegraph, Slack, Confluence, and Jira MCPs combined to create tickets from Slack context, summarize ticket health, and assess sprint workload |
| [Swarmia: the GitHub and Jira MCP servers are great until you ask them about the whole org](https://www.swarmia.com/blog/github-jira-mcp-servers-engineering-reporting/) · 📅 11/16/26 | Single-ticket/PR questions answer in seconds; a year-wide "cycle time by team" question against a public GitHub org (Grafana, **72,208** merged PRs) needed about **217,000** calls, roughly **43 hours** of a 5,000/hour user-token rate limit (**14.5** hours on a 15,000/hour GitHub App token)<br>One default `list_pull_requests` page returned **~106,000** tokens of JSON; trimming to the needed fields cut that to **~6,000**<br>Atlassian's MCP server has no published rate limit; users hit 429s after about 20 parallel calls |

⬅ [03 Built-in agents](03-built-in-agents.md) · [Back to index](README.md) · [05 Results](05-real-world-results.md) ➡
