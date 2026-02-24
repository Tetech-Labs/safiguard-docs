# SafiGuard Documentation

Welcome to the official documentation for **SafiGuard** — a parametric micro-insurance platform built on [Stellar](https://stellar.org/) and [Soroban](https://soroban.stellar.org/).

SafiGuard provides automated crop and weather insurance for underserved markets in **Africa** and **Latin America**. By leveraging blockchain technology, decentralized oracles, and parametric triggers, SafiGuard delivers transparent, affordable, and instant insurance payouts to smallholder farmers and communities most vulnerable to climate change.

---

## Documentation Structure

| Section | Description |
|---------|-------------|
| [Architecture](docs/architecture/) | System design, smart contracts, oracle, actuarial model, security |
| [User Guides](docs/guides/) | Getting started, buying insurance, risk pools, deployment, oracle operations |
| [API Reference](docs/api/) | REST API, smart contract API, SDK reference |
| [Glossary](docs/glossary.md) | Key terms and definitions |
| [Diagrams](docs/diagrams/) | Mermaid diagrams for system architecture and data flows |
| [Templates](docs/templates/) | ADR and RFC templates for contributors |

---

## Quick Links

### Architecture

- [System Architecture Overview](docs/architecture/overview.md) — High-level system design and component interactions
- [Smart Contract Architecture](docs/architecture/contracts.md) — Soroban contract design and storage layout
- [Oracle System Design](docs/architecture/oracle.md) — Multi-source data aggregation and consensus
- [Actuarial Model](docs/architecture/actuarial.md) — Premium calculation, risk assessment, payout triggers
- [Security Model](docs/architecture/security.md) — Smart contract, oracle, and API security

### User Guides

- [Getting Started](docs/guides/getting-started.md) — Prerequisites, setup, and first steps
- [Buying Insurance](docs/guides/buying-insurance.md) — End-to-end guide for purchasing coverage
- [Risk Pool Participation](docs/guides/risk-pool-guide.md) — Depositing liquidity and earning returns
- [Deployment Guide](docs/guides/deployment.md) — Deploying contracts, frontend, and backend
- [Oracle Operator Guide](docs/guides/oracle-operator.md) — Running and maintaining an oracle node

### API Reference

- [REST API](docs/api/rest-api.md) — Backend API endpoints and authentication
- [Smart Contract API](docs/api/smart-contracts.md) — Contract functions and invocation examples
- [SDK Reference](docs/api/sdk-reference.md) — TypeScript, Python SDK, and CLI tools

### Resources

- [Glossary](docs/glossary.md) — 25+ key terms defined
- [Diagrams](docs/diagrams/) — Visual system architecture and data flows
- [Templates](docs/templates/) — ADR and RFC templates

---

## Repository Map

SafiGuard is organized across five repositories:

| Repository | Description | Tech Stack |
|------------|-------------|------------|
| [safiguard-contracts](https://github.com/Tetech-Labs/safiguard-contracts) | Soroban smart contracts | Rust, Soroban SDK |
| [safiguard-frontend](https://github.com/Tetech-Labs/safiguard-frontend) | Web application | React, TypeScript, Freighter |
| [safiguard-backend](https://github.com/Tetech-Labs/safiguard-backend) | API server and oracle | Node.js, Express, PostgreSQL |
| [safiguard-sdk](https://github.com/Tetech-Labs/safiguard-sdk) | Developer SDK and CLI | TypeScript, Python |
| [safiguard-docs](https://github.com/Tetech-Labs/safiguard-docs) | Documentation (this repo) | Markdown, Mermaid |

---

## How to Contribute to Docs

We welcome contributions to improve SafiGuard's documentation. Whether it is fixing a typo, adding a missing section, or improving an explanation, your contributions help the entire community.

### Quick Contribution Steps

1. **Fork** this repository
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/<your-username>/safiguard-docs.git
   cd safiguard-docs
   ```
3. **Create a branch** for your changes:
   ```bash
   git checkout -b docs/your-improvement
   ```
4. **Make your changes** following our [Contributing Guide](CONTRIBUTING.md)
5. **Submit a Pull Request** with a clear description of your changes

### Documentation Standards

- Use clear, concise language
- Include code examples where helpful
- Add Mermaid diagrams for complex flows
- Follow existing formatting conventions
- Test all code snippets before submitting

For detailed contribution guidelines, see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Building the Docs Locally

This documentation is written in Markdown and can be viewed directly on GitHub. For local development:

```bash
# Install markdownlint for linting
npm install -g markdownlint-cli

# Lint all markdown files
markdownlint 'docs/**/*.md' '*.md'

# Optional: Use a local Markdown preview tool
npx serve .
```

---

## License

This documentation is licensed under the [MIT License](LICENSE).

Copyright (c) 2025 Tetech-Labs.

---

## Contact

- **GitHub Issues**: [safiguard-docs/issues](https://github.com/Tetech-Labs/safiguard-docs/issues)
- **Email**: docs@tetech-labs.com
- **Discord**: [SafiGuard Community](https://discord.gg/safiguard)

---

*SafiGuard — Protecting livelihoods through decentralized parametric insurance.*
