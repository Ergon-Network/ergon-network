# Mainnet connection path — Omnia Nexus Ergo / Ergon Network

**Status:** Phase 0 (visual prototype)  
**Rule:** ErgoScript security root first. No mainnet user value until specs, testnet, and review.

---

## Phase 0 — Visual prototype (current)

- Single-file `index.html` on GitHub Pages  
- Modules mapped (social, market, lend, AI, One Shout, Plasmanauts, …)  
- Multi-chain labels as *rails*, not live custody  
- **No** in-app mainnet spending  

**Exit criteria:** Docs match the app (README + PROJECT_BIBLE). Community can navigate the vision.

---

## Phase 1 — Spec

1. ErgoScript specifications: escrow, donation, ride completion, shoutout delivery  
2. Box structure + spending conditions documented  
3. Threat model (griefing, fee edges, wrong-chain assumptions)  
4. Public review (Ergo + Plasmanauts)

**Exit criteria:** Specs readable by an external Ergo developer without tribal knowledge.

---

## Phase 2 — Testnet

1. Wallet on Ergo **testnet** (e.g. Nautilus test config)  
2. Deploy test contracts · faucet only  
3. App: connect wallet · sign **test** transactions  
4. Test vectors + known failure cases recorded  

**Exit criteria:** Repeatable testnet demo script. No mainnet keys required.

---

## Phase 3 — Soft mainnet connections

1. **Read-only** mainnet: balances via explorer / node API  
2. User-initiated tip/donate to a **published** address (wallet signs, app does not hold keys)  
3. Status / monitoring  
4. Still no custody, no pooled user funds in the web app  

**Exit criteria:** Safe “view + optional tip” path. Support process for mistakes.

---

## Phase 4 — Bridged rails

1. Document bridge paths (e.g. Rosen-style for BTC and others)  
2. Solana / Cardano / ETH L2 / ICP for speed or cloud — high-value logic still settles under Ergo where it matters  
3. Written justification for any exception  

**Exit criteria:** Bridge runbook + risk notes published.

---

## Phase 5 — Mainnet modules

1. Audit / independent review when material value is at stake  
2. Caps and gradual rollout  
3. Module-by-module: marketplace escrow → One Shout → lend/donate  
4. Pause / incident response where appropriate  

**Exit criteria:** Limited production use with clear limits and disclosure.

---

## Step-by-step (anyone, today)

1. Use the live prototype; report issues in Ask & Help  
2. Join Plasmanauts HQ; contribute content or listings  
3. Read `PROJECT_BIBLE.md` + this file  
4. Learn Ergo wallets on **testnet** only for experiments  
5. Review Phase 1 specs when published  
6. Only then participate in mainnet value flows  

---

## Non-goals (for now)

- Holding user private keys in the browser app  
- Promising returns  
- “Connect mainnet” marketing before Phase 1–2 are real  

---

*Living document. Align with PROJECT_BIBLE.md v1.3+.*
