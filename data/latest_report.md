# Solana Ecosystem Report
_Generated 2026-12-20T23:00:20+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 6.7% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 483,976,621 |
| Current epoch | 1,120 |
| Epoch progress | 31.63% |
| Avg TPS (recent) | 1,585.21 |
| Max TPS (recent) | 2,838.62 |
| Avg slot time | 216.46 ms |
| Cluster health | ok |

## Validator status

- Active validators: **641**
- Delinquent validators: **46**
- Delinquency rate: **6.7%**
- Total active stake: **413,469,220.66 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 16,693,079.8 | 4.037% | 7% |
| 2 | `he1iusun…` | 16,293,916.17 | 3.941% | 0% |
| 3 | `3N7s9zXM…` | 11,080,302.85 | 2.68% | 0% |
| 4 | `51JBzSTU…` | 10,425,376.95 | 2.521% | 10% |
| 5 | `8GbwASqd…` | 9,986,984.1 | 2.415% | 0% |
| 6 | `26pV97Ce…` | 9,214,015.71 | 2.228% | 7% |
| 7 | `CatzoSMU…` | 8,955,737.46 | 2.166% | 5% |
| 8 | `9QU2QSxh…` | 8,065,415.07 | 1.951% | 7% |
| 9 | `DumiCKHV…` | 6,935,058.65 | 1.677% | 0% |
| 10 | `DdCNGDpP…` | 6,553,987.31 | 1.585% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $58.64 |
| 24h price change | -2.58% |
| Market cap | $34,940,439,948.38476 |
| 24h volume | $1,787,334,575.5290198 |
| Solana TVL | $4,049,424,440 |
| TVL 24h change | 0.52% |
| DEX volume (24h) | $855,186,004.72 |
| Stablecoin supply | $13,198,918,587.79 |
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