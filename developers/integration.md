---
description: "Use TypeScript to build a swap transaction, query liquidity pools and TWAP oracles, and compose flash swaps in Aptos Move."
---

# Integrate Puffo CPMM on Aptos

For an Aptos DEX integration, start with the [Puffo CPMM package address](contract-addresses.md) for your network. Use `router` for swaps and liquidity, `swap` for pool data and flash swaps, and `oracle` for time-weighted average prices.

Assets are identified by FA metadata address. Accounts use primary stores. Each pool has two dedicated vault stores. The protocol supports plain FA and taxed DFA.

Mechanics are described in [How CPMM works](../protocol/how-cpmm-works.md).

## Discover pools

| View | Returns |
| --- | --- |
| `swap::all_pairs_length()`, `swap::pair_at(index)` | Registry size and pool at `index` |
| `swap::pair_address(a, b)`, `swap::is_pair_created(a, b)` | Deterministic pool address and existence |
| `swap::token_reserves(a, b)` | Cached reserves in call order + timestamp |
| `swap::pool_assets(pool)`, `pool_stores(pool)`, `token_balances(pool)` | Sorted assets, vaults, live balances |
| `swap::total_lp_supply(pool)`, `swap::lp_balance(owner, pool)` | LP supply and balance |

Sorted metadata addresses identify exactly one pool. The pool address is the LP metadata address. LP has 8 decimals.

Maintenance: `sync(a, b)` writes live balances into the cached reserves. Any address may call it. Balances sent to an empty pool are cleared automatically on the first LP mint, so they do not affect the opening price. In a pool that already has LP, assets sent into the vaults accrue to LP.

## Swap along a path

```text
router::get_amounts_out(amount_in, path) -> vector<u64>
router::get_amounts_in(amount_out, path) -> vector<u64>

router::swap_input_path(path, amount_in, min_out, recipient)
router::swap_output_path(path, amount_out, max_in, recipient)
```

A single hop can also use `swap_input` or `swap_output`, with two Metadata objects instead of `path`. Amounts are atomic units. Expiry is controlled by the transaction field `expiration_timestamp_secs`. The router does not set a separate deadline. The transaction supplies the signer.

A path contains at least two addresses, and adjacent addresses must differ. Intermediate FA is passed directly between pools. A static quote does not simulate reuse of the same pool or custom tax. Exact-input execution prices from the amount actually credited and checks net delivery against `min_out`.

The following TypeScript fragment is illustrative. Adjust addresses and the SDK version for the project:

```ts
await aptos.transaction.build.simple({
  sender: account.accountAddress,
  data: {
    function: `${CPMM}::router::swap_input`,
    functionArguments: [
      inputMetadata,
      outputMetadata,
      amountIn,
      minOut,
      recipient,
    ],
  },
});
```

A wallet adapter passes the entry payload to `signAndSubmitTransaction`. The wallet builds and signs the transaction.

## Manage liquidity

```text
router::create_pair(a, b)
router::add_liquidity(a, b, desired_a, desired_b, min_a, min_b, recipient)
router::remove_liquidity(a, b, liquidity, min_a, min_b, recipient)
```

`add_liquidity` can create the pool. `desired_*` is the maximum debit. `min_*` checks the amount credited to the vault or the recipient’s net credit. The first mint locks 1,000 LP atomic units. When the protocol fee is enabled, adding or removing liquidity may also mint protocol LP.

## TWAP observers

```text
swap::current_cumulative_prices(pool)

oracle::create(sender, token_a, token_b, period_seconds)
oracle::oracle_address(owner, a, b, period) -> address
oracle::update(oracle_address)
oracle::consult(oracle, input_metadata, amount_in, max_age_seconds)
    -> (amount_out, observation_timestamp)
oracle::observation(oracle_address)
    -> (pool, period, timestamp_last, price0_avg, price1_avg, ready)
```

Creating an observer requires non-zero reserves and an initialized price accumulator. The current version initializes the accumulator when the pool is created. A legacy pool requires a prior swap, liquidity change, or `sync`. Call `update` only after at least one `period`. `consult` rejects the query when the observer is not ready or when its age exceeds `max_age`. The two directional averages are not reciprocals and cannot be substituted for each other. Quotes use atomic units and exclude swap tax.

## Compose flash swaps

```text
swap::flash_borrow(sender, pool, amount0_out, amount1_out)
    -> (FungibleAsset, FungibleAsset, FlashReceipt)
swap::flash_repay(receipt, repayment0, repayment1)
```

Asset order follows `pool_assets(pool)`. `FlashReceipt` has no copy, drop, or store ability and can be consumed only by `flash_repay`. The pool remains locked during the borrow. Pass a zero-value FA of the corresponding metadata for an unused side. The minimum same-asset repayment is approximately `ceil(out × 10000 / 9975)`.

These `public` functions are composed by a Move script or a calling module inside **one** transaction. They cannot be split into two wallet entry transactions. The call sequence is:

```text
(fa0, fa1, receipt) = flash_borrow(...)
# Use the borrowed FA. Add the fee if required, or repay with the other asset.
flash_repay(receipt, repayment0, repayment1)
```

## Events (indexing)

| Event | Meaning |
| --- | --- |
| `PairCreated`, `LiquidityAdded`, `LiquidityRemoved`, `Swap`, `Sync`, `Skimmed` (first-mint empty-pool sweep only) | Pool lifecycle |
| `TradeDelivered`, `LiquidityDelivered` | Router-level net delivery |
| `FlashSwap` | Flash borrow/repay |
| `ObservationCreated`, `ObservationUpdated` | TWAP |

Use Delivered events when indexing the amount actually received. `Swap.amount_out` is the pre-tax withdrawal request.

## Public modules

Integration uses the ABI of the published package. That ABI can be read from REST or a block explorer.

| Module | Public surface |
| --- | --- |
| `router` | Create pair, add/remove liquidity, exact-in/out swaps (single and path), `get_amounts_out` / `get_amounts_in` |
| `swap` | Pair registry and views, reserves/balances/LP, `sync`, flash borrow/repay, cumulative prices |
| `oracle` | Create / update / consult TWAP observers |

Function names and argument types are defined by the live module ABI on the target network. See [Contract addresses](contract-addresses.md) and [Verify the on-chain package](local-development.md).
