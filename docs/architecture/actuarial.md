# Actuarial Model

## Premium Calculation

### Formula

```
Premium = Coverage x BaseRate x RiskMultiplier x SeasonFactor x LoadingFactor
```

### Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| BaseRate | 5.00% (500 bps) | Base premium rate as percentage of coverage |
| RiskMultiplier | 1.00x | Region and coverage type risk adjustment |
| SeasonFactor | 1.00x | Growing season risk adjustment |
| LoadingFactor | 1.05x | 5% operational cost loading |

### Example Calculation

For a 1,000 XLM drought policy in Nairobi during peak season:

```
Premium = 1,000 x 0.05 x 1.20 x 1.15 x 1.05
Premium = 1,000 x 0.0725
Premium = 72.45 XLM
```

## Risk Assessment

### Regional Risk Multipliers

| Region | Drought | Flood | Frost | Excessive Rain |
|--------|---------|-------|-------|----------------|
| Nairobi, Kenya | 1.20x | 0.80x | 0.60x | 0.90x |
| Mombasa, Kenya | 1.30x | 1.10x | 0.40x | 1.00x |
| Lagos, Nigeria | 0.80x | 1.40x | 0.30x | 1.30x |
| Abuja, Nigeria | 1.10x | 0.90x | 0.50x | 0.80x |
| Mexico City | 0.90x | 1.00x | 1.20x | 0.70x |
| Guadalajara | 1.00x | 0.80x | 0.90x | 0.60x |
| Bogota, Colombia | 0.70x | 1.20x | 1.10x | 1.10x |
| Medellin, Colombia | 0.80x | 1.10x | 0.80x | 1.00x |

### Season Factors

| Season | Factor | Description |
|--------|--------|-------------|
| Pre-season | 0.90x | Lower risk before planting |
| Early growing | 1.00x | Standard risk |
| Peak growing | 1.15x | Highest risk period |
| Harvest | 1.05x | Slightly elevated risk |
| Off-season | 0.80x | Lowest risk |

## Graduated Payout Schedule

| Severity Level | Severity Range | Payout Multiplier | Example (1000 XLM coverage) |
|---------------|---------------|-------------------|---------------------------|
| Low | 0% - 25% | 25% | 250 XLM |
| Medium | 25% - 50% | 50% | 500 XLM |
| High | 50% - 75% | 75% | 750 XLM |
| Critical | 75% - 100% | 100% | 1,000 XLM |

## Capital Adequacy

### Requirements

- **Minimum Ratio**: 1.5x (pool deposits must be at least 150% of total outstanding coverage)
- **Reserve Fund**: 20% of premiums allocated to reserves
- **Lockup Period**: 7 days minimum for liquidity provider withdrawals

### Solvency Calculation

```
Capital Adequacy Ratio = Total Pool Deposits / Total Outstanding Coverage
```

If the ratio drops below 1.5x, new policy purchases are restricted until more liquidity is deposited.

## Historical Data Analysis

Premium rates are calibrated using:
- 30+ years of historical weather data per region
- Frequency analysis of trigger events
- Severity distribution modeling
- Climate change trend adjustment (reviewed annually)
