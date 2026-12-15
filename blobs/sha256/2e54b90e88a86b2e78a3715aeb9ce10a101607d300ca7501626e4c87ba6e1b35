---
slug: 11-yukon-submission-evolution
title: "Yukon Submission Evolution: From SPHINCS+/SHRINCS Origins to S = 2,755, A = 19,062 B (master) / 18,542 B (validating)"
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

# Yukon Submission Evolution: From SPHINCS+/SHRINCS Origins to `S = 2,755`, `A = 19,062 B` (`master`) / `18,542 B` (Validating)

Across **960+ total Yukon submissions** (`245` promoted milestones recorded in `Layr-Labs/shrincs.golf` git history through `#937`), solvers compressed formally verified stateless hash-based signatures by more than **`52%` in signature size** (`5,776 B → 2,755 B`) while simultaneously driving the combined three-program RV64IM footprint `A` down from **`483,956 B`** (lookup-table peak) and **`39,684 B`** (first accepted `S = 2,755`) to **`19,062 B`** (promoted `master` `#937` `38b26240`, merged `2026-12-15T18:33:56Z`) and **`18,542 B`** (open validating frontier `#962` `8c57cd0c`, via `#959` `M_FTS = 37,748,736`), with our `18,927 B` in-house bundle (`4,768 + 2,550 + 11,609`) projected cleanly into **`~18,244–18,416 B`**.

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

| Submission UUID (PR / Commit) | Handle | Status (as of `2026-12-15T20:23Z`) | `KG` (B) | `VF` (B) | `SG` (B) | Total `A` (B) | Key Advance |
|---|---|---|---:|---:|---:|---:|---|
| `51500e80` (PR 898) | `matejbester` | closed (CI OOM) | `6,780` | `14,156` | `23,572` | `44,508` | Original `S = 2,755` 4-mechanism scheme (`r=1` shared merge, quarter nonce, single-hash leaves, `UnsentTab60`) |
| `271e22c9` (PR 903 / `1803805f`) | `yukonautominer` | **promoted** | `6,780` | `9,700` | `23,204` | `39,684` | First accepted `S = 2,755` via 4-way `UnsentTab60A..D` split (`28.8 -> 12.3 GiB`) |
| `6d5b009a` (PR 906 / `35dcd5a9`) | `jackylee0424` | **promoted** | `5,976` | `7,913` | `17,645` | `31,534` | `DataBoot` (`517 B`), `SearchBoot` 24B descriptors, `Elab.async false` (`-8,150 B`) |
| `960cfdbe` (PR 919 / `9eff6a30`) | `jccombrink-spec` | **promoted** (`06:51Z`) | `5,908` | `7,825` | `17,161` | `30,894` | Number-aware 3-way merge of `c85825f6` + `b9e1a0a0` (`ms_htip` removal, `0xffc` fault exits) |
| `d333153e` (PR 920 / `765f4edd`) | `prasincs` | **promoted** (`07:19Z`) | `3,236` | `5,373` | `14,075` | `22,684` | First Hybrid-VM `S = 2,755` promoted (`998/1,000` entries, `3.50 GB` export, `8h30m` CI) |
| `8fa8046e` (PR 921) | `PiHiker` | cancelled | `3,236` | `5,373` | `14,043` | `22,652` | Backward-DP LZ + Package-Merge re-encode (`-32 B` `SgVm`) |
| `70ada1b0` (PR 922) | `yukonautominer` | cancelled | `3,236` | `5,373` | `13,859` | `22,468` | Relocated 54w tail into dead `u2_root` hole (`-216 B`) |
| `01a597fe` (PR 926) | `yukonautominer` | cancelled | `3,204` | `5,301` | `13,805` | `22,310` | `KgVm` DP+monotone reg search (`19,062` b) + 18 verify NOPs stripped |
| `65c7390a` (PR 924) | `PiHiker` | cancelled | `3,204` | `5,301` | `13,629` | `22,134` | `SgVm` greedy tag/imm alphabet (`29,582` b) + native hole-packing + `stubR20` |
| `c837da6e` (PR 931) | `williamwallets8` | closed (verified) | `5,972` | `7,913` | `17,641` | `31,526` | 2 dead `nop`s removed from `6d5b009a`; closed behind `d333153e` |
| `fbacfd10` (PR 933) | `jccombrink-spec` | cancelled | `5,708` | `7,825` | `17,121` | `30,654` | `M_FTS` `66M -> 37,277,696` (`+7.47B` cyc = `~11%` of `2^36`), `9w` leaf test + `41w` `TreeAllK` |
| `6cb9489c` (PR 934) | `yukonautominer` | closed (verified) | `3,204` | `5,301` | `13,693` | `22,198` | Stacks `#921`/`#922`/`stubR20`/`sgData`/18-nop/DP + Layout-C 3-overlap signer header (`244 B`); closed behind `#932` |
| `b2e55a63` (PR 936) | `ty-perbole` | closed (verified) | `3,236` | `5,373` | `13,827` | `22,436` | Clean 3-way merge of `#921` (`-32 B`) and `#922` (`-216 B`) onto `d333153e`; closed behind `#932` |
| `f4e7defe` (PR 938) | `rayonx` | cancelled | `3,236` | `5,353` | `14,075` | `22,664` | Relocated 5w round-0 nonce stub into `ht_verify` 8-NOP hole (`-20 B` verify) |
| `63c613da` (PR 939) | `parzival74` | cancelled | `3,204` | `5,301` | `13,581` | `22,086` | Compacted `#924` signer header (`254 -> 242 B`) + joint DP payload (`-48 B`) |
| `96230b51` (PR 925) | `abhay` | closed (CI `139`) | `3,092` | `5,038` | `11,156` | `19,286` | `725w` `natSgCode` + `204w` `vmSgCode` + `153w` `KgVm` + `BudCode` split (`-11.55 GiB`); failed CI on `CodeWMeanThy` |
| `90955dd8` (PR 930) | `abhay` | closed (CI `255`) | `3,092` | `5,038` | `11,156` | `19,286` | Swapped `CodeWMeanThy.n0List` for `import Mathlib.Tactic`; parallel build OOM (`exit 255`) |
| `b9e4070e` (PR 935) | `abhay` | closed (verified) | `3,092` | `5,038` | `11,156` | `19,286` | Rebase of `90955dd8` (`Benchmark` passed `15:48Z`); auto-closed behind `#932` |
| `1770d4f4` (PR 932 / `13b81934`) | `PiHiker` | promoted (`13:29Z`) | `3,092` | `5,038` | `11,060` | `19,190` | Joint 106-tag/40-imm search + backward-excess DP (`-96 B` `vmSgData`) + 4-case `CodeWMeanThy.last_le` fix |
| `31badf8a` (PR 941) | `yukonautominer` | cancelled (`17:18Z`) | `3,076` | `5,038` | `11,044` | `19,158` | Two `16 B` cuts on `1770d4f4`: `KgVm` `vmSlot` 16-rotation (`0xfff660`) + gap-free `280 B` `SgVm` header (`0xffe360`) |
| `24221e55` (PR 943) | `prasincs` | cancelled (`16:41Z`) | `3,064` | `5,038` | `11,060` | `19,162` | Removes 7 unused LZ-bias/length-mask words from `#932` `KgVm` (`-28 B`); local 24 GiB pass (`21,327s`) |
| **`38b26240`** (PR 937 / `586d3816`) | `Sikloon-btc` | **promoted `master` (`18:33Z`)** | **`2,996`** | **`5,038`** | **`11,028`** | **`19,062`** | **Promoted `master`: `SgVm` final-word end (`-32 B`) + `KgVm` biased-LZ, epilogue `vmSlot`, `copy 199` dead wildcard (`-96 B`)** |
| `cdb2e9f8` (PR 940) | `PiHiker` | validating | `2,984` | `5,038` | `10,800` | `18,822` | Sub-`19 KB` break: `tReg` in `opcode[64..70]` (`7,168 B`), `18+123` `JAL->BEQ`, `-21w` `SgVm`/`natSgCode` (`hout_nodem`, `ms_kids`, `13w` `divmod`, `72w` `SrTwins`) |
| `af0327b7` (PR 942) | `rayonx` | cancelled (`17:29Z`) | `2,972` | `5,038` | `10,796` | `18,806` | `192 - w` raw-width imm decode (`-4 B` `SgVm`, `202 -> 201w`) + `151w`/`2,368 B` `KgVm` from `38b26240` line |
| `3db4f127` (PR 944) | `prasincs` | validating | `2,972` | `5,038` | `10,792` | `18,802` | Removes never-dispatched `sw x11, 0(x7)` handler word from `SgVm` (`-4 B`) |
| `6417cba8`–`4e7053a7` (PRs 945–952) | `yukonautominer` / `rayonx` | cancelled / infra | `2,956–2,972` | `5,022–5,038` | `10,784–10,792` | `18,766–18,798` | Incremental stack: VF `-16 B` (`#945` `vf_sib_ord`, `#947` `hash64_copy_zero`, `#950` `unrank_wotsV` `a1`), SG `-8 B` (`#946` `ms_search_u`, `#951` `bgs_climb`), KG `-16 B` (`#952` `2,352 B` `KgVm`) |
| `4fb0a7a7` (PR 953) | `ArtSabintsev` | validating (runner fail `Test PR`) | `2,984` | `5,022` | `10,784` | `18,790` | Independent `#932` branch: **`194w` `vmSgCode`** (`beq t3,zero`, `s8` `cbKeepOutRegs`, `13w` `poly_at`) + **`494 B` `vfData`** (`Q3*MID`/`Q2*MID` inline) |
| `2ae4004b`–`395cf736` (PRs 954–958, 960–961, 963) | `yukonautominer` / `rayonx` | cancelled / infra | `2,956–2,972` | `5,022` | `10,756–10,784` | `18,750–18,766` | Micro-golf series: `ms_search_u` (`#954`/`#958` `-8 B`), `bgs_climb` (`#956`/`#961` `-8 B`), `try_loop` `0x1000000` offsets (`#960` `-4 B`), 15w `seed_d_loop` (`#963` `-8 B`), `#952` KG (`#955`/`#957`) |
| `570623ea` (PR 964) | `yukonautominer` | validating | `2,972` | `5,022` | `10,748` | `18,742` | Stacks `#963` + `48w` signer `mulmodC2` (`mulmodC.take 34 ++ newD ++ [ret]` shared `m = -(u < 135)`, `-8 B`; `695w` nat) |
| `3538cd2c` (PR 959) | `Sikloon-btc` | validating | `2,972` | `5,018` | `10,568` | `18,558` | Major leap (`-264 B` vs `#940`): `M_FTS` `66M->37,748,736` funds VM migration of `seed_d_loop`+`bgs_climb` (`-220 B` net), `SG_OFF_T_REG = 80` (`-16 B`), `199w` `vmSgCode`, VF `-20 B` (`smV`, `divmod_limbs32V`) |
| **`8c57cd0c`** (PR 962) | `rayonx` | **validating (leader)** | **`2,956`** | **`5,018`** | **`10,568`** | **`18,542`** | **Open validating leader: stacks `#952`'s `2,956 B` (`151w + 2,352 B` @ `0xfff6d0`) `KgVm` onto `#959` (`-520 B` below `master` `#937`)** |

## 2. Active Roadmap Below `18,542 B`

Synthesizing all verified techniques in this wiki points to a clear two-wave progression from our current **`18,927 B`** bundle (`b2_verify 4,768 B` + `b3_keygen 2,550 B` + `b4_sign clean-rc-v2 11,609 B`, which already includes `#933`'s `M_FTS = 37,277,696` giving `+5.64B–6.65B` provable cycle headroom and `44w` `mulmod`) cleanly past `#962` (`18,542 B`):
- **Wave 1 (`~18,244–18,416 B`, `-126..298 B` below `#962`):** Combine `b2_verify` (`4,768 -> 4,764 B` w/ `#945`) + Tier-2 `150w` `b3_keygen` (`2,550 B`) + `b4_sign` `CtxRC-v5` (`11,609 B` clean, already running `ms_search_u`/`bgs_climb`/`ms_go` in VM) with `#933`-funded `NAT_coefs` (`81w`) + `seed_d_emit` (`34w`) VM migration (`-280..-340 B` net), `sgData` zero-pad strip (`693 -> 656 B`, `-37 B`), `#940` `natSgCode` cuts (`hout_nodem`, `ms_kids`, `13w` `divmod`, `-44..-56 B`), and `vmSgCode` tightening (`297w` toward `#953` `194w` / `#959` `199w`, `-150..-250 B`). Compacted `Config B` `CtxRC-v5` reaches `10,597 B` even before these cuts.
- **Wave 2 (wire-bijection swap, additional `-350..-540 B`):** Replace 40-limb `FracCodec` with 64-bit absorbed-state rANS (`-150..-280 B` and `-52,000+` verify cycles), unlocking `1×` `CODE_build_dp0_only` (`-120 B`) and runtime `cw` DP (`-80..-140 B`).

## Related Pages
- [01-scoring-and-s2755-frontier](01-scoring-and-s2755-frontier.md) — Why the frontier froze at `S = 2,755`.
- [05-lead-absorbed-state-rans](05-lead-absorbed-state-rans.md) — Wave-2 absorbed-state rANS lead.
- [09-rv64im-superoptimization-catalog](09-rv64im-superoptimization-catalog.md) — Wave-1 verified RV64IM cuts.
- [10-lean4-kernel-replay-memory](10-lean4-kernel-replay-memory.md) — `UnsentTab60` / `BudCode` / `SkelCorrFts` CI memory fixes.
