# 🛠 Practitioner workflows

End-to-end recipes documented by real practitioners: the concrete prompts, repos, schedules, and guardrails they actually run, not just a list of tools.

Looking for a tool per task instead of a recipe? See [01 AI by PM task](01-ai-by-pm-task.md).

## 🎯 At a glance

| Finding | Source |
|---|---|
| Agentic Jira triage pipeline processes **dozens** of tickets weekly, cutting triage time from **hours** to **minutes** | [Red Hat](https://www.redhat.com/en/blog/taming-agent-beast-monolithic-prompt-modular-agentic-workflow) · 📅 8/26/26 |
| One Claude Tag request consolidated roughly **24** accounts waiting on a launching feature, with links to each original ask, in about **26 minutes** | [Anthropic](https://claude.com/resources/articles/how-anthropic-employees-use-claude-tag) · 📅 8/28/26 |
| Manual CI/CD changelog entry cut from **2 minutes** to **10 seconds** | [Aftab Bashir](https://dev.to/aftabkh4n/i-added-ai-generated-release-notes-to-my-cicd-pipeline-using-claude-and-github-actions-3940) · 📅 4/15/26 |
| "Clara," an AI project manager, runs on a **128-line** system prompt and **969 lines** of skills | [SWARECO](https://www.swareco.com/blog/ai-project-manager-claude-managed-agents) · 📅 9/17/26 |
| A week of agent-driven bug fixing closed **217 of 267** cleanup tickets in **5 days** | [Customer.io](https://customer.io/learn/how-we-work/ai-agents-fix-bugs) · 📅 5/28/26 |
| **14 of 15** forward deployed engineers said required infrastructure wasn't in place at kickoff | [Anthropic](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build) · 📅 12/14/26 |

## 📑 Contents
1. [Status reports and briefs](#-1-status-reports-and-briefs)
2. [Triage and backlog hygiene](#-2-triage-and-backlog-hygiene)
3. [Meetings and follow-ups](#-3-meetings-and-follow-ups)
4. [Portfolio and program views](#-4-portfolio-and-program-views)
5. [Personal PM systems and toolkits](#-5-personal-pm-systems-and-toolkits)
6. [Skills and building blocks](#-6-skills-and-building-blocks)

```mermaid
flowchart TD
  A[Sources: Jira, GitHub, Slack, transcripts] --> B[Agent drafts: status, triage suggestion, or KR]
  B --> C{Human review}
  C -->|approve| D[Published: Slack, Jira, Confluence]
  C -->|edit or escalate| B
```

## 🗒 1. Status reports and briefs

| Entry | What they built |
|---|---|
| **Status reports** · [Let your coding agent draft the weekly status report](https://dev.to/sapph1re/let-your-coding-agent-draft-the-weekly-status-report-2jjk) (Roman V, dev.to) · 📅 11/24/26 | One file per week (`status/2026-w48.md`) with a fixed shape: Overall (green/amber/red + one sentence), Done, Next, Blocked, Decisions needed<br>**Stack:** coding agent + merged PR history<br>Agent drafts from merged PRs; the practitioner stays in charge of what actually goes out |
| **Status reports** · [How to build a weekly product status report in Claude](https://www.devplan.com/resources/blog/how-to-build-a-weekly-product-status-report-in-claude/) (Devplan) · 📅 8/12/26 | `weekly-product-status` skill reviews **1** GitHub repo, **1** Linear/Jira project, and 2-3 Slack channels, runs every Monday 7am<br>**Stack:** Claude Code skill + GitHub + Linear/Jira + Slack<br>Every claim links back to its source; a status log carries memory so reruns don't repeat old news |
| **Weekly reporting** · [How Anthropic's marketing operations team uses Claude to automate reporting and campaign builds](https://claude.com/resources/articles/how-anthropics-marketing-operations-team-uses-claude-to-automate-reporting-and-campaign-builds) (Anthropic) · 📅 7/8/26 | A weekly reporting process that took up to **two days** now takes up to **two hours**<br>**Stack:** three continually updated skills: report prep, proofreading (checks every number against a verified source), action items to Asana tasks<br>At the end of each session, Claude is asked what should go back into the skills |
| **Release notes** · [I added AI-generated release notes to my CI/CD pipeline](https://dev.to/aftabkh4n/i-added-ai-generated-release-notes-to-my-cicd-pipeline-using-claude-and-github-actions-3940) (Aftab Bashir, dev.to) · 📅 4/15/26 | A manual changelog entry per merged PR dropped from **2 minutes** to **10 seconds**; the workflow triggers only on an actual merge, not merely closed<br>**Stack:** Claude Haiku API ($0.80/M input tokens at the time, ~500-token PR payload) + GitHub Actions<br>Entry commits straight to `CHANGELOG.md`, no human step in the pipeline |
| **Status reports** · [What MCP can and cannot do for project managers today](https://medium.com/@marc.bara.iniesta/what-mcp-can-and-cannot-do-for-project-managers-today-b1ce7ccc804a) (Marc Bara) · 📅 2/20/26 | A 45-minute status report to three audiences drops to minutes once an LLM handles synthesis and per-audience tone<br>PMs spend **10 to 15 hours a week** on documentation and written communication overall<br>MCP mostly standardizes the same CRUD n8n, Make, and Zapier already offered; recurring reports still fit fixed workflows better than chat |

## 🧹 2. Triage and backlog hygiene

| Entry | What they built |
|---|---|
| **Ticket drafting** · [Jira Ticket Skill for Claude Code and Cursor: Free SKILL.md](https://simplify-software.org/blog/jira-ticket-skill) (Simplify) · 📅 11/24/26 | A raw chat note passed **2 of 12** readiness checks; the skill's drafted ticket passed **11 of 12**, the one gap being the estimate<br>**Stack:** free MIT `SKILL.md` (about **140 lines**, **1,340 tokens**) in `.claude/skills/write-agent-ready-jira-tickets/`, optional Atlassian MCP server<br>Strips a password left in the pasted note and flags it for rotation; never saves to Jira before the user says yes |
| **Jira connections** · [Claude Jira Integration: 5 Ways, and 3 Real Claude Code Runs](https://simplify-software.org/blog/claude-jira) (Simplify) · 📅 11/18/26 | Three real Claude Code 2.1.319 runs against live Jira tickets cost **$0.17 to $0.37** each over the Atlassian MCP server<br>**Stack:** `claude mcp add` + Atlassian MCP server (OAuth) for local work, vs. Claude Agent for Jira (GitHub-only, no Zero Data Retention, beta)<br>On a ticket with placeholder acceptance criteria, Claude refused to mark it done rather than fake a credential rotation it had no access to perform |
| **Backlog hygiene** · [Weekly Update, November 16, 2026](https://github.github.com/gh-aw/blog/2026-11-16-weekly-update/) (GitHub Agentic Workflows) · 📅 11/16/26 | Scheduled "Sub-Issue Closer" workflow closed **30 parent issues** across its last **3** scheduled runs and commented on each<br>**Stack:** gh-aw scheduled workflow on the Copilot/GPT-5 engine, runs daily<br>Each run took **7 to 8.5 minutes**; all three runs succeeded |
| **Ticket triage** · [Taming the agent beast: from monolithic prompt to modular agentic workflow](https://www.redhat.com/en/blog/taming-agent-beast-monolithic-prompt-modular-agentic-workflow) (Red Hat) · 📅 8/26/26 | A zone-based pipeline discovers Jira tickets, enriches them with source-control context, and produces structured summaries without human intervention, processing **dozens** of tickets weekly and cutting triage time from **hours** to **minutes**<br>**Stack:** Agor orchestration framework, one agent session per ticket, YAML-frontmatter output contracts between stages<br>Splitting a single monolithic prompt into a Discover agent (orchestrates) and a Triage agent (executes one ticket) fixed most of the failures the monolithic version had |
| **Backlog hygiene** · [My agents work my backlog when I'm not watching](https://benoitslab.substack.com/p/my-agents-work-my-backlog-when-i-m-not-watching) (Benoît Devilliers) · 📅 7/15/26 | A daily agent checks each open bug ticket against the code and marks real bugs "agent ready"; twice a day Claude Code fixes them, Codex reviews, and a PR waits for a human merge<br>Two more workflows mark merged tickets done and, weekly, nudge blocked or forgotten ones<br>**Stack:** Linear + Codex + Claude Code; no time savings measured |
| **Sprint planning** · [AI-assisted sprint planning for product teams using Claude Code and Jira](https://interworks.com/blog/2026/07/08/ai-assisted-sprint-planning-for-product-teams-using-claude-code-and-jira/) (InterWorks) · 📅 7/8/26 | Collapses bug backlog, team capacity, remaining dev time, and new-feature room into one draft plan ready for PM review in minutes<br>**Stack:** Claude Code MCP integrations + GitHub + Jira<br>K-12 educational software company; the PM still makes the prioritization call |
| **Backlog hygiene** · [How We Cut up to 80% of Engineering "Chores" Using AI Agents in Jira](https://www.atlassian.com/blog/development/ai-agents-jira-engineering-maintenance) (Atlassian) · 📅 6/1/26 | Stale feature flag cleanup alone is responsible for **more than 500 merged PRs** in the past **70 days**<br>**Stack:** daily cron job writes Jira work items (flag name/type, repo/file/line refs, desired end state) + a per-repo agent skill<br>Engineer delegates by changing ticket status; agent falls back from a repo-specific skill to a generic one if none exists |
| **Bug pipeline** · [We gave AI agents our bug backlog](https://customer.io/learn/how-we-work/ai-agents-fix-bugs) (Josh Simmons, Customer.io) · 📅 5/28/26 | In a five-day push, **217 of 267** cleanup tickets were closed<br>**Stack:** "Baloo" agent (Claude + Devin) checks triage every **10 minutes**, attaches context to tickets, and above **80%** confidence opens **3** draft PRs and recommends one<br>Misses: agents guessed where product judgment was unwritten, and some one-line fixes came back as five-file refactors |

How the Jira Ticket Skill turns a raw note into an agent-ready ticket:

```mermaid
flowchart TD
  A["Chat note or bug report pasted to agent"] --> B["Agent checks the repo for related code and tests; with MCP, searches Jira for duplicates"]
  B --> C["Agent drafts ticket: context, steps, acceptance criteria"]
  C --> E{"Human reviews and says yes?"}
  E -->|yes, MCP connected| F["Ticket created in Jira"]
  E -->|yes, no MCP| G["Markdown handed to user to paste"]
  E -->|no| C
```

How Atlassian's stale feature flag cleanup runs, step by step:

```mermaid
flowchart TD
  A["Daily cron scans code for stale flags"] --> B["Creates/updates Jira work item: flag name/type, repo/file/line refs, desired end state"]
  B --> C["Engineer reviews work item"]
  C --> D["Engineer changes status to delegate to agent"]
  D --> E{"Repo-specific cleanup skill exists?"}
  E -->|yes| F["Agent uses repo skill"]
  E -->|no, worth one| G["Agent flags repo for a dedicated skill"]
  E -->|no| H["Agent uses generic cleanup skill"]
  F --> I["Agent opens draft PR"]
  G --> I
  H --> I
  I --> J["Engineer reviews and merges PR"]
```

## 🕒 3. Meetings and follow-ups

| Entry | What they built |
|---|---|
| **Daily brief** · [My Chief of Staff, powered by Claude](https://www.adammattis.com/p/my-chief-of-staff-powered-by-claude) (Adam Mattis) · 📅 12/1/26 | A weekday **6:45am** scheduled agent reads Outlook mail, calendar, Teams chats and meeting notes, then leaves a prioritized brief as a draft; the full prompt is published<br>It can write only **two** things (that draft and its memory file) and treats mail and notes as data, never instructions<br>Author calls it a working prototype with time saved not yet measured; it runs only while the laptop is awake |
| **Follow-up drafts** · [How an Anthropic Japan BDR runs his day with a fleet of Claude agents](https://claude.com/resources/articles/how-an-anthropic-japan-business-development-representative-runs-his-day) (Anthropic) · 📅 10/16/26 | An end-of-day agent reads the calendar and meeting transcripts, summarizes each meeting and drafts follow-ups for review<br>**Stack:** Claude Managed Agents, one job per agent, shared memory so a correction made once is reused<br>Author estimates the whole fleet saves around **60 hours** of manual work, going by its weekly task log |
| **Launch follow-ups** · [How Anthropic employees use Claude Tag](https://claude.com/resources/articles/how-anthropic-employees-use-claude-tag) (Anthropic) · 📅 8/28/26 | Roughly **24** accounts that had asked for a feature were consolidated in about **26 minutes**, one line each with a link to the original ask<br>A sweep of incident and support channels took about **50 minutes**: **23** open and **14** resolved issues from about **120** raw findings<br>**Stack:** Claude Tag in Slack; the ask states the search targets, what counts as a match, and an example output |
| **Meeting-to-action** · [From meeting notes to Jira, docs, and decisions with Claude Code, step by step](https://secondaxis.ai/workflows/meeting-actions-router-with-claude-code) (Second Axis) · 📅 7/6/26 | A daily scheduled run extracts 4 item types from new transcripts: actions (tracker), decisions (log), questions (digest), customer commitments (always gated for review)<br>**Stack:** Claude Code `/schedule` or self-hosted `claude -p` cron + a Slack Stop hook<br>Every extracted item carries a verbatim quote and timestamp; a `quote_is_verbatim` flag catches paraphrasing |

The picture below shows how the Second Axis meeting-to-action run in the table sorts what it finds; read it from top to bottom.

```mermaid
flowchart TD
  R["Daily run extracts items from<br/>new transcripts, each with a<br/>verbatim quote and a timestamp"] --> X{"What type of item?"}
  X -->|"customer commitment"| G["Always gated<br/>for review"]
  X -->|"other three types"| S["Actions go to the tracker,<br/>decisions to the log,<br/>questions to the digest"]
```

## 📊 4. Portfolio and program views

| Entry | What they built |
|---|---|
| **Program coordination** · [Claude projects now in beta on Team and Enterprise plans](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise) (Anthropic) · 📅 11/30/26 | One coordinator chat sorts each ask into its own parallel thread; an Owner turns projects on in Organization settings<br>Not available to orgs on HIPAA-ready config, zero data retention, customer-managed encryption keys, or third-party access such as Amazon Bedrock<br>A project uses plan limits faster than a single chat does |
| **Program coordination** · [Claude Code Projects update: proactive coordinator, sharing, thread controls](https://explainx.ai/blog/claude-code-projects-proactive-coordinator-november-2026) (explainx.ai) · 📅 11/14/26 | As of 11/13/26 the project coordinator proactively posts status updates in the main project chat instead of waiting to be polled<br>**Stack:** Claude Code Projects, read-only thread links, reminders<br>Same release adds `/btw` and `/fork` inside projects |
| **OKR tracking** · [What an agentic OKR actually looks like, with Claude, Rovo, and Tability MCP](https://www.tability.io/odt/articles/agentic-okr-claude-rovo-tability-mcp) (Tability) · 📅 10/18/26 | Claude read a **240-item** Confluence migration spec via Rovo and proposed a new Key Result against the live Q2 plan in **under a minute** after one confirmation<br>**Stack:** Claude + Rovo (Confluence) + Tability MCP<br>Same pattern generalizes to Sentry, Amplitude, Stripe, or GitHub as the check-in data source |
| **Program coordination** · [Projects redesigned: from folder to conversation](https://claude.com/resources/articles/projects-redesigned) (Anthropic) · 📅 9/17/26 | A coordinator chat scopes a goal, delegates it across parallel cloud-session threads, and assembles the result<br>Each thread works its own branch and repo copy; overlapping edits surface as an ordinary PR merge conflict<br>Example: one program goal ("retire the deprecated v1 endpoint") spans API, web, and mobile repos, one thread per repo |
| **AI project manager** · [How we built an AI project manager on Claude Managed Agents](https://www.swareco.com/blog/ai-project-manager-claude-managed-agents) (SWARECO) · 📅 9/17/26 | "Clara" runs on a **128-line** system prompt across 8 files, **969 lines** of skills across 7, and a **536-line** Rails support app<br>**Stack:** Claude Managed Agents + Slack (own user token, not a bot) + Jira (4 write actions only, else read-only)<br>Runs as a scheduled Claude platform deployment with a per-session spend cap in cents |

## 🧰 5. Personal PM systems and toolkits

| Entry | What they built |
|---|---|
| **Decision log** · [Decide: a decision-workflow and decision-log skill](https://maker-skills.com/skills/decide) (Corey Haines) · 📅 11/11/26 | Triages 38 questions (37signals Guide to Making Decisions, plus a house Q39 on opportunity cost) down to **6-8** that fit the decision, asked one at a time<br>**Stack:** plain SKILL.md, `npx skills add coreyhaines31/makerskills --skill decide` (also loads in Codex)<br>Archives each call as one Markdown file plus an `INDEX.md`, each with a revisit date |
| **Book + repo kit** · [Companion repo: The Technical Program Manager's Guide to Practical AI](https://github.com/PacktPublishing/The-Technical-Program-Manager-s-Guide-to-Practical-AI) (Packt) · 📅 10/26/26 | Every prompt in the book is runnable chapter by chapter against fictional sample data (NovaGrid, Inc.), no account or API key needed<br>**Stack:** `example-agentic-os/`, a working Claude Code setup of **60-plus** skills, workflows, and agents<br>Chapter 6-8 kits cover stakeholder debriefs, risk logs, a program knowledge base, retros, and portfolio reporting |
| **Portfolio brief** · [I don't read my portfolio anymore, it reports to me every hour](https://michigoetz.substack.com/p/tpm-portfolio-management-operating-system) (Michi Goetz, TPM Breakdowns) · 📅 7/7/26 | "The Daily 360": one morning spin-up puts **7** programs on one page<br>**Stack:** scheduled agent session + closed-action memory feed<br>Closed actions persist and feed the next session, so tomorrow's read knows what was already handled |
| **Portfolio scaling** · [How to scale a TPM portfolio with Claude Code across breadth and depth](https://medium.com/@paul.gedeon/how-to-scale-a-tpm-portfolio-with-claude-code-across-breadth-and-depth-58cf637773fc) (Paul Gedeon, Medium) · 📅 4/29/26 | Project state stays in Google Suite, Slack, Notion, GitHub, Glean, Jira; agents read it where it sits, no central re-entry<br>**Stack:** Haiku for mechanical skills, Sonnet for rules-bound judgment, Opus for quality-gated writing<br>Daily portfolio brief plus scheduled OKR reminders and a weekly org digest |
| **Sprint planning** · [Building a Sprint Planning System That Claude Can't Forget](https://medium.com/@brentwpeterson/building-a-sprint-planning-system-that-claude-cant-forget-c04801e02c1e) (Brent W. Peterson, Medium) · 📅 1/13/26 | Planned **50** story points for a sprint through a custom `/add-backlog` Claude command backed by a small backlog API<br>Enriched **14** HubSpot contacts via MCP and added **6** backlog items in the same pass<br>Reusable point-to-time map: 1 pt = 15 to 30 min, up to 13 pt = multi-day |

## 🧩 6. Skills and building blocks

| Entry | What they built |
|---|---|
| **TPM artifacts** · [TPM Playbook](https://github.com/raghuramrnair4u/tpm-playbook) (Raghuram Nair) · 📅 12/14/26 | **20** skills with templates and worked examples: charter, work back plan, RAID log, status email, go/no-go, postmortem<br>**Stack:** Claude Code or Claude apps, plus standard-library Python that calculates float and critical path; MIT license<br>The example program is fictional; new repo with little outside use so far |
| **Toolkit** · [TPM-Agent: a multi-tool TPM automation toolkit](https://github.com/colt23x/TPM-Agent) (colt23x) · 📅 12/12/26 | `tpm-command-center`: MCP-connected Jira + calendar view with deterministic risk detection (blocked, slipping, stale, owed) and meeting-prep context packs<br>`sprint-report-agent`: sprint summary, stakeholder update, and weekly rollup from GitHub (optionally Jira/Linear), on a GitHub Actions schedule, posts to Slack<br>Bundled playbook for running a **~50-engineer** org on coding agents, with a 30/60/90 adoption plan |
| **Skills kit** · [Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) (deanpeters) · 📅 12/10/26 | **97** battle-tested skills plus **6** command workflows, versioned v0.87<br>**Stack:** Claude Code, Cursor, Codex, n8n, OpenClaw<br>Licensed CC BY-NC-SA 4.0 |
| **Skills kit** · [pm-skills](https://github.com/product-on-purpose/pm-skills) (product-on-purpose) · 📅 12/10/26 | **68** plug-and-play PM skills: 30 phase, 11 foundation, 12 utility and 15 tool skills on a Triple Diamond lifecycle<br>Plus **10** `/workflow-*` orchestrator commands and **200+** sample outputs<br>Latest release v2.36.1; Apache 2.0 |
| **Agent-to-production playbook** · [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) (Anthropic, Notes from the Field) · 📅 12/7/26 | A 5-phase, 13-step method forward deployed engineers run with customers: prioritize the use case, discovery and design, build/eval/prove in production, go/no-go sign-off, then sustain the rollout<br>Companion piece ([Don't let infrastructure slow down your agent build](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build)): **14 of 15** surveyed FDEs said required infrastructure wasn't ready at kickoff; one project spent **~5 months** on data access alone<br>Readiness checklist before building: rule out plain code, ML models, solvers, or a single API call first; an agent candidate needs multi-step orchestration, judgment under ambiguity, and steerability via a written SOP |
| **Skills pack** · [claude-skills: 9 production project-management skills on the Atlassian Remote MCP](https://github.com/alirezarezvani/claude-skills/blob/main/project-management/CLAUDE.md) (alirezarezvani) · 📅 10/21/26 | Ships **9** skills: `pm-skills` (orchestrator), `senior-pm`, `scrum-master`, `jira-expert`, `confluence-expert`, `atlassian-admin`, `atlassian-templates`, `meeting-analyzer`, `team-communications`, with **15** Python automation tools (`meeting-analyzer` is prompt-driven, `team-communications` reference-driven)<br>**Stack:** Atlassian Remote MCP bundled in `.mcp.json`, OAuth handled by Claude Code, no environment variables to configure |
| **Skills pack** · [Claude Skills for Project Managers: Plan Sprints and Track Risk with AI](https://www.claudecodehq.com/blog/claude-skills-project-managers) (Claude Code Playbooks) · 📅 7/24/26 | Four Claude Skills for recurring PM pain: a Bootstrapper (folder hierarchy, README, TODO tracker, resource catalog, stakeholder templates) sets up a new project in about **15 minutes**<br>Epic Breakdown Advisor applies Humanizing Work's INVEST check plus **9** splitting patterns in sequence<br>Prioritization Advisor defaults to ICE or Value/Effort over RICE when Reach data is missing, in about **30 minutes**<br>The fourth skill plans risk mitigation with scored risks |
| **Jira agent** · [Building an AI Agent Inside Jira: A Jira Copilot Implementation Guide](https://shenxianpeng.dev/posts/2026/jira-ai-agent/) (Xianpeng Shen) · 📅 5/12/26 | Bot account plus a Jira Automation webhook into Jenkins, with a skills-based backend doing the reasoning<br>Rule of thumb: logic under **50 lines** of script skips the LLM call<br>Per-request token logging cut an example from **2,000 to 1,200** tokens |
| **Skills marketplace** · [PM Skills Marketplace (phuryn/pm-skills)](https://github.com/phuryn/pm-skills) (Paweł Huryn) · 📄 Living doc · [launch article](https://www.productcompass.pm/p/pm-skills-marketplace-claude) · 📅 3/2/26 | **72** PM skills and **42** chained workflows across **9** plugins (launched with **65** skills, **36** workflows, **8** plugins)<br>**Stack:** MIT license; designed for Claude Code and Cowork, skills compatible with other AI assistants<br>Commands chain skills, with `/discover` as the starting point for a new idea |
| **Skills repo** · [anthropics/skills: public Agent Skills repository](https://github.com/anthropics/skills) (Anthropic) · 📄 Living doc | A skill is a folder with a `SKILL.md` (name + description required) that Claude loads only when relevant, keeping the system prompt short<br>Ready-made skills for PMs: `internal-comms` (status reports, newsletters, FAQs), `pdf`/`docx`/`pptx`, `mcp-builder`<br>Install in Claude Code: run `/plugin marketplace add anthropics/skills` first, then `/plugin install document-skills@anthropic-agent-skills` (`pdf`/`docx`/`pptx`) or `/plugin install example-skills@anthropic-agent-skills` (`internal-comms`, `mcp-builder`); or upload custom skills via the Claude API |

Video walkthroughs of these workflows (such as CharlieCowanAI on an AI project manager built with the Claude Agent SDK) are on [09: Claude and MCP](09-learn-videos-and-courses.md#-claude-and-mcp).

⬅ [01 AI by PM task](01-ai-by-pm-task.md) · [Back to index](README.md) · [03 Built-in agents](03-built-in-agents.md) ➡
