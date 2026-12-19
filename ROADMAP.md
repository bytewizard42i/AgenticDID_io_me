# AgenticDID Roadmap

> **Stage:** DemoLand / TestWired (kernel `AuthorityProvider` seam backed by `midnight-modules/scoped-grant` v2). See [`BUILD_STAGES.md`](../DIDzMonolith-docs/standards/BUILD_STAGES.md).
> **Last updated:** December 19, 2026.

## Active priorities

| Item | Status | Notes |
|---|---|---|
| Kernel `AuthorityProvider` seam (`scoped-grant` v2) | `passed` | Compiles and passes `@didz/kernel-conformance` via `@didz/adapter-midnight` |
| Ledger 9 re-compilation & verification of `credential-verifier` + `proof-storage` | `open` | Verify target compiler against [Midnight support matrix](https://docs.midnight.network/relnotes/support-matrix) |
| Apply stage-neutral naming rule to `frontend-demoland/` & `demo-proof-of-authority/demoLand/` | `open` | Dec 19 house rule: keep `demoland` only on mock adapters/banners for graduating apps |
| Consolidate salvaged `agentic-did/` vs canonical `protocol/` + `demo-proof-of-authority/` | `open` | Clearly mark/archive older Fi-ecosystem code so newcomers find the canonical path first |
| Review root `AgenticDID_io_me.zip` (63 MB archive) | `decision` | Confirm whether needed in git or belongs in external archive/LFS |
| Clean up tracked `:Zone.Identifier` metadata file | `passed` | `agentic-did/docs/reference/DIDz_Project_Folders_Updated_MAR2026.zip:Zone.Identifier` removed Dec 19, 2026 |

## ZKIR baseline summary (captured Dec 19, 2026)

Measured with `node ../scripts/zkir-baseline.mjs build` (16 circuits, 16 unique digests, ZKIR `2.0`, zero `ec_mul`, zero `transient_hash`):

- **`build/credential-verifier/zkir/` (6 circuits):** 32–408 instructions.
  - Largest: `verifyCredential.zkir` (408 instr, **11 `persistent_hash`**, 16 `constrain_bits`), `verifyDelegation.zkir` (273 instr, 8 `persistent_hash`), `batchVerify.zkir` (271 instr, 8 `persistent_hash`).
  - Prime optimization target for future Compact/ZKIR optimizer passes (high `persistent_hash` density).
- **`build/proof-storage/zkir/` (10 circuits):** 23–205 instructions, 0 hashes.
  - Largest: `verifyProof.zkir` (205 instr), `storeProof.zkir` (199 instr, 19 `constrain_bits`), `setVerifier.zkir` (198 instr), `revokeProof.zkir` (196 instr).

## Related docs

- [`PUNCHLIST.md`](PUNCHLIST.md) — historical punchlist
- [`../DIDzMonolith-docs/ROADMAP.md`](../DIDzMonolith-docs/ROADMAP.md) — monolith-wide roadmap
