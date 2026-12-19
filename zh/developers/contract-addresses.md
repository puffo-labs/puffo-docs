---
description: "查询 Aptos 主网和测试网上的 Puffo CPMM 合约包地址、链 ID 和全节点 REST API 地址。"
---

# Aptos 合约地址

以下为已部署的包地址与网络参数。集成前，在目标网络通过区块浏览器或 REST API 确认模块 ABI 存在。

## Aptos 测试网

| 项目 | 值 |
| --- | --- |
| CPMM 包（`puffo_cpmm`） | [`0x4cab42714993161f80973f28c61226557c450647a19a3335ba7a5cd7a6de7f40`](https://explorer.aptoslabs.com/account/0x4cab42714993161f80973f28c61226557c450647a19a3335ba7a5cd7a6de7f40?network=testnet) |
| 链 ID | `2` |
| Fullnode REST | `https://api.testnet.aptoslabs.com/v1` |

## Aptos 主网

| 项目 | 值 |
| --- | --- |
| CPMM 包（`puffo_cpmm`） | [`0xa9d0cf867812b5c95678147e504b58c1ee401465fdc4c264167763c47fd6d19e`](https://explorer.aptoslabs.com/account/0xa9d0cf867812b5c95678147e504b58c1ee401465fdc4c264167763c47fd6d19e?network=mainnet) |
| 链 ID | `1` |
| Fullnode REST | `https://api.mainnet.aptoslabs.com/v1` |

## 模块一览

| 模块 | 用途 |
| --- | --- |
| `router` | 创建资金池、添加与移除流动性、单跳与多跳兑换、路径报价 |
| `swap` | Factory、池、LP、储备、闪电交换、累计价格、`sync` |
| `oracle` | 固定窗口 TWAP 观察器 |
| `liquidity_context` | 加减流动性期间供外部代币钩子查询的认证标记 |
| `math` | 整数平方根及其他辅助函数 |

命名空间为 `puffo_cpmm`。函数标识的形式如下：

```text
0x<CPMM>::router::swap_input
0x<CPMM>::swap::pair_address
0x<CPMM>::oracle::consult
```

## 确认模块

打开上表链接，进入 **Modules**，确认可见 `router`、`swap` 与 `oracle`。调用 view `swap::all_pairs_length()` 可确认节点与地址正确。
