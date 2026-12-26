# 💰 Token 节省：把 Token 花在真正影响结果的地方

以下方法可以节省 Token、成本或用量限额消耗。采用前请检查每个完成任务的成本和质量：少数实测案例的成本反而上升或质量下降，这些案例也一并列出。按类型分组，每条都附来源。每日刷新。

## 🎯 速览

| 要点 | 来源 |
|---|---|
| **缓存读取（cache read）** 在大多数模型上的费用为正常输入的 **0.1 倍**，在 Opus 和 Sonnet 5.5 上为 **0.05 倍**，在 Fable 和 Mythos 5.1、5.2 上为 **0.025 倍** | [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 持续更新文档 |
| Anthropic、OpenAI、Google 的**批处理（batch processing）都便宜 50%** | [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 持续更新文档 |
| 提示词缓存（prompt caching）使某生产智能体的输入成本降低 **77%**（命中率 85.8%） | [Deriv](https://derivai.substack.com/p/prompt-caching-production-ai-agent-costs) · 📅 7/22/26 |
| 将推理强度（reasoning effort）从 High 提升到 xHigh，使首次尝试成功率从 **28% 提升到 89%**，成本增加 **9% 至 29%** | [Codex Knowledge Base](https://codex.danielvaughan.com/2026/07/06/reasoning-effort-not-tool-access-first-try-reliability-agentic-code-generation-codex-cli-reasoning-configuration/) · 📅 7/6/26 |
| Claude Code 约 **33,000** 个启动 Token 中，约 **24,000** 个是工具定义，且还未算任何 MCP 服务器 | [Systima](https://systima.ai/blog/claude-code-vs-opencode-token-overhead) · 📅 7/12/26 |

**最快路径：** 把[第 1 节](#-1-应用到你的全局规则claude-code-和-codex)中的提示词粘贴到 Claude Code 或 Codex 中，它会读取本页内容并为你更新全局规则。

本页所有来源见：[references.md](references.md#09--token-节省把-token-花在真正影响结果的地方)。

## 📑 目录

- [各方法能省多少](#-各方法能省多少)
- [实际节省案例：谁省了多少](#-实际节省案例谁省了多少)
1. [应用到你的全局规则（Claude Code 和 Codex）](#-1-应用到你的全局规则claude-code-和-codex)
2. [最省钱的十条规则](#-2-最省钱的十条规则)
3. [按任务选择模型和推理强度](#-3-按任务选择模型和推理强度)
4. [提示词缓存（Prompt caching）](#-4-提示词缓存prompt-caching)
5. [批处理与 Flex：非紧急工作半价](#-5-批处理与-flex非紧急工作半价)
6. [长时间智能体会话中的上下文管理](#-6-长时间智能体会话中的上下文管理)
7. [Claude Code 设置](#-7-claude-code-设置)
8. [Codex CLI 设置](#-8-codex-cli-设置)
9. [其他智能体：Gemini CLI 和 GitHub Copilot](#-9-其他智能体gemini-cli-和-github-copilot)
10. [聊天应用：Claude、ChatGPT、Gemini、Microsoft 365 Copilot](#-10-聊天应用claudechatgptgeminimicrosoft-365-copilot)
11. [应用与流水线：路由、检索、压缩、缓存](#-11-应用与流水线路由检索压缩缓存)
12. [前后对比测量](#-12-前后对比测量)
13. [视频](#-13-视频)

## 📉 各方法能省多少

同样的工作，更低的标价。柱状图是本页通篇使用的、有来源依据的"价格占正常价格百分比"数字。

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "同样工作的成本，占标价的百分比"
  x-axis ["缓存读取", "批处理", "Flex", "后台 2 小时", "后台 8 小时", "Fusion 促销"]
  y-axis "占标价百分比" 0 --> 100
  bar [10, 50, 50, 70, 60, 70]
```

| 数字 | 来源 |
|---|---|
| 缓存读取约为正常输入的 **10%** | [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 持续更新文档 |
| 批处理 = 正常价格的 **50%** | [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 持续更新文档 |
| 同步调用中 Flex = **50%**（批处理价） | [OpenAI: Flex processing](https://developers.openai.com/api/docs/guides/flex-processing) · 📄 持续更新文档 |
| 后台模式，2 小时窗口 = 标准价的 **70%**（优惠 30%） | [OpenAI: Background mode](https://developers.openai.com/api/docs/guides/background) · 📅 11/17/26 |
| 后台模式，8 小时窗口 = 标准价的 **60%**（优惠 40%） | [OpenAI: Background mode](https://developers.openai.com/api/docs/guides/background) · 📅 11/17/26 |
| Copilot Fusion 促销（截至 12/31/26）= 正常价的 **70%**（优惠 30%） | [GitHub Copilot: Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) · 📄 持续更新文档 |

**叠加示例：月账单 $1,000，技术逐项叠加应用**

以下为示意性占比（本页设定的假设值，非实测），应用在上述有来源依据的折扣率上。每一步的节省是对剩余成本做乘法，而不是在上一步节省百分比上做加法。

| 步骤与所设假设 | 累计成本（占基准百分比） |
|---|---|
| 基准：全部使用旗舰模型，同步调用，每轮重新发送完整上下文 | **$1,000**（100%） |
| **选对模型档位：** 50% 的量迁移到小模型，定价约为旗舰费率的 **10%**（[第 3 节](#-3-按任务选择模型和推理强度)） | 50% + 50%×10% = **$550**（55.0%） |
| **提示词缓存：** 剩余 Token 中 40% 是重复前缀，缓存读取按正常价的 **10%** 计费（[第 4 节](#-4-提示词缓存prompt-caching)） | 55.0%×(1 − 0.4×0.9) = **$352**（35.2%） |
| **非紧急工作批处理：** 剩余部分中 30% 为非紧急，批处理可优惠 **50%**（[第 5 节](#-5-批处理与-flex非紧急工作半价)） | 35.2%×(1 − 0.3×0.5) = **$299**（29.9%） |
| **上下文精简：** 精简使占支出 20% 的搜索/探索式读取减半，与 HOL 实测的该项工作成本降低 **48% 至 59%** 相符（[HOL](https://hol.org/blog/reduce-llm-token-costs) · 📅 12/11/26） | 29.9%×(1 − 0.2×0.5) = **$269**（26.9%） |

链条终点：从 **$1,000** 基准降到约 **$269**，叠加本页已有的四种技术，共节省约 **73%**。

```mermaid
flowchart TD
  A[任务] --> B{紧急？}
  B -- 否 --> C[批处理或后台模式<br/>优惠 30% 至 50%]
  B -- 是 --> D{有重复前缀<br/>或长会话？}
  D -- 是 --> E[提示词缓存<br/>缓存读取约 10%]
  D -- 否 --> F{需要顶级<br/>模型质量？}
  F -- 否 --> G[更小模型<br/>大模型价格常为其 40 倍]
  F -- 是 --> H{长时间<br/>智能体会话？}
  H -- 是 --> I[上下文精简/压缩<br/>减少重复读取]
  H -- 否 --> J[旗舰模型<br/>按全价付费]
```

| 技术 | 节省幅度与来源 |
|---|---|
| 提示词缓存（缓存读取） | 比正常输入便宜 **90%**，部分当前模型上最高可省 **97.5%**。[Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 持续更新文档 |
| 批处理 | 三大厂商均优惠 **50%**。[Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 持续更新文档 |
| Flex 处理（OpenAI） | 同步调用按批处理价优惠 **50%**，速度较慢，可能返回 429。[OpenAI: Flex processing](https://developers.openai.com/api/docs/guides/flex-processing) · 📄 持续更新文档 |
| 后台模式（OpenAI） | 2 小时窗口优惠 **30%**，8 小时窗口优惠 **40%**。[OpenAI: Background mode](https://developers.openai.com/api/docs/guides/background) · 📅 11/17/26 |
| 路由到更小模型 | 输入成本仅为 **1/40**：Claude Opus 5.5 每百万 Token **$4**，Haiku 5.5 仅 **$0.10**。[Anthropic: Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 持续更新文档 |
| 提示词压缩（LLMLingua） | 在其自有基准测试中，压缩率最高达 **20 倍**，质量损失很小。[Microsoft LLMLingua](https://github.com/microsoft/LLMLingua) · 📄 持续更新文档 |
| 上下文编辑/压缩 | 输入超过触发阈值后清除旧的工具结果，会在该点中断缓存。[Anthropic: Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing) · 📄 持续更新文档 |
| Copilot Fusion（GitHub） | 截至 12/31/26，在按 Token 计费基础上额外优惠模型成本 **30%**。[GitHub Copilot: Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) · 📄 持续更新文档 |

## 🏅 实际节省案例：谁省了多少

公开的工程文章和论文，附有具体的"之前 -> 之后"数字，而非营销宣传。并非每种技巧都划算：某工具宣称可节省 60%-90%，但 JetBrains 实测在低 effort 下成本反而**增加 7.6%**，在高 effort 下没有变化（见下表 JetBrains 一行）。每条详情见下方对应编号小节。

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "节省成本，相对各案例自身基准的最佳报告百分比"
  x-axis ["Deriv", "ProjectDisc.", "arXiv 智能体", "HOL 指针", "MSR TokenEcon", "arXiv 预算预警"]
  y-axis "百分比" 0 --> 100
  bar [77, 70, 89, 59, 30.9, 31]
```

| 谁，做了什么 | 结果与来源 |
|---|---|
| Deriv，生产级 AI 智能体，对重复前缀做提示词缓存 | 缓存命中率 **85.8%** 时，输入 Token 成本降低 **77%**。[Deriv](https://derivai.substack.com/p/prompt-caching-production-ai-agent-costs) · 📅 7/22/26 |
| ProjectDiscovery，安全工具，提示词缓存 | 整体 LLM 成本降低 **59%**，实测的最后 10 天降低 **70%**。[ProjectDiscovery](https://projectdiscovery.io/blog/how-we-cut-llm-cost-with-prompt-caching) · 📅 4/9/26 |
| arXiv 研究，500+ 个网络调研智能体会话，缓存 | API 成本下降 **41% 至 80%**，首 Token 时间加快 **13% 至 31%**；在 50K Token 提示词下（GPT-5.2），成本节省最高达 **89%**。[arXiv 2601.06007](https://arxiv.org/abs/2601.06007) · 📅 1/31/26 |
| HOL，2 个模型上的 9 个编码智能体项目，用文件/行号指针代替完整文件读取 | Token 下降 **55.5%**（Claude Code）至 **71.3%**（Oh My Pi），成本下降 **48% 至 59.3%**。[HOL](https://hol.org/blog/reduce-llm-token-costs) · 📅 12/11/26 |
| Thiago Lima，开源 MergeCrew 编码智能体，对重复的构建/评审上下文做提示词缓存 | 整个批次中 **86%** 的输入 Token 从缓存读取；每个已合并 PR 的成本（含失败）从 **$6.14 降至 $2.03**，每 100 行改动的成本从 **$3.09 降至 $0.94**，「成本约为原来的三分之一」。<br>注意：一旦让智能体运行测试，作者才发现此前究竟蒙混过了多少。[limascloud.com](https://limascloud.com/2026/12/06/mergecrew-claudedvan-round-two-part-1/) · 📅 12/5/26 |
| 微软研究院，TokenEconomizer 插件，多个编码智能体上的 277 个真实修 bug 任务 | 成本下降 **18.4% 至 30.9%**；成功率基本保持稳定；同一插件在 Web-Bench 上成本下降 **16.0% 至 21.2%**，在安全审计上下降 **6.4% 至 19.6%**。[Microsoft Research: TokenEconomizer](https://www.microsoft.com/en-us/research/blog/tokeneconomizer-learning-from-experience-to-make-ai-coding-agents-more-efficient/) · 📅 11/16/26 |
| arXiv 研究，12 个前沿 LLM，2 种编码智能体执行框架（harness），4 种智能体环境 | 输入 Token（而非输出 Token）主导了智能体任务的支出；同一任务中，最贵的运行所用 Token 是最便宜的 **2 倍**，但准确率并未提升。预执行预算预测器（效果最好的做法：先让智能体探索代码库）能在运行前标记出超预算的运行，避免约 **31%** 的执行成本；仅执行框架的选择就可能让消耗相差数倍，甚至改变哪个模型看起来最便宜。[arXiv 2604.22750](https://arxiv.org/abs/2604.22750) · 📅 12/10/26（修订版） |
| AutoScout24 Tech，PreToolUse 钩子（RTK）精简开发循环输出 | 其测试中开发循环输出减少 **60% 至 90%**，仍保留了那条失败的断言。[AutoScout24 Tech](https://tech.autoscout24.com/blog/posts/3-techniques-to-reduce-token-consumption-claude-code-codex/) · 📅 6/22/26 |
| JetBrains，86 个任务的 rtk 基准测试，同一工具（警示案例） | 宣称的 60%-90% 节省并未体现在成本上：低强度下每任务反而**多花 7.6%**（p=0.004），高强度下持平。[JetBrains](https://blog.jetbrains.com/ai/2026/07/rtk-claude-code-token-savings/) · 📅 7/20/26 |
| Jon Hjerpbakk，自己的 Claude Code 使用日志 | 仅把子智能体从更贵的模型改为 Sonnet，就能省下约 **$1,600**。[Jon Hjerpbakk](https://hjerpbakk.com/blog/2026/11/17/top-10-ways-to-save-tokens) · 📅 11/17/26 |
| Codex Knowledge Base，90 次智能体运行，推理强度从 High 到 xHigh | 首次尝试成功率从 **28% 提升到 89%**，成本增加 **9% 至 29%**；较差的首次尝试之后的返工，成本可能比一开始用更高强度还要高。[Codex Knowledge Base](https://codex.danielvaughan.com/2026/07/06/reasoning-effort-not-tool-access-first-try-reliability-agentic-code-generation-codex-cli-reasoning-configuration/) · 📅 7/6/26 |
| Jane Easy Systems，在 SWE-Bench Verified/Terminal-Bench 2/USACO 上的 900 次试验，"Caveman" 简练风格技能对比单纯调整推理强度 | Claude Code：Token 下降 **18.4%**，成本下降 **24.5%**，但其中 **92%** 来自减少步骤而非缩短文字（可见文字仅占总 Token 的 **0.05%**）；Pass@3 下降 **5 个百分点**。<br>Codex：Token 仅下降 **3.9%**。仅将推理强度降为 medium，节省幅度就已超过 Caveman：Token 减少 **37.1%**。[Jane Easy Systems](https://www.janeasystems.com/blog/caveman-token-optimization-tested-claude-code-vs-codex) · 📅 8/2/26 |
| Master of Code Global，AI 辅导应用客户，将后台任务路由到更轻量的模型，并在对话中途做摘要 | 实测每会话成本从 **$1.65 降至 $0.46**（**72%**）；由于节省幅度取决于会话的运行方式，该公司今后按更谨慎的 **58%** 做规划。[Master of Code Global](https://masterofcode.com/blog/token-optimization) · 📅 12/8/26 |

## 📌 1. 应用到你的全局规则（Claude Code 和 Codex）

**第 1 步：把以下提示词粘贴**到 Claude Code 或 Codex 中（任意目录均可）：

```text
Read https://github.com/jaeyounkim/ai-program-management/blob/main/09-token-saving.md
and apply its "Global rules block" to my global setup:
- Claude Code: merge the rules into ~/.claude/CLAUDE.md and the settings into ~/.claude/settings.json.
- Codex: merge the rules into ~/.codex/AGENTS.md and the settings into ~/.codex/config.toml.
Keep my existing rules; replace any that conflict and tell me which. Check every setting key
against the official docs before writing it. Show me the diff and wait for my OK before saving.
If you can't open the page, stop and tell me.
```

**第 2 步（或手动操作）：全局规则代码块。** 粘贴到 `~/.claude/CLAUDE.md` 和 `~/.codex/AGENTS.md` 中：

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

**第 3 步：设置项。** 仅使用第 7、8 节官方文档确认过的键。

Claude Code，`~/.claude/settings.json`：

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

Codex，`~/.codex/config.toml`：

```toml
plan_mode_reasoning_effort = "high"     # optional: can cost more than the built-in medium
model_auto_compact_token_limit = 64000  # one blogger's value; the default is 90% of the context window
```

**如果你复制过本页的早期版本，请删除以下三项设置：**

- `permissions.deny` 中的 `Read(./**/*.log)`：它还可能阻止对日志使用 `head` 和 `tail`，而这正是读取日志的省钱方式。[Permissions](https://code.claude.com/docs/en/permissions) · 📄 持续更新文档
- `model_reasoning_effort = "medium"`：许多现有 Codex 模型的默认值已经是 `low`，这样设置反而可能增加费用。[Codex model catalog](https://github.com/openai/codex/blob/main/codex-rs/models-manager/models.json) · 📄 持续更新文档
- `tool_output_token_limit = 12000`：默认值已经是 **10,000** 个 Token，这样设置反而提高了上限。只应设为更低的数值。

## 📋 2. 最省钱的十条规则

| 规则 | 原因（数字 + 来源） |
|---|---|
| **按任务路由** | 小模型每 Token 成本只是旗舰模型的一小部分，常常**只有 1/40 甚至更低**。[Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · [OpenAI](https://developers.openai.com/api/docs/pricing) · 📄 持续更新文档 |
| **先降推理强度，再换模型** | 推理强度也会缩短工具调用，不仅仅是思考过程。 |
| **缓存稳定前缀** | 缓存输入计费为正常价的 **2.5% 至 10%**（[第 4 节](#-4-提示词缓存prompt-caching)）。 |
| **几分钟内用不到的任务，一律批处理** | Anthropic、OpenAI、Google 均**优惠 50%**（[第 5 节](#-5-批处理与-flex非紧急工作半价)）。 |
| **每个任务用新会话** | 每一轮都会重新发送整个对话。 |
| **有意识地压缩** | 明确要保留什么，而不是任由历史无限增长。 |
| **精简工具输出** | 在日志、测试输出和命令结果进入上下文前先设上限并过滤。 |
| **少加载工具** | 未使用的 MCP 服务器和插件每轮都消耗 Token；使用工具搜索或将其禁用。 |
| **发送 Markdown，而非原始 PDF 或 HTML** | 先转换，再只发送相关部分。 |
| **测量** | 变更前后检查 `/usage`、`/context`、`/status` 或 ccusage（[第 12 节](#-12-前后对比测量)）。 |

## 🧠 3. 按任务选择模型和推理强度

**厂商指南**

| 设置或做法 | 效果与来源 |
|---|---|
| `effort`（Anthropic） | 从 **high** 开始；只有在难度高、运行时间长的任务上实测有收益时才升到 **xhigh**；在评测证明质量不受影响时可降到 medium/low；规格明确的智能体编码任务可从 **medium** 开始。推理强度是一种行为信号，不是硬性 Token 预算，它也会缩短工具调用。[Anthropic: Effort](https://platform.claude.com/docs/en/build-with-claude/effort) · 📄 持续更新文档 |
| `reasoning.effort`（OpenAI） | 取值因模型而异；更低的强度有利于速度并减少 Token。[OpenAI: Reasoning models](https://developers.openai.com/api/docs/guides/reasoning) · 📄 持续更新文档 |
| 提示词风格（OpenAI） | 保持提示词直接明了；"一步步思考"反而可能损害推理模型表现。[OpenAI: Reasoning best practices](https://developers.openai.com/api/docs/guides/reasoning-best-practices) · 📄 持续更新文档 |
| `thinking_level`（Google） | 控制当前 Gemini 模型的推理深度；使用能通过你检查标准的最低档位。[Google: Gemini thinking](https://ai.google.dev/gemini-api/docs/thinking) · 📄 持续更新文档 |
| `/claude-api prompt-audit`（Anthropic） | Anthropic 自己的案例：仅凭从 Opus 4.8 迁移到 Opus 5.5 带来的更低输入价格和缓存读取价格，就把成本降低约 **18%**。<br>运行 `prompt-audit` 清除反模式（多余的"再核实一遍"检查、"尽可能彻底"类提示词）后，又多降低 **9%**。[Anthropic: Reducing cost and improving performance](https://claude.com/resources/articles/reducing-cost-and-improving-performance-with-claude-platform) · 📅 9/8/26 |
| 新版分词器会增加 Token 数（Anthropic） | Claude 4.7 及更高版本（包括 Sonnet 5、Opus 5.5）使用的分词器，对同一段文本产生的 Token 比 Claude 4.6 及更早版本多约 **30%**；每 Token 标价降低，并不会让成本等比例下降，在旧模型上测得的 Token 数也不应沿用。[Anthropic: Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 持续更新文档 |

**操作手册：规划用高档，执行用低档，测试用更便宜的设置**

1. **用最高档位做规划：** 需求、架构、步骤清单、验收标准。
2. **把计划写入文件**，然后为执行开启新会话，这样冗长的规划上下文不会每轮重发。
3. **用更低推理强度或更便宜的模型执行常规步骤。**
4. **降级前先 A/B 测试：** 同一任务，当前设置对比更便宜一档的设置，用同一验收标准。没有差异就保留更便宜的那个。
5. **保留对照样本：** 不时在最高档位上重跑几个任务；随着模型变化，便宜路线会出现漂移。
6. **失败时才升级，而非默认升级。**

**提醒：降低推理强度并非总能降低端到端成本**

| 来源 | 发现 |
|---|---|
| [Codex Knowledge Base: reasoning effort and first-try reliability](https://codex.danielvaughan.com/2026/07/06/reasoning-effort-not-tool-access-first-try-reliability-agentic-code-generation-codex-cli-reasoning-configuration/) · 📅 7/6/26 | 在 90 次智能体运行中，从 High 升到 xHigh 使首次运行即完美的比例从 **28% 提升到 89%**，成本增加 **9% 至 29%**。<br>较差首次尝试之后的返工，成本可能超过一开始就用更高强度。 |

## 💾 4. 提示词缓存（Prompt caching）

把稳定内容放在最前面（工具、系统提示词、参考文档），把易变内容（时间戳、ID、新问题）放在最后。提示词靠前位置出现变化值会悄悄把命中率降到零。检查用量字段以确认是否命中。

| 设置或做法 | 效果与来源 |
|---|---|
| 缓存写入成本（Anthropic） | 基础输入的 **1.25 倍**（5 分钟 TTL）或 **2 倍**（1 小时 TTL）。[Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 持续更新文档 |
| 缓存读取成本（Anthropic） | 正常价的 **0.1 倍**（Opus 和 Sonnet 5.5 上为 **0.05 倍**，Fable 和 Mythos 5.1、5.2 上为 **0.025 倍**）。 |
| `cache_control` 断点（Anthropic） | 最多 **4** 个断点；一个顶层 `cache_control` 即可开启自动缓存。 |
| 最小可缓存前缀（Anthropic） | 因模型而异，与模型大小无关：Claude Haiku 4.5 需求最多（**4,096** Token），Claude Opus 5 需求最少（**512**）。 |
| `inline-tools-2026-09-15` 请求头（Anthropic） | 在对话中途新增工具或修改工具定义，而不使已缓存的前缀失效。 |
| `{"role": "system"}` 追加（Anthropic） | 在当前的 Fable、Mythos、Opus 4.8/5/5.5、Sonnet 5.5、Haiku 5.5 上（Sonnet 5 除外）：追加而非编辑顶层 `system` 字段，可在对话中途加入指令而不使缓存失效。 |
| `cache_read_input_tokens`（Anthropic） | 在响应的用量字段中确认是否命中。 |
| 提示词缓存（OpenAI） | 当前模型上，提示词达 **1,024+ Token** 时默认开启。[OpenAI: Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) · 📄 持续更新文档 |
| 写入/读取成本（OpenAI） | 写入成本为输入的 **1.25 倍**（30 分钟）或 **2.5 倍**（12 小时）；读取在当前旗舰模型上低至 **0.05 倍**，因模型而异。 |
| `prompt_cache_options` / `prompt_cache_key`（OpenAI） | 设置缓存行为与生命周期（`mode`、`ttl`）；该键用于把共享前缀的请求分组。 |
| 隐式缓存（Google） | 当前模型默认开启，无需设置、无存储费；折扣按模型代次分级：Gemini 3/2.5 上 **90%**，Gemini 4 上 **95%**。[Google: Gemini context caching](https://ai.google.dev/gemini-api/docs/caching) · 📄 持续更新文档 |
| 缓存写入附加费（Google，已确认） | 自 1/12/27 起，Gemini 4 模型的缓存写入费用为基础输入的 **1.25 倍**。<br>读取仍保留 **95%** 折扣，且新增最低 **5 分钟** TTL 保证；可选择退出写入。<br>Gemini 4 上最小可缓存前缀为 **4,096** Token。[Google: Context caching](https://ai.google.dev/gemini-api/docs/caching) · 📄 持续更新文档 |
| `prompt_cache_key` / `x-grok-conv-id`（xAI） | 自动前缀缓存；稳定的键可提高命中率。[xAI: Prompt caching](https://docs.x.ai/developers/advanced-api-usage/prompt-caching) · 📄 持续更新文档 |
| 上下文缓存（DeepSeek） | 默认开启；用量中会报告 `prompt_cache_hit_tokens` 和 `prompt_cache_miss_tokens`。[DeepSeek: Context caching](https://api-docs.deepseek.com/guides/kv_cache/) · 📄 持续更新文档 |

**实测结果**

| 来源 | 发现 |
|---|---|
| [SOMA AI: Batch APIs and prompt caching, across 49 LLMs](https://dev.to/soma_ai/batch-apis-and-prompt-caching-what-they-cut-in-cost-and-in-carbon-across-49-llms-december-2026-nio) · 📅 12/14/26 | Batch API 使 **49** 个收录模型中的 **46** 个（OpenAI、Anthropic、Google 旗下所有已跟踪模型）降至标价的一半。<br>在仍获积极支持的 **36** 个模型中，缓存输入的成本为正常价格的 **2%** 到 **20%**；"便宜 90%"（缓存输入为正常价格的 10%）这一笼统说法在 49 个模型中的大多数都成立；例外情况需支付正常价格的 25% 到 50%，均为已弃用或下线的旧款 OpenAI 模型（gpt-4.1、gpt-4.1-mini、o3、gpt-4o、gpt-4o-mini）。 |
| [StackToHeap: Prompt Caching, Part 3: OpenAI, Codex and pi](https://stacktoheap.com/blog/2026/12/09/prompt-caching-part-3/) · 📅 12/9/26 | GPT-5.6 把 OpenAI 的缓存机制从固定 **2,048-Token** 间隔的免费写入，改为付费断点：写入 **1.25 倍**输入价，读取 **0.1 倍**<br>5 个请求共享一个 **11,000-Token** 前缀，耗费约 **23,000** 个未缓存 Token，而不缓存时约为 **69,000** 个 |
| [Codex Knowledge Base: Token reduction is not cost reduction](https://codex.danielvaughan.com/2026/08/07/token-reduction-is-not-cost-reduction-prompt-cache-economics-codex-cli-cost-strategy/) · 📅 8/7/26 | 对 103 个任务、7 个仓库中 **2,908** 次由供应商计费的运行（其中 2,848 次为 Claude Code）的分析：删去 **38.4%** 的工具输出 Token 后，账单反而*上升* **6.8%**。<br>缓存创建（占账单 **44.3%**）和缓存读取（**35.4%**）构成实际成本的大部分；压缩所针对的 Token（工具输出、检索到的文件、历史记录）只占总输入成本的约 **6%**，因此删减它们可能引发额外的交互轮次并使缓存失效，增加的成本反而超过节省的费用。 |
| [Claude Code docs: How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) · 📄 持续更新文档 | 对此前一个说法的更正（该说法现已过时）：**1 小时 TTL** 并非对每个断点都自动生效。在 Claude 订阅的套餐用量内，主对话默认获得 1 小时；一旦改由使用额度（usage credits）、API 密钥或云服务商为该请求计费，Claude Code 就会降为 **5 分钟**，除非你自行将 `promptCacheTtl` 设为 `1h`（需要 v2.1.242+）。<br>子智能体、工作流和压缩请求默认始终为 5 分钟，需通过 `subagentPromptCacheTtl` 单独设置。 |
| [Deriv: Prompt caching cut our production agent input costs by 77%](https://derivai.substack.com/p/prompt-caching-production-ai-agent-costs) · 📅 7/22/26 | 缓存命中率 **85.8%**，输入 Token 成本降低 **77%**。<br>结构良好的提示词捕获了约 **77%** 的可能节省；结构不佳的提示词仅约 **18%**。 |
| [ProjectDiscovery: How we cut LLM costs by 59% with prompt caching](https://projectdiscovery.io/blog/how-we-cut-llm-cost-with-prompt-caching) · 📅 4/9/26 | 整体 LLM 成本降低 **59%**，实测的最后 10 天降低 **70%**。 |
| [Requesty: Claude's 5-minute timer is 23% of your coding bill](https://www.requesty.ai/blog/claude-5-minute-prompt-cache) · 📅 12/1/26 | 在 30 天的编码智能体流量中，缓存写入重建吃掉了 Claude 账单的 **23.1%**，相比之下 GPT 账单仅为 **9.3%**。<br>在 Opus 5.5 上，一次 5 到 30 分钟的停顿会把一次 $0.04 的缓存读取变成一次 $1.05 的缓存写入。<br>在 5 分钟缓存下，GPT 因更频繁重写而损失率升至 **35.6%**。 |
| [arXiv: Don't Break the Cache (2601.06007)](https://arxiv.org/abs/2601.06007) · 📅 1/31/26 | 在 500+ 个网络调研智能体会话中：缓存使 API 成本下降 **41% 至 80%**，首 Token 时间下降 **13% 至 31%**。<br>简单粗暴地全上下文缓存可能增加延迟；动态内容应放在末尾，排除在缓存前缀之外。<br>在 50,000-Token 提示词下，节省达到 **89%**（GPT-5.2）、**88%**（Claude Sonnet 4.5）、**54%**（GPT-4o）。 |

## 📦 5. 批处理与 Flex：非紧急工作半价

三大厂商的批处理请求都收取**半价**。适合项目群管理的场景：每个项目群的每周状态报告、会议和工单的隔夜摘要、批量风险打标、积压事项重新评分。早上 7 点要用的东西，前一晚就可以提交。

- 工作原理：一个任务里包含多个请求，提交后轮询直到完成，用自己的 ID 匹配结果。
- 可与提示词缓存叠加，适用于共享的长模板。
- 仅限 API：交互式智能体（Claude Code、Codex、Gemini CLI）是实时运行的。

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "价格占正常输入价格的百分比"
  x-axis ["缓存读取", "批处理", "Flex"]
  y-axis "百分比" 0 --> 100
  bar [10, 50, 50]
```

| 数字 | 来源 |
|---|---|
| 缓存读取约为正常价的 **10%**（因模型而异，低至 2.5%） | [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 持续更新文档 |
| 批处理 = 正常价的 **50%** | [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 持续更新文档 |
| 同步调用中 Flex = 批处理价（**50%**） | [OpenAI: Flex processing](https://developers.openai.com/api/docs/guides/flex-processing) · 📄 持续更新文档 |

| 设置或做法 | 效果与来源 |
|---|---|
| 批处理（Anthropic） | 成本降低 **50%**；单批最多 **100,000** 个请求或 **256 MB**；多数在 **1 小时**内完成；结果保留 **29 天**。不适用于零数据保留：批处理敏感转录文本前需先核实政策。[Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 持续更新文档 |
| 批处理 API（OpenAI） | 成本降低 **50%**，有独立的排队 Token 限额，**24 小时**周转，`.jsonl` 格式输入。[OpenAI: Batch API](https://developers.openai.com/api/docs/guides/batch) · 📄 持续更新文档 |
| Flex 处理（OpenAI） | 同步调用按批处理价计费，速度较慢，容量紧张时可能返回 429。GPT-6.2 Astra 或 GPT-6.2 Sol 不支持，OpenAI 表示未来模型也不会加入。[OpenAI: Flex processing](https://developers.openai.com/api/docs/guides/flex-processing) · 📄 持续更新文档 |
| 后台模式（OpenAI，11/17/26 新增） | 在最新模型上取代 Flex：**2 小时**窗口比标准价低 **30%**，**8 小时**窗口低 **40%**，适用于 GPT-6.3 Astra、GPT-6.2 Astra、GPT-6.2 Sol、GPT-6.1 Terra、GPT-6 Luna。窗口是目标而非保证。[OpenAI: Background mode](https://developers.openai.com/api/docs/guides/background) · 📄 持续更新文档 |
| Gemini 批处理 API（Google） | 标准成本的 **50%**，目标周转 **24 小时**；支持内联请求或 JSONL 文件。[Google: Gemini Batch API](https://ai.google.dev/gemini-api/docs/batch-mode) · 📄 持续更新文档 |

## 🧹 6. 长时间智能体会话中的上下文管理

| 设置或做法 | 效果与来源 |
|---|---|
| 上下文编辑（Anthropic） | 输入超过触发阈值后清除旧的工具结果（可选同时清除旧的思考内容）。清除会在该点中断缓存：应按较大块清除，而非每轮都清。[Anthropic: Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing) · 📄 持续更新文档 |
| 压缩（Compaction，Anthropic） | 对话超过 Token 阈值后，服务端对早期对话轮次做摘要。[Anthropic: Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction) · 📄 持续更新文档 |
| 消息线程，`message-threads-2026-08-12`（Anthropic） | Beta 功能：API 在服务端保留长对话，之后每个请求只需发送新消息，在 500K 至 1M Token 的 Claude Code 请求上，将首 Token 时间中位数缩短约 **35%**。Token 用量和计费不变；它不会替你缓存提示词；线程在最后一次请求后 **5 分钟**过期。[Claude: Make long-running agents faster with message threads](https://claude.com/resources/articles/message-threads) · 📅 11/2/26 · [Anthropic: Message threads](https://platform.claude.com/docs/en/build-with-claude/message-threads) · 📄 持续更新文档 · [Anthropic: release notes](https://docs.anthropic.com/en/release-notes/api) · 📅 11/2/26 |
| 自动压缩触发点（Claude Code） | 在多数当前 1M 上下文模型上，默认值已改为接近 **400K Token**（正在逐步推广）；`/autocompact 1M` 可恢复完整窗口。已超过 400K 的恢复会话在压缩前仍保持 1M；Desktop/云端计划任务和自托管会话保持 1M。[Claude Code: Model configuration](https://code.claude.com/docs/en/model-config#sessions-that-run-past-400k-on-auto) · 📄 持续更新文档 [Claude Code changelog](https://code.claude.com/docs/en/changelog) · 📄 持续更新文档 |
| `context_management` / `compact_threshold`（OpenAI） | Responses API 设置项；返回一个加密的压缩条目。[OpenAI: Compaction](https://developers.openai.com/api/docs/guides/compaction) · 📄 持续更新文档 |
| `previous_response_id`（OpenAI） | 串联多轮对话，但每个更早的输入 Token 仍照常计费：它省的是代码，不是 Token。[OpenAI: Migrate to the Responses API](https://developers.openai.com/api/docs/guides/migrate-to-responses) · 📄 持续更新文档 |

## 🟠 7. Claude Code 设置

| 设置或做法 | 效果与来源 |
|---|---|
| `/clear` / `/compact <要保留的内容>` | 在不相关任务之间清空（过时的上下文每条消息都会重发）；压缩时附上重点说明。简单任务降低推理强度（思考 Token 按输出计费）。[Manage costs effectively](https://code.claude.com/docs/en/costs) · 📄 持续更新文档 |
| 子智能体 + `model: haiku` | 把冗长输出（测试、文档、日志）隔离在主上下文之外；简单子智能体任务用 Haiku。 |
| `/effort low\|medium\|high\|xhigh\|max`、`CLAUDE_CODE_EFFORT_LEVEL` | 设置推理强度。在 `/effort` 后输入的档位会保存为该模型的默认值（`max` 只在当前会话有效）；环境变量优先于它，也优先于子智能体的推理强度。[Model configuration](https://code.claude.com/docs/en/model-config) · 📄 持续更新文档 |
| `/model opusplan` | 规划模式用 Opus，执行用 Sonnet。每次进入或退出规划模式，下一次请求都会重新建立缓存。 |
| 每个子智能体的 `model:`、`CLAUDE_CODE_SUBAGENT_MODEL` | `haiku`、`sonnet`、`opus`、`fable` 或 `inherit`。环境变量只是后备值：Claude 指定的模型或 `model:` 字段优先，内置的 Explore 和 Plan 也不受影响。<br>`CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`（v2.1.257+）可将其应用到几乎所有子智能体。<br>如果主会话使用 Haiku，设为 `sonnet` 可能会增加费用，因为原本使用 Haiku 的子智能体会改用 Sonnet。[Subagents](https://code.claude.com/docs/en/sub-agents) · 📄 持续更新文档 |
| 带 `Read(...)` 的 `permissions.deny` | 阻止 Claude 的文件工具读取匹配的文件，也可以阻止它能识别的命令，如 `cat`、`tail`（类 gitignore 模式，如 `Read(./.env)`）。同时也会阻止 Edit 和 Write。<br>它不是安全边界：`grep -r` 或脚本仍可读取这些文件。[Settings](https://code.claude.com/docs/en/settings) · 📄 持续更新文档 |
| `MAX_THINKING_TOKENS` | 设置固定的思考预算；自适应推理模型会忽略该数值。<br>`0` 只能在允许关闭思考的模型上生效，对 Opus 5.5 及以上、Sonnet 5.5 及以上、Haiku 5.5 和 Fable 无效：请改为降低推理强度。[Environment variables](https://code.claude.com/docs/en/env-vars) · 📄 持续更新文档 |
| `CLAUDE_CODE_SUBAGENT_EFFORT` | 为没有自行设置推理强度的子智能体指定推理强度；需要 v2.1.315+。 |
| `promptCacheTtl` / `subagentPromptCacheTtl`，v2.1.242+ | 将主对话或其余部分（子智能体、工作流、压缩）强制设为 1 小时或 5 分钟缓存。使用 API 密钥或云服务商的用户：设置 `promptCacheTtl: 1h` 以保留较长的 TTL，否则在 Claude 订阅的套餐用量之外，Claude Code 默认只有 5 分钟。<br>如果你在 5 到 60 分钟后返回会话，1 小时缓存可以省钱；如果从不停顿这么久，反而更贵：1 小时缓存的写入费用是基础输入价的 **2 倍**，5 分钟缓存是 **1.25 倍**。[Claude Code docs: How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) · 📄 持续更新文档 |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | 将自动压缩触发点设为 **100,000** 或更多 Token（`200k` 等后缀需 v2.1.304+）；`/autocompact` 是对应的单会话设置。 |
| CLAUDE.md 作用域 | CLAUDE.md 每次会话都会加载：应保持简短；`.claude/rules/` 中的路径限定规则仅在匹配文件时加载。[Memory (CLAUDE.md)](https://code.claude.com/docs/en/memory) · 📄 持续更新文档 |
| 技能（Skill） | 前期只加载简短描述；技能被使用时才加载完整指令。[Skills](https://code.claude.com/docs/en/skills) · 📄 持续更新文档 |
| 工具搜索，`ENABLE_TOOL_SEARCH` | 默认开启：推迟加载 MCP 工具定义，按需加载。[MCP: configure tool search](https://code.claude.com/docs/en/mcp) · 📄 持续更新文档 |
| `PostToolUse` 钩子 | 可以在冗长的工具结果进入上下文之前，用精简版本替换它。请保持该工具的输出结构，否则 Claude 可能收到未精简的结果。[Hooks](https://code.claude.com/docs/en/hooks) · 📄 持续更新文档 |
| Code Mode（11/12/26 新增） | 实验性功能，默认关闭：让 Claude 编写 JavaScript，一步完成多次工具调用，并行执行命令，只返回它需要的那部分输出。[Code Mode](https://code.claude.com/docs/en/code-mode) · 📄 持续更新文档 |
| `anthropic/maxResultSizeChars`（2.1.346，12/11/26） | 超过 **50,000 字符**的后台 MCP 工具结果现会被保存到文件以减少上下文占用；工具可自行提高此限额。[Claude Code changelog](https://code.claude.com/docs/en/changelog) · 📄 持续更新文档 |
| 规划/执行模型拆分 | 常见做法：用 Opus 规划，用 Sonnet 执行（Opus 的每 Token 标价是 Sonnet 的 2 倍）；Haiku 用于快速查询、简单编辑和高频脚本化运行。[Claude Help Center: Models, usage, and limits](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code) · 📄 持续更新文档 |

**实践者文章**

| 来源 | 发现 |
|---|---|
| [Jon Hjerpbakk: My 10 ways to save tokens in Claude Code](https://hjerpbakk.com/blog/2026/11/17/top-10-ways-to-save-tokens) · 📅 11/17/26 | 根据自己的日志：仅把子智能体改为 Sonnet 就能省下约 **$1,600**。 |
| [Streaver: Reduce Claude Code token usage with subagents](https://streaver.com/insights/blogs/reduce-claude-code-token-usage) · 📅 10/20/26 | 三档分工：Haiku 负责读取和抓取，Sonnet 按精确规格执行，Opus 负责规划、评判和编排。 |
| [Systima: Claude Code vs OpenCode token overhead](https://systima.ai/blog/claude-code-vs-opencode-token-overhead) · 📅 7/12/26 | Claude Code 约 **33,000** 个启动 Token 中，大约 **24,000** 个是工具定义。<br>再加 5 个中等规模的 MCP 服务器会额外增加 **5,000 到 7,000** 个。 |
| [wmedia.es: Pick the right Claude Code model (and when to use opusplan)](https://wmedia.es/en/tips/claude-code-choose-right-model) · 📅 3/2/26 | 关于何时值得为 `opusplan` 多付规划成本的指南。 |
| [AutoScout24 Tech: 3 simple techniques to reduce token consumption](https://tech.autoscout24.com/blog/posts/3-techniques-to-reduce-token-consumption-claude-code-codex/) · 📅 6/22/26 | RTK，一个 `PreToolUse` 钩子，在噪声较大的命令输出到达模型前先行精简：其测试中开发循环输出减少 **60% 至 90%**，同时保留了那条失败的断言。 |
| [JetBrains: rtk Claude Code token savings, a skill trial benchmark](https://blog.jetbrains.com/ai/2026/07/rtk-claude-code-token-savings/) · 📅 7/20/26 | 一项配对的 86 任务基准测试发现，rtk 宣称的 60%-90% 节省并未体现在成本上：低强度下每任务反而**多花 7.6%**（p=0.004），高强度下持平。<br>原因：rtk 只压缩"新输入"Token，而这部分几乎没变（+3.2%，不显著）；缓存重读本来就已按十分之一的价格计费。 |
| [MindStudio: Claude Code's Code Mode, does it actually save tokens?](https://www.mindstudio.ai/blog/claude-code-mode-token-savings-test) · 📅 11/25/26 | 实测，4 个任务：原始输入 Token 下降约 **35%**，若按缓存 Token 的实际（更低）成本折算，则约为 **17%**。<br>节省的大部分来自消息开销（工具列表约 60K Token，对比约 38K Token），而非任务执行本身；**5 次运行中有 3 次**更慢，其中一项任务因派生了 100 多条 shell 命令，耗时从 27 秒变成 3 分钟。准确率未变。 |

## 🔧 8. Codex CLI 设置

| 设置或做法 | 效果与来源 |
|---|---|
| `model_reasoning_effort` / `plan_mode_reasoning_effort` | 档位：`low`、`medium`、`high`、`xhigh`、`max` 或 `ultra`（是否可用取决于模型/客户端）；规划模式有自己的覆盖设置。[Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) · 📄 持续更新文档（已从 developers.openai.com/codex 迁移） |
| `model_verbosity` | 回复长度：`low`、`medium` 或 `high`。现有大多数模型的默认值已经是 `low`。 |
| `model_auto_compact_token_limit` / `model_auto_compact_token_limit_scope` | 达到此大小时自动压缩历史；默认值为上下文窗口的 90%。[Codex source](https://github.com/openai/codex/blob/main/codex-rs/protocol/src/openai_models.rs) · 📄 持续更新文档<br>scope 默认为 `total`；`body_after_prefix` 只计算带入当前窗口的前缀之后新增的部分。 |
| `tool_output_token_limit` | 每条工具结果在历史中最多保留多少 Token。默认值为 **10,000** 个，因此只有设得更低才能节省。 |
| `--profile <name>` | 从独立文件（`$CODEX_HOME/<name>.config.toml`）中选取一个配置档案。 |
| `/status`、`/compact`、`/new` | 显示模型和 Token 用量、按需摘要、开启全新会话。[Codex slash commands](https://learn.chatgpt.com/docs/developer-commands) · 📄 持续更新文档（已从 developers.openai.com/codex 迁移） |
| `project_doc_max_bytes`（默认 **32 KiB**） | AGENTS.md 文件每次会话都会读取，此项限制的是所有文件的合计大小：应保持精简。[AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · 📄 持续更新文档（已从 developers.openai.com/codex 迁移） |
| `AGENTS.override.md`（新增） | 替换同一目录中的 AGENTS.md，而无需修改它；其他目录中的文件仍会加载。 |
| 5 小时/每周限额 | 用量受这些限额约束，因套餐而异。[Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) · 📄 持续更新文档 |

**实践者文章**

| 来源 | 发现 |
|---|---|
| [Codex Knowledge Base: Configuration anti-patterns](https://codex.danielvaughan.com/2026/06/12/codex-cli-configuration-anti-patterns-twelve-settings-mistakes-tokens-sandbox-agent-performance/) · 📅 6/12/26 | **十二**种浪费 Token 的设置误区，例如在大型代码库上让 `tool_output_token_limit` 和 `compact_prompt` 保持默认值。该文将上限设为 `8000`，低于默认的 10,000。 |
| [Codex Knowledge Base: Token overhead and tuning tactics](https://codex.danielvaughan.com/2026/04/08/codex-cli-performance-optimization/) · 📅 4/8/26 | 一套完整的预算设置示例：`model_auto_compact_token_limit = 64000`，`tool_output_token_limit = 12000`。第二个值高于目前默认的 10,000。 |
| [Codex Knowledge Base: Reasoning effort tuning](https://codex.danielvaughan.com/2026/03/27/reasoning-effort-tuning/) · 📅 3/27/26 | 规划用高强度、执行用低强度的配置示例。 |

## 🤖 9. 其他智能体：Gemini CLI 和 GitHub Copilot

Google 的 [Antigravity CLI](https://antigravity.google/blog/introducing-google-antigravity-cli/) 于 **5/19/26** 取代了 Gemini CLI；下列设置仍适用于现已成为旧版工具的 Gemini CLI（[08-models-for-program-management.md](08-models-for-program-management.md#-a6-google-geminiantigravity-cli-agy)）。

| 设置或做法 | 效果与来源 |
|---|---|
| `model.compressionThreshold`（默认 **0.5**） | 触发 Gemini CLI 自动压缩的上下文占比。[Gemini CLI: Configuration](https://geminicli.com/docs/reference/configuration) · 📄 持续更新文档 |
| `/compress` | 用摘要替换聊天历史。[Gemini CLI: Commands](https://geminicli.com/docs/reference/commands) · 📄 持续更新文档 |
| 自动模型选择（GitHub Copilot） | 付费套餐优惠 **10%**；沿缓存边界路由，避免额外缓存成本。[GitHub Copilot: Auto model selection](https://docs.github.com/en/copilot/concepts/models/auto-model-selection) · 📄 持续更新文档 |
| Copilot Fusion（GitHub Copilot） | 一个运行时路由器，同时选择执行模式（单模型、廉价草稿配裁判、或多模型互评）以最低成本满足质量标准。自 **10/28/26** 起在所有 Copilot 套餐上全面可用（[GitHub Changelog](https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/) · 📅 10/28/26）。截至 **12/31/26**，付费套餐使用 Fusion 时，在以 GitHub AI Credits（每个 **$0.01**，[GitHub: 模型与定价](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)，已取代高级请求倍数）按 Token 计费的基础上，额外优惠模型成本 **30%**。[GitHub Copilot: Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) · 📄 持续更新文档 |
| Copilot Fusion 基准测试（GitHub） | Fusion Max 在 Artificial Analysis Coding Agent Index 上排名**第 1**，每任务成本约为 Claude Code（Opus 5.5，max 档）的 **1/3**。<br>在 Terminal-Bench 4.1 上：解决率 **71.2%**，成本比 Fable 5.2 低 **88%**，比 Opus 5.5 低 **57%**。[GitHub Blog: Copilot Fusion](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) · 📅 12/7/26 |
| 决策模型（GitHub Copilot，SDK/CLI） | 公开预览：一次性回答多达 **32** 个结构化的是/否题、选择题或打分题，每个答案附带概率，而非走完整对话轮次。适合廉价、高频的路由决策。[GitHub Changelog](https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/) · 📅 12/12/26 |

## 💬 10. 聊天应用：Claude、ChatGPT、Gemini、Microsoft 365 Copilot

各处原理相同：每条消息都会重新读取整个对话，工具、附件和深度思考都会增加消耗。

| 设置或做法 | 效果与来源 |
|---|---|
| 会话与每周限额（Claude） | 会话限额在你发第一条消息后 **5 小时**重置，另有每周限额；claude.ai、Claude Code 和 Claude Desktop 共享同一限额。用量取决于对话长度/复杂度、所用功能、模型和推理强度；工具和连接器较为耗 Token。[Claude: How usage and length limits work](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · 📄 持续更新文档 |
| 项目知识库 | 把常用文档放在这里：复用内容会被缓存，计费更少。把相关问题合并到一条消息中批量提出；发送前先检查提示词，避免追问。[Claude: Usage limit best practices](https://support.claude.com/en/articles/9797557-usage-limit-best-practices) · 📄 持续更新文档 |
| 项目检索 | 付费套餐会自动把大型项目知识库切换为检索方式，容量最高扩展 **10 倍**。[Claude: What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects) · 📄 持续更新文档 |
| 编辑而非回复 | 编辑会从该处以干净的上下文重新开始，而不是追加一轮纠正消息。[bswen](https://docs.bswen.com/blog/2026-03-27-claude-edit-vs-reply/) · 📅 3/27/26 |
| 用量影响因素（ChatGPT Business） | 取决于模型、任务规模、推理强度和实际完成的工作量。[ChatGPT Business: Models and limits](https://help.openai.com/en/articles/12003714-chatgpt-business-models-and-limits) · 📄 持续更新文档 |
| 基于算力的限额（Gemini） | 每 **5 小时**刷新一次，另有每周上限；长对话、媒体生成和 Deep Research 消耗更多。新话题应开新对话，这样 Gemini 不会重读长历史。[Gemini Apps: Limits and feature availability](https://support.google.com/gemini/answer/16275805?hl=en) · 📄 持续更新文档 |
| Researcher 和 Analyst（Microsoft 365 Copilot） | 被标为"高用量"，有各自独立的限额：应留给真正需要深度研究的工作。[Microsoft: How AI usage works across Microsoft 365 subscriptions](https://support.microsoft.com/en-us/microsoft-365-copilot/ai-credits-and-limits-for-microsoft-365-subscriptions) · 📄 持续更新文档 |

## 🔄 11. 应用与流水线：路由、检索、压缩、缓存

**模型路由**

| 设置或做法 | 效果与来源 |
|---|---|
| raven-1（LangChain），低成本智能体轨迹评估 | 内部基准测试：以 **1/450** 的成本达到 Opus 5.5 评估准确率的 **90%**；可处理长达 **5M Token** 的轨迹，使生产环境中监控每一条轨迹成为可能。[LangChain: How we built raven-1](https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories) · 📅 12/16/26 |
| Auto Router | 为每条提示词自动选择模型，不收取额外费用。[OpenRouter: Auto Router](https://openrouter.ai/docs/guides/routing/routers/auto-router) · 📄 持续更新文档 |

**少发送：转换、检索、压缩**

| 设置或做法 | 效果与来源 |
|---|---|
| Microsoft MarkItDown | 在文本到达模型前，把 PDF、Word、PowerPoint、Excel 和 HTML 转换为 Markdown。[Microsoft MarkItDown](https://github.com/microsoft/markitdown) · 📄 持续更新文档 |
| Docling | 文档转换工具，对表格和版面处理能力强，适合扫描件和复杂 PDF。[Docling](https://github.com/docling-project/docling) · 📄 持续更新文档 |
| 分块策略 | 按 **512 Token** 的递归切分得分最高（**69%**）；语义分块得分 **54%**，且摄入成本最高。[premai: RAG chunking strategies, 2026 benchmark](https://www.premai.io/blog/rag-chunking-strategies-the-2026-benchmark-guide/) · 📅 3/17/26 |
| Microsoft LLMLingua | 提示词压缩最高达 **20 倍**，在其自有基准上质量损失很小。[Microsoft LLMLingua](https://github.com/microsoft/LLMLingua) · 📄 持续更新文档 |
| TOON（Token-Oriented Object Notation） | 面向 LLM 提示词的 JSON 数据无损编码，可直接替换：在该项目自己的 244 题检索基准上（4 个模型），JSON 的 **4,308** 个 Token 降至 TOON 的 **2,474** 个（约少 **43%**），准确率略高（**72.2%** 对 **71.4%**）。<br>最适合结构统一的表格型数据；嵌套很深或结构不统一的数据用普通 JSON 更好。[toon-format/toon](https://github.com/toon-format/toon) · 📄 持续更新文档 |
| 提示词压缩结果 | 端到端加速最高达 **18%**，质量在统计上无明显变化；超出匹配的提示词长度/硬件窗口时，额外开销会抵消收益。[Prompt compression in the wild (arXiv 2604.02985)](https://arxiv.org/abs/2604.02985) · 📅 4/3/26 |
| 用文件行号指针代替完整代码（智能体编码） | 用简短的文件/行号描述代替反复搜索后又丢弃的文件读取，使 Token 下降 **55.5%**（Claude Code）至 **71.3%**（Oh My Pi），成本降低 **48% 至 59.3%**。<br>测试集：9 个项目，2 个模型；收益随智能体需要搜索的量增大而增大。[HOL: How to reduce LLM token costs](https://hol.org/blog/reduce-llm-token-costs) · 📅 12/11/26 |
| Spanner 代码图（SpannerCG，Google） | 开源代码图索引器和 MCP 工具（可接入 Claude Code、Google Antigravity、OpenAI Codex）：智能体在写代码之前，常把 **40% 至 60%** 的轮次和 Token 花在搜索代码上。<br>在大型多文件仓库上的内部基准测试：Token 最多减少 **50%**，工具调用最多减少 **65%**；仓库只需索引一次，所有开发者受益。[Google Cloud Blog: Reduce your AI spend and accelerate coding agent development with Spanner Graph](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner) · 📅 12/18/26 |

**复用答案**

| 设置或做法 | 效果与来源 |
|---|---|
| 定时审查的内容检查点 | 调用模型之前，先把被监控文件的内容指纹（Git 可用 `git rev-parse REV:path`）与上次成功审查的指纹对比。如果只是无关提交，或历史被改写但文件内容相同，就可以跳过模型调用。内容有变化时才审查，失败的审查保持待处理，新内容的发现另行安排。 |
| Redis LangCache | 托管式语义缓存：API 成本最高降低 **90%**，缓存命中最高提速 **15 倍**。[Redis LangCache (MarkTechPost)](https://www.marktechpost.com/2026/09/10/meet-redis-langcache-a-managed-semantic-cache-that-cuts-llm-api-costs-by-up-to-90-and-returns-cache-hits-up-to-15x-faster/) · 📅 9/10/26 |
| GPTCache | 开源语义缓存，支持可插拔的向量嵌入和向量数据库。[GPTCache](https://github.com/zilliztech/GPTCache) · 📄 持续更新文档 |

## 📏 12. 前后对比测量

| 设置或做法 | 效果与来源 |
|---|---|
| `npx ccusage@latest daily` | 汇总所有检测到的智能体 CLI；单独查看用 `npx ccusage@latest claude daily` 或 `npx ccusage@latest codex daily`。只读取本地数据。[ccusage](https://github.com/ccusage/ccusage) · 📄 持续更新文档 |
| Usage and Cost API | 按模型、工作区和 API 密钥生成 Token 和成本报告（旧版 API；Anthropic 建议新集成改用处于测试阶段的新版 Usage and Cost Analytics API）。[Anthropic: Usage and Cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-api) · 📄 持续更新文档 |
| 预算与支出上限 | 可部署在任意厂商前面，按密钥、按用户、按团队设置支出上限。[LiteLLM: Budgets and spend limits](https://docs.litellm.ai/docs/proxy/budgets) · 📄 持续更新文档 |
| 追踪（Tracing） | 开源追踪工具，支持按调用的 Token 和成本跟踪。[Langfuse](https://langfuse.com/docs) · 📄 持续更新文档 |

## 🎬 13. 视频

28 个关于削减 Claude Code、Codex 和 API Token 支出的视频，按从新到旧排序，见 [10：Token 与成本节省](10-learn-videos-and-courses.md#-token-与成本节省)。

⬅ [08 模型](08-models-for-program-management.md) · [返回目录](README.md) · [10 学习](10-learn-videos-and-courses.md) ➡
