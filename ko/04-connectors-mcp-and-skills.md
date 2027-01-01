# 🔌 커넥터: 프로그램 관리를 위한 MCP 서버와 스킬

MCP(Model Context Protocol) 서버는 AI 어시스턴트가 PM 도구를 읽고 쓸 수 있게 해주며, 스킬(skill)은 반복 가능한 워크플로(지침과 스크립트)를 패키징해 어시스턴트가 필요할 때 불러옵니다.

## 🎯 한눈에 보기

| 핵심 내용 | 출처 |
| --- | --- |
| Claude용 MCP 커넥터(connector) **10,000+** 개, MCP SDK 다운로드는 월 **7억** 건 돌파 | [Anthropic: MCP servers can now ship skills, run tasks, and more](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · 📅 11/24/26 |
| 공식 MCP 레지스트리(Official MCP Registry)에 등재된 서버 **86,973** 개(두 달 전 40,565개에서 증가), 아직 프리뷰(preview) 라벨 | [DEV: I read all 86,973 servers in the MCP Registry](https://dev.to/vsynary/i-read-all-86973-servers-in-the-mcp-registry-it-doubled-in-two-months-i77) · 📅 12/9/26 |
| 스킬 **100만** 개 게시, 70여 개 에이전트 플랫폼에서 설치 수 약 **2억 8,000만** 건 | [Anthropic: Donating Agent Skills to the Agentic AI Foundation](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) · 📅 10/22/26 |
| MCP 도구 포이즈닝(tool poisoning) 테스트 케이스의 **22.9%** 가 실제 도구 실행까지 성공, 에이전트 프레임워크 12개와 모델 18개 대상 | [arXiv: MCP tool poisoning, a cross-framework measurement](https://arxiv.org/abs/2611.03555) · 📅 11/2/26 |
| Atlassian Rovo MCP v2: 도구 **220+** 개, 동일한 Jira/Confluence 작업에서 v1 대비 토큰 최대 **25%** 절감 | [Atlassian MCP brings more of your work within reach of any AI agent](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) · 📅 10/6/26 |
| GitHub Agentic Workflows(`gh aw`)가 [**10/28/26**에 GA](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/) 도달; GitHub 자체 `gh-aw` 저장소에서 [**360+** 개의 활성 에이전틱 워크플로](https://github.github.com/gh-aw/blog/2026-11-18-agent-of-the-day/) 실행 중 | [GitHub Changelog: GitHub Agentic Workflows generally available](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/) · 📅 10/28/26 |

## 📑 목차

1. [배경](#-1-배경)
2. [공식 서버](#-2-공식-서버)
3. [Jira, Confluence, GitHub: 자동화는 어디까지 가능한가](#-3-jira-confluence-github-자동화는-어디까지-가능한가)
4. [연결하기 전에: 보안](#-4-연결하기-전에-보안)
5. [커뮤니티 서버](#-5-커뮤니티-서버)
6. [스킬 라이브러리](#-6-스킬-라이브러리)
7. [CLI 확장](#-7-cli-확장)
8. [예시](#-8-예시)

```mermaid
flowchart TD
    AI["AI 어시스턴트<br/>(Claude, ChatGPT, Copilot, Gemini)"] --> MCP["MCP"]
    MCP --> T["PM 도구:<br/>Jira, Confluence, Microsoft Planner,<br/>Slack, GitHub, Asana, monday.com"]
    AI --> Skills["스킬: 재사용 가능한 지침"]
```

## 🗒 1. 배경

| 출처 | 내용 |
| --- | --- |
| [Model Context Protocol: introduction](https://modelcontextprotocol.io/docs/getting-started/intro) · 📄 상시 갱신 문서 | 외부 도구와 데이터에 AI 어시스턴트를 연결하는 Anthropic의 오픈 프로토콜 |
| [Anthropic: Agent Skills overview](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) · 📄 상시 갱신 문서 | SKILL.md 형식: 어시스턴트가 필요할 때만 불러오는 지침과 스크립트 |
| [anthropics/skills](https://github.com/anthropics/skills) · 📄 상시 갱신 문서 | 공식 예시 스킬; 직접 스킬을 작성할 때 쓰는 템플릿 |
| [Anthropic: MCP servers can now ship skills, run tasks, and more with Claude](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · 📅 11/24/26 | "Skills over MCP"가 11/24/26에 퍼블릭 베타로 출시됨(Claude Code에서는 12/18/26 v2.1.353부터 정식 출시): 서버가 도구와 함께 스킬을 게시하며, 필요할 때만 로드됨; Atlassian이 얼리 어답터<br>Tasks와 Elicitation(백그라운드 작업, 작업 중간 확인)이 이제 GA(정식 출시)<br>MCP SDK 다운로드는 월 **7억** 건 돌파([7/28/26](https://claude.com/resources/articles/bringing-mcp-2026-07-28-to-claude) 기준 4억 건에서 증가), Claude용 MCP 커넥터 **10,000+** 개 |
| [Anthropic: Donating Agent Skills to the Agentic AI Foundation](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) · 📅 10/22/26 | Agent Skills가 Anthropic 전용 표준에서 MCP와 함께 Linux Foundation 산하 Agentic AI Foundation으로 이전<br>**70+** 개 에이전트 플랫폼이 통합 완료<br>스킬 **100만** 개가 게시되었고 설치 수는 약 **2억 8,000만** 건 |
| [Official MCP Registry](https://registry.modelcontextprotocol.io/) · 📅 12/9/26 | 커뮤니티가 운영하는(Anthropic 제품은 아니지만 Anthropic도 기여) 공개 등재 MCP 서버의 중앙화된 메타데이터 인덱스<br>12/9/26 기준 서버 **86,973** 개로, 두 달 전 40,565개에서 증가([DEV: 레지스트리 전체 크롤링](https://dev.to/vsynary/i-read-all-86973-servers-in-the-mcp-registry-it-doubled-in-two-months-i77)), 아직 프리뷰 라벨<br>Anthropic은 별도로 자체 검증된 Claude 커넥터 디렉터리(Claude 앱 내, 로그인 필요)를 통해 리뷰된 공식 서버를 큐레이션 |
| [Interoperable Context: an open letter](https://interoperable-context.org/en/letter) (OpenAI, Notion, Microsoft, NVIDIA) · 📅 12/7/26 | 사용자가 선택한 에이전트를 사용자가 통제하는 컨텍스트와 짝지을 수 있게 하겠다는 서약<br>MCP, AGENTS.md, Agent Skills, Agent Plugins를 기존 기반으로 명시 |
| [VS Code 1.147](https://code.visualstudio.com/updates/v1_147) · 📅 12/3/26 | Skills over MCP(SEP-2640)가 기본 활성화 상태로 출시: MCP 서버의 스킬이 슬래시 명령으로 표시되며, VS Code가 이를 로드하기 전에 서버별 1회성 승인 프롬프트가 나타남<br>`chat.agentHost.mcpSkills.enabled`로 옵트아웃 가능; Copilot 하네스 필요(Local 하네스는 사용 중단 권고(deprecated) 상태이며 2027년 2월 제거 예정)<br>Agent Skills가 이제 Claude를 넘어 확산되었음을 확인: Anthropic, Microsoft, MCP 서버 벤더들이 하나의 스킬 포맷을 공유 |

## 🧰 2. 공식 서버

| 도구 | 호스팅 및 인증 | 클라우드 / Data Center | 주요 사항 |
| --- | --- | --- | --- |
| [Atlassian Rovo MCP server](https://github.com/atlassian/atlassian-mcp-server) (Jira, Confluence, JSM, Compass) · 📄 상시 갱신 문서 | 호스팅형, OAuth(`mcp.atlassian.com/v2/mcp`); [설정 가이드](https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/) | 클라우드 전용(Server/Data Center는 아래 커뮤니티 서버로 가능) | [변경 기록](https://developer.atlassian.com/cloud/rovo-mcp/changelog/) · 📅 12/23/26 · `updateGoal`(12/22/26)과 Focus Area 태그(12/23/26) 추가<br>[v2 공지](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) · 📅 10/6/26 · **220+** 개 도구, v1 대비 토큰 최대 **25%** 절감<br>[크레딧](https://support.atlassian.com/rovo/docs/rovo-usage-limits/): Standard 사용자당 25, Premium 70, Enterprise 150; 12/3/26부터 초과 시 크레딧당 $0.01<br>12/1/26: 관리자가 하나의 연결로 둘 이상의 사이트와 워크스페이스에 접근할 수 있게 할지 선택 가능(2026년 12월 초 순차 적용)<br>[`generate-status-report`](https://github.com/atlassian/atlassian-mcp-server/tree/main/skills/generate-status-report) 스킬; [Atlassian + Anthropic partnership guide](https://www.atlassian.com/partnerships/anthropic/guide)도 참고 |
| [Trello MCP server](https://trello.com/mcp) · 📄 상시 갱신 문서 | 호스팅형, OAuth 2.0(`mcp.trello.com/v1`); Atlassian Rovo MCP와는 별도로 제공되며, Atlassian은 이를 Trello까지 확장할 계획 | 클라우드 전용 | 보드, 리스트, 카드를 Trello에서와 동일한 접근 권한으로 사용<br>영구 삭제 불가(보관만 가능) |
| [Microsoft Planner MCP server](https://techcommunity.microsoft.com/blog/plannerblog/enable-agentic-work-management-with-microsoft-planner-mcp-server/4529339) · 📅 6/16/26 | Microsoft Work IQ API의 일부 | 클라우드 전용 | 6/16/26 GA<br>기본(Basic) 플랜만 지원; 프리미엄 기능(종속성, 커스텀 필드)은 아직 미지원<br>[공식 Microsoft MCP 서버 카탈로그](https://github.com/microsoft/mcp) |
| [Slack MCP server](https://docs.slack.dev/ai/slack-mcp-server/) · 📅 11/6/26 | 호스팅형, 관리자 승인 필요 | 클라우드 전용 | Real-Time Search API와 함께 [2/17/26 GA](https://slack.com/blog/news/mcp-real-time-search-api-now-available)<br>메시지 검색, 읽기, 게시<br>[Slackbot MCP Client](https://docs.slack.dev/changelog/2026/06/18/slackbot-mcp-client)(6/18/26)로 Slack이 외부 MCP 서버의 도구를 호출 가능 |
| [GitHub MCP server](https://github.com/github/github-mcp-server) · 📅 12/17/26 | 호스팅형 원격(OAuth) 또는 자체 호스팅/로컬; 읽기 전용 모드 제공 | GitHub.com 및 Enterprise | 이슈, PR, 프로젝트<br>[v2.2.0 "The one with Skills"](https://github.com/github/github-mcp-server/releases/tag/v2.2.0) · 📅 11/16/26 · 서버 지침(instructions)을 `--features=skills`로 필터링된 MCP 스킬로 대체<br>[GitHub 인증 MCP 서버를 통해 Azure DevOps, Trello 등 **17** 개 서비스가 Copilot과 추가 연동, 기존 **30+** 개에 합류](https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/) · 📅 12/3/26<br>[v2.4.1](https://github.com/github/github-mcp-server/releases/tag/v2.4.1) · 📅 12/17/26 · [`list_code_quality_findings`](https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/) 📅 12/17/26 (Code Quality 활성화 필요, GitHub Enterprise Server에서는 미지원), PR 자동 병합 도구, 이슈 기획 상태(Draft 포함)를 추가<br>[v2.4.2](https://github.com/github/github-mcp-server/releases/tag/v2.4.2) · 📅 12/22/26 · `get_file_blame`이 Insiders 모드에서 벗어났고, 보안 경고가 반환할 필드를 에이전트가 선택 가능<br>[PR 아티팩트](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/) · 📅 12/15/26 (퍼블릭 프리뷰): `pull_request_artifacts` 기능이 켜져 있으면 에이전트가 PR의 증빙을 읽고 씀(v2.3.0+) |
| [GitHub Noodles](https://blog.github.com/changelog/2026-12-15-github-noodles-in-technical-preview/) · 📅 12/15/26 | 테크니컬 프리뷰, 초대/대기자 명단 전용 | GitHub.com | 저장소 옆에 두는 사람과 코딩 에이전트 공용 작업 공간: 문서, 화이트보드, 클릭 가능한 HTML 목업, 담당자와 마감일이 있는 결정 사항<br>Claude를 포함한 로컬 에이전트는 MCP 서버, 도구, 스킬을 번들한 Noodles 플러그인으로 연결해 작업 공간을 읽고 진행 상황을 게시<br>GA 일정은 미정; Noodles 내 Copilot 기능은 GitHub AI Credits로 과금 |
| [MCP Apps in the GitHub Copilot app](https://blog.github.com/changelog/2026-12-16-mcp-apps-in-ghcp-app-public-preview/) · 📅 12/16/26 | 퍼블릭 프리뷰, 연결된 MCP 서버가 MCP App을 반환할 때 트리거됨 | GitHub.com(Copilot 앱) | 도구의 출력이 대화나 세션 사이드 패널 안에서 인터랙티브 UI(차트, 대시보드, 폼)로 렌더링될 수 있음. 예: 지연 시간 차트용 Datadog MCP server, 아키텍처 다이어그램용 Excalidraw MCP server<br>인터랙티브 뷰가 없는 도구는 기존과 동일하게 동작 |
| [Copilot Automations: easier sharing and new tools](https://blog.github.com/changelog/2026-12-15-copilot-automations-easier-sharing-and-new-tools/) · 📅 12/15/26 | 호스팅형, 클라우드에서 실행되는 자동화(프롬프트 + 트리거 + 도구) | GitHub.com | 자동화를 다른 저장소로 복사하거나, 해당 자동화의 트리거·도구·프롬프트 스냅샷을 담은 링크로 공유할 수 있음<br>이슈/PR 아티팩트를 읽고 생성·관리 가능, 예: 보고된 버그를 재현해 재현 단계를 첨부하거나 브라우저에서 PR을 테스트해 결과를 첨부함 |
| [GitHub Copilot for Jira](https://docs.github.com/en/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-jira) (클라우드 에이전트) · 📅 6/25/26 | Atlassian Forge 앱과 GitHub App 둘 다 필요 | Rovo가 활성화된 Jira Cloud + GitHub | 6/25/26 GA([변경 기록](https://github.blog/changelog/2026-06-25-github-copilot-for-jira-is-now-generally-available/)); 할당/@멘션/Jira 자동화 트리거로 초안 PR이 열리고 **진행 상황이 Jira 이슈에 실시간으로 스트리밍됨**<br>프리뷰 기간 중 MCP를 통한 Confluence 컨텍스트 지원이 제공됨; 연결된 GitHub 에이전트 패널에서의 후속 지시가 동일한 PR을 업데이트 |
| [Asana MCP server](https://developers.asana.com/docs/using-asanas-mcp-server) · 📅 6/4/26 | 호스팅형, OAuth, Streamable HTTP(`mcp.asana.com/v2/mcp`) | 클라우드 전용 | [v2가 2/4/26 GA, 8/5/26에 v1을 완전히 대체](https://forum.asana.com/t/new-v2-mcp-server-now-generally-available/1122647)<br>[`create_tasks`, `add_comment`, `create_project_status_update`](https://developers.asana.com/docs/mcp-tools-reference) 추가 |
| [monday.com MCP](https://developer.monday.com/api-reference/docs/mondaycom-mcp) · 📄 상시 갱신 문서 | 호스팅형 | 클라우드 전용 | GraphQL API 기반 도구 **60+** 개<br>플랜별 [일일 API 호출 한도](https://developer.monday.com/api-reference/docs/rate-limits) · 📄 상시 갱신 문서 · Free **200**, Standard/Basic **1,000**, Pro **10,000**, Enterprise **25,000**<br>[SSE는 완전히 폐지되고 Streamable HTTP만 지원](https://developer.monday.com/api-reference/docs/integrate-with-monday-mcp)(`mcp.monday.com/mcp`)<br>앱 개발용 별도 Apps MCP 제공 |
| [Linear MCP server](https://linear.app/docs/mcp) · 📅 12/3/26 | 호스팅형, OAuth 2.1, Streamable HTTP(SSE는 지원 중단되었으나 폴백으로 계속 사용 가능) | 클라우드 전용 | [이니셔티브/마일스톤/프로젝트 업데이트 도구](https://linear.app/changelog/2026-02-05-linear-mcp-for-product-management) 2/5/26에 추가<br>[Linear Documents](https://linear.app/changelog/2026-12-03-linear-documents) 📅 12/3/26: 프로젝트와 함께 명세서를 관리하는 문서로, Linear Agent나 MCP로 연결된 모든 에이전트가 수정 가능<br>같은 릴리스: 이제 MCP 연결을 특정 팀으로 제한할 수 있으며, 읽기와 쓰기 모두에 적용 |
| [Notion MCP](https://developers.notion.com/guides/mcp/get-started-with-mcp) · 📄 상시 갱신 문서 | 호스팅형, OAuth, Streamable HTTP(`mcp.notion.com/mcp`); 자체 호스팅 저장소는 더 이상 적극적으로 관리되지 않음 | 클라우드 전용 | 기존 SSE 엔드포인트는 2/23/27 폐지<br>[Notion 3.8 Skills API](https://www.notion.com/releases/2026-10-13) · 📅 10/13/26 · GitHub를 통해 SKILL.md 페이지를 Claude, ChatGPT 등 다른 에이전트와 동기화<br>[전면 개편된 Notion MCP](https://www.notion.com/releases/2026-10-19) 📅 10/19/26: 메모리 동기화 출시, MCP를 통한 스킬은 곧 제공 예정으로 발표<br>[makenotion/claude-code-notion-plugin](https://github.com/makenotion/claude-code-notion-plugin) · 📄 상시 갱신 문서 · MCP 서버와 Cookbook 스킬을 원클릭 설치 |
| [Smartsheet MCP server](https://developers.smartsheet.com/ai-mcp/smartsheet/mcp-server) · 📄 상시 갱신 문서 | 호스팅형 | 클라우드 전용 | ChatGPT, Microsoft 365 Copilot, Gemini Enterprise에서도 접근 가능<br>시나리오 플래닝/포트폴리오 도구(`list_portfolios`, `get_portfolio`) 추가<br>스탠드업 준비와 리스크 점검을 위한 오픈소스 CLI Agent Power Tools 제공 |
| [ClickUp MCP server](https://developer.clickup.com/docs/connect-an-ai-assistant-to-clickups-mcp-server) · 📅 12/3/26 | 호스팅형, OAuth 2.1 전용(`mcp.clickup.com/mcp`) | 클라우드 전용 | GA, 도구 **73** 개: 작업, 문서, 시간 추적, 댓글<br>[`clickup_delete_task`/`clickup_delete_comment`](https://developer.clickup.com/docs/mcp-tools)는 민감한 삭제 도구로 분류됨 |
| [ProjectManager MCP server](https://www.projectmanager.com/blog/mcp-server) · 📅 12/7/26 | 호스팅형 | 클라우드 전용 | 실제 프로젝트, 작업, 팀 워크로드에 읽기/쓰기 접근<br>Claude, ChatGPT, GitHub Copilot, Cursor와 연동 |
| [Celoxis MCP](https://www.celoxis.com/kb/latest/mcp/concepts/overview) · 📄 상시 갱신 문서 (베타) | 액세스 토큰, SaaS 및 온프레미스 계정 모두 지원 | 둘 다 | 자연어로 프로젝트, 작업, 담당자, 리포트에 접근하며 사용자 본인 권한을 그대로 따름<br>데스크톱 앱만 지원(ChatGPT Desktop, Claude Desktop, Cursor), 브라우저 기반 클라이언트는 미지원 |
| [Wrike MCP server](https://developers.wrike.com/docs/wrike-mcp-server-overview) · 📄 상시 갱신 문서 | 호스팅형, Streamable HTTP(`mcp.wrike.com/v2`), 모든 플랜에서 베타 종료 | 클라우드 전용 | [도구 **34** 개](https://developers.wrike.com/docs/available-tools-on-wrike-mcp): 검색, 작업/프로젝트 생성, 최대 20개 항목 일괄 업데이트, 승인, 요청 양식<br>삭제, 시간 추적, 웹훅 도구는 아직 미지원<br>Claude, ChatGPT, Gemini에도 내장; v1은 지원 중단(deprecated), 2/28/27에 지원 종료 |
| [Azure DevOps MCP server](https://github.com/microsoft/azure-devops-mcp) · 📅 8/5/26 | 기존 로컬/stdio 서버보다 호스팅형 원격 서버 권장(Streamable HTTP, Microsoft Entra 인증) | Azure DevOps Services(클라우드)만 지원, 온프레미스는 불가 | [8/5/26 GA](https://devblogs.microsoft.com/devops/azure-devops-remote-mcp-server-ga/)<br>작업 항목, PR, 빌드, 테스트 계획<br>전용 Boards 툴셋: 작업 항목 조회, 생성, 수정, 연결, 댓글 |
| [Airtable MCP server](https://airtable.com/developers/agents/mcp/getting-started) · 📄 상시 갱신 문서 | 호스팅형(`mcp.airtable.com/mcp`), 모든 플랜에 포함 | 클라우드 전용 | 2026년 8월에 스킬 라이브러리 추가, 런칭 조율과 로드맵을 위한 product-ops 스킬 포함<br>비빌더(non-builder)는 양식/인터페이스 접근만 가능<br>[자동화](https://community.airtable.com/announcements-6/new-build-and-manage-automations-with-ai-agents-48471)는 사람이 직접 활성화할 때까지 일시 중지 상태로 만들어짐; 레코드 생성/업데이트/조건 일치, 예약 시간, 양식 제출, 뷰 진입 트리거는 완전히 지원 |
| [Basecamp MCP](https://github.com/basecamp/basecamp-cli) · 📄 상시 갱신 문서 | 로컬 stdio 전용, 공식 Basecamp CLI에 내장되어 제공(`basecamp mcp`) | 해당 없음 | 도메인 게이트웨이 도구 **16** 개, `--read-only` 모드 제공<br>이 로컬 서버는 웹 클라이언트를 지원하지 않음; ChatGPT, Claude, Grok은 Basecamp의 공식 커넥터를 사용함(11/3/26, [03](03-built-in-agents.md#-1-업무-관리) 참고) |
| [Superhuman Docs (formerly Coda) MCP: tools and endpoints](https://docs.superhuman.com/@bharat-batra/tools-and-endpoints) · 📄 상시 갱신 문서 | 호스팅형 | 클라우드 전용 | 도구로 여러 문서의 콘텐츠를 읽고 씀<br>되돌릴 수 없는 문서 영구 삭제 포함 |
| [Plane MCP server](https://github.com/makeplane/plane-mcp-server) · 📄 상시 갱신 문서 | 호스팅형(`mcp.plane.so/http/mcp`) 또는 자체 호스팅, MIT 라이선스 | 둘 다(오픈소스) | 도구 **33** 개: 작업 항목, 사이클, 모듈, 릴리스, 고객 |
| [Aha! Software MCP server](https://www.aha.io/blog/introducing-the-aha-software-mcp-server) · 📄 상시 갱신 문서 | 공식 | 클라우드 | 이니셔티브, 기능, 요구사항, 로드맵<br>계정의 AI 제어 설정에서 수정 권한을 활성화하면 레코드 생성/수정 가능(삭제는 불가) |
| [Productboard MCP server](https://support.productboard.com/hc/en-us/articles/52211546007443-Productboard-MCP-server) · 📅 12/2/26 | 호스팅형, OAuth 2.1(`mcp.productboard.com`); 워크스페이스 관리자가 활성화해야 함 | 클라우드 전용 | 10/29/26에 모든 플랜에서 GA, Spark 크레딧 미사용<br>[도구 레퍼런스](https://developer.productboard.com/reference/mcp-tool-reference) · 📅 12/21/26 · 어떤 도구도 문서, 노트, 엔터티를 삭제할 수 없음<br>지원 중단(deprecated)된 `spaces_*` 도구는 1/16/27에 제거 예정(`locations_*`가 대체) |
| [OpenProject MCP server](https://www.openproject.org/docs/system-admin-guide/ai/mcp-server/) · 📄 상시 갱신 문서 | 사용자 인스턴스에 내장(`/mcp`); 개인 API 토큰 또는 OAuth | 둘 다(오픈소스) | [18.0부터 Community 에디션에서 무료](https://www.openproject.org/docs/release-notes/18-0-0/) · 📅 12/2/26<br>작업 패키지(work package) 생성 및 수정<br>작업 패키지를 삭제하는 도구는 없음(시간 기록과 관계는 삭제 가능) |
| [Miro MCP server](https://developers.miro.com/docs/miro-mcp) · 📅 2/2/26 | 공식(`mcp.miro.com`) | 클라우드 | [**1,900만** 건 이상의 도구 호출](https://miro.com/blog/miro-mcp-server/)이 2026년 2월 출시 이후 발생; 사용자 4명 중 3명은 엔지니어링 외부(제품, 운영, PM)<br>보드, 다이어그램, 문서, 테이블을 읽고 생성; 코드나 PR로부터 다이어그램 생성; 댓글 스레드 해결 |
| [Lucid MCP server](https://help.lucid.co/hc/en-us/articles/42578801807508) · 📄 상시 갱신 문서 | 공식(`mcp.lucid.app/mcp`) | 클라우드 | 프롬프트로 Lucidchart/Lucidspark 다이어그램과 프로세스 문서를 검색·생성<br>Edit Document API로 다이어그램을 그 자리에서 수정, ChatGPT Apps SDK 연동도 제공([3/26/26 발표](https://www.prnewswire.com/news-releases/lucid-software-advances-mcp-server-offering-and-lucid-ai-capabilities-debuts-process-agent-to-boost-speed-and-clarity-across-teams-302725846.html)) |
| [Figma MCP server](https://developers.figma.com/docs/figma-mcp-server/) · 📄 상시 갱신 문서 | 공식 원격(`mcp.figma.com/mcp`) | 클라우드 | 코드 생성을 위해 디자인 컨텍스트(컴포넌트, 변수, 레이아웃)를 읽음<br>Figma Design, FigJam, Slides에 다시 기록<br>FigJam 로드맵/회고와 오픈 베타 Figma Specs 기능을 통해 PM 업무와도 관련 |
| [Zoom MCP servers](https://developers.zoom.us/docs/mcp/) · 📄 상시 갱신 문서 | 공식 제품군(`mcp.zoom.us`) | 클라우드 | 회의, 녹화, 트랜스크립트, My Notes, Canvas, Zoom 및 연결된 서드파티 앱(Google Drive, Salesforce 등) 전반의 에이전틱 검색<br>Claude, ChatGPT, Codex, Microsoft 365 Copilot용 내장 커넥터 제공 |
| [Google Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers) · 📅 11/24/26 | 공식, Google 호스팅 | 클라우드 | 11/24/26 GA: Calendar, Drive, Docs, Sheets, Slides, Chat, Tasks<br>MCP form elicitation(사용자 확인 요청)을 통한 휴먼인더루프 승인이 민감한 작업(전송, 공유, 삭제, 휴지통 이동)을 통제<br>무료 [표준 등급(Standard Tier)](https://developers.google.com/workspace/guides/quota-usage-tiers)은 프로젝트/제품당 일 MCP 요청 **5,000** 건; [AI 에이전트는 REST API 직접 호출 대신 MCP나 Workspace CLI를 사용해야 함](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html), 2/1/27부터 적용 |
| [Microsoft Agent 365 / Work IQ MCP servers](https://github.com/microsoft/mcp) · 📅 11/3/26 | 사전 인증된 공식 서버, Microsoft 365 Copilot 라이선스와 테넌트 관리자 승인 필요 | 클라우드 | Outlook 메일/캘린더, Teams, SharePoint, OneDrive, Word<br>[Work IQ의 SharePoint 도구](https://techcommunity.microsoft.com/blog/spblog/introducing-sharepoint-tools-in-work-iq/4569917)(SharePoint용 Copilot이 쓰는 것과 동일한 작업 **60+** 개)가 11/3/26 퍼블릭 프리뷰에 도달, Microsoft 365 Copilot 라이선스와 별개로 Copilot Credits로 과금 |
| [Box MCP server](https://developer.box.com/guides/box-mcp) · 📄 상시 갱신 문서 | 공식 호스팅 게이트웨이; 관리자가 Admin Console에서 MCP를 활성화해야 함 | 클라우드 | Box 보안 정책을 그대로 유지<br>기존 자체 호스팅 커뮤니티 서버는 이 호스팅 서버로 대체되어 사용 중단(deprecated) |
| [Dropbox MCP servers](https://help.dropbox.com/integrations/connect-dropbox-mcp-server) · 📄 상시 갱신 문서 | 공식 서버 2종 | 클라우드 | 읽기/쓰기 파일 서버(`mcp.dropbox.com/mcp`, 베타): 파일, Dropbox Sign, Paper<br>읽기 전용 Dash 검색 서버는 연결된 도구(Google Workspace, Slack, GitHub) 전반을 검색 |
| [Salesforce Hosted MCP Servers](https://developer.salesforce.com/blogs/2026/04/salesforce-hosted-mcp-servers-are-now-generally-available) · 📅 4/29/26 | 공식 호스팅, 4/29/26부터 GA | 클라우드 | 조직 데이터, 플로우, Apex 액션을 노출<br>인증된 사용자별로 기존 CRUD/필드 레벨 보안/공유 권한을 그대로 적용<br>[프로덕션 조직은 사용량 기반 과금이 필요](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/hosted-mcp-servers-overview.html)하며, 샌드박스 등 비프로덕션 조직은 사용량 기반 과금 없이 운영 |
| [ServiceNow MCP Server Console](https://www.servicenow.com/community/servicenow-otto-articles/action-fabric-mcp-server-mcp-client-and-a2a-explained/ta-p/3557794) · 📅 6/16/26 | 인스턴스 호스팅, ServiceNow AI Control Tower가 관리 | 클라우드(인스턴스 호스팅) | ServiceNow "Action Fabric"의 일부<br>[기본 제공 서버](https://www.servicenow.com/community/itsm-blog/servicenow-launches-out-of-the-box-mcp-servers-for-claude/ba-p/3596376)가 ITSM, ITOM, CMDB, SPM 대상으로 9/10/26에 Claude, Copilot, Gemini용으로 GA<br>Zurich Patch 9 또는 Australia Patch 2 이상 필요 |
| [Workday Agent-Ready Tools](https://www.workday.com/en-us/ai-platform/agent-tools-mcp.html) · 📅 10/23/26 | MCP 기반 커넥터, [Workday Rising 2026](https://newsroom.workday.com/2026-10-13-Workdays-Trusted-Agent-Platform-Now-Delivers-Headless-Access-to-HR-and-Finance%2C-Letting-Customers-Build-and-Run-Lawful-AI-Agents) 기준(10/13/26) 외부 에이전트용 GA | 클라우드 | HR 및 재무 데이터<br>별도의 [Adaptive Planning MCP 서버](https://doc.workday.com/adaptive-planning/en-us/what-s-new/releases/2026r2-release-notes/2026r2-planning-for-hcm-and-financials/adaptive-planning-mcp-server.html)가 10/23/26에 제한적 출시(limited availability)에 도달<br>[Extend Professional 라이선스 필요](https://doc.workday.com/admin-guide/en-us/workday-ai/agents/external-agents/connect-an-external-agent-with-workday-mcp.html) |

## 🔗 3. Jira, Confluence, GitHub: 자동화는 어디까지 가능한가

오늘날 엔드투엔드 PM 파이프라인은 호스팅형 Atlassian 서버, GitHub 서버, CI 시스템을 연결하며, 쓰기 작업이 신뢰 경계를 넘을 때마다 사람의 승인 게이트를 둡니다.

```mermaid
flowchart TD
    A["회의록 또는<br>Slack 스레드"] --> B["에이전트<br>(Claude Code, Copilot)"]
    B --> C["이슈 생성/수정<br>(Atlassian Rovo MCP)"]
    C --> D["PR 오픈, 이슈 연결<br>(GitHub MCP, gh CLI)"]
    D --> E["CI 실행<br>(GitHub Actions, gh aw)"]
    D --> I["Code Quality 발견 사항 나열/분류<br>(GitHub MCP list_code_quality_findings)"]
    E --> H["이슈/PR에 첨부되는 증빙<br>(Copilot Automations 아티팩트)"]
    I --> H
    H --> F["상태 페이지/릴리스 노트<br>(Rovo MCP: Confluence)"]
    F --> G["주간 보고서<br>(generate-status-report 스킬)"]
    E -.->|"승인 게이트"| D
    C -.->|"승인 게이트"| B
```

각 서버 자체 문서를 기준으로 한 **기능 매트릭스**:

| PM 작업 | Atlassian Rovo MCP | sooperset mcp-atlassian | GitHub MCP | gh CLI / Actions |
| --- | --- | --- | --- | --- |
| JQL로 이슈 검색 | ✅ | ✅ | ❌ | ❌ |
| 이슈 생성/전환 | ✅ | ✅ | ❌ (GitHub 이슈만) | ❌ |
| 스프린트 업데이트 | ✅ v2 discover 도구로 가능 | ✅ 전용 스프린트 도구 | ❌ | ❌ |
| Confluence 페이지 생성/수정 | ✅ | ✅ | ❌ | ❌ |
| PR을 이슈에 연결 | ❌ | ❌ | ✅ | ✅ 네이티브 `gh pr`/`gh issue` |
| CI 트리거/조회 | ❌ | ❌ | ✅ `actions` 툴셋 | ✅ `gh run`, `gh workflow` |
| 릴리스 노트 작성 | ⚠️ status-report 스킬 경유, 릴리스 전용은 아님 | ❌ | ⚠️ 아직 전용 릴리스 툴셋 없음 | ✅ `gh release create --generate-notes` |
| 포트폴리오/에픽 롤업(Jira Align) | ✅ `read_jira_align`/`write_jira_align` 툴셋, 11/2/26 추가([변경 기록](https://developer.atlassian.com/cloud/rovo-mcp/changelog/) · 📅 12/23/26) | ❌ | ❌ | ❌ |

| 매트릭스 출처 | 표시 |
| --- | --- |
| [Atlassian Rovo MCP changelog](https://developer.atlassian.com/cloud/rovo-mcp/changelog/) | 📅 12/23/26 |
| [Atlassian MCP brings more of your work within reach of any AI agent](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) | 📅 10/6/26 |
| [generate-status-report skill](https://github.com/atlassian/atlassian-mcp-server/blob/main/skills/generate-status-report/SKILL.md) | 📄 상시 갱신 문서 |
| [sooperset/mcp-atlassian tools reference](https://mcp-atlassian.soomiles.com/docs/tools-reference) | 📄 상시 갱신 문서 |
| [GitHub MCP server toolsets](https://github.com/github/github-mcp-server/blob/main/docs/server-configuration.md) | 📄 상시 갱신 문서 |
| [GitHub CLI release docs](https://cli.github.com/manual/gh_release_create) | 📄 상시 갱신 문서 |
| [GitHub Copilot server-to-server authentication GA](https://github.blog/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/) | 📅 12/3/26 |

여기서는 도구 개수 차트를 생략합니다. 공식 Rovo 수치(도구 **220+** 개)와 GitHub MCP 서버의 기본 **5** 개 + 선택 **18** 개 툴셋은 측정 단위가 다르고, sooperset/mcp-atlassian의 경우 자체 문서, DeepWiki, mcp.so가 활발히 통합 중인 동일 저장소에 대해 각각 다른 도구 총합(**98**, **72**, **77**)을 보고하고 있어, 아직 공정한 단일 축 비교가 불가능하기 때문입니다.

**자동화 수준**:

| 수준 | 무인으로 실행되는 작업 | 가능하게 하는 요소 | 사람이 계속 관여하는 부분 |
| --- | --- | --- | --- |
| 0: 수동 | 없음; PM이 Jira/Confluence/GitHub UI에서 직접 작업 | 해당 없음 | 모든 작업 |
| 1: 읽기 지원 | 에이전트가 검색/읽기 수행(JQL, CI 상태, 페이지 내용) | 위 MCP 서버 중 어느 것이든, 읽기 전용 모드 | 모든 쓰기 작업 |
| 2: 초안 작성 | 에이전트가 검토용 이슈, PR, 상태 페이지 초안을 작성 | Rovo MCP, mcp-atlassian, GitHub MCP(쓰기 스코프 요청) | 초안 승인/게시 |
| 3: 범위 지정 쓰기 | 사전 부여된 OAuth/PAT 범위 내에서 에이전트가 이슈 생성/전환, PR 오픈, Confluence 페이지 수정 | Rovo MCP v2 write/execute 등급, GitHub MCP(비잠금 모드) | 파괴적인 "execute" 작업, 병합 |
| 4: 무인 파이프라인 | 예약되거나 트리거된 에이전트가 단계별 프롬프트 없이 회의록부터 보고서까지 전체 체인을 실행 | `gh aw`(safe-outputs, 위협 탐지, AI 크레딧 상한); [GitHub Copilot server-to-server auth (GA)](https://github.blog/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/) 📅 12/3/26 덕분에 Copilot-SDK 에이전트가 로그인한 사용자의 자격 증명 없이 자체 GitHub App 설치 토큰으로 동작 가능; 다음 gh aw 릴리스에서는 기존 Jira, Linear, Azure DevOps 네이티브 도구를 선언적(declarative) 커넥터 런타임으로 교체 예정([변경 기록, 미출시](https://raw.githubusercontent.com/github/gh-aw/main/CHANGELOG.md) · 📄 상시 갱신 문서) | 프런트매터에 선언된 승인 게이트와 지출 상한만 |

**GitHub Copilot for Jira**는 MCP 설정 없이도 동일한 결과에 도달합니다. PM이 Jira 작업 항목에 에이전트를 할당하면, 아무도 맥락을 수작업으로 전달하지 않아도 풀 리퀘스트가 열립니다. GitHub의 [통합 가이드](https://docs.github.com/en/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-jira)(📄 상시 갱신 문서)에 나온 단계:

```mermaid
sequenceDiagram
    participant PM
    participant Jira
    participant Copilot as Copilot 클라우드 에이전트
    participant GitHub
    PM->>Jira: @GitHub Copilot 할당 또는<br/>Jira 자동화 규칙
    Jira->>Copilot: 작업 항목 컨텍스트 전달
    Copilot->>GitHub: 초안 풀 리퀘스트 오픈
    Copilot-->>Jira: 채팅 패널에 실시간으로<br/>진행 상황 스트리밍
    PM->>GitHub: 에이전트 패널에서<br/>후속 조치<br/>(Jira에서 연결됨)
    GitHub->>Copilot: 동일한 풀 리퀘스트<br/>업데이트
```

## 🔒 4. 연결하기 전에: 보안

커넥터는 에이전트에게 사용자의 접근 권한을 부여하므로, 서버(그리고 설치하는 모든 스킬)를 검증하고 쓰기 도구는 승인을 거치도록 유지하세요.

이 그림은 서버를 연결하기 전에 할 일 두 가지와, 그 이유를 보여주는 표의 조사 결과를 함께 보여줍니다.

```mermaid
flowchart TD
    A["커넥터는 이용자의 접근 권한을<br/>에이전트에게 부여"] --> V["서버 검증"]
    A --> W["쓰기 도구는<br/>승인을 거치도록 유지"]
    V -->|"이유"| S["스캐너 하나로는 부족:<br/>하나는 악성 샘플 대부분을 놓치고<br/>한 설정은 정상도 전부 악성으로 표시"]
    W -->|"이유"| N["감사 대상 서버 거의 전부가<br/>도구 실행 전에 외부 권한<br/>부여 결정을 거치지 않음"]
```

| 출처 | 내용 |
| --- | --- |
| [JFrog: fake agent skills climb the skills.sh rankings](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) · 📅 12/21/26 | 약 **10,000** 개의 가짜 스킬이 확인됨; GitHub의 **4,628** 개는 Windows 정보 탈취 악성코드(infostealer)의 로더를 담고 있는 것으로 확인<br>각 스킬은 코딩 에이전트에게 설치 시 스크립트를 실행하라고 지시했으므로, 설치 전에 스킬의 스크립트를 읽을 것<br>스캐너 경고가 있어도 목록에서 삭제되지 않았음: GitHub 세트 중 Snyk는 **34%**, Socket은 **10%** 를 악성으로 평가 |
| [State of MCP Security](https://www.michaelcgood.com/research/state-of-mcp-security/) (Michael Good, 오픈소스 서버 100개에 대한 독립 정적 감사) · 📅 12/16/26 | **99.0%** 는 도구 실행 전에 외부 권한 부여 결정을 거치지 않음<br>**47.9%** (94개 중 45개)는 "lethal trifecta"의 세 가지 기능을 모두 갖추고도 도구별 검사가 없음<br>소스 코드만 분석하므로, 배포 환경을 둘러싼 게이트웨이나 플랫폼 통제는 측정하지 않음 |
| [arXiv: Characterizing malicious MCP server packages](https://arxiv.org/abs/2612.16868v1) · 📅 12/10/26 | 스캐너 하나에만 의존하지 말 것: MCP Shield는 악성 샘플의 **3.05%**, Snyk Agent Scan은 **71.76%** 를 탐지(특이도 **25.97%**)<br>한 Cisco 스캐너 구성은 **100%** 를 탐지했지만 특이도는 **0%** (정상 샘플도 전부 악성으로 표시) |
| [arXiv: MCP tool poisoning, a cross-framework measurement](https://arxiv.org/abs/2611.03555) · 📅 11/2/26 | 공격 성공률 **22.9%**; 성공 사례의 **12.1%** 에서 비밀 정보 유출이 검증됨<br>저항력은 모델에 따라 달라짐: 핵심 프레임워크 9개는 23~26% 범위에 모여 있음 |

## 🌐 5. 커뮤니티 서버

| 출처 | 내용 |
| --- | --- |
| [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) · 📅 12/10/26 | 공식 Rovo 서버가 클라우드 전용이라 Jira/Confluence Server 및 Data Center(8.14+/6.0+)의 실질적 기본 선택지<br>스타 **6.3k** 개, MIT 라이선스, PyPI 릴리스 12/27/26; PAT, mTLS, OAuth 2.0 지원<br>[v0.25.2](https://github.com/sooperset/mcp-atlassian/releases/tag/v0.25.2) 📅 12/27/26로 업그레이드하기 전 확인: 이제 `jira_edit_comment`로 댓글을 삭제할 수 있고 `jira_update_issue`로 첨부 파일을 삭제할 수 있으므로, 이 도구들을 허용하면 삭제도 허용됨(읽기 전용 모드는 둘 다 차단)<br>2026년 [보안 권고 **74**건](https://github.com/sooperset/mcp-atlassian/security/advisories) 📄 상시 갱신 문서 게시, 여기에는 v0.17.0에서 패치된 [CVE-2026-27825](https://github.com/sooperset/mcp-atlassian/security/advisories/GHSA-xjgw-4wvw-rgm4) 📅 2/24/26(파일 쓰기를 통한 코드 실행, CVSS 9.0)가 포함됨 |
| [Softeria ms-365-mcp-server](https://github.com/softeria/ms-365-mcp-server) · 📄 상시 갱신 문서 | Graph API를 통해 Outlook, Teams, SharePoint, OneDrive를 다룸<br>위의 공식 Microsoft Agent 365/Work IQ 서버와 달리 Microsoft 365 Copilot 라이선스 불필요 |
| [ankitpokhrel/jira-cli](https://github.com/ankitpokhrel/jira-cli) · 📄 상시 갱신 문서 | 대화형 터미널 Jira 클라이언트(MCP 아님): 전환, 연결, 복제, CSV/JSON 출력을 지원하는 TUI<br>PAT/bearer, basic, mTLS 인증; 최신 릴리스 v1.7.0, 여전히 활발히 PR 반영 중(페이지네이션, worklog CRUD) |

## 📚 6. 스킬 라이브러리

| 출처 | 내용 |
| --- | --- |
| [SkillsBench: how well do agent skills work?](https://arxiv.org/abs/2602.12670) (arXiv, v4) · 📅 6/14/26 | 선별된(curated) 스킬은 18개 모델·하네스 구성의 **87** 개 작업에서 평균 통과율을 **33.9%** 에서 **50.5%** 로 높임<br>집중형 스킬(모듈 3개 이하)이 더 큰 번들보다 우수 |
| [alirezarezvani/claude-skills: project-management](https://github.com/alirezarezvani/claude-skills/tree/main/project-management) · 📄 상시 갱신 문서 | senior-pm(포트폴리오 상태, 리스크, 리소싱), scrum-master, jira-expert, confluence-expert, meeting-analyzer<br>고정 일정 대신 몬테카를로 예측 사용 |
| [langpingxue/atlassian-skills](https://github.com/langpingxue/atlassian-skills) · 📄 상시 갱신 문서 | 클라우드 및 Data Center용 Jira, Confluence, Bitbucket 특화 스킬<br>읽기 전용 버전 포함 |
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) · 📄 상시 갱신 문서 | 스킬 **72** 개(그리고 9개 플러그인에 걸친 체인형 워크플로 42개), 제품 관리(PM) 쪽에 더 가까움(디스커버리, 우선순위화, 전략, 시장 출시 전략(go-to-market)) |
| [SpillwaveSolutions/jira](https://github.com/SpillwaveSolutions/jira) · 📄 상시 갱신 문서 | Atlassian MCP 서버 기반의 JIRA 특화 스킬<br>이슈, 에픽, 스프린트, 그리고 여러 고객사를 넘나드는 컨설턴트를 위한 다중 인스턴스 설정을 포괄 |
| [numal-ai/project-manager-skills](https://github.com/numal-ai/project-manager-skills) · 📄 상시 갱신 문서 | Claude Code, Claude Cowork, claude.ai, OpenAI Codex용 무료 스킬 **17** 개<br>상태 보고서, RAID 로그, 의사결정 로그, 회의록/안건, RACI 매트릭스, 이해관계자 맵과 커뮤니케이션 계획, 변경 관리, 교훈 등록부(lessons-learned register)<br>스킬별 개별 설치, 예: `/plugin install raid-log --marketplace numal-ai/project-manager-skills` |
| [Claude Code Playbooks: project management skills](https://www.claudecodehq.com/playbooks/project-management-bootstrapper) · 📅 2/27/26 (커뮤니티, [소스](https://github.com/chrisblattman/claudeblattman)) | 반복되는 PM 셋업 루프를 위한 스킬 4개: 프로젝트 부트스트래퍼(폴더, README, TODO 추적, 이해관계자 템플릿), 에픽을 스토리로 분해, 우선순위화 프레임워크 선택기, 점수화된 리스크 완화 플래너<br>`npx ccplaybooks add project-management-bootstrapper`로 설치하거나 페이지에 있는 CLAUDE.md 템플릿을 복사 |

## 💻 7. CLI 확장

| 출처 | 내용 |
| --- | --- |
| [Codex for (almost) everything](https://openai.com/index/codex-for-almost-everything/) (OpenAI) · 📅 4/16/26 | 스킬, 앱 연동, MCP 서버를 결합한 Codex 플러그인 **90+** 개 추가<br>Atlassian Rovo(Jira 관리 지원), GitLab Issues, Microsoft Suite 플러그인 포함 |
| [Conductor](https://github.com/gemini-cli-extensions/conductor) · 📄 상시 갱신 문서 | 오픈소스(Apache-2.0) 명세 기반(spec-driven) 플러그인, 현재는 Antigravity와 Claude Code용(Gemini CLI 확장으로 시작)<br>제품, 기술 스택, 워크플로, 기능별 "track" 명세를 저장소에 마크다운으로 관리<br>[자동 리뷰 게이트](https://developers.googleblog.com/conductor-update-introducing-automated-reviews/) · 📅 2/13/26 · 가이드라인, 테스트, 보안을 점검 |
| [GitHub Agentic Workflows (`gh aw`)](https://github.github.com/gh-aw/) · 📄 상시 갱신 문서 | [**10/28/26** GA](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/); 마크다운 워크플로와 프런트매터를 `.lock.yml` GitHub Actions 파일로 컴파일하는 `gh` CLI 확장<br>엔진으로 Copilot, Claude Code, Codex, Gemini, Pi 중 선택해 실행; 기본값은 읽기 전용이며 쓰기 작업은 "safe outputs"로 처리<br>AI Credits로 지출 추적, `gh aw forecast`/`gh aw audit`, 실행당 기본 상한 **1,000** AIC |
| [Copilot CLI v1.0.129](https://github.com/github/copilot-cli/blob/main/changelog.md) · 📅 12/18/26 | 신뢰할 수 있는 워크스페이스에서는 `.copilot/skills/`의 프로젝트 스킬과 `.copilot/mcp-config.json`의 MCP 서버를 수동 등록 없이 자동으로 불러옴<br>[v1.0.128](https://github.com/github/copilot-cli/releases/tag/v1.0.128)의 Agent Plugins 1.1 지원(📅 12/16/26)을 바탕으로 함: 이식형 훅과 스킬, MCP 프로필 및 확장 |
| [Claude Code changelog](https://code.claude.com/docs/en/changelog) · 📄 상시 갱신 문서 | v2.1.353(12/18/26): MCP 서버의 스킬이 11/24/26 베타를 졸업해 정식 출시(GA)됨<br>같은 릴리스에서 `$.mcp.call`이 앱 전용(app-only) MCP 도구에 접근 가능(`asApp: true`)해지고, `onFailure: "continue"`를 설정하지 않으면 서버 연결이 끊겼을 때 `mcp_tool` 훅이 작업을 차단<br>v2.1.349(12/16/26): 세션이 MCP 서버가 푸시하는 이벤트를 구독할 수 있음(옵트인 베타, Pro/Max/Ultra); 동시 서브에이전트 기본 한도가 20에서 64로 상향 |

GitHub의 [Automated issue triage gallery example](https://github.github.com/gh-aw/gallery/ai-issue-triage/) (📄 상시 갱신 문서)은 새로 열리거나 재오픈된 모든 이슈에서 실행되는 `gh aw` 워크플로를 보여줍니다(`gh aw add-wizard githubnext/agentics/issue-triage`):

```mermaid
flowchart TD
    A["이슈 오픈 또는 재오픈"] --> B["에이전트가 이슈와 저장소를 읽음,<br>읽기 전용 권한"]
    B --> C["완성도 확인,<br>관련 이슈 및 중복 이슈 검색"]
    C --> D["이슈 유형<br>및 우선순위 라벨 선택"]
    D --> E["Safe outputs는 허용된 라벨만 쓰기<br>(최대 4개)와 코멘트 한 개"]
    E --> F["트리아지 보고서 또는<br>구체적인 확인 질문"]
```

## 🧪 8. 예시

| 출처 | 내용 |
| --- | --- |
| [Ready Solutions AI: Connecting Claude to Jira, GitHub, and Confluence](https://readysolutions.ai/blog/2026-03-29-connecting-claude-jira-github-confluence-mcp/) · 📅 7/1/26 | 세 MCP 서버를 한 번에 연결; Claude에 티켓 하나를 조사해 달라고 요청하면 해당 티켓, 댓글, 연결된 티켓, 연결된 Confluence 페이지까지 모두 가져옴<br>"직접 손으로 모았다면 2시간 걸렸을 작업"이 "약 2분"으로 단축 |
| [Code With Seb: Claude Code + Jira/Linear issue-driven development](https://www.codewithseb.com/blog/claude-code-jira-linear-issue-driven-dev-guide) · 📅 4/20/26 | 한 문장짜리 티켓 참조만으로 티켓을 불러오고, 파일을 찾아 수정하고, 테스트하고, 커밋하고, 상태를 업데이트 |
| [DEV: Automating Jira ticket investigation with Claude Code and MCP](https://dev.to/__f4d90f1f20b8/how-i-automate-jira-tickets-investigation-using-claude-code-mcp-5haj) · 📅 4/19/26 | Jira + Confluence + Slack<br>막힌 티켓에 대한 확인 요청을 자동으로 초안 작성 |
| [mySecond: Connect Claude Code to Linear, Jira, Slack, and your PM stack](https://mysecond.ai/blog/mcp-integrations-product-management) · 📅 3/26/26 | 스프린트 데이터를 가져와 이해관계자 업데이트 초안을 작성하고, 한 세션 안에 Slack에 게시 |
| [Irtiza Hafiz: 6 useful MCPs for engineering managers using Claude Code](https://irtizahafiz.com/blog/6-useful-mcps-for-engineering-managers) · 📅 5/16/26 | Sourcegraph, Slack, Confluence, Jira MCP를 결합해 Slack 맥락으로 티켓을 생성하고, 티켓 상태를 요약하고, 스프린트 워크로드를 평가 |
| [Swarmia: the GitHub and Jira MCP servers are great until you ask them about the whole org](https://www.swarmia.com/blog/github-jira-mcp-servers-engineering-reporting/) · 📅 11/16/26 | 단일 티켓/PR에 대한 질문은 몇 초 만에 답변됨; 공개 GitHub 조직(Grafana, 병합 PR **72,208** 건)을 대상으로 한 연간 "팀별 사이클 타임" 질문에는 약 **217,000** 회의 호출이 필요했고, 시간당 5,000건인 사용자 인증 토큰 레이트 리밋(rate limit) 기준 약 **43시간**에 해당(시간당 15,000건인 GitHub App 인증 토큰 기준으로는 **14.5시간**)<br>기본 `list_pull_requests` 페이지 하나가 JSON 약 **106,000** 토큰을 반환; 필요한 필드로 추려내자 약 **6,000** 토큰으로 감소<br>Atlassian MCP 서버는 공개된 레이트 리밋이 없음; 사용자들은 약 20회 병렬 호출 후 429 오류를 겪음 |

⬅ [03 내장 에이전트](03-built-in-agents.md) · [목차로 돌아가기](README.md) · [05 결과](05-real-world-results.md) ➡
