# Payout Flow Diagram

```mermaid
flowchart TD
    A[Oracle Data Submitted] --> B{Consensus Reached?}
    B -->|No| C[Wait for more operators]
    B -->|Yes| D[Evaluate Trigger Conditions]

    D --> E{Trigger Condition Met?}
    E -->|No| F[No action needed]
    E -->|Yes| G[Calculate Severity]

    G --> H{Severity Level}
    H -->|0-25%| I[Low: 25% Payout]
    H -->|25-50%| J[Medium: 50% Payout]
    H -->|50-75%| K[High: 75% Payout]
    H -->|75-100%| L[Critical: 100% Payout]

    I --> M[Process Payout]
    J --> M
    K --> M
    L --> M

    M --> N[Release from Risk Pool]
    N --> O[Transfer to Policyholder]
    O --> P[Send SMS Notification]
    P --> Q[Update Policy Status]
```
