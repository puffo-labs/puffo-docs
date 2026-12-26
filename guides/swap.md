---
description: "Swap FA and DFA tokens on Puffo DEX. Compare single-hop and multi-hop routes, set slippage limits, and account for transfer taxes."
---

# Swap tokens on Aptos

Open [Puffo DEX](https://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.inbrowser.link/index.html) and select **Swap**.

## Steps

1. Connect a wallet and confirm that the network matches the [contract addresses](../developers/contract-addresses.md).
2. Select or paste the FA metadata addresses of the **input asset** and the **output asset**.
3. Enter the input amount to view the expected output and **minimum received**, or enter the output amount to view the expected input and **maximum paid**.
4. When the route includes intermediate assets, enter the metadata addresses in order under advanced routing. The path must contain at least the two endpoints. Each adjacent pair must already have liquidity.
5. On the confirmation page, check the path, amounts, and recipient, then approve the transaction in the wallet.

The application converts the slippage setting into `min_out` or `max_in`. Transaction expiry is controlled by the wallet or SDK field `expiration_timestamp_secs`. Quotes are typically valid for a short interval, such as 30 seconds. Refresh an expired quote before signing.

## Exact input and exact output

| Mode | Specified parameter | Contract check | Entry |
| --- | --- | --- | --- |
| Exact input | Input amount `amount_in` | Recipient net credit ≥ `min_out` | `swap_input` / `swap_input_path` |
| Exact output | Output amount `amount_out` | Amount paid ≤ `max_in`, and the specified output is delivered | `swap_output` / `swap_output_path` |

A taxed DFA should use exact input, with the expected after-tax amount included in `min_out`. Exact output requires that each hop still receives the required amount after hooks run. If the tax rule is unknown, the transaction may abort.

## Fees and gas

* The pool fee is **0.25%** per hop and is included in reserve quotes.
* Gas is paid in APT and is separate from the pool fee.
* An asset’s transfer tax is defined by the issuer’s hook and is not the CPMM fee. See [Fees and settlement](../protocol/fees-and-settlement.md).

## Multi-hop paths

* A path is an array of metadata addresses, for example `[A, B, C]`.
* Adjacent addresses must be different.
* Intermediate assets move between pools as FA values. The caller does not need a balance of the intermediate asset.
* A static quote uses the **cached reserves before the trade** on each hop. It does not simulate reserve changes from reusing the same pool, and it does not predict custom taxes. Exact-input execution prices the output from the amount actually credited to the vault and checks the final net credit.

The pricing formula and numerical examples are in [How CPMM works](../protocol/how-cpmm-works.md).
