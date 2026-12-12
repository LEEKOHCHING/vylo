# Voly

A multiplayer pixel-art fantasy RPG with wallet authentication and token payment integrations on **BNB Smart Chain (BSC)**, with Solidity contract source targeting the EVM.

## Technology Stack

- **Blockchain**: BNB Smart Chain; additional EVM networks are not currently confirmed as supported.
- **Smart Contracts**: Solidity 0.8.30, compiled for the Paris EVM target.
- **Frontend**: Godot 4 / GDScript game client; HTML, CSS, and JavaScript website.
- **Backend**: Node.js, TypeScript, Express 5, WebSocket, and Microsoft SQL Server.
- **Development**: solc-js, ethers.js 6, Ganache, and Node.js test runner for contract compilation and local testing.

## Supported Networks

- **BNB Smart Chain Mainnet** (Chain ID: 56) — configured for wallet and token payment integrations.
- **BNB Smart Chain Testnet** (Chain ID: 97) — intended for payment contract deployment testing; no deployment is recorded in the repository.

Ethereum Mainnet and other EVM networks are not currently listed as supported. EVM-compatible contract source alone does not establish a deployed multi-chain integration.

## Contract Addresses

| Network | Payment Receiver Contract | TABBY Token Contract | USDT Token Contract |
| --- | --- | --- | --- |
| BNB Mainnet | `0x1E49BC88dba7A186d8Cc5EC0EdE8B9fbF0cd8799` | `0x319558c8ad708dc42f45ab70eada4750d6c942d7` | `0x55d398326f99059ff775485246999027b3197955` |
| BNB Testnet | Not deployed according to repository records | Not configured | Not configured |

The BNB Mainnet payment receiver address was supplied by the project owner and is recorded in the [repository deployment configuration](contracts/deployment.bsc.json); live deployment and on-chain state have not been verified. The backend allows the TABBY token address to be overridden through environment configuration.

The standalone `TabbyPaymentReceiver` contract source supports BNB, USDT, and TABBY payments. It is not yet integrated into game or website order settlement. Payments to this contract do not grant tickets, game access, or rewards. See the [contract documentation](contracts/README.md) for its deployment status and integration boundaries.

## Features

- **Shared-world adventure** — Explore pixel-art towns, forests, caves, and ruins with other players.
- **Character progression** — Level up, complete quests, collect equipment, and customize combat stats.
- **Real-time combat** — Fight monsters and bosses, use automatic combat, and participate in PvP.
- **Guilds and social play** — Chat, join guilds, and take part in shared boss encounters.
- **Player economy** — Trade equipment and items through player markets and boss loot auctions, with TABBY-related integrations.
- **BSC wallet integration** — Authenticate with a wallet and access configured token payment flows.
- **Payment contract source** — A standalone receiver with immutable treasury and token addresses, payment events, and reentrancy protection for token payments and withdrawals.
- **Bilingual interface** — Chinese and English with live language switching and saved preferences.

Gameplay and payment availability depend on the deployed build, server configuration, and account eligibility. Combat and progression are server-authoritative; they are not executed on-chain.

