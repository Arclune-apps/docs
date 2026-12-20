# Lend, Borrow and Vaults

## Lend and Borrow

Lend and Borrow uses Morpho Blue (`0x9D53d5E3bd5E8d4Cbfa6DB1ca238AEA02E651010` on Robinhood Chain mainnet, from the Morpho
documentation). Each Morpho market pairs one loan token with one collateral token and has fixed parameters: an oracle, an
interest rate model and a liquidation loan-to-value (LLTV). Arclune reads these parameters from the contract.

| Action | What it does |
| :--- | :--- |
| Supply and withdraw | Supply the loan token to earn interest paid by borrowers, and take it back |
| Add and remove collateral | Back a loan, or release the collateral |
| Borrow and repay | Borrow the loan token against your collateral, and repay it |

Token approvals are for the exact amount you enter. If your wallet supports batched calls (EIP-5792), the approval and the
action are confirmed together; otherwise you confirm twice.

### Health and liquidation

Your loan-to-value is the value of what you borrowed divided by the value of your collateral. If it reaches the market
LLTV, anyone can repay part of your loan and take the matching collateral plus a liquidation incentive. To leave room for
price moves, Arclune does not let you borrow above 75% of the liquidation level. Interest accrues continuously, so your
loan-to-value rises over time even if prices do not move.

## Vaults

Vaults lists Morpho vaults that Morpho publishes and that hold at least $10k. A vault accepts one token and lends it
across several Morpho markets chosen by an independent curator, who sets allocation and exposure limits.

You can deposit into and withdraw from a vault. You receive vault shares that grow in value as interest accrues. The APY
shown is the current rate reported by Morpho and changes over time. Withdrawals use the free liquidity in the vault's
markets.

## Perps

The Trade page shows Arcus markets: order book, recent trades, charts and your account. Arcus runs its own matching engine
and margin system; Arclune is only a client for it.

**Trading key.** To place orders, you authorize a trading key with one wallet signature. The key is generated in your
browser, kept in session storage for that tab, expires within 7 days and is never sent to Arclune. It can only place and
cancel orders; it cannot withdraw funds. Closing the tab removes it.

**Orders.** You can place and cancel limit orders. Before sending, Arclune checks the order against the market rules (tick
size, size step, minimum size and maximum distance from the current price) so that obvious mistakes are caught early.
After sending, the final status of the order is confirmed with Arcus, and the History tab shows filled, cancelled and
rejected orders with the reason when Arcus gives one.

**Deposits.** Arclune cannot deposit to or withdraw from Arcus for you; use Arcus for that.
