# Solana Ecosystem Report
_Generated 2026-12-02T17:12:02+00:00_

## Anomalies

- No metric breached its threshold this run.

## Network performance

| Metric | Value |
|---|---|
| Current slot | 476,647,852 |
| Current epoch | 1,103 |
| Epoch progress | 35.15% |
| Avg TPS (recent) | 2,124.84 |
| Max TPS (recent) | 2,925.4 |
| Avg slot time | 215.18 ms |
| Cluster health | ok |

## Validator status

- Active validators: **644**
- Delinquent validators: **29**
- Delinquency rate: **4.31%**
- Total active stake: **424,455,994.5 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,834,059.14 | 3.966% | 0% |
| 2 | `CcaHc2L4…` | 16,049,454.96 | 3.781% | 7% |
| 3 | `3N7s9zXM…` | 11,641,379.89 | 2.743% | 0% |
| 4 | `8GbwASqd…` | 10,145,838.05 | 2.39% | 0% |
| 5 | `51JBzSTU…` | 9,932,152.34 | 2.34% | 10% |
| 6 | `CatzoSMU…` | 9,623,223.33 | 2.267% | 5% |
| 7 | `26pV97Ce…` | 9,175,403.11 | 2.162% | 7% |
| 8 | `9QU2QSxh…` | 8,077,603.16 | 1.903% | 7% |
| 9 | `DumiCKHV…` | 6,977,213.55 | 1.644% | 0% |
| 10 | `CvSb7wdQ…` | 6,744,355.13 | 1.589% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $72.16 |
| 24h price change | -1.61% |
| Market cap | $42,764,401,417.85747 |
| 24h volume | $2,270,663,096.499372 |
| Solana TVL | $4,628,267,846 |
| TVL 24h change | -0.23% |
| DEX volume (24h) | $1,314,445,291.3400002 |
| Stablecoin supply | $12,884,684,944.11 |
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