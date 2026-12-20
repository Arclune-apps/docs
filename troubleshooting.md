# Troubleshooting

| Problem | What to check |
| :--- | :--- |
| My balance shows zero | Check that your wallet is on the same network as Arclune and that you connected the right address. Balances can take a few seconds to load after connecting. If you use a custom RPC in your wallet, make sure it is for the same network |
| The swap reverted | The price most likely moved past your slippage tolerance, or the deadline passed. Your tokens were not swapped. Get a fresh quote and try again, or raise slippage slightly for small pools |
| The wallet asks for a signature and then a transaction | That is the Permit2 flow for ERC-20 tokens. The signature costs nothing; the transaction performs the swap |
| A pair says No pool for this pair | No listed pool and no route through ETH connects the two tokens |
| Numbers show a dash | A data source did not respond. The app shows a dash instead of an outdated or invented value. Refresh after a moment |
