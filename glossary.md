---
description: "Look up Aptos DeFi terms used in Puffo DEX, including AMM, CPMM, FA, DFA, LP tokens, slippage, and TWAP."
---

# Puffo DEX glossary

| Term | Meaning |
| --- | --- |
| **AMM** | An automated market maker uses a pricing rule and pool balances to quote trades. Puffo uses a constant product AMM. |
| **Atomic unit** | Smallest indivisible amount of an asset. An 8-decimal token has 10⁸ atomic units per whole token. Contract args and events use atomic units. |
| **bps** | Basis points. 25 bps = 0.25%. Puffo CPMM charges 25 bps per hop. |
| **CPMM** | Constant-product market maker: `x × y = k` (checked with fee-adjusted balances on trade). [How CPMM works](protocol/how-cpmm-works.md) |
| **DEX** | A decentralized exchange. On Puffo DEX, users sign swaps with their wallets and Aptos Move contracts settle the trades. |
| **DFA** | Dispatchable fungible asset—an Aptos FA with custom transfer hooks (for example transfer tax). CPMM supports DFAs. |
| **Exact input / exact output** | Exact input fixes pay amount and min out; exact output fixes receive amount and max in. |
| **FA metadata address** | Object address that uniquely identifies an Aptos fungible asset. Display names may be repeated. Metadata addresses may not. APT FA is `0xa`. |
| **Flash swap** | Borrow pool assets and repay in the same transaction under the fee-adjusted invariant. |
| **Impermanent loss** | Difference between the value of an LP position and the value of holding both assets, caused by changes in the pool ratio as trades execute. |
| **LP token** | Transferable FA for a pool share; metadata address equals the pool address. Burn to redeem both underlyings. |
| **Liquidity context** | Flag the pool module sets during add and remove liquidity vault transfers and clears when those transfers finish. External token hooks query it with `is_liquidity_transfer` to distinguish liquidity changes from swaps. |
| **Min out / max in** | On-chain limits from slippage settings. Checked against actual balance changes. |
| **Price impact** | Price change caused by one trade relative to pool depth. It is distinct from slippage. |
| **Primary store** | Default balance location of an asset for an account. Wallet balances and LP balances are normally read from this location. |
| **Protocol fee** | Optional fee. Adding or removing liquidity may mint additional protocol LP and slightly change liquidity shares. |
| **Reserves** | Cached balances used for quotes. Live vault balances can differ until `sync`. |
| **Slippage** | Difference between a quote and the execution result. A common cause is another trade changing the reserves first. |
| **TWAP** | Time-weighted average price over an observation window. |
| **Code object** | Aptos object that holds published modules. `puffo_cpmm` deploys as a code object; integrators only need its address and public ABI. |
