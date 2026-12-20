# Swap

Swap exchanges one token for another through Uniswap v4 pools. It is available on the Swap page, in the swap dialog opened
from tables, and in the Buy and Sell panel on every asset page.

## Quotes

As soon as you enter an amount, Arclune asks the Uniswap v4 Quoter contract how much you would receive. This is a
read-only simulation against the current pool state, so it is exact at that moment and costs nothing. Quotes refresh every
15 seconds. You do not need to connect a wallet to see a quote.

## Routing

For each pair, Arclune considers two kinds of route and picks the one that returns the most:

| Route | Pools |
| :--- | :--- |
| Direct | One pool that holds both tokens, for example TSLA/USDG |
| Via ETH | Two pools, from your token to ETH and from ETH to the token you want, for example TSLA to ETH to SPY |

The pool fee shown is the total of all pools on the chosen route.

## Slippage and minimum received

Prices can move between the quote and the moment your transaction is included in a block. Your slippage tolerance (0.5%
by default, adjustable in the swap settings) sets the minimum you accept. Minimum received equals the quote multiplied by
(1 minus slippage). If the pool would return less than that, the swap reverts and your tokens stay in your wallet. You
still pay gas for a reverted transaction.

## Deadline

Each swap expires 10 minutes after you confirm it. A transaction stuck in the queue longer than that reverts instead of
executing at an old price.

## Approvals with Permit2

Swapping native ETH never needs an approval: it is always a single transaction. Swapping an ERC-20 token such as USDG or
a Stock Token uses Permit2, the standard Uniswap allowance contract:

1. The first time you swap a token, you send one approval transaction that lets Permit2 move that token. This happens once
   per token.
2. Before a swap, you sign a Permit2 message (no gas) that allows the Universal Router to spend that token for 30 days.
3. The signature and the swap are sent together in one transaction.
4. After the first time, each swap of the same token within 30 days is a single transaction.

## Fees

Arclune adds no fee of its own. You pay the pool fee, which goes to liquidity providers and is set by each pool, and
network gas in ETH.

## Button states

| Button says | Meaning |
| :--- | :--- |
| Connect wallet | Connect a wallet to swap. Quotes are still shown |
| Switch to Robinhood Chain | Your wallet is on another network |
| Insufficient (token) | The amount is above your balance |
| No pool for this pair | No listed pool or ETH route connects the two tokens |
| Not enough liquidity | The pools on the route cannot fill this amount. Try a smaller amount |
| Fetching quote… | The quote is being read from the chain |

## Contracts used

Arclune calls only these existing Uniswap v4 contracts for swaps and liquidity. The addresses are the same on mainnet and
the development network. The full list is in [Arclune-apps/interfaces](https://github.com/Arclune-apps/interfaces).

| Contract | Address |
| :--- | :--- |
| `poolManager` | `0x8366a39cc670b4001a1121b8f6a443a643e40951` |
| `universalRouter` | `0x8876789976decbfcbbbe364623c63652db8c0904` |
| `quoter` | `0x8dc178efb8111bb0973dd9d722ebeff267c98f94` |
| `positionManager` | `0x58daec3116aae6d93017baaea7749052e8a04fa7` |
| `stateView` | `0xf3334192d15450cdd385c8b70e03f9a6bd9e673b` |
| `permit2` | `0x000000000022D473030F116dDEE9F6B43aC78BA3` |

USDG on mainnet is `0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168`. Stock Token addresses are shown on each asset page and
come from the Robinhood public API. Always compare a token address with the one on its asset page before trading: many
fake tokens reuse the same name and symbol.
