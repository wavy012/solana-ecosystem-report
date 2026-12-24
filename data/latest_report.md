# Solana Ecosystem Report
_Generated 2026-12-24T15:20:06+00:00_

## Anomalies

- **[WARNING]** TPS spike: 2400.75 vs rolling baseline 1722.73 (39.4%).
- **[WARNING]** Validator delinquency at 7.25% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 485,445,529 |
| Current epoch | 1,123 |
| Epoch progress | 71.65% |
| Avg TPS (recent) | 2,400.75 |
| Max TPS (recent) | 3,057.42 |
| Avg slot time | 217.68 ms |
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
| SOL price | $61.47 |
| 24h price change | 5.68% |
| Market cap | $36,714,519,431.252014 |
| 24h volume | $2,682,637,351.630829 |
| Solana TVL | $4,078,313,797 |
| TVL 24h change | 1.27% |
| DEX volume (24h) | $1,244,080,667.71 |
| Stablecoin supply | $12,976,785,932.1 |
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