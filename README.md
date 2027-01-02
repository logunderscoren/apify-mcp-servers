# Live data for your AI agent: markets, ATS jobs, academic research & B2B data APIs

Three hosted MCP servers covering 21 public sources — plus two high-speed Apify batch data Actors (**Website Contact & Tech Stack Scraper** and **Bulk PDF Text & Markdown Extractor**). Nothing to install, no source API keys to collect. One [Apify token](https://console.apify.com/settings/integrations) connects everything.

- **Free to try.** Apify's free plan includes $5 of credit a month, with no credit card.
- **Pay per call with Store tier discounts.** MCP tool calls start at $0.002 (and drop up to 30% on paid Apify plans); batch extraction runs start at $0.50–$0.80 per 1,000 items ([full costs](#what-it-costs)).
- **One schema per server.** Your agent makes one call instead of parsing five response formats.

## Connect in 60 seconds

**1.** Copy your token from [Apify Console → Settings → Integrations](https://console.apify.com/settings/integrations) and export it:

```bash
export APIFY_TOKEN="paste_your_token_here"
```

**2.** Add a server. These examples use the jobs server; the [other two MCP URLs](#the-three-mcp-servers) work the same way.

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

One-click install: [Markets](https://cursor.com/install-mcp?name=prediction-markets&config=eyJ1cmwiOiJodHRwczovL2xvZ3VuZGVyc2NvcmVuLS1wcmVkaWN0aW9uLW1hcmtldHMtYXJiLW1jcC5hcGlmeS5hY3Rvci9tY3AiLCJoZWFkZXJzIjp7IkF1dGhvcml6YXRpb24iOiJCZWFyZXIgJHtlbnY6QVBJRllfVE9LRU59In19) · [Jobs](https://cursor.com/install-mcp?name=remote-jobs&config=eyJ1cmwiOiJodHRwczovL2xvZ3VuZGVyc2NvcmVuLS1yZW1vdGUtYXRzLWpvYnMtbWNwLmFwaWZ5LmFjdG9yL21jcCIsImhlYWRlcnMiOnsiQXV0aG9yaXphdGlvbiI6IkJlYXJlciAke2VudjpBUElGWV9UT0tFTn0ifX0%3D) · [Papers](https://cursor.com/install-mcp?name=academic-biomed&config=eyJ1cmwiOiJodHRwczovL2xvZ3VuZGVyc2NvcmVuLS1hY2FkZW1pYy1iaW9tZWQtbWNwLmFwaWZ5LmFjdG9yL21jcCIsImhlYWRlcnMiOnsiQXV0aG9yaXphdGlvbiI6IkJlYXJlciAke2VudjpBUElGWV9UT0tFTn0ifX0%3D)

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
<summary><b>Add all three MCP servers at once (Claude Code or Codex)</b></summary>

```bash
# Claude Code
while read -r name slug; do
  claude mcp add --transport http "$name" \
    "https://logunderscoren--$slug.apify.actor/mcp" \
    --header "Authorization: Bearer $APIFY_TOKEN" < /dev/null
done <<'LIST'
prediction-markets prediction-markets-arb-mcp
remote-jobs remote-ats-jobs-mcp
academic-biomed academic-biomed-mcp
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

## Three prompts to try first

**1. Find price gaps between Polymarket and Kalshi** · `prediction-markets` · 1 call, $0.002

```text
Use find_arbitrage_spreads on Kalshi and Polymarket with real_money_only=true and
min_spread_pct=3. For each match, show both questions, both prices, the net edge
after fees, the confidence and both URLs. Flag any pair whose resolution rules
might differ. If nothing clears 3%, say so and don't lower the threshold.
```

**2. Get today's Python jobs straight from company boards** · `remote-jobs` · 1 call, $0.002

```text
Use fetch_company_ats_jobs with query "python", remoteOnly=true and maxResults=100 on
these boards: greenhouse/stripe, greenhouse/gitlab, greenhouse/anthropic, ashby/openai,
ashby/supabase, ashby/linear. Keep only jobs whose postedAt is in the last 24 hours.
Table: title, company, location, salary if listed, apply URL. If you got 100 rows back,
warn me that the list may be cut off.
```

**3. Catch made-up citations before you submit** · `academic-biomed` · 1 call for up to 25 references, $0.010

```text
Run verify_citations_batch on the references below. List every one that isn't
"verified", with its status, its confidence and the closest real match if there is one.
Treat "inconclusive" as "check by hand", not as fake.

[paste up to 25 DOIs or titles]
```

Prices are base (FREE tier) event charges and drop automatically on paid Apify Store plans (up to 30% off on Gold+).

## The three MCP servers

| Server | Sources | MCP URL | Event price per call (FREE → GOLD) |
|---|---|---|---|
| [**Prediction markets**](https://apify.com/logunderscoren/prediction-markets-arb-mcp) | Kalshi, Polymarket, Manifold, Metaculus | `https://logunderscoren--prediction-markets-arb-mcp.apify.actor/mcp` | $0.002 → $0.0014 |
| [**Remote and ATS jobs**](https://apify.com/logunderscoren/remote-ats-jobs-mcp) | Greenhouse, Ashby, Lever, SmartRecruiters, Recruitee and 6 remote job feeds | `https://logunderscoren--remote-ats-jobs-mcp.apify.actor/mcp` | $0.002 → $0.0014 |
| [**Academic and biomedical**](https://apify.com/logunderscoren/academic-biomed-mcp) | OpenAlex, arXiv, PubMed, Europe PMC, Crossref, ClinicalTrials.gov | `https://logunderscoren--academic-biomed-mcp.apify.actor/mcp` | $0.005 → $0.0035; deep citation intel & trials $0.010 → $0.007 |

## Companion Apify Data & RAG Actors (Batch / API / n8n)

| Actor | What it extracts | Price (FREE → GOLD) |
|---|---|---|
| [**Website Contact Details, Email & Tech Stack Scraper**](https://apify.com/logunderscoren/website-contact-tech-scraper) | Emails (Cloudflare decode + DNS MX/SPF/DMARC), phones, 11 socials, and 85+ technologies & ad pixels from URLs or Google Maps datasets | **$0.60 → $0.42 / 1K websites** (unreachable sites free) |
| [**PDF Text & Markdown Extractor**](https://apify.com/logunderscoren/pdf-text-markdown-extractor) | Bulk PDF & arXiv URLs to clean LLM-ready Markdown, plain text, per-page JSON, tables & RAG chunks | **$0.80 → $0.56 / 1K PDFs** (failed URLs free) |

## What it costs

Apify deducts event charges and platform usage from your balance.

1. **The event price** in the tables above (Store tier discounts apply automatically for Starter, Scale and Business plans).
2. **Apify compute** while a Standby MCP server is awake. Each single-tenant MCP server runs at 256 MB (~$0.05/hour at $0.20/CU) and sleeps after 5 idle minutes. Batch data Actors finish in seconds with zero idle time.

## Scheduled exports, no agent needed

Every server also runs as a batch job that writes JSON, CSV or Excel:

```bash
curl -X POST "https://api.apify.com/v2/acts/logunderscoren~remote-ats-jobs-mcp/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode":"combined","query":"python","onlyNew":true,"maxResults":25,
       "atsTargets":[{"provider":"greenhouse","slug":"stripe"},{"provider":"ashby","slug":"linear"}]}'
```

Batch runs charge per row ($0.50/1K for jobs, $0.60/1K for markets/papers, $0.003 for arbitrage matches) plus a $0.00005 start fee, with Store tier discounts up to 30% off.

## Known limits

- **Arbitrage results are leads, not trades.** Fees are flat estimates (1.2% Kalshi, 0.5% Polymarket), and similar questions can resolve differently. Manifold uses play money. This isn't financial advice.
- **Job dates come from each board.** There's no date filter in the tool, so your agent filters on `postedAt`.
- **The first MCP call after 5 idle minutes is slower**, because the Standby container has to wake up.

## More

[Registry manifests](servers/) · [Catalog site](https://logunderscoren.github.io/apify-mcp-servers/) · [Website Contact & Tech Stack repo](https://github.com/logunderscoren/apify-website-contact-tech-scraper) · [PDF Extractor repo](https://github.com/logunderscoren/apify-pdf-text-markdown-extractor)

Wrong data or a missing source? [Open an issue](https://github.com/logunderscoren/apify-mcp-servers/issues) with the tool name and arguments.

Not affiliated with or endorsed by any of the data sources.
