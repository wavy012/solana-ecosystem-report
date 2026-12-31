# Solana Ecosystem Report
_Generated 2026-12-31T15:11:17+00:00_

## Anomalies

- **[WARNING]** TPS spike: 3099.33 vs rolling baseline 2155.01 (43.8%).
- **[WARNING]** Validator delinquency at 8.08% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 488,238,870 |
| Current epoch | 1,130 |
| Epoch progress | 18.26% |
| Avg TPS (recent) | 3,099.33 |
| Max TPS (recent) | 4,105.93 |
| Avg slot time | 216.83 ms |
| Cluster health | ok |

## Validator status

- Active validators: **637**
- Delinquent validators: **56**
- Delinquency rate: **8.08%**
- Total active stake: **416,529,036.36 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 17,295,941.51 | 4.152% | 7% |
| 2 | `he1iusun…` | 16,157,163.5 | 3.879% | 0% |
| 3 | `3N7s9zXM…` | 11,533,974.44 | 2.769% | 0% |
| 4 | `51JBzSTU…` | 10,440,317.14 | 2.507% | 10% |
| 5 | `8GbwASqd…` | 9,892,609.07 | 2.375% | 0% |
| 6 | `26pV97Ce…` | 9,207,545.88 | 2.211% | 7% |
| 7 | `CatzoSMU…` | 8,909,569.97 | 2.139% | 5% |
| 8 | `9QU2QSxh…` | 8,202,424.14 | 1.969% | 7% |
| 9 | `DumiCKHV…` | 6,957,717.9 | 1.67% | 0% |
| 10 | `DdCNGDpP…` | 6,614,212.51 | 1.588% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $61.17 |
| 24h price change | 1.28% |
| Market cap | $36,509,388,943.76044 |
| 24h volume | $3,118,420,267.1301947 |
| Solana TVL | $3,943,809,850 |
| TVL 24h change | -3.31% |
| DEX volume (24h) | $1,249,933,797.01 |
| Stablecoin supply | $12,844,214,761.23 |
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