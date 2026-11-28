# web3_alchemy

JavaScript and Solidity coursework from Alchemy's Road to Web3. The repository currently contains one project: the week 2 Buy Me a Coffee Hardhat package at `2-BuyMeACoffee/BuyMeACoffee-contracts`.

The contract accepts an ETH tip together with a name and a message, stores that tip as a memo, and can send its ETH balance to the address that deployed it.

## Buy Me a Coffee contracts

Path: `2-BuyMeACoffee/BuyMeACoffee-contracts` (npm package name `buymeacoffee-contracts`). That directory is the only project folder.

### Stack

- Hardhat `^2.11.2`. `hardhat.config.js` loads `@nomiclabs/hardhat-ethers` and `@nomiclabs/hardhat-waffle`.
- Solidity compiler `0.8.4`. The contract pragma is `^0.8.0`.
- ethers `^5.7.1`.
- dotenv `^16.0.3`.
- One configured network, `goerli`.

`@nomicfoundation/hardhat-toolbox`, chai, and ethereum-waffle are listed in `devDependencies`. `hardhat.config.js` does not load the toolbox.

### Contract

`contracts/BuyMeACoffee.sol` carries the header `SPDX-License-Identifier: Unlicense`.

- `buyCoffee(string _name, string _message)` is payable. It reverts with `can't buy coffee for free!` when `msg.value` is 0. Otherwise it stores a `Memo` (`from`, `timestamp`, `name`, `message`) and emits `NewMemo`.
- `getMemos()` returns every stored memo.
- `withdrawTips()` sends the contract's full ETH balance to the deployer address saved in the constructor. Any account can call it; the ETH is still sent to that deployer address.

### Scripts

- `scripts/deploy.js` deploys `BuyMeACoffee` and prints the address. With no `--network` flag, Hardhat uses its built-in network. `--network goerli` uses the `goerli` entry in `hardhat.config.js`.
- `scripts/buy-coffee.js` deploys a fresh contract on Hardhat's built-in network, sends three tips of 1 ETH from local signers (Carolina, Vitto, and Kay), calls `withdrawTips` from the deployer, and prints balances and memos.
- `scripts/withdraw.js` loads the ABI from `artifacts/contracts/BuyMeACoffee.sol/BuyMeACoffee.json`, connects to Goerli through `AlchemyProvider` with `GOERLI_API_KEY`, and signs with `PRIVATE_KEY`. When the contract balance is not `0.0`, it calls `withdrawTips`. The address it calls is hardcoded; see below. Compile before running this script so the artifact exists.

### Goerli address in the repo

The comment in `contracts/BuyMeACoffee.sol` and `contractAddress` in `scripts/withdraw.js` both use this Goerli address:

`0x7407FABCF3eA8a0d24a6187Ae569d3e505a9ca3a`

The contract comment calls it an example and says to replace it with your own deployment. `scripts/withdraw.js` keeps calling the address above until you change `contractAddress`.

## Prerequisites

- Node.js and npm. Hardhat `2.11.2` declares Node.js `^14.0.0 || ^16.0.0 || ^18.0.0`. On another version, Hardhat prints that the Node.js version is not supported and may still run.
- A `.env` file in the contracts directory before any Hardhat command. Hardhat validates the `goerli` network at startup, so `GOERLI_URL` and `PRIVATE_KEY` have to be strings even for `compile` and for the local buy-coffee script.

## Install

From the repository root:

```bash
cd 2-BuyMeACoffee/BuyMeACoffee-contracts
npm install
```

The directory has a `package-lock.json` (lockfileVersion 2). `node_modules` is gitignored.

## Configuration

Create `2-BuyMeACoffee/BuyMeACoffee-contracts/.env`. The repo has no `.env` example. `.env` is listed in that directory's `.gitignore`. `hardhat.config.js` loads it with dotenv.

| Variable | Where it is used |
| --- | --- |
| `GOERLI_URL` | `networks.goerli.url` |
| `PRIVATE_KEY` | `networks.goerli.accounts`, and the wallet in `scripts/withdraw.js` |
| `GOERLI_API_KEY` | `scripts/withdraw.js`, passed to `AlchemyProvider` for the network name `goerli` |

If `GOERLI_URL` or `PRIVATE_KEY` is unset, Hardhat exits with `HH8` before the command runs (`url` expected a string, and account `#0` expected a string). `GOERLI_API_KEY` is read only by `scripts/withdraw.js`.

`PRIVATE_KEY` is a wallet private key. Leave `.env` untracked.

For `npx hardhat run scripts/deploy.js --network goerli`, `GOERLI_URL` is the RPC URL and `PRIVATE_KEY` is the account that signs. That account needs Goerli ETH for gas. The local buy-coffee script runs on Hardhat's built-in network. Hardhat still requires `GOERLI_URL` and `PRIVATE_KEY` on that command because it validates them at startup.

## Compile, test, deploy, and run

Run these from `2-BuyMeACoffee/BuyMeACoffee-contracts` after the `.env` file is in place.

`package.json` defines one script:

```bash
npm test
```

It prints `Error: no test specified` and exits 1. The package has no test directory. Compile and the three scripts below are Hardhat commands.

Compile (writes gitignored `artifacts/` and `cache/`):

```bash
npx hardhat compile
```

Local tip flow on Hardhat's built-in network:

```bash
npx hardhat run scripts/buy-coffee.js
```

Deploy on Hardhat's built-in network and print the address:

```bash
npx hardhat run scripts/deploy.js
```

Deploy with the `goerli` network from `hardhat.config.js`:

```bash
npx hardhat run scripts/deploy.js --network goerli
```

Withdraw from the address hardcoded in `scripts/withdraw.js` (compile first):

```bash
npx hardhat run scripts/withdraw.js
```

The comment in `scripts/withdraw.js` says the signer must be the original deployer. `withdrawTips` sends the balance to the deployer address stored in the contract, whichever account calls it.
