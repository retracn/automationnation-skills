---
name: job-search
description: Find live job listings from Google Jobs (any title and location, with salary and apply links) and every open role at a specific company from its own career site (Greenhouse, Lever, Ashby, Workday, SmartRecruiters). Use when the user looks for jobs, tracks a company's hiring or researches salaries.
---

# Job search

## Jobs by title and location (Google Jobs)

```bash
curl "https://automationnation--google-jobs-scraper.apify.actor/jobs?q=data+analyst&location=London&country=uk&limit=5" -H "Authorization: Bearer $APIFY_TOKEN"
```

Returns jobs with title, company, location, salary (when listed), description and apply links.

## Every open job at a company (its career site)

```bash
curl "https://automationnation--career-site-jobs-api.apify.actor/jobs?company=Anthropic&q=engineer&location=london&limit=20" -H "Authorization: Bearer $APIFY_TOKEN"
```

`company`: a name or careers URL. Works for companies on Greenhouse, Lever, Ashby, Workday, SmartRecruiters and more.

Cost: Google Jobs about $2–3.50 per 1,000 jobs plus a small per-search fee; career sites $2 per 1,000 jobs. Store: https://apify.com/automationnation/google-jobs-scraper · https://apify.com/automationnation/career-site-jobs-api

## Setup (once)

These endpoints run on [Apify](https://apify.com). They need an Apify API token in the environment as `APIFY_TOKEN`:
create a [free account](https://console.apify.com/sign-up) (it includes monthly credit) and copy the token from
[Settings → API & Integrations](https://console.apify.com/settings/integrations). If `APIFY_TOKEN` is not set, ask the user for it;
never print it back. Every request sends `Authorization: Bearer $APIFY_TOKEN`. The first request after a quiet period can take
10–30 seconds while the endpoint wakes up; later ones answer in seconds. Results are billed per item to the token's Apify account.
