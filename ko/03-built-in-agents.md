# 🤖 PM 도구에 내장된 AI 에이전트

에이전트가 덧붙여진 것이 아니라 PM 도구 자체에 이미 내장되어 있는 경우를 다룹니다. 각 벤더의 네이티브 에이전트가 PM을 위해 무엇을 하는지, 어떤 플랜이 필요한지, 어디가 부족한지 정리했습니다.

이 그림은 팀에서 쓰는 도구를 이 문서의 어느 섹션에서 다루는지 예시와 함께 보여줍니다.

```mermaid
flowchart LR
    A["팀에서 어떤<br/>도구를 씁니까?"]
    A --> W["섹션 1: 업무 관리<br/>Jira, Asana, Linear, Wrike"]
    A --> O["섹션 2: 오피스 스위트<br/>Microsoft 365, Google, Zoom"]
    A --> P["섹션 3: 엔터프라이즈 PPM<br/>Planview, Clarity, ServiceNow"]
    A --> C["섹션 4: 협업<br/>GitHub, Teams, Miro"]
```

## 🎯 한눈에 보기

| 발견 | 출처 |
|---|---|
| 이제 Notion 페이지의 **약 50%를** 에이전트가 생성하고 있으며, 올해 AI 사용량은 **9배**, MCP 사용량은 약 **60배** 증가함 | [The next era of Notion](https://www.notion.com/blog/the-next-era-of-notion) · 📅 11/5/26 |
| Asana AI Teammate가 배정된 작업은 담당자가 명확할 가능성이 **3.2배**, 마감일이 정해질 가능성이 **2.6배**였음 | [Asana AI Teammates overview](https://asana.com/resources/ai-teammates-overview) · 📅 3/17/26 |
| Linear의 Review Agent는 2026년 11월 벤치마크에서 고객 PR **3,913건**에 걸쳐 다른 에이전트가 놓친 발견 사항의 **85%를** 찾아냈으며, **97%가** 유효한 것으로 확인됨 | [Linear Reviews](https://linear.app/reviews) · 📄 상시 갱신 문서 |
| 한 독립 테스트에서 Jira의 Rovo 에이전트 실행 **7건 중 2건**이 가짜 이름과 임의로 바꾼 백분율 등 사실을 날조한 것으로 나타남 | [Independent test: Rovo agents in Jira](https://simplify-software.org/blog/rovo-agents-jira) · 📅 11/14/26 |
| 막힌 작업이 있는 소규모 프로젝트 1개로 도구 6종을 직접 써 본 테스트에서, Wrike Copilot은 잡아낸 **블로커를 Wrike의 예약 에이전트는 놓침**(벤더가 진행한 테스트) | [11 AI PM tools, tested](https://www.zite.com/blog/ai-project-management-tools) · 📅 12/20/26 |

## 📊 비교표

| 도구 | PM 에이전트 | 상태/보고 에이전트 | 공식 MCP | 필요 플랜 |
|---|---|---|---|---|
| [Planview](#-3-엔터프라이즈-ppm) | Anvi, PM Agent, Backlog Agent | ✅ PM Agent (상태, 블로커, 스탠드업) | ✅ Anvi MCP server | ❌ 미기재 |
| [Wrike](#-1-업무-관리) | Risk Status Reporter, Triaging, Intake, Agent Builder | ✅ Risk Status Reporter | ✅ Wrike MCP server | External Workmates: Business 이상 |
| [Teamwork.com](#-1-업무-관리) | Scout, Flo | ✅ Flo (고객 대상 상태 보고서) | ❌ 미기재 | ❌ 미기재 |
| [Zoom](#-2-오피스-스위트) | Custom AI Companion 에이전트 및 워크플로 빌더 | ⚠ 워크플로로 보고서를 생성할 수 있으나, 명명된 상태 에이전트는 없음 | ✅ Zoom MCP servers | ❌ 미기재 |
| [Atlassian Rovo](#-1-업무-관리) | Jira Delivery Agent, Triage Agent, Release Notes Drafter, OKR Generator, Coding Agent | ✅ Release Notes Drafter / Decision Director | ✅ Atlassian Rovo MCP | GA Standard/Premium/Enterprise; 12/3/26부터 사용량 기반 크레딧 과금 |
| [Asana](#-1-업무-관리) | Status Reporter, Workflow Optimizer, Sprint Coach, Decision Tracker, Data Quality Manager, 사전 구축 Teammate 30개 이상 | ✅ Status Reporter | ✅ Asana MCP server | Starter **$10.99**/Advanced **$24.99**(사용자당 월), AI 요청 5건 포함; 초과분은 종량제 **$0.60** |
| [ClickUp](#-1-업무-관리) | Brain² (Artifacts, 대시보드, 음성) | ✅ Project Status Reporter (에이전트 템플릿) | ✅ Live Artifacts via MCP | Status Reporter: 유료 ClickUp Brain |
| [Smartsheet](#-1-업무-관리) | Creation, Data Quality, Automations, Integration (얼리 액세스), Smart Assist | ❌ 별도로 명명된 상태 에이전트 없음 | ✅ Smartsheet MCP server | ❌ 미기재 |
| [Notion](#-1-업무-관리) | Notion Agent, Notetaker | ❌ 별도로 명명된 상태 에이전트 없음 | ✅ (MCP 사용량 약 60배 증가) | ❌ 미기재 |
| [Linear](#-1-업무-관리) | Workbench, Review Agent, Signals, Autopilot, Linear Agent | ⚠ Autopilot이 프로젝트 트래킹은 다루지만 전용 상태 에이전트는 아님 | ✅ (MCP를 통한 Linear Agent) | Review Agent는 리뷰당 과금 |
| [monday.com](#-1-업무-관리) | Expert Agents, Agent Builder, 에이전트 디렉터리 | ❌ 미기재 | ✅ monday.com MCP | ❌ 미기재 |
| [Microsoft 365](#-2-오피스-스위트) | Planner Agent, Autopilot | ✅ Planner Agent 상태 보고서 | ✅ Planner MCP server (Work IQ APIs) | GA, 기본 Planner 플랜에도 포함; 상태 보고서는 Microsoft 365 Copilot 라이선스 필요 |
| [Microsoft Teams](#-4-협업) | Agentic Users, Facilitator, Teams Phone Agent | ⚠ Facilitator가 회의는 요약하지만 프로젝트 상태는 다루지 않음 | ✅ Facilitator가 MCP로 연결됨 | ❌ 미기재 |
| [Google Workspace Gemini](#-2-오피스-스위트) | Gemini agent, 팀이 만든 "minis" | ❌ 별도로 명명된 상태 에이전트 없음 | ✅ Google Workspace MCP servers | 적격 Business Starter/Standard/Plus(관리자 옵트인 필요) |
| [ServiceNow SPM](#-3-엔터프라이즈-ppm) | Otto for SPM, Demand Management AI Specialist | ❌ 미기재 | ✅ ServiceNow MCP servers | Foundation, Advanced, Prime AI 등급(등급별로 기능이 다름) |
| [Workday](#-3-엔터프라이즈-ppm) | Workforce Management Agent (인력 배치/스케줄링 중심, PM 리소스 배정 아님) | ❌ 미기재 | ✅ Workday Agent-Ready Tools (MCP) | ❌ 미기재 |
| [Salesforce Agentforce](#-3-엔터프라이즈-ppm) | 프로그램 관리 에이전트(Nonprofit Cloud) | ❌ 미기재 | ✅ Salesforce Hosted MCP Servers | Agentforce for Nonprofit |
| [Broadcom Clarity](#-3-엔터프라이즈-ppm) | 구성 가능한 AI 에이전트, AI 소스로 쓰이는 Saved Views | ⚠ Saved Views가 보고에 활용될 수 있음 | ✅ Clarity MCP Server | ❌ 미기재 |
| [GitHub Copilot](#-4-협업) | Coding agent, Agent Merge | ❌ 개발자 중심, PM 상태용 아님 | ✅ GitHub MCP server | Copilot Pro, Pro+, Business, Enterprise(Linear용 클라우드 에이전트) |
| [Azure DevOps](#-4-협업) | Copilot Cowork 백로그 트리아지 | ❌ 미기재 | ✅ Azure DevOps MCP server | ❌ 미기재 |
| [Miro](#-4-협업) | Flows, Sidekicks, Connectors | ❌ 미기재 | ✅ 확장된 MCP | ❌ 미기재 |
| [Lucid](#-4-협업) | Process Agent | ❌ 미기재 | ✅ MCP server | ❌ 미기재 |

## 📑 목차

1. [🗂 업무 관리](#-1-업무-관리)
2. [🏢 오피스 스위트](#-2-오피스-스위트)
3. [📈 엔터프라이즈 PPM](#-3-엔터프라이즈-ppm)
4. [💬 협업](#-4-협업)

## 🗂 1. 업무 관리

| 출처 | PM을 위해 에이전트가 하는 일 |
|---|---|
| **monday.com** · [Introducing partner plugins and 300+ connectors for Gemini agent](https://cloud.google.com/blog/topics/partners/introducing-partner-plugins) (Google Cloud) · 📅 12/9/26 | monday.com은 Google Gemini 에이전트의 20개 이상 출시 파트너 플러그인 중 하나임(Atlassian, Linear, Smartsheet, ServiceNow, Workday와 함께)<br>Gemini가 보드를 설정하고, 작업을 생성·배정하고, 프로젝트 상태 보고서를 가져오고, 양식을 만들 수 있게 하며, 사용자가 이미 볼 수 있는 범위로 제한됨([UC Today](https://uctoday.com/in-brief/monday-com-plugs-into-google-s-gemini-agent-as-a-launch-partner), 📅 12/9/26)<br>monday.com의 이전 [Gemini Enterprise 에이전트](https://cloud.google.com/blog/products/ai-machine-learning/partner-built-agents-available-in-gemini-enterprise)(📅 4/22/26)를 뒤이은 것으로, 보드를 구축하고, 업데이트를 요약하고, 자동화를 실행함 |
| **Linear** · [The new Linear](https://linear.app/releases/2026) · 📅 12/9/26<br>[Linear Reviews](https://linear.app/reviews) · 📄 상시 갱신 문서<br>[Review Agent docs](https://linear.app/docs/review-agent) · 📄 상시 갱신 문서 | Workbench(옵트인 베타)는 Linear Code, Codex, Cursor, Devin 또는 커스텀 에이전트를 시작하고, 조정하고, 검토할 수 있는 클라우드 IDE임<br>Review Agent(베타)는 PR을 제품 의도와 과거 결정 사항에 비교해 검토하며, 리뷰당 과금(Standard **$0.98**, Deep **$2.60**); 2026년 11월 벤치마크에서 고객 PR **3,913건**에 걸쳐 다른 에이전트가 놓친 발견 사항의 **85%를** 찾아냈고, **97%가** 유효한 것으로 확인됐으며 **72%는** 머지 전에 수정됨<br>Signals(대기자 명단)는 피드백에서 반복되는 고객 문제를 드러내 줌; Autopilot(트리아지, 프로젝트, PR 후속 처리)은 여전히 "출시 예정"이며 GA 아님 |
| **Linear** · [Linear Documents](https://linear.app/changelog/2026-12-03-linear-documents) · 📅 12/3/26 | Linear Agent(또는 MCP로 연결된 에이전트)가 회사 문서를 작성, 정리하고 최신 상태로 유지함<br>Loops가 Automations로 이름이 바뀌었고, 드라이런과 Slack/웹훅 트리거가 추가됨 |
| **Linear** · [Introducing Linear Agent](https://linear.app/changelog/2026-03-24-introducing-linear-agent) · 📅 3/24/26 | Linear에 직접 내장되어 어디서나 접근 가능한 네이티브 어시스턴트<br>질문에 답하고 이슈를 생성·업데이트함<br>반복되는 워크플로를 재사용 가능한 스킬로 저장함 |
| **Linear** · [Linear Agent 문서](https://linear.app/docs/linear-agent) · 📄 상시 갱신 문서 | 위임된 이슈는 사람을 주 담당자로 유지하고, 에이전트는 기여자로 추가됨<br>코딩 세션은 보안 클라우드 샌드박스에서 초안 풀 리퀘스트를 반환함 |
| **Smartsheet** · [Smartsheet Launches Plugin for Gemini Agent](https://www.smartsheet.com/content-center/news/smartsheet-launches-plugin-google-clouds-gemini-agent) · 📅 12/9/26 | Smartsheet MCP server를 기반으로 함<br>Execution Graph 컨텍스트와 내장 스킬을 추가해 Gemini가 보고서를 작성하고, 위험 프로젝트를 표시하고, 실시간 시트를 업데이트할 수 있게 함<br>역할 기반 권한과 작업 로깅은 그대로 유지됨 |
| **Smartsheet** · [Smartsheet adds new AI agents](https://www.smartsheet.com/content-center/news/smartsheet-adds-new-ai-agents-integrations-and-security-advancements-engage) · 📅 11/4/26 | 신규 AI 에이전트가 GA로 출시됨: Creation Agent와 Data Quality Agent<br>Integration Agent는 얼리 액세스 |
| **Smartsheet** · [AI Vision](https://www.smartsheet.com/ai) · 📄 상시 갱신 문서 | Smart Assist 대화형 에이전트가 업무 전체 컨텍스트를 바탕으로 질문에 답하고, 리스크를 짚어내고, 새 시트와 워크플로를 만들어 줌 |
| **ClickUp** · [Project Status Reporter agent](https://clickup.com/brain/agents/templates/listings/project-status-reporter) · 📄 상시 갱신 문서 | 실시간 워크스페이스 데이터로 이해관계자에게 바로 공유할 수 있는 상태 보고서를 작성하는 기성 Super Agent 템플릿<br>유료 ClickUp Brain 필요 |
| **ClickUp** · [ClickUp Release 4.11: Artifacts](https://feedback.clickup.com/changelog) · 📅 12/4/26 | Brain이 프롬프트나 파일로부터 동작하는 앱, 대시보드, 랜딩 페이지, 덱을 만들어 줌<br>Live Artifacts는 MCP를 통해 ClickUp과 연결된 앱에 동기화된 상태로 유지됨<br>댓글, 버전 복원, 게시, 재사용 가능한 템플릿을 지원함 |
| **ClickUp** · [Independent review: ClickUp Brain limits](https://www.eesel.ai/blog/clickup-brain) · 📅 9/27/26 | 지식 기반이 프로젝트 관련 파일에 치우쳐 있어 지원 티켓이나 위키의 맥락은 놓침<br>사용자들은 성능 지연, 투박한 인터페이스, AI 기능의 간헐적 버그를 보고함<br>경쟁 AI 고객지원 벤더인 eesel AI가 발행한 자료임 |
| **ClickUp** · [ClickUp gives Brain agentic capabilities](https://siliconangle.com/2026/05/12/exclusive-clickup-endows-brain-assistant-agentic-capabilities/) · 📅 5/12/26 | Brain²는 하나의 구독 아래에서 Claude, ChatGPT, Gemini 간 자동 라우팅을 수행함<br>세션 간 지속되는 메모리를 추가함<br>자체 압축 기술로 사용자당 운영 비용을 약 **$0.91**까지 낮춤(기사에 기간은 나와 있지 않음) |
| **ClickUp** · [Talk to Brain²](https://clickup.com/brain/voice) · 📄 상시 갱신 문서 | 핸즈프리 양방향 음성 대화로 Brain² 워크스페이스 어시스턴트와 소통하며, 열려 있는 리스트·작업·문서에 근거함 |
| **Teamwork.com** · [Meet Scout and Flo](https://www.teamwork.com/blog/ai-teammates/) · 📅 12/3/26 | Scout는 프로젝트 간 노이즈를 줄이고, 회의에 참여하며, 요약과 액션 포인트를 생성함<br>Flo는 고객 대상 프로젝트 상태 보고서를 자동 생성함 |
| **Notion** · [Now in beta: Custom Blocks](https://www.notion.com/releases/2026-12-16) · 📅 12/16/26 | Notion Agent(또는 연결된 코딩 에이전트)가 프롬프트만으로 실시간 워크스페이스 데이터를 기반으로 하는 커스텀 블록, 데이터베이스 뷰, 전체 화면 인터랙티브 페이지를 만들어 줌<br>베타 단계 |
| **Notion** · [Introducing: Notion Notetaker](https://www.notion.com/releases) · 📅 12/1/26 | 내장된 회의 노트테이커가 회의 내용을 전사하고, 액션 아이템과 함께 요약하며, Zoom/Google Meet에서 화자 라벨을 추가함<br>이 컨텍스트를 사용자의 연결된 에이전트에 전달함 |
| **Notion** · [The next era of Notion](https://www.notion.com/blog/the-next-era-of-notion) · 📅 11/5/26 | CEO Ivan Zhao: 이제 Notion 페이지의 약 **절반**을 에이전트가 생성함<br>한 해 동안 AI 사용량 **9배**, MCP 사용량 약 **60배** 증가 |
| **Notion** · [Agents, rebuilt to do more for less](https://www.notion.com/releases/2026-10-19) · 📅 10/19/26 | Notion Agents가 자체 컴퓨터와 브라우저, 더 똑똑한 컨텍스트 관리 기능을 갖추게 됨<br>"Review for me" 안전 점검 모드<br>최대 **24시간**까지 작업을 이어갈 수 있음 |
| **Notion** · [Notion Agent](https://www.notion.com/help/notion-agent) · 📄 상시 갱신 문서 | 사용자 본인의 권한 범위로 제한된 온디맨드 개인 AI 팀메이트로, 워크스페이스와 연결된 앱 컨텍스트로부터 페이지와 데이터베이스를 생성·편집함 |
| **Airtable** · [Introducing Airtable's Fall Release](https://www.airtable.com/articles/fall-release) · 📅 10/21/26 | Airtable Canvas(오픈 베타): 에이전트가 실시간 베이스를 읽고, 계획을 제안하고, 해당 데이터로 브랜드 테마에 맞춘 커스텀 앱, 대시보드, 프레젠테이션을 만듦<br>Omni 2.0(퍼스트파티 에이전트)이 모든 플랜에서 정식 출시(GA)됨<br>Omni가 지저분한 파일(스프레드시트, 이미지, PDF)을 가져와 데이터 모델을 구축하고, 자동화와 AI 필드를 한 번에 구성함 |
| **Atlassian Rovo** · [Introducing the Jira Triage Agent](https://www.atlassian.com/blog/jira/introducing-jira-triage-agent) · 📅 12/16/26 | 비정형 수신 요청(Slack 메시지, Loom 버그 리포트, 인바운드 티켓)을 Teamwork Graph와 팀이 정의한 규칙을 사용해 구조를 갖추고 우선순위와 담당 경로가 정해진 작업 항목으로 전환함<br>작업 항목 단위 또는 보드 컬럼 단위로 실행되며, 신규 접수 건에 24/7 적용됨<br>Rovo가 활성화된 Jira Cloud 고객에게 기본 제공되며, 관리자가 자율성 수준과 사람 승인이 필요한 범위를 설정함 |
| **Atlassian Rovo** · [What's new in Atlassian, week of 7 December](https://www.gocapable.com/blog/whats-new-atlassian-7-december-2026) (Capable) · 📅 12/7/26 | 이제 Rovo 에이전트를 **일정에 따라 또는 이벤트 발생 시** 실행할 수 있으며, 12월부터 롤아웃됨(Studio에서 트리거 추가). 월요일마다 space의 변경 사항을 요약하는 것 같은 작업에 활용<br>무인 실행은 Rovo 크레딧을 사용하며, 대부분의 조직에서 종량제가 기본으로 켜져 있음 |
| **Atlassian Rovo** · [Independent test: Rovo agents in Jira](https://simplify-software.org/blog/rovo-agents-jira) · 📅 11/14/26 | 독립 테스트 실행 **7건 중 2건**이 가짜 이름과 임의로 바꾼 백분율 등 사실을 날조함 |
| **Atlassian Rovo** · [Jira launch notes: Agents in Space Settings](https://jirareleases.atlassian.com/) · 📄 상시 갱신 문서 | space 관리자가 Atlassian, 커스텀 Studio, Marketplace 에이전트를 찾아 켜고, 각 에이전트의 트리거를 확인할 수 있는 단일 페이지<br>관리자가 space별 컨텍스트를 추가하고 자율성 통제와 자동 승인 규칙을 설정함 |
| **Atlassian Rovo** · [Factory brings autonomous coding work into Jira](https://www.atlassian.com/blog/jira/factory-in-jira) · 📅 10/27/26 | Jira 작업 항목을 Factory의 Droid 코딩 에이전트에 넘길 수 있음<br>Atlassian MCP를 통해 Jira/Confluence 컨텍스트를 가져와 구성된 환경에서 작업을 실행하고, 결과를 이슈에 다시 기록함 |
| **Atlassian Rovo** · [The Atlassian platform is for multiplayer human-agent work](https://www.atlassian.com/blog/company-news/team26-europe-ai-platform) · 📅 10/6/26<br>[Atlassian MCP brings more of your work within reach of any AI agent](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) · 📅 10/6/26 | Team '26 Europe에서 공개된 AMP(Agentic Multiplayer Protocol)가 Jira/Confluence/Loom/Bitbucket의 모든 에이전트에 소유자가 지정된 아이덴티티, 범위가 정해진 권한, 공유 컨텍스트, 검토 가능한 감사 추적을 부여함<br>새로 만든 Atlassian MCP는 **220개 이상**의 도구를 갖추고 있으며, 같은 Jira/Confluence 작업에서 이전 버전 대비 토큰을 최대 **25%** 절약할 수 있음(Claude 모델 기반 Atlassian 자체 벤치마크)<br>현재 MCP 호출은 하루 **1,500만 건** 이상이며, Teamwork Graph는 **2,500억 개 이상**의 연결을 보유함 |
| **Atlassian Rovo** · [Atlassian's usage-based pricing: AI value with predictability and control](https://www.atlassian.com/blog/company-news/expanded-usage-based-pricing) · 📅 9/1/26 | 신규 Rovo 크레딧 계측 항목(Chat, Jira Coding Agent, Teamwork Graph 쿼리)이 **12/3/26**부터 사용량 기반 과금으로 전환됨<br>대부분의 유료 클라우드 플랜은 이미 기본 할당량을 포함하며, 더 필요한 팀은 업그레이드하거나 크레딧을 선불로 구매하거나 종량제로 이용 가능<br>인라인 요약, 리라이트, Rovo Search는 계속 무료임 |
| **Atlassian Rovo** · [How Rovo credits work](https://support.atlassian.com/rovo/docs/rovo-usage-limits/) · 📄 상시 갱신 문서 | 사용자당 월 포함 할당량: Standard **25** 크레딧, Premium **70** 크레딧, Enterprise **150** 크레딧(Jira/Confluence 기준); Service와 Teamwork Collection은 이 할당량의 10배<br>크레딧은 조직 단위로 모이며 이월되지 않음; 종량제가 12/3/26부터 적용되면서 초과분은 크레딧당 **$0.01**로 청구됨<br>Rovo Search, 요약, 단일 제품 조회는 계속 무료임 |
| **Atlassian Rovo** · [Agents are in Confluence](https://www.atlassian.com/blog/confluence/new-agents-in-confluence) · 📅 8/10/26 | Confluence 페이지에서 에이전트를 @멘션하면 생성, 편집, 댓글, 라벨링, 상태 설정, 화이트보드나 데이터베이스 작성을 할 수 있음<br>같은 에이전트가 Atlassian Rovo MCP를 통해 Claude, Cursor, ChatGPT, IDE에서 실시간 페이지를 읽고 쓸 수 있음 |
| **Atlassian Rovo** · [Agents in Jira reaches GA](https://community.atlassian.com/forums/Jira-articles/Introducing-Agents-in-Jira/ba-p/3194583) · 📅 5/6/26 | Jira 안에서 Rovo나 서드파티 에이전트에게 작업 항목을 배정할 수 있음<br>기존 프로젝트 권한과 승인 플로를 그대로 따름<br>모든 Jira Cloud Standard, Premium, Enterprise 플랜에 GA |
| **Atlassian Rovo** · [From agent sprawl to seamless alignment](https://www.atlassian.com/blog/rovo/ai-agents-in-jira) · 📅 2/25/26 | 에이전트가 팀원과 동일한 컨텍스트를 가진 채 Jira 안에 상주함<br>배정되거나, @멘션되거나, 워크플로 상태 변경으로 자동 트리거되면 작업을 맡음 |
| **Atlassian Rovo** · [Out-of-the-box agents](https://support.atlassian.com/rovo/docs/atlassian-agents/) · 📄 상시 갱신 문서 | Jira Delivery Agent, Release Notes Drafter, Content Reviewer, Decision Director, OKR Generator, 그리고 클라우드 샌드박스에서 풀 리퀘스트를 여는 Coding Agent |
| **Atlassian Rovo** · [Automate Rovo agents](https://support.atlassian.com/rovo/docs/agents-in-automations/) · 📄 상시 갱신 문서 | Jira 자동화 규칙 안에서 에이전트를 실행함 |
| **Asana** · [Bring AI Teammates into your rules](https://forum.asana.com/t/bring-ai-teammates-into-your-rules/1164142) · 📅 12/16/26<br>[Find and reference AI Meeting recaps](https://forum.asana.com/t/find-and-reference-ai-meeting-recaps-more-easily/1164396) · 📅 12/17/26 | 이제 규칙에서 특정 단계를 기존 AI Teammate에게 넘길 수 있으며, 규칙 안에서 작업 설명을 볼 수 있음<br>AI Meeting recaps는 회의 이름으로 검색할 수 있고(트랜스크립트 본문 검색은 아님), 작업, 댓글, Dash 채팅에서 @멘션할 수 있음 |
| **Asana** · [Asana pricing](https://asana.com/pricing) · 📄 상시 갱신 문서<br>[Asana's agents now work outside Asana, and every request is billed](https://theinference.org/article/asana-s-agents-now-work-outside-asana-and-every-request-is-billed) · 📅 12/7/26 | Starter(**$10.99**/사용자/월)와 Advanced(**$24.99**/사용자/월)에 이제 사용자당 월 AI 요청 **5**건이 기본 포함되며, 계정당 최대 50건(Enterprise는 250건)까지 가능<br>AI 요청은 Teammate나 Asana Dash가 성공적으로 완료한 작업 단위 1건을 의미하며, 실패·타임아웃·취소된 작업은 과금되지 않음<br>추가 요청은 선불 **$0.50** 또는 종량제 **$0.60** |
| **Asana** · [Asana Q3 2026 Release](https://asana.com/inside-asana/asana-q3-2026-release-ai-teammates) · 📅 10/22/26<br>[Asana AI Teammates overview](https://asana.com/resources/ai-teammates-overview) · 📅 3/17/26 | AI Teammate 라이브러리가 사전 구축된 Teammate **30개 이상**으로 확장됨<br>사전 구축된 Status Reporter, Data Quality Manager, Workflow Optimizer, Decision Tracker, Sprint Coach가 프로젝트 안에 이름이 있는 팀원으로 자리 잡음<br>Teammate가 배정된 작업은 담당자가 명확할 가능성이 **3.2배**, 마감일이 정해질 가능성이 **2.6배**였음 |
| **Asana** · [AI Studio](https://asana.com/product/ai/ai-studio) · 📄 상시 갱신 문서 | 요청 접수 분류, 우선순위 지정, 리소스 추천을 위한 노코드 AI 워크플로 |
| **Asana** · [Project Analyzer](https://forum.asana.com/t/ai-teammates-project-analyzer-find-the-right-teammate-for-the-work-already-in-your-project/1150477) · 📅 9/21/26 | 프로젝트 안에 이미 있는 작업을 분석해 적합한 기존 AI Teammate를 추천하거나, 해당 프로젝트 컨텍스트에 맞춘 새 Teammate를 제안함 |
| **Asana** · [AI Teammates: collaborative AI agents](https://help.asana.com/s/article/ai-teammates?language=en_US) · 📄 상시 갱신 문서 | Starter, Advanced, Enterprise, Enterprise+ 플랜의 애드온으로 등재되어 있으며, 관리자가 AI-requests 라이선스 토글을 통해 사용자별로 AI Teammates를 켜고 끌 수 있음 |
| **monday.com** · [Updates from Elevate '26](https://monday.com/blog/product/elevate-26-ai-workspace-updates/) · 📅 11/3/26 | 조직 전체 에이전트 디렉터리: 어느 팀이 만든 에이전트든 조직 내 누구나 사용할 수 있고, 어떤 플랫폼에서 가져온 에이전트든 monday.com 자체 에이전트와 나란히 관리되어 다른 사용자와 똑같이 동작함 |
| **monday.com** · [AI Agents on monday.com](https://support.monday.com/hc/en-us/articles/33347027353746-AI-Agents-on-monday-com) · 📄 상시 갱신 문서 | 사전 구축된 Expert Agent(CRM Lead/Sales)와 노코드 Agent Builder |
| **Basecamp** · [Connect Basecamp with AI tools](https://basecamp.com/updates) · 📅 11/3/26 | 공식 ChatGPT, Claude, Grok 커넥터를 통해 사용자 자신의 어시스턴트가 프로젝트를 검색하고, 대화를 요약하고, 할 일을 만들고, 카드 테이블을 채울 수 있으며, 기존 권한 범위로 제한됨 |
| **Trello** · [The Board Should Work For You](https://www.atlassian.com/blog/trello/the-board-should-work-for-you) · 📅 7/30/26 | AI가 평이한 문장으로 된 목표로부터 리스트와 카드로 구성된 전체 보드를 만듦(기본값은 비공개)<br>카드의 제목/설명을 읽어 편집 가능한 단계별 체크리스트를 자동 생성함<br>자연어 마감일과 캘린더 연동 AI가 5일 이내 마감인 카드에 대해 집중 시간을 자동으로 블록함 |
| **Wrike** · [Wrike Launches Workmates: Governed AI Colleagues That Coordinate Complex Work Across Teams and Tools](https://www.wrike.com/newsroom/wrike-launches-workmates-governed-ai-colleagues-that-coordinate-complex-work-across-teams-and-tools/) · 📅 12/16/26<br>[Wrike research: one-third of AI time savings go to review](https://www.wrike.com/newsroom/wrike-research-finds-one-third-of-ai-time-savings-go-to-reviewing-and-correcting-generated-work/) · 📅 12/2/26 | Workmates는 고유한 기업 아이덴티티(지정된 프로필, Wrike 시트, 범위가 제한된 권한, 모든 작업 로그 기록)를 가진 거버넌스 적용 AI 에이전트로, 팀의 누구나 동료처럼 업무를 배정할 수 있음<br>제조, 전문 서비스, 마케팅, PMO용 사전 구축 Workmates가 제공되며, 커스텀 Workmates를 위한 대화형 빌더도 포함됨<br>Wrike, CRM, ERP 및 기타 앱에 걸쳐 작업을 이어감<br>Wrike가 의뢰한 리더 700명 대상 설문: AI 결과물의 **48%는** 큰 재작업 없이 사용 가능하며, 절약한 시간의 **34%는** 확인과 수정에 쓰임 |
| **Wrike** · [What's New in Wrike: November 2026](https://help.wrike.com/hc/en-us/articles/40857339401362-What-s-New-in-Wrike-November-2026) · 📅 11/23/26 | External Workmates(Wrike Labs, Business 플랜 이상)가 전담 계정을 가진 동료로 워크스페이스에 합류해 여러 space에 걸친 컨텍스트를 읽음<br>프로젝트 리스크를 평가하고, 회의록을 구조화된 작업으로 요약하고, 크리에이티브 브리프를 프로젝트로 전환함<br>Labs 기간에는 Claude Managed Agents가 필요함 |
| **Wrike** · [Wrike Launches AI Agents](https://www.wrike.com/newsroom/wrike-launches-ai-agents-delivering-six-days-of-output-in-a-five-day-work-week/) · 📅 2/5/26 | 기본 제공 에이전트 세 가지가 GA에 도달함: Risk Status Reporter, Triaging, Intake<br>노코드 Wrike Agent Builder<br>거버넌스가 배포를 space 관리자로 제한하며, 사용자가 에이전트의 추론 과정을 들여다볼 수 있게 함 |
| **Wrike** · [Wrike Introduces Conversational AI Agent Builder](https://www.wrike.com/newsroom/wrike-introduces-conversational-ai-agent-builder-alongside-a-series-of-platform-updates/) · 📅 7/9/26 | 어떤 사용자든 자연어로 설명하는 것만으로 커스텀 엔드투엔드 워크플로 자동화를 만들고 배포할 수 있으며, 프롬프트 엔지니어링이 필요 없음 |
| **Coda** · [Coda becomes Superhuman Docs](https://www.edtechinnovationhub.com/news/coda-becomes-superhuman-docs-as-ai-collaboration-features-roll-out) · 📅 7/9/26 | Docs AI가 팀 컨텍스트를 바탕으로 문서 안에서 직접 동작함: 스프린트를 요약하고, 프로젝트 트래커를 만들고, 회의록에서 의사결정 기록을 작성하고, 요청 접수 워크플로를 구축함<br>[Superhuman Docs의 에이전트](https://blog.superhuman.com/introducing-agents-in-superhuman-docs/)(📅 12/2/26)는 새 페이지 생성이나 표 변경 같은 트리거로 깨어나고, @멘션된 작업을 받으며, 아무도 문서를 열어두지 않아도 계속 작업함 |

**같은 막힌 작업 테스트, 도구 6종.** [Zite의 실사용 테스트](https://www.zite.com/blog/ai-project-management-tools)(📅 12/20/26)는 작업 3개짜리 프로젝트에 API 키를 기다리는 작업 1개를 넣고, 각 AI에 상태 또는 블로커 확인을 요청했습니다. Zite는 경쟁 제품을 판매하며 자사를 1위로 평가합니다.

| 도구 | 결과 |
|---|---|
| ClickUp Brain | 블로커를 표시했으나, 작업 설명에 적은 뒤에야 가능했음(첫 시도에서는 발견 없음) |
| Asana Dash | 막혀 있고 담당자가 없는 작업과 책임 공백을 짚은 **at-risk** 업데이트 초안을 작성함 |
| monday.com Sidekick | 블로커를 표시함; 아무도 요청하지 않은 AI 열도 추가함 |
| Notion AI | 해당 작업을 API 키 때문에 막힌 것으로 목록에 올림 |
| Wrike | Copilot은 표시함; 새 주간 에이전트는 시뮬레이션 실행에서 **놓침**(상태는 읽고 설명은 건너뜀) |
| Jira Rovo | 승인 단계에서 **2**번 멈춘 뒤 표시함; 처음에는 요청한 상태와 달리 모든 작업을 To Do로 생성함 |

이 그림은 표에 있는 벤더 진행 테스트를 요약합니다. 막힌 작업 하나를 각 도구가 어떻게 처리했는지 보여줍니다.

```mermaid
flowchart TD
    A["작업 세 개 중 하나가<br/>API 키를 기다림"] --> B["각 AI에 상태 또는<br/>블로커 확인 요청"]
    B --> F["블로커 표시: Asana, Notion,<br/>monday.com, Jira Rovo<br/>(승인 단계 2번 후)"]
    B --> L["ClickUp: 작업 설명에<br/>적힌 뒤에야 표시"]
    B --> W["Wrike: Copilot은 표시,<br/>주간 에이전트는<br/>모의 실행에서 놓침"]
```

## 🏢 2. 오피스 스위트

| 출처 | PM을 위해 에이전트가 하는 일 |
|---|---|
| **Google Workspace Gemini** · [Bringing the Gemini agent and new admin controls to Google Workspace Business plans](https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html) · 📅 12/16/26 | 기업용 Gemini(에이전트와 관리자 통제 기능)가 일회성 관리자 옵트인만으로 별도 라이선스 없이 적격 Business Starter/Standard/Plus 플랜에 추가됨(롤아웃은 12/16/26부터 2027년 1월까지)<br>Business Standard/Plus는 Gmail, Docs, Drive, Calendar, Chat DM, Workspace Studio 안에서 공유 컨텍스트와 예약 작업을 갖춘 에이전트를 사용할 수 있음<br>출시 시점에는 Google Vault, Data Regions, 셀프서비스 Takeout이 이 에이전트에 적용되지 않음 |
| **Google Workspace Gemini** · [Welcome to the agentic workspace](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace) · 📅 12/9/26 | Gemini 에이전트는 단계별 지시가 아니라 목표를 받아 Gmail, Docs, Sheets, Slides, Drive 전반에서 여러 단계로 이뤄진 작업을 완료함<br>"Minis"는 팀이 만든 에이전트로, 자체 Workspace 아이덴티티, 이메일, Drive, Calendar를 가짐<br>새 관리자 콘솔이 에이전트, 모델, 지출을 하나의 제어 평면에서 관리하게 해줌 |
| **Microsoft 365** · [What can you do with Planner Agent in Copilot?](https://support.microsoft.com/en-us/planner/what-can-you-do-with-planner-agent-in-copilot) · 📄 상시 갱신 문서<br>[Status reports with Planner Agent](https://support.microsoft.com/en-us/planner/copilot/generate-automatic-status-reports-with-planner-agent) · 📄 상시 갱신 문서 | **예약된 작업 후속 확인**이 이메일, 채팅, 회의에서 놓쳤을 수 있는 작업을 찾아 출처를 알려주고, 사용자가 선택한 것만 Planner에 저장함<br>**상태 보고서**는 작업이 **10**개 이상인 공유 기본 및 프리미엄 플랜에서 작동함; 생성하려면 Microsoft 365 Copilot 라이선스가 필요함 || **Microsoft 365** · [Introducing unified tasks and plans for Copilot and Microsoft 365](https://techcommunity.microsoft.com/blog/plannerblog/introducing-unified-tasks-and-plans-for-copilot-and-microsoft-365/4573958) · 📅 11/18/26 | Outlook, Teams, Planner, Loop, Copilot 전반의 플랜을 하나의 Azure 기반 위에서 통합하며, 가격 변경은 없음<br>Planner MCP server(Work IQ API)와 Microsoft Cowork용 Planner Plugin을 추가함; 이 서버는 통합 플랜만 지원하며, 종속 관계, 작업 기록, 사용자 지정 필드는 제외됨([새로운 기능](https://support.microsoft.com/en-us/planner/whats-new-in-microsoft-planner), 📄 상시 갱신 문서)<br>미리 대비할 사항: **To Do 앱은 6/30/27에 종료**되며, Microsoft는 Dataverse 기반 플랜에 대한 투자를 중단함 |
| **Microsoft 365** · [Planner Agent task assignment, catch-up, and memory](https://mc.merill.net/message/MC1539002) (Message Center 아카이브) · 📅 11/5/26 | 2026년 12월 출시 예고: 공유 기본 플랜에서 사람에게 작업 배정, 반복 후속 확인 설정, Copilot 메모리 저장 또는 삭제<br>Copilot 라이선스가 필요하며, 관리자 조치 없이 기본으로 켜짐<br>부족한 점: 프리미엄 플랜은 지원하지 않으며, 작업 삭제나 변경 취소가 불가능함 |
| **Microsoft 365** · [Planner Agent adds task assignment and memory](https://techcommunity.microsoft.com/blog/plannerblog/whats-new-in-microsoft-planner--september-2026/4560866) · 📅 9/30/26 | 채팅 기반 작업 생성과 필터링이 기본(비프리미엄) Planner 플랜에 출시됨<br>이전의 **30개 작업** 생성 제한이 제거됨 |
| **Microsoft 365** · [Introducing the new Copilot with Home, Code and Autopilot](https://blogs.microsoft.com/blog/2026/09/25/introducing-the-new-copilot-with-home-code-and-autopilot/) · 📅 9/25/26 | Autopilot은 자체 아이덴티티, 메모리, 컴퓨터, 작업 공간을 가진 상시 작동 지속형 에이전트임<br>프로젝트와 작업 후속 처리를 포함한 여러 단계 작업을, 체크인 사이에도 사람 없이 계속 진행시킴 |
| **Microsoft 365** · [Planner Agent reaches general availability](https://techcommunity.microsoft.com/blog/plannerblog/planner-agent-in-microsoft-365-copilot-is-now-generally-available/4527629) · 📅 6/15/26 | AI가 생성한 플랜, 작업, 업데이트는 기본적으로 초안 모드로 들어가며, 확정되기 전에 사람이 검토함 |
| **Zoom** · [AI Companion drives conversations to completion](https://news.zoom.com/ec26-zoom-ai/) · 📅 3/10/26<br>[Zoom MCP servers](https://developers.zoom.us/docs/mcp/) · 📄 상시 갱신 문서 | Custom AI Companion이 템플릿을 갖춘 에이전트·워크플로 빌더를 추가해 CRM 업데이트나 보고서 생성 같은 작업을 자동화함<br>워크플로가 감사 메일 작성이나 Salesforce에 고객 메모 입력 같은 회의 후 산출물을 완료하며, 커넥터는 ServiceNow, Box, Google Drive 등으로 확장됨<br>공식 Zoom MCP servers를 통해 외부 AI 클라이언트가 Zoom에 연결할 수 있음 |


Microsoft의 [정식 출시(GA) 발표](https://techcommunity.microsoft.com/blog/plannerblog/planner-agent-in-microsoft-365-copilot-is-now-generally-available/4527629) (📅 6/15/26)에 문서화된 Planner Agent의 흐름은 다음과 같습니다. AI가 생성한 모든 플랜, 작업, 업데이트는 사람이 승인하기 전까지 초안 상태로 유지됩니다.

```mermaid
flowchart TD
    A["Microsoft 365 Copilot Chat에서의 사용자 프롬프트"] --> B["Planner Agent가 요청을 해석"]
    B --> C["복잡한 지시는 고급 추론으로 자동 라우팅"]
    C --> D["기본적으로 초안 모드로 플랜, 작업, 업데이트 생성"]
    D --> E["사용자가 초안을 검토하고 수정"]
    E --> F["변경 사항이 확정되기 전에 사용자가 승인"]
```

## 📈 3. 엔터프라이즈 PPM

| 출처 | PM을 위해 에이전트가 하는 일 |
|---|---|
| **Planview** · [14 Ways Organizations Are Managing Portfolios with Planview Anvi](https://blog.planview.com/14-ways-organizations-are-managing-portfolios-with-planview-anvi/) · 📅 10/30/26 | 사용자들이 **주간 포트폴리오 상태 보고서를 일정에 따라 자동 생성**하고 배포 목록에 이메일로 보내며, 새로 리스크가 생긴 작업을 알려주는 경영진 요약을 요청 없이 추가하는 에이전트를 구축함<br>"이 포트폴리오의 모든 프로젝트를 찾아서 프로젝트 매니저를 업데이트해줘" 같은 단일 지시만으로 포트폴리오 전체에 걸친 일괄 변경안이 생성됨 |
| **Planview** · [Planview Closes the Gap Between Strategic Intent and Business Outcomes](https://newsroom.planview.com/planview-closes-the-gap-between-strategic-intent-and-business-outcomes-in-the-age-of-ai/) · 📅 6/16/26 | Outcome Intelligence Graph와 Anvi MCP server를 통해 Copilot, Claude, ChatGPT가 Planview의 Anvi 에이전트를 직접 호출할 수 있음<br>Anvi 기반 Scenario Planning이 스프레드시트 기반 모델링을 몇 분짜리 작업으로 바꿔줌<br>Anvi Home을 통해 팀이 큐레이션된 프롬프트 라이브러리와 관리자 통제 기능으로 에이전트를 만들고 테스트하고 조직 전체에 배포할 수 있음 |
| **Planview** · [Planview Launches Agent Resource Management](https://newsroom.planview.com/planview-launches-agent-resource-management-redefining-portfolio-resource-management-for-the-ai-era/) · 📅 5/4/26 | Agent Resource Management가 PM Agent(상태 업데이트, 블로커 및 스탠드업 보고)와 Backlog Agent(카드의 definition-of-ready 점수화)를 추가함<br>감사 가능한 AI 에이전트 거버넌스가 런타임 정책을 통해 폭주하는 에이전트를 멈출 수 있음 |
| **Broadcom Clarity** · [General Availability Announcement for Clarity Release 16.4.3](https://community.broadcom.com/discussion/general-availability-announcement-for-clarity-release-1643) · 📅 8/10/26 | MCP Server가 Clarity 콘텐츠를 읽고, 생성하고, 업데이트함<br>하위 오브젝트와 Staffing, Page 워크스페이스에 정의 가능한 AI Agent, 에이전트 내부에서 MCP 도구 활성화 가능<br>현재 Saved View를 AI Agent 데이터 소스로 사용 가능 |
| **ServiceNow SPM** · [ServiceNow Otto for Strategic Portfolio Management](https://www.servicenow.com/docs/r/it-business-management/now-assist-for-strategic-portfolio-management-spm/now-assist-spm.html) · 📅 9/10/26 | Otto for SPM은 피드백을 요약하고, 대화형 경험으로 수요를 생성하고, 프로젝트 인사이트를 생성하고, 에픽에서 스토리를 생성함<br>[Demand Management AI Specialist](https://www.servicenow.com/ai/use-cases/demand-management-ai-specialist.html)가 들어오는 각 수요에 점수를 매기고 우선순위를 정하고 라우팅함<br>기능은 Foundation, Advanced, Prime AI 라이선스 등급에 따라 다름 |
| **Workday** · [Workday Delivers Next Wave of Agentic AI](https://blog.workday.com/en-us/workday-delivers-next-wave-agentic-ai-power-new-work-day.html) · 📅 3/26/26 | 신규 HR 에이전트로 Payroll Agent, Job Architecture Agent(얼리 액세스), Performance Agent(얼리 액세스)가 추가됨<br>[Workforce Management Agent](https://www.workday.com/en-us/ai-agents/hr/workforce-management.html)가 일정 변경, 근무 시간 기록, 교대 근무 교환을 처리함<br>프로젝트 리소스 배정보다는 인력 배치/스케줄링에 초점이 맞춰져 있으며, Workday가 현재 PM 리소스 플래닝에 제공하는 가장 가까운 기능임 |
| **Salesforce Agentforce** · [FY26 Q4 Product Releases](https://www.salesforce.com/news/stories/fy26-q4-highlights/) · 📅 2/24/26 | Agentforce for Nonprofit이 GA에 도달하며, 모금, 자원봉사 조율, 후원자 지원 에이전트와 함께 프로그램 및 케이스 워크플로 자동화를 위한 프로그램 관리 에이전트를 포함함 |

## 💬 4. 협업

| 출처 | PM을 위해 에이전트가 하는 일 |
|---|---|
| **GitHub Copilot coding agent** · [GitHub Copilot weekly releases: November 2](https://github.blog/changelog/2026-11-06-github-copilot-weekly-releases-november-2/) · 📅 11/6/26 | Copilot 앱에서 풀 리퀘스트로부터 바로 Agent Merge를 설정할 수 있어, 준비되면 Copilot이 머지하며 체크나 규칙이 대기 중인 동안에도 활성 상태를 유지함<br>앱 안에서 리뷰어 상태를 확인하는 기능과, 긴 에이전트 세션이 컨텍스트 한도에 가까워지면 압축하는 기능을 추가함 |
| **GitHub Copilot cloud agent for Linear** · [Copilot cloud agent for Linear is now generally available](https://blog.github.com/changelog/2026-07-23-copilot-cloud-agent-for-linear-is-now-generally-available/) · 📅 7/23/26 | Linear 이슈를 Copilot의 클라우드 에이전트에 직접 배정하면, 에이전트가 이슈를 분석하고 자체 임시 GitHub Actions 환경에서 작업하며, 진행 상황을 Linear 활동 타임라인에 스트리밍하고 검토용 초안 PR을 염<br>GA에서는 모델 선택, 커스텀 리포지토리 에이전트, base/작업 브랜치 제어가 추가되며 이슈별 또는 팀 전체 표준으로 설정 가능<br>GitHub 조직 소유자 설치와 Linear 워크스페이스 관리자 권한이 필요함; Copilot Pro, Pro+, Business, Enterprise에 포함됨 |
| **Microsoft Teams** · [What's New in Microsoft Teams \| October - December 2026](https://techcommunity.microsoft.com/blog/microsoftteamsblog/whats-new-in-microsoft-teams--october---december-2026/4572650) · 📅 12/4/26 | Agentic Users가 **디지털 팀원으로 채팅, 채널, 회의에 참여**함<br>Facilitator가 MCP를 통해 더 많은 도구와 연결되고, Teams 모바일에서 화자 식별과 함께 메모를 작성함<br>Teams가 **트랜스크립트를 보관하지 않고도** AI가 생성한 결정 사항, 액션 아이템, 하이라이트 요약을 만들 수 있음 |
| **Azure DevOps** · [Azure DevOps comes to Copilot Cowork](https://learn.microsoft.com/en-us/azure/devops/release-notes/2026/sprint-282-update) · 📅 11/17/26 | Microsoft Copilot Cowork용 Azure DevOps 플러그인을 통해 Copilot을 벗어나지 않고도 백로그를 검토하고, 버그를 트리아지하고, 기능 요청을 구조화된 작업 항목으로 바꿀 수 있음 |
| **Miro** · [Miro Takes Aim at the Gap Between AI Potential and Organizational Reality](https://miro.com/newsroom/miro-takes-aim-at-the-gap-between-ai-potential-and-organizational-reality/) · 📅 5/19/26 | Canvas 26은 확장된 MCP(프레임, 댓글, 도형, Mermaid/Markdown/HTML)를 통해 보드를 서드파티 에이전트가 읽고 쓸 수 있게 만듦<br>Slack, Atlassian, GitHub, Granola용 Connector를 추가함<br>프로토타입이 Claude Code나 다른 도구의 컨텍스트를 캔버스로 바로 가져옴 |
| **Miro** · [Miro Launches Collaborative AI Workflows](https://miro.com/newsroom/miro-launches-ai-workflows/) · 📅 1/12/26 | Flows(시각적 다단계 AI 자동화)와 Sidekicks(커스텀 컨텍스트와 스킬을 가진 대화형 에이전트)가 Visual Context Processing과 함께 출시됨 |
| **Lucid** · [Lucid Software advances MCP Server offering, debuts Process Agent](https://www.prnewswire.com/news-releases/lucid-software-advances-mcp-server-offering-and-lucid-ai-capabilities-debuts-process-agent-to-boost-speed-and-clarity-across-teams-302725846.html) · 📅 3/26/26 | Process Agent는 다이어그램을 만들기 전에 범위, 리스크 분석, 승인 핸드오프를 확인하는 질문을 던진 다음, 텍스트나 음성 프롬프트를 다이어그램으로 바꿈<br>MCP server가 어떤 MCP 클라이언트(ChatGPT, Claude, Copilot, Cursor)에서든 다이어그램 생성을 추가하며, 사용자가 LLM에서 말로 설명한 편집 내용을 적용하는 Edit Document API도 포함함 |

## 🎬 동영상

이 에이전트들의 벤더 데모 영상은 [09: 내장 에이전트 데모](09-learn-videos-and-courses.md#-내장-에이전트-데모)에서 볼 수 있습니다.

⬅ [02 워크플로](02-practitioner-workflows.md) · [목차로 돌아가기](README.md) · [04 커넥터](04-connectors-mcp-and-skills.md) ➡
