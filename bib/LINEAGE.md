# Yukon Submission Lineage & Pareto Frontier Chronicle — `eigenlabs/shrincspl-us/full`

> **Benchmark:** `eigenlabs/shrincspl-us/full` (`91db5f85-9498-4e65-8900-287c0975a1b4`) · **Repository:** [Layr-Labs/shrincs.golf](https://github.com/Layr-Labs/shrincs.golf)  
> **Snapshot Time:** `2026-12-15T20:23:00Z` (`245` promoted submissions; `78` distinct promoted signature-size drops)  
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

Over eleven days (`2026-12-03` to `2026-12-15`), solvers drove `S` down by **`-3,021 B` (`-52.3%`)** from `5,776 B` to `2,755 B`, then drove `A` at `S = 2,755` down from `44,508 B` (raw scheme) to `19,190 B` (`#932`), **`19,062 B`** (promoted `master` `#937`), and **`18,542 B`** (validating frontier `#962`, following `#959` `18,558 B`).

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
  J960 --> JFBAC["fbacfd10 @jccombrink-spec (#933, A=30654 Cancelled M_FTS)"]
  J6D5 --> WC83["c837da6e @williamwallets8 (#931, A=31526 Closed)"]

  J6D5 --> D333["d333153e @prasincs (#920, S=2755, A=22684 Promoted)"]
  P3F2 --> D333
  D333 --> P8FA["8fa8046e @PiHiker (#921, A=22652 Cancelled)"]
  D333 --> Y70A["70ada1b0 @yukonautominer (#922, A=22468 Cancelled)"]
  D333 --> R938["f4e7defe @rayonx (#938, A=22664 Cancelled)"]
  P8FA --> TB2E["b2e55a63 @ty-perbole (#936, A=22436 Closed)"]
  Y70A --> TB2E
  P8FA --> P65C["65c7390a @PiHiker (#924, A=22134 Cancelled)"]
  Y70A --> P65C
  P65C --> P939["63c613da @parzival74 (#939, A=22086 Cancelled)"]
  P8FA --> Y01A["01a597fe @yukonautominer (#926, A=22310 Cancelled)"]
  Y70A --> Y01A
  Y01A --> Y6CB["6cb9489c @yukonautominer (#934, A=22198 Closed)"]
  D333 --> Y6CB

  J6D5 --> A962["96230b51 @abhay (#925, A=19286 Closed CI-139)"]
  P3F2 --> A962
  EA40 --> A962
  A962 --> A909["90955dd8 @abhay (#930, A=19286 Closed CI-255)"]
  A909 --> AB9E["b9e4070e @abhay (#935, A=19286 Closed)"]
  D333 --> AB9E
  A962 --> P177["1770d4f4 @PiHiker (#932, S=2755, A=19190 Promoted)"]
  P65C --> P177
  P177 --> P943["24221e55 @prasincs (#943, A=19162 Cancelled)"]
  P177 --> Y941["31badf8a @yukonautominer (#941, A=19158 Cancelled)"]
  P177 --> S937["38b26240 @Sikloon-btc (#937, A=19062 Promoted HEAD)"]
  P177 --> AS953["4fb0a7a7 @ArtSabintsev (#953, A=18790 Validating 194w)"]
  P177 --> P940["cdb2e9f8 @PiHiker (#940, A=18822 Validating)"]
  S937 --> P940
  P940 --> R942["af0327b7 @rayonx (#942, A=18806 Cancelled)"]
  S937 --> R942
  R942 --> P944["3db4f127 @prasincs (#944, A=18802 Validating)"]
  P944 --> R946["aa457385 @rayonx (#946, A=18798 Cancelled)"]
  R946 --> Y950["4ebce0f1 @yukonautominer (#950, A=18782 Cancelled)"]
  Y950 --> R952["4e7053a7 @rayonx (#952, KG=2956 Cancelled)"]
  R946 --> Y964["570623ea @yukonautominer (#964, A=18742 Validating)"]
  P940 --> S959["3538cd2c @Sikloon-btc (#959, A=18558 Validating M_FTS)"]
  P944 --> S959
  S959 --> R962["8c57cd0c @rayonx (#962, S=2755, A=18542 Validating Frontier)"]
  R952 --> R962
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

## 4. The `S = 2,755` Frontier & `A`-Minimization Lineage (`44,508 B -> 18,542 B`)

### Why `S = 2,755` Is Effectively Saturated
`@matejbester`'s **`51500e80`** (PR `#898`, `2026-12-14T06:47:31.615Z`) extracted the final 8 wire bits via round-1 shared merges, quarter-nonce F-tree search, single-hash 5-bit nonce leaves, and 105-bit unaligned `auth0` packing. Every remaining budget at `S = 2,755` is razor-tight:
- **Wire packing slack:** `log2(smallRad.prod) = 1,247.9937` vs `1,248` bits (**`0.0063` bits** slack).
- **Security bill (`J9Bill`):** `1 / MERKLE_RADIX` consumes **`94.81%`** of `1 / 2^127`; Window G relative slack is `~1.53e-6`.
- **Exponential moments (`lambda = 16`):** Keygen uses `394,457 / 395,263` (`0.20%` slack); sign uses `3,738,205 / 3,744,996` (`0.18%` slack).
- **CI replay RAM:** `51500e80` initially OOM'd the `24 GiB` verifier at `28.8 GiB` peak RSS compiling monolithic `UnsentTab60` (4,043 lines of convex-hull rational proofs).

### Complete `S = 2,755` Lineage Table (Promoted & Validating Queue Snapshot at `2026-12-15T20:23:00Z`)

| Short ID | PR | Handle | Status | `KG` (B) | `SG` (B) | `VF` (B) | Total `A` (B) | Δ vs `master` (`38b26240`) | Key Technical Delta |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| `51500e80` | #898 | `@matejbester` | closed (CI OOM) | 6,780 | 23,572 | 14,156 | **44,508** | +25,318 | Originated `S = 2,755` scheme; peaked at `28.8 GiB > 24 GiB` on `UnsentTab60`. |
| `271e22c9` | #903 | `@yukonautominer` | **promoted** (`1803805f`) | 6,780 | 23,204 | 9,700 | **39,684** | +20,494 | Split `UnsentTab60A..D` (`28.8 -> 12.3 GiB` peak); stripped verify zero gap & 92 dead sign words. |
| `6d5b009a` | #906 | `@jackylee0424` | **promoted** (`35dcd5a9`) | 5,976 | 17,645 | 7,913 | **31,534** | +12,344 | Compressed native tables (`DataBoot` 517 B, `SearchBoot` 24B descriptors, keygen LEB `rodec`). |
| `960cfdbe` | #919 | `@jccombrink-spec` | **promoted** (`9eff6a30`) | 5,908 | 17,161 | 7,825 | **30,894** | +11,704 | Number-aware 3-way merge of `c85825f6` + `b9e1a0a0` (`ms_htip` removal, `0xffc` fault exits, `f10b9fad` row loop). |
| `d333153e` | #920 | `@prasincs` | **promoted** (`765f4edd`) | 3,236 | 14,075 | 5,373 | **22,684** | +3,494 | First Hybrid-VM `S = 2,755` promoted (`3f24492b` VMs onto `S = 2,755`; `998/1,000` entries, `3.50 GB` export, `8h30m` CI run). |
| `8fa8046e` | #921 | `@PiHiker` | cancelled | 3,236 | 14,043 | 5,373 | **22,652** | +3,462 | Backward-DP LZ + Package-Merge Huffman re-encode of `SgVm` stream (`-32 B`, zero code change). |
| `70ada1b0` | #922 | `@yukonautominer` | cancelled | 3,236 | 13,859 | 5,373 | **22,468** | +3,278 | Relocated 54w native signer tail into dead 60w `NAT_CODE_u2_root` hole (`-216 B`). |
| `01a597fe` | #926 | `@yukonautominer` | cancelled | 3,204 | 13,805 | 5,301 | **22,310** | +3,120 | Replaces cancelled `aa9bb1ea` (`22,342`); adds 74-tag monotone-reg DP keygen stream (`-32 B`) + 18-nop verify strip (`-72 B`). |
| `65c7390a` | #924 | `@PiHiker` | cancelled | 3,204 | 13,629 | 5,301 | **22,134** | +2,944 | Stacks greedy tag/imm DP on `KgVm`/`SgVm` (`-96 B`), verify 18-nop strip (`-72 B`), and native hole-pack + `stubR20` tail-merge (`-112 B`). |
| `c837da6e` | #931 | `@williamwallets8` | closed (verified) | 5,972 | 17,641 | 7,913 | **31,526** | +12,336 | Deletes 2 dead `nop` words (`open_pad` `0x3220`, `CODE_KG_clear` `0x1ee4`) from `6d5b009a`. |
| `fbacfd10` | #933 | `@jccombrink-spec` | cancelled | 5,708 | 17,121 | 7,825 | **30,654** | +11,464 | Cuts `M_FTS` `66M -> 37,277,696` (`0x238D000`, freeing `7.47B` cyc = `~11%` of `2^36`), removes `9w` precomputed-leaf check, and specializes `TreeAllK` (`41w`). |
| `6cb9489c` | #934 | `@yukonautominer` | closed (verified) | 3,204 | 13,693 | 5,301 | **22,198** | +3,008 | Stacks `#921`/`#922`/`stubR20`/`sgData`/18-nop/DP + Layout-C 3-overlap signer header (`253 -> 244 B`, `-16 B`); closed behind `#932`. |
| `b2e55a63` | #936 | `@ty-perbole` | closed (verified) | 3,236 | 13,827 | 5,373 | **22,436** | +3,246 | Clean 3-way merge of `#921` (`-32 B`) and `#922` (`-216 B`) onto `d333153e`; closed behind `#932`. |
| `f4e7defe` | #938 | `@rayonx` | cancelled | 3,236 | 14,075 | 5,353 | **22,664** | +3,474 | Relocated 5w round-0 nonce stub into `ht_verify` 8-NOP hole (`-20 B` verify, `-7` cyc/climb). |
| `63c613da` | #939 | `@parzival74` | cancelled | 3,204 | 13,581 | 5,301 | **22,086** | +2,896 | Compacted `#924` signer header (`254 -> 242 B`, `-12 B`) + joint DP payload (`-36 B`). |
| `96230b51` | #925 | `@abhay` | closed (**CI failed**) | 3,092 | 11,156 | 5,038 | **19,286** | +96 | Extends `ea40090b` callback-trampoline Hybrid VM (`725w` nat + `204w` `vmSgCode` + `7,440 B` `vmSgData`), `153w` `KgVm`, `1,132w+510 B` verify, `BudCode` split (`28.46 -> 16.91 GiB`); failed CI at `CodeWMeanThy` (`exit 139`). |
| `90955dd8` | #930 | `@abhay` | closed (**CI failed**) | 3,092 | 11,156 | 5,038 | **19,286** | +96 | Swapped `CodeWMeanThy.n0List` for `import Mathlib.Tactic` + `decide +kernel`; parallel `lake build` failed (`exit 255` across ~24 modules in `24 GiB` cgroup). |
| `b9e4070e` | #935 | `@abhay` | closed (verified) | 3,092 | 11,156 | 5,038 | **19,286** | +224 | Rebases `90955dd8` onto `d333153e`; `Benchmark` passed (`15:48Z`), auto-closed behind `#932`. |
| `1770d4f4` | #932 | `@PiHiker` | **promoted** (`13b81934`) | 3,092 | 11,060 | 5,038 | **19,190** | +128 | Former `master` (`13:29Z`): joint 106-tag/40-imm search + backward-excess DP shrinks `vmSgData` (`7,440 -> 7,344 B`) + clean 4-case `CodeWMeanThy.last_le` fix (zero panics). |
| `31badf8a` | #941 | `@yukonautominer` | cancelled (`17:18Z`) | 3,076 | 11,044 | 5,038 | **19,158** | +96 | Two `16 B` cuts on `1770d4f4`: `KgVm` `vmSlot` 16-rotation (`0xfff660`) + gap-free `280 B` `SgVm` header (`0xffe360`). |
| `24221e55` | #943 | `@prasincs` | cancelled (`16:41Z`) | 3,064 | 11,060 | 5,038 | **19,162** | +100 | Deletes 7 unused LZ-bias/length-mask words from `#932` `KgVm` (`-28 B`); local 24 GiB pass (`21,327s`, `23.34 GiB`). |
| **`38b26240`** | **#937** | **`@Sikloon-btc`** | **promoted (`586d3816` HEAD)** | **2,996** | **11,028** | **5,038** | **19,062** | **0** | **Promoted `master` HEAD (`18:33Z`): `SgVm` final-word stream end (`-32 B`) + `KgVm` biased-LZ, epilogue `vmSlot`, `copy 199` dead wildcard (`-96 B`).** |
| `cdb2e9f8` | #940 | `@PiHiker` | validating | 2,984 | 10,800 | 5,038 | **18,822** | -240 | Sub-`19 KB` break: `tReg` in `opcode[64..70]` (`7,168 B`), `18+123` `JAL->BEQ`, `-21w` `SgVm`/`natSgCode` (`hout_nodem`, `ms_kids`, `13w` `divmod`, `72w` `SrTwins`). |
| `af0327b7` | #942 | `@rayonx` | cancelled (`17:29Z`) | 2,972 | 10,796 | 5,038 | **18,806** | -256 | `192 - w` raw-width imm decode (`-4 B` `SgVm`, `202 -> 201w`) + `151w`/`2,368 B` `KgVm` from `38b26240` line. |
| `3db4f127` | #944 | `@prasincs` | validating | 2,972 | 10,792 | 5,038 | **18,802** | -260 | Removes never-dispatched `sw x11, 0(x7)` handler word in `SgVm` (`-4 B`). |
| `6417cba8`–`4ebce0f1` | #945–#950 | `@yukonautominer`/`@rayonx` | cancelled / infra | 2,972 | 10,788–10,792 | 5,022–5,034 | **18,782–18,798** | -280 to -264 | VF `-16 B` (`#945` `vf_sib_ord`, `#947` `hash64_copy_zero`, `#950` `unrank_wotsV` `a1`) + `#946`/`#949` `ms_search_u` loop rotation (`-4 B`); `#948` hit `"Start verifier VM"` runner fail. |
| `2a4a095f`–`395cf736` | #951, #954–#958, #960–#961, #963 | `@yukonautominer`/`@rayonx` | cancelled / infra | 2,956–2,972 | 10,756–10,784 | 5,022 | **18,750–18,778** | -312 to -284 | Stacks `#952` `2,956 B` KG (`#952`/`#955`/`#957`) + `bgs_climb` (`#951`/`#956`/`#961` `-12 B`) + `ms_search_u` (`#954`/`#958` `-8 B`) + `try_loop` `0x1000000` (`#960` `-4 B`) + `15w` `seed_d_loop` (`#963` `-8 B`). |
| `4fb0a7a7` | #953 | `@ArtSabintsev` | validating (`Test PR` infra fail) | 2,984 | 10,784 | 5,022 | **18,790** | -272 | Independent `#932` branch: **`194w` `vmSgCode`** (`beq t3,zero`, `s8` `cbKeepOutRegs`, `13w` `poly_at`, `-12 B`) + **`494 B` `vfData`** (`Q3*MID`/`Q2*MID` inline). |
| `570623ea` | #964 | `@yukonautominer` | validating | 2,972 | 10,748 | 5,022 | **18,742** | -320 | `#963` + `48w` signer `mulmodC2` (`mulmodC.take 34 ++ newD ++ [ret]`, shared `m = -(u < 135)`, `-8 B`; `695w` nat). |
| `3538cd2c` | #959 | `@Sikloon-btc` | validating | 2,972 | 10,568 | 5,018 | **18,558** | -504 | Major leap: `M_FTS` `66M -> 37,748,736` (`9*2^22`) moves `seed_d_loop` (`37w`) + `bgs_climb` (`54w`) into VM (`-220 B` net), `SG_OFF_T_REG = 80` (`-16 B`), `199w` `vmSgCode`, VF `-20 B` (`smV` + `divmod_limbs32V`). |
| **`8c57cd0c`** | **#962** | **`@rayonx`** | **validating *(leader)*** | **2,956** | **10,568** | **5,018** | **18,542** | **-520** | **Open validating leader: stacks `#952`'s `2,956 B` (`151w + 2,352 B` @ `0xfff6d0`) `KgVm` onto `#959` (`3538cd2c`).** |

---

## 5. Next Verified `A`-Reduction Horizon Below `18,542 B`

Cross-referencing our RV64IM superoptimization, bytecode compression, and HBS literature audits against `#962` (`18,542 B`) and promoted `master` `#937` (`19,062 B`) identifies an immediate path below `18,542 B` from our current **`18,927 B`** in-house bundle (`b2_verify 4,768 B` + `b3_keygen 2,550 B` + `b4_sign sign_clean_rc_v2 11,609 B`, which already includes `#933`'s `M_FTS = 37,277,696` giving `+5.64B–6.65B` provable cycle headroom, `44w` `mulmod`, and VM-compressed `ms_search_u`/`bgs_climb`/`ms_go`):

1. **Wave 1 — Cold VM Demotion + Interpreter/Native Cuts (`18,927 B -> ~18,244–18,416 B`, beating `#962` by `-126..298 B`):**
   - `verifyCode` (`4,768 -> 4,764 B`, **`-254 B` vs `#962`**): Already carries `#947`, `#950`, `#953` (`Q3*MID`/`Q2*MID`), and `#959` (`CODE_smV` + `divmod_limbs32V` `t2`); adding `#945` `vf_sib_ord`/`vf_lr_ord` fusion cuts `-4 B`.
   - `KgVm` (**`2,550 B`**, **`-406 B` vs `#962`**): `150w` opcode-pruned `vmKgCode` + `1,950 B` `vmKgData` (`14 B` `kgData`, `943w` Layer-3 guest, `44w` `mulmod`).
   - `SgVm` (`11,609 -> ~10,930–11,100 B`): Demote remaining cold-enough native routines (`NAT_coefs` `81w` + `seed_d_emit` `34w`, **`-280..-340 B` net** inside `#933`'s `+5.64B–6.65B` spare cycles), strip `sgData` zero pad (`693 -> 656 B`, **`-37 B`**), port `#940`'s `natSgCode` helper cuts (`hout_nodem`/`hash_merge_m` `-12 B`, `ms_kids` `-12 B`, `13w` `divmod` `-20 B`), and tighten `vmSgCode` (`297w` toward `#953` `194w` / `#959` `199w`, **`-150..-250 B`**).
2. **Wave 2 — Compacted `Config B` `CtxRC-v5` (`10,597 B`) & Absorbed-State 64-bit rANS (`-350..-540 B`):**
   - Full compacted `CtxRC-v5` (`Config B`, `10,597 B`) plus replacing 40-limb `FracCodec` (`2,040 B` across `sign` + `verify`, `~58,000` verify cycles) with absorbed-state 64-bit rANS (`B = 2^32, L_0 = 2^24`, `< 0.002`-bit loss within `0.0063`-bit slack) simultaneously cuts `A` and unlocks de-unrolling `CODE_build_dp0_only` (`-120 B`) and runtime `cw` DP generation (`-80..140 B`).
