---
name: youtube-research
description: Get YouTube transcripts (also TikTok captions), search YouTube with exact views and likes, list a channel's latest videos, and get full video details, without a YouTube API key or quota. Use when the user wants to summarise, quote or analyse a video, find videos on a topic, or research a channel.
---

# YouTube research

## Transcript of a video (YouTube or TikTok URL)

```bash
curl "https://automationnation--youtube-transcript-scraper.apify.actor/transcript?url=https://www.youtube.com/watch?v=UF8uR6Z6KLc" -H "Authorization: Bearer $APIFY_TOKEN"
```

Returns the transcript text with its language. Videos without captions come back with `status: no_transcript` and aren't charged.

## Search YouTube

```bash
curl "https://automationnation--youtube-search-scraper.apify.actor/search?q=claude+code+tutorial&limit=10&uploadDate=month&sort=views" -H "Authorization: Bearer $APIFY_TOKEN"
```

`uploadDate`: `hour`, `today`, `week`, `month`, `year`; `sort`: e.g. `views`. Returns videos with title, channel, views, duration and upload date.

## A channel's latest videos, or one video's details

```bash
curl "https://automationnation--youtube-search-scraper.apify.actor/channel?url=@mkbhd&limit=10" -H "Authorization: Bearer $APIFY_TOKEN"
curl "https://automationnation--youtube-search-scraper.apify.actor/video?url=https://youtu.be/UF8uR6Z6KLc" -H "Authorization: Bearer $APIFY_TOKEN"
```

## Workflow: "summarise the best videos about X"
1. `/search?q=X&limit=5&sort=views`
2. `/transcript?url=<each video URL>`
3. Summarise from the transcripts and cite the video URLs.

Cost: transcripts $1 per 1,000; search results $1 per 1,000 (+$1.50 per 1,000 full video details). Store pages: https://apify.com/automationnation/youtube-transcript-scraper · https://apify.com/automationnation/youtube-search-scraper

## Setup (once)

These endpoints run on [Apify](https://apify.com). They need an Apify API token in the environment as `APIFY_TOKEN`:
create a [free account](https://console.apify.com/sign-up) (it includes monthly credit) and copy the token from
[Settings → API & Integrations](https://console.apify.com/settings/integrations). If `APIFY_TOKEN` is not set, ask the user for it;
never print it back. Every request sends `Authorization: Bearer $APIFY_TOKEN`. The first request after a quiet period can take
10–30 seconds while the endpoint wakes up; later ones answer in seconds. Results are billed per item to the token's Apify account.
