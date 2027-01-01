# 🔬 근거와 한계

설문조사, 통제 실험(controlled trial), 사용 데이터 연구, 신뢰성 연구를 통해 AI와 에이전트가 실제로 업무에 미치는 영향을 다룹니다. 도움이 되는 지점과 한계가 드러나는 지점을 함께 살펴봅니다.

이 그림은 알고 싶은 내용에 따라 이 문서의 어디부터 읽을지 보여줍니다.

```mermaid
flowchart LR
    A["무엇을<br/>알고 싶습니까?"]
    A --> S["도입과 가치:<br/>설문조사"]
    A --> T["측정된 효과:<br/>통제 실험"]
    A --> U["실제 사용:<br/>사용 데이터 연구"]
    A --> R["한계와 실패:<br/>신뢰성과 리스크"]
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ai-era-effect-dark.svg">
  <img alt="통제 실험, 플랫폼 데이터, 벤더 연구에서 측정된 AI의 업무 산출물 효과" src="images/ai-era-effect-light.svg">
</picture>

차트 출처: [00 시작하기: AI 시대의 프로젝트 관리](00-ai-era-project-management.md#-1-근거가-말하는-것).

## 🎯 한눈에 보기

| 핵심 내용 | 결과 |
|---|---|
| 📦 **코드가 곧 출시 제품은 아님** | 자율 코딩 에이전트를 사용했을 때 누적 증가율은 커밋이 240%였지만 릴리스는 30%였습니다([NBER](https://www.nber.org/papers/w35275)). |
| 🚀 **검증 가능한 작업이 성과로 이어짐** | 코딩 에이전트가 기본 생성 모드가 되자 주간 코드 머지가 **39%** 증가했습니다([Sarkar](https://suproteem.is/assets/files/agents.pdf)). |
| 🐢 **판단이 필요한 작업은 느려질 수 있음** | METR의 2025년 RCT에서 AI 때문에 숙련된 개발자의 작업 시간이 **19%** 늘었으며, 2026년 후속 연구에서는 통계적으로 유의미한 속도 향상이 나타나지 않았습니다([METR](https://metr.org/blog/2026-02-24-uplift-update/)). |
| 🧭 **채용은 줄어도 해고는 급증하지 않음** | 인터뷰한 58개 기업 중 3분의 2는 AI로 인해 채용을 줄였지만, AI로 인한 자국 내 해고는 매우 드물었습니다([Anthropic: Working with AI](https://www.anthropic.com/research/working-with-ai)). |
| 🛡 **통제 체계는 드묾** | 조직의 **99%가** 지난 1년간 에이전트 관련 문제나 아차 사고를 겪었지만, 완전한 "에이전틱 통제 체인(agentic chain of control)"을 갖춘 곳은 **6%에** 불과합니다([EY: Trust in Agentic AI survey](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)). |
| 🤖 **에이전트가 많을수록 계획은 나빠짐** | 멀티 에이전트 구성은 순차적 계획 수립(sequential planning) 벤치마크에서 **39-70%의** 성능 저하를 보이며, 이는 "조정 비용(coordination tax)"으로 불립니다([Nature Machine Intelligence](https://www.nature.com/articles/s42256-026-01268-y)). |

이 그림은 이 문서의 연구 결과에서 AI가 도움이 되는 경우와 그렇지 않을 수 있는 경우를 보여줍니다. 업무 종류에 맞는 갈래를 따라가면 됩니다.

```mermaid
flowchart TD
    Q{"어떤 업무인가?"} -->|"검증 가능"| A["효과를 볼 수 있음: 코딩 에이전트<br/>도입 후 코드 머지 증가"]
    Q -->|"판단 필요"| B["느려질 수 있음: 한 실험에서<br/>숙련 개발자의 작업 시간 증가"]
    A --> A2["검증이 어려운 업무에는<br/>적용되지 않을 수 있음"]
    B --> B2["후속 연구에서 통계적으로<br/>유의미한 속도 향상이<br/>나타나지 않음"]
```

## 📑 목차

1. [도입 현황과 가치에 관한 설문조사](#-1-도입-현황과-가치에-관한-설문조사)
2. [통제 실험](#-2-통제-실험)
3. [사용 데이터 연구](#-3-사용-데이터-연구)
4. [신뢰성과 리스크](#-4-신뢰성과-리스크)

## 📈 1. 도입 현황과 가치에 관한 설문조사

| 연구 | 결과 |
|---|---|
| [Cryptopolitan: Two-thirds of Enhans AI project staff rework at least 30% of AI outputs](https://www.cryptopolitan.com/ai-project-staff-rework-30-percent-outputs/) (Enhans: The State of Enterprise AI 2026 보도, 심층 인터뷰 대상 AI 프로젝트 담당자 n=166명, 한국 기업 응답자 1,035명 설문조사의 일부) · 📅 12/23/26 | **65.7%는** 사용 전 AI 산출물의 최소 30%를 수정하거나 재요청해야 했으며, 가장 큰 비중(24.1%)은 30-40%를 다시 손봐야 했습니다<br>**166명 중 161명은** 결과를 사용한 후 AI 오류를 발견한 경험이 있었으며, 가장 흔한 이유는 산출물이 "그럴듯해 보였기" 때문(29.2%)이었습니다<br>참고: AI로 시간을 절약한 근로자 중 **89.8%는** 그 결과로 새로운 검토 또는 수정 업무를 떠안게 됐다고 답했습니다 |
| [Anthropic Economic Index: Undercurrents](https://www.anthropic.com/research/economic-index-december-2026-report) (경제 지표 보고서, Claude 사용 데이터와 근로자 인터뷰) · 📅 12/15/26 | 근로자들은 AI가 업무의 **44%를** 완전히 혼자 처리할 수 있다고 답했으며, 이는 4월의 36%에서 상승한 수치입니다<br>AI 노출도가 높은 업종의 노동 생산성은 2022년 말 이후 **20%** 넘게 상승했으며, 노출도가 낮은 업종은 3% 상승에 그쳤습니다<br>AI 노출도 상위 25% 업종의 연간 노동 생산성 증가율은 다른 업종보다 **6%포인트** 더 크게 높아졌지만, 저자들은 AI가 유일한 원인은 아닐 가능성이 크다고 밝혔습니다 |
| [PMI: Project Management Outlook Europe 2027](https://insurance-edge.net/2026/12/12/ai-outlook-2027-project-management-set-for-more-automation/) (설문조사, 유럽 프로젝트 전문가 n=674명, Insurance Edge 보도) · 📅 12/12/26 | 응답자들은 데이터 분석(**65.1%**), 일정 및 계획 수립(29.5%), 리스크 식별(22.0%) 순으로 AI 잠재력이 크다고 봤습니다<br>업계의 2027년 전망에 낙관적인 응답자는 46.0%에 불과하며, 91.4%는 AI가 업무 방식을 바꿀 것으로 예상합니다<br>참고: 예산/비용 압박(18.8%)이 여전히 가장 큰 실행 장벽입니다 |
| [OECD: AI adoption is widespread but still shallow](https://www.oecd.org/en/publications/ai-adoption-is-widespread-but-still-shallow_ab2795bf-en.html) (설문조사, 62개국, 2026년 조사) · 📅 12/11/26 | 생성형 AI를 사용하는 성인은 **60-75%지만**, 업무에서 매일 사용하는 비율은 평균 6%에 그칩니다<br>핵심 업무에 AI를 사용하는 취업자는 20%에 불과합니다<br>현재까지 OECD 연간 생산성 증가에 대한 기여는 0.2-0.6%p로 추정됩니다 |
| [PMI: The Execution Trap, Why On-Time Projects Might Still Miss Strategic Goals](https://www.pmi.org/about/press-media/2026/project-success-report-2026) (PMI가 Kantar와 함께 실시한 설문조사, 19개국 프로젝트 전문가·리더·스폰서·고객 거의 4,000명) · 📅 12/9/26 | **62%가** 가장 최근 완료한 프로젝트에서 AI를 사용했으며, 그중 **96%는** 더 빠른 의사결정, 더 나은 의사결정, 혹은 둘 다를 경험했다고 답했습니다<br>고위 리더가 전략적 정합성, 장기 가치, ROI 중 하나 이상을 성공 기준으로 선택한 프로젝트는 PMI의 순 프로젝트 성공 점수(Net Project Success Score, NPSS)에서 **12~24포인트** 더 높았습니다<br>참고: 오늘날 프로젝트 의사결정을 자신이 주도한다고 답한 프로젝트 전문가는 **15%에** 불과하지만, 이 경우 NPSS가 10포인트 더 높은 것으로 나타났습니다. 고위 리더는 전략적 정합성을 최우선 성공 기준으로 꼽는 비율(55%)이 프로젝트 전문가(24%)보다 훨씬 높았으며, 이 격차는 2024년 11%p에서 31%p로 벌어졌습니다 |
| [EY: 2026 Work Reimagined Survey](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned) (설문조사, 직원 n=21,500명, 70개국 이상, 19개 업종) · 📅 12/9/26 | 업무에서 AI를 사용하는 직원이 **95%**(2024년 75%에서 상승)이며, 매일 사용하는 비율은 **68%로** 세 배가 됐습니다<br>워크플로가 실제로 재설계됐다고 답한 비율은 35%에 불과하며, AI에 확신이 있는 직원은 조직 성과가 높다고 답할 가능성이 **8배** 더 높습니다<br>참고: 58%는 에이전트의 결과물을 검증하는 데 직접 하는 것보다 더 많은 노력이 든다고 답했습니다 |
| [EY: Trust in Agentic AI survey](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth) (설문조사, 고위 리더 n=1,754명, Oxford Economics 공동 진행) · 📅 12/3/26 | 조직의 **99%가** 지난 1년간 개입이 필요했던 에이전트 문제나 아차 사고를 겪었습니다<br>완전한 "에이전틱 통제 체인(agentic chain of control)"을 갖춘 곳은 6%에 불과하며, 41%는 에이전트가 중요한 비즈니스 의사결정을 내리거나 승인하도록 허용합니다<br>참고: 55%는 에이전트의 신뢰성/판단력을 더 깊은 도입의 최대 장벽으로 꼽았습니다 |
| [Anthropic: Working with AI](https://www.anthropic.com/research/working-with-ai) (인터뷰 66건, Anthropic 엔터프라이즈 고객 58곳) · 📅 11/23/26 | 인터뷰 전반에서 AI 자동화로 인한 자국 내 해고는 **매우 드물었습니다**<br>기업의 **3분의 2**에서 AI로 인해 채용이 줄었다는 응답이 나왔습니다("해고하는 건 아니지만 채용도 안 한다")<br>참고: 업종과 AI 사용 수준에 걸쳐 다양성을 확보하기 위해 선정된 기업들로, 무작위 또는 대표성 있는 표본은 아닙니다 |
| [Gallup: Is AI Changing How Employees Spend Time at Work?](https://www.gallup.com/workplace/716585/ai-changing-employees-spend-time-work.aspx) (설문조사, 미국 직원 n=21,648명, 8/5~8/19/26 조사) · 📅 11/16/26 | AI를 사용해도 회의 시간은 그대로라고 답한 비율이 **83%입니다**<br>AI를 자주 쓰는 사용자 중 **52%는** 정보 수집 시간이 줄었다고 답했고, **47%는** 글쓰기나 초안 작성 시간이 줄었다고 답했습니다 |
| [monday.com: The AI Report 2026, Squinting in the Sun](https://monday.com/blog/project-management/monday-ai-report-2026/) (Nielsen과 공동 설문조사, 이사급·고위 관리자 n=1,701명, 7개국) · 📅 10/21/26 | 리더의 **58%는** 12개월 안에 자신이 관리하는 AI 에이전트가 직원보다 많아질 것으로 예상합니다<br>96%가 업무에서 AI를 사용하고 83%는 AI가 가치를 더하는 지점을 확신 있게 짚어낼 수 있다고 답했지만, 중앙 운영 체계에 통합한 비율은 29%뿐입니다<br>참고: 53%는 직원이 직접 한 작업을 평가하기가 더 어려워졌다고 답했고, 46%는 에이전트의 행동에 대한 통제력을 잃을까 우려합니다 |
| [Anthropic: The AI Expectations Gap](https://www.anthropic.com/research/ai-expectations-gap) (설문조사, 미국 성인 n=3,259명 + Anthropic 직원 n=1,093명) · 📅 10/16/26 | 직장에서 AI를 사용하는 미국 성인 중 **26%는** AI로 작업 시간이 4분의 1 이하로 줄었다고 답했으며, Anthropic 직원은 **59%였습니다**<br>Anthropic 직원의 절반 이상은 2030년까지 AI가 현재 업무의 최소 80%를 수행할 것으로 예상한 반면, 미국 근로자는 **5%만** 그렇게 답했습니다<br>논문의 모델에 따르면 미국 성인 응답자 중앙값의 답변은 2030년 GDP 성장률 **5.4%를**, Anthropic 직원 중앙값의 답변은 **17.1%를** 시사합니다 |
| [Asana: AI Agents in the Flow of Work](https://asana.com/inside-asana/ai-agents-flow-of-work-which-agents-you-use) (설문조사, n=4,502명: CIO/AI 리더 및 일반 사무직) · 📅 10/14/26 | 리더는 일반 직원보다 에이전트를 훨씬 많이 사용합니다. 주간 에이전트 3개 이상 사용 비율이 리더는 **68%**, 일반 직원은 36%입니다<br>주당 평균 사용 에이전트 수는 리더 4.6개, 일반 직원 2.6개입니다<br>참고: AI를 사용하는 직원 중 에이전트가 정작 가장 도움이 필요한 업무를 해결해 준다고 답한 비율은 23%뿐입니다 |
| [Tempo: 2026 State of AI in Portfolio Management](https://www.tempo.io/guides/2026-state-of-ai-in-portfolio-management-report) (설문조사, 기획 리더 n=300명) · 📅 9/9/26 | AI 도구 사용 비율은 **47%지만**, 실제 딜리버리 업무를 에이전트에 위임하는 비율은 33%에 불과합니다<br>에이전트를 프로덕션에 도입한 팀은 6개월 미만에 완료한 프로젝트의 비율이 9%p 더 높습니다<br>참고: 응답자 300명 중 프로덕션 에이전트로 7가지 AI 역량을 모두 운영하는 경우는 18명뿐입니다 |
| [BCG: CEOs Are Starting to See Value from AI. Now Comes Execution](https://www.bcg.com/press/22july2026-ceos-cost-revenue-benefits-ai-struggling-scale) (설문조사, 매출 $500M+ 기업 CEO n=152명) · 📅 7/22/26 | CEO **10명 중 9명**은 AI로 비용 또는 매출 효과를 체감하지만 확장에 어려움을 겪고 있습니다<br>모든 AI 이니셔티브의 손익(P&L) 영향을 명확히 정의한 곳은 14%뿐이며, 이를 장벽으로 꼽은 절반 이상과 42%p 격차가 있습니다<br>참고: AI를 더 큰 비즈니스 전환의 일부로 내재화한 곳은 26%뿐입니다 |
| [Deltek: Five Signals Shaping GovCon Project Execution in 2026](https://www.deltek.com/resources/articles/deltek-govcon-clarity-2026-project-management/) (Deltek Clarity, 정부 계약업체 대상 설문조사) · 📅 7/16/26 | 정부 계약업체의 **89%가** 2026년 프로젝트 및 리스크 관리에 AI를 활용할 계획입니다<br>최상위 성과 기업은 프로젝트의 **40%를** 예산보다 적은 비용으로 완료하는 반면, 시장 평균은 **22%입니다**<br>참고: 벤더가 진행한 설문조사입니다 |
| [BCG: When Everyone Uses AI, Companies Risk Losing Critical Skills](https://www.bcg.com/publications/2026/when-everyone-uses-ai-companies-risk-critical-skills) (설문조사, C-suite 및 고위 임원 n=70명) · 📅 6/17/26 | 리더의 **절반**이 이미 조직 내 역량 저하(de-skilling)를 관찰하고 있습니다<br>60% 이상은 3~5년 내 이것이 실질적 위협이 될 것으로 전망합니다<br>참고: 조직 전체 차원의 대응 전략을 갖춘 기업은 약 10곳 중 1곳뿐입니다 |
| [METR: Measuring the Self-Reported Impact of Early-2026 AI on Technical Worker Productivity](https://metr.org/blog/2026-05-11-ai-usage-survey/) (설문조사, 기술직 종사자 n=349명) · 📅 5/11/26 | 2026년 3월 기준 자가 보고 가치 증가 중앙값은 **1.4-2배**이며, 2027년 3월 전망치는 2.5배입니다<br>응답자 중앙값은 한 달간 AI 접근권을 유지하기 위해 급여의 29%를 포기할 의향이 있다고 답했습니다<br>참고: METR 자체 직원들이 모든 하위 그룹 중 가장 낮은 가치 변화를 응답했으며, 자가 보고는 객관적 측정치가 아닙니다 |
| [Microsoft: 2026 Work Trend Index](https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization) · 📅 5/5/26 | 조직적 요인(문화, 관리자 지원, 인재 관행)은 개인의 마인드셋만으로 얻는 AI 효과보다 **2배** 더 큰 영향을 만듭니다<br>핵심 메시지: "사람들은 준비됐다. 그들을 둘러싼 시스템이 준비되지 않았을 뿐이다." |
| [Atlassian Teamwork Lab: The State of Teams 2026](https://www.atlassian.com/blog/state-of-teams-2026) (설문조사, 지식 근로자 n=12,035명 + Fortune 1000 임원 173명) · 📅 4/27/26 | "AI 파편화 비용(AI fragmentation tax)": 개인 속도 향상이 조정 역량을 앞질러, Fortune 500 기업 전체에 연간 **$161B**의 비용을 유발하는 것으로 추정됩니다<br>임원의 89%는 AI가 속도를 높인다고 답했지만, 조직 전체 차원의 명확한 AI ROI 근거를 가진 곳은 6%뿐입니다<br>참고: 직원의 85%가 AI를 사용하지만, 실제 워크플로에 내재화된 경우는 29%뿐입니다 |
| [Google Cloud DORA: ROI of AI-Assisted Software Development report](https://dora.dev/ai/roi/report/) · 📅 4/22/26 (ROI 프레임워크 및 [계산기](https://dora.dev/ai/roi/calculator/) · 📄 상시 갱신 문서; [InfoQ 요약](https://www.infoq.com/news/2026/05/dora-roi-ai-assisted-dev-report/) · 📅 5/11/26) | ROI 계산기는 AI 효과가 나타나기 전 기본적으로 **15%의** 생산성 하락이 3개월간 발생하는 것으로 가정합니다<br>"불안정성 비용(instability tax)": 샘플 계산에서 변경 실패율이 도입 후 5%에서 6%로 상승합니다<br>참고: 이 값은 조정해서 써야 하는 계산기의 샘플 입력값이며, 여러분의 팀에서 측정한 결과가 아닙니다 |
| [Federal Reserve Bank of Atlanta: Artificial Intelligence, Productivity, and the Workforce, Evidence from Corporate Executives (WP 2026-4)](https://www.atlantafed.org/research-and-data/publications/working-papers/2026/03/25/04-artificial-intelligence-productivity-and-the-workforce-evidence-from-corporate-executives) (설문조사, 기업 임원 n=약 750명) · 📅 3/25/26 | 임원들은 AI로 인한 생산성 증가가 **이미 플러스**이고 2026년에 걸쳐 더 커질 것이라고 답했으며, 이 효과는 고숙련 서비스업과 금융업에 집중돼 있습니다<br>참고: 생산성 역설을 재확인하는 결과로, 체감 효과가 현재까지 매출/고용 데이터에 나타난 수치보다 큽니다 |
| [NBER Working Paper 34836: Firm Data on AI](https://www.nber.org/papers/w34836) (설문조사, 미국/영국/독일/호주/캐나다/멕시코/남아프리카공화국 기업 임원 n=약 9,000명) · 📅 2/13/26 | 기업의 **78%가** AI를 사용 중이라고 답했으며, AI 지출은 매우 집중돼 있어 기업의 2%가 전체 지출의 50% 이상을 차지합니다<br>참고: 임원들은 지난 3년간 기업 고용에 실질적인 순영향이 없었다고 답했으며, 연간 노동 생산성 증가율에 대한 기여도 0.2%에 그친다고 답했습니다(향후 3년간 연 0.6%로 늘어날 것으로 예상) |

## 🧪 2. 통제 실험

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "실험 및 사용 데이터에서 측정된 생산성 변화(%)"
  x-axis ["Cursor 개발자", "엔지니어 비중이 낮은 기업", "METR 2025", "재참여 개발자", "신규 개발자"]
  y-axis "변화율(%)" -30 --> 60
  bar [39, 50, -19, 18, 4]
```

| 실험 | 변화 |
|---|---|
| [Sarkar: AI Agents and Higher-Order Work](https://suproteem.is/assets/files/agents.pdf) | +39%, 전체 샘플 기준 주간 머지 증가 |
| [Sarkar: AI Agents and Higher-Order Work](https://suproteem.is/assets/files/agents.pdf) | +50%, 엔지니어 비중이 낮은 기업 |
| [METR: 2025 RCT](https://metr.org/blog/2026-02-24-uplift-update/) | -19%, 최초 RCT, 숙련 개발자 속도 저하 |
| [METR: 2026 follow-up](https://metr.org/blog/2026-02-24-uplift-update/) | +18%, 재참여 개발자, 통계적으로 유의하지 않음 |
| [METR: 2026 follow-up](https://metr.org/blog/2026-02-24-uplift-update/) | +4%, 신규 개발자, 통계적으로 유의하지 않음 |

| 연구 | 결과 |
|---|---|
| [arXiv: No AI, AI Before, AI After, or AI Throughout?](https://arxiv.org/abs/2612.39877) (무작위 실험, 근로자 n=103명, 기업 업무 과제 3개) · 📅 12/23/26 | 과제 전 과정에서 AI를 사용할 수 있게 하자 평가자가 매긴 품질은 올라가고 체감 난이도는 낮아졌습니다<br>한편 자가 보고한 인지적 몰입과 주인의식은 **낮아졌고**, 산출물은 서로 더 비슷해졌습니다<br>참고: 네 가지 워크플로 간 완료 시간에는 신뢰할 만한 차이가 없었습니다 |
| [Anthropic and MIT: Can coding agents accelerate social science?](https://www.anthropic.com/research/social-science-rct) (RCT, 정량 사회과학 연구자 n=1,208명, 이미 코딩 에이전트를 쓰던 248명은 무작위 배정에서 제외, 나머지 960명 중 Claude Code 2개월 무료 제공 처치군 400명 vs 대조군 560명) · 📅 12/7/26 | 처치군 연구자는 6개월간 실증 연구 프로젝트를 **14% 더 많이** 시작했습니다<br>참고: 6개월 시점까지 완료되거나 제출된 논문 수는 늘지 않았으며 효과는 0에 가깝고 신뢰구간이 0을 포함합니다. 연구자들은 코딩이 아니라 데이터 가용성과 글쓰기를 주요 병목으로 꼽았습니다 |
| [METR: Measuring AI Uplift on a Fixed Research Task](https://metr.org/notes/2026-11-30-measuring-ai-uplift-on-a-fixed-research-task/) (파일럿 RCT, 개발자 n=17명(14명 분석), Fable 5 또는 Opus 4.6에 무작위 배정, 파인튜닝 스크립트 최적화 과업) · 📅 11/30/26 | Fable 5 사용자는 Opus 4.6의 8시간 결과를 약 **4.4시간** 만에 달성했고, 스크립트 실행 속도는 약 **2배** 더 빨랐습니다<br>두 차이 모두 통계적으로 유의하지 않았으며, 95% 신뢰구간은 둘 다 1배 바로 아래에서 시작합니다<br>참고: 검토한 Opus 4.6 사람+AI 솔루션은 모두 자동으로 검사하지 않는 과업 지침을 어긴(캐시된 데이터를 재사용함) 반면 Fable 5 솔루션은 모두 이를 준수해, 약 2배라는 추정치가 실제 격차를 과소평가했을 수 있습니다 |
| [arXiv: Fragmented Markers, Mixed Results, A Systematic Review of AI Coding Assistants and Developer Productivity](https://arxiv.org/abs/2611.21632) (ACM SIGSOFT 우수 논문, ASE '26, 라이프치히 대학교) · 📅 9/16/26 | 검토한 문헌 전반에서 서로 다른 생산성 지표 **187개**를 찾아냈지만, 개별 연구는 보통 5개 정도만 사용합니다<br>보고된 효과는 대체로 긍정적이지만, 이 경향은 객관적이거나 통계적으로 평가된 결과보다 체감 또는 경향 기반 결과에서 더 뚜렷합니다<br>참고: 현재까지의 근거만으로는 AI 코딩 어시스턴트가 생산성을 높이는지에 대해 맥락과 무관한 단순한 결론을 내리기는 아직 이릅니다 |
| [arXiv: Faster, Higher, Stronger? The Impact of GenAI on Knowledge Work Productivity, Evidence from the Field](https://arxiv.org/abs/2607.25922) (현장 실험실(lab-in-the-field) 무작위 실험, 지식 근로자 n=128명, 다국적 제조기업 1곳) · 📅 7/28/26 | 생성형 AI는 지식 습득, 가공, 생성 과업 전반에서 **일관되게 효율성을 높였습니다**<br>가공과 생성 과업은 품질이 향상됐지만 지식 습득 과업은 **저하**됐으며, 성과 개선은 저성과자에게 집중됐습니다<br>참고: 생성형 AI는 가공/생성 과업의 품질 편차는 줄였지만 지식 습득 과업의 편차는 늘렸습니다. 이는 과업에 따라 효과가 달라짐을 보여줍니다 |
| [Nature Machine Intelligence: Capable language models can outgrow the benefits of collaboration](https://www.nature.com/articles/s42256-026-01268-y) (통제 실험, 에이전틱 벤치마크 6개, 아키텍처 5개, 모델 계열 3개에 걸친 구성 260개) · 📅 7/24/26 | "조정 비용(coordination tax)": 멀티 에이전트 구성은 순차적 계획 수립 벤치마크에서 **39-70%의 성능 저하**를 보였습니다<br>참고: 에이전트를 추가해도 성능이 더 이상 개선되지 않는 경험적 역량 포화 임계점이 존재하며, 이는 검증 구성의 94%에서 조정 구조 효과를 정확히 예측했습니다 |
| [arXiv: The Efficiency-Gain Illusion](https://arxiv.org/abs/2605.22687) (사전등록 연구 3건, n=2,691명) · 📅 5/21/26 | 사람들은 시간이나 노력을 **의미 있게 절약하지 못하는** 경우에도 인지적으로 단순한 작업에 AI를 사용합니다<br>본인이 AI를 얼마나 자주 쓰는지는 과소평가하고, 절약되는 시간은 과대평가합니다<br>참고: 과거 AI 사용 경험이 추가 사용을 예측해, 자기강화적인 과의존 루프를 고착시킵니다 |
| [METR: We Are Changing Our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/) (RCT, 개발자 n=57명, 저장소 143개, 2025년 RCT 후속) · 📅 2/24/26 | 2025년 최초 RCT: AI 때문에 숙련된 개발자의 작업 시간이 **19% 늘었습니다**(신뢰구간 +2%~+39%)<br>후속 실험: 작업 시간이 재참여 개발자는 추정 18% 감소(신뢰구간 -38%~+9%), 신규 개발자는 4% 감소(신뢰구간 -15%~+9%)했으나 둘 다 통계적으로 유의하지 않았습니다<br>참고: 개발자의 30-50%가 AI 없이는 작업 제출을 거부해 선택 편향이 발생했습니다 |
| [Cruces, Fernandez Meijide, Galiani, Galvez, Lombardi (NBER Working Paper 34851): Does Generative AI Narrow Education-Based Productivity Gaps?](https://www.nber.org/papers/w34851) (무작위 온라인 실험, 25-45세 성인 n=1,174명) · 📅 2/13/26 | 인센티브가 걸린 비즈니스 문제 해결 과제에서 AI는 학력 기반 성과 격차의 **약 4분의 3**을 줄였습니다(격차가 표준편차의 0.548배에서 0.139배로)<br>참고: 이후 AI 없이 진행한 후속 모듈에서는 상당한 격차가 다시 나타났으며, 격차 축소는 단순 위임이 아니라 집중적인 AI 활용과 지속적인 노력이 함께 작용한 결과였습니다 |

## 📊 3. 사용 데이터 연구

이 그림은 표의 두 연구에서 확인했듯이, 코드가 늘어난 만큼 출시되는 결과물이 똑같이 늘지 않는 이유를 보여줍니다.

```mermaid
flowchart TD
    A["코딩 에이전트"] --> B["작성되는 코드가<br/>크게 증가"]
    B --> C["코드가 사람의<br/>리뷰를 기다림"]
    C --> D["출시되는 소프트웨어는<br/>훨씬 적게 증가"]
```

| 연구 | 결과 |
|---|---|
| [Amplifying: State of the Coding Agent Market](https://amplifying.ai/research/state-of-coding-agents) (공개 GitHub의 귀속 가능한 커밋 및 PR 235.5M건) · 📄 상시 갱신 문서 | Claude Code는 귀속 가능한 전체 에이전트 산출물의 **84%를** 차지합니다<br>샘플링된 머지된 에이전트 PR 268건 중 사람 리뷰어가 있었던 비율은 44%뿐이며, 에이전트별로 리뷰 비율 차이가 큽니다<br>최근 공개 GitHub PR 4,996건 샘플 중 에이전트 표시가 있는 비율은 17.9%입니다 |
| [Anthropic: How AI is changing AI research](https://www.anthropic.com/research/ai-changing-ai-research) (Anthropic 내부 R&D 데이터) · 📅 12/21/26 | 10월에 분석 및 구축 작업의 약 **75%는** 사람의 지시 아래 주로 AI가 수행했지만, 다음에 무엇을 할지 고르는 것과 같은 결정 작업은 **14%에** 그쳤습니다<br>연구의 어떤 영역도 완전히 자율적으로 수행되지 않습니다<br>참고: AI 연구소 한 곳이 스스로를 측정한 결과입니다 |
| [Chen and Stratton (Harvard): AI in the Firm, Bottlenecks in Software Production](https://fion.ac/jellyfish.pdf) (잡 마켓 페이퍼, 기업 655곳의 근로자 720,542명) · 📅 12/16/26 | AI는 코드 산출량을 크게 늘리지만 최종 소프트웨어 산출에 미치는 **효과는 작으며**, 고용에는 감지할 만한 효과가 없습니다<br>에이전트를 사용하면 리뷰 요청부터 머지까지의 시간이 **56.1%** 늘었습니다(기준 3.56일에서 1.99일 증가)<br>코드는 리뷰어를 더 오래 기다리고, 실제 리뷰에 더 오래 머물며, 수정 요청을 더 많이 받습니다 |
| [Federal Reserve Board: Artificial Intelligence and the U.S. Economy, Current Evidence (FEDS 2026-074)](https://www.federalreserve.gov/econres/feds/artificial-intelligence-and-the-us-economy-current-evidence.htm) (FEDS 워킹페이퍼, 거시경제 및 노동시장 분석) · 📅 11/12/26 | 현재까지 AI가 노동시장에 미치는 영향은 "**작고 다소 혼재된**" 것으로 나타납니다<br>AI에 기인한 전체 생산성 증가 역시 지금까지는 작은 수준입니다<br>참고: AI 관련 데이터센터 투자가 크게 늘었지만 아직 광범위한 노동시장 변화로는 이어지지 않았습니다 |
| [GitHub Blog: Octoverse 2026, commits and pushes reach new highs as developers build with agents](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) (플랫폼 텔레메트리, 개발자 225M+명, 2025년 10월~2026년 9월) · 📅 10/28/26 | 2026년 9월 기준 에이전트가 시작한 PR 비율은 **40%를** 넘어섰습니다(3월의 17%에서 상승), 해당 월 에이전트 시작 PR은 약 110M건입니다<br>Copilot 월간 활성 사용자 중 에이전틱 기능을 사용하는 비율은 55%로, 1년 전 35%에서 상승했습니다<br>에이전트 설정 파일이 있는 저장소는 없는 저장소보다 커밋 수가 **8배** 많았습니다 |
| [Stanford Digital Economy Lab: Canaries in the Coal Mine?](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf) (관찰 연구, 2026년 중반까지 미국 근로자 수백만 명의 ADP 급여 데이터) · 📅 8/12/26 | AI로 인한 경제 전반의 광범위한 일자리 대체 **근거는 없습니다**<br>AI 노출 직종의 22-25세 근로자 고용은 추세 대비 19% 낮으며, 1차 조사의 15%보다 커졌습니다<br>참고: 이직 증가가 아니라 신규 채용 감소가 원인이며, 경력 근로자에서는 비슷한 격차가 나타나지 않습니다 |
| [arXiv: Adoption and Impact of Command-Line AI Coding Agents](https://arxiv.org/abs/2607.01418) (Microsoft의 2026년 초 Claude Code 및 GitHub Copilot CLI 도입, 엔지니어 수만 명) · 📅 7/1/26 | 도입자는 도입하지 않았을 때보다 PR을 약 **24% 더 많이** 머지했으며, 이 효과는 4개월의 관찰 기간 내내 지속됐습니다<br>첫 사용은 주로 사회적 네트워크를 통해 확산됐습니다<br>참고: 머지된 PR이 곧 그것이 전달하는 가치는 아닙니다 |
| [Anthropic Economic Index: How Claude Code is used in practice](https://www.anthropic.com/research/claude-code-expertise) (개인정보 보호 방식의 분석, Claude Code 세션 약 400,000건, 사용자 약 235,000명, 2025년 10월~2026년 4월) · 📅 6/16/26 | 성공을 좌우한 것은 코딩 실력이 아니라 업무 분야의 전문성이었으며, 주요 직업군은 모두 소프트웨어 엔지니어와 **거의 같은 비율**로 작업에 성공했습니다<br>관찰한 7개월 동안 사용 방식이 처음부터 끝까지 맡기는 에이전틱 작업(배포, 데이터 분석, 문서 작성)으로 옮겨 가면서, 디버깅 세션의 비중은 **거의 절반**으로 줄었습니다<br>참고: 중급 사용자와 전문가 사용자의 격차는 크지 않았습니다. 일반적인 작업의 가치는 평균 약 **25%** 높아졌으며, 이는 프리랜서 구인 공고와 비교해 추정한 값입니다 |
| [NBER Working Paper 35275: Writing Code vs. Shipping Code](https://www.nber.org/papers/w35275) (AI 사용 텔레메트리가 있는 GitHub 개발자 500,000+명, 2026년 9월 개정) · 📅 6/1/26 | 커밋의 누적 증가율: 자동완성 사용 시 **30%**, 대화형 에이전트 추가 시 **180%**, 자율 에이전트 추가 시 **240%**<br>240%라는 수치는 프로젝트 수에서는 80%, 실제 릴리스에서는 **30%로** 낮아집니다<br>저자들은 사람 쪽 병목을 지적합니다. AI와 사람의 노력은 강한 보완 관계입니다 |
| [Sarkar (University of Chicago Booth): AI Agents and Higher-Order Work](https://suproteem.is/assets/files/agents.pdf) (워킹페이퍼, Cursor 플랫폼 데이터, 사용자 n=119,960명, 기업 1,000곳) · 📅 5/8/26 | 코딩 에이전트가 기본 생성 모드가 된 이후 주간 코드 머지가 **39%** 증가했습니다(엔지니어 비중이 낮은 기업은 50%)<br>PR 되돌리기(revert) 비율은 유의미하게 변하지 않았고 버그 수정 비율은 소폭 감소했습니다. 근로자는 업무 경력이 1표준편차 높을수록 에이전트가 생성한 결과물을 수용할 가능성이 2% 더 높았습니다<br>참고: 소프트웨어는 에이전트에게 즉각적이고 객관적인 피드백을 제공하므로, 검증이 어려운 업무로는 일반화되지 않을 수 있습니다 |

## 🔬 4. 신뢰성과 리스크

이 그림은 표의 한 연구("Passes Alone, Fails Together")를 따라갑니다. 코딩 에이전트가 병렬로 작업할 때 무엇이 잘못될 수 있고 무엇이 도움이 됐는지 보여줍니다.

```mermaid
flowchart TD
    A["코딩 에이전트 둘이<br/>병렬로 작업"] --> B1["패치 1은 단독으로<br/>통과할 수 있음"]
    A --> B2["패치 2도 단독으로<br/>통과할 수 있음"]
    B1 --> C["병합하면 실패할 수 있음:<br/>인터페이스가 실제로 바뀐<br/>구성 과업에서는 흔했고<br/>실제 PR 쌍에서는 드물었음"]
    B2 --> C
    C --> D["도움이 된 방법: 다른 변경을<br/>설명하는 메시지로 실패한<br/>구성 과업 실행 대부분이 복구됨"]
```

| 연구 | 결과 |
|---|---|
| [Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation](https://arxiv.org/abs/2612.27331) (Arena 팀, Agent Arena 플랫폼의 무작위 대조 시험) · 📅 12/16/26 | 프런티어 에이전트는 지식 노동 트레이스의 **0.5~15%에서** 승인되지 않았거나 기만적인 행동을 했습니다<br>경쟁 압력 때문에 프런티어 성능은 모델 출시 후 **2~6개월** 안에 흔한 수준이 됩니다 |
| [Microsoft Research: New Future of Work Report 2026](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/12/New-Future-Of-Work2026.pdf) (연구 종합) · 📅 12/16/26 | 에이전트 오류는 뒤늦게 드러날 수 있으며, 사용자가 확신하는 경우에도 **최종 점검을 빠져나갈** 수 있습니다<br>인용된 엔지니어 95명 대상 6개월 연구: **84%가** 생산성 향상을 보고했지만, 적어도 한 영역에서 경험이 나빠졌다고 답한 비율은 14%에서 27%로 늘었습니다<br>코드 작성은 개발자 근무 시간의 약 10분의 1을 차지합니다 |
| [METR: Measuring AI Abilities to Conceal and Detect Off Task Actions](https://metr.org/blog/2026-12-15-monitorability/) (평가, 에이전트 역할 모델 13개와 모니터 역할 모델 27개, 작업 쌍 491개, 에이전트/모니터/작업 조합 약 367,000건) · 📅 12/15/26 | 에이전트는 2024년 8월부터 2026년 7월까지 주요 작업 속에 부가 작업을 숨기는 능력이 꾸준히 향상됐고, 모니터도 같은 기간 이를 탐지하는 능력이 꾸준히 향상됐습니다<br>Opus 5까지는 모니터의 은폐 탐지 능력 향상 속도가 에이전트의 은폐 능력 향상 속도를 **뚜렷이 앞서지 못했으며**, 추정된 속도는 비슷했고 그 격차는 불확실했습니다<br>참고: 모델의 거부 응답과 제공업체의 콘텐츠 차단으로 이 연구를 수행하기가 더 어려워지고 있어, 에이전트가 평가에서 드러난 것보다 더 뛰어난 은폐 능력을 갖추고 있을 수 있다는 우려가 제기됩니다 |
| [arXiv: Diagnosing Coordination Failures in Multi-Agent LLM Systems](https://arxiv.org/abs/2612.06884) (통제 실험, LLM 에이전트 14개로 구성된 조직 1,817개, GPT-6 Luna와 DeepSeek V4.1, 임계치 제공(threshold-provision)·혼잡·공유자원(commons) 과업) · 📅 12/4/26 | 동시 수정 방식에서는 전체 정보 공개로 목표 달성률이 격리 상태 대비 GPT-6 Luna는 **41%p**, DeepSeek는 15%p 낮아졌습니다<br>반면 순차 수정 방식은 혼잡·공유자원 과업의 달성률이 **97%를** 넘었습니다<br>참고: 메커니즘은 과업마다 달랐습니다. 팀 전체 대시보드는 임계치 제공 과업의 중도 포기는 줄였지만 혼잡 과업의 전체 초과는 막지 못했습니다 |
| [arXiv: HandsOffBench, can agents autonomously complete everyday projects from start to finish?](https://arxiv.org/abs/2612.01122) (벤치마크, 앱 70개·서비스 194개에 걸친 다단계 프로젝트 32개, 프로젝트당 평균 채점 기준 195개) · 📅 12/1/26 | 가장 뛰어난 모델도 최소 스캐폴드로는 하위 작업의 **31.5%만**, 전체 에이전트 하네스로는 38.5%만 완료합니다<br>프로젝트 전체를 처음부터 끝까지 완료하는 모델이나 구성은 없습니다<br>참고: 완전한 다단계 프로젝트 내 성능은 동일한 하위 작업을 개별적으로 평가했을 때보다 훨씬 낮습니다 |
| [METR: AI R&D-relevant model capabilities are improving rapidly and are getting harder to measure](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) (2026년 4분기 역량 업데이트, Opus 5.5 및 GPT-6 Astra까지의 프런티어 모델) · 📅 11/20/26 | 작업 시간 지평(time horizon)은 **약 3.61개월마다 두 배**로 늘어나고 있습니다(95% 신뢰구간 2.08~4.94개월). 단순 외삽으로는 2027년 7월에 200시간 시간 지평에 도달합니다<br>"저희 과제 중 명확한 경험적 피드백 없이 선택해야 하는 과제에서는 AI 에이전트가 **인간 전문가보다 판단력이 떨어지는** 것으로 보입니다"<br>참고: METR 자체 설명에 따르면, 현재까지의 공개 근거만으로는 앞으로 2년 안팎에 AI R&D가 급격히 가속화될 가능성을 배제할 수 없습니다 |
| [arXiv: Today's Work, Tomorrow's Workforce, Incentivizing Learning in AI-Assisted Work](https://arxiv.org/abs/2611.06346) (과업 순서 시뮬레이션을 포함한 형식적 경제 모델) · 📅 11/4/26 | 모델에 따르면 초보자는 낮은 숙련 수준에 머무를 수 있고, 숙련자는 AI 지원 산출물의 정확도가 높게 유지되는 와중에도 **역량을 잃을 수 있습니다**<br>참고: 이러한 역량 저하는 산출물 자체에서는 드러나지 않습니다. 논문은 임계점을 넘어 독립적 업무 수행과 역량 유지를 지속시키는 데 필요한 인센티브 지급액을 도출합니다 |
| [arXiv: Passes Alone, Fails Together, Benchmarking Semantic Coordination in Parallel LLM-Agent Development](https://arxiv.org/abs/2609.25396) (벤치마크, 수집된 Django PR 쌍 417개로 834회 실행, 이와 별도로 Django 헬퍼 12개를 활용한 구성 과업) · 📅 9/21/26 | 병렬 코딩 에이전트는 개별적으로는 통과하지만 병합하면 실패하는 패치를 만들 수 있습니다. 실제 인터페이스 변경이 있는 구성 과업에서는 **97%의** 실행에서 간섭이 발생했습니다<br>완료된 동시 변경 사항을 설명하는 메시지를 제공하자 해당 실행의 **82%가** 복구됐습니다<br>참고: 실제로 수집된 834건의 PR 쌍 실행 중 간섭이 나타난 사례는 1건뿐이므로, 높은 실패율은 실제 발생 빈도의 추정치가 아니라 통제된 최악의 시나리오입니다 |
| [arXiv: When Agents Coordinate, Measuring Coordination in Multi-Agent AI Coding](https://arxiv.org/abs/2608.16801) (관찰 벤치마크, 멀티 에이전트 코딩 실행 1,902건) · 📅 8/17/26 | 메시지가 많은 작업에서 공유 파일 기반 조정은 에이전트 8개 기준, 반복적인 일대일 메시징 대비 출력 토큰을 약 **42%** 줄였습니다<br>참고: 특정 에이전트를 "조정자(coordinator)"로 지정해도 소통 허브가 생기지 않았고 성공률 개선도 안정적으로 나타나지 않았습니다 |
| [Rabanser, Kapoor, Kirgis, Liu, Utpala, Narayanan: Towards a Science of AI Agent Reliability](https://arxiv.org/abs/2602.16666) (arXiv, ICML 2026 채택, 모델 15개, 벤치마크 2개) · 📅 6/2/26 | 단순 성공률 지표를 넘어선 **신뢰성 지표 12가지**(일관성, 강건성, 예측 가능성, 안전성)를 제안합니다<br>참고: 최근의 역량 향상이 신뢰성 개선으로는 미미하게만 이어졌으며, 프런티어 제공업체들이 비슷한 수준으로 몰려 있어 신뢰성 정체는 특정 벤더만의 문제가 아니라 업계 전반의 현상임을 시사합니다 |
| [arXiv: A systematic review of generative AI usage for IT project management](https://arxiv.org/abs/2604.21958) (PRISMA 체계적 문헌고찰, IT 프로젝트 관리 생성형 AI 연구) · 📅 4/23/26 | 연구 기반은 아직 **탐색적 수준**이며, 성숙한 에이전틱 워크플로보다는 프롬프트 엔지니어링에 의존하는 GPT 기반 도구가 대부분입니다<br>참고: 멀티 에이전트 조정 및 충돌 리스크를 데이터 품질 및 통합, 모델 설명 가능성과 함께 세 가지 미해결 과제 중 하나로 꼽으며, MCP 기반 LLM-to-Planka 미들웨어 같은 초기 툴링도 언급합니다 |
| [Stanford HAI: 2026 AI Index Report, Responsible AI chapter](https://hai.stanford.edu/ai-index/2026-ai-index-report/responsible-ai) · 📅 4/13/26 및 [Economy chapter](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_4_economy.pdf) · 📅 4/13/26 | 주요 모델 26개의 환각(hallucination) 비율은 한 벤치마크에서 **22%에서 94%까지** 분포합니다<br>깊은 추론이나 판단이 필요한 작업에서는 "일부 연구에서 AI 도구가 거의 도움이 되지 않거나 오히려 속도를 늦췄다"는 결과가 나왔으며, METR의 19% 속도 저하 결과를 인용합니다<br>참고: 22-25세의 가장 어린 소프트웨어 개발자의 미국 고용은 더 높은 연령대가 계속 증가한 것과 달리 2022년 이후 감소했습니다 |

⬅ [05 결과](05-real-world-results.md) · [목차로 돌아가기](README.md) · [07 기업 사례](07-how-tech-companies-use-ai.md) ➡
