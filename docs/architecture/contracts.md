# Smart Contract Architecture

## Contract Overview

SafiGuard uses five modular Soroban smart contracts deployed on the Stellar network.

```mermaid
graph LR
    WP[Weather Policy] -->|trigger payout| PE[Payout Engine]
    PE -->|release funds| RP[Risk Pool]
    WP -->|send premium| RP
    OC[Oracle Consumer] -->|provide data| WP
    GOV[Governance] -->|update params| WP
    GOV -->|update params| RP
    GOV -->|manage operators| OC
```

## Contracts

### Weather Policy Contract

The core contract managing insurance policies.

**Storage Layout:**
- `Admin` - Contract administrator address
- `PolicyCount` - Auto-incrementing policy ID counter
- `Policy(u64)` - Individual policy data by ID
- `PremiumParams` - Global premium calculation parameters
- `OracleContract` / `RiskPoolContract` / `PayoutEngineContract` - Linked contract addresses

**Key Functions:**
| Function | Description |
|----------|-------------|
| `initialize` | Set admin and linked contract addresses |
| `purchase_policy` | Create a new insurance policy |
| `calculate_premium` | Compute premium for given parameters |
| `trigger_payout` | Initiate payout for a triggered policy |
| `cancel_policy` | Cancel policy with pro-rata refund |
| `expire_policies` | Batch expire policies past coverage period |

### Risk Pool Contract

Manages the liquidity pool that underwrites policies.

**Key Functions:**
| Function | Description |
|----------|-------------|
| `deposit` | Add liquidity and receive pool shares |
| `withdraw` | Burn shares and withdraw liquidity |
| `receive_premium` | Accept premium from policy purchase |
| `release_payout` | Release funds for a triggered payout |
| `calculate_apy` | Compute current annual yield |
| `get_pool_stats` | Return pool statistics |

**Capital Adequacy:** Minimum 1.5x ratio of pool deposits to outstanding coverage.

### Payout Engine Contract

Processes graduated payouts based on weather severity.

**Graduated Schedule:**
| Severity | Range | Payout |
|----------|-------|--------|
| Low | 0-25% | 25% of coverage |
| Medium | 25-50% | 50% of coverage |
| High | 50-75% | 75% of coverage |
| Critical | 75-100% | 100% of coverage |

### Oracle Consumer Contract

Receives and aggregates weather data from multiple operators.

**Consensus Mechanism:**
- Minimum 2-of-3 operators must submit data
- Median calculation used for aggregation
- Staleness window (configurable, default 1 hour)
- Operators registered and managed by admin/governance

### Governance Contract

On-chain governance for protocol parameter changes.

**Proposal Types:**
- Parameter changes (premium rates, thresholds)
- Contract upgrades
- Operator management
- Emergency actions

**Voting:** Weight-based voting with configurable quorum and voting period.

## Inter-Contract Communication

Contracts communicate through cross-contract calls on Soroban. Each contract stores references to its dependencies at initialization time.

## Upgrade Strategy

Contracts can be upgraded through governance proposals. The governance contract has the authority to redeploy contract WASM and update linked addresses.
