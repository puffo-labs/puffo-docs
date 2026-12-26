---
description: "Connect an Aptos wallet, choose mainnet or testnet, verify asset addresses, and check your first Puffo DEX transaction."
---

# Get started with Puffo DEX

To swap tokens or provide liquidity on Puffo DEX, connect an Aptos wallet and choose a network. After signing, use the transaction hash to check whether the transaction succeeded on-chain.

## 1. Wallet and network

1. Install an Aptos wallet that supports Fungible Assets, such as Petra or OKX.
2. [Open Puffo DEX](https://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.inbrowser.link/index.html) and set your wallet to the target network (testnet or mainnet).
3. Keep a small **APT** balance for gas. A swap requires the input asset. Adding liquidity requires both assets.

If you run an IPFS gateway, [copy the Puffo DEX IPNS name and build your own URL](ipfs.md).

Package addresses for each network: [Contract addresses](../developers/contract-addresses.md).

## 2. Confirm asset addresses

Tokens with the same name on Aptos can be different assets. Confirm the **FA metadata address** before submitting a transaction. A name or symbol is not a unique identifier.

* The APT FA metadata address is `0xa`.
* For other assets, copy the full address from the issuer, a block explorer account page, or a verified list.
* The DEX application accepts a pasted metadata address for import.

## 3. Choose an operation

| Next | Contents |
| --- | --- |
| [Swap assets](swap.md) | Single- and multi-hop swaps, slippage, and minimum amount out |
| [Manage liquidity](manage-liquidity.md) | Pool creation, add and remove liquidity, and positions |

## 4. Confirm the transaction

Before approval in the wallet, confirm:

* Network
* Metadata addresses of the input and output assets
* Amounts (observe decimals; contract arguments use atomic units)
* Recipient address (it may differ from the sender)

After the wallet returns a transaction hash, check execution status in a block explorer. An RPC timeout does not mean the transaction failed. Query the hash before submitting again.

If execution fails or received amounts differ from the quote, see [Troubleshooting](troubleshooting.md).
