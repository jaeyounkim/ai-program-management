# 🧭 Models for program management work

Which models and tools fit report writing, status reporting, summarization, meeting notes, subtitles, and document reading. Part A covers cloud models, Part B local models grouped by your hardware (Mac, AMD, NVIDIA, or no GPU), and Part C running both together. Lineups change monthly; each entry links to the vendor page to re-check.

## 🎯 At a glance

| Question | Answer |
|---|---|
| The one setup to copy | A **64 GB+ unified-memory machine or a PC with a 48 GB GPU** running a local model for bulk and private work, Claude Code routed to a cloud frontier model for the hard reasoning, MCP connectors to Jira, Confluence, and GitHub. See [the recommended setup](#-the-recommended-setup) |
| Cloud default pick | **Claude Sonnet 5.6** for routine PM writing, **Claude Opus 5.6** when it needs real reasoning ([A1](#-a1-best-cloud-model-per-pm-task)) |
| Local default pick | **Qwen4-35B-A3B** on a 64 GB Mac or 48 GB+ PC, **Muse Glimmer 1.5** on a 32 GB Mac or 24 GB GPU ([B1](#-b1-pick-by-your-hardware)) |
| Run it on a Mac | Install Ollama or LM Studio, then `ollama run qwen4` on a 64 GB Mac: 75 tokens/s on an M5 Pro ([B3](#-b3-mac-apple-silicon)) |
| Choose local when | Confidential files, offline work, or zero per-token cost matters more than top quality |
| Choose cloud when | You need the best possible synthesis, very long context, or lack the local hardware |
| Choose hybrid when | Local handles the sensitive or bulk step, cloud only sees a condensed, non-sensitive summary ([Part C](#-part-c-hybrid-cloud-and-local-together)) |

## 📑 Contents

1. [At a glance](#-at-a-glance)
2. [Cloud, local, or both?](#-cloud-local-or-both)
3. [The recommended setup](#-the-recommended-setup)
4. [Part A. Cloud frontier models](#-part-a-cloud-frontier-models)
   - [A1. Best cloud model per PM task](#-a1-best-cloud-model-per-pm-task)
   - [A2. Cloud cost vs quality](#-a2-cloud-cost-vs-quality)
   - [A3. Cut cloud cost](#-a3-cut-cloud-cost)
   - [A4. Anthropic Claude](#-a4-anthropic-claude-claude-code)
   - [A5. OpenAI GPT](#-a5-openai-gpt-codex-chatgpt)
   - [A6. Google Gemini](#-a6-google-gemini-antigravity-cli-agy)
5. [Part B. Local models](#-part-b-local-models-run-on-your-own-machine)
   - By hardware: [B1. Pick by your hardware](#-b1-pick-by-your-hardware) · [B2. Speed by hardware](#-b2-speed-by-hardware) · [B3. Mac](#-b3-mac-apple-silicon) · [B4. AMD](#-b4-amd-ryzen-ai-max-radeon) · [B5. NVIDIA](#-b5-nvidia-geforce-rtx-dgx-spark) · [B6. No GPU](#-b6-laptop-or-pc-without-a-gpu)
   - By model: [B7. Best model per PM task](#-b7-best-local-model-per-pm-task) · [B8. Model catalog](#-b8-local-model-catalog)
   - By task: [B9. Speech-to-text](#-b9-speech-to-text-and-subtitles) · [B10. Speaker identification](#-b10-speaker-identification-diarization) · [B11. Meeting notes](#-b11-meeting-notes-and-minutes) · [B12. Reading PDFs](#-b12-reading-pdfs-locally-fast-private) · [B13. Leaderboards](#-b13-leaderboards-rankings-of-local-models-by-task)
6. [Part C. Hybrid: cloud and local together](#-part-c-hybrid-cloud-and-local-together)

## 🚦 Cloud, local, or both?

```mermaid
flowchart TD
    Q[New PM task] --> S{Sensitive data,<br>or must stay offline?}
    S -- yes --> L[Local, Part B]
    S -- no --> V{High volume,<br>low budget?}
    V -- yes --> H{Also needs<br>frontier-level reasoning?}
    H -- no --> L
    H -- yes --> B[Hybrid, Part C]
    V -- no --> R{RAM or GPU<br>strong enough for local?}
    R -- no --> C[Cloud, Part A]
    R -- yes --> Qty{Quality need}
    Qty -- "good enough locally" --> L
    Qty -- "needs frontier quality" --> C
```

| Choose cloud when | Choose local when |
|---|---|
| Top-quality synthesis, long-horizon agent work, or the widest context window | Confidential transcripts or documents, offline work, or zero per-token cost |
| No local hardware that fits the task | Hardware already covers the model (see [B1](#-b1-pick-by-your-hardware)) |
| One-off or low-volume work where per-token cost is small | High, steady volume where local removes a recurring bill |
| Multimodal input (audio, video, scans) beyond what local models handle well | Lower quality is acceptable for the task (bulk triage, first-pass drafts) |

Need both at once: see [Part C, hybrid](#-part-c-hybrid-cloud-and-local-together), where local handles the sensitive or bulk step and only a condensed summary goes to the cloud.

## ⭐ The recommended setup

The single setup we point most PMs to first. Every pick links back to its own sourced row elsewhere on this page.

| Layer | Recommended pick and why |
|---|---|
| Machine | **64 GB+ unified memory** (AMD Ryzen AI Max+ 395, Apple M5 Pro/Max, or NVIDIA DGX Spark) **or a PC with a 48 GB GPU**: the tier that fits the larger local models ([hardware matrix](#-b2-speed-by-hardware)) |
| Local model | **Qwen4-35B-A3B** for drafting, triage, and anything confidential ([B7](#-b7-best-local-model-per-pm-task), [B8](#-b8-local-model-catalog)) |
| Cloud model, hard reasoning | **Claude Opus 5.6** (**$4**/**$20** per MTok) for synthesis and agentic automation ([A1](#-a1-best-cloud-model-per-pm-task), [A4](#-a4-anthropic-claude-claude-code)) |
| Cloud model, high volume | **Claude Haiku 5.5** (**$0.10**/**$0.50** per MTok) through the Batch API for bulk triage ([A3](#-a3-cut-cloud-cost)) |
| Agent / CLI | **Claude Code**, `/model opusplan` to plan on Opus and execute on Sonnet ([A4](#-a4-anthropic-claude-claude-code)) |
| Connectors | Jira, Confluence, and GitHub MCP servers ([04-connectors-mcp-and-skills.md](04-connectors-mcp-and-skills.md#-3-jira-confluence-and-github-how-far-automation-goes)) |
| Router, local vs cloud | A gateway such as LiteLLM in front of both, routed by sensitivity and difficulty ([Part C](#-part-c-hybrid-cloud-and-local-together)) |
| Cost controls | Batch API, prompt caching, and model-per-task routing ([A3](#-a3-cut-cloud-cost)) |
| Budget version | 16 GB laptop running **Ternary Bonsai 2 27B** locally, **Claude Haiku 5.5** (**$0.10**/**$0.50** per MTok for prompts under 100K tokens) for cloud volume work ([B7](#-b7-best-local-model-per-pm-task), [A1](#-a1-best-cloud-model-per-pm-task)) |

```mermaid
flowchart TD
    M["64 GB+ unified memory /<br/>48 GB GPU:<br/>local model"] --> Rt{"Router: LiteLLM"}
    Rt -- "sensitive or bulk" --> M
    Rt -- "hard reasoning" --> Cl["Claude Opus 5.6"]
    Rt -- "bulk too big for local,<br/>not sensitive" --> Hk["Claude Haiku 5.5:<br/>Batch API"]
    Cl --> Ag["Claude Code"]
    M --> Ag
    Ag --> Mcp["MCP:<br/>Jira, Confluence, GitHub"]
```

## 🌐 Part A. Cloud frontier models

No local hardware or RAM is needed for anything in this part; every model here runs on the vendor's servers and is billed per token.

Commands in this part: type the ones that start with `/` inside the tool, and the others (`codex`, `agy`) in a terminal. They are the same on Windows, macOS, and Linux.

## 🌐 A1. Best cloud model per PM task

| PM task | Best quality pick | Best value pick | Why (sourced) |
|---|---|---|---|
| Status report from many sources (Jira, Confluence, email) | Claude Opus 5.6 | Claude Sonnet 5.6 | Anthropic positions Opus 5.6 for knowledge work, Sonnet 5.6 as "the best combination of speed and intelligence" at **$2**/**$10** vs Opus's **$4**/**$20** per MTok<br>[Models overview](https://platform.claude.com/docs/en/models/overview) · [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 Living doc |
| Meeting notes and action items | Gemini 4 Neon | Gemini Helium | Both take spreadsheets, PDFs, audio, and video in a **1M-token** window, so no separate transcription step<br>Neon **$3**/**$15**; Helium replaced Hydrogen on 12/18/26 at the same **$1.50**/**$7.50** per MTok, with a jump on long-context handling (GraphWalks 256K-1M: **86.8%** vs Hydrogen's 58.5%)<br>[Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing) · 📅 12/18/26 |
| Long PDF, contract, or RFP reading | Gemini 4 Neon | Claude Sonnet 5.6 | Both take **1M tokens** of context at standard pricing, so a 900K-token contract costs the same per token as a short one<br>[Gemini models](https://ai.google.dev/gemini-api/docs/models) · [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 Living doc |
| Roadmap and planning | Claude Opus 5.6 | GPT-6.2 Sol | Opus 5.6 took the **#1** spot on Artificial Analysis at launch (**65**, ahead of Fable 5.2's **62**); Sol is OpenAI's everyday-work default at **$2**/**$10** per MTok<br>[Claude Opus 5.6 takes the #1 spot](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) · [API models](https://developers.openai.com/api/docs/models) · 📅 12/21/26 |
| Risk and RAID analysis | Claude Opus 5.6 | Claude Sonnet 5.6 | Anthropic's default for most workloads, built for long-running agentic coding and knowledge work such as a RAID review across many documents<br>[Models overview](https://platform.claude.com/docs/en/models/overview) · 📄 Living doc |
| Jira, Confluence, GitHub agent automation | Claude Opus 5.6 | Claude Sonnet 5.6 | Built for Claude Code's agentic tool-calling; on the new AutomationBench 1.5 business-process-automation test, Opus 5.6 more than doubled Opus 5.5's score (**63.0%**, up from 27%), though Gemini 4 Neon still leads at **71.0%**<br>[Anthropic launches Claude Opus 5.6 and Sonnet 5.6, debuts multi-agent Constitution](https://venturebeat.com/technology/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-at-flat-api-prices-debuts-claude-3d-builds-and-new-multi-agent-constitution) · 📅 12/21/26<br>[BFCL V4](https://gorilla.cs.berkeley.edu/leaderboard.html) · [SWE-bench](https://www.swebench.com/) · 📄 Living doc |
| Slides and exec summaries | Claude Opus 5.6 | Gemini Helium | Opus 5.6 is now **#1** on Artificial Analysis for the hardest writing and synthesis (**65**, ahead of Fable 5.2's **62**); Helium is Google's fast, cheap everyday tier at **$1.50**/**$7.50**, replacing Hydrogen on 12/18/26<br>[Claude Opus 5.6 takes the #1 spot](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) · [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · 📅 12/21/26 |
| Spreadsheet and data analysis | GPT-6.3 Astra | GPT-6.2 Sol | Astra is OpenAI's flagship for its hardest jobs; Sol is the everyday-work default at a quarter of Astra's per-token price<br>[API models](https://developers.openai.com/api/docs/models) · 📄 Living doc |
| Quick drafting and email | Claude Sonnet 5.6 | Claude Haiku 5.5 | Haiku 5.5 runs **$0.10**/**$0.50** per MTok under 100K tokens of prompt, Anthropic's cheapest tier<br>[Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 Living doc |
| High-volume triage and classification | Claude Haiku 5.5 | Claude Haiku 5.5 | Haiku 5.5 and GPT-6 Luna cost the same for prompts under 100K tokens, **$0.10**/**$0.50** per MTok, but Haiku 5.5 scores higher (**34** vs **24**, Artificial Analysis Index v5.1); both support the Batch API at **50% off**<br>[API models](https://developers.openai.com/api/docs/models) · [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · [Artificial Analysis](https://artificialanalysis.ai/) · 📅 12/21/26 |
| Coding agent for PM tooling | Claude Opus 5.6 | Claude Sonnet 5.6 | Anthropic positions Opus 5.6 for "long-running agentic coding and knowledge work"; the public SWE-bench leaderboard tracks this skill across vendors<br>[Models overview](https://platform.claude.com/docs/en/models/overview) · [SWE-bench](https://www.swebench.com/) · 📄 Living doc |
| Multilingual work | Gemini 4 Neon | GPT-6.2 Sol | Both vendors publish broad language support on their model pages; pick by the specific languages a project needs<br>[Gemini models](https://ai.google.dev/gemini-api/docs/models) · [API models](https://developers.openai.com/api/docs/models) · 📄 Living doc |

- Many reports at once: run the same model through the **Batch API at 50% off** instead of switching models ([A3](#-a3-cut-cloud-cost)).
- Hardest synthesis across all of the above (multi-source program review, strategy memo, very long agent runs): **Claude Opus 5.6** took the **#1** spot on the Artificial Analysis Intelligence Index on launch (**65**, up from Opus 5.5's 59), beating Claude Fable 5.2 (**62**) at **less than half** Fable 5.2's cost per task, with GPT-6.3 Astra (**61**) and Gemini 4 Carbon (**55**) close behind ([Claude Opus 5.6 takes the #1 spot](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) · 📅 12/21/26).

## 📈 A2. Cloud cost vs quality

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
    title "Input price per million tokens (USD)"
    x-axis ["Haiku 5.5", "Luna", "Sonnet 5.6", "Sol", "Neon", "Opus 5.6", "Fable 5.2", "Astra"]
    y-axis "USD per MTok" 0 --> 8
    bar [0.10, 0.10, 2, 2, 3, 4, 8, 8]
```

```mermaid
quadrantChart
    title Quality vs input price
    x-axis "Cheaper" --> "Pricier"
    y-axis "Lower AA Index" --> "Higher AA Index"
    quadrant-1 "Premium"
    quadrant-2 "Best value"
    quadrant-3 "Budget"
    quadrant-4 "Overpriced"
    Haiku 5.5: [0.06, 0.24]
    Luna: [0.06, 0.00]
    Sonnet 5.6: [0.25, 0.85]
    Sol: [0.25, 0.73]
    Neon: [0.35, 0.85]
    Opus 5.6: [0.45, 1]
    Astra: [0.85, 0.90]
    Fable 5.2: [0.85, 0.93]
```

Vertical axis: Artificial Analysis Index scaled from **24** (bottom) to **65** (top); horizontal: input price, **$0.10** to **$8** per MTok. Anthropic released Opus 5.6 and Sonnet 5.6 on 12/21/26, and Artificial Analysis moved its Intelligence Index to v5.1 the same day, re-scoring every model below; Opus 5.6 took the **#1** overall spot.

| Model | Input $/MTok | Artificial Analysis Index | Source |
|---|---|---|---|
| GPT-6 Luna | **$0.10** | 24 | [API models](https://developers.openai.com/api/docs/models) · [Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-luna) · 📅 12/21/26 |
| Claude Haiku 5.5 | **$0.10** | 34 | [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · [Artificial Analysis](https://artificialanalysis.ai/models/claude-haiku-5-5) · 📅 12/21/26 |
| GPT-6.2 Sol | **$2** | 54 | [API models](https://developers.openai.com/api/docs/models) · [Artificial Analysis](https://artificialanalysis.ai/) · 📅 12/21/26 |
| Claude Sonnet 5.6 | **$2** | 59 | [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · [Artificial Analysis](https://artificialanalysis.ai/models/comparisons/claude-opus-5-6-vs-claude-sonnet-5-6) · 📅 12/21/26 |
| Gemini 4 Carbon | **$4** | 55 | [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing) · [Artificial Analysis](https://artificialanalysis.ai/models/gemini-4-carbon) · 📅 12/21/26 |
| Gemini 4 Neon | **$3** | 59 | [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing) · [Artificial Analysis](https://artificialanalysis.ai/) · 📅 12/21/26 |
| 🏆 Claude Opus 5.6 | **$4** | **65** (#1) | [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · [Artificial Analysis](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) · 📅 12/21/26 |
| GPT-6.3 Astra | **$8** | 61 | [API models](https://developers.openai.com/api/docs/models) · [Artificial Analysis](https://artificialanalysis.ai/) · 📅 12/21/26 |
| Claude Fable 5.2 | **$8** | 62 | [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · [Artificial Analysis](https://artificialanalysis.ai/) · 📅 12/21/26 |

## 💰 A3. Cut cloud cost

Four tactics that lower the bill. Each links to Anthropic's official docs.

| Tactic | What it does |
|---|---|
| Model-per-task routing | Use the budget pick from [A1](#-a1-best-cloud-model-per-pm-task) for routine work, save the quality pick for the hard cases ([Models overview](https://platform.claude.com/docs/en/models/overview)) · 📄 Living doc |
| Batch API | **50% off** input and output for non-urgent runs, like a batch of weekly reports ([Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)) · 📄 Living doc |
| Prompt caching | Repeated system prompts and documents are read from the cache at **0.025x** (Fable 5.2), **0.05x** (Opus 5.6, Sonnet 5.6) or **0.1x** (Haiku 5.5) of the input price ([Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)) · 📄 Living doc |
| Reasoning effort | Lower the effort level for routine tasks: the model thinks less and makes fewer, shorter tool calls ([Effort](https://platform.claude.com/docs/en/build-with-claude/effort)) · 📄 Living doc |

## 🟠 A4. Anthropic Claude (Claude Code)

All take 1M tokens of context, 128K max output, text and image input. Cloud models: no local RAM needed.

| # | Model | Use it for | [Artificial Analysis](https://artificialanalysis.ai/) ⬆️ | [LMArena Text](https://lmarena.ai/leaderboard/text) ⬆️ |
|---|---|---|---|---|
| 1 | **Opus 5.6** | Default for report drafting and synthesis; took the **#1** spot on Artificial Analysis at launch, at **less than half** Fable 5.2's cost per task | **65** (#1) | Not yet listed |
| 2 | **Fable 5.2** | Hardest reasoning and long-horizon agent work | 62 | 1,502 (#8) |
| 3 | **Sonnet 5.6** | Routine weekly summaries at lower cost | 59 | Not yet listed |
| 4 | **Haiku 5.5** | Bulk tagging and lookups, usually through the Batch API | 34 | 1,421 (#139) |

- 📅 Artificial Analysis checked 12/21/26 (independent composite of reasoning, knowledge, and agentic tests, 0 to 100; moved to Index v5.1 the same day Opus 5.6 and Sonnet 5.6 launched, which re-scored every model, so these numbers are not comparable to anything dated before 12/21/26). LMArena snapshot 11/22/26 (people vote between two anonymous answers; Elo); not yet updated for Opus 5.6 or Sonnet 5.6.
- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) (Anthropic): same price as Opus 5.5 / Sonnet 5.5; Opus 5.6 is markedly better at vision, spatial reasoning, and front-end/3D work; Sonnet 5.6 is now the default free-plan model on claude.ai · 📅 12/21/26
- [Claude Opus 5.6 takes the #1 spot on the Artificial Analysis Intelligence Index](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) (Artificial Analysis): **65** vs Fable 5.2's 62, at under half Fable 5.2's cost per task · 📅 12/21/26
- [Models overview](https://platform.claude.com/docs/en/models/overview) · 📄 Living doc
- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing): Batch API and prompt-caching discounts stack. · 📄 Living doc
- In Claude Code: `/model opusplan` (plan on Opus, execute on Sonnet), `/effort` per task; see [Model configuration](https://code.claude.com/docs/en/model-config) · 📄 Living doc
- [Skills over MCP, Tasks, and more](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) (Anthropic): MCP servers can now ship skills alongside their tools, in public beta in Claude and Claude Code; Atlassian is an early partner, using it so Claude draws on deeper Jira/Confluence organizational context for PM work · 📅 11/24/26
- [Claude projects now in beta on Team and Enterprise plans](https://claude.com/changelog/claude-projects-beta-team-enterprise) (Anthropic): give Claude a large job, such as answering an RFP or a code migration, and a coordinator conversation splits it into separate threads that run in parallel (each its own context window) and reports back; Team orgs get it on by default from **12/9/26** unless an Owner opts out, Enterprise stays opt-in · 📅 11/30/26
- [Multiagent orchestration](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration) (Anthropic docs): a session can define a lead agent (e.g. Opus 5.6) that delegates to subagents, advisors, or workflow runs, with predefined agent configs, vault-based credentials, and parallel workflow execution, useful for a PM task such as contract review split across agents · 📄 Living doc
- [Anthropic launches Claude Opus 5.6 and Sonnet 5.6, debuts multi-agent Constitution](https://venturebeat.com/technology/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-at-flat-api-prices-debuts-claude-3d-builds-and-new-multi-agent-constitution) (VentureBeat): a revised Constitution now sets norms for how Claude behaves when collaborating with other AI agents, including other copies of itself: flag suspicious instructions, seek human approval before destructive actions; relevant to anyone chaining Claude agents for PM automation · 📅 12/21/26

## 🟢 A5. OpenAI GPT (Codex, ChatGPT)

Default context in Codex depends on the model: **500,000 tokens** for GPT-6.2 Sol, **272,000** for GPT-6.3 Astra; switch models with `codex -m gpt-6.2-sol` or `/model`. Cloud models: no local RAM needed.

| # | Model | Use it for | [Artificial Analysis](https://artificialanalysis.ai/) ⬆️ | [LMArena Text](https://lmarena.ai/leaderboard/text) ⬆️ |
|---|---|---|---|---|
| 1 | **GPT-6.2 Sol** | Default for weekly reports; balances intelligence and cost | 54 | 1,464 (#64) |
| 2 | **GPT-6.3 Astra** | Hardest cross-team investigations (launched 12/11/26, $8/$40 per million tokens) | 61 | Not yet listed |
| 3 | **GPT-6 Luna** | Repetitive formatting, high-volume, cost-sensitive work | 24 | 1,443 (#99) |

- 📅 Artificial Analysis checked 12/21/26, Index v5.1 (re-scored the same day Claude Opus 5.6 launched and took the overall #1 spot; see [A4](#-a4-anthropic-claude-claude-code)). LMArena snapshot 11/22/26.
- [API models](https://developers.openai.com/api/docs/models) · 📄 Living doc
- [Codex models](https://developers.openai.com/codex/models) · 📄 Living doc

## 🔵 A6. Google Gemini (Antigravity CLI `agy`)

All take 1M tokens of context and text, images, audio, video, and PDF input: a strong fit for long PDFs, decks, and recorded meetings. Cloud models: no local RAM needed.

| # | Model | Use it for | [Artificial Analysis](https://artificialanalysis.ai/) ⬆️ | [LMArena Text](https://lmarena.ai/leaderboard/text) ⬆️ |
|---|---|---|---|---|
| 1 | **Gemini 4 Neon** | Best default for deeper reasoning; **$3**/**$15** per MTok vs Carbon's **$4**/**$20** (**25%** lower) ([Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing)) | 59 | 1,512 (#3) |
| 2 | **Gemini Helium** | Fast everyday work, bulk jobs, and tool-heavy agent runs; replaced Hydrogen on **12/18/26** at the same **$1.50**/**$7.50** per MTok, with Agents' Last Exam up to **74.3%** (from 67.3%) and GraphWalks long-context up to **86.8%** (from 58.5%) | Not yet listed | Not yet listed |
| 3 | **Gemini 4 Carbon** | Only the hardest long-horizon and security work | 55 | 1,527 (#1) |

- 📅 Artificial Analysis checked 12/21/26, Index v5.1 (re-scored the same day Claude Opus 5.6 launched; see [A4](#-a4-anthropic-claude-claude-code)). LMArena snapshot 11/22/26. Gemini Helium launched after the LMArena snapshot; benchmark figures above are from Google's own launch post.
- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · 📅 12/18/26
- [Gemini models](https://ai.google.dev/gemini-api/docs/models) · 📄 Living doc
- [Antigravity CLI reference](https://antigravity.google/docs/cli/reference/): `agy models` lists models, `--model` selects one, `--effort` sets reasoning effort. · 📄 Living doc
- [Introducing Antigravity CLI](https://antigravity.google/blog/introducing-google-antigravity-cli/): Google's terminal agent, successor to Gemini CLI. · 📅 5/19/26

## 💻 Part B. Local models (run on your own machine)

Everything in this part runs on your own hardware: no per-token bill, but quality is well below the cloud picks in Part A on the hardest synthesis work.

- **By hardware (B1 to B6):** find your machine in [B1](#-b1-pick-by-your-hardware), then follow its section for install steps and commands.
- **By model (B7, B8):** which model for which PM task, and every model with its size and license.
- **By task (B9 to B13):** speech, speakers, meeting notes, PDFs, and leaderboards.

## 🧭 B1. Pick by your hardware

Find your machine, then open its section for install steps and copy-paste commands. Memory is the limit: the model has to fit, with room left for your text.

| If you have | Run this |
|---|---|
| 🍎 Mac with 16 to 24 GB | Ternary Bonsai 2 27B for drafting, Gemma 4 12B for slides and audio ([B3](#-b3-mac-apple-silicon)) |
| 🍎 Mac with 32 to 48 GB | 🏆 Muse Glimmer 1.5, or Qwen3.8-27B for agent work ([B3](#-b3-mac-apple-silicon)) |
| 🍎 Mac with 64 GB+ | 🏆 Qwen4-35B-A3B, fast, with the top BenchLM score in this tier; Muse Glimmer 1.5 scores higher on Artificial Analysis ([B3](#-b3-mac-apple-silicon)) |
| 🔴 AMD Ryzen AI Max+ 395 (64 to 128 GB) | 🏆 Qwen4-35B-A3B on the built-in Radeon GPU ([B4](#-b4-amd-ryzen-ai-max-radeon)) |
| 🟢 NVIDIA GPU with 24 GB (for example an RTX 4090) | 🏆 Muse Glimmer 1.5, or GLM-4.7-Flash for the lightest agent footprint ([B5](#-b5-nvidia-geforce-rtx-dgx-spark)) |
| 🟢 NVIDIA DGX Spark (128 GB) | Qwen4-35B-A3B; Nemotron 3.5 Super VL for 1M-token passes over a whole archive ([B5](#-b5-nvidia-geforce-rtx-dgx-spark)) |
| 💻 Laptop, no GPU | 8 GB: Gemma 4 E4B; 16 GB: Ternary Bonsai 2 27B for drafting or LFM2.5-8B-A1B for faster triage; Cohere Transcribe 2 Nano for audio ([B6](#-b6-laptop-or-pc-without-a-gpu)) |

- Speeds for every chip: [B2](#-b2-speed-by-hardware). Which model for which PM task: [B7](#-b7-best-local-model-per-pm-task). Every model with its download size: [B8](#-b8-local-model-catalog).

## 🔌 B2. Speed by hardware

One table for every recommended local model: does it run on each chip, and how fast. ✅ runs (optimized build) · ⚠️ community build or partial · ❌ no build for that chip. Numbers are speeds measured by us on 12/13/26 (Vein on 12/27/26), except the NVIDIA DGX Spark and Apple M5 Max columns, which are estimates (~).

<!-- hw-chart:start -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/hw-speed-dark.svg">
  <img alt="Bar charts of the table below: speed of each local model on NVIDIA DGX Spark (estimate), AMD Radeon 8060S GPU, AMD Ryzen AI Max+ 395 CPU only, Apple M5 Pro and Apple M5 Max (estimate); longer bar is faster" src="images/hw-speed-light.svg">
</picture>

<!-- hw-chart:end -->

| Model | ![NVIDIA](images/badge-nvidia-gpu.svg)<br>DGX&nbsp;Spark<br>GB10 (estimate) | ![AMD GPU](images/badge-amd-gpu.svg)<br>Radeon&nbsp;8060S<br>(in Ryzen AI Max+ 395) | ![AMD CPU](images/badge-amd-cpu.svg)<br>Ryzen&nbsp;AI&nbsp;Max+ 395<br>(16 cores, GPU off) | ![Apple GPU](images/badge-apple-gpu.svg)<br>M5 Pro<br>MacBook&nbsp;Pro<br>(20-core GPU) | ![Apple GPU](images/badge-apple-gpu.svg)<br>M5 Max<br>Mac&nbsp;Studio<br>(40-core GPU, estimate) |
|---|:-:|:-:|:-:|:-:|:-:|
| **💻 Local LLMs** (tokens/s ⬆️) | | | | | |
| Qwen4-35B-A3B | ✅ ~52 | ✅ 49 | ✅ 14 | ✅ 75 | ✅ ~150 |
| Inkling 2 Mini | ✅ ~45 | ✅ 42 | ✅ 9 | ✅ 90 | ✅ ~180 |
| Ternary Bonsai 2 27B | ✅ ~21 | ✅ 20 | ✅ 8 | ✅ 27 | ✅ ~54 |
| LFM2.5-8B-A1B | ✅ ~125 | ✅ 117 | ✅ 47 | ✅ 172 | ✅ ~340 |
| **🎤 Speech-to-text** (x real time ⬆️) | | | | | |
| Cohere Transcribe 2 | ✅ | ✅ 18x | ✅ 17x | ✅ 108x | ✅ ~220x |
| Cohere Transcribe 2 in the Vein app | ❌ | ❌ | ❌ | ✅ 345x | ✅ not timed |
| Cohere Transcribe 2 Nano | ✅ | ✅ 117x | ✅ 43x | ✅ 218x | ✅ ~440x |
| VibeVoice-ASR | ✅ | ❌ | ⚠️ under 0.11x | ✅ 3.7x | ✅ ~7x |
| Whisper large-v3 | ✅ | ✅ 9.6x | ✅ 2.2x | ✅ 20x | ✅ ~40x |
| Voxtral Mini 4B Realtime | ✅ | ❌ | ❌ | ✅ 4.2x | ✅ ~8x |
| pyannote community-1 | ✅ | ❌ | ✅ not timed | ⚠️ CPU | ⚠️ CPU |
| **📄 Reading PDFs** (seconds per page ⬇️) | | | | | |
| PaddleOCR-VL-1.8 | ✅ | ⚠️ 6.3 [^read] | ✅ 290 | ⚠️ 2.1 [^read] | ⚠️ ~1.1 [^read] |
| Granite Docling V2 | ✅ | ❌ | ✅ 82 | ✅ 7.6 | ✅ ~3.8 |

- **How we measured:**
  - Both machines used the same inputs: a 3,100-token status report to summarize, an 8.4-minute recording, and 10 scanned OmniDocBench pages.
  - AMD: about 123 GB usable memory, Ollama 0.40 on ROCm, llama.cpp and whisper.cpp on Vulkan; the AMD CPU ran 8 pages for PaddleOCR-VL and 3 for Granite Docling V2.
  - Apple: MacBook Pro with 64 GB memory, Ollama, mlx-audio, mlx-whisper, mlx-vlm.
- **The Vein app, faster on a Mac:** a free, open-source app ([Vein](https://github.com/AidenGeunGeun/Vein) · 📄 Living doc) that runs a more compressed build of Cohere Transcribe 2 and can use the Neural Engine together with the GPU. It needs Apple Silicon, macOS 26 or newer and 7 GB of free disk space.
  - Speed: Vein 0.1.5 against mlx-audio (8-bit model) on the same M5 Pro, both in `clean` text mode with the model already loaded. The 8.4-minute recording took 1.5 s in Vein and 4.6 s in mlx-audio; a 60-minute earnings call took 7.3 s and 28.5 s (medians of 5 and 3 runs).
  - Quality: practically the same. Error rates differed by less than 0.1 percentage points on each test: 8 earnings calls (8.3 hours), 646 short English clips and 382 short Korean clips.
  - Limits: the app uses `clean` mode, which can drop filler words and false starts. For a more literal transcript, use mlx-audio in `verbatim` mode. Vein writes Markdown with a time for each paragraph, not SRT or VTT subtitles.
  - The M5 Max is not timed: twice the GPU cores may not mean twice the speed, because Vein also uses the Neural Engine.
- **NVIDIA DGX Spark estimate:** LLM writing speed is limited by memory bandwidth, and DGX Spark has 273 GB/s ([NVIDIA](https://docs.nvidia.com/dgx/dgx-spark/hardware.html)) against 256 GB/s on the Ryzen AI Max+ 395 ([AMD](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html)), so its LLM numbers are our AMD GPU numbers times 1.07. Speech and PDF work depends more on raw compute, where DGX Spark is much stronger, and no public same-model test lets us estimate it, so those cells show support only.
- **Apple M5 Max estimate:** a Mac Studio with the 40-core-GPU M5 Max has twice the memory bandwidth (614 vs 307 GB/s) and twice the GPU cores (40 vs 20) of the M5 Pro we tested ([Apple Mac Studio specs](https://www.apple.com/mac-studio/specs/), [MacBook Pro specs](https://www.apple.com/macbook-pro/specs/)), so its numbers are our M5 Pro numbers times 2; real gains are usually a little lower.
- **Reading speed:** a person reads about 5 tokens/s, so every LLM here keeps ahead of reading as the answer streams. On the AMD CPU alone they run 2.5 to 5 times slower than on its GPU.
- Install steps and builds for each chip: [Mac](#-b3-mac-apple-silicon) · [AMD](#-b4-amd-ryzen-ai-max-radeon) · [NVIDIA](#-b5-nvidia-geforce-rtx-dgx-spark) · [no GPU](#-b6-laptop-or-pc-without-a-gpu).

[^read]: Only the reading model ran, on the whole page; PaddleOCR-VL normally finds the layout first, then reads each block. The 290 s AMD CPU figure is the full two-step pipeline, from an 8-page sample; the larger 60-page test below found 958 s/page on the same AMD CPU, so treat this small-sample figure as preliminary.

## 🍎 B3. Mac (Apple Silicon)

A Mac shares one pool of memory between its CPU and GPU, so a 64 GB Mac runs models that need a 48 GB graphics card on a PC. Speed follows memory bandwidth.

**Which model fits your Mac**

| Your Mac's memory | Run this (speed measured on an M5 Pro MacBook Pro) |
|---|---|
| 16 to 24 GB (MacBook Air, base Mac mini) | Ternary Bonsai 2 27B, 27 tokens/s; LFM2.5-8B-A1B, 172 tokens/s; Gemma 4 12B for slides, screenshots and audio |
| 32 to 48 GB | 🏆 Muse Glimmer 1.5 (new 12/18/26, **31.0** Artificial Analysis Index, ahead of Qwen4-35B-A3B's 24.7 at a smaller footprint); Inkling 2 Mini, 90 tokens/s; Qwen3.8-27B for agent and tool-calling work |
| 64 to 96 GB (MacBook Pro M5 Pro/Max, Mac mini, Mac Studio) | 🏆 Qwen4-35B-A3B, 75 tokens/s |
| 128 GB+ (MacBook Pro M5 Max, Mac Studio) | Nemotron 3.5 Super VL for 1M-token passes over a whole project archive |

**Memory bandwidth by Mac** (higher is faster; from Apple's spec pages: [MacBook Air](https://www.apple.com/macbook-air/specs/), [MacBook Pro](https://www.apple.com/macbook-pro/specs/), [Mac mini](https://www.apple.com/mac-mini/specs/), [Mac Studio](https://www.apple.com/mac-studio/specs/) · 📄 Living doc)

| Mac | Memory bandwidth, max memory |
|---|---|
| MacBook Air (M5) | 153 GB/s, up to 32 GB |
| Mac mini (M5, M5 Pro) | 153 to 307 GB/s, up to 64 GB |
| MacBook Pro (M5, M5 Pro, M5 Max) | 153 to 614 GB/s, up to 128 GB |
| Mac Studio (M5 Max, M5 Ultra) | 460 GB/s to 1.2 TB/s, up to 512 GB |

**Install and run** (pick one)

| App | Best for |
|---|---|
| [Ollama](https://ollama.com/download) · 📄 Living doc | Easiest start; one command per model. Added Apple's MLX engine on Apple Silicon ([Ollama blog](https://ollama.com/blog/mlx) · 📅 3/30/26) |
| [LM Studio](https://lmstudio.ai/docs/app) · 📄 Living doc | A desktop app with a chat window; runs MLX models and serves an OpenAI-compatible endpoint for Claude Code or Codex |
| [mlx-lm](https://github.com/ml-explore/mlx-lm) · 📄 Living doc | Apple's own MLX library from the command line; the newest MLX builds land here first |

```bash
# Ollama: install from https://ollama.com/download, then
ollama run qwen4            # 64 GB Mac
ollama run muse-glimmer-1.5 # 32 GB Mac: Ollama v0.40.25+, 4-bit KV cache
ollama run bonsai-2:27b     # 16 GB Mac

# mlx-lm: Python 3 required
python3 -m venv ~/mlx && source ~/mlx/bin/activate
pip install mlx-lm
mlx_lm.chat --model mlx-community/Qwen4-35B-A3B-4bit
```

**Mac builds of the recommended models**
- Qwen4-35B-A3B: [MLX 4-bit](https://huggingface.co/mlx-community/Qwen4-35B-A3B-4bit).
- Ternary Bonsai 2.5 27B (newer than the Bonsai 2 recommended above, not scored yet): [official MLX 2-bit](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-mlx-2bit).
- LFM2.5-8B-A1B: [official MLX 8-bit](https://huggingface.co/LiquidAI/LFM2.5-8B-A1B-MLX-8bit).
- Qwen3.8-27B: [official MLX build](https://ollama.com/library/qwen3.8) (`qwen3.8:27b-mlx`).
- Inkling 2 Mini: through Ollama (Metal).
- Gemma 4 12B: [Unsloth GGUF builds](https://huggingface.co/unsloth/gemma-4-12b-it-GGUF).
- Speech and PDFs on a Mac: mlx-whisper, mlx-audio and MLX-VLM ([B9](#-b9-speech-to-text-and-subtitles), [B12](#-b12-reading-pdfs-locally-fast-private)).

**Tips**
- To raise the temporary GPU wired-memory ceiling on a 64 GB Mac, run `sudo sysctl iogpu.wired_limit_mb=57344`. This permits up to 56 GB of wired GPU memory; leave additional headroom for macOS and other apps. The setting resets after restart ([llama.cpp discussion](https://github.com/ggml-org/llama.cpp/discussions/2182) · 📄 Living doc).
- Quit browsers and other large apps before loading a big model; they share the same memory.

**Apple's built-in model (Mac, iPhone, iPad)**

| Tool | What it does | RAM needed |
|---|---|---|
| [Foundation Models framework](https://developer.apple.com/foundation-models-framework/) · 📄 Living doc | Swift API to Apple's on-device model and Private Cloud Compute, plus third-party models (Claude, Gemini, MLX); built for summaries and in-app agents. Needs an Apple Intelligence device. | **8 GB** |
| [MLX-VLM](https://github.com/Neywa-Labs/mlx-vlm) · 📄 Living doc | Runs vision-language models (screenshots, slides, scanned pages) locally on Apple Silicon | Depends on the model ([B8](#-b8-local-model-catalog)) |

**Public benchmark results**
- [Apple Foundation Models, third generation](https://machinelearning.apple.com/research/introducing-third-generation-of-apple-foundation-models) (Apple's own human-preference evaluation, not independent) · 📅 6/8/26
  - Server model preferred by raters 64.7% of the time, up from 8.7% for the 2025 model.
  - No independent leaderboard scores Apple's on-device model.

## 🔴 B4. AMD (Ryzen AI Max, Radeon)

The Ryzen AI Max+ 395 shares up to 128 GB of memory with its built-in Radeon 8060S GPU, so it runs the same 48 GB+ models as a 64 GB Mac.

**Which model fits your AMD machine**

| Your AMD machine | Run this (fit by memory; reference speeds are from the Ryzen AI Max+ 395 Radeon 8060S / its 16-core CPU) |
|---|---|
| Ryzen AI Max+ 395, 64 to 128 GB | 🏆 Qwen4-35B-A3B, 49 / 14 tokens/s; Nemotron 3.5 Super VL at 128 GB |
| Radeon GPU with 24 GB | Inkling 2 Mini, 42 / 9 tokens/s; GLM-4.7-Flash for agent work; Muse Glimmer 1.5 also fits, speed not yet tested on Radeon |
| Radeon GPU with 12 to 16 GB | Ternary Bonsai 2 27B, 20 / 8 tokens/s; Gemma 4 12B |
| Radeon GPU with 8 GB | LFM2.5-8B-A1B, 117 / 47 tokens/s |

**Install and run** (pick one)

| App | Best for |
|---|---|
| [Ollama](https://ollama.com/download) · 📄 Living doc | Easiest start on Linux and Windows; runs on ROCm |
| [LM Studio](https://developer.amd.com/playbooks/lmstudio-rocm-llms/) · 📄 Living doc | Desktop app; press Ctrl+Shift+R, then pick the ROCm or Vulkan runtime (AMD's playbook) |
| [llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) · 📄 Living doc | Command line; the Vulkan build runs on any recent Radeon GPU |

```bash
# Ollama on Linux (Windows: installer from https://ollama.com/download)
curl -fsSL https://ollama.com/install.sh | sh
ollama run qwen4
```

**AMD builds of the recommended models**
- Qwen4-35B-A3B: AMD [MXFP4 build](https://huggingface.co/amd/Qwen4-35B-A3B-Quark-MXFP4).
- Inkling 2 Mini: [community FP8 ROCm build](https://huggingface.co/seekr-org/Inkling-2-Mini-FP8-ROCm).
- Ternary Bonsai 27B (the first Bonsai, not Bonsai 2): [community ROCm build](https://huggingface.co/ciruai/Ternary-Bonsai-27B-AMD-Strix-Halo) (Strix Halo only).
- LFM2.5-8B-A1B: through generic llama.cpp Vulkan (AMD-specific builds exist only for smaller LFM2 models).
- Gemma 4 12B and E4B: through llama.cpp or Ollama.

**Tips**
- Ryzen AI Max+ 395 on Linux: AMD recommends a small fixed graphics memory in the BIOS (0.5 GB) and letting the GPU borrow the rest as needed ([AMD ROCm docs](https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html) · 📄 Living doc).
- Videos on local models for Ryzen AI Max (Strix Halo): [09](09-learn-videos-and-courses.md#-local-ai-on-amd-hardware-ryzen-ai-max-strix-halo).

## 🟢 B5. NVIDIA (GeForce RTX, DGX Spark)

A GeForce RTX card is fastest for models that fit its memory; DGX Spark adds 128 GB of shared memory for the large models.

**Which model fits your NVIDIA machine**

| Your NVIDIA machine | Run this |
|---|---|
| DGX Spark (128 GB) | 🏆 Qwen4-35B-A3B, ~52 tokens/s (estimate); Nemotron 3.5 Super VL for 1M-token passes |
| GPU with 24 GB (for example an RTX 4090) | 🏆 Muse Glimmer 1.5; Inkling 2 Mini; GLM-4.7-Flash or Qwen3.8-27B for agent work |
| GPU with 12 to 16 GB | Ternary Bonsai 2 27B; Gemma 4 12B |
| GPU with 8 GB | LFM2.5-8B-A1B |
| Blackwell GPU, 16 GB | Nemotron 3.5 Decision 8B for routing and triage (NVFP4 build) |

**Install and run** (pick one)

| App | Best for |
|---|---|
| [Ollama](https://docs.ollama.com/gpu) · 📄 Living doc | Easiest start; detects supported NVIDIA GPUs. Check Ollama's current GPU table for the driver required by your RTX generation; DGX Spark uses its NVIDIA-provided software stack. |
| [LM Studio](https://lmstudio.ai/docs/app) · 📄 Living doc | Desktop app with a chat window and an OpenAI-compatible endpoint |
| [vLLM](https://docs.vllm.ai/en/latest/getting_started/quickstart/) · 📄 Living doc | A shared server for a team: `pip install vllm`, then `vllm serve <model>` |
| [NVIDIA NIM](https://www.nvidia.com/en-us/ai-data-science/products/nim-microservices/) · 📄 Living doc | Ready-made model containers, including NIM for RTX AI PCs |
| [DGX Spark playbooks](https://build.nvidia.com/spark) · 📄 Living doc | NVIDIA's step-by-step setups for DGX Spark |

```bash
# Ollama on Linux (Windows: installer from https://ollama.com/download)
curl -fsSL https://ollama.com/install.sh | sh
ollama run muse-glimmer-1.5 # 24 GB GPU (Ollama v0.40.25+)
```

**NVIDIA builds of the recommended models**
- Muse Glimmer 1.5: [Ollama](https://ollama.com/library/muse-glimmer-1.5) (`ollama run muse-glimmer-1.5`, needs v0.40.25+); Unsloth GGUF for llama.cpp; vLLM and SGLang support in progress.
- Qwen4-35B-A3B: vLLM and Ollama (CUDA).
- Inkling 2 Mini: vLLM and NIM.
- Ternary Bonsai 2 27B: llama.cpp and Ollama (CUDA).
- LFM2.5-8B-A1B: vLLM, SGLang, llama.cpp.
- Gemma 4 12B and E4B: through llama.cpp or Ollama (CUDA).
- Qwen3.8-27B: [NVFP4 build](https://huggingface.co/nvidia/Qwen3.8-27B-NVFP4).
- GLM-4.7-Flash: vLLM and SGLang (main branch); standard Hugging Face Transformers elsewhere.
- Nemotron 3.5 Super VL: NVFP4 for datacenter GPUs; [Unsloth GGUF quants](https://huggingface.co/unsloth/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-GGUF) for llama.cpp.

## 💻 B6. Laptop or PC without a GPU

Small models run on the processor alone. Expect drafts and short summaries, not long reports.

| Your memory | Run this |
|---|---|
| 8 GB | Gemma 4 E4B (text, image and audio in one model); small models of about 3B parameters ([GPT4All requirements](https://github.com/nomic-ai/gpt4all/blob/main/gpt4all-chat/system_requirements.md) · 📄 Living doc) |
| 16 GB | Ternary Bonsai 2 27B for drafting, or LFM2.5-8B-A1B for faster triage; conventional 4-bit models up to about 8B parameters |
| Audio and PDFs | Cohere Transcribe 2 Nano for recordings ([B9](#-b9-speech-to-text-and-subtitles)); Docling copies a digital PDF's text layer without a large model (it downloads small layout and table models on first use) ([B12](#-b12-reading-pdfs-locally-fast-private)) |

```bash
# Ollama uses the processor when there is no GPU
curl -fsSL https://ollama.com/install.sh | sh   # Windows: irm https://ollama.com/install.ps1 | iex
ollama run lfm2.5:8b
```

- For speed on a fast 16-core desktop processor (Ryzen AI Max+ 395, GPU off), see the CPU column in [B2](#-b2-speed-by-hardware): LFM2.5-8B-A1B wrote 47 tokens/s. Ordinary laptops are slower.
- When a task needs more than this, use a cloud model for non-sensitive work ([Part A](#-part-a-cloud-frontier-models)) or the hybrid split ([Part C](#-part-c-hybrid-cloud-and-local-together)).

## 📋 B7. Best local model per PM task

Pick the column that matches your memory. Full model details, downloads, and licenses are in [B8](#-b8-local-model-catalog).

| PM task | 8 to 16 GB | 24 to 32 GB | 48 GB+ GPU or 64 GB+ Mac |
|---|---|---|---|
| Status report drafting from local notes | Ternary Bonsai 2 27B | 🏆 Muse Glimmer 1.5 | Qwen4-35B-A3B |
| High-volume triage and classification | LFM2.5-8B-A1B | Inkling 2 Mini | Qwen4-35B-A3B |
| Agent and tool-calling automation (Jira, Confluence, GitHub) | Not recommended below 24 GB | Muse Glimmer 1.5 or GLM-4.7-Flash | Qwen4-35B-A3B |
| Very long inputs (a wiki space, a quarter of transcripts) | Not recommended below 24 GB | Qwen3.8-27B | Qwen4-35B-A3B; Nemotron 3.5 Super VL at 128 GB for a 1M-token multimodal pass |
| Meeting notes and transcription | Cohere Transcribe 2 (8 GB) + Meetily | VibeVoice-ASR (24 GB, speakers and text together) | VibeVoice-ASR, faster |
| Transcripts and subtitles (SRT) | Cohere Transcribe 2 Nano (4 GB) | Cohere Transcribe 2 + pyannote | VibeVoice-ASR |
| Reading PDFs and scans | PaddleOCR-VL-1.8 (4 GB) | PaddleOCR-VL-1.8 | PaddleOCR-VL-1.8 |
| Confidential data that must stay on device | Gemma 4 E4B or LFM2.5-8B-A1B | Inkling 2 Mini | Qwen4-35B-A3B |

- Korean recordings: Whisper large-v3 is #1 on the Korean leaderboard; Cohere is not yet tested there ([B9](#-b9-speech-to-text-and-subtitles)).
- Digital PDFs and Office files: [Docling](https://github.com/docling-project/docling), the tool that runs [Granite Docling V2](https://huggingface.co/ibm-granite/granite-docling-v2-2b), copies the text layer in seconds per page, using only small layout and table models that it downloads on first use ([B12](#-b12-reading-pdfs-locally-fast-private)).
- Hardest synthesis (multi-source program review, strategy memo, long agent runs): not recommended locally; local models score far lower than the Part A picks ([B13](#-b13-leaderboards-rankings-of-local-models-by-task)).
- Scores come from the public benchmarks in each section below (📅 checked 12/15/26); they change monthly, so test on your own files.

## 🧰 B8. Local model catalog

**How to read the tables**

- **Download** = size of the model file on disk.
- **RAM** = memory needed to run it. The whole file is loaded, plus working memory for your text, so RAM is usually larger than disk (Qwen4-35B-A3B is a 36 GB file and needs a 48 GB GPU or a 64 GB Mac). Macs use unified memory; a GPU with that much memory is fastest.
- **Hardware support and speed:** see the [table above](#-b2-speed-by-hardware).
- **Benchmarks:** ⬆️ higher is better, ⬇️ lower is better. 🏆 marks our pick in a ranking.

Pick the top row that fits your memory. Download = default 4-bit Ollama download. RAM = download size plus room for context, rounded up to a common memory size.

| # | Model | Best for | Released | Download | RAM needed |
|---|---|---|---|---|---|
| 1 | 🏆 [Qwen4-35B-A3B (Alibaba)](https://huggingface.co/Qwen/Qwen4-35B-A3B)<br>[Ollama `qwen4`](https://ollama.com/library/qwen4) | Fast local all-rounder for summaries and drafting, top BenchLM score at this size; text, image, video input | 12/4/26 · Apache 2.0 | **36 GB** | **48 GB**<br>64 GB Mac |
| 1b | 🏆 [Muse Glimmer 1.5 (Meta)](https://research.meta.ai/blog/muse-glimmer-1-5)<br>[Ollama `muse-glimmer-1.5`](https://ollama.com/library/muse-glimmer-1.5) | 24 GB GPU or 32 GB Mac; dense 30B model, **1M-token** context, text/image/video input, best-in-class for its size on coding and agent benchmarks (DeepSWE, Terminal-Bench ahead of Qwen4-35B-A3B) | 12/18/26 · Apache 2.0 | **~19 GB** (INT4/NVFP4) | **24 GB GPU**<br>32 GB Mac (4-bit KV cache) |
| 2 | [Inkling 2 Mini (Thinking Machines)](https://huggingface.co/thinkingmachines/Inkling-2-Mini)<br>[Ollama `inkling-2-mini`](https://ollama.com/library/inkling-2-mini) | 32 GB Mac or one 24 GB GPU; 26.4B mixture-of-experts, about 3.4B active, so it is fast | 11/20/26 · Apache 2.0 | **19 GB** | **32 GB**<br>24 GB GPU |
| 3 | [Ternary Bonsai 2 27B (Prism ML)](https://prismml.com/news/bonsai-2-27b)<br>[Ollama `bonsai-2:27b`](https://ollama.com/library/bonsai-2) | 16 GB laptop; 27B model squeezed to about 2.5 bits per weight on disk; text and image input | 9/17/26 · Apache 2.0 | **8.3 GB** | **16 GB**<br>12 GB GPU |
| 4 | [LFM2.5-8B-A1B (Liquid AI)](https://huggingface.co/LiquidAI/LFM2.5-8B-A1B)<br>`ollama pull lfm2.5:8b` | 8 GB GPU; mixture-of-experts with 1.5B active, so it is fast; text only | 5/28/26 · LFM Open License (commercial use with limits) | **5.2 GB** | **8 GB**<br>16 GB Mac |
| 5 | [Qwen3.8-27B (Alibaba)](https://huggingface.co/Qwen/Qwen3.8-27B)<br>[Ollama `qwen3.8:27b`](https://ollama.com/library/qwen3.8) | 24 to 32 GB tier agentic work; dense vision-language model with dedicated tool-call parsers for reliable function calling and JSON; text, image, video input | 8/14/26 · Apache 2.0 | **18 GB** | **24 GB**<br>32 GB Mac |
| 6 | [GLM-4.7-Flash (Z.ai)](https://huggingface.co/zai-org/GLM-4.7-Flash)<br>[Ollama `glm-4.7-flash`](https://ollama.com/library/glm-4.7-flash) | 24 GB tier; 30B-class model for lightweight agent and tool-calling deployments; MIT license | 1/19/26 · MIT | **19 GB** | **24 GB** |
| 7 | [Gemma 4 12B (Google)](https://huggingface.co/google/gemma-4-12B-it) | 12 to 16 GB tier; reads meeting audio, slides, and screenshots natively (no separate transcription step), plus tool calling | 6/3/26 · Apache 2.0 | **6.7 GB** | **12 GB**<br>16 GB Mac |
| 8 | [Gemma 4 E4B (Google)](https://huggingface.co/google/gemma-4-E4B) | Smallest laptop pick with text, image, and audio input in one model, full 128K context | 4/2/26 · Apache 2.0 | **4.5 GB** | **8 GB** |
| 9 | [Nemotron 3.5 Super VL (NVIDIA)](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16)<br>[GGUF build](https://huggingface.co/unsloth/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-GGUF) | Workstation only; reads text, images, PDFs, and short video in one 1M-token pass, for whole-project or whole-quarter archives | 10/15/26 · OpenMDW-1.1 | **86.9 GB** | **128 GB**<br>64 GB at 1-bit |
| 10 | [Nemotron 3.5 Decision 8B (NVIDIA)](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) | Not drafting: routes and classifies (tool-call yes/no, ticket triage, document decisions); scores **66** on the Artificial Analysis Decision Index v2.1, 128K context | 12/15/26 · OpenMDW 1.1 | **7.1 GB** (NVFP4) | **16 GB**<br>Blackwell GPU; BF16 build needs Ampere+ |
| 11 | [Mistral 5 Nano (Mistral AI, with NVIDIA)](https://mistral.ai/news/mistral-5/)<br>[Hugging Face](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | Single-datacenter-GPU tier, not a consumer card: 95B mixture-of-experts, 7B active; highest refusal rate in the industry on malicious and cyber-defense tasks per Mistral's own testing, so test it first if your reviews discuss attacks or defenses; preview, agentic coding and knowledge-work focus | 12/17/26 · Mistral Ecosystem Open-Weight 5 (modified MIT, free below $1B revenue) | **~63 GB** (MXFP4) | **80 GB+**<br>1x NVIDIA H100/H200 |

- Builds for each chip: [Mac](#-b3-mac-apple-silicon) · [AMD](#-b4-amd-ryzen-ai-max-radeon) · [NVIDIA](#-b5-nvidia-geforce-rtx-dgx-spark).
- When to use local: confidential transcripts or documents, offline work, zero per-token cost. Expect much lower quality than frontier cloud models on complex synthesis.
- Tip: Ollama tags ending in `cloud` run on Ollama's servers, not locally.

**🏟️ Ranking by memory size** ([BenchLM best Ollama models](https://benchlm.ai/best/ollama-models), ⬆️ higher is better) · 📅 checked 12/15/26

| Memory you have | Top local models (BenchLM score) |
|---|---|
| 48 GB GPU or 64 GB Mac | 🏆 Qwen4-35B-A3B 57.7 · Nemotron 3.5 Bolt 43.2 · Qwen3.6-35B-A3B 37.7 |
| 24 GB GPU or 32 GB Mac | 🏆 Inkling 2 Mini 56 · Qwen3.8-27B 53.6 · Muse Glimmer 1.0 45.2 (not yet rescored for 1.5, see below) |
| 12 GB GPU or 16 GB Mac | 🏆 Ternary Bonsai 2 27B 45.7 · Phi-4 42.2 · Gemma 4 12B 27.3 |
| 8 GB GPU | 🏆 LFM2.5-8B-A1B 35.8 · Ornith-1.5-9B 35.5 · Gemma 4 E2B 33.9 · Gemma 4 E4B 33.8 |

**Other public scores for our picks**

| Model | [Artificial Analysis](https://artificialanalysis.ai/models/open-source) ⬆️ | [LMArena Text](https://lmarena.ai/leaderboard/text) ⬆️ |
|---|---|---|
| 🏆 Muse Glimmer 1.5 | **31.0** ([modelgrep](https://modelgrep.com/best-models-for/ollama), top of its best-for-Ollama list, 📅 12/19/26), up from 6 for the first Muse Glimmer 4 months earlier | Not yet listed |
| Qwen4-35B-A3B | 24.7 (highest-scoring model that fits 64 GB, now second to Muse Glimmer 1.5 at 24 GB) | Not yet listed |
| Inkling 2 Mini | 20.1 | 1,367 (#210) |
| Ternary Bonsai 2 27B, LFM2.5-8B-A1B | Not yet scored | Not yet listed |

- Muse Glimmer 1.5 ([Meta's launch post](https://research.meta.ai/blog/muse-glimmer-1-5) · 📅 12/18/26) fits a single 24 GB consumer GPU or a 32 GB Mac at 4-bit, yet outscores the 48 GB-tier Qwen4-35B-A3B on the Artificial Analysis Intelligence Index; being dense rather than mixture-of-experts, expect lower tokens/s than Qwen4-35B-A3B's active-3B MoE at a similar parameter count.
- Newer Ternary Bonsai 2.5 27B (11/24/26, [Hugging Face](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)) is not scored yet; run it with `ollama run hf.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF:Q2_0`.
- 📅 Artificial Analysis checked 12/21/26 (Index v5.1); LMArena snapshot 11/22/26. Compare with [A4 to A6](#-a4-anthropic-claude-claude-code): the best cloud models score 54 to 65.

## 🎤 B9. Speech-to-text and subtitles

Download = model weights at 16-bit. RAM = download size plus about 2 GB, rounded up to a common size (rule of thumb); quantized builds need less.

| # | Model | Best for | Released | Download | RAM needed |
|---|---|---|---|---|---|
| 1 | 🏆 [Cohere Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | Subtitles and transcripts; most accurate here in English (short and long recordings); 14 languages incl. Korean; 10 ms word timestamps; no speaker labels (add pyannote, [B10](#-b10-speaker-identification-diarization)) | 12/7/26 · Apache 2.0 · 2B | **4.3 GB** | **8 GB** |
| 1b | Cohere Transcribe 2 Nano | Same, for laptops | 12/7/26 · 450M | **0.9 GB** | **4 GB** |
| 2 | 🏆 [Microsoft VibeVoice-ASR](https://huggingface.co/microsoft/VibeVoice-ASR) | Meetings: up to 60 minutes in one pass with speaker, timestamps, and text; custom hotwords; 50+ languages incl. Korean | 1/21/26 · MIT · 9B | **17 GB** | **24 GB** |
| 3 | [OpenAI Whisper large-v3](https://huggingface.co/openai/whisper-large-v3) | Korean recordings: #1 on the Korean leaderboard below, despite its 2023 release; 99 languages. Runtimes: [whisper.cpp](https://github.com/ggml-org/whisper.cpp), [WhisperX](https://github.com/m-bain/whisperx) (speaker labels, SRT/VTT) | Apache 2.0 · 1.55B | **3.1 GB** | **8 GB** |
| 4 | [Mistral Voxtral Mini 4B Realtime](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) | Live captions only (under 500 ms delay); less accurate than the three above; 13 languages incl. Korean | 2/4/26 · Apache 2.0 | **8.9 GB** | **16 GB** |

**Optimized builds** ([hardware matrix](#-b2-speed-by-hardware))
- Cohere Transcribe 2: Apple [MLX builds](https://huggingface.co/mlx-community/cohere-transcribe-2.0-8bit) (tested on an M5 Pro), the [Vein](https://github.com/AidenGeunGeun/Vein) app (tested on an M5 Pro, 3 to 4 times as fast as mlx-audio; no SRT files), [Core ML](https://huggingface.co/FluidInference/cohere-transcribe-2.0-coreml), [llama.cpp Metal](https://huggingface.co/ggml-org/cohere-transcribe-2.0-GGUF); CPU [transcribe.cpp GGUF](https://huggingface.co/handy-computer/cohere-transcribe-2.0-gguf), [ONNX](https://huggingface.co/onnx-community/cohere-transcribe-2.0-ONNX); AMD GPU through the [GGUF build](https://huggingface.co/ggml-org/cohere-transcribe-2.0-GGUF) on llama.cpp Vulkan (tested); NVIDIA vLLM and transformers.
- VibeVoice-ASR: NVIDIA transformers; Apple mlx-audio (tested); CPU too slow to use (under 0.11x real time on an AMD Ryzen AI Max+ 395).
- Whisper large-v3: Apple [MLX build](https://huggingface.co/mlx-community/whisper-large-v3-mlx), whisper.cpp (Metal, Core ML); AMD whisper.cpp (Vulkan tested, ROCm), vLLM ROCm; NVIDIA whisper.cpp, vLLM.
- Voxtral Mini 4B Realtime: Apple MLX (4-bit and 16-bit, tested); NVIDIA vLLM. No AMD build: officially vLLM only, and llama.cpp does not support it yet.

**Subtitle apps (no coding)**

| App | Platforms | Notes |
|---|---|---|
| [Subtitle Edit](https://subtitleedit.github.io/subtitleedit/features/speech-to-text.html) · 📄 Living doc | Windows, macOS, Linux | Free; Whisper, Cohere, and more |
| [MacWhisper](https://goodsnooze.gumroad.com/l/macwhisper) · 📄 Living doc | Mac | Whisper and other models; speaker recognition built in |
| [Buzz](https://github.com/chidiwilliams/buzz) · 📄 Living doc | Windows, macOS, Linux | Free, open source; speaker identification; exports TXT, SRT, VTT |

**🏟️ English: [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)** (Hugging Face, independent; average word error rate, ⬇️ lower is better) · 📅 checked 12/15/26

| Model | WER ⬇️ | Overall rank |
|---|---|---|
| 🏆 Cohere Transcribe 2 | 4.97% | #5 (best open model; #1 is yoob-asr-pro-v1, 4.47%) |
| ishiki-asr-1.0 | 5.02% | Next open model |
| 🏆 Cohere Transcribe 2 Nano | 5.77% | #21 |
| Whisper large-v3 | 8.24% | #67 |
| 🏆 VibeVoice-ASR | 9.54% | #77 |
| Voxtral Mini 4B Realtime | 9.72% | #78 |

- Long-form track (earnings calls, long conversations): Cohere Transcribe 2 9.0% (#3); Whisper large-v3 13.1% (#18).

**🏟️ Korean: [OpenKoASR](https://gt-kim.github.io/open-korean-automatic-speech-recognition/)** (independent; character error rate, ⬇️ lower is better) · 📅 checked 12/15/26

| Rank | Model | CER ⬇️ |
|---|---|---|
| 1 | 🏆 Whisper large-v3 | 15.03% |
| 2 | Whisper large-v3 turbo | 15.84% |
| 3 | Qwen3-ASR 1.7B | 16.81% |
| 4 | Qwen3-ASR 0.6B | 19.77% |
| 5 | Whisper medium | 23.39% |

- Cohere Transcribe 2, VibeVoice-ASR, and Voxtral are not yet tested there; test on your own recordings.

## 👥 B10. Speaker identification (diarization)

Most speech models write words, not speakers.

| # | Model | Best for | Requirements | RAM needed |
|---|---|---|---|---|
| 1 | 🏆 VibeVoice-ASR ([B9](#-b9-speech-to-text-and-subtitles)) | Speakers, timestamps, and text in one pass for up to 60 minutes | 24 GB GPU or 32 GB Mac | **24 GB** |
| 2 | 🏆 [pyannote community-1](https://huggingface.co/pyannote/speaker-diarization-community-1) · 📄 Living doc | Add speaker labels to Cohere or Whisper output; the standard open pipeline (used by WhisperX); no speaker cap | CC-BY-4.0 · free Hugging Face token and accepting the model terms · runs on CPU | **4 GB** |

- Hardware ([matrix](#-b2-speed-by-hardware)): pyannote runs on NVIDIA (CUDA) and on CPU; on a Mac it uses the CPU by default, with a community MLX port of the segmentation step only.
- Tip: for minutes, map "Speaker 0/1/2" to names once at the start, then let the LLM write the minutes with names.

The picture shows the two ways from a meeting recording to minutes that carry names.

```mermaid
flowchart TD
    A["Meeting recording"] --> Q{"Which speech model?"}
    Q -->|"VibeVoice-ASR"| V["Speakers and text<br/>in one pass<br/>(up to 60 minutes)"]
    Q -->|"Cohere or Whisper"| T["Transcript"]
    T --> P["Add speaker labels<br/>with pyannote"]
    V --> N["Match Speaker 0, 1, 2<br/>to real names once"]
    P --> N
    N --> M["LLM writes the minutes<br/>with names"]
```

**🏟️ Diarization error rate** ([pyannote community-1 model card](https://huggingface.co/pyannote/speaker-diarization-community-1), published scores on public datasets, ⬇️ lower is better) · 📅 checked 12/15/26

| Dataset | 🏆 community-1 (free) | precision-2 (paid API) | 3.1 (previous free) |
|---|---|---|---|
| AMI meetings, headset mics | 17.0% | 12.9% | 18.8% |
| DIHARD 3 | 20.2% | 14.7% | 21.4% |
| VoxConverse | 11.2% | 8.5% | 11.2% |

- VibeVoice-ASR has no published speaker-error score.

## 📝 B11. Meeting notes and minutes

| Tool | What it does |
|---|---|
| [Recap in Microsoft Teams](https://support.microsoft.com/en-us/teams/meetings/recap-in-microsoft-teams) · 📄 Living doc | Intelligent recap with Teams Premium or a Microsoft 365 Copilot license; summaries, follow-up tasks. Since late October 2026, an AI recap can be generated without keeping a transcript or recording, for compliance policies that limit retention |
| [Google Meet: Take notes for me](https://support.google.com/meet/answer/14754931) · 📄 Living doc | Gemini writes notes into a Google Doc |
| [Zoom: Meeting summary with AI](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0058013) · 📄 Living doc | Built into Zoom Workplace; templates for stand-up, one-on-one, and project-update notes; a separate Zoom AI participant can join Teams and Meet calls too |
| [Meetily](https://github.com/Zackriya-Solutions/meetily) · 📄 Living doc | Open-source (MIT) note taker: native packaged apps for Windows and macOS (Apple Silicon), Linux via a one-line install script; on-device Whisper or NVIDIA Parakeet, summaries via local Ollama models (RAM: [B8](#-b8-local-model-catalog) and [B9](#-b9-speech-to-text-and-subtitles)) |

- Always tell participants when AI notes are on; check your company policy before sending transcripts to any cloud model.
- No standard public benchmark scores meeting-recap quality yet; the transcription step is covered in [B9](#-b9-speech-to-text-and-subtitles).

## 📄 B12. Reading PDFs locally (fast, private)

Download = model file size. RAM = download size plus about 2 GB working room, rounded up to a common size (rule of thumb).

| # | Model or tool | Best for | Released | Download | RAM needed |
|---|---|---|---|---|---|
| 1 | 🏆 [PaddleOCR-VL-1.8 (Baidu)](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) | Scans, photos, complex tables; #1 on the independent OmniDocBench leaderboard | 12/3/26 · Apache 2.0 · 0.9B | **1.9 GB** | **4 GB** |
| 2 | [Granite Docling V2 (IBM)](https://huggingface.co/ibm-granite/granite-docling-v2-2b), run inside [Docling](https://github.com/docling-project/docling) | IBM's newest document model; one tool for scans, digital PDFs and Office files (DOCX, PPTX, XLSX). Scans: `docling --pipeline vlm --vlm-model granite_docling_v2_2b file.pdf`. Digital PDFs: plain `docling file.pdf` copies the text layer in seconds per page. 500M version for small machines | 11/30/26 · Apache 2.0 · 2B | **5.4 GB** | **8 GB** |
| 3 | Qwen4 or Bonsai 2 vision via Ollama ([B8](#-b8-local-model-catalog)), or Gemini 4 / Claude | Questions about a PDF or slide, not just extraction | | | |

**Optimized builds** ([hardware matrix](#-b2-speed-by-hardware))
- PaddleOCR-VL-1.8: NVIDIA official vLLM Docker image; AMD GPU: the [official GGUF](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8-GGUF) runs the reading step on llama.cpp Vulkan; Apple [community MLX 6-bit](https://huggingface.co/mlx-community/PaddleOCR-VL-1.8-6bit); CPU paddleocr (minutes per page).
- Granite Docling V2: Apple [official MLX build](https://huggingface.co/ibm-granite/granite-docling-v2-2b-mlx); NVIDIA transformers (CUDA); CPU transformers (minutes per page); Docling itself also uses NVIDIA CUDA, Apple MLX and Intel XPU, not AMD GPUs.

**🏟️ [OmniDocBench v1.6 leaderboard](https://github.com/opendatalab/OmniDocBench)** (OpenDataLab, independent; Overall score, ⬆️ higher is better) · 📅 checked 12/14/26

| Model | Overall ⬆️ | Source |
|---|---|---|
| 🏆 PaddleOCR-VL-1.8 | 97.43 (#1 of 43, added 12/7/26) | Independent leaderboard |
| Granite Docling V2 2B | 95.6 | IBM's own table on the [model card](https://huggingface.co/ibm-granite/granite-docling-v2-2b) (same table shows MinerU at 97.2); not yet on the leaderboard |

**🧪 Our test: 60 scanned pages from [OmniDocBench](https://github.com/opendatalab/OmniDocBench)** (text and reading order scored with the official OmniDocBench scorer, tables with TEDS) · 📅 12/13/26

| Model | Text error ⬇️ | Reading-order error ⬇️ | Table accuracy ⬆️ |
|---|---|---|---|
| 🏆 PaddleOCR-VL-1.8 | **0.035** | **0.131** | **94.4%** |
| Granite Docling V2 2B | 0.047 | 0.149 | 84.9% |

- PaddleOCR-VL-1.8 wins every measure, matching the leaderboard; Granite Docling V2 is close on text but weaker on tables.
- 60 English pages across 7 document types (books, textbooks, exam papers, magazines, newspapers, scientific papers, slides), 24 of them with tables, 30 tables in all; full-precision models; formulas not scored.

**Our own test** (PaddleOCR-VL-1.8 vs. Docling vs. Granite Docling V2 2B, run ourselves, not copied from a vendor) · 📅 12/13/26
- Pages: a 60-page stratified sample of the public [OmniDocBench dataset](https://huggingface.co/datasets/opendatalab/OmniDocBench) (Hugging Face; [paper](https://arxiv.org/abs/2412.07626), [eval code](https://github.com/opendatalab/OmniDocBench)), covering books, textbooks, exam papers, magazines, newspapers, scientific papers, and slides.
- Method: the same 60 page images fed to all three tools, CPU only (no GPU on this machine), scored against OmniDocBench's own ground truth with its official evaluator for text and reading order (Edit_dist, lower is better); table structure used our own TEDS scorer, because the official table metric only parses HTML or LaTeX tables and all three tools here output Markdown tables.

| System | Text (Edit_dist ⬇️) | Reading order (Edit_dist ⬇️) | Tables (TEDS ⬆️) | Sec/page, CPU |
|---|---|---|---|---|
| 🏆 PaddleOCR-VL-1.8 | 0.035 | 0.131 | 0.944 | 958 |
| Granite Docling V2 2B | 0.047 | 0.149 | 0.849 | 366 |
| Docling (default pipeline, OCR on) | 0.130 | 0.350 | 0.788 | 11 |

- **Verdict: no, Docling is not better than PaddleOCR-VL-1.8 for scans.** On these scanned and photographed pages PaddleOCR-VL-1.8 is the most accurate of the three on every metric, matching the independent leaderboard above; Granite Docling V2 is second. Docling scores lowest here because on a scanned or photographed page it has to run its own OCR step instead of copying a text layer, which is its actual strength. It is still the fastest by far: 11 seconds per page against 958 for PaddleOCR-VL-1.8. For born-digital PDFs, DOCX, PPTX, and XLSX with a real text layer, Docling skips OCR entirely and both its speed and its accuracy improve; that case is not covered by this test.
- Caveats: CPU only on this machine, so sec/page would shrink for all three on a GPU and could reorder the speed ranking; 60 of OmniDocBench's 1,651 pages, not the full set; the table score is our own TEDS scorer, not the benchmark's official one (see method above).

## 📊 B13. Leaderboards: rankings of local models by task

Public sites that rank open-weight (local) models by task. Check them before you pick or replace a model.

| Task | Leaderboard | What it ranks | Updated |
|---|---|---|---|
| Overall | [Artificial Analysis, open-weights models](https://artificialanalysis.ai/models/open-source) | Intelligence Index restricted to open-weight models; also a Coding Agent Index | 📄 Living doc |
| Overall | [LMArena Text, open-license filter](https://arena.ai/leaderboard/chat/text?license=open-source) | People vote between two anonymous answers (Elo) | 📄 Living doc |
| Your hardware | [BenchLM: best Ollama models](https://benchlm.ai/best/ollama-models) | Ollama models by memory tier, with pull commands and download sizes | 📅 12/13/26 |
| Your hardware | [BenchLM: LLM VRAM calculator](https://benchlm.ai/tools/llm-vram-calculator) | Minimum memory from parameter count and quantization | 📄 Living doc |
| Your hardware | [modelgrep: best models for Ollama](https://modelgrep.com/best-models-for/ollama) | Artificial Analysis scores for open models that fit a 64 GB machine at 4-bit | 📅 12/19/26 |
| Your hardware | [LLM Explorer](https://llm-explorer.com/) | 70,000+ open models with "fits in 4 GB / 8 GB", quantization, context, and license filters | 📄 Living doc |
| Your hardware | [Ollama library](https://ollama.com/search) | Filter by download size, sort by newest; popularity, not quality | 📄 Living doc |
| Writing | [EQ-Bench Longform Creative Writing](https://eqbench.com/creative_writing_longform.html) | Planned multi-chapter writing judged by an LLM; open and closed models | 📅 12/8/26 |
| Writing | [EQ-Bench Creative Writing v3](https://eqbench.com/creative_writing.html) | Shorter pieces, same site | 📄 Living doc |
| Long context | [Fiction.LiveBench (Epoch AI view)](https://epoch.ai/benchmarks/fictionlivebench) | Comprehension quizzes over long stories at growing lengths | 📄 Living doc |
| Long context | [RULER (llm-stats)](https://llm-stats.com/benchmarks/ruler) | Synthetic long-context retrieval tasks | 📄 Living doc |
| Coding | [SWE-bench](https://www.swebench.com/) | Real GitHub issues, execution-verified; open-weights filter | 📄 Living doc |
| Coding | [LiveBench](https://livebench.ai/) | Contamination-resistant tasks, coding category (v2.0 since 11/6/26) | 📄 Living doc |
| Tool use and agents | [Berkeley Function Calling Leaderboard (BFCL) V4](https://gorilla.cs.berkeley.edu/leaderboard.html) | Tool calling, web search, and memory tasks | 📅 4/12/26 |
| Vision | [LMArena Vision](https://huggingface.co/spaces/lmarena-ai/arena-leaderboard) | Human votes on image questions; open-license filter | 📄 Living doc |
| Vision | [OpenCompass multimodal leaderboard](https://rank.opencompass.org.cn/leaderboard-multimodal) | Average of 8 vision benchmarks including OCRBench; license tagged per row | 📅 9/3/26 |
| OCR and PDF parsing | [OmniDocBench](https://github.com/opendatalab/OmniDocBench) | End-to-end document parsing (text, tables, formulas, reading order) | 📅 12/7/26 |
| Speech-to-text | [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) | Word error rate and speed; English, multilingual, long-form | 📅 12/12/26 |
| Speech-to-text | [OpenKoASR](https://gt-kim.github.io/open-korean-automatic-speech-recognition/) | Korean speech, character error rate and latency | 📄 Living doc |
| Speaker identification | [pyannoteAI benchmark](https://www.pyannote.ai/benchmark) | Diarization error rate across open and commercial systems (run by a vendor; read its own numbers with care) | 📄 Living doc |
| Korean language | [BenchLM Korean LLM leaderboard](https://benchlm.ai/leaderboards/korean-llm) | KMMLU, KMMLU-Pro, CLIcK; mixes open and proprietary models, so check each license | 📅 12/13/26 |
| Embeddings (search your documents) | [MTEB leaderboard](https://huggingface.co/spaces/mteb/leaderboard) | Retrieval and embedding tasks, filterable to open-weight models | 📄 Living doc |

## 🔀 Part C. Hybrid: cloud and local together

Running cloud and local together, instead of picking one, is a practical pattern: local handles anything sensitive or high-volume, and the cloud gets only non-sensitive material: a condensed summary, a redacted excerpt, or a small public input that needs hard reasoning.

```mermaid
flowchart TD
    A[Meeting audio, internal docs, many tickets] --> R{Router: sensitivity,<br>size, difficulty}
    R -- "sensitive or high-volume" --> L[Local model: transcribe,<br>redact, summarize, classify]
    R -- "small, public, hard reasoning" --> C[Cloud frontier model: reasoning,<br>planning, exec draft]
    L -- "condensed, non-sensitive summary" --> C
    L -- "routine output, no cloud needed" --> O[Result back to the user]
    C --> O
```

| PM task | Hybrid split (local step -> cloud step) |
|---|---|
| Meeting notes | VibeVoice-ASR or Cohere Transcribe 2 + pyannote transcribes and labels speakers locally -> Claude Sonnet 5.6 drafts the minutes and action items |
| Weekly status report | Qwen4-35B-A3B pulls and summarizes raw Jira, Confluence, and email text locally -> Claude Opus 5.6 synthesizes the condensed summaries into the final report |
| RFP or contract review | PaddleOCR-VL-1.8 or Granite Docling V2 extracts and redacts the document locally -> Gemini 4 Neon reasons over the redacted text for risk and compliance flags |
| Ticket triage | Inkling 2 Mini classifies and tags high-volume tickets locally -> only escalated, ambiguous tickets go to GPT-6.2 Sol for a human-ready write-up |
| Risk and RAID review | A local model drafts a first-pass risk list from private project files -> Claude Fable 5.2 stress-tests and prioritizes it against program goals |
| Exec summary | A local model condenses long internal threads into bullet facts -> Claude Sonnet 5.6 or Gemini 4 Neon writes the polished exec-ready version |
| Jira, Confluence, GitHub automation | A local model pre-filters and classifies issues or pages locally -> Claude Opus 5.6 (Claude Code) executes the agentic edits and PRs |

| Tool | What it does |
|---|---|
| [LiteLLM](https://docs.litellm.ai/) · 📄 Living doc | Open-source proxy and gateway that fronts both local (Ollama, vLLM) and cloud model APIs behind one OpenAI-compatible endpoint, with routing and fallback rules |
| [OpenRouter](https://openrouter.ai/) · 📄 Living doc | Hosted router across many cloud providers; can sit behind LiteLLM as a cloud fallback tier when one provider is down or unavailable |
| [Ollama Cloud](https://docs.ollama.com/cloud) · 📄 Living doc | Same `ollama run` workflow for local models, with an opt-in cloud tier for larger models when local hardware is not enough |
| [LM Studio](https://lmstudio.ai/) · 📄 Living doc | Local model server with an OpenAI-compatible endpoint; point Claude Code, Codex, or any cloud-style client at it for local-first calls |
| [A LiteLLM gateway for the homelab: one endpoint, many models, hard cost caps](https://blog.zolty.systems/posts/2026-06-12-litellm-gateway-homelab/) (zolty.systems) · 📅 6/12/26 | Worked hybrid setup: local Ollama models for bulk classification, frontier models via OpenRouter for real reasoning, one OpenAI-compatible endpoint<br>Per-key budgets and daily spend alerts cap runaway cost; about **50 ms** gateway overhead |

⬅ [07 Companies](07-how-tech-companies-use-ai.md) · [Back to index](README.md) · [09 Learn](09-learn-videos-and-courses.md) ➡
