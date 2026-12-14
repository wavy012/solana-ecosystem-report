# Solana Ecosystem Report
_Generated 2026-12-14T18:20:40+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 7.18% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 481,506,798 |
| Current epoch | 1,114 |
| Epoch progress | 59.91% |
| Avg TPS (recent) | 2,299.62 |
| Max TPS (recent) | 3,108.5 |
| Avg slot time | 216.61 ms |
| Cluster health | ok |

## Validator status

- Active validators: **633**
- Delinquent validators: **49**
- Delinquency rate: **7.18%**
- Total active stake: **414,590,812.91 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,457,490.1 | 3.97% | 0% |
| 2 | `CcaHc2L4…` | 16,351,296.55 | 3.944% | 7% |
| 3 | `3N7s9zXM…` | 11,114,373.68 | 2.681% | 0% |
| 4 | `51JBzSTU…` | 10,289,150.44 | 2.482% | 10% |
| 5 | `8GbwASqd…` | 9,972,248.16 | 2.405% | 0% |
| 6 | `26pV97Ce…` | 8,979,716.46 | 2.166% | 7% |
| 7 | `CatzoSMU…` | 8,868,351.66 | 2.139% | 5% |
| 8 | `9QU2QSxh…` | 8,055,888.65 | 1.943% | 7% |
| 9 | `DumiCKHV…` | 6,913,854.21 | 1.668% | 0% |
| 10 | `DdCNGDpP…` | 6,471,853.09 | 1.561% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $56.69 |
| 24h price change | -1.88% |
| Market cap | $33,694,358,005.56123 |
| 24h volume | $1,979,243,285.291571 |
| Solana TVL | $3,986,571,044 |
| TVL 24h change | -0.45% |
| DEX volume (24h) | $663,931,111.58 |
| Stablecoin supply | $13,391,324,405.18 |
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