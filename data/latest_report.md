# Solana Ecosystem Report
_Generated 2026-12-07T18:10:56+00:00_

## Anomalies

- **[CRITICAL]** TPS spike: 2988.65 vs rolling baseline 1859.44 (60.7%).
- **[WARNING]** Validator delinquency at 5.49% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 478,683,310 |
| Current epoch | 1,108 |
| Epoch progress | 6.32% |
| Avg TPS (recent) | 2,988.65 |
| Max TPS (recent) | 3,665.02 |
| Avg slot time | 212.99 ms |
| Cluster health | ok |

## Validator status

- Active validators: **637**
- Delinquent validators: **37**
- Delinquency rate: **5.49%**
- Total active stake: **414,556,238.96 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,274,243.41 | 3.926% | 0% |
| 2 | `CcaHc2L4…` | 16,182,802.06 | 3.904% | 7% |
| 3 | `3N7s9zXM…` | 11,051,685.43 | 2.666% | 0% |
| 4 | `8GbwASqd…` | 10,154,922.51 | 2.45% | 0% |
| 5 | `51JBzSTU…` | 10,081,223.46 | 2.432% | 10% |
| 6 | `26pV97Ce…` | 9,027,322.79 | 2.178% | 7% |
| 7 | `CatzoSMU…` | 8,860,042.93 | 2.137% | 5% |
| 8 | `9QU2QSxh…` | 7,932,067.84 | 1.913% | 7% |
| 9 | `DumiCKHV…` | 6,931,307.94 | 1.672% | 0% |
| 10 | `DdCNGDpP…` | 6,409,411.43 | 1.546% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $60.36 |
| 24h price change | -2.47% |
| Market cap | $35,840,802,734.22822 |
| 24h volume | $4,155,759,223.2288375 |
| Solana TVL | $4,131,951,670 |
| TVL 24h change | 3.56% |
| DEX volume (24h) | $1,201,280,813.4500003 |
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