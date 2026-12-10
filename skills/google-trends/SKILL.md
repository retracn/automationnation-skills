---
name: google-trends
description: Get live Google Trends data: search interest over time and by region for up to 5 terms, rising related queries, and today's trending searches in any country. Use when the user asks what's trending, compares the popularity of products, brands or topics, or needs keyword seasonality.
---

# Google Trends

Use this to answer "is X growing?", "X vs Y", "what's trending in <country> today?" with real Google Trends numbers instead of guesses.

## Interest over time (compare up to 5 terms)

```bash
curl "https://automationnation--google-trends-scraper.apify.actor/interest?q=chatgpt,gemini&geo=US&time=past%2012%20months" -H "Authorization: Bearer $APIFY_TOKEN"
```

- `q`: comma-separated terms (max 5, compared on one 0–100 scale)
- `geo`: country code (`US`, `GB`, `DE`…); omit for worldwide
- `time`: e.g. `past 7 days`, `past 90 days`, `past 12 months`, `past 5 years`

Returns, per term, interest over time, interest by region, rising and top related queries, and a one-line trend summary (direction, change, peak).

## Trending searches right now

```bash
curl "https://automationnation--google-trends-scraper.apify.actor/trending?geo=GB&hours=24&max=20" -H "Authorization: Bearer $APIFY_TOKEN"
```

Returns today's trending searches with search volume, growth, start time, related searches and news articles.

## Tips
- Trends values are relative (0–100), not search counts. Say so when you report them.
- For keyword ideas around a topic, use the `keyword-research` skill.

Cost: $1 per 1,000 keyword reports; $0.50 per 1,000 trending searches. Store page: https://apify.com/automationnation/google-trends-scraper

## Setup (once)

These endpoints run on [Apify](https://apify.com). They need an Apify API token in the environment as `APIFY_TOKEN`:
create a [free account](https://console.apify.com/sign-up) (it includes monthly credit) and copy the token from
[Settings → API & Integrations](https://console.apify.com/settings/integrations). If `APIFY_TOKEN` is not set, ask the user for it;
never print it back. Every request sends `Authorization: Bearer $APIFY_TOKEN`. The first request after a quiet period can take
10–30 seconds while the endpoint wakes up; later ones answer in seconds. Results are billed per item to the token's Apify account.
