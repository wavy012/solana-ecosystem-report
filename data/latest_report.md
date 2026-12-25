# Solana Ecosystem Report
_Generated 2026-12-25T07:33:47+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 7.25% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 485,715,406 |
| Current epoch | 1,124 |
| Epoch progress | 34.12% |
| Avg TPS (recent) | 1,366.03 |
| Max TPS (recent) | 1,973.85 |
| Avg slot time | 217.0 ms |
| Cluster health | ok |

## Validator status

- Active validators: **640**
- Delinquent validators: **50**
- Delinquency rate: **7.25%**
- Total active stake: **416,606,915.77 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 17,203,128.82 | 4.129% | 7% |
| 2 | `he1iusun…` | 16,288,386.54 | 3.91% | 0% |
| 3 | `3N7s9zXM…` | 11,112,926.42 | 2.667% | 0% |
| 4 | `51JBzSTU…` | 10,463,896.6 | 2.512% | 10% |
| 5 | `8GbwASqd…` | 9,881,856.48 | 2.372% | 0% |
| 6 | `26pV97Ce…` | 9,248,953.9 | 2.22% | 7% |
| 7 | `CatzoSMU…` | 8,931,338.23 | 2.144% | 5% |
| 8 | `9QU2QSxh…` | 8,139,604.24 | 1.954% | 7% |
| 9 | `DumiCKHV…` | 6,950,743.34 | 1.668% | 0% |
| 10 | `DdCNGDpP…` | 6,587,476.68 | 1.581% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $61.41 |
| 24h price change | 2.94% |
| Market cap | $36,652,454,663.64845 |
| 24h volume | $2,966,691,620.5839667 |
| Solana TVL | $4,109,928,048 |
| TVL 24h change | 2.22% |
| DEX volume (24h) | $1,385,873,471.1 |
| Stablecoin supply | $13,122,083,780.380001 |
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