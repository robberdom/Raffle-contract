# 🎲 Foundry FundMe / Raffle Smart Contract

## Overview

This project is a Solidity-based **decentralized raffle system** built with [Foundry](https://book.getfoundry.sh/).
It uses **Chainlink VRF v2.5** for provably fair randomness and **Chainlink Automation** to automate winner selection.

The raffle contract allows players to:

* Enter by paying an **entrance fee** (ETH).
* Wait until a set **time interval** passes.
* Have a **random winner** chosen automatically by Chainlink VRF.

This repo follows best practices for Web3 development:

* Local development with **Anvil**.
* Unit & integration tests with **Forge**.
* Deployment & configuration scripts.
* CI/CD ready with GitHub Actions.

---

## ✨ Features

* ✅ Trustless raffle mechanism.
* 🎰 Randomness powered by Chainlink VRF.
* ⏱️ Automation via Chainlink Keepers (Automation).
* 🔒 Configurable for **Sepolia** and **local Anvil** networks.
* 🧪 Comprehensive tests with Foundry.
* ⚡ Easy deployment scripts (`forge script`).

---

## 📂 Project Structure

```
├── src/
│   ├── Raffle.sol              # Main raffle contract
│
├── script/
│   ├── DeployRaffle.s.sol      # Deployment script
│   ├── HelperConfig.s.sol      # Network configuration
│   ├── FundSubscription.s.sol  # Script to fund VRF subscription
│   └── interactions.s.sol      # Post-deploy interactions
│
├── test/
│   ├── unit/                   # Unit tests
│   ├── integration/            # Integration tests
│   └── mocks/                  # Mock contracts (VRF, LinkToken)
│
├── broadcast/                  # Deployment artifacts
├── foundry.toml                 # Foundry config
└── Makefile                     # Useful commands
```

---

## ⚡ Quickstart

### 1. Install Foundry

```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

### 2. Clone the repo

```bash
git clone https://github.com/robberdom/.....
cd sample-raffle-contract
forge install
```

### 3. Setup environment

Create a `.env` file:

```bash
SEPOLIA_RPC_URL="https://eth-sepolia.g.alchemy.com/v2/YOUR_KEY"
ETHERSCAN_API_KEY="your_api_key"
```

### 4. Run tests

```bash
forge test
```

or fork Sepolia:

```bash
forge test --fork-url $SEPOLIA_RPC_URL
```

### 5. Deploy

Local (Anvil):

```bash
make deploy
```

Sepolia:

```bash
forge script script/DeployRaffle.s.sol:DeployRaffle \
  --rpc-url $SEPOLIA_RPC_URL \
  --account defaultKey \
  --broadcast --verify
```

---

## 🛠️ Tools & Tech

* [Solidity ^0.8.19](https://soliditylang.org/)
* [Foundry](https://book.getfoundry.sh/) (Forge + Cast + Anvil)
* [Chainlink VRF](https://docs.chain.link/vrf)
* [Chainlink Automation](https://docs.chain.link/chainlink-automation)
* [Sepolia Testnet](https://sepolia.dev/)

---

## 🤝 Contributing

Pull requests are welcome! For major changes, open an issue first to discuss what you’d like to improve.

---

## 📜 License

[MIT](LICENSE)

---

## 👨‍💻 Author

**robberdom**

* GitHub: [robberdom](https://github.com/robberdom)
* Email: [robberdom@gmail.com](mailto:robberdom@gmail.com)


