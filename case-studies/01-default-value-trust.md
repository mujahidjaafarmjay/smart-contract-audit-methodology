# Case Study #1 — Default / Zero-Value Trust Root Acceptance (Nomad Bridge class, ~$190M)

- **Track:** Cross-Chain Bridge / Messaging
- **Core 5%:** `Replica.sol :: process(bytes _message)` and `initialize(...)` / `confirmAt[bytes32]`
- **Broken Assumption:** Developers assumed `confirmAt[bytes32(0)]` would never represent a valid, proven root. After an upgrade/initialization, `bytes32(0)` was set as a trusted `committedRoot` — matching Solidity's default mapping value for *every unproven message*.
- **Why Scanners Missed It:** Each individual line looked syntactically valid (`if (confirmAt[root] != 0)`). The vulnerability lived at the intersection of initialization state, Solidity default zero values, and proof verification.
- **Economic Invariant That Broke:**
  `invariant_unprovenMessageCannotExecute()` — no message that was never validly committed on the source chain may return `true` from `acceptableRoot()` or release custody funds.
- **Reusable Question:**
  > *"What happens if a key input — root, nonce, signature, chainId, sender, token address, or mapping lookup — is `0`, empty bytes `""`, or uninitialized during/after an upgrade?"*
- **Executable PoC:** See `foundry-poc-lab` → `test/NomadBridge.t.sol :: test_Exploit_UnprovenFakeMessageDrainsBridge()`.
