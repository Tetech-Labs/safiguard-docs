# System Architecture Diagram

```mermaid
graph TB
    subgraph "User Layer"
        USER[Policyholder / Farmer]
        LP[Liquidity Provider]
        GOV_VOTER[Governance Voter]
    end

    subgraph "Frontend Layer"
        WEBAPP[React Web Application]
        WALLET[Freighter Wallet Extension]
    end

    subgraph "Backend Layer"
        API[Express API Server]
        CRON[Cron Job Scheduler]
        NOTIF[SMS Notification Service]
    end

    subgraph "Data Layer"
        PG[(PostgreSQL)]
        REDIS[(Redis Cache)]
    end

    subgraph "External APIs"
        OM[Open-Meteo]
        CHIRPS[CHIRPS Satellite]
        NASA[NASA POWER]
        AT[Africa's Talking SMS]
    end

    subgraph "Stellar Network"
        WP[Weather Policy Contract]
        RP[Risk Pool Contract]
        PE[Payout Engine Contract]
        OC[Oracle Consumer Contract]
        GOVERNANCE[Governance Contract]
    end

    USER --> WEBAPP
    LP --> WEBAPP
    GOV_VOTER --> WEBAPP
    WEBAPP --> WALLET
    WALLET --> WP
    WALLET --> RP
    WALLET --> GOVERNANCE

    WEBAPP --> API
    API --> PG
    API --> REDIS

    CRON --> OM
    CRON --> CHIRPS
    CRON --> NASA
    CRON --> OC

    NOTIF --> AT

    OC --> WP
    WP --> PE
    PE --> RP
```
