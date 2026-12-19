---
description: "了解 Puffo CPMM 如何结算带税代币，以及 DFA 转账钩子如何识别添加或移除流动性的操作。"
---

# Aptos FA、DFA 与转账税

在 Aptos 上，可调度同质化资产（DFA）是带有自定义钩子的同质化资产（FA）。例如，代币可以通过钩子在转账时扣税。Puffo CPMM 在结算时会检查资金池和接收方的实际到账数量。

## 统一结算路径

资产一律以 `Object<Metadata>` 标识。用户资金经 **primary store** 出入；池金库是池对象持有的 secondary `FungibleStore`。划转使用 `dispatchable_fungible_asset::deposit` 与 `withdraw`，余额读取 `derived_balance`。普通 FA 与 DFA 使用同一实现，因此 DFA 的限制与扣税钩子会被执行。

该路径符合 Aptos 推荐的 [DFA 接入方式](https://aptos.guide/build/smart-contracts/fungible-asset#interacting-with-dispatchable-fungible-asset)。

## 对交易的影响

* 名称相同的代币可以是不同资产。识别资产应使用元数据地址。
* 带税代币应使用**固定输入**，并将税后预期写入 `min_out`。
* 钩子拒绝转账，或余额单位与提现数量不一致时，整笔交易回滚。
* 代币必须启用 primary store。否则无法从钱包账户扣款或入账。

## 流动性上下文

添加或移除流动性时，协议仅在对应池的两个金库转账期间设置 `liquidity_context`，转账结束后清除。外部模块通过 `liquidity_context::is_liquidity_transfer` 查询。仅当查询对象为该池的真实金库且标记有效时，返回值为真。兑换、闪电交换与直接转账不会激活该标记。调用方不能通过交易参数设置该标记。

发行方可在存取钩子中读取该结果，对流动性变更与兑换适用不同规则，例如在添加或移除流动性时免除买卖税。是否免税由代币发行方决定。

## 直接转入与 sync

直接向金库转账不记为该地址的流动性贡献。已有 LP 的池中，此类余额留在金库，并通过实时定价归属于 LP。调用 `sync` 可将实时余额写入公开储备。首次添加流动性时，协议会清除空池中的误转余额，避免其影响初始价格。

见[集成 CPMM](../developers/integration.md)。
