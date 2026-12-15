---
slug: 02-bgs-cc-and-unsenttab60
title: BGS-CC Guarded DAGs, SmallCw, BudCode DP, UnsentTab60, and Bind2Codec
kind: concept
status: verified
licence: CC-BY-4.0
cites:
  - bos1992provably
  - aumasson2017gravity
  - perin2021wotscs
  - kudinov2021wotsplus
  - huelsing2022recovering
  - huelsing2022sphincsplusc
  - zhang2022sphincsalpha
  - zhang2023revisiting
  - abri2025porsfp
  - qin2025cedrus
  - ren2026bporsfp
  - wang2026bporscbfp
  - ren2026bgscc
relations:
  - rel: depends_on
    target: 01-scoring-and-s2755-frontier
  - rel: extends
    target: 04-octopus-merkle-merging
---

# BGS-CC Guarded DAGs, `SmallCw`, `BudCode` DP, `UnsentTab60`, and `Bind2Codec`

The `S = 2,755` byte scheme (`51500e80` / `271e22c9` / `6d5b009a`, commit `35dcd5a9`) achieves stateless 127-bit strong unforgeability at $2^{40}$ signing queries by combining a 15-round weighted few-time DAG (`CodeW` / `BGS`), a 4-layer unbalanced matched hypertree (`htN = [512, 992, 512, 412]`), rational convex-hull exponential-moment certificates (`UnsentTab60`), and a zero-slack canonical mixed-radix bijection (`Bind2Codec`).

## 1. Surpassing PORS+FP, BPORS-C+BFP, and BGS-CC

Recent stateless few-time signature (FTS) literature progressed through four major compression steps:
1. **PORS+FP** (Abri & Katz, ePrint `2025/2069`): rejection sampling ("forced pruning") on FTS paths to shrink authentication paths.
2. **CEDRUS** (Qin, Sun & Zheng, ePrint `2025/2236`): inhomogeneous hypertree layer heights and alternating WOTS chain geometries.
3. **BPORS+FP** (Ren, Zhang & Yu, ePrint `2026/1328`) and **BPORS-C+BFP** (Wang et al., ePrint `2026/2374`): bucket thinning of FTS child keys plus FTS leaf hash chains with constant-sum constraints and blockwise forced pruning.
4. **BGS-CC** (Ren & Yu, ePrint `2026/2502`): guarded sharing in a directed acyclic graph (DAG) model (achieving `2,228 B` at $Q = 2^{24}$).

`shrincspl-us` (`35dcd5a9`) deploys and extends this entire stack simultaneously at the much harder $Q = 2^{40}$ lifetime:
- **15-round weighted DAG (`CodeW`, `CodeWSmall`, `DigCw`):** Uses route-dependent round-0 owner counts $U \in \{16, 32, 64\}$ (bucket thinning), non-uniform round weight tables (`wt0`, `wt1`, `wtM`, `wt14` compiled into four 256-byte monotone inverse-CDF tables `r0Bytes`, `r1Bytes`, `r14Bytes`, `mtBytes`), and a guard step-1 radix `HI_1 = 143` (`STEP1_RADIX = 143 · 2^121`).
- **`SmallCw` (`CodeWSmall.lean` / `DigCw.lean`):** Formalizes load-0 and load-1 weighted-middle pair bounds (`CodeW.PairSmall.one_owner`: at loads 0 and 1, a single signature covers only its own path, so there are no pairs of distinct covered paths for `roundL r ∈ {3, 4}`). At runtime, `CODE_unrank_cw` unranks the four bounded-composition codeword blocks with capacities `[5,6,8,8]/8`, `[6,7,7,4]/9`, `[8,8,6]/9`, and `[9,12,19]/19` (currently stored as 14 byte-valued `< 48` DP tables in `roBytes[832..1280]`).
- **Shared octets (`smMasked`, `SmMerge`, `SgMerge`):** Rounds `1..13` share 5-of-8 merged octets (`smGroup`, up to `1,024` round-1 octets stored at `0xb0000`), paired with a Newton-difference PRF for round 14 (`CODE_SG_seed_d`) and matched sparse trees (`mBits`, `mBitTip 4 = 8`) with `r = 0` quarter nonces (`mNonce 4 = 5`) and `r = 1` shared merges.
- **Unbalanced 4-layer hypertree (`SkelParams.lean`):** `htN = [512, 992, 512, 412]` with alternating constant-sum WOTS+C geometries `(htL, htW, htV) = (21, 54, 440)` on layers `0, 2` and `(22, 43, 399)` on layers `1, 3`.

## 2. `BudCode` DP: Counting Acceptable WOTS+C and Folded Words

`Match/BudCode.lean` proves exact combinatorial counts linking the WOTS+C unranking bijection (`unrankWots_bij`) to the subset of words accepted by the signer (`skipOK`):
- A word $v$ passes `skipOK l v` iff it contains at most 2 maximum-height digits (`v.count (htW l - 1) ≤ 2`) **and** satisfies `Fold.FoldOK l v` (no staggered 3-chain cyclic-folding collision).
- `cntRow` computes bounded-composition counts via 1D dynamic programming, and `foldRow` convolves `badCnt` (invalid 3-chain triples under `foldBad`) against `cntRow`.
- `BudCode.skip_rows` proves the exact identity matching `N_SKIP l` (`3,569,210,134,062,878,588,652,699,579,049,221` on layers `0, 2`; `3,269,656,894,528,854,493,300,944,412,468,903` on layers `1, 3`) out of `N_HTX l` (`3,595,941,603,976,085,338,766,798,909,786,625` / `3,314,937,321,959,258,818,499,682,779,276,580`), and `carry_room` verifies `K_HIT_144 * htCarryT l * N_HTX l ≤ 2^144` (`K_HIT_144 = floor(2^24 / 135) = 124,275`, `htCarryT = [49902, 54132, 49902, 54132]`).

## 3. `UnsentTab60`: 4-Layer Exponential-Moment Convex Hulls

Because `BUDGET_KEYGEN = 395,263` and `BUDGET_SIGN = 3,744,996` are **exponential-moment** bounds at `λ = 16` (`E[2^(16 · N_P / B_P)] ≤ 2^16`) rather than mean bounds, the proof (`Match/CostMart.lean`, `Match/Next60Num.lean`, `Match/UnsentTab60.lean`, `Match/UnsentBud60Main.lean`) tracks stopped-list martingales across all four hypertree layers and three FTS route classes (`i ∈ {0, 1, 2, 4, 5, 6}` plus top layer `3` and keygen `XK`):
- `UnsentTab60` encodes **4,043 lines (~258 KB)** of exact integer rational-hull upper bounds (`M = 2^33` reserve in units of $2^{-64}$ for short lists and twins; `limit i`, `topLimit`, `keyLimit`, `pays`, `pays3`, `sq60`, `row60`), certifying `394,457 / 395,263` (`0.20%` slack) for keygen and `3,738,205 / 3,744,996` (`0.18%` slack) for signing.
- Because the monolithic file exhausted CI compilation memory, `271e22c9` (PR 903) split `UnsentTab60` into `UnsentTab60A..D`, and `96230b51` expanded the split to 13 parallel modules (see [10-lean4-kernel-replay-memory](10-lean4-kernel-replay-memory.md)).

## 4. `Bind2Codec`: Exact 22,040-Bit Bijective Packing

Strong unforgeability requires rejecting any alternate encoding or nonzero unused bit (`Bind2Codec.lean: encode_decode`). Every accepted `S = 2,755` byte (`22,040`-bit) signature has a unique canonical bit layout verified by `Bind2.offs`:

| Region | Bit Offset (`[lo, hi)`) | Width (Bits) | Contents |
|---|---:|---:|---|
| Chain & Merkle low payloads | `0 .. 15,960` | `15,960` | Raw 120/121-bit low parts of chains and nodes |
| Matched sparse-tree stream | `15,960 .. 20,072` | `4,112` | `STREAM_BITS` (`mBits` matched sibling suffixes, `mBitTip 4 = 8`) |
| High 4 salt bits (`OFF_BIT` gap) | `20,072 .. 20,076` | `4` | Low nibble of byte `2,509` (replaces `S=2756`'s `OFF_BIT` flag) |
| `auth0Rem` low carry bits | `20,076 .. 20,496` | `420` | `4 × 105` bits (`AUTH0_LO = 105`, unaligned extraction) |
| `authTopRem` low bits | `20,496 .. 20,576` | `80` | Low 80 bits of `authTopRem` |
| Salt low bits | `20,576 .. 20,664` | `88` | Remaining 88 of `SALT_BITS = 92` |
| `mid` field | `20,664 .. 20,792` | `128` | 128-bit message/randomizer middle state (adjacent to `small`) |
| `small` mixed-radix suffix (`FracCodec`) | `20,792 .. 22,040` | `1,248` (`156 B`) | 185 digits packed via `FracCodec` (`1247.9937` bits; **`0.0063`-bit slack**) |

The 185 radices of `smallRad` (`headRad` + `N_CHAINS` + `N_MERKLE`) are:
- 4 zeroed counters `[1, 1, 1, 1]` (`htMaxCtr = 1`, zero sent counters);
- 5 tree nonces `[8, 3, 8, 5, 5]` (`mNonce 0..4`);
- `AUTH_TOP_HI = 524` and 4 sibling high radices `[89, 82, 89, 82]`;
- 5-bit chain bit-120 vector (`32`), 1 unit slot (`1`), guard high digit `HI_1 = 143`, and `168` digits of radix `HI_A = 135`.

Because `encode_decode` requires only a canonical bijection on `(mid, small)`, the 40-limb big-integer `FracCodec` implementation can be replaced in-place by an absorbed-state 64-bit rANS codec (see [05-lead-absorbed-state-rans](05-lead-absorbed-state-rans.md)) without altering `J9`, `CodeW`, or `UnsentTab60`.

## Related Pages
- [01-scoring-and-s2755-frontier](01-scoring-and-s2755-frontier.md) — Why `smallRad` (`0.0063` b), `J9Bill`, and `UnsentTab60` block `S = 2,754`.
- [03-wots-plus-c-grinding](03-wots-plus-c-grinding.md) — Zero-counter WOTS+C grinding and `mTop` top-pair replacement.
- [04-octopus-merkle-merging](04-octopus-merkle-merging.md) — Sparse matched trees, `SmMerge`, `Bbo`, and `Fold`.
- [10-lean4-kernel-replay-memory](10-lean4-kernel-replay-memory.md) — `BudCode.foldRow` and `UnsentTab60` replay RSS bottlenecks.
