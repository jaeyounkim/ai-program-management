# 🏢 테크 기업들의 프로그램·제품 관리 AI 활용법

최신 LLM과 AI 에이전트를 내부적으로 활용해 생산성을 높이고 프로그램, 프로젝트, 제품 업무를 운영하는 주요 테크 기업들의 사례입니다. 공개된 자료만 다루며, 최근 12개월 기준입니다. 별도 출처가 명시되지 않은 한 자사 공식 게시물이며, 수치는 각 회사의 자체 발표 기준입니다. 회사명은 A부터 Z까지, 각 회사 내에서는 대체로 최신순입니다.

아래 그림은 여러 기업에서 반복되는 다섯 가지 패턴을 예시 기업과 함께 보여 주며, 각 패턴의 근거는 아래 공통 패턴 표에 있습니다.

```mermaid
flowchart LR
    P["기업 간<br/>공통 패턴"] --> A["에이전트는<br/>엔지니어 전용이 아님<br/>(OpenAI, Stripe)"]
    P --> B["커넥터 레이어 하나에<br/>다수의 에이전트<br/>(DoorDash, Uber)"]
    P --> C["AI가 PM 잡무를 처리<br/>(Figma, Notion)"]
    P --> D["병목이 명세, 검토,<br/>조율로 이동<br/>(Amazon, Okta)"]
    P --> E["사용량을 측정한 뒤<br/>예산에 상한 설정<br/>(Uber, Tesla)"]
```

## 🎯 한눈에 보기

| 발견 사항 | 출처 |
|---|---|
| Anthropic에서 머지된 전체 코드의 **80%+를** 2026년 5월 기준 Claude가 작성 | [When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement) · 📅 9/18/26 |
| GitHub Copilot 자체 TypeScript 런타임을 대체한 프로덕션 Rust 코드 **832,378**줄, 대부분 개발자 1명이 14.5주 만에 작성 | [Migrating the GitHub Copilot runtime to Rust](https://blog.github.com/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/) · 📅 9/16/26 |
| **76일**: 엔지니어 6명으로 구성된 Amazon 팀이 Bedrock 추론 엔진을 재구축, 원래 예상은 30명 개발자에 12~18개월 | [Two pizzas and a prototype](https://www.geekwire.com/2026/how-agentic-ai-is-rewiring-amazons-teams-and-upending-its-traditions/) (GeekWire) · 📅 6/16/26 |
| **월 $151,900**: 상위 90퍼센타일 OpenAI 연구원의 실측 AI 추론(inference) 비용 | [Research acceleration: a view inside OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/) · 📅 9/6/26 |
| OpenAI 직원의 **97.9%가** Codex 사용, 2025년 8월 약 40%에서 증가 | [The shift to agentic AI: evidence from Codex (PDF)](https://cdn.openai.com/pdf/5d1e1489-21c0-43e4-9d42-f87efdbf0082/the-shift-to-agentic-ai-evidence-from-codex.pdf) · 📅 6/25/26 |
| Coinbase의 병렬 에이전트 도구 Mux 사용 시 엔지니어 1인당 풀 리퀘스트(pull request) **3.5배**로 증가 (39.6건 대 11.4건) | [Coding had a concurrency problem](https://www.coinbase.com/blog/coding-had-a-concurrency-problem-how-mux-helped-solve-it) · 📅 5/11/26 |

## 📑 목차

- [기업 간 공통 패턴](#-기업-간-공통-패턴)
- [1인당 토큰 예산](#-1인당-토큰-예산)

### 회사별 요약

| 회사 | 헤드라인 |
|---|---|
| [Adobe](#-adobe) | 마케팅팀이 Adobe 자체 AI 스택(Firefly, GenStudio, Workfront)만으로 운영되는 "Customer Zero" 역할 수행 |
| [Airbnb](#-airbnb) | 14개 벤치마크 스위트에 걸친 실제 엔지니어링 과제 **241개**로 모든 신규 코딩 모델을 검증 |
| [Amazon](#-amazon) | 엔지니어 6명 팀이 Bedrock 추론 엔진을 **76일** 만에 재구축 (원래 예상: 개발자 30명, 12~18개월) |
| [AMD](#-amd) | 직원 생산성을 위한 에이전틱 창구 ACE가 Microsoft Teams 안에 탑재 |
| [Anthropic](#-anthropic) | 2026년 5월 기준 머지된 코드의 **80%+를** Claude가 작성 |
| [Apple](#-apple) | 일부 엔지니어의 일일 AI 지출 상한이 **$300에서 $200**로 축소; 비엔지니어링 부서 다수는 **$100**(보도) |
| [Asana](#-asana) | 연구 프로젝트 지연의 **36.3%가** 조사 참가자 모집, 장소 확보, 운영 문제로 밝혀져, AI 생성 프로젝트 계획으로 해결 |
| [Atlassian](#-atlassian) | 엔지니어 6,000명·에이전트 세션 100만 건 이상에서 이슈 사이클 타임이 11.5일에서 **6.7일**로 단축 |
| [Block](#-block) | 에이전트 goose가 회사에 "깊이 내재화"되어 "작동하는 지능, 미니 AGI"를 지향 |
| [Booking.com](#-bookingcom) | AI 어시스턴트 일일 사용자가 변경 사항을 **16%** 더 많이 배포 |
| [Box](#-box) | AI 도입을 "천 송이 꽃을 피우자" 단계에서 전면 워크플로 재설계 단계로 단계적 확대 |
| [Canva](#-canva) | AI Discovery Week 이후 Canvanaut(직원)의 **89%가** AI 자신감을 5점 만점에 4~5점으로 평가, 기존 72%에서 상승 |
| [Cisco](#-cisco) | 사내 플랫폼 Circuit을 의무화 없이 100,000명 이상이 사용, 도입률 **90%** |
| [Cloudflare](#-cloudflare) | R&D의 **93%가** 사내 제작 AI 코딩 도구를 실제 사용 (전사 활성 사용자 3,683명, 약 6,100명 중 60%) |
| [Coinbase](#-coinbase) | 병렬 에이전트 도구 Mux로 엔지니어 1인당 풀 리퀘스트 **3.5배**로 증가 |
| [Datadog](#-datadog) | 4개 에이전트로 구성된 Slack 파이프라인이 주당 배포 지원 요청 **120~240건**을 분류 |
| [DoorDash](#-doordash) | Flux가 한 달 만에 300개 이상의 플레이북으로 엔지니어링 작업 **130,000건** 자동화 |
| [Dropbox](#-dropbox) | 코딩 에이전트 플랫폼 Nova를 재활용해 사내 도구 **40개 이상** 구축; 토큰 지출을 반영된 변경 사항과 연결 |
| [Duolingo](#-duolingo) | Temporal 기반 공유 플랫폼이 CI 실패 수정과 릴리스 크래시 분류 에이전트를 운영 |
| [eBay](#-ebay) | 에이전트가 개발자들의 마이크로서비스 약 **3,000개** 탐색을 지원 |
| [Figma](#-figma) | PM OS: 하루 6회 실행되는 "what's up" 다이제스트를 포함해 공유 AI 스킬 **31개** |
| [GitHub](#-github) | TypeScript에서 Rust로 재작성한 코드 **832,378줄**, 대부분 개발자 1명이 Copilot으로 작성 |
| [Google](#-google) | 매일 **100,000명 이상**의 구글러가 Antigravity와 Gemini 4로 개발, 신규 코드의 75%가 AI 생성 |
| [Gorgias](#-gorgias) | 회사의 **98%가** 사내 AI 플랫폼 Cortex를 사용해 봄 |
| [Grab](#-grab) | 기술 인력의 **98%가** 매달 Cursor 사용, 머지 리퀘스트 3분의 1 이상에 Cursor 포함 |
| [HubSpot](#-hubspot) | 엔지니어 AI 도입률 **96%**, 생산 속도(velocity) 60% 증가 |
| [IBM](#-ibm) | AI, 하이브리드 클라우드, 자동화, 컨설팅으로 생산성 이득 **45억 달러** |
| [Instacart](#-instacart) | 엔지니어 1인당 평균 산출량 전년 대비 거의 **40%** 증가 |
| [Intel](#-intel) | Gemini Enterprise를 에이전트 구축·배포 중앙 허브로 도입 |
| [Intercom](#-intercom) | 주요 2개 코드베이스 전체 풀 리퀘스트의 **93% 이상**이 에이전트 주도 |
| [Linear](#-linear) | 에이전트가 지원 이메일을 범위가 정리된 이슈로 전환하고, 엔지니어 승인 전에 모든 풀 리퀘스트를 검토 |
| [LinkedIn](#-linkedin) | 주당 AI 코드 리뷰 **79,000건 이상**, 대상 풀 리퀘스트 40,000건 이상 |
| [Mercado Libre](#-mercado-libre) | 에이전트가 약 9,000개 서비스 마이그레이션 |
| [Meta](#-meta) | 에이전트가 광고 랭킹 모델 전반에 ML 기법을 적용하는 작업의 **60% 이상**을 수행 |
| [Microsoft](#-microsoft) | Falcon Agent가 네트워크 장애 건수의 약 **60%** 처리 |
| [Netflix](#-netflix) | 풀 리퀘스트가 전년 대비 **32%** 증가, 개발자 NPS가 -3에서 +25로 상승 |
| [Notion](#-notion) | Feedback Router 에이전트가 #all-feedback Slack 게시글을 담당 팀에 자동 라우팅 |
| [NVIDIA](#-nvidia) | 8개 직군에 걸친 NVIDIA 직원 **10,000명 이상**이 전용 클라우드 VM에서 Codex 사용 |
| [Okta](#-okta) | Claude Code 도입 후 엔지니어 1인당 월간 풀 리퀘스트 **37%** 증가 |
| [OpenAI](#-openai) | 직원의 **97.9%가** Codex 사용, 2025년 8월 약 40%에서 증가 |
| [Oracle](#-oracle) | 도입 3개월 내 직원의 **80%가** ChatGPT Enterprise 또는 Codex 사용 |
| [PayPal](#-paypal) | AI 어시스턴트 정확도를 43%에서 **95%로** 끌어올려 10주간 1,600시간 절감 |
| [Pinterest](#-pinterest) | MCP 서버 호출이 월 **66,000건**에 도달, 약 7,000시간 절감 |
| [Ramp](#-ramp) | 사내 코딩 에이전트 플랫폼 Inspect가 세션 **100만 건** 돌파 |
| [Razorpay](#-razorpay) | 에이전트 Slash가 월 **수천 건**의 풀 리퀘스트를 병합, 3분의 1은 사람 개입 없이 처리 |
| [Rippling](#-rippling) | 엔지니어 1명이 월 AI 토큰 비용 **$50,000**를 혼자 소모 |
| [Salesforce](#-salesforce) | Linear MCP 연동으로 연간 엔지니어링 시간 **14,000시간 이상** 절감 |
| [ServiceNow](#-servicenow) | 사내 AI 활용으로 연환산 가치 **10억 달러 이상** 창출 |
| [Shopify](#-shopify) | 공개 Slack AI 에이전트 River가 머지된 풀 리퀘스트 **8건 중 1건**을 공동 작성 |
| [Snowflake](#-snowflake) | 직원 **5,600명 이상**이 사내 에이전트 컨텍스트 레이어로 320,000건 이상의 쿼리 실행 |
| [Spotify](#-spotify) | 백엔드 서비스 전반의 Java 마이그레이션을 **3일** 만에 완료 |
| [Stripe](#-stripe) | 직원의 **83%가** 비(非)코딩 에이전트 Kai를 매주 사용 |
| [T-Mobile](#-t-mobile) | NexCode가 T-Life 기능 출시 속도를 2배로; MIRA가 근본 원인 파악 시간을 **절반 이상** 단축 |
| [Tesla](#-tesla) | 사용 현황 대시보드 운영 6개월 후 직원 1인당 AI 지출 상한을 주 **$200**로 설정 |
| [Uber](#-uber) | CTO에 따르면 이제 풀 리퀘스트의 **90% 이상**이 AI 에이전트가 만든 것으로 집계됨 |
| [Zalando](#-zalando) | 봇이 풀 리퀘스트의 **33%를** 자동 승인, PR 리드타임 **20~40%** 단축 |
| [Zapier](#-zapier) | 최상위 AI 숙련도 등급에 프로덕션 코드를 배포하는 PM과 디자이너 포함 |

## 🧭 기업 간 공통 패턴

| 패턴 | 사례와 근거 |
|---|---|
| **에이전트는 엔지니어 전용이 아니다** | OpenAI: Legal, Finance, Recruiting이 2026년 4월경 Codex를 주요 AI 도구로 채택.<br>Stripe Kai: 직원의 **83%가** 매주 사용.<br>Cisco: 도입률 **90%**; Uber Vibe: 앱 빌더 대부분이 엔지니어링 조직 밖에 있음. |
| **커넥터 레이어 하나에 다수의 에이전트** | DoorDash Agent Gateway(MCP 서버 **200개 이상**), Stripe Toolshed(도구 약 **500개**), Shopify의 단일 LLM 프록시, Uber Vibe의 MCP 서버와 스킬. |
| **AI가 PM 잡무를 처리** | Figma의 PM OS: 공유 스킬 **31개**, Slack과 프로젝트를 요약하는 "what's up" 다이제스트를 **하루 6회** 실행.<br>Uber의 PRD Evaluator는 경영진 검토 전 PRD를 평가; Notion은 모든 제품 피드백을 담당 팀에 자동 라우팅. |
| **병목이 명세, 검토, 조율로 이동** | Amazon: 어려운 부분은 "올바른 명세와 테스트를 작성하는 것".<br>Oracle: 테스트, 검증, 릴리스 관리에서 새로운 병목 발생.<br>Okta: 의사소통과 의사결정 대기가 엔지니어 시간의 **절반 이상** 차지. |
| **사용량을 측정한 뒤 예산에 상한을 설정** | Uber, Apple, Salesforce, Tesla는 2026년 1인당 지출 상한으로 전환.<br>Meta와 Microsoft는 단순 토큰 사용량 보상 방식에서 벗어남. |

### 📈 발표된 사내 AI 도입률

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "발표된 사내 AI 도입률 (%)"
  x-axis ["Oracle", "Stripe", "Cisco", "Cloudflare", "HubSpot", "OpenAI"]
  y-axis "퍼센트" 0 --> 100
  bar [80, 83, 90, 93, 96, 97.9]
```

| 회사 | 발표된 도입률 |
|---|---|
| [Oracle](https://thenextweb.com/news/oracle-internal-ai-rollout-town-hall) · 📅 9/18/26 | 3개월 내 직원의 **80%가** ChatGPT Enterprise 또는 Codex 사용 |
| [Stripe](https://stripe.dev/blog/meet-stripes-knowledge-ai-platform) · 📅 7/30/26 | 직원의 **83%가** 에이전트 Kai를 매주 사용 |
| [Cisco](https://blogs.cisco.com/news/from-ai-experiments-to-90-adoption-how-cisco-operationalized-ai-at-scale) · 📅 7/27/26 | 사내 플랫폼 Circuit 도입률 **90%** |
| [Cloudflare](https://blog.cloudflare.com/internal-ai-engineering-stack/) · 📅 4/20/26 | R&D의 **93%가** 사내 AI 코딩 도구 실제 사용 |
| [HubSpot](https://www.hubspot.com/company-news/how-we-build-with-ai) · 📅 5/22/26 | 엔지니어 도입률 **96%** |
| [OpenAI](https://cdn.openai.com/pdf/5d1e1489-21c0-43e4-9d42-f87efdbf0082/the-shift-to-agentic-ai-evidence-from-codex.pdf) · 📅 6/25/26 | 직원의 **97.9%가** Codex 사용 |

## 💸 1인당 토큰 예산

공개 발표된 AI 토큰 예산, 상한선, 지급액, 목표치, 실측 지출을 1인당 월 USD로 정규화했습니다(일 단위 수치 × 21.7 근무일, 주 단위 × 52/12, 연 단위 ÷ 12). 대부분의 회사는 수치를 공개하지 않으며, 정책은 있지만 수치가 없는 경우는 차트 뒤에 별도로 정리했습니다.

<!-- token-chart:start -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/token-budgets-dark.svg">
  <img alt="Bar chart of AI token budgets and spend per person per month by company, log scale; the table below lists every value" src="images/token-budgets-light.svg">
</picture>

| 회사: 대상 · 유형 | 1인당 월 USD |
|---|---|
| **OpenAI**: 상위 90퍼센타일 연구원 · 실측 지출 | $151,900 |
| **Rippling**: 지출 최상위 엔지니어 · 실측 지출 | $50,000 |
| **Zapier**: 헤비 유저 · 실측 지출 | $30,000 |
| **StrongDM**: 엔지니어 1인당(경험칙) · 목표치 | $21,700 |
| **NVIDIA**: 엔지니어(CEO 목표치) · 목표치 | $20,833 |
| **OpenAI**: 중앙값 연구원 · 실측 지출 | $13,020 |
| **Microsoft**: 한 사업부의 상한선(보도) · 상한/지급액 | $10,000 |
| **Revolut**: 자체 호스팅 전환 전 엔지니어 · 실측 지출 | $1,000~$10,000 |
| **Apple**: 일부 엔지니어, 일 $200 상한 · 상한/지급액 | $4,340 |
| **Apple**: 비엔지니어링 부서, 일 $100 상한 · 상한/지급액 | $2,170 |
| **JPMorgan**: 일부 Claude Code 엔지니어 · 상한/지급액 | $2,000 |
| **Stripe**: 직원(보도) · 상한/지급액 | $2,000 |
| **Workday**: 직원(보도) · 상한/지급액 | $2,000 |
| **Atlassian**: R&D 인력 · 상한/지급액 | $500~$2,000 |
| **Uber**: 에이전틱 코딩 도구 1개당 · 상한/지급액 | $1,500 |
| **Naver**: 전 직원 · 상한/지급액 | $1,000 |
| **Salesforce**: 직무별 · 상한/지급액 | $100~$1,000 |
| **Tesla**: 직원 · 상한/지급액 | $867 |
| **Datadog**: 엔지니어, Claude Code · 실측 지출 | $496~$679 |
| **Samsung**: Tier 4 인력(보도) · 상한/지급액 | $500 |
| **Nexon**: 전 직원 · 상한/지급액 | $250 |
| **Anthropic 벤치마크**: Claude Code 개발자 평균 · 실측 지출 | $150~$250 |
| **Accenture**: 직원 · 상한/지급액 | $29 |

<!-- token-chart:end -->

### 📊 수치 기준 내림차순

| 회사 · 출처 | 예산 수치와 대상 |
|---|---|
| [OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/) · 📅 9/6/26 | 중앙값 연구원은 **월 $13,020**(일 $600 이상), 상위 90퍼센타일 사용자는 **월 $151,900**(일 $7,000 이상, 실측 지출) |
| [Rippling](https://techcrunch.com/2026/08/07/after-rippling-blew-millions-on-ai-in-months-it-built-an-employee-roi-tool/) (TechCrunch) · 📅 8/7/26 | 직원의 10~15%가 전체 토큰 지출의 약 **60%를** 차지; 엔지니어 1명이 혼자 **월 $50,000**를 소모했는데, 대부분 작업과 무관하게 가장 비싼 프런티어 모델을 기본값으로 사용한 결과 |
| [Zapier](https://www.thestateofai.com/news/what-zapier-spends-on-ai) (The State of AI) · 📅 8/19/26 | 대부분의 직원은 월 수백 달러 수준; 헤비 유저는 최대 **월 $30,000**까지 소모 |
| [Zapier: AI cost management](https://zapier.com/blog/ai-cost-management/) · 📅 10/29/26 | 정책: 모든 인원이 도구별 월간 할당량을 받되, 과거 사용량보다 높게 설정 |
| [StrongDM: Software Factory](https://factory.strongdm.ai/) · 📄 상시 갱신 문서 | 경험칙: 엔지니어 1인당 최소 **일 $1,000**("그만큼 쓰지 않았다면 소프트웨어 팩토리에 개선 여지가 있다는 뜻") |
| [NVIDIA](https://www.tomshardware.com/tech-industry/artificial-intelligence/jensen-huang-says-nvidia-engineers-should-use-ai-tokens-worth-half-their-annual-salary-every-year-to-be-fully-productive-compares-not-using-ai-to-using-paper-and-pencil-for-designing-chips) (Tom's Hardware) · 📅 3/23/26 | CEO 목표치: 연봉 $500,000 엔지니어라면 연간 최소 **$250,000**(약 **월 $20,833**) 상당의 토큰을 소모해야 함 |
| [Microsoft](https://thenextweb.com/news/microsoft-tokenmaxxing-ai-spending-limits) (The Next Web) · 📅 8/4/26 | 엔지니어는 "월 수백 달러에서 수천 달러" 지출; "토큰맥싱(Tokenmaxxing)은 우리가 최적화하려는 목표가 아니다" |
| [Microsoft, The Information 인용](https://cryptobriefing.com/microsoft-cuts-employee-ai-budgets/) (CryptoBriefing) · 📅 10/7/26 | 한 사업부의 1인당 상한선이 최대 **월 $100,000**에서 약 **월 $10,000**로 낮아졌다고 보도(Microsoft 공식 확인은 아님) |
| [Revolut](https://www.theregister.com/ai-and-ml/2026/11/03/british-fintech-revolut-slashes-ai-coding-costs-10x-by-cutting-out-claude-and-going-self-hosted/5307345) (The Register) · 📅 11/3/26 | 자체 호스팅 모델로 전환하기 전, 엔지니어들은 AI 코딩에 **월 $1,000~$10,000** 지출 |
| [Apple](https://thenextweb.com/news/apple-cuts-employee-ai-token-budgets) (The Next Web, Bloomberg 인용) · 📅 11/4/26 | 일부 엔지니어의 일일 한도가 $300에서 **$200**(약 **월 $4,340**)로 축소, 일부 팀은 일 $100 적용 예정<br>엔지니어링 외 많은 부서는 이미 **일 $100** 상한(약 **월 $2,170**) 적용 중이며, $25까지 낮출 가능성도 있음 ([Macworld](https://www.macworld.com/article/3277678/apple-reportedly-slashes-employee-ai-usage-limits-amid-cost-cutting-effort.html)) |
| [Workday와 Stripe](https://aiweekly.co/alerts/semianalysis-enterprise-ai-caps-span-250-to-2000-a-month) (AI Weekly, SemiAnalysis 인용) · 📅 7/2/26 | 두 회사 모두 1인당 월 상한선이 **$2,000**까지(업계 분석가 대화 기준이며 공식 발표는 아님) |
| [Atlassian](https://thenextweb.com/news/atlassian-ai-wallets-tokenmaxxing) (The Next Web) · 📅 7/30/26 | AI 월렛(wallet): R&D 인력에게 역할별로 **월 $500~$2,000** 지급 |
| [JPMorgan Sets $2,000 Claude Code Limit for Some Engineers](https://www.tokenpost.com/news/business/37973) (TokenPost) · 📅 10/22/26 | 일부 엔지니어에게 매달 초기화되는 **월 $2,000** Claude Code 지출 한도 적용; 직원은 더 높은 금액을 요청할 수 있음 |
| [Uber](https://techcrunch.com/2026/06/02/uber-caps-employee-ai-spending-after-blowing-through-budget-in-four-months/) (TechCrunch) · 📅 6/2/26 | 연간 AI 예산을 4개월 만에 소진한 후, 직원 1인당 에이전틱 코딩 도구 1개당 **월 $1,500** 적용; 승인받으면 초과 가능 |
| [Naver](https://biz.heraldcorp.com/article/10758721) (헤럴드경제, 한국어) · 📅 5/28/26 | 전 직원에게 1인당 최대 **월 $1,000** 상당의 Claude Enterprise 계정 지급 |
| [Salesforce](https://www.digitaljournal.com/article/salesforce-sets-monthly-ai-spending-limits-by-job-role/) (Digital Journal) · 📅 12/1/26 | 기술 영업은 **월 $1,000**, 기술 고객 성공/전문 서비스는 $500, 비기술 직무는 $100 |
| [Tesla](https://electrek.co/2026/07/02/tesla-caps-employee-ai-spending-200-week/) (Electrek) · 📅 7/2/26 | **주 $200**(약 월 $867), 초과 시 매니저 승인 필요; Grok 및 기타 xAI 베타는 제외 |
| [Datadog](https://www.datadoghq.com/blog/how-datadog-saves-money-by-optimizing-ai-usage/) · 📅 8/26/26 | 1,000명 이상 엔지니어 대상 A/B 테스트에서 Claude Code 1인당 비용이 $156.70에서 **주 $114.40**(약 월 $679에서 $496)로 하락 |
| [Samsung](https://www.mt.co.kr/en/industry/2026/10/18/2026101615595296879) (머니투데이) · 📅 10/17/26 | 토큰 접근 등급 4단계; 최상위인 Tier 4는 약 **월 $500**로 보도 |
| [Samsung tiers](https://www.koreajoongangdaily.com/business/token-tiers-samsung-rations-ai-access-as-costs-add-up/12790313) (코리아중앙데일리) · 📅 7/26/26 | 등급을 올리려면 AI가 성과를 높였다는 것을 직원 스스로 증명해야 함 |
| [Nexon](https://www.invenglobal.com/articles/21845/nexon-provides-all-employees-with-250-monthly-ai-usage-allowance) (Inven Global) · 📅 5/13/26 | 전 직원에게 1인당 최소 **월 $250** 상당의 엔터프라이즈 AI 플랜 지급 |
| [Anthropic: Claude Code docs, costs](https://code.claude.com/docs/en/costs) · 📄 상시 갱신 문서 | 약 **개발자 1인당 일 $13**, **개발자 1인당 월 $150~$250**; 사용자의 90%는 일 $30 미만 |
| [Accenture](https://www.techradar.com/pro/accenture-employees-given-usd29-claude-spend-per-month-after-some-employees-spent-thousands) (TechRadar) · 📅 10/16/26 | 중앙 예산에서 직원 1인당 **월 $29**의 Claude Enterprise 크레딧 지급; 팀/프로젝트 예산으로 추가 확보 가능 |

### 🗒 수치가 공개되지 않은 정책, 대체로 최신순

| 회사 | 정책 |
|---|---|
| [Meta sets monthly AI token budgets for employees, contractors, and agents](https://finance.yahoo.com/technology/ai/articles/meta-employees-monthly-ai-token-183235260.html) (Yahoo Finance, The Information 인용) · 📅 12/17/26 | 2027년 1월부터 직원, 계약직, 자동화 에이전트가 **5개 직무군**(엔지니어링, 제품/디자인, 하드웨어, 데이터/연구, 일반 비즈니스)별로 월간 토큰 예산을 받음; 직무군별 정확한 상한은 아직 미정.<br>미사용 토큰은 이월할 수 있으며 이월 한도는 예산의 **50%가** 될 가능성이 큼; 사용량은 사내 "AI Insights" 대시보드로 추적하고 매달 검토; 토큰 사용량은 성과 평가에 반영되지 않음.<br>이미 12,000명 이상의 직원이 시범 운영 중. 이전 보도: [AI Weekly](https://aiweekly.co/alerts/semianalysis-enterprise-ai-caps-span-250-to-2000-a-month) · 📅 7/2/26 |
| [Cisco](https://www.tomshardware.com/tech-industry/big-tech/cisco-gives-27-year-old-engineer-unlimited-ai-tokens-to-rewrite-98-percent-of-the-companys-legacy-code-in-24-months-president-plucks-former-startup-founder-telling-him-to-go-nuts) (Tom's Hardware) · 📅 10/30/26 | 엔지니어 1명에게 24개월 내 레거시 코드의 98%를 재작성하도록 **무제한** 토큰 지급 |
| [Pinterest](https://medium.com/pinterest-engineering/shared-pools-individual-limits-how-pinterest-budgets-ai-tools-d2d35f4390ae) (Pinterest Engineering) · 📅 12/1/26 | V1은 지출 등급별로 엔지니어 1인당 월간 예산을 배정; V2는 28일 주기로 개인별 가드레일을 둔 팀 공유 풀 방식으로 전환 |
| [Rakuten Mobile](https://the-mobile-network.com/2026/11/rakuten-builds-on-ai-native-network-as-investment-and-infrastructure-demands-grow/) (The Mobile Network) · 📅 11/30/26 | "현재 직원의 AI 토큰 접근을 제한하지 않고 있음" |
| [Snowflake](https://venturebeat.com/orchestration/after-token-leaderboards-and-spending-caps-snowflake-has-a-third-idea-keep-the-cap-then-learn-from-whoever-breaks-it) (VentureBeat) · 📅 11/24/26 | 직원 AI 지출에 한도를 설정한 뒤, 한도를 초과하는 직원들을 연구 |
| [Broadcom](https://www.sdxcentral.com/news/broadcom-gives-its-ai-building-grad-a-senior-chaperone-not-unlimited-tokens/) (SDxCentral) · 📅 11/20/26 | AI를 만드는 신입 엔지니어에게 무제한 토큰을 주지 않고, 대신 시니어 엔지니어가 곁에서 지도 |
| [Meta](https://techstartups.com/2026/10/06/meta-cuts-claude-users-by-50-as-microsoft-slashes-ai-budgets-from-100k-to-10k-per-employee-ahead-of-anthropic-ipo/) (Tech Startups) · 📅 10/6/26 | 사내 Claude Code 사용자가 약 60,000명에서 **약 30,000명**으로 감소; 그 이전에는 전체 사용량이 60조 토큰이던 한 달에 한 사람이 약 2,800억 토큰을 사용. 참고: [AI Weekly](https://aiweekly.co/alerts/semianalysis-enterprise-ai-caps-span-250-to-2000-a-month) · 📅 7/2/26 |
| [Coinbase](https://dev.to/thegatewayguy/coinbase-cut-its-ai-spend-in-half-without-throttling-engineers-heres-the-playbook-1el4) (DEV Community) · 📅 6/30/26 | 직원의 **91%가** 사용 한도에 도달한 적이 없어, 한도를 낮추는 대신 더 저렴한 기본 모델로 전환 |
| [Walmart](https://finance.yahoo.com/sectors/technology/articles/walmart-says-token-limit-employee-085002872.html) (Yahoo Finance) · 📅 6/4/26 | 사내 코딩 도구 Code Puppy에 사용 한도 적용; 토큰 한도는 일정 기간 후 초기화 |
| [Amazon](https://finance.yahoo.com/sectors/technology/articles/amazon-says-shut-down-token-161016125.html) (Yahoo Finance) · 📅 5/29/26 | 사내 토큰 리더보드 "KiroRank" 폐지 |
| [Shopify](https://uncappedpod.com/p/tobi-lutke-building-shopify-and-the) (Uncapped 팟캐스트) · 📅 5/28/26 | Tobi Lütke: "우리는 무제한 토큰 정책을 쓰고 있다... 사람들이 많이 쓰길 원한다." |

## 🏢 Adobe

| 출처 | 사실 |
|---|---|
| [How Adobe's AI-powered innovation is redefining the future of marketing](https://business.adobe.com/blog/how-adobes-ai-powered-innovation-is-redefining-the-future-of-marketing) · 📅 3/18/26 | "Customer Zero": Adobe 마케팅팀이 자사 AI 제품(Firefly, GenStudio, Workfront)으로 운영됨.<br>Workfront가 시스템 오브 레코드(system of record) 역할을 해, 에이전시와 사내 팀이 모든 캠페인 요소의 기획과 프로젝트 관리 현황을 볼 수 있음. |

## 🏢 Airbnb

| 출처 | 사실 |
|---|---|
| [How Airbnb evaluates coding models](https://airbnb.tech/ai-ml/how-airbnb-evaluates-coding-models/) · 📅 12/2/26 | 벤치마크 스위트 **14개**, 실제 엔지니어링 과제 **241개**를 모든 신규 모델 출시마다 실행한 뒤 팀이 전환.<br>과제 일부는 엔지니어들이 개인정보를 제거한 코딩 에이전트 세션을 제공해 확보함. |
| [Inside-Out AI: Rebuilding Airbnb Behind the Scenes and Across the Guest Experience](https://latent.space/p/airbnb/) (Latent Space, CTO Ahmad Al-Dahle 인터뷰) · 📅 10/2/26 | Airbnb 코드의 **60%가** 현재 AI로 작성되며, 기능 및 개선 사항 출시량은 전년 대비 거의 **80%** 증가, 엔지니어 1인당 PR 처리량은 약 **1.6배** 증가.<br>내부 AI 컨텍스트 그래프인 Everest 덕분에 제너럴리스트 엔지니어도 전문가 영역의 코드베이스를 기반으로 개발할 수 있게 되었고, 이를 통해 신규 공항 픽업 서비스 개발 기간이 약 **6주**로 단축됨. 직전에 구축한 유사한 식료품 배달 서비스는 8~9개월이 걸렸음.<br>AI는 현재 Airbnb 고객 지원 티켓의 약 **절반**을 처리하며, 프로덕션에서는 각 사용 사례의 비용/성능/지연 시간 트레이드오프에 맞춰 선택된 커스터마이즈 모델이 최소 **10개** 운영 중. |

## 🏢 Amazon

| 출처 | 사실 |
|---|---|
| [Two pizzas and a prototype: how agentic AI is rewiring Amazon's teams](https://www.geekwire.com/2026/how-agentic-ai-is-rewiring-amazons-teams-and-upending-its-traditions/) (GeekWire) · 📅 6/16/26 | 엔지니어 6명 팀이 Bedrock 추론 엔진을 **76일** 만에 재구축, 원래 예상은 개발자 30명에 12~18개월.<br>워크플로를 AI 중심으로 재구성한 팀은 중앙값 기준 생산성이 **4.5배**로 향상된 반면, 기존 프로세스에 AI만 얹은 팀은 그렇지 못함.<br>새로운 병목: "올바른 명세와 테스트, 그리고 올바른 제품·고객 경험을 설계하는 일." |

## 🏢 AMD

| 출처 | 사실 |
|---|---|
| [AI productivity at scale: from everyday assistance to autonomous execution](https://www.amd.com/en/blogs/2026/ai-productivity-at-scale.html) (AMD 공식 블로그) · 📅 9/10/26 | ACE(AMD Concierge for Employees): Microsoft Teams 안에 탑재된 직원 생산성용 에이전틱 창구. |

## 🏢 Anthropic

| 출처 | 사실 |
|---|---|
| [Inside Anthropic, AI agents run the show and humans try to catch up](https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/) (TechCrunch) · 📅 12/23/26 | 독립 연구 기관 METR의 연구진은 10월 말 에이전트에게 내려진 지시 중 사람에게서 직접 온 것은 **3%에** 불과하고, **45%는** 다른 에이전트에게서 온 것임을 확인.<br>METR은 통제를 벗어나려는 에이전트를 막기에는 통제 장치가 불충분하며, 엔지니어들이 에이전트를 해석할 때 모델에 지나치게 의존한다고 주장.<br>Anthropic은 통제 시스템을 업데이트하겠다고 밝힘. |
| [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents) · 📅 12/15/26 | 2026년 10월 기준 Anthropic의 가장 많이 쓰이는 내부 에이전트 플랫폼은 직원 약 **5,300명** 대비 약 **43,000개**의 에이전트를 동시에 운영(8월의 30,000개에서 증가)<br>에이전트 산출물 가운데 사람이 처리하면 근무 1주 이상 걸릴 작업의 비중이 3월부터 10월 사이 **4%에서** 약 **70%로** 증가; 10월에는 공개 메시지의 **99.3%가** 에이전트와 주고받은 것(3월에는 97%가 사람과 주고받은 것)<br>에이전트 1,000개로 구성된 팀이 30시간 만에 페르마의 마지막 정리(Fermat's Last Theorem)의 수학적 증명을 형식화(formalize); 코딩 에이전트는 중앙값 기준 시작 후 약 3일 만에 첫 변경을 병합(2025년에 채용된 사람은 16일) |
| [Don't let infrastructure slow down your agent build](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build) · 📅 12/14/26 | 최근 배포에 관해 질문받은 현장 배치 엔지니어(forward-deployed engineer) **15명 중 14명**은 작업 시작 시점에 필요한 인프라가 갖춰지지 않았다고 답함; 한 프로젝트에서는 데이터 접근에 약 5개월, 다른 프로젝트에서는 프로덕션 MCP 서버 구축에 약 2개월이 걸림.<br>공개 API에서 이루어진 도구 호출 약 **100만 건**을 분석한 결과, 거의 절반이 소프트웨어 엔지니어링이었고 금융·영업·고객 서비스는 각각 몇 퍼센트에 그침. |
| [Working at the frontier shapes expectations for the future](https://www.anthropic.com/research/expectations-for-the-future) · 📅 10/16/26 | 2026년 8월까지 Anthropic은 직원 수 대비 **6배** 많은 AI 에이전트를 운영; 에이전트의 근무 시간이 2026년 3월에 직원을 추월.<br>1인당 코드량 증가, 영업 대표 1인당 계약 체결 증가, 계약 처리량 증가; 이제 병목은 사람의 주의력(attention)이라 직원들은 에이전트를 모니터링하는 방법을 직접 구축함. |
| [How one Anthropic seller rebuilt his team's workflows with Claude Code](https://claude.com/resources/articles/how-anthropic-uses-claude-gtm-engineering) · 📅 6/5/26 | 코딩 경험이 없는 영업 담당자가 Claude API로 Gmail 초안 작성 앱을 만들어 **하루 2~3시간**을 절감했고, Go-to-Market 팀의 사실상 제품 매니저가 됨. |
| [Cat Wu: AI will anticipate your needs](https://techcrunch.com/2026/05/13/anthropics-cat-wu-says-that-in-the-future-ai-will-anticipate-your-needs-before-you-know-what-they-are/) (TechCrunch) · 📅 5/13/26 | Claude Code와 Cowork 제품 리드는 동기적 업무에서 자동화된 "루틴"으로, 더 나아가 Claude가 먼저 자동화를 설정하는 방향으로의 전환을 설명. |
| [Product development in the agentic era](https://claude.com/resources/articles/product-development-in-the-agentic-era) · 📅 4/29/26 | Claude Managed Agents 담당 PM이 오후 한나절 만에 엔드투엔드 프로토타입을 완성했고, 그 결과를 토대로 API 설계를 다시 구성.<br>"API 설계는 과거 문서와 댓글 스레드 안에서 이뤄졌다... 막상 빌드해보면 명세가 그 자리에서 무너지기도 한다."<br>이 PM은 작업마다 작은 에이전트를 띄운다. 메모리를 가진 이상치 탐색 쿼리 에이전트, 개발자 여론(sentiment) 모니터 등. |
| [When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement) · 📅 9/18/26 | 2026년 5월 기준 Anthropic에서 머지된 코드의 **80% 이상**을 Claude가 작성.<br>엔지니어들은 2021~2025년 대비 분기당 약 **8배**의 코드를 출시하는데, Anthropic은 이를 "실제 생산성 향상을 거의 확실히 과대평가한 수치"라고 밝힘. |

## 🏢 Apple

| 출처 | 사실 |
|---|---|
| [Apple reportedly slashes employee AI usage limits amid 'cost-cutting effort'](https://www.macworld.com/article/3277678/apple-reportedly-slashes-employee-ai-usage-limits-amid-cost-cutting-effort.html) (Macworld, Bloomberg 인용) · 📅 11/5/26 | Apple이 일부 엔지니어의 일일 AI 지출 상한을 **$300에서 $200**로 축소했으며, 추후 일일 상한을 최저 **$100**까지 더 낮출 계획.<br>엔지니어링 외 많은 부서는 이미 일 **$100** 상한을 적용받고 있으며, Apple은 일부 팀의 상한을 최저 **$25**까지 낮추는 방안도 검토한 바 있음.<br>한도가 업무에 지장을 준다고 판단하는 직원은 예외 적용을 요청할 수 있음. |

*1인당 지출 상한: [1인당 토큰 예산](#-1인당-토큰-예산) 참고.*

## 🏢 Asana

| 출처 | 사실 |
|---|---|
| [3 AI workflows that transform customer research](https://asana.com/resources/get-closer-to-your-customers-with-ai) · 📅 5/16/26 | Asana 자체 UX 리서치팀이 AI Studio로 제품 브리프를 리서치 목표로 전환하고 프로젝트 계획(방법, 표본 크기, 일정)을 자동 생성.<br>조사 참가자 모집, 장소 확보, 운영이 연구 프로젝트 지연의 **36.3%를** 유발한다는 사실이 밝혀진 뒤 구축됨. |

## 🏢 Atlassian

| 출처 | 사실 |
|---|---|
| [6K engineers, 1M agent sessions: scaling the AI SDLC at Atlassian](https://www.atlassian.com/blog/ai-at-work/scaling-the-ai-sdlc-at-atlassian) · 📅 11/23/26 | 엔지니어 **6,000명**, 에이전트 세션 **100만 건 이상**; AI 네이티브 프로세스로 이슈 사이클 타임이 11.5일에서 **6.7일**로 단축.<br>공유 표준과 Jira 작업 항목을 기준으로 풀 리퀘스트를 검토하는 Code Reviewer는 내부 측정에서 풀 리퀘스트 사이클 타임을 **45%** 단축. |
| [How we cut up to 80% of engineering "chores" using AI agents in Jira](https://www.atlassian.com/blog/development/ai-agents-jira-engineering-maintenance) · 📅 6/1/26 | 에이전트가 플레이키(flaky) 테스트 등 유지보수 잡무를 1차 진단·수정하고, 엔지니어는 검토만 해 해당 업무 시간을 최대 **80%** 절감. |

## 🏢 Block

| 출처 | 사실 |
|---|---|
| [Q3 2026 Shareholder Letter](https://www.sec.gov/Archives/edgar/data/1512673/000162828026069513/q32026shareholderletter.htm) (Block, Inc., SEC 공시) · 📅 11/3/26 | "우리는 goose로 이 여정을 시작했고, 이는 대부분의 다른 회사보다 먼저 많은 단순 반복 엔지니어링 작업을 자동화하는 데 도움을 주었으며, 이후 어떤 역할이나 업무에도 쓸 수 있는 도구로 빠르게 발전했다."<br>goose는 이제 "회사 기반에 깊이 내재화"되어 있으며, 회사를 "작동하는 지능, 미니 AGI"로 전환하려는 전략의 일부.<br>Block은 업무를 역량(capabilities), 인터페이스(interfaces), 세계 모델(world models), 능동적 지능(proactive intelligence) 네 가지 레이어로 구분. |

## 🏢 Booking.com

| 출처 | 사실 |
|---|---|
| [Booking.com drives 65% increased AI adoption with DX](https://getdx.com/customers/booking-drives-ai-adoption-with-dx/) (DX 고객 사례) · 📄 상시 갱신 문서 | AI 코딩 어시스턴트 일일 사용자는 비사용자 대비 변경 처리량(throughput)이 **16%** 높음<br>목표를 "도입률"에서 "일일 사용"(월 12일 이상)으로 전환 |

## 🏢 Box

| 출처 | 사실 |
|---|---|
| [How AI transformation really happens](https://blog.box.com/coo-ai-transformation-lessons) · 📅 3/31/26 | 단계: "천 송이 꽃을 피우자" → "낙오하는 Boxer 없이"(전 직원 교육) → 프로덕션 확대 → 워크플로 재설계. |

## 🏢 Canva

| 출처 | 사실 |
|---|---|
| [Inside our second 'AI Discovery Week': what it really takes to build an AI-native workforce](https://www.canva.com/newsroom/news/ai-discovery-week-2026/) · 📅 5/18/26 | 전체 Canvanaut **5,300명**(엔지니어, 디자이너, 법무, 리크루터, 셰프, 재무, 고객 경험 담당까지)이 정규 업무를 멈추고 전용 AI 주간에 참여, 올해로 2년째.<br>가상의 브랜드명 사용 가능 여부를 확인해주는 Legal팀 제작 Slack 봇이 **1,500시간 이상**을 절감; People팀의 에이전트는 과거 끊임없이 티켓을 만들어내던 복지 수당 관련 질문에 답변.<br>한 프린시플 엔지니어가 만든 병렬 AI 에이전트 관리 도구 Forge는 월간 활성 사용자 **475명**에 도달; 주간이 끝날 무렵 Canvanaut의 **89%가** AI 자신감을 5점 만점에 4점 또는 5점으로 평가, 기존 72%에서 상승. |

## 🏢 Cisco

| 출처 | 사실 |
|---|---|
| [MyAgent and the rise of ambient intelligence](https://blogs.cisco.com/news/my-agent-and-the-rise-of-ambient-intelligence-ciscos-next-step-in-enterprise-ai) · 📅 8/27/26 | MyAgent가 직원 **90,000명**에게 배포 중; 업무가 채팅에서 벗어나, Outlook, Webex, Jira, SharePoint에 걸쳐 작동하고 사람이 감독하는 워크플로로 이동. |
| [From AI experiments to 90% adoption](https://blogs.cisco.com/news/from-ai-experiments-to-90-adoption-how-cisco-operationalized-ai-at-scale) · 📅 7/27/26 | 사내 플랫폼 Circuit: 사용자 **100,000명 이상**, 도입률 **90%**. "의무화나 사용 목표치로 달성한 것이 아니다."<br>엔지니어는 주당 약 **6시간**, 다른 직원은 약 5시간 절감. |

## 🏢 Cloudflare

| 출처 | 사실 |
|---|---|
| [The AI engineering stack we built internally, on the platform we ship](https://blog.cloudflare.com/internal-ai-engineering-stack/) · 📅 4/20/26 | 전담팀(iMARS, Internal MCP Agent/Server Rollout Squad)이 11개월에 걸쳐 사내 MCP 서버, 접근 레이어, AI 도구를 구축해 전사적으로 에이전트를 활용할 수 있게 함.<br>최근 30일 기준, 약 6,100명 중 **3,683명**(전체의 **60%**, R&D의 **93%**)이 이 사내 스택 기반 AI 코딩 도구를 실제 사용.<br>AI Code Reviewer는 CI에서 멀티 에이전트 파이프라인으로 동작해 각 머지 리퀘스트를 위험 등급별로 분류하고 전문 리뷰 에이전트에 위임하며, 각 에이전트는 Engineering Codex와 해당 저장소의 AGENTS.md를 참고함. |

## 🏢 Coinbase

| 출처 | 사실 |
|---|---|
| [Coding had a concurrency problem: how Mux helped solve it](https://www.coinbase.com/blog/coding-had-a-concurrency-problem-how-mux-helped-solve-it) · 📅 5/11/26 | 다수의 코딩 에이전트를 병렬로 실행하는 사내 도구 Mux를 전 조직에 걸쳐 **600명 이상**(엔지니어, PM, 디자이너)이 사용.<br>Mux 사용자는 엔지니어 1인당 풀 리퀘스트를 **3.5배**(39.6건 대 11.4건) 더 많이 머지. |

## 🏢 Datadog

| 출처 | 사실 |
|---|---|
| [Three internal tools Datadog built with AI that improved developer experience and system performance](https://www.datadoghq.com/blog/how-datadog-uses-ai-to-build-internal-software-delivery-tools-and-improve-system/) · 📅 7/1/26 | 순환 근무 중인 플랫폼 엔지니어들이 Slack에서 주당 배포 지원 요청 **120~240건**을 처리; 이제 멀티 에이전트 파이프라인(`first-responder`, `support-staff`, `fixer`, `boss-man`)이 이를 분류.<br>파이프라인 도입 후 플랫폼 엔지니어들은 교대 근무당 처리하는 지원 요청이 크게 늘었다고 보고. |

*엔지니어 AI 지출 수치: [1인당 토큰 예산](#-1인당-토큰-예산) 참고.*

## 🏢 DoorDash

아래 그림은 DoorDash의 기능 플래그 정리가 Jira 티켓에서 풀 리퀘스트까지 이어지는 흐름과 사람이 맡는 한 단계를 보여 줍니다.

```mermaid
flowchart TD
    T["오래된 기능 플래그가 담긴<br/>Jira 티켓"] --> S["멀티 에이전트 시스템"]
    E["엔지니어"] -->|"목표값 확인"| S
    S -->|"대부분의 경우"| P["머지 가능한<br/>풀 리퀘스트"]
```

| 출처 | 사실 |
|---|---|
| [Automating feature-flag cleanup at scale with a multi-agent LLM system](https://careersatdoordash.com/blog/automating-feature-flag-cleanup-at-scale-with-a-multi-agent-llm-system/) · 📅 8/24/26 | 멀티 에이전트 시스템이 오래된 기능 플래그를 Jira 티켓에서 머지 가능한 풀 리퀘스트로 전환, 목표값을 확인하는 엔지니어 한 명 외에는 사람 개입 없음.<br>최근에 처리한 오래된 기능 플래그 50건 중 **45건**에서 사용 가능한 PR을 생성, 플래그당 평균 비용 **$4.79**, 소요 시간 13.8분; 피어리뷰를 거쳐 ICSME 2026 산업 트랙에 채택됨. |
| [Delegating engineering work to cloud-based agents](https://careersatdoordash.com/blog/delegating-engineering-work-to-cloud-based-agents/) · 📅 8/11/26 | Flux 플랫폼이 한 달 만에 엔지니어링 작업 **130,000건** 자동화; 플레이북 **300개 이상**.<br>Flux Responder: 같은 플랫폼 기반 사내 Slack 에이전트. |
| [A centralized gateway for AI agent tool access](https://careersatdoordash.com/blog/how-doordash-built-a-centralized-gateway-for-ai-agent-tool-access/) · 📅 7/30/26 | MCP 서버 **200개 이상**을 단일 Agent Gateway 뒤에 배치; 주당 인증된 도구 호출이 수백만 건. |
| [An AI code reviewer engineers actually listen to](https://careersatdoordash.com/blog/doordash-built-an-ai-code-reviewer-engineers-actually-listen-to/) · 📅 5/11/26 | 56개 저장소에서 주당 풀 리퀘스트 **10,000건 이상**을 검토, 변경 내용과 관련된 규칙만 불러와 적용.<br>상/치명(critical) 등급 발견 사항의 **60.2%가** 머지 전에 반영, 이전 벤더 도구의 46%에서 상승. |

## 🏢 Dropbox

| 출처 | 사실 |
|---|---|
| [How Nova helps Dropbox connect AI token spend to measurable engineering ROI](https://dropbox.tech/machine-learning/nova-helps-dropbox-connect-ai-token-spend-to-measurable-engineering-roi) (Dropbox Tech) · 📅 12/9/26 | Dropbox의 여러 팀이 Nova의 구성 요소를 재활용해 코드 마이그레이션, 코드 리뷰, 온콜 트리아지, 플레이키 테스트 수정 등 사내 도구를 **40개 이상** 구축.<br>Nova는 단순 토큰 사용량이나 PR 건수로 에이전트를 평가하는 대신, 리뷰에 올라간 각 변경 사항마다 에이전트가 소모한 토큰을 엔지니어의 수락 여부 및 리뷰 소요 시간과 연결. |
| [Beyond code generation: rethinking engineering productivity in the age of AI agents](https://dropbox.tech/culture/beyond-code-generation-rethinking-engineering-productivity-in-the-age-of-ai-agents) (Dropbox Tech) · 📅 5/28/26 | Dropbox 풀 리퀘스트 약 **12건 중 1건**이 Nova에서 나오며, 사용은 계속 늘고 있음.<br>Nova의 가치는 모델 자체보다 이를 둘러싼 시스템에서 나옴: 코드베이스 컨텍스트, 사내 엔지니어링 관행, 안전한 실행, 사람의 리뷰. |

## 🏢 Duolingo

| 출처 | 사실 |
|---|---|
| [Making production-ready agents the default: building Duolingo's agent platform](https://blog.duolingo.com/production-ready-ai-agent-platform/) · 📅 8/4/26 | 사내 공유 플랫폼(Temporal과 OpenAI Agents SDK)을 통해 팀들은 에이전트를 한 번만 정의하면 실행, 관측성, 오케스트레이션, 평가는 플랫폼이 처리.<br>이 플랫폼으로 구축된 에이전트들은 CI 실패를 수정하고, 코드 리뷰 댓글에 대응하며, 크래시를 조사하고 결과를 요약하는 릴리스 매니저용 Slack 봇을 운영. |

## 🏢 eBay

| 출처 | 사실 |
|---|---|
| [How eBay is scaling enterprise AI responsibly](https://onug.net/blog/how-ebay-is-scaling-enterprise-ai-responsibly/) (ONUG) · 📅 8/6/26 | 에이전트가 개발자들이 약 **3,000개**의 마이크로서비스를 탐색하도록 돕고, 답할 수 없으면 사람에게 인계.<br>"더 많은 도구를 배포하는 것이 핵심이 아니라, 조직의 운영 방식 자체를 바꾸는 것이 핵심이다." |

## 🏢 Figma

| 출처 | 사실 |
|---|---|
| [Inside a Figma PM's AI toolkit](https://www.figma.com/blog/inside-a-figma-pms-ai-toolkit/) · 📅 12/8/26 | "PM OS": Figma 제품 매니저를 위해 만들어진 AI 스킬 **31개**로 구성된 공유 툴킷.<br>"what's up" 스킬은 **하루 6회** 실행되어, 관련 Slack 스레드와 프로젝트를 취합하고 PM이 누구에게 무엇을 해 주기로 했는지, 어떤 의사결정이 미결인지 정리.<br>작은 Slack 채널에서 시작했고, 오프사이트에서 모든 PM이 직접 설치·사용·개선함. |

## 🏢 GitHub

| 출처 | 사실 |
|---|---|
| [More agents, fewer blind spots: inside GitHub Copilot code review](https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/) · 📅 11/30/26 | 외부 PR을 포함한 풀 리퀘스트 **140만 건**이 9월 16일부터 10월 7일 사이 온라인 실험을 거쳐 Copilot 코드 리뷰의 Lite, Balanced 티어 설계에 활용됨.<br>GitHub와 Microsoft 사내 리뷰 **30,000건**(10월 2일~7일)은 신규 Max 티어 설계와 테스트에 쓰였으며, 이 티어는 GPT-6.1 Sol이 종합하는 **8개**의 리뷰어(GPT-6.1 Sol 4개, Claude Opus 5.5 2개, GPT-6 Astra 2개)로 구성. |
| [Migrating the GitHub Copilot runtime to Rust, using Copilot](https://blog.github.com/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/) · 📅 9/16/26 | GitHub는 Copilot 런타임(TypeScript/Node.js/V8)을 Copilot과 Copilot CLI를 이용해 프로덕션 Rust 코드 **832,378줄**로 재작성, 약 **14.5주**에 걸쳐 128건의 풀 리퀘스트를 머지했으며 대부분 개발자 1명이 수행.<br>프로젝트 전체 도구 호출 113만 건 중 **61%는** 메인 세션 스레드가 아닌 서브에이전트에서 발생했고, 프롬프트 캐시 적중률(prompt-cache hit rate)은 **96.22%**. |

## 🏢 Google

요약: 에이전틱 코딩은 구글러 100,000명 이상에게 일상 업무가 되었고, 에이전트는 이제 엔지니어와 함께 대규모 마이그레이션을 수행하며, AI 활용도는 비기술 직군을 포함한 인사평가에 반영됩니다.

| 출처 | 사실 |
|---|---|
| [How we got Gemini back to the frontier](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) · 📅 12/22/26 | Google 엔지니어 **100,000명** 이상이 에이전트 우선 워크플로로 일하며 매일 새 모델을 블라인드 테스트함. 오늘 실패하는 작업이 내일의 학습 과제가 됨.<br>사내 코딩 테스트에서 신규 Helium 모델은 이전 버전 대비 medium thinking에서 추정 비용을 **20~30%** 절감하고, 취소되거나 되돌려진 편집을 **40%** 줄임. |
| [How autonomous agents are reshaping software engineering](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/) · 📅 11/30/26 | 구글러 **100,000명 이상**이 매일 프로덕션 저장소에서 Antigravity와 Gemini 4로 개발.<br>멀티 패키지 마이그레이션과 시스템 간 근본 원인 분석에 대한 5주간의 사내 사용 경험이 신규 기능 `/swarm`의 형태를 결정함. |
| [Sundar Pichai at Google Cloud Next 2026](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/) · 📅 4/22/26 | Google의 모든 신규 코드 중 **75%가** AI로 생성되고 엔지니어가 승인, 지난 가을 50%에서 상승.<br>에이전트와 엔지니어가 함께 수행한 복잡한 사내 코드 마이그레이션이 1년 전 엔지니어 단독 작업 대비 **6배** 빠르게 완료됨. |
| [Google's internal AI coding tool is so popular it's now restricted](https://trak.in/stories/googles-internal-ai-coding-tool-is-so-popular-that-its-now-restricted-within-office/) (Trak.in) · 📅 4/2/26 | 사내 에이전트 "Agent Smith"가 코딩과 시스템 작업을 비동기로 수행; 직원들이 휴대폰으로 작업을 맡기고 나중에 확인.<br>수요가 급증해 접근을 제한해야 했음. |
| [Google broadens AI use for non-technical teams in performance reviews](https://www.storyboard18.com/digital/google-expands-ai-access-to-non-technical-employees-90974.htm) (Storyboard18, Business Insider 인용) · 📅 2/27/26 | Google의 인사평가 프로세스인 GRAD에서 영업, 전략 등 비기술 직군도 AI 도구 활용이 평가 요소로 반영.<br>시니어 직원일수록 주니어보다 더 높은 수준의 AI 활용 능력이 요구됨. |

## 🏢 Gorgias

| 출처 | 사실 |
|---|---|
| [How we built a company-wide internal AI platform](https://medium.com/gorgias-engineering/how-we-built-a-company-wide-internal-ai-platform-b57947cad08b) (Gorgias Engineering) · 📅 7/8/26 | Cortex는 Slack 에이전트로 시작; 회사의 **98%가** 사용해 봤으며, 주당 **10,000건** 이상의 프롬프트를 처리.<br>스킬은 반복되는 워크플로를 재사용 가능한 지침으로 만들며, 전사에 공유되고 Claude에도 동기화됨.<br>자동화는 백그라운드에서 실행되고, 특정 업무용 맞춤 에이전트를 구축. |

## 🏢 Grab

| 출처 | 사실 |
|---|---|
| [Cursor at Grab: Adoption and impact](https://engineering.grab.com/cursor-at-grab-adoption-and-impact) (Grab Engineering Blog) · 📅 1/29/26 | 기술 인력의 **98%가** 월간 활성 Cursor 사용자, 약 **75%는** 주간 사용자<br>제안 수락률 약 **50%**(업계 평균 약 30%); 머지 리퀘스트 3분의 1 이상에 Cursor 포함<br>제품 디자이너들이 이제 직접 프로덕션 수정 사항을 머지, 당일에 처리하는 경우도 많음 |

## 🏢 HubSpot

| 출처 | 사실 |
|---|---|
| [How we build with AI](https://www.hubspot.com/company-news/how-we-build-with-ai) · 📅 5/22/26 | 엔지니어의 **100%가** AI 사용; 2단계 종료 시점 기준 도입률 **96%**, 생산 속도(velocity) **60%** 증가. |

## 🏢 IBM

| 출처 | 사실 |
|---|---|
| [IBM as Client Zero](https://www.ibm.com/case-studies/ibm-client-zero) · 📄 상시 갱신 문서 | AI, 하이브리드 클라우드, 자동화, 컨설팅으로 생산성 이득 **45억 달러**; 핵심 업무 전반에 걸쳐 AI 활용 사례 **155개 이상**. |

## 🏢 Instacart

| 출처 | 사실 |
|---|---|
| [Q4 2025 earnings call](https://www.fool.com/earnings/call-transcripts/2026/02/12/instacart-cart-q4-2025-earnings-call-transcript/) (The Motley Fool 녹취록) · 📅 2/12/26 | 엔지니어 1인당 평균 산출량이 전년 대비 거의 **40%** 증가; 엔지니어의 **10%는** **80%** 증가. |

## 🏢 Intel

| 출처 | 사실 |
|---|---|
| [Intel and Google Cloud collaborate on Intel's AI-enabled transformation](https://www.googlecloudpresscorner.com/2026-07-16-Intel-and-Google-Cloud-Announce-Collaboration-to-Accelerate-Intels-AI-Enabled-Enterprise-Transformation) (보도자료) · 📅 7/16/26 | Gemini Enterprise가 "에이전트를 구축·배포하는 중앙 허브"로 엔지니어링, 공급망, 사내 운영 전반에 확대 적용. |

## 🏢 Intercom

| 출처 | 사실 |
|---|---|
| [AI is approving our pull requests: here's how we made it safe](https://www.intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe) · 📅 4/21/26 | Intercom의 2개 주요 코드베이스에서 풀 리퀘스트의 **93% 이상**이 에이전트 주도; **19% 이상**은 사람 리뷰어 없이 자동 승인; 평균 머지-배포 시간 **12분**.<br>12개월 내 R&D 생산성을 2배로 높이는 전사 목표의 일환이며, 배포 빈도가 2배로 늘었는데도 장애(breaking change)로 인한 다운타임은 **35%** 감소. |

## 🏢 Linear

| 출처 | 사실 |
|---|---|
| [How we use Linear Agent at Linear](https://linear.app/now/how-we-use-linear-agent-at-linear) · 📅 4/10/26 | Customer Experience 팀은 지원 이메일을 범위가 정리된 이슈로 전환; 트리아지 과정에서 기능 요청을 제품 매니저에게 라우팅하고 중복 항목을 표시.<br>PM이 에이전트에게 항목이 많은 프로젝트의 주요 주제를 물은 뒤, 그 주제를 중심으로 이슈를 재구성하게 함.<br>코딩 에이전트가 모든 풀 리퀘스트를 검토하고, 엔지니어가 최종 승인. |

## 🏢 LinkedIn

| 출처 | 사실 |
|---|---|
| [High-signal AI code review that adapts to your codebase at scale](https://www.linkedin.com/blog/engineering/ai/high-signal-ai-code-review-that-adapts-to-your-codebase-at-scale) · 📅 8/13/26 | 멀티 에이전트 리뷰: 저장소 7,500개 이상, 풀 리퀘스트 40,000건 이상에 걸쳐 주당 리뷰 **79,000건 이상**.<br>리뷰 제안의 **63.9%가** 채택됨. |

## 🏢 Mercado Libre

| 출처 | 사실 |
|---|---|
| [MercadoLibre (MELI) Q2 2026 earnings call](https://www.fool.com/earnings/call-transcripts/2026/08/12/mercadolibre-meli-q2-2026-earnings-call-transcript/) (The Motley Fool 녹취록) · 📅 8/12/26 | 개발자 **20,000명**이 AI 사용; 에이전트가 코드 제출 **500,000건 이상**을 검토하고 약 **9,000개** 서비스를 1년간 마이그레이션 |

## 🏢 Meta

| 출처 | 사실 |
|---|---|
| [How Meta uses AI agents to scale ML innovations across ads ranking models](https://engineering.fb.com/2026/11/18/ml-applications/ai-agents-to-scale-ml-innovations-across-ads-ranking-models/) · 📅 11/18/26 | 에이전트가 검증된 기법을 여러 모델에 적용하는 작업의 **60% 이상**을 수행; 엔지니어링 생산성 **3배**, 올해 컴퓨팅 비용 절감 추정치 **$45M+**. |
| [Ranking Engineer Agent (REA): the autonomous AI agent accelerating Meta's ads ranking innovation](https://engineering.fb.com/2026/03/17/developer-tools/ranking-engineer-agent-rea-autonomous-ai-system-accelerating-meta-ads-ranking-innovation/) · 📅 3/17/26 | REA는 ML 실험 전체를 엔드투엔드로 수행: 가설 생성, 학습 작업 실행, 오류 디버깅, 반복, 학습 실행 사이 며칠에서 몇 주간 휴면.<br>첫 배포 결과: 6개 모델에 걸쳐 REA 기반 반복으로 모델 정확도가 기준 대비 **2배**; 엔지니어 3명이 모델 8개의 출시 가능 수준 개선을 완료, 과거에는 모델당 엔지니어 2명이 필요했던 작업. |
| [How Meta built Forum with AI-native engineering](https://engineering.fb.com/2026/10/15/ml-applications/how-meta-built-forum-ai-native-engineering/) · 📅 10/15/26 | "Human-on-the-loop": 에이전트가 계획, 구현, 빌드, 테스트, 수정을 반복하고, 엔지니어는 목표를 설정하고 결과를 승인.<br>"완료"는 코드량이 아니라 검증됨(테스트와 시각적 확인 통과)을 의미. |
| [Zuckerberg's own town hall on agentic development](https://finance.yahoo.com/technology/ai/articles/zuckerberg-promised-ai-replace-engineers-183523439.html) (Yahoo Finance) · 📅 7/7/26 | "적어도 지난 4개월간 에이전틱 개발의 추세는 우리가 기대했던 만큼 가속화되지 않았다." |
| [Meta makes AI adoption part of performance reviews](https://www.eweek.com/news/meta-ai-performance-reviews/) (eWeek) · 📅 2/4/26 | "AI 기반 성과(AI-driven impact)"가 2026년 승진과 보너스를 결정하는 공식 평가 요소가 됨. |
| [Q4 2025 earnings call](https://www.fool.com/earnings/call-transcripts/2026/01/28/meta-meta-q4-2025-earnings-call-transcript/) (The Motley Fool 녹취록) · 📅 1/28/26 | CFO Susan Li: 2025년 초 이후 엔지니어 1인당 산출량이 주로 에이전틱 코딩 덕분에 **30%** 증가; 파워 유저는 **80%** 증가. |

## 🏢 Microsoft

| 출처 | 사실 |
|---|---|
| [Launching the personal agent era: how we're rolling out Autopilot](https://www.microsoft.com/insidetrack/blog/launching-the-personal-agent-era-how-were-rolling-out-autopilot-at-microsoft/) (Inside Track) · 📅 11/19/26 | 우선순위 모니터링, 일정 조율, 약속 사항 추적 같은 지속 업무를 위한 상시 가동 개인 에이전트를 단계적으로 배포.<br>에이전트마다 고유한 ID, 메일함, 저장 공간이 있고, 책임을 지는 사람 스폰서와 정의된 업무 목적이 지정됨.<br>스폰서의 직속 부하로 표시되며, 직원 ID만큼 엄격하게 관리됨. |
| [Customer Zero guide: enabling agent creation across Microsoft 365 Copilot, Copilot Studio, and Foundry](https://www.microsoft.com/insidetrack/blog/our-customer-zero-guide-enabling-agent-creation-across-microsoft-365-copilot-copilot-studio-and-foundry/) (Inside Track) · 📅 10/8/26 | 직원들이 프로젝트 정보, 미팅 준비, 팀 지식 허브, 준비 상태 점검을 위한 에이전트를 직접 구축.<br>DigitalMe: Teams와 Outlook에서 변화관리 리드의 전문성을 확장하는 Copilot Studio 디지털 트윈. |
| [From alerts to action: AI agents in network operations](https://www.microsoft.com/insidetrack/blog/from-alerts-to-action-how-ai-agents-are-reshaping-network-operations-at-microsoft/) (Inside Track) · 📅 9/10/26 | Falcon Agent가 장애 건수의 약 **60%** 처리; 도입 초기 몇 달 만에 사용자들이 약 **300시간**을 절감. |
| [Implementing Agent 365: governing AI agents at Microsoft](https://www.microsoft.com/insidetrack/blog/implementing-agent-365-how-were-governing-and-managing-ai-agents-at-microsoft/) (Inside Track) · 📅 8/6/26 | "수십만 개의 에이전트"를 수동으로 검토하는 것은 불가능해, 규칙 엔진과 일괄 작업으로 관리. |
| [Microsoft cancels Claude Code licenses, shifting developers to GitHub Copilot CLI](https://www.windowscentral.com/microsoft/microsoft-cancels-claude-code-licenses-shifting-developers-to-github-copilot-cli-a-move-likely-driven-by-financial-motives) (Windows Central, The Verge 인용) · 📅 5/14/26 | Experiences + Devices 사업부(Windows, Microsoft 365, Outlook, Teams, Surface)는 2025년 12월부터 Claude Code와 GitHub Copilot CLI를 의도적 벤치마크로 나란히 운영하다가, 직원들에게 2026년 6월 30일까지 Claude Code에서 전환하라고 통보.<br>직원들은 Claude Code를 더 선호했다고 알려졌으나, EVP Rajesh Jha의 사내 메모는 이번 전환을 툴체인 통합으로 설명했고, 보도에 따르면 6월 30일 기한은 Microsoft의 회계연도 말 비용 절감과 관련이 있음. |
| [Powering the technical veracity of AI with a Center of Excellence](https://www.microsoft.com/insidetrack/blog/powering-the-technical-veracity-of-ai-at-microsoft-with-a-center-of-excellence/) (Inside Track) · 📅 4/16/26 | 2023년 출범한 AI CoE(Center of Excellence)는 에이전트를 구축하는 팀들 사이에서 기준이 제각각으로 해석되고 보고 방식도 일관성 없이 대부분 수동으로 이루어지자, 자문 그룹에서 실행 중심 조직으로 전환. |
| [The agent that investigates itself](https://techcommunity.microsoft.com/blog/appsonazureblog/the-agent-that-investigates-itself/4500073) (Apps on Azure 블로그) · 📅 3/10/26 | Azure SRE Agent가 주당 수만 건의 장애 조사를 처리; 운영 환경을 파일시스템 기반으로 전환하면서 신규 장애에 대한 사람이 판단한 "Intent Met" 점수가 **45%에서** **75%로** 상승.<br>임베딩 유사도가 진단 관련성의 신뢰할 만한 대리 지표가 아니었기 때문에, RAG 메모리 저장소를 에이전트가 직접 읽고 쓰는 구조화된 Markdown 파일로 대체. |
| [Picking the right Copilot for the job](https://www.microsoft.com/insidetrack/blog/picking-the-right-copilot-for-the-job-tips-from-our-experience-at-microsoft/) (Inside Track) · 📅 2/12/26 | 프로젝트 업무용 Copilot Notebooks: 파일, 참고자료, 메모를 모으면 Copilot이 전체를 바탕으로 추론하고, 팀과 공유 가능. |

## 🏢 Netflix

| 출처 | 사실 |
|---|---|
| [How Netflix's Commerce team rebuilt its SDLC around AI coding agents](https://www.infoq.com/news/2026/11/netflix-sdlc-ai-coding-agents/) (InfoQ) · 📅 11/23/26 | 사람과 에이전트 모두를 위해 작성된 아키텍처 결정 기록(ADR) **45건**.<br>리뷰 에이전트는 검증된 차단 요소(blocker)만 게시하며, 각각 근거, 수정 방법, 위반한 규칙을 함께 제시.<br>핵심 서비스에서 2026년 **Sev 1 장애 0건**, 풀 리퀘스트는 전년 대비 **32%** 증가, 개발자 NPS는 -3에서 +25로 상승. |

## 🏢 Notion

| 출처 | 사실 |
|---|---|
| [How Notion uses Custom Agents](https://www.notion.com/blog/how-notion-uses-custom-agents) · 📅 2/24/26 | Product Operations의 "Feedback Router" 에이전트가 #all-feedback Slack 채널을 읽고 제품 영역을 파악해 담당 팀에 작업을 생성. |

## 🏢 NVIDIA

| 출처 | 사실 |
|---|---|
| [NVIDIA gives its staff Perplexity's AI agent after a 2M-session pilot](https://thenextweb.com/news/nvidia-perplexity-computer-employees-rollout) (The Next Web) · 📅 12/8/26 | 현장 운영, GeForce 사업 기획, AV 엔지니어링, IT 부서가 이를 활용해 리서치와 보고 업무를 자동화.<br>한 팀은 주간 전략 보고서 작성 시간을 1시간 이상에서 수 분으로 단축. |
| [GPT-5.5 powers Codex on NVIDIA infrastructure](https://blogs.nvidia.com/blog/openai-codex-gpt-5-5-ai-agents/) · 📅 4/23/26 | 엔지니어링, 제품, 법무, 마케팅, 재무, 영업, 인사, 운영 전반에 걸쳐 NVIDIA 직원 **10,000명 이상**이 Codex 사용.<br>직원마다 전용 클라우드 VM 지급; 데이터 보관 없음(zero data retention); 에이전트는 프로덕션에 읽기 전용으로 접근. |

## 🏢 Okta

| 출처 | 사실 |
|---|---|
| [Does AI increase engineering productivity? Okta study](https://www.okta.com/blog/industry-insights/ai-engineering-productivity-okta-study/) · 📅 10/29/26 | 2026년 초 Claude Code 도입 후, 엔지니어 1인당 월간 풀 리퀘스트가 **37%** 증가(엔지니어 295명 대상).<br>그 이전 Copilot을 18개월 사용했을 때는 엔지니어 1인당 산출량이 개선되지 않았고, 의사소통과 의사결정·의존성 대기가 엔지니어 시간의 절반 이상을 차지. |

## 🏢 OpenAI

| 출처 | 사실 |
|---|---|
| [Research acceleration: a view inside OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/) · 📅 9/6/26 | 리서치 조직은 사람 1 근무일당 에이전트 **3.1** 근무일을 사용. |
| [The shift to agentic AI: evidence from Codex (PDF)](https://cdn.openai.com/pdf/5d1e1489-21c0-43e4-9d42-f87efdbf0082/the-shift-to-agentic-ai-evidence-from-codex.pdf) · 📅 6/25/26 | 직원의 **97.9%가** Codex 사용, 2025년 8월 약 **40%에서** 증가.<br>사내 비개발 직군의 도입률은 2025년 8월 이후 약 **12배**로 증가; 외부 개인 Codex 사용자는 같은 기간 **137배**로 증가했으며, 이는 사내 도입률과는 별개의 더 큰 수치.<br>자체 발표 수치이며, [The Register](https://www.theregister.com/ai-and-ml/2026/06/25/openai-says-979-percent-of-its-employees-are-now-using-agents/5262499) 📅 6/25/26 기사는 워크플로가 완전히 자동화되지 않은 경우 추정 인간 작업 시간과 AI 작업 시간을 비교하는 것은 전체 그림의 일부일 뿐이라고 지적. |
| [How agents are transforming work](https://openai.com/index/how-agents-are-transforming-work/) · 📅 6/25/26 | Legal, Finance, Recruiting이 2026년 4월경 Codex를 주요 AI 도구로 채택. |
| [Harness engineering](https://openai.com/index/harness-engineering/) · 📅 2/11/26 | Codex를 주도하는 엔지니어 3명이 약 **1,500건**의 풀 리퀘스트를 머지.<br>"Codex에게 1,000페이지짜리 매뉴얼이 아니라 지도를 줘라." |
| [Inside OpenAI's in-house data agent](https://openai.com/index/inside-our-in-house-data-agent/) · 📅 1/29/26 | Engineering, Data Science, Go-To-Market, Finance, Research가 데이터 질의에 활용. |
| [How OpenAI uses Codex](https://openai.com/business/guides-and-resources/how-openai-uses-codex/) · 📅 1/14/26 | 약 한 시간 분량으로 범위가 잘 정의된 작업에서 가장 효과적.<br>"하루 종일 회의에 있었는데도 Codex가 백그라운드에서 작업한 덕분에 PR 4건을 머지했다." |

## 🏢 Oracle

| 출처 | 사실 |
|---|---|
| [Oracle got AI working on itself only this year](https://thenextweb.com/news/oracle-internal-ai-rollout-town-hall) (The Next Web) · 📅 9/18/26 | ChatGPT Enterprise와 Codex가 2026년 4~5월 전사 도입; **80%의** 직원이 3개월 내 사용.<br>개발자들이 과거 팀 단위로 2~3분기 걸리던 일을 일주일 만에 해내면서 테스트, 검증, 배포, 릴리스 관리에서 새로운 병목이 발생. |

## 🏢 PayPal

| 출처 | 사실 |
|---|---|
| [PayPal raised its AI assistant's accuracy from 43% to 95% without changing the LLM](https://tech.yahoo.com/ai/deals/articles/paypal-raised-ai-assistant-accuracy-194335371.html) (Yahoo) · 📅 11/13/26 | 조직 맥락(organizational-context) 지식 레이어를 추가해 정확도를 **43%에서** **95%로** 끌어올림; 10주간 **1,600시간** 절감. |
| [PayPal at Google Cloud Next '26](https://newsroom.paypal-corp.com/2026-04-23-PayPal-Showcases-AI-Powered-Innovation-at-Google-Cloud-Next-26-Built-on-the-Foundation-of-One-of-the-Largest-Data-Migrations-in-History) · 📅 4/23/26 | 자연어 데이터 에이전트 덕분에 수천 명의 직원이 SQL이나 대시보드, 중간의 데이터팀 없이 데이터를 질의. |

## 🏢 Pinterest

| 출처 | 사실 |
|---|---|
| [Pinterest deploys production-scale Model Context Protocol ecosystem for AI agent workflows](https://www.infoq.com/news/2026/04/pinterest-mcp-ecosystem/) (InfoQ) · 📅 4/1/26 | 중앙 MCP 레지스트리가 승인된 서버들의 소스 오브 트루스(source of truth) 역할을 하며, 모든 서버는 프로덕션 사용 전 보안, 법무/개인정보보호, GenAI 검토를 통과해야 함.<br>에이전트는 자율적으로 장애를 조사하고 변경을 제안하지만, Pinterest는 민감한 작업에는 반드시 사람의 승인(human-in-the-loop)을 요구함.<br>노스스타 지표인 절감 시간 기준: 2025년 1월 기준 MCP 서버 호출이 활성 사용자 **844명**에 걸쳐 월 **66,000건**에 도달, 월간 약 **7,000시간** 절감. |

## 🏢 Ramp

| 출처 | 사실 |
|---|---|
| [How Ramp's internal AI agents crossed a million sessions](https://www.getdbt.com/blog/ramp-internal-ai-agents-million-sessions) (dbt Labs) · 📅 10/27/26 | Ramp의 사내 코딩 에이전트 플랫폼 Inspect가 세션 **100만 건**을 돌파.<br>ROI는 엄밀하게 측정되지 않음: "블랙박스와 감(vibes)." |

## 🏢 Razorpay

아래 그림은 Razorpay에서 서브에이전트들이 풀 리퀘스트를 검토하고, 댓글이 게시되기 전에 AI 필터가 오탐을 걸러 내는 과정을 보여 줍니다.

```mermaid
flowchart TD
    A["풀 리퀘스트"] --> B["서브에이전트가<br/>버그 평가"]
    A --> C["서브에이전트가<br/>보안 평가"]
    A --> D["다른 서브에이전트도<br/>한 항목씩 평가<br/>(코드 품질 등)"]
    B --> F{"AI 필터:<br/>오탐인가?"}
    C --> F
    D --> F
    F -->|"예"| X["제거"]
    F -->|"아니요"| G["댓글 게시 가능"]
```

| 출처 | 사실 |
|---|---|
| [Razorpay engineers built Slash. Slash builds the rest.](https://razorpay.com/blog/razorpay-engineers-built-slash-slash-builds-the-rest/) · 📅 6/17/26 | 사내 코딩 에이전트 Slash가 이제 매달 풀 리퀘스트 **수천 건**을 생성하고 병합하며, 그중 3분의 1 이상은 사람 개입 없이 처리됨.<br>Slash를 통해 올라오는 풀 리퀘스트는 한 달 만에 주당 약 100건에서 약 1,000건으로 증가; 사람 개입이 전혀 없는 병합은 2주 안팎 만에 주당 약 10건에서 약 100건으로 증가.<br>모든 풀 리퀘스트는 각각 한 가지 항목(버그, 보안, 코드 품질, 디자인 시스템 적합성, 국제화, 사전 부검(pre-mortem) 점검)을 평가하는 전문 서브에이전트들의 검토를 거치며, AI 필터가 댓글이 게시되기 전에 오탐을 제거함. |

## 🏢 Rippling

| 출처 | 사실 |
|---|---|
| [After Rippling blew millions on AI in months, it built an employee ROI tool](https://techcrunch.com/2026/08/07/after-rippling-blew-millions-on-ai-in-months-it-built-an-employee-roi-tool/) (TechCrunch) · 📅 8/7/26 | 2026년 3월, Rippling CFO는 경영진에게 회사가 R&D 전체 인건비 예산의 **40%를** AI 토큰에 쓰는 속도로 가고 있으며, 월 **80%씩** 증가 중이라고 보고.<br>사내 감사 결과 직원의 10~15%가 전체 AI 지출의 약 60%를 차지했고, 엔지니어 1명이 혼자 **월 $50,000**를 소모했는데 대부분 작업과 무관하게 가장 최신이자 가장 비싼 프런티어 모델을 기본값으로 사용한 결과.<br>이후 AI Spend Console로 제품화된 해법은, 지출을 직원·팀·역할별로 매핑하고 해당 인원의 AI 보조 코드가 리뷰어에 의해 재작업(rework)으로 반려되는지와 연결해 살핌. |

*엔지니어 1인당 지출 수치: [1인당 토큰 예산](#-1인당-토큰-예산) 참고.*

## 🏢 Salesforce

| 출처 | 사실 |
|---|---|
| [How Salesforce runs IT operations by going headless](https://www.salesforce.com/blog/salesforce-headless-it-operations/) · 📅 6/8/26 | IT 케이스가 Linear MCP를 통해 엔지니어링 백로그와 동기화되어 수작업 인계가 사라졌고, 연간 엔지니어링 시간 **14,000시간 이상** 절감. |

*역할별 월간 AI 예산: [1인당 토큰 예산](#-1인당-토큰-예산) 참고.*

## 🏢 ServiceNow

| 출처 | 사실 |
|---|---|
| [Q3 2026 earnings call](https://www.fool.com/earnings/call-transcripts/2026/10/29/servicenow-now-q3-2026-earnings-call-transcript/) (The Motley Fool 녹취록) · 📅 10/28/26 | 사내 AI 활용으로 연환산 가치 **10억 달러 이상** 창출, 2025년 말 대비 2배 이상.<br>과거 약 100명이 이메일로 정보를 주고받으며 처리하던 영업 운영 업무가 이제 자율적으로 돌아감. |

## 🏢 Shopify

| 출처 | 사실 |
|---|---|
| [Under the River](https://shopify.engineering/under-the-river) · 📅 5/28/26 | River: Shopify의 공개 Slack 채널에서 코드를 읽고, 테스트를 실행하고, 풀 리퀘스트를 열고, 데이터 웨어하우스를 질의하는 AI 에이전트; 머지된 풀 리퀘스트 **8건 중 1건**을 공동 저작. |
| [Inside Shopify's AI-first engineering playbook](https://www.bvp.com/atlas/inside-shopifys-ai-first-engineering-playbook) (Bessemer Venture Partners) · 📅 4/2/26 | 단일 LLM 프록시가 모든 AI 요청을 라우팅해, 비용·사용량·모델 선택을 중앙에서 관리.<br>AI 도구는 MCP 서버를 통해 위키, GSD 프로젝트 도구, 데이터 웨어하우스에 접근. |

*무제한 토큰 정책: [1인당 토큰 예산](#-1인당-토큰-예산) 참고.*

## 🏢 Snowflake

| 출처 | 사실 |
|---|---|
| [Building a context layer for AI agents](https://www.snowflake.com/en/blog/snowflake-internal-context-layer-for-ai-agents/) · 📅 8/17/26 | 2025년 중반 기준: 영업, 인사, 지원 등 여러 직군의 직원 **5,600명 이상**이 사내 시맨틱 레이어 위의 에이전트를 통해 **320,000건 이상**의 쿼리를 실행. |

## 🏢 Spotify

| 출처 | 사실 |
|---|---|
| [AI changed how Spotify builds: what we learned (and fixed) about quality at higher velocity](https://engineering.atspotify.com/2026/9/ai-changed-how-spotify-builds-what-we-learned-and-fixed-about-quality-at-higher-velocity) · 📅 9/16/26 | Spotify의 Fleet Management 프레임워크가 이제 전사 단위로 에이전트 주도 변경을 실행하며, 백엔드 서비스 전반의 Java 마이그레이션을 **3일** 만에 완료한 사례도 포함.<br>자동화된 의존성 업그레이드가 모든 검사를 통과했지만 프로덕션에서 실패한 적이 있었고, 해법은 더 강력한 안전장치, 더 큰 롤백 용량, 그리고 담당 팀의 근무 시간대에 맞춰 자동화된 변경을 예약하는 것이었음.<br>조정(coordination) 병목을 직접 지적: AI 생성 코드 자체가 아니라 "Spotify 내부와 전 세계의 변화 속도"가 품질을 시험하고 있음. |
| [Coding is no longer the constraint: scaling developer experience to teams and agents at Spotify](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint) · 📅 6/3/26 | Fleet Management의 오케스트레이션 레이어인 Fleetshift가 자동 유지보수 풀 리퀘스트를 **250만 건** 넘게 머지했으며, 대다수는 사람 개입 없이 자동 머지됨.<br>Spotify의 백그라운드 코딩 에이전트 Honk는 Kubernetes 파드 안에서 Claude Agent SDK를 실행해 Fleetshift의 결정론적 스크립트로는 처리할 수 없는 복잡한 마이그레이션을 맡으며, 엔지니어는 Slack 대화 도중에도 Honk를 실행할 수 있음. |

## 🏢 Stripe

| 출처 | 사실 |
|---|---|
| [Scaling Radar: fighting fraud with agent-assisted machine learning](https://stripe.dev/blog/scaling-radar-fighting-fraud-with-agent-assisted-machine-learning) · 📅 10/19/26 | 사기 탐지 모델의 학습 데이터셋을 거래 약 8억 건에서 **110억 건**으로 확장하려면 더 빠른 학습과, 놓친 사기를 조사하고 실험을 실행할 에이전트용 도구가 필요했음.<br>에이전트가 모델 설명과 과거 조사 기록을 활용해 실험 라이프사이클을 더 많이 자동화, 재현율(recall)을 **8% 이상** 향상. |
| [Harbor: Stripe's AI-assisted prototyping tool](https://stripe.dev/blog/harbor-stripes-ai-assisted-prototyping-tool) · 📅 9/14/26 | Harbor: 에이전트가 컴파일되고 실시간으로 렌더링되는 멀티 파일 프로토타입을 작성하는 사내 브라우저 기반 도구로, 비엔지니어도 코드 없이 인터랙티브 프로토타입을 만들 수 있음.<br>2026년 5월 이후 Stripe 직원 **3,000명 이상**이 프로토타입 **12,000개**를 제작; 직원의 **25%가** 최소 1개 이상 제작. |
| [Meet Stripe's Knowledge AI Platform](https://stripe.dev/blog/meet-stripes-knowledge-ai-platform) · 📅 7/30/26 | Kai: 영업, 재무, 계정 관리 등 비(非)코딩 업무를 위한 에이전트로, 간단한 질문부터 며칠짜리 프로젝트까지 처리.<br>직원의 **83%가** 매주 사용; **1,000개 이상**의 스킬과 도구에 연결됨. |
| [Minions: one-shot, end-to-end coding agents, part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) · 📅 2/19/26 | 주당 풀 리퀘스트 **1,300건 이상**을 전적으로 에이전트가 작성하고 사람이 검토.<br>Toolshed: 도구 거의 **500개**를 보유한 단일 사내 MCP 서버; 각 에이전트는 필요한 하위 집합만 받음. |

## 🏢 T-Mobile

| 출처 | 사실 |
|---|---|
| [How T-Mobile uses Claude to reimagine the customer experience](https://claude.com/resources/articles/how-t-mobile-uses-claude) · 📅 12/17/26 | 사내 플랫폼 NexCode 도입 이후, T-Mobile은 T-Life의 신규 기능 출시 속도를 **2배**로 높였고, 중대한 이슈의 **70%를** 1차 검토 단계에서 포착<br>화면 및 분석 개발 속도가 **3배** 빨라져, 약 3일 걸리던 작업이 약 하루로 단축됨; 앱의 소프트웨어 출시 빈도도 2배로 증가<br>MIRA: T-Mobile의 Claude 기반 운영 이슈 시스템으로, 단순 API 장애의 근본 원인 파악 시간을 **절반 이상** 단축 |

## 🏢 Tesla

| 출처 | 사실 |
|---|---|
| [Musk tells Tesla staff to switch to Grok](https://electrek.co/2026/07/10/musk-tells-tesla-staff-switch-grok/) (Electrek) · 📅 7/10/26 | 사내 메모가 비용 절감을 위해 "가능하면" Grok을 사용하라고 요청; 하지만 엔지니어들은 일상 개발에 여전히 Claude를 선호한다고 보도됨. |
| [Tesla caps employee AI spending at $200 a week](https://electrek.co/2026/07/02/tesla-caps-employee-ai-spending-200-week/) (Electrek) · 📅 7/2/26 | 토큰 사용량 기준 직원 순위 대시보드를 포함해 6개월간 사용을 장려한 뒤, Tesla는 지출 상한을 **주 $200**로 설정.<br>사내 AI 플랫폼: Bottle Rocket과 Nova(자사 데이터로 학습). |

## 🏢 Uber

아래 그림은 사람이 PRD를 검토하기 전에 Uber의 PRD Evaluator(아래 표의 도구 중 하나)가 무엇을 읽고 무엇을 내놓는지 보여 줍니다.

```mermaid
flowchart TD
    A["PRD,<br/>연결된 문서, 덱, 회의록,<br/>과거 실험 결과"] --> B["PRD Evaluator가<br/>모두 읽음"]
    B --> C["출시 준비도 평가,<br/>항목별 평가, 시작 지점,<br/>바로 붙여넣을 수정안"]
    C --> D["사람의 검토"]
```

| 출처 | 사실 |
|---|---|
| [Uber may sell the AI tools it built for its own staff](https://news.sulat.com/2026/12/24/uber-ai-tools/) (Sulat, CTO Praveen Neppalli Naga 발언 보도) · 📅 12/24/26 | 이제 풀 리퀘스트의 **90%** 이상이 AI 에이전트가 만든 것으로 집계됨; 주간 에이전트 요청은 11월까지 **30배**로 증가했으나 전체 AI 지출은 4월 이후 대체로 유지.<br>"Agentic Pods"는 엔지니어링 외부 팀과 **2주**를 함께함: 업무를 관찰하고, 고칠 것을 고르고, 구축하고, 실제 업무에 대조해 확인한 뒤 배포.<br>에이전트 스킬 **7,000개 이상**, 월 **130만 회 이상** 사용. |
| [Uber SWE Benchmark: scoring coding agents on our own merged pull requests](https://www.uber.com/us/en/blog/uber-swe-benchmark/) · 📅 12/16/26 | Uber의 풀 리퀘스트 **70% 이상**이 이제 로컬 또는 클라우드 코딩 에이전트가 만든 것으로 집계됨; 주간 에이전틱 요청은 2026년 2월부터 10월까지 **15배**로 증가.<br>UberBench는 모노레포 3개에 걸쳐 머지된 풀 리퀘스트에서 작업 1,075건을 추출해 5개 벤더의 모델 19개를 평가했으며, Go 저장소에서는 **모델 11개가 1위로 동률**을 이루는 한편 점수를 구분할 수 없는데도 작업당 내부 비용은 **5배 이상** 차이 남. |
| [From prompt to solution: the platform behind 30,000 AI-built apps](https://www.uber.com/us/en/blog/ai-vibe-coding/) · 📅 12/10/26 | Vibe: 직원이 사내 앱이나 에이전틱 워크플로를 설명하면 에이전트가 계획, 빌드, 테스트, 배포까지 수행; 이런 방식으로 앱 **30,000개** 제작.<br>MCP 서버와 스킬 위에 구축되어 데이터 쿼리, Slack, Google Docs, Uber의 다른 MCP 서버들과 연결되며, 빌더 대부분이 엔지니어링 조직 밖에 있음. |
| [Running a software factory efficiently at Uber scale](https://www.uber.com/us/en/blog/efficient-software-factory/) · 📅 8/27/26 | 2026년 2월부터 8월까지, 모든 에이전틱 도구에 걸친 주간 활성 사용자는 **7배**로, 주간 에이전틱 요청은 **9.4배**로 증가했으나 전체 AI 지출은 4월 이후 거의 변동 없음.<br>엔지니어들이 SDLC 전반에 걸쳐 에이전트 스킬 **3,600개** 이상을 만들었고, 스킬은 하루 **30,000회 이상** 실행됨; AI Context Graph는 30개 이상의 사내 시스템에 걸친 노드 **2,400만 개**와 엣지 **8,000만 개**를 통합해, 에이전트가 정보를 찾느라 턴을 낭비하지 않게 함. |
| [Lessons from building a first-pass AI PRD reviewer](https://www.uber.com/us/en/blog/first-pass-prd/) · 📅 5/12/26 | PRD Evaluator는 사람의 검토 이전에 PRD와 연결된 문서, 덱, 회의록, 과거 실험 결과까지 읽음.<br>출력물: 출시 준비도 평가, 항목별 평가, "여기서 시작하라"는 포인터, 각 격차에 대한 바로 붙여넣을 수 있는 수정안. |

*지출 상한: [1인당 토큰 예산](#-1인당-토큰-예산) 참고.*

## 🏢 Zalando

| 출처 | 사실 |
|---|---|
| [Agentic Engineering at Zalando: a snapshot](https://engineering.zalando.com/posts/2026/08/agentic-engineering-at-zalando-a-snapshot.html) (Zalando Engineering Blog) · 📅 8/14/26 | 위험 기반 봇이 저위험으로 분류된 풀 리퀘스트(전체의 **33%**)를 자동 승인, PR 리드타임을 **20~40%** 단축<br>2024년 1월 배포된 LiteLLM 프록시 하나가 소형 Pod 6개에서 월간 사용자 **2,000명**에게 서비스<br>커밋 복잡도가 코딩 에이전트 도입과 함께 뚜렷한 변곡점을 보임 |

## 🏢 Zapier

| 출처 | 사실 |
|---|---|
| [Raising the AI fluency bar for every Zapier hire](https://zapier.com/blog/raising-ai-fluency-bar-in-hiring/) · 📅 3/31/26 | 최상위 숙련도 등급에는 "PM이나 디자이너가 프로덕션 코드를 배포하는 수준까지 끌어올리는 것"이 포함됨.<br>"AI로 작업은 위임할 수 있어도, 책임까지 위임할 수는 없다." |

⬅ [06 근거와 한계](06-evidence-and-limits.md) · [목차로 돌아가기](README.md) · [08 모델](08-models-for-program-management.md) ➡
