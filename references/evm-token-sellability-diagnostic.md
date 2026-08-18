# EVM 代币可卖出性诊断流程

当用户反馈"卖不出去/可能是貔貅"时，不要直接下结论。按以下步骤逐层核验。

## 快速判断清单

| 检查项 | 工具 | 关键问题 |
|--------|------|----------|
| DexScreener 池子 | API | 有真实交易对吗？流动性多少？有卖出记录吗？ |
| 区块浏览器 | Blockscout/etherscan API | 合约已验证？持有人数？ |
| 内部交易追踪 | Blockscout internal-tx API | 卖出的 ETH/quote token 真的回到卖家钱包了吗？ |
| 授权检查 | RPC eth_call allowance | approve 到了正确的 router 吗？ |
| 字节码函数签名 | eth_getCode + 选择器扫描 | 有 owner/pause/blacklist/tax 吗？ |

## 关键步骤

### 1. 区分 "不能卖" 和 "卖到错误地址"

最常见的"貔貅"乌龙：用户 approve 到了错误合约。
- 查看用户最近的 approve 交易，解码 spender 参数
- 对比成功卖出交易中的 swap router 地址
- 如果不一致 → 让用户重新 approve 到正确 router

### 2. 用内部交易验证 ETH 回流

```
/api/v2/transactions/{tx_hash}/internal-transactions
```

卖出成功 = 最后一笔内部交易是 pool/router → 用户，value > 0。
如果内部交易显示 token 进了池子但 ETH 没有回到用户 → 真貔貅。

### 3. 字节码快速扫描

用 Python 检查 eth_getCode 返回的字节码是否包含：

```
owner: 8da5cb5b
pause: 5c975abb / 8456cb59
blacklist: 常见模式是 mapping(address => bool) 
tax: 3eacd2f8 (taxBps)
dividend: d505accf (claim) / e30443bc (distributeRewards)
proxy: EIP-1967 slot 0x360894a...
```

只有 9 个标准 ERC-20 选择器 → 纯 ERC-20，无额外机制。
有 owner + pause + tax → 中心化控制，需进一步分析。
有 dividend/claim → 可能是分红代币。

### 4. 不要被合约名/符号误导

- "stock" "GPU" "NVDA" 等符号 ≠ 有股票分发机制
- 必须通过函数选择器或源码验证
- 1624–2000 字节的合约通常就是纯 ERC-20，没有任何附加逻辑

## 实际案例

### moonbag (Robinhood Chain, 2026-08-03)
- 用户反馈：卖不出去
- 诊断：approve 到了 0x65050a9b (错误)，正确 router 是 0xe492912F
- 内部交易追踪确认：0x8E9E2f45 成功卖出并收到 ETH
- 结论：不是貔貅，授权地址错误

### GPU (XLayer, 2026-08-03)
- 合约 1764 字节，9 个标准 ERC-20 选择器
- 无 owner/pause/tax/dividend 函数
- DexScreener 无交易对
- 结论：纯 ERC-20，不是股票 meme，无分红机制
