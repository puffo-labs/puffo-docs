---
description: "Explore multi-hop swaps, liquidity pools, transfer tax hooks, TWAP price oracles, and flash swaps on Puffo DEX."
---

# Puffo CPMM features

Puffo CPMM powers swaps and liquidity pools on Puffo DEX. Anyone can create a pool for two Aptos fungible assets, including tokens with custom transfer hooks.

## Create and discover pools

Each pair of FA metadata addresses maps to one pool. Call `create_pair` to create an empty pool, or create it automatically in `add_liquidity`. The first deposit sets the initial price. An on-chain table stores the pair list. Pairs can be read by index, and the deterministic pool address can be derived from the two metadata addresses. See [Manage liquidity](guides/manage-liquidity.md) and [Integrate CPMM](developers/integration.md).

## Single-hop and multi-hop swaps

Two assets can be swapped directly, or through a path of metadata addresses. Exact input specifies the amount paid and checks the final minimum received. Exact output specifies the amount received and checks the maximum paid. A taxed asset should use exact input, with the expected after-tax amount set in `min_out`. See [Swap assets](guides/swap.md) and [How CPMM works](protocol/how-cpmm-works.md).

## Add and remove liquidity

Depositing both assets mints transferable LP with 8 decimals. For an existing pool, the router selects the optimal deposit within both budgets at the pool ratio. `min_a` and `min_b` check the amounts actually credited. Burning LP redeems both assets. Minimum amounts are checked against the recipient’s net increase. The first deposit locks 1,000 LP atomic units. See [Manage liquidity](guides/manage-liquidity.md).

## Liquidity context

During vault transfers for add and remove liquidity, the protocol provides an authenticated `liquidity_context`. Deposit and withdraw hooks on an external token can call `is_liquidity_transfer` to distinguish a liquidity change from a swap. Swaps, flash swaps, and direct transfers do not activate the flag. See [FA and DFA](protocol/fa-and-dfa.md).

## TWAP price oracles

A pool accumulates UQ112x112 reserve prices in both directions. A fixed-window observer can be created. After one period, call `update`, then `consult` for the average price. Advancing an observation requires a transaction. The protocol does not schedule updates. See [Integrate CPMM](developers/integration.md).

## Flash swaps in Aptos Move

A Move script or module can borrow one or both assets in the same transaction, run caller logic, and then repay. The repayment receipt `FlashReceipt` has no copy, drop, or store ability, so repayment must complete in that transaction. Two separate wallet entry transactions cannot complete a flash swap. See [Integrate CPMM](developers/integration.md).

## Reserve maintenance and protocol fee

Any address may call `sync` to write live vault balances into the cached reserves. In a pool that already has LP, assets sent to the vaults accrue to LP. When the protocol fee is enabled, adding or removing liquidity may mint additional protocol LP and slightly change shares. See [Fees and settlement](protocol/fees-and-settlement.md).

## Usage

Use [Puffo DEX](https://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.inbrowser.link/index.html) to check quotes, set slippage, choose routes, and manage positions. Settlement is always performed by on-chain `router` and `swap`. See [Get started](guides/get-started.md).
