---
slug: 08-entropy-coding-crossover-and-negatives
title: RV64IM Entropy-Coding Crossover (N* ≈ 2,200–2,400 Uops) and Benchmarked Negative Results
kind: negative_result
status: verified
licence: CC-BY-4.0
cites:
  - witten1987arithmetic
  - ernst1997code
  - moffat1998arithmetic
  - lucco2000split
  - proebsting1995superoperators
  - cooper1999enhanced
  - fraser1999automatic
  - lekatsas1999samc
  - duda2013ans
  - pavlov1999lzma
  - christensen2013shrinkler
  - saukas2021zx0
  - larsson2000repair
  - latendresse2005huffman
relations:
  - rel: refutes
    target: 07-lz-package-merge-vmslot
  - rel: bounds
    target: 06-harvard-bytecode-vm-proofs
---

# RV64IM Entropy-Coding Crossover (`N* ≈ 2,200–2,400` Uops) and Benchmarked Negative Results

Under `shrincspl-us`'s `4 B/instruction` RV64IM cost model (no compressed `RVC` instructions), every extra decoder branch costs `16–24 B` immediately. To avoid investing weeks of Lean 4 `Boot` proof engineering in net-negative compression schemes, all five classical executable-compression literature families were prototyped, **bit-exact round-trip verified** (`assert decoded == uops`), and instruction-audited against `3e1b5f06`'s `kgUops64` (`1,171` uops), `sgUopsOpt` (`1,672` non-`none` uops across `3,567` slots), and a combined `2,843`-uop guest (`Comb2843`) simulating an expanded cold `sign` VM.

## 1. Master Benchmark Table (Bit-Exact Round-Trip Verified)

Baseline is `3e1b5f06` `ordOnly` Canonical Huffman + `vmSlot` + Biased-LZ: `KgVm` `s+h = 2,224 B` (`+ 336 B` dec = **`2,560 B`**); `SgVm` `s+h = 3,344 B` (`+ 376 B` dec = **`3,720 B`**).

| Literature Family & Citations | Concrete Variant Tested | `KgVm` `s+h` | `KgVm` **Net Δ** (incl. dec) | `SgVm` `s+h` | `SgVm` **Net Δ** (incl. dec) | Verdict at `N ≤ 1,700` |
|---|---|---:|---:|---:|---:|---|
| **Baseline (`3e1b5f06`)** | `ordOnly` Canonical Huff + `vmSlot` + Biased-LZ | `2,224 B` | `0 B` (`2,560 B`) | `3,344 B` | `0 B` (`3,720 B`) | Near-optimal |
| **A. Register Caches / MTF** (Ernst '97; Fraser '99) | `2-entry MRU` (in `tReg` / inline) | `2,232 / 2,263 B` | **`+48.2 / +86.9 B`** | `3,361 / 3,405 B` | **`+57.1 / +108.6 B`** | **Refuted** |
| | Global 32-entry `MTF` in `tReg` (`+14w`) | `2,191 B` (`-33.4 B`) | **`+22.5 B`** | `3,298 B` (`-46.3 B`) | **`+9.8 B`** | **Refuted** |
| | Selective tag split `rs1/rs2` (`+8w`) | `2,219 B` | **`+26.6 B`** | `3,333 B` | **`+21.0 B`** | **Refuted** |
| | `tReg` ord `0 = prev_rd` (`+3–4w`, `lbu -7(x8)`) | `2,206 B` (`-18.2 B`) | **`-2.2 to -6.2 B`** | `3,329 B` (`-14.9 B`) | **`-2.9 to +1.1 B`** | **Positive** |
| | Inline 1b `rs2 == prev_rd` + commSwap (`+4w`) | `2,212 B` (`-11.6 B`) | `+4.4 B` | `3,322 B` (`-21.8 B`) | **`-5.8 B`** (`-18 B` DP) | **Positive (`SgVm`)** |
| **B. Split-Stream / Columnar** (Ernst '97 BRISC; Lucco '00 SSD) | `LZ(op_tag) + LZ(all_reg) + Huff(imm)` | `2,608 B` | **`+384 B`** *(excl. dec!)* | `3,820 B` | **`+476 B`** *(excl. dec!)* | **Refuted** |
| | Lucco SSD: `LZ(skeleton) + Huff(imm)` | `2,451 B` | **`+227 B`** *(excl. dec!)* | `3,633 B` | **`+289 B`** *(excl. dec!)* | **Refuted** |
| | Hybrid single-uop `skel-copy + fresh imm` (`+6w`) | `2,226 B` | **`+26.3 B`** | `3,340 B` | **`+19.8 B`** | **Refuted** |
| **C. ZX0 / Exp-Golomb / Static rANS** (Saukas ZX0; Duda rANS) | Pure ZX0 v2 on `raw8`/`cols8` (`~45w`) | `3,643 B` | **`+1,263 B`** | `5,181 B` | **`+1,641 B`** | **Refuted** |
| | Structured Uop + Exp-Golomb + ZX0 `rep0` (`~68w`) | `2,474 B` | **`+186 B`** | `3,817 B` | **`+369 B`** | **Refuted** |
| | ZX0 `rep0` (`db == 0`) added to `3e1b5f06` (`+3w`) | `2,226 B` | **`+14 to +15 B`** | `3,335 B` | **`+3 to +12 B`** | **Refuted** |
| | Static **rANS** (`M = 256/512/1024`) on `tTag/tReg/tImm` | `2,312–2,427 B` | **`+88 to +203 B`** *(excl. dec!)* | `3,475–3,623 B` | **`+131 to +279 B`** *(excl. dec!)* | **Refuted** |
| **D. Adaptive Binary Range Coder** (SAMC '98/'99; Shrinkler; LZMA) | D1: Pure lane-aligned Shrinkler (`raw8`, `~50w`) | `3,547 B` | **`+1,187 B`** | `5,012 B` | **`+1,492 B`** | **Refuted** |
| | D2-Rich: `Laplace + MTF + Markov4 + rep0` (`~155w`) | `2,121 B` (`-103 B`) | `+180 B` | `3,169 B` (`-175 B`) | `+70 B` | **Refuted (`N ≤ 1.7k`)** |
| | **D2-Lean (`RvExactRange`, audited `121w`/`127w`)** | `2,209 B` (`-15 B`) | `+133 B` (`2,693 B`) | `3,283 B` (`-61 B`) | `+71 B` (`3,791 B`) | **WINS at `N ≥ 2,200–2,400`!** |
| **E. Superoperators / Re-Pair** (Proebsting '95; Cooper '99) | 1-deep Tag-Bigram BPE on `tTag` (`+9w`) | `2,214 B` (`-9.5 B`) | **`+26.5 B`** | `3,323 B` (`-20.5 B`) | **`+15.5 B`** | **Refuted** |
| | Recursive Re-Pair grammar (`+14w`) | `2,214 B` (`-10.1 B`) | **`+45.9 B`** | `3,323 B` (`-20.5 B`) | **`+35.5 B`** | **Refuted** |
| | Def-use 2-uop macros (`LUI+ADDI`, `SLLI+ADD`, `LD+SD`, `+14w`) | `2,204 B` (`-19.5 B`) | **`+36.5 B`** | `3,310 B` (`-34.4 B`) | **`+21.6 B`** | **Refuted** |

## 2. Quantitative Diagnosis of Every Negative Result

1. **Split-Stream / Columnar (`+227 to +476 B` payload-only, or `+19.8 to +26.3 B` hybrid):** Splitting `op`, `reg`, and `imm` forces independent LZ pointers and tables per stream. Crucially, **63–75%** of skeleton (`op + regs`) LZ matches already have identical or `±8`-strided immediates (`259/347` `KgVm`, `342/540` `SgVm`), which `3e1b5f06`'s joint biased-LZ copies for `0` bits.
2. **Static rANS replacing `tTag/tReg/tImm` (`+88 to +279 B` payload-only):** Because `ordOnly` canonical Huffman already serializes 68–94 tags in `9 B` and 31 registers in `7–9 B`, static rANS can capture at most **`-10.5 B` (`KgVm`) / `-16.4 B` (`SgVm`)** of fractional-bit $H_0$ redundancy while paying **`+93 to +291 B`** to transmit explicit per-symbol frequency tables—even before adding decoder code.
3. **ZX0 v2 / Exp-Golomb / Generic LZMA (`+186 to +369 B` structured; `+1,263 to +1,641 B` raw):** Removing Huffman tables saves `~187 B` of header + decoder code, but non-geometric RV64IM opcode/register/immediate distributions inflate the bitstream by **`+373 B` (`KgVm`) / `+658 B` (`SgVm`)**. Similarly, generic `lzma` on `4,341` raw signer slots (`#933`) costs `8,453 B` vs `6,775 B` (`+1,678 B`!). Even adding ZX0 `rep0` (`db == 0`) to `3e1b5f06` splits LZ tags by `(len, bias)` and loses **`+3 to +15 B`** net (despite `13.7%` / `22.7%` exact distance repeats).
4. **MTF / 2-entry MRU Caches (`+9.8 to +108.6 B`):** Although global 32-entry MTF trims `33.4 B` (`KgVm`) / `46.3 B` (`SgVm`) off the stream, the 32-byte RAM shift loop (`+14w = +56 B`) outweighs the data gain and introduces mutable cache invariants into `Boot` proofs. Only the **zero-cache `prev_rd` read** (`lbu x14, -7(x8)`) clears the RV64IM decoder-cost hurdle.
5. **Superoperators / Re-Pair / Tag-Bigram BPE (`+15.5 to +45.9 B`):** VM-level superoperators break 1-to-1 guest PC correspondence (`kgUops_len` / `sgCheckAll`). Unpacker-level bigrams and 2-uop def-use macros suffer `tTag` Huffman probability dilution plus `+2 B/rule` in `tagInfo`, capping exact stream+table gains at `-10 to -34 B`—strictly less than the `+36 to +56 B` unpacker dispatcher.

## 3. The Empirical Scaling Crossover & `CtxRC-v5` (`RcDec`) Above `N* ≈ 2,200–2,400` Uops

Although `3e1b5f06` wins for `N ≤ 1,700` uops, first-order opcode Markov correlation `H(op) − H(op|prev_op)` is **`-112.6 B`** (`KgVm`) and **`-155.6 B`** (`SgVm`), and `tTag`/`tagInfo` headers grow with guest size.

An RV64IM-golfed adaptive context-modeled binary range coder (**`RvExactRange` / `CtxRC-v5` `RcDec`**, `vm_rc.py` + `SgOptRcBoot.lean`), synthesizing Witten–Neal–Cleary / Moffat–Neal–Witten finite-precision interval scaling, SAMC Markov contexts, LZMA `11`-bit `shift = 4` EMA updates (`bound = (range >> 11) * (delta + 1024)`), and Shrinkler zero-init tricks, has been implemented and bit-exact verified (`4,238 / 4,238` `HEAD` signer uops; `121w` `KgVm` / `278w–297w` full-featured `SgVm`):
1. **Zero-initialized signed `delta = p − 1024`** (`lh`/`sh` in zeroed `[0xfd9000, 0xfdf000)` RAM, `N_CTX = 3,072` slots) eliminates probability-table initialization.
2. **`range = 1` boot auto-renormalization (`while range < 0x01000000`):** Encoder starts at `range = 0x01000000` (skipping the 2 leading zero bytes `out[0..1]`), and `RcDec` starts at `range = 1, code = 0`—triggering automatic 3-byte renormalization on the first `dec_bit` call and **eliminating `11w` (`44 B`) of `RC_INIT`**!
3. **Structured context trees (`CtxRC-v5`):**
   - **Order-1 `vop` context tree (`CTX_VOP_TREE = 1024`, `32 × 64 = 2,048` ctxs):** Conditions the 6-bit virtual opcode on `(pvi & 31)`.
   - **Register-reuse predictors (`CTX_R1_RD`, `CTX_R1_PRD`, `CTX_R1_PR1`, `CTX_R2_PRD`):** Predict `r1 == rd`, `r1 == prev_rd`, `r1 == prev_r1`, and `r2 == prev_rd` before falling back to 32-slot register trees (`CTX_RD/R1/R2_TREE`).
   - **Biased LZ + `rep1` (`CTX_IS_SPEC`, `CTX_LZ_REP1`, `CTX_LZ_HASB`, `CTX_BIAS_TREE`):** Encodes `ml ≥ 1` exact/biased matches and `rep1` distance reuse, plus per-class immediate sign (`CTX_IMM_NEG + cls`) and `u0` split coding (`split = 16` imm, `8` len, `2` dist).

### Scaling Result on `Comb2843` and Full `S = 2,755` `HEAD` Signer (`4,238` Uops)
- **`Comb2843` (`N = 2,843` uops):** Calibrated `3e1b5f06` (`84w` dec) `~5,890 B` vs. **`RvExactRange` (`121w` dec)** `5,820 B` (**`≈ -70 B` net win**; crossover **`N* ≈ 2,200–2,400` uops**).
- **`HEAD` `S = 2,755` `emuSignImage` (`b4_sign`, `4,238` verbatim uops):**
  - `Config A` (`Huff9`, `206w` dec, `7,424 B` blob = `2.133 B/uop`): `12,421 B` total.
  - **`Config A-RC` (`CtxRC-v5` `RcDec`, `297w` dec, `6,272–6,320 B` blob = `1.816 B/uop`):** **`11,681–11,769 B`** total (**`-740 B` net** with **zero guest edits**!).
  - **`Config B` (`CtxRC-v5`, `278w` dec without `SKIP`, `3,108w` compacted uops, `6,064 B` blob):** **`10,597 B`** total (`682w` `natSgCode`, `16/16` golden pass).

### Practical Rule for `shrincspl-us` Solvers
- **Below `N* ≈ 2,200` uops (`KgVm` at `943–1,430` uops, small `SgVm` at `1,672` uops):** Stay on `ordOnly` Canonical Huffman + `vmSlot` + Biased-LZ + `prev_rd` shortcut (e.g., `b3_keygen` Tier-2 `150w` `KgVm` reaches `2,550 B`).
- **Above `N* ≈ 2,400` uops (`S = 2,755` `SgVm` guests at `2,800–4,341` slots):** Switching `SgVm` to **`CtxRC-v5` (`RcDec`)** cuts **`-70 to -740 B` net** depending on guest size and table overhead. In Lean 4 (`SgOptRcBoot.lean` / `SgOptVmSpec.lean`), store `probs` in a depth-12 balanced binary tree (`PTree`, `1 ≤ p ≤ 2047`) so `~20,000` per-bit updates reduce cleanly in `26–27` chunked `sgDecodePart` theorems (`set_option Elab.async false`) without Huffman overlap proofs!

## Related Pages
- [06-harvard-bytecode-vm-proofs](06-harvard-bytecode-vm-proofs.md) — Expanding `SgVm` cold guests past `N*` by shrinking `natSgCode`.
- [07-lz-package-merge-vmslot](07-lz-package-merge-vmslot.md) — The `ordOnly` Huffman + Biased-LZ baseline that `RvExactRange` beats above `N*`.
- [05-lead-absorbed-state-rans](05-lead-absorbed-state-rans.md) — Why absorbed-state rANS wins on `smallRad` even while static rANS loses on bytecode headers.
