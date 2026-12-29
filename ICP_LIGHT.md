# Light ICP path (straight ICP hosting / agents)

## Can we “lighten everything” to ICP?

**Yes for hosting, agents, and frontend.**  
**No for replacing Ergo as the high-assurance money/settlement root** — that stays the Project Bible rule.

### Recommended split (lighter system)

| Layer | Where | Why |
|-------|--------|-----|
| UI / static app | **ICP** asset canister (or GitHub Pages until deploy) | Always-on, no AWS |
| AI agents, sessions, profiles cache | **ICP** canisters | Fits “ICP = cloud + agents” |
| Identity (optional) | Internet Identity on ICP | Standard IC sign-in |
| Escrow, fees, high-value rules | **Ergo + ErgoScript** | Security-first |
| Speed tips / live micropayments | Solana (later) | Speed only |
| Bridges | Rosen-style / documented rails | BTC and others |

### “Straight ICP version” (demo product)

A **lighter product slice** you can ship on ICP alone:

1. Static `index.html` (or slim React) as certified assets  
2. One Motoko backend: posts, help desk, sponsor leads (no custody)  
3. Internet Identity login  
4. Links out to Ergo wallet / explorer for real value  

That is **not** a full multi-chain superapp on day one — it is a **lighter ICP-native shell** that still points at Ergo for money.

### What we will not do in a “light” cut

- Move marketplace escrow to an unaudited Motoko “bank”  
- Promise mainnet ICP tokenomics as a substitute for ErgoScript settlement  
- Skip `writing-motoko` / `canister-security` skills when writing canisters  

### Next build steps (when you say go)

1. Fetch `icp-cli` + `static-site` (or caffeine-app if you want that stack) skills  
2. Scaffold minimal IC project  
3. Serve current prototype as static assets  
4. Add II sign-in skill when accounts matter  
5. Keep Ergo phases from MAINNET_PHASES.md for value modules  

### Skills index

https://skills.internetcomputer.org/.well-known/agent-skills/index.json  
https://skills.internetcomputer.org/llms.txt  
