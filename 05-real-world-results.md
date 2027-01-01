# 📈 Real-world results

Named organizations with measured or projected numbers. Most are self-reported, so treat them as directional.

This picture shows what to keep in mind for each kind of source on this page; in every case, treat the number as directional.

```mermaid
flowchart TD
    Q{"Where does the<br/>number come from?"} -->|"vendor or customer<br/>story, or survey"| V["Vendor-reported or<br/>self-reported"]
    Q -->|"sponsored study"| S["Early adopters only,<br/>gross value, not net ROI"]
    Q -->|"government report"| G["Self-reported<br/>or estimated"]
    V --> D["Treat it as directional"]
    S --> D
    G --> D
```

## 🎯 At a glance

| Result | Source |
|---|---|
| **13x ROI** ($596,230) in 4 months; manual tasks cut 90% | [Aetna (CVS Health) portfolio governance](https://asana.com/case-study/aetna) · 📅 9/28/26 |
| **46.7%** average time saved across software engineering teams | [IDC business value study of Claude Code](https://claude.com/resources/articles/understanding-the-business-value-of-claude-code) · 📅 12/3/26 |
| **1,600,000+** probation meetings summarised, ~266,667 hours estimated saved | [UK Ministry of Justice: Justice Transcribe](https://www.gov.uk/government/publications/justice-transcribe/justice-transcribe-data-7-october-2025-to-14-september-2026) · 📅 9/16/26 |
| **85%** of time back, quality up 90% cleaning up duplicate defects | [Atlassian Team '26: Mercedes-Benz](https://www.atlassian.com/blog/company-news/rovo-studio-team-26) · 📅 5/6/26 |
| About **85 minutes** a week saved per full-time equivalent, staff randomly selected (self-reported) | [UK HMRC Copilot evaluation, phase 4](https://www.gov.uk/government/publications/evaluation-report-phase-4-trial-of-microsoft-copilot/evaluating-the-impact-of-microsoft-copilot-in-hmrc) · 📅 12/10/26 |
| **€2.8M+** annualized savings within 3 months | [Duvo: Rohlik Group with Claude Agent SDK](https://claude.com/customers/duvo) · 📄 Living doc |

## 📑 Contents

1. [Stated time or effort saved](#-1-stated-time-or-effort-saved)
2. [Enterprise rollouts](#-2-enterprise-rollouts)
3. [PMO and planning](#-3-pmo-and-planning)
4. [Public sector](#-4-public-sector)

## 📊 1. Stated time or effort saved

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "Stated % of time or effort saved"
  x-axis ["IDC", "Duvo", "Mercedes", "Aetna", "COS"]
  y-axis "percent" 0 --> 100
  bar [46.7, 40, 85, 90, 90]
```

| Organization | Source and what the % measures |
|---|---|
| IDC | [Business value of Claude Code](https://claude.com/resources/articles/understanding-the-business-value-of-claude-code): average time saved across software engineering teams, 4 enterprises |
| Duvo | [Rohlik Group with Claude](https://claude.com/customers/duvo): team capacity freed up across procurement, supply chain, and retail |
| Mercedes | [Atlassian Team '26](https://www.atlassian.com/blog/company-news/rovo-studio-team-26): employee time back cleaning up duplicate defects |
| Aetna | [Asana AI Studio case study](https://asana.com/case-study/aetna): manual tasks cut automating status reporting |
| COS | [Asana AI Studio case study](https://asana.com/case-study/cos): campaign setup time, from nearly 2 days to minutes |

## 🏢 2. Enterprise rollouts

| Organization | Measured result |
|---|---|
| **DoorDash** · [Landing projects 3 to 5x faster with Claude Code and Cowork](https://claude.com/customers/doordash-boris-office-hours) (Anthropic Office Hours, CTO Andy Fang) · 📄 Living doc | **3 to 5x** faster project delivery<br>Claude Code and Cowork run company-wide; all 4,000 employees have Cowork<br>self-reported, no independent benchmark |
| **Duvo** · [€2.8M+ annualized savings automating enterprise operations with Claude](https://claude.com/customers/duvo) (Anthropic, Claude Agent SDK) · 📄 Living doc | **€2.8M+** annualized savings within 3 months (Rohlik Group, retail)<br>supplier negotiations shortened by a month, about 80% automated end to end<br>40%+ of team capacity freed up across procurement, supply chain, retail |
| **Pictet** · [Wealth manager equips 1,500-person tech arm with Claude Code](https://claude.com/customers/pictet) (Anthropic customer story) · 📄 Living doc | **hours, not weeks**: 50+ directive gap analysis done in hours vs. a planned 2-week, 3-person effort<br>PM prototypes built in minutes vs. 1 to 2 weeks<br>vendor-reported |
| **Advantage Solutions** · [Advantage Solutions gives frontline managers 70,000 hours back with Claude](https://claude.com/customers/advantage-solutions) (Anthropic customer story) · 📄 Living doc | **70,000+** labor hours a year projected to move from manual compliance checks to training and floor presence<br>a weekly **10-hour** finance forecast validation now takes under 30 minutes<br>150-person pilot scaled to thousands of users; vendor-reported |
| **IDC** · [Understanding the business value of Claude Code](https://claude.com/resources/articles/understanding-the-business-value-of-claude-code) (Anthropic, IDC Business Value Solution Brief #US54962226-BVSB) · 📅 12/3/26 | **46.7%** average time saved across software engineering teams, 4 enterprises<br>equal to 18.7 extra developer-hours/week; ~$49.6M modeled annual staff-time value per org<br>sponsored study, early-adopter interviews only, gross value not net ROI |
| **Jamf** · [89% active usage in 8 weeks with Claude Enterprise](https://claude.com/customers/jamf) (Anthropic customer story) · 📅 11/20/26 | **89%** active usage within 8 weeks<br>285 AI use cases across all 16 departments, 98 fully implemented<br>Enterprise Transformation, a 15-person PM team, has Skills creators at 60% of its licensed users |
| **KPMG UK** · [AI transformation with ServiceNow](https://www.servicenow.com/customers/kpmg-uk-ai.html) (ServiceNow customer story) · 📅 8/20/26 | **4x ROI**; 22 AI use cases live in 85 working days<br>30% target ticket deflection, ~8,000 incidents handled a month<br>built by a team with no prior AI experience; savings funded renegotiated contracts |
| **Thrive** · [Thrive scales customer experience with ServiceNow AI, achieving 73% first-contact resolution](https://newsroom.servicenow.com/press-releases/details/2026/Thrive-scales-customer-experience-with-ServiceNow-AI-achieving-73-first-contact-resolution/default.aspx) (ServiceNow Newsroom) · 📅 10/22/26 | **21,000 hours** of manual work saved<br>73% first-contact resolution; 315,000+ tasks routed every 6 months via AI agents<br>vendor press release |
| **The Weather Company** · [The Weather Company reclaims thousands of productive hours with AI Studio](https://asana.com/case-study/the-weather-company) (Asana, 2026 Asana Innovation Awards) · 📄 Living doc | **2,000+** productive hours reclaimed annually via AI-driven tagging and automation<br>**45** production days saved annually by reusing evergreen explainers<br>**67%** improvement in meeting initial publication deadlines |
| **Capitec** · [How Capitec uses Claude to safely serve 26 million bank clients](https://claude.com/customers/capitec) (Anthropic customer story) · 📄 Living doc | **About 30%** less call-center handling time, client satisfaction up ~35%, via Capitec Pulse working out why a client is calling before anyone answers<br>one engineer rebuilt internet banking with Claude Code in 4 months (staff pilot), live Nov 2026 after 6 engineers hardened it<br>commit/PR volume up roughly 10x; Claude screens every commit before human review |
| **SAP** · [Accelerating SAP consulting projects with SAP Joule using Anthropic Claude models on Amazon Bedrock](https://aws.amazon.com/blogs/awsforsap/accelerating-sap-consulting-projects-with-sap-joule-using-anthropic-claude-models-on-amazon-bedrock/) (AWS for SAP blog, jointly authored with SAP) · 📅 1/22/26 | **Up to 14%** faster SAP consulting project delivery with Joule for Consultants<br>Claude (via Bedrock) grounded in 25M+ documents and 12TB of SAP knowledge base<br>joint AWS/SAP blog, no independent benchmark |
| **TELUS** · [TELUS drives enterprise-wide innovation with a Claude-powered AI platform](https://claude.com/customers/telus) (Anthropic customer story) · 📄 Living doc | **500,000+** hours saved across the 57,000-person workforce, about 40 min saved per AI interaction<br>13,000+ custom AI solutions built internally; engineering ships code 30% faster<br>47 large-scale GenAI solutions have driven $90M+ in benefits to date; vendor-reported |

## 🧭 3. PMO and planning

| Organization | Measured result |
|---|---|
| **Asana** · [AI use is accelerating. So is the gap between companies.](https://openai.com/index/enterprise-ai-in-2027/) (OpenAI enterprise AI report) · 📅 12/15/26 | Asana engineers used up to **4** Codex agents in parallel to replace an outdated testing system that had made the company's code harder to upgrade<br>Expected the switch to take roughly **5 years** at its previous pace; finished the migration in about **2 weeks** with Codex<br>vendor (OpenAI) report citing a named customer |
| **Pyl.Tech** · [How Pyl.Tech automated its project delivery governance with the Gemini agent](https://cloud.google.com/blog/products/ai-machine-learning/how-pyltech-automated-its-project-delivery-governance-with-the-gemini-agent) (Google Cloud blog) · 📅 12/14/26 | **6%** of project margin protected in the first 3 weeks<br>director of engineering saves about 8 hours/week on delivery tracking and timesheet chasing<br>20 data sources connected, including BigQuery, Jira and Google Workspace |
| **Cognizant** · [Agile delivery with an AI agent built in Microsoft 365 Copilot](https://www.microsoft.com/en/customers/story/27802-cognizant-microsoft-copilot-studio) (Microsoft customer story) · 📄 Living doc | **3 to 5 hours** returned to a practitioner during sprint reporting (early use)<br>meeting follow-up and action summaries cut from about 45 minutes to about 10<br>agent reads Azure DevOps or Jira data and surfaces risks and blockers; vendor-published |
| **Aetna (CVS Health)** · [13x ROI with AI-powered portfolio governance](https://asana.com/case-study/aetna) (Asana AI Studio) · 📅 9/28/26 | **13x ROI** ($596,230) in 4 months<br>468 hours/year reclaimed automating status reporting; manual tasks cut 90%<br>Medicaid Strategic PMO absorbed a team that quadrupled in size without adding headcount |
| **Bristol Myers Squibb** · [Bristol Myers Squibb accelerates life-changing scientific pursuits with Microsoft AI](https://www.microsoft.com/en/customers/story/27424-bristol-myers-squibb-microsoft-365-copilot) (Microsoft customer story) · 📄 Living doc | project managers using the RABIT agent save **up to an estimated 20%** of their time<br>built in Copilot Studio by a portfolio governance director: reads meeting transcripts, flags risks and action items<br>vendor-published estimate for one agent, not a company-wide average |
| **COS (H&M Group)** · [Accelerated campaign production by 90% with an AI-powered workflow in Asana](https://asana.com/case-study/cos) (Asana AI Studio) · 📄 Living doc | **90%** reduction in campaign setup time (nearly 2 days to minutes)<br>2,936 hours of annual manual work eliminated; £84,100 annual capacity unlocked<br>vendor case study |
| **Morningstar** · [Saves $600K annually with AI-powered workflows in Asana AI Studio](https://asana.com/case-study/morningstar) (Asana case study, 2025 Work Innovation Award winner) · 📄 Living doc | **~14,976 hours/year** saved (~$600K) on Research's AI content pipeline<br>Central Technology team saves 1,972 work-days/year (~$758,600)<br>Retirement product team cut 2 weeks from its request-review timeline |
| **Faire** · [How Faire connected their work with AI so agents can deliver](https://www.notion.com/customers/faire) (Notion customer story) · 📄 Living doc | **30%+** faster connected workflows<br>teams reclaim an average of 9 hours a week<br>vendor case study; quotes include a GTM & Enablement Program Manager |
| **Smartsheet customers** · [Five customers show what AI-driven planning looks like in practice](https://www.smartsheet.com/content/engage-2026-ai-customer-stories) (Smartsheet, ENGAGE 2026 roundup) · 📅 11/6/26 | **~30 to 35 min/person/day** saved (Lilly's Kinsale, Ireland site)<br>5 systems and verbal status updates replaced by one live view refreshing before the morning meeting<br>Compassion International: 2-week cross-project timeline build cut to ~30 minutes |
| **Globo** · [Gemini at Work 2026: Globo speeds up software planning with PlanejaAI](https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026) (Google Cloud blog) · 📅 10/8/26 | **127 hours** saved in a single quarter on epic refinement and quarterly planning<br>pre-development plan accuracy up 33%; validation time cut from 20 min to 6 sec<br>PlanejaAI agent built on Gemini Enterprise; Latin America's largest media company, vendor-reported |
| **252 TPMs** · [State of AI for TPMs: what 252 practitioners told us](https://michigoetz.substack.com/p/252-tpms-how-they-use-ai) (TPM Breakdowns survey) · 📅 7/29/26 | **70%** save 2+ hours a week with AI, 15% save a full day or more<br>meeting summarization used by 83%<br>cross-program dependency management used by 38% but wanted by 57% |
| **Atlassian Team '26 customers** · [Rovo Studio customer results](https://www.atlassian.com/blog/company-news/rovo-studio-team-26) · 📅 5/6/26 | **85%** of time back, quality up 90% (Mercedes-Benz, cleaning up duplicate defects)<br>HarperCollins: 4x less manual project work; Intermedia: 50+ hours/month saved<br>vendor conference recap |
| **Confluence Agents customers** · [How customers are using Confluence Agents to turn knowledge into action](https://www.atlassian.com/blog/confluence/how-confluence-agents-transform-your-business) (Atlassian) · 📅 5/12/26 | **200K+ hours** saved by Confluence Agents in February 2026 alone (5M+ monthly agent invocations)<br>Sprout Social's onboarding agent answers ~80% of new-hire questions<br>Pythian's "Progress Tracker" agent drafts PM status-update emails from Jira and Confluence |
| **Jira/Rovo study** · [How Rovo helps teams start work 30% faster](https://www.atlassian.com/blog/rovo/jira-ai-productivity-how-rovo-helps-teams-start-work-30-percent-faster) · 📅 3/9/26 | **35%** shorter lead time to start a work item<br>30% more items moved to In Progress; about 1 day saved every 28 days per typical user<br>45-day quasi-experiment; vendor study of its own product |
| **Rovo Dev SDLC study** · [The AI-native SDLC is paying off: 19% more PRs and 2 to 3 hours saved per developer per week](https://www.atlassian.com/blog/ai-at-work/ai-native-sdlc-paying-off-per-developer-per-week) (Inside Atlassian) · 📅 5/31/26 | **19%** more pull requests merged per month in repos that adopted Rovo Dev vs. similar repos that had not<br>developers save **2 to 3 hours**/week on coding and review (5% to 7.5% of a 40-hour week)<br>benefit scales with adoption: PR throughput up 59 to 87% when 3 to 5 users in a repo used it |
| **Indeed** · [Indeed saves $300,000 annually with an AI-powered Global Creative Operations engine](https://asana.com/case-study/indeed) (Asana AI Studio, 2026 Global AI Innovation Partner Award) · 📄 Living doc | **$300,000** saved annually in time savings and unlocked capacity<br>**1,400+** high-level hours reclaimed annually automating project charters and discovery<br>producers had spent 13 hours/month manually mining data for status updates |
| **FedEx** · [FedEx achieves 9x faster speed-to-market with AI-powered work orchestration](https://asana.com/case-study/fedex) (Asana, 2026 Global Work Innovation Award) · 📄 Living doc | **9x** faster speed-to-market replacing 24+ fragmented intake forms with one AI-governed system<br>over 1,200 hours/year saved in sales enablement briefs; 300+ hours/year reclaimed in executive reporting<br>vendor case study |
| **E.ON Next** · [E.ON Next increases request capacity by 465% with Asana](https://asana.com/case-study/eon-next) (Asana, EMEA Work Innovation Award) · 📄 Living doc | **465%** increase in Go-to-Market request capacity<br>£5.5K/month saved automating request triage and first-draft project briefs with AI Studio<br>company projects a further 96% cut in early-stage work time and cost as AI Studio expands (projected, not yet measured) |
| **RBC (Royal Bank of Canada)** · [RBC cuts campaign cycle time with an AI-powered intake engine](https://asana.com/case-study/royal-bank-of-canada) (Asana, 2026 Work Innovation Award, AI Breakthrough) · 📄 Living doc | **Up to 20%** shorter campaign cycle times, intake processing up to 50% faster<br>10+ fragmented intake forms consolidated into one workflow for 800 users across 5 lines of business<br>regulated-industry rollout (banking); AI rules auto-escalate overdue tasks to managers |
| **FTMO** · [FTMO saves \$150,000 annually with agentic workflows for fintech operations](https://asana.com/case-study/ftmo) (Asana AI Studio case study) · 📄 Living doc | **\$150,000** saved annually; **2,800 hours** reclaimed a year<br>350-person fintech team (3.5M customers, 140 countries) moving "at the speed of a company ten times our size"<br>AI Studio auto-classifies and dispatches bug reports, automates accounts-payable invoice processing |

## 🏛 4. Public sector

This picture shows how the four government reports in the table got their numbers, and one thing to check for each way.

```mermaid
flowchart TD
    A["Time saved in four<br/>government reports"] --> S["Users reported it:<br/>Home Office, HMRC, DWP"]
    A --> E["Estimated per meeting:<br/>UK Ministry of Justice"]
    S --> S2["Random selection at HMRC,<br/>not at the other two"]
    E --> E2["No error-rate or quality<br/>metrics published"]
```

| Organization | Measured result |
|---|---|
| **UK Home Office** · [M365 Copilot evaluation report](https://www.gov.uk/government/publications/m365-copilot-evaluation-report/m365-copilot-evaluation-report) (official government report) · 📅 12/15/26 | **1 hour 42 minutes/week** saved in the final survey; 36% saved more than 2 hours (10,000-licence pilot, data to mid-December 2025)<br>diary studies: planning tasks averaged 46 minutes saved, presentations 58<br>self-reported; only a quarter of licence holders answered any survey and allocation was not random |
| **UK HMRC** · [Evaluating the impact of Microsoft Copilot in HMRC, phase 4](https://www.gov.uk/government/publications/evaluation-report-phase-4-trial-of-microsoft-copilot/evaluating-the-impact-of-microsoft-copilot-in-hmrc) (official government report) · 📅 12/10/26 | **67%** of trained staff reported time savings, 33% at least 2 hours a week; about **85 minutes** per full-time equivalent (3 to 4% of the week)<br>~4,500 operational staff randomly selected, Feb to Apr 2026; 2,170 survey responses, self-reported<br>[phase 3](https://www.gov.uk/government/publications/evaluation-report-phase-3-trial-of-microsoft-copilot/evaluating-the-impact-of-microsoft-copilot-in-hmrc) · 📅 7/9/26 · mostly corporate roles, about 60 minutes a week |
| **UK Ministry of Justice** · [Justice Transcribe meeting-summarization data](https://www.gov.uk/government/publications/justice-transcribe/justice-transcribe-data-7-october-2025-to-14-september-2026) (official government transparency data, HMPPS Probation Service) · 📅 9/16/26 | **1,600,000+** probation meetings summarised (10/7/25 to 9/14/26)<br>~10 min estimated saved per meeting, ~266,667 hours estimated total<br>illustrative estimate, not a formal statistical one; no error-rate or quality metrics published |
| **UK DWP** · [Evaluation of the Microsoft 365 Copilot trial](https://www.gov.uk/government/publications/an-evaluation-of-dwps-microsoft-copilot-365-trial/an-evaluation-of-dwps-microsoft-365-copilot-trial) (official government report) · 📅 1/29/26 | **19 minutes/day** saved on average (3,549 central-office staff, Oct 2024 to Mar 2025)<br>biggest savings: searching for information (26 min), writing emails (25 min)<br>more independent than vendor stories, but licences were not randomly assigned and time is self-reported |

⬅ [04 Connectors](04-connectors-mcp-and-skills.md) · [Back to index](README.md) · [06 Evidence](06-evidence-and-limits.md) ➡
