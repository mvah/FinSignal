# FinSignal 🏦

**AI-Powered 10-K/10-Q MD&A & Risk Disclosure Intelligence Platform**

> Parse, analyze, and compare risk signals from SEC filings across 12+ major U.S. financial institutions — powered by Claude AI.

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](https://your-deploy-url.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## What It Does

FinSignal uses Claude AI to extract structured risk intelligence from SEC 10-K and 10-Q filings:

- **MD&A Sentiment Analysis** — Bullish / cautious / defensive management tone detection
- **Risk Signal Extraction** — Credit, liquidity, market, regulatory, and operational risk scoring
- **Cross-Institution Comparison** — Side-by-side risk profiles across JPM, BAC, WFC, C, GS, MS, and 6 more
- **Notable Language Flags** — AI-identified non-standard disclosures that differentiate filings
- **Analyst Summary** — 3-4 sentence synthesis for institutional investors

## Supported Institutions

| Ticker | Institution | Coverage |
|--------|------------|---------|
| JPM | JPMorgan Chase | ✅ |
| BAC | Bank of America | ✅ |
| WFC | Wells Fargo | ✅ |
| C | Citigroup | ✅ |
| GS | Goldman Sachs | ✅ |
| MS | Morgan Stanley | ✅ |
| USB | U.S. Bancorp | ✅ |
| PNC | PNC Financial | ✅ |
| TFC | Truist Financial | ✅ |
| COF | Capital One | ✅ |
| SCHW | Charles Schwab | ✅ |
| BK | BNY Mellon | ✅ |

## Quick Start

```bash
# Clone the repo
git clone https://github.com/your-handle/finsignal.git
cd finsignal

# Open the platform (no build step required)
open public/index.html
```

The platform makes direct API calls to the Anthropic API. For local use, the API key is handled by the Anthropic client. For production deployment, proxy API calls through a backend.

## Deploy to Vercel

```bash
npx vercel --prod
```

## Architecture

```
User Input (filing text)
    ↓
Structured System Prompt (47-category taxonomy)
    ↓
Claude API (claude-sonnet-4-20250514)
    ↓
Parsed Output (risk scores, signals, summary)
    ↓
Dashboard Rendering (color-coded, scannable)
```

## Documents

- [`docs/PRD_v2.docx`](docs/PRD_v2.docx) — Full Product Requirements Document
- [`docs/debrief.md`](docs/debrief.md) — Class debrief write-up

## Roadmap

- [ ] EDGAR real-time API integration
- [ ] Quarter-over-quarter change detection  
- [ ] Email/Slack alerting on new filings
- [ ] REST API + Python SDK
- [ ] International bank expansion (HSBC, Barclays, Deutsche)
- [ ] Historical filing archive (2019–2024)

## Disclaimer

FinSignal is for informational and educational purposes only. This is not financial advice. AI-generated analysis should not be relied upon for investment decisions without independent verification.

## License

MIT © 2025 FinSignal
