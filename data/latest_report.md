# Solana Ecosystem Report
_Generated 2026-12-27T20:52:03+00:00_

## Anomalies

- **[WARNING]** TPS spike: 2746.1 vs rolling baseline 1782.2 (54.1%).
- **[WARNING]** Validator delinquency at 7.67% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 486,736,544 |
| Current epoch | 1,126 |
| Epoch progress | 70.5% |
| Avg TPS (recent) | 2,746.1 |
| Max TPS (recent) | 4,032.02 |
| Avg slot time | 215.73 ms |
| Cluster health | ok |

## Validator status

- Active validators: **638**
- Delinquent validators: **53**
- Delinquency rate: **7.67%**
- Total active stake: **415,765,459.11 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 17,221,211.48 | 4.142% | 7% |
| 2 | `he1iusun…` | 16,295,509.83 | 3.919% | 0% |
| 3 | `3N7s9zXM…` | 11,154,318.96 | 2.683% | 0% |
| 4 | `51JBzSTU…` | 10,445,422.74 | 2.512% | 10% |
| 5 | `8GbwASqd…` | 9,884,767.57 | 2.377% | 0% |
| 6 | `26pV97Ce…` | 9,065,284.67 | 2.18% | 7% |
| 7 | `CatzoSMU…` | 8,966,481.08 | 2.157% | 5% |
| 8 | `9QU2QSxh…` | 8,154,256.12 | 1.961% | 7% |
| 9 | `DumiCKHV…` | 6,950,402.84 | 1.672% | 0% |
| 10 | `DdCNGDpP…` | 6,600,847.72 | 1.588% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $60.62 |
| 24h price change | 0.64% |
| Market cap | $36,169,411,804.95426 |
| 24h volume | $1,139,056,626.6916525 |
| Solana TVL | $4,102,145,734 |
| TVL 24h change | -0.11% |
| DEX volume (24h) | $908,110,209.4 |
| Stablecoin supply | $13,000,591,527.26 |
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