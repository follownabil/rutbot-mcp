# Rutbot MCP server - SEO tools for ChatGPT, Claude, Cursor and any MCP client

[![mcptry](https://mcptry.com/badge/app.rutbot/rutbot)](https://mcptry.com/servers/app.rutbot/rutbot) [![Glama score](https://glama.ai/mcp/connectors/app.rutbot/rutbot/badges/score.svg)](https://glama.ai/mcp/connectors/app.rutbot/rutbot)

[Rutbot](https://rutbot.app/en) gives your AI agent your website's real SEO data. It can audit your pages, research keywords, follow your rankings, check whether ChatGPT and Gemini name you, read your Search Console, and fix what it finds. More than 100 tools, from one address.

**Server URL:** `https://my.rutbot.app/mcp` (remote, Streamable HTTP, OAuth 2.1). Nothing to install or run locally.

The old address, `https://rutbot.app/mcp`, still works for agents connected before, with fewer tools and only the audits made in the old dashboard. Add the new one to get everything.

## Connect

**ChatGPT:** open [Rutbot in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b183c72de9c81918b2a85d1f81f1b1a) and choose Connect.

**Claude** (web and Desktop): open [Rutbot in Claude](https://claude.ai/directory/rutbot-seo) and add it. That listing still runs on the earlier server, so for every tool go to Settings, then Connectors, then Add custom connector, and paste `https://my.rutbot.app/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http rutbot https://my.rutbot.app/mcp
```

**Cursor:** add this to `.cursor/mcp.json`:

```json
{ "mcpServers": { "rutbot": { "url": "https://my.rutbot.app/mcp" } } }
```

**Codex, Antigravity, Lovable, Bolt, Cline, VS Code and other clients:** add a remote (Streamable HTTP) server with the same URL. See [llms-install.md](llms-install.md).

On first use your client opens Rutbot's sign-in. Create a free account at [my.rutbot.app](https://my.rutbot.app), pick the workspace and approve. The agent reaches only that workspace's websites, and you can disconnect it in Settings.

## Tools

A selection by job. Your client lists them all once connected.

| Job | Tools |
| --- | --- |
| Site audit | `run_site_audit`, `get_audit_issues`, `get_audit_pages`, `recheck_page` |
| Fixes on a connected store or WordPress website | `list_fixes`, `write_fix`, `publish_fix`, `undo_change` |
| Keywords and competitors | `research_keywords`, `get_keyword_metrics`, `get_serp_results`, `get_ranked_keywords`, `get_domain_overview` |
| Rank tracking | `create_rank_tracker`, `get_rank_tracker`, `get_rank_history` |
| Local SEO | `search_local_businesses`, `get_local_rank_grid` |
| AI visibility | `explore_prompt`, `run_ai_visibility_check`, `get_ai_visibility_results`, `get_ai_visibility_sources` |
| Search Console and Analytics | `get_search_console_performance`, `inspect_urls`, `get_analytics_organic_overview` |
| Reports and project notes | `save_report`, `list_reports`, `update_project_context` |

`publish_fix` and `undo_change` change your live website, so they show the change first and run only with `confirm: true`. On a website built in code, your agent edits the code and `recheck_page` reads the live page again.

## Skills

The [skills](skills) folder has ready workflows for agents that support skills: `rutbot-seo-fix` fixes audit findings in your code, and others cover the SEO audit, keyword research and clustering, competitors, local SEO, link prospecting and AI visibility. Most are adapted from [OpenSEO](https://github.com/every-app/open-seo) (MIT, see [the licence](skills/LICENSE-openseo.txt)).

## Try it

- "Audit my website and tell me what to fix first."
- "Fix the missing meta descriptions Rutbot found. When it's deployed, recheck those pages."
- "Which of my pages are close to page one in Google?"
- "Does ChatGPT name my store when people ask about leather bags in Riyadh?"

## What it costs

Connecting is free and every account gets every tool. You start with a $0.50 balance and top up from $10. Reading saved results and Search Console data is free. Tools that buy data, such as keyword research and AI answers, take 2x what the data provider charges. See [rutbot.app/en/pricing](https://rutbot.app/en/pricing).

## Links

- Documentation: [rutbot.app/en/mcp-server](https://rutbot.app/en/mcp-server)
- Privacy: [rutbot.app/en/privacy](https://rutbot.app/en/privacy)
- Support: support@rutbot.app

---

## رتبوت - أدوات السيو لوكيلك الذكي

رتبوت يعطي وكيلك (ChatGPT أو Claude أو Cursor أو غيرها) بيانات السيو الحقيقية لموقعك: يفحص الصفحات، ويبحث عن الكلمات المفتاحية، ويتابع ترتيبك، ويعرف هل يذكرك ChatGPT وGemini، ويقرأ Search Console، ويصلح المشاكل. أكثر من 100 أداة من عنوان واحد.

- **رابط الخادم:** `https://my.rutbot.app/mcp`
- **الربط:** أضف العنوان في أداتك، وسجل الدخول بحسابك في رتبوت، واختر مساحة العمل. يصل الوكيل إلى مواقعها وحدها.
- **الإصلاح:** إذا ربطت موقعك عبر سلة أو WordPress ينشر رتبوت الإصلاح بعد موافقتك، ويمكنك التراجع عنه. وفي المواقع المبنية بالكود يعدل الوكيل الكود ثم يعيد رتبوت فحص الصفحة.
- **التكلفة:** الربط مجاني وكل الأدوات مفتوحة. يبدأ حسابك برصيد 0.50 دولار، والشحن من 10 دولارات.

العنوان القديم `https://rutbot.app/mcp` ما زال يعمل لمن ربط وكيله من قبل، لكن بأدوات أقل.

ابدأ بحساب مجاني على [رتبوت AI](https://rutbot.app/en).
