---
description: "Diagnose gateway errors, wallet network mismatches, failed swaps, transfer taxes, and unexpected LP amounts on Puffo DEX."
---

# Troubleshoot Puffo DEX

## Puffo DEX does not load

If the default gateway times out or the page stays blank, try [opening Puffo DEX through your own IPFS gateway](ipfs.md). If the page loads but balances or quotes are missing, check the Aptos network and fullnode REST API in the app settings.

## The transaction fails in the wallet or aborts on-chain

Compare the abort code in the block explorer transaction details with the public error constants in the module ABI:

| Symptom | Common cause | Action |
| --- | --- | --- |
| Transaction expired | The wallet or SDK `expiration_timestamp_secs` has passed | Refresh the quote, sign again, and extend the transaction expiry if needed |
| Slippage or minimum amount out | Reserves have changed, or transfer tax was not included | Increase slippage tolerance, reduce the trade size, or use exact input with a lower `min_out` |
| Payment exceeds the cap | Exact output requires more input than `max_in` | Increase `max_in`, or use exact input |
| Pool does not exist | A hop has no pool or no liquidity | Call `create_pair` or `add_liquidity` first, or use another path |
| Insufficient balance | The primary store balance is insufficient, or no APT was reserved for gas | Check asset balances and APT |
| Invalid path | Adjacent assets are the same, or an address is not Metadata | Check `path` |

## The quote and the amount received differ substantially

* Quotes use **cached reserves**. They do not model custom DFA taxes or reserve changes from using the same pool more than once.
* Exact-input execution prices from the **amount actually credited to the vault** and checks the recipient’s net increase.
* If another transaction executes first, slippage is added to this trade’s price impact. Reduce the size or increase the slippage tolerance.

## LP received is less than expected

* The first deposit locks 1,000 LP atomic units.
* If the two sides are taxed at different rates, LP is minted from the smaller effective share. The surplus may remain in the pool.
* When the protocol fee is enabled, adding or removing liquidity may mint protocol LP first and slightly change the share.

## A flash borrow cannot be completed

A flash swap must run `flash_borrow`, the calling logic, and `flash_repay` inside **one Move transaction**. It cannot be split into two transactions. Compose these public functions in the caller’s script or module.

## Network or wallet mismatch

The wallet network, the network selected in the application, and the chain ID in the transaction must match. An incorrect network can appear as a missing module or a zero balance. If the APT balance is insufficient for gas, the transaction cannot be submitted.
