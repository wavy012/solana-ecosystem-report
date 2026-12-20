# Solana Ecosystem Report
_Generated 2026-12-20T03:16:17+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 7.15% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 483,648,255 |
| Current epoch | 1,119 |
| Epoch progress | 55.61% |
| Avg TPS (recent) | 1,344.62 |
| Max TPS (recent) | 2,104.37 |
| Avg slot time | 216.66 ms |
| Cluster health | ok |

## Validator status

- Active validators: **636**
- Delinquent validators: **49**
- Delinquency rate: **7.15%**
- Total active stake: **413,653,595.05 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 16,686,476.68 | 4.034% | 7% |
| 2 | `he1iusun…` | 16,304,189.46 | 3.942% | 0% |
| 3 | `3N7s9zXM…` | 11,059,334.58 | 2.674% | 0% |
| 4 | `51JBzSTU…` | 10,399,082.73 | 2.514% | 10% |
| 5 | `8GbwASqd…` | 9,986,323.7 | 2.414% | 0% |
| 6 | `26pV97Ce…` | 9,211,726.49 | 2.227% | 7% |
| 7 | `CatzoSMU…` | 8,952,954.06 | 2.164% | 5% |
| 8 | `9QU2QSxh…` | 8,085,030.9 | 1.955% | 7% |
| 9 | `DumiCKHV…` | 6,934,483.81 | 1.676% | 0% |
| 10 | `DdCNGDpP…` | 6,542,893.87 | 1.582% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $59.1 |
| 24h price change | -0.39% |
| Market cap | $35,217,014,185.79292 |
| 24h volume | $1,984,446,740.7067485 |
| Solana TVL | $4,067,666,041 |
| TVL 24h change | 0.98% |
| DEX volume (24h) | $915,496,950.72 |
| Stablecoin supply | $13,198,918,587.79 |
| Median tx fee | — |
| Est. REV / block | $— |

## Ecosystem growth

- Tokenized equities volume: —
- Daily active addresses: —

> Both metrics require either a Dune Analytics API key tied to a specific dashboard, or a paid indexer — no keyless public endpoint currently covers Solana-wide tokenized RWA volume or unique daily active addresses. See README for how to wire in a Dune API key if you have one.

## Upcoming upgrades & developments

- **Alpenglow** — _In community review / staged rollout_ — Proposed consensus overhaul (Votor + Rotor) targeting ~100-150ms finality, replacing PoH/Tower BFT.
- **SIMD-0225 (Alpenglow governance proposal)** — _Tracking validator vote_ — On-chain validator vote to approve the Alpenglow consensus change.
- **Fee market / SIMD proposals** — _Varies — check solana.com/news for the latest_ — Ongoing proposals adjusting local fee markets and priority fee mechanics.

## Sources unavailable this run

- `demo_address_balance`: RPC error calling getBalance: {'code': -32602, 'message': 'Invalid param: WrongSize'}
- `demo_address_recent_signatures`: RPC error calling getSignaturesForAddress: {'code': -32602, 'message': 'Invalid param: WrongSize'}
- `sample_block`: RPC error calling getBlock: {'code': -32015, 'message': 'Transaction version (1) is not supported by the requesting client. Please try the request again with the following configuration parameter: "maxSupportedTransactionVersion": 1'}

---
_Generated automatically by the Solana Ecosystem Report pipeline. Data sources: Solana public RPC, DeFiLlama, CoinGecko._