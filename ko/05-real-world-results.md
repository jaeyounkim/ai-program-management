# 📈 실제 도입 성과

측정했거나 예상한 수치를 공개한 조직들입니다. 대부분 자체 보고 자료이므로 참고용으로 받아들이세요.

이 그림은 이 문서의 수치를 볼 때 출처별로 무엇을 감안해야 하는지 보여줍니다. 어느 경우든 참고용으로 받아들입니다.

```mermaid
flowchart TD
    Q{"어디서 나온<br/>수치인가?"} -->|"공급업체·고객<br/>사례, 설문"| V["공급업체 보고<br/>또는 자체 보고"]
    Q -->|"후원 연구"| S["얼리어답터만 인터뷰,<br/>순 ROI가 아닌 총가치"]
    Q -->|"정부 보고서"| G["자체 보고<br/>또는 추정치"]
    V --> D["참고용으로 받아들이기"]
    S --> D
    G --> D
```

## 🎯 한눈에 보기

| 성과 | 출처 |
|---|---|
| **13배 ROI**($596,230), 4개월 만에 달성; 수작업 90% 감소 | [Aetna (CVS Health) portfolio governance](https://asana.com/case-study/aetna) · 📅 9/28/26 |
| **46.7%** 소프트웨어 엔지니어링 팀 전반의 평균 시간 절감 | [IDC business value study of Claude Code](https://claude.com/resources/articles/understanding-the-business-value-of-claude-code) · 📅 12/3/26 |
| **1,600,000+건의** 보호관찰 면담 요약, 추산 절감 시간 약 266,667시간 | [UK Ministry of Justice: Justice Transcribe](https://www.gov.uk/government/publications/justice-transcribe/justice-transcribe-data-7-october-2025-to-14-september-2026) · 📅 9/16/26 |
| **85%의** 시간 확보, 중복 결함 정리 품질 90% 향상 | [Atlassian Team '26: Mercedes-Benz](https://www.atlassian.com/blog/company-news/rovo-studio-team-26) · 📅 5/6/26 |
| **90%** 캠페인 설정 시간 단축(2일 → 몇 분) | [COS (H&M Group) in Asana AI Studio](https://asana.com/case-study/cos) · 📄 상시 갱신 문서 |
| **€2.8M+** 연환산 절감액, 3개월 만에 달성 | [Duvo: Rohlik Group with Claude Agent SDK](https://claude.com/customers/duvo) · 📄 상시 갱신 문서 |

## 📑 목차

1. [시간/노력 절감 수치](#-1-시간노력-절감-수치)
2. [기업 전사 도입](#-2-기업-전사-도입)
3. [PMO 및 기획](#-3-pmo-및-기획)
4. [공공 부문](#-4-공공-부문)

## 📊 1. 시간/노력 절감 수치

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "발표된 시간/노력 절감률 (%)"
  x-axis ["IDC", "Duvo", "Mercedes", "Aetna", "COS"]
  y-axis "퍼센트" 0 --> 100
  bar [46.7, 40, 85, 90, 90]
```

| 조직 | 출처와 % 수치의 의미 |
|---|---|
| IDC | [Business value of Claude Code](https://claude.com/resources/articles/understanding-the-business-value-of-claude-code): 소프트웨어 엔지니어링 팀 전반의 평균 시간 절감, 기업 4곳 |
| Duvo | [Rohlik Group with Claude](https://claude.com/customers/duvo): 조달, 공급망, 리테일 전반에서 확보한 팀 역량 |
| Mercedes | [Atlassian Team '26](https://www.atlassian.com/blog/company-news/rovo-studio-team-26): 중복 결함 정리로 확보한 직원 시간 |
| Aetna | [Asana AI Studio case study](https://asana.com/case-study/aetna): 상태 보고 자동화로 줄어든 수작업 |
| COS | [Asana AI Studio case study](https://asana.com/case-study/cos): 캠페인 설정 시간, 거의 2일에서 몇 분으로 단축 |

## 🏢 2. 기업 전사 도입

| 조직 | 측정 결과 |
|---|---|
| **DoorDash** · [Landing projects 3 to 5x faster with Claude Code and Cowork](https://claude.com/customers/doordash-boris-office-hours) (Anthropic Office Hours, CTO Andy Fang) · 📄 상시 갱신 문서 | **3~5배** 더 빠른 프로젝트 완료<br>전사적으로 Claude Code와 Cowork 사용; 전 직원 4,000명이 Cowork 사용 가능<br>자체 보고, 독립적인 벤치마크 없음 |
| **Duvo** · [€2.8M+ annualized savings automating enterprise operations with Claude](https://claude.com/customers/duvo) (Anthropic, Claude Agent SDK) · 📄 상시 갱신 문서 | **€2.8M+** 연환산 절감액, 3개월 만에 달성(Rohlik Group, 리테일)<br>공급업체 협상 기간 한 달 단축, 협상의 약 80%는 처음부터 끝까지 자동화<br>조달, 공급망, 리테일 전반에서 팀 역량 40%+ 확보 |
| **Pictet** · [Wealth manager equips 1,500-person tech arm with Claude Code](https://claude.com/customers/pictet) (Anthropic 고객 사례) · 📄 상시 갱신 문서 | **주 단위가 아닌 시간 단위**: 2주간 3명 투입 예정이던 50개+ 지침(directive) 격차 분석을 몇 시간 만에 완료<br>PM 프로토타입을 1~2주가 아닌 몇 분 만에 제작<br>공급업체 보고 자료 |
| **IDC** · [Understanding the business value of Claude Code](https://claude.com/resources/articles/understanding-the-business-value-of-claude-code) (Anthropic, IDC Business Value Solution Brief #US54962226-BVSB) · 📅 12/3/26 | **46.7%** 소프트웨어 엔지니어링 팀 전반의 평균 시간 절감, 기업 4곳<br>주당 개발자 시간 18.7시간 추가 확보에 해당; 조직당 연간 직원 시간 가치 약 $49.6M(모델 추정)<br>후원 연구, 얼리어답터 인터뷰 기반, 총가치이며 순 ROI 아님 |
| **Jamf** · [89% active usage in 8 weeks with Claude Enterprise](https://claude.com/customers/jamf) (Anthropic 고객 사례) · 📅 11/20/26 | **89%** 활성 사용률, 8주 만에 달성<br>전 16개 부서에서 AI 활용 사례 285건, 그중 98건 완전 구현<br>15명으로 구성된 PM팀인 Enterprise Transformation은 라이선스 사용자의 60%가 스킬 제작자 |
| **KPMG UK** · [AI transformation with ServiceNow](https://www.servicenow.com/customers/kpmg-uk-ai.html) (ServiceNow 고객 사례) · 📅 8/20/26 | **4배 ROI**; AI 활용 사례 22건을 85 영업일 만에 가동<br>티켓 디플렉션(셀프 해결) 목표 30%, 월 약 8,000건의 인시던트 처리<br>AI 경험이 없던 팀이 구축; 절감액이 재협상된 계약의 재원이 됨 |
| **Thrive** · [Thrive scales customer experience with ServiceNow AI, achieving 73% first-contact resolution](https://newsroom.servicenow.com/press-releases/details/2026/Thrive-scales-customer-experience-with-ServiceNow-AI-achieving-73-first-contact-resolution/default.aspx) (ServiceNow Newsroom) · 📅 10/22/26 | **21,000시간**의 수작업 절감<br>최초 접촉 해결률 73%; AI 에이전트가 6개월마다 작업 315,000건+ 라우팅<br>공급업체 보도자료 |
| **The Weather Company** · [The Weather Company reclaims thousands of productive hours with AI Studio](https://asana.com/case-study/the-weather-company) (Asana, 2026 Asana Innovation Awards) · 📄 상시 갱신 문서 | AI 기반 태깅과 자동화로 연간 **2,000+시간**의 생산적 업무 시간 확보<br>상시형(evergreen) 설명 콘텐츠 재사용으로 연간 **45**일의 제작 기간 절감<br>최초 게시 마감일 준수율 **67%** 향상 |
| **Capitec** · [How Capitec uses Claude to safely serve 26 million bank clients](https://claude.com/customers/capitec) (Anthropic 고객 사례) · 📄 상시 갱신 문서 | 콜센터 처리 시간 **약 30%** 단축, 고객 만족도 약 35% 상승: 상담원이 전화를 받기 전에 Capitec Pulse가 고객이 전화한 이유를 파악<br>엔지니어 1명이 Claude Code로 인터넷 뱅킹을 4개월 만에 다시 구축(직원 대상 파일럿), 엔지니어 6명이 안정성과 보안을 보강한 뒤 2026년 11월 정식 가동<br>커밋/PR 양이 약 10배로 증가; 사람이 리뷰하기 전에 Claude가 모든 커밋을 먼저 검사 |
| **SAP** · [Accelerating SAP consulting projects with SAP Joule using Anthropic Claude models on Amazon Bedrock](https://aws.amazon.com/blogs/awsforsap/accelerating-sap-consulting-projects-with-sap-joule-using-anthropic-claude-models-on-amazon-bedrock/) (AWS for SAP 블로그, SAP와 공동 작성) · 📅 1/22/26 | Joule for Consultants로 SAP 컨설팅 프로젝트 수행 속도 **최대 14%** 향상<br>Claude(Bedrock 경유)가 문서 2,500만+건과 12TB 규모의 SAP 지식 베이스를 근거로 답변<br>AWS와 SAP의 공동 블로그, 독립적인 벤치마크 없음 |
| **TELUS** · [TELUS drives enterprise-wide innovation with a Claude-powered AI platform](https://claude.com/customers/telus) (Anthropic 고객 사례) · 📄 상시 갱신 문서 | 전체 인력 57,000명에서 **500,000+시간** 절감, AI 상호작용 1회당 약 40분 절감<br>맞춤형 AI 솔루션 13,000+개를 사내에서 구축; 엔지니어링팀의 코드 출시 속도 30% 향상<br>대규모 생성형 AI 솔루션 47개가 지금까지 $90M+의 효과 창출; 공급업체 보고 자료 |

## 🧭 3. PMO 및 기획

| 조직 | 측정 결과 |
|---|---|
| **Asana** · [AI use is accelerating. So is the gap between companies.](https://openai.com/index/enterprise-ai-in-2027/) (OpenAI 엔터프라이즈 AI 보고서) · 📅 12/15/26 | Asana 엔지니어들은 회사 코드의 업그레이드를 어렵게 만들던 구식 테스트 시스템을 교체하기 위해 최대 **4개**의 Codex 에이전트를 병렬로 사용<br>기존 속도로는 약 **5년** 걸릴 것으로 예상됐지만 Codex로 약 **2주** 만에 마이그레이션 완료<br>특정 고객을 명시한 공급업체(OpenAI) 보고서 |
| **Pyl.Tech** · [How Pyl.Tech automated its project delivery governance with the Gemini agent](https://cloud.google.com/blog/products/ai-machine-learning/how-pyltech-automated-its-project-delivery-governance-with-the-gemini-agent) (Google Cloud 블로그) · 📅 12/14/26 | 첫 3주 만에 프로젝트 마진 **6%** 보호<br>엔지니어링 디렉터가 딜리버리 추적과 타임시트 확인에서 주당 약 8시간 확보<br>BigQuery, Jira, Google Workspace를 포함해 데이터 소스 20개 연동 |
| **Aetna (CVS Health)** · [13x ROI with AI-powered portfolio governance](https://asana.com/case-study/aetna) (Asana AI Studio) · 📅 9/28/26 | **13배 ROI**($596,230), 4개월 만에 달성<br>상태 보고 자동화로 연간 468시간 확보; 수작업 90% 감소<br>Medicaid Strategic PMO가 인력 추가 없이 4배 커진 팀을 흡수 |
| **Bristol Myers Squibb** · [Bristol Myers Squibb accelerates life-changing scientific pursuits with Microsoft AI](https://www.microsoft.com/en/customers/story/27424-bristol-myers-squibb-microsoft-365-copilot) (Microsoft 고객 사례) · 📄 상시 갱신 문서 | RABIT 에이전트를 사용하는 프로젝트 매니저는 시간을 **최대 20%(추정)** 절감<br>포트폴리오 거버넌스 디렉터가 Copilot Studio로 구축: 회의 녹취록을 읽고 리스크와 액션 아이템을 표시<br>공급업체가 발표한 에이전트 1개에 대한 추정치이며, 전사 평균이 아님 |
| **COS (H&M Group)** · [Accelerated campaign production by 90% with an AI-powered workflow in Asana](https://asana.com/case-study/cos) (Asana AI Studio) · 📄 상시 갱신 문서 | **90%** 캠페인 설정 시간 단축(거의 2일 → 몇 분)<br>연간 수작업 2,936시간 제거; 연간 £84,100 상당의 역량 확보<br>공급업체 사례 연구 |
| **Morningstar** · [Saves $600K annually with AI-powered workflows in Asana AI Studio](https://asana.com/case-study/morningstar) (Asana 사례 연구, 2025 Work Innovation Award 수상) · 📄 상시 갱신 문서 | Research 부문 AI 콘텐츠 파이프라인에서 **연간 약 14,976시간** 절감(~$600K)<br>Central Technology팀 연간 1,972 근무일 절감(~$758,600)<br>Retirement 제품팀, 요청 검토 기간 2주 단축 |
| **Faire** · [How Faire connected their work with AI so agents can deliver](https://www.notion.com/customers/faire) (Notion 고객 사례) · 📄 상시 갱신 문서 | **30%+** 더 빠른 연결 워크플로<br>팀들이 주당 평균 9시간 확보<br>공급업체 사례 연구; GTM & Enablement 프로그램 매니저 인용 포함 |
| **Smartsheet 고객사** · [Five customers show what AI-driven planning looks like in practice](https://www.smartsheet.com/content/engage-2026-ai-customer-stories) (Smartsheet, ENGAGE 2026 정리) · 📅 11/6/26 | **1인당 하루 약 30~35분** 절감(Lilly의 아일랜드 Kinsale 사업장)<br>시스템 5개와 구두 상태 보고를 아침 회의 전 갱신되는 실시간 뷰 하나로 대체<br>Compassion International: 2주 걸리던 교차 프로젝트 타임라인 작성을 약 30분으로 단축 |
| **Globo** · [Gemini at Work 2026: Globo speeds up software planning with PlanejaAI](https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026) (Google Cloud 블로그) · 📅 10/8/26 | 에픽 정제와 분기 기획에서 단 한 분기 만에 **127시간** 절감<br>개발 전 계획 정확도 33% 향상; 검증 시간 20분에서 6초로 단축<br>Gemini Enterprise 기반 PlanejaAI 에이전트; 라틴아메리카 최대 미디어 기업, 공급업체 보고 |
| **TPM 252명** · [State of AI for TPMs: what 252 practitioners told us](https://michigoetz.substack.com/p/252-tpms-how-they-use-ai) (TPM Breakdowns 설문) · 📅 7/29/26 | **70%가** AI로 주 2시간+ 절감, 15%는 하루 이상 절감<br>83%가 회의 요약 기능 사용<br>프로그램 간 의존성 관리는 38%가 사용 중이나 57%가 원함 |
| **Atlassian Team '26 고객사** · [Rovo Studio customer results](https://www.atlassian.com/blog/company-news/rovo-studio-team-26) · 📅 5/6/26 | **85%의** 시간 확보, 품질 90% 향상(Mercedes-Benz, 중복 결함 정리)<br>HarperCollins: 수작업 프로젝트 업무가 4분의 1로 감소; Intermedia: 월 50시간+ 절감<br>공급업체 컨퍼런스 요약 |
| **Confluence Agents 고객사** · [How customers are using Confluence Agents to turn knowledge into action](https://www.atlassian.com/blog/confluence/how-confluence-agents-transform-your-business) (Atlassian) · 📅 5/12/26 | **200K+시간**이 2026년 2월 한 달 동안 Confluence Agents로 절감(월간 에이전트 호출 5M+건)<br>Sprout Social의 온보딩 에이전트가 신입 질문의 약 80%에 답변<br>Pythian의 "Progress Tracker" 에이전트가 Jira와 Confluence 데이터로 PM 상태 보고 이메일 초안 작성 |
| **Jira/Rovo 연구** · [How Rovo helps teams start work 30% faster](https://www.atlassian.com/blog/rovo/jira-ai-productivity-how-rovo-helps-teams-start-work-30-percent-faster) · 📅 3/9/26 | **35%** 더 짧은 작업 항목 착수 리드타임<br>In Progress로 이동한 항목 30% 증가; 일반 사용자 기준 28일마다 약 1일 절감<br>45일간 준실험; 공급업체의 자사 제품 연구 |
| **Rovo Dev SDLC 연구** · [The AI-native SDLC is paying off: 19% more PRs and 2 to 3 hours saved per developer per week](https://www.atlassian.com/blog/ai-at-work/ai-native-sdlc-paying-off-per-developer-per-week) (Inside Atlassian) · 📅 5/31/26 | Rovo Dev를 도입한 레포에서 월간 병합된 풀 리퀘스트가 도입하지 않은 유사 레포 대비 **19%** 증가<br>개발자들이 코딩과 리뷰에서 주당 **2~3시간** 절감(40시간 근무의 약 5~7.5%에 해당)<br>도입 규모에 비례해 효과 확대: 레포에서 3~5명이 Rovo Dev를 사용했을 때 PR 처리량이 59~87% 증가 |
| **Indeed** · [Indeed saves $300,000 annually with an AI-powered Global Creative Operations engine](https://asana.com/case-study/indeed) (Asana AI Studio, 2026 Global AI Innovation Partner Award) · 📄 상시 갱신 문서 | 시간 절감과 확보된 역량으로 연간 **$300,000** 절감<br>프로젝트 헌장(charter) 및 사전 조사 자동화로 연간 **1,400시간+의** 고숙련 업무 시간 확보<br>프로듀서들이 상태 보고용 데이터를 수작업으로 추출하는 데 월 13시간을 소비했었음 |
| **FedEx** · [FedEx achieves 9x faster speed-to-market with AI-powered work orchestration](https://asana.com/case-study/fedex) (Asana, 2026 Global Work Innovation Award) · 📄 상시 갱신 문서 | 파편화된 업무 요청 양식 24개+를 하나의 AI 기반 통합 시스템으로 대체해 시장 출시 속도 **9배** 향상<br>영업 지원 브리프 작성에서 연간 1,200시간+ 절감; 경영진 보고에서 연간 300시간+ 확보<br>공급업체 사례 연구 |
| **E.ON Next** · [E.ON Next increases request capacity by 465% with Asana](https://asana.com/case-study/eon-next) (Asana, EMEA Work Innovation Award) · 📄 상시 갱신 문서 | Go-to-Market 요청 처리 역량 **465%** 증가<br>AI Studio로 요청 선별(triage)과 프로젝트 브리프 초안 작성을 자동화해 월 £5.5K 절감<br>AI Studio 확장에 따라 초기 단계 업무 시간과 비용이 추가로 96% 감소할 것으로 전망(예상치, 아직 측정되지 않음) |
| **RBC (Royal Bank of Canada)** · [RBC cuts campaign cycle time with an AI-powered intake engine](https://asana.com/case-study/royal-bank-of-canada) (Asana, 2026 Work Innovation Award, AI Breakthrough 부문) · 📄 상시 갱신 문서 | 캠페인 사이클 타임 **최대 20%** 단축, 요청 접수 처리 속도 최대 50% 향상<br>흩어져 있던 접수 양식 10+개를 5개 사업부의 사용자 800명이 쓰는 워크플로 하나로 통합<br>규제 산업(은행) 도입 사례; 기한이 지난 작업은 AI 규칙이 관리자에게 자동으로 에스컬레이션 |
| **FTMO** · [FTMO saves \$150,000 annually with agentic workflows for fintech operations](https://asana.com/case-study/ftmo) (Asana AI Studio 사례 연구) · 📄 상시 갱신 문서 | 연간 **\$150,000** 절감, 연간 **2,800시간** 확보<br>350명 규모의 핀테크 팀(고객 350만 명, 140개국)이 "자사의 10배 규모 기업과 같은 속도"로 업무 수행<br>AI Studio가 버그 신고를 자동 분류·배정하고, 매입채무(accounts payable) 송장 처리를 자동화 |

## 🏛 4. 공공 부문

이 그림은 표에 있는 정부 보고서 세 건이 절감 시간을 어떻게 구했는지, 그 방식마다 어떤 한계가 있는지 보여줍니다.

```mermaid
flowchart TD
    A["정부 보고서 세 건의<br/>시간 절감"] --> S["이용자 자체 보고:<br/>UK Home Office, UK DWP"]
    A --> E["면담 건당 추산:<br/>UK Ministry of Justice"]
    S --> S2["라이선스가 무작위로<br/>배정되지 않음"]
    E --> E2["오류율이나 품질 지표는<br/>공개되지 않음"]
```

| 조직 | 측정 결과 |
|---|---|
| **UK Home Office** · [M365 Copilot evaluation report](https://www.gov.uk/government/publications/m365-copilot-evaluation-report/m365-copilot-evaluation-report) (정부 공식 보고서) · 📅 12/15/26 | 최종 설문에서 **주당 1시간 42분** 절감; 36%는 2시간 넘게 절감(라이선스 10,000개 규모 파일럿, 2025년 12월 중순까지의 데이터)<br>일지 조사(diary study): 기획 작업은 평균 46분, 프레젠테이션은 58분 절감<br>자체 보고 기반; 라이선스 보유자의 4분의 1만 설문에 한 번이라도 응답했고 배정은 무작위가 아니었음 |
| **UK Ministry of Justice** · [Justice Transcribe meeting-summarization data](https://www.gov.uk/government/publications/justice-transcribe/justice-transcribe-data-7-october-2025-to-14-september-2026) (정부 공식 투명성 데이터, HMPPS Probation Service) · 📅 9/16/26 | **1,600,000+건의** 보호관찰 면담 요약(2025년 10월 7일~2026년 9월 14일)<br>건당 약 10분 절감 추산, 총 약 266,667시간으로 추산<br>공식 통계가 아닌 예시적 추정치; 오류율이나 품질 지표는 공개되지 않음 |
| **UK DWP** · [Evaluation of the Microsoft 365 Copilot trial](https://www.gov.uk/government/publications/an-evaluation-of-dwps-microsoft-copilot-365-trial/an-evaluation-of-dwps-microsoft-365-copilot-trial) (정부 공식 보고서) · 📅 1/29/26 | 평균 **하루 19분** 절감(중앙 사무직원 3,549명, 2024년 10월~2025년 3월)<br>가장 큰 절감: 정보 검색(26분), 이메일 작성(25분)<br>공급업체 사례보다 독립적이지만, 라이선스가 무작위 배정되지 않았고 시간은 자체 보고 기반 |

⬅ [04 커넥터](04-connectors-mcp-and-skills.md) · [목차로 돌아가기](README.md) · [06 근거와 한계](06-evidence-and-limits.md) ➡
