---
description: "Follow a 100 APT swap to see how a constant product AMM uses reserves to quote trades and how pool depth affects price impact."
---

# How Puffo CPMM prices swaps

Two pools with the same opening price can still quote differently. A trade changes both balances and the price of the next trade. A trade of the same size has less price impact in a pool with deeper reserves.

## Pool pricing

Each pair has two vaults, one for each asset. A swap deposits the input into one side and withdraws the output from the other. The pool can quote after both sides have liquidity.

Reserves are denoted `x` and `y`. The ideal fee-free model keeps `x × y = k`. On execution, Puffo checks that the **fee-adjusted** product is at least the product before the trade. The fee remains in the pool, so the raw product can increase. Adding or removing liquidity also changes the product.

The first deposit sets the initial ratio. If a pool holds 1,000 APT and 2,000 units of another asset, the spot price is about 2 units per APT. Selling APT increases the APT balance and decreases the other side, so the next unit of APT converts to less of the other asset.

## Example: swap 100 APT

The example sells 100 APT into the pool above. It assumes 8-decimal APT, a 6-decimal counter asset, and full delivery of each transfer.

1. After the 0.25% fee, output is calculated on 99.75 APT. The amount credited to the vault is still 100 APT.
2. The swap receives about **181.40** units of the other asset, at an average price of about 1.814 units per APT.
3. After execution, the pool holds about 1,100 APT and 1,818.60 units. The new spot price is about 1.653.

In a pool ten times deeper (10,000 APT / 20,000 units), the same 100 APT receives about **197.53** units. The price impact is smaller.

**Spot price** is the current reserve ratio. **Price impact** is the price change caused by this trade relative to pool depth. **Slippage** is the difference between the quote and the execution result, for example when another trade executes first.

Exact-input formula, in atomic units, rounded down:

```text
input_with_fee = amount_in × 9,975
amount_out = floor(input_with_fee × reserve_out
                   / (reserve_in × 10,000 + input_with_fee))
```

## Execution checks

* **Exact input.** The caller specifies the amount paid and the minimum amount received. The contract checks the recipient’s actual balance increase, which covers output-side tax.
* **Exact output.** The caller specifies the amount received and the maximum amount paid. The transaction aborts if the required input exceeds the cap or delivery is short. This mode applies to plain FA and to DFA that preserves the transferred amount.
* **Multi-hop.** The path executes in one transaction. If any hop fails or exceeds a limit, the whole transaction aborts. Gas is charged separately. Expiry is controlled by the transaction’s `expiration_timestamp_secs`.
* **Settlement on actual balances.** Each exact-input hop is priced from the vault’s actual credit. After deposit and withdraw hooks finish, the contract checks the fee-adjusted constant product. See [FA and DFA](fa-and-dfa.md).

## LP redemption

A liquidity provider deposits both assets and receives LP. Later deposits select amounts within the budgets at the live ratio and mint LP from the amounts actually credited.

A 5% share of a pool that holds 1,200 APT and 1,800 units of the other asset redeems about 60 APT and 90 units. Rounding, protocol LP minting, and withdraw hooks affect the final amounts. Swap fees remain in the vaults and are included in the balances redeemable by LP. A change in relative price creates impermanent loss.

## Queries and integration

A single trade uses a reserve quote. An average over an interval uses a TWAP observer. The pair registry, reserves, vault balances, and events can be read on-chain. See [Integrate CPMM](../developers/integration.md) and [Fees and settlement](fees-and-settlement.md).
