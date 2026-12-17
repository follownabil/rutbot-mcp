---
name: get-started
description: Use Rutbot to find and fix what keeps a website or store out of Google and AI answers. Use when the user asks about their site's SEO problems, their audit, keywords, how often AI assistants name them, their products or their Rutbot balance, or mentions Rutbot.
---

# Work with Rutbot

Rutbot audits the live website, researches keywords, measures AI visibility and writes fixes. Paid steps come from the user's pay-as-you-go balance; say the cost before running one.

## Steps

1. Call `list_projects` to see the user's websites, and use the one they mean.
2. For problems: call `list_site_audits`, then `get_audit_issues` for the latest audit, most important first. If there is no audit, offer `run_site_audit` and follow it with `get_audit_status`.
3. For a connected store: `list_products` shows the weakest products and `list_fixes` the fixes waiting. `write_fix` writes one without changing the site.
4. Publish with `publish_fix` and undo with `undo_change`. Call each first without `confirm` to show the before and after, and with `confirm: true` only after the user says yes.
5. For AI visibility: `get_ai_visibility_results` for what was measured, `run_ai_visibility_check` to measure now.
6. `whoami` shows the balance.

## Rules

- Never publish or undo without the user's yes to the exact change shown.
- State the cost before any paid tool.
- Report findings with their evidence (the page, the field and its value); do not add findings Rutbot did not report.
