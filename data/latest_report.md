# Solana Ecosystem Report
_Generated 2026-12-17T18:47:27+00:00_

## Anomalies

- **[WARNING]** TPS spike: 2406.74 vs rolling baseline 1754.75 (37.2%).
- **[WARNING]** Validator delinquency at 6.73% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 482,711,420 |
| Current epoch | 1,117 |
| Epoch progress | 38.75% |
| Avg TPS (recent) | 2,406.74 |
| Max TPS (recent) | 3,359.75 |
| Avg slot time | 214.82 ms |
| Cluster health | ok |

## Validator status

- Active validators: **637**
- Delinquent validators: **46**
- Delinquency rate: **6.73%**
- Total active stake: **413,133,586.29 SOL**
- Median commission: **5%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 16,516,919.33 | 3.998% | 7% |
| 2 | `he1iusun…` | 16,375,157.98 | 3.964% | 0% |
| 3 | `3N7s9zXM…` | 11,059,285.65 | 2.677% | 0% |
| 4 | `51JBzSTU…` | 10,366,289.07 | 2.509% | 10% |
| 5 | `8GbwASqd…` | 9,980,526.6 | 2.416% | 0% |
| 6 | `26pV97Ce…` | 9,151,826.12 | 2.215% | 7% |
| 7 | `CatzoSMU…` | 8,907,483.03 | 2.156% | 5% |
| 8 | `9QU2QSxh…` | 8,073,209.4 | 1.954% | 7% |
| 9 | `DumiCKHV…` | 6,932,690.72 | 1.678% | 0% |
| 10 | `DdCNGDpP…` | 6,498,498.25 | 1.573% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $57.92 |
| 24h price change | 8.22% |
| Market cap | $34,501,359,202.191925 |
| 24h volume | $2,175,150,543.9870515 |
| Solana TVL | $4,002,396,767 |
| TVL 24h change | 3.61% |
| DEX volume (24h) | $1,135,754,118.76 |
| Stablecoin supply | $13,121,087,196.720001 |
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