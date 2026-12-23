# Solana Ecosystem Report
_Generated 2026-12-23T07:34:00+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 7.1% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 484,916,982 |
| Current epoch | 1,122 |
| Epoch progress | 49.3% |
| Avg TPS (recent) | 1,373.5 |
| Max TPS (recent) | 1,710.35 |
| Avg slot time | 216.77 ms |
| Cluster health | ok |

## Validator status

- Active validators: **641**
- Delinquent validators: **49**
- Delinquency rate: **7.1%**
- Total active stake: **416,281,809.47 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 16,724,183.07 | 4.018% | 7% |
| 2 | `he1iusun…` | 16,297,726.99 | 3.915% | 0% |
| 3 | `3N7s9zXM…` | 11,071,957.04 | 2.66% | 0% |
| 4 | `51JBzSTU…` | 10,439,982.95 | 2.508% | 10% |
| 5 | `8GbwASqd…` | 9,876,489.36 | 2.373% | 0% |
| 6 | `26pV97Ce…` | 9,256,642.44 | 2.224% | 7% |
| 7 | `CatzoSMU…` | 8,918,133.13 | 2.142% | 5% |
| 8 | `9QU2QSxh…` | 8,112,295.94 | 1.949% | 7% |
| 9 | `DumiCKHV…` | 6,942,384.35 | 1.668% | 0% |
| 10 | `DdCNGDpP…` | 6,544,999.02 | 1.572% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $58.94 |
| 24h price change | 3.61% |
| Market cap | $35,162,148,660.51172 |
| 24h volume | $3,570,210,332.603044 |
| Solana TVL | $3,994,235,137 |
| TVL 24h change | 1.05% |
| DEX volume (24h) | $1,256,033,108.38 |
| Stablecoin supply | $13,096,672,040.06 |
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