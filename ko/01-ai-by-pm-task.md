# 🗂 PM 작업별 AI

벤더가 아니라 PM이 수행해야 할 업무 기준으로 정리한 최고의 공개 자료입니다. 아래 표는 작업별 첫 번째 선택지를 표시한 것이며, 한 섹션 안의 순서는 순위를 뜻하지 않습니다. 다른 페이지에서 이미 다룬 항목은 반복하지 않고 링크로 연결했습니다. 무엇을 AI에 맡겨야 할지 모르겠다면 [위임 맵](00-ai-era-project-management.md#-4-ai에게-맡길-것-위임-맵)을 참고하세요.

아래 그림은 어디서부터 볼지 보여 줍니다. 필요한 것에 맞는 갈래를 따라가면 됩니다.

```mermaid
flowchart TD
  Q{"무엇이 필요합니까?"}
  Q -->|"작업에 맞는 도구"| A["아래 표의<br/>첫 번째 선택지 보기"]
  Q -->|"레시피"| B["02 페이지<br/>실무자 워크플로 열기"]
  Q -->|"AI에 맡길 일"| C["00 페이지의<br/>위임 맵 보기"]
```

## 🎯 한눈에 보기: 작업별 최우선 선택

| PM 작업 | 먼저 볼 자료 |
|---|---|
| 📐 [계획 수립 및 일정 관리](#-1-계획-수립-및-일정-관리) | [Motion: AI Task Manager](https://www.usemotion.com/features/ai-task-manager) |
| 🔢 [추정](#-2-추정) | [EstimAI: AI Story Point Estimator (Atlassian Marketplace)](https://marketplace.atlassian.com/apps/2215915680/estimai-ai-story-point-estimator) |
| ⚠ [리스크 및 RAID 관리](#-3-리스크-및-raid-관리) | [RAIDLOG.com: AI-powered RAID log](https://raidlog.com/ai/) |
| 📣 [상태 및 경영진 보고](#-4-상태-및-경영진-보고) | [AI Prompt Library for Project Managers: Status Reporting](https://projectmanager.co/ai/prompts) |
| 🗣 [이해관계자 커뮤니케이션](#-5-이해관계자-커뮤니케이션) | [RACI for AI Agents: Why Nobody Uses the Veto](https://projectprofitsystem.substack.com/p/raci-gap-ai-agents) |
| 🎙 [회의: 안건, 회의록, 액션 아이템](#-6-회의-안건-회의록-액션-아이템) | [Copilot vs Gemini vs Zoom AI Companion: Who Sees Notes?](https://www.laxis.com/blog/built-in-ai-meeting-notes-compared/) |
| 📋 [요구사항 및 PRD](#-7-요구사항-및-prd) | [Productboard: The Best AI Tools for Writing Product Specs, Ranked and Tested](https://www.productboard.com/blog/ai-tools-for-writing-product-specs/) |
| 👥 [리소스 및 가용량(capacity) 계획](#-8-리소스-및-가용량capacity-계획) | [Smartsheet: The 9 Best Capacity Planning Software in 2026](https://www.smartsheet.com/content/best-capacity-planning-software) |
| 🔗 [의존성 추적](#-9-의존성-추적) | [Teamhood: 13 Best Dependency Management Tools in 2026](https://teamhood.com/project-management/project-management-software-with-dependencies/) |
| 🔁 [변경 요청](#-10-변경-요청) | [AI for Change Request Analysis and Impact Assessment](https://projectmanagementformula.com/ai-change-request-analysis-impact/) |
| 🔄 [회고 및 교훈](#-11-회고-및-교훈) | [TeamRetro: AI in Agile Project Management, What Teams Need to Know](https://www.teamretro.com/blog/ai-agile-project-management/) |
| 🎯 [OKR 및 포트폴리오 우선순위 설정](#-12-okr-및-포트폴리오-우선순위-설정) | [Planisware: Top 8 OKR and Strategy Execution Tools for 2026](https://planisware.com/resources/planisware-hub/okr-strategy-execution-software) |
| 📑 [조달, RFP, 벤더 관리](#-13-조달-rfp-벤더-관리) | [Glean: Top 7 AI Tools for Streamlining RFP Responses in 2026](https://www.glean.com/perspectives/top-7-ai-tools-for-streamlining-rfp-responses-in-2026) |
| 🛡 [거버넌스 및 PM을 위한 책임 있는 AI 규칙](#-14-거버넌스-및-pm을-위한-책임-있는-ai-규칙) | [PMI: The Standard for AI in Portfolio, Program and Project Management](https://www.globalprojectleader.co.uk/2026/06/pmi-releases-first-global-standard-for-applying-ai-in-project-management/) |
| ✍ [PM을 위한 프롬프트 라이브러리 및 템플릿](#-15-pm을-위한-프롬프트-라이브러리-및-템플릿) | [aj-geddes: Project Management AI Prompts](https://aj-geddes.github.io/useful-ai-prompts/categories/project-management/) |

## 📑 목차

1. [계획 수립 및 일정 관리](#-1-계획-수립-및-일정-관리)
2. [추정](#-2-추정)
3. [리스크 및 RAID 관리](#-3-리스크-및-raid-관리)
4. [상태 및 경영진 보고](#-4-상태-및-경영진-보고)
5. [이해관계자 커뮤니케이션](#-5-이해관계자-커뮤니케이션)
6. [회의: 안건, 회의록, 액션 아이템](#-6-회의-안건-회의록-액션-아이템)
7. [요구사항 및 PRD](#-7-요구사항-및-prd)
8. [리소스 및 가용량(capacity) 계획](#-8-리소스-및-가용량capacity-계획)
9. [의존성 추적](#-9-의존성-추적)
10. [변경 요청](#-10-변경-요청)
11. [회고 및 교훈](#-11-회고-및-교훈)
12. [OKR 및 포트폴리오 우선순위 설정](#-12-okr-및-포트폴리오-우선순위-설정)
13. [조달, RFP, 벤더 관리](#-13-조달-rfp-벤더-관리)
14. [거버넌스 및 PM을 위한 책임 있는 AI 규칙](#-14-거버넌스-및-pm을-위한-책임-있는-ai-규칙)
15. [PM을 위한 프롬프트 라이브러리 및 템플릿](#-15-pm을-위한-프롬프트-라이브러리-및-템플릿)

## 📐 1. 계획 수립 및 일정 관리

Microsoft의 Planner Agent(워크백 계획, 상태 보고서, 작업 실행)는 [03](03-built-in-agents.md)에서 이미 다루었으니 그쪽을 참고하세요.

| 자료 | 주요 내용 |
|---|---|
| [Atlassian: Team '26 founder update, Agents in Jira reaches general availability](https://www.atlassian.com/blog/company-news/founder-update-team-26) · 📅 5/6/26 | Agents in Jira가 정식 출시(GA)됨: AI 에이전트가 Jira 이슈를 배정받고, 댓글에서 @멘션되며, 상태 변경 시 자동으로 작업에 투입되고, 모든 작업이 전체 감사 추적(audit trail)에 기록됨<br>사전 구축된 에이전트로 에픽을 작업 항목으로 분해하는 Work Item Planner와 자동화 규칙으로 차단된 작업을 표시하는 Blocker Checker가 포함됨<br>Rovo 사용 현황: 포춘 500대 기업의 **75%**, Atlassian 엔터프라이즈 고객의 **90%** 이상이 사용하며, 지난 한 달간 Rovo 지원 작업이 **1,400만 건** 발생 |
| [Atlassian: Usage-based pricing, AI value with predictability and control](https://www.atlassian.com/blog/company-news/expanded-usage-based-pricing) · 📅 9/1/26 | Rovo AI 에이전트 사용량(Agents in Jira 포함)에 대한 사용량 기반 과금이 **12/3/26**부터 시작: 조직별로 월간 크레딧 할당량을 공동으로 제공하며, 초과분은 관리자가 지출 한도를 설정하지 않는 한 **크레딧당 $0.01(1,000개당 $10)로** 과금<br>사용자당 월간 할당량은 플랜에 따라 다름: Standard **25크레딧**, Premium **70크레딧**, Enterprise **150크레딧**. 조직 전체가 공동으로 쓰며, 매월 새로 채워지고 이월되지 않음([Atlassian: How Rovo credits work](https://support.atlassian.com/rovo/docs/rovo-usage-limits/))<br>기본 AI 상호작용은 과금 이벤트당 **10크레딧**이며, Rovo Search, 인라인 요약, 커넥터 색인(indexing)은 계속 무료이고 한도도 없음 |
| [Asana: AI Teammates, Agents Ready to Work with Your Team](https://asana.com/resources/ai-teammates-overview) · 📅 3/17/26 | 전문화된 에이전트가 별도의 채팅 탭이 아니라 Asana 워크플로 내부에 상주하며, Work Graph를 읽어 작업, 의존성, 승인, 인계(handoff) 전반의 맥락을 공유함<br>마케팅, IT, 운영(Ops)을 위한 **기본 제공 에이전트 21개**가 3/17/26 기준으로 제공되었고(10/22/26 기준 **30개 이상**, [03](03-built-in-agents.md#-1-업무-관리) 참고), 커스텀 Teammate를 만드는 노코드 빌더도 제공<br>Morningstar 사례 연구: 사람이 **1~2주 정도** 걸리던 전략 분석 작업을 AI Teammate가 **몇 시간 만에** 완료 |
| [Motion: AI Task Manager](https://www.usemotion.com/features/ai-task-manager) · 📄 상시 갱신 문서 | [가격](https://www.usemotion.com/pricing): Pro AI **좌석당 월 $19**, Business AI 좌석당 월 $29, 연간 결제 기준, 무료 체험 제공<br>우선순위, 마감일, 의존성에 따라 작업을 자동으로 일정에 배치하며, **하루에도 수백 번씩 재최적화**<br>[작업 A를 작업 B의 차단자(blocker)로 설정](https://www.usemotion.com/help/project-management/task/task-scheduling-faq)하면 Motion이 항상 작업 A를 먼저 배치 |
| [Reclaim.ai (from Dropbox): Smart Meetings and AI Tasks](https://reclaim.ai/features/smart-meetings) · 📄 상시 갱신 문서 | [**무료~좌석당 월 $22**](https://reclaim.ai/pricing)(연간 결제), [2024년 8월 Dropbox에 인수](https://reclaim.ai/blog/dropbox-acquires-reclaim)<br>[4단계 우선순위 체계](https://help.reclaim.ai/en/articles/4292868-using-priorities-to-control-how-tasks-get-scheduled)(P1 Critical~P4 Low)로 마감일 전에 캘린더 시간을 자동으로 블록하고, [긴 작업은 여러 세션으로 분할](https://reclaim.ai/features/tasks)<br>[MCP를 지원](https://help.reclaim.ai/en/articles/17507556-mcp-overview-use-reclaim-in-your-ai-tools)하여 Claude, ChatGPT 등 모든 MCP 클라이언트가 일정을 읽고 변경 가능 |
| [PathHub AI: Critical Path Method, 2026 guide](https://pathhub.ai/en/knowledge/critical-path.html) · 📅 2/17/26 | 평이한 자연어로 쓴 프로젝트 설명만으로 의존성과 단계별 소요 기간을 계산하여 수작업 네트워크 다이어그램 작성을 건너뜀<br>설명만으로 기간을 추정하면서 단계, 작업, 순서를 생성 |
| [monday.com: How project management teams use monday AI agents](https://monday.com/blog/ai-agents/how-project-management-teams-use-monday-ai-agents/) · 📅 8/30/26 | PM 업무를 위한 기본 제공 에이전트로 의존성을 매핑하고 막힌 작업 체인을 지연 전에 드러내는 Dependency and Risk Mapper, 팀 가용량을 바탕으로 전체 계획(작업, 담당자, 마일스톤)을 작성하는 Project Planner가 있음<br>모든 에이전트 작업은 기록되고 권한으로 통제되며, 실제 적용 전 시뮬레이션 모드에서 테스트 가능<br>AI 에이전트가 연동뿐 아니라 사람과 나란히 직접 가입하고 작동하도록 한 monday.com의 [3/11/26 플랫폼 전환](https://monday.com/newsroom/announcements/welcomes-ai-agents)에 따른 것 |
| [Critical path method (CPM): steps, float, examples](https://asana.com/resources/critical-path-method) · 📅 2/14/26 | AI 스케줄러가 이제 자동화하는 여유 시간(float)과 임계 경로(critical path) 계산을 실무자 관점에서 설명하는 안내서. AI 결과물을 검증할 때 비교 기준이 되는 AI 미사용 기준선으로 유용함 |

## 🔢 2. 추정

| 자료 | 주요 내용 |
|---|---|
| [EstimAI: AI Story Point Estimator (Atlassian Marketplace)](https://marketplace.atlassian.com/apps/2215915680/estimai-ai-story-point-estimator) · 📄 상시 갱신 문서 | **무료**, 본인의 OpenAI 또는 Anthropic API 키를 사용<br>Jira 이슈, 하위 작업, 디자인 스크린샷, Figma 프레임, 연결된 Confluence 스펙, 그루밍 노트를 읽고 추론 과정을 보여주며 추정<br>팀별 완료 작업 이력에 맞춰 보정되며, 단일 이슈와 Epic 추정 모드를 지원하고 Jira에 원클릭으로 반영 |
| [LLMs for agile effort estimation: a post-mortem study](https://link.springer.com/article/10.1007/s00766-026-00463-y) (Requirements Engineering) · 📅 6/2/26 | **12개 사용자 스토리**에 대한 **LLM 10개 대 개발자 42명** 비교: 실제 공수 대비 사람과 여러 LLM의 정확도가 비슷함<br>일부 소형 모델(파라미터 40억~80억 개)은 일관성 없는 패턴을 보임: 추론 능력보다 모델 크기가 더 중요했음 |
| [Story Point Estimation Using Large Language Models (arXiv)](https://arxiv.org/html/2603.06276v1) · 📅 3/6/26 | **제로샷(zero-shot) LLM이 데이터의 80%로 학습된 지도학습 딥러닝 모델을 능가**, 4개 LLM과 16개 소프트웨어 프로젝트 전반에서 확인<br>퓨샷 프롬프팅(몇 개의 예시 제공)으로 예측이 더 개선됨<br>비교 판단(어느 항목이 더 많은 노력을 요하는지)은 스토리 포인트를 직접 예측하는 것보다 LLM에게 더 쉽지 않음 |
| [AI for Project Estimation: a 2026 guide](https://doitify.com/technology/ai-for-project-estimation/) · 📅 8/13/26 | **평균 약 30%의 공수 초과**가 추정 도구가 발전해도 수십 년간의 연구에서 계속 나타남<br>가장 유용한 활용: 과거 데이터 기반 유사 사례 추정, 속도(velocity) 기반 스프린트 예측, 몬테카를로 기간 범위<br>경험칙: 좋은 AI 추정치는 단일 숫자가 아니라 가정을 명시한 범위 |

## ⚠ 3. 리스크 및 RAID 관리

| 자료 | 주요 내용 |
|---|---|
| [RAIDLOG.com: AI-powered RAID log](https://raidlog.com/ai/) · 📄 상시 갱신 문서 | AI 리스크 생성기가 간단한 프로젝트 설명만으로 추천 리스크 목록을 제안하며, 각 리스크에 예상 영향, 발생 가능성, 권장 대응 조치를 포함<br>벤더는 AI가 생성한 리스크가 체계적인 리스크 계획을 대체하는 것이 아니라 팀이 확장해야 할 출발점이라고 명시함 |
| [Atlassian: Assess potential risks to your changes with Ops Expert](https://support.atlassian.com/jira-service-management-cloud/docs/assess-potential-risks-to-your-changes-with-rovo-ops/) · 📄 상시 갱신 문서 | AI 리스크 평가(Rovo 기반, 이전 명칭 "Rovo Ops")는 Jira Service Management **Premium 및 Enterprise** 플랜에서만 제공<br>기술적, 운영적 리스크 차원을 모두 다루며 전체 리스크 수준(**Low, Medium, High**)을 정하고 서술형 요약과 신뢰도 점수를 함께 제공<br>**최근 90일** 이내 동일 서비스에서 거부된 변경 건을 리스크 상승 신호로 표시 |
| [RAID in Project Management: Why It Matters and How AI Is Changing It](https://taskray.com/blog/raid-project-management-ai/) · 📅 5/31/26 | AI가 RAID를 정적인 추적 문서에서 동적인 운영 인텔리전스 계층으로 전환시킨다고 설명: AI 시스템이 우려 사항을 실시간으로 드러내고, 기존 RAID 프로세스로는 규모에 맞춰 효과적으로 제공할 수 없었던 예측 기능을 추가 |

```mermaid
flowchart TD
  A["Jira Service Management의 변경 요청<br/>(Premium 또는 Enterprise 플랜)"] --> B["Ops Expert가 변경의 리스크 평가"]
  B --> C["기술적 리스크"]
  B --> D["운영적 리스크"]
  C --> E["전체 리스크 수준: Low / Medium / High<br/>서술형 요약과 신뢰도 점수 포함"]
  D --> E
  E --> G["변경 관리자가 검토 후 결정"]
```

레시피: [02 실무자 워크플로](02-practitioner-workflows.md)

## 📣 4. 상태 및 경영진 보고

| 자료 | 주요 내용 |
|---|---|
| [AI Prompt Library for Project Managers: Status Reporting](https://projectmanager.co/ai/prompts) · 📄 상시 갱신 문서 | 그대로 복사해 쓸 수 있는 "Weekly Status Report" 프롬프트: 일정/예산 편차, 마일스톤, 미해결 이슈, 대기 중인 의사결정을 입력하면 RAG(Red/Amber/Green) 등급이 매겨진 구조화된 경영진 보고서를 받음<br>보고서 구성: Overall Status, Accomplishments, Schedule/Budget Summary, Open Issues, Risks, Decisions Needed, Next Period Priorities<br>리스크 식별, 이해관계자 커뮤니케이션, 범위 문서화, 회의 관리, 리소스 분석 프롬프트도 다룸 |
| [Smartsheet: new AI agents and Agentic Workflows at ENGAGE 2026](https://www.smartsheet.com/content-center/news/smartsheet-adds-new-ai-agents-integrations-and-security-advancements-engage) · 📅 11/4/26 | Agentic Workflows는 주간 프로젝트 요약이나 리스크 및 의존성 점검 같은 평이한 말의 요청을 스스로 결과를 전달하는 **반복 작업**으로 전환함<br>Creation Agent는 목표를 바탕으로 시트, 대시보드, 보고서, 자동화를 구축함; Integration Agent는 아직 얼리 액세스 단계 |
| [SWARECO: Building an AI project manager on Claude Managed Agents](https://www.swareco.com/blog/ai-project-manager-claude-managed-agents) · 📅 9/17/26 | 직접 구축한 사례: 에이전트가 Jira 티켓을 업데이트하고, 딜리버리 관련 질문에 답하며, **평일 아침마다** 상태 업데이트를 게시함. **536줄**의 Ruby 코드로 지원<br>교훈: 요약을 건네주는 대신 에이전트가 Slack 스레드를 직접 읽게 할 것; 세션당 지출 상한을 둘 것 |
| [ServiceNow: AI-Generated Project Status Reports](https://www.servicenow.com/community/spm-articles/ai-status-reports-generate-complete-project-status-report-with/ta-p/3517292) · 📅 3/31/26 | 실시간 Strategic Portfolio Management 프로젝트 데이터를 분석해 완전한 상태 보고서를 생성<br>커스텀 계산을 기반으로 한 예측 RAG 상태 지표와 경영진 요약을 포함 |
| [Microsoft Support: Generate automatic status reports with Planner Agent](https://support.microsoft.com/en-us/planner/copilot/generate-automatic-status-reports-with-planner-agent) · 📄 상시 갱신 문서 | 계획(plan)이 Microsoft 365 그룹과 공유되어 있고 **최소 10개의 작업**이 있어야 Reports 탭이 보고서를 생성함<br>보고서 구성은 Executive Summary, Risks and Blockers, Achievements를 포함하며, 길이는 Concise, Standard, Detailed 중 선택<br>결과물은 직접 편집 가능한 Loop 캔버스로 열리며, 계획별로 **가장 최근에 생성된 보고서 10개**가 보관됨 |

레시피: [02 실무자 워크플로](02-practitioner-workflows.md)

## 🗣 5. 이해관계자 커뮤니케이션

| 자료 | 주요 내용 |
|---|---|
| [RACI for AI Agents: Why Nobody Uses the Veto](https://projectprofitsystem.substack.com/p/raci-gap-ai-agents) (Dieter Zibert) · 📅 9/1/26 | 에이전트는 Responsible은 될 수 있어도 **Accountable은 절대 될 수 없다**는 PMI의 원칙을 바탕으로 함: 사람의 승인이 반드시 이뤄져야 하는 정확한 지점을 지정할 것(이해관계자 업데이트의 경우 **발송 전**)<br>팀이 담당할 사람과 멈춤 지점을 지정하지 못하면, 에이전트는 샌드박스(sandbox)에서 초안만 작성하고 실제 워크플로에서는 실행하지 않음<br>리스크에 따라 검토 수준을 구분: 외부로 나가거나 비용이 큰 결과물은 항상 멈추고, 일상적인 결과물은 표본 검토하며 실수가 반복되면 표본을 확대 |

## 🎙 6. 회의: 안건, 회의록, 액션 아이템

회의 녹취 및 회의록(화자 식별, 로컬 대 클라우드)에 어떤 모델이 가장 적합한지는 [08](08-models-for-program-management.md#-b11-회의-메모와-회의록)을 참고하세요.

| 자료 | 주요 내용 |
|---|---|
| [Copilot vs Gemini vs Zoom AI Companion: Who Sees Notes?](https://www.laxis.com/blog/built-in-ai-meeting-notes-compared/) · 📅 11/16/26 | Microsoft 365 Copilot 애드온 **사용자당 월 $30**(연간 결제, Business $21, 12/31/26까지 프로모션 $18), Teams Premium $10은 Copilot 채팅 없이 요약본만 제공, Zoom AI Companion은 유료 Workplace Pro 이상에서 무료<br>설정 중심 비교: Gemini의 노트는 기본적으로 초대된 내부 참석자에게 공개, Zoom 요약본은 항상 호스트와 지정된 수신자에게 전달, Copilot은 본인 채팅은 비공개로 유지하되 공유 요약본은 라이선스를 가진 초대 참석자에게 공개<br>플랫폼별 관리자 끄기 옵션 문서화: Teams 관리자 센터, Google 관리자 콘솔, Zoom 관리자 센터 |
| [Google Workspace: "Take notes for me" and transcripts expand to 25 languages](https://workspaceupdates.googleblog.com/2026/12/take-notes-for-me-and-meeting-transcripts-in-Google-Meet-expand-to-25-languages.html) · 📅 12/8/26 | Google Meet의 회의록, 전사본, 녹화 자막이 각 기능이 지원되는 웹, 모바일, Meet 하드웨어에서 **8개에서 25개 언어**로 확대됨<br>새로운 관리자 제어 항목은 없음: Gemini for Meet이 활성화된 대상 에디션에서는 "Take notes for me"가 **기본적으로 켜진** 상태로 유지되므로 설정을 확인할 것 |
| [Evaluating AI Meeting Summaries with a Reusable Cross-Domain Pipeline](https://arxiv.org/abs/2604.21345) (arXiv) · 📅 4/23/26 | **회의 114건**, 모델 3개: 최고 평균 정확도는 **0.583**(gpt-4.1-mini)이었고, 정확도 차이는 통계적으로 유의하지 않았음<br>완전성(**0.886**)과 커버리지(**0.942**)는 gpt-5.1이 가장 높았음: 요약은 누락뿐 아니라 정확성도 검토할 것 |
| [Granola vs Otter vs Fireflies for Meeting Notes in 2026](https://nemosapp.com/tools/granola-vs-otter-vs-fireflies-2026/) · 📅 5/22/26 | **Granola 월 $18**: 회의에 봇이 참여하지 않고 기기 내에서 녹음 및 전사 처리, 직접 메모를 입력하면 AI가 빈 곳을 채움<br>**Otter.ai** 월 300분까지 무료, 이후 월간 결제 시 사용자당 Pro $16.99, Business $30, 연간 결제 시 사용자당 월 Pro $8.33, Business $19.99([Otter 가격](https://otter.ai/pricing) · 📄 상시 갱신 문서): 실시간 공유 전사본과 유료 플랜에서의 캘린더 봇 제공<br>**Fireflies.ai** 제한적 무료, Pro 사용자당 $10, Business 사용자당 $19: 캘린더 봇이 요약본을 Salesforce, HubSpot, Notion, Slack으로 전송 |
| [Otter.ai 제품 페이지](https://otter.ai/) · 📄 상시 갱신 문서 | 단순한 메모 도구를 넘어 "대화형 지식 엔진(Conversational Knowledge Engine)"을 표방: Otter AI Chat이 과거의 모든 회의와 연결된 앱을 검색해 질문에 답하고 후속 조치와 보고서 초안을 작성 |
| [Granola 제품 페이지](https://www.granola.ai/) · 📄 상시 갱신 문서 | 컴퓨터 오디오만으로 녹음하며(회의 봇 없음), Zoom, Google Meet, Teams 등 모든 회의 앱에서 작동<br>MCP 인터페이스를 추가해 다른 AI 도구와 에이전트가 회의 컨텍스트를 활용할 수 있도록 함 |

레시피: [02 실무자 워크플로](02-practitioner-workflows.md)

## 📋 7. 요구사항 및 PRD

| 자료 | 주요 내용 |
|---|---|
| [Productboard: The Best AI Tools for Writing Product Specs, Ranked and Tested](https://www.productboard.com/blog/ai-tools-for-writing-product-specs/) · 📅 6/2/26 | 이 분야를 세 범주로 구분: PRD 생성기(템플릿형, 가이드형), 프롬프트로 맞춤화한 범용 AI 작성 어시스턴트, 조직 기억을 유지하는 PM 전용 에이전트<br>자사 도구인 Productboard Spark는 "Guided Jobs"로 PM이 PRD 작성을 단계별로 진행하도록 안내하고, 생성된 각 요구사항의 출처와 근거를 보여줌<br>재사용할 만한 평가 기준: 출력 품질과 PM 특화 구조, 세션 간 컨텍스트 유지, Jira/Notion/Confluence 네이티브 연동, SOC 2/SSO/데이터 학습 정책, 가격과 팀 확장성 |
| [Figr: 5 Best AI PRD Generators for Product Teams in 2026](https://figr.design/blog/ai-prd-generator) · 📅 4/5/26 | 빠른 선택: 유연한 초안 작성에는 ChatGPT 또는 Claude, PRD 전용 워크플로에는 ChatPRD, 제품 지식이 Notion에 있다면 Notion AI, PRD가 기존 제품/사용자 플로/프로토타입과 계속 연결되어야 한다면 Figr<br>권장 5단계 워크플로: 근거와 가정을 분리, 글을 쓰기 전에 모델에게 빠진 부분을 질문, 문서와 함께 플로를 생성, 디자인 및 엔지니어링과 함께 검토, 의사결정을 PRD와 계속 연결 유지 |

- Productboard Spark와 Figr(위)는 PRD 전용 선택지입니다. Jira 사용자 스토리와 백로그 항목은 [03](03-built-in-agents.md)을 참고하세요.

## 👥 8. 리소스 및 가용량(capacity) 계획

| 자료 | 주요 내용 |
|---|---|
| [Resource Guru: Your AI can now make changes](https://resourceguruapp.com/blog/product-updates/mcp-write) · 📅 12/14/26 | ChatGPT, Claude 등 MCP 도구가 이제 질문에 답할 뿐 아니라 작업 예약, 이동, 분할과 휴가 기록도 가능; **모든 플랜에 포함**(Gantt 차트와 시간 기록은 상위 요금제 필요)<br>관리자는 Off, Read Only, Read and Make Changes 중 선택; 출시 이후 생성된 계정은 **변경이 허용된 상태로 시작**<br>AI는 사용자 본인의 권한만 가지며, 삭제와 이메일을 미리 보여 주고, 예약 변경을 기록 |
| [Smartsheet: The 9 Best Capacity Planning Software in 2026](https://www.smartsheet.com/content/best-capacity-planning-software) · 📅 4/14/26 | 확인해야 할 기능 세트를 정의: 가용량 규칙(근무 시간, 시간대, 휴가), 비율 또는 시간 단위의 배정/예약, 초과/부족 배정을 조기에 표시하는 활용률 뷰, 역할·스킬 기반 인력 배치, 시나리오 계획<br>후보로 Float(드래그 앤 드롭, 휴가 반영), Forecast(인력 배치 및 업무량 균형), Kantata와 Scoro(마진과 연계된 활용률), Saviom(스킬 기반 시나리오 테스트)를 제시 |
## 🔗 9. 의존성 추적

| 자료 | 주요 내용 |
|---|---|
| [Teamhood: 13 Best Dependency Management Tools in 2026](https://teamhood.com/project-management/project-management-software-with-dependencies/) · 📅 10/24/26 | Teamhood와 ClickUp은 다른 프로젝트에 속한 작업 간 의존성을 지원하며, 선행 작업이 지연되면 후행 작업의 날짜가 자동으로 이동함(Teamhood에서는 **되돌리기 한 번으로 전체 이동을 복원** 가능)<br>monday.com은 Enterprise 플랜에서만 프로젝트 간 의존성을 지원하며 날짜 충돌을 빨간색으로 표시; Asana는 프로젝트 간 "blocked by"를 지원하지만 날짜 이동 여부는 문서화하지 않음<br>지연/선행 시간, 주말·공휴일 건너뛰기, float을 포함한 임계 경로를 도구별로 비교하여, AI의 "자동 재일정" 주장을 신뢰하기 전에 확인할 유용한 체크리스트 제공 |
| [Major: Governed AI agents for project management](https://www.major.build/blog/ai-agents-project-management) (벤더) · 📅 9/29/26 | 의존성 점검: 해결되지 않은 선행 조건을 **후속 작업이 시작되기 전에** 관련 작업 이름과 함께 표시<br>스냅샷, 변경 비교(diff), 임곗값은 일반 코드로 관리하고, 모델은 차단 요인을 암시할 수 있는 댓글과 초안 작성에만 사용<br>읽기 및 초안 작성 권한으로 시작; 범위, 일정, 인력 변경은 지정된 승인자가 승인 |
## 🔁 10. 변경 요청

| 자료 | 주요 내용 |
|---|---|
| [ONES: How to Use AI-Assisted Change-Impact Analysis While Keeping Approval With Human Reviewers](https://ones.com/blog/how-to-use-ai-assisted-change-impact-analysis-while-keeping-requirements-approval-decisions-with-human-reviewers-in-2026/) · 📅 12/2/26 | 그대로 적용 가능한 **8단계** 검토 워크플로: 승인된 기준선 설정, 관계 확인, AI가 변경 사항 요약, 후보 영향 목록 작성, 전문가가 각 후보 검증, 미해결 항목 처리, 사람 승인자가 결정하고 근거를 기록하도록 증거 제출, 이후 영향받는 계획, 작업, 테스트 업데이트<br>계정 잠금 요구사항 변경 사례로 전체 검토 과정을 설명하고, 흔한 실패 유형(잘못된 리비전 요약, 누락된 의존성, AI에게 승인을 요청하는 경우) 문제 해결 목록도 포함 |
| [ClickUp: A Major ClickUp Launch Brings Video Creation, Personal Software, and Workflows](https://clickup.com/news/clickup-epic-ai-release) · 📅 11/19/26 | 에이전트 워크플로를 통해 팀은 Brain² 또는 Super Agent가 따르는 단계를 정의할 수 있으며, **필요한 검토와 사람의 승인을 포함해** 프로세스가 계속 진행되기 전에 거치도록 할 수 있습니다<br>각 실행은 결과물, 각 단계에 걸린 시간, 사용된 AI Credits를 기록으로 남겨 팀이 이전 실행 내역을 확인할 수 있습니다<br>워크플로는 미리 만들어진 블루프린트에서 시작하거나 특정 작업에 맞게 구성할 수 있습니다 |
| [AI for Change Request Analysis and Impact Assessment](https://projectmanagementformula.com/ai-change-request-analysis-impact/) · 📅 4/9/26 | PM이 변경 사항을 변경 통제 위원회(change control board)에 제시하기 전 수작업으로 재계산하는 대신, AI가 제안된 변경 사항을 현재 예산 및 일정과 대조하여 비용/일정 영향을 자동으로 추정하는 방식을 설명 |
```mermaid
flowchart TD
  A[승인된 버전과 제안된 버전 비교] --> B[관련 요구사항, 설계, 작업, 테스트가 연결되어 있는지 확인]
  B --> C[AI가 변경 사항을 요약하고 후보 영향을 제안]
  C --> D[전문가가 근거와 함께 각 후보를 확인됨, 영향 없음, 미해결 중 하나로 표시]
  D --> E[모든 미해결 항목에 담당자 지정]
  E --> F{사람 승인자가 결정, 근거 기록}
  F --> G[영향받는 계획, 작업, 테스트 업데이트]
```

단계 출처: [ONES: AI-assisted change-impact analysis](https://ones.com/blog/how-to-use-ai-assisted-change-impact-analysis-while-keeping-requirements-approval-decisions-with-human-reviewers-in-2026/) · 📅 12/2/26

## 🔄 11. 회고 및 교훈

| 자료 | 주요 내용 |
|---|---|
| [TeamRetro: AI in Agile Project Management, What Teams Need to Know](https://www.teamretro.com/blog/ai-agile-project-management/) · 📅 7/16/26 | AI4Agile Practitioners Report 2026을 인용: 애자일 실무자의 **83%가** 현재 AI 도구를 사용하지만, **55%는** 업무 시간의 10% 이하만 AI에 쓰고 정식 교육을 받은 비율은 15%에 불과<br>"속도 역설(speed paradox)"을 지적: 통제된 연구에서는 AI가 일부 개발 작업을 **55% 더 빠르게** 완료하지만, 코드 2억 1,100만 줄을 분석한 연구에서는 AI 도입이 늘면서 코드 **중복이 4배로 증가**했고, METR의 2025년 실험에서는 숙련된 오픈소스 개발자에게 생산성 향상이 없었음: AI를 쓴 작업이 **19% 더 오래** 걸렸음([06](06-evidence-and-limits.md) 참고)<br>Dave West의 "Scrum Master 2.0" 기조연설에서 제시한 네 가지 참여 방식을 소개: AI와 함께(*with* AI) 일하기, AI를 통해(*through* AI) 일하기, AI에게(*to* AI) 맡기기, AI의 일부로서(*of* AI) 일하기 |
| [Glitter: Lessons Learned vs Retrospective, Complete Guide 2026](https://www.glitter.io/blog/knowledge-sharing/lessons-learned-retrospective) · 📅 1/12/26 | 프로젝트 지식을 공식적으로 기록하는 팀에 대해 **고성과 조직의 78%가 더 높은 프로젝트 성공률을 보고**한다는 PMI 연구를 인용하며, AI 지원 교훈 기록을 자동화할 가치가 있는 근거로 제시 |

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "출처가 제시한 비율과 효과 (%)"
  x-axis ["AI 도구 사용", "AI 사용 시간 적음", "작업 속도 향상", "교훈 기록 효과"]
  y-axis "퍼센트" 0 --> 100
  bar [83, 55, 55, 78]
```

| 수치 | 출처 |
|---|---|
| 83%가 AI 사용, 55%는 10% 이하 시간만 사용 | [TeamRetro](https://www.teamretro.com/blog/ai-agile-project-management/) |
| 일부 개발 작업에서 55% 더 빠름, 중복은 4배 증가(+300%, 그래프에서는 제외) | [TeamRetro](https://www.teamretro.com/blog/ai-agile-project-management/) |
| 고성과 조직의 78%가 교훈 기록으로 성공률 상승을 보고 | [Glitter](https://www.glitter.io/blog/knowledge-sharing/lessons-learned-retrospective) |

## 🎯 12. OKR 및 포트폴리오 우선순위 설정

| 자료 | 주요 내용 |
|---|---|
| [Planisware: Top 8 OKR and Strategy Execution Tools for 2026](https://planisware.com/resources/planisware-hub/okr-strategy-execution-software) · 📅 6/23/26 | Planisware는 Adaptive Project Management and Reporting 부문의 **Gartner Magic Quadrant 리더**이며, 약 **600개 조직**이 사용 중<br>단일 테넌트 아키텍처에 AI 기반 포트폴리오 우선순위 설정, 리소스 계획, 시나리오 분석이 내장<br>Profit.co의 AI 어시스턴트는 몇 초 만에 OKR 초안을 생성하며, 별도로 **100개** 이상의 비즈니스 애플리케이션과 연동 |
| [monday.com: AI Project Portfolio Management Software](https://monday.com/w/use-cases/ai-portfolio-management-software) · 📄 상시 갱신 문서 | 모든 진행 중인 이니셔티브를 전략적 목표 및 OKR과 연결해, 리더가 어떤 프로젝트가 가장 큰 가치를 내는지 파악할 수 있도록 함<br>AI Risk Analyzer 에이전트가 포트폴리오 전체를 스캔해 놓친 마일스톤, 의존성 충돌, 과다 할당을 찾아 에스컬레이션 알림을 보냄<br>Portfolio Reporting Agent가 일정에 맞춰 경영진 상태 보고서를 생성하며, 유료 플랜은 좌석당 월 **$9**, **$12**, **$19**(Basic, Standard, Pro, 연간 결제) |
| [Profit.co: Athena AI, built into the OKR platform](https://www.profit.co/) · 📄 상시 갱신 문서 | 평이한 말로 쓴 목표("매출 성장", "제때 출시")를 담당자, 목표치, 체크인 주기를 갖춘 측정 가능한 목표(Objective)로 전환<br>벤더가 인용한 수치: **리더의 72%가** 자사의 전략적 우선순위 3가지를 말하지 못하며, 성과가 높은 조직에서도 **프로젝트의 43%가** 전략과 정렬되어 있지 않음 |

엔터프라이즈 포트폴리오 우선순위 설정 벤더는 [8](#-8-리소스-및-가용량capacity-계획)의 리소스 계획 자료(Smartsheet)를 참고하세요.

레시피: [02 실무자 워크플로](02-practitioner-workflows.md)

## 📑 13. 조달, RFP, 벤더 관리

| 자료 | 주요 내용 |
|---|---|
| [Glean: Top 7 AI Tools for Streamlining RFP Responses in 2026](https://www.glean.com/perspectives/top-7-ai-tools-for-streamlining-rfp-responses-in-2026) · 📅 12/8/26 | RFP용 AI 도구 **7개 카테고리**를 리뷰: 업무용 AI 플랫폼, 검색 우선 응답 관리, 생성 우선 제안서 작성, 정부 특화 플랫폼, 에이전틱 워크플로 플랫폼, 제안서 QA 도구, 경량 초안 작성 도구<br>구체적인 지표 3가지로 ROI를 측정하고, 전면 도입 전에 실제 진행 중인 RFP 하나로 파일럿할 것을 권장<br>근거 기반(검색 증강, retrieval-augmented) 생성이 제안서의 환각(hallucination) 콘텐츠를 줄이는 핵심 수단 |
| [Strutter AI: launch release notes](https://strutterai.com/releases/2026-02-28) · 📅 2/28/26 | 정식 출시: 조달 필요 사항을 평이한 말로 설명하면 AI가 RFP 전체(섹션, 가중치가 적용된 질문, 채점 기준)를 작성<br>모든 벤더 응답은 질문 중요도에 따라 가중치를 적용해 **1~5점으로 자동 채점**되며, 평가자가 원클릭으로 수정 가능하고, AI가 강점과 약점을 명시해 최적 벤더를 추천<br>벤더는 RFP를 보는 데는 계정이 필요 없고(토큰화된 링크), 응답을 제출할 때만 필요 |
| [AutogenAI: 10 Best RFP Software in 2026](https://autogenai.com/blog/10-best-rfp-software-to-save-time-win-more-deals-in-2026/) · 📅 3/13/26 | **10개**의 제안서 플랫폼을 작성 품질, ROI, 구현 용이성, 보안, 온보딩 및 지원, 협업 기준으로 비교 |

## 🛡 14. 거버넌스 및 PM을 위한 책임 있는 AI 규칙

| 자료 | 주요 내용 |
|---|---|
| [PMI: PMI Publishes World's First Global Standard for AI in Project Work](https://www.globalprojectleader.co.uk/2026/06/pmi-releases-first-global-standard-for-applying-ai-in-project-management/) · 📅 6/15/26 | PMI의 **Standard for Artificial Intelligence in Portfolio, Program, and Project Management**는 프로젝트 업무에서 AI를 다루는 최초의 ANSI 승인 글로벌 표준으로, **8가지 지침 원칙**과 **5가지 성과 영역(performance domain)**, 그리고 AI 이니셔티브의 전체 라이프사이클을 제시함<br>인간 개입(human-in-the-loop) 감독을 중심으로 설계: AI가 순수한 기술적 작업을 수행하는 것이 아니라 인간의 판단, 거버넌스, 책임(accountability)이 핵심으로 유지됨<br>PMI 회원은 무료로 디지털 다운로드 가능, 비회원은 $74.95 |
| [Wrike Launches Workmates: Governed AI Colleagues That Coordinate Complex Work](https://aithority.com/ai-machine-learning-projects/wrike-launches-workmates-governed-ai-colleagues-that-coordinate-complex-work-across-teams-and-tools/) (AiThority) · 📅 12/16/26 | 각 Workmate는 고유한 엔터프라이즈 ID, 범위가 제한된 권한, 전체 감사 추적(audit trail)을 가지며, 변경 사항이 적용되기 전 선택적으로 사람의 승인을 거침<br>Wrike 자체 조사에 따르면 비즈니스 맥락 없이 바로 사용 가능한 AI 결과물은 **48%에 불과**하며, 초기에 공식 거버넌스를 도입한 조직은 AI ROI에 대한 확신이 **거의 두 배**로 보고됨<br>PMO 활용 사례: 여러 프로젝트에 걸친 실시간 마일스톤, 업무량, 의존성을 수집해 리스크를 표시하고 경영진 상태 보고서를 자동으로 작성 |
| [NIST: AI Risk Management Framework / draft SI RMF 2.0](https://www.nist.gov/itl/ai-risk-management-framework) · 📅 12/9/26 | NIST는 **12/9/26**에 2023년 AI Risk Management Framework의 개정 초안을 발표(현재 명칭은 Super Intelligence Risk Management Framework, SI RMF 2.0 초안); 의견 수렴 기간은 **2/8/27**까지<br>원래의 AI RMF 1.0(2023)과 부속 Playbook은 최종 확정 전까지 현행 자율 적용(voluntary) 참고 자료로 유지되며, PMO가 리스크 레지스터에 매핑할 수 있는 네 가지 기능(Govern, Map, Measure, Manage)을 중심으로 구성 |
| [NIST AI RMF crosswalk documents](https://airc.nist.gov/airmf-resources/crosswalks/) · 📄 상시 갱신 문서 | NIST의 크로스워크 페이지에는 **Microsoft**가 작성한 AI RMF-ISO/IEC 42001 크로스워크가 올라와 있으며, NIST는 등재가 보증을 의미하지 않는다고 명시<br>AI RMF 1.0의 Govern, Map, Measure, Manage 하위 범주 각각을 ISO/IEC FDIS 42001(42001:2023의 최종 초안)의 해당 조항에 매핑, 두 프레임워크를 동시에 운영하는 프로그램에 유용 |
| [NIST CAISI: AI Agent Standards Initiative](https://www.nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure) · 📅 2/17/26 | **AI 에이전트** 표준에 관한 최초의 미국 정부 이니셔티브: 상호운용성과 보안 |

## ✍ 15. PM을 위한 프롬프트 라이브러리 및 템플릿

| 자료 | 주요 내용 |
|---|---|
| [aj-geddes: Project Management AI Prompts](https://aj-geddes.github.io/useful-ai-prompts/categories/project-management/) · 📄 상시 갱신 문서 | PMI/Agile/PRINCE2 프레임워크에 맞춘 **무료 검증 프롬프트 15개**: 프로젝트 헌장 작성기, 리스크 레지스터 관리자, 애자일 스프린트 플래너, 이해관계자 커뮤니케이션 플래너, 마일스톤 계획 어드바이저, 리소스 배정 최적화 도구, 범위 변경 분석기, 회고 퍼실리테이터<br>각 프롬프트마다 테스트한 모델(Claude 3+, GPT-4+)을 명시하여 복사해 쓰기 전에 호환성을 확인 가능 |
| [ProjectManager.co: AI Prompt Library for Project Managers](https://projectmanager.co/ai/prompts) · 📄 상시 갱신 문서 | 작업별로 정리(상태 보고, 리스크 식별, 이해관계자 커뮤니케이션, 범위 문서화, 회의 관리, 리소스 분석)<br>각 프롬프트는 채워야 할 정확한 입력 항목과 그대로 복사할 수 있는 전체 프롬프트 텍스트를 제공 |
| [GitHub: aakashg/pm-prompt-library](https://github.com/aakashg/pm-prompt-library) · 📄 상시 갱신 문서 | 핵심 PM 워크플로를 다루는 **무료 검증 프롬프트 25개**<br>ChatGPT, Claude 등 모든 LLM에서 작동하며 복사-붙여넣기-커스터마이즈 형식 |
| [APMIC: AI Project Manager Toolkit, 50 Prompts for RAID, Status, Risk and Stakeholders](https://apmic.org/blogs/ai-project-manager-toolkit-50-prompts-for-raid-status-risk-amp-stakeholders) · 📅 11/18/26 | 가입 없이 쓸 수 있는 **무료 복사용 프롬프트 50개**<br>RAID 로그, 상태 보고, 리스크 분석, 이해관계자 업데이트로 구분 |
| [Project Management Formula: How to Build a Prompt Library for Your PM Team](https://projectmanagementformula.com/build-prompt-library-pm-team/) · 📅 4/9/26 | 개인 프롬프트 대신 **공유되고 버전 관리되는 팀 프롬프트 라이브러리**를 운영하는 방법<br>각 PM이 상태, 리스크, 이해관계자 프롬프트를 매번 새로 만드는 것을 방지 |

⬅ [00 여기서 시작](00-ai-era-project-management.md) · [목차로 돌아가기](README.md) · [02 워크플로](02-practitioner-workflows.md) ➡
