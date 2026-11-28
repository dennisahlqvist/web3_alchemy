# BuyMeACoffee contracts

Hardhat package for the `BuyMeACoffee` tipping contract. The repository overview, environment variables, and what each script does are in the root [README](../../README.md).

Hardhat `2.11.2` declares Node.js `^14.0.0 || ^16.0.0 || ^18.0.0`. From this directory:

```bash
npm install
```

Create a `.env` here before any Hardhat command. The repo has no `.env` example. `.env` is gitignored. `hardhat.config.js` reads `GOERLI_URL` and `PRIVATE_KEY`; if either is unset, Hardhat exits with `HH8` on every command, including compile. `scripts/withdraw.js` also reads `GOERLI_API_KEY`.

```bash
npx hardhat compile
npx hardhat run scripts/buy-coffee.js
npx hardhat run scripts/deploy.js
npx hardhat run scripts/deploy.js --network goerli
npx hardhat run scripts/withdraw.js
```

`npm test` prints `Error: no test specified` and exits 1. There is no test directory.

`scripts/withdraw.js` needs the compiled artifact `artifacts/contracts/BuyMeACoffee.sol/BuyMeACoffee.json`. It calls Goerli address `0x7407FABCF3eA8a0d24a6187Ae569d3e505a9ca3a`, the example address named in `contracts/BuyMeACoffee.sol`. Change `contractAddress` in the script to use a contract you deployed.
