# Solana Ecosystem Report
_Generated 2026-12-12T07:58:38+00:00_

## Anomalies

- **[WARNING]** TPS drop: 1321.93 vs rolling baseline 1956.17 (-32.4%).
- **[WARNING]** Validator delinquency at 6.61% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 480,529,761 |
| Current epoch | 1,112 |
| Epoch progress | 33.74% |
| Avg TPS (recent) | 1,321.93 |
| Max TPS (recent) | 1,610.97 |
| Avg slot time | 213.15 ms |
| Cluster health | ok |

## Validator status

- Active validators: **636**
- Delinquent validators: **45**
- Delinquency rate: **6.61%**
- Total active stake: **414,695,850.95 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,346,657.81 | 3.942% | 0% |
| 2 | `CcaHc2L4…` | 16,329,427.0 | 3.938% | 7% |
| 3 | `3N7s9zXM…` | 11,401,710.3 | 2.749% | 0% |
| 4 | `51JBzSTU…` | 10,238,974.79 | 2.469% | 10% |
| 5 | `8GbwASqd…` | 9,968,108.63 | 2.404% | 0% |
| 6 | `26pV97Ce…` | 8,988,782.28 | 2.168% | 7% |
| 7 | `CatzoSMU…` | 8,928,114.18 | 2.153% | 5% |
| 8 | `9QU2QSxh…` | 7,985,454.84 | 1.926% | 7% |
| 9 | `DumiCKHV…` | 6,910,241.53 | 1.666% | 0% |
| 10 | `DdCNGDpP…` | 6,461,343.85 | 1.558% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $57.86 |
| 24h price change | 2.03% |
| Market cap | $34,386,233,244.773254 |
| 24h volume | $3,261,573,829.0421815 |
| Solana TVL | $4,019,047,038 |
| TVL 24h change | -0.23% |
| DEX volume (24h) | $1,110,788,663.98 |
| Stablecoin supply | $13,342,456,764.24 |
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