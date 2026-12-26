# 💰 토큰 절약: 결과를 바꾸는 곳에만 토큰을 씁니다

아래 기법은 토큰, 비용, 사용 한도 소모 중 하나 이상을 줄일 수 있습니다. 도입하기 전에 완료된 작업당 비용과 품질을 확인하세요. 측정해 보니 비용이 늘거나 품질이 떨어진 사례도 몇 건 있으며, 그 사례도 함께 실었습니다. 유형별로 묶었고 각각 출처를 달았습니다. 매일 갱신합니다.

## 🎯 한눈에 보기

| 핵심 내용 | 출처 |
|---|---|
| **캐시 읽기**는 대부분 모델에서 일반 입력의 **0.1배**, Opus와 Sonnet 5.5에서는 **0.05배**, Fable과 Mythos 5.1, 5.2에서는 **0.025배** | [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 상시 갱신 문서 |
| **배치 처리**는 Anthropic, OpenAI, Google 모두에서 **50% 할인**됩니다 | [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 상시 갱신 문서 |
| 프롬프트 캐싱으로 한 프로덕션 에이전트의 입력 비용이 **77%** 줄었습니다(캐시 적중률 **85.8%**) | [Deriv](https://derivai.substack.com/p/prompt-caching-production-ai-agent-costs) · 📅 7/22/26 |
| 추론 노력(effort)을 High에서 xHigh로 높이자 첫 시도 성공률이 **28%에서** **89%로** 올랐고, 비용은 **9~29%** 더 들었습니다 | [Codex Knowledge Base](https://codex.danielvaughan.com/2026/07/06/reasoning-effort-not-tool-access-first-try-reliability-agentic-code-generation-codex-cli-reasoning-configuration/) · 📅 7/6/26 |
| Claude Code 시작 토큰 약 **33,000**개 중 약 **24,000**개는 MCP 서버를 하나도 연결하기 전부터 도구 정의가 차지합니다 | [Systima](https://systima.ai/blog/claude-code-vs-opencode-token-overhead) · 📅 7/12/26 |

**가장 빠른 방법:** [1번 섹션](#-1-글로벌-규칙에-적용하기claude-code와-codex)의 프롬프트를 Claude Code나 Codex에 붙여넣으세요. 이 페이지를 읽고 글로벌 규칙을 대신 업데이트해 줍니다.

이 페이지의 모든 출처: [references.md](references.md#09--토큰-절약-결과를-바꾸는-곳에만-토큰을-씁니다).

## 📑 목차

- [기법별 절감 폭](#-기법별-절감-폭)
- [실제 절감 사례: 누가 얼마나 줄였나](#-실제-절감-사례-누가-얼마나-줄였나)
1. [글로벌 규칙에 적용하기(Claude Code와 Codex)](#-1-글로벌-규칙에-적용하기claude-code와-codex)
2. [가장 많이 절약되는 10가지 규칙](#-2-가장-많이-절약되는-10가지-규칙)
3. [작업별로 모델과 추론 수준 선택하기](#-3-작업별로-모델과-추론-수준-선택하기)
4. [프롬프트 캐싱](#-4-프롬프트-캐싱)
5. [배치와 플렉스: 급하지 않은 작업은 반값](#-5-배치와-플렉스-급하지-않은-작업은-반값)
6. [장시간 에이전트 세션의 컨텍스트 관리](#-6-장시간-에이전트-세션의-컨텍스트-관리)
7. [Claude Code 설정](#-7-claude-code-설정)
8. [Codex CLI 설정](#-8-codex-cli-설정)
9. [다른 에이전트: Gemini CLI와 GitHub Copilot](#-9-다른-에이전트-gemini-cli와-github-copilot)
10. [채팅 앱: Claude, ChatGPT, Gemini, Microsoft 365 Copilot](#-10-채팅-앱-claude-chatgpt-gemini-microsoft-365-copilot)
11. [앱과 파이프라인: 라우팅, 검색, 압축, 캐싱](#-11-앱과-파이프라인-라우팅-검색-압축-캐싱)
12. [전후 측정하기](#-12-전후-측정하기)
13. [동영상](#-13-동영상)

## 📉 기법별 절감 폭

같은 작업, 더 낮은 정가. 막대그래프는 이 페이지 전반에서 쓰인, 출처가 있는 "정상가 대비 가격 비율" 수치입니다.

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "같은 작업의 비용, 정가 대비 %"
  x-axis ["캐시 읽기", "배치", "플렉스", "백그라운드 2시간", "백그라운드 8시간", "Fusion 프로모션"]
  y-axis "정가 대비 퍼센트" 0 --> 100
  bar [10, 50, 50, 70, 60, 70]
```

| 수치 | 출처 |
|---|---|
| 캐시 읽기 ≈ 일반 입력의 **10%** | [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 상시 갱신 문서 |
| 배치 = 일반가의 **50%** | [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 상시 갱신 문서 |
| 플렉스 = 동기 호출에서 **50%**(배치 요금) | [OpenAI: Flex processing](https://developers.openai.com/api/docs/guides/flex-processing) · 📄 상시 갱신 문서 |
| 백그라운드 모드, 2시간 처리 기한 = 표준가의 **70%**(**30%** 할인) | [OpenAI: Background mode](https://developers.openai.com/api/docs/guides/background) · 📅 11/17/26 |
| 백그라운드 모드, 8시간 처리 기한 = 표준가의 **60%**(**40%** 할인) | [OpenAI: Background mode](https://developers.openai.com/api/docs/guides/background) · 📅 11/17/26 |
| Copilot Fusion 프로모션(12/31/26까지) = 일반가의 **70%**(**30%** 할인) | [GitHub Copilot: Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) · 📄 상시 갱신 문서 |

**누적 적용 예시: 월 $1,000 청구액에 기법을 차례로 적용**

여기 제시된 비중은 예시일 뿐 실측치가 아니며, 위의 출처 있는 할인율에 적용한 것입니다. 각 단계의 절감은 남은 비용에 곱해지는 방식이며, 앞 단계의 절감률에 단순히 더해지지 않습니다.

| 단계 및 전제 | 누적 비용(기준 대비 %) |
|---|---|
| 기준선: 전부 플래그십 모델, 동기 호출, 매 턴마다 전체 컨텍스트 재전송 | **$1,000**(100%) |
| **알맞은 모델 등급:** 물량의 50%를 플래그십 요금의 약 **10%인** 소형 모델로 이전([3번 섹션](#-3-작업별로-모델과-추론-수준-선택하기)) | 50% + 50%×10% = **$550**(55.0%) |
| **프롬프트 캐싱:** 남은 토큰의 40%가 반복되는 접두부이며, 캐시 읽기는 일반가의 **10%**([4번 섹션](#-4-프롬프트-캐싱)) | 55.0%×(1 − 0.4×0.9) = **$352**(35.2%) |
| **급하지 않은 작업은 배치:** 남은 작업의 30%가 급하지 않으며, 배치로 **50%** 할인([5번 섹션](#-5-배치와-플렉스-급하지-않은-작업은-반값)) | 35.2%×(1 − 0.3×0.5) = **$299**(29.9%) |
| **컨텍스트 트리밍:** 지출의 20%를 차지하는 검색/탐색용 읽기를 절반으로 줄이며, 이는 HOL이 해당 작업에서 실측한 **48%에서 59%의** 비용 절감과 일치합니다([HOL](https://hol.org/blog/reduce-llm-token-costs) · 📅 12/11/26) | 29.9%×(1 − 0.2×0.5) = **$269**(26.9%) |

최종 결과: 기준선 **$1,000**에서 약 **$269**로, 이 페이지에 나온 네 가지 기법을 누적 적용해 약 **73%를** 절약했습니다.

```mermaid
flowchart TD
  A[작업] --> B{급한가?}
  B -- 아니요 --> C[배치 또는 백그라운드<br/>30%에서 50% 할인]
  B -- 예 --> D{반복되는 접두부<br/>또는 장시간 세션인가?}
  D -- 예 --> E[프롬프트 캐싱<br/>캐시 읽기 ~10%]
  D -- 아니요 --> F{최상위 모델<br/>품질이 필요한가?}
  F -- 아니요 --> G[더 작은 모델<br/>흔히 40배 저렴]
  F -- 예 --> H{장시간 에이전트<br/>세션인가?}
  H -- 예 --> I[컨텍스트 트리밍/압축<br/>반복 읽기 절감]
  H -- 아니요 --> J[플래그십 모델<br/>정가 지불]
```

| 기법 | 절감 및 출처 |
|---|---|
| 프롬프트 캐싱(캐시 읽기) | 일반 입력 대비 **90%** 할인, 일부 현행 모델에서는 최대 **97.5%까지**. [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 상시 갱신 문서 |
| 배치 처리 | **50%** 할인, 3대 벤더 모두 동일. [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 상시 갱신 문서 |
| 플렉스 처리(OpenAI) | 동기 호출에서 **50%** 할인(배치 요금), 속도는 느리고 429 오류가 날 수 있음. [OpenAI: Flex processing](https://developers.openai.com/api/docs/guides/flex-processing) · 📄 상시 갱신 문서 |
| 백그라운드 모드(OpenAI) | **30%** 할인(2시간 처리 기한)에서 **40%** 할인(8시간 처리 기한)까지. [OpenAI: Background mode](https://developers.openai.com/api/docs/guides/background) · 📅 11/17/26 |
| 더 작은 모델로 라우팅 | 입력 비용 **40배** 저렴: Claude Opus 5.5 **$4** 대 Haiku 5.5 **$0.10**(100만 토큰당). [Anthropic: Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 상시 갱신 문서 |
| 프롬프트 압축(LLMLingua) | 자체 벤치마크 기준 최대 **20배** 압축, 품질 저하는 미미. [Microsoft LLMLingua](https://github.com/microsoft/LLMLingua) · 📄 상시 갱신 문서 |
| 컨텍스트 편집/압축 | 입력이 임계값을 넘으면 오래된 도구 결과를 지움, 그 시점에서 캐시가 끊김. [Anthropic: Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing) · 📄 상시 갱신 문서 |
| Copilot Fusion(GitHub) | 토큰당 과금에 더해 **12/31/26**까지 모델 비용 **30%** 할인. [GitHub Copilot: Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) · 📄 상시 갱신 문서 |

## 🏅 실제 절감 사례: 누가 얼마나 줄였나

마케팅 주장이 아니라, 구체적인 "적용 전 -> 적용 후" 수치가 있는 공개 엔지니어링 후기와 논문입니다. 모든 기법이 성과를 내는 것은 아닙니다. JetBrains는 **60~90%** 절감을 내세운 도구에서 낮은 effort일 때 오히려 **+7.6%** 비용 증가를, 높은 effort일 때는 변화가 없음을 측정했습니다(아래 JetBrains 행). 각각의 상세 내용은 아래 해당 번호 섹션에 있습니다.

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "절감된 비용, 각 사례 기준선 대비 최고 보고치 %"
  x-axis ["Deriv", "ProjectDisc.", "arXiv 에이전트", "HOL 포인터", "MSR TokenEcon", "arXiv 예산 경고"]
  y-axis "퍼센트" 0 --> 100
  bar [77, 70, 89, 59, 30.9, 31]
```

| 주체와 내용 | 결과 및 출처 |
|---|---|
| Deriv, 프로덕션 AI 에이전트, 반복 접두부에 프롬프트 캐싱 적용 | 캐시 적중률 **85.8%에서** 입력 토큰 비용 **77%** 감소. [Deriv](https://derivai.substack.com/p/prompt-caching-production-ai-agent-costs) · 📅 7/22/26 |
| ProjectDiscovery, 보안 도구, 프롬프트 캐싱 | 전체 LLM 비용 **59%** 감소, 최근 측정 10일간은 **70%** 감소. [ProjectDiscovery](https://projectdiscovery.io/blog/how-we-cut-llm-cost-with-prompt-caching) · 📅 4/9/26 |
| arXiv 연구, 웹 리서치 에이전트 세션 500건 이상, 캐싱 | API 비용 **41%에서 80%** 감소, 첫 토큰 응답 시간(time-to-first-token) **13%에서 31%** 단축; 50K 토큰 프롬프트에서는 비용 절감이 최대 **89%**(GPT-5.2). [arXiv 2601.06007](https://arxiv.org/abs/2601.06007) · 📅 1/31/26 |
| HOL, 2개 모델에 걸친 코딩 에이전트 프로젝트 9건, 파일 전체 읽기 대신 파일/라인 포인터 사용 | 토큰 **55.5%**(Claude Code)에서 **71.3%**(Oh My Pi) 감소, 비용 **48%에서 59.3%** 감소. [HOL](https://hol.org/blog/reduce-llm-token-costs) · 📅 12/11/26 |
| Thiago Lima, 오픈소스 MergeCrew 코딩 에이전트, 반복되는 빌드/리뷰 컨텍스트에 프롬프트 캐싱 적용 | 전체 배치에서 입력 토큰의 **86%를** 캐시에서 읽음. 병합된 PR당 비용(실패 포함)은 **$6.14에서 $2.03**으로, 변경된 코드 100줄당 비용은 **$3.09에서 $0.94**로 떨어졌으며, "대략 3배 더 저렴합니다."<br>주의할 점: 에이전트가 테스트를 반드시 실행하도록 바꾸고 나서야, 저자는 에이전트가 그동안 얼마나 많은 문제를 그냥 넘겨 왔는지 알게 되었습니다. [limascloud.com](https://limascloud.com/2026/12/06/mergecrew-claudedvan-round-two-part-1/) · 📅 12/5/26 |
| Microsoft Research, TokenEconomizer 플러그인, 여러 코딩 에이전트에 걸친 실제 버그 수정 작업 277건 | 비용 **18.4%에서 30.9%** 감소, 성공률은 대체로 안정적으로 유지. 같은 플러그인으로 Web-Bench에서는 비용 **16.0%에서 21.2%**, 보안 감사(security auditing)에서는 **6.4%에서 19.6%** 감소. [Microsoft Research: TokenEconomizer](https://www.microsoft.com/en-us/research/blog/tokeneconomizer-learning-from-experience-to-make-ai-coding-agents-more-efficient/) · 📅 11/16/26 |
| arXiv 연구, 코딩 에이전트 하네스 2종에 걸친 프런티어 LLM 12개, 에이전틱 환경 4종 | 에이전틱 작업 비용은 출력이 아니라 입력 토큰이 좌우합니다. 같은 작업에서 가장 비싼 실행은 가장 싼 실행보다 토큰을 **2배** 쓰면서도 정확도 이득은 없었습니다. 실행 전 예산 예측기(가장 나은 방식은 에이전트가 저장소를 먼저 탐색하게 하는 것)는 실행 전에 예산 초과 실행을 표시해 실행 비용의 약 **31%를** 아꼈습니다. 하네스 선택만으로도 소비량이 몇 배씩 달라지고 어느 모델이 가장 저렴해 보이는지 순위가 바뀔 수 있습니다. [arXiv 2604.22750](https://arxiv.org/abs/2604.22750) · 📅 12/10/26(개정) |
| AutoScout24 Tech, PreToolUse 훅(RTK)으로 개발 루프 출력 축소 | 자체 테스트에서 개발 루프 출력 **60%에서 90%** 감소, 실패한 단언(assertion) 1건은 그대로 유지. [AutoScout24 Tech](https://tech.autoscout24.com/blog/posts/3-techniques-to-reduce-token-consumption-claude-code-codex/) · 📅 6/22/26 |
| JetBrains, 86개 작업 rtk 벤치마크, 같은 도구(주의 사례) | 광고된 **60~90%** 절감이 비용에는 나타나지 않음: 낮은 노력 수준에서는 작업당 **+7.6%** 더 비쌈(p=0.004), 높은 노력 수준에서는 변화 없음. [JetBrains](https://blog.jetbrains.com/ai/2026/07/rtk-claude-code-token-savings/) · 📅 7/20/26 |
| Jon Hjerpbakk, 본인의 Claude Code 사용 로그 | 서브에이전트를 더 비싼 모델 대신 Sonnet으로 실행했다면 약 **$1,600**를 아낄 수 있었음. [Jon Hjerpbakk](https://hjerpbakk.com/blog/2026/11/17/top-10-ways-to-save-tokens) · 📅 11/17/26 |
| Codex Knowledge Base, 에이전트 실행 90건, 추론 노력 High에서 xHigh로 | 첫 시도 성공률 **28%에서** **89%로**, 비용은 **9%에서 29%** 증가; 부실한 첫 시도 이후의 재작업은 더 높은 노력 수준보다 비용이 더 들 수 있음. [Codex Knowledge Base](https://codex.danielvaughan.com/2026/07/06/reasoning-effort-not-tool-access-first-try-reliability-agentic-code-generation-codex-cli-reasoning-configuration/) · 📅 7/6/26 |
| Jane Easy Systems, SWE-Bench Verified/Terminal-Bench 2/USACO 전반의 시행 900건, "Caveman" 간결체 스킬 대 단순 추론 노력 변경 | Claude Code: 토큰 **18.4%** 감소, 비용 **24.5%** 감소했지만 그중 **92%는** 더 짧은 문장이 아니라 단계 수 감소에서 비롯됨(화면에 보이는 문장은 전체 토큰의 **0.05%에** 불과); Pass@3은 **5포인트** 하락.<br>Codex: 토큰 감소는 **3.9%에** 그침. 추론 노력을 medium으로 낮추는 것만으로도 Caveman을 능가: 토큰 **37.1%** 감소. [Jane Easy Systems](https://www.janeasystems.com/blog/caveman-token-optimization-tested-claude-code-vs-codex) · 📅 8/2/26 |
| Master of Code Global, AI 튜터링 앱 고객사, 백그라운드 작업을 더 가벼운 모델로 라우팅하고 대화 중간 요약 적용 | 실측한 세션당 비용이 **$1.65에서 $0.46**로 감소(**72%**); 절감 폭은 세션이 어떻게 진행되는지에 따라 달라지므로, 이 회사는 앞으로의 계획에 더 보수적인 **58%를** 적용합니다. [Master of Code Global](https://masterofcode.com/blog/token-optimization) · 📅 12/8/26 |

## 📌 1. 글로벌 규칙에 적용하기(Claude Code와 Codex)

**1단계: 이 프롬프트를 복사해서** Claude Code나 Codex에 붙여넣으세요(디렉터리는 무관):

```text
Read https://github.com/jaeyounkim/ai-program-management/blob/main/09-token-saving.md
and apply its "Global rules block" to my global setup:
- Claude Code: merge the rules into ~/.claude/CLAUDE.md and the settings into ~/.claude/settings.json.
- Codex: merge the rules into ~/.codex/AGENTS.md and the settings into ~/.codex/config.toml.
Keep my existing rules; replace any that conflict and tell me which. Check every setting key
against the official docs before writing it. Show me the diff and wait for my OK before saving.
If you can't open the page, stop and tell me.
```

**2단계(또는 직접 적용): 글로벌 규칙 블록입니다.** `~/.claude/CLAUDE.md`와 `~/.codex/AGENTS.md`에 붙여넣으세요:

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

**3단계: 설정값입니다.** 7번과 8번 섹션에 있는 공식 문서 페이지에서 확인한 키만 담았습니다.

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

**이 페이지의 이전 버전을 복사해 쓰셨다면 다음 세 가지 설정을 지우세요.**

- `permissions.deny`의 `Read(./**/*.log)`: 로그를 저렴하게 읽는 방법인 `head`와 `tail`까지 막을 수 있습니다. [Permissions](https://code.claude.com/docs/en/permissions) · 📄 상시 갱신 문서
- `model_reasoning_effort = "medium"`: 현재 Codex 모델 상당수는 기본값이 이미 `low`라서 오히려 비용이 늘어날 수 있습니다. [Codex model catalog](https://github.com/openai/codex/blob/main/codex-rs/models-manager/models.json) · 📄 상시 갱신 문서
- `tool_output_token_limit = 12000`: 기본값이 이미 **10,000**토큰이라 상한이 오히려 올라갑니다. 더 낮은 값으로만 설정하세요.

## 📋 2. 가장 많이 절약되는 10가지 규칙

| 규칙 | 이유(수치 + 출처) |
|---|---|
| **작업별로 라우팅** | 소형 모델은 토큰당 비용이 플래그십의 일부에 불과하며, 흔히 **1/40** 이하입니다. [Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · [OpenAI](https://developers.openai.com/api/docs/pricing) · 📄 상시 갱신 문서 |
| **모델을 바꾸기 전에 노력 수준부터 낮추기** | 노력 수준은 사고뿐 아니라 도구 호출도 짧게 만듭니다. |
| **안정적인 접두부를 캐싱** | 캐시된 입력은 일반가의 **2.5%에서 10%로** 청구됩니다([4번 섹션](#-4-프롬프트-캐싱)). |
| **몇 분 안에 필요하지 않은 작업은 배치 처리** | Anthropic, OpenAI, Google 모두 **50% 할인**([5번 섹션](#-5-배치와-플렉스-급하지-않은-작업은-반값)). |
| **작업마다 새 세션** | 매 턴마다 전체 대화가 다시 전송됩니다. |
| **의도적으로 압축하기** | 기록이 무한정 늘어나게 두지 말고, 남길 내용을 메모해 두세요. |
| **도구 출력 다듬기** | 로그, 테스트 출력, 명령 결과가 컨텍스트에 들어가기 전에 상한을 두고 걸러내세요. |
| **도구는 적게 로드** | 쓰지 않는 MCP 서버와 플러그인은 매 턴마다 토큰을 소모합니다. 도구 검색을 쓰거나 비활성화하세요. |
| **원본 PDF나 HTML 대신 마크다운을 전송** | 먼저 변환한 다음, 관련 있는 부분만 보내세요. |
| **측정하기** | 변경 전후로 `/usage`, `/context`, `/status`, 또는 ccusage를 확인하세요([12번 섹션](#-12-전후-측정하기)). |

## 🧠 3. 작업별로 모델과 추론 수준 선택하기

**벤더별 가이드**

| 설정 또는 방법 | 효과 및 출처 |
|---|---|
| `effort`(Anthropic) | **high**로 시작하고, 어렵고 오래 걸리는 작업에서 이득을 실측한 경우에만 **xhigh**로 올리세요. 평가에서 품질이 유지되면 medium/low로 낮추세요. 명세가 잘 된 에이전틱 코딩은 **medium**부터 시작해도 됩니다. effort는 엄격한 토큰 예산이 아니라 행동 신호이며, 도구 호출도 짧게 만듭니다. [Anthropic: Effort](https://platform.claude.com/docs/en/build-with-claude/effort) · 📄 상시 갱신 문서 |
| `reasoning.effort`(OpenAI) | 값은 모델에 따라 다르며, 낮은 effort는 속도와 토큰 절감에 유리합니다. [OpenAI: Reasoning models](https://developers.openai.com/api/docs/guides/reasoning) · 📄 상시 갱신 문서 |
| 프롬프트 스타일(OpenAI) | 프롬프트는 단순하게 유지하세요. "단계별로 생각하라" 지시는 추론 모델에 오히려 해로울 수 있습니다. [OpenAI: Reasoning best practices](https://developers.openai.com/api/docs/guides/reasoning-best-practices) · 📄 상시 갱신 문서 |
| `thinking_level`(Google) | 현재 Gemini 모델의 추론 깊이를 제어합니다. 검증을 통과하는 가장 낮은 수준을 사용하세요. [Google: Gemini thinking](https://ai.google.dev/gemini-api/docs/thinking) · 📄 상시 갱신 문서 |
| `/claude-api prompt-audit`(Anthropic) | Anthropic 자체 사례: Opus 4.8에서 Opus 5.5로 옮긴 것만으로, 더 저렴한 입력 및 캐시 읽기 가격 덕분에 비용이 약 **18%** 줄었습니다.<br>`prompt-audit`를 실행해 안티패턴(불필요한 "두 번 검증하라" 점검, "최대한 철저하게" 같은 강조 문구)을 제거하자 **9%가** 추가로 줄었습니다. [Anthropic: Reducing cost and improving performance](https://claude.com/resources/articles/reducing-cost-and-improving-performance-with-claude-platform) · 📅 9/8/26 |
| 새 토크나이저로 늘어나는 토큰 수(Anthropic) | Claude 4.7과 그 이후 모델(Sonnet 5, Opus 5.5 포함)의 토크나이저는 같은 글에서 Claude 4.6 이하 모델보다 토큰을 약 **30%** 더 만듭니다. 그래서 토큰당 표시 가격이 낮아져도 비용이 그만큼 줄지는 않으며, 이전 모델에서 측정한 토큰 수를 그대로 쓰면 안 됩니다. [Anthropic: Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 상시 갱신 문서 |

**실행 지침: 계획은 높게, 실행은 낮게, 테스트는 더 저렴하게**

1. **최상위 설정으로 계획하기:** 요구사항, 아키텍처, 단계 목록, 인수 체크(acceptance check).
2. **계획을 파일로 저장한 다음,** 실행용 새 세션을 시작하세요. 그래야 긴 계획 컨텍스트가 매 턴마다 다시 전송되지 않습니다.
3. **일상적인 단계는 더 낮은 노력 수준이나 더 저렴한 모델로 실행하세요.**
4. **영구적으로 낮추기 전에 A/B 테스트:** 같은 작업을, 현재 설정과 한 단계 저렴한 설정으로 같은 인수 체크를 돌려보세요. 차이가 없으면 더 저렴한 쪽을 유지하세요.
5. **대조 표본을 유지하세요:** 가끔씩 몇 개 작업을 최상위 설정으로 다시 돌려보세요. 모델이 바뀌면 저렴한 경로의 결과도 달라집니다.
6. **처음부터 올리지 말고, 실패했을 때만 상위로 올리세요.**

**주의: 노력 수준을 낮춘다고 전체적으로 늘 더 저렴한 건 아닙니다**

| 출처 | 결과 |
|---|---|
| [Codex Knowledge Base: reasoning effort and first-try reliability](https://codex.danielvaughan.com/2026/07/06/reasoning-effort-not-tool-access-first-try-reliability-agentic-code-generation-codex-cli-reasoning-configuration/) · 📅 7/6/26 | 에이전트 실행 90건에서, High에서 xHigh로 올리자 완벽한 첫 실행 결과가 **28%에서** **89%로** 올랐고 비용은 **9%에서 29%** 더 들었습니다.<br>부실한 첫 시도 이후의 재작업은 더 높은 노력 수준보다 비용이 더 들 수 있습니다. |

## 💾 4. 프롬프트 캐싱

안정적인 내용(도구, 시스템 프롬프트, 참고 문서)을 앞에 두고, 변동성 있는 내용(타임스탬프, ID, 새 질문)은 뒤에 두세요. 프롬프트 앞부분의 값이 계속 바뀌면 적중률이 소리 없이 0으로 떨어집니다. usage 필드를 확인해 적중 여부를 확인하세요.

| 설정 또는 방법 | 효과 및 출처 |
|---|---|
| 캐시 쓰기 비용(Anthropic) | 기본 입력의 **1.25배**(5분 TTL) 또는 **2배**(1시간 TTL). [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 상시 갱신 문서 |
| 캐시 읽기 비용(Anthropic) | 일반가의 **0.1배**(Opus와 Sonnet 5.5에서는 **0.05배**, Fable과 Mythos 5.1, 5.2에서는 **0.025배**). |
| `cache_control` 중단점(Anthropic) | 최대 **4개**까지 중단점 설정 가능. 최상위 `cache_control` 하나만 있어도 자동 캐싱이 켜집니다. |
| 캐싱 가능한 최소 접두부(Anthropic) | 모델 크기가 아니라 모델별로 다릅니다: Claude Haiku 4.5가 가장 많은 **4,096 토큰**을 요구하고, Claude Opus 5가 가장 적은 **512**를 요구합니다. |
| `inline-tools-2026-09-15` 헤더(Anthropic) | 대화 도중 도구를 추가하거나 도구 정의를 바꿔도 캐시된 접두부가 무효화되지 않습니다. |
| `{"role": "system"}` 추가(Anthropic) | 현재 Fable, Mythos, Opus 4.8/5/5.5, Sonnet 5.5, Haiku 5.5에서 지원(Sonnet 5는 제외): 최상위 `system` 필드를 수정하는 대신 추가하면, 대화 도중 지시를 넣어도 캐시가 무효화되지 않습니다. |
| `cache_read_input_tokens`(Anthropic) | 응답의 usage에서 적중 여부를 확인합니다. |
| 프롬프트 캐싱(OpenAI) | 현재 모델에서 **1,024 토큰** 이상 프롬프트에 기본 적용. [OpenAI: Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) · 📄 상시 갱신 문서 |
| 쓰기/읽기 비용(OpenAI) | 쓰기는 입력의 **1.25배**(30분) 또는 **2.5배**(12시간), 읽기는 현재 플래그십 기준 최저 **0.05배**까지(모델에 따라 다름). |
| `prompt_cache_options` / `prompt_cache_key`(OpenAI) | 캐싱 동작과 수명(`mode`, `ttl`)을 설정합니다. 키는 접두부를 공유하는 요청들을 묶어줍니다. |
| 암묵적 캐싱(Google) | 현재 모델에 기본 적용, 설정이나 저장 비용 없음. 할인율은 모델 세대별로 차등: Gemini 3/2.5는 **90%**, Gemini 4는 **95%**. [Google: Gemini context caching](https://ai.google.dev/gemini-api/docs/caching) · 📄 상시 갱신 문서 |
| 캐시 쓰기 추가 요금(Google, 확정) | **1/12/27**부터 Gemini 4 모델의 캐시 쓰기는 기본 입력의 **1.25배**가 됩니다.<br>읽기는 **95%** 할인을 유지하며, 이제 최소 **5분** TTL이 보장됩니다. 쓰기는 옵트아웃 가능.<br>Gemini 4의 캐싱 가능 최소 접두부는 **4,096 토큰**. [Google: Context caching](https://ai.google.dev/gemini-api/docs/caching) · 📄 상시 갱신 문서 |
| `prompt_cache_key` / `x-grok-conv-id`(xAI) | 자동 접두부 캐싱. 고정된 키를 쓰면 적중률이 올라갑니다. [xAI: Prompt caching](https://docs.x.ai/developers/advanced-api-usage/prompt-caching) · 📄 상시 갱신 문서 |
| 컨텍스트 캐싱(DeepSeek) | 기본 적용. usage에 `prompt_cache_hit_tokens`와 `prompt_cache_miss_tokens`가 표시됩니다. [DeepSeek: Context caching](https://api-docs.deepseek.com/guides/kv_cache/) · 📄 상시 갱신 문서 |

**실측 결과**

| 출처 | 결과 |
|---|---|
| [SOMA AI: Batch APIs and prompt caching, across 49 LLMs](https://dev.to/soma_ai/batch-apis-and-prompt-caching-what-they-cut-in-cost-and-in-carbon-across-49-llms-december-2026-nio) · 📅 12/14/26 | 배치 API는 색인된 모델 **49개 중 46개**(OpenAI, Anthropic, Google의 추적 대상 모델 전부)에서 정가를 절반으로 낮춥니다.<br>여전히 적극 지원되는 **36개** 모델에서 캐시된 입력은 정가의 **2%에서** **20%** 사이이며, "90% 할인"(캐시 입력이 정가의 10%)이라는 수치는 49개 모델 대부분에 해당합니다. 예외는 정가의 25%에서 50%를 지불하는 모델로, 이미 단종되거나 지원 종료된 구형 OpenAI 모델들(gpt-4.1, gpt-4.1-mini, o3, gpt-4o, gpt-4o-mini)입니다. |
| [StackToHeap: Prompt Caching, Part 3: OpenAI, Codex and pi](https://stacktoheap.com/blog/2026/12/09/prompt-caching-part-3/) · 📅 12/9/26 | GPT-5.6부터 OpenAI 캐싱이 **2,048 토큰** 간격의 무료 쓰기 방식에서 유료 중단점 방식으로 바뀌었습니다: 쓰기는 입력의 **1.25배**, 읽기는 **0.1배**<br>**11,000 토큰** 접두부를 공유하는 요청 5건의 비용은 약 **23,000** 비캐시 토큰에 해당(캐싱이 전혀 없으면 약 **69,000**) |
| [Codex Knowledge Base: Token reduction is not cost reduction](https://codex.danielvaughan.com/2026/08/07/token-reduction-is-not-cost-reduction-prompt-cache-economics-codex-cli-cost-strategy/) · 📅 8/7/26 | 저장소 7개의 작업 103건에서 제공업체가 실제로 비용을 청구한 실행 **2,908건**(그중 Claude Code 실행 2,848건)을 분석했습니다. 도구 출력 토큰을 **38.4%** 없애자 청구 비용은 오히려 **6.8%** *늘었습니다*.<br>실제 비용의 대부분은 캐시 생성(청구액의 **44.3%**)과 캐시 읽기(**35.4%**)입니다. 압축으로 줄이려는 토큰(도구 출력, 검색해 온 파일, 대화 기록)은 전체 입력 비용의 약 **6%에** 불과합니다. 그래서 이를 줄이다가 캐시를 깨는 턴이 더 생기면, 아낀 돈보다 더 많은 비용이 들 수 있습니다. |
| [Claude Code docs: How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) · 📄 상시 갱신 문서 | 이미 업데이트된 주장에 대한 정정: **1시간 TTL**이 모든 중단점에 자동으로 적용되는 것은 아닙니다. Claude 구독의 포함 사용량 범위 내에서는 메인 대화가 기본으로 1시간을 받지만, 사용량 크레딧이나 API 키, 클라우드 제공업체가 요청 비용을 청구하기 시작하면 직접 `promptCacheTtl`을 `1h`로 설정하지 않는 한(v2.1.242+ 필요) Claude Code는 **5분**으로 떨어집니다.<br>서브에이전트, 워크플로, 압축 요청은 이와 무관하게 기본 5분이며, `subagentPromptCacheTtl`로 별도 설정합니다. |
| [Deriv: Prompt caching cut our production agent input costs by 77%](https://derivai.substack.com/p/prompt-caching-production-ai-agent-costs) · 📅 7/22/26 | **85.8%** 캐시 적중률, 입력 토큰 비용 **77%** 감소.<br>잘 구조화된 프롬프트는 가능한 절감분의 약 **77%를** 확보했고, 구조가 허술한 프롬프트는 약 **18%에** 그쳤습니다. |
| [ProjectDiscovery: How we cut LLM costs by 59% with prompt caching](https://projectdiscovery.io/blog/how-we-cut-llm-cost-with-prompt-caching) · 📅 4/9/26 | 전체 LLM 비용 **59%** 감소, 최근 측정 10일간은 **70%** 감소. |
| [Requesty: Claude's 5-minute timer is 23% of your coding bill](https://www.requesty.ai/blog/claude-5-minute-prompt-cache) · 📅 12/1/26 | 코딩 에이전트 트래픽 30일을 분석한 결과, 캐시 쓰기 재구성이 Claude 청구액의 **23.1%를** 차지(GPT는 **9.3%**).<br>5~30분만 쉬어도 Opus 5.5에서 $0.04짜리 캐시 읽기가 $1.05짜리 캐시 쓰기로 바뀝니다.<br>5분 캐시에서는 더 잦은 재작성으로 GPT의 손실이 **35.6%까지** 올라갑니다. |
| [arXiv: Don't Break the Cache (2601.06007)](https://arxiv.org/abs/2601.06007) · 📅 1/31/26 | 웹 리서치 에이전트 세션 500건 이상에서: 캐싱으로 API 비용 **41%에서 80%** 감소, 첫 토큰 응답 시간 **13%에서 31%** 단축.<br>단순하게 전체 컨텍스트를 캐싱하면 오히려 지연이 늘어날 수 있습니다. 동적 콘텐츠는 끝에 두고 캐시된 접두부에서 제외해야 합니다.<br>**50,000 토큰** 프롬프트에서는 절감이 **89%**(GPT-5.2), **88%**(Claude Sonnet 4.5), **54%**(GPT-4o)에 달했습니다. |

## 📦 5. 배치와 플렉스: 급하지 않은 작업은 반값

3대 벤더 모두 배치 요청에 **반값**을 받습니다. 프로그램 관리 업무에 잘 맞습니다: 모든 프로그램의 주간 상태 보고서, 밤새 돌리는 회의와 티켓 요약, 대량 리스크 태깅, 백로그 재채점 등입니다. 오전 7시에 필요한 작업은 전날 저녁에 제출하면 됩니다.

- 작동 방식: 하나의 작업에 여러 요청을 담아 제출하고, 완료될 때까지 폴링한 뒤, 자신이 붙인 ID로 결과를 매칭합니다.
- 공유되는 긴 템플릿이 있다면 프롬프트 캐싱과 함께 적용할 수 있습니다.
- API 전용입니다: 대화형 에이전트(Claude Code, Codex, Gemini CLI)는 실시간으로 동작합니다.

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "일반 입력가 대비 가격 %"
  x-axis ["캐시 읽기", "배치", "플렉스"]
  y-axis "퍼센트" 0 --> 100
  bar [10, 50, 50]
```

| 수치 | 출처 |
|---|---|
| 캐시 읽기 ≈ 일반가의 **10%**(모델에 따라 최저 2.5%까지) | [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📄 상시 갱신 문서 |
| 배치 = 일반가의 **50%** | [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 상시 갱신 문서 |
| 플렉스 = 동기 호출에 배치 요금(**50%**) 적용 | [OpenAI: Flex processing](https://developers.openai.com/api/docs/guides/flex-processing) · 📄 상시 갱신 문서 |

| 설정 또는 방법 | 효과 및 출처 |
|---|---|
| 배치 처리(Anthropic) | 비용 **50%** 절감. 배치당 최대 **100,000**건 요청 또는 **256 MB**. 대부분 **1시간** 내 완료되며 결과는 **29일**간 보관. 제로 데이터 보존(zero data retention) 대상이 아니므로, 민감한 녹취록을 배치 처리하기 전에 정책을 확인하세요. [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · 📄 상시 갱신 문서 |
| Batch API(OpenAI) | 비용 **50%** 절감, 별도의 대기 토큰 한도, **24시간** 처리, `.jsonl` 입력. [OpenAI: Batch API](https://developers.openai.com/api/docs/guides/batch) · 📄 상시 갱신 문서 |
| 플렉스 처리(OpenAI) | 동기 호출에 배치 요금 적용, 속도는 느리고 용량이 부족하면 429를 반환할 수 있음. GPT-6.2 Astra 또는 GPT-6.2 Sol에서는 지원되지 않으며, OpenAI는 향후 모델에도 추가하지 않겠다고 밝혔습니다. [OpenAI: Flex processing](https://developers.openai.com/api/docs/guides/flex-processing) · 📄 상시 갱신 문서 |
| 백그라운드 모드(OpenAI, **11/17/26** 추가) | 최신 모델에서 플렉스를 대체: GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna에서 2시간 처리 기한은 표준가 대비 **30%** 할인, 8시간 처리 기한은 **40%** 할인. 처리 기한(window)은 목표치일 뿐 보장은 아닙니다. [OpenAI: Background mode](https://developers.openai.com/api/docs/guides/background) · 📄 상시 갱신 문서 |
| Gemini Batch API(Google) | 표준 비용의 **50%**, 목표 처리 시간 **24시간**. 인라인 요청 또는 JSONL 파일 사용. [Google: Gemini Batch API](https://ai.google.dev/gemini-api/docs/batch-mode) · 📄 상시 갱신 문서 |

## 🧹 6. 장시간 에이전트 세션의 컨텍스트 관리

| 설정 또는 방법 | 효과 및 출처 |
|---|---|
| 컨텍스트 편집(Anthropic) | 입력이 임계값을 넘으면 오래된 도구 결과(선택적으로 오래된 사고 과정)를 지웁니다. 지울 때마다 그 지점에서 캐시가 끊기므로, 매 턴이 아니라 더 큰 단위로 지우세요. [Anthropic: Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing) · 📄 상시 갱신 문서 |
| 압축(Anthropic) | 대화가 토큰 임계값을 넘으면 서버 측에서 이전 턴을 요약합니다. [Anthropic: Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction) · 📄 상시 갱신 문서 |
| 메시지 스레드, `message-threads-2026-08-12`(Anthropic) | 베타: API가 긴 대화를 서버 측에 보관해, 이후 요청은 새 메시지만 보내면 됩니다. **500K에서 1M 토큰** 규모의 Claude Code 요청에서 첫 토큰 응답 시간 중앙값을 약 **35%** 줄였습니다. 토큰 사용량과 가격은 그대로이며, 프롬프트를 대신 캐싱해 주지는 않습니다. 스레드는 마지막 요청 후 **5분** 뒤 만료됩니다. [Claude: Make long-running agents faster with message threads](https://claude.com/resources/articles/message-threads) · 📅 11/2/26 · [Anthropic: 메시지 스레드](https://platform.claude.com/docs/en/build-with-claude/message-threads) · 📄 상시 갱신 문서 · [Anthropic: 릴리스 노트](https://docs.anthropic.com/en/release-notes/api) · 📅 11/2/26 |
| 자동 압축 트리거(Claude Code) | 대부분의 현행 1M 컨텍스트 모델에서 기본값이 약 **400K 토큰**으로 바뀌었습니다(순차 적용 중). `/autocompact 1M`으로 전체 컨텍스트 창을 되돌릴 수 있습니다. 이미 400K를 넘겨 재개된 세션은 압축 전까지 1M을 유지하며, Desktop/클라우드 예약 작업과 자체 호스팅 세션은 그대로 1M을 유지합니다. [Claude Code: Model configuration](https://code.claude.com/docs/en/model-config#sessions-that-run-past-400k-on-auto) · 📄 상시 갱신 문서 [Claude Code 변경 기록](https://code.claude.com/docs/en/changelog) · 📄 상시 갱신 문서 |
| `context_management` / `compact_threshold`(OpenAI) | Responses API 설정. 암호화된 압축 항목을 반환합니다. [OpenAI: Compaction](https://developers.openai.com/api/docs/guides/compaction) · 📄 상시 갱신 문서 |
| `previous_response_id`(OpenAI) | 턴을 체인으로 연결하지만 이전 입력 토큰은 여전히 모두 과금됩니다. 토큰이 아니라 코드를 줄여주는 설정입니다. [OpenAI: Migrate to the Responses API](https://developers.openai.com/api/docs/guides/migrate-to-responses) · 📄 상시 갱신 문서 |

## 🟠 7. Claude Code 설정

| 설정 또는 방법 | 효과 및 출처 |
|---|---|
| `/clear` / `/compact <what to keep>` | 관련 없는 작업으로 넘어갈 때는 `/clear`로 비우세요(오래된 컨텍스트는 메시지마다 다시 전송됩니다). 압축할 때는 무엇을 남길지 함께 적으세요. 단순한 작업은 노력 수준을 낮추세요(사고 토큰은 출력으로 과금됩니다). [Manage costs effectively](https://code.claude.com/docs/en/costs) · 📄 상시 갱신 문서 |
| 서브에이전트 + `model: haiku` | 장황한 출력(테스트, 문서, 로그)을 메인 컨텍스트에서 분리합니다. 단순한 서브에이전트 작업에는 Haiku를 쓰세요. |
| `/effort low\|medium\|high\|xhigh\|max`, `CLAUDE_CODE_EFFORT_LEVEL` | effort를 설정합니다. `/effort` 뒤에 입력한 단계는 해당 모델의 기본값으로 저장되고(`max`는 해당 세션에만 적용), 환경 변수는 이렇게 저장한 값과 서브에이전트에 지정한 effort보다 우선합니다. [Model configuration](https://code.claude.com/docs/en/model-config) · 📄 상시 갱신 문서 |
| `/model opusplan` | 계획 모드는 Opus, 실행은 Sonnet. 계획 모드에 들어가거나 나올 때마다 다음 요청부터 캐시가 새로 시작됩니다. |
| 서브에이전트별 `model:`, `CLAUDE_CODE_SUBAGENT_MODEL` | `haiku`, `sonnet`, `opus`, `fable`, 또는 `inherit`. 환경 변수는 대체값일 뿐입니다. Claude가 지정한 모델이나 `model:` 필드가 우선하며, 기본 제공되는 Explore와 Plan은 바뀌지 않습니다.<br>`CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`(v2.1.257+)을 쓰면 거의 모든 서브에이전트에 적용됩니다.<br>메인 세션이 Haiku라면 `sonnet`으로 설정했을 때 비용이 늘어날 수 있습니다. Haiku를 썼을 서브에이전트가 Sonnet으로 실행되기 때문입니다. [Subagents](https://code.claude.com/docs/en/sub-agents) · 📄 상시 갱신 문서 |
| `Read(...)`를 사용한 `permissions.deny` | Claude의 파일 도구가 패턴에 맞는 파일을 읽지 못하게 막고, `cat`, `tail`처럼 인식할 수 있는 명령도 막을 수 있습니다(gitignore 방식 패턴, 예: `Read(./.env)`). Edit와 Write도 막힙니다.<br>보안 경계는 아닙니다. `grep -r`이나 스크립트로는 여전히 읽을 수 있습니다. [Settings](https://code.claude.com/docs/en/settings) · 📄 상시 갱신 문서 |
| `MAX_THINKING_TOKENS` | 고정된 사고 예산을 설정합니다. 적응형 추론 모델은 이 숫자를 무시합니다.<br>`0`은 허용하는 모델에서만 사고를 끕니다. Opus 5.5 이상, Sonnet 5.5 이상, Haiku 5.5, Fable에서는 끌 수 없으니 effort를 낮추세요. [Environment variables](https://code.claude.com/docs/en/env-vars) · 📄 상시 갱신 문서 |
| `CLAUDE_CODE_SUBAGENT_EFFORT` | effort를 따로 정하지 않은 서브에이전트의 effort를 설정합니다. v2.1.315 이상이 필요합니다. |
| `promptCacheTtl` / `subagentPromptCacheTtl`, v2.1.242+ | 메인 대화 또는 나머지 전부(서브에이전트, 워크플로, 압축)를 1시간 또는 5분 캐시로 강제합니다. API 키나 클라우드 제공업체 사용자는 `promptCacheTtl: 1h`로 설정해야 더 긴 TTL을 유지할 수 있습니다. 그렇지 않으면 Claude 구독의 포함 사용량을 벗어난 요청에는 Claude Code가 기본값인 5분을 적용합니다.<br>5분에서 60분 사이에 다시 돌아온다면 1시간 캐시가 비용을 줄일 수 있습니다. 그만큼 쉬는 일이 없다면 오히려 더 듭니다. 캐시 쓰기 비용이 1시간은 기본 입력 요금의 **2배**, 5분은 **1.25배**입니다. [Claude Code docs: How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) · 📄 상시 갱신 문서 |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | 자동 압축 트리거를 **100,000** 이상의 토큰 수로 설정합니다(`200k` 같은 접미사는 v2.1.304 이상 필요). 세션 단위로는 `/autocompact`가 동등한 기능입니다. |
| CLAUDE.md 범위 지정 | CLAUDE.md는 매 세션마다 로드되므로 짧게 유지하세요. `.claude/rules/`의 경로별 규칙은 해당하는 파일에서만 로드됩니다. [Memory (CLAUDE.md)](https://code.claude.com/docs/en/memory) · 📄 상시 갱신 문서 |
| 스킬 | 처음에는 짧은 설명만 로드되고, 스킬이 실제로 쓰일 때 전체 지침이 로드됩니다. [Skills](https://code.claude.com/docs/en/skills) · 📄 상시 갱신 문서 |
| 도구 검색, `ENABLE_TOOL_SEARCH` | 기본 활성화: MCP 도구 정의 로드를 미루고 필요할 때만 불러옵니다. [MCP: configure tool search](https://code.claude.com/docs/en/mcp) · 📄 상시 갱신 문서 |
| `PostToolUse` 훅 | 긴 도구 결과가 컨텍스트에 들어가기 전에 다듬은 결과로 대체할 수 있습니다. 도구의 출력 구조를 유지하지 않으면 Claude가 다듬기 전 결과를 받을 수 있습니다. [Hooks](https://code.claude.com/docs/en/hooks) · 📄 상시 갱신 문서 |
| Code Mode(**11/12/26** 추가) | 실험적 기능, 기본 비활성화: Claude가 자바스크립트를 작성해 한 단계에서 여러 도구 호출을 수행하고, 명령을 병렬로 실행하며 필요한 출력 부분만 반환합니다. [Code Mode](https://code.claude.com/docs/en/code-mode) · 📄 상시 갱신 문서 |
| `anthropic/maxResultSizeChars`(2.1.346, **12/11/26**) | **50,000자**를 넘는 백그라운드 MCP 도구 결과는 이제 컨텍스트를 덜 쓰도록 파일로 저장됩니다. 도구가 한도를 올릴 수 있습니다. [Claude Code 변경 기록](https://code.claude.com/docs/en/changelog) · 📄 상시 갱신 문서 |
| 계획/실행 모델 분리 | 흔한 패턴: 계획은 Opus, 실행은 Sonnet(Opus의 정가는 토큰당 Sonnet의 2배입니다). 빠른 조회, 단순 편집, 대량 스크립트 실행에는 Haiku를 사용하세요. [Claude Help Center: Models, usage, and limits](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code) · 📄 상시 갱신 문서 |

**실무자 후기**

| 출처 | 결과 |
|---|---|
| [Jon Hjerpbakk: My 10 ways to save tokens in Claude Code](https://hjerpbakk.com/blog/2026/11/17/top-10-ways-to-save-tokens) · 📅 11/17/26 | 본인의 로그 기준: 서브에이전트를 Sonnet으로 실행하기만 했어도 약 **$1,600**를 아낄 수 있었음. |
| [Streaver: Reduce Claude Code token usage with subagents](https://streaver.com/insights/blogs/reduce-claude-code-token-usage) · 📅 10/20/26 | 3단계 구조: Haiku는 읽기/가져오기, Sonnet은 정확한 명세대로 실행, Opus는 계획, 판단, 오케스트레이션. |
| [Systima: Claude Code vs OpenCode token overhead](https://systima.ai/blog/claude-code-vs-opencode-token-overhead) · 📅 7/12/26 | Claude Code 시작 토큰 약 **33,000**개 중 약 **24,000**개가 도구 정의.<br>적당한 규모의 MCP 서버 5개가 **5,000에서 7,000**개를 추가로 더함. |
| [wmedia.es: Pick the right Claude Code model (and when to use opusplan)](https://wmedia.es/en/tips/claude-code-choose-right-model) · 📅 3/2/26 | `opusplan`이 추가 계획 비용을 들일 가치가 있는 시점에 대한 가이드. |
| [AutoScout24 Tech: 3 simple techniques to reduce token consumption](https://tech.autoscout24.com/blog/posts/3-techniques-to-reduce-token-consumption-claude-code-codex/) · 📅 6/22/26 | RTK라는 `PreToolUse` 훅이 모델에 도달하기 전 잡음 섞인 명령 출력을 제거합니다: 자체 테스트에서 개발 루프 출력이 **60%에서 90%** 감소했고, 실패한 단언 1건은 그대로 유지. |
| [JetBrains: rtk Claude Code token savings, a skill trial benchmark](https://blog.jetbrains.com/ai/2026/07/rtk-claude-code-token-savings/) · 📅 7/20/26 | 86개 작업 페어 비교 벤치마크 결과, rtk가 내세운 **60~90%** 절감이 비용에는 나타나지 않았습니다: 낮은 노력 수준에서는 작업당 **+7.6%** 더 비쌈(p=0.004), 높은 노력 수준에서는 변화 없음.<br>원인: rtk는 "새 입력(new input)" 토큰만 압축하는데, 이는 거의 변하지 않았고(+3.2%, 유의미하지 않음), 캐시된 재읽기는 이미 가격의 10분의 1로 과금되고 있었습니다. |
| [MindStudio: Claude Code's Code Mode, does it actually save tokens?](https://www.mindstudio.ai/blog/claude-code-mode-token-savings-test) · 📅 11/25/26 | 직접 돌려 본 테스트, 작업 4건: 입력 토큰은 단순 수치로 약 **35%** 감소, 캐시된 토큰을 실제(더 낮은) 비용으로 가중하면 약 **17%** 감소.<br>절감분의 대부분은 작업 실행이 아니라 메시지 오버헤드(도구 목록 약 60K 토큰 대 약 38K 토큰)에서 나왔으며, 실행 **5회 중 3회**는 오히려 더 느려졌고, 그중 한 작업은 생성된 셸 명령 100개 이상으로 인해 27초에서 3분으로 늘어났습니다. 정확도는 변화 없음. |

## 🔧 8. Codex CLI 설정

| 설정 또는 방법 | 효과 및 출처 |
|---|---|
| `model_reasoning_effort` / `plan_mode_reasoning_effort` | 단계: `low`, `medium`, `high`, `xhigh`, `max`, `ultra`(모델/클라이언트에 따라 지원 여부 다름). 계획 모드는 별도로 재정의 가능. [Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) · 📄 상시 갱신 문서(developers.openai.com/codex에서 이전) |
| `model_verbosity` | 응답 길이: `low`, `medium`, `high`. 현재 모델 대부분은 기본값이 이미 `low`입니다. |
| `model_auto_compact_token_limit` / `model_auto_compact_token_limit_scope` | 이 크기에서 자동으로 기록을 압축합니다. 기본값은 컨텍스트 창의 90%입니다. [Codex source](https://github.com/openai/codex/blob/main/codex-rs/protocol/src/openai_models.rs) · 📄 상시 갱신 문서<br>scope의 기본값은 `total`이며, `body_after_prefix`는 현재 창으로 이어진 앞부분(prefix) 이후에 늘어난 양만 셉니다. |
| `tool_output_token_limit` | 도구 결과 1건을 기록에 몇 토큰까지 남길지 정합니다. 기본값이 **10,000**토큰이므로 더 낮은 값이어야 절약됩니다. |
| `--profile <name>` | 별도 파일(`$CODEX_HOME/<name>.config.toml`)에서 프로필을 선택합니다. |
| `/status`, `/compact`, `/new` | 모델과 토큰 사용량을 표시하고, 필요할 때 요약하고, 깨끗하게 새로 시작합니다. [Codex slash commands](https://learn.chatgpt.com/docs/developer-commands) · 📄 상시 갱신 문서(developers.openai.com/codex에서 이전) |
| `project_doc_max_bytes`(기본 **32 KiB**) | AGENTS.md 파일은 매 세션마다 읽히며, 이 값은 모든 파일을 합친 크기의 한도입니다. 가볍게 유지하세요. [AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · 📄 상시 갱신 문서(developers.openai.com/codex에서 이전) |
| `AGENTS.override.md`(신규) | 같은 디렉터리의 AGENTS.md를 수정하지 않고 대체합니다. 다른 디렉터리의 파일은 그대로 읽힙니다. |
| 5시간 / 주간 한도 | 사용량은 이 한도를 기준으로 돌아가며, 플랜에 따라 다릅니다. [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) · 📄 상시 갱신 문서 |

**실무자 후기**

| 출처 | 결과 |
|---|---|
| [Codex Knowledge Base: Configuration anti-patterns](https://codex.danielvaughan.com/2026/06/12/codex-cli-configuration-anti-patterns-twelve-settings-mistakes-tokens-sandbox-agent-performance/) · 📅 6/12/26 | 토큰을 낭비하는 **12가지** 설정 실수, 예를 들어 대형 코드베이스에서 `tool_output_token_limit`과 `compact_prompt`를 기본값 그대로 두는 경우. 이 글은 한도를 기본값 10,000보다 낮은 `8000`으로 설정합니다. |
| [Codex Knowledge Base: Token overhead and tuning tactics](https://codex.danielvaughan.com/2026/04/08/codex-cli-performance-optimization/) · 📅 4/8/26 | 예산 설정 실례: `model_auto_compact_token_limit = 64000`, `tool_output_token_limit = 12000`. 두 번째 값은 현재 기본값 10,000보다 높습니다. |
| [Codex Knowledge Base: Reasoning effort tuning](https://codex.danielvaughan.com/2026/03/27/reasoning-effort-tuning/) · 📅 3/27/26 | 계획은 높게, 실행은 낮게 설정하는 구성 예시. |

## 🤖 9. 다른 에이전트: Gemini CLI와 GitHub Copilot

Google의 [Antigravity CLI](https://antigravity.google/blog/introducing-google-antigravity-cli/)가 **5/19/26**에 Gemini CLI를 대체했습니다. 아래 설정은 이제 구버전 도구가 된 Gemini CLI에 여전히 적용됩니다 ([08-models-for-program-management.md](08-models-for-program-management.md#-a6-google-gemini-antigravity-cli-agy)).

| 설정 또는 방법 | 효과 및 출처 |
|---|---|
| `model.compressionThreshold`(기본 **0.5**) | Gemini CLI의 자동 압축이 실행되는 컨텍스트 비율. [Gemini CLI: Configuration](https://geminicli.com/docs/reference/configuration) · 📄 상시 갱신 문서 |
| `/compress` | 채팅 기록을 요약본으로 대체합니다. [Gemini CLI: Commands](https://geminicli.com/docs/reference/commands) · 📄 상시 갱신 문서 |
| 자동 모델 선택(GitHub Copilot) | 유료 플랜에서 **10%** 할인. 캐시 경계를 따라 라우팅해 추가 캐시 비용을 피합니다. [GitHub Copilot: Auto model selection](https://docs.github.com/en/copilot/concepts/models/auto-model-selection) · 📄 상시 갱신 문서 |
| Copilot Fusion(GitHub Copilot) | 실행 패턴(단일 모델, 저렴한 초안+심사, 다중 모델 비평)까지 선택해 최저 비용으로 품질 기준을 통과시키는 런타임 라우터입니다. **10/28/26**부터 모든 Copilot 플랜에 정식 출시(GA)됨([GitHub Changelog](https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/) · 📅 10/28/26). **12/31/26**까지 유료 플랜은 Fusion 사용 시 모델 비용을 **30%** 할인받으며, 이는 프리미엄 요청 배수를 대체한 GitHub AI Credits(1크레딧당 **$0.01**, [GitHub: Models and pricing](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)) 토큰당 과금에 추가로 적용됩니다. [GitHub Copilot: Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) · 📄 상시 갱신 문서 |
| Copilot Fusion 벤치마크(GitHub) | Fusion Max는 Artificial Analysis Coding Agent Index에서 **1위**를 차지했으며, Opus 5.5(max) 기준 Claude Code 대비 작업당 비용은 약 **1/3**.<br>Terminal-Bench 4.1 기준: 해결률 **71.2%**, 비용은 Fable 5.2보다 **88%**, Opus 5.5보다 **57%** 낮음. [GitHub Blog: Copilot Fusion](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) · 📅 12/7/26 |
| Decision 모델(GitHub Copilot, SDK/CLI) | 퍼블릭 프리뷰: 전체 대화형 턴 대신, 구조화된 예/아니오, 객관식, 점수 질문 최대 **32개**를 한 번에 답하고 답변별 확률도 제공합니다. 비용은 적게 들고 건수는 많은 라우팅 판단에 적합합니다. [GitHub Changelog](https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/) · 📅 12/12/26 |

## 💬 10. 채팅 앱: Claude, ChatGPT, Gemini, Microsoft 365 Copilot

어디서나 원리는 같습니다: 메시지마다 전체 대화를 다시 읽고, 도구/첨부파일/심층 사고가 여기에 더해집니다.

| 설정 또는 방법 | 효과 및 출처 |
|---|---|
| 세션/주간 한도(Claude) | 세션 한도는 첫 메시지 후 **5시간** 뒤 초기화되며, 여기에 주간 한도가 더해집니다. claude.ai, Claude Code, Claude Desktop은 같은 한도를 공유합니다. 사용량은 대화 길이/복잡도, 사용한 기능, 모델, effort 수준에 따라 달라지며, 도구와 커넥터는 토큰을 많이 씁니다. [Claude: How usage and length limits work](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · 📄 상시 갱신 문서 |
| 프로젝트 지식(Project knowledge) | 반복 사용하는 문서를 여기에 넣으세요: 재사용되는 내용은 캐시되어 더 적게 집계됩니다. 관련 질문은 한 메시지로 묶고, 후속 질문을 피하려면 보내기 전에 프롬프트를 검토하세요. [Claude: Usage limit best practices](https://support.claude.com/en/articles/9797557-usage-limit-best-practices) · 📄 상시 갱신 문서 |
| Projects 검색(retrieval) | 유료 플랜은 큰 프로젝트 지식을 자동으로 검색 방식으로 전환해 용량을 최대 **10배**까지 늘립니다. [Claude: What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects) · 📄 상시 갱신 문서 |
| 답장 대신 수정(edit) | 수정하면 정정 턴을 추가하는 대신 그 지점부터 깨끗한 컨텍스트로 다시 시작합니다. [bswen](https://docs.bswen.com/blog/2026-03-27-claude-edit-vs-reply/) · 📅 3/27/26 |
| 사용량 요인(ChatGPT Business) | 모델, 작업 규모, 추론 노력, 수행한 작업량에 따라 달라집니다. [ChatGPT Business: Models and limits](https://help.openai.com/en/articles/12003714-chatgpt-business-models-and-limits) · 📄 상시 갱신 문서 |
| 컴퓨트 기반 한도(Gemini) | **5시간**마다 갱신되며 주간 상한이 있습니다. 긴 채팅, 미디어 생성, Deep Research는 더 많이 소모합니다. 새 주제는 새 채팅으로 시작해 Gemini가 긴 기록을 다시 읽지 않게 하세요. [Gemini Apps: Limits and feature availability](https://support.google.com/gemini/answer/16275805?hl=en) · 📄 상시 갱신 문서 |
| Researcher와 Analyst(Microsoft 365 Copilot) | "집중 사용(Extensive usage)" 등급으로 별도 한도가 있습니다. 심층 리서치가 필요한 작업에 아껴 쓰세요. [Microsoft: How AI usage works across Microsoft 365 subscriptions](https://support.microsoft.com/en-us/microsoft-365-copilot/ai-credits-and-limits-for-microsoft-365-subscriptions) · 📄 상시 갱신 문서 |

## 🔄 11. 앱과 파이프라인: 라우팅, 검색, 압축, 캐싱

**모델 라우팅**

| 설정 또는 방법 | 효과 및 출처 |
|---|---|
| raven-1(LangChain), 저비용 에이전트 궤적(trajectory) 평가 | 내부 벤치마크: Opus 5.5 평가 정확도의 **90%를** **450배** 낮은 비용으로 달성; 최대 **500만 토큰** 규모의 궤적까지 처리해, 프로덕션의 모든 트레이스를 모니터링할 수 있게 합니다. [LangChain: How we built raven-1](https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories) · 📅 12/16/26 |
| Auto Router | 프롬프트마다 자동으로 모델을 선택하며 추가 요금이 없습니다. [OpenRouter: Auto Router](https://openrouter.ai/docs/guides/routing/routers/auto-router) · 📄 상시 갱신 문서 |

**덜 보내기: 변환, 검색, 압축**

| 설정 또는 방법 | 효과 및 출처 |
|---|---|
| Microsoft MarkItDown | 텍스트가 모델에 도달하기 전에 PDF, Word, PowerPoint, Excel, HTML을 마크다운으로 변환합니다. [Microsoft MarkItDown](https://github.com/microsoft/markitdown) · 📄 상시 갱신 문서 |
| Docling | 표와 레이아웃 처리가 뛰어난 문서 변환 도구로, 스캔본과 복잡한 PDF에 적합합니다. [Docling](https://github.com/docling-project/docling) · 📄 상시 갱신 문서 |
| 청킹 전략 | **512 토큰** 단위 재귀적 분할이 최고 점수(**69%**)를 기록했고, 의미 기반 청킹(semantic chunking)은 **54%에** 그치면서 문서를 색인에 넣는(ingest) 비용은 가장 많이 들었습니다. [premai: RAG chunking strategies, 2026 benchmark](https://www.premai.io/blog/rag-chunking-strategies-the-2026-benchmark-guide/) · 📅 3/17/26 |
| Microsoft LLMLingua | 자체 벤치마크 기준 최대 **20배** 프롬프트 압축, 품질 저하는 미미. [Microsoft LLMLingua](https://github.com/microsoft/LLMLingua) · 📄 상시 갱신 문서 |
| TOON(Token-Oriented Object Notation) | JSON 데이터를 LLM 프롬프트용으로 손실 없이 바꿔 쓰는 표기 형식입니다. 프로젝트 자체 검색 벤치마크(질문 244개, 모델 4개)에서 JSON **4,308 토큰**이 TOON **2,474 토큰**으로 줄었고(약 **43%** 감소), 정확도는 조금 더 높았습니다(**72.2%** 대 **71.4%**).<br>표처럼 구조가 일정한 데이터에 가장 잘 맞습니다. 깊게 중첩되거나 구조가 일정하지 않은 데이터에는 일반 JSON이 낫습니다. [toon-format/toon](https://github.com/toon-format/toon) · 📄 상시 갱신 문서 |
| 프롬프트 압축 결과 | 품질은 통계적으로 변화 없이 전체 속도는 최대 **18%** 향상. 프롬프트 길이와 하드웨어 조건이 맞는 범위를 벗어나면 오버헤드가 이득을 상쇄합니다. [Prompt compression in the wild (arXiv 2604.02985)](https://arxiv.org/abs/2604.02985) · 📅 4/3/26 |
| 전체 코드 대신 파일/라인 포인터(에이전트 코딩) | 뒤지다 버려지는 파일 읽기를 짧은 파일/라인 설명으로 대체해 토큰을 **55.5%**(Claude Code)에서 **71.3%**(Oh My Pi) 줄였고, 비용은 **48%에서 59.3%** 감소.<br>테스트 세트: 프로젝트 9개, 모델 2개. 이점은 에이전트가 검색해야 하는 양에 비례해 커집니다. [HOL: How to reduce LLM token costs](https://hol.org/blog/reduce-llm-token-costs) · 📅 12/11/26 |
| Spanner 코드 그래프(SpannerCG, Google) | 오픈소스 코드 그래프 인덱서이자 MCP 도구입니다(Claude Code, Google Antigravity, OpenAI Codex에 연결). 에이전트는 코드를 쓰기도 전에 코드를 찾는 데만 턴과 토큰의 **40%에서 60%를** 쓰는 경우가 많습니다.<br>여러 파일로 된 대형 저장소를 대상으로 한 내부 벤치마크: 토큰 최대 **50%** 감소, 도구 호출 최대 **65%** 감소. 저장소를 한 번만 인덱싱하면 모든 개발자가 혜택을 봅니다. [Google Cloud Blog: Reduce your AI spend and accelerate coding agent development with Spanner Graph](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner) · 📅 12/18/26 |

**답변 재사용**

| 설정 또는 방법 | 효과 및 출처 |
|---|---|
| 예약 검토를 위한 내용 기반 체크포인트 | 모델을 호출하기 전에, 지켜보는 파일의 내용 지문(Git에서는 `git rev-parse REV:path`)을 마지막으로 검토에 성공한 지문과 비교하세요. 관련 없는 커밋이거나, 기록을 다시 썼어도 파일 내용이 같다면 모델 호출을 건너뛸 수 있습니다. 내용이 바뀐 파일은 검토하고, 실패한 검토는 대기 상태로 남겨 두고, 새 항목을 찾는 탐색 작업은 별도 일정으로 돌리세요. |
| Redis LangCache | 관리형 시맨틱 캐시: API 비용 최대 **90%** 절감, 캐시 적중 시 최대 **15배** 더 빠름. [Redis LangCache (MarkTechPost)](https://www.marktechpost.com/2026/09/10/meet-redis-langcache-a-managed-semantic-cache-that-cuts-llm-api-costs-by-up-to-90-and-returns-cache-hits-up-to-15x-faster/) · 📅 9/10/26 |
| GPTCache | 임베딩과 벡터 스토어를 교체 가능한 오픈소스 시맨틱 캐시입니다. [GPTCache](https://github.com/zilliztech/GPTCache) · 📄 상시 갱신 문서 |

## 📏 12. 전후 측정하기

| 설정 또는 방법 | 효과 및 출처 |
|---|---|
| `npx ccusage@latest daily` | 감지된 모든 에이전트 CLI를 합산합니다. 하나만 보려면 `npx ccusage@latest claude daily` 또는 `npx ccusage@latest codex daily`. 로컬 데이터만 읽습니다. [ccusage](https://github.com/ccusage/ccusage) · 📄 상시 갱신 문서 |
| Usage and Cost API | 모델, 워크스페이스, API 키별 토큰 및 비용 리포트(레거시 API; Anthropic은 신규 통합에는 베타 단계의 새 Usage and Cost Analytics API를 권장). [Anthropic: Usage and Cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-api) · 📄 상시 갱신 문서 |
| 예산과 지출 한도 | 어떤 벤더 앞에도 둘 수 있는 키별, 사용자별, 팀별 지출 상한. [LiteLLM: Budgets and spend limits](https://docs.litellm.ai/docs/proxy/budgets) · 📄 상시 갱신 문서 |
| 트레이싱 | 호출별 토큰과 비용을 추적하는 오픈소스 트레이싱 도구. [Langfuse](https://langfuse.com/docs) · 📄 상시 갱신 문서 |

## 🎬 13. 동영상

Claude Code, Codex, API 토큰 지출을 줄이는 동영상 **28개**가 최신순으로 [10: 토큰 및 비용 절감](10-learn-videos-and-courses.md#-토큰-및-비용-절감)에 있습니다.

⬅ [08 모델](08-models-for-program-management.md) · [목차로 돌아가기](README.md) · [10 학습](10-learn-videos-and-courses.md) ➡
