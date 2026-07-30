---
name: seo-client-report
description: Build and publish a monthly SEO client report — organic traffic, keyword rankings, backlinks, Search Console and GA4 metrics, with month-over-month deltas — as a branded, live, view-tracked page. Use when the user says "SEO report", "SEO client report", "monthly SEO report", "rankings report", "report for my SEO client", or is an agency/freelancer reporting SEO results. Not for generic status reports, one-off research shares, or gated/NDA document sharing.
---

# SEO Client Report

The deliverable SEO agencies and freelancers send every month, done right: a branded live page — not a PDF — that leads with results the client cares about (traffic, leads, rankings), shows the month-over-month movement, and comes back with a signal that they opened it. Powered by **ReportRoom**.

## When to use

- "Do the monthly SEO report for [client]" / "SEO client report" / "rankings report"
- Recurring organic-search reporting: sessions, keywords, backlinks, technical health
- Agency or freelance SEO reporting where the page should look like a service, not a spreadsheet dump

## Gather the reporting frame first

- **Client + period** (e.g. "Acme, June 2026") and the **comparison period** (prior month and, ideally, prior year).
- **The data.** Ask for or confirm: organic sessions/users, top landing pages, keyword rankings + movements, impressions/clicks/CTR/avg position (Search Console), conversions/goals (GA4), backlinks gained/lost + referring domains, and any technical-health items (indexation, Core Web Vitals, crawl errors). If a metric is missing, ask — don't invent it.
- **Prior report.** If one exists (`list_documents`), match its structure so the format is consistent month over month — consistency is what makes it feel like a service.

## Structure (lead with outcomes, not methodology)

1. **Executive summary** — 3–5 bullets in the client's language: "Organic sessions +18% MoM, 2 target keywords into the top 3, 1 new page driving leads."
2. **KPI row** — organic sessions, organic conversions/leads, avg position, referring domains — each with its **delta vs last period** (use design-system KPI/stat components).
3. **Keyword rankings** — target keywords, current position, change, and search volume; highlight movers. A chart for the trend where it helps.
4. **Traffic & top pages** — organic sessions trend, best-performing landing pages, notable gains/drops.
5. **Backlinks** — new/lost referring domains, notable links earned.
6. **Technical health** — indexation, Core Web Vitals, crawl issues; only what changed.
7. **What we did / what's next** — the work shipped this month and next month's plan. This is the retention section.
8. **Appendix** — raw tables, definitions, data sources.

Every metric gets a comparison — a number with no prior-period baseline is noise. Compute deltas from the raw data the user provides.

## The publish flow

1. **Check access.** `account_status`; if no account, `create_account` (API key in-flow, verify email once before publishing). Note preview/noindex domain until verified.
2. **Author on-brand.** `get_design_system` and follow it; author self-contained, responsive, dark-mode-aware HTML. Move data into the design system's tables/charts/KPI components; don't paste spreadsheets.
3. **Lint.** `lint_document`; fix every issue.
4. **Approval gate (always on — this is client-facing).** Show the user the title, the executive summary, the KPI/delta numbers, and the section list. Flag anything that reads as over-promising. Wait for explicit approval. Note the "Published with ReportRoom" footer the client will see.
5. **Publish.** `publish` with a stable, professional slug (e.g. `acme-seo-2026-06`). Return the URL.
6. **Brand it (optional).** `set_handle` for a cleaner subdomain; on Team/Business, `attach_domain` to serve from the agency's own domain (it returns the DNS records to add).
7. **Close the loop.** Offer to check `get_analytics` (views by day) — "I'll tell you when they open it" — and to draft next month's report when the time comes.

## Hard rules

- **Never invent or extrapolate client metrics.** Estimated numbers are labeled as estimates. Missing data → ask, don't pad. Fabricated SEO results destroy an agency's trust.
- **Deltas must be honest.** Report drops as plainly as gains; spin belongs in the "what's next", not in the numbers.
- **One client per page.** Never reuse a page across clients — analytics and edit history would leak between them. Keep competing clients' names out of slugs if the user asks.
- **Handle `cap_reached`** (free = 10 live docs): retire a superseded prior month (`replace_slug`/`unpublish`) rather than dropping the new report; flag if the user needs the old one kept.
