# Solana Ecosystem Report
_Generated 2026-12-15T14:16:25+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 6.89% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 481,837,122 |
| Current epoch | 1,115 |
| Epoch progress | 36.37% |
| Avg TPS (recent) | 1,378.33 |
| Max TPS (recent) | 1,766.27 |
| Avg slot time | 217.08 ms |
| Cluster health | ok |

## Validator status

- Active validators: **635**
- Delinquent validators: **47**
- Delinquency rate: **6.89%**
- Total active stake: **414,872,772.68 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 16,495,181.54 | 3.976% | 7% |
| 2 | `he1iusun…` | 16,378,457.32 | 3.948% | 0% |
| 3 | `3N7s9zXM…` | 11,161,810.84 | 2.69% | 0% |
| 4 | `51JBzSTU…` | 10,337,340.46 | 2.492% | 10% |
| 5 | `8GbwASqd…` | 9,973,180.87 | 2.404% | 0% |
| 6 | `26pV97Ce…` | 9,154,687.31 | 2.207% | 7% |
| 7 | `CatzoSMU…` | 8,879,307.3 | 2.14% | 5% |
| 8 | `9QU2QSxh…` | 8,071,576.95 | 1.946% | 7% |
| 9 | `DumiCKHV…` | 6,919,730.0 | 1.668% | 0% |
| 10 | `DdCNGDpP…` | 6,454,111.84 | 1.556% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $55.88 |
| 24h price change | -3.03% |
| Market cap | $33,280,240,318.601303 |
| 24h volume | $2,947,068,455.087556 |
| Solana TVL | $3,905,112,653 |
| TVL 24h change | -2.54% |
| DEX volume (24h) | $972,037,112.11 |
| Stablecoin supply | $13,223,033,681.689999 |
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