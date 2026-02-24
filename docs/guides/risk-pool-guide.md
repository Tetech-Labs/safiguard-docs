# Risk Pool Participation Guide

## Overview

Risk pools are the liquidity backbone of SafiGuard. By depositing XLM, you provide the capital that underwrites insurance policies and earn returns from premiums collected.

## How It Works

1. **Deposit** XLM into a risk pool
2. **Receive** pool shares proportional to your deposit
3. **Earn** a share of premiums paid by policyholders
4. **Risk**: Your capital may be used for payouts when trigger events occur
5. **Withdraw** your capital plus earnings after the lockup period

## Depositing

### Minimum Deposit
100 XLM minimum per deposit

### Share Calculation
- If the pool is empty: 1 share = 1 XLM
- Otherwise: shares = deposit x total_shares / total_deposits

### Steps
1. Navigate to "Risk Pools"
2. Select a pool to deposit into
3. Enter the amount of XLM
4. Click "Deposit" and approve the transaction

## Understanding APY

APY (Annual Percentage Yield) is calculated as:

```
APY = (Premiums Received - Payouts Released) / Total Deposits x 100
```

APY varies based on:
- Premium volume (more policies = more premium income)
- Payout frequency (fewer events = higher returns)
- Pool utilization (optimal is 30-60% utilization)

## Withdrawing

### Lockup Period
- 7-day lockup after each deposit
- You cannot withdraw during the lockup period

### Withdrawal Amount
```
Amount = shares_burned x total_deposits / total_shares
```

### Steps
1. Go to "Risk Pools" and select your pool
2. Enter the number of shares to withdraw
3. Click "Withdraw" and approve the transaction

## Risk Considerations

- **Payout Risk**: Large weather events can deplete pool capital
- **Concentration Risk**: Pools focused on a single region or coverage type are riskier
- **Capital Adequacy**: Pool maintains minimum 1.5x ratio; new policies restricted if breached
- **Diversification**: Consider spreading deposits across multiple pools

## Reserve Fund

20% of all premiums are allocated to the reserve fund, providing additional protection against extreme events.
