---
description: "用 TypeScript 构建兑换交易，查询资金池和 TWAP 预言机，并在 Aptos Move 中组合闪电交换。"
---

# 在 Aptos 上集成 Puffo CPMM

在 Aptos 上集成 Puffo DEX 时，先确认目标网络的 [Puffo CPMM 包地址](contract-addresses.md)。通过 `router` 兑换代币和管理流动性，通过 `swap` 查询资金池或执行闪电交换，通过 `oracle` 查询时间加权平均价。

资产以 FA 元数据地址标识。账户使用 primary store；每个池有两个专用金库 store。协议支持普通 FA 与带税 DFA。

机制说明见 [CPMM 如何运作](../protocol/how-cpmm-works.md)。

## 发现资金池

| 视图 | 返回 |
| --- | --- |
| `swap::all_pairs_length()`、`swap::pair_at(index)` | 注册表大小与第 `index` 个池地址 |
| `swap::pair_address(a, b)`、`swap::is_pair_created(a, b)` | 确定性池地址与是否已创建 |
| `swap::token_reserves(a, b)` | 按传入顺序的缓存储备与时间戳 |
| `swap::pool_assets(pool)`、`pool_stores(pool)`、`token_balances(pool)` | 排序后的资产、金库、实时余额 |
| `swap::total_lp_supply(pool)`、`swap::lp_balance(owner, pool)` | LP 供应与余额 |

两元数据地址排序后唯一对应一个池。池地址即 LP 元数据地址。LP 精度为 8。

维护：`sync(a, b)` 将实时余额写入缓存储备，任何地址均可调用。空池中的误转余额在首次铸造 LP 时自动清除，以免影响初始价格。已有 LP 的池中，误转入金库的资产归属于 LP。

## 按路径兑换

```text
router::get_amounts_out(amount_in, path) -> vector<u64>
router::get_amounts_in(amount_out, path) -> vector<u64>

router::swap_input_path(path, amount_in, min_out, recipient)
router::swap_output_path(path, amount_out, max_in, recipient)
```

单跳也可使用 `swap_input` 与 `swap_output`，以两个 Metadata 对象代替 path。金额为最小单位。过期时间由交易自身的 `expiration_timestamp_secs` 控制，router 不再另设 deadline。signer 由交易提供。

路径至少包含两个地址，相邻地址必须不同。中间 FA 在池之间直接传递。静态报价不模拟重复使用同一池，也不模拟自定义税。精确输入在执行时按实际入账定价，并以净到账校验 `min_out`。

以下为 TypeScript 概念示例。地址与 SDK 版本按项目调整：

```ts
await aptos.transaction.build.simple({
  sender: account.accountAddress,
  data: {
    function: `${CPMM}::router::swap_input`,
    functionArguments: [
      inputMetadata, // Object address
      outputMetadata,
      amountIn,
      minOut,
      recipient,
    ],
  },
});
```

钱包适配器将 entry 载荷交给 `signAndSubmitTransaction`，由钱包构造并签名。

## 管理流动性

```text
router::create_pair(a, b)
router::add_liquidity(a, b, desired_a, desired_b, min_a, min_b, recipient)
router::remove_liquidity(a, b, liquidity, min_a, min_b, recipient)
```

`add_liquidity` 可自动创建资金池。`desired_*` 是最大扣款；`min_*` 检查实际入池量或接收方净到账。首次铸造锁定 1,000 个 LP 最小单位。协议费开启时，添加或移除流动性可能额外铸造协议 LP。

## TWAP 观察器

```text
swap::current_cumulative_prices(pool)  # 只读推算至当前秒

oracle::create(sender, token_a, token_b, period_seconds)
oracle::oracle_address(owner, a, b, period) -> address
oracle::update(oracle_address)
oracle::consult(oracle, input_metadata, amount_in, max_age_seconds)
    -> (amount_out, observation_timestamp)
oracle::observation(oracle_address)
    -> (pool, period, timestamp_last, price0_avg, price1_avg, ready)
```

创建观察器时，池必须已有储备，且价格累加器已初始化。当前版本在创建资金池时初始化累加器；旧池需要先发生一次兑换、流动性变更或 `sync`。至少经过一个 `period` 后才能调用 `update`。观察器未就绪或超过 `max_age` 时，`consult` 拒绝查询。两个方向的均价不能互相取倒数代替。报价使用最小单位，不包含交易税。

## 组合闪电交换

```text
swap::flash_borrow(sender, pool, amount0_out, amount1_out)
    -> (FungibleAsset, FungibleAsset, FlashReceipt)
swap::flash_repay(receipt, repayment0, repayment1)
```

资产顺序以 `pool_assets(pool)` 为准。`FlashReceipt` 不具备 copy、drop 与 store，只能由 `flash_repay` 消费。借款期间该池保持锁定。未使用的一侧传入对应 metadata 的零值 FA。同币还款的最低数量约为 `ceil(out × 10000 / 9975)`。

上述函数为 `public` 函数，供 Move 脚本或调用方模块在**同一笔交易**内组合。不能拆成两笔钱包入口交易。调用顺序如下：

```text
(fa0, fa1, receipt) = flash_borrow(...)
# 使用借出的 FA。按需要合并手续费，或以另一种资产还款。
flash_repay(receipt, repayment0, repayment1)
```

## 事件（索引）

| 事件 | 含义 |
| --- | --- |
| `PairCreated`、`LiquidityAdded`、`LiquidityRemoved`、`Swap`、`Sync`、`Skimmed`（仅首笔加池清空空池误转） | 池与储备生命周期 |
| `TradeDelivered`、`LiquidityDelivered` | Router 层最终净到账 |
| `FlashSwap` | 闪电借还 |
| `ObservationCreated`、`ObservationUpdated` | TWAP |

索引实际到账数量时使用 Delivered 事件。`Swap.amount_out` 为税前提取请求量。

## 公开模块

集成使用已发布包的 ABI。该 ABI 可从 REST 或区块浏览器读取。

| 模块 | 公开能力 |
| --- | --- |
| `router` | 建池、加减流动性、精确输入/输出兑换（单跳与路径）、`get_amounts_out` / `get_amounts_in` |
| `swap` | 交易对注册与查询、储备/余额/LP、`sync`、闪电借还、累计价格 |
| `oracle` | 创建 / 更新 / 查询 TWAP 观察器 |

函数名与参数类型以目标网络上的实时模块 ABI 为准。见[合约地址](contract-addresses.md)与[核对链上公开接口](local-development.md)。
