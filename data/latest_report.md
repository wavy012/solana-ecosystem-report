# Solana Ecosystem Report
_Generated 2026-12-11T15:37:18+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 6.19% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 480,255,036 |
| Current epoch | 1,111 |
| Epoch progress | 70.15% |
| Avg TPS (recent) | 2,214.54 |
| Max TPS (recent) | 3,029.6 |
| Avg slot time | 215.25 ms |
| Cluster health | ok |

## Validator status

- Active validators: **636**
- Delinquent validators: **42**
- Delinquency rate: **6.19%**
- Total active stake: **412,165,876.75 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,336,393.91 | 3.964% | 0% |
| 2 | `CcaHc2L4…` | 16,316,860.27 | 3.959% | 7% |
| 3 | `3N7s9zXM…` | 11,404,733.51 | 2.767% | 0% |
| 4 | `51JBzSTU…` | 10,173,284.09 | 2.468% | 10% |
| 5 | `8GbwASqd…` | 9,966,166.97 | 2.418% | 0% |
| 6 | `26pV97Ce…` | 8,978,084.54 | 2.178% | 7% |
| 7 | `CatzoSMU…` | 8,949,201.16 | 2.171% | 5% |
| 8 | `9QU2QSxh…` | 7,984,246.72 | 1.937% | 7% |
| 9 | `DumiCKHV…` | 6,909,490.34 | 1.676% | 0% |
| 10 | `DdCNGDpP…` | 6,449,306.97 | 1.565% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $56.38 |
| 24h price change | -4.63% |
| Market cap | $33,487,315,812.76299 |
| 24h volume | $2,308,858,601.2323337 |
| Solana TVL | $3,991,814,254 |
| TVL 24h change | -6.22% |
| DEX volume (24h) | $1,106,304,857.45 |
| Stablecoin supply | $13,247,320,419.41 |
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