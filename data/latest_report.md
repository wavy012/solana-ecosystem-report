# Solana Ecosystem Report
_Generated 2026-12-29T17:39:31+00:00_

## Anomalies

- **[CRITICAL]** TPS spike: 3038.09 vs rolling baseline 1869.38 (62.5%).
- **[WARNING]** Validator delinquency at 8.08% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 487,481,146 |
| Current epoch | 1,128 |
| Epoch progress | 42.86% |
| Avg TPS (recent) | 3,038.09 |
| Max TPS (recent) | 3,949.48 |
| Avg slot time | 216.36 ms |
| Cluster health | ok |

## Validator status

- Active validators: **637**
- Delinquent validators: **56**
- Delinquency rate: **8.08%**
- Total active stake: **416,325,776.3 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 17,226,893.22 | 4.138% | 7% |
| 2 | `he1iusun…` | 16,290,300.26 | 3.913% | 0% |
| 3 | `3N7s9zXM…` | 11,608,982.0 | 2.788% | 0% |
| 4 | `51JBzSTU…` | 10,514,676.52 | 2.526% | 10% |
| 5 | `8GbwASqd…` | 9,888,437.02 | 2.375% | 0% |
| 6 | `26pV97Ce…` | 9,174,047.26 | 2.204% | 7% |
| 7 | `CatzoSMU…` | 9,050,842.02 | 2.174% | 5% |
| 8 | `9QU2QSxh…` | 8,165,233.4 | 1.961% | 7% |
| 9 | `DumiCKHV…` | 6,955,105.55 | 1.671% | 0% |
| 10 | `DdCNGDpP…` | 6,605,505.46 | 1.587% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $59.53 |
| 24h price change | 0.88% |
| Market cap | $35,530,925,823.840454 |
| 24h volume | $1,350,847,762.555927 |
| Solana TVL | $4,054,591,686 |
| TVL 24h change | 0.43% |
| DEX volume (24h) | $1,209,024,542.56 |
| Stablecoin supply | $12,958,330,056.91 |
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