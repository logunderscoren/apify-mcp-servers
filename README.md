# Live data for your AI agent: markets, jobs, papers, sports, tech news

Five hosted MCP servers covering 34 public sources. There's nothing to install and no source API keys to collect. One [Apify token](https://console.apify.com/settings/integrations) connects all five.

- **Free to try.** Apify's free plan includes $5 of credit a month, with no credit card.
- **Pay per call.** Tool calls cost $0.003 to $0.018, plus a little Apify compute ([full costs](#what-it-costs)).
- **One schema per server.** Your agent makes one call instead of parsing five response formats.

## Connect in 60 seconds

**1.** Copy your token from [Apify Console → Settings → Integrations](https://console.apify.com/settings/integrations) and export it:

```bash
export APIFY_TOKEN="paste_your_token_here"
```

**2.** Add a server. These examples use the jobs server; the [other four URLs](#the-five-servers) work the same way.

### Claude Code

```bash
claude mcp add --transport http remote-jobs \
  https://logunderscoren--remote-ats-jobs-mcp.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Codex

```bash
codex mcp add remote-jobs \
  --url https://logunderscoren--remote-ats-jobs-mcp.apify.actor/mcp \
  --bearer-token-env-var APIFY_TOKEN
```

### Cursor

One-click install: [Markets](https://cursor.com/install-mcp?name=prediction-markets&config=eyJ1cmwiOiJodHRwczovL2xvZ3VuZGVyc2NvcmVuLS1wcmVkaWN0aW9uLW1hcmtldHMtYXJiLW1jcC5hcGlmeS5hY3Rvci9tY3AiLCJoZWFkZXJzIjp7IkF1dGhvcml6YXRpb24iOiJCZWFyZXIgJHtlbnY6QVBJRllfVE9LRU59In19) · [Jobs](https://cursor.com/install-mcp?name=remote-jobs&config=eyJ1cmwiOiJodHRwczovL2xvZ3VuZGVyc2NvcmVuLS1yZW1vdGUtYXRzLWpvYnMtbWNwLmFwaWZ5LmFjdG9yL21jcCIsImhlYWRlcnMiOnsiQXV0aG9yaXphdGlvbiI6IkJlYXJlciAke2VudjpBUElGWV9UT0tFTn0ifX0%3D) · [Sports](https://cursor.com/install-mcp?name=live-sports&config=eyJ1cmwiOiJodHRwczovL2xvZ3VuZGVyc2NvcmVuLS1hbGwtc3BvcnRzLWxpdmUtbWNwLmFwaWZ5LmFjdG9yL21jcCIsImhlYWRlcnMiOnsiQXV0aG9yaXphdGlvbiI6IkJlYXJlciAke2VudjpBUElGWV9UT0tFTn0ifX0%3D) · [Papers](https://cursor.com/install-mcp?name=academic-biomed&config=eyJ1cmwiOiJodHRwczovL2xvZ3VuZGVyc2NvcmVuLS1hY2FkZW1pYy1iaW9tZWQtbWNwLmFwaWZ5LmFjdG9yL21jcCIsImhlYWRlcnMiOnsiQXV0aG9yaXphdGlvbiI6IkJlYXJlciAke2VudjpBUElGWV9UT0tFTn0ifX0%3D) · [Tech news](https://cursor.com/install-mcp?name=tech-news&config=eyJ1cmwiOiJodHRwczovL2xvZ3VuZGVyc2NvcmVuLS10ZWNoLW5ld3MtbGF1bmNoZXMtbWNwLmFwaWZ5LmFjdG9yL21jcCIsImhlYWRlcnMiOnsiQXV0aG9yaXphdGlvbiI6IkJlYXJlciAke2VudjpBUElGWV9UT0tFTn0ifX0%3D)

The links contain no token. They read `APIFY_TOKEN` from your environment, so start Cursor from a shell where it's set. Or edit `~/.cursor/mcp.json` yourself:

```json
{
  "mcpServers": {
    "remote-jobs": {
      "url": "https://logunderscoren--remote-ats-jobs-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer ${env:APIFY_TOKEN}" }
    }
  }
}
```

### Windsurf

`~/.codeium/windsurf/mcp_config.json`. The key is `serverUrl`, not `url`:

```json
{
  "mcpServers": {
    "remote-jobs": {
      "serverUrl": "https://logunderscoren--remote-ats-jobs-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_TOKEN>" }
    }
  }
}
```

<details>
<summary><b>Add all five at once (Claude Code or Codex)</b></summary>

```bash
# Claude Code
while read -r name slug; do
  claude mcp add --transport http "$name" \
    "https://logunderscoren--$slug.apify.actor/mcp" \
    --header "Authorization: Bearer $APIFY_TOKEN" < /dev/null
done <<'LIST'
prediction-markets prediction-markets-arb-mcp
remote-jobs remote-ats-jobs-mcp
live-sports all-sports-live-mcp
academic-biomed academic-biomed-mcp
tech-news tech-news-launches-mcp
LIST
```

For Codex, replace the `claude mcp add` command with:

```bash
codex mcp add "$name" --url "https://logunderscoren--$slug.apify.actor/mcp" \
  --bearer-token-env-var APIFY_TOKEN < /dev/null
```

</details>

<details>
<summary><b>Claude Desktop</b></summary>

`claude_desktop_config.json`. This uses the `mcp-remote` bridge and needs Node.js:

```json
{
  "mcpServers": {
    "remote-jobs": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://logunderscoren--remote-ats-jobs-mcp.apify.actor/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer <YOUR_APIFY_TOKEN>" }
    }
  }
}
```

</details>

Your token can spend your Apify credit, so keep it out of git.

**3.** Paste one of the prompts below.

## Five prompts to try first

**1. Find price gaps between Polymarket and Kalshi** · `prediction-markets` · 1 call, $0.003

```text
Use find_arbitrage_spreads on Kalshi and Polymarket with real_money_only=true and
min_spread_pct=3. For each match, show both questions, both prices, the net edge
after fees, the confidence and both URLs. Flag any pair whose resolution rules
might differ. If nothing clears 3%, say so and don't lower the threshold.
```

**2. Get today's Python jobs straight from company boards** · `remote-jobs` · 1 call, $0.003

```text
Use fetch_company_ats_jobs with query "python", remoteOnly=true and maxResults=100 on
these boards: greenhouse/stripe, greenhouse/gitlab, greenhouse/anthropic, ashby/openai,
ashby/supabase, ashby/linear. Keep only jobs whose postedAt is in the last 24 hours.
Table: title, company, location, salary if listed, apply URL. If you got 100 rows back,
warn me that the list may be cut off.
```

**3. Catch made-up citations before you submit** · `academic-biomed` · 1 call for up to 25 references, $0.018

```text
Run verify_citations_batch on the references below. List every one that isn't
"verified", with its status, its confidence and the closest real match if there is one.
Treat "inconclusive" as "check by hand", not as fake.

[paste up to 25 DOIs or titles]
```

**4. See what developers are talking about today** · `tech-news` · 1 call, $0.008

```text
Use get_tech_pulse with query "AI agents" and limit 20. Group the results into launches,
new repos and discussions. Put anything that appears on more than one source first,
and link the discussion thread as well as the article.
```

**5. Get NFL scores and injuries together** · `live-sports` · 2 calls, $0.006

```text
Use get_live_scoreboard and get_sports_news (include_injuries=true) for the NFL.
For each game that hasn't finished, give me the matchup, start time or score, and the
listed injuries on both teams.
```

Prices are event charges. Compute is extra, as explained below.

## The five servers

| Server | Sources | MCP URL | Event price per call |
|---|---|---|---|
| [**Prediction markets**](https://apify.com/logunderscoren/prediction-markets-arb-mcp) | Kalshi, Polymarket, Manifold, Metaculus | `https://logunderscoren--prediction-markets-arb-mcp.apify.actor/mcp` | $0.003 |
| [**Remote and ATS jobs**](https://apify.com/logunderscoren/remote-ats-jobs-mcp) | Greenhouse, Ashby, Lever, SmartRecruiters, Recruitee and 6 remote job feeds | `https://logunderscoren--remote-ats-jobs-mcp.apify.actor/mcp` | $0.003 |
| [**Live sports and fantasy**](https://apify.com/logunderscoren/all-sports-live-mcp) | ESPN, NHL, MLB, OpenF1, Jolpica, FPL, Sleeper | `https://logunderscoren--all-sports-live-mcp.apify.actor/mcp` | $0.003; F1 and fantasy $0.006 |
| [**Academic and biomedical**](https://apify.com/logunderscoren/academic-biomed-mcp) | OpenAlex, arXiv, PubMed, Europe PMC, Crossref, ClinicalTrials.gov | `https://logunderscoren--academic-biomed-mcp.apify.actor/mcp` | $0.012; citation checks, citation graphs and trials $0.018 |
| [**Tech news and launches**](https://apify.com/logunderscoren/tech-news-launches-mcp) | Google News, Hacker News, GitHub, Product Hunt, Lobsters, DEV.to | `https://logunderscoren--tech-news-launches-mcp.apify.actor/mcp` | $0.004; `get_tech_pulse` $0.008 |

## What it costs

Apify deducts event charges and platform usage from your balance.

1. **The event price** in the table above, for each tool call.
2. **Apify compute** while your server is awake. Each single-tenant MCP server runs in your own Apify account at 256 MB, which is about **$0.05 an hour** at Apify's $0.20 per compute unit. It shuts down after 5 idle minutes, so that idle time costs about $0.004 per session. Data transfer is billed too, and is usually tiny.

At $0.003 per call plus five idle minutes, $5 covers about 690 calls before startup, processing time and data transfer. Calls made back to back share the same compute.

Calls are charged before the sources are fetched, so a call that hits a source outage still costs money. Health-check tools are charged too.

## Scheduled exports, no agent needed

Every server also runs as a batch job that writes JSON, CSV or Excel. This returns only jobs you haven't seen before:

```bash
curl -X POST "https://api.apify.com/v2/acts/logunderscoren~remote-ats-jobs-mcp/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode":"combined","query":"python","onlyNew":true,"maxResults":25,
       "atsTargets":[{"provider":"greenhouse","slug":"stripe"},{"provider":"ashby","slug":"linear"}]}'
```

Batch runs charge per row: $0.0015 for jobs, $0.005 for arbitrage matches and $0.001 for everything else. Each run also has a $0.0005 start fee plus compute. `maxResults` caps the rows you're billed for.

## Known limits

- **Arbitrage results are leads, not trades.** Fees are flat estimates (1.2% Kalshi, 0.5% Polymarket), and similar questions can resolve differently. Manifold uses play money. This isn't financial advice.
- **Job dates come from each board.** There's no date filter in the tool, so your agent filters on `postedAt`.
- **GitHub "trending" means new repos sorted by stars.** Bursts of different searches can hit GitHub's rate limit.
- **Google News links are redirects**, not publisher URLs.
- **The first call after 5 idle minutes is slower**, because the server has to start.

## More

[How they work inside 256 MB](https://dev.to/logan_donnelly_2016570774/five-pay-per-call-mcp-servers-in-256-mb-python-containers-how-they-work-and-what-they-cost-5eg7) · [Registry manifests](servers/) · [Glama listings](https://logunderscoren.github.io/apify-mcp-servers/)

Wrong data or a missing source? [Open an issue](https://github.com/logunderscoren/apify-mcp-servers/issues) with the tool name and arguments.

Not affiliated with or endorsed by any of the data sources.
