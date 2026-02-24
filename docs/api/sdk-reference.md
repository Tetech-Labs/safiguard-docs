# SDK Reference

## TypeScript SDK

### Installation

```bash
npm install @safiguard/sdk
```

### Quick Start

```typescript
import { SafiGuardClient, CoverageType } from '@safiguard/sdk';

const client = new SafiGuardClient({
  network: 'testnet',
  secretKey: 'SXXX...',
});

await client.connect();

// Purchase a policy
const policy = await client.purchasePolicy({
  coverageType: CoverageType.DROUGHT,
  regionId: 'nairobi',
  coverageAmount: '1000',
  durationDays: 90,
});

// Check pool stats
const stats = await client.getPoolStats();

// Get weather data
const weather = await client.getWeatherData('nairobi');
```

### API Reference

See the [TypeScript SDK documentation](https://github.com/Tetech-Labs/safiguard-sdk/blob/main/docs/typescript.md).

## Python SDK

### Installation

```bash
pip install safiguard
```

### Quick Start

```python
import asyncio
from safiguard import SafiGuardClient, CoverageType

async def main():
    client = SafiGuardClient(
        network="testnet",
        secret_key="SXXX...",
    )
    await client.connect()

    # Purchase a policy
    policy = await client.purchase_policy(
        coverage_type=CoverageType.DROUGHT,
        region_id="nairobi",
        coverage_amount="1000",
        duration_days=90,
    )

    # Check weather data
    weather = await client.get_weather_data("nairobi")
    print(f"Temperature: {weather.temperature}C")

asyncio.run(main())
```

### API Reference

See the [Python SDK documentation](https://github.com/Tetech-Labs/safiguard-sdk/blob/main/docs/python.md).

## CLI Tool

### Installation

```bash
npm install -g @safiguard/cli
```

### Commands

```bash
# Policy management
safiguard policy list
safiguard policy buy --type drought --region nairobi --coverage 1000
safiguard policy status <id>

# Pool operations
safiguard pool stats
safiguard pool deposit <amount>
safiguard pool withdraw <shares>

# Oracle data
safiguard oracle status
safiguard oracle weather <region>

# Governance
safiguard governance proposals
safiguard governance vote <id> --support

# Configuration
safiguard config set-network testnet
safiguard config set-key <secret-key>
```

### CLI Reference

See the [CLI documentation](https://github.com/Tetech-Labs/safiguard-sdk/blob/main/docs/cli.md).
