# System Architecture Overview

SafiGuard is a parametric micro-insurance platform built on Stellar/Soroban that provides automated crop and weather insurance for underserved agricultural communities.

## High-Level Architecture

```mermaid
graph TB
    subgraph Frontend
        UI[React Web App]
        FW[Freighter Wallet]
    end

    subgraph Backend
        API[Express API Server]
        CRON[Cron Job Scheduler]
        SMS[SMS Notification Service]
    end

    subgraph "Data Sources"
        OM[Open-Meteo API]
        CH[CHIRPS Satellite Data]
        NP[NASA POWER]
    end

    subgraph "Stellar Network"
        WP[Weather Policy Contract]
        RP[Risk Pool Contract]
        PE[Payout Engine Contract]
        OC[Oracle Consumer Contract]
        GOV[Governance Contract]
    end

    subgraph Storage
        PG[PostgreSQL]
        RD[Redis Cache]
    end

    UI --> FW
    FW --> WP
    FW --> RP
    FW --> GOV
    UI --> API

    CRON --> OM
    CRON --> CH
    CRON --> NP
    CRON --> OC

    API --> PG
    API --> RD
    API --> WP

    OC --> PE
    PE --> RP
    WP --> PE

    SMS --> API
```

## Component Overview

| Component | Repository | Technology | Purpose |
|-----------|-----------|------------|---------|
| Smart Contracts | safiguard-contracts | Rust, Soroban SDK | On-chain policy logic, risk pools, payouts |
| Frontend | safiguard-frontend | React, TypeScript, Vite | User interface for policy management |
| Backend | safiguard-backend | Node.js, Express, TypeScript | Oracle feeds, API, notifications |
| SDK | safiguard-sdk | TypeScript, Python | Developer tools and CLI |
| Documentation | safiguard-docs | Markdown, Mermaid | Project documentation |

## Data Flow

1. **Policy Purchase**: User connects Freighter wallet, selects coverage type and region, pays premium
2. **Oracle Feed**: Backend cron jobs fetch weather data every 6 hours from 3 sources
3. **Data Aggregation**: Median values calculated from multiple oracle operators (2-of-3 consensus)
4. **Trigger Evaluation**: Oracle data compared against policy trigger thresholds
5. **Payout Processing**: Graduated payouts automatically processed through the payout engine
6. **Notification**: SMS notifications sent to policyholders via Africa's Talking

## Key Design Decisions

- **Parametric over Indemnity**: Removes claim adjustment delays; payouts are automatic
- **Multi-Source Oracles**: Reduces single-point-of-failure risk with 3 data sources
- **Graduated Payouts**: Fairer distribution based on severity rather than all-or-nothing
- **On-Chain Governance**: Protocol parameters can be updated through decentralized voting
- **Modular Contracts**: Each contract has a single responsibility for easier upgrades
