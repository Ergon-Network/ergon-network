# Omnia Nexus Ergo — Project Bible

**Version 1.3 — December 2026**  
**Status:** Living document / open-source handoff  
**Current public name:** Ergon Network (Ergo-first stage) → **Omnia Nexus Ergo Network** (full vision)

---

## 1. Purpose

Single source of truth for architecture, modules, culture, and build order.  
Security and correctness first. Speed and UX second. Chains are chosen for strengths — not forced to do everything.

---

## 2. Vision

An open, modular superapp that connects:

- Banking & stable value  
- Lending & donations  
- Insurance  
- Marketplace (real goods, sale urgency, escrow)  
- Charity / Share (Olio-style)  
- Social, dating, groups  
- Live, reels, radio & music  
- One Shout (personalized creator videos — Ergo tips, real work, vision)  
- AI agents  
- Education & masterclasses  
- Taxi / Ride (peer-style, optional escrow)  
- Games, NFT auction, trade  
- 21+ gated creator space (identity layer)  

Everything is composable. Value and ownership can move between features.  
**Ergo is the security and complex-contract foundation.**

---

## 3. Three paths (culture)

| Path | Focus |
|------|--------|
| **Ergonauts** | Chain, privacy, security, ErgoScript |
| **Sigmanauts** | SigUSD / stable value / DeFi money layer |
| **Plasmanauts** | Activation layer — make Omnia Nexus Ergo Network *lived* |

### Plasmanauts (definition)

Not only NFT holders. People who **bring the network alive** by contributing:

- Social, lives, videos, Radio & Music, One Shout  
- Marketplace listings & real-world goods  
- Marketing and growth  
- Development on Ergo **and** other chains  
- AI agents, prompts, tooling  
- Education and charity/share  

NFTs (Genesis Dream Team, Plasma Tarot, etc.) can mark founders and commitment.  
**Contribution is the door.**

---

## 4. Architectural philosophy

### 4.1 Security-first, chain-specialized

- **Ergo + ErgoScript** — escrow, insurance rules, reputation, settlement finality  
- **Ethereum L2** — public settlement, stablecoins, RWA  
- **Solana** — high-speed real-time (live tips, sessions, games)  
- **Cardano** — eUTXO peer, formal patterns, optional interoperability  
- **ICP** — decentralized cloud, frontend, AI agents, always-on services  
- **Off-chain** — feeds, matching, media  

**Rule:** High-value outcomes settle under ErgoScript.  
Optional rails (PayPal, cards, XRP, etc.) are **on-ramps / UX**, not the contract authority.

### 4.2 Progressive build order

1. **Phase 0** — Visual prototype (current): `index.html` on GitHub Pages  
2. **Phase 1** — ErgoScript modules: escrow, simple reputation, donation memos  
3. **Phase 2** — Wallet connect (e.g. Nautilus), testnet flows  
4. **Phase 3** — Bridges / messaging to L2 & high-speed layers  
5. **Phase 4** — ICP canisters for agents & always-on services  
6. **Phase 5** — Hardened mainnet modules, audits  

---

## 5. Prototype modules (implemented in UI)

| Module | Notes |
|--------|--------|
| Home / Social | Feed, composer, stories-style |
| Marketplace | Listings, live sale clocks, cart/buy framing, real goods |
| Taxi / Ride | Peer booking shell, optional escrow story |
| Charity / Share | Olio-style free share |
| Wallet / Bank | Balances, payments logos, settlement notes |
| Lend & Donate | duckpools/SigmaFi-style shell; ERG, SigUSD, multi-coin; PayPal/Visa |
| Insurance | Home / travel style placeholders |
| Ergon AI / AI Agent | Assistant and agent entry points |
| Games | Extensible grid + CoinPoker-style direction |
| NFT Auction | Genesis Dream Team featured |
| One Shout | Cameo-style tiers (10 → 1M followers); Ergo/coding/vision topics |
| Trade / Invest | Multi-asset shell |
| Live / Reels | TikTok-style direction |
| Messages | Inbox shell |
| Dating | Verified badges, flags, identity rules |
| Ergobate 21+ | ID + selfie gate; worldwide age floor |
| Groups | Plasmanauts HQ + learning/play groups |
| Discover | Architecture, community links (Reddit, X, GitHub), three paths |
| Education | Courses & masterclasses |
| Radio & Music | Upload / links / opinions |
| Create (+) | Routes into real sections |
| Languages | EN ES 中文 ET DE FR PT RU 日本語 — user choice, default English |
| Profile | Example profile, Plasmanaut badge, checklist, media |

---

## 6. Money & lending notes (research snapshot)

- Ergo lending landscape includes **duckpools** and **SigmaFi** (small TVL; treat as evolving).  
- **SigmaUSD (SigUSD)** — AgeUSD-style stable design on Ergo.  
- **Rosen Bridge** direction — BTC and other assets as wrapped/bridged value.  
- Fiat (PayPal, Visa, Mastercard, Apple/Google Pay) = accessibility on-ramp.  
- XRP (and similar) = optional payment speed rail in the UI, **not** the security root.

---

## 7. One Shout

Personalized short videos from creators (birthday, pep talk, ErgoScript tips, self-custody, real-work + Ergo, vision notes).

**Tiers by verified followers:** Spark (10+) → Rising (100+) → Creator (1k+) → Established (10k+) → Star (100k+) → Icon (1M+).  
Higher tier = more discovery and tools; creators set their own price. Optional Ergo escrow until delivery.

---

## 8. Naming

| Name | Use |
|------|-----|
| **Ergon Network** | Current repo / Ergo-first stage |
| **Omnia Nexus Ergo Network** | Full multi-module vision |
| **One Shout** | Creator video product |
| **Plasmanauts** | Activation community & badge |

---

## 9. Handoff checklist (Ergo-focused)

- [ ] Review this bible and README  
- [ ] Prioritize ErgoScript specs: escrow, donation, reputation, ride completion  
- [ ] Testnet implementations + box structures documented  
- [ ] Bridge/messaging path sketched (Ergo ↔ L2 / high-speed)  
- [ ] Plasmanauts contribution paths linked to on-chain where it matters  
- [ ] Audits before mainnet value  

---

## 10. Living document

Update when Ergo contracts ship, bridges lock, high-speed/ICP choices firm up, or new modules become real (not only UI).

Preserve order: **Ergo (or equivalent high-assurance layer) before high-speed additions.**

---

**Open source. Contributions and Ergo pre-work welcome.**  
**Plasmanauts welcome — ship something that makes the network more alive.**

---

## Mainnet path

See **MAINNET_PHASES.md** for Phase 0→5, step-by-step guide, and exit criteria.
