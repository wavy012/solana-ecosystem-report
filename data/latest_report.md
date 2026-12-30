# Solana Ecosystem Report
_Generated 2026-12-30T18:38:00+00:00_

## Anomalies

- **[CRITICAL]** TPS spike: 3599.25 vs rolling baseline 2004.06 (79.6%).
- **[WARNING]** Validator delinquency at 8.23% (>= 5% threshold).

## Network performance

| Metric | Value |
|---|---|
| Current slot | 487,896,746 |
| Current epoch | 1,129 |
| Epoch progress | 39.06% |
| Avg TPS (recent) | 3,599.25 |
| Max TPS (recent) | 4,418.12 |
| Avg slot time | 215.95 ms |
| Cluster health | ok |

## Validator status

- Active validators: **636**
- Delinquent validators: **57**
- Delinquency rate: **8.23%**
- Total active stake: **417,168,761.27 SOL**
- Median commission: **5.0%**

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L4…` | 17,255,459.7 | 4.136% | 7% |
| 2 | `he1iusun…` | 16,295,536.53 | 3.906% | 0% |
| 3 | `3N7s9zXM…` | 11,624,551.3 | 2.787% | 0% |
| 4 | `51JBzSTU…` | 10,514,096.97 | 2.52% | 10% |
| 5 | `8GbwASqd…` | 9,891,074.77 | 2.371% | 0% |
| 6 | `26pV97Ce…` | 9,178,527.37 | 2.2% | 7% |
| 7 | `CatzoSMU…` | 8,907,104.77 | 2.135% | 5% |
| 8 | `9QU2QSxh…` | 8,165,665.78 | 1.957% | 7% |
| 9 | `DumiCKHV…` | 6,956,577.15 | 1.668% | 0% |
| 10 | `DdCNGDpP…` | 6,610,881.61 | 1.585% | 5% |

## Economic indicators

| Metric | Value |
|---|---|
| SOL price | $58.85 |
| 24h price change | -0.11% |
| Market cap | $35,124,460,190.689606 |
| 24h volume | $1,589,206,259.6649318 |
| Solana TVL | $4,061,046,876 |
| TVL 24h change | -0.21% |
| DEX volume (24h) | $1,139,906,819.97 |
| Stablecoin supply | $13,055,346,242.09 |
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