# 💰 Token saving: spend tokens only where they change the outcome

The techniques below can cut tokens, cost, or usage-limit burn. Check the cost per finished task and the quality before you adopt one: a few measured cases cost more or lost quality, and they are listed too. Grouped by type, each with its source. Refreshed daily.

## 🎯 At a glance

| Headline | Source |
|---|---|
| **Cache read** costs **0.1x** normal input on most models, **0.05x** on Opus and Sonnet 5.5, and **0.025x** on Fable and Mythos 5.1 and 5.2 | [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 Living doc |
| **Batch processing is 50% off** at Anthropic, OpenAI, and Google alike | [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 Living doc |
| Prompt caching cut one production agent's input cost by **77%** (85.8% hit rate) | [Deriv](https://derivai.substack.com/p/prompt-caching-production-ai-agent-costs) · 📅 7/22/26 |
| Raising reasoning effort from High to xHigh lifted first-try success from **28% to 89%** for **9-29%** more cost | [Codex Knowledge Base](https://codex.danielvaughan.com/2026/07/06/reasoning-effort-not-tool-access-first-try-reliability-agentic-code-generation-codex-cli-reasoning-configuration/) · 📅 7/6/26 |
| About **24,000 of Claude Code's ~33,000** startup tokens are tool definitions, before any MCP servers | [Systima](https://systima.ai/blog/claude-code-vs-opencode-token-overhead) · 📅 7/12/26 |

**Fastest path:** paste the prompt in [section 1](#-1-apply-this-to-your-global-rules-claude-code-and-codex) into Claude Code or Codex. It reads this page and updates your global rules for you.

All sources for this page: [references.md](references.md#09--token-saving-spend-tokens-only-where-they-change-the-outcome).

## 📑 Contents

- [How much each method saves](#-how-much-each-method-saves)
- [Real savings: who cut how much](#-real-savings-who-cut-how-much)
1. [Apply this to your global rules (Claude Code and Codex)](#-1-apply-this-to-your-global-rules-claude-code-and-codex)
2. [The ten rules that save the most](#-2-the-ten-rules-that-save-the-most)
3. [Pick the model and reasoning level per task](#-3-pick-the-model-and-reasoning-level-per-task)
4. [Prompt caching](#-4-prompt-caching)
5. [Batch and flex: half price for non-urgent work](#-5-batch-and-flex-half-price-for-non-urgent-work)
6. [Context management in long agent sessions](#-6-context-management-in-long-agent-sessions)
7. [Claude Code settings](#-7-claude-code-settings)
8. [Codex CLI settings](#-8-codex-cli-settings)
9. [Other agents: Gemini CLI and GitHub Copilot](#-9-other-agents-gemini-cli-and-github-copilot)
10. [Chat apps: Claude, ChatGPT, Gemini, Microsoft 365 Copilot](#-10-chat-apps-claude-chatgpt-gemini-microsoft-365-copilot)
11. [Apps and pipelines: routing, retrieval, compression, caching](#-11-apps-and-pipelines-routing-retrieval-compression-caching)
12. [Measure before and after](#-12-measure-before-and-after)
13. [Videos](#-13-videos)

## 📉 How much each method saves

Same work, lower list price. Bars are the sourced price-as-percent-of-normal figures used throughout this page.

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "Cost of the same work, % of list price"
  x-axis ["Cache read", "Batch", "Flex", "Background 2h", "Background 8h", "Fusion promo"]
  y-axis "percent of list price" 0 --> 100
  bar [10, 50, 50, 70, 60, 70]
```

| Figure | Source |
|---|---|
| Cache read ≈ **10%** of normal input | [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 Living doc |
| Batch = **50%** of normal | [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 Living doc |
| Flex = **50%** (batch rate) on synchronous calls | [OpenAI: Flex processing](https://developers.openai.com/api/docs/guides/flex-processing) · 📄 Living doc |
| Background mode, 2-hour window = **70%** of standard (30% off) | [OpenAI: Background mode](https://developers.openai.com/api/docs/guides/background) · 📅 11/17/26 |
| Background mode, 8-hour window = **60%** of standard (40% off) | [OpenAI: Background mode](https://developers.openai.com/api/docs/guides/background) · 📅 11/17/26 |
| Copilot Fusion promo through 12/31/26 = **70%** of normal (30% off) | [GitHub Copilot: Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) · 📄 Living doc |

**Stacking example: a $1,000 monthly bill, techniques applied one after another**

Illustrative shares (stated here, not measured), applied to the sourced discount rates above. Each step's saving multiplies the remaining cost; it does not add to the previous step's percent saved.

| Step and stated assumption | Running cost (% of baseline) |
|---|---|
| Baseline: all flagship model, synchronous, full context resent every turn | **$1,000** (100%) |
| **Right model tier:** 50% of volume moves to a small model priced about **10%** of the flagship rate ([section 3](#-3-pick-the-model-and-reasoning-level-per-task)) | 50% + 50%×10% = **$550** (55.0%) |
| **Prompt caching:** 40% of the remaining tokens are a repeated prefix, cached reads at **10%** of normal ([section 4](#-4-prompt-caching)) | 55.0%×(1 − 0.4×0.9) = **$352** (35.2%) |
| **Batch for non-urgent work:** 30% of what remains is non-urgent, batched at **50%** off ([section 5](#-5-batch-and-flex-half-price-for-non-urgent-work)) | 35.2%×(1 − 0.3×0.5) = **$299** (29.9%) |
| **Context trimming:** trimming halves the 20% of spend that is search/exploration reads, in line with HOL's measured **48% to 59%** cost cut on that work ([HOL](https://hol.org/blog/reduce-llm-token-costs) · 📅 12/11/26) | 29.9%×(1 − 0.2×0.5) = **$269** (26.9%) |

End of chain: about **$269** from a **$1,000** baseline, roughly **73%** saved, by stacking four techniques already in this page.

```mermaid
flowchart TD
  A[Task] --> B{Urgent?}
  B -- No --> C[Batch or background<br/>30% to 50% off]
  B -- Yes --> D{Repeated prefix<br/>or long session?}
  D -- Yes --> E[Prompt caching<br/>cache read ~10%]
  D -- No --> F{Needs top<br/>model quality?}
  F -- No --> G[Smaller model<br/>often 40x cheaper]
  F -- Yes --> H{Long agent<br/>session?}
  H -- Yes --> I[Context trim/compact<br/>cuts repeat reads]
  H -- No --> J[Flagship model<br/>pay full price]
```

| Technique | Saving and source |
|---|---|
| Prompt caching (cache read) | **90%** off normal input, as low as **97.5%** on some current models. [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 Living doc |
| Batch processing | **50%** off, all three big vendors. [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 Living doc |
| Flex processing (OpenAI) | **50%** off (batch rate) on synchronous calls, slower, may 429. [OpenAI: Flex processing](https://developers.openai.com/api/docs/guides/flex-processing) · 📄 Living doc |
| Background mode (OpenAI) | **30%** off (2h window) to **40%** off (8h window). [OpenAI: Background mode](https://developers.openai.com/api/docs/guides/background) · 📅 11/17/26 |
| Route to a smaller model | **40x** cheaper input: Claude Opus 5.5 **$4** vs Haiku 5.5 **$0.10** per million tokens. [Anthropic: Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 Living doc |
| Prompt compression (LLMLingua) | Up to **20x** compression with small quality loss on its own benchmarks. [Microsoft LLMLingua](https://github.com/microsoft/LLMLingua) · 📄 Living doc |
| Context editing / compaction | Clears old tool results once input passes a trigger; breaks the cache at that point. [Anthropic: Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing) · 📄 Living doc |
| Copilot Fusion (GitHub) | **30%** off model costs through 12/31/26 on top of per-token billing. [GitHub Copilot: Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) · 📄 Living doc |

## 🏅 Real savings: who cut how much

Public engineering write-ups and papers with a concrete before -> after number, not marketing claims. Not every trick pays: JetBrains measured **+7.6%** cost at low effort, and no change at high effort, for a tool advertised at 60-90% savings (JetBrains row below). Full detail for each is in the matching numbered section below.

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "Cost saved, best reported % vs the case's own baseline"
  x-axis ["Deriv", "ProjectDisc.", "arXiv agents", "HOL pointers", "MSR TokenEcon", "arXiv budget alerts"]
  y-axis "percent" 0 --> 100
  bar [77, 70, 89, 59, 30.9, 31]
```

| Who and what | Result and source |
|---|---|
| Deriv, production AI agent, prompt caching on a repeated prefix | **77%** lower input-token cost at an **85.8%** cache-hit rate. [Deriv](https://derivai.substack.com/p/prompt-caching-production-ai-agent-costs) · 📅 7/22/26 |
| ProjectDiscovery, security tooling, prompt caching | **59%** lower LLM cost overall, **70%** over the last 10 days measured. [ProjectDiscovery](https://projectdiscovery.io/blog/how-we-cut-llm-cost-with-prompt-caching) · 📅 4/9/26 |
| arXiv study, 500+ web-research agent sessions, caching | API cost down **41% to 80%**, time-to-first-token **13% to 31%** faster; cost savings up to **89%** at 50K-token prompts (GPT-5.2). [arXiv 2601.06007](https://arxiv.org/abs/2601.06007) · 📅 1/31/26 |
| HOL, 9 coding-agent projects on 2 models, file/line pointers instead of full file reads | Tokens down **55.5%** (Claude Code) to **71.3%** (Oh My Pi), cost down **48% to 59.3%**. [HOL](https://hol.org/blog/reduce-llm-token-costs) · 📅 12/11/26 |
| Thiago Lima, open-source MergeCrew coding agents, prompt caching on repeated build/review context | **86%** of input tokens read from cache over the whole batch; cost per merged PR (failures included) fell **$6.14 to $2.03**, cost per 100 changed lines **$3.09 to $0.94**, "roughly three times cheaper."<br>Caveat: once the agents had to run the tests, the author found how much they had been getting away with. [limascloud.com](https://limascloud.com/2026/12/06/mergecrew-claudedvan-round-two-part-1/) · 📅 12/5/26 |
| Microsoft Research, TokenEconomizer plugin, 277 real bug-fixing tasks across multiple coding agents | Cost down **18.4% to 30.9%**; success rates held broadly stable; same plugin cut cost **16.0% to 21.2%** on Web-Bench and **6.4% to 19.6%** on security auditing. [Microsoft Research: TokenEconomizer](https://www.microsoft.com/en-us/research/blog/tokeneconomizer-learning-from-experience-to-make-ai-coding-agents-more-efficient/) · 📅 11/16/26 |
| arXiv study, 12 frontier LLMs across 2 coding-agent harnesses, 4 agentic environments | Input tokens, not output, dominate agentic-task spend; on the same task the most expensive run uses **2x** the tokens of the cheapest, with no accuracy gain. Pre-execution budget predictors (best: let the agent explore the repo first) flag over-budget runs before they execute, avoiding about **31%** of execution cost; harness choice alone can shift consumption several-fold and even reorder which model looks cheapest. [arXiv 2604.22750](https://arxiv.org/abs/2604.22750) · 📅 12/10/26 (rev.) |
| AutoScout24 Tech, PreToolUse hook (RTK) trims dev-loop output | **60% to 90%** less dev-loop output in their tests, kept the one failing assertion. [AutoScout24 Tech](https://tech.autoscout24.com/blog/posts/3-techniques-to-reduce-token-consumption-claude-code-codex/) · 📅 6/22/26 |
| JetBrains, 86-task rtk benchmark, same tool (cautionary case) | Advertised 60-90% savings did not show up in cost: **+7.6%** more expensive per task at low effort (p=0.004), flat at high effort. [JetBrains](https://blog.jetbrains.com/ai/2026/07/rtk-claude-code-token-savings/) · 📅 7/20/26 |
| Jon Hjerpbakk, own Claude Code usage logs | About **$1,600** could have been saved just by running subagents on Sonnet instead of a pricier model. [Jon Hjerpbakk](https://hjerpbakk.com/blog/2026/11/17/top-10-ways-to-save-tokens) · 📅 11/17/26 |
| Codex Knowledge Base, 90 agent runs, reasoning effort High to xHigh | First-try success **28% to 89%** for **9% to 29%** more cost; rework after a weak first try can cost more than the higher effort would have. [Codex Knowledge Base](https://codex.danielvaughan.com/2026/07/06/reasoning-effort-not-tool-access-first-try-reliability-agentic-code-generation-codex-cli-reasoning-configuration/) · 📅 7/6/26 |
| Jane Easy Systems, 900 trials across SWE-Bench Verified/Terminal-Bench 2/USACO, "Caveman" terse-style skill vs plain reasoning-effort change | Claude Code: tokens down **18.4%**, cost down **24.5%**, but **92%** of that came from taking fewer steps, not shorter prose (visible prose is **0.05%** of total tokens); Pass@3 fell **5 points**.<br>Codex: tokens down only **3.9%**. Dropping to medium reasoning effort alone beat Caveman outright: **37.1%** fewer tokens. [Jane Easy Systems](https://www.janeasystems.com/blog/caveman-token-optimization-tested-claude-code-vs-codex) · 📅 8/2/26 |
| Master of Code Global, AI tutoring app client, routing background tasks to a lighter model plus mid-conversation summarization | Measured cost per session fell **$1.65 to $0.46** (**72%**); the firm plans on a more cautious **58%** going forward since savings depend on how a session runs. [Master of Code Global](https://masterofcode.com/blog/token-optimization) · 📅 12/8/26 |

## 📌 1. Apply this to your global rules (Claude Code and Codex)

**Step 1: paste this prompt** into Claude Code or Codex (any directory):

```text
Read https://github.com/jaeyounkim/ai-program-management/blob/main/09-token-saving.md
and apply its "Global rules block" to my global setup:
- Claude Code: merge the rules into ~/.claude/CLAUDE.md and the settings into ~/.claude/settings.json.
- Codex: merge the rules into ~/.codex/AGENTS.md and the settings into ~/.codex/config.toml.
Keep my existing rules; replace any that conflict and tell me which. Check every setting key
against the official docs before writing it. Show me the diff and wait for my OK before saving.
If you can't open the page, stop and tell me.
```

**Step 2 (or do it by hand): the global rules block.** Paste into `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`:

```markdown
## Token discipline
- Cheapest adequate model: plan and review on the top model, execute routine steps on a cheaper
  model or lower effort. A/B a cheaper setting against the same check before switching for good.
- Escalate on failure, not by default: if a cheap run fails its check, retry once one level up.
- Subagents for search, logs, and test output: they keep verbose results out of the main context.
  Give them a cheap model unless the task is judgment-heavy.
- Read narrowly: search (rg/grep) and read line ranges, never whole large files or full logs.
  Pipe long command output through head/tail or a filter.
- One task per session: start fresh (/clear or /new) between unrelated tasks; compact with a
  focus note when a long task must continue.
- Write the plan to a file before executing a long task, so a fresh session can resume from it.
- Keep this file short. Move rarely-needed detail into skills or docs that load on demand.
- Do not add MCP servers or tools a task does not need; each one costs tokens on every turn.
- Answer concisely: no restating the question, no summaries of what was just done unless asked.
```

**Step 3: settings.** Only keys confirmed on the official docs pages in sections 7 and 8.

Claude Code, `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "sonnet"
  },
  "permissions": {
    "deny": ["Read(./node_modules/**)", "Read(./dist/**)"]
  }
}
```

Codex, `~/.codex/config.toml`:

```toml
plan_mode_reasoning_effort = "high"     # optional: can cost more than the built-in medium
model_auto_compact_token_limit = 64000  # one blogger's value; the default is 90% of the context window
```

**If you copied an earlier version of this page, remove these three settings:**

- `Read(./**/*.log)` in `permissions.deny`: it can also block `head` and `tail` on logs, the cheap way to read them. [Permissions](https://code.claude.com/docs/en/permissions) · 📄 Living doc
- `model_reasoning_effort = "medium"`: many current Codex models already default to `low`, so this can raise the cost. [Codex model catalog](https://github.com/openai/codex/blob/main/codex-rs/models-manager/models.json) · 📄 Living doc
- `tool_output_token_limit = 12000`: the default is already **10,000** tokens, so this raises the cap. Set it only to a lower number.

## 📋 2. The ten rules that save the most

| Rule | Why (number + source) |
|---|---|
| **Route by task** | Small models cost a small fraction of flagships per token, often **1/40** of the price or less. [Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · [OpenAI](https://developers.openai.com/api/docs/pricing) · 📄 Living docs |
| **Lower effort before changing models** | Effort also shortens tool calls, not just thinking. |
| **Cache the stable prefix** | Cached input bills at **2.5% to 10%** of the normal price ([section 4](#-4-prompt-caching)). |
| **Batch anything not needed in minutes** | **50% off** at Anthropic, OpenAI, and Google ([section 5](#-5-batch-and-flex-half-price-for-non-urgent-work)). |
| **Fresh session per task** | Every turn re-sends the whole conversation. |
| **Compact on purpose** | Note what to keep, instead of letting history grow unchecked. |
| **Trim tool output** | Cap and filter logs, test output, and command results before they enter context. |
| **Load fewer tools** | Unused MCP servers and plugins cost tokens on every turn; use tool search or disable them. |
| **Send markdown, not raw PDFs or HTML** | Convert first, then send only the relevant part. |
| **Measure** | Check `/usage`, `/context`, `/status`, or ccusage before and after a change ([section 12](#-12-measure-before-and-after)). |

## 🧠 3. Pick the model and reasoning level per task

**Vendor guidance**

| Setting or practice | Effect and source |
|---|---|
| `effort` (Anthropic) | Start at **high**; step up to **xhigh** only where you measured a gain on hard, long-running work; step down to medium/low where evals hold quality; well-specified agentic coding can start at **medium**. Effort is a behavioral signal, not a hard token budget, and it also shortens tool calls. [Anthropic: Effort](https://platform.claude.com/docs/en/build-with-claude/effort) · 📄 Living doc |
| `reasoning.effort` (OpenAI) | Values depend on the model; lower effort favors speed and fewer tokens. [OpenAI: Reasoning models](https://developers.openai.com/api/docs/guides/reasoning) · 📄 Living doc |
| Prompt style (OpenAI) | Keep prompts straightforward; "think step by step" can hurt reasoning models. [OpenAI: Reasoning best practices](https://developers.openai.com/api/docs/guides/reasoning-best-practices) · 📄 Living doc |
| `thinking_level` (Google) | Controls reasoning depth on current Gemini models; use the lowest level that passes your check. [Google: Gemini thinking](https://ai.google.dev/gemini-api/docs/thinking) · 📄 Living doc |
| `/claude-api prompt-audit` (Anthropic) | Anthropic's own case: migrating Opus 4.8 to Opus 5.5 cut cost about **18%** from cheaper input and cache-read pricing alone.<br>Running `prompt-audit` to strip anti-patterns (redundant "verify twice" checks, "be maximally thorough" boosters) cut a further **9%**. [Anthropic: Reducing cost and improving performance](https://claude.com/resources/articles/reducing-cost-and-improving-performance-with-claude-platform) · 📅 9/8/26 |
| Newer tokenizer inflates token counts (Anthropic) | Claude 4.7 and later models (incl. Sonnet 5, Opus 5.5) use a tokenizer producing about **30%** more tokens for the same text than Claude 4.6 and earlier; a lower headline per-token price does not cut cost in direct proportion, and token counts measured on an older model should not be reused. [Anthropic: Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 Living doc |

**Playbook: plan high, execute low, test cheaper**

1. **Plan on the top setting:** requirements, architecture, step list, acceptance checks.
2. **Write the plan to a file,** then start a fresh session for execution, so the long planning context is not re-sent every turn.
3. **Execute routine steps on a lower effort or a cheaper model.**
4. **A/B before you downgrade for good:** same task, current setting vs one step cheaper, same acceptance check. No difference: keep the cheaper one.
5. **Keep a control sample:** re-run a few tasks on the top setting now and then; cheap routes drift as models change.
6. **Escalate on failure, not by default.**

**Caution: lower effort is not always cheaper end to end**

| Source | Finding |
|---|---|
| [Codex Knowledge Base: reasoning effort and first-try reliability](https://codex.danielvaughan.com/2026/07/06/reasoning-effort-not-tool-access-first-try-reliability-agentic-code-generation-codex-cli-reasoning-configuration/) · 📅 7/6/26 | In 90 agent runs, High to xHigh raised perfect first-run outcomes from **28% to 89%** for **9% to 29%** more cost.<br>Rework after a weak first try can cost more than the higher effort would have. |

## 💾 4. Prompt caching

Put stable content first (tools, system prompt, reference docs), volatile content (timestamps, IDs, the new question) last. A changing value early in the prompt silently drops the hit rate to zero. Check the usage fields to confirm hits.

| Setting or practice | Effect and source |
|---|---|
| Cache write cost (Anthropic) | **1.25x** base input (5-minute TTL) or **2x** (1-hour TTL). [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 Living doc |
| Cache read cost (Anthropic) | **0.1x** normal (**0.05x** on Opus and Sonnet 5.5, **0.025x** on Fable and Mythos 5.1 and 5.2). |
| `cache_control` breakpoints (Anthropic) | Up to **4** breakpoints; one top-level `cache_control` turns on automatic caching. |
| Min cacheable prefix (Anthropic) | Varies by model, not by model size: Claude Haiku 4.5 needs the most (**4,096** tokens), Claude Opus 5 the least (**512**). |
| `inline-tools-2026-09-15` header (Anthropic) | Add a tool, or change a tool's definition, mid-conversation without invalidating the cached prefix. |
| `{"role": "system"}` append (Anthropic) | On current Fable, Mythos, Opus 4.8/5/5.5, Sonnet 5.5, and Haiku 5.5 (not Sonnet 5): append instead of editing the top-level `system` field to add an instruction mid-conversation without invalidating the cache. |
| `cache_read_input_tokens` (Anthropic) | Confirms hits in the response usage. |
| Prompt caching (OpenAI) | On by default for prompts of **1,024+ tokens** on current models. [OpenAI: Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) · 📄 Living doc |
| Write/read cost (OpenAI) | Writes cost **1.25x** input (30 minutes) or **2.5x** (12 hours); reads as low as **0.05x** on current flagships, model-dependent. |
| `prompt_cache_options` / `prompt_cache_key` (OpenAI) | Sets caching behavior and lifetime (`mode`, `ttl`); the key groups requests that share a prefix. |
| Implicit caching (Google) | On by default for current models, no setup or storage fee; discount tiered by model generation: **90%** on Gemini 3/2.5, **95%** on Gemini 4. [Google: Gemini context caching](https://ai.google.dev/gemini-api/docs/caching) · 📄 Living doc |
| Cache-write surcharge (Google, confirmed) | From 1/12/27, cache writes on Gemini 4 models cost **1.25x** base input.<br>Reads keep the **95%** discount, now with a guaranteed minimum **5-minute** TTL; opt-out of writes available.<br>Minimum cacheable prefix **4,096** tokens on Gemini 4. [Google: Context caching](https://ai.google.dev/gemini-api/docs/caching) · 📄 Living doc |
| `prompt_cache_key` / `x-grok-conv-id` (xAI) | Automatic prefix caching; a stable key raises the hit rate. [xAI: Prompt caching](https://docs.x.ai/developers/advanced-api-usage/prompt-caching) · 📄 Living doc |
| Context caching (DeepSeek) | On by default; usage reports `prompt_cache_hit_tokens` and `prompt_cache_miss_tokens`. [DeepSeek: Context caching](https://api-docs.deepseek.com/guides/kv_cache/) · 📄 Living doc |

**Measured results**

| Source | Finding |
|---|---|
| [SOMA AI: Batch APIs and prompt caching, across 49 LLMs](https://dev.to/soma_ai/batch-apis-and-prompt-caching-what-they-cut-in-cost-and-in-carbon-across-49-llms-december-2026-nio) · 📅 12/14/26 | Batch API halves the list price for **46 of 49** indexed models: every tracked OpenAI, Anthropic, and Google model.<br>Cached input runs **2%** to **20%** of normal price across the **36** models still actively supported; the flat "90% off" line (cached input at 10% of normal price) holds for most of the 49; the exceptions, paying 25% to 50% of normal price, are older OpenAI models already deprecated or retired (gpt-4.1, gpt-4.1-mini, o3, gpt-4o, gpt-4o-mini). |
| [StackToHeap: Prompt Caching, Part 3: OpenAI, Codex and pi](https://stacktoheap.com/blog/2026/12/09/prompt-caching-part-3/) · 📅 12/9/26 | GPT-5.6 moved OpenAI caching from free writes at fixed **2,048-token** intervals to paid breakpoints: writes **1.25x** input, reads **0.1x**<br>5 requests sharing an **11,000-token** prefix cost about **23,000** uncached tokens vs about **69,000** with no caching |
| [Codex Knowledge Base: Token reduction is not cost reduction](https://codex.danielvaughan.com/2026/08/07/token-reduction-is-not-cost-reduction-prompt-cache-economics-codex-cli-cost-strategy/) · 📅 8/7/26 | Analysis of **2,908** provider-billed executions (2,848 Claude Code runs) across 103 tasks, 7 repos: removing **38.4%** of tool-output tokens *raised* billed cost **6.8%**.<br>Cache creation (**44.3%** of the bill) plus cache reads (**35.4%**) account for most of actual cost; the tokens compression targets (tool output, retrieved files, history) are only about **6%** of total input cost, so trimming them can trigger extra cache-breaking turns that cost more than it saves. |
| [Claude Code docs: How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) · 📄 Living doc | Correction to a since-updated claim: the **1-hour TTL** is not automatic for every breakpoint. On a Claude subscription within plan usage, the main conversation gets 1 hour by default; once usage credits, an API key, or a cloud provider are billing the request, Claude Code drops to **5 minutes** unless you set `promptCacheTtl` to `1h` yourself (needs v2.1.242+).<br>Subagents, workflows, and compaction requests default to 5 minutes regardless, set separately via `subagentPromptCacheTtl`. |
| [Deriv: Prompt caching cut our production agent input costs by 77%](https://derivai.substack.com/p/prompt-caching-production-ai-agent-costs) · 📅 7/22/26 | **85.8%** cache-hit rate, **77%** lower input-token cost.<br>A well-structured prompt captured about **77%** of the possible savings; a poorly structured one about **18%**. |
| [ProjectDiscovery: How we cut LLM costs by 59% with prompt caching](https://projectdiscovery.io/blog/how-we-cut-llm-cost-with-prompt-caching) · 📅 4/9/26 | **59%** lower LLM cost overall, **70%** over the last 10 days measured. |
| [Requesty: Claude's 5-minute timer is 23% of your coding bill](https://www.requesty.ai/blog/claude-5-minute-prompt-cache) · 📅 12/1/26 | Across 30 days of coding-agent traffic, cache-write rebuilds ate **23.1%** of the Claude bill vs **9.3%** of the GPT bill.<br>A single 5-to-30-minute pause turns a $0.04 cache read into a $1.05 cache write on Opus 5.5.<br>On a 5-minute cache, GPT's loss rises to **35.6%** from more frequent rewrites. |
| [arXiv: Don't Break the Cache (2601.06007)](https://arxiv.org/abs/2601.06007) · 📅 1/31/26 | Across 500+ web-research agent sessions: caching cut API cost **41% to 80%** and time-to-first-token **13% to 31%**.<br>Naive full-context caching can increase latency; dynamic content belongs at the end, excluded from the cached prefix.<br>At 50,000-token prompts, savings reached **89%** (GPT-5.2), **88%** (Claude Sonnet 4.5), **54%** (GPT-4o). |

## 📦 5. Batch and flex: half price for non-urgent work

All three big vendors charge **half price** for batch requests. Program-management fits: weekly status reports for every program, overnight summaries of meetings and tickets, bulk risk tagging, backlog re-scoring. Anything needed at 7 AM can be submitted the evening before.

- How it works: many requests in one job, submit, poll until done, match results by your own ID.
- Stacks with prompt caching for a shared long template.
- API only: interactive agents (Claude Code, Codex, Gemini CLI) run live.

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "Price as % of the normal input price"
  x-axis ["Cache read", "Batch", "Flex"]
  y-axis "percent" 0 --> 100
  bar [10, 50, 50]
```

| Figure | Source |
|---|---|
| Cache read ≈ **10%** of normal (as low as 2.5%, model-dependent) | [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 Living doc |
| Batch = **50%** of normal | [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 Living doc |
| Flex = batch-rate (**50%**) pricing on synchronous calls | [OpenAI: Flex processing](https://developers.openai.com/api/docs/guides/flex-processing) · 📄 Living doc |

| Setting or practice | Effect and source |
|---|---|
| Batch processing (Anthropic) | **50%** lower cost; up to **100,000** requests or **256 MB** per batch; most finish within **1 hour**; results kept **29 days**. Not eligible for zero data retention: check policy before batching sensitive transcripts. [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 Living doc |
| Batch API (OpenAI) | **50%** lower cost, separate queued-token limit, **24-hour** turnaround, `.jsonl` input. [OpenAI: Batch API](https://developers.openai.com/api/docs/guides/batch) · 📄 Living doc |
| Flex processing (OpenAI) | Batch-rate pricing on synchronous calls, slower, may return 429 when capacity is short. Not supported on GPT-6.2 Astra or GPT-6.2 Sol, and OpenAI says it will not be added to future models. [OpenAI: Flex processing](https://developers.openai.com/api/docs/guides/flex-processing) · 📄 Living doc |
| Background mode (OpenAI, added 11/17/26) | Replaces Flex on newest models: a **2-hour** window is **30%** below standard rates, an **8-hour** window **40%** below, on GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna. Windows are targets, not guarantees. [OpenAI: Background mode](https://developers.openai.com/api/docs/guides/background) · 📄 Living doc |
| Gemini Batch API (Google) | **50%** of standard cost, **24-hour** target turnaround; inline requests or a JSONL file. [Google: Gemini Batch API](https://ai.google.dev/gemini-api/docs/batch-mode) · 📄 Living doc |

## 🧹 6. Context management in long agent sessions

| Setting or practice | Effect and source |
|---|---|
| Context editing (Anthropic) | Clears old tool results (and optionally old thinking) once input passes a trigger. Clearing breaks the cache at that point: clear in larger chunks, not every turn. [Anthropic: Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing) · 📄 Living doc |
| Compaction (Anthropic) | Server-side summary of earlier turns once the conversation passes a token threshold. [Anthropic: Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction) · 📄 Living doc |
| Message threads, `message-threads-2026-08-12` (Anthropic) | Beta: the API keeps a long conversation server-side so each later request sends only the new messages, cutting median time-to-first-token about **35%** on 500K-to-1M-token Claude Code requests. Token usage and pricing are unchanged; it does not cache the prompt for you; a thread expires **5 minutes** after its last request. [Claude: Make long-running agents faster with message threads](https://claude.com/resources/articles/message-threads) · 📅 11/2/26 · [Anthropic: Message threads](https://platform.claude.com/docs/en/build-with-claude/message-threads) · 📄 Living doc · [Anthropic: release notes](https://docs.anthropic.com/en/release-notes/api) · 📅 11/2/26 |
| Auto-compact trigger (Claude Code) | Changed default to near **400K tokens** on most current 1M-context models (rolling out); `/autocompact 1M` restores the full window. Resumed sessions already past 400K keep 1M until they compact; Desktop/cloud scheduled tasks and self-hosted sessions keep 1M. [Claude Code: Model configuration](https://code.claude.com/docs/en/model-config#sessions-that-run-past-400k-on-auto) · 📄 Living doc [Claude Code changelog](https://code.claude.com/docs/en/changelog) · 📄 Living doc |
| `context_management` / `compact_threshold` (OpenAI) | Responses API setting; returns an encrypted compaction item. [OpenAI: Compaction](https://developers.openai.com/api/docs/guides/compaction) · 📄 Living doc |
| `previous_response_id` (OpenAI) | Chains turns, but every earlier input token is still billed: it saves code, not tokens. [OpenAI: Migrate to the Responses API](https://developers.openai.com/api/docs/guides/migrate-to-responses) · 📄 Living doc |

## 🟠 7. Claude Code settings

| Setting or practice | Effect and source |
|---|---|
| `/clear` / `/compact <what to keep>` | Clear between unrelated tasks (stale context is re-sent every message); compact with a focus note. Lower effort for simple tasks (thinking tokens bill as output). [Manage costs effectively](https://code.claude.com/docs/en/costs) · 📄 Living doc |
| Subagents + `model: haiku` | Isolate verbose output (tests, docs, logs) from the main context; use Haiku for simple subagent work. |
| `/effort low\|medium\|high\|xhigh\|max`, `CLAUDE_CODE_EFFORT_LEVEL` | Sets effort. A level typed after `/effort` is saved as that model's default (`max` lasts one session); the env var overrides it, and any subagent's effort. [Model configuration](https://code.claude.com/docs/en/model-config) · 📄 Living doc |
| `/model opusplan` | Opus in plan mode, Sonnet for execution. Each switch in or out of plan mode starts a new cache for the next request. |
| `model:` per subagent, `CLAUDE_CODE_SUBAGENT_MODEL` | `haiku`, `sonnet`, `opus`, `fable`, or `inherit`. The env var is only a fallback: a model Claude passes, or the `model:` field, wins, and built-in Explore and Plan don't change.<br>`CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257+) applies it to nearly all subagents.<br>If your main session runs Haiku, setting it to `sonnet` can raise the cost: subagents that would have used Haiku now run on Sonnet. [Subagents](https://code.claude.com/docs/en/sub-agents) · 📄 Living doc |
| `permissions.deny` with `Read(...)` | Keeps Claude's file tools out of matching files, and can block commands it recognizes, such as `cat` and `tail` (gitignore-style patterns, e.g. `Read(./.env)`). Also blocks Edit and Write.<br>Not a security boundary: `grep -r` or a script can still read them. [Settings](https://code.claude.com/docs/en/settings) · 📄 Living doc |
| `MAX_THINKING_TOKENS` | Sets a fixed thinking budget; adaptive-reasoning models ignore the number.<br>`0` turns thinking off only on models that allow it, not on Opus 5.5+, Sonnet 5.5+, Haiku 5.5, or Fable: lower the effort there. [Environment variables](https://code.claude.com/docs/en/env-vars) · 📄 Living doc |
| `CLAUDE_CODE_SUBAGENT_EFFORT` | Sets the effort for subagents that don't set their own; needs v2.1.315+. |
| `promptCacheTtl` / `subagentPromptCacheTtl`, v2.1.242+ | Forces the main conversation or everything else (subagents, workflows, compaction) to a 1-hour or 5-minute cache. API key or cloud-provider users: set `promptCacheTtl: 1h` to keep the longer TTL, since Claude Code otherwise defaults to 5 minutes off a Claude subscription's included usage.<br>1 hour can save money when you come back after 5 to 60 minutes. It costs more when you never pause that long: a 1-hour cache write costs **2x** base input, a 5-minute write **1.25x**. [Claude Code docs: How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) · 📄 Living doc |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Sets the auto-compact trigger to a token count of **100,000** or more (suffixes like `200k` need v2.1.304+); `/autocompact` is the per-session equivalent. |
| CLAUDE.md scoping | CLAUDE.md loads every session: keep it short; path-scoped rules in `.claude/rules/` load only for matching files. [Memory (CLAUDE.md)](https://code.claude.com/docs/en/memory) · 📄 Living doc |
| Skills | Only the short description loads up front; the full instructions load when the skill is used. [Skills](https://code.claude.com/docs/en/skills) · 📄 Living doc |
| Tool search, `ENABLE_TOOL_SEARCH` | On by default: defers MCP tool definitions and loads them on demand. [MCP: configure tool search](https://code.claude.com/docs/en/mcp) · 📄 Living doc |
| `PostToolUse` hook | Can replace a long tool result with a trimmed one before it enters context. Keep the tool's output structure, or Claude may get the untrimmed result. [Hooks](https://code.claude.com/docs/en/hooks) · 📄 Living doc |
| Code Mode (added 11/12/26) | Experimental, off by default: Claude writes JavaScript that makes several tool calls in one step, running commands in parallel and returning only the part of the output it needs. [Code Mode](https://code.claude.com/docs/en/code-mode) · 📄 Living doc |
| `anthropic/maxResultSizeChars` (2.1.346, 12/11/26) | A background MCP tool result over **50,000 characters** is now saved to a file to use less context; a tool can raise the limit. [Claude Code changelog](https://code.claude.com/docs/en/changelog) · 📄 Living doc |
| Plan/execute model split | Common pattern: plan with Opus, execute with Sonnet (Opus list price is 2x Sonnet's per token); Haiku for quick lookups, simple edits, and high-volume scripted runs. [Claude Help Center: Models, usage, and limits](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code) · 📄 Living doc |

**Practitioner write-ups**

| Source | Finding |
|---|---|
| [Jon Hjerpbakk: My 10 ways to save tokens in Claude Code](https://hjerpbakk.com/blog/2026/11/17/top-10-ways-to-save-tokens) · 📅 11/17/26 | From his own logs: about **$1,600** could have been saved just by running subagents on Sonnet. |
| [Streaver: Reduce Claude Code token usage with subagents](https://streaver.com/insights/blogs/reduce-claude-code-token-usage) · 📅 10/20/26 | Three tiers: Haiku reads and fetches, Sonnet executes to a precise spec, Opus plans, judges, and orchestrates. |
| [Systima: Claude Code vs OpenCode token overhead](https://systima.ai/blog/claude-code-vs-opencode-token-overhead) · 📅 7/12/26 | Roughly **24,000** of Claude Code's **~33,000** startup tokens are tool definitions.<br>Five modest MCP servers add **5,000 to 7,000** more. |
| [wmedia.es: Pick the right Claude Code model (and when to use opusplan)](https://wmedia.es/en/tips/claude-code-choose-right-model) · 📅 3/2/26 | Guidance on when `opusplan` is worth the extra planning cost. |
| [AutoScout24 Tech: 3 simple techniques to reduce token consumption](https://tech.autoscout24.com/blog/posts/3-techniques-to-reduce-token-consumption-claude-code-codex/) · 📅 6/22/26 | RTK, a `PreToolUse` hook, strips noisy command output before it reaches the model: **60% to 90%** less dev-loop output in their tests, keeping the one failing assertion. |
| [JetBrains: rtk Claude Code token savings, a skill trial benchmark](https://blog.jetbrains.com/ai/2026/07/rtk-claude-code-token-savings/) · 📅 7/20/26 | A paired 86-task benchmark found rtk's advertised 60-90% savings did not show up in cost: **+7.6%** more expensive per task at low effort (p=0.004), flat at high effort.<br>Cause: rtk compresses only "new input" tokens, which barely moved (+3.2%, not significant); cached re-reads already bill at a tenth of the price. |
| [MindStudio: Claude Code's Code Mode, does it actually save tokens?](https://www.mindstudio.ai/blog/claude-code-mode-token-savings-test) · 📅 11/25/26 | Hands-on test, 4 tasks: input tokens down about **35%** raw, about **17%** once cached tokens are weighted at their real (lower) cost.<br>Most of the saving is message overhead (tool list ~60K tokens vs ~38K), not task execution; **3 of 5** runs were slower, one job went from 27 seconds to 3 minutes from 100+ spawned shell commands. Accuracy unchanged. |

## 🔧 8. Codex CLI settings

| Setting or practice | Effect and source |
|---|---|
| `model_reasoning_effort` / `plan_mode_reasoning_effort` | Levels: `low`, `medium`, `high`, `xhigh`, `max`, or `ultra` (availability depends on model/client); plan mode takes its own override. [Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) · 📄 Living doc (moved from developers.openai.com/codex) |
| `model_verbosity` | Response length: `low`, `medium`, or `high`. Most current models already default to `low`. |
| `model_auto_compact_token_limit` / `model_auto_compact_token_limit_scope` | Compacts history automatically at this size; the default is 90% of the context window. [Codex source](https://github.com/openai/codex/blob/main/codex-rs/protocol/src/openai_models.rs) · 📄 Living doc<br>Scope is `total` by default; `body_after_prefix` counts only growth after the prefix carried into the current window. |
| `tool_output_token_limit` | How many tokens of each tool result stay in the history. The default is **10,000**, so only a lower number saves anything. |
| `--profile <name>` | Selects a profile from a separate file (`$CODEX_HOME/<name>.config.toml`). |
| `/status`, `/compact`, `/new` | Show model and token usage, summarize on demand, start clean. [Codex slash commands](https://learn.chatgpt.com/docs/developer-commands) · 📄 Living doc (moved from developers.openai.com/codex) |
| `project_doc_max_bytes` (default **32 KiB**) | AGENTS.md files are read every session, and this limits their combined size: keep them lean. [AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · 📄 Living doc (moved from developers.openai.com/codex) |
| `AGENTS.override.md` (new) | Replaces the AGENTS.md in the same directory, without editing it; files in other directories still load. |
| 5-hour / weekly limits | Usage runs on these limits; they vary by plan. [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) · 📄 Living doc |

**Practitioner write-ups**

| Source | Finding |
|---|---|
| [Codex Knowledge Base: Configuration anti-patterns](https://codex.danielvaughan.com/2026/06/12/codex-cli-configuration-anti-patterns-twelve-settings-mistakes-tokens-sandbox-agent-performance/) · 📅 6/12/26 | **Twelve** settings mistakes that waste tokens, such as leaving `tool_output_token_limit` and `compact_prompt` at defaults on large codebases. It sets the limit to `8000`, below the 10,000 default. |
| [Codex Knowledge Base: Token overhead and tuning tactics](https://codex.danielvaughan.com/2026/04/08/codex-cli-performance-optimization/) · 📅 4/8/26 | Worked budget set: `model_auto_compact_token_limit = 64000`, `tool_output_token_limit = 12000`. The second value is above today's 10,000 default. |
| [Codex Knowledge Base: Reasoning effort tuning](https://codex.danielvaughan.com/2026/03/27/reasoning-effort-tuning/) · 📅 3/27/26 | Config examples for plan-high, execute-lower. |

## 🤖 9. Other agents: Gemini CLI and GitHub Copilot

Google's [Antigravity CLI](https://antigravity.google/blog/introducing-google-antigravity-cli/) succeeded Gemini CLI on **5/19/26**; the settings below still apply to Gemini CLI, now the older tool ([08-models-for-program-management.md](08-models-for-program-management.md#-a6-google-gemini-antigravity-cli-agy)).

| Setting or practice | Effect and source |
|---|---|
| `model.compressionThreshold` (default **0.5**) | Fraction of context at which Gemini CLI auto-compression fires. [Gemini CLI: Configuration](https://geminicli.com/docs/reference/configuration) · 📄 Living doc |
| `/compress` | Replaces the chat history with a summary. [Gemini CLI: Commands](https://geminicli.com/docs/reference/commands) · 📄 Living doc |
| Auto model selection (GitHub Copilot) | **10%** discount on paid plans; routes along cache boundaries to avoid extra cache costs. [GitHub Copilot: Auto model selection](https://docs.github.com/en/copilot/concepts/models/auto-model-selection) · 📄 Living doc |
| Copilot Fusion (GitHub Copilot) | Runtime router that also picks the execution pattern (single model, cheap-drafts-with-judge, or multi-model critique) to clear the quality bar at the lowest cost. Generally available on all Copilot plans since **10/28/26** ([GitHub Changelog](https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/) · 📅 10/28/26). Through **12/31/26**, paid plans get **30%** off model costs while using Fusion, on top of per-token billing in GitHub AI Credits (**$0.01** each, [GitHub: Models and pricing](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)), which replaced premium-request multipliers. [GitHub Copilot: Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) · 📄 Living doc |
| Copilot Fusion benchmark (GitHub) | Fusion Max ranks **#1** on the Artificial Analysis Coding Agent Index at about **1/3** the cost per task of Claude Code on Opus 5.5 (max).<br>On Terminal-Bench 4.1: **71.2%** resolution rate, costing **88%** less than Fable 5.2 and **57%** less than Opus 5.5. [GitHub Blog: Copilot Fusion](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) · 📅 12/7/26 |
| Decision models (GitHub Copilot, SDK/CLI) | Public preview: answers up to **32** structured yes/no, multiple-choice, or scoring questions in one pass with a probability per answer, instead of a full conversational turn. Fits cheap, high-volume routing decisions. [GitHub Changelog](https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/) · 📅 12/12/26 |

## 💬 10. Chat apps: Claude, ChatGPT, Gemini, Microsoft 365 Copilot

Same principle everywhere: every message re-reads the whole conversation, and tools, attachments, and deep thinking all add to it.

| Setting or practice | Effect and source |
|---|---|
| Session and weekly limits (Claude) | Session limit resets **5 hours** after your first message, plus weekly limits; claude.ai, Claude Code, and Claude Desktop share the same limit. Usage depends on conversation length/complexity, features used, model, and effort level; tools and connectors are token-intensive. [Claude: How usage and length limits work](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · 📄 Living doc |
| Project knowledge | Put recurring documents there: reused content is cached and counts less. Batch related questions into one message; review the prompt before sending to avoid follow-ups. [Claude: Usage limit best practices](https://support.claude.com/en/articles/9797557-usage-limit-best-practices) · 📄 Living doc |
| Projects retrieval | Paid plans switch large project knowledge to retrieval automatically, expanding capacity up to **10x**. [Claude: What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects) · 📄 Living doc |
| Edit instead of reply | Editing restarts from that point with a clean context instead of appending a correction turn. [bswen](https://docs.bswen.com/blog/2026-03-27-claude-edit-vs-reply/) · 📅 3/27/26 |
| Usage factors (ChatGPT Business) | Depends on the model, task size, reasoning effort, and amount of work performed. [ChatGPT Business: Models and limits](https://help.openai.com/en/articles/12003714-chatgpt-business-models-and-limits) · 📄 Living doc |
| Compute-based limits (Gemini) | Refresh every **5 hours** up to a weekly cap; long chats, media generation, and Deep Research use more. Start a new chat for a new topic so Gemini does not re-read long history. [Gemini Apps: Limits and feature availability](https://support.google.com/gemini/answer/16275805?hl=en) · 📄 Living doc |
| Researcher and Analyst (Microsoft 365 Copilot) | Rated "Extensive usage" with their own limits: save them for work that needs deep research. [Microsoft: How AI usage works across Microsoft 365 subscriptions](https://support.microsoft.com/en-us/microsoft-365-copilot/ai-credits-and-limits-for-microsoft-365-subscriptions) · 📄 Living doc |

## 🔄 11. Apps and pipelines: routing, retrieval, compression, caching

**Model routing**

| Setting or practice | Effect and source |
|---|---|
| raven-1 (LangChain), cheap agent-trajectory evaluation | Internal benchmark: **90%** of Opus 5.5's eval accuracy at **450x** lower cost; handles trajectories of up to **5M tokens**, making it possible to monitor every trace in production. [LangChain: How we built raven-1](https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories) · 📅 12/16/26 |
| Auto Router | Picks a model per prompt automatically, no extra fee. [OpenRouter: Auto Router](https://openrouter.ai/docs/guides/routing/routers/auto-router) · 📄 Living doc |

**Send less: convert, retrieve, compress**

| Setting or practice | Effect and source |
|---|---|
| Microsoft MarkItDown | Converts PDF, Word, PowerPoint, Excel, and HTML to markdown before the text reaches a model. [Microsoft MarkItDown](https://github.com/microsoft/markitdown) · 📄 Living doc |
| Docling | Document conversion with strong table and layout handling, for scans and complex PDFs. [Docling](https://github.com/docling-project/docling) · 📄 Living doc |
| Chunking strategy | Recursive splitting at **512 tokens** scored best (**69%**); semantic chunking scored **54%** and costs the most to ingest. [premai: RAG chunking strategies, 2026 benchmark](https://www.premai.io/blog/rag-chunking-strategies-the-2026-benchmark-guide/) · 📅 3/17/26 |
| Microsoft LLMLingua | Prompt compression up to **20x** with small quality loss on its benchmarks. [Microsoft LLMLingua](https://github.com/microsoft/LLMLingua) · 📄 Living doc |
| TOON (Token-Oriented Object Notation) | Drop-in, lossless encoding of JSON data for LLM prompts: on the project's own 244-question retrieval benchmark across 4 models, **4,308** JSON tokens fell to **2,474** TOON tokens (about **43%** fewer) at slightly higher accuracy (**72.2%** vs **71.4%**).<br>Best on uniform, tabular-shaped data; deeply nested or non-uniform data favors plain JSON instead. [toon-format/toon](https://github.com/toon-format/toon) · 📄 Living doc |
| Prompt compression results | **Up to 18%** end-to-end speed-ups with quality statistically unchanged; outside the matched prompt-length/hardware window, overhead cancels the gains. [Prompt compression in the wild (arXiv 2604.02985)](https://arxiv.org/abs/2604.02985) · 📅 4/3/26 |
| File-line pointers instead of full code (agent coding) | Replacing hunted-and-discarded file reads with brief file/line descriptions cut tokens **55.5%** (Claude Code) to **71.3%** (Oh My Pi), **48% to 59.3%** lower cost.<br>Test set: 9 projects, 2 models; benefit scales with how much the agent has to search. [HOL: How to reduce LLM token costs](https://hol.org/blog/reduce-llm-token-costs) · 📅 12/11/26 |
| Spanner code graph (SpannerCG, Google) | Open-source code-graph indexer and MCP tool (plugs into Claude Code, Google Antigravity, OpenAI Codex): agents often spend **40% to 60%** of turns and tokens just searching for code before writing any.<br>Internal benchmark on large multi-file repos: up to **50%** fewer tokens, up to **65%** fewer tool calls; one-time repo indexing benefits every developer. [Google Cloud Blog: Reduce your AI spend and accelerate coding agent development with Spanner Graph](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner) · 📅 12/18/26 |

**Reuse answers**

| Setting or practice | Effect and source |
|---|---|
| Content-based checkpoints for scheduled reviews | Before calling a model, compare the watched file’s content fingerprint (for Git, `git rev-parse REV:path`) with the last successfully reviewed fingerprint. An unrelated commit or a rewritten history with identical file content can skip the model call. Review changed content, leave failed reviews pending, and schedule independent discovery separately. |
| Redis LangCache | Managed semantic cache: up to **90%** lower API cost, cache hits up to **15x** faster. [Redis LangCache (MarkTechPost)](https://www.marktechpost.com/2026/09/10/meet-redis-langcache-a-managed-semantic-cache-that-cuts-llm-api-costs-by-up-to-90-and-returns-cache-hits-up-to-15x-faster/) · 📅 9/10/26 |
| GPTCache | Open-source semantic cache with pluggable embeddings and vector stores. [GPTCache](https://github.com/zilliztech/GPTCache) · 📄 Living doc |

## 📏 12. Measure before and after

| Setting or practice | Effect and source |
|---|---|
| `npx ccusage@latest daily` | Combines every detected agent CLI; `npx ccusage@latest claude daily` or `npx ccusage@latest codex daily` for one. Reads local data only. [ccusage](https://github.com/ccusage/ccusage) · 📄 Living doc |
| Usage and Cost API | Token and cost reports by model, workspace, and API key (legacy API; Anthropic recommends the newer Usage and Cost Analytics API, in beta, for new integrations). [Anthropic: Usage and Cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-api) · 📄 Living doc |
| Budgets and spend limits | Per-key, per-user, and per-team spend caps in front of any provider. [LiteLLM: Budgets and spend limits](https://docs.litellm.ai/docs/proxy/budgets) · 📄 Living doc |
| Tracing | Open-source tracing with per-call token and cost tracking. [Langfuse](https://langfuse.com/docs) · 📄 Living doc |

## 🎬 13. Videos

28 videos on cutting Claude Code, Codex and API token spend, newest first, are on [10: Token and cost saving](10-learn-videos-and-courses.md#-token-and-cost-saving).

⬅ [08 Models](08-models-for-program-management.md) · [Back to index](README.md) · [10 Learn](10-learn-videos-and-courses.md) ➡
