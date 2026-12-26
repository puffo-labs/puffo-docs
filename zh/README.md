---
description: "在 Puffo DEX 兑换代币、创建资金池和管理流动性。开发者可通过 Aptos Move 将 Puffo CPMM 自动做市商接入 DeFi 应用。"
---

# Puffo DEX — Aptos 去中心化交易所

[打开 Puffo DEX](https://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.inbrowser.link/index.html) · [快速开始](guides/get-started.md) · [协议功能](protocol-features.md) · [Aptos DEX 集成指南](developers/integration.md) · [English](../README.md)

Puffo DEX 是 Aptos 上的去中心化交易所。任何人都可以连接 Aptos 钱包，兑换代币、创建资金池或提供流动性，无需许可。

**Puffo CPMM** 是用 Move 编写的恒定乘积自动做市商（AMM）。每个交易对对应一个资金池。首次注入流动性时，两种资产的比例决定初始价格。此后的每次兑换都会改变池内的储备比例。

## 兑换代币与提供流动性

| 操作 | 使用方式 |
| --- | --- |
| [兑换代币](guides/swap.md) | 可以直接兑换，也可以通过中间资产进行多跳兑换。固定输入时设置最低到账量，固定输出时设置最高支付量。 |
| [创建资金池](guides/manage-liquidity.md) | 通过元数据地址选择两种 Aptos 同质化资产（FA）。资金池地址也是该池 LP 代币的元数据地址。 |
| [管理流动性](guides/manage-liquidity.md) | 按池内当前比例存入两种资产，获得 LP 代币。销毁 LP 代币即可按份额赎回两种资产。 |

兑换时[每跳收取 0.25% 手续费](protocol/fees-and-settlement.md)。通过[兑换 100 APT 的示例](protocol/how-cpmm-works.md)，可以了解资金池深度如何影响到账数量。交易失败时，请查看[常见问题](guides/troubleshooting.md)。

## 带税代币与流动性识别

Puffo 支持普通 FA 和可调度同质化资产（DFA）。如果代币收取转账税，固定输入兑换会按资金池实际收到的数量定价。合约根据接收方余额的净增量，检查是否达到你设置的最低到账量。

代币发行方可以利用[流动性上下文](protocol/fa-and-dfa.md)，在用户添加或移除流动性时免收转账税。发行方可在 DFA 钩子中调用 `liquidity_context::is_liquidity_transfer` 判断本次转账是否属于流动性操作。只有池模块能为自己的金库设置该标记。兑换、闪电交换和直接转账都不会触发这一标记。

## 使用 Aptos Move 构建 DeFi 应用

* **兑换与流动性。** 参考[路由接口和 TypeScript 示例](developers/integration.md#按路径兑换)构建交易。合约金额参数使用资产最小单位。开发者可以直接在链上查询交易对列表、储备、金库余额和 LP 供应量。
* **TWAP 价格预言机。** 使用 `oracle` 查询观测窗口内的时间加权平均价。详见[如何创建和更新观察器](developers/integration.md#twap-观察器)。
* **[闪电交换](developers/integration.md#组合闪电交换)。** Move 脚本或模块可以从池中借入一种或两种资产，执行自定义逻辑，并在同一笔交易中完成还款。

集成前，请确认目标网络的[合约地址](developers/contract-addresses.md)，并[核对 Move 模块 ABI](developers/local-development.md)。协议术语见[术语表](glossary.md)。

## 通过 IPFS 访问 Puffo DEX

如果默认入口无法访问，可复制下方的 **IPNS 名称**，[通过自己的 IPFS 网关访问](guides/ipfs.md)。

```text
k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc
```
