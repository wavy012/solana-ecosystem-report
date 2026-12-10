# Solana Ecosystem Report
_Generated 2026-12-10T07:17:33+00:00_

## Anomalies

- **[WARNING]** TPS drop: 1204.83 vs rolling baseline 1931.5 (-37.6%).
- **[WARNING]** Validator delinquency at 6.22% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 479,712,480 |
| Current epoch | 1,110 |
| Epoch progress | 44.56% |
| Avg TPS (recent) | 1,204.83 |
| Max TPS (recent) | 1,536.43 |
| Avg slot time | 214.15 ms |
| Cluster health | ok |

## Validator status

- Active validators: **633**
- Delinquent validators: **42**
- Delinquency rate: **6.22%**
- Total active stake: **413,706,092.13 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,329,807.64 | 3.947% | 0% |
| 2 | `CcaHc2L4…` | 16,203,185.07 | 3.917% | 7% |
| 3 | `3N7s9zXM…` | 11,479,219.5 | 2.775% | 0% |
| 4 | `51JBzSTU…` | 10,197,784.44 | 2.465% | 10% |
| 5 | `8GbwASqd…` | 10,103,111.45 | 2.442% | 0% |
| 6 | `26pV97Ce…` | 8,931,991.63 | 2.159% | 7% |
| 7 | `CatzoSMU…` | 8,901,116.82 | 2.152% | 5% |
| 8 | `9QU2QSxh…` | 7,947,829.22 | 1.921% | 7% |
| 9 | `DumiCKHV…` | 7,006,837.42 | 1.694% | 0% |
| 10 | `DdCNGDpP…` | 6,438,150.94 | 1.556% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $60.8 |
| 24h price change | 1.03% |
| Market cap | $36,112,899,962.56387 |
| 24h volume | $4,002,857,244.030741 |
| Solana TVL | $4,343,627,914 |
| TVL 24h change | 5.71% |
| DEX volume (24h) | $1,036,986,871.0400001 |
| Stablecoin supply | $13,746,754,993.93 |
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