# Tokenized Pools

The Pools page lists Uniswap v4 pools for supported assets, with live statistics read directly from the chain.

## Which pools are listed

Anyone can create a Uniswap v4 pool, and Robinhood Chain mainnet has more than a million of them, most of them empty or
spam. Arclune scans the PoolManager and keeps, for each pair, the single pool with the most active liquidity that meets all
of these rules:

- One side is a supported Stock Token or ETH, and the other side is USDG or ETH.
- The pool has no hook contract, so its behavior is the standard Uniswap v4 logic.
- The pool fee is 1% or less.
- The pool holds at least one active liquidity position.

The list is a snapshot that is refreshed periodically. New events after the snapshot are read live, so balances stay
current.

## How statistics are calculated

| Statistic | How |
| :--- | :--- |
| TVL | The value of the tokens held by all positions in the pool at the current pool price, valued at live market prices |
| 24h volume | The sum of all Swap events of the pool in the last 24 hours, measured on the quote side |
| 24h fees | Each swap multiplied by the fee charged at that time |
| Estimated yearly fees on a deposit | Assumes the last 24 hours of fees repeat for a year and that your share of the pool stays the same. It is an estimate, not a promise |

## Adding liquidity

Adding liquidity creates a concentrated Uniswap v4 position through the PositionManager, in a range of about 10% above and
below the current price. You enter the amount of one token; Arclune calculates how much of the other token the range
needs. The position is minted as an NFT to your wallet and earns a share of pool fees while the price stays inside its
range.

ERC-20 tokens are approved for Permit2 once, and the PositionManager is allowed through Permit2 for 30 days, so later
deposits need only one confirmation. If your wallet supports batched calls, approvals and the deposit can be confirmed
together.

## Portfolio and Dashboard

Portfolio reads the balances of the connected address directly from the chain: native ETH, USDG and every supported Stock
Token. Each holding is valued at the live price, and the page shows total value, weight per asset, 24h change, best
performer and largest holding.

Dashboard summarizes your net worth and links to the main actions. Both pages only read data. They never ask for a
signature and cannot move funds. Liquidity positions, Morpho positions and Arcus accounts are shown on their own pages.
