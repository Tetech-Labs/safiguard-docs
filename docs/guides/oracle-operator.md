# Oracle Operator Guide

## Overview

Oracle operators are responsible for submitting weather data to the SafiGuard oracle contract. This guide covers setup, registration, and maintenance.

## Requirements

- Stellar account with XLM for transaction fees
- Registered as an operator on the oracle contract
- Server with reliable internet connectivity
- Access to weather data APIs

## Setup

### 1. Generate Operator Keys

```bash
stellar keys generate oracle-operator --network testnet
stellar keys fund oracle-operator --network testnet
```

### 2. Register with Admin

Contact the SafiGuard admin to register your operator address on the oracle contract:

```bash
stellar contract invoke \
  --id $ORACLE_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- register_operator \
  --operator $YOUR_OPERATOR_ADDRESS \
  --name 1
```

### 3. Configure Data Sources

Set up API access for:
- **Open-Meteo**: Free, no API key required
- **CHIRPS**: Free, no API key required
- **NASA POWER**: Free, registration recommended

### 4. Run the Backend

```bash
cd safiguard-backend
cp .env.example .env
# Edit .env with your operator secret key
npm run dev
```

## Submitting Data

The cron job automatically submits data every 6 hours. Manual submission:

```bash
stellar contract invoke \
  --id $ORACLE_CONTRACT_ID \
  --source oracle-operator \
  --network testnet \
  -- submit_data \
  --operator $OPERATOR_ADDRESS \
  --region_id 1 \
  --temperature 2800 \
  --rainfall 4500 \
  --humidity 6500 \
  --wind_speed 1200
```

Values are in fixed-point format (multiply by 100).

## Monitoring

Check operator status:
- Submission frequency (target: every 6 hours)
- Data freshness per region
- Consensus participation rate
- Transaction success rate

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Transaction fails | Check XLM balance for fees |
| Data rejected | Verify values are within valid ranges |
| Consensus not reached | Ensure data is submitted within staleness window |
| API source down | System uses fallback sources automatically |
