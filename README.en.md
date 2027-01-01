# Meme Narrative Radar

🌐 Language / 语言：[中文](./README.md) | [English](./README.en.md)

📘 Product Intro: [中文介绍](./docs/product-introduction.zh.md) | [English Intro](./docs/product-introduction.en.md)

> An agent skill for dual-purpose meme token checks — **first verify whether you can actually sell it, then whether its story is actually true.**

## 1.2.0 launch and creator research

Start with a project, a time window or a post. No CA required for announcements. [Research rules](references/radar.md) separate attribution, public identity, previous roles and measurable outcomes. JSON output is optional. Collection and dashboard services are separate.

## Issued tokens

Give it a meme token's contract address (CA) + chain, and it answers three questions:

1. **Is it safe?** — Is the contract verified? Are there honeypot / mint-backdoor / permission risks?
2. **Can you sell?** — Does the sell path work? Is LP locked? Any exit barriers?
3. **What's the story?** — Narrative attribution: official claims vs on-chain facts. Is it a hot-topic clone?

Covers **Robinhood Chain / Base / BSC** (three EVM chains).

## Core capabilities

### 1. Contract security check

- Verified or not, bytecode presence
- Deployer, holder distribution, token transfers, balances
- Honeypot detection (check the expected asset, recipient and net proceeds)
- Mint backdoors, admin / upgrade permissions
- Sell path: LP lock, reserves, fee recipient, exit entry points

### 2. Narrative attribution

- **CA → identity**: reverse-lookup website / X / Telegram / GitHub / Discord from the contract address (DexScreener + on-chain creator)
- **Real market data**: 24h volume / market cap / liquidity / holders (live DexScreener API, never fabricated)
- **Narrative classification**: brand-riding (Robinhood / Nvidia) / concept (RWA / AI agent) / pure meme
- **Verdict**: a real project or a narrative clone — does the data back the story?

### 3. Evidence layering (core principle)

Strictly separates five evidence tiers, never conflated:

| Tier | Content |
|---|---|
| Official claims | Website / X / Docs / CA verification |
| Frontend | Page / API observations |
| On-chain facts | Deployer, holders, LP lock, Treasury, migration |
| Reasoned inference | Cold-start quality, concentration, attention dependence |
| Open questions | Missing source, permissions, sell tests |

## How to use

**Input**: token contract address (CA) + chain (Robinhood / Base / BSC)

**Output**: a plain-text report containing —

1. Safety score (0-100 or N/A, with reasoning)
2. Contract risk points
3. Narrative breakdown (official claims vs on-chain facts, itemized)
4. Sell-path recommendation
5. Verifiable on-chain evidence (block explorer links / tx hashes)

## Block explorer APIs

| Chain | Chain ID | Block explorer API |
|---|---|---|
| Robinhood Chain | 4663 | `robinhoodchain.blockscout.com/api/v2` |
| Base | 8453 | `base.blockscout.com/api/v2` / `api.basescan.org` |
| BSC | 56 | `api.bscscan.com/api` |

## Boundaries

- Not a substitute for dedicated security scanners (e.g. query-token-audit)
- No live trading execution
- No shilling, no calls — evidence-backed assessment only
- Reports "no such contract / no data" honestly rather than fabricating scores

## Live deployment

Deployed as the **OKX.AI agent "meme叙事侦探官" (#11021)**, 1 USDT per task, offering meme token safety + narrative quick-checks.

## Directory structure

```
├── SKILL.md            # Main skill (mechanism + contract security + narrative attribution)
└── references/         # Deep-verification references
    ├── unverified-contract-honeypot-check.md    # Unverified-contract bytecode reversing + honeypot checks
    ├── evm-token-sellability-diagnostic.md      # EVM token sellability diagnostics
    ├── socialfi-market-narrative.md             # SocialFi / bonding-curve narrative verification
    ├── vesting-and-proxy-verification.md        # Vesting / proxy verification
    └── website-agent-and-liquidity-verification.md  # Website agent & liquidity verification
```
