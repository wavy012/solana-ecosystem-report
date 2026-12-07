# Solana Ecosystem Report
_Generated 2026-12-07T05:46:09+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 5.19% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 478,473,384 |
| Current epoch | 1,107 |
| Epoch progress | 57.73% |
| Avg TPS (recent) | 1,799.24 |
| Max TPS (recent) | 2,362.8 |
| Avg slot time | 213.18 ms |
| Cluster health | ok |

## Validator status

- Active validators: **639**
- Delinquent validators: **35**
- Delinquency rate: **5.19%**
- Total active stake: **415,666,810.1 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,274,084.16 | 3.915% | 0% |
| 2 | `CcaHc2L4…` | 16,122,930.01 | 3.879% | 7% |
| 3 | `3N7s9zXM…` | 11,313,098.23 | 2.722% | 0% |
| 4 | `8GbwASqd…` | 10,151,958.46 | 2.442% | 0% |
| 5 | `51JBzSTU…` | 10,030,193.98 | 2.413% | 10% |
| 6 | `26pV97Ce…` | 9,023,172.1 | 2.171% | 7% |
| 7 | `CatzoSMU…` | 8,846,835.16 | 2.128% | 5% |
| 8 | `9QU2QSxh…` | 7,926,475.22 | 1.907% | 7% |
| 9 | `DumiCKHV…` | 6,930,093.7 | 1.667% | 0% |
| 10 | `DdCNGDpP…` | 6,389,601.15 | 1.537% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $61.61 |
| 24h price change | 4.65% |
| Market cap | $36,583,392,330.51737 |
| 24h volume | $4,133,141,945.2461367 |
| Solana TVL | $4,140,749,309 |
| TVL 24h change | 3.78% |
| DEX volume (24h) | $1,729,372,367.4500003 |
| Stablecoin supply | $12,482,524,519.439999 |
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