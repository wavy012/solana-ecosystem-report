# Solana Ecosystem Report
_Generated 2026-12-09T03:58:52+00:00_

## Anomalies

- **[WARNING]** TPS drop: 1347.2 vs rolling baseline 1981.01 (-32.0%).
- **[WARNING]** Validator delinquency at 5.64% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 479,253,165 |
| Current epoch | 1,109 |
| Epoch progress | 38.23% |
| Avg TPS (recent) | 1,347.2 |
| Max TPS (recent) | 1,877.88 |
| Avg slot time | 212.35 ms |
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
| SOL price | $59.48 |
| 24h price change | 0.29% |
| Market cap | $35,322,073,624.68707 |
| 24h volume | $2,551,727,660.994359 |
| Solana TVL | $4,128,312,704 |
| TVL 24h change | 0.46% |
| DEX volume (24h) | $1,211,550,350.04 |
| Stablecoin supply | $13,533,489,106.48 |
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