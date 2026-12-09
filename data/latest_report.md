# Solana Ecosystem Report
_Generated 2026-12-09T17:43:59+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 5.64% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 479,485,000 |
| Current epoch | 1,109 |
| Epoch progress | 91.9% |
| Avg TPS (recent) | 1,989.53 |
| Max TPS (recent) | 2,489.47 |
| Avg slot time | 214.48 ms |
| Cluster health | ok |

## Validator status

- Active validators: **636**
- Delinquent validators: **38**
- Delinquency rate: **5.64%**
- Total active stake: **412,795,474.63 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,257,790.43 | 3.938% | 0% |
| 2 | `CcaHc2L4…` | 16,202,295.93 | 3.925% | 7% |
| 3 | `3N7s9zXM…` | 11,349,122.58 | 2.749% | 0% |
| 4 | `51JBzSTU…` | 10,218,770.21 | 2.476% | 10% |
| 5 | `8GbwASqd…` | 10,157,192.36 | 2.461% | 0% |
| 6 | `26pV97Ce…` | 9,023,233.39 | 2.186% | 7% |
| 7 | `CatzoSMU…` | 8,889,432.5 | 2.153% | 5% |
| 8 | `9QU2QSxh…` | 7,941,889.65 | 1.924% | 7% |
| 9 | `DumiCKHV…` | 7,033,698.69 | 1.704% | 0% |
| 10 | `DdCNGDpP…` | 6,421,685.42 | 1.556% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $61.81 |
| 24h price change | 3.63% |
| Market cap | $36,715,857,510.41471 |
| 24h volume | $3,020,083,179.682462 |
| Solana TVL | $4,353,450,208 |
| TVL 24h change | 5.95% |
| DEX volume (24h) | $1,036,976,771.0400001 |
| Stablecoin supply | $13,533,489,355.68 |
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