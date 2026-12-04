# Solana Ecosystem Report
_Generated 2026-12-04T18:37:28+00:00_

## Anomalies

- **[CRITICAL]** TPS spike: 2840.68 vs rolling baseline 1667.77 (70.3%).
- **[WARNING]** Validator delinquency at 5.35% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 477,477,069 |
| Current epoch | 1,105 |
| Epoch progress | 27.1% |
| Avg TPS (recent) | 2,840.68 |
| Max TPS (recent) | 3,576.68 |
| Avg slot time | 214.26 ms |
| Cluster health | ok |

## Validator status

- Active validators: **637**
- Delinquent validators: **36**
- Delinquency rate: **5.35%**
- Total active stake: **420,381,217.02 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,534,505.1 | 3.933% | 0% |
| 2 | `CcaHc2L4…` | 15,961,737.2 | 3.797% | 7% |
| 3 | `3N7s9zXM…` | 11,618,887.21 | 2.764% | 0% |
| 4 | `8GbwASqd…` | 10,148,857.5 | 2.414% | 0% |
| 5 | `51JBzSTU…` | 9,955,169.95 | 2.368% | 10% |
| 6 | `26pV97Ce…` | 9,122,521.51 | 2.17% | 7% |
| 7 | `CatzoSMU…` | 8,883,101.9 | 2.113% | 5% |
| 8 | `9QU2QSxh…` | 8,082,522.23 | 1.923% | 7% |
| 9 | `DumiCKHV…` | 6,950,724.91 | 1.653% | 0% |
| 10 | `CvSb7wdQ…` | 6,473,753.79 | 1.54% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $63.18 |
| 24h price change | -5.47% |
| Market cap | $37,536,444,796.87386 |
| 24h volume | $5,981,704,713.360841 |
| Solana TVL | $4,305,666,752 |
| TVL 24h change | -6.76% |
| DEX volume (24h) | $2,532,778,955.67 |
| Stablecoin supply | $12,207,140,542.080002 |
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