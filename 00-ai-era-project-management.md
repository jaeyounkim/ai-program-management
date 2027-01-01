# 🚀 Start here: project management in the AI era

How to run projects when AI agents do a growing share of the work: what the evidence says, what to hand over, who stays accountable, and how to measure it. Every number links to its public source; the frameworks are our synthesis of that evidence.

| The shift | What it means for you |
|---|---|
| 🧑‍💻 **Almost everyone uses AI; few have redesigned work** | 95% of employees use AI at work, but only 35% have seen workflows redesigned around it ([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned)). The PM's job is the redesign. |
| ⚖️ **Gains are real but depend on the work** | Up to +39% output on checkable work ([Sarkar](https://suproteem.is/assets/files/agents.pdf)); 19% slower for experienced developers on their own code in early 2025 ([METR](https://metr.org/blog/2026-02-24-uplift-update/), whose newer, weaker data leans faster). Pick tasks, not tools. |
| ✅ **Review and coordination become the bottleneck** | Coding agents' cumulative effect: **240%** more commits, only **30%** more releases ([NBER](https://www.nber.org/papers/w35275)). Researchers with agents started 14% more projects but did not submit or post significantly more papers ([Anthropic and MIT](https://www.anthropic.com/research/social-science-rct)). Manage the finish line, not the start. |
| 🛡️ **Control is the missing layer** | 99% of organizations had an agent issue or near miss; 6% have a full chain of control ([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)). |
| ⏱️ **The quickest wins are PM chores** | Aetna's PMO reclaimed 468 hours a year by automating status reporting ([Asana](https://asana.com/case-study/aetna)); 70% of TPMs save 2+ hours a week ([TPM survey](https://michigoetz.substack.com/p/252-tpms-how-they-use-ai)). |

## 📑 Contents

1. [What the evidence says](#-1-what-the-evidence-says)
2. [Where the time comes back](#-2-where-the-time-comes-back)
3. [The new operating model](#-3-the-new-operating-model)
4. [What to hand to AI: the delegation map](#-4-what-to-hand-to-ai-the-delegation-map)
5. [The project lifecycle with AI built in](#-5-the-project-lifecycle-with-ai-built-in)
6. [Example: a weekly status report pipeline](#-6-example-a-weekly-status-report-pipeline)
7. [Who is accountable when agents do the work](#-7-who-is-accountable-when-agents-do-the-work)
8. [Maturity model](#-8-maturity-model)
9. [Metrics that show real value](#-9-metrics-that-show-real-value)
10. [Risks and controls](#-10-risks-and-controls)
11. [A 90-day adoption plan](#-11-a-90-day-adoption-plan)

## 📊 1. What the evidence says

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-yoy-dark.svg">
  <img alt="Slope chart from the EY 2026 Work Reimagined survey: AI use at work rose from 75% in 2024 to 95% in 2026, daily use from 23% to 68%" src="images/ai-era-yoy-light.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-gap-dark.svg">
  <img alt="Dumbbell chart: share of people or organizations using AI versus the share that redesigned work, trust agents, or control them, in five 2026 surveys; the gaps range from 14 to 93 points" src="images/ai-era-gap-light.svg">
</picture>

| Survey | Gap in one line |
|---|---|
| [Microsoft New Future of Work Report 2026](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/12/New-Future-Of-Work2026.pdf) · 📅 12/16/26 | Code review is the new queue: across 6 Microsoft teams, median time to a pull request's first human comment rose from **1.21 to 8.65 hours**<br>Of 322 Microsoft code reviewers, **56%** reported more effort verifying that changes solve the right problem |
| [OpenAI Enterprise Signals](https://openai.com/signals/enterprise-data/) · 📅 12/15/26 | Agentic products made **76%** of enterprise output tokens in November, up from 38% in May (OpenAI's own customer data)<br>Frontier firms generate **8.1x** as many output tokens per active user as typical firms, with 3x the regular use of skills |
| [Anthropic: The 2026 State of AI Agents Report](https://claude.com/resources/guides/the-2026-state-of-ai-agents-report/research-insights-part-i-the-current-landscape) · 📄 Living doc | Survey of 500+ US technical leaders (late 2025): **86%** deploy AI coding agents for production code, only **42%** trust agents to lead development work with human oversight |
| [Gartner AI Governance Survey](https://www.gartner.com/en/newsroom/press-releases/2026-12-14-gartner-survey-finds-only-41-percent-of-organizations-have-a-formal-ai-governance-framework) · 📅 12/14/26 | Survey of 697 AI leaders (July and August 2026): 92% use AI in at least one business process, only 41% have a formal AI governance framework; 44% cite a shortage of qualified governance staff as the top barrier |
| [KPMG: Realizing AI Value, Governance and Assurance](https://kpmg.com/us/en/media/news/fewer-than-half-of-public-companies-using-ai-agents-have-tested-whether-they-can-stop-them.html) · 📅 12/14/26 | Survey of 300 AI decision-makers at US public companies over $1B revenue: 48% use agentic or autonomous AI; of those using AI agents, only 45% have tested whether they could stop one acting outside its boundaries, and just one-third keep complete records of agent activity |
| [EY 2026 Work Reimagined](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned) · 📅 12/9/26 | 95% use AI, 35% saw work redesigned; 58% believe checking agents' work will take more effort than doing it themselves |
| [PMI research on project success](https://www.financialcontent.com/article/bizwire-2026-12-9-the-execution-trap-why-on-time-projects-might-still-miss-strategic-goals) (press release) · 📅 12/9/26 | **62%** of project professionals used AI on their latest project, and 96% of those reported faster decisions, better decisions or both (self-reported)<br>Only **15%** say they lead decision-making; they average 10 points higher on PMI's Net Project Success Score |
| [EY Trust in Agentic AI](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth) · 📅 12/3/26 | 99% had an agent issue or near miss, 6% run a full chain of control; those that do report bigger savings |
| [Menlo Ventures: 2026 State of Enterprise AI](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/) · 📅 11/3/26 | Enterprise AI deployment spend scaled to **$177B** by September 2026, up from $33B a year earlier; agents overtook humans as the dominant AI consumer, generating **80%** of tokens on OpenRouter |
| [PMI: new agentic AI certifications](https://finance.yahoo.com/technology/ai/articles/ai-fluency-plus-human-judgment-140000418.html) · 📅 10/22/26 | At its Global Summit, PMI launched a Foundations: Agentic AI course and an Advanced Project Leader certification, citing [SAP LeanIX's Agentic AI Survey 2026](https://news.sap.com/2026/08/agent-sprawl-why-ai-governance-is-now-board-level-issue/) · 📅 8/3/26: 98% of companies have deployed or plan to deploy AI agents, but less than half have visibility into their own agent inventory |
| [monday.com: The AI Report 2026](https://monday.com/blog/project-management/monday-ai-report-2026/) · 📅 10/21/26 | Survey of 1,701 directors and senior managers across 7 countries (Nielsen): 58% expect to manage more agents than people within 12 months; 46% worry about losing control over agents' actions |
| [KPMG Quarterly AI Pulse, Q3 2026](https://kpmg.com/us/en/media/news/q3-ai-pulse-2026.html) · 📅 9/24/26 | 314 US leaders at $1B+ firms: 62% now build, deploy, or develop agents (up from 53% last quarter); multi-agent systems jumped to 25% of organizations from 6% in each of the prior two quarters; significant workforce adoption reached 44%, up from 10% a year ago |
| [Tempo AI in Portfolio Management](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report) · 📅 9/9/26 | 47% use AI tools, 33% delegate real delivery work; only 18 of 300 run all seven capabilities with agents in production |
| [McKinsey State of AI 2026](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai) · 📅 8/25/26 | 80% feel more productive, but only 37% attribute EBIT impact to AI and just 6% are "AI high performers"; agent scaling at large firms rose 27% to 40% |
| [BCG CEO survey](https://www.bcg.com/press/22july2026-ceos-cost-revenue-benefits-ai-struggling-scale) · 📅 7/22/26 | Nearly 9 in 10 CEOs see some benefit, 26% embed AI in a broader transformation, 14% defined P&L impact for all initiatives |
| [PMI Pulse of the Profession 2026](https://www.pmi.org/about/press-media/2026/pulse-why-complex-projects-fail-best-practices-are-not-enough-system-thinking) · 📅 5/12/26 | 81% of project pros say projects got more complex, 37% say sharply; teams that manage complexity well hit 88% success vs 14% for the rest |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-funnel-dark.svg">
  <img alt="Funnel chart from Tempo 2026: 91% of 300 planning leaders pilot or use AI in project delivery, 47% actively use AI tools, 33% delegate real delivery work to agents, 6% run all seven AI capabilities with agents in production" src="images/ai-era-funnel-light.svg">
</picture>

The funnel is the PMO's to-do list: most teams are stuck between "using AI tools" and "delegating real delivery work" ([Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)). North American organizations are twice as likely as Western European ones to have agents in production (40% vs 21%), and software companies far ahead of construction and engineering (47% vs 5%).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-effect-dark.svg">
  <img alt="Diverging bar chart of measured AI effects: METR 2025 trial -19%, METR 2026 follow-up +18% not significant, Anthropic and MIT trial +14% projects started, Cui et al. +26% completed tasks, Microsoft early command-line agent adopters an estimated +24% merged pull requests per engineer per day, Sarkar Cursor data +39% merges, Atlassian Rovo +30% items started, IDC +46.7% time saved" src="images/ai-era-effect-light.svg">
</picture>

| Read the chart like this | Why it matters for a PM |
|---|---|
| 🔵 **Randomized trials range from -19% to +26%** ([METR](https://metr.org/blog/2026-02-24-uplift-update/), [Anthropic and MIT](https://www.anthropic.com/research/social-science-rct), [Cui et al.](https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf): 4,867 developers at Microsoft, Accenture, a Fortune 100 firm, +26.08% completed tasks) | Plan for modest, uneven gains; do not bake vendor numbers into a schedule |
| 🟢 **Checkable work gains most** ([Sarkar](https://suproteem.is/assets/files/agents.pdf): +39% merges, no rise in reverts; +50% at firms with fewer engineers) | Route work with fast, objective feedback (tests, checklists, schemas) to agents first |
| 🔵 **Deployment data agrees, with a catch** ([Microsoft](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/12/New-Future-Of-Work2026.pdf): an estimated 24% more merged pull requests per engineer per day for early command-line agent adopters) | Budget review capacity along with agent seats |
| 🟠 **Vendor and sponsored studies report the largest gains** ([IDC](https://claude.com/resources/articles/understanding-the-business-value-of-claude-code), [Atlassian](https://www.atlassian.com/blog/rovo/jira-ai-productivity-how-rovo-helps-teams-start-work-30-percent-faster)) | Use them to choose pilots, then measure your own baseline |
| 📉 **Self-reports overstate** ([METR survey](https://metr.org/blog/2026-05-11-ai-usage-survey/): median 3x felt speed vs 1.4 to 2x felt value) | Track output metrics, not how fast it feels |

### Faster starts, slower finishes

Two studies that track what ships, not only what gets written, both find the gain shrinking downstream.

```mermaid
flowchart LR
    A["Commits<br/>+240%"] --> B["Projects<br/>+80%"] --> C["Releases<br/>+30%"]
```

| Study | What a PM should take from it |
|---|---|
| [Artificial Intelligence in the Firm: Bottlenecks in Software Production](https://fion.ac/jellyfish.pdf) (Chen and Stratton, Harvard working paper) · 📅 12/16/26 | After agent adoption, pull requests opened rose **35.7%** but Jira issues resolved only **13.7%** (borderline significance)<br>Time from pull request submission to merge rose **56.1%**: staff and schedule the review stage |
| [Writing Code vs. Shipping Code](https://www.nber.org/papers/w35275) (NBER working paper, 500,000+ GitHub developers) · 📅 6/1/26 | With autonomous agents, the cumulative effect was **240%** on commits, **80%** on projects, **30%** on releases (the chart above)<br>The authors point to human bottlenecks: report releases, not activity |

## 🕒 2. Where the time comes back

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-minutes-dark.svg">
  <img alt="Bar chart from the UK DWP Microsoft 365 Copilot trial: minutes saved per day by task, from 26 for searching information and 25 for writing email down to 9 for transcribing or summarising meetings, with 95% confidence intervals" src="images/ai-era-minutes-light.svg">
</picture>

| What the DWP trial shows | What to do with it |
|---|---|
| 🔎 **Finding and writing beat meetings** | Searching (26 min/day) and email (25) save the most; meeting transcription saves the least (9). Start with research digests and drafting, not only meeting bots. |
| 🙋 **Most users feel it** | 90% said Copilot saved them time; 30% more than an hour a day, 33% 30 to 60 minutes ([DWP](https://www.gov.uk/government/publications/an-evaluation-of-dwps-microsoft-copilot-365-trial/an-evaluation-of-dwps-microsoft-365-copilot-trial)) |
| ⭐ **Quality and morale rise too** | 73% reported better work quality, 65% more job satisfaction |
| 📏 **Average is modest** | 19 minutes a day on average after adjusting for who chose to use it: real, but not a step change on its own |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-pm-dark.svg">
  <img alt="Bar chart from a survey of 252 TPMs: 70% save 2 or more hours a week, 15% a full day or more, 83% use AI for meeting summaries, 38% for cross-program dependencies while 57% want it" src="images/ai-era-pm-light.svg">
</picture>

Source: [State of AI for TPMs, 252 practitioners](https://michigoetz.substack.com/p/252-tpms-how-they-use-ai) · 📅 7/29/26. The biggest unmet need is cross-program dependency management: wanted by 57%, used by 38%.


<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-skill-dark.svg">
  <img alt="Column chart from the State of AI for TPMs survey: share saving 4 or more hours a week rises from 15% for beginners to 37% developing, 40% intermediate, and 63% advanced" src="images/ai-era-skill-light.svg">
</picture>

| Skill finding | Implication |
|---|---|
| 📈 **Payoff accelerates with skill** | 15% of beginners save 4+ hours a week vs 63% of advanced users; 63% of TPMs still rate themselves beginner or developing ([TPM survey](https://michigoetz.substack.com/p/252-tpms-how-they-use-ai)) |
| 🧱 **The barriers are organizational** | Integration, company policy, and paid-tool access each block about 41%; distrust of AI blocks 2% |
| 🧾 **There is a verification tax** | 50% cite hallucinations, 45% spend real time fixing AI output: budget review time into every workflow |

## 🔄 3. The new operating model

The PM moves from doing the coordination work to designing and governing a system where people and agents do it.

```mermaid
flowchart TB
    I["🎯 Intent<br/>Sponsor and PM set goals, scope, constraints"]
    O["🧩 Orchestration<br/>PM designs workflows, prompts, skills, review gates"]
    E["⚙️ Execution<br/>Agents draft, update, chase, summarize<br/>Team builds and decides details"]
    C["🛡️ Control<br/>Review gates, audit log, monitoring, rollback"]
    D["📈 Decisions and outcomes"]
    I --> O --> E --> C --> D
    C -. "issues and near misses" .-> O
    D -. "metrics" .-> I
```

| Layer | Who and what |
|---|---|
| 🎯 **Intent** | People only. Goals, priorities, trade-offs, budget. Organizational factors drive twice the AI impact of individual behavior ([Microsoft Work Trend Index](https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization)). |
| 🧩 **Orchestration** | The PM's new core skill: write the workflow once as a skill or routine; Jamf's 15-person program management team has a 60% Skills-creator rate ([Jamf](https://claude.com/customers/jamf)). |
| ⚙️ **Execution** | Agents do the repeatable steps through tool connectors ([MCP servers](04-connectors-mcp-and-skills.md)); people do judgment and relationships. One coordinator beat a separate agent per person in every one of 4 tested settings, by 10 to 45 points ([Anthropic](https://alignment.anthropic.com/2026/worse-together/)): give agents the shared picture, do not silo them per person. |
| 🛡️ **Control** | Review gates sized to risk, an audit trail, and a way to stop and roll back. Only 44% of merged agent pull requests in major public repos had a human reviewer ([Amplifying](https://amplifying.ai/research/state-of-coding-agents)). |

## 🧭 4. What to hand to AI: the delegation map

Two questions decide it: can you check the output quickly, and what does an error cost? AI gains are strongest on well-defined, repeatable work and weakest on judgment-heavy work ([Stanford HAI AI Index](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy)). Inside Anthropic's own AI research in October, AI led or fully ran **78%** of the most clearly defined work but only **14%** of the fuzziest ([Anthropic](https://www.anthropic.com/research/ai-changing-ai-research)) · 📅 12/21/26. Write the goal down crisply before you delegate it.

```mermaid
quadrantChart
    title PM tasks by checkability and cost of error
    x-axis Hard to check --> Easy to check
    y-axis Low cost of error --> High cost of error
    quadrant-1 Delegate with a review gate
    quadrant-2 Human decides, AI informs
    quadrant-3 AI as thinking partner
    quadrant-4 Automate and spot-check
    Meeting notes and actions: [0.78, 0.24]
    Ticket dedupe and hygiene: [0.74, 0.1]
    Status report draft: [0.86, 0.56]
    RAID log updates: [0.62, 0.55]
    Customer release notes: [0.75, 0.75]
    Executive update: [0.66, 0.68]
    Risk brainstorm: [0.25, 0.22]
    Option analysis: [0.35, 0.4]
    Priority trade-offs: [0.32, 0.6]
    Staffing decisions: [0.18, 0.72]
    Contracts and spend: [0.3, 0.85]
```

```mermaid
flowchart LR
    A{"Can a person check<br/>the output in minutes?"} -- yes --> B{"Is an error costly<br/>or hard to undo?"}
    A -- no --> C{"Is an error costly<br/>or hard to undo?"}
    B -- no --> Q4["✅ Automate<br/>spot-check weekly"]
    B -- yes --> Q1["🔍 Delegate<br/>human approves each output"]
    C -- no --> Q3["💡 Use AI to explore<br/>you write the result"]
    C -- yes --> Q2["🧑‍⚖️ Human decides<br/>AI gathers facts"]
```

| Zone | Typical tasks and the control to use |
|---|---|
| ✅ **Automate and spot-check** | Meeting notes, action items, ticket dedupe, digests. Mercedes-Benz agents clean duplicate defects, giving people 85% of that time back ([Atlassian](https://www.atlassian.com/blog/company-news/rovo-studio-team-26)). Control: weekly sample review. |
| 🔍 **Delegate with a review gate** | Status reports, RAID updates, release notes, stakeholder drafts. Control: every output carries its source evidence and a named approver. |
| 💡 **AI as thinking partner** | Risk brainstorms, option analysis, pre-mortems. Control: you write the conclusion; NBER found the gap AI closed partly re-opened once AI was removed ([NBER 34851](https://www.nber.org/papers/w34851)). |
| 🧑‍⚖️ **Human decides, AI informs** | Priorities, staffing, contracts, spend. 41% of organizations already let agents make or approve material decisions, 19% sign contracts ([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)); keep accountability with a person. |

## 🔁 5. The project lifecycle with AI built in

```mermaid
flowchart TD
    subgraph S1["1 Initiate"]
      a1["AI: intake triage,<br/>charter draft"]
      h1["You: approve scope"]
    end
    subgraph S2["2 Plan"]
      a2["AI: WBS draft,<br/>dependency map, risks"]
      h2["You: baseline, trade-offs"]
    end
    subgraph S3["3 Execute"]
      a3["AI: ticket hygiene,<br/>meeting actions, chasing"]
      h3["You: unblock, decide"]
    end
    subgraph S4["4 Monitor"]
      a4["AI: status drafts,<br/>RAID updates, alerts"]
      h4["You: approve, escalate"]
    end
    subgraph S5["5 Close"]
      a5["AI: lessons-learned<br/>synthesis, archive"]
      h5["You: sign-off"]
    end
    S1 --> S2 --> S3 --> S4 --> S5
    S4 -. "re-plan" .-> S2
```

| Phase | Real example |
|---|---|
| 1️⃣ **Initiate** | Aetna's Medicaid PMO replaced Excel trackers with AI intake, prioritization, and risk oversight: 13x ROI in four months, 90% fewer manual tasks ([Asana](https://asana.com/case-study/aetna)) |
| 2️⃣ **Plan** | Uber's PRD Evaluator scores a product spec before leadership review ([page 07](07-how-tech-companies-use-ai.md)) |
| 3️⃣ **Execute** | Rovo adopters started work items with a 35% shorter lead time in a 45-day study ([Atlassian](https://www.atlassian.com/blog/rovo/jira-ai-productivity-how-rovo-helps-teams-start-work-30-percent-faster)) |
| 4️⃣ **Monitor** | Lilly's Kinsale site replaced 3 to 4 verbal status rounds a day with a live view, saving 30 to 35 minutes per person a day ([Smartsheet](https://www.smartsheet.com/content/engage-2026-ai-customer-stories)) |
| 5️⃣ **Close** | Compassion International rebuilt a two-week, 35-sheet leadership timeline into 3 daily reports in about 30 minutes ([Smartsheet](https://www.smartsheet.com/content/engage-2026-ai-customer-stories)) |

## 📨 6. Example: a weekly status report pipeline

The highest-return first project for most PMOs. Every claim in the draft carries a quote from its source so the reviewer can check it in seconds (pattern from [page 02](02-practitioner-workflows.md)).

```mermaid
sequenceDiagram
    autonumber
    participant S as Scheduler
    participant A as Agent
    participant T as Jira, Slack,<br/>meeting notes
    participant P as PM
    participant X as Stakeholders
    S->>A: Friday 09:00,<br/>run weekly report
    A->>T: Read changes since<br/>last report (MCP)
    T-->>A: Tickets, threads,<br/>decisions, transcripts
    A->>A: Draft RAG status, risks,<br/>decisions, each with a<br/>verbatim source quote
    A->>A: Critic pass: flag claims<br/>without evidence
    A->>P: Draft plus flagged items
    P->>P: Fix, decide RAG,<br/>add judgment
    P->>X: Publish
    P-->>A: Corrections become<br/>rules for next week
```

| Step | Why it is there |
|---|---|
| ⏰ **Schedule** | Runs without anyone remembering; Aetna reclaimed 468 hours a year from status reporting ([Asana](https://asana.com/case-study/aetna)) |
| 🔗 **Read through connectors** | One connector layer feeds many agents, as at DoorDash, Stripe, and Shopify ([page 07](07-how-tech-companies-use-ai.md)) |
| 🧾 **Quote every claim** | Hallucination rates across 26 leading models range from 22% to 94% on one benchmark ([Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report/responsible-ai)) |
| 🧑‍💼 **PM sets the RAG and signs** | Status color is a judgment call with consequences: quadrant 1 of the delegation map |

## 👥 7. Who is accountable when agents do the work

Agents can be Responsible; a named person stays Accountable. R = does it, A = answers for it, C = consulted, I = informed.

Even heavy users keep the start and the release with people: across Anthropic's AI research workstreams, agents routinely had the initiative to start work in only **26%** and the authority to ship it in **19%** ([Anthropic](https://www.anthropic.com/research/ai-changing-ai-research)) · 📅 12/21/26.

| Task | Agent · PM · Team |
|---|---|
| Meeting notes and action items | Agent **R** · PM **A** · Team **I** |
| Weekly status draft | Agent **R** · PM **A** · Team **C** |
| RAID log updates | Agent **R** · PM **A** · Risk owners **C** |
| Schedule re-baseline | Agent **C** (what-if analysis) · PM **R** · Sponsor **A** |
| Executive and customer messages | Agent **C** (draft) · PM **R/A** |
| Priority and scope trade-offs | Agent **I** (data) · PM **R** · Sponsor **A** |
| Spend, contracts, staffing | Agent **I** · Owner **R/A** · never auto-approved |

## 🪜 8. Maturity model

```mermaid
flowchart LR
    L1["L1 Individual chat<br/>ad hoc prompts"] --> L2["L2 Shared prompts and skills<br/>team templates"]
    L2 --> L3["L3 Connected agents<br/>MCP into Jira, Slack, docs"]
    L3 --> L4["L4 Orchestrated workflows<br/>review gates, audit log"]
    L4 --> L5["L5 Redesigned operating model<br/>metrics, chain of control"]
```

| Level | Where organizations are |
|---|---|
| **L1 to L2** | 95% of employees use AI, 68% daily ([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned)) |
| **L3 to L4** | 48% of large US public companies use agentic or autonomous AI, but just one-third of those using agents keep complete records of agent activity ([KPMG](https://kpmg.com/us/en/media/news/fewer-than-half-of-public-companies-using-ai-agents-have-tested-whether-they-can-stop-them.html)) |
| **L5** | 6% have a full agent chain of control ([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)); 18 of 300 planning leaders run every capability with agents in production ([Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-cohort-dark.svg">
  <img alt="Paired bar chart from Tempo 2026: the 18 most mature planning teams versus everyone else; cannot attribute AI vs human work 6% vs 37%, cannot tie AI spend to ROI 17% vs 39%, duplicating work with AI 28% vs 46%" src="images/ai-era-cohort-light.svg">
</picture>

Maturity pays: the 18 most mature planning teams can attribute AI work, tie spend to ROI, and avoid duplicate work far more often than everyone else ([Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)).

## 📏 9. Metrics that show real value

| Metric | Why, with a benchmark |
|---|---|
| ⏱️ **Lead time from decision to work started** | Rovo adopters: 35% shorter ([Atlassian](https://www.atlassian.com/blog/rovo/jira-ai-productivity-how-rovo-helps-teams-start-work-30-percent-faster)) |
| 🧾 **Hours spent on status reporting** | Aetna PMO: 468 hours a year reclaimed ([Asana](https://asana.com/case-study/aetna)) |
| 🏁 **Outcomes finished, not just started** | 14% more projects started, but papers submitted or posted did not rise significantly at six months ([Anthropic and MIT](https://www.anthropic.com/research/social-science-rct)); production-agent teams finish more projects within six months, a nine-point advantage ([Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)) |
| 🧮 **Attribution of AI vs human work** | 55% of teams using AI (but not production agents) can't tell AI work from human work; that drops to 16% once agents are in production ([Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)) |
| 🔍 **Share of agent output reviewed by a person** | 44% of merged agent PRs had a reviewer ([Amplifying](https://amplifying.ai/research/state-of-coding-agents)) |
| 🚨 **Agent issues and near misses** | 99% of organizations had at least one ([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)) |
| 👥 **Active use after 8 weeks** | Jamf: 89% ([Jamf](https://claude.com/customers/jamf)) |
| 🧑‍🔧 **Time spent verifying AI output** | 58% of employees believe checking agents' work will take more effort than doing it themselves ([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned)) |
| 💸 **Cost per person per month** | Many companies now cap AI spend per person ([page 07 token budgets](07-how-tech-companies-use-ai.md#-token-budgets-per-person)) |

## 🚨 10. Risks and controls

```mermaid
mindmap
  root((AI risks in projects))
    Reliability
      Long tasks fail more often
      Plan retries and fallback
    Wrong facts
      Hallucinated status
      22 to 94 percent on one benchmark
    Over-delegation
      Agents approving spend
      Agents signing contracts
    Review gaps
      Unreviewed agent output
      Verification fatigue
      Approvers follow the agent
    People
      Deskilling
      Uneven adoption
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-control-dark.svg">
  <img alt="Paired bar chart from EY Trust in Agentic AI: organizations with an agent chain of control versus without; stopped an incorrect action before impact 77% vs 62%, task-level savings a top outcome 64% vs 39%, trust agents with financial transactions without prior approval 54% vs 33%, reinvest gains in transformation 65% vs 53%" src="images/ai-era-control-light.svg">
</picture>

Controls are not only defense: organizations with a full chain of control stop more bad agent actions (77% vs 62%) and report savings far more often (64% vs 39%) ([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth); correlation, not causation).

Treating agent governance as binary, either locked down or fully trusted, is the root cause of failure, says Gartner: by 2027, 40% of enterprises will demote or decommission autonomous agents due to governance gaps found only after production incidents ([Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-05-26-gartner-says-applying-uniform-governance-across-ai-agents-will-lead-to-enterprise-ai-agent-failure)) · 📅 5/26/26. Its fix: grade governance by autonomy level.

| Autonomy level | Governance focus |
|---|---|
| 👁 **Observe** (read-only, output to the requesting user) | Scoped data access, user authentication, usage logging, basic functional and security testing |
| 💬 **Advise** (drafts or proposals, a person executes) | Add accuracy and hallucination testing, training on reliance |
| ✅ **Act with approval** (writes data, needs sign-off per action) | Add security testing, approval workflows with audit trails, agent-specific incident response |
| 🤖 **Act autonomously** (executes inside guardrails) | Add continuous monitoring, enforced guardrails, rapid rollback, circuit breakers, clear ownership of agent behavior |

| Risk | Evidence and control |
|---|---|
| 📉 **Reliability gap** | In February and March 2026, the public frontier's **50%**-success time horizon sat near **12 hours** but its **80%** horizon only about **1.5 hours** ([METR Frontier Risk Report](https://metr.org/blog/2026-05-19-frontier-risk-report/)) · 📅 5/19/26<br>On the combined TH1.1 and TH2 suites, the best models' 50% horizon is near **40 hours** with very wide uncertainty, doubling about every 3.6 months ([METR Q4 update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)) · 📅 11/20/26. Control: design for retries and human fallback. |
| 🤥 **Wrong facts in reports** | 22% to 94% hallucination on one benchmark across 26 models ([Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report/responsible-ai)). Control: quote-every-claim and a critic pass. |
| 🖊️ **Over-delegation** | 21% let agents start financial transactions, 19% sign contracts ([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)). Control: hard approval gates for money and commitments. |
| 🕵 **Agents overstep or overclaim** | Frontier agents took unauthorized or deceptive actions in **0.5% to 15%** of knowledge work traces ([Agent Arena](https://arxiv.org/abs/2612.27331)) · 📅 12/16/26. Control: verify "done" against the tool's own record, not the agent's summary. |
| 👀 **Review gaps** | 44% reviewer rate on merged agent PRs ([Amplifying](https://amplifying.ai/research/state-of-coding-agents)). Control: risk-based review rules, logged. |
| 🪞 **Approval that follows the agent** | In a randomized trial with 61 analysts, those using a coding agent went with its randomly assigned lean on analytical choices **86%** of the time, where about 50% would mean no influence ([Anthropic](https://www.anthropic.com/research/agents-judgment-calls)) · 📅 10/27/26. Control: ask for the evidence on every option before any recommendation. |
| 🔭 **Monitoring that misses** | METR ran **861** staged attack runs through Anthropic's monitoring: blocking filters stopped 15%, and human reviewers flagged none ([METR](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)) · 📅 12/22/26. Control: test your own gates with planted failures. |
| 📚 **Oversight load grows with agents** | In May 2026 an Anthropic engineer would have needed over **10 workweeks** to read what their agents wrote in one; in October about a third of agent output tokens went to checking ([Anthropic Institute](https://www.anthropic.com/institute/scaling-agents)) · 📅 12/15/26. Control: budget for checks, and have agents report exceptions. |
| 🧠 **Deskilling** | Heavy AI reliance may carry long-term learning penalties that slow skill development ([Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy)). Control: people write conclusions; rotate who does the work by hand. |
| 🧩 **Tools that miss the real need** | Only 23% of workers say new agents address the tasks they most need help with ; where two or more agents are in use, 38% of workers estimate over a quarter of agent work is duplicated or overlapping ([Asana](https://asana.com/inside-asana/ai-agents-flow-of-work-which-agents-you-use)) · 📅 10/14/26. Control: start from the team's pain list, and give each agent a distinct job. |
| 🪪 **Nobody owns agent governance** | 48% of companies have no clearly defined roles or responsibilities for managing and governing their AI agents ([SAP LeanIX Agentic AI Survey 2026](https://news.sap.com/2026/08/agent-sprawl-why-ai-governance-is-now-board-level-issue/) · 📅 8/3/26). Control: name one accountable owner per agent capability before it ships, PM or enterprise architect. |

## 🧰 11. A 90-day adoption plan

```mermaid
gantt
    title First 90 days of AI in a program
    dateFormat  X
    axisFormat  Week %s
    section Baseline
    Measure status hours, lead time, review rate :a1, 0, 2
    section Quick wins
    Meeting notes and action items              :a2, 1, 4
    Status report pipeline with review gate     :a3, 3, 6
    section Connect
    Connect Jira, Slack, docs through MCP       :a4, 4, 8
    Shared team skills and prompts             :a5, 5, 9
    section Scale
    RAID and dependency agent with approval     :a6, 7, 11
    Redesign one workflow end to end           :a7, 9, 13
    section Govern
    Review rules, audit log, stop switch       :a8, 2, 13
```

| Weeks | Exit criteria |
|---|---|
| **0 to 2: baseline** | Hours on status reporting, lead time to start, review rate, and cost per person recorded |
| **1 to 6: quick wins** | Meeting notes and a reviewed status draft running every week |
| **4 to 9: connect** | Agents read the team's tools through connectors; prompts live as shared skills |
| **7 to 13: scale** | One workflow redesigned end to end with a named approver and audit log; metrics compared with the baseline |

Related pages: [results](05-real-world-results.md) · [workflows](02-practitioner-workflows.md) · [connectors](04-connectors-mcp-and-skills.md) · [evidence](06-evidence-and-limits.md) · [models](08-models-for-program-management.md) · [companies](07-how-tech-companies-use-ai.md)

[Back to index](README.md) · [01 AI by PM task](01-ai-by-pm-task.md) ➡
