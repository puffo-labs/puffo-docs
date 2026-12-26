---
description: "Create a liquidity pool on Aptos, add both assets to receive LP tokens, and redeem your share on Puffo DEX."
---

# Create and manage liquidity pools

A pool holds two assets. The LP token represents a holder’s share of the pool balances. **The pool address is the FA metadata address of that pool’s LP token.**

Open [Puffo DEX](https://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.inbrowser.link/index.html) and select **Pools**. For programmatic calls, see [Integrate CPMM](../developers/integration.md).

## Create a pool or add liquidity

1. Open the Pools page, select an existing pool, or enter two different FA metadata addresses.
2. If the pool does not exist, adding liquidity creates the pair. An empty pool can also be created first and funded later.
3. Enter the maximum budget for each side and the minimum amount accepted into the pool.
4. The first deposit sets the initial price. Later deposits transfer only the optimal amounts within the budgets at the current pool ratio. Any remainder stays in the sender’s account.
5. Confirm the LP recipient and sign in the wallet.

On the first LP mint, the contract permanently locks **1,000 LP atomic units**. The remaining LP is minted to the recipient.

Example: a pool holds 1,000 APT and 2,000 units of another asset. With budgets of 10 APT and 25 units, the deposit uses about 10 APT and 20 units. The remaining 5 units stay in the sender’s account. If an asset charges a transfer tax, set the minimum credited amount from the amount that actually enters the vault.

Before the first deposit into an empty pool, confirm the price implied by the two amounts. If that ratio differs from the external market price, later arbitrage changes the pool ratio and therefore the asset mix received on redemption.

## Remove liquidity

1. Select a position and enter the LP amount or percentage to burn.
2. Set the minimum amount out for each asset and the recipient address.
3. After confirmation, the contract burns the LP and pays both assets from the vaults in proportion to the share. Minimum amounts are checked against the **recipient’s actual balance increase**, which includes withdraw tax.

Swap fees remain in the pool and are included in the balances redeemed later. A change in relative price can still make the position worth less than holding both assets, which is impermanent loss.

Share calculations are in [How CPMM works](../protocol/how-cpmm-works.md).
