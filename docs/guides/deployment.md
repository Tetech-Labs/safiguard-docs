# Deployment Guide

## Smart Contract Deployment

### Testnet

```bash
cd safiguard-contracts

# Configure identity
stellar keys generate deployer --network testnet
stellar keys fund deployer --network testnet

# Deploy all contracts
./scripts/deploy.sh testnet
```

### Mainnet

```bash
# Deploy to mainnet (ensure sufficient XLM balance)
./scripts/deploy.sh mainnet
```

### Post-Deployment

1. Record all contract IDs from the deployment manifest
2. Initialize each contract with the correct linked addresses
3. Register oracle operators
4. Set premium parameters via governance

## Frontend Deployment

### Vercel (Recommended)

1. Connect your GitHub repository to Vercel
2. Set environment variables in Vercel dashboard
3. Deploy with `vercel --prod`

### Manual Build

```bash
cd safiguard-frontend
npm run build
# Serve the dist/ directory
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `VITE_WEATHER_POLICY_ID` | Weather policy contract address |
| `VITE_RISK_POOL_ID` | Risk pool contract address |
| `VITE_PAYOUT_ENGINE_ID` | Payout engine contract address |
| `VITE_ORACLE_ID` | Oracle consumer contract address |
| `VITE_GOVERNANCE_ID` | Governance contract address |
| `VITE_NETWORK` | `testnet` or `mainnet` |
| `VITE_API_URL` | Backend API URL |

## Backend Deployment

### Docker (Recommended)

```bash
cd safiguard-backend
docker-compose up -d
```

### Manual

```bash
npm run build
npm start
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `PORT` | Server port (default: 3001) |
| `DATABASE_URL` | PostgreSQL connection string |
| `REDIS_URL` | Redis connection string |
| `STELLAR_NETWORK` | `testnet` or `mainnet` |
| `ORACLE_OPERATOR_SECRET` | Oracle operator secret key |
| `AFRICASTALKING_API_KEY` | SMS service API key |
| `AFRICASTALKING_USERNAME` | SMS service username |

## Production Checklist

- [ ] Contracts deployed and initialized
- [ ] Oracle operators registered
- [ ] Frontend environment variables set
- [ ] Backend environment variables set
- [ ] Database schema applied
- [ ] Redis running
- [ ] Cron jobs scheduled
- [ ] SMS service configured
- [ ] SSL certificates configured
- [ ] Monitoring and alerting set up
- [ ] Backup strategy implemented
