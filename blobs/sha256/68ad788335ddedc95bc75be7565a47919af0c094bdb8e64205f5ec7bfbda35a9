# Annotated Bibliography — `eigenlabs/shrincspl-us/full`

> **Benchmark:** `eigenlabs/shrincspl-us/full` ([Layr-Labs/shrincs.golf](https://github.com/Layr-Labs/shrincs.golf))  
> **Companion files:** [`bibliography.json`](bibliography.json) (I-JSON structured metadata, `CC0-1.0`) · [`shrincs-golf.bib`](shrincs-golf.bib) (BibTeX, `CC0-1.0`)  
> **Licence & Rights Notice:** This prose synthesis and bibliographic annotation layer is licensed under **`CC-BY-4.0`**. All cited papers, standards, and third-party software repositories remain the property of their respective authors under their original copyrights and licences; nothing here relicenses third-party work.

---

## Executive Summary

This bibliography curates **48 primary sources** across three technical domains governing the `eigenlabs/shrincspl-us/full` Lean-certified stateless hash-based signature golf benchmark (minimizing composite score `(S << 26) | A`, subject to universal verification cycles `C <= 200 * S`, verification compressions `5024 * N_v <= 4121 * S`, execution limit `< 2^36` cycles, and `24 GiB` CI Lean kernel replay):

| Domain | Scope | Total | `deployed` | `surpassed` | `positive_lead` | `refuted_negative` | `foundational` |
|---|---|---:|---:|---:|---:|---:|---:|
| **A** | Stateless Hash-Based Signatures, Combinatorial Coding & ANS | **28** | 10 | 6 | 2 | 3 | 7 |
| **B** | Executable & Bytecode Compression | **15** | 3 | 0 | 6 | 6 | 0 |
| **C** | RV64IM Superoptimization & Formal Kernel Proof Engineering | **5** | 5 | 0 | 0 | 0 | 0 |
| **Total** | **All Curated Primary Sources** | **48** | **18** | **6** | **8** | **9** | **7** |

### Status Legend (`status_in_shrincspl_us`)

- **`deployed`**: Actively used in the promoted `S = 2,755` / `S = 2,756` frontier (`35dcd5a9`, `3e1b5f06`, and validating VM frontier `96230b51`).
- **`surpassed`**: Deployed in earlier generations and subsequently outperformed by stronger mechanisms in `shrincspl-us` (e.g., Octopus superseded by `mBits` matched sparse trees; SPHINCS+C counters superseded by zero-sent-counter `mTop` grinding; BGS-CC extended to 15-round weighted DAG + `smMasked` shared octets).
- **`positive_lead`**: Empirically verified positive opportunity not yet deployed in `master` (`35dcd5a9`), with concrete byte/cycle projections (notably Duda absorbed-state 64-bit rANS for `smallRad`, and adaptive binary range coding `RvExactRange` above the `N* ~ 2,200..2,400`-uop crossover).
- **`refuted_negative`**: Either contract-ineligible under strict statelessness/budgets (`SHRINCS`, `SPHINCS-PE`, Cohen layered-ring high-work point) or rigorously benchmarked as net-negative under RV64IM's 4-byte/instruction cost model (Split-Stream, Lucco SSD, ZX0/Exp-Golomb, Re-Pair, Superoperators, Cooper–McIntosh outlining).
- **`foundational`**: Seminal mathematical, coding-theoretic, or standards literature underpinning the scheme and security model.

---

## Key Takeaways Across Domains

1. **Domain A (`S = 2,755` Ceiling & Absorbed-State rANS Lead):** Every stateless size-reduction advance in the 1992–2026 HBS literature (Bos–Chaum constant-sum antichains, WOTS+C, Octopus, CEDRUS inhomogeneous hypertrees, PORS+FP, BPORS+FP bucket thinning, BPORS-C+BFP leaf hash chains, and BGS-CC guarded DAG sharing) is already deployed or outperformed at `S = 2,755`. With only **`0.0063` bits** of lossless packing slack (`log2(smallRad.prod) = 1247.9937` vs `1,248` bits) and `1/MERKLE_RADIX` consuming **`94.81%`** of `1/2^127` in `J9Bill`, no unexploited stateless cryptographic technique in the literature saves `>= 8` wire bits under tractable Lean proofs. The highest-leverage Domain A lead for `A`-minimization is **Duda absorbed-state 64-bit rANS** (`B = 2^32, L_0 = 2^24`, absorbing `32` bits of `mid`) replacing `FracCodec`'s 40-limb big-int codec (`2,040 B` in `A`, `~58,000` verify cycles) for **`-150..280 B`** and **`-52,000` verify cycles**.
2. **Domain B (Why `ordOnly` Huffman+LZ Dominates Below `2,200` Uops & Where Context-Modeled Range Coding Crosses Over):** Under RV64IM (4 B/insn, no RVC), `3e1b5f06`'s `ordOnly` canonical Huffman + `vmSlot` register permutation + unified `tagInfo` biased-LZ unpacker (`84w = 336 B` `KgVm`, `94w = 376 B` `SgVm`; refined in `#932`/`#934` via joint table-search + backward-excess DP) outperforms generic `lzma -9` by `> 1,100 B`, Split-Stream/SSD by `+227..+476 B`, Static rANS by `+88..+279 B`, ZX0/Exp-Golomb by `+186..+369 B`, and Re-Pair/Superoperators by `+15..+46 B`. Above **`N* ~ 2,200..2,400` non-`none` uops**, **adaptive context-modeled binary range coding** (`RvExactRange` / `CtxRC-v5` `RcDec`, `278..297w`, unifying Witten–Neal–Cleary / Moffat–Neal–Witten interval renormalization, SAMC Markov contexts, LZMA 11-bit prob updates, and Shrinkler `range=1` auto-renorm eliminating `11w` `RC_INIT`) beats Huffman+LZ cleanly, compressing `4,238` verbatim `HEAD` signer uops to `1.816 B/uop` (`11,681–11,769 B` clean; `10,597 B` compacted).
3. **Domain C (RV64IM Cost-Model Inversion & Lean 4 Kernel Replay):** Because `ShrincsGolf/Riscv.lean` prices `mul`/`divu`/`remu` at **4 cycles** (1 word) vs 1 cycle for RV64I ALU ops, Granlund–Montgomery magic multiplication (`3w, 6 cyc`) is *larger* than hardware `divu`/`remu` (`1w, 4 cyc`), while Solinas pseudo-Mersenne reductions (`P_F = 135*2^121 - 7`, `2^128 - 159`, `2^128 - 1`), Warren bit idioms, and Massalin-style fallthrough superoptimization drive `verifyImage` down to `4,768 B` and `KgVm` to `2,550 B`. In Lean 4 (`v4.33.1`), `24 GiB` CI safety requires `set_option Elab.async false`, splitting `UnsentTab60A..D` (`13` modules), `BudCode.foldRowFast` let-hoisting (`28.46 -> 16.91 GiB`), `SkelCorrFts` splitting, avoiding coarse `import Mathlib.Tactic` (`#930` `exit 255`), explicit 4-case `CodeWMeanThy.last_le` (`#925` `exit 139` fix in `#932`), and extracting single-iteration loop lemmas so `symRun` `Result` ASTs never unfold inside `omega`.

---

## Domain A: Stateless Hash-Based Signatures, Combinatorial Subset/Constant-Sum Coding & ANS

| Cite Key | Authors (Year) | Venue / Identifier | Status | Wiki Concepts | Core Mapping to `shrincspl-us` |
|---|---|---|---|---|---|
| `schalkwijk1972algorithm` | Schalkwijk (1972) | IEEE Trans. IT · `doi:10.1109/TIT.1972.1054832` | `foundational` | `02`, `03` | Binomial ranking/unranking of constant-weight sequences; overflows 64b for `k=11..22, s=440`. |
| `cover1973enumerative` | Cover (1973) | IEEE Trans. IT · `doi:10.1109/TIT.1973.1054929` | `foundational` | `02`, `03` | Lexicographic enumerative source coding underpinning `WotsDp` and `SmallCw` unranking. |
| `bos1992provably` | Bos & Chaum (1992) | CRYPTO '92 · `doi:10.1007/3-540-48071-4_1` | `deployed` | `02`, `03` | Constant-sum antichain OTS eliminating checksums (`htV = 440/399`, `CodeW` sums `8,9,9,19`). |
| `dods2005hash` | Dods, Smart & Stam (2005) | IMACC 2005 · `doi:10.1007/11586821_8` | `foundational` | `01`, `03` | Foundational Merkle/Winternitz parameterization framework. |
| `duda2009ans` | Duda (2009) | `arXiv:0902.0271` | `positive_lead` | `05`, `08` | Original Asymmetric Numeral Systems theory; basis for Wave-2 `smallRad` rANS codec. |
| `huelsing2013wotsplus` | Hülsing (2013) | AFRICACRYPT '13 · `ePrint:2017/938` | `deployed` | `01`, `03` | Domain-tweaked W-OTS+ hash chains deployed as 64-byte single-block ROM chains. |
| `duda2013ans` | Duda (2013) | `arXiv:1311.2540` | `positive_lead` | `05`, `08` | Absorbed-state 64-bit rANS (`B=2^32, L_0=2^24`, `<0.002`-bit loss): `-150..280 B`, `-52k` vf cyc. |
| `bernstein2015sphincs` | Bernstein et al. (2015) | EUROCRYPT '15 · `ePrint:2014/795` | `foundational` | `01`, `11` | Stateless hypertree + FTS architecture (~41 KB -> 2,755 B in `shrincspl-us`). |
| `aumasson2017gravity` | Aumasson & Endignoux (2017) | CT-RSA '18 · `ePrint:2017/933` | `surpassed` | `04`, `11` | Gravity-SPHINCS, PORS, and Octopus deduplication; surpassed by `mBits` matched sparse trees. |
| `bernstein2019sphincsplus` | Bernstein et al. (2019) | ACM CCS '19 · `ePrint:2019/655` | `surpassed` | `01`, `04`, `11` | SPHINCS+ / FORS framework instantiated as initial benchmark baseline (`S = 5,776 B`). |
| `kudinov2021wotsplus` | Kudinov, Kiktenko & Fedorov (2021) | Mat. Vopr. Kript. · `arXiv:2002.07420` | `foundational` | `01`, `03` | Updated W-OTS+ security bounds motivating mechanized ROM per-query survival proofs (`J9Bill`). |
| `perin2021wotscs` | Perin, Zambonin, Custódio, Moura & Panario (2021) | JCEN 11(4) · `doi:10.1007/s13389-021-00264-9` | `deployed` | `03`, `09` | `Wots-cs` bounded-composition unranking deployed via DP (`WotsDp`); PIE formula refuted on RV64IM. |
| `zhang2022sphincsalpha` | Zhang, Cui & Yu (2022) | `ePrint:2022/059` | `deployed` | `03`, `11` | SPHINCS-alpha compact high-radix constant-sum WOTS deployed in 4-layer hypertree. |
| `huelsing2022recovering` | Hülsing & Kudinov (2022) | ASIACRYPT '22 · `ePrint:2022/346` | `foundational` | `01`, `03` | Tight SPHINCS+ security proof (`WOTS-TW`); baseline before direct Lean ROM reductions. |
| `huelsing2022sphincsplusc` | Hülsing, Kudinov, Ronen & Yogev (2022) | IEEE S&P '23 · `ePrint:2022/778` | `surpassed` | `01`, `03`, `11` | SPHINCS+C (`WOTS+C`, `FORS+C`); surpassed by zero-sent-counter (`htMaxCtr=1`) `mTop` pairs. |
| `koelbl2022note` | Kölbl & Philipoom (2022) | `ePrint:2022/1725` | `deployed` | `01`, `11` | Tighter parameter tuning for limited signature quotas (`2^20..2^40`), deployed for `LIFETIME=2^40`. |
| `zhang2023revisiting` | Zhang, Cui & Yu (2023) | `ePrint:2023/850` | `deployed` | `01`, `03` | Size-optimality proof for symmetric constant-sum WOTS (`(21,54,440)` / `(22,43,399)`). |
| `fluhrer2024smaller` | Fluhrer & Dang (2024) | `ePrint:2024/018` | `deployed` | `01`, `11` | Limited-quota SPHINCS+ hypertree/FTS co-optimization reflected in 4-layer unbalanced HT. |
| `nist2024fips205` | NIST (2024) | FIPS PUB 205 · `doi:10.6028/NIST.FIPS.205` | `foundational` | `01`, `11` | Standardized SLH-DSA-128s (`7,856 B` at `2^64`) reference benchmark. |
| `abri2025porsfp` | Abri & Katz (2025) | CRYPTO '26 · `ePrint:2025/2069` | `surpassed` | `01`, `02`, `04` | PORS+FP forced pruning via rejection sampling; surpassed by BGS DAG + `mBits` + `CodeW`. |
| `kudinov2025shrincs` | Kudinov & Nick (2025) | `ePrint:2025/2203` | `refuted_negative` | `01`, `11` | SHRINCS hybrid stateful XMSS + stateless fallback; stateful path ineligible under stateless contract. |
| `qin2025cedrus` | Qin, Sun & Zheng (2025) | `ePrint:2025/2236` | `deployed` | `01`, `03` | CEDRUS inhomogeneous hypertrees/chains (`htN = [512,992,512,412]`, alternating WOTS shapes). |
| `ren2026bporsfp` | Ren, Zhang & Yu (2026) | `ePrint:2026/1328` | `deployed` | `01`, `02` | BPORS+FP bucket thinning deployed via route-dependent `U in {16, 32, 64}` round-0 owners. |
| `ren2026sphincspe` | Ren, Zhang, Cui & Yu (2026) | `ePrint:2026/1708` | `refuted_negative` | `01` | SPHINCS-PE precomputed upper episodes; violates stateless self-contained verification. |
| `wang2026bporscbfp` | Wang, Liu, Cui, Hu & Yu (2026) | `ePrint:2026/2374` | `surpassed` | `01`, `02` | BPORS-C+BFP FTS leaf hash chains + constant sum; surpassed by 15-round weighted BGS DAG. |
| `ren2026bgscc` | Ren & Yu (2026) | `ePrint:2026/2502` | `surpassed` | `01`, `02`, `11` | BGS-CC guarded-sharing DAG (`dc263c83` `S=2,998 B`); extended with `CodeW`, `smMasked`, Newton-diff PRF. |
| `zambonin2026iwoca` | Zambonin, Rosa, Custódio & Panario (2026) | IWOCA '26 · `doi:10.1007/978-3-032-27732-9_36` | `deployed` | `03`, `05`, `09` | 1-level balanced split (`11 + 10/11`) deployed; deeper `H(k)` recursion hurts RV64IM `A`. |
| `cohen2026layeredring` | Cohen (2026) | GitHub (`bramcohen/layered-ring-hash-signatures`) | `refuted_negative` | `01`, `02` | Layered-ring FTS (`2,561 B` at ~8x sign work); exceeds `BUDGET_SIGN` and lacks tight formal proof. |

---

## Domain B: Executable & Bytecode Compression

| Cite Key | Authors (Year) | Venue / Identifier | Status | Wiki Concepts | Core Mapping to `shrincspl-us` |
|---|---|---|---|---|---|
| `witten1987arithmetic` | Witten, Neal & Cleary (1987) | CACM 30(6) · `doi:10.1145/214762.214771` | `positive_lead` | `07`, `08` | Finite-precision integer arithmetic/range coding invariants underpinning `RcDec` and `SgOptRcBoot`. |
| `larmore1990package` | Larmore & Hirschberg (1990) | JACM 37(3) · `doi:10.1145/79147.79150` | `deployed` | `07`, `08` | Package-Merge optimal length-limited Huffman codes deployed in `KgVm`/`SgVm` (`MAX_HLEN = 8..9`). |
| `proebsting1995superoperators` | Proebsting (1995) | ACM POPL '95 · `doi:10.1145/199448.199526` | `refuted_negative` | `06`, `08` | VM superoperators break 1:1 PC correspondence; unpacker 2-uop macros lose `+21.6..+36.5 B` net. |
| `katajainen1995package` | Katajainen, Moffat & Turpin (1995) | ISAAC '95 · `doi:10.1007/BFb0015404` | `deployed` | `07`, `08` | Space-economical boundary Package-Merge paired with backward-DP LZ parsing (`-32..-96 B` in `#921`, `#932`, `#934`). |
| `ernst1997code` | Ernst, Evans, Fraser, Lucco & Proebsting (1997) | ACM PLDI '97 · `doi:10.1145/258915.258947` | `refuted_negative` | `07`, `08` | Split-stream loses `+384..+476 B` (excl. decoder); 2-entry MRU loses `+48..+109 B`; only `prev_rd` wins (`-2..18 B`). |
| `moffat1998arithmetic` | Moffat, Neal & Witten (1998) | ACM TOIS 16(3) · `doi:10.1145/290159.290162` | `positive_lead` | `07`, `08` | Low-precision shift-based prob scaling `(range>>11)*(delta+1024)` and `range=1` byte renorm (`CtxRC-v5`). |
| `cooper1999enhanced` | Cooper & McIntosh (1999) | ACM PLDI '99 · `doi:10.1145/301618.301655` | `refuted_negative` | `06`, `08` | Procedural outlining superseded by biased-LZ copy tokens; register renaming echoed by `vmSlot`. |
| `fraser1999automatic` | Fraser (1999) | ACM PLDI '99 · `doi:10.1145/301618.301672` | `positive_lead` | `07`, `08` | Statistical field context modeling informing `prev_rd`/`prev_r1` predictors and `CtxRC-v5` order-1 `vop` trees. |
| `lekatsas1999samc` | Lekatsas & Wolf (1999) | IEEE TCAD 18(12) · `doi:10.1109/43.811317` | `positive_lead` | `08` | SAMC Markov arithmetic code compression; ancestor of `CtxRC-v5` (`278..297w`, `1.816 B/uop` above `N*`). |
| `pavlov1999lzma` | Pavlov (1999) | 7-Zip LZMA SDK (`7-zip.org/sdk.html`) | `positive_lead` | `08` | Generic `lzma -9` loses `>1,100 B` (`8,453 B` on `4,341` signer slots), but LZMA's 11-bit prob + shift-4 EMA powers `CtxRC-v5`. |
| `larsson2000repair` | Larsson & Moffat (2000) | Proc. IEEE 88(11) · `doi:10.1109/5.892708` | `refuted_negative` | `08` | Recursive Re-Pair grammar saves `-10..-21 B` payload vs `+56 B` decoder (`+35.5..+45.9 B` net loss). |
| `lucco2000split` | Lucco (2000) | ACM PLDI '00 · `doi:10.1145/349299.349307` | `refuted_negative` | `08` | Skeleton-plus-immediate split-stream loses `+227..+289 B` (excl. decoder); 63..75% of matches already share immediates. |
| `latendresse2005huffman` | Latendresse & Feeley (2005) | Sci. Comput. Program. 57(3) · `doi:10.1016/j.scico.2004.08.004` | `deployed` | `06`, `07`, `08` | Canonical Huffman bytecode interpreters; mirrored by `ordOnly` Huffman + unified `tagInfo` (`84w KgVm`, `94w SgVm`). |
| `christensen2013shrinkler` | Christensen (2013) | GitHub (`askeksa/Shrinkler`) | `positive_lead` | `08` | Zero-init signed delta probs and `range=1` while-renorm (`-11w` `RC_INIT`) power `RvExactRange` and `CtxRC-v5`. |
| `saukas2021zx0` | Saukas (2021) | GitHub (`einar-saukas/ZX0`) | `refuted_negative` | `08` | Pure ZX0 loses `+1,263..+1,641 B`; Exp-Golomb+`rep0` loses `+186..+369 B`; `db==0` `rep0` on `3e1b5f06` loses `+3..+15 B`. |

---

## Domain C: RV64IM Superoptimization & Formal Kernel Proof Engineering

| Cite Key | Authors (Year) | Venue / Identifier | Status | Wiki Concepts | Core Mapping to `shrincspl-us` |
|---|---|---|---|---|---|
| `massalin1987superoptimizer` | Massalin (1987) | ACM ASPLOS II · `doi:10.1145/36206.36194` | `deployed` | `06`, `09` | Exhaustive short-sequence & fallthrough idioms (`vmKgCode` `153w` zero-operand fallthroughs, `0xffc` fetch faults). |
| `granlund1994division` | Granlund & Montgomery (1994) | ACM PLDI '94 · `doi:10.1145/178243.178249` | `deployed` | `09` | ISA cost-model inversion: 4-cycle `divu`/`remu` beats `mulhu`; word-aligned `64+56+15` `div135` saves `16 B` each in `smV`/`sg_sm`. |
| `solinas1999generalized` | Solinas (1999) | UW CORR 99-39 (`CORR:99-39`) | `deployed` | `09` | Pseudo-Mersenne reductions: `P_F = 135*2^121 - 7` (`-48 B` `mulmod`+`poly_at`), `2^128-159` (`-20 B`), `2^128-1` (`-8 B`). |
| `warren2012hackers` | Warren, Jr. (2012) | Addison-Wesley · `ISBN:978-0-321-84268-8` | `deployed` | `09` | Bit-level identities: mod-64 negation shift masks, `slli 62; blt` 2-bit dispatch, `4 = -1 mod 5` fold. |
| `demoura2021lean4` | de Moura & Ullrich (2021) | CADE-28 · `doi:10.1007/978-3-030-79876-5_37` | `deployed` | `06`, `10` | Pinned Lean `v4.33.1` kernel & `lean4export` replay under `24 GiB` CI cgroup (`UnsentTab60`, `BudCode.foldRowFast`, `-11.55 GiB` RSS). |

---

## Concept-to-Citation Cross-Reference Matrix

Mapping every semantic-wiki concept slug (`wiki/01` through `wiki/12`) to its supporting primary literature:

| Wiki Concept Slug | Primary Cite Keys |
|---|---|
| `01-scoring-and-s2755-frontier` | `dods2005hash`, `huelsing2013wotsplus`, `bernstein2015sphincs`, `bernstein2019sphincsplus`, `kudinov2021wotsplus`, `huelsing2022recovering`, `huelsing2022sphincsplusc`, `koelbl2022note`, `zhang2023revisiting`, `fluhrer2024smaller`, `nist2024fips205`, `abri2025porsfp`, `kudinov2025shrincs`, `qin2025cedrus`, `ren2026bporsfp`, `ren2026sphincspe`, `wang2026bporscbfp`, `ren2026bgscc`, `cohen2026layeredring` |
| `02-bgs-cc-and-unsenttab60` | `schalkwijk1972algorithm`, `cover1973enumerative`, `bos1992provably`, `abri2025porsfp`, `ren2026bporsfp`, `wang2026bporscbfp`, `ren2026bgscc`, `cohen2026layeredring` |
| `03-wots-plus-c-grinding` | `schalkwijk1972algorithm`, `cover1973enumerative`, `bos1992provably`, `dods2005hash`, `huelsing2013wotsplus`, `kudinov2021wotsplus`, `perin2021wotscs`, `zhang2022sphincsalpha`, `huelsing2022recovering`, `huelsing2022sphincsplusc`, `zhang2023revisiting`, `qin2025cedrus`, `zambonin2026iwoca` |
| `04-octopus-merkle-merging` | `aumasson2017gravity`, `bernstein2019sphincsplus`, `abri2025porsfp` |
| `05-lead-absorbed-state-rans` | `duda2009ans`, `duda2013ans`, `zambonin2026iwoca` |
| `06-harvard-bytecode-vm-proofs` | `proebsting1995superoperators`, `cooper1999enhanced`, `latendresse2005huffman`, `massalin1987superoptimizer`, `demoura2021lean4` |
| `07-lz-package-merge-vmslot` | `witten1987arithmetic`, `larmore1990package`, `katajainen1995package`, `ernst1997code`, `moffat1998arithmetic`, `fraser1999automatic`, `latendresse2005huffman` |
| `08-entropy-coding-crossover-and-negatives` | `duda2009ans`, `duda2013ans`, `witten1987arithmetic`, `larmore1990package`, `proebsting1995superoperators`, `katajainen1995package`, `ernst1997code`, `moffat1998arithmetic`, `cooper1999enhanced`, `fraser1999automatic`, `lekatsas1999samc`, `pavlov1999lzma`, `larsson2000repair`, `lucco2000split`, `latendresse2005huffman`, `christensen2013shrinkler`, `saukas2021zx0` |
| `09-rv64im-superoptimization-catalog` | `perin2021wotscs`, `zambonin2026iwoca`, `massalin1987superoptimizer`, `granlund1994division`, `solinas1999generalized`, `warren2012hackers` |
| `10-lean4-kernel-replay-memory` | `demoura2021lean4` |
| `11-yukon-submission-evolution` | `bernstein2015sphincs`, `aumasson2017gravity`, `bernstein2019sphincsplus`, `zhang2022sphincsalpha`, `huelsing2022sphincsplusc`, `koelbl2022note`, `fluhrer2024smaller`, `nist2024fips205`, `kudinov2025shrincs`, `ren2026bgscc` |
| `12-research-commons-v1-rc1-evaluation` | *(Protocol & commons evaluation grounded in `research-commons` `v1.0.0-rc.1` design notes and Track A dogfooding artifacts.)* |
