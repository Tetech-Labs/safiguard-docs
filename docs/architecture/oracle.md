# Oracle System Design

## Overview

The SafiGuard oracle system aggregates weather data from multiple sources and submits it on-chain for policy trigger evaluation.

## Data Sources

| Source | Data Type | Coverage | Update Frequency |
|--------|-----------|----------|-----------------|
| Open-Meteo API | Temperature, rainfall, humidity, wind | Global | Hourly |
| CHIRPS | Satellite rainfall estimates | 50S-50N | Daily/Pentadal |
| NASA POWER | Agroclimatology data | Global | Daily |

## Architecture

```mermaid
sequenceDiagram
    participant Cron as Cron Scheduler
    participant OM as Open-Meteo
    participant CH as CHIRPS
    participant NP as NASA POWER
    participant Agg as Aggregator
    participant Cache as Redis Cache
    participant OC as Oracle Contract

    Cron->>OM: Fetch weather data
    Cron->>CH: Fetch rainfall data
    Cron->>NP: Fetch agro data
    OM-->>Agg: Temperature, Rain, Wind
    CH-->>Agg: Satellite Rainfall
    NP-->>Agg: Solar, Temperature
    Agg->>Agg: Median calculation
    Agg->>Agg: Outlier detection
    Agg->>Cache: Cache aggregated data
    Agg->>OC: Submit on-chain
```

## Consensus Mechanism

- **Operators**: 3 registered oracle operators submit data independently
- **Minimum Consensus**: 2 of 3 operators must submit data within the staleness window
- **Aggregation**: Median of submitted values (resistant to outliers)
- **Staleness**: Data older than the configured window (default: 1 hour) is ignored

## Trigger Conditions

| Coverage Type | Metric | Trigger Threshold | Measurement Period |
|--------------|--------|-------------------|-------------------|
| Drought | Rainfall | < 50mm | Monthly cumulative |
| Flood | Rainfall | > 200mm | 24-hour |
| Frost | Temperature | < 2 degrees C | Daily minimum |
| Excessive Rain | Rainfall | > 150mm | 24-hour |

## Failover Strategy

1. **Primary**: Open-Meteo API (free, high availability)
2. **Secondary**: CHIRPS satellite data (independent source)
3. **Tertiary**: NASA POWER (government-backed, reliable)

If a source fails, the aggregator proceeds with available sources (minimum 2 required).

## Data Validation

- Range checks on all values (temperature: -50 to 60C, rainfall: 0 to 500mm)
- Cross-source deviation check (reject if sources differ by > 50%)
- Timestamp validation (reject future timestamps)
- Operator signature verification on-chain

## Monitoring

The health monitor tracks:
- Source availability and response times
- Data freshness per region
- Operator submission frequency
- Consensus success rate
