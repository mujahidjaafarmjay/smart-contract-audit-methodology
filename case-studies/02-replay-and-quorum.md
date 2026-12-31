# Case Study #2 — Duplicate Signer Quorum Bypass & Cross-Chain Replay

- **Track:** Cross-Chain Bridge / Messaging
- **Core 5%:** `MultisigBridge.sol :: messageDigest()` and `withdraw()`
- **Broken Assumption:** Developers assumed (1) `v.length >= QUORUM` implies `QUORUM` *distinct* validators signed, and (2) hashing `(recipient, amount, nonce)` uniquely identifies one chain and one deployment.
- **Why Scanners Missed It:** Every signature passes `ecrecover` and `isValidator[signer]`. The flaws are pure protocol/cryptographic logic: no duplicate-signer tracking and missing EIP-712 domain separation (`chainid`, `verifyingContract`).
- **Economic Invariant That Broke:**
  `invariant_quorumRequiresDistinctValidators()` & `invariant_signatureValidOnlyOnIntendedChainAndBridge()`
- **Reusable Question:**
  > *"Are signer addresses enforced strictly unique (e.g., sorted ascending `signer > lastSigner`)? Does the signed hash bind `block.chainid`, `address(this)`, and a unique nonce?"*
- **Executable PoC:** See `foundry-poc-lab` → `test/MultisigBridge.t.sol`.
