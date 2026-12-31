# Case Study #3 — Same-Pool / Self-Transfer Accounting Overwrite (Allbridge Core class, ~$39.5M)

- **Track:** Cross-Chain Bridge / Swap Router
- **Core 5%:** `PoolRouter.sol :: swap(bytes32 srcPool, bytes32 dstPool, uint256 amount)`
- **Broken Assumption:** Developers assumed `srcPool != dstPool`, loaded both structs into memory independently, updated each copy, and wrote `src` then `dst` back to storage. When `srcPool == dstPool`, the second write erased the first decrement.
- **Why Scanners Missed It:** Unit tests only covered swaps between two *different* pools (`POOL_A -> POOL_B`), where conservation held.
- **Economic Invariant That Broke:**
  `invariant_selfSwapPreservesBalance()` / `sum(all pool balances) == constant`
- **Reusable Question:**
  > *"Whenever a function takes two accounts, pools, tokens, or vaults (`src`/`dst`, `from`/`to`, `tokenIn`/`tokenOut`), what happens if I pass the exact same ID for both?"*
- **Executable PoC:** See `foundry-poc-lab` → `test/PoolRouter.t.sol :: test_Exploit_SamePoolSwapInflatesAccounting()`.
