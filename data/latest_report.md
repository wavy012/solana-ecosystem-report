# Solana Ecosystem Report
_Generated 2026-11-30T12:49:31+00:00_

## Anomalies

- No metric breached its threshold this run.

## Network performance

| Metric | Value |
|---|---|
| Current slot | 475,767,910 |
| Current epoch | 1,101 |
| Epoch progress | 31.46% |
| Avg TPS (recent) | 1,382.2 |
| Max TPS (recent) | 1,775.6 |
| Avg slot time | 213.83 ms |
| Cluster health | ok |

## Validator status

- Active validators: **651**
- Delinquent validators: **22**
- Delinquency rate: **3.27%**
- Total active stake: **424,590,317.02 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 17,113,554.67 | 4.031% | 0% |
| 2 | `CcaHc2L4…` | 15,968,004.66 | 3.761% | 7% |
| 3 | `3N7s9zXM…` | 12,444,055.32 | 2.931% | 0% |
| 4 | `8GbwASqd…` | 10,242,632.43 | 2.412% | 0% |
| 5 | `51JBzSTU…` | 9,942,747.51 | 2.342% | 10% |
| 6 | `CatzoSMU…` | 9,665,748.37 | 2.276% | 5% |
| 7 | `26pV97Ce…` | 9,227,821.47 | 2.173% | 7% |
| 8 | `9QU2QSxh…` | 8,053,541.74 | 1.897% | 7% |
| 9 | `DumiCKHV…` | 6,974,930.89 | 1.643% | 0% |
| 10 | `CvSb7wdQ…` | 6,742,339.89 | 1.588% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $71.19 |
| 24h price change | 1.14% |
| Market cap | $42,190,518,960.88462 |
| 24h volume | $2,188,216,196.0954657 |
| Solana TVL | $4,599,707,276 |
| TVL 24h change | 1.2% |
| DEX volume (24h) | $892,129,517.1600001 |
| Stablecoin supply | $12,916,104,773.560001 |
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