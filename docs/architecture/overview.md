# System Architecture Overview

## Introduction and Platform Mission

SafiGuard is a parametric micro-insurance platform built on Stellar/Soroban that provides automated crop and weather insurance for smallholder farmers across Africa and Latin America. The platform's mission is to offer transparent, fast, and reliable financial protection against climate risks, removing the delays and overhead of traditional claim adjustment through automated on-chain execution.

## High-Level System Architecture Diagram

```mermaid
graph TD
    subgraph Frontend Application
        UI[React Web Dashboard]
        FW[Freighter Wallet Integration]
    end

    subgraph Off-Chain Services Layer
        API[Backend API Server]
        OA[Oracle Aggregator]
        CRON[Cron Workers]
    end

    subgraph External Data Sources
        OM[Open-Meteo API]
        CH[CHIRPS Satellite Data]
        NP[NASA POWER]
    end

    subgraph Smart Contract Layer
        WP[Weather Policy Contract]
        RP[Risk Pool Contract]
        PE[Payout Engine Contract]
        OC[Oracle Consumer Contract]
        GOV[Governance Contract]
    end

    UI --> FW
    FW --> WP
    FW --> RP
    FW --> GOV
    UI --> API

    CRON --> OM
    CRON --> CH
    CRON --> NP
    CRON --> OA

    OA --> API
    OA --> OC

    OC --> PE
    PE --> RP
    WP --> PE
```

## Component Responsibility Table

| Component | Responsibility / Role |
|-----------|-----------------------|
| **Weather Policy Contract** | Manages user policies, premium payments, and coverage logic. |
| **Risk Pool Contract** | Holds aggregated liquidity for underwriting and dispatches funds upon valid claims. |
| **Payout Engine Contract** | Calculates payout amounts based on severity logic and executes transfers from the risk pool. |
| **Oracle Consumer Contract** | Receives, verifies, and stores verified weather data from off-chain oracle aggregators. |
| **Governance Contract** | Facilitates decentralized decision-making for protocol parameters and upgrades. |
| **Backend API** | Serves off-chain metadata, historical weather records, and user preferences. |
| **Oracle Aggregator** | Pulls from external APIs, computes consensus (e.g., median), and submits to Soroban contracts. |
| **Cron Workers** | Automates scheduled tasks, such as periodic weather data fetching and aggregation. |
| **React Dashboard** | Provides the user interface for purchasing policies, viewing status, and managing accounts. |

## Smart Contract Layer Overview

The on-chain core is built using Rust and the [Soroban SDK](https://soroban.stellar.org/docs). Each contract maintains a single responsibility to enable modularity and simplified upgrades. 
- **Weather Policy**: Handles the lifecycle of a policy.
- **Risk Pool**: Secures stablecoin deposits (e.g., USDC) and manages capital efficiency.
- **Payout Engine**: Interacts with both the Policy and Oracle contracts to trigger [automated payments](./contracts.md).
- **Oracle Consumer**: Validates operator signatures and enforces data recency.
- **Governance**: Allows token holders to propose and vote on parameter changes.

For deeper details on contract architecture, see [contracts.md](./contracts.md).

## Off-Chain Services Layer

The off-chain backend architecture supports the on-chain operations by bridging external real-world data and user interfaces.
- **Backend API**: A Node.js/Express service that processes complex queries not suited for on-chain execution.
- **Oracle Aggregator**: A dedicated service that normalizes weather API responses.
- **Cron Workers**: Periodic jobs ensuring constant data flow. 

For more information, see [oracle.md](./oracle.md).

## Frontend Application Layer

A React-based dashboard targeting mobile-first users. It integrates with the Freighter wallet for Soroban contract invocations, displaying policy statuses, localized weather alerts, and claim histories seamlessly.

## Data Flow Diagram

```mermaid
graph TD
    A[Weather Event Occurs] --> B[External APIs: Open-Meteo, etc.]
    B --> C[Off-Chain Cron Workers Fetch Data]
    C --> D[Oracle Aggregator Computes Consensus]
    D --> E[Submit TX to Oracle Consumer Contract]
    E --> F[Payout Engine Evaluates Policy Triggers]
    F -->|Threshold Met| G[Automated Payout Executed from Risk Pool]
    F -->|Threshold Not Met| H[No Action Taken]
```

## Contract Interaction Sequence Diagram

```mermaid
sequenceDiagram
    participant OA as Oracle Aggregator
    participant OC as Oracle Consumer
    participant PE as Payout Engine
    participant WP as Weather Policy
    participant RP as Risk Pool
    participant User as Policyholder

    User->>WP: Purchase Policy (Premium)
    WP->>RP: Route Premium to Pool
    
    loop Every 6 Hours
        OA->>OC: Submit Weather Data
        OC-->>OA: Ack Submission
    end

    OC->>PE: Trigger Evaluation Check
    PE->>WP: Fetch Active Policies & Thresholds
    WP-->>PE: Return Policy Details
    
    alt Weather Data >= Threshold
        PE->>RP: Request Payout
        RP->>User: Transfer Funds (USDC)
    else Weather Data < Threshold
        PE->>PE: End Evaluation (No Payout)
    end
```

## Technology Stack Summary

- **Smart Contracts**: Rust, Soroban SDK (v20.0.0+)
- **Frontend**: React 18, TypeScript, Vite, Freighter Wallet API
- **Backend**: Node.js (v18 LTS), Express, TypeScript
- **Database**: PostgreSQL (relational state), Redis (caching)
- **External Dependencies**: Open-Meteo API, CHIRPS, NASA POWER

## Network and Deployment Topology

- **Stellar Testnet**: Used for active development, integration testing, and QA. The entire contract suite and oracle aggregator point to Testnet RPC nodes.
- **Stellar Mainnet**: The production environment where live value is transacted and official stablecoins (e.g., USDC) are utilized.
