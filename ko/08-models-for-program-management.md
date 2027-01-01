# 🧭 프로그램 관리 업무를 위한 모델

보고서 작성, 상태 보고, 요약, 회의록, 자막, 문서 읽기에 어떤 모델과 도구가 적합한지 정리합니다. 파트 A는 클라우드 모델을, 파트 B는 하드웨어별(Mac, AMD, NVIDIA, GPU 없음)로 묶은 로컬 모델을, 파트 C는 둘을 함께 쓰는 방법을 다룹니다. 모델 라인업은 매달 바뀌므로, 각 항목은 재확인을 위해 공급사 페이지로 연결됩니다.

## 🎯 한눈에 보기

| 질문 | 답변 |
|---|---|
| 그대로 따라 할 구성 하나 | 대량 작업과 민감한 작업에는 로컬 모델을 돌리는 **통합 메모리 64GB 이상 머신 또는 48GB GPU를 갖춘 PC**, 어려운 추론에는 클라우드 프런티어 모델로 라우팅하는 Claude Code, Jira·Confluence·GitHub용 MCP 커넥터. [추천 구성](#-추천-구성) 참고 |
| 클라우드 기본 추천 | 일상적인 PM 문서 작성에는 **Claude Sonnet 5.6**, 본격적인 추론이 필요할 때는 **Claude Opus 5.6** ([A1](#-a1-pm-작업별-최고의-클라우드-모델)) |
| 로컬 기본 추천 | 64GB Mac 또는 48GB 이상 PC에서는 **Qwen4-35B-A3B**, 32GB Mac 또는 24GB GPU에서는 **Muse Glimmer 1.5** ([B1](#-b1-하드웨어별로-고르기)) |
| Mac에서 실행하기 | Ollama나 LM Studio를 설치한 뒤, 64GB Mac에서 `ollama run qwen4`: M5 Pro에서 초당 75 토큰 ([B3](#-b3-mac-apple-silicon)) |
| 로컬을 선택할 때 | 최고 품질보다 기밀 파일 보호, 오프라인 작업, 또는 토큰당 비용이 0원이라는 점이 더 중요할 때 |
| 클라우드를 선택할 때 | 가능한 최고의 종합 분석이 필요하거나, 매우 긴 컨텍스트가 필요하거나, 로컬 하드웨어가 없을 때 |
| 하이브리드를 선택할 때 | 민감하거나 양이 많은 단계는 로컬에서 처리하고, 클라우드에는 민감 정보를 뺀 짧은 요약만 넘길 때 ([파트 C](#-파트-c-하이브리드-클라우드와-로컬-함께-쓰기)) |

## 📑 목차

1. [한눈에 보기](#-한눈에-보기)
2. [클라우드, 로컬, 아니면 둘 다?](#-클라우드-로컬-아니면-둘-다)
3. [추천 구성](#-추천-구성)
4. [파트 A. 클라우드 프런티어 모델](#-파트-a-클라우드-프런티어-모델)
   - [A1. PM 작업별 최고의 클라우드 모델](#-a1-pm-작업별-최고의-클라우드-모델)
   - [A2. 클라우드 비용 대비 품질](#-a2-클라우드-비용-대비-품질)
   - [A3. 클라우드 비용 줄이기](#-a3-클라우드-비용-줄이기)
   - [A4. Anthropic Claude](#-a4-anthropic-claude-claude-code)
   - [A5. OpenAI GPT](#-a5-openai-gpt-codex-chatgpt)
   - [A6. Google Gemini](#-a6-google-gemini-antigravity-cli-agy)
5. [파트 B. 로컬 모델](#-파트-b-로컬-모델-내-머신에서-실행)
   - 하드웨어별: [B1. 하드웨어별로 고르기](#-b1-하드웨어별로-고르기) · [B2. 하드웨어별 속도](#-b2-하드웨어별-속도) · [B3. Mac](#-b3-mac-apple-silicon) · [B4. AMD](#-b4-amd-ryzen-ai-max-radeon) · [B5. NVIDIA](#-b5-nvidia-geforce-rtx-dgx-spark) · [B6. GPU 없음](#-b6-gpu-없는-노트북-또는-pc)
   - 모델별: [B7. PM 작업별 최고의 모델](#-b7-pm-작업별-최고의-로컬-모델) · [B8. 모델 카탈로그](#-b8-로컬-모델-카탈로그)
   - 작업별: [B9. 음성 인식](#-b9-음성-인식과-자막) · [B10. 화자 식별](#-b10-화자-식별diarization) · [B11. 회의록](#-b11-회의-메모와-회의록) · [B12. PDF 읽기](#-b12-로컬에서-pdf-읽기빠르고-비공개로) · [B13. 리더보드](#-b13-리더보드-작업별-로컬-모델-순위)
6. [파트 C. 하이브리드: 클라우드와 로컬 함께 쓰기](#-파트-c-하이브리드-클라우드와-로컬-함께-쓰기)

## 🚦 클라우드, 로컬, 아니면 둘 다?

```mermaid
flowchart TD
    Q[새 PM 작업] --> S{민감 데이터이거나<br>오프라인이어야 하나?}
    S -- 예 --> L[로컬, 파트 B]
    S -- 아니요 --> V{대량 처리,<br>저예산?}
    V -- 예 --> H{프런티어급<br>추론도 필요한가?}
    H -- 아니요 --> L
    H -- 예 --> B[하이브리드, 파트 C]
    V -- 아니요 --> R{RAM/GPU가<br>로컬에 충분한가?}
    R -- 아니요 --> C[클라우드, 파트 A]
    R -- 예 --> Qty{필요 품질}
    Qty -- "로컬로 충분함" --> L
    Qty -- "프런티어 품질 필요" --> C
```

| 클라우드를 선택할 때 | 로컬을 선택할 때 |
|---|---|
| 최고 품질의 종합 분석, 장시간 에이전트 작업, 또는 가장 넓은 컨텍스트 창이 필요할 때 | 기밀 전사본이나 문서, 오프라인 작업, 토큰당 비용 0원이 필요할 때 |
| 작업에 맞는 로컬 하드웨어가 없을 때 | 하드웨어가 이미 모델을 감당할 때 ([B1](#-b1-하드웨어별로-고르기) 참고) |
| 토큰당 비용이 적은 일회성 또는 소량 작업 | 꾸준히 대량으로 처리해서 로컬이 반복 비용을 없애줄 때 |
| 로컬 모델이 잘 다루지 못하는 멀티모달 입력(오디오, 비디오, 스캔)이 필요할 때 | 해당 작업에 낮은 품질이 허용될 때: 대량 선별(triage), 1차 초안 |

둘 다 동시에 필요하다면 [파트 C, 하이브리드](#-파트-c-하이브리드-클라우드와-로컬-함께-쓰기)를 참고하세요. 민감하거나 대량인 단계는 로컬이 처리하고, 압축된 요약만 클라우드로 전달합니다.

## ⭐ 추천 구성

대부분의 PM에게 가장 먼저 권하는 단 하나의 구성입니다. 각 추천 항목은 이 페이지에서 출처를 밝힌 해당 행으로 연결됩니다.

| 계층 | 추천 항목과 이유 |
|---|---|
| 머신 | **통합 메모리 64GB 이상** (AMD Ryzen AI Max+ 395, Apple M5 Pro/Max, 또는 NVIDIA DGX Spark) **또는 48GB GPU를 갖춘 PC**: 더 큰 로컬 모델을 감당하는 등급입니다 ([하드웨어 매트릭스](#-b2-하드웨어별-속도)) |
| 로컬 모델 | 초안 작성, 선별, 기밀 작업 전반에 **Qwen4-35B-A3B** ([B7](#-b7-pm-작업별-최고의-로컬-모델), [B8](#-b8-로컬-모델-카탈로그)) |
| 클라우드 모델, 고난도 추론 | 종합 분석과 에이전틱 자동화에 **Claude Opus 5.6** (MTok당 **$4**/**$20**) ([A1](#-a1-pm-작업별-최고의-클라우드-모델), [A4](#-a4-anthropic-claude-claude-code)) |
| 클라우드 모델, 대량 처리 | 대량 선별에는 Batch API로 **Claude Haiku 5.5** (MTok당 **$0.10**/**$0.50**) ([A3](#-a3-클라우드-비용-줄이기)) |
| 에이전트/CLI | **Claude Code**, `/model opusplan`으로 Opus가 계획하고 Sonnet이 실행 ([A4](#-a4-anthropic-claude-claude-code)) |
| 커넥터 | Jira, Confluence, GitHub MCP 서버 ([04-connectors-mcp-and-skills.md](04-connectors-mcp-and-skills.md#-3-jira-confluence-github-자동화는-어디까지-가능한가)) |
| 라우터, 로컬 vs 클라우드 | 둘 앞단에 LiteLLM 같은 게이트웨이를 두고 민감도와 난이도로 라우팅 ([파트 C](#-파트-c-하이브리드-클라우드와-로컬-함께-쓰기)) |
| 비용 관리 | Batch API, 프롬프트 캐싱(prompt caching), 작업별 모델 라우팅 ([A3](#-a3-클라우드-비용-줄이기)) |
| 저예산 버전 | 16GB 노트북에서 로컬로 **Ternary Bonsai 2 27B** 실행, 클라우드 대량 작업에는 **Claude Haiku 5.5** (프롬프트 100K 토큰 미만에서 MTok당 **$0.10**/**$0.50**) ([B7](#-b7-pm-작업별-최고의-로컬-모델), [A1](#-a1-pm-작업별-최고의-클라우드-모델)) |

```mermaid
flowchart TD
    M["64GB 이상 통합 메모리 /<br/>48GB GPU:<br/>로컬 모델"] --> Rt{"라우터: LiteLLM"}
    Rt -- "민감하거나 대량" --> M
    Rt -- "고난도 추론" --> Cl["Claude Opus 5.6"]
    Rt -- "로컬로 벅찬 대량 작업,<br/>민감하지 않음" --> Hk["Claude Haiku 5.5:<br/>Batch API"]
    Cl --> Ag["Claude Code"]
    M --> Ag
    Ag --> Mcp["MCP:<br/>Jira, Confluence, GitHub"]
```

## 🌐 파트 A. 클라우드 프런티어 모델

이 파트의 어떤 항목도 로컬 하드웨어나 RAM이 필요하지 않습니다. 여기 모델은 모두 공급사 서버에서 실행되고 토큰 단위로 과금됩니다.

이 파트의 명령 중 `/`로 시작하는 것은 도구 안에서, 나머지(`codex`, `agy`)는 터미널에서 입력합니다. Windows, macOS, Linux에서 모두 같습니다.

## 🌐 A1. PM 작업별 최고의 클라우드 모델

| PM 작업 | 최고 품질 추천 | 최고 가성비 추천 | 이유(출처) |
|---|---|---|---|
| 여러 소스(Jira, Confluence, 이메일)를 모아 쓰는 상태 보고서 | Claude Opus 5.6 | Claude Sonnet 5.6 | Anthropic은 Opus 5.6을 지식 노동용으로, Sonnet 5.6을 "속도와 지능의 가장 좋은 조합"으로 소개합니다. 가격은 MTok당 Sonnet 5.6이 **$2**/**$10**, Opus 5.6이 **$4**/**$20**입니다<br>[Models overview](https://platform.claude.com/docs/en/models/overview) · [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 상시 갱신 문서 |
| 회의록과 액션 아이템 | Gemini 4 Neon | Gemini Helium | 둘 다 스프레드시트, PDF, 오디오, 비디오를 **1M 토큰** 창에서 받으므로 별도 전사(transcription) 단계가 필요 없습니다<br>MTok당 Neon은 **$3**/**$15**입니다. Helium은 12/18/26 Hydrogen을 대체했고 가격은 MTok당 **$1.50**/**$7.50**로 같으며, 긴 컨텍스트 처리 능력이 크게 올랐습니다(GraphWalks 256K-1M: **86.8%**, Hydrogen은 58.5%)<br>[Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing) · 📅 12/18/26 |
| 긴 PDF, 계약서, RFP 읽기 | Gemini 4 Neon | Claude Sonnet 5.6 | 둘 다 표준 가격으로 **1M 토큰**의 컨텍스트를 받으므로, 900K 토큰짜리 계약서도 짧은 문서와 토큰당 비용이 같습니다<br>[Gemini models](https://ai.google.dev/gemini-api/docs/models) · [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 상시 갱신 문서 |
| 로드맵과 계획 수립 | Claude Opus 5.6 | GPT-6.2 Sol | Opus 5.6은 출시와 동시에 Artificial Analysis **#1**(**65**, Fable 5.2의 **62**보다 앞섬)을 차지했고, Sol은 MTok당 **$2**/**$10**인 OpenAI의 일상 업무 기본 모델입니다<br>[Claude Opus 5.6 takes the #1 spot](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) · [API models](https://developers.openai.com/api/docs/models) · 📅 12/21/26 |
| 리스크와 RAID 분석 | Claude Opus 5.6 | Claude Sonnet 5.6 | Anthropic이 대부분의 작업에 기본으로 권장하는 모델이며, 여러 문서를 가로지르는 RAID 검토 같은 장시간 에이전틱 코딩 및 지식 작업용으로 만들어졌습니다<br>[Models overview](https://platform.claude.com/docs/en/models/overview) · 📄 상시 갱신 문서 |
| Jira, Confluence, GitHub 에이전트 자동화 | Claude Opus 5.6 | Claude Sonnet 5.6 | Claude Code의 에이전틱 도구 호출(tool-calling)을 위해 만들어졌습니다. 새로운 비즈니스 프로세스 자동화 테스트인 AutomationBench 1.5에서 Opus 5.6은 Opus 5.5 점수의 두 배를 넘겼지만(**63.0%**, 기존 27%), 여전히 Gemini 4 Neon이 **71.0%로** 앞섭니다<br>[Anthropic launches Claude Opus 5.6 and Sonnet 5.6, debuts multi-agent Constitution](https://venturebeat.com/technology/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-at-flat-api-prices-debuts-claude-3d-builds-and-new-multi-agent-constitution) · 📅 12/21/26<br>[BFCL V4](https://gorilla.cs.berkeley.edu/leaderboard.html) · [SWE-bench](https://www.swebench.com/) · 📄 상시 갱신 문서 |
| 슬라이드와 경영진 요약 | Claude Opus 5.6 | Gemini Helium | Opus 5.6은 이제 가장 어려운 글쓰기와 종합 분석에서 Artificial Analysis 1위입니다(**65**, Fable 5.2의 **62**보다 앞섬). Helium은 **$1.50**/**$7.50**인 Google의 빠르고 저렴한 일상 등급으로, 12/18/26 Hydrogen을 대체했습니다<br>[Claude Opus 5.6 takes the #1 spot](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) · [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · 📅 12/21/26 |
| 스프레드시트와 데이터 분석 | GPT-6.3 Astra | GPT-6.2 Sol | Astra는 가장 어려운 작업을 위한 OpenAI의 플래그십이고, Sol은 토큰당 가격이 Astra의 4분의 1인 일상 업무 기본 모델입니다<br>[API models](https://developers.openai.com/api/docs/models) · 📄 상시 갱신 문서 |
| 빠른 초안 작성과 이메일 | Claude Sonnet 5.6 | Claude Haiku 5.5 | Haiku 5.5는 프롬프트 100K 토큰 미만에서 MTok당 **$0.10**/**$0.50**로, Anthropic에서 가장 저렴한 등급입니다<br>[Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · 📄 상시 갱신 문서 |
| 대량 선별과 분류 | Claude Haiku 5.5 | Claude Haiku 5.5 | Haiku 5.5와 GPT-6 Luna는 프롬프트 100K 토큰 미만에서 가격이 MTok당 **$0.10**/**$0.50**로 같지만 Haiku 5.5의 점수가 더 높습니다(**34** 대 **24**, Artificial Analysis Index v5.1). 둘 다 Batch API에서 **50% 할인**을 지원합니다<br>[API models](https://developers.openai.com/api/docs/models) · [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) · [Artificial Analysis](https://artificialanalysis.ai/) · 📅 12/21/26 |
| PM 툴링용 코딩 에이전트 | Claude Opus 5.6 | Claude Sonnet 5.6 | Anthropic은 "장시간 에이전틱 코딩과 지식 노동"용으로 Opus 5.6을 제시하며, 공개 SWE-bench 리더보드가 공급사 전반의 이 역량을 추적합니다<br>[Models overview](https://platform.claude.com/docs/en/models/overview) · [SWE-bench](https://www.swebench.com/) · 📄 상시 갱신 문서 |
| 다국어 작업 | Gemini 4 Neon | GPT-6.2 Sol | 두 공급사 모두 모델 페이지에 폭넓은 언어 지원을 명시하므로, 프로젝트에 필요한 구체적 언어에 맞춰 선택하세요<br>[Gemini models](https://ai.google.dev/gemini-api/docs/models) · [API models](https://developers.openai.com/api/docs/models) · 📄 상시 갱신 문서 |

- 한꺼번에 여러 보고서를 처리할 때: 모델을 바꾸는 대신 같은 모델을 **Batch API 50% 할인**으로 돌리세요 ([A3](#-a3-클라우드-비용-줄이기)).
- 위 모든 작업 중 가장 어려운 종합 분석(다중 소스 프로그램 리뷰, 전략 메모, 매우 긴 에이전트 실행): **Claude Opus 5.6**이 출시와 동시에 Artificial Analysis Intelligence Index **#1**(**65**, Opus 5.5의 59에서 상승)을 차지해 Claude Fable 5.2(**62**)를 작업당 비용 **절반 미만**으로 앞섰고, GPT-6.3 Astra(**61**)와 Gemini 4 Carbon(**55**) 두 모델이 바짝 뒤따랐습니다 ([Claude Opus 5.6 takes the #1 spot](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) · 📅 12/21/26).

## 📈 A2. 클라우드 비용 대비 품질

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
    title "백만 토큰당 입력 가격(USD)"
    x-axis ["Haiku 5.5", "Luna", "Sonnet 5.6", "Sol", "Neon", "Opus 5.6", "Fable 5.2", "Astra"]
    y-axis "MTok당 USD" 0 --> 8
    bar [0.10, 0.10, 2, 2, 3, 4, 8, 8]
```

```mermaid
quadrantChart
    title 품질 대 입력 가격
    x-axis "저렴" --> "고가"
    y-axis "낮은 AA 지수" --> "높은 AA 지수"
    quadrant-1 "프리미엄"
    quadrant-2 "최고 가성비"
    quadrant-3 "저가"
    quadrant-4 "과대 책정"
    Haiku 5.5: [0.06, 0.24]
    Luna: [0.06, 0.00]
    Sonnet 5.6: [0.25, 0.85]
    Sol: [0.25, 0.73]
    Neon: [0.35, 0.85]
    Opus 5.6: [0.45, 1]
    Astra: [0.85, 0.90]
    Fable 5.2: [0.85, 0.93]
```

세로축: Artificial Analysis 지수를 **24**(하단)에서 **65**(상단)까지 환산. 가로축: 입력 가격, MTok당 **$0.10**에서 **$8**까지. Anthropic은 12/21/26에 Opus 5.6과 Sonnet 5.6을 출시했고, Artificial Analysis는 같은 날 Intelligence Index를 v5.1로 옮기며 아래 모든 모델을 다시 채점했습니다. Opus 5.6이 전체 **#1** 자리를 차지했습니다.

| 모델 | MTok당 입력 가격 | Artificial Analysis 지수 | 출처 |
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

## 💰 A3. 클라우드 비용 줄이기

비용을 낮추는 네 가지 전략입니다. 각 항목은 Anthropic 공식 문서로 연결됩니다.

| 전략 | 하는 일 |
|---|---|
| 작업별 모델 라우팅 | 일상 업무에는 [A1](#-a1-pm-작업별-최고의-클라우드-모델)의 가성비 추천을 쓰고, 품질 추천은 어려운 사례를 위해 아껴두기 ([Models overview](https://platform.claude.com/docs/en/models/overview)) · 📄 상시 갱신 문서 |
| Batch API | 긴급하지 않은 실행(주간 보고서 일괄 처리 등)의 입력·출력 **50% 할인** ([Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)) · 📄 상시 갱신 문서 |
| 프롬프트 캐싱 | 반복되는 시스템 프롬프트와 문서는 캐시에서 읽으며, 입력 가격의 **0.025배**(Fable 5.2), **0.05배**(Opus 5.6, Sonnet 5.6), **0.1배**(Haiku 5.5)만 냄 ([Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)) · 📄 상시 갱신 문서 |
| 추론 노력(reasoning effort) | 일상 업무는 추론 수준을 낮추기. 모델이 덜 생각하고, 도구 호출도 줄고 짧아짐 ([Effort](https://platform.claude.com/docs/en/build-with-claude/effort)) · 📄 상시 갱신 문서 |

## 🟠 A4. Anthropic Claude (Claude Code)

모두 1M 토큰 컨텍스트, 최대 출력 128K, 텍스트와 이미지 입력을 지원합니다. 클라우드 모델이므로 로컬 RAM이 필요 없습니다.

| # | 모델 | 용도 | [Artificial Analysis](https://artificialanalysis.ai/) ⬆️ | [LMArena Text](https://lmarena.ai/leaderboard/text) ⬆️ |
|---|---|---|---|---|
| 1 | **Opus 5.6** | 보고서 초안 작성과 종합 분석의 기본값. 출시와 동시에 Artificial Analysis **#1** 자리를 차지했고, 작업당 비용은 Fable 5.2의 **절반 미만** | **65** (#1) | 아직 미등재 |
| 2 | **Fable 5.2** | 가장 어려운 추론과 장시간 에이전트 작업 | 62 | 1,502 (#8) |
| 3 | **Sonnet 5.6** | 더 낮은 비용으로 일상적인 주간 요약 | 59 | 아직 미등재 |
| 4 | **Haiku 5.5** | 대량 태깅과 조회, 보통 Batch API 사용 | 34 | 1,421 (#139) |

- 📅 Artificial Analysis 확인일 12/21/26(추론, 지식, 에이전틱 테스트를 종합한 독립 지표, 0~100. Opus 5.6과 Sonnet 5.6이 출시된 같은 날 Index v5.1로 옮기며 모든 모델을 다시 채점했으므로, 이 수치는 12/21/26 이전 날짜의 수치와 비교할 수 없습니다). LMArena 스냅샷 11/22/26(사람이 익명 답변 두 개 중 나은 쪽에 투표하는 Elo 점수). Opus 5.6이나 Sonnet 5.6은 아직 반영되지 않았습니다.
- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)(Anthropic): 가격은 Opus 5.5/Sonnet 5.5와 동일. Opus 5.6은 시각, 공간 추론, 프런트엔드/3D 작업에서 뚜렷이 향상되었고, Sonnet 5.6은 이제 claude.ai 무료 플랜의 기본 모델입니다 · 📅 12/21/26
- [Claude Opus 5.6 takes the #1 spot on the Artificial Analysis Intelligence Index](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6)(Artificial Analysis): **65** 대 Fable 5.2의 62, 작업당 비용은 Fable 5.2의 절반 미만 · 📅 12/21/26
- [Models overview](https://platform.claude.com/docs/en/models/overview) · 📄 상시 갱신 문서
- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing): Batch API와 프롬프트 캐싱 할인은 중복 적용됩니다. · 📄 상시 갱신 문서
- Claude Code에서: `/model opusplan`(Opus가 계획, Sonnet이 실행), 작업별 `/effort`; [Model configuration](https://code.claude.com/docs/en/model-config) 참고 · 📄 상시 갱신 문서
- [Skills over MCP, Tasks, and more](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) (Anthropic): MCP 서버가 이제 도구와 함께 스킬을 제공할 수 있으며, Claude와 Claude Code에서 퍼블릭 베타로 제공됩니다. Atlassian은 초기 파트너로서 이를 활용해 Claude가 PM 업무에 더 깊은 Jira/Confluence 조직 컨텍스트를 참고하도록 하고 있습니다 · 📅 11/24/26
- [Claude projects now in beta on Team and Enterprise plans](https://claude.com/changelog/claude-projects-beta-team-enterprise) (Anthropic): RFP 답변이나 코드 마이그레이션 같은 큰 작업을 Claude에게 맡기면 조정자(coordinator) 대화가 이를 여러 스레드로 나눠 병렬로 실행하고(스레드마다 별도의 컨텍스트 창 사용) 결과를 보고합니다. Team 조직은 **12/9/26**부터 Owner가 옵트아웃하지 않는 한 기본으로 켜지며, Enterprise는 옵트인 상태를 유지합니다 · 📅 11/30/26
- [Multiagent orchestration](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration) (Anthropic 문서): 세션에서 리드 에이전트(예: Opus 5.6)를 정의해 서브에이전트(subagent), 어드바이저(advisor), 워크플로 실행에 작업을 위임할 수 있습니다. 사전 정의된 에이전트 구성, vault 기반 자격 증명, 병렬 워크플로 실행을 지원하며, 계약 검토를 여러 에이전트에 나눠 맡기는 것 같은 PM 작업에 유용합니다 · 📄 상시 갱신 문서
- [Anthropic launches Claude Opus 5.6 and Sonnet 5.6, debuts multi-agent Constitution](https://venturebeat.com/technology/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-at-flat-api-prices-debuts-claude-3d-builds-and-new-multi-agent-constitution) (VentureBeat): 개정된 Constitution은 이제 Claude가 자신의 다른 인스턴스를 포함한 다른 AI 에이전트와 협업할 때의 행동 규범을 정합니다. 의심스러운 지시는 알리고, 파괴적인 작업 전에는 사람의 승인을 구해야 합니다. PM 자동화를 위해 Claude 에이전트를 연결해 쓰는 모든 사람에게 관련된 내용입니다 · 📅 12/21/26

## 🟢 A5. OpenAI GPT (Codex, ChatGPT)

Codex의 기본 컨텍스트는 모델에 따라 다릅니다. GPT-6.2 Sol은 **500,000 토큰**, GPT-6.3 Astra는 **272,000**이며, `codex -m gpt-6.2-sol` 또는 `/model`로 모델을 전환합니다. 클라우드 모델이므로 로컬 RAM이 필요 없습니다.

| # | 모델 | 용도 | [Artificial Analysis](https://artificialanalysis.ai/) ⬆️ | [LMArena Text](https://lmarena.ai/leaderboard/text) ⬆️ |
|---|---|---|---|---|
| 1 | **GPT-6.2 Sol** | 주간 보고서의 기본값, 지능과 비용의 균형 | 54 | 1,464 (#64) |
| 2 | **GPT-6.3 Astra** | 가장 어려운 팀 간 조사 업무(12/11/26 출시, 100만 토큰당 $8/$40) | 61 | 아직 미등재 |
| 3 | **GPT-6 Luna** | 반복적인 서식 작업, 대량 처리, 비용에 민감한 작업 | 24 | 1,443 (#99) |

- 📅 Artificial Analysis 확인일 12/21/26, Index v5.1(Claude Opus 5.6이 출시되어 전체 **#1** 자리를 차지한 같은 날 다시 채점됨. [A4](#-a4-anthropic-claude-claude-code) 참고). LMArena 스냅샷 11/22/26.
- [API models](https://developers.openai.com/api/docs/models) · 📄 상시 갱신 문서
- [Codex models](https://developers.openai.com/codex/models) · 📄 상시 갱신 문서

## 🔵 A6. Google Gemini (Antigravity CLI `agy`)

모두 1M 토큰 컨텍스트와 텍스트, 이미지, 오디오, 비디오, PDF 입력을 지원하므로 긴 PDF, 슬라이드, 회의 녹음 및 녹화 자료에 잘 맞습니다. 클라우드 모델이므로 로컬 RAM이 필요 없습니다.

| # | 모델 | 용도 | [Artificial Analysis](https://artificialanalysis.ai/) ⬆️ | [LMArena Text](https://lmarena.ai/leaderboard/text) ⬆️ |
|---|---|---|---|---|
| 1 | **Gemini 4 Neon** | 더 깊은 추론을 위한 최고의 기본값. MTok당 **$3**/**$15**로 Carbon의 **$4**/**$20**보다 **25%** 저렴 ([Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing)) | 59 | 1,512 (#3) |
| 2 | **Gemini Helium** | 빠른 일상 업무, 대량 작업, 도구를 많이 쓰는 에이전트 실행. **12/18/26** Hydrogen을 대체했고 가격은 MTok당 **$1.50**/**$7.50**로 같음. Agents' Last Exam은 **74.3%**(기존 67.3%), GraphWalks 긴 컨텍스트는 **86.8%**(기존 58.5%)로 상승 | 아직 미등재 | 아직 미등재 |
| 3 | **Gemini 4 Carbon** | 가장 어려운 장시간 작업과 보안 작업 전용 | 55 | 1,527 (#1) |

- 📅 Artificial Analysis 확인일 12/21/26, Index v5.1(Claude Opus 5.6이 출시된 같은 날 다시 채점됨. [A4](#-a4-anthropic-claude-claude-code) 참고). LMArena 스냅샷 11/22/26. Gemini Helium은 LMArena 스냅샷 이후에 출시되었으며, 위 벤치마크 수치는 Google의 출시 발표 글에서 가져온 것입니다.
- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · 📅 12/18/26
- [Gemini models](https://ai.google.dev/gemini-api/docs/models) · 📄 상시 갱신 문서
- [Antigravity CLI reference](https://antigravity.google/docs/cli/reference/): `agy models`는 모델 목록을 보여주고, `--model`로 선택하며, `--effort`로 추론 노력 수준을 정합니다. · 📄 상시 갱신 문서
- [Introducing Antigravity CLI](https://antigravity.google/blog/introducing-google-antigravity-cli/): Gemini CLI의 후속작인 Google의 터미널 에이전트. · 📅 5/19/26

## 💻 파트 B. 로컬 모델 (내 머신에서 실행)

이 파트의 모든 항목은 내 하드웨어에서 실행됩니다. 토큰당 비용은 없지만, 가장 어려운 종합 분석 작업에서는 품질이 파트 A의 클라우드 추천보다 훨씬 낮습니다.

- **하드웨어별(B1~B6):** [B1](#-b1-하드웨어별로-고르기)에서 보유한 머신을 찾은 뒤, 설치 방법과 명령어는 해당 섹션을 따라가세요.
- **모델별(B7, B8):** PM 작업별로 어떤 모델이 맞는지, 그리고 모든 모델의 크기와 라이선스.
- **작업별(B9~B13):** 음성, 화자, 회의록, PDF, 리더보드.

## 🧭 B1. 하드웨어별로 고르기

보유한 머신을 찾은 뒤, 설치 방법과 바로 붙여넣는 명령어는 해당 섹션에서 확인하세요. 관건은 메모리입니다. 모델이 들어가고도 텍스트를 처리할 여유 공간이 남아야 합니다.

| 보유한 사양 | 실행할 모델 |
|---|---|
| 🍎 16~24GB Mac | 초안 작성에는 Ternary Bonsai 2 27B, 슬라이드와 오디오에는 Gemma 4 12B ([B3](#-b3-mac-apple-silicon)) |
| 🍎 32~48GB Mac | 🏆 Muse Glimmer 1.5, 에이전트 작업에는 Qwen3.8-27B ([B3](#-b3-mac-apple-silicon)) |
| 🍎 64GB 이상 Mac | 🏆 Qwen4-35B-A3B, 빠르고 이 등급에서 BenchLM 최고 점수; Muse Glimmer 1.5는 Artificial Analysis 점수가 더 높음 ([B3](#-b3-mac-apple-silicon)) |
| 🔴 AMD Ryzen AI Max+ 395 (64~128GB) | 🏆 내장 Radeon GPU에서 Qwen4-35B-A3B ([B4](#-b4-amd-ryzen-ai-max-radeon)) |
| 🟢 24GB NVIDIA GPU(예: RTX 4090) | 🏆 Muse Glimmer 1.5, 가장 가벼운 에이전트 구성에는 GLM-4.7-Flash ([B5](#-b5-nvidia-geforce-rtx-dgx-spark)) |
| 🟢 NVIDIA DGX Spark(128GB) | Qwen4-35B-A3B. 아카이브 전체를 1M 토큰으로 처리할 때는 Nemotron 3.5 Super VL ([B5](#-b5-nvidia-geforce-rtx-dgx-spark)) |
| 💻 GPU 없는 노트북 | 8GB: Gemma 4 E4B. 16GB: 초안에는 Ternary Bonsai 2 27B, 더 빠른 선별에는 LFM2.5-8B-A1B. 오디오에는 Cohere Transcribe 2 Nano ([B6](#-b6-gpu-없는-노트북-또는-pc)) |

- 칩별 속도: [B2](#-b2-하드웨어별-속도). PM 작업별 추천 모델: [B7](#-b7-pm-작업별-최고의-로컬-모델). 다운로드 크기를 포함한 모든 모델: [B8](#-b8-로컬-모델-카탈로그).

## 🔌 B2. 하드웨어별 속도

추천하는 모든 로컬 모델을 한 표에 모았습니다. 각 칩에서 실행되는지, 얼마나 빠른지를 보여줍니다. ✅ 실행됨(최적화 빌드) · ⚠️ 커뮤니티 빌드이거나 부분 지원 · ❌ 해당 칩용 빌드 없음. 수치는 저희가 12/13/26(Vein은 12/27/26)에 직접 측정한 속도이며, NVIDIA DGX Spark와 Apple M5 Max 열만 추정치(~)입니다.

<!-- hw-chart:start -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/hw-speed-dark.svg">
  <img alt="아래 표의 막대그래프: NVIDIA DGX Spark(추정), AMD Radeon 8060S GPU, AMD Ryzen AI Max+ 395 CPU 전용, Apple M5 Pro, Apple M5 Max(추정)에서 각 로컬 모델의 속도. 막대가 길수록 빠름" src="images/hw-speed-light.svg">
</picture>

<!-- hw-chart:end -->

| 모델 | ![NVIDIA](images/badge-nvidia-gpu.svg)<br>DGX&nbsp;Spark<br>GB10 (추정) | ![AMD GPU](images/badge-amd-gpu.svg)<br>Radeon&nbsp;8060S<br>(Ryzen AI Max+ 395 내장) | ![AMD CPU](images/badge-amd-cpu.svg)<br>Ryzen&nbsp;AI&nbsp;Max+ 395<br>(16코어, GPU 비활성) | ![Apple GPU](images/badge-apple-gpu.svg)<br>M5 Pro<br>MacBook&nbsp;Pro<br>(20코어 GPU) | ![Apple GPU](images/badge-apple-gpu.svg)<br>M5 Max<br>Mac&nbsp;Studio<br>(40코어 GPU, 추정) |
|---|:-:|:-:|:-:|:-:|:-:|
| **💻 로컬 LLM** (초당 토큰 ⬆️) | | | | | |
| Qwen4-35B-A3B | ✅ ~52 | ✅ 49 | ✅ 14 | ✅ 75 | ✅ ~150 |
| Inkling 2 Mini | ✅ ~45 | ✅ 42 | ✅ 9 | ✅ 90 | ✅ ~180 |
| Ternary Bonsai 2 27B | ✅ ~21 | ✅ 20 | ✅ 8 | ✅ 27 | ✅ ~54 |
| LFM2.5-8B-A1B | ✅ ~125 | ✅ 117 | ✅ 47 | ✅ 172 | ✅ ~340 |
| **🎤 음성 인식(STT)** (실시간 배속 ⬆️) | | | | | |
| Cohere Transcribe 2 | ✅ | ✅ 18x | ✅ 17x | ✅ 108x | ✅ ~220x |
| Vein 앱의 Cohere Transcribe 2 | ❌ | ❌ | ❌ | ✅ 345x | ✅ 시간 미측정 |
| Cohere Transcribe 2 Nano | ✅ | ✅ 117x | ✅ 43x | ✅ 218x | ✅ ~440x |
| VibeVoice-ASR | ✅ | ❌ | ⚠️ 0.11x 미만 | ✅ 3.7x | ✅ ~7x |
| Whisper large-v3 | ✅ | ✅ 9.6x | ✅ 2.2x | ✅ 20x | ✅ ~40x |
| Voxtral Mini 4B Realtime | ✅ | ❌ | ❌ | ✅ 4.2x | ✅ ~8x |
| pyannote community-1 | ✅ | ❌ | ✅ 시간 미측정 | ⚠️ CPU | ⚠️ CPU |
| **📄 PDF 읽기** (페이지당 초 ⬇️) | | | | | |
| PaddleOCR-VL-1.8 | ✅ | ⚠️ 6.3 [^read] | ✅ 290 | ⚠️ 2.1 [^read] | ⚠️ ~1.1 [^read] |
| Granite Docling V2 | ✅ | ❌ | ✅ 82 | ✅ 7.6 | ✅ ~3.8 |

- **측정 방법:**
  - 두 머신 모두 같은 입력을 사용했습니다: 요약할 3,100 토큰 상태 보고서, 8.4분 녹음, 스캔된 OmniDocBench 페이지 10장.
  - AMD: 사용 가능 메모리 약 123GB, ROCm 기반 Ollama 0.40, Vulkan 기반 llama.cpp와 whisper.cpp. AMD CPU는 PaddleOCR-VL에서 8페이지, Granite Docling V2에서 3페이지를 실행했습니다.
  - Apple: 메모리 64GB MacBook Pro, Ollama, mlx-audio, mlx-whisper, mlx-vlm.
- **Mac에서 더 빠른 Vein 앱:** 무료 오픈소스 앱([Vein](https://github.com/AidenGeunGeun/Vein) · 📄 상시 갱신 문서)으로, Cohere Transcribe 2를 더 압축한 빌드를 실행하며 Neural Engine을 GPU와 함께 쓸 수 있습니다. Apple Silicon, macOS 26 이상, 디스크 여유 공간 7GB가 필요합니다.
  - 속도: 같은 M5 Pro에서 Vein 0.1.5와 mlx-audio(8비트 모델)를 비교했으며, 둘 다 모델을 미리 로드한 상태의 `clean` 텍스트 모드였습니다. 8.4분 녹음은 Vein에서 1.5초, mlx-audio에서 4.6초가 걸렸고, 60분짜리 실적 발표 통화는 7.3초와 28.5초가 걸렸습니다(각각 5회와 3회 실행의 중앙값).
  - 품질: 사실상 같습니다. 실적 발표 통화 8건(8.3시간), 짧은 영어 클립 646개, 짧은 한국어 클립 382개의 각 테스트에서 오류율 차이는 0.1%p 미만이었습니다.
  - 제한: 이 앱은 `clean` 모드를 쓰므로 군말(filler words)과 잘못 시작한 말이 빠질 수 있습니다. 말한 그대로에 더 가까운 전사본이 필요하면 mlx-audio를 `verbatim` 모드로 쓰세요. Vein은 SRT나 VTT 자막이 아니라 문단마다 시간이 표시된 Markdown을 작성합니다.
  - M5 Max는 시간을 측정하지 않았습니다. Vein은 Neural Engine도 쓰기 때문에, GPU 코어가 두 배라고 속도가 두 배가 되지는 않을 수 있습니다.
- **NVIDIA DGX Spark 추정치:** LLM 생성 속도는 메모리 대역폭에 좌우되는데, DGX Spark는 273GB/s ([NVIDIA](https://docs.nvidia.com/dgx/dgx-spark/hardware.html))로 Ryzen AI Max+ 395의 256GB/s ([AMD](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html))보다 높으므로, LLM 수치는 저희 AMD GPU 수치에 1.07을 곱한 값입니다. 음성과 PDF 작업은 순수 연산 성능에 더 좌우되며 이 부분은 DGX Spark가 훨씬 강하지만, 같은 모델로 공개된 테스트가 없어 추정할 수 없으므로 해당 칸은 지원 여부만 표시했습니다.
- **Apple M5 Max 추정치:** 40코어 GPU M5 Max를 탑재한 Mac Studio는 저희가 테스트한 M5 Pro보다 메모리 대역폭이 두 배(614 vs 307GB/s)이고 GPU 코어 수도 두 배(40 vs 20)입니다 ([Apple Mac Studio specs](https://www.apple.com/mac-studio/specs/), [MacBook Pro specs](https://www.apple.com/macbook-pro/specs/)). 그래서 수치는 저희 M5 Pro 수치에 2를 곱한 값이며, 실제 향상 폭은 보통 이보다 조금 낮습니다.
- **읽기 속도:** 사람은 보통 초당 5 토큰을 읽으므로, 여기 있는 모든 LLM은 답변이 스트리밍되는 동안 읽기 속도를 앞섭니다. AMD CPU 단독으로는 같은 칩의 GPU보다 2.5~5배 느립니다.
- 각 칩의 설치 방법과 빌드: [Mac](#-b3-mac-apple-silicon) · [AMD](#-b4-amd-ryzen-ai-max-radeon) · [NVIDIA](#-b5-nvidia-geforce-rtx-dgx-spark) · [GPU 없음](#-b6-gpu-없는-노트북-또는-pc).

[^read]: 읽기 모델만 전체 페이지에 대해 실행했습니다. PaddleOCR-VL은 보통 레이아웃을 먼저 찾은 뒤 각 블록을 읽습니다. AMD CPU의 290초 수치는 8페이지 샘플에서 측정한 2단계 파이프라인 전체를 포함하며, 아래의 더 큰 60페이지 테스트에서는 같은 AMD CPU에서 페이지당 958초가 나왔으므로 이 소규모 샘플 수치는 잠정치로 보십시오.

## 🍎 B3. Mac (Apple Silicon)

Mac은 CPU와 GPU가 메모리 하나를 공유하므로, 64GB Mac은 PC라면 48GB 그래픽카드가 필요한 모델도 실행합니다. 속도는 메모리 대역폭을 따라갑니다.

**내 Mac에 맞는 모델**

| 내 Mac의 메모리 | 실행할 모델(속도는 M5 Pro MacBook Pro 기준) |
|---|---|
| 16~24GB (MacBook Air, 기본 Mac mini) | Ternary Bonsai 2 27B, 초당 27 토큰. LFM2.5-8B-A1B, 초당 172 토큰. 슬라이드, 스크린샷, 오디오에는 Gemma 4 12B |
| 32~48GB | 🏆 Muse Glimmer 1.5(12/18/26 신규, Artificial Analysis 지수 **31.0**으로 24.7인 Qwen4-35B-A3B보다 높고 용량은 더 작음). Inkling 2 Mini, 초당 90 토큰. 에이전트·도구 호출 작업에는 Qwen3.8-27B |
| 64~96GB (MacBook Pro M5 Pro/Max, Mac mini, Mac Studio) | 🏆 Qwen4-35B-A3B, 초당 75 토큰 |
| 128GB 이상 (MacBook Pro M5 Max, Mac Studio) | 프로젝트 아카이브 전체를 1M 토큰으로 처리할 때는 Nemotron 3.5 Super VL |

**Mac별 메모리 대역폭** (높을수록 빠름. Apple 스펙 페이지: [MacBook Air](https://www.apple.com/macbook-air/specs/), [MacBook Pro](https://www.apple.com/macbook-pro/specs/), [Mac mini](https://www.apple.com/mac-mini/specs/), [Mac Studio](https://www.apple.com/mac-studio/specs/) · 📄 상시 갱신 문서)

| Mac | 메모리 대역폭, 최대 메모리 |
|---|---|
| MacBook Air (M5) | 153GB/s, 최대 32GB |
| Mac mini (M5, M5 Pro) | 153~307GB/s, 최대 64GB |
| MacBook Pro (M5, M5 Pro, M5 Max) | 153~614GB/s, 최대 128GB |
| Mac Studio (M5 Max, M5 Ultra) | 460GB/s~1.2TB/s, 최대 512GB |

**설치와 실행** (하나 선택)

| 앱 | 적합한 경우 |
|---|---|
| [Ollama](https://ollama.com/download) · 📄 상시 갱신 문서 | 가장 쉬운 시작, 모델당 명령어 하나. Apple Silicon에서 Apple의 MLX 엔진 지원 추가 ([Ollama blog](https://ollama.com/blog/mlx) · 📅 3/30/26) |
| [LM Studio](https://lmstudio.ai/docs/app) · 📄 상시 갱신 문서 | 채팅창이 있는 데스크톱 앱. MLX 모델을 실행하고 Claude Code나 Codex를 위한 OpenAI 호환 엔드포인트를 제공 |
| [mlx-lm](https://github.com/ml-explore/mlx-lm) · 📄 상시 갱신 문서 | 커맨드라인에서 쓰는 Apple 자체 MLX 라이브러리. 최신 MLX 빌드가 가장 먼저 올라옴 |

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

**추천 모델의 Mac 빌드**
- Qwen4-35B-A3B: [MLX 4비트](https://huggingface.co/mlx-community/Qwen4-35B-A3B-4bit).
- Ternary Bonsai 2.5 27B(위에서 추천한 Bonsai 2보다 새 버전, 아직 점수 없음): [공식 MLX 2비트](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-mlx-2bit).
- LFM2.5-8B-A1B: [공식 MLX 8비트](https://huggingface.co/LiquidAI/LFM2.5-8B-A1B-MLX-8bit).
- Qwen3.8-27B: [공식 MLX 빌드](https://ollama.com/library/qwen3.8)(`qwen3.8:27b-mlx`).
- Inkling 2 Mini: Ollama(Metal) 경유.
- Gemma 4 12B: [Unsloth GGUF 빌드](https://huggingface.co/unsloth/gemma-4-12b-it-GGUF).
- Mac에서의 음성과 PDF: mlx-whisper, mlx-audio, MLX-VLM ([B9](#-b9-음성-인식과-자막), [B12](#-b12-로컬에서-pdf-읽기빠르고-비공개로)).

**팁**
- 64GB Mac에서 GPU 와이어드 메모리 한도를 임시로 올리려면 `sudo sysctl iogpu.wired_limit_mb=57344`를 실행하세요. 와이어드 GPU 메모리를 최대 56GB까지 쓸 수 있게 되므로, macOS와 다른 앱이 쓸 여유분은 따로 남겨 두세요. 이 설정은 재시작하면 초기화됩니다 ([llama.cpp discussion](https://github.com/ggml-org/llama.cpp/discussions/2182) · 📄 상시 갱신 문서).
- 큰 모델을 로드하기 전에 브라우저 등 메모리를 많이 쓰는 앱을 종료하세요. 같은 메모리를 공유하기 때문입니다.

**Apple의 온디바이스 모델 (Mac, iPhone, iPad)**

| 도구 | 하는 일 | 필요 RAM |
|---|---|---|
| [Foundation Models framework](https://developer.apple.com/foundation-models-framework/) · 📄 상시 갱신 문서 | Apple의 온디바이스 모델과 Private Cloud Compute, 그리고 서드파티 모델(Claude, Gemini, MLX)을 위한 Swift API, 요약과 인앱 에이전트용으로 설계됨. Apple Intelligence 지원 기기 필요 | **8GB** |
| [MLX-VLM](https://github.com/Neywa-Labs/mlx-vlm) · 📄 상시 갱신 문서 | Apple Silicon에서 로컬로 비전-언어 모델(스크린샷, 슬라이드, 스캔된 페이지)을 실행 | 모델에 따라 다름 ([B8](#-b8-로컬-모델-카탈로그)) |

**공개 벤치마크 결과**
- [Apple Foundation Models, third generation](https://machinelearning.apple.com/research/introducing-third-generation-of-apple-foundation-models)(Apple 자체 사람 선호도 평가, 독립 평가 아님) · 📅 6/8/26
  - 서버 모델이 평가자에게 선호된 비율은 64.7%로, 2025년 모델의 8.7%에서 상승했습니다.
  - Apple의 온디바이스 모델을 채점하는 독립 리더보드는 없습니다.

## 🔴 B4. AMD (Ryzen AI Max, Radeon)

Ryzen AI Max+ 395는 내장 Radeon 8060S GPU와 최대 128GB의 메모리를 공유하므로, 64GB Mac에서 돌아가는 48GB급 이상 모델을 똑같이 실행합니다.

**내 AMD 머신에 맞는 모델**

| 내 AMD 머신 | 실행할 모델(메모리 크기에 맞춰 선정, 참고 속도는 Ryzen AI Max+ 395의 Radeon 8060S / 16코어 CPU 기준) |
|---|---|
| Ryzen AI Max+ 395, 64~128GB | 🏆 Qwen4-35B-A3B, 초당 49 / 14 토큰. 128GB에서는 Nemotron 3.5 Super VL |
| 24GB Radeon GPU | Inkling 2 Mini, 초당 42 / 9 토큰. 에이전트 작업에는 GLM-4.7-Flash. Muse Glimmer 1.5도 들어가지만 Radeon에서의 속도는 아직 측정하지 않음 |
| 12~16GB Radeon GPU | Ternary Bonsai 2 27B, 초당 20 / 8 토큰. Gemma 4 12B |
| 8GB Radeon GPU | LFM2.5-8B-A1B, 초당 117 / 47 토큰 |

**설치와 실행** (하나 선택)

| 앱 | 적합한 경우 |
|---|---|
| [Ollama](https://ollama.com/download) · 📄 상시 갱신 문서 | Linux와 Windows에서 가장 쉬운 시작, ROCm에서 실행 |
| [LM Studio](https://developer.amd.com/playbooks/lmstudio-rocm-llms/) · 📄 상시 갱신 문서 | 데스크톱 앱. Ctrl+Shift+R을 누른 뒤 ROCm이나 Vulkan 런타임 선택(AMD 플레이북) |
| [llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) · 📄 상시 갱신 문서 | 커맨드라인. Vulkan 빌드는 최근 모든 Radeon GPU에서 실행 |

```bash
# Ollama on Linux (Windows: installer from https://ollama.com/download)
curl -fsSL https://ollama.com/install.sh | sh
ollama run qwen4
```

**추천 모델의 AMD 빌드**
- Qwen4-35B-A3B: AMD [MXFP4 빌드](https://huggingface.co/amd/Qwen4-35B-A3B-Quark-MXFP4).
- Inkling 2 Mini: [커뮤니티 FP8 ROCm 빌드](https://huggingface.co/seekr-org/Inkling-2-Mini-FP8-ROCm).
- Ternary Bonsai 27B(Bonsai 2가 아니라 첫 번째 Bonsai): [커뮤니티 ROCm 빌드](https://huggingface.co/ciruai/Ternary-Bonsai-27B-AMD-Strix-Halo)(Strix Halo 전용).
- LFM2.5-8B-A1B: 범용 llama.cpp Vulkan 경유(AMD 전용 빌드는 더 작은 LFM2 모델에만 존재).
- Gemma 4 12B, E4B: llama.cpp 또는 Ollama 경유.

**팁**
- Linux의 Ryzen AI Max+ 395: AMD는 BIOS에서 작은 고정 그래픽 메모리(0.5GB)를 설정하고 나머지는 GPU가 필요에 따라 빌려 쓰게 두는 방식을 권장합니다 ([AMD ROCm docs](https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html) · 📄 상시 갱신 문서).
- Ryzen AI Max(Strix Halo)용 로컬 모델 동영상: [09](09-learn-videos-and-courses.md#-amd-하드웨어에서의-로컬-airyzen-ai-max-strix-halo).

## 🟢 B5. NVIDIA (GeForce RTX, DGX Spark)

GeForce RTX 카드는 메모리에 들어가는 모델에서 가장 빠르고, DGX Spark는 공유 메모리가 128GB라서 대형 모델까지 실행합니다.

**내 NVIDIA 머신에 맞는 모델**

| 내 NVIDIA 머신 | 실행할 모델 |
|---|---|
| DGX Spark(128GB) | 🏆 Qwen4-35B-A3B, 추정 초당 ~52 토큰. 1M 토큰 처리에는 Nemotron 3.5 Super VL |
| 24GB GPU(예: RTX 4090) | 🏆 Muse Glimmer 1.5. Inkling 2 Mini. 에이전트 작업에는 GLM-4.7-Flash 또는 Qwen3.8-27B |
| 12~16GB GPU | Ternary Bonsai 2 27B. Gemma 4 12B |
| 8GB GPU | LFM2.5-8B-A1B |
| Blackwell GPU, 16GB | 라우팅과 선별에는 Nemotron 3.5 Decision 8B(NVFP4 빌드) |

**설치와 실행** (하나 선택)

| 앱 | 적합한 경우 |
|---|---|
| [Ollama](https://docs.ollama.com/gpu) · 📄 상시 갱신 문서 | 가장 쉬운 시작, 지원되는 NVIDIA GPU를 자동 감지. RTX 세대에 필요한 드라이버는 Ollama의 최신 GPU 표에서 확인하세요. DGX Spark는 NVIDIA가 제공하는 자체 소프트웨어 스택을 사용합니다. |
| [LM Studio](https://lmstudio.ai/docs/app) · 📄 상시 갱신 문서 | 채팅창과 OpenAI 호환 엔드포인트가 있는 데스크톱 앱 |
| [vLLM](https://docs.vllm.ai/en/latest/getting_started/quickstart/) · 📄 상시 갱신 문서 | 팀용 공유 서버: `pip install vllm` 한 뒤 `vllm serve <model>` |
| [NVIDIA NIM](https://www.nvidia.com/en-us/ai-data-science/products/nim-microservices/) · 📄 상시 갱신 문서 | 바로 쓰는 모델 컨테이너, RTX AI PC용 NIM 포함 |
| [DGX Spark playbooks](https://build.nvidia.com/spark) · 📄 상시 갱신 문서 | DGX Spark를 위한 NVIDIA의 단계별 설치 가이드 |

```bash
# Ollama on Linux (Windows: installer from https://ollama.com/download)
curl -fsSL https://ollama.com/install.sh | sh
ollama run muse-glimmer-1.5 # 24 GB GPU (Ollama v0.40.25+)
```

**추천 모델의 NVIDIA 빌드**
- Muse Glimmer 1.5: [Ollama](https://ollama.com/library/muse-glimmer-1.5)(`ollama run muse-glimmer-1.5`, v0.40.25 이상 필요). llama.cpp용 Unsloth GGUF. vLLM과 SGLang 지원은 진행 중.
- Qwen4-35B-A3B: vLLM과 Ollama(CUDA).
- Inkling 2 Mini: vLLM과 NIM.
- Ternary Bonsai 2 27B: llama.cpp와 Ollama(CUDA).
- LFM2.5-8B-A1B: vLLM, SGLang, llama.cpp.
- Gemma 4 12B, E4B: llama.cpp 또는 Ollama(CUDA) 경유.
- Qwen3.8-27B: [NVFP4 빌드](https://huggingface.co/nvidia/Qwen3.8-27B-NVFP4).
- GLM-4.7-Flash: vLLM과 SGLang(main 브랜치)으로 서빙, 그 외에는 표준 Hugging Face Transformers.
- Nemotron 3.5 Super VL: 데이터센터 GPU용 NVFP4, llama.cpp용 [Unsloth GGUF 양자화(quantization) 빌드](https://huggingface.co/unsloth/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-GGUF).

## 💻 B6. GPU 없는 노트북 또는 PC

소형 모델은 프로세서만으로도 실행됩니다. 초안이나 짧은 요약 정도를 기대하고, 긴 보고서는 기대하지 마세요.

| 보유 메모리 | 실행할 모델 |
|---|---|
| 8GB | Gemma 4 E4B(텍스트, 이미지, 오디오를 한 모델로 처리). 약 30억 파라미터의 소형 모델 ([GPT4All requirements](https://github.com/nomic-ai/gpt4all/blob/main/gpt4all-chat/system_requirements.md) · 📄 상시 갱신 문서) |
| 16GB | 초안 작성에는 Ternary Bonsai 2 27B, 더 빠른 선별에는 LFM2.5-8B-A1B. 약 80억 파라미터까지의 일반 4비트 모델 |
| 오디오와 PDF | 녹음에는 Cohere Transcribe 2 Nano ([B9](#-b9-음성-인식과-자막)). Docling은 큰 모델 없이 디지털 PDF의 텍스트 레이어를 그대로 복사(처음 쓸 때 작은 레이아웃·표 모델을 내려받음) ([B12](#-b12-로컬에서-pdf-읽기빠르고-비공개로)) |

```bash
# Ollama uses the processor when there is no GPU
curl -fsSL https://ollama.com/install.sh | sh   # Windows: irm https://ollama.com/install.ps1 | iex
ollama run lfm2.5:8b
```

- 빠른 16코어 데스크톱 프로세서(Ryzen AI Max+ 395, GPU 비활성)의 속도는 [B2](#-b2-하드웨어별-속도)의 CPU 열을 참고하세요. LFM2.5-8B-A1B는 초당 47 토큰을 기록했습니다. 일반 노트북은 더 느립니다.
- 작업에 이보다 높은 성능이 필요하면, 로컬과 클라우드로 나누는 하이브리드 방식을 쓰거나 ([파트 C](#-파트-c-하이브리드-클라우드와-로컬-함께-쓰기)), 작업이 민감하지 않다면 클라우드 모델을 쓰세요 ([파트 A](#-파트-a-클라우드-프런티어-모델)).

## 📋 B7. PM 작업별 최고의 로컬 모델

보유한 메모리에 맞는 열을 고르세요. 모델 상세 정보, 다운로드, 라이선스는 [B8](#-b8-로컬-모델-카탈로그)에 있습니다.

| PM 작업 | 8~16GB | 24~32GB | 48GB 이상 GPU 또는 64GB 이상 Mac |
|---|---|---|---|
| 로컬 메모 기반 상태 보고서 초안 작성 | Ternary Bonsai 2 27B | 🏆 Muse Glimmer 1.5 | Qwen4-35B-A3B |
| 대량 선별과 분류 | LFM2.5-8B-A1B | Inkling 2 Mini | Qwen4-35B-A3B |
| 에이전트와 도구 호출(tool-calling) 자동화 (Jira, Confluence, GitHub) | 24GB 미만은 비추천 | Muse Glimmer 1.5 또는 GLM-4.7-Flash | Qwen4-35B-A3B |
| 매우 긴 입력(위키 스페이스 전체, 한 분기 분량의 전사본) | 24GB 미만은 비추천 | Qwen3.8-27B | Qwen4-35B-A3B. 128GB에서 1M 토큰 멀티모달 처리는 Nemotron 3.5 Super VL |
| 회의록과 전사(transcription) | Cohere Transcribe 2(8GB) + Meetily | VibeVoice-ASR(24GB, 화자와 텍스트 동시 처리) | VibeVoice-ASR, 더 빠름 |
| 전사본과 자막(SRT) | Cohere Transcribe 2 Nano(4GB) | Cohere Transcribe 2 + pyannote | VibeVoice-ASR |
| PDF와 스캔 읽기 | PaddleOCR-VL-1.8(4GB) | PaddleOCR-VL-1.8 | PaddleOCR-VL-1.8 |
| 기기에만 있어야 하는 기밀 데이터 | Gemma 4 E4B 또는 LFM2.5-8B-A1B | Inkling 2 Mini | Qwen4-35B-A3B |

- 한국어 녹음: Whisper large-v3가 한국어 리더보드에서 1위이며, Cohere는 아직 거기서 테스트되지 않았습니다 ([B9](#-b9-음성-인식과-자막)).
- 디지털 PDF와 Office 파일: [Docling](https://github.com/docling-project/docling)은 [Granite Docling V2](https://huggingface.co/ibm-granite/granite-docling-v2-2b)를 실행하는 도구로, 처음 쓸 때 내려받는 작은 레이아웃·표 모델만으로 페이지당 몇 초 만에 텍스트 레이어를 그대로 복사합니다 ([B12](#-b12-로컬에서-pdf-읽기빠르고-비공개로)).
- 가장 어려운 종합 분석(다중 소스 프로그램 리뷰, 전략 메모, 장시간 에이전트 실행): 로컬은 비추천이며, 로컬 모델 점수는 파트 A 추천보다 훨씬 낮습니다 ([B13](#-b13-리더보드-작업별-로컬-모델-순위)).
- 점수는 아래 각 섹션의 공개 벤치마크에서 가져온 것이며(📅 확인일 12/15/26), 매달 바뀌므로 자신의 파일로 직접 테스트해 보세요.

## 🧰 B8. 로컬 모델 카탈로그

**표 읽는 법**

- **다운로드** = 디스크에 저장되는 모델 파일 크기.
- **RAM** = 실행에 필요한 메모리. 파일 전체가 로드되고 텍스트 처리를 위한 작업 메모리가 더해지므로 RAM은 보통 디스크보다 큽니다(Qwen4-35B-A3B는 파일이 36GB이고 48GB GPU나 64GB Mac이 필요합니다). Mac은 통합 메모리를 쓰고, 그만큼의 메모리를 가진 GPU가 가장 빠릅니다.
- **하드웨어 지원과 속도:** [위 표](#-b2-하드웨어별-속도) 참고.
- **벤치마크:** ⬆️ 높을수록 좋음, ⬇️ 낮을수록 좋음. 🏆는 순위 중 저희 추천 표시.

보유한 메모리에 맞는 행 중 가장 위의 행을 고르세요. 다운로드 = 기본 4비트 Ollama 다운로드 크기. RAM = 다운로드 크기에 컨텍스트용 여유분을 더해 일반적인 메모리 크기로 올림한 값.

| # | 모델 | 적합한 용도 | 출시일 | 다운로드 | 필요 RAM |
|---|---|---|---|---|---|
| 1 | 🏆 [Qwen4-35B-A3B (Alibaba)](https://huggingface.co/Qwen/Qwen4-35B-A3B)<br>[Ollama `qwen4`](https://ollama.com/library/qwen4) | 요약과 초안 작성에 빠른 로컬 올라운더, 이 크기에서 BenchLM 최고 점수, 텍스트·이미지·비디오 입력 | 12/4/26 · Apache 2.0 | **36GB** | **48GB**<br>Mac 64GB |
| 1b | 🏆 [Muse Glimmer 1.5 (Meta)](https://research.meta.ai/blog/muse-glimmer-1-5)<br>[Ollama `muse-glimmer-1.5`](https://ollama.com/library/muse-glimmer-1.5) | 24GB GPU 또는 32GB Mac용, 조밀형(dense) 30B 모델, **1M 토큰** 컨텍스트, 텍스트·이미지·비디오 입력, 코딩과 에이전트 벤치마크에서 동급 최고(DeepSWE와 Terminal-Bench에서 Qwen4-35B-A3B보다 앞섬) | 12/18/26 · Apache 2.0 | **약 19GB** (INT4/NVFP4) | **24GB GPU**<br>Mac 32GB(4비트 KV 캐시) |
| 2 | [Inkling 2 Mini (Thinking Machines)](https://huggingface.co/thinkingmachines/Inkling-2-Mini)<br>[Ollama `inkling-2-mini`](https://ollama.com/library/inkling-2-mini) | 32GB Mac 또는 24GB GPU 1개, 26.4B 전문가 혼합(mixture-of-experts) 구조에 활성 파라미터 약 3.4B라 빠름 | 11/20/26 · Apache 2.0 | **19GB** | **32GB**<br>GPU 24GB |
| 3 | [Ternary Bonsai 2 27B (Prism ML)](https://prismml.com/news/bonsai-2-27b)<br>[Ollama `bonsai-2:27b`](https://ollama.com/library/bonsai-2) | 16GB 노트북용, 디스크에서 가중치당 약 2.5비트로 압축한 27B 모델, 텍스트와 이미지 입력 | 9/17/26 · Apache 2.0 | **8.3GB** | **16GB**<br>GPU 12GB |
| 4 | [LFM2.5-8B-A1B (Liquid AI)](https://huggingface.co/LiquidAI/LFM2.5-8B-A1B)<br>`ollama pull lfm2.5:8b` | 8GB GPU용, 활성 파라미터 1.5B인 전문가 혼합 구조라 빠름, 텍스트 전용 | 5/28/26 · LFM Open License(제한적 상업적 사용 가능) | **5.2GB** | **8GB**<br>Mac 16GB |
| 5 | [Qwen3.8-27B (Alibaba)](https://huggingface.co/Qwen/Qwen3.8-27B)<br>[Ollama `qwen3.8:27b`](https://ollama.com/library/qwen3.8) | 24~32GB 등급의 에이전틱 작업용, 안정적인 함수 호출과 JSON을 위한 전용 도구 호출 파서가 있는 조밀형(dense) 비전-언어 모델, 텍스트·이미지·비디오 입력 | 8/14/26 · Apache 2.0 | **18GB** | **24GB**<br>Mac 32GB |
| 6 | [GLM-4.7-Flash (Z.ai)](https://huggingface.co/zai-org/GLM-4.7-Flash)<br>[Ollama `glm-4.7-flash`](https://ollama.com/library/glm-4.7-flash) | 24GB 등급, 경량 에이전트 및 도구 호출 배포에 적합한 30B급 모델, MIT 라이선스 | 1/19/26 · MIT | **19GB** | **24GB** |
| 7 | [Gemma 4 12B (Google)](https://huggingface.co/google/gemma-4-12B-it) | 12~16GB 등급, 회의 오디오·슬라이드·스크린샷을 별도 전사 단계 없이 네이티브로 읽고 도구 호출도 지원 | 6/3/26 · Apache 2.0 | **6.7GB** | **12GB**<br>Mac 16GB |
| 8 | [Gemma 4 E4B (Google)](https://huggingface.co/google/gemma-4-E4B) | 텍스트·이미지·오디오 입력을 한 모델에 담은 가장 작은 노트북용 선택지, 128K 전체 컨텍스트 지원 | 4/2/26 · Apache 2.0 | **4.5GB** | **8GB** |
| 9 | [Nemotron 3.5 Super VL (NVIDIA)](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16)<br>[GGUF build](https://huggingface.co/unsloth/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-GGUF) | 워크스테이션 전용, 프로젝트나 분기 전체 아카이브를 위해 텍스트·이미지·PDF·짧은 비디오를 최대 1M 토큰까지 한 번에 처리 | 10/15/26 · OpenMDW-1.1 | **86.9GB** | **128GB**<br>1비트 시 64GB |
| 10 | [Nemotron 3.5 Decision 8B (NVIDIA)](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) | 초안 작성용이 아님: 라우팅·분류 전담(도구 호출 여부, 티켓 선별, 문서 판단); Artificial Analysis Decision Index v2.1에서 **66**점, 128K 컨텍스트 | 12/15/26 · OpenMDW 1.1 | **7.1GB** (NVFP4) | **16GB**<br>Blackwell GPU 필요; BF16 빌드는 Ampere 이상 필요 |
| 11 | [Mistral 5 Nano (Mistral AI, NVIDIA 공동)](https://mistral.ai/news/mistral-5/)<br>[Hugging Face](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | 단일 데이터센터급 GPU 등급으로, 소비자용 카드가 아님: 95B 전문가 혼합(mixture-of-experts) 구조에 활성 파라미터 7B; Mistral 자체 테스트 기준 악성·사이버 방어 작업에서 업계 최고 거부율이므로, 검토 대상이 공격이나 방어를 다룬다면 먼저 검증해 보세요; 프리뷰 단계로 에이전틱 코딩과 지식 업무에 초점 | 12/17/26 · Mistral Ecosystem Open-Weight 5(수정 MIT, 매출 10억 달러 미만은 무료) | **약 63GB** (MXFP4) | **80GB 이상**<br>NVIDIA H100/H200 1개 |

- 각 칩의 빌드: [Mac](#-b3-mac-apple-silicon) · [AMD](#-b4-amd-ryzen-ai-max-radeon) · [NVIDIA](#-b5-nvidia-geforce-rtx-dgx-spark).
- 로컬을 쓸 때: 기밀 전사본이나 문서, 오프라인 작업, 토큰당 비용 0원. 복잡한 종합 분석에서는 프런티어 클라우드 모델보다 품질이 훨씬 낮습니다.
- 팁: `cloud`로 끝나는 Ollama 태그는 로컬이 아니라 Ollama 서버에서 실행됩니다.

**🏟️ 메모리 크기별 순위** ([BenchLM best Ollama models](https://benchlm.ai/best/ollama-models), ⬆️ 높을수록 좋음) · 📅 확인일 12/15/26

| 보유 메모리 | 상위 로컬 모델(BenchLM 점수) |
|---|---|
| 48GB GPU 또는 64GB Mac | 🏆 Qwen4-35B-A3B 57.7 · Nemotron 3.5 Bolt 43.2 · Qwen3.6-35B-A3B 37.7 |
| 24GB GPU 또는 32GB Mac | 🏆 Inkling 2 Mini 56 · Qwen3.8-27B 53.6 · Muse Glimmer 1.0 45.2(1.5는 아직 재채점 전, 아래 참고) |
| 12GB GPU 또는 16GB Mac | 🏆 Ternary Bonsai 2 27B 45.7 · Phi-4 42.2 · Gemma 4 12B 27.3 |
| 8GB GPU | 🏆 LFM2.5-8B-A1B 35.8 · Ornith-1.5-9B 35.5 · Gemma 4 E2B 33.9 · Gemma 4 E4B 33.8 |

**추천 모델의 다른 공개 점수**

| 모델 | [Artificial Analysis](https://artificialanalysis.ai/models/open-source) ⬆️ | [LMArena Text](https://lmarena.ai/leaderboard/text) ⬆️ |
|---|---|---|
| 🏆 Muse Glimmer 1.5 | **31.0**([modelgrep](https://modelgrep.com/best-models-for/ollama), Ollama용 추천 목록 1위, 📅 12/19/26), 4개월 전 첫 Muse Glimmer의 6에서 상승 | 아직 미등재 |
| Qwen4-35B-A3B | 24.7(64GB에 들어가는 모델 중 최고점이었으나, 지금은 24GB에 들어가는 Muse Glimmer 1.5에 이어 2위) | 아직 미등재 |
| Inkling 2 Mini | 20.1 | 1,367 (#210) |
| Ternary Bonsai 2 27B, LFM2.5-8B-A1B | 아직 채점되지 않음 | 아직 미등재 |

- Muse Glimmer 1.5([Meta의 출시 글](https://research.meta.ai/blog/muse-glimmer-1-5) · 📅 12/18/26)는 4비트로 24GB 소비자용 GPU 1개나 32GB Mac에 들어가면서도, Artificial Analysis Intelligence Index에서 48GB 등급인 Qwen4-35B-A3B보다 점수가 높습니다. 다만 전문가 혼합이 아닌 조밀형 모델이라, 전체 파라미터 수는 비슷해도 활성 파라미터가 3B뿐인 Qwen4-35B-A3B보다 초당 토큰 수는 더 낮을 것으로 예상됩니다.
- 더 최신인 Ternary Bonsai 2.5 27B(11/24/26, [Hugging Face](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF))는 아직 채점되지 않았습니다. `ollama run hf.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF:Q2_0`으로 실행하세요.
- 📅 Artificial Analysis 확인일 12/21/26(Index v5.1), LMArena 스냅샷 11/22/26. [A4~A6](#-a4-anthropic-claude-claude-code)와 비교: 최고의 클라우드 모델은 54~65점입니다.

## 🎤 B9. 음성 인식과 자막

다운로드 = 16비트 모델 가중치 크기. RAM = 다운로드 크기에 약 2GB를 더해 일반적인 크기로 올림한 값(경험칙). 양자화된 빌드는 더 적게 필요합니다.

| # | 모델 | 적합한 용도 | 출시일 | 다운로드 | 필요 RAM |
|---|---|---|---|---|---|
| 1 | 🏆 [Cohere Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | 자막과 전사본, 여기서 영어 정확도가 가장 높음(짧은 녹음과 긴 녹음 모두), 한국어 포함 14개 언어, 10ms 단위 단어 타임스탬프, 화자 라벨 없음(pyannote 추가, [B10](#-b10-화자-식별diarization)) | 12/7/26 · Apache 2.0 · 2B | **4.3GB** | **8GB** |
| 1b | Cohere Transcribe 2 Nano | 동일, 노트북용 | 12/7/26 · 450M | **0.9GB** | **4GB** |
| 2 | 🏆 [Microsoft VibeVoice-ASR](https://huggingface.co/microsoft/VibeVoice-ASR) | 회의: 최대 60분을 화자, 타임스탬프, 텍스트와 함께 한 번에 처리, 커스텀 핫워드, 한국어 포함 50개 이상 언어 | 1/21/26 · MIT · 9B | **17GB** | **24GB** |
| 3 | [OpenAI Whisper large-v3](https://huggingface.co/openai/whisper-large-v3) | 한국어 녹음: 2023년 출시임에도 아래 한국어 리더보드 1위, 99개 언어. 런타임: [whisper.cpp](https://github.com/ggml-org/whisper.cpp), [WhisperX](https://github.com/m-bain/whisperx)(화자 라벨, SRT/VTT) | Apache 2.0 · 1.55B | **3.1GB** | **8GB** |
| 4 | [Mistral Voxtral Mini 4B Realtime](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) | 실시간 자막 전용(지연 500ms 미만), 위 세 모델보다 정확도는 낮음, 한국어 포함 13개 언어 | 2/4/26 · Apache 2.0 | **8.9GB** | **16GB** |

**최적화 빌드** ([하드웨어 매트릭스](#-b2-하드웨어별-속도))
- Cohere Transcribe 2: Apple [MLX 빌드](https://huggingface.co/mlx-community/cohere-transcribe-2.0-8bit)(M5 Pro에서 테스트), [Vein](https://github.com/AidenGeunGeun/Vein) 앱(M5 Pro에서 테스트, mlx-audio보다 3~4배 빠름, SRT 파일은 지원하지 않음), [Core ML](https://huggingface.co/FluidInference/cohere-transcribe-2.0-coreml), [llama.cpp Metal](https://huggingface.co/ggml-org/cohere-transcribe-2.0-GGUF). CPU [transcribe.cpp GGUF](https://huggingface.co/handy-computer/cohere-transcribe-2.0-gguf), [ONNX](https://huggingface.co/onnx-community/cohere-transcribe-2.0-ONNX). AMD GPU는 llama.cpp Vulkan에서 [GGUF 빌드](https://huggingface.co/ggml-org/cohere-transcribe-2.0-GGUF)(테스트 완료). NVIDIA vLLM과 transformers.
- VibeVoice-ASR: NVIDIA transformers, Apple mlx-audio(테스트 완료), CPU는 쓰기엔 너무 느림(AMD Ryzen AI Max+ 395에서 실시간 0.11배 미만).
- Whisper large-v3: Apple [MLX 빌드](https://huggingface.co/mlx-community/whisper-large-v3-mlx), whisper.cpp(Metal, Core ML). AMD whisper.cpp(Vulkan 테스트 완료, ROCm), vLLM ROCm. NVIDIA whisper.cpp, vLLM.
- Voxtral Mini 4B Realtime: Apple MLX(4비트, 16비트, 테스트 완료), NVIDIA vLLM. AMD 빌드 없음: 공식적으로 vLLM만 지원하며 llama.cpp는 아직 지원하지 않음.

**자막 앱(코딩 불필요)**

| 앱 | 플랫폼 | 비고 |
|---|---|---|
| [Subtitle Edit](https://subtitleedit.github.io/subtitleedit/features/speech-to-text.html) · 📄 상시 갱신 문서 | Windows, macOS, Linux | 무료, Whisper, Cohere 등 지원 |
| [MacWhisper](https://goodsnooze.gumroad.com/l/macwhisper) · 📄 상시 갱신 문서 | Mac | Whisper 등 여러 모델, 화자 인식 내장 |
| [Buzz](https://github.com/chidiwilliams/buzz) · 📄 상시 갱신 문서 | Windows, macOS, Linux | 무료, 오픈소스, 화자 식별, TXT/SRT/VTT 내보내기 |

**🏟️ 영어: [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)** (Hugging Face, 독립; 평균 단어 오류율, ⬇️ 낮을수록 좋음) · 📅 확인일 12/15/26

| 모델 | WER ⬇️ | 전체 순위 |
|---|---|---|
| 🏆 Cohere Transcribe 2 | 4.97% | #5(최고의 오픈 모델, #1은 yoob-asr-pro-v1, 4.47%) |
| ishiki-asr-1.0 | 5.02% | 다음 순위 오픈 모델 |
| 🏆 Cohere Transcribe 2 Nano | 5.77% | #21 |
| Whisper large-v3 | 8.24% | #67 |
| 🏆 VibeVoice-ASR | 9.54% | #77 |
| Voxtral Mini 4B Realtime | 9.72% | #78 |

- 롱폼 트랙(실적 발표, 긴 대화): Cohere Transcribe 2 9.0%(#3), Whisper large-v3 13.1%(#18).

**🏟️ 한국어: [OpenKoASR](https://gt-kim.github.io/open-korean-automatic-speech-recognition/)** (독립; 문자 오류율, ⬇️ 낮을수록 좋음) · 📅 확인일 12/15/26

| 순위 | 모델 | CER ⬇️ |
|---|---|---|
| 1 | 🏆 Whisper large-v3 | 15.03% |
| 2 | Whisper large-v3 turbo | 15.84% |
| 3 | Qwen3-ASR 1.7B | 16.81% |
| 4 | Qwen3-ASR 0.6B | 19.77% |
| 5 | Whisper medium | 23.39% |

- Cohere Transcribe 2, VibeVoice-ASR, Voxtral은 아직 거기서 테스트되지 않았습니다. 본인의 녹음으로 직접 테스트해 보세요.

## 👥 B10. 화자 식별(diarization)

대부분의 음성 모델은 화자가 아니라 단어만 기록합니다.

| # | 모델 | 적합한 용도 | 요구 사항 | 필요 RAM |
|---|---|---|---|---|
| 1 | 🏆 VibeVoice-ASR ([B9](#-b9-음성-인식과-자막)) | 최대 60분까지 화자, 타임스탬프, 텍스트를 한 번에 처리 | GPU 24GB 또는 Mac 32GB | **24GB** |
| 2 | 🏆 [pyannote community-1](https://huggingface.co/pyannote/speaker-diarization-community-1) · 📄 상시 갱신 문서 | Cohere나 Whisper 출력에 화자 라벨 추가, 표준 오픈 파이프라인(WhisperX가 사용), 화자 수 제한 없음 | CC-BY-4.0 · 무료 Hugging Face 토큰과 모델 약관 동의 필요 · CPU에서 실행 | **4GB** |

- 하드웨어 ([매트릭스](#-b2-하드웨어별-속도)): pyannote는 NVIDIA(CUDA)와 CPU에서 실행됩니다. Mac에서는 기본적으로 CPU를 쓰며, 세그멘테이션 단계만 커뮤니티 MLX 포트가 있습니다.
- 팁: 회의록을 쓸 때는 시작 부분에서 한 번만 "Speaker 0/1/2"를 실제 이름으로 매핑한 뒤, LLM이 이름을 넣어 회의록을 작성하게 하세요.

아래 그림은 회의 녹음에서 이름이 들어간 회의록까지 가는 두 가지 길을 보여 줍니다.

```mermaid
flowchart TD
    A["회의 녹음"] --> Q{"어떤 음성 모델?"}
    Q -->|"VibeVoice-ASR"| V["화자 라벨과 전사문을<br/>한 번에 생성<br/>(최대 60분)"]
    Q -->|"Cohere 또는 Whisper"| T["전사문"]
    T --> P["pyannote로<br/>화자 라벨 추가"]
    V --> N["Speaker 0, 1, 2를<br/>실제 이름으로<br/>한 번만 매핑"]
    P --> N
    N --> M["LLM이 이름을 넣어<br/>회의록 작성"]
```

**🏟️ 화자 분리 오류율** ([pyannote community-1 model card](https://huggingface.co/pyannote/speaker-diarization-community-1), 공개 데이터셋 기준 발표 점수, ⬇️ 낮을수록 좋음) · 📅 확인일 12/15/26

| 데이터셋 | 🏆 community-1(무료) | precision-2(유료 API) | 3.1(이전 무료 버전) |
|---|---|---|---|
| AMI 회의, 헤드셋 마이크 | 17.0% | 12.9% | 18.8% |
| DIHARD 3 | 20.2% | 14.7% | 21.4% |
| VoxConverse | 11.2% | 8.5% | 11.2% |

- VibeVoice-ASR은 발표된 화자 오류율 점수가 없습니다.

## 📝 B11. 회의 메모와 회의록

| 도구 | 하는 일 |
|---|---|
| [Recap in Microsoft Teams](https://support.microsoft.com/en-us/teams/meetings/recap-in-microsoft-teams) · 📄 상시 갱신 문서 | Teams Premium 또는 Microsoft 365 Copilot 라이선스로 지능형 리캡, 요약과 후속 작업 제공. 2026년 10월 하순부터는 보존을 제한하는 컴플라이언스 정책을 위해 전사본이나 녹화본을 남기지 않고도 AI 리캡을 생성할 수 있음 |
| [Google Meet: Take notes for me](https://support.google.com/meet/answer/14754931) · 📄 상시 갱신 문서 | Gemini가 Google Doc에 노트를 작성 |
| [Zoom: Meeting summary with AI](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0058013) · 📄 상시 갱신 문서 | Zoom Workplace에 내장, 스탠드업·1:1·프로젝트 업데이트 노트용 템플릿 제공, 별도의 Zoom AI 참가자가 Teams와 Meet 통화에도 참여 가능 |
| [Meetily](https://github.com/Zackriya-Solutions/meetily) · 📄 상시 갱신 문서 | 오픈소스(MIT) 노트 작성 도구: Windows와 macOS(Apple Silicon)는 네이티브 패키지 앱, Linux는 한 줄짜리 설치 스크립트로 지원, 온디바이스 Whisper 또는 NVIDIA Parakeet, 로컬 Ollama 모델로 요약(RAM: [B8](#-b8-로컬-모델-카탈로그), [B9](#-b9-음성-인식과-자막)) |

- AI 노트 기능이 켜져 있을 때는 항상 참가자에게 알리세요. 전사본을 어떤 클라우드 모델에든 보내기 전에 회사 정책을 확인하세요.
- 회의 리캡 품질을 채점하는 표준 공개 벤치마크는 아직 없습니다. 전사 단계는 [B9](#-b9-음성-인식과-자막)에서 다룹니다.

## 📄 B12. 로컬에서 PDF 읽기(빠르고, 비공개로)

다운로드 = 모델 파일 크기. RAM = 다운로드 크기에 작업용 여유분 약 2GB를 더해 일반적인 크기로 올림한 값(경험칙).

| # | 모델 또는 도구 | 적합한 용도 | 출시일 | 다운로드 | 필요 RAM |
|---|---|---|---|---|---|
| 1 | 🏆 [PaddleOCR-VL-1.8 (Baidu)](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) | 스캔, 사진, 복잡한 표, 독립 OmniDocBench 리더보드 1위 | 12/3/26 · Apache 2.0 · 0.9B | **1.9GB** | **4GB** |
| 2 | [Granite Docling V2 (IBM)](https://huggingface.co/ibm-granite/granite-docling-v2-2b), [Docling](https://github.com/docling-project/docling) 안에서 실행 | IBM의 최신 문서 모델, 스캔·디지털 PDF·Office 파일(DOCX, PPTX, XLSX)을 한 도구로 처리. 스캔: `docling --pipeline vlm --vlm-model granite_docling_v2_2b file.pdf`. 디지털 PDF: `docling file.pdf`만으로 페이지당 몇 초 만에 텍스트 레이어를 그대로 복사. 작은 머신용 500M 버전 있음 | 11/30/26 · Apache 2.0 · 2B | **5.4GB** | **8GB** |
| 3 | Ollama를 통한 Qwen4 또는 Bonsai 2 비전 ([B8](#-b8-로컬-모델-카탈로그)), 또는 Gemini 4 / Claude | 단순 추출이 아니라 PDF나 슬라이드에 대한 질의응답 | | | |

**최적화 빌드** ([하드웨어 매트릭스](#-b2-하드웨어별-속도))
- PaddleOCR-VL-1.8: NVIDIA 공식 vLLM Docker 이미지, AMD GPU는 [공식 GGUF](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8-GGUF)가 llama.cpp Vulkan에서 읽기 단계를 실행, Apple [커뮤니티 MLX 6비트](https://huggingface.co/mlx-community/PaddleOCR-VL-1.8-6bit), CPU paddleocr(페이지당 수 분).
- Granite Docling V2: Apple [공식 MLX 빌드](https://huggingface.co/ibm-granite/granite-docling-v2-2b-mlx), NVIDIA transformers(CUDA), CPU transformers(페이지당 수 분). Docling 자체도 NVIDIA CUDA, Apple MLX, Intel XPU를 사용하며 AMD GPU는 사용하지 않습니다.

**🏟️ [OmniDocBench v1.6 leaderboard](https://github.com/opendatalab/OmniDocBench)** (OpenDataLab, 독립; 종합 점수, ⬆️ 높을수록 좋음) · 📅 확인일 12/14/26

| 모델 | 종합 점수 ⬆️ | 출처 |
|---|---|---|
| 🏆 PaddleOCR-VL-1.8 | 97.43(43개 중 #1, 12/7/26 추가) | 독립 리더보드 |
| Granite Docling V2 2B | 95.6 | IBM 자체 [model card](https://huggingface.co/ibm-granite/granite-docling-v2-2b) 표(같은 표에서 MinerU는 97.2), 아직 리더보드에는 없음 |

**🧪 저희 테스트: [OmniDocBench](https://github.com/opendatalab/OmniDocBench)의 스캔 페이지 60장** (텍스트와 읽기 순서는 공식 OmniDocBench 채점기로, 표는 TEDS로 채점) · 📅 12/13/26

| 모델 | 텍스트 오류 ⬇️ | 읽기 순서 오류 ⬇️ | 표 정확도 ⬆️ |
|---|---|---|---|
| 🏆 PaddleOCR-VL-1.8 | **0.035** | **0.131** | **94.4%** |
| Granite Docling V2 2B | 0.047 | 0.149 | 84.9% |

- PaddleOCR-VL-1.8이 모든 지표에서 1위로, 리더보드 결과와 일치합니다. Granite Docling V2는 텍스트는 근접하지만 표에서는 더 약합니다.
- 영어 페이지 60장이 7개 문서 유형(책, 교과서, 시험지, 잡지, 신문, 논문, 슬라이드)에 걸쳐 있으며, 그중 24장에 표가 있고 전체 표는 30개입니다. 전체 정밀도 모델 사용, 수식은 채점하지 않음.

**자체 테스트** (PaddleOCR-VL-1.8 vs. Docling vs. Granite Docling V2 2B, 공급사 자료를 그대로 가져온 것이 아니라 직접 실행) · 📅 12/13/26
- 페이지: 공개된 [OmniDocBench 데이터셋](https://huggingface.co/datasets/opendatalab/OmniDocBench)(Hugging Face, [논문](https://arxiv.org/abs/2412.07626), [평가 코드](https://github.com/opendatalab/OmniDocBench))에서 층화 추출한 60페이지로, 책, 교과서, 시험지, 잡지, 신문, 과학 논문, 슬라이드를 포함합니다.
- 방법: 같은 60장의 페이지 이미지를 세 도구 모두에 입력했고, CPU만 사용했습니다(이 머신엔 GPU 없음). 텍스트와 읽기 순서는 OmniDocBench 자체의 정답 데이터와 공식 평가기로 채점했습니다(Edit_dist, 낮을수록 좋음). 표 구조는 저희 자체 TEDS 채점기를 사용했는데, 공식 표 지표는 HTML이나 LaTeX 표만 파싱하지만 여기 세 도구는 모두 Markdown 표를 출력하기 때문입니다.

| 시스템 | 텍스트(Edit_dist ⬇️) | 읽기 순서(Edit_dist ⬇️) | 표(TEDS ⬆️) | 페이지당 초, CPU |
|---|---|---|---|---|
| 🏆 PaddleOCR-VL-1.8 | 0.035 | 0.131 | 0.944 | 958 |
| Granite Docling V2 2B | 0.047 | 0.149 | 0.849 | 366 |
| Docling(기본 파이프라인, OCR 켬) | 0.130 | 0.350 | 0.788 | 11 |

- **결론: 아니요, 스캔 문서에서는 Docling이 PaddleOCR-VL-1.8보다 낫지 않습니다.** 이렇게 스캔하거나 촬영한 페이지에서는 PaddleOCR-VL-1.8이 모든 지표에서 세 도구 중 가장 정확하며, 위 독립 리더보드와 일치합니다. Granite Docling V2가 2위입니다. Docling은 여기서 점수가 가장 낮습니다. 스캔하거나 촬영한 페이지에서는 Docling의 실제 강점인 텍스트 레이어 복사를 쓰지 못하고 자체 OCR 단계를 거쳐야 하기 때문입니다. 그래도 속도는 단연 가장 빠릅니다. 페이지당 11초로, PaddleOCR-VL-1.8은 958초가 걸립니다. 실제 텍스트 레이어가 있는 디지털 네이티브 PDF, DOCX, PPTX, XLSX의 경우 Docling은 OCR을 완전히 건너뛰어 속도와 정확도 모두 좋아지며, 이 경우는 이번 테스트 범위에 포함되지 않았습니다.
- 유의사항: 이 머신은 CPU만 사용했으므로 GPU에서는 세 도구 모두 페이지당 초가 줄어들고 속도 순위가 바뀔 수 있습니다. OmniDocBench 전체 1,651페이지 중 전체가 아닌 60페이지만 사용했습니다. 표 점수는 벤치마크의 공식 지표가 아니라 저희 자체 TEDS 채점기 기준입니다(위 방법 참고).

## 📊 B13. 리더보드: 작업별 로컬 모델 순위

작업별로 오픈 웨이트(로컬) 모델 순위를 매기는 공개 사이트입니다. 모델을 고르거나 교체하기 전에 확인하세요.

| 작업 | 리더보드 | 순위 기준 | 업데이트 |
|---|---|---|---|
| 전체 | [Artificial Analysis, open-weights models](https://artificialanalysis.ai/models/open-source) | 오픈 웨이트 모델로 한정한 지능 지수, Coding Agent Index도 포함 | 📄 상시 갱신 문서 |
| 전체 | [LMArena Text, open-license filter](https://arena.ai/leaderboard/chat/text?license=open-source) | 사람이 익명 답변 두 개 중 나은 쪽에 투표(Elo) | 📄 상시 갱신 문서 |
| 내 하드웨어 | [BenchLM: best Ollama models](https://benchlm.ai/best/ollama-models) | 메모리 등급별 Ollama 모델, pull 명령어와 다운로드 크기 포함 | 📅 12/13/26 |
| 내 하드웨어 | [BenchLM: LLM VRAM calculator](https://benchlm.ai/tools/llm-vram-calculator) | 파라미터 수와 양자화 기준 최소 메모리 계산 | 📄 상시 갱신 문서 |
| 내 하드웨어 | [modelgrep: best models for Ollama](https://modelgrep.com/best-models-for/ollama) | 4비트로 64GB 머신에 들어가는 오픈 모델의 Artificial Analysis 점수 | 📅 12/19/26 |
| 내 하드웨어 | [LLM Explorer](https://llm-explorer.com/) | "4GB/8GB에 들어감", 양자화, 컨텍스트, 라이선스로 필터링 가능한 70,000개 이상의 오픈 모델 | 📄 상시 갱신 문서 |
| 내 하드웨어 | [Ollama library](https://ollama.com/search) | 다운로드 크기로 필터링, 최신순 정렬. 품질이 아니라 인기도 기준 | 📄 상시 갱신 문서 |
| 글쓰기 | [EQ-Bench Longform Creative Writing](https://eqbench.com/creative_writing_longform.html) | 기획된 여러 챕터 글쓰기를 LLM이 채점, 오픈/클로즈드 모델 모두 포함 | 📅 12/8/26 |
| 글쓰기 | [EQ-Bench Creative Writing v3](https://eqbench.com/creative_writing.html) | 같은 사이트의 더 짧은 글 | 📄 상시 갱신 문서 |
| 긴 컨텍스트 | [Fiction.LiveBench (Epoch AI view)](https://epoch.ai/benchmarks/fictionlivebench) | 점점 길어지는 장문 이야기에 대한 이해도 퀴즈 | 📄 상시 갱신 문서 |
| 긴 컨텍스트 | [RULER (llm-stats)](https://llm-stats.com/benchmarks/ruler) | 합성 장문 컨텍스트 검색 작업 | 📄 상시 갱신 문서 |
| 코딩 | [SWE-bench](https://www.swebench.com/) | 실제 GitHub 이슈, 실행으로 검증, 오픈 웨이트 필터 | 📄 상시 갱신 문서 |
| 코딩 | [LiveBench](https://livebench.ai/) | 오염에 강한 과제, 코딩 카테고리(11/6/26부터 v2.0) | 📄 상시 갱신 문서 |
| 도구 사용과 에이전트 | [Berkeley Function Calling Leaderboard (BFCL) V4](https://gorilla.cs.berkeley.edu/leaderboard.html) | 도구 호출, 웹 검색, 메모리 과제 | 📅 4/12/26 |
| 비전 | [LMArena Vision](https://huggingface.co/spaces/lmarena-ai/arena-leaderboard) | 이미지 질문에 대한 사람 투표, open-license 필터 | 📄 상시 갱신 문서 |
| 비전 | [OpenCompass multimodal leaderboard](https://rank.opencompass.org.cn/leaderboard-multimodal) | OCRBench를 포함한 비전 벤치마크 8개의 평균, 행마다 라이선스 표시 | 📅 9/3/26 |
| OCR과 PDF 파싱 | [OmniDocBench](https://github.com/opendatalab/OmniDocBench) | 엔드투엔드 문서 파싱(텍스트, 표, 수식, 읽기 순서) | 📅 12/7/26 |
| 음성 인식 | [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) | 단어 오류율과 속도, 영어·다국어·롱폼 | 📅 12/12/26 |
| 음성 인식 | [OpenKoASR](https://gt-kim.github.io/open-korean-automatic-speech-recognition/) | 한국어 음성, 문자 오류율과 지연 시간 | 📄 상시 갱신 문서 |
| 화자 식별 | [pyannoteAI benchmark](https://www.pyannote.ai/benchmark) | 오픈과 상용 시스템 전반의 화자 분리 오류율(공급사가 직접 운영하므로 수치는 주의해서 해석) | 📄 상시 갱신 문서 |
| 한국어 | [BenchLM Korean LLM leaderboard](https://benchlm.ai/leaderboards/korean-llm) | KMMLU, KMMLU-Pro, CLIcK. 오픈/독점 모델이 섞여 있으니 각 라이선스를 확인하세요 | 📅 12/13/26 |
| 임베딩(문서 검색) | [MTEB leaderboard](https://huggingface.co/spaces/mteb/leaderboard) | 검색과 임베딩 과제, 오픈 웨이트 모델로 필터링 가능 | 📄 상시 갱신 문서 |

## 🔀 파트 C. 하이브리드: 클라우드와 로컬 함께 쓰기

하나만 고르는 대신 클라우드와 로컬을 함께 쓰는 방식은 실용적인 패턴입니다. 민감하거나 대량인 작업은 로컬이 처리하고, 클라우드에는 민감하지 않은 자료만 보냅니다. 짧은 요약, 민감 정보를 가린 발췌문, 깊은 추론이 필요한 작은 공개 자료가 여기에 해당합니다.

```mermaid
flowchart TD
    A[회의 오디오, 내부 문서, 다수 티켓] --> R{라우터: 민감도,<br>크기, 난이도}
    R -- "민감하거나 대량" --> L[로컬 모델: 전사,<br>마스킹, 요약, 분류]
    R -- "작고 공개적이며 고난도 추론" --> C[클라우드 프런티어 모델: 추론,<br>계획, 경영진용 초안]
    L -- "압축된 비민감 요약" --> C
    L -- "일상 출력, 클라우드 불필요" --> O[사용자에게 결과 반환]
    C --> O
```

| PM 작업 | 하이브리드 분할(로컬 단계 -> 클라우드 단계) |
|---|---|
| 회의록 | VibeVoice-ASR 또는 Cohere Transcribe 2 + pyannote가 로컬에서 전사하고 화자 라벨 부착 -> Claude Sonnet 5.6이 회의록과 액션 아이템 초안 작성 |
| 주간 상태 보고서 | Qwen4-35B-A3B가 로컬에서 Jira, Confluence, 이메일 원문을 가져와 요약 -> Claude Opus 5.6이 압축된 요약들을 최종 보고서로 종합 |
| RFP 또는 계약서 검토 | PaddleOCR-VL-1.8 또는 Granite Docling V2가 로컬에서 문서를 추출하고 마스킹 -> Gemini 4 Neon이 마스킹된 텍스트를 분석해 리스크와 컴플라이언스 문제가 될 항목을 표시 |
| 티켓 선별 | Inkling 2 Mini가 로컬에서 대량 티켓을 분류하고 태깅 -> 에스컬레이션된 모호한 티켓만 GPT-6.2 Sol로 보내 사람에게 바로 전달할 정리본 작성 |
| 리스크와 RAID 검토 | 로컬 모델이 비공개 프로젝트 파일에서 1차 리스크 목록 작성 -> Claude Fable 5.2가 프로그램 목표에 비추어 목록의 허점을 파고들어 점검하고 리스크의 우선순위 부여 |
| 경영진 요약 | 로컬 모델이 긴 내부 스레드를 핵심 사실 불릿으로 압축 -> Claude Sonnet 5.6 또는 Gemini 4 Neon이 다듬어진 경영진용 버전 작성 |
| Jira, Confluence, GitHub 자동화 | 로컬 모델이 로컬에서 이슈나 페이지를 사전 필터링하고 분류 -> Claude Opus 5.6(Claude Code)가 에이전틱 편집과 PR 실행 |

| 도구 | 하는 일 |
|---|---|
| [LiteLLM](https://docs.litellm.ai/) · 📄 상시 갱신 문서 | 로컬(Ollama, vLLM)과 클라우드 모델 API를 하나의 OpenAI 호환 엔드포인트 뒤에 두는 오픈소스 프록시·게이트웨이, 라우팅과 폴백 규칙 제공 |
| [OpenRouter](https://openrouter.ai/) · 📄 상시 갱신 문서 | 여러 클라우드 공급사를 아우르는 호스팅 라우터, 한 공급사가 다운되거나 사용 불가할 때 LiteLLM 뒤에서 클라우드 폴백 계층으로 사용 가능 |
| [Ollama Cloud](https://docs.ollama.com/cloud) · 📄 상시 갱신 문서 | 로컬 모델과 같은 `ollama run` 워크플로를 쓰면서, 로컬 하드웨어가 부족할 때 더 큰 모델을 위한 선택적 클라우드 계층 제공 |
| [LM Studio](https://lmstudio.ai/) · 📄 상시 갱신 문서 | OpenAI 호환 엔드포인트를 가진 로컬 모델 서버, Claude Code, Codex, 또는 클라우드 스타일 클라이언트를 여기에 연결해 로컬 우선 호출 가능 |
| [A LiteLLM gateway for the homelab: one endpoint, many models, hard cost caps](https://blog.zolty.systems/posts/2026-06-12-litellm-gateway-homelab/) (zolty.systems) · 📅 6/12/26 | 실제로 구축한 하이브리드 구성: 대량 분류용 로컬 Ollama 모델, 실제 추론용 프런티어 모델은 OpenRouter 경유, 하나의 OpenAI 호환 엔드포인트<br>키별 예산과 일일 지출 알림으로 과다 비용 방지, 게이트웨이 오버헤드 약 **50ms** |

⬅ [07 기업 사례](07-how-tech-companies-use-ai.md) · [목차로 돌아가기](README.md) · [09 학습](09-learn-videos-and-courses.md) ➡
