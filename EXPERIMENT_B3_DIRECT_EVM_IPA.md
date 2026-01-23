# Experiment B3: Direct EVM proof of `evm_verifier` by doing full IPA verification *inside* the circuit (BB-local, opt-in)

## Goal

Enable proving the Noir circuit `noir-megaflavor/circuits/evm-verifier` **directly** with an **EVM-verifiable (keccak transcript) UltraHonk proof**, *without* requiring a `root_wrapper` circuit.

This corresponds to **Option B3** discussed earlier:

- **Today (baseline)**: `evm_verifier` is proved in a *rollup/IPA-accumulating* flavor; its proof is then wrapped by `root_wrapper` into an EVM/keccak proof.
- **B3**: `evm_verifier` is proved directly as an EVM/keccak proof, and any nested IPA claims produced by its internal recursive verification are **fully verified inside the circuit** (so there is nothing to “propagate and later check” via a wrapper).

## High-level design

### Why this is needed

In Barretenberg’s ACIR recursion pipeline, when a circuit contains recursive verification gadgets that output IPA claims/proofs (e.g. Chonk recursion), the ACIR layer currently expects one of two behaviors:

- **Rollup flavor** (`has_ipa_claim=true`): accumulate IPA claims and **propagate** an IPA claim in public inputs (`RollupIO`) to be verified later by a dedicated wrapper (“root rollup”).
- **Non-rollup flavor** (`has_ipa_claim=false`): **reject** any nested IPA claims/proofs (assertion).

For `evm_verifier` proved directly for EVM, we are in the second bucket (non-rollup), but the circuit *still* contains recursive verification that can produce nested IPA claims/proofs.

So B3 requires a third behavior:

- **Non-rollup + experimental**: allow nested IPA claims/proofs and **verify them fully in-circuit** during finalize.

### What changes

We add an **opt-in experimental flag** `--experimental_full_ipa_verification` that:

- keeps all existing behavior unchanged by default
- when enabled (and only supported with `oracle_hash_type=keccak` and `ipa_accumulation=false`), causes the ACIR finalize step to:
  - perform full recursive IPA verification **even for non-root-rollup circuits**
  - keep public inputs in `DefaultIO` shape (pairing accumulator only) so the outer proof remains standard EVM/keccak.

### Separation / safety

- The feature is **off by default**.
- Root-rollup behavior is restored to the original invariant (**exactly 2 nested IPA claims**) — this reverts the earlier A1 relaxation.
- The new behavior is guarded by:
  - a new CLI flag and plumbing into `ProofSystemSettings`
  - runtime validation in `CircuitProve` / `CircuitStats` that rejects unsupported combinations.

## Security / correctness analysis

### What security property is being enforced

Recursive Honk/Chonk verification splits into:

- in-circuit verification of the “Honk” part (challenges, relations, etc.)
- a polynomial commitment opening proof component (IPA) that must also be validated

The nested IPA claim/proof is **cryptographically binding** to the inner proof transcript/commitments. If we do not check it, we risk accepting invalid inner proofs (soundness break).

Under B3, we ensure soundness by adding **full recursive IPA verification constraints inside the circuit**. This is the same security goal previously achieved by pushing the IPA claim to public outputs and verifying it in a wrapper.

### Security impact vs baseline

- **Soundness**: preserved, assuming the in-circuit IPA verification gadget is correct (it is already used in root-rollup verification paths).
- **Zero-knowledge**: preserved for the outer proof (still using the ZK EVM/keccak flavor unless `--disable_zk` is explicitly set).
- **Attack surface**: slightly increased because we introduce a new code path (guarded as experimental). The underlying primitives are not new; we are reusing existing `full_verify_recursive` logic.

### Practical risk notes

- This increases circuit size and proving time of `evm_verifier` (it now embeds full IPA verification). That’s expected; the wrapper is removed, but we are not “deleting work,” we are **moving where the IPA verification happens**.
- Because this is enabled only via a flag, it does not affect existing production modes unless intentionally used.

## Implementation details

### User-visible interface

New CLI flag:

- `--experimental_full_ipa_verification`

Intended usage for B3:

- `bb write_vk --verifier_target evm --experimental_full_ipa_verification ...`
- `bb prove --verifier_target evm --experimental_full_ipa_verification ...`

Validation enforced in bbapi:

- must be `oracle_hash_type=keccak` (e.g. via `--verifier_target evm`)
- must NOT use `--ipa_accumulation`

### Code changes (files)

#### B3 plumbing and behavior

- `deps/aztec-packages/barretenberg/cpp/src/barretenberg/api/api.hpp`
  - add `Flags::experimental_full_ipa_verification`
- `deps/aztec-packages/barretenberg/cpp/src/barretenberg/bb/cli.cpp`
  - add `--experimental_full_ipa_verification` flag to relevant subcommands
- `deps/aztec-packages/barretenberg/cpp/src/barretenberg/bbapi/bbapi_shared.hpp`
  - extend `ProofSystemSettings` with `experimental_full_ipa_verification`
- `deps/aztec-packages/barretenberg/cpp/src/barretenberg/api/api_ultra_honk.cpp`
  - map CLI flags → `ProofSystemSettings`
- `deps/aztec-packages/barretenberg/cpp/src/barretenberg/bbapi/bbapi_ultra_honk.cpp`
  - propagate settings into `ProgramMetadata`
  - enforce validation in `CircuitProve` / `CircuitStats`
  - ensure VK computation also uses the same metadata
- `deps/aztec-packages/barretenberg/cpp/src/barretenberg/dsl/acir_format/acir_format.hpp`
  - extend `ProgramMetadata` with `experimental_full_ipa_verification`
- `deps/aztec-packages/barretenberg/cpp/src/barretenberg/dsl/acir_format/acir_format.cpp`
  - pass metadata flag into recursion-output finalize
- `deps/aztec-packages/barretenberg/cpp/src/barretenberg/dsl/acir_format/recursion_constraint_output.hpp`
  - extend `finalize(...)` signature with the experimental flag
  - add a private experimental IPA verification entrypoint
- `deps/aztec-packages/barretenberg/cpp/src/barretenberg/dsl/acir_format/recursion_constraint_output.cpp`
  - restore root-rollup IPA invariant (**2 claims**) and add
    `perform_full_IPA_verification_experimental` for non-rollup circuits

#### Reverting A1 behavior (binary change)

- `deps/aztec-packages/barretenberg/cpp/src/barretenberg/dsl/acir_format/recursion_constraint.cpp`
  - restore: `Root rollup must accumulate two IPA proofs.`
- `deps/aztec-packages/barretenberg/cpp/src/barretenberg/dsl/acir_format/recursion_constraint_output.cpp`
  - restore: `Root rollup must have two nested IPA claims.`

#### Pipeline adjustment (optional but applied for convenience)

- `noir-megaflavor/Makefile`
  - update `paired-evm-proof-direct` to use:
    - `--verifier_target evm`
    - `--experimental_full_ipa_verification`
    - no `--oracle_hash poseidon2`, no `--ipa_accumulation`, no `--disable_zk`

## How to build the binary (local)

This rebuilds the existing binary location:

- `/Users/jaeheelee/work/private-transfer/deps/aztec-packages/barretenberg/cpp/build/bin/bb`

Command:

```bash
cmake --build "/Users/jaeheelee/work/private-transfer/deps/aztec-packages/barretenberg/cpp/build" --target bb -j 8
```

## What to measure (concrete checklist)

### 1) Prover wall-clock: wrapper baseline vs B3-direct

Run the same parameter set (e.g. N=1 B=1 I=1 O=1) for both modes and compare the **bb bench output lines** emitted by `--print_bench`.

- **Baseline (wrapper)**:
  - `make paired-e2e EVM_MODE=wrapper` (or default)
  - capture:
    - `UltraHonkAPI::prove` timing for wrapper proof generation (this is your current “wrapper time” focus)
    - any lines indicating transcript/hash work
- **B3 (direct)**:
  - `make paired-e2e EVM_MODE=direct`
  - capture:
    - `UltraHonkAPI::prove` timing for direct `evm_verifier` EVM proof
    - look for additional time in IPA verification-related phases (expected)

**Success criteria (time)**:

- Primary: total end-to-end time decreases (wrapper removed) OR becomes operationally simpler if time is comparable.
- Secondary: if time increases, quantify by how much; B3 only “wins” if wrapper removal offsets the extra in-circuit IPA verification.

### 2) Circuit size impact

Compare gate counts for:

- wrapper mode circuits (root wrapper)
- direct mode circuit (`evm_verifier`) with experimental flag

Commands (examples):

```bash
bb gates --verifier_target evm --experimental_full_ipa_verification -b target-gen/evm_verifier.json
bb gates --verifier_target evm -b target-gen/root_wrapper.json
```

**Artifacts to inspect**:

- `gates` JSON output (circuit_size, acir_opcodes, optionally gates_per_opcode)

**Success criteria (size)**:

- Direct `evm_verifier` gate count should be noticeably larger than without experimental flag (expected).
- Total “system complexity” (number of circuits, VKs, contracts) should reduce (wrapper eliminated).

### 3) On-chain gas cost: baseline vs B3-direct

Run Foundry tests for both modes and compare:

- deployment gas (if measured)
- `verify` call gas

**Artifacts**:

- `noir-megaflavor/contracts/` test outputs (baseline)
- `noir-megaflavor/contracts-direct/` test outputs (direct)

**Success criteria (gas)**:

- Expectation: **similar gas** to today’s wrapper EVM proof verification (both are “EVM/keccak UltraHonk verifiers”).
- If gas is materially higher, investigate if proof size / VK size changed significantly due to the larger circuit.

### 4) Functional correctness (must-pass)

- `forge test` passes for both modes.
- `bb verify` passes natively for produced proof/vk pairs (optional confidence check).

### 5) Regression guardrails

- Ensure non-experimental flows are unchanged:
  - `bb prove --verifier_target evm ...` without the experimental flag should behave exactly as before.
  - rollup/root-rollup paths must still require **2 IPA claims** (A1 should fail again, intentionally).

## Results (performed locally; N=1 B=1 I=1 O=1)

These runs were executed after implementing the changes in this document, using:

- `deps/aztec-packages/barretenberg/cpp/build/bin/bb`

### Direct (B3): `make paired-test-direct N=1 B=1 I=1 O=1 EVM_MODE=direct`

- **Prover (EVM/keccak) benchmark total**: ~117.45s (from `--print_bench` “Total: … seconds”)
- **On-chain verification gas**: **2,950,672**
- **Proof size**: **12,096 bytes**
- **Public inputs**: **5 actual**

### Wrapper baseline: `make paired-test N=1 B=1 I=1 O=1 EVM_MODE=wrapper`

- **Prover (EVM/keccak) benchmark total**: ~113.17s (from `--print_bench` “Total: … seconds”)
- **On-chain verification gas**: **2,957,654**
- **Proof size**: **12,096 bytes**
- **Public inputs**: **10 actual** (excluding pairing points)

### Delta (Direct - Wrapper)

- **Proving time**: ~+4.28s (direct slightly slower in this config/run)
- **Gas**: **-6,982 gas** (direct slightly cheaper)

## UNSAFE benchmark-only ceiling test (2b intuition aid)

To estimate the *best-case* proving-time impact of “not doing IPA verification as circuit constraints” (a rough proxy
for 2b’s motivation), we added a **NOT SOUND** flag:

- `--experimental_skip_nested_ipa_verification`

This mode allows non-rollup circuits to carry nested IPA claims/proofs **but does not verify them**. The resulting EVM
proof is therefore **not sound** w.r.t. the inner proof system; it is only useful to gauge an optimistic time ceiling.

### Measured (N=1 B=1 I=1 O=1, direct EVM proof of `evm_verifier`)

- **EVM-proof step benchmark total**: **~22.57s**
- **Outer proof verifies natively**: yes (as expected; outer verifier does not know about the skipped IPA checks)

This suggests that, if 2b can be engineered so that IPA checking happens “outside” circuit constraints without pushing
it to EVM (i.e. without 2a), then sub-100s is plausible from a pure prover-cost perspective.

## Important follow-up (current behavior)

After additional refactoring to remove a linter-reported signature mismatch, we confirmed:

- `evm_verifier` with `--experimental_full_ipa_verification` has **exactly 1 nested IPA claim** at circuit build time.
- Attempting to enforce **full in-circuit IPA verification** for that single nested IPA claim currently results in **proofs that fail native + EVM verification** (e.g. `ShpleminiFailed()` on-chain).

This indicates the “single nested IPA claim” produced by the current recursion-constraint path is **not directly satisfiable** under the in-circuit verification gadget as wired today, and B3 in its strict form likely requires a deeper BB-side change (e.g. change how the recursion opcode exposes/constrains the IPA proof data for the single-claim case, rather than just enabling a finalize-time check).

## Expected outcomes / interpretation guide

- If direct mode is *slower* but gas is similar:
  - you have primarily traded “wrapper circuit proving cost” for “bigger direct circuit cost.”
  - B3 may still be attractive if it simplifies architecture and reduces operational complexity.
- If direct mode is *faster* and gas is similar:
  - B3 is a strong win; proceed to clean up and consider promoting out of “experimental.”

## Secure 2b (what it would actually entail)

You asked for a “secure 2b” path (ZK required, HW fixed) that meaningfully reduces wrapper proving time.

### First: why “secure 2b” is hard in this architecture

In our current recursion stack:

- `ChonkRecursiveVerifier` / `GoblinRecursiveVerifier` produces **deferred verification data**:
  - **BN254 pairing points** (verified on L1 via `ecPairing` precompile)
  - **Grumpkin IPA opening claim + IPA proof** (accumulated across rollup levels, then verified **in-circuit** at the root rollup)

This split is visible in code comments:

- `stdlib/chonk_verifier/chonk_recursive_verifier.hpp` (IPA is deferred, *not* verified here)
- `stdlib/goblin_verifier/goblin_recursive_verifier.hpp` (pairing points vs IPA claim responsibilities)
- `dsl/acir_format/recursion_constraint_output.cpp` (root rollup performs `IPA::full_verify_recursive` in-circuit)

The reason the wrapper/root-rollup is expensive is precisely that **Grumpkin IPA verification is being done as circuit
constraints** (lots of ECC constraints) instead of being handled by a cheap on-chain precompile.

### The only credible “secure 2b” lever

To remove that in-circuit IPA verification cost *without breaking soundness*, the IPA portion must be replaced by an
EVM-friendly deferred check that can be validated cheaply on-chain.

In practice that means:

- **Stop using Grumpkin IPA** as the deferred opening check for ECCVM, and instead
- **defer an EVM-friendly opening check**, i.e. something reducible to **BN254 pairing points** (KZG-style checks),
  so L1 can validate it using existing precompiles.

There are only two ways this can happen securely:

1. **Change ECCVM’s PCS/opening proof to BN254/KZG** (or another pairing-friendly scheme), so the “opening correctness”
   can be deferred as BN254 pairing points and verified on L1.
2. **Prove (in some other succinct way) that the IPA opening is valid** and defer *that* proof to L1 in pairing form.
   (This tends to reintroduce expensive in-circuit work or adds another proof to verify on-chain.)

### Why this could reduce wrapper proving time

If the Grumpkin IPA work is removed from the circuit, then:

- root rollup/root wrapper circuits can stop creating the large constraint system for `IPA::full_verify_recursive`
- the EVM/keccak proof of the wrapper would become much smaller/faster to prove

Our UNSAFE ceiling experiment (`--experimental_skip_nested_ipa_verification`) strongly suggests this is where most of
the wall time is hiding (it drops the direct `evm_verifier` EVM-proof step to ~22s). Secure 2b is essentially about
getting a *secure* version of that effect by moving the opening check to L1-friendly pairing checks.

### Engineering work items for secure 2b

This is a protocol/backend project. A concrete, staged plan:

- **Stage A (design + plumbing)**
  - Define a new “deferred opening check” type that is **BN254 pairing-point based** (KZG-style).
  - Extend the Goblin/Chonk recursion outputs so they can carry this new deferred check instead of the Grumpkin IPA
    claim/proof.
  - Extend Rollup IO / public input conventions to include the additional pairing points.
  - Extend Solidity verifier generation to verify the additional pairing points on-chain.

- **Stage B (cryptographic change)**
  - Modify ECCVM recursion to produce an opening proof that is pairing-friendly (BN254/KZG), or otherwise produce
    BN254 pairing points that are soundly equivalent to “the opening claim is valid”.
  - Remove the need for `OpeningClaim<grumpkin>` and `ipa_proof` in the recursive path (or gate them behind a flag).

- **Stage C (bench + validate)**
  - Bench wrapper proof time and verify gas.
  - Validate that the soundness story holds (the deferred pairing checks fully cover what IPA used to cover).

### What I’m starting to implement now

As a first step, we will add an **explicit secure-2b experimental flag** and scaffolding for a pairing-based deferred
opening-check mode. This will initially be **non-functional (hard-abort)** until the ECCVM/Translator side is actually
producing the correct deferred BN254 pairing checks.

### Major feasibility blocker discovered (important)

ECCVM is not “BN254-fr based”. It is currently defined over **Grumpkin**:

- `ECCVMFlavor::Curve = curve::Grumpkin`
- `ECCVMFlavor::PCS = IPA<Curve>`
- `Grumpkin::ScalarField = bb::fq` and `Grumpkin::BaseField = bb::fr` (they are swapped vs bn254 naming)
  - see `ecc/curves/grumpkin/grumpkin.hpp`

This matters because **pairing-friendly PCS (KZG)** requires:

- polynomial field = curve scalar field, and
- an EVM-precompile-friendly pairing curve (BN254 on Ethereum uses **Fr** as scalar field)

So a “simple swap IPA→KZG” is not available:

- KZG-on-BN254 uses **Fr**, but ECCVM is over **fq**
- there is no BN254 pairing precompile for a curve whose scalar field is **fq**

Therefore, a secure 2b is likely to require one of:

- a redesign of ECCVM to live over a pairing-friendly curve whose scalar field is EVM-precompile-available, or
- a new proof-bridging mechanism that converts the Grumpkin IPA statement into BN254 pairing checks (itself a nontrivial
  protocol)

This is why, for now, the secure-2b flag is implemented as scaffolding only.

## Practical “single-digit improvement” (secure, available now): avoid double VK computation

Independently of secure 2b, we can reduce wrapper pipeline wall time **without changing security** by avoiding the
separate `write_vk` step immediately followed by `prove`.

`bb prove --write_vk ...` writes `vk`/`vk_hash` into the same output directory as the proof, so calling `write_vk`
as a separate command is redundant and causes an extra circuit/proving-key construction pass.

We updated `noir-megaflavor/Makefile` to:

- use `bb prove --write_vk` for:
  - `paired-rollup-proof`
  - `paired-evm-proof`
  - `paired-evm-proof-direct`
- and to point `write_solidity_verifier -k` at the `vk` file emitted by `prove`.

Expected effect:

- **Prover time**: improves end-to-end pipeline wall time for the wrapper/direct stages (saves one “vk compute” pass).
- **Gas**: unchanged.

