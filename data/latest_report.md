# Solana Ecosystem Report
_Generated 2027-01-01T17:53:23+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 8.36% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 488,683,453 |
| Current epoch | 1,131 |
| Epoch progress | 21.17% |
| Avg TPS (recent) | 2,776.2 |
| Max TPS (recent) | 3,467.03 |
| Avg slot time | 217.03 ms |
| Cluster health | ok |

## Validator status

- Active validators: **636**
- Delinquent validators: **58**
- Delinquency rate: **8.36%**
- Total active stake: **416,574,743.73 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 17,311,812.17 | 4.156% | 7% |
| 2 | `he1iusun…` | 16,165,151.85 | 3.88% | 0% |
| 3 | `3N7s9zXM…` | 11,608,576.78 | 2.787% | 0% |
| 4 | `51JBzSTU…` | 10,494,489.36 | 2.519% | 10% |
| 5 | `8GbwASqd…` | 9,924,810.12 | 2.382% | 0% |
| 6 | `26pV97Ce…` | 9,232,012.26 | 2.216% | 7% |
| 7 | `CatzoSMU…` | 9,033,636.86 | 2.169% | 5% |
| 8 | `9QU2QSxh…` | 8,217,889.0 | 1.973% | 7% |
| 9 | `DumiCKHV…` | 6,958,562.74 | 1.67% | 0% |
| 10 | `DdCNGDpP…` | 6,619,966.21 | 1.589% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $61.04 |
| 24h price change | 3.0% |
| Market cap | $36,430,721,357.096054 |
| 24h volume | $1,480,521,288.5777605 |
| Solana TVL | $4,100,913,717 |
| TVL 24h change | 4.76% |
| DEX volume (24h) | $1,376,495,948.06 |
| Stablecoin supply | $12,917,615,059.320002 |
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