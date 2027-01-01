# 未验证合约的字节码逆向与貔貅验证

当合约未验证（无源码/ABI），且 Binance Web3 安全 API 不支持该链时，使用本流程手动验证。

## 适用场景

- Arbitrum Orbit L2/L3 链（Robinhood Chain 等），Blockscout 浏览器
- 合约未验证，无 ABI
- 用户怀疑貔貅（能买不能卖）
- 需判断卖出是否真实返回 ETH/原生币

---

## 流程一：从 Blockscout API 获取基础信息

### 1. 获取代币基本信息

```bash
curl -s "https://<chain>.blockscout.com/api/v2/tokens/<token_address>" | python3 -m json.tool
```

关键字段：`type`（ERC-20/ERC-721）、`holders_count`、`total_supply`。

### 2. 获取合约地址详情（部署信息）

```bash
curl -s "https://<chain>.blockscout.com/api/v2/addresses/<token_address>" | python3 -m json.tool
```

关键字段：
- `creator_address_hash` — 部署者
- `creation_transaction_hash` — 部署交易
- `is_verified` — 是否验证
- `is_contract` — 是否为合约
- `proxy_type` — 代理类型（eip1967 等）

### 3. 获取部署交易详情

```bash
curl -s "https://<chain>.blockscout.com/api/v2/transactions/<creation_tx_hash>" | python3 -m json.tool
```

关键字段：
- `raw_input` — 完整的部署字节码 + 构造函数参数
- `created_contract` — 创建的合约信息
- `timestamp`、`block_number`

---

## 流程二：从部署字节码逆向合约机制

### 构造函数参数解码

构造函数参数在 `raw_input` 的末尾。按 Solidity ABI 编码规则：
- `address` = 32 字节，左侧补 0
- `uint256` = 32 字节
- `uint16`/`uint24` = 32 字节，右侧对齐
- `string` = offset(32B) + length(32B) + data(32B 倍数)
- `bool` = 32 字节，0 或 1

示例（moonbag 代币）：
```
raw_input 末尾：
...0000000000000000000000000b34fb6946dfdd84000d0af8393781fab580bd6c  ← 部署者地址
...0000000000000000000000000bd7d308f8e1639fab988df18a8011f41eacad73  ← UniswapV3 池地址
...0000000000000000000000000000000000000000000000000000000000000000  ← uint16 fee = 0
...0000000000000000000000000000000000000000000000000000000000000007  ← name length = 7
6d6f6f6e62616700000000000000000000000000000000000000000000000000  ← "moonbag"
```

### 函数选择器识别

从运行时字节码开头的 dispatch 表识别函数：
```
06fdde03 → name()
095ea7b3 → approve(address,uint256)
18160ddd → totalSupply()
70a08231 → balanceOf(address)
a9059cbb → transfer(address,uint256)
23b872dd → transferFrom(address,address,uint256)
313ce567 → decimals()
95d89b41 → symbol()
...
```

常见未知选择器可通过 4byte.directory 反查，或从 bytecode 逻辑推断（如读取 storage slot、调用外部合约）。

### 关键机制识别

从字节码中的常量推断：
- `0x3E8` = 1000（常见阈值）
- `0x2710` = 10000
- `0x0a` = 10（常见限制数量）
- `0x1F4` = 500（Uniswap V3 fee tier）
- 大数值如 `6b033b2e3c9fd0803ce8000000` = 10 亿 × 10^18（总供应量）

---

## 流程三：验证貔貅（卖出是否返币）⭐ 核心

**不要只看 token transfer 方向**。必须查内部交易（internal transactions）确认 ETH 是否回流到卖家。

### 1. 获取代币的所有转账

```bash
curl -s "https://<chain>.blockscout.com/api/v2/tokens/<token>/transfers" \
  -H "accept: application/json" | python3 -c "
import sys, json
data = json.load(sys.stdin)
items = data.get('items', [])
# 按区块排序，区分买入/卖出/分发
pool = '0x3f602f96'  # swap pool 地址
for t in sorted(items, key=lambda x: x['block_number']):
    f = t['from']['hash']
    to = t['to']['hash']
    val = int(t['total']['value']) / 1e18
    m = t.get('method', '')
    direction = 'SELL' if pool in to else ('BUY' if pool in f else 'XFER')
    # ...
"
```

### 2. 找一笔卖出交易，查内部交易

```bash
curl -s "https://<chain>.blockscout.com/api/v2/transactions/<sell_tx_hash>/internal-transactions" \
  -H "accept: application/json" | python3 -c "
import sys, json
data = json.load(sys.stdin)
for t in data.get('items', []):
    f = t['from']['hash'][:10]
    to = t['to']['hash'][:10]
    val = int(t.get('value','0'))
    typ = t.get('type','')  # call / delegatecall / staticcall
    err = t.get('error')
    # 重点关注 type=call 且 value>0 的，看最终以太流向
"
```

### 3. 判断标准

| 现象 | 判断 |
|------|------|
| 内部交易最后一步有 ETH → 用户 | 核对是否为预期卖款及净额 |
| token 去了池子但无 ETH 返回 | 查报价币和最终收款方 |
| 内部交易中有 revert/error | 核对顶层状态和已捕获的子调用错误 |
| 所有"卖出"都是 token → pool，无 ETH 回流 | 查 ERC-20 结算、净余额及限制逻辑，单凭此项无法定性 |

### 典型正常卖出内部交易链路

```
用户 → SwapRouter(0xe492912F) → Pool(0x3f602F96) → UniswapV3Pool(0x0Bd7D308)
                                                         ↓
                                              UniswapV3Pool → SwapRouter: 0.001619 ETH
                                                         ↓
                                              SwapRouter → Fee: 0.000016 ETH
                                              SwapRouter → 用户: 0.001603 ETH ✅
```

---

## 流程四：检查池子流动性

```bash
curl -s "https://<chain>.blockscout.com/api/v2/addresses/<pool_address>" | python3 -c "
import sys, json
data = json.load(sys.stdin)
print('Coin balance:', int(data.get('coin_balance','0'))/1e18)
"
```

池子没 ETH 余额 → 无法卖出 → 实为貔貅。

---

## 常见误判

1. **token transfer 方向不能确定买卖**：token 进 pool ≠ 用户卖出成功。swap 路由可能吞 token 不给 ETH。
2. **交易成功 ≠ 卖出成功**：`status: ok` 只说明交易没 revert，不代表 ETH 回到了用户手里。
3. **有买入记录 ≠ 能卖出**：很多貔貅允许任何人买，但卖出函数有白名单/黑名单限制。

---

## 链特定 API 端点

| 链 | Blockscout API Base |
|----|-------------------|
| Robinhood Chain | `https://robinhoodchain.blockscout.com/api/v2/` |
