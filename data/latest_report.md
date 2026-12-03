# Solana Ecosystem Report
_Generated 2026-12-03T18:58:55+00:00_

## Anomalies

- **[WARNING]** TPS spike: 2334.1 vs rolling baseline 1693.88 (37.8%).
- **[WARNING]** Validator delinquency at 5.2% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 477,080,056 |
| Current epoch | 1,104 |
| Epoch progress | 35.2% |
| Avg TPS (recent) | 2,334.1 |
| Max TPS (recent) | 2,880.72 |
| Avg slot time | 213.85 ms |
| Cluster health | ok |

## Validator status

- Active validators: **638**
- Delinquent validators: **35**
- Delinquency rate: **5.2%**
- Total active stake: **422,585,461.06 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,786,177.34 | 3.972% | 0% |
| 2 | `CcaHc2L4…` | 16,323,681.26 | 3.863% | 7% |
| 3 | `3N7s9zXM…` | 11,610,276.06 | 2.747% | 0% |
| 4 | `8GbwASqd…` | 10,147,348.91 | 2.401% | 0% |
| 5 | `51JBzSTU…` | 9,942,453.45 | 2.353% | 10% |
| 6 | `CatzoSMU…` | 9,623,622.82 | 2.277% | 5% |
| 7 | `26pV97Ce…` | 9,125,957.83 | 2.16% | 7% |
| 8 | `9QU2QSxh…` | 8,081,405.34 | 1.912% | 7% |
| 9 | `DumiCKHV…` | 6,950,320.44 | 1.645% | 0% |
| 10 | `CvSb7wdQ…` | 6,745,202.31 | 1.596% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $67.16 |
| 24h price change | -6.66% |
| Market cap | $39,820,595,758.65252 |
| 24h volume | $7,909,802,412.146843 |
| Solana TVL | $4,415,255,142 |
| TVL 24h change | -5.15% |
| DEX volume (24h) | $1,163,798,939.96 |
| Stablecoin supply | $12,831,154,897.15 |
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