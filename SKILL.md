---
name: smart-contract-audit
description: >-
  Structured workflow for profitable Web3 smart contract auditing and bug bounty
  hunting on CodeHawks, Sherlock, Cantina, and Immunefi. Use when reviewing
  Solidity codebases, hunting Medium/High/Critical bugs, writing Foundry PoCs or
  invariant tests, and drafting judge-ready vulnerability reports.
---

# Smart Contract Audit & Bug Bounty Workflow

## Core Principles (Optimize for Real Payouts)
1. **No unverified findings:** Never submit theoretical or AI-guessed issues. Every Medium/High/Critical finding **must** be proven with a reproducible Foundry PoC (`forge test`). CodeHawks, Sherlock, and Cantina penalize or ban unvalidated AI spam.
2. **Beat the duplicate trap:** Skip obvious style/gas issues and low-effort checks unless explicitly in scope. Prioritize **logic flaws, accounting/rounding errors, state-machine bugs, and cross-contract integration issues**.
3. **Target unique Mediums & Highs:** Consistent non-obvious Medium findings build leaderboard rank and reliable payouts; chasing flashy Criticals with no PoC pays $0.

---

## Step 1: Scoping, Exclude Pattern & Entry-Point Mapping
Before reading line-by-line:
- **Target screening (Halal preference):** Skip lending/borrowing (riba), perpetuals/margin trading, interest-bearing stablecoins, and gambling protocols. Focus on neutral infrastructure (bridges, L1/L2, security/dev tooling, non-interest vaults/contracts). Always confirm current mechanisms in code before auditing.
- **Live Target Gate (never trust aggregators):** Before cloning or auditing any program, verify directly on the **official** platform page: (1) status is **Active** (not Paused), (2) last updated **< 6 months**, (3) **in-scope code** matches toolchain (Solidity/Rust/Go; not deprecated or Web-only), and (4) **no submission fee / Pay-to-Submit / token-burn trap** (check Immunefi's *"Pay to Submit"* section, Cantina deposit rules, HackenProof $5 fee, Solana 1 SOL burn, Wormhole `$W` deposit).
- **Low-data Etherscan-first workflow:** Pull an exact **in-scope address** from the official scope table and read its Core 5% functions (`processMessage`, `verify`, `execute`, `swap`) before cloning any repo (`git clone --depth 1`).
- **Exclude pattern (from `pashov/skills`):** Skip `node_modules/`, `lib/`, `dependencies/`, `artifacts/`, `cache/`, `out/`, `broadcast/`, `coverage/`, `interfaces/`, `mocks/`, `test/`, `*.t.sol`, `*Test*.sol`, `*Mock*.sol`. **Always keep `script/`, `deploy/`, and `*.s.sol`** (constructor args, ownership handoffs, and initial state live there).
- **Entry-Point Classification (from Trail of Bits `entry-point-analyzer`):** Exclude `view`/`pure` functions. List every externally callable **state-changing** function and tag it:
  - **Public (Unrestricted)** — highest attacker priority (pause flags do not make it privileged).
  - **Role-Restricted** — `onlyOwner` / `onlyAdmin` / cross-chain admin (note out-of-scope if program excludes trusted roles).
  - **Contract-Only** — callbacks, hooks, gateway/executor-only paths.
  - **Needs Review** — dynamic/delegatecall/alias-based checks.
- Read the contest `README.md`, `scope`, `known issues`, and `out-of-scope` sections carefully.
- Identify all **in-scope contracts**, **actors/roles**, **entry points**, **external calls/dependencies**, and **value flows** (where tokens enter, sit, and leave).
- List the **core invariants** that must always hold (e.g., `sum(userBalances) <= token.balanceOf(address(this))`, fees cannot exceed payout, deadlined claims behave strictly as specified).
- Document trust assumptions (admin/owner powers, oracles, ERC20 quirks).

## Step 2: Automated First Pass (Fast & Low-Effort)
Run whichever local tools are available:
```bash
forge build
forge test
solhint "src/**/*.sol" # if installed
slither . # if installed
```
Treat scanner outputs strictly as *leads*, never as final findings. Verify every lead against actual protocol logic and invariants.

## Step 3: Deep Manual Review Checklist
Check every in-scope function against these high-value categories:

### A. Accounting, Math & Rounding
- Precision loss / rounding direction (does rounding favor the user or protocol?).
- Divide-before-multiply errors causing zero payouts or lost dust.
- Share inflation / first-depositor attack (ERC-4626 / pool shares).
- Accounting desync between internal tracked balances and actual `balanceOf`.
- Unhandled fee-on-transfer, rebasing, weird decimals (6, 8, 18), or missing-return ERC20s (e.g., USDT).

### B. State Machine, Timing & Lifecycle
- Missing or wrong state transitions (e.g., claiming after deadline, double-claiming, claiming before setup).
- Off-by-one boundary errors (`<` vs `<=`, `>` vs `>=`, `==` timestamps).
- Stuck/locked funds when a parameter is zero, max, or a participant never acts.
- Stale state cached across calls or loops; partial updates on revert/early return.

### C. Access Control, Authorization & Hash/ID Derivation
- Missing modifiers on state-changing or payout functions.
- Incorrect role checks (manager vs owner vs claimant).
- Unprotected initializers / re-initialization.
- Signature malleability, missing nonce/deadline/chainId/verifyingContract (replay attacks).
- **Hash/ID derivation missing a differentiating field** (e.g., `depositId` hash omitting `authorizer`, `msg.sender`, `chainId`, or `token` — causing collisions).

### D. External Calls, Reentrancy & DoS
- CEI (Checks-Effects-Interactions) violations, cross-function or read-only reentrancy.
- Push-based loops over unbounded arrays (gas DoS / griefing).
- Single reverting recipient blocking payouts to all other users (push vs pull pattern).
- Unchecked return values of `transfer` / `call`.
- Arbitrary external call targets or calldata.

### E. Oracles, Flash Loans & Economics
- Spot price manipulation / missing staleness or sequencer checks (Chainlink `updatedAt`, `answeredInRound`, `price > 0`).
- Flash-loanable balances or snapshots used for voting, rewards, or eligibility.
- Griefing attacks where an attacker pays little/nothing to block or steal value.
- Front-running / sandwich opportunities on setup, claim, or reward distribution.

## Step 4: Prove Every Finding with Foundry
Write a minimal, self-contained Foundry test in `test/` showing:
1. Realistic setup matching protocol assumptions (no cheating with `vm.prank(owner)` unless testing an explicit owner-only bug in scope).
2. The exact attack or edge-case sequence.
3. Clear assertions proving broken invariants, stolen funds, locked funds, or wrong payouts.

Run and verify:
```bash
forge test --match-test test_PocName -vvv
```

## Step 5: Judge-Ready Report Template
Use this concise, clear structure for CodeHawks / Sherlock / Cantina / Immunefi:

```markdown
### [S-XX] Clear, specific title stating root cause and impact

**Severity:** High / Medium / Low

**Summary**
1–2 sentences explaining what is wrong and the exact outcome.

**Vulnerability Detail (Root Cause)**
Reference exact file, function, and line numbers. Walk step-by-step through why the bug occurs.

**Impact**
Quantify the damage (funds lost/locked, wrong reward split, DoS, broken core invariant) and who is affected.

**Proof of Concept**
Minimal reproducible Foundry test + exact command to run (`forge test --match-test ... -vvv`) and observed output.

**Recommended Mitigation**
Minimal code diff or clear fix that resolves the root cause without breaking existing invariants.
```
