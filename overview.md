# Overview

Arclune is an interface for tokenized real-world assets on Robinhood Chain. It shows live market data, finds onchain
liquidity and helps you send transactions from your own wallet. These docs describe only what the app does today.

Arclune is non-custodial. It never holds your funds or your keys. Every transaction is built in your browser, shown to you
in your wallet, and executed by smart contracts on the network only after you sign it.

Arclune has no smart contracts of its own, except the token that each Launchpad creator deploys from their own wallet
(see [launchpad.md](launchpad.md)). Everything else is a front end over existing, public infrastructure:

| Part | Built on |
| :--- | :--- |
| Swaps and liquidity pools | Uniswap v4, with Permit2 for token allowances |
| Lending, borrowing and vaults | Morpho |
| Perps | Arcus order books |
| Assets | Robinhood Stock Tokens, with USDG (Paxos Global Dollar) and native ETH as the main quote assets |

Because Arclune is an interface, you can always reach your assets and positions through other interfaces or directly
through the contracts.

## Getting started

1. **Install a wallet.** Any EVM wallet that supports custom networks works, such as a browser extension wallet.
2. **Add ETH for gas.** On mainnet, bridge ETH to Robinhood Chain using the official bridge described in the Robinhood
   Chain docs.
3. **Connect.** Click Connect in the top bar and choose your wallet. If your wallet is on another network, Arclune asks it
   to switch to Robinhood Chain.
4. **Explore.** Markets lists every supported asset with live prices. Asset pages show a chart, statistics, the official
   contract and a Buy and Sell panel.
5. **Trade.** Use Swap, or the panel on an asset page. Start with a small amount to get familiar with the flow.

Only ETH is needed to begin: you can swap ETH directly for USDG or for Stock Tokens.

## Networks

Arclune connects to one network at a time. The network name is shown in the app, and every transaction is sent to that
network only.

| Network | Chain ID | Use |
| :--- | ---: | :--- |
| Robinhood Chain | `4663` | Real assets. Stock Tokens, USDG, Morpho and Arcus mainnet |
| Robinhood Chain development network | `46630` | Testing with free tokens that have no value |

If your wallet changes network while connected, Arclune shows a prompt and disables actions until you switch back.
Robinhood Chain uses ETH as its gas token.

Browser wallets are discovered through EIP-6963. With one wallet installed, Connect connects directly; the picker appears
only for several wallets. WalletConnect is offered only through "Use a phone wallet instead".
