# Contract Interaction Diagram

```mermaid
graph LR
    subgraph "Policy Lifecycle"
        WP[Weather Policy]
    end

    subgraph "Financial"
        RP[Risk Pool]
        PE[Payout Engine]
    end

    subgraph "Data"
        OC[Oracle Consumer]
    end

    subgraph "Admin"
        GOV[Governance]
    end

    WP -->|premium payment| RP
    WP -->|trigger payout| PE
    PE -->|release funds| RP
    OC -->|weather data| WP
    GOV -->|update params| WP
    GOV -->|update params| RP
    GOV -->|manage operators| OC
```
