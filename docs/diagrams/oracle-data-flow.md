# Oracle Data Flow Diagram

```mermaid
sequenceDiagram
    participant Scheduler as Cron Scheduler
    participant OM as Open-Meteo API
    participant CH as CHIRPS
    participant NP as NASA POWER
    participant AGG as Data Aggregator
    participant CACHE as Redis Cache
    participant VAL as Data Validator
    participant OC as Oracle Contract
    participant WP as Weather Policy
    participant PE as Payout Engine

    Note over Scheduler: Every 6 hours

    par Fetch from all sources
        Scheduler->>OM: GET weather data
        Scheduler->>CH: GET rainfall data
        Scheduler->>NP: GET agro data
    end

    OM-->>AGG: Temperature, rainfall, humidity
    CH-->>AGG: Satellite rainfall estimates
    NP-->>AGG: Solar radiation, temperature

    AGG->>AGG: Calculate median values
    AGG->>VAL: Validate aggregated data
    VAL->>VAL: Range check, deviation check
    VAL-->>AGG: Validated data

    AGG->>CACHE: Cache results (TTL: 6h)
    AGG->>OC: Submit on-chain (signed tx)

    OC->>OC: Check operator registration
    OC->>OC: Check staleness window
    OC->>OC: Aggregate with other operators

    alt Consensus reached (2/3 operators)
        OC->>WP: Evaluate trigger conditions
        alt Trigger condition met
            WP->>PE: Process graduated payout
            PE->>PE: Calculate severity multiplier
        end
    end
```
