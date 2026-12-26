---
description: "Swap tokens and create liquidity pools on Puffo DEX. Integrate the Puffo CPMM automated market maker into Aptos DeFi apps with Move."
---

# Puffo DEX — Decentralized Exchange on Aptos

[Open Puffo DEX](https://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.inbrowser.link/index.html) · [Get started](guides/get-started.md) · [Protocol features](protocol-features.md) · [Aptos DEX integration](developers/integration.md) · [中文文档](zh/README.md)

Puffo DEX is a permissionless decentralized exchange on Aptos. Anyone can swap tokens, create liquidity pools, or provide liquidity from an Aptos wallet.

The exchange uses **Puffo CPMM**, a constant product automated market maker (AMM) written in Move. Each pair of assets has one pool. The first deposit sets the opening price, and subsequent swaps change the ratio of the two reserves.

## Trade and provide liquidity

| Task | How it works |
| --- | --- |
| [Swap tokens](guides/swap.md) | Trade directly or route through intermediate assets. Set a minimum amount to receive for exact input or a maximum amount to pay for exact output. |
| [Create a pool](guides/manage-liquidity.md) | Choose two Aptos fungible assets (FA) by metadata address. The pool address also identifies its LP token. |
| [Manage liquidity](guides/manage-liquidity.md) | Deposit both assets in the pool’s current ratio to receive LP tokens. Burn LP tokens to redeem your share of both assets. |

The pool charges a [swap fee of 0.25% per hop](protocol/fees-and-settlement.md). See how pool depth affects the [output of a 100 APT swap](protocol/how-cpmm-works.md). If a transaction fails, check the [troubleshooting guide](guides/troubleshooting.md).

## Fee-on-transfer tokens on Aptos

Puffo supports standard FA and dispatchable fungible assets (DFA). If a token charges a transfer tax, an exact-input swap uses the amount that reaches the pool. The contract checks the recipient’s net balance increase against the minimum you set.

A token issuer can use [liquidity context](protocol/fa-and-dfa.md) to waive transfer tax when a user adds or removes liquidity. The issuer’s DFA hook calls `liquidity_context::is_liquidity_transfer` to check the transfer. Only the pool module can set this flag for its vaults. Swaps, flash swaps, and direct transfers leave it inactive.

## Build DeFi apps with Aptos Move

* **Swaps and liquidity.** Use the [router functions and TypeScript example](developers/integration.md#swap-along-a-path) to build a transaction. Amounts use the smallest unit of each asset. The pool registry, reserves, vault balances, and LP supply are readable on-chain.
* **TWAP price oracles.** Use `oracle` to query a time-weighted average price over an observation window. See [how to create and update an observer](developers/integration.md#twap-observers).
* **[Flash swaps](developers/integration.md#compose-flash-swaps).** A Move script or module can borrow one or both pool assets, run your logic, and repay in the same transaction.

Before integrating, check the [contract addresses](developers/contract-addresses.md) and [verify the Move module ABI](developers/local-development.md) on your target network. See the [glossary](glossary.md) for protocol terms.

## Access Puffo DEX through IPFS

If the default link is unavailable, [open Puffo DEX through your own IPFS gateway](guides/ipfs.md) with this **IPNS name**.

```text
k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc
```
