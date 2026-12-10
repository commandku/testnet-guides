# Deploy a Token on QMS Testnet, Step by Step

This guide shows how ANIME was deployed on QMS Testnet 2. Testnet only, tokens have no monetary value.

## 1. Prepare your wallet

Add QMS Testnet to your wallet:

Network name: QMS Testnet
Chain ID: 19480
RPC: https://rpc.testnet.qms.finance
Symbol: QMS
Explorer: https://testnet.qmsscan.io

Get testnet QMS from https://faucet.testnet.qms.finance. Let the proof of work mining run until it reaches the 10 QMS maximum before claiming. Limit is 4 claims per 24 hours.

Never share your private key or seed phrase with anyone, on any site, ever.

## 2. Write the contract

Use a simple ERC20. The ANIME source is in the anime token repository, file Anime.sol. Change the name, symbol, and supply to your own.

## 3. Compile

Install the Solidity compiler:

```bash
npm init -y
npm install solc ethers
```

## 4. Deploy with a script

Create deploy.js. It compiles the contract, connects to QMS Testnet, and deploys with your supply.

```js
const { ethers } = require('ethers');
const solc = require('solc');
const fs = require('fs');

const RPC = 'https://rpc.testnet.qms.finance';

async function main() {
  const source = fs.readFileSync('Anime.sol', 'utf8');
  const input = {
    language: 'Solidity',
    sources: { 'Anime.sol': { content: source } },
    settings: { optimizer: { enabled: true, runs: 200 }, outputSelection: { '*': { '*': ['abi', 'evm.bytecode.object'] } } },
  };
  const out = JSON.parse(solc.compile(JSON.stringify(input)));
  const c = out.contracts['Anime.sol'].Anime;
  const provider = new ethers.JsonRpcProvider(RPC);
  const wallet = new ethers.Wallet(process.env.PRIVATE_KEY, provider);
  const factory = new ethers.ContractFactory(c.abi, '0x' + c.evm.bytecode.object, wallet);
  const contract = await factory.deploy(ethers.parseEther('1000000000'));
  await contract.waitForDeployment();
  console.log('Token deployed at', await contract.getAddress());
}

main().catch(e => { console.error(e.message); process.exit(1); });
```

Keep your private key in an environment variable on your own machine. Never commit it to GitHub, never paste it into chat.

Run it:

```bash
PRIVATE_KEY=your_key_here node deploy.js
```

## 5. Verify on the explorer

Open https://testnet.qmsscan.io and search your contract address. Check name, symbol, total supply, and your balance.

## 6. Create a pool on QWAP

Open https://testnet.qwap.xyz, connect your wallet, add liquidity with your token and QMS. Start small. The starting ratio sets your first price, so think about it before confirming.

ANIME example: pool started with 4,000,000 ANIME and 2 QMS, later topped up and adjusted to a friendlier rate.

## 7. Share it properly

Make a simple website with your contract, pool link, and a how to try it section. ANIME example: https://commandku.github.io/anime/

Respect community rules. Many Discord servers ban token promotion, so read the rules before posting anywhere.

## Checklist

Wallet on QMS Testnet, faucet claimed, contract written, compiled, deployed, verified on explorer, pool created small, website live, rules checked before sharing.
