# Solana Ecosystem Report
_Generated 2026-12-28T07:16:08+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 7.94% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 486,909,671 |
| Current epoch | 1,127 |
| Epoch progress | 10.57% |
| Avg TPS (recent) | 2,178.09 |
| Max TPS (recent) | 3,429.25 |
| Avg slot time | 216.14 ms |
| Cluster health | ok |

## Validator status

- Active validators: **638**
- Delinquent validators: **55**
- Delinquency rate: **7.94%**
- Total active stake: **416,794,075.86 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 17,230,478.29 | 4.134% | 7% |
| 2 | `he1iusun…` | 16,299,721.51 | 3.911% | 0% |
| 3 | `3N7s9zXM…` | 11,346,919.08 | 2.722% | 0% |
| 4 | `51JBzSTU…` | 10,451,857.15 | 2.508% | 10% |
| 5 | `8GbwASqd…` | 9,886,366.37 | 2.372% | 0% |
| 6 | `26pV97Ce…` | 9,169,867.1 | 2.2% | 7% |
| 7 | `CatzoSMU…` | 8,970,865.06 | 2.152% | 5% |
| 8 | `9QU2QSxh…` | 8,156,651.97 | 1.957% | 7% |
| 9 | `DumiCKHV…` | 6,950,994.87 | 1.668% | 0% |
| 10 | `DdCNGDpP…` | 6,606,114.25 | 1.585% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $58.33 |
| 24h price change | -3.11% |
| Market cap | $34,807,408,011.24642 |
| 24h volume | $1,496,784,799.1537406 |
| Solana TVL | $4,030,131,126 |
| TVL 24h change | -0.52% |
| DEX volume (24h) | $767,681,214.2300001 |
| Stablecoin supply | $12,891,616,303.960001 |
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