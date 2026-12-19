# Solana Ecosystem Report
_Generated 2026-12-19T07:25:01+00:00_

## Anomalies

- **[WARNING]** TPS drop: 1241.83 vs rolling baseline 1797.47 (-30.9%).
- **[WARNING]** Validator delinquency at 6.43% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 483,317,864 |
| Current epoch | 1,118 |
| Epoch progress | 79.14% |
| Avg TPS (recent) | 1,241.83 |
| Max TPS (recent) | 1,472.18 |
| Avg slot time | 217.1 ms |
| Cluster health | ok |

## Validator status

- Active validators: **640**
- Delinquent validators: **44**
- Delinquency rate: **6.43%**
- Total active stake: **413,000,497.43 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 16,545,408.45 | 4.006% | 7% |
| 2 | `he1iusun…` | 16,296,380.44 | 3.946% | 0% |
| 3 | `3N7s9zXM…` | 11,045,708.41 | 2.675% | 0% |
| 4 | `51JBzSTU…` | 10,323,789.67 | 2.5% | 10% |
| 5 | `8GbwASqd…` | 9,984,767.07 | 2.418% | 0% |
| 6 | `26pV97Ce…` | 9,219,284.79 | 2.232% | 7% |
| 7 | `CatzoSMU…` | 8,921,892.36 | 2.16% | 5% |
| 8 | `9QU2QSxh…` | 8,082,195.78 | 1.957% | 7% |
| 9 | `DumiCKHV…` | 6,932,650.05 | 1.679% | 0% |
| 10 | `DdCNGDpP…` | 6,523,885.36 | 1.58% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $60.19 |
| 24h price change | 8.25% |
| Market cap | $35,847,030,604.55997 |
| 24h volume | $3,488,072,892.67519 |
| Solana TVL | $4,071,105,850 |
| TVL 24h change | 4.16% |
| DEX volume (24h) | $1,071,488,246.6699998 |
| Stablecoin supply | $13,198,854,795.880001 |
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