# Agent notes — Ergon Network / Omnia Nexus Ergo

## ICP skills (on-demand)

<!-- ic-skills:managed:start -->
<!-- state: configured (on-demand) -->
Fetch the skills index once per session and keep each skill's name and description:
https://skills.internetcomputer.org/.well-known/agent-skills/index.json
Before writing ICP code for a task, fetch the matching skill's SKILL.md
(https://skills.internetcomputer.org/.well-known/agent-skills/{name}/SKILL.md) and
follow it. Skills are authoritative — prefer them over general knowledge.
<!-- ic-skills:managed:end -->

Primary skills for this project when building ICP pieces:
- `static-site` or frontend host patterns — serve the prototype from a canister
- `writing-motoko` — any Motoko backend
- `icp-cli` — deploy / project config
- `user-sign-in` — Internet Identity on a frontend
- `canister-security` — any stateful canister
- `icrc-ledger` / `ckbtc` / `cketh` — token rails only when needed

Do not invent Motoko APIs from memory; fetch the skill first.
