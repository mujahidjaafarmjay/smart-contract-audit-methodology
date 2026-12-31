# Cross-Chain Bridge & Messaging Audit Checklist (Core 5% Only)

Use this on **every** bridge target (e.g., deBridge, Allbridge, or fresh GitHub upgrade diffs) before reading peripheral helpers.

## Low-Data Git Workflow
```powershell
git clone --depth 1 <repo-url>
# Inspect only what changed in a recent upgrade:
git log -n 5 --stat
```

## The 10 High-ROI Questions (Core 5%)

### 1. Message Authentication & Zero/Default Values
- Can an empty/zero `root`, `proof`, `signature`, `sender`, or `nonce` ever pass verification?
- What is the default mapping return value for an unknown message hash? Can it accidentally match a trusted state?

### 2. Replay Protection & Domain Separation
- Does the signed/hashed message include:
  - `sourceChainId` AND `destinationChainId`?
  - `verifyingContract` / bridge gate address?
  - Unique `nonce` or `submissionId`?
- Can a valid message for Chain B be replayed on Chain C, or re-executed after a revert/upgrade?

### 3. Origin Validation (`msg.sender` vs `originalSender`)
- On the destination chain, does the contract check **both** that the caller is the trusted bridge/relayer **AND** that the source-chain sender is authorized?
- What happens if an attacker calls the bridge's generic `sendMessage()` with arbitrary calldata targeting the bridge itself or a vault?

### 4. Token Decimals, Wrapping & Native Asset Mismatches
- Does the bridge handle tokens with **6 / 8 / 18 decimals** consistently across chains?
- Does `msg.value` vs `ERC20.transferFrom` have any double-crediting or rounding dust issue?
- What about **fee-on-transfer**, **rebasing**, or **missing-return-value** ERC20s (e.g., USDT)?

### 5. Custody vs. Accounting Invariant
- Does `sum(locked/pending amounts) <= token.balanceOf(bridge)` always hold?
- Can a fee calculation round down to `0` on small transfers (allowing free spam/griefing) or round against the protocol?

### 6. Failed Execution & Stuck Funds
- If the destination call reverts (e.g., out of gas, recipient rejects ETH, paused token), is the message permanently bricked or can the user safely retry/refund?
- Can a malicious receiver force a revert to DoS a batch or steal the refund path?

### 7. Signatures & Validator/Claim Quorum
- Are signatures checked for **duplicate signers** (same validator counted twice toward quorum)?
- Is signature malleability (`s` value / `ecrecover` returning `address(0)`) blocked?
- Can an old validator set sign after a rotation?

### 8. Finality & Reorg Assumptions
- Can an action be finalized on the destination before source-chain finality?
- Are timestamps/deadlines checked with consistent boundaries (`<` vs `<=`)?

### 9. Upgrade & Initialization Seams
- Are proxy implementations initialized with `_disableInitializers()`?
- After a storage upgrade, could any new mapping/slot collide with old data or default to an unsafe value?

### 10. Pause / Emergency / Admin Boundaries
- When paused, are both *deposits* and *claims* handled consistently so users aren't unfairly liquidated or permanently locked out?
- Are any "permissionless" helper/relayer functions exploitable with attacker-chosen parameters?

---

## Submission Gate (Protect Your Triage Ratio)
Never submit until all 3 are YES:
1. Affected contract/asset is **in scope** and **halal-compatible**.
2. Breaks a **real invariant** (stolen, locked, misdirected, or forged state).
3. Proven by a minimal, passing **`forge test --match-test ... -vvv` PoC**.
