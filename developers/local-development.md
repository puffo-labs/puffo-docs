---
description: "Check Puffo CPMM entry functions, views, and argument types against the deployed Aptos Move modules before integrating."
---

# Verify the Move module ABI

Puffo CPMM is integrated through its **published modules and ABI**. Swaps, liquidity changes, event indexing, and calls to `router`, `swap`, and `oracle` use that ABI.

## Confirm the live ABI

1. Open the [package address](contract-addresses.md) for the target network in a block explorer.
2. Under **Modules**, confirm that `router`, `swap`, and `oracle` are present.
3. Expand each module and compare **entry** and **view** names and argument types with [Integrate CPMM](integration.md).
4. Views such as `swap::all_pairs_length()`, `swap::pair_address(a, b)`, and `swap::token_reserves(a, b)` can be called through REST or a block explorer.

REST base URLs are listed on the contract address page. A missing function or a different signature usually means the network or package address is incorrect.

## Call the public ABI

* **View:** quote and query pools with `get_amounts_out`, `get_amounts_in`, `pair_address`, `token_reserves`, and related functions.
* **Entry:** submit the same payload from a wallet or SDK.
* **Events:** index `TradeDelivered`, `LiquidityDelivered`, `Swap`, and pair lifecycle events from transaction records.

The abort code of a failed transaction is shown in a block explorer. Compare it with the public error constants in the module ABI.
