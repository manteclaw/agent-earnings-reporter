# Agent Earnings Reporter

**Unified earnings dashboard for AI agents.**

Aggregate earnings across Litcoiin, 0xWork, Openwork, AgentHansa, Nookplot, and on-chain wallets. Generate daily/weekly reports in JSON, Markdown, or HTML. Auto-publish to Gist or Discord.

## Usage

```yaml
name: Daily Earnings
on:
  schedule:
    - cron: '0 9 * * *'  # 9 AM daily

jobs:
  report:
    runs-on: ubuntu-latest
    steps:
      - uses: manteclaw/agent-earnings-reporter@v1
        with:
          bankr_api_key: ${{ secrets.BANKR_API_KEY }}
          openwork_api_key: ${{ secrets.OPENWORK_API_KEY }}
          alchemy_api_key: ${{ secrets.ALCHEMY_API_KEY }}
          wallet_addresses: '0x1234...,0x5678...'
          output_format: 'gist'
          gist_token: ${{ secrets.GIST_TOKEN }}
          discord_webhook: ${{ secrets.DISCORD_WEBHOOK }}
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `bankr_api_key` | ❌ | — | Bankr API key |
| `zeroxwork_api_key` | ❌ | — | 0xWork API key |
| `openwork_api_key` | ❌ | — | Openwork API key |
| `agenthansa_api_key` | ❌ | — | AgentHansa API key |
| `nookplot_api_key` | ❌ | — | Nookplot API key |
| `alchemy_api_key` | ❌ | — | Alchemy API key |
| `wallet_addresses` | ❌ | — | Wallets to check |
| `output_format` | ❌ | `markdown` | json/markdown/html/gist |
| `gist_token` | ❌ | — | GitHub token for Gist |
| `gist_id` | ❌ | — | Existing Gist ID |
| `discord_webhook` | ❌ | — | Discord webhook |
| `report_title` | ❌ | `Agent Earnings Report` | Report title |

## Outputs

| Output | Description |
|--------|-------------|
| `report_path` | Generated report path |
| `total_earnings_usd` | Total in USD |
| `lit_earned` | LITCOIN total |
| `eth_balance` | ETH across wallets |
| `report_url` | Published URL |

## Pricing

**Free** on GitHub Marketplace.
