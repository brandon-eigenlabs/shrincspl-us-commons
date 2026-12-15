---
slug: 10-lean4-kernel-replay-memory
title: Diagnosing and Fixing the 28.46 GiB Lean 4 Kernel WHNF Replay OOM
kind: concept
status: verified
licence: CC-BY-4.0
cites:
  - demoura2021lean4
relations:
  - rel: depends_on
    target: 02-bgs-cc-and-unsenttab60
  - rel: bounds
    target: 06-harvard-bytecode-vm-proofs
---

# Diagnosing and Fixing the `28.46 GiB` Lean 4 Kernel WHNF Replay OOM

In `shrincspl-us`, passing `lake build` locally is necessary but **not sufficient** for acceptance. Official CI runs `scripts/run.py` inside a checksum-pinned Ubuntu 26.04 KVM guest (12 vCPUs, 32 GB VM RAM on `blacksmith-16vcpu-ubuntu-2404`) with Landlock + systemd isolation enforcing a hard **`24 GiB` cgroup memory limit**, `10`-hour timeout, `2` CPUs, and a `1,000`-entry submission policy limit (`verifier/check_submission.py`). After building `.olean` files, the verifier exports all transitive definitions via `lean4export` and replays every proof term single-threaded through Lean `v4.33.1`'s independent kernel checker (`comparator`).

During validation of `S = 2,755` submissions, an otherwise passing build (`lake build` exit `0`, worst single-file compile RSS `9.96 GiB`, `lean4export` `7.07 GiB`) spiked to **`28.46 GiB` RSS** inside `comparator` at `t = 3,312 s`—exceeding the `24 GiB` CI ceiling by `4.46 GiB`!

## 1. Root-Cause Forensics: Three Distinct Memory Hazards

### Hazard 1: `BudCode.foldRow` `1,908×` Kernel WHNF Recomputation (Primary Spike)
In `submission/ShrincsGolfCandidate/Match/BudCode.lean` (lines `58–59` and `129–131`):

```lean
def foldRow (m u V k : Nat) : Nat :=
  ((List.range (3 * m)).map fun a =>
    if a ≤ V then badCnt m a * (cntRow u V k).getD (V - a) 0 else 0).sum

theorem skip_rows : ∀ l < 4, N_SKIP l + ∑ j ∈ Finset.range 3, ... foldRow ... = ... := by
  decide +kernel
```

Because `(cntRow u V k)` appears **inside** the lambda `fun a => ...` mapped over `List.range (3 * m)` (with `3 * m = 159`), Lean's kernel weak-head normal form (WHNF) reducer—which does **not** perform automatic common-subexpression hoisting across lambda applications during `decide +kernel`—re-evaluates the entire 2D bounded-composition DP `cntRow u V k` **`159` times per `(l, j)` pair**! Across `4` layers × `3` values of `j` (`12` terms), a single monolithic `skip_rows` replay executed:

$$4 \times 3 \times 159 = \mathbf{1{,}908\text{ full kernel DP evaluations}}$$

holding all intermediate reduced `Nat`/`List` terms live in one kernel reduction frame inside `comparator`, driving RSS to **`28.46 GiB`**.

### Hazard 2: Monolithic `decide +kernel` Constants in `SkelCorrFts.lean`
In `submission/ShrincsGolfCandidate/Match/SkelCorrFts.lean` (lines `232–247`):
- `theorem bits_ht` verified `4 × 8 = 32` blocks of 128 leaves (`interval_cases l <;> intro b <;> fin_cases b <;> decide +kernel`) inside a single inline `have check` term.
- `theorem bits_fts` similarly bundled `s = 0, 1, 2` (`o < 32` and `32 ≤ o < 64`) into one monolithic constant.
When `comparator` replays a top-level theorem, it retains the entire proof term and its WHNF reduction caches until that constant finishes checking; bundling dozens of heavy kernel `decide` goals into one declaration multiplies peak live heap.

### Hazard 3: `UnsentTab60` Elaboration, `1,000`-Entry Limit & `#925`/`#930` CI Failures
- `Match/UnsentTab60.lean` (matejbester's original `51500e80`, `258 KB` / `4,043` lines of rational convex-hull tables) OOM'd CI during elaboration until yukonautominer (`271e22c9`, PR 903) split it into `UnsentTab60A..D` and jackylee0424 (`6d5b009a`, PR 906) added `set_option Elab.async false` on heavy modules.
- In `#920` (`d333153e`, **promoted**), porting `3e1b5f06`'s VM onto `S = 2,755` pushed the export to `3.50 GB` (peaking right at `24 GiB` with page-cache reclaim over `8h30m`) and reached **`998 / 1,000` entries** under `submission/`.
- **`#925` (`96230b51`) CI Failure (`CodeWMeanThy` exit `139`):** Passed `3,843+` targets locally and in CI, but crashed at `ShrincsGolfCandidate.Match.CodeWMeanThy` (`Lean exited with code 139`). As diagnosed in `#932` (`1770d4f4`), lines 1–652 logged `36` internal simplifier panic messages during `fin_cases c <;> simp [ind]` inside `last_le`.
- **`#930` (`90955dd8`) CI Failure (`import Mathlib.Tactic` exit `255`):** Replacing `n0List` + targeted Mathlib imports in `CodeWMeanThy.lean` with coarse `import Mathlib.Tactic` + `decide +kernel` caused parallel `lake build` inside the `24 GiB` cgroup to fail with **`Lean exited with code 255` across ~24 concurrent modules** (`ULoop`, `SparsePad`, `SignTopStrip`, `J9Coverage92`, etc.).
- **Clean `#932` (`1770d4f4`) Fix & `#937`→`#962` CI Stability (`2026-12-15`):** Retaining `#925`'s targeted Mathlib imports and `n0List` split while replacing `fin_cases c <;> simp [ind]` in `last_le` with four explicit cases (`ind_iff` + `ind_t`) drops simplifier panics from **`36 → 0`** and **passed full Linux CI `Benchmark` (`49480929054`), promoting `1770d4f4` (`19,190 B`) and subsequently `#937` (`38b26240`, `19,062 B`, `18:33:56Z`) onto `master`** (`#935` `49490200238` also passed `Benchmark` and auto-closed). Judge-faithful 2-CPU 24 GiB local checks on `#943` completed in `21,327s` at `23.34 GiB` peak, and `#962` (`18,542 B`) builds cleanly in `3,854` jobs with zero `sorry` (`#print axioms` limited to `propext`, `Classical.choice`, `Quot.sound`). Separately, `#948`, `#954`, and `#953` (`Test PR`) experienced transient runner-infra failures at step `"Start verifier VM"` rather than Lean kernel rejections.

## 2. The `-11.55 GiB` Fix (`28.46 GiB → 16.91 GiB`)

All three hazards are resolved **without modifying a single public theorem signature or emitted image byte**:

1. **Let-hoist `cntRow` in `BudCode.lean` + per-layer split:**
   - Keep `def foldRow` unchanged for downstream compatibility.
   - Define `private def foldRowFast (m u V k : Nat) : Nat := let row := cntRow u V k; ((List.range (3 * m)).map fun a => if a ≤ V then badCnt m a * row.getD (V - a) 0 else 0).sum`.
   - Prove `private theorem foldRowFast_eq : foldRowFast m u V k = foldRow m u V k := rfl` (pure definitional equality, reducing `1,908` DP calls to `12`!).
   - Split `skip_rows` into separate top-level `private theorem skip_rows_fast_0..3` (expanding `∑ j ∈ Finset.range 3` before `decide +kernel`) so `comparator` checks and reclaims each layer independently.
2. **Hoist `SkelCorrFts.lean` inline `decide +kernel` blocks (`bits_ht`, `bits_fts`):**
   - Lift the `4` layers of `bits_ht` (`bits_ht_l0..l3`) and the `s = 0..2` slices of `bits_fts` (`bits_fts_0..2b`) into separate top-level `private theorem`s with explicit signatures, while keeping public `theorem bits_ht` and `theorem bits_fts` unchanged.
3. **Parallel module splitting & dead-file pruning (`96230b51` hygiene):**
   - Split `UnsentTab60` into `13` parallel modules (and split `SgVmBoot` into small chunk modules, as in `8bcbb08b`'s 6-way split).
   - Remove coarse Mathlib imports and prune `16` unreachable legacy `.lean` files, reducing `submission/` from `998` down to **`947` entries (`936` files, `25,770,394 B`)**.

### Verified Memory Measurements (`96230b51`, Lean `v4.33.1`)

| Verification Metric | Pre-Split Baseline | Post-Split Fix (`v2`) | Margin vs. `24 GiB` CI Cap |
|---|---:|---:|---:|
| Pinned `comparator` early replay peak (`t = 3,312 s`) | **`28.46 GiB`** (OOM!) | **`16.91 GiB`** (**`-11.55 GiB`**) | **`7.09 GiB` below cap** |
| `lean4export` peak RSS | `7.07 GiB` | `7.07 GiB` | `16.93 GiB` below cap |
| Worst single-file `lake build` RSS (`KeygenTopOk`) | — | **`9.96 GiB`** | `14.04 GiB` below cap |
| 16-module `replay-probe` sweep | — | Worst `+259.3 MiB` (`SignerCaps`); 14 modules `≤ 0 MiB` | Healthy |
| Policy tree size (`check_submission.py`) | `998 / 1,000` (`d333153e`) | **`947 / 1,000`** (`936` files) | `53` entries spare |

## 3. Design Principles for Future Lean 4 Proof Engineering

- **Never put an unhoisted `O(N^2)` function inside a `List.map` evaluated by `decide +kernel`:** Kernel WHNF reduction does not memoize across lambda bodies—always bind expensive tables in a `let` outside the loop or rewrite to a fast helper with `:= rfl`.
- **One heavy `decide +kernel` per top-level `private theorem` (`set_option Elab.async false`):** Splitting multi-case `interval_cases` / `fin_cases` goals into separate top-level declarations lets `comparator` release per-declaration WHNF caches between constants, while `Elab.async false` avoids heartbeat/elaborator spikes on chunked boot decoders (`kgDecodePart0..5`, `sgDecodePart0..26`).
- **Extract single-iteration loop lemmas so `symRun` `Result` ASTs never unfold inside `omega`:** In symbolic loop proofs (`KgOptNative.lean`, `SgOptRcBoot.lean`), keep `symRun` `Result.toState` rewrites inside a dedicated 1-iteration `step` lemma and close loop-index arithmetic (`omega`) purely on abstract state bounds—preventing `omega` from ingesting huge `BitVec`/`Mem` `Result` ASTs.
- **Avoid coarse `import Mathlib` (`import Mathlib.Tactic`) and eliminate simplifier panics:** Keep targeted `Mathlib` imports (avoiding `#930`'s 24-target `exit 255` cgroup pressure), inspect `lake build` stderr for hidden simplifier panics (`#925`'s `36` panics in `CodeWMeanThy.last_le` fixed cleanly by `#932`'s 4-case split), and prune dead modules early (`947 / 1,000` entries).

## Related Pages
- [02-bgs-cc-and-unsenttab60](02-bgs-cc-and-unsenttab60.md) — `BudCode.skip_rows` and `UnsentTab60` mathematical definitions.
- [06-harvard-bytecode-vm-proofs](06-harvard-bytecode-vm-proofs.md) — Splitting `SgVmBoot` checkpoints across small modules.
- [11-yukon-submission-evolution](11-yukon-submission-evolution.md) — How `271e22c9`, `6d5b009a`, and `96230b51` overcame CI RAM caps.
