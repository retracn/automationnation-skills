---
name: google-search
description: Search Google and get results as JSON (title, link, snippet), plus Google News, Google Shopping and Google Images results. Drop-in for Google's Custom Search JSON API, which shuts down on 1 January 2027. Use when the user needs current web results, news coverage, product prices or images.
---

# Google search, news, shopping and images

## Web results (Custom Search JSON API format)

```bash
curl "https://automationnation--google-custom-search-api.apify.actor/customsearch/v1?q=best+crm+for+startups&num=10&gl=us" -H "Authorization: Bearer $APIFY_TOKEN"
```

Same parameters and JSON as Google's Custom Search JSON API: `q`, `num` (1–10), `start`, `gl`, `hl`, `lr`, `safe`, `dateRestrict` (e.g. `d7`), `siteSearch`, `searchType=image`. Results are in `items[]` with `title`, `link`, `snippet`, `displayLink`. Code that used Google's API can switch by changing the base URL (key and cx are ignored); Python apps can use `pip install git+https://github.com/retracn/google-custom-search-dropin`.

## News, shopping, images

```bash
curl "https://automationnation--google-news-scraper.apify.actor/search?q=apify" -H "Authorization: Bearer $APIFY_TOKEN"
curl "https://automationnation--google-shopping-scraper.apify.actor/search?q=wireless+earbuds" -H "Authorization: Bearer $APIFY_TOKEN"
curl "https://automationnation--google-images-scraper.apify.actor/search?q=modern+kitchen" -H "Authorization: Bearer $APIFY_TOKEN"
```

## Tips
- To read a result page in full, use the `web-to-markdown` skill on its `link`.
- Searches that return nothing are free.

Cost: web search $5 per 1,000 searches (up to 10 results each); news $1 per 1,000 articles; shopping $1 per 1,000 products; images $0.25 per 1,000. Store: https://apify.com/automationnation/google-custom-search-api

## Setup (once)

These endpoints run on [Apify](https://apify.com). They need an Apify API token in the environment as `APIFY_TOKEN`:
create a [free account](https://console.apify.com/sign-up) (it includes monthly credit) and copy the token from
[Settings → API & Integrations](https://console.apify.com/settings/integrations). If `APIFY_TOKEN` is not set, ask the user for it;
never print it back. Every request sends `Authorization: Bearer $APIFY_TOKEN`. The first request after a quiet period can take
10–30 seconds while the endpoint wakes up; later ones answer in seconds. Results are billed per item to the token's Apify account.
