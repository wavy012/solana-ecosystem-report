# Solana Ecosystem Report
_Generated 2026-12-16T07:05:00+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 6.89% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 482,115,746 |
| Current epoch | 1,116 |
| Epoch progress | 0.87% |
| Avg TPS (recent) | 1,681.49 |
| Max TPS (recent) | 8,035.18 |
| Avg slot time | 205.17 ms |
| Cluster health | ok |

## Validator status

- Active validators: **635**
- Delinquent validators: **47**
- Delinquency rate: **6.89%**
- Total active stake: **415,897,404.02 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 16,501,859.42 | 3.968% | 7% |
| 2 | `he1iusun…` | 16,384,367.36 | 3.94% | 0% |
| 3 | `3N7s9zXM…` | 11,056,442.77 | 2.658% | 0% |
| 4 | `51JBzSTU…` | 10,352,948.16 | 2.489% | 10% |
| 5 | `8GbwASqd…` | 9,978,659.73 | 2.399% | 0% |
| 6 | `26pV97Ce…` | 9,145,845.92 | 2.199% | 7% |
| 7 | `CatzoSMU…` | 8,903,589.63 | 2.141% | 5% |
| 8 | `9QU2QSxh…` | 8,059,706.81 | 1.938% | 7% |
| 9 | `DumiCKHV…` | 6,920,373.48 | 1.664% | 0% |
| 10 | `DdCNGDpP…` | 6,470,953.06 | 1.556% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $55.2 |
| 24h price change | 0.22% |
| Market cap | $32,884,935,933.765324 |
| 24h volume | $2,419,157,388.5966406 |
| Solana TVL | $3,888,962,105 |
| TVL 24h change | -0.27% |
| DEX volume (24h) | $996,633,053 |
| Stablecoin supply | $13,217,876,847.85 |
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