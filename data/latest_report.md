# Solana Ecosystem Report
_Generated 2026-12-26T00:48:55+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 7.81% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 486,002,638 |
| Current epoch | 1,125 |
| Epoch progress | 0.61% |
| Avg TPS (recent) | 1,952.21 |
| Max TPS (recent) | 2,710.18 |
| Avg slot time | 215.73 ms |
| Cluster health | ok |

## Validator status

- Active validators: **637**
- Delinquent validators: **54**
- Delinquency rate: **7.81%**
- Total active stake: **416,799,548.16 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 17,201,335.32 | 4.127% | 7% |
| 2 | `he1iusun…` | 16,294,941.39 | 3.91% | 0% |
| 3 | `3N7s9zXM…` | 11,146,121.95 | 2.674% | 0% |
| 4 | `51JBzSTU…` | 10,434,028.09 | 2.503% | 10% |
| 5 | `8GbwASqd…` | 9,883,305.08 | 2.371% | 0% |
| 6 | `26pV97Ce…` | 9,060,603.39 | 2.174% | 7% |
| 7 | `CatzoSMU…` | 8,942,295.23 | 2.145% | 5% |
| 8 | `9QU2QSxh…` | 8,147,841.03 | 1.955% | 7% |
| 9 | `DumiCKHV…` | 6,949,443.29 | 1.667% | 0% |
| 10 | `DdCNGDpP…` | 6,595,915.28 | 1.583% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $61.27 |
| 24h price change | -0.03% |
| Market cap | $36,552,444,932.53875 |
| 24h volume | $2,067,333,055.7601185 |
| Solana TVL | $4,106,942,570 |
| TVL 24h change | 2.15% |
| DEX volume (24h) | $1,337,570,703.83 |
| Stablecoin supply | $13,122,083,780.380001 |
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