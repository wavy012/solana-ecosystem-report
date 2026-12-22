# Solana Ecosystem Report
_Generated 2026-12-22T00:55:23+00:00_

## Anomalies

- **[WARNING]** TPS spike: 2257.98 vs rolling baseline 1641.94 (37.5%).
- **[WARNING]** Validator delinquency at 6.98% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 484,407,747 |
| Current epoch | 1,121 |
| Epoch progress | 31.42% |
| Avg TPS (recent) | 2,257.98 |
| Max TPS (recent) | 3,086.82 |
| Avg slot time | 216.87 ms |
| Cluster health | ok |

## Validator status

- Active validators: **640**
- Delinquent validators: **48**
- Delinquency rate: **6.98%**
- Total active stake: **413,632,236.64 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 16,705,804.37 | 4.039% | 7% |
| 2 | `he1iusun…` | 16,293,659.34 | 3.939% | 0% |
| 3 | `3N7s9zXM…` | 11,068,163.92 | 2.676% | 0% |
| 4 | `51JBzSTU…` | 10,432,150.95 | 2.522% | 10% |
| 5 | `8GbwASqd…` | 9,988,495.79 | 2.415% | 0% |
| 6 | `26pV97Ce…` | 9,239,144.92 | 2.234% | 7% |
| 7 | `CatzoSMU…` | 8,932,400.49 | 2.16% | 5% |
| 8 | `9QU2QSxh…` | 8,104,878.64 | 1.959% | 7% |
| 9 | `DumiCKHV…` | 6,939,400.7 | 1.678% | 0% |
| 10 | `DdCNGDpP…` | 6,563,334.62 | 1.587% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $57.93 |
| 24h price change | -1.49% |
| Market cap | $34,535,282,498.04715 |
| 24h volume | $1,827,818,161.6138058 |
| Solana TVL | $3,954,383,138 |
| TVL 24h change | 0.07% |
| DEX volume (24h) | $934,106,998.99 |
| Stablecoin supply | $13,076,170,903.99 |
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