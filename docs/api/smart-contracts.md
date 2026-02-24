# Smart Contract API Reference

## Weather Policy Contract

### `initialize`

Initialize the contract with admin and linked contracts.

```bash
stellar contract invoke --id $CONTRACT_ID --source admin --network testnet \
  -- initialize \
  --admin GADDR... \
  --oracle_contract CADDR... \
  --risk_pool_contract CADDR... \
  --payout_engine_contract CADDR...
```

### `purchase_policy`

Purchase a new insurance policy.

**Parameters:**
| Name | Type | Description |
|------|------|-------------|
| holder | Address | Policy holder address |
| region_id | u32 | Region identifier |
| coverage_type | CoverageType | Drought, Flood, Frost, ExcessiveRain |
| coverage_amount | i128 | Coverage amount in stroops |
| duration_days | u32 | Coverage duration (1-365) |

**Returns:** `u64` - Policy ID

### `calculate_premium`

Calculate premium for given parameters.

**Parameters:**
| Name | Type | Description |
|------|------|-------------|
| coverage_amount | i128 | Coverage amount in stroops |
| region_id | u32 | Region identifier |
| coverage_type | u32 | Coverage type index |

**Returns:** `i128` - Premium amount in stroops

### `trigger_payout`

Trigger a payout based on oracle data. Admin only.

### `get_policy`

Get policy details by ID.

### `cancel_policy`

Cancel an active policy. Holder only. Returns pro-rata refund.

### `expire_policies`

Batch expire policies past their end date. Admin only.

## Risk Pool Contract

### `deposit`

Deposit XLM and receive pool shares. Returns shares minted.

### `withdraw`

Burn shares and withdraw XLM. Subject to lockup period.

### `get_pool_stats`

Returns current pool statistics (no auth required).

## Oracle Consumer Contract

### `submit_data`

Submit weather data for a region. Operator only.

**Parameters:**
| Name | Type | Description |
|------|------|-------------|
| operator | Address | Operator address |
| region_id | u32 | Region identifier |
| temperature | i64 | Temperature in C x 100 |
| rainfall | i64 | Rainfall in mm x 100 |
| humidity | i64 | Humidity in % x 100 |
| wind_speed | i64 | Wind speed in km/h x 100 |

### `get_latest_report`

Get the latest aggregated weather report for a region.

## Governance Contract

### `create_proposal`

Create a new governance proposal. Returns proposal ID.

### `vote`

Cast a vote on an active proposal.

### `finalize_proposal`

Finalize a proposal after voting period ends. Returns whether it passed.

### `get_proposal`

Get proposal details by ID.

## Events

All contracts emit events for state changes. Subscribe using Stellar's event streaming.

| Contract | Event | Data |
|----------|-------|------|
| Weather Policy | `policy/created` | policy_id, holder, coverage |
| Weather Policy | `policy/trigger` | policy_id, severity |
| Weather Policy | `policy/payout` | policy_id, holder, amount |
| Risk Pool | `pool/deposit` | holder, amount, shares |
| Risk Pool | `pool/withdraw` | holder, shares, amount |
| Oracle | `oracle/submit` | operator, region_id |
| Oracle | `oracle/consens` | region_id, sources |
| Governance | `gov/propose` | proposal_id, proposer |
| Governance | `gov/vote` | proposal_id, voter, support |
