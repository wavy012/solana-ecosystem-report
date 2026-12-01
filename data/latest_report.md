# Solana Ecosystem Report
_Generated 2026-12-01T21:48:45+00:00_

## Anomalies

- No metric breached its threshold this run.

## Network performance

| Metric | Value |
|---|---|
| Current slot | 476,322,393 |
| Current epoch | 1,102 |
| Epoch progress | 59.81% |
| Avg TPS (recent) | 1,784.18 |
| Max TPS (recent) | 2,600.03 |
| Avg slot time | 214.61 ms |
| Cluster health | ok |

## Validator status

- Active validators: **647**
- Delinquent validators: **26**
- Delinquency rate: **3.86%**
- Total active stake: **423,074,741.33 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,824,277.55 | 3.977% | 0% |
| 2 | `CcaHc2L4…` | 16,023,997.25 | 3.788% | 7% |
| 3 | `3N7s9zXM…` | 11,718,694.45 | 2.77% | 0% |
| 4 | `8GbwASqd…` | 10,144,356.27 | 2.398% | 0% |
| 5 | `51JBzSTU…` | 9,949,987.76 | 2.352% | 10% |
| 6 | `CatzoSMU…` | 9,630,848.07 | 2.276% | 5% |
| 7 | `26pV97Ce…` | 9,171,707.11 | 2.168% | 7% |
| 8 | `9QU2QSxh…` | 8,054,970.8 | 1.904% | 7% |
| 9 | `DumiCKHV…` | 6,976,303.83 | 1.649% | 0% |
| 10 | `CvSb7wdQ…` | 6,743,436.46 | 1.594% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $73.18 |
| 24h price change | 2.86% |
| Market cap | $43,369,155,923.42779 |
| 24h volume | $2,593,091,199.6643624 |
| Solana TVL | $4,701,134,479 |
| TVL 24h change | 2.46% |
| DEX volume (24h) | $1,238,894,540.74 |
| Stablecoin supply | $12,865,088,850.98 |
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