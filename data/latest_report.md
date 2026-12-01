# Solana Ecosystem Report
_Generated 2026-12-01T03:27:42+00:00_

## Anomalies

- No metric breached its threshold this run.

## Network performance

| Metric | Value |
|---|---|
| Current slot | 476,013,959 |
| Current epoch | 1,101 |
| Epoch progress | 88.42% |
| Avg TPS (recent) | 1,690.53 |
| Max TPS (recent) | 2,173.35 |
| Avg slot time | 213.8 ms |
| Cluster health | ok |

## Validator status

- Active validators: **650**
- Delinquent validators: **23**
- Delinquency rate: **3.42%**
- Total active stake: **424,590,317.02 SOL**
- Median commission: **5.0%**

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
| SOL price | $73.72 |
| 24h price change | 2.36% |
| Market cap | $43,685,924,045.56226 |
| 24h volume | $2,459,481,621.00107 |
| Solana TVL | $4,637,862,240 |
| TVL 24h change | 1.17% |
| DEX volume (24h) | $1,082,191,890.74 |
| Stablecoin supply | $12,896,555,740.41 |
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