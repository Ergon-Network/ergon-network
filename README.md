# Ergon Network — Prototype

Current focus: **Ergo blockchain** — privacy, security, and complex contracts written in **ErgoScript**.

## Vision
Ergon Network is the Ergo-first foundation of the broader **Omnia Nexus Ergo** superapp.

- Build and harden privacy-sensitive and high-assurance features on Ergo using ErgoScript
- Marketplace, insurance, payments, social, dating, games, and tools with strong contractual guarantees
- Other chains are added for what they do best — not as replacements for Ergo’s security role

**Current stage:** Complete the Ergo security and privacy layer (ErgoScript contracts).  
**Later stages:** Compose Solana, Cardano, Ethereum L2, and ICP into one modular system.

## Architecture (short)

| Layer | Role |
|-------|------|
| **Ergo + ErgoScript** | Highest assurance: escrow, insurance rules, privacy-aware agreements, settlement finality |
| **Solana** | High-speed layer: real-time poker, live tips, game sessions, micropayments (settles back to Ergo / L2) |
| **Cardano** | eUTXO peer: formal methods patterns, on-chain governance style, optional interoperability |
| **Ethereum L2** | Public settlement, stablecoins, liquid RWA, everyday ownership |
| **ICP (Internet Computer)** | Decentralized cloud: canisters for frontend, AI agents, storage, always-on services |
| **Off-chain** | Feeds, matching, video delivery where needed |

**Rule:** High-value outcomes settle under ErgoScript. Solana holds temporary session state only. Cardano is complementary, not a second security root.

## What’s in this prototype
- Single-file HTML demo of the Ergon Network concept
- Live pages: Home, Marketplace, Wallet, Bank, Insurance, AI, Games, NFT, Trade, Dating, Groups, etc.
- Early ErgoScript sketches
- Vision notes for Solana, Cardano, and ICP

## Live demo
https://ergon-network.github.io/ergon-network/

## Status
Early visual prototype.  
Open source. Not mainnet.

## Related
See **`PROJECT_BIBLE.md`** (v1.2) for the full architecture, phased build order, and handoff checklist.
