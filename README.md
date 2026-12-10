# AutomationNation Agent Skills

**Seven [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that give Claude Code, Claude, and other skill-aware agents live web data with one `curl` each.** No MCP server to run, no SDK: each `SKILL.md` tells the agent which instant HTTP endpoint to call, with which parameters, and what it costs.

| Skill | What the agent can do |
|---|---|
| [`google-trends`](skills/google-trends/SKILL.md) | Compare up to 5 terms over time and by region, rising queries, today's trending searches in any country |
| [`youtube-research`](skills/youtube-research/SKILL.md) | YouTube transcripts (and TikTok captions), YouTube search with views, a channel's latest videos |
| [`google-search`](skills/google-search/SKILL.md) | Google web results in Custom Search JSON format, Google News, Shopping and Images |
| [`web-to-markdown`](skills/web-to-markdown/SKILL.md) | Web pages, PDFs and Word files to clean Markdown (Firecrawl v1-compatible), website screenshots |
| [`travel-prices`](skills/travel-prices/SKILL.md) | Google Flights fares for a route and date, Google Hotels prices and booking-site prices |
| [`job-search`](skills/job-search/SKILL.md) | Google Jobs by title and location, every open role at a company from its own career site |
| [`keyword-research`](skills/keyword-research/SKILL.md) | Google, YouTube and Amazon autocomplete ideas and questions, then check them on Trends |

## Install

**Claude Code** (as a plugin, with the MCP server included; it asks for your Apify token):

```text
/plugin marketplace add retracn/automationnation-skills
/plugin install automationnation-skills@automationnation
```

**Or copy the skills** into your skills folder:

```bash
git clone https://github.com/retracn/automationnation-skills
cp -r automationnation-skills/skills/* ~/.claude/skills/
```

**Claude.ai / Claude desktop:** zip a skill's folder and upload it under Settings → Capabilities → Skills.

Then set an Apify API token where the agent runs: `export APIFY_TOKEN=...` (a [free Apify account](https://console.apify.com/sign-up) includes monthly credit; the token is under [Settings → API & Integrations](https://console.apify.com/settings/integrations)). The agent's sandbox needs network access to `*.apify.actor`.

## What this plugin runs and sends

- **Skills** are instructions only. They tell the agent to call `https://automationnation--<name>.apify.actor/...` with `curl`, sending your search terms or URLs and your Apify token as `Authorization: Bearer`.
- **MCP server**: when installed as a plugin it also starts the open-source [automationnation-mcp](https://github.com/retracn/automationnation-mcp) server (`npx -y automationnation-mcp@1.3.0`, downloaded from registry.npmjs.org). It calls the same endpoints and `api.apify.com` with the token you enter at install (stored by Claude as a secret setting).
- Nothing else is contacted, and the plugin stores no data. Results are billed per item to your Apify account.

## Example prompts

- "Is interest in standing desks growing in the UK? Compare with treadmill desks."
- "Summarise the three most-viewed YouTube videos about Claude Code this month."
- "Cheapest flight from JFK to London on 20 January, and hotels in Paris for 12–14 March."
- "Every open engineering role at Anthropic in London."
- "Turn this PDF into Markdown and pull out the tables."

## Costs

Each call is billed per result to your Apify account; the prices are in each `SKILL.md` (for example $1 per 1,000 YouTube transcripts, $0.50 per 1,000 flights).

## Prefer MCP?

The same data is available as MCP tools: [`npx -y automationnation-mcp`](https://github.com/retracn/automationnation-mcp), or the hosted server at `https://mcp.apify.com/?tools=automationnation/data-tools-mcp-server`.

MIT licensed. Not affiliated with Google, YouTube or Anthropic.
