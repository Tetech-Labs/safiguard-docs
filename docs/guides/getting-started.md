# Getting Started

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Rust | stable | Smart contract development |
| Soroban CLI | latest | Contract deployment and interaction |
| Node.js | 18+ | Frontend and backend development |
| PostgreSQL | 14+ | Backend data storage |
| Redis | 7+ | Caching layer |
| Docker | 24+ | Containerized development |
| Git | 2.40+ | Version control |

## Repository Setup

Clone all SafiGuard repositories:

```bash
mkdir safiguard && cd safiguard

git clone https://github.com/Tetech-Labs/safiguard-contracts.git
git clone https://github.com/Tetech-Labs/safiguard-frontend.git
git clone https://github.com/Tetech-Labs/safiguard-backend.git
git clone https://github.com/Tetech-Labs/safiguard-sdk.git
git clone https://github.com/Tetech-Labs/safiguard-docs.git
```

## Smart Contracts Setup

```bash
cd safiguard-contracts

# Install Rust and WASM target
rustup target add wasm32-unknown-unknown
cargo install --locked soroban-cli

# Build contracts
cargo build --release --target wasm32-unknown-unknown

# Run tests
cargo test --workspace
```

## Frontend Setup

```bash
cd safiguard-frontend

# Install dependencies
npm install

# Set environment variables
cp .env.example .env.local

# Start development server
npm run dev
```

Install the [Freighter wallet](https://www.freighter.app/) browser extension and connect to Stellar testnet.

## Backend Setup

```bash
cd safiguard-backend

# Install dependencies
npm install

# Set environment variables
cp .env.example .env

# Start with Docker (recommended)
docker-compose up -d

# Or start locally
npm run dev
```

## SDK Setup

```bash
cd safiguard-sdk

# Install dependencies
npm install

# Build all packages
npm run build
```

## Quick Start Tutorial

1. Deploy contracts to testnet using `scripts/deploy.sh testnet`
2. Update frontend `.env.local` with deployed contract addresses
3. Start the frontend and connect your Freighter wallet
4. Purchase your first insurance policy
5. Check the oracle status page to see weather data feeds

## Next Steps

- [Buying Insurance](buying-insurance.md) - Purchase your first policy
- [Risk Pool Guide](risk-pool-guide.md) - Provide liquidity
- [Deployment Guide](deployment.md) - Deploy to production
