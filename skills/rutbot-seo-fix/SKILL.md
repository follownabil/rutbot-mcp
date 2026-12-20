---
name: rutbot-seo-fix
description: Fix the SEO findings from the website's Rutbot audit in this codebase, then have Rutbot check them on the live website. Use when the user asks what is hurting their SEO, asks to fix SEO issues, meta tags, broken links, redirects, schema, sitemap, robots.txt or AI crawler access, or mentions Rutbot.
---

# Fix SEO with Rutbot

Rutbot audits the live website; you change the code; Rutbot checks the result.

## Steps

1. Call `list_projects` and use the website this codebase builds. Ask if more than one could match.
2. Call `get_audit_issues` for its latest audit (`list_site_audits` shows them). If there is none, offer `run_site_audit` and follow it with `get_audit_status`.
3. Pick one issue type, most important first, and call `get_audit_issues` again with that `issueType`. It returns how to fix it and every affected page with its evidence.
4. Find where those pages are produced in this codebase and make the change. Keep it to what the finding needs.
5. Once the change is live, call `recheck_page` with the URLs you fixed, up to 10 at a time.
6. Add one line on what you changed to the project's research log with `update_project_context`, so the owner sees it in Rutbot.
7. Tell the user which findings are gone and which remain.

## Rules

- Change only what the finding is about; do not rewrite unrelated content.
- Call `recheck_page` only after the change is deployed: it reads the public pages.
- Some tools are paid from the user's balance. Say the cost before running one.
- `publish_fix` and `undo_change` change a connected store or WordPress website. Show the change first, and pass `confirm: true` only after the user says yes.
