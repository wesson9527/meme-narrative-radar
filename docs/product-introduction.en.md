# 🕵️ Meme Narrative Radar: first verify you can sell, then whether the story is real

🌐 Language: [中文](./product-introduction.zh.md) | [English](./product-introduction.en.md)

🏠 Home: [中文 README](../README.md) | [English README](../README.en.md)

## 1. One-line intro

Meme Narrative Radar is an agent skill for dual-purpose meme token checks.

Feed it a contract address (CA) + chain, and it first verifies whether you can actually sell it (verification status, honeypot, permissions, sell path), then whether its story is real (CA identity reverse-lookup, live DexScreener data, narrative classification), and finally outputs an evidence-layered assessment report.

In plain words: **it doesn't ape in for you, and it doesn't shill narratives. It tells you whether the token is actually sellable and worth investigating further.**

## 2. Installation & dependencies

```bash
git clone https://github.com/wesson9527/meme-narrative-radar.git
```

Core dependencies (all free):

- **DexScreener API** — live market data + social-link reverse lookup
- **Block explorer APIs** — Robinhood Chain / Base / BSC on-chain verification
- **OKX OnchainOS CLI** (optional) — token info reverse-lookup, security scans

## 3. Usage

**Input**: contract address (CA) + chain

```
0x1234...5678  @ Robinhood Chain
```

**Output**: a five-section report

| Section | Content |
|---|---|
| Safety score | 0-100 or N/A (with reasoning) |
| Contract risk points | verification, honeypot, mint, permissions |
| Narrative breakdown | official claims vs on-chain facts, itemized |
| Sell-path recommendation | LP lock, reserves, exit entry points |
| On-chain evidence | block explorer links / tx hashes |

## 4. Core methodology

### 4.1 Contract security check

Answer "can you sell" before "should you buy":

- Verified or not, bytecode presence
- Deployer, holder distribution, token transfers, balances
- Honeypot detection: tokens go in, no ETH comes back = honeypot (must confirm via internal transactions)
- Mint backdoors, admin / upgrade permissions
- Sell path: LP lock, reserves, fee recipient, exit entry points

### 4.2 Narrative attribution

Then answer "what's the story, and does it hold":

1. **CA → identity**: reverse-lookup website / X / Telegram / GitHub / Discord from the address — real presence or empty clone
2. **Real market data**: 24h volume / market cap / liquidity / holders (live DexScreener API, never fabricated)
3. **Narrative classification**: brand-riding (Robinhood / Nvidia) / concept (RWA / AI agent) / pure meme
4. **Verdict**: a real project or a narrative clone — does the data back the story

### 4.3 Evidence layering (core principle)

Strictly separates five evidence tiers, never conflated:

| Tier | Content |
|---|---|
| Official claims | Website / X / Docs / CA verification |
| Frontend | Page / API observations |
| On-chain facts | Deployer, holders, LP lock, Treasury, migration |
| Reasoned inference | Cold-start quality, concentration, attention dependence |
| Open questions | Missing source, permissions, sell tests |

## 5. Block explorer APIs

| Chain | Chain ID | Block explorer API |
|---|---|---|
| Robinhood Chain | 4663 | `robinhoodchain.blockscout.com/api/v2` |
| Base | 8453 | `base.blockscout.com/api/v2` / `api.basescan.org` |
| BSC | 56 | `api.bscscan.com/api` |

## 6. Boundaries & anti-patterns

**Boundaries**:

- Not a substitute for dedicated security scanners (e.g. query-token-audit)
- No live trading execution
- No shilling, no calls — evidence-backed assessment only

**Anti-patterns (must avoid)**:

- Concluding from a single chain — memes are often multi-chain clones; cross-verify canonical CA
- Treating DexScreener ticker results as the official token — impersonations abound
- Assuming website / X presence means endorsement — chain association ≠ brand backing
- Fabricating scores / sell advice when data is missing — report "no such contract / no data" honestly

## 7. Live deployment

Deployed as the **OKX.AI agent "meme叙事侦探官" (#11021)**, 1 USDT per task, hosted 24/7 on a server for automatic order fulfillment.
