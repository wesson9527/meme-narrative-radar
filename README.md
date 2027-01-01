# Meme 叙事雷达 / Meme Narrative Radar

🌐 Language / 语言：[中文](./README.md) | [English](./README.en.md)

📘 产品介绍：[中文介绍](./docs/product-introduction.zh.md) | [English Intro](./docs/product-introduction.en.md)

> 给 meme 代币做「安全 + 叙事」双重核查的 Agent Skill——**先查这个币能不能卖，再查它讲的故事是不是真的。**

## 1.2.0 打新与作者调查

可直接问“今天 Base 有哪些公售还没开始？追溯作者和前作，附证据和反例。”无需 CA。也能输入 Grokbot 收集的原帖链接。按[调查规则](references/radar.md)区分已开、预告与待核，分别报告身份、角色和可比成绩。支持下游 JSON。采集服务与面板需另接。

## 已发行代币核查

你给它一个 meme 代币的合约地址（CA）+ 所在链，它回答三个问题：

1. **这个币安全吗** —— 合约有没有验证、有没有貔貅 / 增发后门 / 权限风险
2. **能不能卖** —— 卖出路径通不通、LP 锁没锁、有没有退出障碍
3. **讲的是什么故事** —— 叙事归属拆解：官方声明 vs 链上事实，是不是蹭热点仿盘

覆盖 **Robinhood Chain / Base / BSC** 三条 EVM 链。

## 核心能力

### 一、合约安全核查

- 合约是否 verified、有无字节码
- 部署者、持有人分布、代币转账、余额
- 貔貅检测（核对预期结算资产、收款人和净到账）
- 增发后门、管理员 / 升级权限
- 卖出路径：LP 锁仓、储备、费用接收方、退出入口

### 二、叙事归属判断

- **CA 反查身份**：从合约地址反查官网 / X / Telegram / GitHub / Discord（DexScreener + 链上 creator）
- **真实交易数据**：24h 量 / 市值 / 流动性 / 持有人（DexScreener 实时 API，绝不编造）
- **叙事分类**：品牌绑定类（蹭 Robinhood / 英伟达）/ 概念类（RWA / AI agent）/ 纯 meme 类
- **结论**：真项目还是蹭叙事仿盘，数据是否支撑故事

### 三、证据分层（核心原则）

严格区分五类证据，绝不混为一谈：

| 层级 | 内容 |
|---|---|
| 官方声明 | 官网 / X / Docs / CA 认领 |
| 前端实现 | 页面 / API 观察 |
| 链上事实 | 部署者、持有人、LP 锁仓、Treasury、迁移机制 |
| 合理推断 | 冷启动质量、集中度、注意力依赖 |
| 未决问题 | 缺源码、缺权限、缺卖出测试的部分 |

## 怎么用

**输入**：代币合约地址（CA）+ 所在链（Robinhood / Base / BSC）

**输出**：一份纯文字核查报告，包含——

1. 安全评分（0-100 或 N/A，附理由）
2. 合约风险点
3. 叙事拆解（官方声明 vs 链上事实，逐条标注）
4. 卖出路径建议
5. 可验证的链上证据（区块浏览器链接 / 交易哈希）

## 三链浏览器 API 速查

| 链 | Chain ID | 区块浏览器 API |
|---|---|---|
| Robinhood Chain | 4663 | `robinhoodchain.blockscout.com/api/v2` |
| Base | 8453 | `base.blockscout.com/api/v2` / `api.basescan.org` |
| BSC | 56 | `api.bscscan.com/api` |

## 边界

- 不替代独立的安全扫描工具（如 query-token-audit）
- 不提供实盘交易执行
- 不喊单、不荐币，只做有证据支撑的研判
- 查不到就如实写「查无此合约 / 无数据」，绝不编造评分

## 已落地

本 Skill 已作为 **OKX.AI agent「meme叙事侦探官」（#11021）** 上架，1 USDT / 次，提供 meme 代币安全 + 叙事快查服务。

## 目录结构

```
├── SKILL.md            # 主 skill（机制 + 合约安全 + 叙事归属判断）
└── references/         # 深度核验参考
    ├── unverified-contract-honeypot-check.md    # 未验证合约字节码逆向 + 貔貅验证
    ├── evm-token-sellability-diagnostic.md      # EVM 代币可卖性诊断
    ├── socialfi-market-narrative.md             # SocialFi / bonding-curve 叙事核验
    ├── vesting-and-proxy-verification.md        # vesting / proxy 核验
    └── website-agent-and-liquidity-verification.md  # 官网 agent 与流动性核验
```
