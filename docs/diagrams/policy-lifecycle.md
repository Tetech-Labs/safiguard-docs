# Policy Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> Active: Purchase Policy
    Active --> Triggered: Weather trigger detected
    Active --> Cancelled: Holder cancels
    Active --> Expired: Coverage period ends
    Triggered --> PaidOut: Payout processed

    Active: Policy is live
    Active: Coverage monitoring active
    Active: Premium held in risk pool

    Triggered: Trigger condition met
    Triggered: Severity calculated
    Triggered: Payout amount determined

    PaidOut: Funds transferred to holder
    PaidOut: Graduated payout applied

    Cancelled: Pro-rata refund issued
    Cancelled: Remaining premium returned

    Expired: No trigger event occurred
    Expired: Premium retained by pool

    PaidOut --> [*]
    Cancelled --> [*]
    Expired --> [*]
```
