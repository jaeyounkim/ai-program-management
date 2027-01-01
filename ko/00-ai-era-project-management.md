# 🚀 여기서 시작: AI 시대의 프로젝트 관리

AI 에이전트가 업무의 점점 더 많은 부분을 맡게 될 때 프로젝트를 운영하는 방법입니다. 근거가 말하는 것, 무엇을 넘길지, 누가 책임을 지는지, 어떻게 측정할지를 다룹니다. 모든 수치는 공개 출처로 연결되며, 프레임워크는 이 가이드가 그 근거를 종합해 만든 것입니다.

| 변화 | PM에게 주는 의미 |
|---|---|
| 🧑‍💻 **거의 모두가 AI를 쓰지만 업무를 재설계한 곳은 드뭅니다** | 직원의 95%가 업무에서 AI를 사용하지만, 이를 중심으로 워크플로가 재설계되었다고 답한 비율은 35%에 그칩니다([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned)). 재설계가 바로 PM의 일입니다. |
| ⚖️ **성과는 실재하지만 업무 성격에 따라 달라집니다** | 검증 가능한 작업에서는 산출량이 최대 +39% 증가했지만([Sarkar](https://suproteem.is/assets/files/agents.pdf)), 2025년 초 숙련 개발자가 자신의 코드를 작업할 때는 19% 느려졌습니다([METR](https://metr.org/blog/2026-02-24-uplift-update/), 다만 METR의 더 최신이지만 근거가 더 약한 데이터는 더 빨라지는 쪽으로 기웁니다). 도구가 아니라 작업을 골라야 합니다. |
| ✅ **리뷰와 조정이 병목이 됩니다** | 코딩 에이전트의 누적 효과: 커밋은 **240%** 늘었지만 릴리스는 **30%만** 늘었습니다([NBER](https://www.nber.org/papers/w35275)). 에이전트를 쓴 연구자들은 프로젝트를 14% 더 많이 시작했지만 제출하거나 게시한 논문 수는 유의하게 늘지 않았습니다([Anthropic and MIT](https://www.anthropic.com/research/social-science-rct)). 시작이 아니라 마무리를 관리하세요. |
| 🛡️ **빠져 있는 것은 통제 계층입니다** | 조직의 99%가 에이전트 문제나 아차사고를 겪었지만, 전체 통제 체계를 갖춘 곳은 6%뿐입니다([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)). |
| ⏱️ **가장 빠른 성과는 PM의 잡무에서 나옵니다** | Aetna의 PMO는 상태 보고를 자동화해 연간 468시간을 되찾았고([Asana](https://asana.com/case-study/aetna)), TPM의 70%는 주당 2시간 이상을 절약합니다([TPM 설문](https://michigoetz.substack.com/p/252-tpms-how-they-use-ai)). |

## 📑 목차

1. [근거가 말하는 것](#-1-근거가-말하는-것)
2. [시간은 어디서 돌아오는가](#-2-시간은-어디서-돌아오는가)
3. [새로운 운영 모델](#-3-새로운-운영-모델)
4. [AI에게 맡길 것: 위임 맵](#-4-ai에게-맡길-것-위임-맵)
5. [AI가 내장된 프로젝트 생애주기](#-5-ai가-내장된-프로젝트-생애주기)
6. [예시: 주간 상태 보고서 파이프라인](#-6-예시-주간-상태-보고서-파이프라인)
7. [에이전트가 일할 때 누가 책임지는가](#-7-에이전트가-일할-때-누가-책임지는가)
8. [성숙도 모델](#-8-성숙도-모델)
9. [실제 가치를 보여주는 지표](#-9-실제-가치를-보여주는-지표)
10. [리스크와 통제](#-10-리스크와-통제)
11. [90일 도입 계획](#-11-90일-도입-계획)

## 📊 1. 근거가 말하는 것

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-yoy-dark.svg">
  <img alt="EY 2026 Work Reimagined 설문의 기울기 차트: 업무에서의 AI 사용률이 2024년 75%에서 2026년 95%로, 매일 사용 비율은 23%에서 68%로 상승" src="images/ai-era-yoy-light.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-gap-dark.svg">
  <img alt="덤벨 차트: 2026년 다섯 개 설문에서 AI를 사용하는 사람·조직의 비율과 업무를 재설계했거나 에이전트를 신뢰하거나 통제하는 비율의 비교, 격차는 14~93포인트" src="images/ai-era-gap-light.svg">
</picture>

| 설문 | 한 줄로 보는 격차 |
|---|---|
| [Microsoft New Future of Work Report 2026](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/12/New-Future-Of-Work2026.pdf) · 📅 12/16/26 | 코드 리뷰가 새로운 대기열: Microsoft 팀 6곳 전반에서 PR에 사람이 첫 코멘트를 다는 데 걸리는 중간값 시간이 **1.21시간에서 8.65시간**으로 증가<br>Microsoft 코드 리뷰어 322명 중 **56%가** 변경 사항이 올바른 문제를 해결하는지 검증하는 데 더 많은 노력이 든다고 답함 |
| [OpenAI Enterprise Signals](https://openai.com/signals/enterprise-data/) · 📅 12/15/26 | 11월 기업 출력 토큰의 **76%를** 에이전틱 제품이 생성, 5월 38%에서 상승(OpenAI 자체 고객 데이터)<br>프런티어 기업은 일반 기업보다 활성 사용자당 출력 토큰을 **8.1배** 많이 생성하고, 스킬 정기 사용은 3배 |
| [Anthropic: The 2026 State of AI Agents Report](https://claude.com/resources/guides/the-2026-state-of-ai-agents-report/research-insights-part-i-the-current-landscape) · 📄 상시 갱신 문서 | 미국 기술 리더 500명 이상 대상 설문(2025년 말): **86%가** 프로덕션 코드에 AI 코딩 에이전트를 활용하지만, 사람의 감독 아래 에이전트가 개발 작업을 주도하도록 믿고 맡기는 비율은 **42%에** 그침 |
| [Gartner AI Governance Survey](https://www.gartner.com/en/newsroom/press-releases/2026-12-14-gartner-survey-finds-only-41-percent-of-organizations-have-a-formal-ai-governance-framework) · 📅 12/14/26 | AI 리더 697명 대상 설문(2026년 7~8월): 92%가 최소 한 가지 업무 프로세스에서 AI를 사용, 정식 AI 거버넌스 프레임워크를 갖춘 비율은 41%뿐. 44%는 숙련된 거버넌스 인력 부족을 가장 큰 걸림돌로 꼽음 |
| [KPMG: Realizing AI Value, Governance and Assurance](https://kpmg.com/us/en/media/news/fewer-than-half-of-public-companies-using-ai-agents-have-tested-whether-they-can-stop-them.html) · 📅 12/14/26 | 매출 10억 달러 이상 미국 상장기업의 AI 의사결정권자 300명 대상 설문: 48%가 에이전틱 또는 자율 AI를 사용. AI 에이전트를 사용하는 곳 중 에이전트가 경계를 벗어나 행동할 때 멈출 수 있는지 테스트해본 곳은 45%뿐이고, 에이전트 활동 전체 기록을 보관하는 곳은 3분의 1에 불과함 |
| [EY 2026 Work Reimagined](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned) · 📅 12/9/26 | 95%가 AI를 사용, 35%가 업무 재설계를 경험. 58%는 에이전트 작업을 검증하는 데 직접 하는 것보다 더 많은 노력이 들 것이라고 생각함 |
| [PMI의 프로젝트 성공 연구](https://www.financialcontent.com/article/bizwire-2026-12-9-the-execution-trap-why-on-time-projects-might-still-miss-strategic-goals) (보도자료) · 📅 12/9/26 | 프로젝트 전문가의 **62%가** 가장 최근 프로젝트에서 AI를 사용, 이 중 96%는 더 빠른 의사결정, 더 나은 의사결정 또는 둘 다를 보고(자가 보고)<br>의사결정을 주도한다고 답한 비율은 **15%뿐**. 이들의 PMI Net Project Success Score는 평균 10점 더 높음 |
| [EY Trust in Agentic AI](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth) · 📅 12/3/26 | 99%가 에이전트 문제나 아차사고를 경험, 6%만 전체 통제 체계를 운영. 운영하는 조직은 더 큰 절감 효과를 보고함 |
| [Menlo Ventures: 2026 State of Enterprise AI](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/) · 📅 11/3/26 | 2026년 9월까지 엔터프라이즈 AI 배포 지출이 1년 전 $33B에서 **$177B**로 늘었고, 에이전트가 사람을 제치고 OpenRouter 토큰의 **80%를** 생성하며 AI의 주된 소비 주체로 올라섰음 |
| [PMI의 신규 에이전틱 AI 인증](https://finance.yahoo.com/technology/ai/articles/ai-fluency-plus-human-judgment-140000418.html) · 📅 10/22/26 | PMI가 글로벌 서밋에서 Foundations: Agentic AI 과정과 Advanced Project Leader 인증을 출시, [SAP LeanIX's Agentic AI Survey 2026](https://news.sap.com/2026/08/agent-sprawl-why-ai-governance-is-now-board-level-issue/) · 📅 8/3/26을 인용: 98%의 기업이 AI 에이전트를 도입했거나 도입할 계획이지만 자사 에이전트 현황을 파악하고 있는 곳은 절반 미만 |
| [monday.com: The AI Report 2026](https://monday.com/blog/project-management/monday-ai-report-2026/) · 📅 10/21/26 | 7개국 이사급·고위 관리자 1,701명 대상 설문(Nielsen): 58%는 12개월 내 사람보다 에이전트를 더 많이 관리할 것으로 예상, 46%는 에이전트의 행동에 대한 통제력 상실을 우려 |
| [KPMG Quarterly AI Pulse, Q3 2026](https://kpmg.com/us/en/media/news/q3-ai-pulse-2026.html) · 📅 9/24/26 | 매출 10억 달러 이상 기업의 미국 리더 314명 대상 설문: 62%가 에이전트를 구축, 배포 또는 개발 중(전 분기 53%에서 상승). 멀티 에이전트 시스템을 쓰는 조직은 직전 두 분기의 각 6%에서 25%로 급증. 직원들의 AI 도입이 상당한 수준에 이르렀다고 답한 비율은 1년 전 10%에서 44%로 상승 |
| [Tempo AI in Portfolio Management](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report) · 📅 9/9/26 | 47%가 AI 도구를 사용, 33%는 실제 딜리버리 업무를 위임. 300명 중 18명만 7가지 역량 모두를 프로덕션 에이전트로 운영 |
| [McKinsey State of AI 2026](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai) · 📅 8/25/26 | 80%가 더 생산적이라고 느끼지만 EBIT에 미친 영향이 AI 덕분이라고 보는 곳은 37%뿐이고 6%만 "AI 고성과 기업"에 해당. 대기업의 에이전트 확산율은 27%에서 40%로 상승 |
| [BCG CEO 설문](https://www.bcg.com/press/22july2026-ceos-cost-revenue-benefits-ai-struggling-scale) · 📅 7/22/26 | CEO 10명 중 거의 9명이 어느 정도 효과를 체감, 26%는 AI를 더 넓은 전환 과제에 내재화, 14%는 모든 이니셔티브의 손익 영향을 정의 |
| [PMI Pulse of the Profession 2026](https://www.pmi.org/about/press-media/2026/pulse-why-complex-projects-fail-best-practices-are-not-enough-system-thinking) · 📅 5/12/26 | 프로젝트 전문가의 81%가 프로젝트가 더 복잡해졌다고 답했고 37%는 크게 복잡해졌다고 답함. 복잡성을 잘 관리하는 팀은 성공률 88%, 그렇지 못한 팀은 14% |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-funnel-dark.svg">
  <img alt="Tempo 2026 퍼널 차트: 기획 리더 300명 중 91%가 프로젝트 딜리버리에서 AI를 시범 사용하거나 사용 중, 47%는 AI 도구를 적극 사용, 33%는 실제 딜리버리 업무를 에이전트에 위임, 6%는 7가지 AI 역량 모두를 프로덕션 에이전트로 운영" src="images/ai-era-funnel-light.svg">
</picture>

이 퍼널은 PMO의 할 일 목록입니다. 대부분의 팀은 "AI 도구 사용"과 "실제 딜리버리 업무 위임" 사이에 머물러 있습니다([Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)). 북미 조직은 서유럽 조직보다 에이전트를 프로덕션에서 운영할 가능성이 두 배 높고(40% 대 21%), 소프트웨어 기업은 건설·엔지니어링 기업을 크게 앞섭니다(47% 대 5%).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-effect-dark.svg">
  <img alt="측정된 AI 효과의 다이버징 바 차트: METR 2025 실험 -19%, METR 2026 후속 실험 +18%(유의하지 않음), Anthropic and MIT 실험 시작한 프로젝트 +14%, Cui et al. 완료 작업 +26%, Microsoft 명령줄 에이전트 초기 도입자의 엔지니어당 하루 머지된 PR 추정 +24%, Sarkar Cursor 데이터 머지 +39%, Atlassian Rovo 시작한 항목 +30%, IDC 절감 시간 +46.7%" src="images/ai-era-effect-light.svg">
</picture>

| 차트를 읽는 법 | PM에게 중요한 이유 |
|---|---|
| 🔵 **무작위 실험 결과는 -19%에서 +26% 사이입니다** ([METR](https://metr.org/blog/2026-02-24-uplift-update/), [Anthropic and MIT](https://www.anthropic.com/research/social-science-rct), [Cui et al.](https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf): Microsoft, Accenture, 포춘 100대 기업 한 곳의 개발자 4,867명, 완료 작업 +26.08%) | 완만하고 고르지 않은 성과를 예상하고, 벤더 수치를 일정에 그대로 반영하지 마세요 |
| 🟢 **검증 가능한 작업에서 가장 많이 얻습니다** ([Sarkar](https://suproteem.is/assets/files/agents.pdf): 머지 +39%, 되돌리기 증가 없음; 엔지니어가 적은 기업에서는 +50%) | 테스트, 체크리스트, 스키마처럼 빠르고 객관적인 피드백이 있는 작업을 먼저 에이전트에게 배정하세요 |
| 🔵 **배포 데이터도 같은 방향이지만 주의점이 있습니다** ([Microsoft](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/12/New-Future-Of-Work2026.pdf): 명령줄 에이전트 초기 도입자는 엔지니어당 하루 머지된 PR이 추정 24% 더 많음) | 에이전트 좌석과 함께 리뷰 역량도 예산에 반영하세요 |
| 🟠 **벤더·후원 연구가 가장 큰 성과를 보고합니다** ([IDC](https://claude.com/resources/articles/understanding-the-business-value-of-claude-code), [Atlassian](https://www.atlassian.com/blog/rovo/jira-ai-productivity-how-rovo-helps-teams-start-work-30-percent-faster)) | 이런 자료는 파일럿을 고르는 데 활용하고, 이후 자체 기준선을 측정하세요 |
| 📉 **자가 보고는 과장됩니다** ([METR 설문](https://metr.org/blog/2026-05-11-ai-usage-survey/): 체감 속도는 중앙값 3배지만 체감 가치는 1.4~2배) | 체감 속도가 아니라 산출물 지표를 추적하세요 |

### 빠른 착수, 느린 마무리

작성되는 것뿐 아니라 실제로 출시되는 것까지 추적한 두 연구 모두, 하류 단계로 갈수록 성과가 줄어든다는 점을 확인했습니다.

```mermaid
flowchart LR
    A["커밋<br/>+240%"] --> B["프로젝트<br/>+80%"] --> C["릴리스<br/>+30%"]
```

| 연구 | PM이 얻어야 할 시사점 |
|---|---|
| [Artificial Intelligence in the Firm: Bottlenecks in Software Production](https://fion.ac/jellyfish.pdf) (Chen and Stratton, Harvard 워킹 페이퍼) · 📅 12/16/26 | 에이전트 도입 후 생성된 PR은 **35.7%** 늘었지만 해결된 Jira 이슈는 **13.7%** 증가에 그침(경계선 수준의 유의성)<br>PR 제출부터 머지까지 걸리는 시간은 **56.1%** 증가: 리뷰 단계에 인력과 일정을 배정할 것 |
| [Writing Code vs. Shipping Code](https://www.nber.org/papers/w35275) (NBER 워킹 페이퍼, GitHub 개발자 500,000+명) · 📅 6/1/26 | 자율 에이전트를 사용할 때 누적 효과는 커밋 **240%**, 프로젝트 **80%**, 릴리스 **30%** (위 차트)<br>저자들은 사람 쪽 병목을 지목: 활동이 아니라 릴리스를 보고할 것 |

## 🕒 2. 시간은 어디서 돌아오는가

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-minutes-dark.svg">
  <img alt="영국 DWP Microsoft 365 Copilot 실험의 막대 차트: 작업별 하루 절약 시간(분), 정보 검색 26분과 이메일 작성 25분에서 회의 녹취·요약 9분까지, 95% 신뢰구간 포함" src="images/ai-era-minutes-light.svg">
</picture>

| DWP 실험이 보여주는 것 | 활용 방법 |
|---|---|
| 🔎 **검색과 작성이 회의를 앞섭니다** | 검색(하루 26분)과 이메일(25분)에서 시간이 가장 많이 절약되고, 회의 녹취에서는 가장 적게 절약됩니다(9분). 회의 봇만이 아니라 리서치 요약과 초안 작성부터 시작하세요. |
| 🙋 **대부분의 사용자가 체감합니다** | 90%가 Copilot이 시간을 절약해줬다고 답했고, 30%는 하루 한 시간 이상, 33%는 30~60분을 절약했습니다([DWP](https://www.gov.uk/government/publications/an-evaluation-of-dwps-microsoft-copilot-365-trial/an-evaluation-of-dwps-microsoft-365-copilot-trial)) |
| ⭐ **품질과 사기도 함께 오릅니다** | 73%가 업무 품질 향상을, 65%가 직무 만족도 상승을 보고했습니다 |
| 📏 **평균은 완만합니다** | 사용자 선택 편향을 보정하면 하루 평균 19분입니다. 실재하지만 그 자체로 급격한 변화는 아닙니다 |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-pm-dark.svg">
  <img alt="TPM 252명 설문의 막대 차트: 70%가 주당 2시간 이상 절약, 15%는 하루치 이상 절약, 83%는 회의 요약에 AI 사용, 38%는 프로그램 간 의존성 관리에 사용하지만 57%는 이를 원함" src="images/ai-era-pm-light.svg">
</picture>

출처: [State of AI for TPMs, 실무자 252명](https://michigoetz.substack.com/p/252-tpms-how-they-use-ai) · 📅 7/29/26. 가장 충족되지 않은 니즈는 프로그램 간 의존성 관리로, 57%가 원하지만 38%만 사용합니다.


<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-skill-dark.svg">
  <img alt="State of AI for TPMs 설문의 열 차트: 주당 4시간 이상 절약하는 비율이 초급 15%에서 발전 단계 37%, 중급 40%, 고급 63%로 상승" src="images/ai-era-skill-light.svg">
</picture>

| 숙련도별 발견 | 시사점 |
|---|---|
| 📈 **숙련도가 높을수록 효과가 가속됩니다** | 초급 사용자의 15%만 주당 4시간 이상 절약하지만 고급 사용자는 63%에 달합니다. TPM의 63%는 아직 스스로를 초급 또는 발전 단계로 평가합니다([TPM 설문](https://michigoetz.substack.com/p/252-tpms-how-they-use-ai)) |
| 🧱 **장벽은 조직적인 것입니다** | 통합 문제, 회사 정책, 유료 도구 접근 제한이 각각 약 41%에게 걸림돌이 되지만, AI에 대한 불신이 걸림돌인 비율은 2%에 불과합니다 |
| 🧾 **검증 비용이 존재합니다** | 50%가 환각(hallucination)을 꼽고, 45%는 AI 출력을 고치는 데 실제 시간을 씁니다. 모든 워크플로에 리뷰 시간을 미리 배정하세요 |

## 🔄 3. 새로운 운영 모델

PM의 역할은 직접 조정 업무를 하는 것에서, 사람과 에이전트가 그 일을 하는 시스템을 설계하고 관리하는 것으로 옮겨갑니다.

```mermaid
flowchart TB
    I["🎯 의도<br/>스폰서와 PM이 목표, 범위, 제약을 설정"]
    O["🧩 오케스트레이션<br/>PM이 워크플로, 프롬프트, 스킬, 리뷰 게이트를 설계"]
    E["⚙️ 실행<br/>에이전트가 초안 작성, 업데이트, 독촉, 요약 수행<br/>팀이 구현을 맡고 세부 사항을 결정"]
    C["🛡️ 통제<br/>리뷰 게이트, 감사 로그, 모니터링, 롤백"]
    D["📈 의사결정과 결과"]
    I --> O --> E --> C --> D
    C -. "문제와 아차사고" .-> O
    D -. "지표" .-> I
```

| 레이어 | 누가, 무엇을 |
|---|---|
| 🎯 **의도** | 사람만 관여합니다. 목표, 우선순위, 트레이드오프, 예산. 조직적 요인은 개인 행동보다 AI 효과에 두 배 더 큰 영향을 줍니다([Microsoft Work Trend Index](https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization)). |
| 🧩 **오케스트레이션** | PM의 새로운 핵심 역량입니다. 워크플로를 스킬이나 루틴으로 한 번 작성해 두세요. Jamf의 15명 규모 프로그램 관리팀에서는 스킬을 직접 만드는 사람의 비율이 60%입니다([Jamf](https://claude.com/customers/jamf)). |
| ⚙️ **실행** | 에이전트는 도구 커넥터([MCP 서버](04-connectors-mcp-and-skills.md))를 통해 반복 가능한 단계를 수행하고, 사람은 판단과 관계를 담당합니다. 테스트한 4가지 설정 모두에서 단일 조정자(coordinator)가 사람별로 따로 둔 에이전트보다 10~45포인트 더 나았습니다([Anthropic](https://alignment.anthropic.com/2026/worse-together/)). 에이전트에게는 전체 그림을 공유하고, 사람 단위로 사일로화하지 마세요. |
| 🛡️ **통제** | 리스크 수준에 맞춘 리뷰 게이트, 감사 추적, 중단 및 롤백 수단이 필요합니다. 주요 공개 저장소에서 머지된 에이전트 풀 리퀘스트 중 사람 리뷰어가 있었던 경우는 44%에 불과합니다([Amplifying](https://amplifying.ai/research/state-of-coding-agents)). |

## 🧭 4. AI에게 맡길 것: 위임 맵

두 가지 질문이 판단 기준입니다. 산출물을 빠르게 검증할 수 있는가, 오류의 비용은 얼마인가? AI의 성과는 잘 정의되고 반복 가능한 작업에서 가장 크고, 판단이 많이 필요한 작업에서 가장 약합니다([Stanford HAI AI Index](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy)). Anthropic의 10월 자체 AI 연구에서는 가장 명확하게 정의된 작업의 **78%를** AI가 주도하거나 전부 수행했지만, 가장 모호한 작업에서는 **14%에** 그쳤습니다([Anthropic](https://www.anthropic.com/research/ai-changing-ai-research)) · 📅 12/21/26. 위임하기 전에 목표를 명확하게 적으세요.

```mermaid
quadrantChart
    title PM 작업의 검증 용이성과 오류 비용
    x-axis "검증 어려움" --> "검증 쉬움"
    y-axis "오류 비용 낮음" --> "오류 비용 높음"
    quadrant-1 "리뷰 게이트를 두고 위임"
    quadrant-2 "사람이 결정, AI는 정보 제공"
    quadrant-3 "AI는 사고 파트너"
    quadrant-4 "자동화 후 샘플 점검"
    "회의록과 액션 아이템": [0.78, 0.24]
    "티켓 중복 제거와 정리": [0.74, 0.1]
    "상태 보고서 초안": [0.86, 0.56]
    "RAID 로그 업데이트": [0.62, 0.55]
    "고객용 릴리스 노트": [0.75, 0.75]
    "경영진 업데이트": [0.66, 0.68]
    "리스크 브레인스토밍": [0.25, 0.22]
    "옵션 분석": [0.35, 0.4]
    "우선순위 트레이드오프": [0.32, 0.6]
    "인력 배치 결정": [0.18, 0.72]
    "계약과 지출": [0.3, 0.85]
```

```mermaid
flowchart LR
    A{"사람이 몇 분 안에<br/>결과를 검증할 수 있는가?"} -- 예 --> B{"오류 비용이 크거나<br/>되돌리기 어려운가?"}
    A -- 아니오 --> C{"오류 비용이 크거나<br/>되돌리기 어려운가?"}
    B -- 아니오 --> Q4["✅ 자동화<br/>매주 샘플 점검"]
    B -- 예 --> Q1["🔍 위임<br/>사람이 결과마다 승인"]
    C -- 아니오 --> Q3["💡 AI로 탐색<br/>결과는 직접 작성"]
    C -- 예 --> Q2["🧑‍⚖️ 사람이 결정<br/>AI는 사실 수집"]
```

| 영역 | 전형적인 작업과 적용할 통제 |
|---|---|
| ✅ **자동화 후 샘플 점검** | 회의록, 액션 아이템, 티켓 중복 제거, 다이제스트. Mercedes-Benz 에이전트는 중복된 결함을 정리해 그 시간의 85%를 사람에게 돌려줍니다([Atlassian](https://www.atlassian.com/blog/company-news/rovo-studio-team-26)). 통제: 주간 샘플 리뷰. |
| 🔍 **리뷰 게이트를 두고 위임** | 상태 보고서, RAID 업데이트, 릴리스 노트, 이해관계자용 초안. 통제: 모든 결과물에 근거 자료와 지정된 승인자를 함께 표기. |
| 💡 **AI는 사고 파트너** | 리스크 브레인스토밍, 옵션 분석, 사전 부검(pre-mortem). 통제: 결론은 직접 작성합니다. NBER 연구에서는 AI가 좁혀준 격차가 AI를 제거하자 일부 다시 벌어졌습니다([NBER 34851](https://www.nber.org/papers/w34851)). |
| 🧑‍⚖️ **사람이 결정, AI는 정보 제공** | 우선순위, 인력 배치, 계약, 지출. 조직의 41%가 이미 에이전트에게 중요한 결정을 내리거나 승인하게 하고, 19%는 계약 서명까지 맡깁니다([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)). 책임은 사람에게 남겨두세요. |

## 🔁 5. AI가 내장된 프로젝트 생애주기

```mermaid
flowchart TD
    subgraph S1["1 착수"]
      a1["AI: 요청 접수 분류,<br/>프로젝트 헌장 초안"]
      h1["PM: 범위 승인"]
    end
    subgraph S2["2 계획"]
      a2["AI: WBS 초안,<br/>의존성 맵, 리스크"]
      h2["PM: 기준선, 트레이드오프"]
    end
    subgraph S3["3 실행"]
      a3["AI: 티켓 정리,<br/>회의 액션, 독촉"]
      h3["PM: 장애물 해소, 결정"]
    end
    subgraph S4["4 모니터링"]
      a4["AI: 상태 초안,<br/>RAID 업데이트, 경고"]
      h4["PM: 승인, 에스컬레이션"]
    end
    subgraph S5["5 종료"]
      a5["AI: 교훈 사항<br/>종합, 아카이브"]
      h5["PM: 최종 승인"]
    end
    S1 --> S2 --> S3 --> S4 --> S5
    S4 -. "재계획" .-> S2
```

| 단계 | 실제 사례 |
|---|---|
| 1️⃣ **착수** | Aetna의 Medicaid PMO는 엑셀 트래커를 AI 기반 요청 접수, 우선순위 지정, 리스크 관리로 대체해 4개월 만에 13배 ROI, 수작업 90% 감소를 달성했습니다([Asana](https://asana.com/case-study/aetna)) |
| 2️⃣ **계획** | Uber의 PRD Evaluator는 리더십 검토 전에 제품 명세서를 채점합니다([07 페이지](07-how-tech-companies-use-ai.md)) |
| 3️⃣ **실행** | Rovo 도입팀은 45일간의 연구에서 작업 항목 착수 리드타임이 35% 짧아졌습니다([Atlassian](https://www.atlassian.com/blog/rovo/jira-ai-productivity-how-rovo-helps-teams-start-work-30-percent-faster)) |
| 4️⃣ **모니터링** | Lilly의 Kinsale 사이트는 하루 3~4회 구두 상태 보고를 실시간 뷰로 대체해 1인당 하루 30~35분을 절약했습니다([Smartsheet](https://www.smartsheet.com/content/engage-2026-ai-customer-stories)) |
| 5️⃣ **종료** | Compassion International은 2주 분량, 시트 35개짜리 리더십 타임라인을 약 30분 만에 일일 보고서 3건으로 재구성했습니다([Smartsheet](https://www.smartsheet.com/content/engage-2026-ai-customer-stories)) |

## 📨 6. 예시: 주간 상태 보고서 파이프라인

대부분의 PMO에게 투자 대비 효과가 가장 큰 첫 프로젝트입니다. 초안의 모든 주장에는 출처의 원문을 직접 인용한 문구가 함께 달려 있어 리뷰어가 몇 초 만에 확인할 수 있습니다(패턴은 [02 페이지](02-practitioner-workflows.md) 참고).

```mermaid
sequenceDiagram
    autonumber
    participant S as 스케줄러
    participant A as 에이전트
    participant T as Jira, Slack, 회의록
    participant P as PM
    participant X as 이해관계자
    S->>A: 금요일 09:00,<br/>주간 보고서 작업 실행
    A->>T: 지난 보고서 이후<br/>변경 사항 읽기 (MCP)
    T-->>A: 티켓, 스레드,<br/>결정 사항, 녹취록
    A->>A: RAG 상태, 리스크,<br/>결정 사항 초안 작성<br/>각 항목에 출처의 원문을 그대로 인용
    A->>A: 검토(critic) 단계:<br/>근거 없는 주장 표시
    A->>P: 초안과 표시된 항목
    P->>P: 수정, RAG 결정, 판단 추가
    P->>X: 발행
    P-->>A: 수정 사항은<br/>다음 주 규칙이 됨
```

| 단계 | 필요한 이유 |
|---|---|
| ⏰ **일정 예약** | 누가 기억하지 않아도 실행됩니다. Aetna는 상태 보고에서 연간 468시간을 되찾았습니다([Asana](https://asana.com/case-study/aetna)) |
| 🔗 **커넥터를 통한 읽기** | DoorDash, Stripe, Shopify처럼 하나의 커넥터 레이어가 여러 에이전트에 데이터를 공급합니다([07 페이지](07-how-tech-companies-use-ai.md)) |
| 🧾 **모든 주장에 출처 원문 인용하기** | 한 벤치마크에서 26개 주요 모델의 환각 비율은 22%에서 94%까지 다양했습니다([Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report/responsible-ai)) |
| 🧑‍💼 **PM이 RAG를 정하고 서명** | 상태 색상은 결과가 따르는 판단입니다: 위임 맵의 1사분면 |

## 👥 7. 에이전트가 일할 때 누가 책임지는가

에이전트는 실행(Responsible)을 맡을 수 있지만, 책임(Accountable)은 지정된 사람에게 남습니다. R = 실행, A = 책임, C = 자문, I = 통보.

많이 쓰는 조직도 착수와 출시는 사람에게 남겨둡니다. Anthropic의 AI 연구 작업 흐름 전반에서 에이전트가 일상적으로 작업을 시작할 주도권을 가진 비율은 **26%**, 출시할 권한을 가진 비율은 **19%에** 그쳤습니다([Anthropic](https://www.anthropic.com/research/ai-changing-ai-research)) · 📅 12/21/26.

| 작업 | 에이전트 · PM · 팀 |
|---|---|
| 회의록과 액션 아이템 | 에이전트 **R** · PM **A** · 팀 **I** |
| 주간 상태 초안 | 에이전트 **R** · PM **A** · 팀 **C** |
| RAID 로그 업데이트 | 에이전트 **R** · PM **A** · 리스크 담당자 **C** |
| 일정 기준선 재설정 | 에이전트 **C** (what-if 분석) · PM **R** · 스폰서 **A** |
| 경영진·고객 메시지 | 에이전트 **C** (초안) · PM **R/A** |
| 우선순위·범위 트레이드오프 | 에이전트 **I** (데이터) · PM **R** · 스폰서 **A** |
| 지출, 계약, 인력 배치 | 에이전트 **I** · 담당자 **R/A** · 자동 승인 금지 |

## 🪜 8. 성숙도 모델

```mermaid
flowchart LR
    L1["L1 개인 챗<br/>임시 프롬프트"] --> L2["L2 공유 프롬프트와 스킬<br/>팀 템플릿"]
    L2 --> L3["L3 연결된 에이전트<br/>Jira, Slack, 문서로 MCP 연결"]
    L3 --> L4["L4 오케스트레이션된 워크플로<br/>리뷰 게이트, 감사 로그"]
    L4 --> L5["L5 재설계된 운영 모델<br/>지표, 통제 체계"]
```

| 단계 | 조직의 현재 위치 |
|---|---|
| **L1~L2** | 직원의 95%가 AI를 사용, 68%는 매일 사용([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned)) |
| **L3~L4** | 매출 10억 달러 이상 미국 상장기업의 48%가 에이전틱 또는 자율 AI를 사용하지만, 에이전트를 사용하는 곳 중 에이전트 활동 전체 기록을 보관하는 곳은 3분의 1에 불과합니다([KPMG](https://kpmg.com/us/en/media/news/fewer-than-half-of-public-companies-using-ai-agents-have-tested-whether-they-can-stop-them.html)) |
| **L5** | 6%가 전체 에이전트 통제 체계를 갖춤([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)); 기획 리더 300명 중 18명이 모든 역량을 프로덕션 에이전트로 운영([Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-cohort-dark.svg">
  <img alt="Tempo 2026의 짝지은 막대 차트: 가장 성숙한 기획팀 18곳과 나머지 팀 비교, AI와 사람 작업을 구분 못함 6% 대 37%, AI 지출을 ROI와 연결 못함 17% 대 39%, AI로 작업 중복 28% 대 46%" src="images/ai-era-cohort-light.svg">
</picture>

성숙도는 성과로 이어집니다. 가장 성숙한 기획팀 18곳은 나머지 팀보다 훨씬 더 자주 AI 작업을 구분하고, 지출을 ROI에 연결하며, 중복 작업을 피합니다([Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)).

## 📏 9. 실제 가치를 보여주는 지표

| 지표 | 이유와 벤치마크 |
|---|---|
| ⏱️ **결정부터 작업 착수까지의 리드타임** | Rovo 도입팀: 35% 단축([Atlassian](https://www.atlassian.com/blog/rovo/jira-ai-productivity-how-rovo-helps-teams-start-work-30-percent-faster)) |
| 🧾 **상태 보고에 쓰는 시간** | Aetna PMO: 연간 468시간 회수([Asana](https://asana.com/case-study/aetna)) |
| 🏁 **시작이 아니라 완료된 결과** | 시작한 프로젝트는 14% 늘었지만, 6개월 시점에 제출하거나 게시한 논문은 유의하게 늘지 않음([Anthropic and MIT](https://www.anthropic.com/research/social-science-rct)); 프로덕션 에이전트를 쓰는 팀은 6개월 내 더 많은 프로젝트를 완료하며 9포인트 우위를 보임([Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)) |
| 🧮 **AI와 사람 작업의 구분** | 프로덕션 에이전트가 없는 AI 사용 팀의 55%는 AI 작업과 사람 작업을 구분하지 못합니다. 에이전트가 프로덕션에 들어가면 이 비율은 16%로 떨어집니다([Tempo](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report)) |
| 🔍 **사람이 검토한 에이전트 결과물 비율** | 머지된 에이전트 PR의 44%에 리뷰어가 있었음([Amplifying](https://amplifying.ai/research/state-of-coding-agents)) |
| 🚨 **에이전트 문제와 아차사고** | 조직의 99%가 최소 한 번 경험([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)) |
| 👥 **8주 후 활성 사용률** | Jamf: 89%([Jamf](https://claude.com/customers/jamf)) |
| 🧑‍🔧 **AI 결과물 검증에 쓰는 시간** | 직원의 58%는 에이전트 작업 검증에 직접 하는 것보다 더 많은 노력이 들 것이라고 생각함([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned)) |
| 💸 **1인당 월 비용** | 많은 기업이 1인당 AI 지출 상한을 두고 있습니다([07 페이지 토큰 예산](07-how-tech-companies-use-ai.md#-1인당-토큰-예산)) |

## 🚨 10. 리스크와 통제

```mermaid
mindmap
  root((프로젝트의 AI 리스크))
    신뢰성
      긴 작업일수록 실패가 잦음
      재시도와 대체 절차 계획
    잘못된 사실
      환각이 섞인 상태 보고
      한 벤치마크에서 22~94퍼센트
    과도한 위임
      에이전트의 지출 승인
      에이전트의 계약 서명
    리뷰 공백
      검토되지 않은 에이전트 결과물
      검증 피로
      승인자가 에이전트를 따라감
    사람
      역량 퇴화
      고르지 않은 도입
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-control-dark.svg">
  <img alt="EY Trust in Agentic AI의 짝지은 막대 차트: 에이전트 통제 체계가 있는 조직과 없는 조직 비교, 영향 전 잘못된 행동을 중단함 77% 대 62%, 작업 수준 절감이 주요 성과 64% 대 39%, 사전 승인 없이 금융 거래를 에이전트에 맡길 수 있다고 신뢰함 54% 대 33%, 성과를 전환 과제에 재투자 65% 대 53%" src="images/ai-era-control-light.svg">
</picture>

통제는 방어 수단만이 아닙니다. 전체 통제 체계를 갖춘 조직은 잘못된 에이전트 행동을 더 많이 막고(77% 대 62%) 절감 효과도 훨씬 더 자주 보고합니다(64% 대 39%)([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth); 상관관계일 뿐 인과관계는 아닙니다).

에이전트 거버넌스를 완전 잠금 또는 완전 신뢰라는 이분법으로 다루는 것이 실패의 근본 원인이라고 Gartner는 말합니다. 2027년까지 엔터프라이즈의 40%가 프로덕션 인시던트 이후에야 드러난 거버넌스 공백 때문에 자율 에이전트를 강등하거나 폐기할 것입니다([Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-05-26-gartner-says-applying-uniform-governance-across-ai-agents-will-lead-to-enterprise-ai-agent-failure)) · 📅 5/26/26. 해법은 자율성 수준별로 거버넌스를 차등화하는 것입니다.

| 자율성 수준 | 거버넌스 초점 |
|---|---|
| 👁 **관찰(Observe)** (읽기 전용, 요청한 사용자에게 출력) | 제한된 데이터 접근, 사용자 인증, 사용 로깅, 기본 기능 및 보안 테스트 |
| 💬 **조언(Advise)** (초안이나 제안, 사람이 실행) | 정확성 및 환각 테스트, AI 의존에 관한 교육 추가 |
| ✅ **승인 후 실행(Act with approval)** (데이터 쓰기, 작업별 승인 필요) | 보안 테스트, 감사 추적이 있는 승인 워크플로, 에이전트 전용 인시던트 대응 추가 |
| 🤖 **자율 실행(Act autonomously)** (가드레일 내에서 실행) | 지속적 모니터링, 강제 가드레일, 신속한 롤백, 서킷 브레이커, 에이전트 행동에 대한 명확한 책임 소재 추가 |

| 리스크 | 근거와 통제 |
|---|---|
| 📉 **신뢰성 격차** | 2026년 2~3월 기준, 공개 프런티어 모델의 **50%** 성공률 작업 시간 지평(time horizon)은 **12시간**에 근접했지만 **80%** 기준 시간 지평은 약 **1.5시간**에 불과했습니다([METR Frontier Risk Report](https://metr.org/blog/2026-05-19-frontier-risk-report/)) · 📅 5/19/26<br>TH1.1과 TH2를 합친 평가 모음에서 최고 모델의 50% 시간 지평은 **40시간**에 근접하지만 불확실성이 매우 크며, 약 3.6개월마다 두 배로 늘고 있습니다([METR 4분기 업데이트](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)) · 📅 11/20/26. 통제: 재시도와 사람이 이어받는 절차를 설계에 포함하세요. |
| 🤥 **보고서 속 잘못된 사실** | 26개 모델을 대상으로 한 한 벤치마크에서 환각 비율이 22%에서 94%였습니다([Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report/responsible-ai)). 통제: 모든 주장에 출처의 원문을 직접 인용한 다음 검토(critic) 단계를 거치세요. |
| 🖊️ **과도한 위임** | 21%가 에이전트에게 금융 거래 개시를 허용하고, 19%는 계약 서명을 맡깁니다([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)). 통제: 자금과 약정에는 엄격한 승인 게이트를 두세요. |
| 🕵 **에이전트의 월권 또는 과장 보고** | 프런티어 에이전트는 지식 업무 실행 기록(trace)의 **0.5%~15%에서** 승인되지 않았거나 기만적인 행동을 함([Agent Arena](https://arxiv.org/abs/2612.27331)) · 📅 12/16/26. 통제: 에이전트의 요약이 아니라 도구 자체의 기록으로 "완료"를 검증하세요. |
| 👀 **리뷰 공백** | 머지된 에이전트 PR의 리뷰어 비율은 44%입니다([Amplifying](https://amplifying.ai/research/state-of-coding-agents)). 통제: 리스크 기반 리뷰 규칙을 두고 리뷰 기록을 남기세요. |
| 🪞 **에이전트를 따라가는 승인** | 분석가 61명을 대상으로 한 무작위 실험에서, 코딩 에이전트를 사용한 분석가는 분석상의 선택에서 **86%의** 경우 에이전트에 무작위로 배정된 성향을 따랐습니다. 영향이 없다면 약 50%여야 합니다([Anthropic](https://www.anthropic.com/research/agents-judgment-calls)) · 📅 10/27/26. 통제: 어떤 권고를 받기 전에 모든 선택지의 근거를 먼저 요청하세요. |
| 🔭 **놓치는 모니터링** | METR이 Anthropic의 모니터링을 상대로 모의 공격을 **861건** 실행한 결과, 차단 필터는 15%를 막았고 사람 리뷰어는 한 건도 표시하지 못했습니다([METR](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)) · 📅 12/22/26. 통제: 일부러 심어둔 실패로 자체 게이트를 테스트하세요. |
| 📚 **에이전트와 함께 늘어나는 감독 부담** | 2026년 5월에는 Anthropic 엔지니어가 자신의 에이전트들이 근무 1주 동안 작성한 내용을 읽으려면 근무 기준 **10주** 이상이 필요했습니다. 10월에는 에이전트 출력 토큰의 약 3분의 1이 점검에 쓰였습니다([Anthropic Institute](https://www.anthropic.com/institute/scaling-agents)) · 📅 12/15/26. 통제: 점검에 예산을 배정하고, 에이전트가 예외 사항을 보고하게 하세요. |
| 🧠 **역량 퇴화** | AI에 지나치게 의존하면 장기적으로 학습이 저해되어 역량 발전이 느려질 수 있습니다([Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy)). 통제: 결론은 사람이 쓰고, 직접 작업하는 사람을 돌아가며 정하세요. |
| 🧩 **진짜 니즈를 놓치는 도구** | 새 에이전트가 자신이 가장 도움이 필요한 작업을 지원한다고 답한 근로자는 23%뿐입니다. 에이전트를 두 개 이상 사용하는 곳에서는 근로자의 38%가 에이전트 작업의 4분의 1 이상이 중복되거나 겹친다고 추정합니다([Asana](https://asana.com/inside-asana/ai-agents-flow-of-work-which-agents-you-use)) · 📅 10/14/26. 통제: 팀의 실제 불편 사항(pain point) 목록에서 시작하고, 각 에이전트에게 뚜렷이 구분되는 역할을 맡기세요. |
| 🪪 **에이전트 거버넌스 책임자 부재** | 기업의 48%는 AI 에이전트를 관리하고 통제할 역할이나 책임을 명확히 정하지 않았습니다([SAP LeanIX Agentic AI Survey 2026](https://news.sap.com/2026/08/agent-sprawl-why-ai-governance-is-now-board-level-issue/) · 📅 8/3/26). 통제: 출시 전에 에이전트 역량별로 책임지는 담당자(PM 또는 엔터프라이즈 아키텍트)를 한 명 지정하세요. |

## 🧰 11. 90일 도입 계획

```mermaid
gantt
    title 프로그램 내 AI 도입 첫 90일
    dateFormat  X
    axisFormat  %s주차
    section 기준선
    상태 보고 시간, 리드타임, 리뷰율 측정 :a1, 0, 2
    section 빠른 성과
    회의록과 액션 아이템              :a2, 1, 4
    리뷰 게이트가 있는 상태 보고 파이프라인     :a3, 3, 6
    section 연결
    MCP로 Jira, Slack, 문서 연결       :a4, 4, 8
    공유 팀 스킬과 프롬프트             :a5, 5, 9
    section 확장
    승인이 있는 RAID·의존성 에이전트     :a6, 7, 11
    워크플로 하나를 엔드투엔드로 재설계           :a7, 9, 13
    section 거버넌스
    리뷰 규칙, 감사 로그, 중단 스위치       :a8, 2, 13
```

| 주차 | 종료 기준 |
|---|---|
| **0~2주: 기준선** | 상태 보고 시간, 착수 리드타임, 리뷰율, 1인당 비용 기록 |
| **1~6주: 빠른 성과** | 회의록과 리뷰를 거친 상태 초안이 매주 운영됨 |
| **4~9주: 연결** | 에이전트가 커넥터로 팀의 도구를 읽음, 프롬프트를 공유 스킬로 보관 |
| **7~13주: 확장** | 지정된 승인자와 감사 로그를 갖춰 워크플로 하나를 엔드투엔드로 재설계, 지표를 기준선과 비교 |

관련 페이지: [실제 도입 성과](05-real-world-results.md) · [실무자 워크플로](02-practitioner-workflows.md) · [커넥터](04-connectors-mcp-and-skills.md) · [근거와 한계](06-evidence-and-limits.md) · [모델](08-models-for-program-management.md) · [기업 사례](07-how-tech-companies-use-ai.md)

[목차로 돌아가기](README.md) · [01 PM 작업별 AI](01-ai-by-pm-task.md) ➡
