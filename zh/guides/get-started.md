---
description: "连接 Aptos 钱包，选择主网或测试网，核对资产地址并查询首笔 Puffo DEX 交易的执行结果。"
---

# Puffo DEX 快速开始

在 Puffo DEX 兑换代币或提供流动性前，先连接 Aptos 钱包并选择网络。签名后，通过交易哈希查询链上执行结果。

## 1. 准备钱包与网络

1. 安装支持 Fungible Asset 的 Aptos 钱包（例如 Petra、OKX）。
2. [打开 Puffo DEX](https://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.inbrowser.link/index.html)，将钱包网络切换到目标网络（测试网或主网）。
3. 账户中保留少量 **APT** 用于支付 Gas。兑换需要支付资产；添加流动性需要两侧资产。

如果你有自己的 IPFS 网关，可[复制 Puffo DEX 的 IPNS 名称并按示例拼接网址](ipfs.md)。

各网络的包地址见[合约地址](../developers/contract-addresses.md)。

## 2. 确认资产地址

Aptos 上名称相同的代币可以是不同资产。提交交易前应核对 **FA 元数据地址**，不以名称或简称作为唯一依据。

* APT 的 FA 元数据地址为 `0xa`。
* 其他资产从发行方、区块浏览器账户页或已验证列表复制完整地址。
* DEX 应用支持粘贴元数据地址以导入资产。

## 3. 选择操作

| 下一步 | 说明 |
| --- | --- |
| [兑换资产](swap.md) | 单跳与多跳兑换、滑点与最低到账 |
| [管理流动性](manage-liquidity.md) | 创建资金池、添加与移除流动性、查询仓位 |

## 4. 确认交易

在钱包批准前核对以下各项：

* 网络
* 输入资产与输出资产的元数据地址
* 数量（注意小数位；合约参数使用最小单位）
* 接收地址（可与发送方不同）

钱包返回交易哈希后，在区块浏览器中查看执行状态。RPC 超时不表示交易失败。应先根据哈希查询，再决定是否重新提交。

交易失败或到账与预期不符时，见[常见问题](troubleshooting.md)。
