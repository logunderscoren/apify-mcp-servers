# Hosted Pay-Per-Call MCP Servers (Apify Store)

Five zero-API-key, pay-per-event **Streamable HTTP** MCP servers hosted on [Apify Store](https://apify.com/logunderscoren) (`logunderscoren`). Each aggregates multiple public APIs into one normalized schema inside a 256 MB Python 3.12 container.

| Server | Sources | Apify Store | MCP Endpoint | Per-Call Price |
|---|---|---|---|---|
| **Prediction Markets & Arbitrage** | Kalshi, Polymarket, Manifold, Metaculus | [Store](https://apify.com/logunderscoren/prediction-markets-arb-mcp) | `https://logunderscoren--prediction-markets-arb-mcp.apify.actor/mcp` | `$0.003` MCP (`$0.001` row, `$0.005` arb) |
| **Remote & Direct ATS Jobs** | Greenhouse, Ashby, Lever, SmartRecruiters, Recruitee + 6 remote feeds | [Store](https://apify.com/logunderscoren/remote-ats-jobs-mcp) | `https://logunderscoren--remote-ats-jobs-mcp.apify.actor/mcp` | `$0.003` MCP (`$0.0015` row) |
| **All-Sports Live Data & Fantasy** | ESPN, NHL, MLB, OpenF1, Jolpica, FPL, Sleeper | [Store](https://apify.com/logunderscoren/all-sports-live-mcp) | `https://logunderscoren--all-sports-live-mcp.apify.actor/mcp` | `$0.003` read · `$0.006` intel (`$0.001` row) |
| **Academic & Biomedical Research** | OpenAlex, arXiv, PubMed, Europe PMC, Crossref, ClinicalTrials.gov | [Store](https://apify.com/logunderscoren/academic-biomed-mcp) | `https://logunderscoren--academic-biomed-mcp.apify.actor/mcp` | `$0.012` search · `$0.018` deep intel (`$0.001` row) |
| **Tech News, HN, GitHub & Launches** | Google News, Hacker News, GitHub, Product Hunt, Lobsters, DEV.to | [Store](https://apify.com/logunderscoren/tech-news-launches-mcp) | `https://logunderscoren--tech-news-launches-mcp.apify.actor/mcp` | `$0.004` feed · `$0.008` pulse (`$0.001` row) |

Batch runs also carry a `$0.0005` Apify start event. No upstream API keys are required — authenticate with your Apify token (`Settings → Integrations` in [Apify Console](https://console.apify.com/settings/integrations)).

## Quick Connect

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "prediction-markets": {
      "url": "https://logunderscoren--prediction-markets-arb-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_TOKEN>" }
    },
    "remote-jobs": {
      "url": "https://logunderscoren--remote-ats-jobs-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_TOKEN>" }
    },
    "live-sports": {
      "url": "https://logunderscoren--all-sports-live-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_TOKEN>" }
    },
    "academic-biomed": {
      "url": "https://logunderscoren--academic-biomed-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_TOKEN>" }
    },
    "tech-news-launches": {
      "url": "https://logunderscoren--tech-news-launches-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_TOKEN>" }
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "tech-news-launches": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://logunderscoren--tech-news-launches-mcp.apify.actor/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer <YOUR_APIFY_TOKEN>" }
    }
  }
}
```

Replace the endpoint URL with any server above.

## Registry Manifests

Official MCP Registry manifests (`server.json`) for all five servers live under [`servers/`](servers/).

## Known Limits

- Arbitrage spreads are informational leads using flat fee estimates; Manifold uses play money.
- GitHub new-repo search uses unauthenticated rate limits (cached 180s with request coalescing).
- Google News RSS returns redirect URLs (`news.google.com`).
- Cold starts occur after 5 minutes of Standby idle time.
