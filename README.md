# Crypto Fundamentals Snapshot — fees, float, α (970 coins)

Daily-style fundamentals snapshot of **970 tokens** (ranked by CoinGecko rank): market cap, FDV,
supply, float share, 24h volume, annualised protocol fees and the **α** coefficient (share of fees that
**Kaggle mirror:** https://www.kaggle.com/datasets/fxcrypto24555/crypto-fundamentals-daily
accrue to holders), as used in the BSC-style valuation model `V = α × F × M`.

Snapshot date: **2026-12-18**.

## File

`data/fundamentals_2026-12-18.csv.gz` — 970 rows, 16 columns (~53 KB).

| column | meaning |
|---|---|
| `coin_id` | internal coin id |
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

Adaptation of the Kaplan–Norton BSC to crypto (see our `CRYPTO_*_BSC_2026.md` reports):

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

## License

Data: **CC BY-NC 4.0** (see `LICENSE`). Code: MIT.

## Full dataset

The live API and the full archive (574,686 events 1994–2026 as of 29.12.2026, event-impact layer, α/F/M history) are
commercial — see [crypto-events-benchmark](https://github.com/Berlin0167/crypto-events-benchmark).
