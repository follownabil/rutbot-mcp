---
name: rutbot-seo-fix
description: Fix the SEO and AI-search (GEO) findings from the site's Rutbot audit in this codebase, then have Rutbot verify them on the live site. Use when the user asks what is hurting their SEO, asks to fix SEO issues, meta tags, broken links, redirects, schema, sitemap, robots.txt or AI crawler access, or mentions Rutbot.
---

# Fix SEO with Rutbot

Rutbot audits the live site; you change the code; Rutbot checks the result.

## Steps

1. Call `get_site` to see which site this connection is for and its latest audit. If there is no audit, ask the owner to run it at https://rutbot.app/dashboard?s=health.
2. Call `list_issues` and pick one finding type, most important first.
3. Call `get_fix` with that type. It returns what is wrong, the steps, a suggested value when Rutbot wrote one, and every affected page with evidence.
4. Find where those pages are produced in this codebase and make the change. Keep it to what the finding needs.
5. After the change is deployed, call `report_fix` with a one-sentence summary and the URLs, then `recheck_page` with the same URLs.
6. Tell the user which findings are gone and which remain.

## Rules

- Change only what the finding is about; do not rewrite unrelated content.
- Use Rutbot's suggested titles and descriptions as a starting point and keep them accurate to the page.
- Call `recheck_page` only after the change is live: it reads the public pages and uses the owner's audit allowance.
