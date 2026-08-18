---
name: crypto-protocol-mechanism-research
description: 核查加密项目（Robinhood Chain / Base / BSC 等 EVM 链）的代币机制、合约安全性与叙事归属——核对 bonding curve、Genesis/预售、vesting、claim、费用、储备、退出路径；从 CA 反查官网/X/TG 与 DexScreener 真实交易数据判断叙事真伪。严格区分官方声明、前端实现、链上事实、合理推断与未决问题。
version: 1.1.0
metadata:
  hermes:
    tags: [crypto, protocol-research, smart-contract, vesting, tokenomics, whitepaper, onchain, bsc, base, robinhood, narrative, ca-security]
---

# Crypto Protocol Mechanism Research

## 触发条件

当用户提供项目官网、白皮书、合约地址（CA）、交易哈希，或询问"为什么要锁仓/解锁/不能卖/资金去哪/机制怎么运行/这个币安全吗/讲的是什么叙事/是不是蹭热点仿盘"等问题时使用。覆盖 Robinhood Chain、Base、BSC 等 EVM 链。

## 多链浏览器 API 速查

| 链 | Chain ID | 区块浏览器 API | 说明 |
|---|---|---|---|
| Robinhood Chain | 4663 | `https://robinhoodchain.blockscout.com/api/v2/...` | Blockscout v2 风格 |
| Base | 8453 | `https://base.blockscout.com/api/v2/...` 或 `https://api.basescan.org/api` | Blockscout / Etherscan 风格 |
| BSC | 56 | `https://api.bscscan.com/api` | Etherscan 风格 |

常用端点：
- 地址/余额：`/api/v2/addresses/<CA>`（Blockscout）或 `?module=account&action=balance&address=<CA>`
- 合约源码：`/api/v2/smart-contracts/<CA>`（Blockscout）或 `?module=contract&action=getsourcecode&address=<CA>`（Etherscan 风格）
- 代币转账：`?module=account&action=tokentx&address=<CA>`
- 代币持有人/供应：`?module=token&action=tokeninfo&contractaddress=<CA>`（BscScan）

BscScan 无需 key 也能用基础端点（`YourApiKeyToken` 占位，频率受限）；查不到 verified 源码时用字节码逆向（见 `references/unverified-contract-honeypot-check.md`）。

## 叙事归属判断（联动 ca-to-links-discovery + crypto-token-content-research）

判断"这个币讲的是什么故事、故事是否成立、有没有真数据支撑"，按以下顺序交叉核验：

1. **CA 反查身份**（用 `ca-to-links-discovery` skill）：从合约地址反查官网、X/Twitter、Telegram、GitHub、Discord。优先 `https://api.dexscreener.com/latest/dex/tokens/<CA>` 的 `info.socials`/`info.websites`（注意 Twitter 双前缀要剥掉），再用 `onchainos token info --address <CA>` 和区块浏览器 creator 补充。判断项目是否有真实社媒/官网，还是空壳仿盘。
2. **真实交易数据**（用 `crypto-token-content-research` skill）：DexScreener API 查 24h 量、市值、价格、流动性、持有人，按叙事分类——品牌绑定类（蹭 Robinhood/英伟达等）、概念类（RWA/AI agent/美股代币）、纯 meme 类（高量低市值搞笑名）。**绝不编造市值/成交量，必须实时 API 查询。**
3. **叙事分层**：单独写官方声明（官网/X/Docs/CA 认领）、前端/API 观察、链上事实（部署者、持有人分布、LP 锁仓、Treasury、迁移机制、分发来源）、合理推断、未决问题。品牌链关联 ≠ 品牌方背书；生态名称 ≠ 官方合作。
4. **结论**：给出叙事强度（故事讲得通吗）、数据是否支撑（前几个地址/市场是否高度集中）、蹭热点风险、以及"这是真项目还是蹭叙事仿盘"的判断，而不是只给"安全/骗局"二元结论。

## 核心原则

1. 先读官方白皮书和前端，再核对已部署合约；不能只依据宣传文案。
2. 对声称“AI自主交易、creator fee供资、持币分红”的项目，必须把官网/API、区块链、交易场所三层数据交叉核对；官网有实时面板不等于可审计。
3. 已验证的固定供应 ERC-20 只能降低传统 honeypot/增发后门的疑虑，不能证明资金金库、LP、分红流程或 AI 决策可信。
4. “存在 Locker/LP 管理合约”不等于本项目 LP 已锁定；必须查具体池子、LP NFT tokenId、owner、流动性、费用接收方和 unlock 时间。
5. 明确标注证据层级：官方声明、前端实现、链上事实、合理推断、未决问题。
6. 不能把前端标签（例如“14-day linear vesting”）直接当成全部事实；必须查 `claim` 函数和 vesting 计算。
7. 不要承诺存在绕过锁仓的方法。若合约没有入口，明确说“合约层面没有提前全额解锁路径”。
8. 涉及用户资金时，先给结论，再解释损失来源和可验证的下一步；不要建议用户授权不明合约或使用所谓解锁网站。

## 标准调查流程

### 1. 建立事实表

记录网络/chain ID、官网白皮书、前端页面、Router/Hook/Token/Vault 地址，以及用户行为究竟是 Genesis deposit、普通 buy、LP、staking 还是 claim。

### 2. 读取白皮书

优先查找 `buy`、`sell`、`genesis`、`allocation`、`vesting`、`claim`、`reserve`、`fee`、`phase`、`unlock`，将描述压缩成状态变化：买入是否 mint、资产是否进入 reserve、卖出是否 burn/结算、预售是否和普通买入区分、锁仓时长和起点是什么。

### 3. 从前端反查调用

检查构建产物或页面脚本中的合约地址、chain ID、ABI 和 UI 文案，重点找 `claimGenesis`、`getGenesisInfo`、`vestingStart`、`vestingEnd`、`genesisVestingDuration`，以及 transfer/delegate/NFT allocation/OTC 入口。前端只是线索，不能单独证明规则。

### 4. 核对 verified implementation

遇到 proxy 时先找 implementation，再读 verified source/ABI。记录状态变量、初始化参数、owner/upgrade 权限、事件和 revert 条件。重点确认：claim 是否只能 mint 当前可领取额度；claimable 是否按 `allocation × elapsed / duration - claimed` 计算；起点是个人 deposit、Genesis 结束还是 finalize 时间；是否有一次性领取、转让 allocation、提前退出或管理员修改 duration 的入口。

### 5. 给出提前解锁结论

依次回答：是否存在提前全额领取函数；claim 是否只允许当前已释放部分；是否有公开转让/二级退出机制；管理员是否有可验证的修改权限。若都没有，说明不能通过正常钱包交易提前解锁，第三方“解锁工具”应视为高风险。

### 6. 核验个人状态

用户要算 allocation 或亏损时，必须索要钱包地址或交易哈希，查询 deposit、allocation、claimed、vesting start/end、当前 claimable 和 `GenesisClaimed` 事件。不要用前端显示价格直接算退出价值，还要考虑曲线滑点、费用、reserve 和卖出对曲线的影响。

## 7. SocialFi / 人物市场 / bonding-curve 叙事分析

当项目把人物、KOL、钱包地址或社交身份做成可交易 market/key 时，不能把品牌代币和人物市场混为一谈。报告必须分别核验：

1. **产品对象**：品牌 token 是治理/营销资产，还是人物 market 才是核心交易对象；列出 market 的 subject、supply、price、tradeCount、volume、holders。
2. **市场结构**：确认 bonding curve、买卖手续费、退出路径、是否存在外部 AMM/LP；页面 ask 不等于可兑现卖出价。
3. **冷启动质量**：区分免费 claim、自买、极小额初始化交易和独立外部买家；不要把所有 tape 交易自动当作自然需求。
4. **集中度**：计算前两/前五 market 占全平台交易量比例。若交易量高度集中，应表述为“少数市场驱动的早期实验”，不能写成已形成网络效应。
5. **叙事分层**：单独写官方声明、前端/API 观察、链上事实、合理推断和未决问题。品牌链关联不等于品牌方背书。
6. **核心风险**：重点检查人物 market factory/curve 合约是否验证、fee 接收方、管理员/升级权限、储备提取、key 转让和卖出是否可行；品牌 ERC-20 已验证不代表人物 market 安全。

建议先给一句判断，再给“叙事是什么—数据是否支持—机制和退出—权限/审计—后续观察指标”。报告中的交易量、价格和占比必须由实时 Indexer/RPC/API 计算，不得凭页面印象或 ticker 推断。

本类研究的 Robinhood Chain / daHood 式验证要点见 `references/socialfi-market-narrative.md`。

未验证合约的字节码逆向、构造函数参数解码、及貔貅/退出验证（含 Blockscout API v2、内部交易追踪 ETH 回流）见 `references/unverified-contract-honeypot-check.md`。


## 常见陷阱

- 把 Genesis deposit 误称为普通现货买入；
- 只读白皮书，不看 implementation 合约；
- 把 vesting duration 当成从个人存款时间开始；
- 认为多次 Claim 可以突破总释放量；
- 看到 token balance 就以为已经可自由出售；
- 把前端 API、页面倒计时或 UI 文案当成合约权限；
- 区块浏览器 API 403 时，使用正常浏览器 User-Agent 重试；
- 没有钱包地址时，虚构用户具体 allocation 或解锁日期；
- **看到 token transfer「用户→池子」就以为卖出成功** — 必须查内部交易确认 ETH 是否回流到用户地址；token 进池但无 ETH 返回 = 貔貅。
- **只查单一链就下结论** — meme 币常多链部署（Robinhood/Base/BSC 同名仿盘），必须用 canonical 合约地址交叉核验，不能按 ticker 匹配。
- **把 DexScreener 的 ticker 搜索结果当官方 token** — 同名 meme、仿盘极多，必须用官方/用户提供的合约地址过滤。
- **看到官网/X 就以为有背书** — 品牌链关联 ≠ 品牌方背书；CA 认领状态、部署者身份要单独查。

## 参考资料

合约核验要点与本次案例摘录见 `references/vesting-and-proxy-verification.md`。
叙事归属判断联动：`ca-to-links-discovery`（CA 反查官网/X/TG/GitHub/Discord）、`crypto-token-content-research`（DexScreener 真实数据 + 叙事分类）。
与 `query-token-audit`、`query-token-info` 有边界重叠：本技能专注机制 + 合约执行 + 叙事判断，不替代独立的安全扫描（query-token-audit）或行情查询。
