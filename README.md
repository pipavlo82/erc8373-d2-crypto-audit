# ERC-8373 D2 — Independent Cryptographic Audit Evidence (2026-11-27)

This public repository preserves the independent, reproducible D2 audit performed by @pipavlo82 and linked from [Ethereum ERCs PR #1932](https://github.com/ethereum/ERCs/pull/1932#issuecomment-7225885550).

**Audited upstream HEAD:** `78c622bf1e008aeffc2f3b1fd1c31a1dfd0b074e`  
**Scope:** reference signature fixtures and registration/transition authorization.  
**Verdict:** available cryptographic fixtures **PASS (scoped)**; reference transition admission **FAIL**; full D2 **HOLD**; production **HOLD**.

## Download and verify

- [Full English evidence ZIP](ERC8373_D2_CRYPTO_AUDIT_20261127_EN.zip) (2,472,207 bytes; 462 archive entries).
- [English audit report](REPORT_EN.md).
- SHA-256, verified before publication:
  `4367b3ccdd030b4e4d57102b52b8649f77060043a241c88d1ca451837e92c17e`.

The English ZIP contains all **459 original archive entries, unchanged byte-for-byte**, plus `REPORT_EN.md`, `README_EN.md`, and `TRANSLATION_MANIFEST_EN.json`. The original manifest remains unchanged, and the translated files have separate hashes. The original archive's SHA-256 is `e8c26cd5e87e849862af2a1534a3cc3f5154f340bb2739f335c01437071115c5`.

## Findings and boundaries

- Four signatures available at the audited HEAD verify under pure ML-DSA-65 / SLH-DSA-SHA2-192s with empty context and exact 32-byte messages, using two independent cryptographic implementations.
- The ML-DSA signature authenticates a recomputed **Nostr event ID**, not the binding digest directly; event content binds to the canonical statement and digest. The other three SLH-DSA signatures use the direct content-address route.
- 68 cryptographic scenarios, 15 physical substitution controls, and repeated/optimized runs are preserved with positive controls.
- Under local test-anchor conditions, the Solidity reference consumer admitted unsigned rotation, caller-supplied substitute key, and revocation without PQ authorization.
- A fifth original SLH genesis signature was added later upstream in `c52846b`. It was **not present in the audited fixture set**, so this archive properly records that historical observation as **UNVERIFIABLE** rather than retrospectively marking PASS.

**Nonclaims:** no full D2 approval, no production audit, no proof of a compromised deployed service, no modification of upstream anchored bytes or historical signatures. Signature verification alone does not authenticate authority transitions.

Reproduction instructions, dependencies, exact source pins, command logs, initial failures, restored controls, and all evidence are inside the archive. See `ATTEMPTS.md`, `D2_NORMATIVE_RECOMMENDATION.md`, `FIXTURE_HASHES.md`, `results/`, and `logs/`.

No private keys are included.
