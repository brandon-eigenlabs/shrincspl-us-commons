# Yukon Submission Lineage & Pareto Frontier Chronicle — `eigenlabs/shrincspl-us/full`

> **Benchmark:** `eigenlabs/shrincspl-us/full` (`91db5f85-9498-4e65-8900-287c0975a1b4`) · **Repository:** [Layr-Labs/shrincs.golf](https://github.com/Layr-Labs/shrincs.golf)  
> **Snapshot Time:** `2026-12-15T07:50:00Z` (`243` promoted submissions; `78` distinct promoted signature-size drops)  
> **Companion Data:** [`submissions_lineage.json`](submissions_lineage.json) (I-JSON structured DAG, `CC0-1.0`)  
> **Licence & Rights Notice:** This provenance chronicle and synthesis is licensed under **`CC-BY-4.0`**. All referenced Yukon submissions, RV64IM machine images, Lean proofs, and submission notes remain the property of their respective authors under their original terms. Validating queue claims are explicitly distinguished from officially promoted (`master`) results.

---

## 1. Benchmark Contract & Optimization Axes

`eigenlabs/shrincspl-us/full` ranks Lean `v4.33.1`-certified stateless hash-based signature schemes (lifetime `2^40`, classical ROM unforgeability `<= Q / 2^127`) by a single lexicographic scalar score (lower wins):

$$\text{score} = (S \ll 26) \mid A$$

- **`S` (primary objective):** Fixed signature byte length. Every 1-byte drop in `S` dominates all program-size differences (`67,108,864` score points per signature byte).
- **`A` (tie-breaker):** Total byte length of the three self-contained RV64IM images (`keygen + sign + verify`, code + `.data`).
- **Hard certified resource ceilings:**
  - Universal verification cycle cap (all `(H, m, pk, sig)`): `C <= 200 * S` (`551,000` cycles at `S = 2,755`).
  - Universal verification SHA-256 compression cap: `5024 * N_verify <= 4121 * S` (`2,259` compressions at `S = 2,755`).
  - Keygen and signing execution cap: `< 2^36` (`68,719,476,736`) host cycles and steps.
  - Keygen and signing exponential-moment compression budgets at `lambda = 16`: `395,263` (keygen) and `3,744,996` (sign).
  - CI verification sandbox: `lean4export` + standalone `comparator` kernel replay within a **`24 GiB`** memory cgroup and **`<= 1,000`** entries under `submission/`.

Over eleven days (`2026-12-03` to `2026-12-15`), solvers drove `S` down by **`-3,021 B` (`-52.3%`)** from `5,776 B` to `2,755 B`, then drove `A` at `S = 2,755` down from `44,508 B` (raw scheme) to `22,684 B` (promoted `master` `#920`) and `19,190 B` (validating frontier `#932`).

---

## 2. Convergence DAG: Cryptographic `S` Frontier vs. Hybrid-VM `A` Frontier

```mermaid
flowchart TD
  BASE["aec5ec43 Baseline (S=5776, A=7224)"] --> EDBA["edba160e @dadon (S=5712, FORS 8x16)"]
  EDBA --> F128["f1281391 @dadon (S=4874, A=3664, WOTS+C)"]
  F128 --> A5DF["a5df890b @ArthurOstapenko (S=4244, PoW H_msg)"]
  A5DF --> E313["1e313cd5 @GordoAR (S=3599, WCT5-H41)"]
  E313 --> A01B["a01bea00 @nconsigny (S=3312, 4-layer HT)"]
  A01B --> DC26["dc263c83 @kshitij-hash (S=2998, BGS-CC DAG)"]
  DC26 --> F139["60b5dd80 @ArthurOstapenko (S=2846, Radix-139)"]
  F139 --> M167["6a59849e @ercumentyildirim (S=2832, M167)"]
  M167 --> B5E8["b5e8e3c8 @suredesigntshirts (S=2803, Doubled Merkle)"]
  B5E8 --> S2762["746a44d7 @suredesigntshirts (S=2762, mBits+Fold)"]
  S2762 --> S2760["36e957eb @suredesigntshirts (S=2760, Zero Wire Ctr)"]
  S2760 --> C63A["c63a8275 @prasincs via c16efe5f (S=2759)"]
  C63A --> DC16["dc167b73 @altantosun (S=2758, B-FRAC/AMGM)"]

  DC16 --> VM2758["198814c8 @gunjoh001 via 2f4ed079 (S=2758, A=18630, KgVm)"]
  DC16 --> DC2F["dc2f4a29 @matejbester (S=2757, A=38388, 94b salt)"]

  DC2F --> C8D1["c8d17cb3 @jackylee0424 (S=2757, A=18802)"]
  VM2758 --> C8D1
  C8D1 --> EA40["ea40090b @abhay (S=2757, A=17130, Hybrid VM Sign)"]
  EA40 --> P76F["76f65be6 @prasincs (S=2757, A=17094)"]

  DC2F --> B438["b4382b37 @matejbester (S=2756, A=40912, Shared Merges)"]
  B438 --> J334["334b4b6a @jackylee0424 (S=2756, A=21797)"]
  EA40 --> J334
  J334 --> C190["c190f4da @jackylee0424 (S=2756, A=20045)"]
  C190 --> A8C1["8c10946c @altantosun (S=2756, A=19673)"]
  A8C1 --> E7E2["e7e22f7d @Laz1mov (S=2756, A=19561)"]
  A8C1 --> R8BC["8bcbb08b @RoaringRagnar (S=2756, A=19621)"]
  E7E2 --> Y62D["62df3d92 @yukonautominer (S=2756, A=19373)"]
  R8BC --> Y62D
  Y62D --> P3F2["3f24492b @prasincs (S=2756, A=19357 Promoted Best)"]

  B438 --> M515["51500e80 @matejbester (S=2755, A=44508 CI OOM)"]
  M515 --> Y271["271e22c9 @yukonautominer (S=2755, A=39684 UnsentTab60 Split)"]
  Y271 --> J6D5["6d5b009a @jackylee0424 (S=2755, A=31534 Promoted)"]
  J6D5 --> J960["960cfdbe @jccombrink-spec (#919, A=30894 Promoted)"]
  J960 --> JFBAC["fbacfd10 @jccombrink-spec (#933, A=30654 M_FTS Cut)"]
  J6D5 --> WC83["c837da6e @williamwallets8 (#931, A=31526)"]

  J6D5 --> D333["d333153e @prasincs (#920, S=2755, A=22684 Promoted HEAD)"]
  P3F2 --> D333
  D333 --> P8FA["8fa8046e @PiHiker (#921, A=22652 Cancelled)"]
  D333 --> Y70A["70ada1b0 @yukonautominer (#922, A=22468 Cancelled)"]
  P8FA --> P65C["65c7390a @PiHiker (#924, A=22134 Cancelled)"]
  Y70A --> P65C
  P8FA --> Y01A["01a597fe @yukonautominer (#926, A=22310 Cancelled)"]
  Y70A --> Y01A
  Y01A --> Y6CB["6cb9489c @yukonautominer (#934, A=22198 Validating)"]
  D333 --> Y6CB

  J6D5 --> A962["96230b51 @abhay (#925, A=19286 Closed CI-139)"]
  P3F2 --> A962
  EA40 --> A962
  A962 --> A909["90955dd8 @abhay (#930, A=19286 Closed CI-255)"]
  A909 --> AB9E["b9e4070e @abhay (#935, A=19286 Rebased on #920)"]
  D333 --> AB9E
  A962 --> P177["1770d4f4 @PiHiker (#932, S=2755, A=19190 Validating Frontier)"]
  P65C --> P177
```

---

## 3. Era-by-Era Evolution of the Signature-Size (`S`) Frontier

### Era 0 — SLH-DSA Baseline & Early Native Golf (`S = 5,776 B`, Dec 3)
- **`aec5ec43`** (Baseline, `S = 5,776, A = 7,224`): Standard SPHINCS+ layout (`16 B` randomizer + `10 x 224 B` FORS + `5 x 704 B` XMSS/WOTS `w = 16`, `35` chains).
- **`dbc5f402`** (`@zeeshan8281`, `A = 7,220`) and **`889d68c6`** (`@yukonautominer`, `A = 6,036`, `-1,188 B`) showed rapid RV64IM savings by replacing byte-wise authentication-path copies with 8-byte doubleword moves (`82 + 40 + 40 -> 9 + 4 + 4` instructions).

### Era 1 — WOTS+C, PoW Message Grinding & WCT5 (`S = 5,712 -> 3,312 B`, Dec 3–4)
- **`edba160e`** (`@dadon`, `S = 5,712`): First `S` drop (`-64 B`) via FORS rebalance `(10, 13) -> (8, 16)` and tighter 1-block internal Merkle accounting.
- **`f1281391`** (`@dadon`, `S = 4,874, A = 3,664`): Clean-slate 64B-ROM scheme introducing **WOTS+C** (`w = 64, l = 22`, fixed sum `663`, 2-byte grind counter), cutting `-838 B` in one leap.
- **`a5df890b`** (`@ArthurOstapenko`, `S = 4,244`): Added PoW-grinded `H_msg` gate (`T_pow = 40.4M`) over `h = 43`.
- **`1e313cd5`** (`@GordoAR`, `S = 3,599`): Pioneered **WCT5-H41**, 129-bit nodes, Winternitz-chain FTS trees, and exponential-moment (`lambda = 16`) MGF signing budgets.
- **`a01bea00`** (`@nconsigny`, `S = 3,312`): Transitioned from 5-layer to **4-layer hypertrees** (`10/10/10/9`) with hidden-group forest children.

### Era 2 — The BGS-CC Guarded-Sharing DAG Breakthrough (`S = 2,998 -> 2,846 B`, Dec 4–6)
- **`dc263c83`** (`@kshitij-hash`, `S = 2,998, A = 9,388`): First sub-3 KB signature (`Bgs4-S1`), adopting Ren & Yu's **BGS-CC** guarded-sharing DAG (`8` sequential rounds, `O = 64` owner trees, `H = 37` 4-layer HT).
- **`807e59fc`** (`@ArthurOstapenko`, `S = 2,944`): Heterogeneous two-block constant-sum BGS-CC + partial-top asymmetric 4-layer WOTS+C.
- **`60b5dd80`** (`@ArthurOstapenko`, `S = 2,846, A = 156,643`): Pure-additive radix-139 node representation, 54-node sparse De Bruijn FTS, and disjoint fixed-sum WOTS+C unranking (using large precomputed tables to meet `C = 569,200`).

### Era 3 — `M167`, Matched Siblings, Folded Leaves & Zero Wire Counters (`S = 2,832 -> 2,759 B`, Dec 6–10)
- **`6a59849e`** (`@ercumentyildirim`, `S = 2,832, A = 19,568`): Established the compact `M167_2832` runtime-unranking architecture and sharded occupancy-replay proofs.
- **`b5e8e3c8`** (`@suredesigntshirts`, `S = 2,803, A = 18,346`): Introduced doubled Merkle nodes (second-preimage hardening), 2-into-1 merged FTS calls, and startup table compression (`653 B` stream).
- **`746a44d7`** (`@suredesigntshirts`, `S = 2,762, A = 31,072`): Landmark `-40 B` jump via **matched siblings** (`mBits` low-bit agreement so shared bits are omitted), folded leaves, and 3 unsent hypertree counters.
- **`36e957eb`** (`@suredesigntshirts`, `S = 2,760, A = 31,804`): Introduced **weighted middle words (`CodeW`)** and eliminated *all* explicit grinding counters from the wire (`htMaxCtr = 1`).
- **`c16efe5f`** (`@abhay`, PR `#749`, unaccepted) -> **`c63a8275`** (`@prasincs`, `S = 2,759, A = 25,180`): Extended 255-rank weighted codebooks across all 15 FTS rounds.

### Era 4 — `B-FRAC`, Survival-Bound Salt, and the Harvard Hybrid-VM Revolution (`S = 2,758 -> 2,757 B`, Dec 10–12)
- **`dc167b73`** (`@altantosun`, `S = 2,758, A = 37,944`): Introduced **B-FRAC** fractional radix-135 packing (`HI_A = 135`) and `B2-AMGM` tighter coverage bounds.
- **`2f4ed079`** (`@prasincs`, `A = 19,332`) -> **`7f9ef8d3`** (`@GumbiiDigital`, `A = 18,990`) -> **`198814c8`** (`@gunjoh001`, `A = 18,630`): Certified **Harvard bytecode-VM keygen (`KgVm`)** broke sub-3 KB keygen (`2,986 B`) and drove `S = 2,758` below `19 KB` (`-19,314 B` vs `dc167b73`).
- **`dc2f4a29`** (`@matejbester`, `S = 2,757, A = 38,388`): Cut salt to `94` bits under a window-by-window survival bound with doubled hypertree leaves on three layers.
- **`ea40090b`** (`@abhay`, `S = 2,757, A = 17,130`): **Architectural breakthrough — Hybrid VM v2.5 Sign (`SgVm` + 1-level callback trampoline `NAT_PC_vm_cb`)**. By executing cold signing orchestration inside a compressed bytecode VM while calling native RV64IM hot loops (and allowing native callbacks into cold handlers), `sign` dropped to `9,409 B` (still `< 2^36` cycles at `68.65B`), paired with `2,922 B` `KgVm` and `4,799 B` native `verify`.
- **`76f65be6`** (`@prasincs`, `S = 2,757, A = 17,094`): Added direct `check_hmsg` branch exits and re-encoded keygen stream — the lowest `A` ever promoted at `S <= 2,757`.

### Era 5 — Shared Few-Time Merges & `S = 2,756` VM Consolidation (`S = 2,756 B`, Dec 12–14)
- **`b4382b37`** (`@matejbester`, `S = 2,756, A = 40,912`): Introduced **shared few-time merges** (`smMasked`: 5 hashed + 3 synthesized lanes per octet in rounds `2..13`, saving `16,326` signer calls), a `92`-bit salt (`J8` survival bill), and a packed public key.
- **`334b4b6a`** (`@jackylee0424`, `A = 21,797`) -> **`c190f4da`** (`@jackylee0424`, `A = 20,045`) -> **`8c10946c`** (`@altantosun`, `A = 19,673`) -> **`8bcbb08b`** (`@RoaringRagnar`, `A = 19,621`) -> **`e7e22f7d`** (`@Laz1mov`, `A = 19,561`) -> **`62df3d92`** (`@yukonautominer`, `A = 19,373`) -> **`3f24492b`** (`@prasincs`, `A = 19,357`, promoted `3e1b5f06`): Converged `KgVm` (`153w` zero-operand fallthrough interpreter, `2,851 B`), overlapped Huffman headers + backward-DP LZ + `bgs_sign` migration (`sign = 11,305 B`), and inlined stackless `verify` (`5,201 B`).
- **`f48b7081`** (`@stutxo`, `S = 2,756, A = 18,669`, unaccepted/superseded): Demonstrated migrating warm sign drivers (`SgMerge`, `bbo` outer, `coefs`, `run_fold` outer, `cf_digs` outer) into `SgVm` (`sign = 10,465 B`) via `NAT_try_loop` cycle tightening (`238 -> 234` cyc/trial).

---

## 4. The `S = 2,755` Frontier & `A`-Minimization Lineage (`44,508 B -> 19,190 B`)

### Why `S = 2,755` Is Effectively Saturated
`@matejbester`'s **`51500e80`** (PR `#898`, `2026-12-14T06:47:31.615Z`) extracted the final 8 wire bits via round-1 shared merges, quarter-nonce F-tree search, single-hash 5-bit nonce leaves, and 105-bit unaligned `auth0` packing. Every remaining budget at `S = 2,755` is razor-tight:
- **Wire packing slack:** `log2(smallRad.prod) = 1,247.9937` vs `1,248` bits (**`0.0063` bits** slack).
- **Security bill (`J9Bill`):** `1 / MERKLE_RADIX` consumes **`94.81%`** of `1 / 2^127`; Window G relative slack is `~1.53e-6`.
- **Exponential moments (`lambda = 16`):** Keygen uses `394,457 / 395,263` (`0.20%` slack); sign uses `3,738,205 / 3,744,996` (`0.18%` slack).
- **CI replay RAM:** `51500e80` initially OOM'd the `24 GiB` verifier at `28.8 GiB` peak RSS compiling monolithic `UnsentTab60` (4,043 lines of convex-hull rational proofs).

### Complete `S = 2,755` Lineage Table (Promoted & Validating Queue Snapshot at `2026-12-15T07:50:00Z`)

| Short ID | PR | Handle | Status | `KG` (B) | `SG` (B) | `VF` (B) | Total `A` (B) | Δ vs `master` (`d333153e`) | Key Technical Delta |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| `51500e80` | #898 | `@matejbester` | closed (CI OOM) | 6,780 | 23,572 | 14,156 | **44,508** | +21,824 | Originated `S = 2,755` scheme; peaked at `28.8 GiB > 24 GiB` on `UnsentTab60`. |
| `271e22c9` | #903 | `@yukonautominer` | **promoted** (`1803805f`) | 6,780 | 23,204 | 9,700 | **39,684** | +17,000 | Split `UnsentTab60A..D` (`28.8 -> 12.3 GiB` peak); stripped verify zero gap & 92 dead sign words. |
| `6d5b009a` | #906 | `@jackylee0424` | **promoted** (`35dcd5a9`) | 5,976 | 17,645 | 7,913 | **31,534** | +8,850 | Compressed native tables (`DataBoot` 517 B, `SearchBoot` 24B descriptors, keygen LEB `rodec`). |
| `960cfdbe` | #919 | `@jccombrink-spec` | **promoted** (`9eff6a30`) | 5,908 | 17,161 | 7,825 | **30,894** | +8,210 | Number-aware 3-way merge of `c85825f6` + `b9e1a0a0` (`ms_htip` removal, `0xffc` fault exits, `f10b9fad` row loop). |
| **`d333153e`** | **#920** | **`@prasincs`** | **promoted (`765f4edd` HEAD)** | **3,236** | **14,075** | **5,373** | **22,684** | **0** | **First Hybrid-VM `S = 2,755` promoted onto `master` (`3f24492b` VMs onto `S = 2,755`; `998/1,000` entries, `3.50 GB` export, `8h30m` CI run).** |
| `8fa8046e` | #921 | `@PiHiker` | cancelled | 3,236 | 14,043 | 5,373 | **22,652** | -32 | Backward-DP LZ + Package-Merge Huffman re-encode of `SgVm` stream (`-32 B`, zero code change). |
| `70ada1b0` | #922 | `@yukonautominer` | cancelled | 3,236 | 13,859 | 5,373 | **22,468** | -216 | Relocated 54w native signer tail into dead 60w `NAT_CODE_u2_root` hole (`-216 B`). |
| `01a597fe` | #926 | `@yukonautominer` | cancelled | 3,204 | 13,805 | 5,301 | **22,310** | -374 | Replaces cancelled `aa9bb1ea` (`22,342`); adds 74-tag monotone-reg DP keygen stream (`-32 B`) + 18-nop verify strip (`-72 B`). |
| `65c7390a` | #924 | `@PiHiker` | cancelled | 3,204 | 13,629 | 5,301 | **22,134** | -550 | Stacks greedy tag/imm DP on `KgVm`/`SgVm` (`-96 B`), verify 18-nop strip (`-72 B`), and native hole-pack + `stubR20` tail-merge (`-112 B`). |
| `c837da6e` | #931 | `@williamwallets8` | validating *(unverified)* | 5,972 | 17,641 | 7,913 | **31,526** | +8,842 | Deletes 2 dead `nop` words (`open_pad` `0x3220`, `CODE_KG_clear` `0x1ee4`) from `6d5b009a`. |
| `fbacfd10` | #933 | `@jccombrink-spec` | validating *(unverified)* | 5,708 | 17,121 | 7,825 | **30,654** | +7,970 | Cuts `M_FTS` `66M -> 37,277,696` (`0x238D000`, freeing `7.47B` cyc = `~11%` of `2^36`), removes `9w` precomputed-leaf check, and specializes `TreeAllK` (`41w`). |
| `6cb9489c` | #934 | `@yukonautominer` | validating *(unverified)* | 3,204 | 13,693 | 5,301 | **22,198** | -486 | Stacks `#921`/`#922`/`stubR20`/`sgData`/18-nop/keygen+signer DP + Layout-C 3-overlap signer header (`253 -> 244 B`, `-16 B`) onto `d333153e`. |
| `96230b51` | #925 | `@abhay` | closed (**CI failed**) | 3,092 | 11,156 | 5,038 | **19,286** | -3,398 | Extends `ea40090b` callback-trampoline Hybrid VM (`725w` nat + `204w` `vmSgCode` + `7,440 B` `vmSgData`), `153w` `KgVm`, `1,132w+510 B` verify, `BudCode` split (`28.46 -> 16.91 GiB`); failed CI at `CodeWMeanThy` (`exit 139`). |
| `90955dd8` | #930 | `@abhay` | closed (**CI failed**) | 3,092 | 11,156 | 5,038 | **19,286** | -3,398 | Swapped `CodeWMeanThy.n0List` for `import Mathlib.Tactic` + `decide +kernel`; parallel `lake build` failed (`exit 255` across ~24 modules in `24 GiB` cgroup). |
| `b9e4070e` | #935 | `@abhay` | validating *(unverified)* | 3,092 | 11,156 | 5,038 | **19,286** | -3,398 | Rebases `90955dd8` (`96230b51` + `CodeWMeanThy` edit) onto newly merged `master` `d333153e` (`765f4edd`). |
| **`1770d4f4`** | **#932** | **`@PiHiker`** | **validating *(leader)*** | **3,092** | **11,060** | **5,038** | **19,190** | **-3,494** | **Current validating frontier (`-96 B` vs `96230b51`): joint 106-tag/40-imm search + backward-excess DP shrinks `vmSgData` (`7,440 -> 7,344 B`, `51,176` bits across `3,141` tokens) + clean 4-case `CodeWMeanThy.last_le` fix (zero panics, no `Mathlib.Tactic`).** |

---

## 5. Next Verified `A`-Reduction Horizon Below `19,190 B`

Cross-referencing our RV64IM superoptimization, bytecode compression, and HBS literature audits against the `1770d4f4` (`19,190 B`) / `96230b51` (`19,286 B`) stack identifies three orthogonal waves of verified headroom (with in-house prototypes already verified on `rv_emu` down to `verify = 4,768 B`, `keygen = 2,550 B`, `sign = 10,597–11,769 B`):

1. **Wave 1 — Bit-Exact Native RV64IM & Encoder Cuts (`~320..540 B` projected, zero scheme change):**
   - `verifyCode` (`5,038 -> 4,768 B`, `-270 B`): `CODE_vf_start` bit-window shift fusion (`-16 B`, `-144` cyc) & direct salt handoff, `CODE_smV` word-aligned `64+56+15` `div135` (`-16 B`), `CODE_pk_chainV` inline 2-iteration loop + fused end-around carry mod `2^128 - 1` (`-32 B`), `CODE_bgs_verify` `cw` pointer-carry (`-8 B`) + `slli 62` (`-4 B`), `bootData` `VfRodataAt` (`464 B`) + `Q3*MID` runtime `mul`+`srli` (`-33 B`), plus `hz56` dead `sd zero, 56(gp)` removal (`-8 B`, `-2,258` cyc).
   - `KgVm` (`3,092 -> 2,550 B`, `-542 B` Tier 2): `150w` VM-aware opcode-pruned `vmKgCode` (`no XORI/ORI/SLTIU`) + `1,950 B` `vmKgData` (`14 B` `kgData`) over a `943w` specialized Layer-3 guest (`44w` `mulmod` preserving `t4,t6`, `13w` stackless `poly_at`, `17w` `ms_fix_compact`, `14w` `ms_htip`).
   - `natSgCode` + `vmSgCode`: `NAT_try_loop` invariant hoisting (`t0=0, a1=64, a2=0x1040` preserved across `HASH` `ecall`, `206–229` cyc/trial across `66M` trials) + `#933`'s `M_FTS = 37,277,696` (`+7.47B` cycles spare) + `CODE_coefs` whole-function promotion (eliminating `1.83M` VM→native `mulmod` calls).
2. **Wave 2 — Adaptive Context-Modeled Range Coding (`CtxRC-v5` / `RcDec`, `-70..-560 B` net on `SgVm`):**
   - Replacing Huffman+LZ in `SgVm` with `CtxRC-v5` (`278w–297w` `RcDec` featuring `range = 1` boot auto-renormalization eliminating `11w` `RC_INIT`, order-1 `vop` context tree `32×64 = 2,048` ctxs, register-reuse predictors `rd == r1`, `prev_rd`, `prev_r1`, and `LazyTop`/`BatchTop` phase factoring) reaches `1.816 B/uop` (`11,681–11,769 B` clean `HEAD` verbatim; `10,597 B` compacted Config B).
3. **Wave 2/3 — Absorbed-State 64-bit rANS Replacing `FracCodec` (`-150..280 B` directly + `-52,000` verify cycles):**
   - Replacing 40-limb big-int mixed-radix `unpack_sig`/`pack_sig` (`2,040 B` across `sign` + `verify`, `~58,000` verify cycles) with absorbed-state 64-bit rANS (`B = 2^32, L_0 = 2^24`, absorbing `32` bits of `mid`, `< 0.002`-bit loss within `0.0063`-bit slack) simultaneously cuts `A` and unlocks de-unrolling `CODE_build_dp0_only` (`-120 B`) and runtime `cw` DP generation (`-80..140 B`).
