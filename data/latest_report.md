# Solana Ecosystem Report
_Generated 2026-12-14T02:35:03+00:00_

## Anomalies

- **[WARNING]** Validator delinquency at 6.45% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 481,244,324 |
| Current epoch | 1,113 |
| Epoch progress | 99.15% |
| Avg TPS (recent) | 1,404.44 |
| Max TPS (recent) | 1,735.43 |
| Avg slot time | 214.93 ms |
| Cluster health | ok |

## Validator status

- Active validators: **638**
- Delinquent validators: **44**
- Delinquency rate: **6.45%**
- Total active stake: **414,632,828.06 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusun…` | 16,370,082.62 | 3.948% | 0% |
| 2 | `CcaHc2L4…` | 16,344,582.41 | 3.942% | 7% |
| 3 | `3N7s9zXM…` | 11,392,761.93 | 2.748% | 0% |
| 4 | `51JBzSTU…` | 10,265,394.07 | 2.476% | 10% |
| 5 | `8GbwASqd…` | 9,970,398.79 | 2.405% | 0% |
| 6 | `26pV97Ce…` | 8,975,460.34 | 2.165% | 7% |
| 7 | `CatzoSMU…` | 8,932,296.89 | 2.154% | 5% |
| 8 | `9QU2QSxh…` | 7,971,463.11 | 1.923% | 7% |
| 9 | `DumiCKHV…` | 6,910,640.78 | 1.667% | 0% |
| 10 | `DdCNGDpP…` | 6,470,767.93 | 1.561% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $57.74 |
| 24h price change | 0.31% |
| Market cap | $34,322,879,652.304417 |
| 24h volume | $1,639,249,834.0798533 |
| Solana TVL | $4,009,802,555 |
| TVL 24h change | 0.16% |
| DEX volume (24h) | $675,952,737.58 |
| Stablecoin supply | $13,391,324,405.18 |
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