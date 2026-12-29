<p align="center"><img src="logo.png" width="150" alt="MANARA logo"></p>

# MANARA — Crypto Fundamentals Snapshot (970 coins)

Fundamentals snapshot of **970 tokens** (ranked by CoinGecko rank): market cap, FDV, supply,
float share, 24h volume, annualised protocol fees and the **α** coefficient (share of fees that
accrue to holders), as used in the BSC-style valuation model `V = α × F × M`.

Built by **MANARA** (MANARA BI) — the crypto news data layer: **https://manara.bi** ·
news feed **https://coinnews.manara.bi** · API **https://api.manara.bi**.

**Kaggle mirror:** https://www.kaggle.com/datasets/fxcrypto24555/crypto-fundamentals-daily

Snapshot date: **2026-12-18**.

## Why exactly 970 coins

MANARA's coin dictionary contains **1,313 coins** that appear in its news corpus. This snapshot keeps
only the coins for which market data existed on the snapshot date — a CoinGecko rank and a positive
market capitalisation: **970 coins** (225 in class **A** — with a fee stream / fee-generating
protocol, and 745 in class **B** — no fee stream or fees not disclosed). The remaining **343 coins**
from the dictionary have no listed market data (delisted, memecoins without a CoinGecko market entry,
or news-only tickers) and are therefore excluded. Rows are ordered by CoinGecko rank, so the file is
a rank-ordered cross-section of the liquid crypto market, not a cherry-picked list.

## File

`data/fundamentals_2026-12-18.csv.gz` — 970 rows, 16 columns (~53 KB).

| column | meaning |
|---|---|
| `coin_id` | MANARA coin id (joins `coins` in the events dataset by ticker `symbol`) |
| `symbol`, `name` | ticker and name |
| `cg_rank` | CoinGecko market-cap rank |
| `asset_class` | `A` — has a fee stream (protocol/fee-generating), `B` — no fee stream / no data (745 of 970) |
| `mcap_usd` | market capitalisation, USD |
| `fdv_usd` | fully diluted valuation, USD |
| `circulating_supply`, `total_supply`, `max_supply` | supply, tokens |
| `float_share` | circulating / total supply (0…1) |
| `volume_24h_usd` | 24h volume, USD |
| `fees_annualized` | annualised protocol fees over the last year, USD (227 of 970) |
| `fees_1y`, `fees_30d` | fees over the last year / 30 days, USD |
| `alpha` | share of fees that reaches holders (`holdersRevenue / fees`), 0…1; disclosed for 92 of 970 |

## Method

Adaptation of the Kaplan–Norton BSC (Balanced Scorecard) to crypto:

```
V = α × F × M          FDV = V / float + option          y_net = (α×F − E×P) / FDV
```

- `F` — annualised fees;
- `α` — holder share of fees (missing where the protocol does not disclose `holdersRevenue`);
- `M` — class multiplier: median P/F across the class (A and B are scored separately);
- price is a control, not an input.

## What is NOT here

- Price quotes as a standalone product (exchange data is licensed separately).
- On-chain metrics (transactions, active addresses) are available only for a subset of networks.
- The full history of daily snapshots (α/F/M time series) — kept in the MANARA database, available
  through the commercial API.

## License

Data: **CC BY-NC 4.0** (see `LICENSE`). Code: MIT.

## About MANARA

MANARA is the crypto-news data product by **MANARA BI**: a structured event feed (news API, daily
dataset, news portal) covering crypto markets with tone, impact, tickers and price reaction.

- Website: https://manara.bi
- News feed: https://coinnews.manara.bi
- API: https://api.manara.bi (OpenAPI: https://manara.bi/openapi.json)
- Docs: https://manara.bi/docs.html · Swagger: https://manara.bi/api_docs.html
- Market: https://rapidapi.com/manarabi/api/manara-bi
- Companion events dataset: https://github.com/Berlin0167/crypto-events-benchmark
- Full archive and live API: commercial — https://manara.bi

© MANARA BI. Contact: https://manara.bi
