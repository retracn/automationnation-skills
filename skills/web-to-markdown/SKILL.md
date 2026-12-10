---
name: web-to-markdown
description: Turn web pages, PDFs and Word documents into clean Markdown for reading or RAG, and take website screenshots (full page, mobile, PDF) with cookie banners hidden. Firecrawl v1-compatible. Use when the user wants the content of a URL or document, or a screenshot of a site.
---

# Web pages and documents to Markdown, and screenshots

## A web page → Markdown (Firecrawl v1-compatible)

```bash
curl -X POST https://automationnation--firecrawl-compatible-api.apify.actor/v1/scrape \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"url": "https://docs.apify.com/platform/actors", "formats": ["markdown"]}'
```

Returns `data.markdown` and `data.metadata`. `/v1/crawl`, `/v1/map`, `/v1/batch/scrape` and `/v1/search` work as in Firecrawl's v1 API, so Firecrawl SDKs can use this base URL.

## A PDF or Word document → Markdown

```bash
curl "https://automationnation--document-to-markdown.apify.actor/convert?url=https://arxiv.org/pdf/1706.03762" -H "Authorization: Bearer $APIFY_TOKEN"
curl -X POST --data-binary @report.pdf "https://automationnation--document-to-markdown.apify.actor/convert?filename=report.pdf" -H "Authorization: Bearer $APIFY_TOKEN"
```

Headings and tables kept; running headers, footers and page numbers removed.

## Screenshot a website

```bash
curl -o shot.png "https://automationnation--website-screenshot-api.apify.actor/screenshot?url=https://apify.com&device=mobile&fullPage=true" -H "Authorization: Bearer $APIFY_TOKEN"
curl "https://automationnation--website-screenshot-api.apify.actor/screenshot?url=https://apify.com&response=json" -H "Authorization: Bearer $APIFY_TOKEN"
```

The first returns the image; `response=json` returns a link instead.

Cost: pages $1 per 1,000; documents $2 per 1,000; screenshots $1.50 per 1,000. Store: https://apify.com/automationnation/firecrawl-compatible-api · https://apify.com/automationnation/document-to-markdown · https://apify.com/automationnation/website-screenshot-api

## Setup (once)

These endpoints run on [Apify](https://apify.com). They need an Apify API token in the environment as `APIFY_TOKEN`:
create a [free account](https://console.apify.com/sign-up) (it includes monthly credit) and copy the token from
[Settings → API & Integrations](https://console.apify.com/settings/integrations). If `APIFY_TOKEN` is not set, ask the user for it;
never print it back. Every request sends `Authorization: Bearer $APIFY_TOKEN`. The first request after a quiet period can take
10–30 seconds while the endpoint wakes up; later ones answer in seconds. Results are billed per item to the token's Apify account.
