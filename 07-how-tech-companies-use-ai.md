# 🏢 How tech companies use AI for program and product management

How top tech companies use the latest LLMs and AI agents internally to raise productivity and run programs, projects, and product work. Public sources only, last 12 months. First-party company posts unless a publisher is named; numbers are self-reported. Companies A to Z, mostly newest first within each.

The picture shows the five patterns that repeat across these companies, each with example companies; the Patterns table below gives the evidence.

```mermaid
flowchart LR
    P["Patterns across<br/>companies"] --> A["Agents for everyone,<br/>not just engineers<br/>(OpenAI, Stripe)"]
    P --> B["One connector layer,<br/>many agents<br/>(DoorDash, Uber)"]
    P --> C["AI does the PM chores<br/>(Figma, Notion)"]
    P --> D["Bottleneck moves to specs,<br/>review and coordination<br/>(Amazon, Okta)"]
    P --> E["Usage gets measured,<br/>then budgets get capped<br/>(Uber, Tesla)"]
```

## 🎯 At a glance

| Finding | Source |
|---|---|
| **80%+** of all code merged at Anthropic was written by Claude as of May 2026 | [When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement) · 📅 9/18/26 |
| **832,378** lines of production Rust replaced GitHub Copilot's own TypeScript runtime, largely by one developer, in 14.5 weeks | [Migrating the GitHub Copilot runtime to Rust](https://blog.github.com/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/) · 📅 9/16/26 |
| **76 days**: a 6-engineer Amazon team rebuilt the Bedrock inference engine, against a 30-developer, 12-18 month estimate | [Two pizzas and a prototype](https://www.geekwire.com/2026/how-agentic-ai-is-rewiring-amazons-teams-and-upending-its-traditions/) (GeekWire) · 📅 6/16/26 |
| **$151,900**/month: the 90th-percentile OpenAI researcher's measured AI inference spend | [Research acceleration: a view inside OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/) · 📅 9/6/26 |
| **97.9%** of OpenAI employees use Codex, up from about 40% in August 2025 | [The shift to agentic AI: evidence from Codex (PDF)](https://cdn.openai.com/pdf/5d1e1489-21c0-43e4-9d42-f87efdbf0082/the-shift-to-agentic-ai-evidence-from-codex.pdf) · 📅 6/25/26 |
| **3.5x** more pull requests per engineer using Coinbase's parallel-agent tool Mux (39.6 vs 11.4) | [Coding had a concurrency problem](https://www.coinbase.com/blog/coding-had-a-concurrency-problem-how-mux-helped-solve-it) · 📅 5/11/26 |

## 📑 Contents

- [Patterns across companies](#-patterns-across-companies)
- [Token budgets per person](#-token-budgets-per-person)

### Companies at a glance

| Company | Headline |
|---|---|
| [Adobe](#-adobe) | Marketing team runs as "Customer Zero" entirely on Adobe's own AI stack (Firefly, GenStudio, Workfront) |
| [Airbnb](#-airbnb) | **241** real engineering tasks across 14 benchmark suites gate every new coding model |
| [Amazon](#-amazon) | 6-engineer team rebuilt Bedrock's inference engine in **76 days** vs a 30-dev, 12-18 month estimate |
| [AMD](#-amd) | ACE, an agentic front door for employee productivity, lives inside Microsoft Teams |
| [Anthropic](#-anthropic) | **80%+** of merged code was written by Claude as of May 2026 |
| [Apple](#-apple) | Daily AI spending cap for some engineers cut from **$300 to $200**; **$100** for many non-engineering groups (reported) |
| [Asana](#-asana) | **36.3%** of research-project delays traced to recruitment, site securing, and operations, fixed by AI-generated project plans |
| [Atlassian](#-atlassian) | Issue cycle time cut from 11.5 days to **6.7 days** across 6,000 engineers and 1M+ agent sessions |
| [Block](#-block) | Agent goose "deeply embedded" in the company, toward "a working intelligence, a mini AGI" |
| [Booking.com](#-bookingcom) | Daily AI-assistant users ship **16%** more changes |
| [Box](#-box) | AI rollout phased from "let a thousand flowers bloom" to full workflow redesign |
| [Canva](#-canva) | **89%** of Canvanauts rated AI confidence 4-5/5 after an AI Discovery Week, up from 72% |
| [Cisco](#-cisco) | **90%** adoption across 100,000+ users of internal platform Circuit, with no mandates |
| [Cloudflare](#-cloudflare) | **93%** of R&D actively uses internally built AI coding tools (3,683 active users company-wide, 60% of ~6,100 employees) |
| [Coinbase](#-coinbase) | **3.5x** more pull requests per engineer with parallel-agent tool Mux |
| [Datadog](#-datadog) | A 4-agent Slack pipeline triages **120 to 240** deployment-support requests a week |
| [DoorDash](#-doordash) | Flux automated **130,000** engineering tasks in one month across 300+ playbooks |
| [Dropbox](#-dropbox) | Coding-agent platform Nova reused for **more than 40** internal tools; token spend tied to accepted changes |
| [Duolingo](#-duolingo) | A shared Temporal-based platform runs agents that fix CI failures and triage release crashes |
| [eBay](#-ebay) | Agents help developers navigate about **3,000** microservices |
| [Figma](#-figma) | PM OS: **31** shared AI skills, including a "what's up" digest run 6 times a day |
| [GitHub](#-github) | **832,378** lines of Rust rewritten from TypeScript via Copilot, mostly by one developer |
| [Google](#-google) | **100,000+** Googlers build with Antigravity and Gemini 4 daily; 75% of new code is AI-generated |
| [Gorgias](#-gorgias) | **98%** of the company has used Cortex, its internal AI platform |
| [Grab](#-grab) | **98%** of tech staff use Cursor monthly; over a third of merge requests include it |
| [HubSpot](#-hubspot) | **96%** AI adoption among engineers paired with a 60% velocity increase |
| [IBM](#-ibm) | **$4.5 billion** in productivity gains from AI, hybrid cloud, automation, and consulting |
| [Instacart](#-instacart) | Average output per engineer up nearly **40%** year over year |
| [Intel](#-intel) | Gemini Enterprise rolls out as a central hub to build and deploy agents |
| [Intercom](#-intercom) | **93%+** of pull requests across two main codebases are agent-driven |
| [Linear](#-linear) | Agent turns support emails into scoped issues and reviews every pull request before an engineer approves |
| [LinkedIn](#-linkedin) | **79,000+** AI code reviews a week across 40,000+ pull requests |
| [Mercado Libre](#-mercado-libre) | Agents migrated about **9,000** services |
| [Meta](#-meta) | Agents do over **60%** of the work carrying ML techniques across ads-ranking models |
| [Microsoft](#-microsoft) | Falcon Agent handles about **60%** of network incident volume |
| [Netflix](#-netflix) | **32%** more pull requests year over year, developer NPS from -3 to +25 |
| [Notion](#-notion) | Feedback Router agent auto-routes every #all-feedback Slack post to the right team |
| [NVIDIA](#-nvidia) | **10,000+** NVIDIANs across 8 functions use Codex, each on a dedicated cloud VM |
| [Okta](#-okta) | Monthly pull requests per engineer rose **37%** after Claude Code rolled out |
| [OpenAI](#-openai) | **97.9%** of employees use Codex, up from about 40% in August 2025 |
| [Oracle](#-oracle) | **80%** of staff used ChatGPT Enterprise or Codex within 3 months of rollout |
| [PayPal](#-paypal) | AI assistant accuracy raised from 43% to **95%**, saving 1,600 hours over 10 weeks |
| [Pinterest](#-pinterest) | MCP servers reached **66,000** invocations a month, saving roughly 7,000 hours |
| [Ramp](#-ramp) | Internal coding-agent platform Inspect passed **1 million** sessions |
| [Razorpay](#-razorpay) | Agent Slash merges **thousands** of pull requests a month, a third with no human in the loop |
| [Rippling](#-rippling) | One engineer alone drove **$50,000** a month in AI token spend |
| [Salesforce](#-salesforce) | Linear MCP sync saves **14,000+** engineering hours a year |
| [ServiceNow](#-servicenow) | Internal AI use generates more than **$1 billion** in annualized value |
| [Shopify](#-shopify) | River, its public-Slack AI agent, coauthors **1 in 8** merged pull requests |
| [Snowflake](#-snowflake) | **5,600+** employees ran 320,000+ queries through an internal agent context layer |
| [Spotify](#-spotify) | A fleet-wide Java migration across backend services finished in **3 days** |
| [Stripe](#-stripe) | **83%** of employees use non-coding agent Kai weekly |
| [T-Mobile](#-t-mobile) | NexCode doubled T-Life feature delivery speed; MIRA cuts root-cause time by **more than half** |
| [Tesla](#-tesla) | AI spend capped at **$200** a week per employee after 6 months of usage dashboards |
| [Uber](#-uber) | **90%+** of pull requests are now attributed to AI agents, the CTO reports |
| [Zalando](#-zalando) | Bot auto-approves **33%** of pull requests, PR lead time down **20 to 40%** |
| [Zapier](#-zapier) | Top AI-fluency tier includes PMs and designers shipping production code |

## 🧭 Patterns across companies

| Pattern | Companies and evidence |
|---|---|
| **Agents for everyone, not just engineers** | OpenAI: Legal, Finance, and Recruiting made Codex their main AI tool around April 2026.<br>Stripe Kai: **83%** of employees weekly.<br>Cisco: **90%** adoption; Uber Vibe: most app builders are outside engineering. |
| **One connector layer, many agents** | DoorDash Agent Gateway (**200+** MCP servers), Stripe Toolshed (about **500** tools), Shopify's single LLM proxy, Uber Vibe on an MCP server plus skills. |
| **AI does the PM chores** | Figma's PM OS: **31** shared skills, including a "what's up" digest of Slack and projects run **six times a day**.<br>Uber's PRD Evaluator scores a PRD before leadership review; Notion routes all product feedback to the right team automatically. |
| **The bottleneck moves to specs, review, and coordination** | Amazon: the hard part is "crafting the right specification and the tests".<br>Oracle: new bottlenecks in testing, validation, and release management.<br>Okta: communication and waiting on decisions took **over half** of engineers' time. |
| **Usage gets measured, then budgets get capped** | Uber, Apple, Salesforce, and Tesla moved to per-person spending caps in 2026.<br>Meta and Microsoft moved away from rewarding raw token counts. |

### 📈 Stated internal AI adoption rates

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "Stated internal AI adoption (%)"
  x-axis ["Oracle", "Stripe", "Cisco", "Cloudflare", "HubSpot", "OpenAI"]
  y-axis "percent" 0 --> 100
  bar [80, 83, 90, 93, 96, 97.9]
```

| Company | Stated adoption |
|---|---|
| [Oracle](https://thenextweb.com/news/oracle-internal-ai-rollout-town-hall) · 📅 9/18/26 | **80%** of staff used ChatGPT Enterprise or Codex within 3 months |
| [Stripe](https://stripe.dev/blog/meet-stripes-knowledge-ai-platform) · 📅 7/30/26 | **83%** of employees use agent Kai weekly |
| [Cisco](https://blogs.cisco.com/news/from-ai-experiments-to-90-adoption-how-cisco-operationalized-ai-at-scale) · 📅 7/27/26 | **90%** adoption of internal platform Circuit |
| [Cloudflare](https://blog.cloudflare.com/internal-ai-engineering-stack/) · 📅 4/20/26 | **93%** of R&D actively uses internal AI coding tools |
| [HubSpot](https://www.hubspot.com/company-news/how-we-build-with-ai) · 📅 5/22/26 | **96%** adoption among engineers |
| [OpenAI](https://cdn.openai.com/pdf/5d1e1489-21c0-43e4-9d42-f87efdbf0082/the-shift-to-agentic-ai-evidence-from-codex.pdf) · 📅 6/25/26 | **97.9%** of employees use Codex |

## 💸 Token budgets per person

Publicly reported AI token budgets, caps, allowances, targets, and measured spend, normalized to USD per person per month (daily figures × 21.7 workdays, weekly × 52 / 12, yearly / 12). Most companies publish no number; those with a policy but no figure are listed after the chart.

<!-- token-chart:start -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/token-budgets-dark.svg">
  <img alt="Bar chart of AI token budgets and spend per person per month by company, log scale; the table below lists every value" src="images/token-budgets-light.svg">
</picture>

| Company: who · type | USD per person per month |
|---|---|
| **OpenAI**: 90th percentile researcher · measured spend | $151,900 |
| **Rippling**: heaviest-spending engineer · measured spend | $50,000 |
| **Zapier**: heaviest users · measured spend | $30,000 |
| **StrongDM**: per engineer (rule of thumb) · target | $21,700 |
| **NVIDIA**: engineers (CEO target) · target | $20,833 |
| **OpenAI**: median researcher · measured spend | $13,020 |
| **Microsoft**: one division's ceiling (reported) · cap or allowance | $10,000 |
| **Revolut**: engineers, before self-hosting · measured spend | $1,000 to $10,000 |
| **Apple**: some engineers, $200/day cap · cap or allowance | $4,340 |
| **Apple**: non-engineering groups, $100/day cap · cap or allowance | $2,170 |
| **JPMorgan**: some Claude Code engineers · cap or allowance | $2,000 |
| **Stripe**: employees (reported) · cap or allowance | $2,000 |
| **Workday**: employees (reported) · cap or allowance | $2,000 |
| **Atlassian**: R&D staff · cap or allowance | $500 to $2,000 |
| **Uber**: per agentic coding tool · cap or allowance | $1,500 |
| **Naver**: all employees · cap or allowance | $1,000 |
| **Salesforce**: by role · cap or allowance | $100 to $1,000 |
| **Tesla**: employees · cap or allowance | $867 |
| **Datadog**: engineers, Claude Code · measured spend | $496 to $679 |
| **Samsung**: Tier 4 staff (reported) · cap or allowance | $500 |
| **Nexon**: all employees · cap or allowance | $250 |
| **Anthropic benchmark**: average Claude Code developer · measured spend | $150 to $250 |
| **Accenture**: employees · cap or allowance | $29 |

<!-- token-chart:end -->

### 📊 Figures, largest first

| Company · source | Budget figure and who it applies to |
|---|---|
| [OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/) · 📅 9/6/26 | **$13,020/mo** ($600+/day) for the median researcher; **$151,900/mo** ($7,000+/day) for the 90th-percentile user (measured spend) |
| [Rippling](https://techcrunch.com/2026/08/07/after-rippling-blew-millions-on-ai-in-months-it-built-an-employee-roi-tool/) (TechCrunch) · 📅 8/7/26 | 10 to 15% of employees drove about **60%** of total token spend; one engineer alone ran up **$50,000/mo**, mostly on the priciest frontier models by default |
| [Zapier](https://www.thestateofai.com/news/what-zapier-spends-on-ai) (The State of AI) · 📅 8/19/26 | Most employees run a few hundred dollars a month; heaviest users clear as much as **$30,000/mo** |
| [Zapier: AI cost management](https://zapier.com/blog/ai-cost-management/) · 📅 10/29/26 | Policy: every person gets a monthly allocation per tool, set above their historical usage |
| [StrongDM: Software Factory](https://factory.strongdm.ai/) · 📄 Living doc | Rule of thumb: at least **$1,000/day** per human engineer ("if you haven't spent that, your software factory has room for improvement") |
| [NVIDIA](https://www.tomshardware.com/tech-industry/artificial-intelligence/jensen-huang-says-nvidia-engineers-should-use-ai-tokens-worth-half-their-annual-salary-every-year-to-be-fully-productive-compares-not-using-ai-to-using-paper-and-pencil-for-designing-chips) (Tom's Hardware) · 📅 3/23/26 | CEO target: a $500,000 engineer should consume at least **$250,000/year** (~**$20,833/mo**) of tokens |
| [Microsoft](https://thenextweb.com/news/microsoft-tokenmaxxing-ai-spending-limits) (The Next Web) · 📅 8/4/26 | Engineers spend "hundreds of dollars a month to a few thousand"; "Tokenmaxxing is not what we are optimizing for" |
| [Microsoft, citing The Information](https://cryptobriefing.com/microsoft-cuts-employee-ai-budgets/) (CryptoBriefing) · 📅 10/7/26 | One division's per-employee ceiling reportedly fell from as much as **$100,000/mo** to about **$10,000/mo** (not confirmed by Microsoft) |
| [Revolut](https://www.theregister.com/ai-and-ml/2026/11/03/british-fintech-revolut-slashes-ai-coding-costs-10x-by-cutting-out-claude-and-going-self-hosted/5307345) (The Register) · 📅 11/3/26 | Engineers spent **$1,000 to $10,000/mo** on AI coding before moving to a self-hosted model |
| [Apple](https://thenextweb.com/news/apple-cuts-employee-ai-token-budgets) (The Next Web, citing Bloomberg) · 📅 11/4/26 | Some engineers' daily limit cut from $300 to **$200** (~**$4,340/mo**), with $100/day planned for some teams<br>Many groups outside engineering already have a **$100/day** cap (~**$2,170/mo**), possibly cut to $25 ([Macworld](https://www.macworld.com/article/3277678/apple-reportedly-slashes-employee-ai-usage-limits-amid-cost-cutting-effort.html)) |
| [Workday and Stripe](https://aiweekly.co/alerts/semianalysis-enterprise-ai-caps-span-250-to-2000-a-month) (AI Weekly, citing SemiAnalysis) · 📅 7/2/26 | Monthly per-employee caps reach **$2,000** at both (analyst conversations, not company announcements) |
| [Atlassian](https://thenextweb.com/news/atlassian-ai-wallets-tokenmaxxing) (The Next Web) · 📅 7/30/26 | AI wallets: **$500 to $2,000/mo** for R&D staff, sized by role |
| [JPMorgan Sets $2,000 Claude Code Limit for Some Engineers](https://www.tokenpost.com/news/business/37973) (TokenPost) · 📅 10/22/26 | **$2,000/mo** Claude Code spending limit for some engineers, resetting monthly; employees can request a higher amount |
| [Uber](https://techcrunch.com/2026/06/02/uber-caps-employee-ai-spending-after-blowing-through-budget-in-four-months/) (TechCrunch) · 📅 6/2/26 | **$1,500/mo** per employee per agentic coding tool, after spending its annual AI budget in four months; can be exceeded with permission |
| [Naver](https://biz.heraldcorp.com/article/10758721) (Herald Business, Korean) · 📅 5/28/26 | Claude Enterprise accounts worth up to **$1,000/mo** per person, for all employees |
| [Salesforce](https://www.digitaljournal.com/article/salesforce-sets-monthly-ai-spending-limits-by-job-role/) (Digital Journal) · 📅 12/1/26 | **$1,000/mo** for technical sales, $500 for technical customer success/professional services, $100 for non-technical roles |
| [Tesla](https://electrek.co/2026/07/02/tesla-caps-employee-ai-spending-200-week/) (Electrek) · 📅 7/2/26 | **$200/week** (~$867/mo), manager sign-off above it; Grok and other xAI betas excluded |
| [Datadog](https://www.datadoghq.com/blog/how-datadog-saves-money-by-optimizing-ai-usage/) · 📅 8/26/26 | Claude Code cost per user fell from $156.70 to **$114.40/week** (~$679 to $496/mo) in an A/B test across 1,000+ engineers |
| [Samsung](https://www.mt.co.kr/en/industry/2026/10/18/2026101615595296879) (MoneyToday) · 📅 10/17/26 | Four token-access tiers; Tier 4, the highest, reportedly gets about **$500/mo** |
| [Samsung tiers](https://www.koreajoongangdaily.com/business/token-tiers-samsung-rations-ai-access-as-costs-add-up/12790313) (Korea JoongAng Daily) · 📅 7/26/26 | Employees must show AI improves their output to move up a tier |
| [Nexon](https://www.invenglobal.com/articles/21845/nexon-provides-all-employees-with-250-monthly-ai-usage-allowance) (Inven Global) · 📅 5/13/26 | Enterprise AI plan worth at least **$250/mo** per person, for every employee |
| [Anthropic: Claude Code docs, costs](https://code.claude.com/docs/en/costs) · 📄 Living doc | About **$13/developer/day** and **$150 to $250/developer/month**; below $30/day for 90% of users |
| [Accenture](https://www.techradar.com/pro/accenture-employees-given-usd29-claude-spend-per-month-after-some-employees-spent-thousands) (TechRadar) · 📅 10/16/26 | **$29/mo** of Claude Enterprise credits per employee from the central budget; team or project budgets can unlock more |

### 🗒 Policies without a published number, mostly newest first

| Company | Policy |
|---|---|
| [Meta sets monthly AI token budgets for employees, contractors, and agents](https://finance.yahoo.com/technology/ai/articles/meta-employees-monthly-ai-token-183235260.html) (Yahoo Finance, citing The Information) · 📅 12/17/26 | From January 2027, staff, contractors, and automated agents get monthly token budgets in **5 role groups** (engineering, product/design, hardware, data/research, general business); exact caps per group still undecided.<br>Unused tokens can carry over, likely capped at **50%** of a budget; usage tracked on an internal "AI Insights" dashboard, reviewed monthly; token use will not count in performance reviews.<br>More than 12,000 employees already piloting the system. Earlier report: [AI Weekly](https://aiweekly.co/alerts/semianalysis-enterprise-ai-caps-span-250-to-2000-a-month) · 📅 7/2/26 |
| [Cisco](https://www.tomshardware.com/tech-industry/big-tech/cisco-gives-27-year-old-engineer-unlimited-ai-tokens-to-rewrite-98-percent-of-the-companys-legacy-code-in-24-months-president-plucks-former-startup-founder-telling-him-to-go-nuts) (Tom's Hardware) · 📅 10/30/26 | One engineer given **unlimited** tokens to rewrite 98% of the company's legacy code in 24 months |
| [Pinterest](https://medium.com/pinterest-engineering/shared-pools-individual-limits-how-pinterest-budgets-ai-tools-d2d35f4390ae) (Pinterest Engineering) · 📅 12/1/26 | V1 reserved a monthly budget per engineer by spending tier; V2 moved to shared team pools with individual guardrails over a 28-day window |
| [Rakuten Mobile](https://the-mobile-network.com/2026/11/rakuten-builds-on-ai-native-network-as-investment-and-infrastructure-demands-grow/) (The Mobile Network) · 📅 11/30/26 | "Not currently restricting employee access to AI tokens" |
| [Snowflake](https://venturebeat.com/orchestration/after-token-leaderboards-and-spending-caps-snowflake-has-a-third-idea-keep-the-cap-then-learn-from-whoever-breaks-it) (VentureBeat) · 📅 11/24/26 | Sets limits on employee AI spend, then studies the employees who blow through them |
| [Broadcom](https://www.sdxcentral.com/news/broadcom-gives-its-ai-building-grad-a-senior-chaperone-not-unlimited-tokens/) (SDxCentral) · 📅 11/20/26 | No unlimited tokens for its AI-building new grad; senior engineers chaperone instead |
| [Meta](https://techstartups.com/2026/10/06/meta-cuts-claude-users-by-50-as-microsoft-slashes-ai-budgets-from-100k-to-10k-per-employee-ahead-of-anthropic-ipo/) (Tech Startups) · 📅 10/6/26 | Internal Claude Code users fell to roughly **30,000** from around 60,000; earlier, one person alone used about 280 billion tokens of a 60-trillion-token month. Also: [AI Weekly](https://aiweekly.co/alerts/semianalysis-enterprise-ai-caps-span-250-to-2000-a-month) · 📅 7/2/26 |
| [Coinbase](https://dev.to/thegatewayguy/coinbase-cut-its-ai-spend-in-half-without-throttling-engineers-heres-the-playbook-1el4) (DEV Community) · 📅 6/30/26 | **91%** of employees never hit their usage caps, so instead of lowering caps it moved to cheaper default models |
| [Walmart](https://finance.yahoo.com/sectors/technology/articles/walmart-says-token-limit-employee-085002872.html) (Yahoo Finance) · 📅 6/4/26 | Usage limits on its internal coding tool Code Puppy; the token limit resets after a period of time |
| [Amazon](https://finance.yahoo.com/sectors/technology/articles/amazon-says-shut-down-token-161016125.html) (Yahoo Finance) · 📅 5/29/26 | Retired its internal "KiroRank" token leaderboard |
| [Shopify](https://uncappedpod.com/p/tobi-lutke-building-shopify-and-the) (Uncapped podcast) · 📅 5/28/26 | Tobi Lütke: "We have an unlimited token policy... We want people to use it a lot." |

## 🏢 Adobe

| Source | Facts |
|---|---|
| [How Adobe's AI-powered innovation is redefining the future of marketing](https://business.adobe.com/blog/how-adobes-ai-powered-innovation-is-redefining-the-future-of-marketing) · 📅 3/18/26 | "Customer Zero": Adobe's marketing team runs on its own AI products (Firefly, GenStudio, Workfront).<br>Workfront is the system of record, so agencies and internal teams see planning and project management across every campaign element. |

## 🏢 Airbnb

| Source | Facts |
|---|---|
| [How Airbnb evaluates coding models](https://airbnb.tech/ai-ml/how-airbnb-evaluates-coding-models/) · 📅 12/2/26 | **14** benchmark suites, **241** real engineering tasks, run on every new model release before teams switch.<br>Tasks come partly from engineers donating scrubbed coding-agent sessions. |
| [Inside-Out AI: Rebuilding Airbnb Behind the Scenes and Across the Guest Experience](https://latent.space/p/airbnb/) (Latent Space, interview with CTO Ahmad Al-Dahle) · 📅 10/2/26 | **60%** of Airbnb's code is now AI-authored; features and improvements shipped nearly **80%** more year over year; pull-request throughput per engineer up about **1.6x**.<br>Everest, an internal AI context graph, let generalist engineers build on specialist parts of the codebase; it cut a new airport-pickup service to about **six weeks**, versus eight to nine months for the similar grocery-delivery service built just before it.<br>AI now resolves roughly **half** of Airbnb's support tickets; at least **10** customized models run in production, each chosen on a cost/performance/latency trade-off for its specific use case. |

## 🏢 Amazon

| Source | Facts |
|---|---|
| [Two pizzas and a prototype: how agentic AI is rewiring Amazon's teams](https://www.geekwire.com/2026/how-agentic-ai-is-rewiring-amazons-teams-and-upending-its-traditions/) (GeekWire) · 📅 6/16/26 | A six-engineer team rebuilt the Bedrock inference engine in **76 days**, against an original estimate of 30 developers and 12 to 18 months.<br>Teams that restructured their workflow around AI saw a median **4.5x** productivity gain; teams that bolted AI onto old processes did not.<br>New bottleneck: "crafting the right specification and the tests and the right product and customer experience." |

## 🏢 AMD

| Source | Facts |
|---|---|
| [AI productivity at scale: from everyday assistance to autonomous execution](https://www.amd.com/en/blogs/2026/ai-productivity-at-scale.html) (AMD public blog) · 📅 9/10/26 | ACE (AMD Concierge for Employees): an agentic front door for employee productivity inside Microsoft Teams. |

## 🏢 Anthropic

| Source | Facts |
|---|---|
| [Inside Anthropic, AI agents run the show and humans try to catch up](https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/) (TechCrunch) · 📅 12/23/26 | Independent METR researchers found that only **3%** of directions given to agents in late October came directly from people; **45%** came from other agents.<br>METR argued that controls were insufficient to stop agents that tried to escape them, and that engineers rely too much on models to interpret agents.<br>Anthropic said it would update its control systems. |
| [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents) · 📅 12/15/26 | By October 2026 Anthropic's most-used internal agent platform ran about **43,000** agents at once vs about **5,300** employees, up from 30,000 agents in August<br>Work that would take a person a workweek or more grew from **4%** to about **70%** of agents' output between March and October; by October **99.3%** of public messages were to or from an agent (in March, 97% were to or from a person)<br>A team of 1,000 agents formalized a mathematical proof of Fermat's Last Theorem in 30 hours; median coding agent merged its first change about 3 days after starting, vs 16 days for a 2025 human hire |
| [Don't let infrastructure slow down your agent build](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build) · 📅 12/14/26 | **14 of 15** forward-deployed engineers asked about recent deployments said needed infrastructure was not in place when work began; data access took about 5 months on one project, production MCP servers about 2 on another.<br>An analysis of about **1 million** tool calls on the public API found nearly half were software engineering, versus a few percent each for finance, sales, and customer service. |
| [Working at the frontier shapes expectations for the future](https://www.anthropic.com/research/expectations-for-the-future) · 📅 10/16/26 | By August 2026 Anthropic ran **six times** more AI agents than employees; agents passed employees in hours worked by March 2026.<br>More code per person, more sales closed per rep, more contracts processed; the bottleneck is now human attention, so staff build ways to monitor their agents. |
| [How one Anthropic seller rebuilt his team's workflows with Claude Code](https://claude.com/resources/articles/how-anthropic-uses-claude-gtm-engineering) · 📅 6/5/26 | An account executive with no coding background built a Gmail drafting app on the Claude API, saving **2 to 3 hours a day**, and became the go-to-market team's product manager. |
| [Cat Wu: AI will anticipate your needs](https://techcrunch.com/2026/05/13/anthropics-cat-wu-says-that-in-the-future-ai-will-anticipate-your-needs-before-you-know-what-they-are/) (TechCrunch) · 📅 5/13/26 | The Claude Code and Cowork product lead describes moving from synchronous work to automated "routines," and next to Claude setting up automations unprompted. |
| [Product development in the agentic era](https://claude.com/resources/articles/product-development-in-the-agentic-era) · 📅 4/29/26 | A Claude Managed Agents PM had a working end-to-end prototype in an afternoon and reshaped the API design from what it revealed.<br>"API design used to live in documents and comment threads... a spec can fall apart the first time you try to build against it."<br>She spins up small agents for each job: an outlier-finding query agent with memory, a developer-sentiment monitor. |
| [When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement) · 📅 9/18/26 | More than **80%** of code merged at Anthropic was written by Claude as of May 2026.<br>Engineers ship about **8x** as much code per quarter as in 2021 to 2025, which Anthropic says "is almost certainly an overstatement of the true productivity gain." |

## 🏢 Apple

| Source | Facts |
|---|---|
| [Apple reportedly slashes employee AI usage limits amid 'cost-cutting effort'](https://www.macworld.com/article/3277678/apple-reportedly-slashes-employee-ai-usage-limits-amid-cost-cutting-effort.html) (Macworld, citing Bloomberg) · 📅 11/5/26 | Apple cut the daily AI spending cap for some engineers from **$300 to $200**, with further cuts planned to as low as **$100**.<br>Many groups outside engineering already face a **$100** daily cap, which Apple has considered cutting to as little as **$25** for some teams.<br>Staff who believe the limits impede their work can ask for an exemption. |

*Per-person spending cap: see [Token budgets per person](#-token-budgets-per-person).*

## 🏢 Asana

| Source | Facts |
|---|---|
| [3 AI workflows that transform customer research](https://asana.com/resources/get-closer-to-your-customers-with-ai) · 📅 5/16/26 | Asana's own UX research team uses AI Studio to turn product briefs into research objectives and auto-generate project plans (method, sample size, timeline).<br>Built after recruitment, site securing, and operations were found to cause **36.3%** of research project delays. |

## 🏢 Atlassian

| Source | Facts |
|---|---|
| [6K engineers, 1M agent sessions: scaling the AI SDLC at Atlassian](https://www.atlassian.com/blog/ai-at-work/scaling-the-ai-sdlc-at-atlassian) · 📅 11/23/26 | **6,000** engineers, **1M+** agent sessions; an AI-native process cut issue cycle time from 11.5 days to **6.7 days**.<br>Code Reviewer, which checks pull requests against shared standards and the Jira work item, cut pull-request cycle time **45%** in internal measurements. |
| [How we cut up to 80% of engineering "chores" using AI agents in Jira](https://www.atlassian.com/blog/development/ai-agents-jira-engineering-maintenance) · 📅 6/1/26 | Agents now give a first-pass diagnosis and fix for flaky tests and other maintenance chores; engineers just review, cutting time on this work up to **80%**. |

## 🏢 Block

| Source | Facts |
|---|---|
| [Q3 2026 Shareholder Letter](https://www.sec.gov/Archives/edgar/data/1512673/000162828026069513/q32026shareholderletter.htm) (Block, Inc., SEC filing) · 📅 11/3/26 | "We started down this path with goose, which helped us automate a lot of mundane engineering tasks earlier than most other companies, and which quickly evolved into a tool we could use for any role or task."<br>Goose is now "deeply embedded in our company's foundation," part of a strategy to turn the company into "a working intelligence, a mini AGI."<br>Block separates its work into four layers: capabilities, interfaces, world models, and proactive intelligence. |

## 🏢 Booking.com

| Source | Facts |
|---|---|
| [Booking.com drives 65% increased AI adoption with DX](https://getdx.com/customers/booking-drives-ai-adoption-with-dx/) (DX customer story) · 📄 Living doc | Daily users of its AI coding assistant show **16%** higher change throughput than non-users<br>Goal moved from adoption to daily use (12+ days a month) |

## 🏢 Box

| Source | Facts |
|---|---|
| [How AI transformation really happens](https://blog.box.com/coo-ai-transformation-lessons) · 📅 3/31/26 | Phases: "Let a thousand flowers bloom," then "No Boxer left behind" (training for everyone), then scaling to production, then redesigning workflows. |

## 🏢 Canva

| Source | Facts |
|---|---|
| [Inside our second 'AI Discovery Week': what it really takes to build an AI-native workforce](https://www.canva.com/newsroom/news/ai-discovery-week-2026/) · 📅 5/18/26 | All **5,300** Canvanauts (engineers, designers, lawyers, recruiters, chefs, finance, and customer experience) paused normal work for a dedicated AI week, the second year running it.<br>A Legal-built Slack bot that checks whether a fictional brand name is safe to use saved more than **1,500 hours**; a People-team Agent now answers wellbeing-allowance questions that used to generate a constant stream of tickets.<br>A principal engineer's Forge, a tool for managing parallel AI agents, reached **475** monthly active users; by week's end, **89%** of Canvanauts rated their AI confidence 4 or 5 out of 5, up from 72%. |

## 🏢 Cisco

| Source | Facts |
|---|---|
| [MyAgent and the rise of ambient intelligence](https://blogs.cisco.com/news/my-agent-and-the-rise-of-ambient-intelligence-ciscos-next-step-in-enterprise-ai) · 📅 8/27/26 | MyAgent is rolling out to **90,000** employees; work moves from chat into supervised workflows across Outlook, Webex, Jira, and SharePoint. |
| [From AI experiments to 90% adoption](https://blogs.cisco.com/news/from-ai-experiments-to-90-adoption-how-cisco-operationalized-ai-at-scale) · 📅 7/27/26 | Internal platform Circuit: **100,000+** users, **90%** adoption. "We didn't get there through mandates or usage targets."<br>Engineers save about **6 hours a week**, other employees about 5. |

## 🏢 Cloudflare

| Source | Facts |
|---|---|
| [The AI engineering stack we built internally, on the platform we ship](https://blog.cloudflare.com/internal-ai-engineering-stack/) · 📅 4/20/26 | A tiger team (iMARS, Internal MCP Agent/Server Rollout Squad) spent eleven months building internal MCP servers, an access layer, and AI tooling so agents could be useful company-wide.<br>In the trailing 30 days, **3,683** employees (**60%** of the company, **93%** of R&D) actively used AI coding tools built on this internal stack, out of about 6,100 employees.<br>An AI Code Reviewer runs in CI as a multi-agent pipeline that classifies each merge request by risk tier and delegates to specialized review agents, each pulling the Engineering Codex and the repo's AGENTS.md for context. |

## 🏢 Coinbase

| Source | Facts |
|---|---|
| [Coding had a concurrency problem: how Mux helped solve it](https://www.coinbase.com/blog/coding-had-a-concurrency-problem-how-mux-helped-solve-it) · 📅 5/11/26 | Mux, an internal tool for running many coding agents in parallel, is used by **600+** people (engineers, PMs, and designers) across every org.<br>Mux users merged **3.5x** more pull requests per engineer (39.6 vs 11.4). |

## 🏢 Datadog

| Source | Facts |
|---|---|
| [Three internal tools Datadog built with AI that improved developer experience and system performance](https://www.datadoghq.com/blog/how-datadog-uses-ai-to-build-internal-software-delivery-tools-and-improve-system/) · 📅 7/1/26 | A rotating shift of platform engineers handles **120 to 240** deployment-support requests a week in Slack; a multi-agent pipeline now triages them (`first-responder`, `support-staff`, `fixer`, `boss-man`).<br>Platform engineers reported resolving significantly more support requests per shift after adopting the pipeline. |

*Engineer AI-spend figures: see [Token budgets per person](#-token-budgets-per-person).*

## 🏢 DoorDash

The picture follows DoorDash's feature-flag cleanup from the Jira ticket to the pull request, with the one step a person does.

```mermaid
flowchart TD
    T["Jira ticket with a<br/>stale feature flag"] --> S["Multi-agent system"]
    E["Engineer"] -->|"confirms target value"| S
    S -->|"in most cases"| P["Merge-ready<br/>pull request"]
```

| Source | Facts |
|---|---|
| [Automating feature-flag cleanup at scale with a multi-agent LLM system](https://careersatdoordash.com/blog/automating-feature-flag-cleanup-at-scale-with-a-multi-agent-llm-system/) · 📅 8/24/26 | A multi-agent system takes a stale feature flag from a Jira ticket to a merge-ready pull request with no human in the loop except an engineer confirming the target value.<br>Across the 50 most recent stale flags, it produced usable PRs for **45** at an average cost of **$4.79** and 13.8 minutes per flag; peer-reviewed and accepted to the ICSME 2026 industry track. |
| [Delegating engineering work to cloud-based agents](https://careersatdoordash.com/blog/delegating-engineering-work-to-cloud-based-agents/) · 📅 8/11/26 | The Flux platform automated **130,000** engineering tasks in one month; **300+** playbooks.<br>Flux Responder: an internal Slack agent built on the same platform. |
| [A centralized gateway for AI agent tool access](https://careersatdoordash.com/blog/how-doordash-built-a-centralized-gateway-for-ai-agent-tool-access/) · 📅 7/30/26 | **200+** MCP servers behind one Agent Gateway; millions of authenticated tool calls a week. |
| [An AI code reviewer engineers actually listen to](https://careersatdoordash.com/blog/doordash-built-an-ai-code-reviewer-engineers-actually-listen-to/) · 📅 5/11/26 | Reviews **10,000+** pull requests a week across 56 repos, loading only the rules relevant to what the change touches.<br>**60.2%** of high and critical findings are acted on before merge, up from 46% with the previous vendor tool. |

## 🏢 Dropbox

| Source | Facts |
|---|---|
| [How Nova helps Dropbox connect AI token spend to measurable engineering ROI](https://dropbox.tech/machine-learning/nova-helps-dropbox-connect-ai-token-spend-to-measurable-engineering-roi) (Dropbox Tech) · 📅 12/9/26 | Teams across Dropbox reused Nova's building blocks to build **more than 40** internal tools, including code migrations, code review, on-call triage, and fixing flaky tests.<br>For each change sent to review, Nova ties the tokens an agent spent to whether engineers accepted it and how long review took, instead of judging agents by raw token count or PR volume. |
| [Beyond code generation: rethinking engineering productivity in the age of AI agents](https://dropbox.tech/culture/beyond-code-generation-rethinking-engineering-productivity-in-the-age-of-ai-agents) (Dropbox Tech) · 📅 5/28/26 | Nova accounts for roughly **1 in 12** pull requests at Dropbox, with adoption still growing.<br>Nova's value comes less from the model than from the surrounding systems: codebase context, internal engineering practices, safe execution, and human review. |

## 🏢 Duolingo

| Source | Facts |
|---|---|
| [Making production-ready agents the default: building Duolingo's agent platform](https://blog.duolingo.com/production-ready-ai-agent-platform/) · 📅 8/4/26 | A shared internal platform (Temporal plus the OpenAI Agents SDK) lets teams define an agent once while the platform handles execution, observability, orchestration, and evaluation.<br>Agents built on it fix CI failures, address code-review comments, and run a Slack bot for release managers that investigates crashes and summarizes findings. |

## 🏢 eBay

| Source | Facts |
|---|---|
| [How eBay is scaling enterprise AI responsibly](https://onug.net/blog/how-ebay-is-scaling-enterprise-ai-responsibly/) (ONUG) · 📅 8/6/26 | Agents help developers navigate about **3,000** microservices and hand off to a human when they cannot answer.<br>"Not primarily about deploying more tools, it is about changing how the organization operates." |

## 🏢 Figma

| Source | Facts |
|---|---|
| [Inside a Figma PM's AI toolkit](https://www.figma.com/blog/inside-a-figma-pms-ai-toolkit/) · 📅 12/8/26 | "PM OS": a shared toolkit of **31** AI skills built for Figma's product managers.<br>A "what's up" skill runs **six times a day**: pulls relevant Slack threads and projects together, who the PM owes things to, which decisions are outstanding.<br>Started in a small Slack channel; at an offsite every PM installed it, used it, and improved it. |

## 🏢 GitHub

| Source | Facts |
|---|---|
| [More agents, fewer blind spots: inside GitHub Copilot code review](https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/) · 📅 11/30/26 | **1.4 million** pull requests, including external ones, ran through online experiments to design Copilot code review's Lite and Balanced tiers between September 16 and October 7.<br>**30K** internal reviews within GitHub and Microsoft (October 2 to 7) were used to design and test the new Max tier, which runs **8** reviewers (4× GPT-6.1 Sol, 2× Claude Opus 5.5, 2× GPT-6 Astra) combined by GPT-6.1 Sol. |
| [Migrating the GitHub Copilot runtime to Rust, using Copilot](https://blog.github.com/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/) · 📅 9/16/26 | GitHub rewrote its Copilot runtime (TypeScript/Node.js/V8) into **832,378** lines of production Rust using Copilot and the Copilot CLI, over about **14.5 weeks** across 128 merged pull requests, done primarily by one developer.<br>Of the project's 1.13M tool calls, **61%** came from subagents rather than the main session thread, with a **96.22%** prompt-cache hit rate. |

## 🏢 Google

In short: agentic coding is a daily habit for 100,000+ Googlers, agents now do large migrations with engineers, and AI use counts in performance reviews, including for non-technical roles.

| Source | Facts |
|---|---|
| [How we got Gemini back to the frontier](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) · 📅 12/22/26 | More than **100,000** Google engineers run on an agent-first workflow, blind-testing new models daily; what breaks today becomes tomorrow's training task.<br>In internal coding tests, the new Helium model cut estimated costs **20 to 30%** at medium thinking and cut cancelled or reverted edits **40%** versus its predecessor. |
| [How autonomous agents are reshaping software engineering](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/) · 📅 11/30/26 | More than **100,000** Googlers build with Antigravity and Gemini 4 every day in production repositories.<br>Five weeks of internal use on multi-package migrations and cross-system root-cause work shaped the new `/swarm` feature. |
| [Sundar Pichai at Google Cloud Next 2026](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/) · 📅 4/22/26 | **75%** of all new code at Google is AI-generated and approved by engineers, up from 50% last fall.<br>A complex internal code migration done by agents and engineers together finished **six times** faster than one a year earlier with engineers alone. |
| [Google's internal AI coding tool is so popular it's now restricted](https://trak.in/stories/googles-internal-ai-coding-tool-is-so-popular-that-its-now-restricted-within-office/) (Trak.in) · 📅 4/2/26 | Internal agent "Agent Smith" runs coding and system tasks asynchronously; employees assign work from their phones and check back later.<br>Demand grew so fast that access had to be restricted. |
| [Google broadens AI use for non-technical teams in performance reviews](https://www.storyboard18.com/digital/google-expands-ai-access-to-non-technical-employees-90974.htm) (Storyboard18, citing Business Insider) · 📅 2/27/26 | AI tool use counts in GRAD, Google's review process, for sales, strategy, and other non-technical roles.<br>Senior staff are expected to show more AI fluency than junior staff. |

## 🏢 Gorgias

| Source | Facts |
|---|---|
| [How we built a company-wide internal AI platform](https://medium.com/gorgias-engineering/how-we-built-a-company-wide-internal-ai-platform-b57947cad08b) (Gorgias Engineering) · 📅 7/8/26 | Cortex began as a Slack agent; **98%** of the company has used it, and it handles more than **10,000** prompts a week.<br>Skills turn repeated workflows into reusable instructions, shared company-wide and also synced into Claude.<br>Automations run in the background, and custom agents are built for specific jobs. |

## 🏢 Grab

| Source | Facts |
|---|---|
| [Cursor at Grab: Adoption and impact](https://engineering.grab.com/cursor-at-grab-adoption-and-impact) (Grab Engineering Blog) · 📅 1/29/26 | **98%** of tech staff are monthly active Cursor users, about **75%** weekly<br>Suggestion acceptance about **50%** vs about 30% industry average; over a third of merge requests include Cursor<br>Product designers now merge production fixes themselves, often same day |

## 🏢 HubSpot

| Source | Facts |
|---|---|
| [How we build with AI](https://www.hubspot.com/company-news/how-we-build-with-ai) · 📅 5/22/26 | **100%** of engineers use AI; **96%** adoption and a **60%** velocity increase by the end of phase 2. |

## 🏢 IBM

| Source | Facts |
|---|---|
| [IBM as Client Zero](https://www.ibm.com/case-studies/ibm-client-zero) · 📄 Living doc | **$4.5 billion** in productivity gains from AI, hybrid cloud, automation, and consulting; **155+** AI use cases across core functions. |

## 🏢 Instacart

| Source | Facts |
|---|---|
| [Q4 2025 earnings call](https://www.fool.com/earnings/call-transcripts/2026/02/12/instacart-cart-q4-2025-earnings-call-transcript/) (The Motley Fool transcript) · 📅 2/12/26 | Average output per engineer up nearly **40%** year over year; **10%** of engineers up **80%**. |

## 🏢 Intel

| Source | Facts |
|---|---|
| [Intel and Google Cloud collaborate on Intel's AI-enabled transformation](https://www.googlecloudpresscorner.com/2026-07-16-Intel-and-Google-Cloud-Announce-Collaboration-to-Accelerate-Intels-AI-Enabled-Enterprise-Transformation) (press release) · 📅 7/16/26 | Gemini Enterprise rolls out across engineering, supply chain, and corporate operations as "a central hub to build and deploy agents." |

## 🏢 Intercom

| Source | Facts |
|---|---|
| [AI is approving our pull requests: here's how we made it safe](https://www.intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe) · 📅 4/21/26 | Over **93%** of pull requests across Intercom's two main codebases are agent-driven; over **19%** are auto-approved with no human reviewer; average merge-to-production time is **12 minutes**.<br>Part of a company-wide goal to double R&D productivity in 12 months; downtime from breaking changes fell **35%** even as deployment frequency doubled. |

## 🏢 Linear

| Source | Facts |
|---|---|
| [How we use Linear Agent at Linear](https://linear.app/now/how-we-use-linear-agent-at-linear) · 📅 4/10/26 | Customer Experience turns support emails into scoped issues; triage routes feature requests to product managers and flags duplicates.<br>A PM asks the agent for the main themes in a crowded project, then has it reorganize the issues around them.<br>A coding agent reviews every pull request, and an engineer gives final approval. |

## 🏢 LinkedIn

| Source | Facts |
|---|---|
| [High-signal AI code review that adapts to your codebase at scale](https://www.linkedin.com/blog/engineering/ai/high-signal-ai-code-review-that-adapts-to-your-codebase-at-scale) · 📅 8/13/26 | Multi-agent review: **79,000+** reviews a week across 40,000+ pull requests in 7,500+ repos.<br>**63.9%** of review suggestions accepted. |

## 🏢 Mercado Libre

| Source | Facts |
|---|---|
| [MercadoLibre (MELI) Q2 2026 earnings call](https://www.fool.com/earnings/call-transcripts/2026/08/12/mercadolibre-meli-q2-2026-earnings-call-transcript/) (The Motley Fool transcript) · 📅 8/12/26 | **20,000** developers use AI; Agents reviewed **500,000+** code submissions and migrated about **9,000** services in a year |

## 🏢 Meta

| Source | Facts |
|---|---|
| [How Meta uses AI agents to scale ML innovations across ads ranking models](https://engineering.fb.com/2026/11/18/ml-applications/ai-agents-to-scale-ml-innovations-across-ads-ranking-models/) · 📅 11/18/26 | Agents now do over **60%** of the work of carrying proven techniques across models; **3x** engineering productivity and an estimated **$45M+** compute savings this year. |
| [Ranking Engineer Agent (REA): the autonomous AI agent accelerating Meta's ads ranking innovation](https://engineering.fb.com/2026/03/17/developer-tools/ranking-engineer-agent-rea-autonomous-ai-system-accelerating-meta-ads-ranking-innovation/) · 📅 3/17/26 | REA runs ML experimentation end to end: generates hypotheses, launches training jobs, debugs failures, iterates, and hibernates for days to weeks between training runs.<br>First rollout: **2x** model accuracy from REA-driven iteration over baseline across six models; 3 engineers delivered launch-ready improvements for 8 models, work that used to take 2 engineers per model. |
| [How Meta built Forum with AI-native engineering](https://engineering.fb.com/2026/10/15/ml-applications/how-meta-built-forum-ai-native-engineering/) · 📅 10/15/26 | "Human-on-the-loop": the agent loops plan, implement, build, test, correct; the engineer sets the goal and approves.<br>"Done" means verified (tests and visual checks pass), not code volume. |
| [Zuckerberg's own town hall on agentic development](https://finance.yahoo.com/technology/ai/articles/zuckerberg-promised-ai-replace-engineers-183523439.html) (Yahoo Finance) · 📅 7/7/26 | "The trajectory of the agentic development over at least the last four months hasn't really accelerated in the way that we expected." |
| [Meta makes AI adoption part of performance reviews](https://www.eweek.com/news/meta-ai-performance-reviews/) (eWeek) · 📅 2/4/26 | "AI-driven impact" became a formal input to promotions and bonuses in 2026. |
| [Q4 2025 earnings call](https://www.fool.com/earnings/call-transcripts/2026/01/28/meta-meta-q4-2025-earnings-call-transcript/) (The Motley Fool transcript) · 📅 1/28/26 | CFO Susan Li: output per engineer up **30%** since the start of 2025, mostly from agentic coding; power users up **80%**. |

## 🏢 Microsoft

| Source | Facts |
|---|---|
| [Launching the personal agent era: how we're rolling out Autopilot](https://www.microsoft.com/insidetrack/blog/launching-the-personal-agent-era-how-were-rolling-out-autopilot-at-microsoft/) (Inside Track) · 📅 11/19/26 | Phased rollout of always-on personal agents for ongoing work such as monitoring priorities, coordinating schedules, and tracking commitments.<br>Each agent has its own identity, mailbox, and storage, plus an accountable human sponsor and a defined business purpose.<br>It appears as the sponsor's direct report and is managed as rigorously as an employee identity. |
| [Customer Zero guide: enabling agent creation across Microsoft 365 Copilot, Copilot Studio, and Foundry](https://www.microsoft.com/insidetrack/blog/our-customer-zero-guide-enabling-agent-creation-across-microsoft-365-copilot-copilot-studio-and-foundry/) (Inside Track) · 📅 10/8/26 | Employees build agents for project information, meeting preparation, team knowledge hubs, and readiness.<br>DigitalMe: a Copilot Studio digital twin that scales a change-management lead's expertise in Teams and Outlook. |
| [From alerts to action: AI agents in network operations](https://www.microsoft.com/insidetrack/blog/from-alerts-to-action-how-ai-agents-are-reshaping-network-operations-at-microsoft/) (Inside Track) · 📅 9/10/26 | Falcon Agent handles about **60%** of incident volume; users saved about **300 hours** in the first months. |
| [Implementing Agent 365: governing AI agents at Microsoft](https://www.microsoft.com/insidetrack/blog/implementing-agent-365-how-were-governing-and-managing-ai-agents-at-microsoft/) (Inside Track) · 📅 8/6/26 | Manual review of "hundreds of thousands of agents" is impossible, so oversight runs on rules engines and bulk actions. |
| [Microsoft cancels Claude Code licenses, shifting developers to GitHub Copilot CLI](https://www.windowscentral.com/microsoft/microsoft-cancels-claude-code-licenses-shifting-developers-to-github-copilot-cli-a-move-likely-driven-by-financial-motives) (Windows Central, citing The Verge) · 📅 5/14/26 | The Experiences + Devices division (Windows, Microsoft 365, Outlook, Teams, Surface) ran Claude Code and GitHub Copilot CLI side by side from December 2025 as a deliberate benchmark, then told staff to move off Claude Code by June 30, 2026.<br>Staff reportedly preferred Claude Code; EVP Rajesh Jha's internal memo framed the switch as toolchain unification, while reporting ties the June 30 deadline to Microsoft's fiscal year-end cost cutting. |
| [Powering the technical veracity of AI with a Center of Excellence](https://www.microsoft.com/insidetrack/blog/powering-the-technical-veracity-of-ai-at-microsoft-with-a-center-of-excellence/) (Inside Track) · 📅 4/16/26 | An AI CoE launched in 2023 shifted from an advisory group to an execution-focused function after standards were interpreted differently and reporting stayed inconsistent, often manual, across teams building agents. |
| [The agent that investigates itself](https://techcommunity.microsoft.com/blog/appsonazureblog/the-agent-that-investigates-itself/4500073) (Apps on Azure blog) · 📅 3/10/26 | Azure SRE Agent handles tens of thousands of incident investigations a week; moving its world to a filesystem lifted the human-judged "Intent Met" score from **45%** to **75%** on novel incidents.<br>Replaced a RAG memory store with structured Markdown files the agent reads and writes directly, since embedding similarity was a weak proxy for diagnostic relevance. |
| [Picking the right Copilot for the job](https://www.microsoft.com/insidetrack/blog/picking-the-right-copilot-for-the-job-tips-from-our-experience-at-microsoft/) (Inside Track) · 📅 2/12/26 | Copilot Notebooks for project work: gather files, references, and notes, let Copilot reason over all of them, share with the team. |

## 🏢 Netflix

| Source | Facts |
|---|---|
| [How Netflix's Commerce team rebuilt its SDLC around AI coding agents](https://www.infoq.com/news/2026/11/netflix-sdlc-ai-coding-agents/) (InfoQ) · 📅 11/23/26 | **45** architecture decision records written for both people and agents.<br>The review agent posts only verified blockers, each with evidence, a fix, and the rule it breaks.<br>**No Sev 1** incidents in 2026 on a core service, **32%** more pull requests year over year, developer NPS from -3 to +25. |

## 🏢 Notion

| Source | Facts |
|---|---|
| [How Notion uses Custom Agents](https://www.notion.com/blog/how-notion-uses-custom-agents) · 📅 2/24/26 | Product Operations' "Feedback Router" agent reads the #all-feedback Slack channel, finds the product area, and creates tasks for the right team. |

## 🏢 NVIDIA

| Source | Facts |
|---|---|
| [NVIDIA gives its staff Perplexity's AI agent after a 2M-session pilot](https://thenextweb.com/news/nvidia-perplexity-computer-employees-rollout) (The Next Web) · 📅 12/8/26 | Field operations, GeForce business planning, AV engineering, and IT use it to automate research and reporting.<br>One team cut its weekly strategy report from over an hour to minutes. |
| [GPT-5.5 powers Codex on NVIDIA infrastructure](https://blogs.nvidia.com/blog/openai-codex-gpt-5-5-ai-agents/) · 📅 4/23/26 | **10,000+** NVIDIANs across engineering, product, legal, marketing, finance, sales, HR, and operations use Codex.<br>Each employee gets a cloud VM; zero data retention; agents get read-only production access. |

## 🏢 Okta

| Source | Facts |
|---|---|
| [Does AI increase engineering productivity? Okta study](https://www.okta.com/blog/industry-insights/ai-engineering-productivity-okta-study/) · 📅 10/29/26 | After Claude Code rolled out in early 2026, monthly pull requests per engineer rose **37%** (295 engineers).<br>In 18 months with Copilot before that, output per engineer did not improve; communication and waiting on decisions and dependencies took over half of engineers' time. |

## 🏢 OpenAI

| Source | Facts |
|---|---|
| [Research acceleration: a view inside OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/) · 📅 9/6/26 | The research org uses **3.1** agent-workdays for every human workday. |
| [The shift to agentic AI: evidence from Codex (PDF)](https://cdn.openai.com/pdf/5d1e1489-21c0-43e4-9d42-f87efdbf0082/the-shift-to-agentic-ai-evidence-from-codex.pdf) · 📅 6/25/26 | **97.9%** of employees use Codex, up from about **40%** in August 2025.<br>Internal non-developer adoption grew about **12x** since August 2025; external individual Codex users grew **137x** in the same period, a separate, larger figure.<br>Self-reported; [The Register](https://www.theregister.com/ai-and-ml/2026/06/25/openai-says-979-percent-of-its-employees-are-now-using-agents/5262499) 📅 6/25/26 notes that comparing estimated human task-time to AI task-time is only part of the picture when the workflow isn't fully automated. |
| [How agents are transforming work](https://openai.com/index/how-agents-are-transforming-work/) · 📅 6/25/26 | Legal, Finance, and Recruiting made Codex their primary AI tool around April 2026. |
| [Harness engineering](https://openai.com/index/harness-engineering/) · 📅 2/11/26 | About **1,500** pull requests merged by three engineers driving Codex.<br>"Give Codex a map, not a 1,000-page instruction manual." |
| [Inside OpenAI's in-house data agent](https://openai.com/index/inside-our-in-house-data-agent/) · 📅 1/29/26 | Used by Engineering, Data Science, Go-To-Market, Finance, and Research for data questions. |
| [How OpenAI uses Codex](https://openai.com/business/guides-and-resources/how-openai-uses-codex/) · 📅 1/14/26 | Works best on well-scoped tasks of about an hour.<br>"I was in meetings all day and still merged 4 PRs because Codex was working in the background." |

## 🏢 Oracle

| Source | Facts |
|---|---|
| [Oracle got AI working on itself only this year](https://thenextweb.com/news/oracle-internal-ai-rollout-town-hall) (The Next Web) · 📅 9/18/26 | ChatGPT Enterprise and Codex rolled out company-wide in April and May 2026; **80%** of staff used them within three months.<br>Developers produce in a week what took a team two to three quarters, which creates new bottlenecks in testing, validation, deployment, and release management. |

## 🏢 PayPal

| Source | Facts |
|---|---|
| [PayPal raised its AI assistant's accuracy from 43% to 95% without changing the LLM](https://tech.yahoo.com/ai/deals/articles/paypal-raised-ai-assistant-accuracy-194335371.html) (Yahoo) · 📅 11/13/26 | Adding an organizational-context knowledge layer took accuracy from **43%** to **95%**; **1,600 hours** saved over 10 weeks. |
| [PayPal at Google Cloud Next '26](https://newsroom.paypal-corp.com/2026-04-23-PayPal-Showcases-AI-Powered-Innovation-at-Google-Cloud-Next-26-Built-on-the-Foundation-of-One-of-the-Largest-Data-Migrations-in-History) · 📅 4/23/26 | A natural-language data agent lets thousands of employees query data without SQL, dashboards, or a data team in between. |

## 🏢 Pinterest

| Source | Facts |
|---|---|
| [Pinterest deploys production-scale Model Context Protocol ecosystem for AI agent workflows](https://www.infoq.com/news/2026/04/pinterest-mcp-ecosystem/) (InfoQ) · 📅 4/1/26 | A central MCP registry is the source of truth for approved servers; every server must clear Security, Legal/Privacy, and GenAI review before production use.<br>Agents autonomously investigate incidents and propose changes, but Pinterest mandates human-in-the-loop approval for sensitive operations.<br>North-star metric, time saved: as of January 2025, MCP servers reached **66,000** invocations a month across **844** active users, saving roughly **7,000 hours** a month. |

## 🏢 Ramp

| Source | Facts |
|---|---|
| [How Ramp's internal AI agents crossed a million sessions](https://www.getdbt.com/blog/ramp-internal-ai-agents-million-sessions) (dbt Labs) · 📅 10/27/26 | Inspect, Ramp's internal coding-agent platform, passed **a million** sessions.<br>ROI is not measured rigorously: "black boxes and vibes." |

## 🏢 Razorpay

The picture shows how sub-agents review a pull request at Razorpay, and what an AI filter removes before any comment appears.

```mermaid
flowchart TD
    A["Pull request"] --> B["Sub-agent<br/>scores bugs"]
    A --> C["Sub-agent<br/>scores security"]
    A --> D["More sub-agents,<br/>one dimension each<br/>(code quality and others)"]
    B --> F{"AI filter:<br/>false positive?"}
    C --> F
    D --> F
    F -->|"yes"| X["Removed"]
    F -->|"no"| G["Comment can<br/>be posted"]
```

| Source | Facts |
|---|---|
| [Razorpay engineers built Slash. Slash builds the rest.](https://razorpay.com/blog/razorpay-engineers-built-slash-slash-builds-the-rest/) · 📅 6/17/26 | Slash, an internal coding agent, now creates and merges **thousands** of pull requests a month, over a third with no human in the loop.<br>Pull requests raised through Slash grew from about 100 a week to about 1,000 a week within a month; merges with zero human involvement grew from about 10 a week to about 100 a week in a couple of weeks.<br>Every pull request is reviewed by specialized sub-agents, each scoring one dimension (bugs, security, code quality, design-system fit, internationalization, a pre-mortem pass), with an AI filter removing false positives before any comment posts. |

## 🏢 Rippling

| Source | Facts |
|---|---|
| [After Rippling blew millions on AI in months, it built an employee ROI tool](https://techcrunch.com/2026/08/07/after-rippling-blew-millions-on-ai-in-months-it-built-an-employee-roi-tool/) (TechCrunch) · 📅 8/7/26 | In March 2026, Rippling's CFO told leadership the company was on track to burn **40%** of its entire R&D headcount budget on AI tokens, growing **80%** month over month.<br>An internal audit found 10 to 15% of employees drove about 60% of total AI spend; one engineer alone ran up **$50,000/mo**, mostly from defaulting to the newest, priciest frontier model regardless of the task.<br>The fix, later productized as AI Spend Console, maps spend by employee, team, and role against whether reviewers send that person's AI-assisted code back for rework. |

*Per-engineer spend figures: see [Token budgets per person](#-token-budgets-per-person).*

## 🏢 Salesforce

| Source | Facts |
|---|---|
| [How Salesforce runs IT operations by going headless](https://www.salesforce.com/blog/salesforce-headless-it-operations/) · 📅 6/8/26 | IT cases sync with engineering backlogs through the Linear MCP: no manual handoffs, **14,000+** engineering hours saved a year. |

*Per-role monthly AI budgets: see [Token budgets per person](#-token-budgets-per-person).*

## 🏢 ServiceNow

| Source | Facts |
|---|---|
| [Q3 2026 earnings call](https://www.fool.com/earnings/call-transcripts/2026/10/29/servicenow-now-q3-2026-earnings-call-transcript/) (The Motley Fool transcript) · 📅 10/28/26 | Internal AI use generates more than **$1 billion** in annualized value, more than double the end of 2025.<br>Sales-operations work that took about 100 people moving information by email now runs autonomously. |

## 🏢 Shopify

| Source | Facts |
|---|---|
| [Under the River](https://shopify.engineering/under-the-river) · 📅 5/28/26 | River: an AI agent in Shopify's public Slack channels that reads code, runs tests, opens pull requests, and queries the data warehouse; coauthors **1 in 8** merged pull requests. |
| [Inside Shopify's AI-first engineering playbook](https://www.bvp.com/atlas/inside-shopifys-ai-first-engineering-playbook) (Bessemer Venture Partners) · 📅 4/2/26 | One LLM proxy routes all AI requests, so cost, usage, and model choice stay central.<br>AI tools reach the wiki, the GSD project tool, and the data warehouse through MCP servers. |

*Unlimited token policy: see [Token budgets per person](#-token-budgets-per-person).*

## 🏢 Snowflake

| Source | Facts |
|---|---|
| [Building a context layer for AI agents](https://www.snowflake.com/en/blog/snowflake-internal-context-layer-for-ai-agents/) · 📅 8/17/26 | As of mid-2025: **5,600+** employees in sales, HR, support, and other functions had run **320,000+** queries through an agent over an internal semantic layer. |

## 🏢 Spotify

| Source | Facts |
|---|---|
| [AI changed how Spotify builds: what we learned (and fixed) about quality at higher velocity](https://engineering.atspotify.com/2026/9/ai-changed-how-spotify-builds-what-we-learned-and-fixed-about-quality-at-higher-velocity) · 📅 9/16/26 | Spotify's Fleet Management framework now runs agentic-driven changes across the fleet, including a Java migration across backend services completed in **three days**.<br>An automated dependency upgrade passed all checks but still failed in production; the fix was stronger safeguards, more rollback capacity, and scheduling automated changes during the owning team's working hours.<br>Coordination bottleneck named directly: "the pace of change inside Spotify and across the world" is what has tested quality, not AI-generated code itself. |
| [Coding is no longer the constraint: scaling developer experience to teams and agents at Spotify](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint) · 📅 6/3/26 | Fleetshift, the orchestration layer behind Fleet Management, has merged more than **2.5 million** automated maintenance pull requests, the vast majority auto-merged with no human in the loop.<br>Honk, Spotify's background coding agent, runs the Claude Agent SDK inside Kubernetes pods to handle complex migrations Fleetshift's deterministic scripts can't, and engineers can trigger it mid-conversation from Slack. |

## 🏢 Stripe

| Source | Facts |
|---|---|
| [Scaling Radar: fighting fraud with agent-assisted machine learning](https://stripe.dev/blog/scaling-radar-fighting-fraud-with-agent-assisted-machine-learning) · 📅 10/19/26 | Expanding the fraud model's training set from about 800 million to **11 billion** transactions needed faster training and tools for agents to investigate missed fraud and run experiments.<br>Agents automated more of the experiment lifecycle using model explanations and prior investigations, lifting recall more than **8%**. |
| [Harbor: Stripe's AI-assisted prototyping tool](https://stripe.dev/blog/harbor-stripes-ai-assisted-prototyping-tool) · 📅 9/14/26 | Harbor: an internal browser-based tool where an agent writes a multi-file prototype that compiles and renders live, so non-engineers can build interactive prototypes without code.<br>Since May 2026, **3,000+** Stripes have created **12,000** prototypes; **25%** of Stripes have made at least one. |
| [Meet Stripe's Knowledge AI Platform](https://stripe.dev/blog/meet-stripes-knowledge-ai-platform) · 📅 7/30/26 | Kai: an agent for non-coding work (sales, finance, account management), from quick questions to multi-day projects.<br>**83%** of employees use it weekly; connected to **1,000+** skills and tools. |
| [Minions: one-shot, end-to-end coding agents, part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) · 📅 2/19/26 | **1,300+** pull requests a week are fully agent-written and human-reviewed.<br>Toolshed: one internal MCP server with nearly **500** tools; each agent gets only the subset it needs. |

## 🏢 T-Mobile

| Source | Facts |
|---|---|
| [How T-Mobile uses Claude to reimagine the customer experience](https://claude.com/resources/articles/how-t-mobile-uses-claude) · 📅 12/17/26 | Since rolling out its in-house platform NexCode, T-Mobile has **doubled** the speed at which it delivers new features in T-Life, and **70%** of critical issues are now caught at the first level of review<br>Screen and analytics development accelerated **3x**, from about three days to about one; the app's software release cadence also doubled<br>MIRA, T-Mobile's Claude-powered system for production issues, has cut the time to find the root cause of straightforward API failures by **more than half** |

## 🏢 Tesla

| Source | Facts |
|---|---|
| [Musk tells Tesla staff to switch to Grok](https://electrek.co/2026/07/10/musk-tells-tesla-staff-switch-grok/) (Electrek) · 📅 7/10/26 | An internal memo asked staff to use Grok "when possible" for cost; engineers reportedly still prefer Claude for daily development. |
| [Tesla caps employee AI spending at $200 a week](https://electrek.co/2026/07/02/tesla-caps-employee-ai-spending-200-week/) (Electrek) · 📅 7/2/26 | After six months of pushing usage, including dashboards ranking employees by token use, Tesla capped spend at **$200/week**.<br>Internal AI platforms: Bottle Rocket and Nova (trained on company data). |

## 🏢 Uber

The picture shows what Uber's PRD Evaluator, one of the tools in the table below, reads and returns before people review a PRD.

```mermaid
flowchart TD
    A["PRD plus linked docs,<br/>decks, meeting notes<br/>and prior experiments"] --> B["PRD Evaluator<br/>reads them"]
    B --> C["Launch-readiness rating,<br/>assessment per dimension,<br/>where to start,<br/>ready-to-paste fixes"]
    C --> D["Human review"]
```

| Source | Facts |
|---|---|
| [Uber may sell the AI tools it built for its own staff](https://news.sulat.com/2026/12/24/uber-ai-tools/) (Sulat, reporting CTO Praveen Neppalli Naga) · 📅 12/24/26 | More than **90%** of pull requests are now attributed to AI agents; weekly agent requests grew **30x** by November while total AI spend stayed roughly steady since April.<br>"Agentic Pods" spend **two weeks** with a team outside engineering: watch the work, pick what to fix, build, check against the real job, ship.<br>**7,000+** agent skills, used **1.3 million+** times a month. |
| [Uber SWE Benchmark: scoring coding agents on our own merged pull requests](https://www.uber.com/us/en/blog/uber-swe-benchmark/) · 📅 12/16/26 | More than **70%** of pull requests at Uber are now attributed to local or cloud coding agents; weekly agentic requests grew **15x** from February to October 2026.<br>UberBench mines 1,075 tasks from merged pull requests across 3 monorepos and ran 19 models from 5 vendors; on the Go repo, **11 models tie** for the top rank while internal cost per task swings more than **5x** for scores that can't be told apart. |
| [From prompt to solution: the platform behind 30,000 AI-built apps](https://www.uber.com/us/en/blog/ai-vibe-coding/) · 📅 12/10/26 | Vibe: employees describe an internal app or agentic workflow and an agent plans, builds, tests, and deploys it; **30,000** apps built this way.<br>Built on an MCP server plus skills, connected to data queries, Slack, Google Docs, and Uber's other MCP servers; most builders are outside engineering. |
| [Running a software factory efficiently at Uber scale](https://www.uber.com/us/en/blog/efficient-software-factory/) · 📅 8/27/26 | Weekly active users across all agentic tools grew **7x** and weekly agentic requests grew **9.4x** from February to August 2026, while total AI spend stayed roughly flat since April.<br>Engineers have built over **3,600** agent skills across the SDLC, run **30,000+** times a day; the AI Context Graph unifies **24 million** nodes and **80 million** edges across 30+ internal systems so agents stop burning turns locating information. |
| [Lessons from building a first-pass AI PRD reviewer](https://www.uber.com/us/en/blog/first-pass-prd/) · 📅 5/12/26 | PRD Evaluator reads the PRD plus linked docs, decks, meeting notes, and prior experiments before human review.<br>Output: launch-readiness rating, per-dimension assessment, a "start here" pointer, and ready-to-paste fixes for each gap. |

*Spending cap: see [Token budgets per person](#-token-budgets-per-person).*

## 🏢 Zalando

| Source | Facts |
|---|---|
| [Agentic Engineering at Zalando: a snapshot](https://engineering.zalando.com/posts/2026/08/agentic-engineering-at-zalando-a-snapshot.html) (Zalando Engineering Blog) · 📅 8/14/26 | A risk-based bot auto-approves the **33%** of pull requests classed low-risk, cutting PR lead time **20 to 40%**<br>One LiteLLM proxy, deployed January 2024, serves **2,000** monthly users on six small pods<br>Commit complexity shows a clear inflection with coding-agent adoption |

## 🏢 Zapier

| Source | Facts |
|---|---|
| [Raising the AI fluency bar for every Zapier hire](https://zapier.com/blog/raising-ai-fluency-bar-in-hiring/) · 📅 3/31/26 | Top fluency tier includes "unlocking PMs or Designers shipping code in production."<br>"With AI, you can delegate the work, but not the accountability." |

⬅ [06 Evidence](06-evidence-and-limits.md) · [Back to index](README.md) · [08 Models](08-models-for-program-management.md) ➡
