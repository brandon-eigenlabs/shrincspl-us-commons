---
slug: 04-octopus-merkle-merging
title: Octopus Multi-Leaf Deduplication, Matched Sparse Trees, Bbo, and Cyclic Folding
kind: concept
status: verified
licence: CC-BY-4.0
cites:
  - aumasson2017gravity
  - bernstein2015sphincs
  - bernstein2019sphincsplus
  - abri2025porsfp
  - ren2026bporsfp
  - ren2026bgscc
relations:
  - rel: depends_on
    target: 01-scoring-and-s2755-frontier
---

# Octopus Multi-Leaf Deduplication, Matched Sparse Trees, `Bbo`, and Cyclic Folding

Gravity-SPHINCS (Aumasson & Endignoux, ePrint `2017/933`) introduced **Octopus** authentication: instead of sending independent Merkle paths for every revealed few-time leaf, sibling hashes shared across multiple active leaves are deduplicated and merged bottom-up in a single multi-leaf sweep. `shrincspl-us` generalizes Octopus along three axes—**matched sparse trees** (`mBits`), **shared-octet DAG merging** (`SmMerge` / `SgMerge` / `Bbo`), and **staggered 3-chain cyclic folding** (`Fold`).

## 1. From Octopus to Matched Sparse Trees (`mBits` & `SparseTree`)

In `shrincspl-us` (`SkelParams.lean`, `Match/SparseTree.lean`, `Match/Machine/SrLazyTree.lean`), sibling pairs in all four hypertree layers (`kind 0..3`) and the few-time top tree (`kind 4`) are mined during keygen/signing so that their low `mBit t d` bits match, stripping those bits from the transmitted authentication stream (`STREAM_BITS = 4,112` bits in `Bind2Codec`):

- **Depth-wise matched bit schedules (`mBits`):**
  - Layer `0`: `[6, 9, 8, 7, 5, 5, 4, 4]` (`512` leaves, `mNonce 0 = 8`)
  - Layer `1`: `[6, 9, 8, 7, 5, 5, 4, 4, 0]` (`992` leaves, `mNonce 1 = 3`)
  - Layer `2`: `[6, 9, 8, 7, 6, 5, 3, 4]` (`512` leaves, `mNonce 2 = 8`)
  - Layer `3`: `[19, 8, 7, 5, 5, 4, 4, 0]` (`412` leaves, `mNonce 3 = 5`; `packed i` holds for `206 ≤ i < 256` with shift override `3` and bias `+24,720`, handled by `CODE_ms_fix`)
  - Few-time top (`kind 4`): `[6, 9, 8, 4, 4]` with 8-bit tip match `mBitTip 4 = 8` and quarter nonce `mNonce 4 = 5`.
- **Single-hash leaves with 7-bit step-field nonces:** Moving from `S = 2,756` (`3e1b5f06`) to `S = 2,755` (`35dcd5a9`) dropped the 4 doubled-leaf hashes (`dblN = [0,0,0,0]`, retiring `HtVerDbl.lean` and saving `4` verification compressions) and packed all five nonces (`< 128`) directly into bits `33..39` of the step field.
- **Lazy collision search (`SrLazyTree`, `NAT_CODE_ms_search`):** Signer search across `msCyc 0..4` (`~210M` cycles/attempt × 26 attempts = `5.46B` cycles) uses lazy candidate lists capped by `mCaps` and `mHalfCap ∈ {15, 17, 24}`, which MUST remain in native `natSgCode` (`~635w` core + `CODE_ms_fix` / `CODE_SG_tip_pad` / inner `CODE_SG_ms_f`).

## 2. Shared Merge Steps (`SmMerge`, `SgMerge`) and `r = 1` Unification

Between the 15-round DAG leaves and the few-time top tree, rounds `1..13` execute **shared 5-of-8 octet merges** (`Match/Machine/SmMerge.lean`, `Match/Machine/SmRun.lean`, `Match/Machine/SgMerge.lean`):
- All `≤ 1,024` round-1 octets reside in a precomputed scratch region at `0xb0000 + 256 * t + 32 * j` (`RowAt` invariant in `FtsOwnerSpec.lean`).
- In `S = 2,755`, round-1 shared merges were added alongside rounds `2..13`. Disassembly audit of `3e1b5f06` + `35dcd5a9` shows that the `r = 1` neighbor formula is the exact half of `r = 2..13` (`stride = 32`: `t0 = s6 & 287`, base `96`, delta `32` vs. `stride = 64`: `t0 = s6 & 63`, base `192`, delta `64`). Unifying `r = 1` into `CODE_smV[40..48]` via a 3-word entry eliminates `35dcd5a9`'s duplicate `CODE_nonce_merge[14..24]`, saving **`-36 to -40 B`** in `verify` at `0` extra cycles.
- In `sign`, splitting `CODE_SG_sm` (`243w`) + `CODE_SG_row` (`53w`) into a `~45–55w` native inner 8-lane hash/reduce kernel and a `~240w` `SgVm` outer dispatch saves **`~350–450 B`** over a naive native port (`d333153e`), while word-aligned `64+56+15` division by `135` saves an additional **`-16 B`** each in `CODE_smV` and `NAT_CODE_sg_sm` (see [09-rv64im-superoptimization-catalog](09-rv64im-superoptimization-catalog.md)).

## 3. Owner-Tree Construction (`Bbo`: `bgs_build_owner`)

`FtsOwnerSpec.lean`, `FtsOwner1.lean`, and `FtsOwner2.lean` specify and prove `CODE_bgs_build_owner` (`bbo`, `265w = 1,060 B` in `35dcd5a9`), which assembles the per-owner top pairs (`TopsAt`, `64 B/owner`; `ownerPairs r = 4` at `r = 0` to leave two initial edge slots for the quarter-nonce search, and `1` pair/owner for `r ≥ 1`):
- Round `14` reads the shared Newton-difference row (`SeedsAt` at `0x611000`, `2,048 × 16 B`).
- Rounds `1..13` read precomputed shared-merge octets from `RowAt`.
- **Hybrid VM split (`f48b7081` pattern):** Keeping only the `~85w` inner climb loop native (`NAT_CODE_bbo_hot`) and moving the `~145w` outer driver (round-14 PRF setup, round-0/1 merge orchestration, round-2..13 row lookup, epilogue) into compressed `SgVm` bytecode saves **`-280 to -330 B`** at a cost of `+300M–450M` signing cycles globally—comfortably paid by tightening `NAT_try_loop` and per-round `ownK` bounds.

## 4. Staggered 3-Chain Cyclic Folding (`Fold`: `run_fold`, `PairBlk`)

Rather than hashing all `htL l` WOTS+C chain tips in a flat leaf hash, `shrincspl-us` folds the `foldA l = htL l - 3` ordinary chain endpoints into the final three **absorbing chains** (`FoldSpec.lean`, `FoldRun.lean`, `SignFold.lean`):
- `RunFoldLow` (`c < foldA l`) executes standard WOTS chains (`htChainM`) and deposits endpoints at `0x1610 + 16 * i` with high-bit mask in `x24` (`EndsIn`).
- `RunFoldHigh` (`c ≥ foldA l`) initializes `foldM l` pair blocks at `pairA p = 0x3600 + 72 * p` (`PairBlk`), absorbing pairs of ordinary chain ends directly into the three staggered chains whenever `FoldOK l v` holds (ruled out by `BudCode.foldBad`).
- **Verification and signing optimizations:**
  - In `verify`, `CODE_run_foldV` (`14..24`) can replace 4 unrolled `ld/sd` pairs (`11w`) with a 4-iteration copy loop (`8w`), saving **`-12 B`** at `+456` verify cycles across all 4 layers.
  - In `sign`, splitting `CODE_run_fold` (`51w` golfed) into a `15w` native inner kernel (`NAT_CODE_fold_hot`) and a `41w` `SgVm` wrapper (`VM_CODE_run_fold`) saves **`-75 to -90 B`** at `+40M–90M` signing cycles.

## Related Pages
- [02-bgs-cc-and-unsenttab60](02-bgs-cc-and-unsenttab60.md) — `CodeW`, `BudCode.foldBad`, and `STREAM_BITS = 4,112`.
- [06-harvard-bytecode-vm-proofs](06-harvard-bytecode-vm-proofs.md) — Splitting `SgMerge`, `Bbo`, and `Fold` across `SgVm` and `natSgCode`.
- [09-rv64im-superoptimization-catalog](09-rv64im-superoptimization-catalog.md) — `div135`, `run_foldV` loop, and `ms_search` subword cuts.
