---
description: "了解每跳 0.25% 手续费、Aptos Gas 和代币转账税如何影响兑换，以及 Puffo CPMM 如何核对实际到账金额。"
---

# 兑换手续费与结算

## 交易手续费

每跳收取 **25 bps（0.25%）**。费率因子与 PancakeSwap V2 相同：

```text
amount_out = floor(amount_in × 9975 × reserve_out
                   / (reserve_in × 10000 + amount_in × 9975))
```

手续费留在池内，由 LP 按份额分享。闪电交换使用同一费率，并在还款时按实时余额检查费用调整后的 `k`。

## 协议费（可选）

协议费开启时，添加或移除流动性可能按池子增长额外铸造一部分协议 LP，从而略微改变流动性份额：

```text
protocol_lp = floor(total_supply × (sqrt(k) - sqrt(k_last)) × 8
                    / (sqrt(k_last) × 17 + sqrt(k) × 8))
```

`k_last` 在流动性事件后更新。协议费关闭时，该值置零。

## 结算规则

| 操作 | 规则 |
| --- | --- |
| 精确输入 | 先执行输入侧钩子；按金库实际增量计算输出；`min_out` 检查接收方净增量 |
| 精确输出 | 先按缓存储备反算各跳输入，再执行；同时检查到账与 `max_in`；未知税费可能导致回滚 |
| 添加流动性 | 只提取最优比例的金额；`min_*` 检查实际入池量；两侧税费不一致时按较小一侧铸造 LP |
| 移除流动性 | `min_*` 检查接收方净到账；提现钩子不得额外减少其余 LP 的份额 |
| 用户提现 | 实际扣减不得超过请求量；池操作持有锁，dispatch 层拒绝重入 |

`get_amounts_out` 与 `get_amounts_in` 读取缓存储备，不预测税费，也不预测重复使用同一池的影响。执行结果以 Router 的 `TradeDelivered` 与 `LiquidityDelivered` 事件为准。`Swap.amount_out` 是税前提取请求量。

## Gas 与代币税

* Aptos Gas 以 APT 支付，与池手续费无关。
* 发行方定义的 DFA 转账税由钩子执行，不属于 CPMM 协议费。调用方应在设置 `min_out` 时计入该税。见 [FA 与 DFA](fa-and-dfa.md)。
