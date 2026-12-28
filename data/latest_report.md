# Solana Ecosystem Report
_Generated 2026-12-28T18:00:21+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 7.79% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 487,088,192 |
| Current epoch | 1,127 |
| Epoch progress | 51.9% |
| Avg TPS (recent) | 2,056.93 |
| Max TPS (recent) | 2,785.33 |
| Avg slot time | 216.1 ms |
| Cluster health | ok |

## Validator status

- Active validators: **639**
- Delinquent validators: **54**
- Delinquency rate: **7.79%**
- Total active stake: **416,794,075.86 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 17,230,478.29 | 4.134% | 7% |
| 2 | `he1iusun…` | 16,299,721.51 | 3.911% | 0% |
| 3 | `3N7s9zXM…` | 11,346,919.08 | 2.722% | 0% |
| 4 | `51JBzSTU…` | 10,451,857.15 | 2.508% | 10% |
| 5 | `8GbwASqd…` | 9,886,366.37 | 2.372% | 0% |
| 6 | `26pV97Ce…` | 9,169,867.1 | 2.2% | 7% |
| 7 | `CatzoSMU…` | 8,970,865.06 | 2.152% | 5% |
| 8 | `9QU2QSxh…` | 8,156,651.97 | 1.957% | 7% |
| 9 | `DumiCKHV…` | 6,950,994.87 | 1.668% | 0% |
| 10 | `DdCNGDpP…` | 6,606,114.25 | 1.585% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $59.12 |
| 24h price change | -3.03% |
| Market cap | $35,276,756,895.91365 |
| 24h volume | $1,630,886,135.943779 |
| Solana TVL | $4,024,607,180 |
| TVL 24h change | -0.65% |
| DEX volume (24h) | $806,949,254.2300001 |
| Stablecoin supply | $12,891,616,303.960001 |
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