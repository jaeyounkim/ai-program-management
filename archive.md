# 🗄️ Archive: sources that stopped loading

Rows move here from the pages when their source link no longer loads: at once for a confirmed 404/410, a missing domain or a removed video, and after failing on two separate days for other errors (checked in a real browser first). **Unreachable since** is the first daily check that found the link dead. **Last live copy** is the newest Internet Archive snapshot, when one exists, so the content can still be read.

| Entry | Status |
|---|---|
| **From [09 💰 Token saving: spend tokens only where they change the outcome](09-token-saving.md)**<br>[StackToHeap: Prompt Caching, Part 5: DeepSeek and its Harness](https://stacktoheap.com/blog/2026/12/14/prompt-caching-part-5/) · 📅 12/14/26<br>DeepSeek's context caching is on for every request by default, free to write; a cache hit on deepseek-flash costs about **2%** of a fresh token (**$0.006** vs **$0.30** per million at peak hours).<br>A 20-minute pause between requests did not lose the cache (a lower bound: entries last "a few hours to a few days", no TTL to set). | ❌ Unreachable since 12/26/26 (HTTP 404 (gone))<br>Last live copy: none found<br>Archived 12/26/26 |
| **From [02 🛠 Practitioner workflows](02-practitioner-workflows.md)**<br>**Ticket triage** · [AI-assisted Jira ticket triage and routing](https://devopsaitoolkit.com/blog/ai-assisted-jira-ticket-triage-and-routing-automation/) (DevOps AI Toolkit) · 📅 6/18/26<br>A **240-ticket** untriaged queue went from a **half a day** of reading to a **15-minute** task<br>**Stack:** Claude (Messages API, structured output) + a Jira REST poller<br>Suggestions land only as comments/labels above a confidence threshold; the bot never reassigns or closes, every move is human-approved | ❌ Unreachable since 12/19/26 (ERR_ADDRESS_UNREACHABLE (confirmed dead: curl times out and a real signed-out browser also cannot reach it, 12/24/26))<br>Last live copy: none found<br>Archived 12/24/26 |

[Back to index](README.md)
