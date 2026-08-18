# SocialFi 人物市场与 bonding-curve 叙事核验

## 适用场景

适用于把 X 用户、KOL、钱包地址、创作者或社交身份做成可交易 market/key 的项目。典型产品会同时出现：SocialFi、creator market、key、bonding curve、Back Room、followers、live trades、creator fee 等表述。

## 推荐证据链

1. **官网/法律页**：提取产品定位、免责声明、链、原生资产、手续费、是否审计、是否声称与生态品牌有关联。
2. **前端构建产物**：搜索 indexer/API URL、chain ID、合约地址、ABI、fee 参数和 market 字段。前端只证明客户端使用什么，不证明后端或链上规则真实。
3. **Indexer/API**：优先查询 `/markets`、`/tape`、`/profiles`、`/price` 等端点；保存查询时间、原始字段和响应状态。按 subject 汇总 supply、price、tradeCount、volumeWei、holders。
4. **链/RPC**：用 canonical RPC 读取 `eth_chainId`、合约 code、余额和交易计数；不要把 indexer 的 market 数据直接称为链上最终事实，除非用交易哈希或日志交叉验证。
5. **区块浏览器源码**：先核验品牌 token，再定位人物 market/factory/curve 合约。记录 verified、proxy、constructor args、supply、fee recipient、owner/upgrade、withdraw/reserve、buy/sell 和 transfer 入口。

## 必算指标

- 总市场数、总交易数、总交易量、持有人数；
- 按 market 排序的交易量前 2、前 5 占比；
- unique traders（若 API 可提供）；
- buy/sell 比例；
- 免费 claim 或 0 ETH 初始化交易占比；
- 页面 ask 与真实 sell quote 的差异（若能模拟或读取交易）。

交易量折算美元必须使用同一时间查询的 ETH 价格，并明确时间点。不要把 market 的当前 ask、supply 或交易量写成市值，也不要把页面显示的“heads”直接等同于独立真实用户。

## 叙事判断模板

- **叙事是什么**：产品把“关注某人”变成购买该人物 key 的金融行为；说明它到底是 SocialFi、人格资产市场还是品牌 token。
- **数据是否支持**：市场数量、交易量和集中度；若前两个市场占比极高，写成“少数市场驱动的早期实验”，不要写“网络效应已经形成”。
- **机制与退出**：bonding curve 如何定价，买卖各收多少费，谁接收费用，卖出是否有储备/曲线承接，是否存在外部 LP；页面 ask 不等于实际可兑现价格。
- **人物与品牌边界**：生态链、生态品牌和项目方必须分开；“运行在某链上”不等于链方背书。
- **证据分层**：官方声明、前端/API 观察、链上事实、合理推断、未决问题必须分栏或分段。
- **结论**：给出叙事强度、产品成熟度、流动性风险和需要继续追踪的指标，而不是只给“安全/骗局”二元判断。

## 关键陷阱

- 品牌 token 已验证 ≠ 人物 market/curve 合约安全；
- 所有 tape 交易 ≠ 自然外部需求；先剔除免费 claim、自买、0 ETH 和极小额初始化行为；
- 交易笔数 ≠ 用户数；需要 unique trader 地址；
- ask 价格 ≠ 卖出到账金额；必须考虑 curve、fee、滑点和储备；
- 生态链名称 ≠ 官方合作或背书；
- 少数 KOL 高交易量 ≠ 平台网络效应；必须计算集中度；
- Indexer 返回数据 ≠ 直接的链上最终证明；保留交易哈希做交叉核验；
- 缺少人物 market 源码、权限或卖出测试时，明确列为未决问题，不要替项目补全机制。

## 证据表建议

| 层级 | 记录内容 |
|---|---|
| 官方声明 | 官网定位、手续费、权限、免责声明 |
| 前端/API | endpoint、字段、前端参数、查询时间 |
| 链上事实 | chain ID、合约、源码、交易哈希、余额、事件 |
| 合理推断 | 冷启动质量、网络效应、注意力依赖 |
| 未决问题 | market 合约、费用接收方、退出、升级权、审计 |
