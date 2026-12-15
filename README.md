# WalletConnect HTML

One HTML page that connects a browser wallet with [Web3Modal](https://github.com/WalletConnect/web3modal) and then hands the visitor on to a game page, provided they are on BNB Smart Chain testnet.

It is a starting point for a Web3 front end, not a library.

## What it does

1. Loads three scripts from CDNs: Web3Modal, ethers v5.2 and the WalletConnect web3 provider v1.8.
2. Opens Web3Modal when **Connect Wallet** is clicked, with WalletConnect configured for two chains:
   - `97`, BNB Smart Chain testnet (`https://data-seed-prebsc-1-s1.binance.org:8545`)
   - `56`, BNB Smart Chain mainnet (`https://bsc-dataseed.binance.org/`)
3. Reads the connected address and `chainId` with ethers and writes both to the browser console.
4. If the `chainId` is not `97`, it shows an alert asking for BNB Smart Chain testnet and stops.
5. Otherwise it redirects to `game.html`.

## Use it

Serve the file over HTTP rather than opening it from disk, because wallet extensions and WalletConnect behave badly on `file://`:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/Walletconnect.html> and click **Connect Wallet**.

## Before you deploy it

- `game.html` is not in this repository. Add the page you want to send people to, or change the redirect target.
- The page only checks the chain id. It does not ask for a signature, does not talk to a contract and stores nothing.
- The WalletConnect RPC URLs and the allowed chains are hardcoded in the page; edit them there if you target another network.
