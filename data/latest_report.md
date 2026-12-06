# Solana Ecosystem Report
_Generated 2026-12-06T08:27:53+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 5.34% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 478,114,087 |
| Current epoch | 1,106 |
| Epoch progress | 74.56% |
| Avg TPS (recent) | 1,377.08 |
| Max TPS (recent) | 1,927.28 |
| Avg slot time | 213.58 ms |
| Cluster health | ok |

## Validator status

- Active validators: **638**
- Delinquent validators: **36**
- Delinquency rate: **5.34%**
- Total active stake: **416,118,878.33 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,348,281.47 | 3.929% | 0% |
| 2 | `CcaHc2L4…` | 16,113,944.76 | 3.872% | 7% |
| 3 | `3N7s9zXM…` | 11,313,499.25 | 2.719% | 0% |
| 4 | `8GbwASqd…` | 10,150,719.04 | 2.439% | 0% |
| 5 | `51JBzSTU…` | 10,001,630.23 | 2.404% | 10% |
| 6 | `26pV97Ce…` | 9,016,645.79 | 2.167% | 7% |
| 7 | `CatzoSMU…` | 8,863,798.0 | 2.13% | 5% |
| 8 | `9QU2QSxh…` | 7,924,551.75 | 1.904% | 7% |
| 9 | `DumiCKHV…` | 6,929,094.58 | 1.665% | 0% |
| 10 | `DdCNGDpP…` | 6,367,829.91 | 1.53% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $59.08 |
| 24h price change | 2.89% |
| Market cap | $35,039,753,589.69108 |
| 24h volume | $7,046,094,608.810519 |
| Solana TVL | $4,017,106,926 |
| TVL 24h change | 1.54% |
| DEX volume (24h) | $2,261,411,097.5600004 |
| Stablecoin supply | $12,367,180,881.66 |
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