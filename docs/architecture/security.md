# Security Model

## Smart Contract Security

### Access Control
- Admin-only functions protected with `require_auth()`
- Policy operations require holder authentication
- Oracle submissions require registered operator authentication

### Overflow Protection
- All arithmetic uses checked operations (Rust overflow checks enabled in release profile)
- Basis points (bps) used for percentage calculations to avoid floating point
- Coverage amounts validated against minimum and maximum bounds

### Storage Safety
- All storage keys use typed enums (`DataKey`) to prevent collisions
- Persistent vs instance storage used appropriately for data lifecycle
- TTL management for storage entries

### Reentrancy
- Soroban's execution model provides inherent reentrancy protection
- State changes committed before cross-contract calls where possible

## Oracle Security

### Operator Verification
- Operators must be registered by the admin before submitting data
- Each submission requires the operator's authentication
- Operators can be deactivated without removing their data

### Data Validation
- Range checks on all submitted values
- Staleness window rejects old data
- Consensus requirement (2-of-3) prevents single operator manipulation
- Median aggregation resists outlier attacks

### Source Independence
- Three independent data sources (Open-Meteo, CHIRPS, NASA POWER)
- No single source can determine the aggregated result
- Cross-source deviation detection

## API Security

### Authentication
- API key validation for all non-public endpoints
- Rate limiting: 100 requests per 15-minute window per IP
- CORS configuration for trusted origins only

### Input Validation
- All request bodies validated with Joi schemas
- SQL injection prevention through parameterized queries
- Phone number format validation (E.164)

### Infrastructure
- HTTPS-only communication
- Helmet.js security headers
- Environment variables for all secrets (never committed)

## Key Management

### Best Practices
- Contract admin keys stored in hardware security modules (HSM)
- Oracle operator keys rotated quarterly
- Separate keys for testnet and mainnet
- Multi-signature for high-value operations

### Deployment
- Deployer identity separate from admin identity
- Contract addresses verified post-deployment
- Initialization parameters double-checked before broadcast

## Audit Checklist

- [ ] All public functions have access control
- [ ] Arithmetic operations handle overflow
- [ ] Storage keys are collision-free
- [ ] Oracle data is validated before use
- [ ] API inputs are sanitized
- [ ] Secrets are not in source code
- [ ] Rate limiting is configured
- [ ] Error messages do not leak internal details
- [ ] Cross-contract calls are authorized
- [ ] Governance proposals have proper quorum
