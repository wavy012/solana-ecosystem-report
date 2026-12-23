# Solana Ecosystem Report
_Generated 2026-12-23T20:50:35+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 7.25% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 485,138,035 |
| Current epoch | 1,123 |
| Epoch progress | 0.47% |
| Avg TPS (recent) | 2,054.04 |
| Max TPS (recent) | 2,528.02 |
| Avg slot time | 215.57 ms |
| Cluster health | ok |

## Validator status

- Active validators: **640**
- Delinquent validators: **50**
- Delinquency rate: **7.25%**
- Total active stake: **416,202,154.94 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 16,735,593.77 | 4.021% | 7% |
| 2 | `he1iusun…` | 16,308,047.44 | 3.918% | 0% |
| 3 | `3N7s9zXM…` | 11,091,278.5 | 2.665% | 0% |
| 4 | `51JBzSTU…` | 10,473,619.1 | 2.516% | 10% |
| 5 | `8GbwASqd…` | 9,878,025.84 | 2.373% | 0% |
| 6 | `26pV97Ce…` | 9,256,039.44 | 2.224% | 7% |
| 7 | `CatzoSMU…` | 8,923,483.25 | 2.144% | 5% |
| 8 | `9QU2QSxh…` | 8,127,460.17 | 1.953% | 7% |
| 9 | `DumiCKHV…` | 6,950,411.75 | 1.67% | 0% |
| 10 | `DdCNGDpP…` | 6,576,669.34 | 1.58% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $59.42 |
| 24h price change | 0.09% |
| Market cap | $35,442,743,184.85082 |
| 24h volume | $3,679,460,798.952975 |
| Solana TVL | $4,015,524,694 |
| TVL 24h change | 1.59% |
| DEX volume (24h) | $1,448,221,498.38 |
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