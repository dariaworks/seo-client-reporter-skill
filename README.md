# SEO Client Report — a Claude Code & Codex skill for monthly SEO reports

A Claude Code and Codex skill that builds and publishes the **monthly SEO client report** agencies and freelancers send every month — organic traffic, keyword rankings, backlinks, Search Console and GA4 metrics, with month-over-month deltas — as a **branded, live, view-tracked page** instead of a PDF. Powered by [ReportRoom](https://reportroom.io).

## What it does

- **Leads with results** — an executive summary and a KPI row (sessions, conversions, avg position, referring domains), each with its delta vs last period
- **The full SEO picture** — keyword rankings + movement, top landing pages, backlinks gained/lost, technical health (indexation, Core Web Vitals)
- **Consistent month over month** — reuses your prior report's structure so it reads like a service
- **Branded & tracked** — your subdomain or custom domain, and a signal back when the client opens it

Say things like: *"do the monthly SEO report for Acme"*, *"SEO client report"*, *"rankings report"*, *"report for my SEO client"*.

## Install

### Claude Code
```bash
/plugin marketplace add dariaworks/seo-client-reporter-skill
/plugin install seo-client-reporter-skill@seo-client-reporter-skill
```

### skills CLI ([skills.sh](https://www.skills.sh))
```bash
npx skills add https://github.com/dariaworks/seo-client-reporter-skill/tree/main/skills
```

## Why a live page beats a PDF for SEO reports

- **Always current, responsive, presentable from any device** — no attachment to re-export
- **You learn when the client actually reads it** — view analytics come back to the agent
- **Beautiful by default** — the ReportRoom design system supplies the taste; you supply the numbers

## Honest by design

The skill never invents or extrapolates client metrics — missing data is asked for, estimates are labeled, and drops are reported as plainly as gains. It builds the report from the data you provide (export it from Search Console, GA4, and your rank tracker), then publishes it as a clean, on-brand page.

## License

MIT — see [LICENSE](LICENSE).
