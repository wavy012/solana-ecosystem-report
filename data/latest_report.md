# Solana Ecosystem Report
_Generated 2026-12-13T11:15:08+00:00_

## Anomalies

- **[WARNING]** TPS drop: 1148.76 vs rolling baseline 1885.22 (-39.1%).
- **[WARNING]** Validator delinquency at 6.3% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 480,987,363 |
| Current epoch | 1,113 |
| Epoch progress | 39.67% |
| Avg TPS (recent) | 1,148.76 |
| Max TPS (recent) | 1,464.82 |
| Avg slot time | 215.03 ms |
| Cluster health | ok |

## Validator status

- Active validators: **639**
- Delinquent validators: **43**
- Delinquency rate: **6.3%**
- Total active stake: **414,632,828.06 SOL**
- Median commission: **5%**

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
| SOL price | $57.52 |
| 24h price change | -0.95% |
| Market cap | $34,184,183,671.485226 |
| 24h volume | $1,692,180,621.2650506 |
| Solana TVL | $4,030,331,031 |
| TVL 24h change | 0.8% |
| DEX volume (24h) | $871,724,092.38 |
| Stablecoin supply | $13,378,904,911.349998 |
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