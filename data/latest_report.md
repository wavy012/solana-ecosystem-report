# Solana Ecosystem Report
_Generated 2026-11-29T21:05:48+00:00_

## Anomalies

- **[WARNING]** TPS spike: 2254.27 vs rolling baseline 1682.88 (34.0%).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 475,503,179 |
| Current epoch | 1,100 |
| Epoch progress | 70.18% |
| Avg TPS (recent) | 2,254.27 |
| Max TPS (recent) | 3,379.8 |
| Avg slot time | 214.45 ms |
| Cluster health | ok |

## Validator status

- Active validators: **652**
- Delinquent validators: **18**
- Delinquency rate: **2.69%**
- Total active stake: **424,119,683.5 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,823,496.21 | 3.967% | 0% |
| 2 | `CcaHc2L4…` | 15,950,855.63 | 3.761% | 7% |
| 3 | `3N7s9zXM…` | 12,438,404.18 | 2.933% | 0% |
| 4 | `8GbwASqd…` | 10,241,092.46 | 2.415% | 0% |
| 5 | `51JBzSTU…` | 9,932,549.51 | 2.342% | 10% |
| 6 | `CatzoSMU…` | 9,634,648.54 | 2.272% | 5% |
| 7 | `26pV97Ce…` | 9,309,263.03 | 2.195% | 7% |
| 8 | `9QU2QSxh…` | 8,050,097.72 | 1.898% | 7% |
| 9 | `DumiCKHV…` | 6,973,944.57 | 1.644% | 0% |
| 10 | `CvSb7wdQ…` | 6,347,250.77 | 1.497% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $71.31 |
| 24h price change | 1.28% |
| Market cap | $42,247,515,949.92203 |
| 24h volume | $1,894,427,929.6027024 |
| Solana TVL | $4,605,185,596 |
| TVL 24h change | -0.14% |
| DEX volume (24h) | $806,618,363.7800001 |
| Stablecoin supply | $13,237,656,306.01 |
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