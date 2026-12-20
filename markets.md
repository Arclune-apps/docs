# Markets and data

Arclune never invents numbers. Every value comes from one of the sources below. If a source cannot be reached, the app
shows a dash or a short message instead of a guess. Each source fails independently.

| Data | Source | Refresh |
| :--- | :--- | :--- |
| Stock Token list and contract addresses | Robinhood public API | Hourly |
| Stock Token prices | Robinhood public API (mid of token bid and ask) | Seconds |
| Price history and charts | Arcus public API, following the Arcus oracle feed | Per interval |
| ETH price | Coinbase public price feed | Seconds |
| Token supply | Read onchain with Multicall3 | Minutes |
| Wallet balances | Read onchain through an RPC node | Live |
| Pool TVL, volume and fees | Read onchain from the Uniswap v4 PoolManager | About 5 minutes |
| Lending markets and vaults | Morpho API and Morpho Blue contract | Minutes |

The same prices, quotes and candles are available as a JSON API: see [Arclune-apps/api](https://github.com/Arclune-apps/api).

## Why prices can differ

- The price shown for an asset tracks its reference market. The price you get in a swap comes from the pool and can be
  higher or lower, especially when the stock market is closed or the pool is small.
- Chart history follows the Arcus oracle feed for each market, not trades of the token on Robinhood Chain, so it can
  differ slightly from the token price.
- When the underlying market is halted, the asset page says so.
- Data can be delayed or wrong. The only amount that counts is the one in your wallet confirmation, protected by your
  minimum received.

## Assets

Stock Tokens, ETFs, commodities and treasuries: `TSLA`, `NVDA`, `AAPL`, `MSFT`, `AMZN`, `GOOGL`, `META`, `AMD`, `COIN`,
`PLTR`, `NFLX`, `PYPL`, `SPY`, `QQQ`, `VTI`, `GLD`, `SLV`, `USO`, `SGOV`, `SHY`. A Stock Token is an ERC-20 token issued on
Robinhood Chain that tracks a stock or ETF. Whether it gives the rights of owning the share is set by its issuer.
