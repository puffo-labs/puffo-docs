---
description: "See how the 0.25% fee per hop, Aptos gas, and token transfer taxes affect swaps, and how Puffo CPMM checks settlement."
---

# Swap fees and settlement

## Swap fee

Each hop charges **25 bps (0.25%)**. The fee factor matches PancakeSwap V2:

```text
amount_out = floor(amount_in × 9975 × reserve_out
                   / (reserve_in × 10000 + amount_in × 9975))
```

The fee remains in the pool and is shared by LP in proportion to supply. A flash swap uses the same rate and checks the fee-adjusted `k` against live balances at repayment.

## Protocol fee (optional)

When the protocol fee is enabled, adding or removing liquidity may mint additional protocol LP from pool growth. That mint slightly changes liquidity shares:

```text
protocol_lp = floor(total_supply × (sqrt(k) - sqrt(k_last)) × 8
                    / (sqrt(k_last) × 17 + sqrt(k) × 8))
```

`k_last` is updated after a liquidity event. When the protocol fee is disabled, the value is set to zero.

## Settlement rules

| Operation | Rule |
| --- | --- |
| Exact input | Input-side hooks run first; output is priced from the vault credit; `min_out` checks the recipient’s net increase |
| Exact output | Each hop’s input is calculated from cached reserves, then executed; delivery and `max_in` are both checked; unknown tax can abort the transaction |
| Add liquidity | Only the optimal proportion is withdrawn; `min_*` checks the amount credited; if the two taxes differ, LP is minted from the smaller side |
| Remove liquidity | `min_*` checks the recipient’s net credit; a withdraw hook must not further reduce the share of the remaining LP |
| User withdrawal | The amount debited must not exceed the requested amount; pool operations hold a lock, and the dispatch layer rejects reentrancy |

`get_amounts_out` and `get_amounts_in` read cached reserves. They do not predict taxes or the effect of using the same pool more than once. Execution results are given by the Router events `TradeDelivered` and `LiquidityDelivered`. `Swap.amount_out` is the pre-tax withdrawal request.

## Gas and token tax

* Aptos gas is paid in APT and is separate from the pool fee.
* A DFA transfer tax defined by the issuer is executed by the token hook and is not the CPMM protocol fee. The caller should include that tax when setting `min_out`. See [FA and DFA](fa-and-dfa.md).
