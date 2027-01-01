# 🏢 科技公司如何将 AI 用于项目群与产品管理

顶尖科技公司如何在内部使用最新的大语言模型（LLM）和 AI 智能体来提升生产力，运营项目群、项目和产品工作。仅采用公开信息来源，覆盖近 12 个月。除非注明发布方，否则均为公司官方发布；数据均为企业自报。公司按 A 到 Z 排序，每家公司内大致按时间从新到旧排列。

下图展示了这些公司中反复出现的五种模式及示例公司，每种模式的证据见下文的共同模式表。

```mermaid
flowchart LR
    P["跨公司的<br/>共同模式"] --> A["智能体面向所有人，<br/>而不只是工程师<br/>（OpenAI、Stripe）"]
    P --> B["一个连接层，<br/>多个智能体<br/>（DoorDash、Uber）"]
    P --> C["AI 承担 PM 的杂务<br/>（Figma、Notion）"]
    P --> D["瓶颈转移到规格、<br/>评审和协调上<br/>（Amazon、Okta）"]
    P --> E["先衡量用量，<br/>再设支出上限<br/>（Uber、Tesla）"]
```

## 🎯 速览

| 发现 | 来源 |
|---|---|
| 截至 2026 年 5 月，Anthropic 合并代码中 **80%以上** 由 Claude 编写 | [When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement) · 📅 9/18/26 |
| **832,378** 行生产级 Rust 代码取代了 GitHub Copilot 自身的 TypeScript 运行时，主要由一名开发者在 14.5 周内完成 | [Migrating the GitHub Copilot runtime to Rust](https://blog.github.com/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/) · 📅 9/16/26 |
| **76 天**：Amazon 一支由 6 名工程师组成的团队重建了 Bedrock 推理引擎，而原估算需要 30 名开发者、12 到 18 个月 | [Two pizzas and a prototype](https://www.geekwire.com/2026/how-agentic-ai-is-rewiring-amazons-teams-and-upending-its-traditions/)（GeekWire）· 📅 6/16/26 |
| **$151,900**/月：OpenAI 第 90 百分位研究员的实测 AI 推理支出 | [Research acceleration: a view inside OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/) · 📅 9/6/26 |
| **97.9%** 的 OpenAI 员工使用 Codex，高于 2025 年 8 月时约 40% 的比例 | [The shift to agentic AI: evidence from Codex (PDF)](https://cdn.openai.com/pdf/5d1e1489-21c0-43e4-9d42-f87efdbf0082/the-shift-to-agentic-ai-evidence-from-codex.pdf) · 📅 6/25/26 |
| 使用 Coinbase 并行智能体工具 Mux 的工程师，人均 Pull Request 数量为对照值的 **3.5 倍**（39.6 对 11.4） | [Coding had a concurrency problem](https://www.coinbase.com/blog/coding-had-a-concurrency-problem-how-mux-helped-solve-it) · 📅 5/11/26 |

## 📑 目录

- [跨公司的共同模式](#-跨公司的共同模式)
- [人均 Token 预算](#-人均-token-预算)

### 公司速览

| 公司 | 要点 |
|---|---|
| [Adobe](#-adobe) | 营销团队作为“客户零号”，完全运行在 Adobe 自家的 AI 技术栈上（Firefly、GenStudio、Workfront） |
| [Airbnb](#-airbnb) | **241** 个真实工程任务、覆盖 14 套基准测试，作为每个新编码模型上线前的把关 |
| [Amazon](#-amazon) | 由 6 名工程师组成的团队在 **76 天** 内重建了 Bedrock 的推理引擎，而原估算需要 30 名开发者、12 到 18 个月 |
| [AMD](#-amd) | ACE 是面向员工生产力的智能体式入口，运行在 Microsoft Teams 内 |
| [Anthropic](#-anthropic) | 截至 2026 年 5 月，合并代码中 **80%以上** 由 Claude 编写 |
| [Apple](#-apple) | 部分工程师的每日 AI 支出上限从 **$300 降至 $200**；许多非工程团队为 **$100**（据报道） |
| [Asana](#-asana) | 研究项目延期中 **36.3%** 源于招募、场地保障和运营环节，AI 生成的项目计划解决了这一问题 |
| [Atlassian](#-atlassian) | 在 6,000 名工程师、1M+ 智能体会话规模下，Issue 周期从 11.5 天缩短到 **6.7 天** |
| [Block](#-block) | 智能体 goose “深度融入”公司，助力公司迈向“一种运转中的智能，一个迷你 AGI” |
| [Booking.com](#-bookingcom) | 每日使用 AI 助手的用户比非用户多交付 **16%** 的变更 |
| [Box](#-box) | AI 推广分阶段进行，从“百花齐放”到最终的全面工作流重塑 |
| [Canva](#-canva) | 在一次 AI 探索周后，**89%** 的 Canva 员工将自己的 AI 信心评为 5 分制的 4-5 分，高于此前的 72% |
| [Cisco](#-cisco) | 内部平台 Circuit 在 100,000+ 用户中采用率达 **90%**，且没有强制要求 |
| [Cloudflare](#-cloudflare) | **93%** 的研发人员在积极使用内部自建的 AI 编程工具（全公司活跃用户 3,683 人，占全公司约 6,100 名员工的 60%）|
| [Coinbase](#-coinbase) | 使用并行智能体工具 Mux 的工程师，人均 Pull Request 数量为对照值的 **3.5 倍** |
| [Datadog](#-datadog) | 一条由 4 个智能体组成的 Slack 流水线，每周分诊 **120 到 240** 个部署支持请求 |
| [DoorDash](#-doordash) | Flux 一个月内通过 300+ 套 playbook 自动化了 **130,000** 项工程任务 |
| [Dropbox](#-dropbox) | 编程智能体平台 Nova 被复用于 **40 多个** 内部工具；Token 支出与被采纳的改动挂钩 |
| [Duolingo](#-duolingo) | 一个基于 Temporal 的共享平台运行着修复 CI 失败和分诊发布崩溃的智能体 |
| [eBay](#-ebay) | 智能体帮助开发者在约 **3,000** 个微服务中导航 |
| [Figma](#-figma) | PM OS：**31** 个共享 AI 技能，包括每天运行 6 次的“what's up”摘要 |
| [GitHub](#-github) | 通过 Copilot 将 TypeScript 重写为 **832,378** 行 Rust 代码，主要由一名开发者完成 |
| [Google](#-google) | **100,000+** 名 Google 员工每天使用 Antigravity 和 Gemini 4 进行开发；75% 的新代码由 AI 生成 |
| [Gorgias](#-gorgias) | 全公司 **98%** 的人使用过内部 AI 平台 Cortex |
| [Grab](#-grab) | **98%** 的技术人员每月使用 Cursor；超过三分之一的合并请求使用了 Cursor |
| [HubSpot](#-hubspot) | 工程师中 **96%** 的 AI 采用率，伴随 60% 的研发速度提升 |
| [IBM](#-ibm) | 来自 AI、混合云、自动化和咨询业务的生产力收益达 **45 亿美元** |
| [Instacart](#-instacart) | 每位工程师的平均产出同比增长近 **40%** |
| [Intel](#-intel) | Gemini Enterprise 作为构建和部署智能体的中枢平台推广 |
| [Intercom](#-intercom) | 两大主要代码库中 **93%以上** 的 Pull Request 由智能体驱动 |
| [Linear](#-linear) | 智能体将支持邮件转化为范围明确的 Issue，并在工程师批准前评审每个 Pull Request |
| [LinkedIn](#-linkedin) | 每周针对 40,000+ 个 Pull Request 完成 **79,000+** 次 AI 代码评审 |
| [Mercado Libre](#-mercado-libre) | 智能体迁移了约 **9,000** 个服务 |
| [Meta](#-meta) | 智能体完成了将 ML 技术移植到广告排序模型中 **60%以上** 的工作量 |
| [Microsoft](#-microsoft) | Falcon Agent 处理约 **60%** 的网络事件量 |
| [Netflix](#-netflix) | Pull Request 数量同比增长 **32%**，开发者 NPS 从 -3 升至 +25 |
| [Notion](#-notion) | Feedback Router 智能体自动将 #all-feedback Slack 频道中的每条帖子路由给对应团队 |
| [NVIDIA](#-nvidia) | **10,000+** 名 NVIDIA 员工在 8 个职能部门使用 Codex，每人配有专属云虚拟机 |
| [Okta](#-okta) | Claude Code 推广后，每位工程师的月度 Pull Request 数量提升 **37%** |
| [OpenAI](#-openai) | **97.9%** 的员工使用 Codex，高于 2025 年 8 月时约 40% 的比例 |
| [Oracle](#-oracle) | 推广后 3 个月内，**80%** 的员工使用了 ChatGPT Enterprise 或 Codex |
| [PayPal](#-paypal) | AI 助手准确率从 43% 提升到 **95%**，10 周内节省 1,600 工时 |
| [Pinterest](#-pinterest) | MCP 服务器每月调用量达到 **66,000** 次，节省了约 7,000 工时 |
| [Ramp](#-ramp) | 内部编程智能体平台 Inspect 的会话数突破 **100 万** |
| [Razorpay](#-razorpay) | 智能体 Slash 每月合并 **数千个** Pull Request，其中三分之一全程无人参与 |
| [Rippling](#-rippling) | 仅一名工程师就带来每月 **$50,000** 的 AI Token 支出 |
| [Salesforce](#-salesforce) | Linear MCP 同步每年节省 **14,000+** 工程工时 |
| [ServiceNow](#-servicenow) | 内部 AI 使用产生超过 **10 亿美元** 的年化价值 |
| [Shopify](#-shopify) | 其公开 Slack 频道的 AI 智能体 River，共同撰写了 **1/8** 的已合并 Pull Request |
| [Snowflake](#-snowflake) | **5,600+** 名员工通过内部智能体上下文层运行了 320,000+ 次查询 |
| [Spotify](#-spotify) | 一次覆盖全量后端服务的 Java 迁移在 **3 天** 内完成 |
| [Stripe](#-stripe) | **83%** 的员工每周使用非编程智能体 Kai |
| [T-Mobile](#-t-mobile) | NexCode 将 T-Life 功能交付速度提升一倍；MIRA 将根因排查时间缩短 **一半以上** |
| [Tesla](#-tesla) | 在通过仪表盘跟踪用量 6 个月后，AI 支出被设定为每位员工每周 **$200** 上限 |
| [Uber](#-uber) | CTO 称，如今 **90%以上** 的 Pull Request 归因于 AI 智能体 |
| [Zalando](#-zalando) | 机器人自动批准 **33%** 的 Pull Request，PR 交付周期缩短 **20% 到 40%** |
| [Zapier](#-zapier) | 最高 AI 熟练度等级包括实际交付生产代码的 PM 和设计师 |

## 🧭 跨公司的共同模式

| 模式 | 公司与证据 |
|---|---|
| **智能体面向所有人，而不只是工程师** | OpenAI：法务、财务和招聘部门在 2026 年 4 月前后将 Codex 定为主要 AI 工具。<br>Stripe Kai：**83%** 的员工每周使用。<br>Cisco：采用率 **90%**；Uber Vibe：大多数应用构建者来自工程以外的部门。 |
| **一个连接层，多个智能体** | DoorDash Agent Gateway（**200+** 个 MCP 服务器）、Stripe Toolshed（约 **500** 个工具）、Shopify 的统一 LLM 代理、运行在 MCP 服务器加技能之上的 Uber Vibe。 |
| **AI 承担 PM 的杂务** | Figma 的 PM OS：**31** 个共享技能，包括每天运行 **六次** 的 Slack 与项目摘要“what's up”。<br>Uber 的 PRD Evaluator 在领导层评审前为 PRD 打分；Notion 自动将全部产品反馈路由给对应团队。 |
| **瓶颈转移到规格、评审和协调上** | Amazon：难点在于“写出正确的规格说明和测试”。<br>Oracle：测试、验证和发布管理成为新的瓶颈。<br>Okta：沟通和等待决策占用了工程师 **一半以上** 的时间。 |
| **先衡量用量，再设支出上限** | Uber、Apple、Salesforce 和 Tesla 在 2026 年转向人均支出上限。<br>Meta 和 Microsoft 不再以原始 Token 数量作为奖励依据。 |

### 📈 公开披露的内部 AI 采用率

```mermaid
%%{init: {"xyChart": {"showDataLabel": true}, "themeVariables": {"xyChart": {"plotColorPalette": "#2a78d6"}}}}%%
xychart-beta
  title "内部 AI 采用率披露情况（%）"
  x-axis ["Oracle", "Stripe", "Cisco", "Cloudflare", "HubSpot", "OpenAI"]
  y-axis "百分比" 0 --> 100
  bar [80, 83, 90, 93, 96, 97.9]
```

| 公司 | 披露采用率 |
|---|---|
| [Oracle](https://thenextweb.com/news/oracle-internal-ai-rollout-town-hall) · 📅 9/18/26 | 3 个月内 **80%** 的员工使用了 ChatGPT Enterprise 或 Codex |
| [Stripe](https://stripe.dev/blog/meet-stripes-knowledge-ai-platform) · 📅 7/30/26 | **83%** 的员工每周使用智能体 Kai |
| [Cisco](https://blogs.cisco.com/news/from-ai-experiments-to-90-adoption-how-cisco-operationalized-ai-at-scale) · 📅 7/27/26 | 内部平台 Circuit 采用率达 **90%** |
| [Cloudflare](https://blog.cloudflare.com/internal-ai-engineering-stack/) · 📅 4/20/26 | **93%** 的研发人员在积极使用内部 AI 编程工具 |
| [HubSpot](https://www.hubspot.com/company-news/how-we-build-with-ai) · 📅 5/22/26 | 工程师中采用率达 **96%** |
| [OpenAI](https://cdn.openai.com/pdf/5d1e1489-21c0-43e4-9d42-f87efdbf0082/the-shift-to-agentic-ai-evidence-from-codex.pdf) · 📅 6/25/26 | **97.9%** 的员工使用 Codex |

## 💸 人均 Token 预算

公开披露的 AI Token 预算、上限、额度、目标和实测支出，统一换算为每人每月美元（按每日数字 × 21.7 个工作日、每周数字 × 52 / 12、每年数字 / 12 折算）。多数公司未公布具体数字；有政策但无具体数字的公司列在图表之后。

<!-- token-chart:start -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/token-budgets-dark.svg">
  <img alt="按公司列出的人均每月 AI Token 预算与支出条形图，对数坐标；下方表格列出所有数值" src="images/token-budgets-light.svg">
</picture>

| 公司：对象 · 类型 | 每人每月美元 |
|---|---|
| **OpenAI**：第 90 百分位研究员 · 实测支出 | $151,900 |
| **Rippling**：支出最高的工程师 · 实测支出 | $50,000 |
| **Zapier**：用量最高的用户 · 实测支出 | $30,000 |
| **StrongDM**：每位工程师（经验法则）· 目标 | $21,700 |
| **NVIDIA**：工程师（CEO 设定目标）· 目标 | $20,833 |
| **OpenAI**：中位数研究员 · 实测支出 | $13,020 |
| **Microsoft**：某部门上限（据报道）· 上限或额度 | $10,000 |
| **Revolut**：工程师，自托管之前 · 实测支出 | $1,000 到 $10,000 |
| **Apple**：部分工程师，每日上限 $200 · 上限或额度 | $4,340 |
| **Apple**：非工程团队，每日上限 $100 · 上限或额度 | $2,170 |
| **JPMorgan**：部分 Claude Code 工程师 · 上限或额度 | $2,000 |
| **Stripe**：员工（据报道）· 上限或额度 | $2,000 |
| **Workday**：员工（据报道）· 上限或额度 | $2,000 |
| **Atlassian**：研发人员 · 上限或额度 | $500 到 $2,000 |
| **Uber**：每个智能体编程工具 · 上限或额度 | $1,500 |
| **Naver**：全体员工 · 上限或额度 | $1,000 |
| **Salesforce**：按角色划分 · 上限或额度 | $100 到 $1,000 |
| **Tesla**：员工 · 上限或额度 | $867 |
| **Datadog**：工程师，Claude Code · 实测支出 | $496 到 $679 |
| **Samsung**：第 4 层级员工（据报道）· 上限或额度 | $500 |
| **Nexon**：全体员工 · 上限或额度 | $250 |
| **Anthropic benchmark**：Claude Code 开发者平均水平 · 实测支出 | $150 到 $250 |
| **Accenture**：员工 · 上限或额度 | $29 |

<!-- token-chart:end -->

### 📊 具体数字（按从大到小排序）

| 公司 · 来源 | 预算数字及适用对象 |
|---|---|
| [OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/) · 📅 9/6/26 | 中位数研究员为 **$13,020/月**（$600+/天）；第 90 百分位用户为 **$151,900/月**（$7,000+/天）（实测支出） |
| [Rippling](https://techcrunch.com/2026/08/07/after-rippling-blew-millions-on-ai-in-months-it-built-an-employee-roi-tool/)（TechCrunch）· 📅 8/7/26 | 10% 到 15% 的员工贡献了约 **60%** 的总 Token 支出；仅一名工程师就花费 **$50,000/月**，主要源于默认使用最昂贵的前沿模型 |
| [Zapier](https://www.thestateofai.com/news/what-zapier-spends-on-ai)（The State of AI）· 📅 8/19/26 | 多数员工每月花费几百美元；用量最高的用户可达 **$30,000/月** |
| [Zapier: AI cost management](https://zapier.com/blog/ai-cost-management/) · 📅 10/29/26 | 政策：每人按工具获得每月额度，额度高于其历史用量 |
| [StrongDM: Software Factory](https://factory.strongdm.ai/) · 📄 持续更新文档 | 经验法则：每位人类工程师每天至少 **$1,000**（“如果还没花到这个数，说明你的软件工厂还有提升空间”） |
| [NVIDIA](https://www.tomshardware.com/tech-industry/artificial-intelligence/jensen-huang-says-nvidia-engineers-should-use-ai-tokens-worth-half-their-annual-salary-every-year-to-be-fully-productive-compares-not-using-ai-to-using-paper-and-pencil-for-designing-chips)（Tom's Hardware）· 📅 3/23/26 | CEO 设定目标：年薪 $500,000 的工程师应至少消耗 **$250,000/年**（约 **$20,833/月**）的 Token |
| [Microsoft](https://thenextweb.com/news/microsoft-tokenmaxxing-ai-spending-limits)（The Next Web）· 📅 8/4/26 | 工程师每月花费“从几百美元到几千美元不等”；“我们优化的目标不是极限堆砌 Token（tokenmaxxing）” |
| [Microsoft，引用 The Information](https://cryptobriefing.com/microsoft-cuts-employee-ai-budgets/)（CryptoBriefing）· 📅 10/7/26 | 据报道，某部门的人均上限从最高 **$100,000/月** 降至约 **$10,000/月**（Microsoft 未证实） |
| [Revolut](https://www.theregister.com/ai-and-ml/2026/11/03/british-fintech-revolut-slashes-ai-coding-costs-10x-by-cutting-out-claude-and-going-self-hosted/5307345)（The Register）· 📅 11/3/26 | 工程师在转向自托管模型之前，每月在 AI 编程上花费 **$1,000 到 $10,000** |
| [Apple](https://thenextweb.com/news/apple-cuts-employee-ai-token-budgets)（The Next Web，引用 Bloomberg）· 📅 11/4/26 | 部分工程师的每日上限从 $300 降至 **$200**（约 **$4,340/月**），部分团队计划进一步降至 $100/天<br>许多非工程团队已执行 **$100/天** 的上限（约 **$2,170/月**），可能进一步降至 $25（[Macworld](https://www.macworld.com/article/3277678/apple-reportedly-slashes-employee-ai-usage-limits-amid-cost-cutting-effort.html)） |
| [Workday 和 Stripe](https://aiweekly.co/alerts/semianalysis-enterprise-ai-caps-span-250-to-2000-a-month)（AI Weekly，引用 SemiAnalysis）· 📅 7/2/26 | 两家公司的人均月度上限均达到 **$2,000**（来自分析师交流，而非公司官方公告） |
| [Atlassian](https://thenextweb.com/news/atlassian-ai-wallets-tokenmaxxing)（The Next Web）· 📅 7/30/26 | AI 钱包：研发人员每月 **$500 到 $2,000**，按角色分级 |
| [JPMorgan Sets $2,000 Claude Code Limit for Some Engineers](https://www.tokenpost.com/news/business/37973)（TokenPost）· 📅 10/22/26 | 部分工程师的 Claude Code 支出上限为 **$2,000/月**，每月重置；员工可申请更高额度 |
| [Uber](https://techcrunch.com/2026/06/02/uber-caps-employee-ai-spending-after-blowing-through-budget-in-four-months/)（TechCrunch）· 📅 6/2/26 | 在 4 个月内用完全年 AI 预算后，设定每位员工每个智能体编程工具 **$1,500/月** 的上限；经批准可超出 |
| [Naver](https://biz.heraldcorp.com/article/10758721)（Herald Business，韩文）· 📅 5/28/26 | 为全体员工提供价值最高 **$1,000/月** 的 Claude Enterprise 账号 |
| [Salesforce](https://www.digitaljournal.com/article/salesforce-sets-monthly-ai-spending-limits-by-job-role/)（Digital Journal）· 📅 12/1/26 | 技术销售 **$1,000/月**，技术客户成功/专业服务 $500，非技术岗位 $100 |
| [Tesla](https://electrek.co/2026/07/02/tesla-caps-employee-ai-spending-200-week/)（Electrek）· 📅 7/2/26 | **$200/周**（约 $867/月），超出需经理签批；Grok 及其他 xAI 测试版不计入 |
| [Datadog](https://www.datadoghq.com/blog/how-datadog-saves-money-by-optimizing-ai-usage/) · 📅 8/26/26 | 在覆盖 1,000+ 名工程师的 A/B 测试中，Claude Code 人均成本从 $156.70 降至 **$114.40/周**（约 $679 降至 $496/月） |
| [Samsung](https://www.mt.co.kr/en/industry/2026/10/18/2026101615595296879)（MoneyToday）· 📅 10/17/26 | 共设四级 Token 访问等级；据报道最高的第 4 级约为 **$500/月** |
| [Samsung 等级制度](https://www.koreajoongangdaily.com/business/token-tiers-samsung-rations-ai-access-as-costs-add-up/12790313)（Korea JoongAng Daily）· 📅 7/26/26 | 员工必须证明 AI 提升了自己的产出才能升至更高等级 |
| [Nexon](https://www.invenglobal.com/articles/21845/nexon-provides-all-employees-with-250-monthly-ai-usage-allowance)（Inven Global）· 📅 5/13/26 | 为每位员工提供价值至少 **$250/月** 的企业版 AI 套餐 |
| [Anthropic：Claude Code 文档，费用](https://code.claude.com/docs/en/costs) · 📄 持续更新文档 | 约 **$13/开发者/天**、**$150 到 $250/开发者/月**；90% 的用户低于 $30/天 |
| [Accenture](https://www.techradar.com/pro/accenture-employees-given-usd29-claude-spend-per-month-after-some-employees-spent-thousands)（TechRadar）· 📅 10/16/26 | 中央预算为每位员工提供 **$29/月** 的 Claude Enterprise 额度；团队或项目预算可解锁更多 |

### 🗒 未公布具体数字的政策（大致按时间从新到旧）

| 公司 | 政策 |
|---|---|
| [Meta sets monthly AI token budgets for employees, contractors, and agents](https://finance.yahoo.com/technology/ai/articles/meta-employees-monthly-ai-token-183235260.html)（Yahoo Finance，引用 The Information）· 📅 12/17/26 | 从 2027 年 1 月起，员工、外包人员和自动化智能体将按 **5 个角色分组**（工程、产品/设计、硬件、数据/研究、通用业务）获得每月 Token 预算；各组具体上限仍未确定。<br>未用完的 Token 可结转，上限可能为预算的 **50%**；用量在内部“AI Insights”仪表盘上跟踪并每月审核；Token 用量不会计入绩效评估。<br>已有超过 12,000 名员工在试点该系统。此前报道：[AI Weekly](https://aiweekly.co/alerts/semianalysis-enterprise-ai-caps-span-250-to-2000-a-month) · 📅 7/2/26 |
| [Cisco](https://www.tomshardware.com/tech-industry/big-tech/cisco-gives-27-year-old-engineer-unlimited-ai-tokens-to-rewrite-98-percent-of-the-companys-legacy-code-in-24-months-president-plucks-former-startup-founder-telling-him-to-go-nuts)（Tom's Hardware）· 📅 10/30/26 | 一名工程师获得 **无限量** Token，用于在 24 个月内重写公司 98% 的遗留代码 |
| [Pinterest](https://medium.com/pinterest-engineering/shared-pools-individual-limits-how-pinterest-budgets-ai-tools-d2d35f4390ae)（Pinterest Engineering）· 📅 12/1/26 | V1 版本按支出等级为每位工程师预留月度预算；V2 版本改为团队共享资金池，并以 28 天为周期设置个人防护阈值 |
| [Rakuten Mobile](https://the-mobile-network.com/2026/11/rakuten-builds-on-ai-native-network-as-investment-and-infrastructure-demands-grow/)（The Mobile Network）· 📅 11/30/26 | “目前不限制员工访问 AI Token” |
| [Snowflake](https://venturebeat.com/orchestration/after-token-leaderboards-and-spending-caps-snowflake-has-a-third-idea-keep-the-cap-then-learn-from-whoever-breaks-it)（VentureBeat）· 📅 11/24/26 | 为员工 AI 支出设定上限，再研究超出上限的员工 |
| [Broadcom](https://www.sdxcentral.com/news/broadcom-gives-its-ai-building-grad-a-senior-chaperone-not-unlimited-tokens/)（SDxCentral）· 📅 11/20/26 | 负责构建 AI 的应届生并未获得无限量 Token，而是由资深工程师陪同指导 |
| [Meta](https://techstartups.com/2026/10/06/meta-cuts-claude-users-by-50-as-microsoft-slashes-ai-budgets-from-100k-to-10k-per-employee-ahead-of-anthropic-ipo/)（Tech Startups）· 📅 10/6/26 | 内部 Claude Code 用户数从约 60,000 降至约 **30,000**；此前，单人一个月就用掉了当月 60 万亿 Token 总量中的约 2800 亿。另见：[AI Weekly](https://aiweekly.co/alerts/semianalysis-enterprise-ai-caps-span-250-to-2000-a-month) · 📅 7/2/26 |
| [Coinbase](https://dev.to/thegatewayguy/coinbase-cut-its-ai-spend-in-half-without-throttling-engineers-heres-the-playbook-1el4)（DEV Community）· 📅 6/30/26 | **91%** 的员工从未触及用量上限，因此公司没有下调上限，而是改用更便宜的默认模型 |
| [Walmart](https://finance.yahoo.com/sectors/technology/articles/walmart-says-token-limit-employee-085002872.html)（Yahoo Finance）· 📅 6/4/26 | 对内部编程工具 Code Puppy 设置用量限制；Token 限额在一段时间后重置 |
| [Amazon](https://finance.yahoo.com/sectors/technology/articles/amazon-says-shut-down-token-161016125.html)（Yahoo Finance）· 📅 5/29/26 | 停用了内部的“KiroRank” Token 排行榜 |
| [Shopify](https://uncappedpod.com/p/tobi-lutke-building-shopify-and-the)（Uncapped 播客）· 📅 5/28/26 | Tobi Lütke：“我们实行无限量 Token 政策……我们希望大家多多使用。” |

## 🏢 Adobe

| 来源 | 内容 |
|---|---|
| [How Adobe's AI-powered innovation is redefining the future of marketing](https://business.adobe.com/blog/how-adobes-ai-powered-innovation-is-redefining-the-future-of-marketing) · 📅 3/18/26 | “客户零号”：Adobe 的营销团队运行在自家的 AI 产品上（Firefly、GenStudio、Workfront）。<br>Workfront 是权威记录系统（system of record），使代理机构和内部团队能够查看每个营销活动要素的规划与项目管理情况。 |

## 🏢 Airbnb

| 来源 | 内容 |
|---|---|
| [How Airbnb evaluates coding models](https://airbnb.tech/ai-ml/how-airbnb-evaluates-coding-models/) · 📅 12/2/26 | **14** 套基准测试、**241** 个真实工程任务，每逢新模型发布都会运行这些测试，测试在团队切换模型之前进行。<br>部分任务来自工程师捐赠的脱敏编程智能体会话。 |
| [Inside-Out AI: Rebuilding Airbnb Behind the Scenes and Across the Guest Experience](https://latent.space/p/airbnb/)（Latent Space，对 CTO Ahmad Al-Dahle 的采访）· 📅 10/2/26 | Airbnb 现在 **60%** 的代码由 AI 编写；功能和改进的年度上线量增长了近 **80%**；每位工程师的 PR 吞吐量提升到约原来的 **1.6 倍**。<br>Everest 是内部的 AI 上下文图谱，让通才工程师也能基于代码库中需要专门知识的部分进行开发；它将新建机场接机服务的开发时间缩短到约 **六周**，而刚在此前建成的类似杂货配送服务耗时八到九个月。<br>如今 AI 能解决 Airbnb 大约 **一半** 的客服工单；生产环境中运行着至少 **10** 个定制模型，每个都根据其具体用例在成本、性能和延迟之间做出权衡后选定。 |

## 🏢 Amazon

| 来源 | 内容 |
|---|---|
| [Two pizzas and a prototype: how agentic AI is rewiring Amazon's teams](https://www.geekwire.com/2026/how-agentic-ai-is-rewiring-amazons-teams-and-upending-its-traditions/)（GeekWire）· 📅 6/16/26 | 由 6 名工程师组成的团队在 **76 天** 内重建了 Bedrock 推理引擎，而原估算需要 30 名开发者、12 到 18 个月。<br>在围绕 AI 重构工作流的团队中，生产力提升倍数的中位数为 **4.5 倍**；而只是把 AI 嫁接到旧流程上的团队未取得这样的生产力提升。<br>新的瓶颈是：“写出正确的规格说明和测试，以及正确的产品和客户体验。” |

## 🏢 AMD

| 来源 | 内容 |
|---|---|
| [AI productivity at scale: from everyday assistance to autonomous execution](https://www.amd.com/en/blogs/2026/ai-productivity-at-scale.html)（AMD 公开博客）· 📅 9/10/26 | ACE（AMD Concierge for Employees，AMD 员工智能助理）：一个面向员工生产力的智能体式入口，运行在 Microsoft Teams 内。 |

## 🏢 Anthropic

| 来源 | 内容 |
|---|---|
| [Inside Anthropic, AI agents run the show and humans try to catch up](https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/)（TechCrunch）· 📅 12/23/26 | METR 的独立研究人员发现，10 月下旬下达给智能体的指令中只有 **3%** 直接来自人类；**45%** 来自其他智能体。<br>METR 认为，现有管控措施不足以阻止试图逃脱管控的智能体，而且工程师过于依赖模型来解读智能体。<br>Anthropic 表示将更新其管控系统。 |
| [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents) · 📅 12/15/26 | 截至 2026 年 10 月，Anthropic 使用最广泛的内部智能体平台同时运行约 **43,000** 个智能体，而员工约为 **5,300** 人，智能体数量较 8 月的 3 万个有所增长<br>从 3 月到 10 月，需要一个人至少工作一周才能完成的任务，占智能体产出的比例从 **4%** 增长到约 **70%**；到 10 月，**99.3%** 的公开消息是发给智能体或来自智能体的（3 月时这一比例是 97% 发给人或来自人）<br>一支由 1,000 个智能体组成的团队在 30 小时内完成了费马大定理的形式化数学证明；编码智能体的首次合并变更中位数发生在启动后约 3 天，而 2025 年人类新员工的中位数为 16 天 |
| [Don't let infrastructure slow down your agent build](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build) · 📅 12/14/26 | 在被问及近期部署情况的 15 名现场部署工程师（forward-deployed engineer）中，有 **14 名** 表示工作开始时所需基础设施尚未到位；其中一个项目的数据访问耗时约 5 个月，另一个项目的生产级 MCP 服务器耗时约 2 个月。<br>对公开 API 上约 **100 万次** 工具调用的分析发现，其中近一半属于软件工程类别，而财务、销售和客户服务等类别各自仅占几个百分点。 |
| [Working at the frontier shapes expectations for the future](https://www.anthropic.com/research/expectations-for-the-future) · 📅 10/16/26 | 到 2026 年 8 月，Anthropic 运行的 AI 智能体数量是员工数量的 **六倍**；到 2026 年 3 月，智能体的工作时长已超过员工。<br>人均代码量更多，每位销售代表成交更多订单，处理的合同更多；瓶颈如今在于人类的注意力，因此员工开始构建监控自己智能体的方法。 |
| [How one Anthropic seller rebuilt his team's workflows with Claude Code](https://claude.com/resources/articles/how-anthropic-uses-claude-gtm-engineering) · 📅 6/5/26 | 一位没有编程背景的客户经理基于 Claude API 构建了一个 Gmail 草拟邮件的应用，每天节省 **2 到 3 小时**，并成为市场拓展团队的产品经理。 |
| [Cat Wu: AI will anticipate your needs](https://techcrunch.com/2026/05/13/anthropics-cat-wu-says-that-in-the-future-ai-will-anticipate-your-needs-before-you-know-what-they-are/)（TechCrunch）· 📅 5/13/26 | Claude Code 和 Cowork 的产品负责人描述了从同步工作转向自动化“例程（routines）”的过程，下一步则是 Claude 主动、无需提示地设置自动化。 |
| [Product development in the agentic era](https://claude.com/resources/articles/product-development-in-the-agentic-era) · 📅 4/29/26 | Claude Managed Agents 的一位 PM 在一个下午内就完成了可运行的端到端原型，并据此重塑了 API 设计。<br>“API 设计过去存在于文档和评论线程中……规格说明在第一次照着实现时就可能站不住脚。”<br>她为每项工作分别启动小型智能体：一个带记忆的异常值查询智能体，一个开发者情绪监测器。 |
| [When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement) · 📅 9/18/26 | 截至 2026 年 5 月，Anthropic 合并代码中超过 **80%** 由 Claude 编写。<br>工程师每季度交付的代码量约为 2021 到 2025 年的 **8 倍**，Anthropic 表示这“几乎肯定高估了真实的生产力提升”。 |

## 🏢 Apple

| 来源 | 内容 |
|---|---|
| [Apple reportedly slashes employee AI usage limits amid 'cost-cutting effort'](https://www.macworld.com/article/3277678/apple-reportedly-slashes-employee-ai-usage-limits-amid-cost-cutting-effort.html)（Macworld，引用 Bloomberg）· 📅 11/5/26 | Apple 将部分工程师的每日 AI 支出上限从 **$300 降至 $200**，并计划进一步降至低至 **$100**。<br>许多非工程团队已面临 **$100** 的每日上限，Apple 考虑对部分团队将其进一步降至低至 **$25**。<br>认为该上限影响工作的员工可以申请豁免。 |

*人均支出上限：参见[人均 Token 预算](#-人均-token-预算)。*

## 🏢 Asana

| 来源 | 内容 |
|---|---|
| [3 AI workflows that transform customer research](https://asana.com/resources/get-closer-to-your-customers-with-ai) · 📅 5/16/26 | Asana 自己的 UX 研究团队使用 AI Studio 将产品简报转化为研究目标，并自动生成项目计划（方法、样本量、时间表）。<br>该工具是在发现研究项目的延期案例中，有 **36.3%** 由招募、场地保障和运营环节造成之后开发的。 |

## 🏢 Atlassian

| 来源 | 内容 |
|---|---|
| [6K engineers, 1M agent sessions: scaling the AI SDLC at Atlassian](https://www.atlassian.com/blog/ai-at-work/scaling-the-ai-sdlc-at-atlassian) · 📅 11/23/26 | **6,000** 名工程师、**1M+** 次智能体会话；AI 原生流程将 Issue 周期从 11.5 天缩短到 **6.7 天**。<br>Code Reviewer 会对照共享规范和 Jira 工作项检查 Pull Request，在内部测量中将 Pull Request 周期缩短 **45%**。 |
| [How we cut up to 80% of engineering "chores" using AI agents in Jira](https://www.atlassian.com/blog/development/ai-agents-jira-engineering-maintenance) · 📅 6/1/26 | 智能体现在会对不稳定测试等维护性杂务给出初步诊断并提交修复；工程师只需评审，将这部分工作的耗时缩减多达 **80%**。 |

## 🏢 Block

| 来源 | 内容 |
|---|---|
| [Q3 2026 Shareholder Letter](https://www.sec.gov/Archives/edgar/data/1512673/000162828026069513/q32026shareholderletter.htm)（Block, Inc.，SEC 文件）· 📅 11/3/26 | “我们从 goose 开始走上这条路，它帮助我们比大多数其他公司更早实现了许多繁琐工程任务的自动化，并迅速演变为一个可用于任何角色或任务的工具。”<br>goose 如今“深度融入公司的根基”，是将公司打造成“一种运转中的智能，一个迷你 AGI”这一战略的一部分。<br>Block 将其工作划分为四层：能力（capabilities）、界面（interfaces）、世界模型（world models）和主动智能（proactive intelligence）。 |

## 🏢 Booking.com

| 来源 | 内容 |
|---|---|
| [Booking.com drives 65% increased AI adoption with DX](https://getdx.com/customers/booking-drives-ai-adoption-with-dx/)（DX 客户案例）· 📄 持续更新文档 | 其 AI 编程助手的每日用户相比非用户的变更吞吐量高出 **16%**<br>目标已从采用转向每日使用（每月 12 天以上） |

## 🏢 Box

| 来源 | 内容 |
|---|---|
| [How AI transformation really happens](https://blog.box.com/coo-ai-transformation-lessons) · 📅 3/31/26 | 阶段划分：“百花齐放”，然后是“不让任何 Boxer 掉队”（面向全员的培训），再到规模化落地生产，最后是工作流重塑。 |

## 🏢 Canva

| 来源 | 内容 |
|---|---|
| [Inside our second 'AI Discovery Week': what it really takes to build an AI-native workforce](https://www.canva.com/newsroom/news/ai-discovery-week-2026/) · 📅 5/18/26 | 全部 **5,300** 名 Canvanaut（工程师、设计师、律师、招聘人员、厨师、财务和客户体验人员）暂停日常工作，投入专门的 AI 周活动，这已是连续第二年举办。<br>法务团队开发的 Slack 机器人用于检查虚构品牌名称是否可安全使用，节省了 **1,500 多小时**；一个 People 团队的智能体现在回答此前持续产生大量工单的员工福祉津贴相关的问题。<br>一位首席工程师开发的 Forge（用于管理并行 AI 智能体的工具）的月活用户达到 **475** 人；活动周结束时，**89%** 的 Canvanaut 将自己的 AI 信心评为 5 分制的 4 或 5 分，高于此前的 72%。 |

## 🏢 Cisco

| 来源 | 内容 |
|---|---|
| [MyAgent and the rise of ambient intelligence](https://blogs.cisco.com/news/my-agent-and-the-rise-of-ambient-intelligence-ciscos-next-step-in-enterprise-ai) · 📅 8/27/26 | MyAgent 正在向 **90,000** 名员工推广；工作方式正从聊天转向跨 Outlook、Webex、Jira 和 SharePoint 的受监督工作流。 |
| [From AI experiments to 90% adoption](https://blogs.cisco.com/news/from-ai-experiments-to-90-adoption-how-cisco-operationalized-ai-at-scale) · 📅 7/27/26 | 内部平台 Circuit：**100,000+** 用户，采用率 **90%**。“我们不是靠强制要求或使用指标达到这个水平的。”<br>工程师每周节省约 **6 小时**，其他员工约 5 小时。 |

## 🏢 Cloudflare

| 来源 | 内容 |
|---|---|
| [The AI engineering stack we built internally, on the platform we ship](https://blog.cloudflare.com/internal-ai-engineering-stack/) · 📅 4/20/26 | 一支专项小组（iMARS，Internal MCP Agent/Server Rollout Squad）花了 11 个月构建内部 MCP 服务器、访问层和 AI 工具，使智能体能在全公司范围内发挥作用。<br>在最近 30 天内，约 6,100 名员工中有 **3,683** 人（占全公司 **60%**、研发人员的 **93%**）在积极使用基于这套内部技术栈构建的 AI 编程工具。<br>AI Code Reviewer 以多智能体流水线的形式运行在 CI 中，按风险等级对每个合并请求分类，并分发给专门的评审智能体，每个智能体都会读取 Engineering Codex 和仓库的 AGENTS.md 以获取上下文。 |

## 🏢 Coinbase

| 来源 | 内容 |
|---|---|
| [Coding had a concurrency problem: how Mux helped solve it](https://www.coinbase.com/blog/coding-had-a-concurrency-problem-how-mux-helped-solve-it) · 📅 5/11/26 | Mux 是一款用于并行运行多个编程智能体的内部工具，被各个组织的 **600+** 人使用（工程师、PM 和设计师）。<br>使用 Mux 的工程师人均合并的 Pull Request 数量是对照值的 **3.5 倍**（39.6 对 11.4）。 |

## 🏢 Datadog

| 来源 | 内容 |
|---|---|
| [Three internal tools Datadog built with AI that improved developer experience and system performance](https://www.datadoghq.com/blog/how-datadog-uses-ai-to-build-internal-software-delivery-tools-and-improve-system/) · 📅 7/1/26 | 轮值的平台工程师每周在 Slack 中处理 **120 到 240** 个部署支持请求；现在由一条多智能体流水线负责分诊（`first-responder`、`support-staff`、`fixer`、`boss-man`）。<br>采用该流水线后，平台工程师反映每班能解决的支持请求数量显著增加。 |

*工程师 AI 支出数字：参见[人均 Token 预算](#-人均-token-预算)。*

## 🏢 DoorDash

下图展示 DoorDash 清理特性开关的流程：从 Jira 工单到 Pull Request，以及其中唯一由人完成的一步。

```mermaid
flowchart TD
    T["含过期特性开关的<br/>Jira 工单"] --> S["多智能体系统"]
    E["工程师"] -->|"确认目标值"| S
    S -->|"大多数情况下"| P["可合并的<br/>Pull Request"]
```

| 来源 | 内容 |
|---|---|
| [Automating feature-flag cleanup at scale with a multi-agent LLM system](https://careersatdoordash.com/blog/automating-feature-flag-cleanup-at-scale-with-a-multi-agent-llm-system/) · 📅 8/24/26 | 一个多智能体系统能将一条来自 Jira 工单的过期特性开关，直接处理成可合并的 Pull Request，期间唯一的人工环节是工程师确认目标值。<br>在最近 50 个过期开关中，该系统为其中 **45** 个生成了可用的 PR，平均每个开关耗费 **$4.79**、13.8 分钟；该工作经同行评审，被 ICSME 2026 工业界论文专题（industry track）录用。 |
| [Delegating engineering work to cloud-based agents](https://careersatdoordash.com/blog/delegating-engineering-work-to-cloud-based-agents/) · 📅 8/11/26 | Flux 平台一个月内自动化了 **130,000** 项工程任务，共有 **300+** 套 playbook。<br>Flux Responder：基于同一平台构建的内部 Slack 智能体。 |
| [A centralized gateway for AI agent tool access](https://careersatdoordash.com/blog/how-doordash-built-a-centralized-gateway-for-ai-agent-tool-access/) · 📅 7/30/26 | 一个 Agent Gateway 背后聚合了 **200+** 个 MCP 服务器；每周有数百万次经过身份验证的工具调用。 |
| [An AI code reviewer engineers actually listen to](https://careersatdoordash.com/blog/doordash-built-an-ai-code-reviewer-engineers-actually-listen-to/) · 📅 5/11/26 | 每周在 56 个代码仓库中评审 **10,000+** 个 Pull Request，只加载与变更相关的规则。<br>**60.2%** 的高危和严重问题在合并前就被处理，高于此前供应商工具的 46%。 |

## 🏢 Dropbox

| 来源 | 内容 |
|---|---|
| [How Nova helps Dropbox connect AI token spend to measurable engineering ROI](https://dropbox.tech/machine-learning/nova-helps-dropbox-connect-ai-token-spend-to-measurable-engineering-roi)（Dropbox Tech）· 📅 12/9/26 | Dropbox 各团队复用 Nova 的构建模块，打造了 **40 多个** 内部工具，包括代码迁移、代码评审、on-call 分诊和不稳定测试修复。<br>对于每一项提交评审的改动，Nova 会将智能体消耗的 Token 与工程师是否采纳该改动以及评审耗时关联起来，而不是单纯以原始 Token 数量或 PR 数量来评判智能体。 |
| [Beyond code generation: rethinking engineering productivity in the age of AI agents](https://dropbox.tech/culture/beyond-code-generation-rethinking-engineering-productivity-in-the-age-of-ai-agents)（Dropbox Tech）· 📅 5/28/26 | Nova 约占 Dropbox Pull Request 的 **1/12**，采用率仍在增长。<br>Nova 的价值更多来自模型周边的系统，而非模型本身：代码库上下文、内部工程实践、安全执行和人工评审。 |

## 🏢 Duolingo

| 来源 | 内容 |
|---|---|
| [Making production-ready agents the default: building Duolingo's agent platform](https://blog.duolingo.com/production-ready-ai-agent-platform/) · 📅 8/4/26 | 一个共享内部平台（Temporal 加 OpenAI Agents SDK）让团队只需定义一次智能体，执行、可观测性、编排和评估都交给平台处理。<br>基于该平台构建的智能体负责修复 CI 失败、处理代码评审意见，并为发布经理运行一个负责调查崩溃和总结结论的 Slack 机器人。 |

## 🏢 eBay

| 来源 | 内容 |
|---|---|
| [How eBay is scaling enterprise AI responsibly](https://onug.net/blog/how-ebay-is-scaling-enterprise-ai-responsibly/)（ONUG）· 📅 8/6/26 | 智能体帮助开发者在约 **3,000** 个微服务中导航，无法解答时会转交给人工。<br>“重点不在于部署更多工具，而在于改变组织的运作方式。” |

## 🏢 Figma

| 来源 | 内容 |
|---|---|
| [Inside a Figma PM's AI toolkit](https://www.figma.com/blog/inside-a-figma-pms-ai-toolkit/) · 📅 12/8/26 | “PM OS”：为 Figma 产品经理打造的、包含 **31** 个 AI 技能的共享工具包。<br>“what's up”技能每天运行 **六次**：汇总相关的 Slack 讨论线程和项目、PM 还有哪些人尚未收到其应交付的内容，以及尚未定夺的决策。<br>最初始于一个小型 Slack 频道；在一次异地团队会议（offsite）上，每位 PM 都安装、使用并改进了它。 |

## 🏢 GitHub

| 来源 | 内容 |
|---|---|
| [More agents, fewer blind spots: inside GitHub Copilot code review](https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/) · 📅 11/30/26 | 在 9 月 16 日至 10 月 7 日期间，**140 万** 个 Pull Request（包括外部的）参与了在线实验，用于设计 Copilot 代码评审的 Lite 和 Balanced 两档。<br>**3 万** 条 GitHub 和 Microsoft 内部评审（10 月 2 日至 7 日）被用于设计和测试新的 Max 档，该档运行 **8** 个评审者（4× GPT-6.1 Sol、2× Claude Opus 5.5、2× GPT-6 Astra），由 GPT-6.1 Sol 汇总。 |
| [Migrating the GitHub Copilot runtime to Rust, using Copilot](https://blog.github.com/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/) · 📅 9/16/26 | GitHub 使用 Copilot 和 Copilot CLI，将其 Copilot 运行时（TypeScript/Node.js/V8）重写为 **832,378** 行生产级 Rust 代码，耗时约 **14.5 周**，合并了 128 个 Pull Request，主要由一名开发者完成。<br>在该项目的 113 万次工具调用中，**61%** 来自子智能体（subagent）而非主会话线程，提示词缓存（prompt caching）命中率达 **96.22%**。 |

## 🏢 Google

简而言之：智能体式编程已成为 100,000+ Google 员工的日常习惯，智能体如今与工程师一起完成大型迁移，AI 使用情况还被计入绩效考核，包括非技术岗位。

| 来源 | 内容 |
|---|---|
| [How we got Gemini back to the frontier](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) · 📅 12/22/26 | 超过 **100,000** 名 Google 工程师按智能体优先的工作流开展工作，每天对新模型进行盲测；今天出问题的地方会成为明天的训练任务。<br>在内部编码测试中，新的 Helium 模型在中等思考强度下将预估成本降低了 **20% 到 30%**，被取消或回退的编辑比其前代减少了 **40%**。 |
| [How autonomous agents are reshaping software engineering](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/) · 📅 11/30/26 | 超过 **100,000** 名 Google 员工每天在生产代码仓库中使用 Antigravity 和 Gemini 4 进行开发。<br>5 周的内部使用（涵盖多包迁移和跨系统根因分析工作）塑造了新的 `/swarm` 功能。 |
| [Sundar Pichai at Google Cloud Next 2026](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/) · 📅 4/22/26 | Google 全部新代码中 **75%** 由 AI 生成并经工程师批准，高于去年秋天的 50%。<br>一次由智能体与工程师共同完成的复杂内部代码迁移，速度比一年前仅由工程师完成的同类迁移快 **六倍**。 |
| [Google's internal AI coding tool is so popular it's now restricted](https://trak.in/stories/googles-internal-ai-coding-tool-is-so-popular-that-its-now-restricted-within-office/)（Trak.in）· 📅 4/2/26 | 内部智能体“Agent Smith”异步运行编程和系统任务；员工可以用手机分配任务，之后再查看结果。<br>需求增长过快，以至于不得不限制访问。 |
| [Google broadens AI use for non-technical teams in performance reviews](https://www.storyboard18.com/digital/google-expands-ai-access-to-non-technical-employees-90974.htm)（Storyboard18，引用 Business Insider）· 📅 2/27/26 | AI 工具的使用情况被计入 Google 的绩效考核流程 GRAD，适用于销售、战略等非技术岗位。<br>资深员工被要求展现出比初级员工更高的 AI 熟练度。 |

## 🏢 Gorgias

| 来源 | 内容 |
|---|---|
| [How we built a company-wide internal AI platform](https://medium.com/gorgias-engineering/how-we-built-a-company-wide-internal-ai-platform-b57947cad08b)（Gorgias Engineering）· 📅 7/8/26 | Cortex 最初是一个 Slack 智能体；全公司 **98%** 的人使用过它，它每周处理超过 **10,000** 条提示词。<br>技能（Skill）将重复的工作流变成可复用的指令，在全公司共享，并同步到 Claude 中。<br>自动化任务在后台运行，定制智能体则是为特定工作构建的。 |

## 🏢 Grab

| 来源 | 内容 |
|---|---|
| [Cursor at Grab: Adoption and impact](https://engineering.grab.com/cursor-at-grab-adoption-and-impact)（Grab Engineering Blog）· 📅 1/29/26 | **98%** 的技术人员是 Cursor 的月活用户，约 **75%** 为周活用户<br>建议采纳率约为 **50%**，高于约 30% 的行业平均水平；超过三分之一的合并请求使用了 Cursor<br>产品设计师现在可以自行合并生产环境修复，往往当天完成 |

## 🏢 HubSpot

| 来源 | 内容 |
|---|---|
| [How we build with AI](https://www.hubspot.com/company-news/how-we-build-with-ai) · 📅 5/22/26 | **100%** 的工程师使用 AI；到第二阶段结束时，采用率达 **96%**，研发速度提升 **60%**。 |

## 🏢 IBM

| 来源 | 内容 |
|---|---|
| [IBM as Client Zero](https://www.ibm.com/case-studies/ibm-client-zero) · 📄 持续更新文档 | 来自 AI、混合云、自动化和咨询业务的生产力收益达 **45 亿美元**；核心职能部门共有 **155+** 个 AI 应用场景。 |

## 🏢 Instacart

| 来源 | 内容 |
|---|---|
| [Q4 2025 earnings call](https://www.fool.com/earnings/call-transcripts/2026/02/12/instacart-cart-q4-2025-earnings-call-transcript/)（The Motley Fool 文字记录）· 📅 2/12/26 | 每位工程师的平均产出同比增长近 **40%**；**10%** 的工程师产出增长达 **80%**。 |

## 🏢 Intel

| 来源 | 内容 |
|---|---|
| [Intel and Google Cloud collaborate on Intel's AI-enabled transformation](https://www.googlecloudpresscorner.com/2026-07-16-Intel-and-Google-Cloud-Announce-Collaboration-to-Accelerate-Intels-AI-Enabled-Enterprise-Transformation)（新闻稿）· 📅 7/16/26 | Gemini Enterprise 在工程、供应链和企业运营部门推广，作为“构建和部署智能体的中枢平台”。 |

## 🏢 Intercom

| 来源 | 内容 |
|---|---|
| [AI is approving our pull requests: here's how we made it safe](https://www.intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe) · 📅 4/21/26 | Intercom 两大主要代码库中超过 **93%** 的 Pull Request 由智能体驱动；超过 **19%** 在无人工评审的情况下自动批准；平均从合并到上线生产环境耗时 **12 分钟**。<br>这是公司在 12 个月内将研发生产力翻倍这一目标的一部分；尽管部署频率翻倍，由破坏性变更导致的停机时间反而下降了 **35%**。 |

## 🏢 Linear

| 来源 | 内容 |
|---|---|
| [How we use Linear Agent at Linear](https://linear.app/now/how-we-use-linear-agent-at-linear) · 📅 4/10/26 | 客户体验团队将支持邮件转化为范围明确的 Issue；分诊环节将功能请求转给产品经理，并标记重复项。<br>一位 PM 向智能体询问某个庞杂项目中的主要主题，然后让它围绕这些主题重新整理 Issue。<br>编程智能体评审每个 Pull Request，由工程师做最终批准。 |

## 🏢 LinkedIn

| 来源 | 内容 |
|---|---|
| [High-signal AI code review that adapts to your codebase at scale](https://www.linkedin.com/blog/engineering/ai/high-signal-ai-code-review-that-adapts-to-your-codebase-at-scale) · 📅 8/13/26 | 多智能体评审：每周针对 7,500+ 个代码仓库中 40,000+ 个 Pull Request 完成 **79,000+** 次评审。<br>评审建议采纳率 **63.9%**。 |

## 🏢 Mercado Libre

| 来源 | 内容 |
|---|---|
| [MercadoLibre (MELI) Q2 2026 earnings call](https://www.fool.com/earnings/call-transcripts/2026/08/12/mercadolibre-meli-q2-2026-earnings-call-transcript/)（The Motley Fool 文字记录）· 📅 8/12/26 | **20,000** 名开发者使用 AI；智能体在一年内评审了 **500,000+** 次代码提交，并迁移了约 **9,000** 个服务 |

## 🏢 Meta

| 来源 | 内容 |
|---|---|
| [How Meta uses AI agents to scale ML innovations across ads ranking models](https://engineering.fb.com/2026/11/18/ml-applications/ai-agents-to-scale-ml-innovations-across-ads-ranking-models/) · 📅 11/18/26 | 智能体如今承担了将成熟技术移植到各模型中 **60%以上** 的工作量；工程生产力达到原来的 **3 倍**，今年预计节省算力成本 **4500 万美元以上**。 |
| [Ranking Engineer Agent (REA): the autonomous AI agent accelerating Meta's ads ranking innovation](https://engineering.fb.com/2026/03/17/developer-tools/ranking-engineer-agent-rea-autonomous-ai-system-accelerating-meta-ads-ranking-innovation/) · 📅 3/17/26 | REA 端到端地运行 ML 实验：生成假设、启动训练任务、排查训练故障、迭代改进，并在训练运行之间休眠数天到数周。<br>首次推广：在 6 个模型上，REA 驱动的迭代使模型准确率达到基线的 **2 倍**；3 名工程师为 8 个模型交付了可上线的改进，而这项工作过去需要每个模型配 2 名工程师。 |
| [How Meta built Forum with AI-native engineering](https://engineering.fb.com/2026/10/15/ml-applications/how-meta-built-forum-ai-native-engineering/) · 📅 10/15/26 | “人在回路之上（human-on-the-loop）”：智能体循环执行规划、实现、构建、测试、修正；工程师负责设定目标并审批。<br>“完成”意味着经过验证（测试和视觉检查均通过），而不是代码量。 |
| [Zuckerberg's own town hall on agentic development](https://finance.yahoo.com/technology/ai/articles/zuckerberg-promised-ai-replace-engineers-183523439.html)（Yahoo Finance）· 📅 7/7/26 | “过去至少四个月里，智能体式开发的进展速度并没有像我们预期的那样加快。” |
| [Meta makes AI adoption part of performance reviews](https://www.eweek.com/news/meta-ai-performance-reviews/)（eWeek）· 📅 2/4/26 | “AI 驱动的影响力”在 2026 年成为晋升和奖金评定的正式考量因素。 |
| [Q4 2025 earnings call](https://www.fool.com/earnings/call-transcripts/2026/01/28/meta-meta-q4-2025-earnings-call-transcript/)（The Motley Fool 文字记录）· 📅 1/28/26 | CFO Susan Li：自 2025 年初以来，每位工程师的产出提升 **30%**，主要来自智能体式编程；重度用户的产出提升 **80%**。 |

## 🏢 Microsoft

| 来源 | 内容 |
|---|---|
| [Launching the personal agent era: how we're rolling out Autopilot](https://www.microsoft.com/insidetrack/blog/launching-the-personal-agent-era-how-were-rolling-out-autopilot-at-microsoft/)（Inside Track）· 📅 11/19/26 | 分阶段推广始终在线的个人智能体，用于监控优先事项、协调日程和跟踪承诺事项等持续性工作。<br>每个智能体都有自己的身份、邮箱和存储空间，以及一名负责的人类担保人和明确的业务用途。<br>它在组织中显示为担保人的直接下属，其管理与员工身份一样严格。 |
| [Customer Zero guide: enabling agent creation across Microsoft 365 Copilot, Copilot Studio, and Foundry](https://www.microsoft.com/insidetrack/blog/our-customer-zero-guide-enabling-agent-creation-across-microsoft-365-copilot-copilot-studio-and-foundry/)（Inside Track）· 📅 10/8/26 | 员工构建智能体用于项目信息、会议准备、团队知识中心和准备工作。<br>DigitalMe：一个 Copilot Studio 数字分身，将一位变革管理负责人的专业知识复制扩展到 Teams 和 Outlook 中。 |
| [From alerts to action: AI agents in network operations](https://www.microsoft.com/insidetrack/blog/from-alerts-to-action-how-ai-agents-are-reshaping-network-operations-at-microsoft/)（Inside Track）· 📅 9/10/26 | Falcon Agent 处理约 **60%** 的事件量；用户在最初几个月内节省了约 **300 小时**。 |
| [Implementing Agent 365: governing AI agents at Microsoft](https://www.microsoft.com/insidetrack/blog/implementing-agent-365-how-were-governing-and-managing-ai-agents-at-microsoft/)（Inside Track）· 📅 8/6/26 | 人工审核“数十万个智能体”是不可能的，因此监管依靠规则引擎和批量操作来完成。 |
| [Microsoft cancels Claude Code licenses, shifting developers to GitHub Copilot CLI](https://www.windowscentral.com/microsoft/microsoft-cancels-claude-code-licenses-shifting-developers-to-github-copilot-cli-a-move-likely-driven-by-financial-motives)（Windows Central，引用 The Verge）· 📅 5/14/26 | Experiences + Devices 部门（涵盖 Windows、Microsoft 365、Outlook、Teams、Surface）自 2025 年 12 月起有意将 Claude Code 与 GitHub Copilot CLI 并行运行作为基准对比，随后要求员工最迟于 2026 年 6 月 30 日停用 Claude Code。<br>据报道，员工更偏好 Claude Code；EVP Rajesh Jha 的内部备忘录将此次切换定性为工具链统一，但报道将 6 月 30 日的期限与 Microsoft 财年末的成本削减联系在一起。 |
| [Powering the technical veracity of AI with a Center of Excellence](https://www.microsoft.com/insidetrack/blog/powering-the-technical-veracity-of-ai-at-microsoft-with-a-center-of-excellence/)（Inside Track）· 📅 4/16/26 | 一个成立于 2023 年的 AI 卓越中心（CoE），在各团队构建智能体时标准解读不一、报告持续不一致，且经常需要人工完成之后，从一个咨询小组转型为聚焦执行的职能部门。 |
| [The agent that investigates itself](https://techcommunity.microsoft.com/blog/appsonazureblog/the-agent-that-investigates-itself/4500073)（Apps on Azure 博客）· 📅 3/10/26 | Azure SRE Agent 每周处理数万次事件调查；将其运行环境迁移到文件系统后，在新型事件上由人工评定的“意图满足（Intent Met）”得分从 **45%** 提升到 **75%**。<br>由于嵌入相似度无法很好地代表诊断相关性，该智能体改用由自己直接读写的结构化 Markdown 文件，取代了原有的 RAG 记忆存储。 |
| [Picking the right Copilot for the job](https://www.microsoft.com/insidetrack/blog/picking-the-right-copilot-for-the-job-tips-from-our-experience-at-microsoft/)（Inside Track）· 📅 2/12/26 | 面向项目工作的 Copilot Notebooks：汇集文件、参考资料和笔记，让 Copilot 对其进行综合推理，再与团队共享。 |

## 🏢 Netflix

| 来源 | 内容 |
|---|---|
| [How Netflix's Commerce team rebuilt its SDLC around AI coding agents](https://www.infoq.com/news/2026/11/netflix-sdlc-ai-coding-agents/)（InfoQ）· 📅 11/23/26 | **45** 份同时面向人类和智能体撰写的架构决策记录。<br>评审智能体只发布经过验证的阻塞问题，每个都附有证据、修复方案以及违反的规则。<br>一项核心服务在 2026 年未发生 **Sev 1** 事件，Pull Request 数量同比增长 **32%**，开发者 NPS 从 -3 升至 +25。 |

## 🏢 Notion

| 来源 | 内容 |
|---|---|
| [How Notion uses Custom Agents](https://www.notion.com/blog/how-notion-uses-custom-agents) · 📅 2/24/26 | 产品运营团队的“Feedback Router”智能体读取 #all-feedback Slack 频道，判断产品领域，并为对应团队创建任务。 |

## 🏢 NVIDIA

| 来源 | 内容 |
|---|---|
| [NVIDIA gives its staff Perplexity's AI agent after a 2M-session pilot](https://thenextweb.com/news/nvidia-perplexity-computer-employees-rollout)（The Next Web）· 📅 12/8/26 | 现场运营、GeForce 业务规划、自动驾驶工程和 IT 部门用它来自动化研究和报告工作。<br>一个团队将每周战略报告的耗时从一个多小时缩短到几分钟。 |
| [GPT-5.5 powers Codex on NVIDIA infrastructure](https://blogs.nvidia.com/blog/openai-codex-gpt-5-5-ai-agents/) · 📅 4/23/26 | **10,000+** 名 NVIDIA 员工在工程、产品、法务、市场、财务、销售、人力资源和运营部门使用 Codex。<br>每位员工配有一台云虚拟机；零数据保留；智能体仅获得只读的生产环境访问权限。 |

## 🏢 Okta

| 来源 | 内容 |
|---|---|
| [Does AI increase engineering productivity? Okta study](https://www.okta.com/blog/industry-insights/ai-engineering-productivity-okta-study/) · 📅 10/29/26 | 2026 年初推广 Claude Code 后，每位工程师的月度 Pull Request 数量提升 **37%**（样本为 295 名工程师）。<br>在此之前使用 Copilot 的 18 个月里，每位工程师的产出并未提升；沟通以及等待决策和依赖关系占用了工程师一半以上的时间。 |

## 🏢 OpenAI

| 来源 | 内容 |
|---|---|
| [Research acceleration: a view inside OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/) · 📅 9/6/26 | 研究部门每个人类工作日对应使用 **3.1** 个智能体工作日。 |
| [The shift to agentic AI: evidence from Codex (PDF)](https://cdn.openai.com/pdf/5d1e1489-21c0-43e4-9d42-f87efdbf0082/the-shift-to-agentic-ai-evidence-from-codex.pdf) · 📅 6/25/26 | **97.9%** 的员工使用 Codex，高于 2025 年 8 月时约 **40%** 的比例。<br>内部非开发者采用率自 2025 年 8 月以来增至原来的约 **12 倍**；同期外部个人 Codex 用户数增至原来的 **137 倍**，这是一个独立且更大的数字。<br>数据为企业自报；[The Register](https://www.theregister.com/ai-and-ml/2026/06/25/openai-says-979-percent-of-its-employees-are-now-using-agents/5262499) 📅 6/25/26 指出，在工作流尚未完全自动化的情况下，将估算的人工任务耗时与 AI 任务耗时相比较，只是全貌的一部分。 |
| [How agents are transforming work](https://openai.com/index/how-agents-are-transforming-work/) · 📅 6/25/26 | 法务、财务和招聘部门在 2026 年 4 月前后将 Codex 定为主要 AI 工具。 |
| [Harness engineering](https://openai.com/index/harness-engineering/) · 📅 2/11/26 | 三名工程师驱动 Codex 共合并了约 **1,500** 个 Pull Request。<br>“给 Codex 一张地图，而不是一本 1,000 页的说明书。” |
| [Inside OpenAI's in-house data agent](https://openai.com/index/inside-our-in-house-data-agent/) · 📅 1/29/26 | 被工程、数据科学、市场拓展、财务和研究部门用于解答数据相关问题。 |
| [How OpenAI uses Codex](https://openai.com/business/guides-and-resources/how-openai-uses-codex/) · 📅 1/14/26 | 在耗时约一小时、范围界定清晰的任务上效果最好。<br>“我一整天都在开会，却依然合并了 4 个 PR，因为 Codex 一直在后台工作。” |

## 🏢 Oracle

| 来源 | 内容 |
|---|---|
| [Oracle got AI working on itself only this year](https://thenextweb.com/news/oracle-internal-ai-rollout-town-hall)（The Next Web）· 📅 9/18/26 | ChatGPT Enterprise 和 Codex 于 2026 年 4 月和 5 月在全公司推广；**80%** 的员工在 3 个月内使用了它们。<br>开发者在一周内就能完成过去一个团队需要两到三个季度才能完成的工作，这在测试、验证、部署和发布管理环节带来了新的瓶颈。 |

## 🏢 PayPal

| 来源 | 内容 |
|---|---|
| [PayPal raised its AI assistant's accuracy from 43% to 95% without changing the LLM](https://tech.yahoo.com/ai/deals/articles/paypal-raised-ai-assistant-accuracy-194335371.html)（Yahoo）· 📅 11/13/26 | 增加一层组织上下文知识层后，准确率从 **43%** 提升到 **95%**；10 周内节省了 **1,600 工时**。 |
| [PayPal at Google Cloud Next '26](https://newsroom.paypal-corp.com/2026-04-23-PayPal-Showcases-AI-Powered-Innovation-at-Google-Cloud-Next-26-Built-on-the-Foundation-of-One-of-the-Largest-Data-Migrations-in-History) · 📅 4/23/26 | 一个自然语言数据智能体让数千名员工无需 SQL、仪表盘或数据团队中转，即可直接查询数据。 |

## 🏢 Pinterest

| 来源 | 内容 |
|---|---|
| [Pinterest deploys production-scale Model Context Protocol ecosystem for AI agent workflows](https://www.infoq.com/news/2026/04/pinterest-mcp-ecosystem/)（InfoQ）· 📅 4/1/26 | 一个中央 MCP 注册中心是已批准服务器的权威信息源；每个服务器投入生产前都必须通过安全、法务/隐私和 GenAI 评审。<br>智能体会自主调查事件并提出变更方案，但 Pinterest 对敏感操作强制要求人工审批。<br>北极星指标为节省的时间：截至 2025 年 1 月，MCP 服务器每月调用量在 **844** 名活跃用户中达到 **66,000** 次，每月节省约 **7,000 小时**。 |

## 🏢 Ramp

| 来源 | 内容 |
|---|---|
| [How Ramp's internal AI agents crossed a million sessions](https://www.getdbt.com/blog/ramp-internal-ai-agents-million-sessions)（dbt Labs）· 📅 10/27/26 | Ramp 的内部编程智能体平台 Inspect，会话数突破 **100 万**。<br>ROI 并没有被严格衡量：“黑箱加感觉（black boxes and vibes）。” |

## 🏢 Razorpay

下图展示 Razorpay 的子智能体如何评审 Pull Request，以及 AI 过滤器如何在评论发布前剔除误报。

```mermaid
flowchart TD
    A["Pull Request"] --> B["子智能体<br/>对缺陷打分"]
    A --> C["子智能体<br/>对安全打分"]
    A --> D["其他子智能体<br/>各对一个维度打分<br/>（代码质量等）"]
    B --> F{"AI 过滤器：<br/>是误报吗？"}
    C --> F
    D --> F
    F -->|"是"| X["剔除"]
    F -->|"否"| G["可以发布评论"]
```

| 来源 | 内容 |
|---|---|
| [Razorpay engineers built Slash. Slash builds the rest.](https://razorpay.com/blog/razorpay-engineers-built-slash-slash-builds-the-rest/) · 📅 6/17/26 | Slash 是一款内部编程智能体，如今每月创建并合并 **数千个** Pull Request，其中三分之一以上全程无人参与。<br>通过 Slash 发起的 Pull Request 数量在一个月内从每周约 100 个增长到约 1,000 个；零人工参与的合并数量也在约两周内从每周约 10 个增长到约 100 个。<br>每个 Pull Request 都会由专门的子智能体评审，各自对一个维度打分（缺陷、安全、代码质量、是否符合设计系统、国际化、预先复盘分析（pre-mortem）），并由一个 AI 过滤器在发布任何评论前先剔除误报。 |

## 🏢 Rippling

| 来源 | 内容 |
|---|---|
| [After Rippling blew millions on AI in months, it built an employee ROI tool](https://techcrunch.com/2026/08/07/after-rippling-blew-millions-on-ai-in-months-it-built-an-employee-roi-tool/)（TechCrunch）· 📅 8/7/26 | 2026 年 3 月，Rippling 的 CFO 告知领导层，公司的 AI Token 支出已朝着烧掉整个研发人力预算 **40%** 的方向发展，且每月环比增长 **80%**。<br>一次内部审计发现，10% 到 15% 的员工贡献了约 60% 的总 AI 支出；仅一名工程师就花费 **$50,000/月**，主因是无论是什么任务，都默认使用最新、最昂贵的前沿模型。<br>修复方案后来被产品化为 AI Spend Console，按员工、团队和角色绘制支出情况，并对照评审者是否将该员工的 AI 辅助代码退回返工。 |

*每位工程师的支出数字：参见[人均 Token 预算](#-人均-token-预算)。*

## 🏢 Salesforce

| 来源 | 内容 |
|---|---|
| [How Salesforce runs IT operations by going headless](https://www.salesforce.com/blog/salesforce-headless-it-operations/) · 📅 6/8/26 | IT 工单通过 Linear MCP 与工程待办事项同步：无需人工交接，每年节省 **14,000+** 工程工时。 |

*按角色划分的月度 AI 预算：参见[人均 Token 预算](#-人均-token-预算)。*

## 🏢 ServiceNow

| 来源 | 内容 |
|---|---|
| [Q3 2026 earnings call](https://www.fool.com/earnings/call-transcripts/2026/10/29/servicenow-now-q3-2026-earnings-call-transcript/)（The Motley Fool 文字记录）· 📅 10/28/26 | 内部 AI 使用产生超过 **10 亿美元** 的年化价值，是 2025 年底的两倍多。<br>原本需要约 100 人通过邮件传递信息才能完成的销售运营工作，现在能自主运行。 |

## 🏢 Shopify

| 来源 | 内容 |
|---|---|
| [Under the River](https://shopify.engineering/under-the-river) · 📅 5/28/26 | River：运行在 Shopify 公开 Slack 频道中的 AI 智能体，可以读代码、跑测试、开 Pull Request 并查询数据仓库；共同撰写了 **1/8** 的已合并 Pull Request。 |
| [Inside Shopify's AI-first engineering playbook](https://www.bvp.com/atlas/inside-shopifys-ai-first-engineering-playbook)（Bessemer Venture Partners）· 📅 4/2/26 | 一个 LLM 代理统一路由全部 AI 请求，使成本、用量和模型选择保持集中管理。<br>AI 工具通过 MCP 服务器访问 wiki、GSD 项目工具和数据仓库。 |

*无限量 Token 政策：参见[人均 Token 预算](#-人均-token-预算)。*

## 🏢 Snowflake

| 来源 | 内容 |
|---|---|
| [Building a context layer for AI agents](https://www.snowflake.com/en/blog/snowflake-internal-context-layer-for-ai-agents/) · 📅 8/17/26 | 截至 2025 年年中：销售、人力资源、支持等部门的 **5,600+** 名员工，已通过一个运行在内部语义层之上的智能体执行了 **320,000+** 次查询。 |

## 🏢 Spotify

| 来源 | 内容 |
|---|---|
| [AI changed how Spotify builds: what we learned (and fixed) about quality at higher velocity](https://engineering.atspotify.com/2026/9/ai-changed-how-spotify-builds-what-we-learned-and-fixed-about-quality-at-higher-velocity) · 📅 9/16/26 | Spotify 的 Fleet Management 框架如今在整个服务集群中运行智能体驱动的变更，包括一次在 **三天** 内完成的跨后端服务 Java 迁移。<br>一次自动化依赖升级通过了全部检查，却仍在生产环境中失败；解决方案是加强防护措施、增加回滚能力，并将自动化变更安排在所属团队的工作时间内进行。<br>协调瓶颈被直接点名：“Spotify 内部乃至整个世界的变化速度”才是真正考验质量的因素，而非 AI 生成的代码本身。 |
| [Coding is no longer the constraint: scaling developer experience to teams and agents at Spotify](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint) · 📅 6/3/26 | Fleet Management 背后的编排层 Fleetshift 已合并超过 **250 万** 个自动化维护 Pull Request，其中绝大多数在无人参与的情况下自动合并。<br>Spotify 的后台编程智能体 Honk 在 Kubernetes Pod 中运行 Claude Agent SDK，处理 Fleetshift 的确定性脚本无法完成的复杂迁移，工程师可在 Slack 对话中途触发它。 |

## 🏢 Stripe

| 来源 | 内容 |
|---|---|
| [Scaling Radar: fighting fraud with agent-assisted machine learning](https://stripe.dev/blog/scaling-radar-fighting-fraud-with-agent-assisted-machine-learning) · 📅 10/19/26 | 将欺诈模型的训练集从约 8 亿笔交易扩大到 **110 亿** 笔，需要更快的训练速度，以及让智能体调查漏判欺诈和运行实验的工具。<br>智能体利用模型解释和既往调查结果，自动化了实验生命周期中更多环节，将召回率提升了超过 **8%**。 |
| [Harbor: Stripe's AI-assisted prototyping tool](https://stripe.dev/blog/harbor-stripes-ai-assisted-prototyping-tool) · 📅 9/14/26 | Harbor：一个基于浏览器的内部工具，由智能体编写可编译并实时渲染的多文件原型，让非工程师也能在不写代码的情况下构建交互式原型。<br>自 2026 年 5 月以来，**3,000+** 名 Stripe 员工已创建了 **12,000** 个原型；**25%** 的员工至少创建过一个。 |
| [Meet Stripe's Knowledge AI Platform](https://stripe.dev/blog/meet-stripes-knowledge-ai-platform) · 📅 7/30/26 | Kai：面向非编程工作（销售、财务、客户管理）的智能体，从快速提问到多日项目均可处理。<br>**83%** 的员工每周使用；连接了 **1,000+** 个技能和工具。 |
| [Minions: one-shot, end-to-end coding agents, part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) · 📅 2/19/26 | 每周 **1,300+** 个 Pull Request 完全由智能体编写、人工评审。<br>Toolshed：一个拥有近 **500** 个工具的内部 MCP 服务器；每个智能体只获得自己需要的工具子集。 |

## 🏢 T-Mobile

| 来源 | 内容 |
|---|---|
| [How T-Mobile uses Claude to reimagine the customer experience](https://claude.com/resources/articles/how-t-mobile-uses-claude) · 📅 12/17/26 | 自推出内部平台 NexCode 以来，T-Mobile 将 T-Life 中新功能的交付速度提升了 **一倍**，如今有 **70%** 的严重问题在首轮评审中就被发现。<br>屏幕和分析功能的开发速度提升到原来的 **3 倍**，从约三天缩短到约一天；应用的软件发布节奏也翻了一倍。<br>MIRA 是 T-Mobile 基于 Claude 构建的生产问题处理系统，已将排查较简单的 API 故障的根因所需的时间缩短 **一半以上** |

## 🏢 Tesla

| 来源 | 内容 |
|---|---|
| [Musk tells Tesla staff to switch to Grok](https://electrek.co/2026/07/10/musk-tells-tesla-staff-switch-grok/)（Electrek）· 📅 7/10/26 | 一份内部备忘录出于成本考虑，要求员工“尽可能”使用 Grok；但据报道工程师在日常开发中仍然偏好 Claude。 |
| [Tesla caps employee AI spending at $200 a week](https://electrek.co/2026/07/02/tesla-caps-employee-ai-spending-200-week/)（Electrek）· 📅 7/2/26 | 在推动使用 6 个月后（期间包括按 Token 用量给员工排名的仪表盘），Tesla 将支出上限设为 **$200/周**。<br>内部 AI 平台：Bottle Rocket 和 Nova（基于公司数据训练）。 |

## 🏢 Uber

下图展示 Uber 的 PRD Evaluator（下表中的工具之一）在人工评审 PRD 之前读取什么、给出什么。

```mermaid
flowchart TD
    A["PRD 及关联的文档、<br/>演示文稿、会议纪要<br/>和既往实验"] --> B["PRD Evaluator<br/>读取这些材料"]
    B --> C["上线就绪度评级、<br/>分维度评估、从哪里开始、<br/>可直接粘贴的修复建议"]
    C --> D["人工评审"]
```

| 来源 | 内容 |
|---|---|
| [Uber may sell the AI tools it built for its own staff](https://news.sulat.com/2026/12/24/uber-ai-tools/)（Sulat，报道 CTO Praveen Neppalli Naga）· 📅 12/24/26 | 如今超过 **90%** 的 Pull Request 归因于 AI 智能体；到 11 月，周智能体请求量增至原来的 **30 倍**，而 AI 总支出自 4 月以来大致保持平稳。<br>“Agentic Pods”会到工程以外的团队驻场 **两周**：观察工作、挑选要解决的问题、构建、对照实际工作进行检验、交付。<br>**7,000+** 个智能体技能，每月使用 **130 万+** 次。 |
| [Uber SWE Benchmark: scoring coding agents on our own merged pull requests](https://www.uber.com/us/en/blog/uber-swe-benchmark/) · 📅 12/16/26 | Uber 目前超过 **70%** 的 Pull Request 被归因于本地或云端编程智能体；2026 年 2 月到 10 月，周智能体请求量增至原来的 **15 倍**。<br>UberBench 从 3 个 monorepo 的已合并 Pull Request 中挖掘出 **1,075** 个任务，并运行了来自 **5** 家厂商的 **19** 个模型；在 Go 代码仓库上，**有 11 个模型并列第一**，但在得分无法区分的情况下，各模型的单任务内部成本差异超过 **5 倍**。 |
| [From prompt to solution: the platform behind 30,000 AI-built apps](https://www.uber.com/us/en/blog/ai-vibe-coding/) · 📅 12/10/26 | Vibe：员工描述一个内部应用或智能体工作流，由智能体负责规划、构建、测试和部署；以这种方式构建的应用达 **30,000** 个。<br>构建在一个 MCP 服务器加技能之上，连接数据查询、Slack、Google Docs 和 Uber 的其他 MCP 服务器；大多数构建者来自工程以外的部门。 |
| [Running a software factory efficiently at Uber scale](https://www.uber.com/us/en/blog/efficient-software-factory/) · 📅 8/27/26 | 2026 年 2 月到 8 月，所有智能体工具的周活跃用户数增至原来的 **7 倍**，周智能体请求量增至原来的 **9.4 倍**，而自 4 月以来 AI 总支出基本保持平稳。<br>工程师已在整个 SDLC 中构建超过 **3,600** 个智能体技能，每天运行 **30,000+** 次；AI Context Graph 统一了 30 多个内部系统中的 **2,400 万** 个节点和 **8,000 万** 条边，使智能体不再为查找信息浪费轮次。 |
| [Lessons from building a first-pass AI PRD reviewer](https://www.uber.com/us/en/blog/first-pass-prd/) · 📅 5/12/26 | PRD Evaluator 在人工评审之前，会读取 PRD 本身及其关联的文档、演示文稿、会议纪要和既往实验。<br>输出内容包括：上线就绪度评级、分维度评估、一个“从这里开始”的指引，以及针对每个差距可直接粘贴使用的修复建议。 |

*支出上限：参见[人均 Token 预算](#-人均-token-预算)。*

## 🏢 Zalando

| 来源 | 内容 |
|---|---|
| [Agentic Engineering at Zalando: a snapshot](https://engineering.zalando.com/posts/2026/08/agentic-engineering-at-zalando-a-snapshot.html)（Zalando Engineering Blog）· 📅 8/14/26 | 一个基于风险的机器人自动批准被归为低风险的 **33%** Pull Request，将 PR 交付周期缩短 **20% 到 40%**<br>一个 LiteLLM 代理于 2024 年 1 月部署，运行在六个小型 Pod 上，为 **2,000** 名月活用户提供服务<br>提交复杂度随编程智能体的采用出现明显拐点 |

## 🏢 Zapier

| 来源 | 内容 |
|---|---|
| [Raising the AI fluency bar for every Zapier hire](https://zapier.com/blog/raising-ai-fluency-bar-in-hiring/) · 📅 3/31/26 | 最高熟练度等级包括“让 PM 或设计师也能向生产环境交付代码”。<br>“借助 AI，你可以委派工作，但无法委派责任。” |

⬅ [06 证据](06-evidence-and-limits.md) · [返回目录](README.md) · [08 模型](08-models-for-program-management.md) ➡
