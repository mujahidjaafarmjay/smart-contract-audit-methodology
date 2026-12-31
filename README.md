# Smart Contract Audit Methodology

A practical, evidence-first workflow for auditing Solidity smart contracts and cross-chain infrastructure — focused on finding **real, uncrowded logic flaws** and proving every finding with a runnable Foundry PoC.

## What's Inside

- [`SKILL.md`](./SKILL.md) — full audit workflow (Live Target Gate, exclude pattern, entry-point classification, manual checklist, Foundry PoC rules, and judge-ready report template).
- [`bridge-checklist.md`](./bridge-checklist.md) — 10 Core-5% questions for cross-chain bridges and messaging contracts.
- [`case-studies/`](./case-studies/) — sanitized reproductions of public exploit classes:
  - [`01-default-value-trust.md`](./case-studies/01-default-value-trust.md) — Nomad Bridge class (~$190M, 2022)
  - [`02-replay-and-quorum.md`](./case-studies/02-replay-and-quorum.md) — Duplicate signer quorum bypass & cross-chain replay
  - [`03-accounting-overwrite.md`](./case-studies/03-accounting-overwrite.md) — Same-pool / self-transfer accounting overwrite (Allbridge Core class, ~$39.5M, 2026)

## Core Workflow

1. **Live Target Gate** — verify active status, code freshness, in-scope language, and fee/deposit rules on the official program page before reading code.
2. **Entry-Point Classification** — exclude `view`/`pure`; map every state-changing external function by access level (`Public`, `Role-Restricted`, `Contract-Only`, `Needs Review`).
3. **4 High-Signal Patterns** — prioritize what scanners miss:
   1. Default / zero-value trust (`0`, `bytes32(0)`, `address(0)`)
   2. Duplicate signer quorum bypass & missing replay domain separation
   3. Same-pool / self-transfer cached state overwrite (`src == dst`)
   4. Hash / ID derivation missing a differentiating field
4. **3-Question Submission Gate** — never report theoretical guesses:
   1. Is the affected contract/asset in scope?
   2. Does it break a real invariant (steal, lock, misdirect, or forge state)?
   3. Is it proven by a passing `forge test --match-test ... -vvv` PoC?

> **Note:** This repo contains only methodology and public post-mortem patterns — no confidential program details or third-party code.
