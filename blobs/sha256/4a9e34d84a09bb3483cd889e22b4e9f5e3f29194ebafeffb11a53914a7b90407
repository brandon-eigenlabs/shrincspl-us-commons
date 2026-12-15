---
slug: 11-yukon-submission-evolution
title: "Yukon Submission Evolution: From SPHINCS+/SHRINCS Origins to S = 2,755, A < 19,286 B"
kind: lineage
status: verified
licence: CC-BY-4.0
cites:
  - bernstein2019sphincsplus
  - aumasson2017gravity
  - huelsing2022sphincsplusc
  - kudinov2025shrincs
  - qin2025cedrus
  - ren2026bgscc
relations:
  - rel: depends_on
    target: 01-scoring-and-s2755-frontier
  - rel: extends
    target: 02-bgs-cc-and-unsenttab60
  - rel: extends
    target: 06-harvard-bytecode-vm-proofs
---

# Yukon Submission Evolution: From SPHINCS+/SHRINCS Origins to `S = 2,755`, `A < 19,286 B`

Across **875+ total Yukon submissions** (`241+` promoted milestones recorded in `Layr-Labs/shrincs.golf` git history), solvers compressed formally verified stateless hash-based signatures by more than **`52%` in signature size** (`5,776 B → 2,755 B`) while simultaneously driving the combined three-program RV64IM footprint `A` down from **`483,956 B`** (lookup-table peak) and **`39,684 B`** (first accepted `S = 2,755`) to **`19,286 B`** (`96230b51`), with verified pathways below **`18,550 B`**.

## 1. Four Eras of the `shrincspl-us` Pareto Frontier

### Era 0: Literature Motivation (`SPHINCS+` → `SHRINCS` / `SHRIMPS` → Stateless `shrincspl-us`)
The benchmark (`Layr-Labs/shrincs.golf`, `shrincspl.us`) took inspiration from Bitcoin post-quantum signature proposals—specifically `SPHINCS+` / SLH-DSA (`7,856 B` at 128-bit security) and hybrid stateful-plus-stateless designs such as **SHRINCS** (Kudinov & Nick, ePrint `2025/2203`) and **SHRIMPS** (Nick, 2026)—and isolated the harder **purely stateless** verification problem (`LIFETIME = 2^40`, `SECURITY_BITS = 127`, `C ≤ 200·S`, `5024·N_v ≤ 4121·S`, Lean 4 kernel-verified RV64IM binaries).

### Era 1: Early Cryptographic Compression (`5,776 B → 2,899 B`)
Early promoted submissions (`git` history of `Layr-Labs/shrincs.golf`) rapidly replaced baseline FORS + W-OTS+ with Octopus path deduplication, constant-sum WOTS+C, and progressively tighter unbalanced hypertrees:

| Git Commit | Submission UUID | Signature `S` (B) | Program `A` (B) | Verify Cap `C` | Architectural Milestone |
|---|---|---:|---:|---:|---|
| `1d01f73d` | `05337caf` | `5,776` | `11,532` | `1,155,200` | Initial accepted baseline |
| `dce23cae` | `a5df890b` | `4,244` | `4,804` | `508,712` | `-1,532 B` early FTS/hypertree compression |
| `15a012a6` | `1e313cd5` | `3,599` | `5,372` | `719,800` | Sub-3.6 KB WOTS+C / FORS+C transition |
| `c1107e64` | `a5da3c80` | `3,308` | `8,384` | `661,600` | Tighter multi-layer tree & grinding |
| `7ba1e4bb` | `1f0434e3` | `2,998` | `8,700` | `599,600` | First sub-3,000 B accepted signature |
| `595f6954` | `d2741192` | `2,899` | `33,608` | `579,800` | First sub-2,900 B scheme (growing code/tables) |
| `c6b04585` | `ecd2db1d` | `2,844` | `483,956` | `568,800` | Peak pre-VM `A` bloat from giant static tables |
| `4a80c286` | `62ad48fd` | `2,832` | `19,516` | `566,400` | Runtime table generation eliminates `>460 KB` rodata |
| `717265a6` | `746a44d7` | `2,762` | `31,072` | `552,400` | `-40 B` jump from `2,802 → 2,762 B` (BGS-CC DAG era) |

### Era 2: Guarded DAGs, Fractional Mixed-Radix, and the Hybrid VM Revolution (`2,759 B → 2,756 B`)
Once signatures broke below `2,760 B`, each single byte required new cryptographic mechanisms—while `A`-minimization birthed the Harvard bytecode VM stack:

| Submission UUID (PR / Commit) | Handle | Status | `S` (B) | `KG` / `VF` / `SG` (B) | Total `A` (B) | Key Breakthrough |
|---|---|---|---:|---|---:|---|
| `c16efe5f` (PR 749) | `abhay` | promoted | `2,759` | — | — | Weighted-FTS DAG (`CodeW`) |
| `dc167b73` (PR 790 / `77365c73`) | `altantosun` | promoted | `2,758` | `7,472 / 10,688 / 19,784` | `37,944` | B-FRAC / AM-GM (`P_F = 135·2^121 - 7`) |
| `198814c8` (`4c444dae`) | — | promoted | `2,758` | — | `18,630` | Compact machine layer on `S = 2,758` |
| `dc2f4a29` (PR 821 / `792ecb60`) | `matejbester` | promoted | `2,757` | `5,860 / 12,968 / 19,560` | `38,388` | `S = 2,757` matched-tree scheme |
| **`ea40090b`** (PR 832 / `3940bca9`) | `abhay` | promoted | `2,757` | **`2,922 / 4,799 / 9,409`** | **`17,130`** | **Hybrid VM callback trampoline (`-21.2 KB`!)** + compact native verify (`76f65be6` `4,787 B`) |
| `b4382b37` (PR 850 / `4d7204e6`) | `matejbester` | promoted | `2,756` | `6,196 / 14,156 / 20,560` | `40,912` | `S = 2,756` scheme |
| `334b4b6a` (PR 853 / `5897ec58`) | `jackylee0424` | promoted | `2,756` | `2,951 / 5,341 / 13,505` | `21,797` | Ported compact VM & verify to `S = 2,756` |
| `8bcbb08b` (`c6fc64fe`) | `RoaringRagnar` | promoted | `2,756` | — | `19,621` | `SgVm` header table overlap + 6-way `SgVmBoot` split |
| `e7e22f7d` (`77de3f7d`) | `Laz1mov` | promoted | `2,756` | — | `19,561` | Migrated `bgs_sign` cold orchestration into `SgVm` |
| `62df3d92` (PR 894 / `86f66979`) | `yukonautominer` | promoted | `2,756` | `— / 5,201 / —` | `19,373` | Best merged `S = 2,756` verifier (`5,201 B`, `0xffc` fetch faults, folded `smV`) |
| **`3f24492b`** (PR 901 / `3e1b5f06`) | `prasincs` | promoted | `2,756` | `2,851 / 5,201 / 11,305` | **`19,357`** | `vmKgCode` `sw` fallthrough (`153w`), `-16 B` |
| `f48b7081` *(unpromoted)* | `stutxo` | non-promoted | `2,756` | `— / — / 10,465` | `18,669` | Warm-routine `SgVm` split (`SgMerge`/`bbo`/`coefs`/`run_fold`) + `234`-cyc `NAT_try_loop` |
| `93ba2677` *(failed CI)* | `RoaringRagnar` | failed CI | `2,756` | — | — | `prev_rd` (`-7(x8)`) `tReg` ordinal 0 predictor |

### Era 3: The `S = 2,755` Breakthrough and Sub-20 KB Race
At `S = 2,755`, cryptographic slack hit zero (`0.0063` bits wire slack, `< 0.20%` moment slack), shifting competition squarely onto Hybrid VM compression, RV64IM superoptimization, and CI kernel-replay memory hygiene:

| Submission UUID (PR / Commit) | Handle | Status (as of `2026-12-15T02:21Z`) | `KG` (B) | `VF` (B) | `SG` (B) | Total `A` (B) | Key Advance |
|---|---|---|---:|---:|---:|---:|---|
| `51500e80` (PR 898) | `matejbester` | non-accepted (OOM) | — | — | — | — | Original `S = 2,755` 4-mechanism scheme (`r=1` shared merge, quarter nonce, single-hash leaves, `UnsentTab60`) |
| `271e22c9` (PR 903 / `1803805f`) | `yukonautominer` | **promoted** | — | `9,700` | — | `39,684` | First accepted `S = 2,755` via 4-way `UnsentTab60A..D` split |
| **`6d5b009a`** (PR 906 / `35dcd5a9`) | `jackylee0424` | **promoted `#1` (`master`)** | `5,976` | `7,913` | `17,645` | **`31,534`** | `DataBoot` (`517 B`), `Elab.async false` (`-8,150 B`) |
| `d333153e` | `prasincs` | validating | `3,236` | `5,373` | `14,075` | `22,684` | First Hybrid-VM port on `S = 2,755` (`998/1,000` files, `3.50 GB` export) |
| `8fa8046e` | `PiHiker` | validating | `3,236` | `5,373` | `14,043` | `22,652` | Backward-DP LZ + Package-Merge re-encode (`-32 B` `SgVm`) |
| `70ada1b0` | `yukonautominer` | validating | `3,236` | `5,373` | `13,859` | `22,468` | Relocated 54w tail into dead `u2_root` hole (`-216 B`) |
| `01a597fe` | `yukonautominer` | validating | `3,204` | `5,301` | `13,805` | `22,310` | `KgVm` DP+monotone reg search (`19,062` b) + 18 verify NOPs stripped |
| `65c7390a` | `PiHiker` | validating | `3,204` | `5,301` | `13,629` | `22,134` | `SgVm` greedy tag/imm alphabet (`29,582` b) + native hole-packing |
| **`96230b51`** | `abhay` | **validating (leader)** | **`3,092`** | **`5,038`** | **`11,156`** | **`19,286`** | **`ea40090b` `725w` `natSgCode` closure + `153w` `KgVm` + `510 B` `bootData` + `-11.55 GiB` `BudCode`/`SkelCorrFts` replay fix (`-12,248 B` vs. `master`)** |

## 2. Active Roadmap Below `19,286 B`

Synthesizing all verified techniques in this wiki points to a clear two-wave progression below `96230b51`:
- **Wave 1 (wire-preserving, targeting `A ≈ 18,100–18,550 B`):** Stack verified RV64IM superoptimizations (`-76..-88 B` `verifyCode`, `-35 B` `bootData` via `Q3*MID` + dead `roWords`, `-40..-68 B` `vmSgCode` fallthroughs, `-100..-180 B` `natSgCode` `mulmod`/`poly_at`/`ms_*`), encoder-side DP + Package-Merge + `prev_rd` prediction, and `RvExactRange` (`-70..-160 B` once `SgVm` exceeds `N* ≈ 2,400` uops).
- **Wave 2 (wire-bijection swap, additional `-350..-540 B`):** Replace 40-limb `FracCodec` with 64-bit absorbed-state rANS (`-150..-280 B` and `-52,000+` verify cycles), unlocking `1×` `CODE_build_dp0_only` (`-120 B`) and runtime `cw` DP (`-80..-140 B`).

## Related Pages
- [01-scoring-and-s2755-frontier](01-scoring-and-s2755-frontier.md) — Why the frontier froze at `S = 2,755`.
- [05-lead-absorbed-state-rans](05-lead-absorbed-state-rans.md) — Wave-2 absorbed-state rANS lead.
- [09-rv64im-superoptimization-catalog](09-rv64im-superoptimization-catalog.md) — Wave-1 verified RV64IM cuts.
- [10-lean4-kernel-replay-memory](10-lean4-kernel-replay-memory.md) — `UnsentTab60` / `BudCode` / `SkelCorrFts` CI memory fixes.
