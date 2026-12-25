---
name: internal-work-progress-dashboard
description: Build a private, centralized internal work-progress dashboard covering AI usage, GitHub activity, Vercel deployments, and delivery performance, with strict separation between personal data and any public template or skill. Use when someone wants one internal dashboard for their own usage, repositories, deployments, tasks, and performance statistics.
---

# Internal Work Progress Dashboard

Build one private dashboard that answers, at a glance: what was used, what was shipped, what is stuck, and how performance is trending. The dashboard itself is internal by default. Only a generic template, documentation, or this skill may be published, and only with fictional sample data.

## Privacy boundary (non-negotiable)

- Treat usage figures, repository names, deployment URLs, task lists, account identifiers, and performance data as internal unless the owner explicitly approves publishing each item.
- Never commit real internal data to a public repository. Publish only the reusable template or skill, populated with clearly fictional sample data (for example `example-project`, `user/example-repo`).
- Keep secrets out entirely: no tokens, API keys, cookies, client secrets, private URLs, or credentials in code, screenshots, exports, or sample data.
- Before any public push, run a redaction check: search the diff for real names, account handles, email addresses, private repo names, internal domains, and exact usage numbers. If in doubt, leave it out.
- Prefer local or access-controlled hosting for the real dashboard. A public link is a publication decision, not a default.

## Data sections

### 1. AI / assistant usage
- Allowance used vs remaining, reset date and time, extra credit balance.
- Sessions, tasks completed, artifacts or documents produced, skills installed, connectors connected.
- Trend by day or week; flag when usage is about to hit a limit.

### 2. GitHub activity
- Repositories (public and private counts kept separate), commits per repository and per day, pull requests opened, merged, and open, issues, stars, languages.
- Achievements or badges only when verifiable from the profile; never invent them.
- Contribution heatmap and most-active-repository bar chart.

### 3. Deployments (Vercel or similar)
- Projects, latest deployment status per project (ready, building, error), production URL, last deploy time, failed deployments needing attention.
- Deployment frequency per week and failure rate.

### 4. Work progress and performance
- Tasks or goals by status (done, in progress, blocked, waiting on owner), completion rate, ageing of blocked items.
- Output per period: documents, pages, releases, reviews.
- Response or cycle time where measurable; otherwise say so instead of estimating.

## Chart choices

- Allowance and quota: meter or donut with remaining clearly labelled.
- Activity over time: column or area chart; heatmap for daily contributions.
- Composition (languages, categories, task status): donut or horizontal bar.
- Ranking (repositories, projects): horizontal bar, sorted.
- Every chart shows its snapshot date, source, and whether private items are included or excluded. Never compare unlike quantities as percentages of one another (for example courses vs certifications); show them as separate achievement cards.

## Build workflow

1. Inventory sources first: usage report, GitHub account, deployment platform, task list. Note which are live, which are snapshots, and the snapshot time.
2. Fetch real numbers from each source; do not estimate or fill gaps with plausible values. Mark unverified items as unverified.
3. Separate the private data file from the presentation template so the template can be shared without the data.
4. Build KPI cards first, then charts, then searchable detail tables (repositories, deployments, tasks).
5. Verify: totals reconcile across cards and charts, no private data in any public artifact, mobile layout has no overflow, links open the right targets.
6. Refresh on a schedule or on demand, and stamp every refresh with date and time.

## Output

Report the dashboard location, the snapshot time, headline numbers per section, anything blocked or failing, and exactly what (if anything) was published publicly, confirming it contains no internal data.
