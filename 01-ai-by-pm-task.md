# 🗂 AI by project-management task

The best public material organized by the PM job to be done, not by vendor. The table below names the first pick per task; the order inside a section is not a ranking. Items already covered on other pages are linked, not repeated. Not sure what to hand to AI? See the [delegation map](00-ai-era-project-management.md#-4-what-to-hand-to-ai-the-delegation-map).

The picture below shows where to start: pick the branch that matches what you need.

```mermaid
flowchart TD
  Q{"What do you need?"}
  Q -->|"a tool for a task"| A["Take the first pick<br/>in the table below"]
  Q -->|"a recipe"| B["Open page 02<br/>Practitioner workflows"]
  Q -->|"what to hand to AI"| C["Read the delegation map<br/>on page 00"]
```

## 🎯 At a glance: the first pick per task

| PM task | Start with |
|---|---|
| 📐 [Planning and scheduling](#-1-planning-and-scheduling) | [Motion: AI Task Manager](https://www.usemotion.com/features/ai-task-manager) |
| 🔢 [Estimation](#-2-estimation) | [EstimAI: AI Story Point Estimator (Atlassian Marketplace)](https://marketplace.atlassian.com/apps/2215915680/estimai-ai-story-point-estimator) |
| ⚠ [Risk and RAID management](#-3-risk-and-raid-management) | [RAIDLOG.com: AI-powered RAID log](https://raidlog.com/ai/) |
| 📣 [Status and executive reporting](#-4-status-and-executive-reporting) | [AI Prompt Library for Project Managers: Status Reporting](https://projectmanager.co/ai/prompts) |
| 🗣 [Stakeholder communication](#-5-stakeholder-communication) | [RACI for AI Agents: Why Nobody Uses the Veto](https://projectprofitsystem.substack.com/p/raci-gap-ai-agents) |
| 🎙 [Meetings: agendas, notes, action items](#-6-meetings-agendas-notes-action-items) | [Copilot vs Gemini vs Zoom AI Companion: Who Sees Notes?](https://www.laxis.com/blog/built-in-ai-meeting-notes-compared/) |
| 📋 [Requirements and PRDs](#-7-requirements-and-prds) | [Productboard: The Best AI Tools for Writing Product Specs, Ranked and Tested](https://www.productboard.com/blog/ai-tools-for-writing-product-specs/) |
| 👥 [Resource and capacity planning](#-8-resource-and-capacity-planning) | [Smartsheet: The 9 Best Capacity Planning Software in 2026](https://www.smartsheet.com/content/best-capacity-planning-software) |
| 🔗 [Dependency tracking](#-9-dependency-tracking) | [Teamhood: 13 Best Dependency Management Tools in 2026](https://teamhood.com/project-management/project-management-software-with-dependencies/) |
| 🔁 [Change requests](#-10-change-requests) | [AI for Change Request Analysis and Impact Assessment](https://projectmanagementformula.com/ai-change-request-analysis-impact/) |
| 🔄 [Retrospectives and lessons learned](#-11-retrospectives-and-lessons-learned) | [TeamRetro: AI in Agile Project Management, What Teams Need to Know](https://www.teamretro.com/blog/ai-agile-project-management/) |
| 🎯 [OKRs and portfolio prioritization](#-12-okrs-and-portfolio-prioritization) | [Planisware: Top 8 OKR and Strategy Execution Tools for 2026](https://planisware.com/resources/planisware-hub/okr-strategy-execution-software) |
| 📑 [Procurement, RFPs, and vendor management](#-13-procurement-rfps-and-vendor-management) | [Glean: Top 7 AI Tools for Streamlining RFP Responses in 2026](https://www.glean.com/perspectives/top-7-ai-tools-for-streamlining-rfp-responses-in-2026) |
| 🛡 [Governance and responsible AI rules for PMs](#-14-governance-and-responsible-ai-rules-for-pms) | [PMI: The Standard for AI in Portfolio, Program and Project Management](https://www.globalprojectleader.co.uk/2026/06/pmi-releases-first-global-standard-for-applying-ai-in-project-management/) |
| ✍ [Prompt libraries and templates for PMs](#-15-prompt-libraries-and-templates-for-pms) | [aj-geddes: Project Management AI Prompts](https://aj-geddes.github.io/useful-ai-prompts/categories/project-management/) |

## 📑 Contents

1. [Planning and scheduling](#-1-planning-and-scheduling)
2. [Estimation](#-2-estimation)
3. [Risk and RAID management](#-3-risk-and-raid-management)
4. [Status and executive reporting](#-4-status-and-executive-reporting)
5. [Stakeholder communication](#-5-stakeholder-communication)
6. [Meetings: agendas, notes, action items](#-6-meetings-agendas-notes-action-items)
7. [Requirements and PRDs](#-7-requirements-and-prds)
8. [Resource and capacity planning](#-8-resource-and-capacity-planning)
9. [Dependency tracking](#-9-dependency-tracking)
10. [Change requests](#-10-change-requests)
11. [Retrospectives and lessons learned](#-11-retrospectives-and-lessons-learned)
12. [OKRs and portfolio prioritization](#-12-okrs-and-portfolio-prioritization)
13. [Procurement, RFPs, and vendor management](#-13-procurement-rfps-and-vendor-management)
14. [Governance and responsible AI rules for PMs](#-14-governance-and-responsible-ai-rules-for-pms)
15. [Prompt libraries and templates for PMs](#-15-prompt-libraries-and-templates-for-pms)

## 📐 1. Planning and scheduling

For Microsoft's Planner Agent (workback plans, status reports, task execution) see [03](03-built-in-agents.md), already covered there.

| Resource | Key facts |
|---|---|
| [Atlassian: Team '26 founder update, Agents in Jira reaches general availability](https://www.atlassian.com/blog/company-news/founder-update-team-26) · 📅 5/6/26 | Agents in Jira is now generally available: AI agents can be assigned Jira issues, @mentioned in comments and pulled in automatically on a status change, with every action logged to a full audit trail<br>Prebuilt agents include a Work Item Planner (breaks an epic into work items) and a Blocker Checker (flags blocked work via an automation rule)<br>Rovo usage: **75%** of the Fortune 500 and over **90%** of Atlassian's enterprise customers, with **14 million** Rovo-assisted actions in the prior month |
| [Atlassian: Usage-based pricing, AI value with predictability and control](https://www.atlassian.com/blog/company-news/expanded-usage-based-pricing) · 📅 9/1/26 | Pay-as-you-go billing for Rovo AI agent usage (including Agents in Jira) started **12/3/26**: a pooled monthly credit allowance per org, then **$0.01/credit ($10 per 1,000)** for overages unless an admin sets a spending cap<br>Per-user monthly allowance scales by plan: **25 credits** on Standard, **70** on Premium, **150** on Enterprise, pooled org-wide and refreshed monthly with no rollover ([Atlassian: How Rovo credits work](https://support.atlassian.com/rovo/docs/rovo-usage-limits/))<br>Basic AI interactions cost **10 credits** per billable event; Rovo Search, inline summaries and connector indexing stay free and uncapped |
| [Asana: AI Teammates, Agents Ready to Work with Your Team](https://asana.com/resources/ai-teammates-overview) · 📅 3/17/26 | Specialized agents live inside Asana workflows (not a side chat tab), reading the Work Graph for shared context across tasks, dependencies, approvals and handoffs<br>**21 out-of-the-box agents** shipped for Marketing, IT and Ops as of 3/17/26 (**30+** by 10/22/26, see [03](03-built-in-agents.md#-1-work-management)), plus a no-code builder for custom Teammates<br>Morningstar case study: a strategic-analysis job that took a human **about a week or two** was completed by an AI Teammate **in hours** |
| [Motion: AI Task Manager](https://www.usemotion.com/features/ai-task-manager) · 📄 Living doc | [Pricing](https://www.usemotion.com/pricing): Pro AI **$19/seat/month**, Business AI $29/seat/month, billed annually; free trial<br>Auto-schedules tasks by priority, deadline and dependency, **re-optimizing hundreds of times a day**<br>[Setting Task A as a blocker for Task B](https://www.usemotion.com/help/project-management/task/task-scheduling-faq) makes Motion always schedule Task A first |
| [Reclaim.ai (from Dropbox): Smart Meetings and AI Tasks](https://reclaim.ai/features/smart-meetings) · 📄 Living doc | [**Free to $22/seat/month**](https://reclaim.ai/pricing) (annual billing); [acquired by Dropbox 8/2024](https://reclaim.ai/blog/dropbox-acquires-reclaim)<br>[Four-level priority system](https://help.reclaim.ai/en/articles/4292868-using-priorities-to-control-how-tasks-get-scheduled) (P1 Critical to P4 Low) auto-blocks calendar time before due dates, [splitting longer tasks into sessions](https://reclaim.ai/features/tasks)<br>[Supports MCP](https://help.reclaim.ai/en/articles/17507556-mcp-overview-use-reclaim-in-your-ai-tools), so Claude, ChatGPT or any MCP client can read and change the schedule |
| [PathHub AI: Critical Path Method, 2026 guide](https://pathhub.ai/en/knowledge/critical-path.html) · 📅 2/17/26 | Calculates dependencies and phase durations from a plain-language project description, skipping manual network-diagram construction<br>Generates phases, tasks and sequencing while estimating durations from the description alone |
| [monday.com: How project management teams use monday AI agents](https://monday.com/blog/ai-agents/how-project-management-teams-use-monday-ai-agents/) · 📅 8/30/26 | Ready-made agents for PM work include a Dependency and Risk Mapper (maps dependencies, surfaces blocked chains before they slip) and a Project Planner that builds a full plan (tasks, owners, milestones) from team capacity<br>Every agent action is logged, permission-controlled and testable in a simulation mode before it goes live<br>Follows monday.com's [3/11/26 platform move](https://monday.com/newsroom/announcements/welcomes-ai-agents) to let AI agents sign up and operate directly alongside humans, not just through integrations |
| [Critical path method (CPM): steps, float, examples](https://asana.com/resources/critical-path-method) · 📅 2/14/26 | Practitioner walkthrough of float and the critical path calculation that AI schedulers now automate; useful as the non-AI baseline to sanity-check AI output against |

## 🔢 2. Estimation

| Resource | Key facts |
|---|---|
| [EstimAI: AI Story Point Estimator (Atlassian Marketplace)](https://marketplace.atlassian.com/apps/2215915680/estimai-ai-story-point-estimator) · 📄 Living doc | **Free**, bring your own OpenAI or Anthropic API key<br>Reads the Jira issue, sub-tasks, design screenshots, Figma frames, linked Confluence specs and grooming notes, then estimates with visible reasoning<br>Calibrates against each team's own completed-work history and supports single-issue and Epic estimation modes with one-click write-back to Jira |
| [LLMs for agile effort estimation: a post-mortem study](https://link.springer.com/article/10.1007/s00766-026-00463-y) (Requirements Engineering) · 📅 6/2/26 | **10 LLMs vs 42 developers** on **12 user stories**: people and several LLMs were similarly accurate against the actual effort<br>Some small models (4 to 8 billion parameters) gave inconsistent patterns: model size mattered more than reasoning ability |
| [Story Point Estimation Using Large Language Models (arXiv)](https://arxiv.org/html/2603.06276v1) · 📅 3/6/26 | **Zero-shot LLMs beat supervised deep learning models trained on 80% of the data**, across 4 LLMs and 16 software projects<br>Few-shot prompting (a handful of examples) improves prediction further<br>Comparative judgments (which item takes more effort) are not easier for LLMs to predict than story points directly |
| [AI for Project Estimation: a 2026 guide](https://doitify.com/technology/ai-for-project-estimation/) · 📅 8/13/26 | **~30% mean effort overrun** persists across decades of research, even as estimation tools improve<br>Highest-value uses: analogy-based estimates from historical data, velocity-based sprint predictions, Monte Carlo duration ranges<br>Rule of thumb: a good AI estimate is a range with stated assumptions, not a single number |

## ⚠ 3. Risk and RAID management

| Resource | Key facts |
|---|---|
| [RAIDLOG.com: AI-powered RAID log](https://raidlog.com/ai/) · 📄 Living doc | AI risk generator proposes a list of recommended risks from a plain project description, each with likely impact, probability and a recommended remediation action<br>Vendor is explicit that AI-generated risks are a prompt for the team to extend, not a substitute for structured risk planning |
| [Atlassian: Assess potential risks to your changes with Ops Expert](https://support.atlassian.com/jira-service-management-cloud/docs/assess-potential-risks-to-your-changes-with-rovo-ops/) · 📄 Living doc | AI risk assessment (Rovo-powered, formerly "Rovo Ops") is available on Jira Service Management **Premium and Enterprise** plans only<br>Assigns an overall risk level (**Low, Medium, or High**) with a narrative summary and confidence score, covering technical and operational risk dimensions<br>Flags rejected changes on the same service within the **last 90 days** as an elevated-risk signal |
| [RAID in Project Management: Why It Matters and How AI Is Changing It](https://taskray.com/blog/raid-project-management-ai/) · 📅 5/31/26 | Frames AI as turning RAID from a static tracking document into a dynamic operational intelligence layer: AI systems surface concerns in real time and add predictive capabilities that traditional RAID processes could never provide effectively at scale |

```mermaid
flowchart TD
  A["Change request in Jira Service Management<br/>(Premium or Enterprise plan)"] --> B["Ops Expert assesses the risks of the change"]
  B --> C["Technical risks"]
  B --> D["Operational risks"]
  C --> E["Overall risk level: Low / Medium / High,<br/>with a narrative summary<br/>and a confidence score"]
  D --> E
  E --> G["Change manager reviews and decides"]
```

Recipes: [02 Practitioner workflows](02-practitioner-workflows.md)

## 📣 4. Status and executive reporting

| Resource | Key facts |
|---|---|
| [AI Prompt Library for Project Managers: Status Reporting](https://projectmanager.co/ai/prompts) · 📄 Living doc | Copyable "Weekly Status Report" prompt: feed in schedule/budget variance, milestones, open issues and pending decisions, get back a structured RAG-rated executive report<br>Report sections: Overall Status, Accomplishments, Schedule/Budget Summary, Open Issues, Risks, Decisions Needed, Next Period Priorities<br>Also covers risk identification, stakeholder communications, scope documentation, meeting management, and resource-analysis prompts |
| [Smartsheet: new AI agents and Agentic Workflows at ENGAGE 2026](https://www.smartsheet.com/content-center/news/smartsheet-adds-new-ai-agents-integrations-and-security-advancements-engage) · 📅 11/4/26 | Agentic Workflows turn a plain-language request, such as a weekly project summary or a risk and dependency check, into a **recurring task** that delivers results on its own<br>A Creation Agent builds sheets, dashboards, reports and automations from a goal; an Integration Agent is still in early access |
| [SWARECO: Building an AI project manager on Claude Managed Agents](https://www.swareco.com/blog/ai-project-manager-claude-managed-agents) · 📅 9/17/26 | First-hand build: the agent updates Jira tickets, answers delivery questions and posts a status update **every weekday morning**, supported by **536 lines** of Ruby<br>Lesson: let the agent read the Slack thread itself instead of handing it a summary; cap spend per session |
| [ServiceNow: AI-Generated Project Status Reports](https://www.servicenow.com/community/spm-articles/ai-status-reports-generate-complete-project-status-report-with/ta-p/3517292) · 📅 3/31/26 | Analyzes live Strategic Portfolio Management project data to generate a complete status report<br>Includes a predicted RAG health indicator from custom calculations and an executive summary |
| [Microsoft Support: Generate automatic status reports with Planner Agent](https://support.microsoft.com/en-us/planner/copilot/generate-automatic-status-reports-with-planner-agent) · 📄 Living doc | Requires the plan shared with a Microsoft 365 Group and **at least 10 tasks** before the Reports tab will generate anything<br>Report sections include Executive Summary, Risks and Blockers and Achievements; report length is Concise, Standard or Detailed<br>Output opens in a Loop canvas for direct edits, with your **10 most recently generated reports** kept per plan |


Recipes: [02 Practitioner workflows](02-practitioner-workflows.md)

## 🗣 5. Stakeholder communication

| Resource | Key facts |
|---|---|
| [RACI for AI Agents: Why Nobody Uses the Veto](https://projectprofitsystem.substack.com/p/raci-gap-ai-agents) (Dieter Zibert) · 📅 9/1/26 | Builds on PMI's rule that an agent can be Responsible, **never Accountable**: name the exact point where human approval must happen (for a stakeholder update, **before send**)<br>If the team cannot name the person and the stopping point, the agent drafts in a sandbox but does not act in the live workflow<br>Tier review by risk: always stop external or costly outputs, sample routine ones and widen the sample on repeated misses |

## 🎙 6. Meetings: agendas, notes, action items

For which model best fits meeting transcription and minutes (speaker ID, local vs. cloud) see [08](08-models-for-program-management.md#-b11-meeting-notes-and-minutes).

| Resource | Key facts |
|---|---|
| [Copilot vs Gemini vs Zoom AI Companion: Who Sees Notes?](https://www.laxis.com/blog/built-in-ai-meeting-notes-compared/) · 📅 11/16/26 | **$30/user/month** Microsoft 365 Copilot add-on paid yearly (Business $21, promo $18 through 12/31/26); Teams Premium $10 gives the recap without Copilot chat; Zoom AI Companion is free with paid Workplace Pro-and-up<br>Settings-first comparison: Gemini's notes default to invited internal guests, Zoom's summary always reaches the host plus named recipients, Copilot keeps your own chat private but opens the shared recap to licensed invitees<br>Admin off-switches documented per platform: Teams admin center, Google Admin console, Zoom Admin Center |
| [Google Workspace: "Take notes for me" and transcripts expand to 25 languages](https://workspaceupdates.googleblog.com/2026/12/take-notes-for-me-and-meeting-transcripts-in-Google-Meet-expand-to-25-languages.html) · 📅 12/8/26 | Google Meet notes, transcripts and recording captions go from **8 to 25 languages** on web, mobile and Meet hardware, where each feature is supported<br>No new admin control: "Take notes for me" stays **on by default** for eligible editions with Gemini for Meet enabled, so check your settings |
| [Evaluating AI Meeting Summaries with a Reusable Cross-Domain Pipeline](https://arxiv.org/abs/2604.21345) (arXiv) · 📅 4/23/26 | **114 meetings**, three models: best mean accuracy was **0.583** (gpt-4.1-mini), and accuracy gaps were not statistically significant<br>gpt-5.1 led on completeness (**0.886**) and coverage (**0.942**): review summaries for accuracy, not just for gaps |
| [Granola vs Otter vs Fireflies for Meeting Notes in 2026](https://nemosapp.com/tools/granola-vs-otter-vs-fireflies-2026/) · 📅 5/22/26 | **Granola $18/month**: no bot joins the call, recording and transcription on-device, you type notes and AI fills gaps<br>**Otter.ai** free for 300 min/month, then Pro $16.99 and Business $30 per user per month billed monthly, or $8.33 and $19.99 per user per month billed annually ([Otter pricing](https://otter.ai/pricing) · 📄 Living doc): live shared transcript plus a calendar bot on paid plans<br>**Fireflies.ai** free limited, Pro $10/user, Business $19/user: calendar bot pushes summaries into Salesforce, HubSpot, Notion, Slack |
| [Otter.ai product page](https://otter.ai/) · 📄 Living doc | Positions itself beyond note-taking as a "Conversational Knowledge Engine": Otter AI Chat searches across all past meetings and connected apps to answer questions and draft follow-ups and reports |
| [Granola product page](https://www.granola.ai/) · 📄 Living doc | Records from computer audio only (no meeting bot), works across Zoom, Google Meet, Teams and any other meeting app<br>Adds an MCP interface so meeting context can be used by other AI tools and agents |

Recipes: [02 Practitioner workflows](02-practitioner-workflows.md)

## 📋 7. Requirements and PRDs

| Resource | Key facts |
|---|---|
| [Productboard: The Best AI Tools for Writing Product Specs, Ranked and Tested](https://www.productboard.com/blog/ai-tools-for-writing-product-specs/) · 📅 6/2/26 | Splits the space into three categories: PRD generators (templated, guided), general AI writing assistants adapted with prompts, and PM-specific agents with persistent organizational memory<br>Its own tool, Productboard Spark, uses "Guided Jobs" to walk a PM through PRD creation step by step and shows sources/reasoning behind each generated requirement<br>Evaluation criteria worth reusing: output quality and PM-specific structure, cross-session context retention, native Jira/Notion/Confluence integration, SOC 2/SSO/data-training policy, pricing and team scalability |
| [Figr: 5 Best AI PRD Generators for Product Teams in 2026](https://figr.design/blog/ai-prd-generator) · 📅 4/5/26 | Quick picks: ChatGPT or Claude for flexible drafting, ChatPRD for a purpose-built PRD workflow, Notion AI when product knowledge lives in Notion, Figr when the PRD must stay connected to an existing product, user flow and prototype<br>Five-step workflow recommended: separate evidence from assumptions, ask the model for gaps before prose, generate the flow alongside the document, review with design and engineering, keep decisions connected back to the PRD |

- Productboard Spark and Figr (above) are the PRD-specific picks; for Jira user stories and backlog items, see [03](03-built-in-agents.md).

## 👥 8. Resource and capacity planning

| Resource | Key facts |
|---|---|
| [Resource Guru: Your AI can now make changes](https://resourceguruapp.com/blog/product-updates/mcp-write) · 📅 12/14/26 | ChatGPT, Claude and other MCP tools can now book, move and split work and record time off, not only answer questions; **included on every plan** (Gantt charts and time logging need higher tiers)<br>Admins choose Off, Read Only, or Read and Make Changes; accounts created after the release **start with changes allowed**<br>The AI has only your permissions, previews removals and emails, and logs booking changes |
| [Smartsheet: The 9 Best Capacity Planning Software in 2026](https://www.smartsheet.com/content/best-capacity-planning-software) · 📅 4/14/26 | Defines the feature set to check for: capacity rules (hours, time zone, time off), allocation/booking by percentage or hours, utilization views that flag over/under-allocation early, role-and-skill-based staffing, scenario planning<br>Shortlists Float (drag-and-drop, time-off-aware), Forecast (staffing and workload balance), Kantata and Scoro (utilization tied to margin), and Saviom (skills-based scenario testing) |
## 🔗 9. Dependency tracking

| Resource | Key facts |
|---|---|
| [Teamhood: 13 Best Dependency Management Tools in 2026](https://teamhood.com/project-management/project-management-software-with-dependencies/) · 📅 10/24/26 | Teamhood and ClickUp support dependencies on a task in a different project, with the dependent task's dates moving automatically when the predecessor runs late (**one undo reverts the whole move** in Teamhood)<br>monday.com supports cross-project dependencies only on its Enterprise plan, flagging date conflicts in red; Asana supports "blocked by" across projects but does not document whether dates shift<br>Lag/lead time, weekend/holiday skipping, and critical-path-with-float are compared tool by tool, a useful checklist before trusting any AI "auto-reschedule" claim |
| [Major: Governed AI agents for project management](https://www.major.build/blog/ai-agents-project-management) (vendor) · 📅 9/29/26 | Dependency check: flag an unresolved prerequisite **before dependent work starts**, naming the tasks involved<br>Keep snapshots, diffs and thresholds in ordinary code; use the model only for comments that may imply a blocker and for the draft<br>Start with read plus draft access; a named approver signs off scope, date and staffing changes |
## 🔁 10. Change requests

| Resource | Key facts |
|---|---|
| [ONES: How to Use AI-Assisted Change-Impact Analysis While Keeping Approval With Human Reviewers](https://ones.com/blog/how-to-use-ai-assisted-change-impact-analysis-while-keeping-requirements-approval-decisions-with-human-reviewers-in-2026/) · 📅 12/2/26 | Copyable **8-step** review workflow: set the approved baseline, check relationships, AI-summarize the change, build a candidate-impact list, have specialists verify each candidate, resolve unresolved items, submit evidence so a human approver decides and records the rationale, then update affected plans, tasks and tests<br>Worked example walks an account-lockout requirement change through the full review, plus a troubleshooting list of common failure modes (wrong revision summarized, missed dependency, AI asked to approve) |
| [ClickUp: A Major ClickUp Launch Brings Video Creation, Personal Software, and Workflows](https://clickup.com/news/clickup-epic-ai-release) · 📅 11/19/26 | Agent Workflows let teams define the steps Brain² or a Super Agent follows, **including required reviews and human approvals**, before the process continues<br>Each run keeps a record of its output, the time each step took, and the AI Credits it used, so teams can examine earlier runs<br>Workflows can start from a ready-made blueprint or be built for a particular job |
| [AI for Change Request Analysis and Impact Assessment](https://projectmanagementformula.com/ai-change-request-analysis-impact/) · 📅 4/9/26 | Describes AI cross-referencing a proposed change against the current budget and timeline to estimate cost/schedule impact automatically, rather than a PM manually recalculating before presenting the change to the change control board |
```mermaid
flowchart TD
  A[Compare approved and proposed versions] --> B[Check related requirements, designs, work and tests are linked]
  B --> C[AI summarizes changes and suggests candidate impacts]
  C --> D[Specialists mark each candidate confirmed, not affected or unresolved, with evidence]
  D --> E[Assign an owner to every unresolved item]
  E --> F{Human approver decides, rationale recorded}
  F --> G[Update affected plans, tasks and tests]
```

Steps per [ONES: AI-assisted change-impact analysis](https://ones.com/blog/how-to-use-ai-assisted-change-impact-analysis-while-keeping-requirements-approval-decisions-with-human-reviewers-in-2026/) · 📅 12/2/26

## 🔄 11. Retrospectives and lessons learned

| Resource | Key facts |
|---|---|
| [TeamRetro: AI in Agile Project Management, What Teams Need to Know](https://www.teamretro.com/blog/ai-agile-project-management/) · 📅 7/16/26 | Cites the AI4Agile Practitioners Report 2026: **83%** of agile practitioners now use AI tools, yet **55%** spend 10% or less of their working time with them and only 15% have had formal training<br>Notes the "speed paradox": controlled studies show AI completing some dev tasks **55% faster**, but a study across 211M lines of code found code **duplication quadrupled** as AI adoption rose, and METR's 2025 trial of experienced open-source developers found no gain: tasks took 19% longer with AI (see [06](06-evidence-and-limits.md))<br>Frames four engagement modes from Dave West's "Scrum Master 2.0" keynote: working *with* AI, *through* AI, *to* AI, and *of* AI |
| [Glitter: Lessons Learned vs Retrospective, Complete Guide 2026](https://www.glitter.io/blog/knowledge-sharing/lessons-learned-retrospective) · 📅 1/12/26 | Cites PMI research showing **78% of high-performing organizations reporting higher project success rates** for teams that formally capture project knowledge, as the baseline case for why AI-assisted lessons-learned capture is worth automating |

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "Shares and effects quoted by the sources (%)"
  x-axis ["Use AI tools", "Low AI time", "Faster tasks", "LL success"]
  y-axis "percent" 0 --> 100
  bar [83, 55, 55, 78]
```

| Figure | Source |
|---|---|
| 83% use AI, 55% spend 10% or less time with it | [TeamRetro](https://www.teamretro.com/blog/ai-agile-project-management/) |
| 55% faster on some dev tasks; duplication quadrupled (+300%, left off the chart) | [TeamRetro](https://www.teamretro.com/blog/ai-agile-project-management/) |
| 78% of high-performing orgs report higher success rates from captured lessons learned | [Glitter](https://www.glitter.io/blog/knowledge-sharing/lessons-learned-retrospective) |

## 🎯 12. OKRs and portfolio prioritization

| Resource | Key facts |
|---|---|
| [Planisware: Top 8 OKR and Strategy Execution Tools for 2026](https://planisware.com/resources/planisware-hub/okr-strategy-execution-software) · 📅 6/23/26 | Planisware is a **Gartner Magic Quadrant Leader** for Adaptive Project Management and Reporting, used by roughly **600 organizations**<br>AI-driven portfolio prioritization, resource planning and scenario analysis built into a single-tenant architecture<br>Profit.co's AI assistant can generate draft OKRs in seconds, and separately integrates with more than **100** business applications |
| [monday.com: AI Project Portfolio Management Software](https://monday.com/w/use-cases/ai-portfolio-management-software) · 📄 Living doc | Links every active initiative to strategic goals and OKRs, so leaders see which projects drive the most value<br>AI Risk Analyzer agent scans the portfolio for missed milestones, dependency conflicts and overallocation, with escalation alerts<br>Portfolio Reporting Agent generates executive status reports on schedule; paid plans **$9**, **$12** and **$19** per seat per month (Basic, Standard, Pro, billed annually) |
| [Profit.co: Athena AI, built into the OKR platform](https://www.profit.co/) · 📄 Living doc | Turns a plain-language goal ("grow revenue", "ship on time") into a measurable objective with owners, targets and a check-in cadence<br>Vendor cites: **72% of leaders** cannot name three of their company's strategic priorities, and **43% of projects** are not aligned to strategy even at high-performing organizations |

For enterprise portfolio prioritization vendors see the resource-planning sources in [8](#-8-resource-and-capacity-planning) (Smartsheet).

Recipes: [02 Practitioner workflows](02-practitioner-workflows.md)

## 📑 13. Procurement, RFPs, and vendor management

| Resource | Key facts |
|---|---|
| [Glean: Top 7 AI Tools for Streamlining RFP Responses in 2026](https://www.glean.com/perspectives/top-7-ai-tools-for-streamlining-rfp-responses-in-2026) · 📅 12/8/26 | Reviews **7 categories** of AI RFP tools: work-AI platforms, retrieval-first response management, generation-first proposal writing, government-specialized platforms, agentic workflow platforms, proposal QA tools, lightweight drafting tools<br>Recommends measuring ROI on three concrete metrics and piloting on one real, already-in-flight RFP before a full rollout<br>Grounded (retrieval-augmented) generation is the key lever for reducing hallucinated proposal content |
| [Strutter AI: launch release notes](https://strutterai.com/releases/2026-02-28) · 📅 2/28/26 | Public launch: AI drafts a full RFP (sections, weighted questions, scoring criteria) from a plain-language description of the procurement need<br>Every vendor response is **auto-scored 1 to 5**, weighted by question importance, with one-click evaluator override, then AI recommends the best vendor with stated strengths and weaknesses<br>Vendors need no account to view an RFP (tokenized links), only to submit a response |
| [AutogenAI: 10 Best RFP Software in 2026](https://autogenai.com/blog/10-best-rfp-software-to-save-time-win-more-deals-in-2026/) · 📅 3/13/26 | Comparison of **10** proposal platforms, scored on writing quality, ROI, ease of implementation, security, onboarding & support, and collaboration |

## 🛡 14. Governance and responsible AI rules for PMs

| Resource | Key facts |
|---|---|
| [PMI: PMI Publishes World's First Global Standard for AI in Project Work](https://www.globalprojectleader.co.uk/2026/06/pmi-releases-first-global-standard-for-applying-ai-in-project-management/) · 📅 6/15/26 | PMI's **Standard for Artificial Intelligence in Portfolio, Program, and Project Management**, the first ANSI-approved global standard for AI in project work, sets out **8 guiding principles** and **5 performance domains** plus a full AI-initiative lifecycle<br>Built around human-in-the-loop oversight: human judgment, governance and accountability stay central rather than AI acting as a purely technical exercise<br>Free digital download for PMI members; $74.95 for non-members |
| [Wrike Launches Workmates: Governed AI Colleagues That Coordinate Complex Work](https://aithority.com/ai-machine-learning-projects/wrike-launches-workmates-governed-ai-colleagues-that-coordinate-complex-work-across-teams-and-tools/) (AiThority) · 📅 12/16/26 | Each Workmate gets its own enterprise identity, scoped permissions and a full audit trail, with optional human approval before changes go live<br>Wrike's own research: **only 48%** of AI outputs are immediately usable without that business context; orgs with early formal governance report **nearly double** the AI ROI confidence<br>PMO use case: gathers live milestones, workloads and dependencies across projects to flag risk and draft executive status reports automatically |
| [NIST: AI Risk Management Framework / draft SI RMF 2.0](https://www.nist.gov/itl/ai-risk-management-framework) · 📅 12/9/26 | NIST released the draft update to its 2023 AI Risk Management Framework on **12/9/26** (now the Super Intelligence Risk Management Framework, SI RMF 2.0 draft); public comment runs until **2/8/27**<br>The original AI RMF 1.0 (2023) and its companion Playbook remain the current voluntary reference until finalized, built around four functions a PMO can map to a risk register: Govern, Map, Measure, Manage |
| [NIST AI RMF crosswalk documents](https://airc.nist.gov/airmf-resources/crosswalks/) · 📄 Living doc | NIST's crosswalk page lists an AI RMF-to-ISO/IEC 42001 crosswalk authored by **Microsoft**, not NIST; NIST notes that listing a crosswalk does not imply endorsement<br>Maps each AI RMF 1.0 Govern, Map, Measure and Manage subcategory to the matching clause of ISO/IEC FDIS 42001 (the final draft of 42001:2023), useful for programs running both frameworks |
| [NIST CAISI: AI Agent Standards Initiative](https://www.nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure) · 📅 2/17/26 | First US government initiative on **AI agent** standards: interoperability and security |

## ✍ 15. Prompt libraries and templates for PMs

| Resource | Key facts |
|---|---|
| [aj-geddes: Project Management AI Prompts](https://aj-geddes.github.io/useful-ai-prompts/categories/project-management/) · 📄 Living doc | **15 free, tested prompts** mapped to PMI/Agile/PRINCE2 frameworks: project charter creator, risk register manager, agile sprint planner, stakeholder communication planner, milestone planning advisor, resource allocation optimizer, scope change analyzer, retrospective facilitator<br>Each prompt lists which models it was tested against (Claude 3+, GPT-4+), so you can check compatibility before copying it in |
| [ProjectManager.co: AI Prompt Library for Project Managers](https://projectmanager.co/ai/prompts) · 📄 Living doc | Organized by task (status reporting, risk identification, stakeholder communications, scope documentation, meeting management, resource analysis)<br>Each prompt gives the exact input fields to fill in and the full prompt text to copy |
| [GitHub: aakashg/pm-prompt-library](https://github.com/aakashg/pm-prompt-library) · 📄 Living doc | **25 free, tested prompts** covering the core PM workflow<br>Works in ChatGPT, Claude, and any LLM, copy-paste-customize format |
| [APMIC: AI Project Manager Toolkit, 50 Prompts for RAID, Status, Risk and Stakeholders](https://apmic.org/blogs/ai-project-manager-toolkit-50-prompts-for-raid-status-risk-amp-stakeholders) · 📅 11/18/26 | **50 free, copyable prompts**, no signup<br>Split by RAID log, status reporting, risk analysis and stakeholder updates |
| [Project Management Formula: How to Build a Prompt Library for Your PM Team](https://projectmanagementformula.com/build-prompt-library-pm-team/) · 📅 4/9/26 | How to run a **shared, versioned team prompt library** instead of personal prompts<br>Stops each PM reinventing status, risk and stakeholder prompts |

⬅ [00 Start here](00-ai-era-project-management.md) · [Back to index](README.md) · [02 Workflows](02-practitioner-workflows.md) ➡
