# Foundry FundMe

A crowdfunding smart contract built on Ethereum, developed as part of my learning journey through the [Cyfrin Foundry Fundamentals Course](https://updraft.cyfrin.io/courses/foundry/foundry-fund-me).

This is my first Foundry project. It covers the full development cycle — writing contracts, deploying them with scripts, testing them thoroughly, and interacting with them on-chain — all within the Foundry toolchain.

---

## Overview

The `FundMe` contract allows users to fund the contract with ETH, enforcing a minimum USD value using a Chainlink price feed. The owner can withdraw all collected funds.

Key concepts practiced in this project:

- Writing and structuring Solidity contracts
- Chainlink price feeds via `AggregatorV3Interface`
- Deployment scripts using `forge script`
- Network-aware configuration with `HelperConfig`
- Unit and integration testing with `forge test`
- Interacting with deployed contracts using `cast` and `Interactions.s.sol`
- Local blockchain simulation with `anvil`
- Workflow automation with `make`

---

## Project Structure

```
foundry-fund-me/
├── src/
│   ├── FundMe.sol                       # Main contract
│   └── PriceConverter.sol               # Library for ETH/USD conversion
├── script/
│   ├── DeployFundMe.s.sol               # Deployment script
│   ├── HelperConfig.s.sol               # Network configuration (Sepolia / Anvil)
│   └── Interactions.s.sol               # Fund and withdraw interaction scripts
├── test/
│   ├── unit/
│   │   └── FundMeTest.t.sol             # Unit tests
│   └── integration/
│       └── FundMeTestIntegration.t.sol  # Integration tests
├── foundry.toml                         # Foundry configuration
└── makefile                             # Convenience commands
```

---

## Requirements

- [Foundry](https://book.getfoundry.sh/getting-started/installation) — includes `forge`, `cast`, `anvil`, and `chisel`
- [Git](https://git-scm.com/)

---

## Getting Started

### 1. Clone and install dependencies

```bash
git clone <your-repo-url>
cd foundry-fund-me
make install
```

### 2. Set up environment variables

Create a `.env` file in the project root:

```env
SEPOLIA_RPC_URL=<your_sepolia_rpc_url>
ETHERSCAN_API_KEY=<your_etherscan_api_key>
ACCOUNT=<your_cast_keystore_account_name>
```

> Use `cast wallet import` to store your private key securely in a keystore instead of exposing it in `.env`.

---

## Usage

### Build

```bash
make build
# or
forge build
```

### Run Tests

```bash
make test
# or
forge test
```

### Run a Local Node

```bash
make anvil
```

### Deploy

Deploy to a local Anvil node:

```bash
make deploy
```

Deploy to Sepolia testnet:

```bash
make deploy-sepolia ARGS="--network sepolia"
```

### Fund and Withdraw

```bash
make fund
make withdraw
```

---

## Key Concepts

| Tool / Concept | Purpose |
|---|---|
| `forge` | Compile, test, and deploy contracts |
| `cast` | Interact with contracts from the command line |
| `anvil` | Spin up a local Ethereum node for development |
| `chisel` | Interactive Solidity REPL for quick experimentation |
| `HelperConfig` | Automatically selects the correct price feed per network |
| `MockV3Aggregator` | Simulates a Chainlink price feed on local networks |
| `makefile` | Shorthand commands for common development tasks |

---

## Networks

| Network | Price Feed |
|---|---|
| Sepolia | `0x694AA1769357215DE4FAC081bf1f309aDC325306` |
| Anvil (local) | `MockV3Aggregator` (deployed automatically) |

---

## Acknowledgements

Built while following the [Cyfrin Updraft — Foundry Fundamentals](https://updraft.cyfrin.io/courses/foundry/foundry-fund-me) course. The course introduced the complete Foundry workflow in a structured and hands-on way. It was challenging, and that made it worth it.

The combination of Anvil, Forge, Cast, Chisel, and Makefiles as a unified development environment was a significant step forward, and this project reflects that progression.
