# Glossary

## A

**APY (Annual Percentage Yield)**: The annualized return earned by risk pool depositors, calculated from premium income minus payouts.

## B

**Basis Points (bps)**: One hundredth of one percent (0.01%). Used for precise percentage calculations. 10,000 bps = 100%.

## C

**Capital Adequacy Ratio**: The ratio of total pool deposits to total outstanding coverage. SafiGuard requires a minimum of 1.5x.

**Coverage Amount**: The maximum payout a policyholder can receive if a trigger event occurs.

**Coverage Type**: The type of weather event insured against: Drought, Flood, Frost, or Excessive Rain.

## D

**Drought**: A coverage type triggered when monthly cumulative rainfall falls below 50mm.

## E

**Excessive Rain**: A coverage type triggered when 24-hour rainfall exceeds 150mm.

## F

**Flood**: A coverage type triggered when 24-hour rainfall exceeds 200mm.

**Freighter**: A Stellar wallet browser extension used to sign transactions and interact with Soroban contracts.

**Frost**: A coverage type triggered when the daily minimum temperature drops below 2 degrees Celsius.

## G

**Governance**: On-chain decision-making through proposals and voting. Used to update protocol parameters.

**Graduated Payout**: A payout structure where the amount varies based on event severity, rather than all-or-nothing.

## I

**Indemnity Insurance**: Traditional insurance requiring damage assessment and claims processing. SafiGuard uses parametric insurance instead.

## L

**Liquidity Provider**: A participant who deposits capital into a risk pool to earn returns from premiums.

**Loading Factor**: An additional charge (default 5%) added to premiums to cover operational costs.

**Lockup Period**: The minimum time (default 7 days) a deposit must remain in the risk pool before withdrawal.

## M

**Median Aggregation**: The method used to combine oracle data from multiple operators, selecting the middle value to resist outlier manipulation.

## O

**Oracle**: A system that brings external data (weather measurements) on-chain for use by smart contracts.

**Oracle Operator**: An entity registered to submit weather data to the oracle contract.

## P

**Parametric Insurance**: Insurance that automatically pays out based on measurable parameters (weather data) rather than assessed damages.

**Policy**: An insurance contract between a holder and the protocol, specifying coverage type, amount, region, and duration.

**PolicyStatus**: The state of a policy: Active, Triggered, PaidOut, Expired, or Cancelled.

**Premium**: The upfront cost paid by the policyholder to purchase coverage.

## Q

**Quorum**: The minimum total voting weight required for a governance proposal to be valid.

## R

**Reserve Fund**: A portion (default 20%) of premiums set aside as additional protection against extreme events.

**Risk Multiplier**: A factor adjusting premiums based on the historical risk profile of a region and coverage type.

**Risk Pool**: A liquidity pool that underwrites insurance policies. Depositors earn returns from premiums.

## S

**Season Factor**: A multiplier adjusting premiums based on the agricultural growing season.

**Severity**: The degree to which a trigger condition is exceeded, measured in basis points (0-10,000).

**Soroban**: The smart contract platform on the Stellar network, using Rust for contract development.

**Stellar**: A decentralized blockchain network designed for fast, low-cost financial transactions.

**Stroops**: The smallest unit of XLM. 1 XLM = 10,000,000 stroops.

## T

**Trigger Condition**: The specific weather threshold that, when breached, initiates a payout evaluation.

## X

**XLM**: The native cryptocurrency of the Stellar network, used for transaction fees and as the unit of value in SafiGuard.
