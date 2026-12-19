---
description: "Find Puffo CPMM package addresses, chain IDs, and fullnode REST API endpoints for Aptos mainnet and testnet."
---

# Aptos contract addresses

The following are the deployed package addresses and network parameters. Before integration, confirm on the target network that the module ABI exists, using a block explorer or the REST API.

## Aptos testnet

| Item | Value |
| --- | --- |
| CPMM package (`puffo_cpmm`) | [`0x4cab42714993161f80973f28c61226557c450647a19a3335ba7a5cd7a6de7f40`](https://explorer.aptoslabs.com/account/0x4cab42714993161f80973f28c61226557c450647a19a3335ba7a5cd7a6de7f40?network=testnet) |
| Chain ID | `2` |
| Fullnode REST | `https://api.testnet.aptoslabs.com/v1` |

## Aptos mainnet

| Item | Value |
| --- | --- |
| CPMM package (`puffo_cpmm`) | [`0xa9d0cf867812b5c95678147e504b58c1ee401465fdc4c264167763c47fd6d19e`](https://explorer.aptoslabs.com/account/0xa9d0cf867812b5c95678147e504b58c1ee401465fdc4c264167763c47fd6d19e?network=mainnet) |
| Chain ID | `1` |
| Fullnode REST | `https://api.mainnet.aptoslabs.com/v1` |

## Modules

| Module | Role |
| --- | --- |
| `router` | Create a pool, add and remove liquidity, single-hop and multi-hop swaps, path quotes |
| `swap` | Factory, pools, LP, reserves, flash swaps, cumulative prices, `sync` |
| `oracle` | Fixed-window TWAP observers |
| `liquidity_context` | Authenticated flag external token hooks can query during add and remove liquidity |
| `math` | Integer square root and helpers |

The namespace is `puffo_cpmm`. Function identifiers have the following form:

```text
0x<CPMM>::router::swap_input
0x<CPMM>::swap::pair_address
0x<CPMM>::oracle::consult
```

## Confirm modules

Open a link in the tables above, open **Modules**, and confirm that `router`, `swap`, and `oracle` are visible. Calling the view `swap::all_pairs_length()` confirms that the node and address are correct.
