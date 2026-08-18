# 🕵️ Meme 叙事雷达：先查能不能卖，再查故事真假

🌐 语言：[中文](./product-introduction.zh.md) | [English](./product-introduction.en.md)

🏠 首页：[中文 README](../README.md) | [English README](../README.en.md)

## 1. 一句话介绍

Meme 叙事雷达是一个给 meme 代币做「安全 + 叙事」双重核查的 Agent Skill。

喂给它一个合约地址（CA）+ 所在链，它会先查合约能不能卖（验证状态、貔貅、权限、卖出路径），再查它讲的故事是不是真的（CA 反查身份、DexScreener 真实数据、叙事分类），最后输出一份带证据分层的核查报告。

说人话就是：**它不帮你冲，也不替叙事喊单。它先帮你判断这个币是不是真能卖、值不值得继续查。**

## 2. 安装和依赖

```bash
git clone https://github.com/wesson9527/meme-narrative-radar.git
```

核心依赖（全部免费）：

- **DexScreener API** —— 真实交易数据 + 社交链接反查
- **区块浏览器 API** —— Robinhood Chain / Base / BSC 链上核验
- **OKX OnchainOS CLI**（可选）—— 代币信息反查、安全扫描

## 3. 用法

**输入**：合约地址（CA）+ 所在链

```
0x1234...5678  @ Robinhood Chain
```

**输出**：五段核查报告

| 段 | 内容 |
|---|---|
| 安全评分 | 0-100 或 N/A（附理由） |
| 合约风险点 | 验证状态、貔貅、增发、权限 |
| 叙事拆解 | 官方声明 vs 链上事实，逐条标注 |
| 卖出路径建议 | LP 锁仓、储备、退出入口 |
| 链上证据 | 区块浏览器链接 / 交易哈希 |

## 4. 核心方法论

### 4.1 合约安全核查

先回答「能不能卖」，再谈「值不值得买」：

- 合约是否 verified、有无字节码
- 部署者、持有人分布、代币转账、余额
- 貔貅检测：token 进池但无 ETH 回流 = 貔貅（必须查内部交易确认）
- 增发后门、管理员 / 升级权限
- 卖出路径：LP 是否锁、储备、费用接收方、退出入口

### 4.2 叙事归属判断

再回答「讲的是什么故事、故事成不成立」：

1. **CA 反查身份**：从合约地址反查官网 / X / Telegram / GitHub / Discord，判断是真实社媒还是空壳仿盘
2. **真实交易数据**：24h 量 / 市值 / 流动性 / 持有人（DexScreener 实时 API，绝不编造）
3. **叙事分类**：品牌绑定类（蹭 Robinhood / 英伟达）/ 概念类（RWA / AI agent）/ 纯 meme 类
4. **结论**：真项目还是蹭叙事仿盘，数据是否支撑故事

### 4.3 证据五分层（核心原则）

严格区分五类证据，绝不混为一谈：

| 层级 | 内容 |
|---|---|
| 官方声明 | 官网 / X / Docs / CA 认领 |
| 前端实现 | 页面 / API 观察 |
| 链上事实 | 部署者、持有人、LP 锁仓、Treasury、迁移机制 |
| 合理推断 | 冷启动质量、集中度、注意力依赖 |
| 未决问题 | 缺源码、缺权限、缺卖出测试的部分 |

## 5. 三链浏览器 API

| 链 | Chain ID | 区块浏览器 API |
|---|---|---|
| Robinhood Chain | 4663 | `robinhoodchain.blockscout.com/api/v2` |
| Base | 8453 | `base.blockscout.com/api/v2` / `api.basescan.org` |
| BSC | 56 | `api.bscscan.com/api` |

## 6. 边界与反模式

**边界**：

- 不替代独立的安全扫描工具（如 query-token-audit）
- 不提供实盘交易执行
- 不喊单、不荐币，只做有证据支撑的研判

**反模式（必须避免）**：

- 只查单一链就下结论 —— meme 币常多链同名仿盘，必须用 canonical 合约地址交叉核验
- 把 DexScreener 的 ticker 搜索结果当官方 token —— 同名仿盘极多
- 看到官网 / X 就以为有背书 —— 品牌链关联 ≠ 品牌方背书
- 查不到就编造评分 / 卖出建议 —— 必须如实写「查无此合约 / 无数据」

## 7. 已落地

本 Skill 已作为 **OKX.AI agent「meme叙事侦探官」（#11021）** 上架，1 USDT / 次，7×24 托管在服务器上自动接单交付。
