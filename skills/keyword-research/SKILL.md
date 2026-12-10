---
name: keyword-research
description: Get keyword ideas from Google, YouTube and Amazon autocomplete (questions, prepositions, a–z), then check their popularity on Google Trends. Use when the user plans content or SEO, wants to know what people search for about a topic, or needs product keyword ideas.
---

# Keyword research

## Keyword ideas from autocomplete

```bash
curl "https://automationnation--keyword-suggestions-scraper.apify.actor/suggest?q=standing+desk&sources=google,amazon&country=gb&questions=true" -H "Authorization: Bearer $APIFY_TOKEN"
```

`sources`: any of `google`, `youtube`, `amazon`; `questions=true` adds how/what/why/… questions. Returns suggested keywords per source.

## Then: which ideas are growing?

Pass up to 5 of the best ideas to the `google-trends` skill's `/interest` endpoint to compare them over time.

Cost: $0.50 per 1,000 keywords. Store: https://apify.com/automationnation/keyword-suggestions-scraper

## Setup (once)

These endpoints run on [Apify](https://apify.com). They need an Apify API token in the environment as `APIFY_TOKEN`:
create a [free account](https://console.apify.com/sign-up) (it includes monthly credit) and copy the token from
[Settings → API & Integrations](https://console.apify.com/settings/integrations). If `APIFY_TOKEN` is not set, ask the user for it;
never print it back. Every request sends `Authorization: Bearer $APIFY_TOKEN`. The first request after a quiet period can take
10–30 seconds while the endpoint wakes up; later ones answer in seconds. Results are billed per item to the token's Apify account.
