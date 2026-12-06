# Rutbot MCP server - SEO audit and GEO (AI SEO) for Claude, Cursor and Cline

[![mcptry](https://mcptry.com/badge/app.rutbot/rutbot)](https://mcptry.com/servers/app.rutbot/rutbot) [![Glama score](https://glama.ai/mcp/connectors/app.rutbot/rutbot/badges/score.svg)](https://glama.ai/mcp/connectors/app.rutbot/rutbot)

[Rutbot](https://rutbot.app/en) audits websites and online stores for **technical SEO** and **GEO (generative engine optimization)**: what stops your pages from ranking in Google and from being read, cited and recommended in AI search (ChatGPT, Google AI Overviews, Gemini, Perplexity and Claude).

This MCP server lets your AI agent (Claude, Cursor, Cline, VS Code, Windsurf and any MCP client) read your site's latest Rutbot audit, fix each finding in your code, and have Rutbot recheck the live pages.

**Server URL:** `https://rutbot.app/mcp` (remote, Streamable HTTP, OAuth 2.1). Nothing to install or run locally.

Also listed in the [official MCP Registry](https://registry.modelcontextprotocol.io) as `app.rutbot/rutbot` and in Claude's connector directory.

## What it finds

- **SEO issues ranked by impact:** missing or duplicate title tags and meta descriptions, broken links, redirect chains and loops, canonical and noindex problems, missing image alt text, thin pages, sitemap.xml and robots.txt errors, structured data (schema markup) warnings and page speed.
- **AI search readiness (GEO):** whether AI crawlers such as GPTBot, ClaudeBot and PerplexityBot can reach your pages, llms.txt, and content AI engines can read without JavaScript.
- **Evidence for every finding** that you can check yourself: the page, the field and its value, the measured number.
- **A ready fix** for each issue, with suggested titles and meta descriptions when Rutbot wrote them.

Works with any site: custom code, Next.js and React apps, sites built with Lovable, Bolt or Replit, WordPress, WooCommerce, Shopify, Salla and Zid.

## Tools

| Tool | What it does |
| --- | --- |
| `get_site` | The connected site, what it is built on, its plan and a summary of the latest audit. Read-only. |
| `list_issues` | Open findings, most important first, grouped by kind, with pages affected. Read-only. |
| `get_fix` | Everything needed to fix one kind of finding: the steps, a suggested value and every affected page with evidence. Read-only. |
| `report_fix` | Records what was changed for a finding, so the site owner sees it in Rutbot. |
| `recheck_page` | Rutbot reads the live pages again and says which findings are gone and which remain. |

Rutbot never edits your code: your agent makes the change, Rutbot verifies it.

## Connect

**Claude** (claude.ai, Desktop, Code): add a custom connector with the URL `https://rutbot.app/mcp`, or in Claude Code:

```bash
claude mcp add --transport http rutbot https://rutbot.app/mcp
```

**Cursor:** install the Rutbot plugin from the Cursor Marketplace, or add to `.cursor/mcp.json`:

```json
{ "mcpServers": { "rutbot": { "url": "https://rutbot.app/mcp" } } }
```

**Cline, VS Code, Windsurf and other clients:** add a remote (Streamable HTTP) server with the URL `https://rutbot.app/mcp`. See [llms-install.md](llms-install.md).

On first use your client opens Rutbot's sign-in: create a free account at [rutbot.app](https://rutbot.app/en), pick the site and approve. Each connection is tied to the one site you approve and can be disconnected at any time from Rutbot.

## Try it

- "What are the biggest SEO problems on my site right now?"
- "Fix the missing meta descriptions Rutbot found and tell Rutbot what you changed."
- "I deployed the fix. Ask Rutbot to recheck those pages and tell me what is still open."

## Plans

A free Rutbot account with a site audit is enough to connect. The free plan shows the first finding; paid plans show every finding. See [rutbot.app/en/pricing](https://rutbot.app/en/pricing).

## Links

- Documentation: [rutbot.app/en/mcp-server](https://rutbot.app/en/mcp-server)
- Privacy: [rutbot.app/en/privacy](https://rutbot.app/en/privacy)
- Support: support@rutbot.app

---

## رتبوت - فحص SEO والظهور في محركات الذكاء الاصطناعي

رتبوت يفحص المواقع والمتاجر الإلكترونية في **السيو التقني** و**الظهور في إجابات الذكاء الاصطناعي (GEO)**: ما الذي يمنع صفحاتك من الظهور في جوجل، ومن أن تقرأها وتذكرها وتنصح بها ChatGPT و Gemini و Perplexity و Claude وملخصات جوجل بالذكاء الاصطناعي.

بهذا الخادم يقرأ وكيلك (Claude أو Cursor أو Cline أو غيرها) آخر فحص لموقعك من رتبوت، ويصلح كل مشكلة في كود الموقع، ثم يعيد رتبوت فحص الصفحات بعد النشر ليؤكد ما تم إصلاحه.

- **رابط الخادم:** `https://rutbot.app/mcp`
- **ما يكشفه:** العناوين والأوصاف الناقصة أو المكررة، الروابط المعطلة، التحويلات، مشاكل canonical و noindex، نص الصور البديل، خريطة الموقع و robots.txt، البيانات المنظمة (schema)، السرعة، ووصول زواحف الذكاء الاصطناعي و llms.txt.
- **الدليل:** كل مشكلة معها الصفحة والقيمة التي يمكنك التحقق منها بنفسك.
- **الإصلاح:** خطوات جاهزة لكل مشكلة، والوكيل هو الذي يعدل الكود، ورتبوت يتحقق.

ابدأ بحساب مجاني على [rutbot.app](https://rutbot.app/en).
