---
description: "Learn how Puffo CPMM settles fee-on-transfer tokens and how DFA hooks can distinguish liquidity changes from swaps."
---

# Aptos FA, DFA, and transfer taxes

On Aptos, a dispatchable fungible asset (DFA) is a fungible asset (FA) with custom hooks. For example, a token can deduct a tax on transfer. Puffo CPMM accounts for this by checking how much reaches the pool and the recipient.

## Settlement path

Every asset is identified by `Object<Metadata>`. User funds move through a **primary store**. A pool vault is a secondary `FungibleStore` held by the pool object. Transfers use `dispatchable_fungible_asset::deposit` and `withdraw`. Balances are read with `derived_balance`. Plain FA and DFA use the same implementation, so DFA limits and tax hooks are executed.

This path follows the Aptos [DFA interaction model](https://aptos.guide/build/smart-contracts/fungible-asset#interacting-with-dispatchable-fungible-asset).

## Effect on transactions

* Tokens with the same name can be different assets. Identify an asset by its metadata address.
* A taxed token should use **exact input**, with the expected after-tax amount written to `min_out`.
* If a hook rejects the transfer, or if the balance unit does not match the withdrawn amount, the whole transaction aborts.
* The token must enable a primary store. Otherwise the wallet account cannot be debited or credited.

## Liquidity context

During add and remove liquidity, the protocol sets `liquidity_context` only while assets move through that pool’s two vaults, and clears it when those transfers finish. External modules query it with `liquidity_context::is_liquidity_transfer`. The function returns true only for that pool’s vault stores while the flag is active. Swaps, flash swaps, and direct transfers do not activate the flag. Callers cannot set it through transaction arguments.

An issuer may read the result in deposit and withdraw hooks and apply different rules to liquidity changes and swaps—for example, waiving buy and sell tax on add and remove liquidity. The protocol does not decide the tax treatment for the token.

## Direct transfers and sync

A direct transfer into a vault is not recorded as a liquidity deposit by that address. In a pool that already has LP, the balance remains in the vault and accrues to LP through live pricing. Calling `sync` writes the live balance into the public reserves. On the first liquidity deposit, the protocol clears balances that were sent to an empty pool, so they do not affect the opening price.

See [Integrate CPMM](../developers/integration.md).
