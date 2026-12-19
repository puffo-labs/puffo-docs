---
description: "集成前核对 Aptos 链上已发布的 Puffo CPMM 模块，确认入口函数、视图函数和参数类型。"
---

# 核对 Move 模块 ABI

集成 Puffo CPMM 使用**已发布模块与 ABI**。兑换、添加或移除流动性、索引事件，以及组合调用 `router`、`swap`、`oracle`，均使用该 ABI。

## 确认实时 ABI

1. 在区块浏览器中打开对应网络的[包地址](contract-addresses.md)。
2. 在 **Modules** 中确认存在 `router`、`swap` 与 `oracle`。
3. 展开各模块，将 **entry** 与 **view** 的名称及参数类型与[集成 CPMM](integration.md)对照。
4. 可通过 REST 或区块浏览器调用 `swap::all_pairs_length()`、`swap::pair_address(a, b)`、`swap::token_reserves(a, b)` 等 view。

REST 基础地址见合约地址页。若函数缺失或签名不一致，通常表示网络或包地址不正确。

## 调用公开 ABI

* **View：** 使用 `get_amounts_out`、`get_amounts_in`、`pair_address`、`token_reserves` 等进行报价与资金池查询。
* **Entry：** 使用钱包或 SDK 提交相同载荷。
* **事件：** 从交易记录索引 `TradeDelivered`、`LiquidityDelivered`、`Swap` 以及交易对生命周期事件。

失败交易的 abort 代码可在区块浏览器中查看，并与模块 ABI 中的公开错误常量对照。
