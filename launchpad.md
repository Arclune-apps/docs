# Launchpad

The Launchpad creates a token and opens its Uniswap v4 pool from your own wallet. Arclune has no contract in between: the
token is deployed by you, and its source is in [Arclune-apps/contracts](https://github.com/Arclune-apps/contracts).

## The token

| Property | Value |
| :--- | :--- |
| Supply | 1,000,000,000 with 18 decimals, all minted to the creator at deployment |
| Owner, minting, tax, blacklist, pause | None |
| Pool | Uniswap v4, fee 1%, tick spacing 200, no hooks |
| Pair | The asset you choose. Your token trades against it from the first block |
| Metadata | A short description (up to 200 characters in the form) and an image, stored in the token as JSON |

The image is either an `https://` link or a small image stored in the contract itself (PNG, JPEG, WebP or GIF, up to 8000
characters). The form crops an uploaded image to a square and shrinks it to fit.

## How a launch works

| Step | What happens |
| :--- | :--- |
| 1. Deploy | The token is minted to you. In its constructor it initializes its own pool at your starting price, so nobody can initialize it first at another price. It also gives Permit2 an allowance, so opening the pool needs no separate approve transaction |
| 2. Open pool | Through the PositionManager, one-sided liquidity (your token only) is added. You deposit none of the pair asset. Buyers push the price up from your starting market cap |
| 3. Live | The token is listed in Explore. It can take up to a minute to appear |

You choose the pair, the starting market cap, the share of the supply that goes to the pool, and whether to lock the
liquidity.

| Liquidity | What it means |
| :--- | :--- |
| Lock forever | The pool position is minted to a dead address. Nobody, including you, can pull the liquidity. Trading fees stay in the pool |
| Keep | The position NFT goes to your wallet |

## Explore

Explore lists tokens that emit the `ArcluneLaunch` event **and** whose runtime bytecode is the Arclune token. Any contract can
copy the event, so the code is checked too: see [Arclune-apps/verify](https://github.com/Arclune-apps/verify) to run the
same check yourself. Tokens launched with an earlier build of the contract stay listed.

## Check a token yourself

```bash
npx tsx src/cli.ts <token address>     # in Arclune-apps/verify
```
