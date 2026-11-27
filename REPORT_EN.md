# ERC-8373 D2 — Cryptographic Audit

Verified and independently rechecked upstream HEAD:
`78c622bf1e008aeffc2f3b1fd1c31a1dfd0b074e`.
PR: https://github.com/ethereum/ERCs/pull/1932.
D2 proposal: https://github.com/ethereum/ERCs/pull/1932#issuecomment-7223541408.

**Conclusion:** All four available published PQ signatures verify in pure mode with an empty context in two implementations. The D2 wording for the carrier route needs clarification. Full D2 enforcement in the reference consumer remains **HOLD**: three executable witnesses demonstrate missing transition authentication. Nothing was pushed, merged, or deployed; ERC-8404, RVR, and the original fixtures were not modified.

This is a reproducible verification performed by Codex using separate cryptographic implementations, **not** a third-party certification audit or FIPS 140 validation.

## 1. Sources and exact bytes

A clean checkout of `TMerlini/ERCs` at the specified HEAD was used. `SOURCE_PINS.json` records the Git blobs and SHA-256 of all 1,888 tracked files; all bytes matched at the end. Original assets were copied verbatim into `fixtures/`, from which `public-key.bin`, `signature.bin`, `message.bin`, `binding-digest.bin`, and `statement.jcs` were extracted.

The ML-DSA proof was fetched again from
https://api.babyblueviper.com/.well-known/pq-key-binding.json:
HTTP 200, 20,937 bytes, SHA-256
`29eaafd7d84fe1ada918fdae394f40cc639dd947d737710ba2ca7d304c822787`.
Observation time: `2026-11-27T18:18:49.187812+00:00`.
The bytes match the previously saved snapshot; the statement matches the first normative binding vector. Hosted metadata was not treated as proof of signature validity or of an anchor.

| Signature | Published source | Key / signature | Pure, empty context |
|---|---|---|---|
| ML genesis possession | Live JSON, `pq_companion_signature` + `schnorr_event` | 1,952 / 3,309 bytes | PASS, Nostr event ID |
| SLH rotation continuity | `pq-key-binding-v0.rotation.json`, `continuity_signature` | 48 / 16,224 bytes | PASS, rotation digest |
| SLH rotation possession | Same file, `pq_companion_signature` | 48 / 16,224 bytes | PASS, rotation digest |
| SLH revocation authorization | `pq-key-binding-v0.revocation.json`, `pq_authorization` | 48 / 16,224 bytes | PASS, revocation digest |

Complete hashes of keys, signatures, and messages: [FIXTURE_HASHES.md](FIXTURE_HASHES.md) and `fixtures/INDEX.json`. Public keys are preserved in full; there are no private keys.

The claimed original production SLH genesis signature is not present in the pinned assets. The public page https://ai.verticecriativo.pt/quantum returned HTTP 403. Its status is **UNVERIFIABLE**, not an extrapolated PASS from the other three signatures. Claims about mainnet/Bitcoin anchors were not tested in this narrow audit; cryptographic validity does not establish anchor time or authority.

## 2. Direct binding and carrier-bound binding

ML binding content-address:
`7b85c0aef61fdb99ebd7ee391e9bfeec37d9e0d50139fe937d403a50eb6d1997`.
ML signed message, the Nostr event ID:
`14a7335db681753638bc3395afee2c7358ee53ecd15ca523fc0ca38465510445`.

Verifying the same ML signature over the binding digest gives **FAIL** in both implementations. Verifying it over the 32 decoded bytes of the event ID gives **PASS**. These are different application messages, not different signing modes, and not a cryptographic defect.

Python and Node independently recomputed the event ID from
`[0, pubkey, created_at, kind, tags, content]`, the binding SHA-256, and the canonical statement. Kind = 30078. Event content equals `JCS(statement)` exactly; the classical public key equals `statement.secp256k1_pubkey`; the BIP-340 signature was also checked using noble-curves. Carrier specification: [NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md). The canonicalizers were checked here on the actual flat string/integer fixtures; this is not a claim of full RFC 8785 numeric/object conformance.

**Important D2 clarification:** The preimage contains no literal binding content-address in either its content or its tags. It contains the canonical statement, whose digest can be recomputed independently. The phrase “preimage must contain the content address” should be replaced with a precisely defined authenticated association: exact canonical statement bytes or an explicitly defined digest field. Otherwise, the existing ML fixture does not formally satisfy the proposed wording, even though its binding is cryptographically valid.

SLH continuity and possession sign the 32 bytes of
`4fe636a4d0db42061aec75dc07747fdd3be68d0d2985d783e71a0cfa98960028`;
revocation signs
`f01f7087637a7e0cd8d6c7576310ed71401b6cd3abd2b14fb785553934480cc5`.
All three direct verifications are **PASS**. ASCII hexadecimal text and JCS bytes substituted for the digest are rejected. No Nostr carrier has been published for these signatures, and none is needed.

## 3. Mode/context: what was actually established

The audit used `@noble/post-quantum@0.7.1` (Node 22.15.0) against
`dilithium-py==1.5.1` for ML and `SLH-DSA==0.2.5` for SLH (Python 3.12.10,
Windows AMD64). Packages, wheels, lockfile, and hashes were preserved. These are separate algorithm implementations, not two wrappers around the same cryptographic verifier.

The context was explicitly supplied to every pure API as zero-length bytes. Internal verification was also tested against `00 00 || message`: the same signatures were accepted; bare internal verification over `message` rejected them. This is how public pure verification constructs the domain/context input under [FIPS 204 Algorithm 3](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.204.pdf) and [FIPS 205 Algorithm 24](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.205.pdf). HashML-DSA/HashSLH-DSA with SHA-512 do not accept these signatures.

Thus, **the pure/empty verification contract is confirmed**. A signature alone cannot establish the name of the API used to produce it, the actual deployed binary, or whether the signing operation was deterministic or randomized: an equivalent internal API supplied with correctly framed bytes produces the same verification contract. That signing-process provenance is **UNVERIFIABLE**. There is no claim that all possible contexts were exhaustively tested or that the libraries were fully certified. Computing an application SHA-256 content-address does not select the FIPS pre-hash signature mode.

## 4. Negative controls and repeatability

There were 68 unique fixture/test pairs: 4 signatures × 17 controls. The defined normal/repeat/`-O` matrix comprised 340 verification executions (Node normal/repeat; Python normal/repeat/`-O`). Every result matched its expectation, and the cross-implementation acceptance outcomes agreed. Two additional Node runs after the independent digest recomputation was added repeated the same 136 verifications; these are not new scenarios.

The controls covered wrong key/message/signature, missing signature, substitutions of ASCII-hex/JCS message bytes, nonempty contexts (`00`, `ERC-8373`, 255 bytes), an overlong 256-byte context, wrong algorithm, SHA-512 pre-hash, bare/internal framing, and restored positive controls. For a wrong ML algorithm or overlong context, an API may reject the input with an exception instead of returning boolean false: this is **REJECTED_INPUT**, not a crash, a cryptographic false result, or a mutation kill. Raw responses were preserved.

A separate audit-side binding verifier executed 3 positive controls and 15 physical JSON-mutation controls under normal/repeat/`-O`. All were rejected: changed carrier content/timestamp/tags with a recomputed ID, substituted binding digest, detached statement, changed signer, changed `signs` selector, absent/swapped rotation signatures, wrong predecessor, rehashed rotation, missing revocation authorization, wrong revocation target, and rehashed reason. The original positive control was verified for each case. This is a control implemented by the auditor, **not** a check already integrated into the upstream enforcer.

The first audit-side gate incorrectly treated `envelope.by` as a raw public key; positive controls exposed the mistake. Published values are symbolic role selectors. The mapping was repaired in the local audit script, and the initial code/results were preserved in `attempts/`. No signatures, vectors, or cryptographic verification expectations were changed.

## 5. Rotation/revocation enforcement

The unchanged Python checker reproduced cutoff 41/41, rotation 7/7, and revocation 6/6 under normal/repeat/`-O`. It consumes already-prepared binding metadata and `pq_companion.valid`; it is a temporal evaluator with an authentication precondition, not a cryptographic verifier of the supplied envelope bytes.

Five distinct D2 tests were executed twice against a copy of the current Solidity consumer. Three tests establish **unsafe observed behavior**, not security PASS:

| Property | Observed result | Security verdict |
|---|---|---|
| Reject a rotation without PQ authorization | `registerBinding` adds a successor even when companion verifier = false | FAIL |
| Derive the key from an authenticated statement | Caller can supply a different key for the same anchored digest | FAIL |
| Verify revocation statement and PQ authorization | Unrelated owner-anchored digest terminates authority without a PQ signature | FAIL |
| Reject a foreign anchor owner | Reverts `WrongAnchorer` | PASS control |
| Reject a missing revocation anchor | Reverts `NotAnchored` | PASS control |

The anchor registry here is a local test double, not an independently verified blockchain. The witness demonstrates missing PQ-transition verification even under an explicitly supplied owner-anchor precondition. No public deployed gateway was tested, so the findings concern the reference consumer at the exact HEAD.

D2 cannot be closed by valid signatures alone: the format must require authenticated admission before authoritative chain state changes, and the implementation must enforce it. The key must also be resolved from the predecessor/target binding, not from an arbitrary `by` argument.

## 6. Recommendation and reproduction

[D2_NORMATIVE_RECOMMENDATION.md](D2_NORMATIVE_RECOMMENDATION.md) contains an unapplied English candidate requiring author agreement. Pure/empty verification can be proposed for the verified roles and explicitly mapped historical records. The carrier route needs a more precise exact-content binding definition. Unknown historical modes and missing proofs must retain **UNSUPPORTED/UNVERIFIABLE** outcomes, without a “try everything” mode.

Commands run from this directory; exact commands, working directories, UTC start/end times, exit codes, stdout, and stderr are preserved in `logs/*.command.json`, `*.stdout`, and `*.stderr`:

```powershell
python -m venv deps/venv
deps/venv/Scripts/python.exe -m pip install --no-index --find-links deps/wheels dilithium-py==1.5.1 SLH-DSA==0.2.5
node verify_node.mjs
deps/venv/Scripts/python.exe -B verify_python.py
deps/venv/Scripts/python.exe -B -O verify_python.py
deps/venv/Scripts/python.exe -B binding_controls.py
deps/venv/Scripts/python.exe -B -O binding_controls.py
C:/Users/msi/.foundry/bin/forge.exe test --root solidity-lab --match-test test_D2_ -vvv
```

Repeated runs were executed as separate commands; their logs did not overwrite previous failed witnesses. The package includes original snapshots, byte hashes, source pins, negative-control files, and exact dependencies. The earlier evidence ZIP SHA-256
`b46c92a72a0ab24040c58d1b328822758a15746b4a423481407a649e05cc36e5`
was recomputed and retained unchanged. `ATTEMPTS.md` lists discovery/setup failures; they were not counted as PASS.

**Verdicts:** available-signature pure/empty compatibility — PASS;
ML direct route — FAIL (expected); ML carrier route — PASS;
SLH direct available records — PASS; missing SLH genesis / actual signing process / external anchors — UNVERIFIABLE; reference transition admission — FAIL; full D2 and production — HOLD.
