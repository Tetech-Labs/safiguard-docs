# REST API Reference

## Base URL

- **Testnet**: `https://api-testnet.safiguard.io`
- **Mainnet**: `https://api.safiguard.io`

## Authentication

Include your API key in the `X-API-Key` header:

```
X-API-Key: your-api-key-here
```

## Rate Limits

100 requests per 15-minute window per IP address.

## Endpoints

### Health

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Basic health check |
| GET | `/health/detailed` | Detailed health with dependency status |

### Policies

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/policies` | List all policies (paginated) |
| GET | `/api/policies/:id` | Get policy by ID |
| POST | `/api/policies/premium-quote` | Calculate premium for given parameters |

### Oracle

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/oracle/status` | Oracle system health status |
| GET | `/api/oracle/reports` | Recent oracle data reports |
| POST | `/api/oracle/submit` | Submit oracle weather data |

### Pools

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/pools` | List all risk pools |
| GET | `/api/pools/:id` | Get pool details |
| GET | `/api/pools/stats` | Aggregate pool statistics |

### Analytics

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/analytics/overview` | Platform overview metrics |
| GET | `/api/analytics/payouts` | Payout analytics by period |
| GET | `/api/analytics/weather` | Weather data analytics |

### Notifications

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/notifications/subscribe` | Subscribe to SMS notifications |
| DELETE | `/api/notifications/unsubscribe` | Unsubscribe from notifications |

## Request/Response Format

All responses follow this format:

```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "totalPages": 5
  }
}
```

## Error Responses

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid region ID",
    "details": [...]
  }
}
```

| Status Code | Description |
|-------------|-------------|
| 400 | Bad Request - Invalid input |
| 401 | Unauthorized - Missing or invalid API key |
| 404 | Not Found |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Internal Server Error |
