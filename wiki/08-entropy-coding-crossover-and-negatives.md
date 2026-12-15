---
slug: 08-entropy-coding-crossover-and-negatives
title: RV64IM Entropy-Coding Crossover (N* ≈ 2,200–2,400 Uops) and Benchmarked Negative Results
kind: negative_result
status: verified
licence: CC-BY-4.0
cites:
  - ernst1997code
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
3. **ZX0 v2 / Exp-Golomb (`+186 to +369 B` structured; `+1,263 to +1,641 B` raw):** Removing Huffman tables saves `~187 B` of header + decoder code, but non-geometric RV64IM opcode/register/immediate distributions inflate the bitstream by **`+373 B` (`KgVm`) / `+658 B` (`SgVm`)**. Even adding ZX0 `rep0` (`db == 0`) to `3e1b5f06` splits LZ tags by `(len, bias)` and loses **`+3 to +15 B`** net (despite `13.7%` / `22.7%` exact distance repeats).
4. **MTF / 2-entry MRU Caches (`+9.8 to +108.6 B`):** Although global 32-entry MTF trims `33.4 B` (`KgVm`) / `46.3 B` (`SgVm`) off the stream, the 32-byte RAM shift loop (`+14w = +56 B`) outweighs the data gain and introduces mutable cache invariants into `Boot` proofs. Only the **zero-cache `prev_rd` read** (`lbu x14, -7(x8)`) clears the RV64IM decoder-cost hurdle.
5. **Superoperators / Re-Pair / Tag-Bigram BPE (`+15.5 to +45.9 B`):** VM-level superoperators break 1-to-1 guest PC correspondence (`kgUops_len` / `sgCheckAll`). Unpacker-level bigrams and 2-uop def-use macros suffer `tTag` Huffman probability dilution plus `+2 B/rule` in `tagInfo`, capping exact stream+table gains at `-10 to -34 B`—strictly less than the `+36 to +56 B` unpacker dispatcher.

## 3. The Empirical Scaling Crossover: `RvExactRange` at `N* ≈ 2,200–2,400` Uops

Although `3e1b5f06` wins for `N ≤ 1,700` uops, first-order opcode Markov correlation `H(op) − H(op|prev_op)` is **`-112.6 B`** (`KgVm`) and **`-155.6 B`** (`SgVm`), and `tTag`/`tagInfo` headers grow with guest size.

An RV64IM-golfed adaptive binary range coder (**`RvExactRange` / `LeanRC(b4)`**) incorporating three demoscene size-coding techniques was implemented and audited instruction-by-instruction at **`121w` (`484 B`, `KgVm`) / `127w` (`508 B`, `SgVm`)** (`+132–148 B` over `3e1b5f06`):
1. **Zero-initialized signed `delta = p − 1024`** (`lh`/`sh` in zeroed RAM) eliminates the 6-word probability-table initialization loop.
2. **`range = 1` + `while (range < 0x01000000)` renormalization** (encoder initialized at `range = 0x01000000`) eliminates the 6-word 4-byte `code` initialization loop (`INIT = 6` words).
3. **Shared probability update** (`bit = (code < bound); delta' = delta + (127 if bit else 0) − ((delta + 1024) >> 4)`) + unified `rc_u0` for `dist`/`len`/`skip`/`imm` + compact virtual-op table (`43–50` vops).

### Scaling Result on `Comb2843` (`N = 2,843` Non-`none` Uops)
- Calibrated `3e1b5f06` (`84w` dec): `~5,554 B` (`s+h`) + `336 B` dec ≈ **`5,890 B`** (unpruned model: `5,999 B`).
- **`RvExactRange` (`121w` dec):** `5,200 B` stream + `136 B` hdr (`s+h = 5,336 B`, `-218 B`!) + `484 B` dec = **`5,820 B` (`≈ -70 B` NET WIN!)**.
- **Crossover threshold:** **`N* ≈ 2,200–2,400` non-`none` uops**, scaling to **`~-130 to -160 B` net** at **`3,500` uops**!

### Practical Rule for `shrincspl-us` Solvers
- **Below `N* ≈ 2,200` uops (`KgVm` at `1,171–1,430` uops, small `SgVm` at `1,672` uops):** Stay on `ordOnly` Canonical Huffman + `vmSlot` + Biased-LZ + `prev_rd` shortcut.
- **Above `N* ≈ 2,400` uops (expanded `S = 2,755` `SgVm` cold guest at `2,800–3,600` uops, as in `96230b51`'s `725w` native closure):** Switching `SgVm` to **`RvExactRange`** yields an additional **`-70 to -160 B` net** beyond native-to-VM compression. In Lean 4, store `probs` in a depth-8 balanced binary tree (`PTree`) so `~20,000` per-bit integer `mul`/`srli` updates reduce cleanly in chunked `Eq.refl _` (`~80` tokens/chunk), with a 4-word cleanup zeroing of the `~360 B` RAM probability buffer.

## Related Pages
- [06-harvard-bytecode-vm-proofs](06-harvard-bytecode-vm-proofs.md) — Expanding `SgVm` cold guests past `N*` by shrinking `natSgCode`.
- [07-lz-package-merge-vmslot](07-lz-package-merge-vmslot.md) — The `ordOnly` Huffman + Biased-LZ baseline that `RvExactRange` beats above `N*`.
- [05-lead-absorbed-state-rans](05-lead-absorbed-state-rans.md) — Why absorbed-state rANS wins on `smallRad` even while static rANS loses on bytecode headers.
