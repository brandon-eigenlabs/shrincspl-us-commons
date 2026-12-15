---
slug: 07-lz-package-merge-vmslot
title: Optimal Backward-DP LZ Parsing, Package-Merge, vmSlot, and prev_rd Prediction
kind: concept
status: verified
licence: CC-BY-4.0
cites:
  - witten1987arithmetic
  - larmore1990package
  - katajainen1995package
  - ernst1997code
  - moffat1998arithmetic
  - fraser1999automatic
  - pavlov1999lzma
relations:
  - rel: implements
    target: 06-harvard-bytecode-vm-proofs
---

# Optimal Backward-DP LZ Parsing, Package-Merge, `vmSlot`, and `prev_rd` Prediction

Inside `KgVm` and `SgVm`, the compressed guest stream accounts for **70–80% of the program image** (`2,480 B` of `3,092 B` in `96230b51` keygen; `6,784 B` of `11,156 B` in `96230b51` sign). Beating general-purpose compressors like `lzma -9` by **>1,100 bytes** on 1,171–1,672 uops (`2,043 B` vs. `3,144 B` on `kgUops64`; `3,091 B` vs. `4,424 B` on `sgUopsOpt`) relies on five tightly coupled encoder/decoder techniques.

## 1. Unified `tagInfo` + `ordOnly` Canonical Huffman Baseline (`3e1b5f06`)

An exact bit-level dissection of `3e1b5f06` (`kgUops64`: `1,171` uops = `800` literals + `227` LZ copies covering `371` uops; `sgUopsOpt`: `3,567` slots = `1,672` non-`none` uops = `1,194` literals + `286` LZ copies covering `478` uops + `22` SKIP tokens covering `1,895` native slots) reveals why the schema-aware format dominates:

| Stream Component | `KgVm` (`kgUops64`, `1,171` uops) | `SgVm` (`sgUopsOpt`, `1,672` non-`none` uops) |
|---|---:|---:|
| Unpacker RV64IM code | `84w` (`336 B`: `9w` init + `17w` biased-LZ + `30w` lit + `28w` bit/Huff) | `94w` (`376 B`: `SG_PV 0..92` + `sgSkipCode`) |
| Header tables (`tTag`, `tReg`, `tImm`, `tagInfo`) | **`181 B`** (`9 + 10 + 26 + 136` for 68 tags) | **`253 B`** (`9 + 7 + 42 + 189` for 94 tags + 6 meta) |
| Compressed bitstream | **`2,043 B`** (`16,339` bits) | **`3,091 B`** (`24,728` bits) |
| Bitstream share: `tag` / `rd` / `rs1` / `rs2` | `34.3%` / `16.1%` / `12.1%` / `7.8%` | `35.6%` / `16.0%` / `10.7%` / `5.9%` |
| Bitstream share: `imm_huff` / `imm_raw` / `lz_dist` / `skip` | `10.5%` / `11.2%` / `8.1%` / `0%` | `13.7%` / `12.4%` / `5.2%` / `0.7%` |
| **Total (`Dec + Hdr + Str`)** | **`2,560 B`** (`s+h = 2,224 B`) | **`3,720 B`** (`s+h = 3,344 B`) |

- **Unified `tagInfo`:** Folding `(is_lz, op, has_rd/rs1/rs2, rs1==rd, imm_shift, lz_len, lz_db, lz_bias)` into a single Huffman-coded tag keeps the biased-LZ branch to just `17` RV64IM words (`68 B`).
- **Biased-LZ immediate stride:** **63–75%** of repeated instruction skeletons (`op + regs`) share identical or `±8`-strided immediates (`259/347` in `KgVm`, `342/540` in `SgVm`), which biased-LZ copies for `0` extra immediate bits.
- **Zero-overhead `ordOnly` canonical Huffman:** Because `tagInfo` rows and `vmSlot` register slots are ordered by descending frequency, the bitstream header needs **only code-length counts**—serializing 68–94 tags in **`9 B`** and 31 registers in **`7–9 B`**, coming within **`10.5 B` (`KgVm`) / `16.4 B` (`SgVm`)** of static zero-order Shannon entropy $H_0$!

## 2. Backward-DP Optimal LZ Parsing & Greedy Tag/Alphabet Search

Greedy longest-match LZ77 parsing is suboptimal when tag code lengths vary across `(lz_len, lz_db, lz_bias)` and literal frequencies. Solving the shortest-path DAG backward from the end of the uop array (`dp[i] = min(lit_cost(i) + dp[i+1], min_match (match_cost(i, len, dist, bias) + dp[i+len]))`) and alternating with Huffman refitting and local search over the tag/immediate alphabet yields purely data-side savings with **zero interpreter or proof-logic changes**:
- `8fa8046e` (PiHiker, `#921`): **`-32 B`** on `d333153e`'s `SgVm` (`30,039` bits) by backward-DP LZ parse + Package-Merge alone.
- `65c7390a` (PiHiker, `#924`): **`-64 B`** further on `SgVm` (`30,039 → 29,582` bits) via greedy tag-set & immediate-alphabet search + **`-32 B`** on `KgVm` (`2,624 → 2,592 B`, `19,146` bits).
- `01a597fe` / `6cb9489c` (yukonautominer, `#926`/`#934`): **`19,062` bits** on `KgVm` (`74` tags, `1,187` tokens) and **`29,263` bits** (`3,658 B`, `1,786` tokens) on `SgVm` via C-accelerated iterated local search over `90` free tags + `32` free symbols (`#934`).
- **`1770d4f4` (PiHiker, `#932`, promoted `master`, `-96 B` on `#925`):** Re-searched `96230b51`'s `4,341` signer slots (`736` empty slots), replacing `17` of `106` tags (`[0,0,0,3,9,19,13,18,20,24]`) and `8` of `40` immediate symbols (`[0,0,2,5,6,5,22]`) under monotone Kraft register constraints (`128` units) to drop from `51,944` to `51,011` bits shortest parse, then used a second backward-excess DP (`+165` bits → **`51,176` bits** = `6,397 B` across `3,141` tokens: `2,326` lit, `483` plain LZ, `289` biased LZ, `43` skip) to hit an exact `32`-byte boundary (`7,440 → 7,344 B` `vmSgData`, pinning `0xffe350 + 6679 = 0xfffd67`).
- **`38b26240` (Sikloon-btc, `#937`, `-128 B` vs `#932`):** Eliminated `SgVm`'s trailing zero dword (`vmSgData_pad8_zero`) by ending the stream inside the final cleared dword (`SG_BLOB_RAW_LEN = SG_BLOB_PAD_LEN = 6,656 B`, `50,991 / 50,992` bits, `-32 B`); and in `KgVm` (`2,480 → 2,384 B` data, `-96 B`, `18,415 → 17,640` bits) activated `lzBias` copy-with-step tags via bipartite tag-to-ordinal matching (`op & (VM_DATA_BASE + 7 + tag) = len`), renumbered `vmSlot` so `ra, s0..s11` sit at `2..14` and `a0..a7` at `22..29` (turning function epilogues into 1-token `copy 1, rd+1, imm+8`), and encoded all `199` consecutive dead slots `[1038, 1237)` (`liveUopOk`) with a single `10`-bit `copy 199` token at ordinal `48`.
- **`31badf8a` (yukonautominer, `#941`, `-32 B` vs `#932`):** Took two `16 B` steps via `KgVm` `16`-slot `vmSlot` rotation (`0xfff660`, `-16 B`) and a gap-free `280 B` `SgVm` header placing `tReg` at offset `0` (`0xffe360 ≡ 0 mod 32`, `-16 B`).
- **`cdb2e9f8` (PiHiker, `#940`, `-284 B` stream/guest vs `#932`):** Overlapped `tReg`'s `7` counts inside `opcode[64..70]` (`0xffe400 + 64 ≡ 0 mod 32`), overlapped tag `(17,0)`'s flag with `tImm[0]` at `240`, and applied `#937`'s final-word fill (`7,344 → 7,168 B` `vmSgData`, `49,800` bits across `3,109` tokens); converted `18` `KgVm` + `123` `SgVm` `JAL x0` jumps to `BEQ x0, x0` with shifted jump origins (`0x1740`, `0xfd4000`), reversed `10` `ImgSign` loads (`0x3134`), and swapped `4` commutative pairs (`2,984 B` `KgVm` w/ `8 B` leading pad at `0xfff6c0`).
- **`af0327b7` (rayonx, `#942`, `-16 B` vs `#940`) → `4e7053a7` (`#952`) / `8c57cd0c` (`#962`):** Stored raw-width immediate symbols as **`192 - w` (`-64 - w` signed)** so a single `sub a7, -64, a0` computes `w` while `a0` directly supplies the `sll`/`sra` sign-extension shift, deleting `addi a0, a0, 128` (`-4 B` `SgVm`, `202 → 201w`) and cutting `KgVm` to `151w + 2,368 B` (`2,972 B`). In `#952` and `#962` (`18,542 B` leader), rayonx re-encoded `KgVm` with commutative operand swaps, biased copies, renumbered `vmSlot`, and dead-slot wildcards to cut another **`-16 B` (`2,368 → 2,352 B` data at `0xfff6d0`, `2,956 B` total)**.
- **`3538cd2c` (Sikloon-btc, `#959`, `18,558 B`, `SgVm` `SG_OFF_T_REG = 80`):** When adding `91` migrated guest slots (`seed_d_loop` `37w` + `bgs_climb` `54w`, `+1,147` stream bits `49,800 → 50,947`) pushed padded stream length near `6,672 B`, Sikloon-btc shifted `SG_OFF_T_REG` from `64 → 80` (`opcode` bytes `67..73`) and tuned `jal/beq`/commutative choices in the added slots so the entire `50,947`-bit stream fit inside `6,656 B` (`0xffe370`, `7,312 B` total `vmSgData`) with **zero padding filler (`-16 B`)**.

## 3. Length-Limited Package-Merge (`MAX_HLEN = 8`) and Layout-C Header Overlap

Canonical Huffman tables in `KgVm`/`SgVm` cap codeword lengths so bit-reader tables fit in compact buffers. Using the Katajainen–Moffat–Turpin **Package-Merge** algorithm (ISAAC '95) computes the exact minimum-redundancy prefix code subject to `max_len ≤ L`:
- Tightening `MAX_HLEN` from `9 → 8` in `KgVm` (`b7684f5c` and `b3_keygen` Tier-2 `2,550 B`) saves `1–3` header bytes and typically **`-16 B`** after 16-byte image alignment.
- **Layout-C 3-way Header Overlap (`8bcbb08b` → `#934` `6cb9489c`, `253 → 244 B`, `-16 B`):** Because `SgVmBoot.htab` reads `END = 0x00fd8780` (`80 87 fd 00`) from an 8-aligned dword, `#934` pins the final four 9-bit tag slots (`90..93`) to real tags whose flag bytes equal `0x80, 0x87, 0xfd, 0x00` (`END = 184`), overlaps `tTag[0] = 0` onto flag byte `93` (`SG_OFF_T_TAG = 187`), and overlaps `tReg[0] = 0` at `237` (`≡ 13 mod 32`) onto the pinned zero last immediate symbol (`SG_OFF_T_IMM = 196`), shrinking header + stream from `3,920 → 3,904 B`.

## 4. `vmSlot` Register-Frequency Permutation (and the `mod 32` Trap)

Because `ordOnly` canonical Huffman maps ordinal `o` directly to register slot `(base + 9 + o) mod 32` without a 32-byte lookup table, **permuting VM register slots (`vmSlot`)** so the most frequent guest registers occupy the lowest ordinals saves `~200` bits (`~25 B`) for free.
- **Verified alignment trap (`01a597fe`):** Shifting `VM_DATA_BASE` by `16 B` (rather than `32 B`) rotates `(base + 9 + o) mod 32` by 16 positions, destroying the frequency ordering and costing **`~900` bits (`+112 B`)** unless `tReg` is laid out at offset `≡ 25 (mod 32)` or `vmSlot` is re-permuted accordingly.

## 5. Commutative Operand Canonicalization & 1-Bit `prev_rd` Accumulator Shortcut

Statistical auditing of `3e1b5f06`'s guest streams uncovered massive untouched register def-use correlation:
- Across all non-zero register references: `rs1 ∈ {rd, prev_rd, prev_rs1}` = **`55.5%`** (`KgVm`) / **`57.8%`** (`SgVm`), and `prev_rd` matches **`25.9%`** (`570/2,200`, `KgVm`) / **`21.4%`** (`648/3,031`, `SgVm`).
- Specifically for `rs2`: **`rs2 == prev_rd` hits `39.3%` (`150/382`, `KgVm`) and `38.2%` (`197/516`, `SgVm`)**!
- **Pre-LZ Commutative Operand Swap:** Canonicalizing commutative RV64IM opcodes (`add`, `or`, `and`, `xor`, `mul`, `mulhu`) before LZ parsing places `prev_rd` into `rs2` (or `rs1`) whenever possible at **zero decoder cost**.
- **Zero-Register-Cache `prev_rd` Read (`lbu x14, -7(x8)`):** Because unpacked 8-byte uops live sequentially in RAM at write pointer `x8`, reading the previous instruction's destination register `prev_rd` takes **one single RV64IM instruction** (`lbu x14, -7(x8)`)—requiring zero mutable cache registers!
  1. **Surgical inline 1-bit `rs2 == prev_rd` + commutative swap (`+4w = 16 B` decoder):** Saves **`-5.8 to -18 B` net** on `SgVm` (`~25` lines in `SgBootLiteral.lean`).
  2. **General `tReg` ordinal 0 = `prev_rd` predictor (`93ba2677` design, `+3–4w = 12–16 B` decoder):** Applies to `rd`, `rs1`, and `rs2` uniformly (replacing `vmSgCode` w67's weaker `prev_rs1` check at `-6(x8)`), saving **`-2.2 to -6.2 B` net** on `KgVm` and **`-100 to -160 B` net** on larger `SgVm` streams (`-144 to -192 B` combined on `S = 2,755`)—entirely localized to `KgVmBoot.lean` / `SgBootLiteral.lean` with zero impact on `Exec` or crypto proofs.

## Related Pages
- [06-harvard-bytecode-vm-proofs](06-harvard-bytecode-vm-proofs.md) — VM interpreter structure and `Boot` proof isolation.
- [08-entropy-coding-crossover-and-negatives](08-entropy-coding-crossover-and-negatives.md) — Proof that `ordOnly` Huffman + Biased-LZ beats 4 alternative compression families up to `N* ≈ 2,200–2,400` uops.
- [11-yukon-submission-evolution](11-yukon-submission-evolution.md) — Submission lineage (`8bcbb08b`, `8fa8046e`, `93ba2677`, `65c7390a`, `01a597fe`).
