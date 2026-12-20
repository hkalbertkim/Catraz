# CATRAZ

CATRAZ is designed as an AI-native security layer for Web3 wallet protection. It aims to sit between dApps and wallets to intercept transactions, analyze risk, and warn or block malicious activity.

**Start here:** Read the [draft whitepaper](whitepaper.md) and [architecture](docs/architecture.md). The project is undergoing a documentation reset; the Phase 1 MVP is a target flow, not a claim of production readiness.

<br />

## Repositories

This repository is the documentation hub. The planned system is split into four independent repositories:

- [Catraz](https://github.com/hkalbertkim/Catraz): documentation source of truth
- [Catraz-guardian](https://github.com/hkalbertkim/Catraz-guardian): browser extension (Guardian)
- [Catraz-risk-engine](https://github.com/hkalbertkim/Catraz-risk-engine): risk scoring API (Risk Engine)
- [Catraz-protocol](https://github.com/hkalbertkim/Catraz-protocol): smart contracts (Vault + Policy Engine)

<br />

## Core architecture

User → dApp → Guardian → Risk Engine → Wallet → Blockchain

Phase 1 MVP target flow:

MetaMask transaction → Guardian intercept → Risk Engine decision → warning popup

<br />

## Documentation index

- [Whitepaper](whitepaper.md)
- [Architecture](docs/architecture.md)
- [Risk Engine specification](docs/risk_engine_spec.md)
- [Vault Smart Wallet specification](docs/vault_wallet_spec.md)
- [Future tokenomics](docs/tokenomics_future.md)
- [MVP build plan](docs/mvp_build_plan.md)
- [Repository structure](docs/repo_structure.md)
- [Reset runbook](docs/reset_runbook.md)
- [Security philosophy](docs/security_philosophy.md)

<br />

## Status

Documentation-only reset is in progress. The v2 documents are being rebuilt from the [whitepaper](whitepaper.md) and consolidated under [docs/](docs/).
