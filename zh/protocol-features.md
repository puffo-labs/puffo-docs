---
description: "了解 Puffo DEX 的多跳兑换、资金池、转账税钩子、TWAP 价格预言机与闪电交换。"
---

# Puffo CPMM 协议功能

Puffo DEX 的兑换和资金池功能由 Puffo CPMM 提供。任何人都可以为两种 Aptos 同质化资产创建资金池，包括带有自定义转账钩子的代币。

## 创建与发现资金池

每一对 FA 元数据地址对应一个池。可先调用 `create_pair` 创建空池，也可在 `add_liquidity` 时自动创建。首笔存款设定初始价格。链上 Table 保存交易对列表，可按索引遍历，也可由两个元数据地址推导确定性池地址。见[管理流动性](guides/manage-liquidity.md)与[集成 CPMM](developers/integration.md)。

## 单跳与多跳兑换

可直接兑换两个资产，也可传入元数据地址路径进行多跳兑换。固定输入指定支付量并检查最终最低到账；固定输出指定到账量并检查最高支付。带税资产应使用固定输入，并按税后预期设置 `min_out`。见[兑换资产](guides/swap.md)与 [CPMM 如何运作](protocol/how-cpmm-works.md)。

## 添加与移除流动性

存入两侧资产可获得可转让 LP，精度为 8。对已有池，路由器在两侧预算内按池比例选取最优投入；`min_a` 与 `min_b` 检查实际入池量。销毁 LP 可赎回两侧资产，最低到账按接收方净增量检查。首次注资锁定 1,000 个 LP 最小单位。见[管理流动性](guides/manage-liquidity.md)。

## 流动性上下文

添加或移除流动性的金库转账期间，协议提供经认证的 `liquidity_context`。外部代币的存取钩子可调用 `is_liquidity_transfer`，以区分该笔转账属于流动性变更还是兑换。兑换、闪电交换与直接转账不会激活该标记。见 [FA 与 DFA](protocol/fa-and-dfa.md)。

## TWAP 价格预言机

池对两个方向累计 UQ112x112 储备价格。可创建固定窗口观察器，经过一个周期后调用 `update`，再调用 `consult` 查询均价。推进观察需要提交交易，协议不提供后台调度。见[集成 CPMM](developers/integration.md)。

## Aptos Move 中的闪电交换

Move 脚本或模块可在同一笔交易内借出一侧或两侧资产，完成调用方逻辑后再还款。还款凭证 `FlashReceipt` 不具备 copy、drop 与 store，因此必须在同一笔交易内结清。两笔独立的钱包入口交易无法完成闪电交换。见[集成 CPMM](developers/integration.md)。

## 储备维护与协议费

任何地址都可调用 `sync`，将实时金库余额写入缓存储备。已有 LP 的池中，误转入金库的资产归属于 LP。协议费开启时，添加或移除流动性可能额外铸造协议 LP，从而略微改变份额。见[手续费与结算](protocol/fees-and-settlement.md)。

## 使用方式

在 [Puffo DEX](https://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.inbrowser.link/index.html) 中可查看报价、设置滑点、选择路径和管理仓位。结算一律由链上 `router` 与 `swap` 完成。见[快速开始](guides/get-started.md)。
