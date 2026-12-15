---
slug: 09-rv64im-superoptimization-catalog
title: Verified RV64IM Superoptimization and Data-Stream Golf Catalog
kind: concept
status: verified
licence: CC-BY-4.0
cites:
  - massalin1987superoptimizer
  - granlund1994division
  - solinas1999generalized
  - warren2012hackers
relations:
  - rel: implements
    target: 01-scoring-and-s2755-frontier
  - rel: extends
    target: 06-harvard-bytecode-vm-proofs
---

# Verified RV64IM Superoptimization and Data-Stream Golf Catalog

The `shrincspl-us` RV64IM virtual machine (`ShrincsGolf/Riscv.lean`) creates a distinctive superoptimization target: every instruction is `4` bytes (no `RVC` compressed ISA), ordinary RV64I operations cost `1` cycle, **`MUL`/`MULH*`/`DIV*`/`REM*` cost only `4` cycles**, and `HASH` costs `130` cycles per 64-byte compression. Every transformation cataloged below was machine-verified bit-exact against `ShrincsGolf/Riscv.lean` semantics on `3e1b5f06` and `35dcd5a9`.

## 1. Cost-Model Inversion of Classic Hardware Idioms

- **Granlund–Montgomery (PLDI '94) inverted for size:** On silicon, replacing `divu`/`remu` with a magic `mulhu` saves ~30 cycles. In `shrincspl-us`, `divu`/`remu` is **`1w` (`4` cyc)** while `li + mulhu + srli` is **`3w` (`6` cyc)**—so direct hardware `divu`/`remu` wins on **both** code size and cycles! Likewise, `divu + remu` on a shared divisor (`2w`, `8` cyc) beats `divu + mul + sub` (`3w`, `9` cyc).
- **Word-aligned `64 + 56 + 15` `div135` (`CODE_smV`, `NAT_CODE_sg_sm`):** Dividing the 135-bit high slice `H[121..255]` by `HI_A = 135` via `39 + 48 + 48` chunks costs `28` words. Aligning chunks to full 64-bit word boundaries (`H3` 64 bits + `H2 >> 8` 56 bits + remaining 15 bits) removes 4 cross-word shifts/masks (`28w → 24w`), saving **`-16 B` (`-4w`)** and **`-80+` verify cycles** in `CODE_smV` (and another **`-16 B`** in `NAT_CODE_sg_sm`).

## 2. Pseudo-Mersenne Solinas/Crandall Modular Arithmetic (`P_F = 135 · 2^121 - 7`, `2^128 - 159`, `2^128 - 1`)

`shrincspl-us` performs hot finite-field and public-key reductions over three Solinas/Crandall-style pseudo-Mersenne moduli (`NumPrime.lean`, `TreeLeafField.lean`, `PkAll.lean`):

1. **Non-speculative `mulmod` modulo `P_F = 135 · 2^121 - 7` + `poly_at` spill elimination (`-48 B`, faster on every path!):**
   - Because $V < P_F \cdot 2^{32}$, the partial reduction $R = (H \bmod 135) \cdot 2^{121} + L + 7 \lfloor H / 135 \rfloor < P_F + 2^{35}$ has a decisive structural property: whenever $R \ge P_F$, we have $R - P_F < 2^{35} < 2^{64}$, so **`a1 = 0`, `a2 = 0`, and `a0 = (a0 + 7) mod 2^64` ALWAYS**.
   - Replacing `TreeLeafField.lean`'s speculative `+1` reduction (`50w`) with non-speculative `q0 = H / 135`, `rH = H % 135`, early exit on `a2 == 0` (`59` cyc), threshold check `((a1 + carry(a0 + 7)) >> 57) != 7` (`64` cyc), and exact wrap (`68` cyc vs. old `74` cyc) shrinks `CODE_mulmod` from **`50w → 44w` (`-24 B`)** while touching ONLY `t0, t1, t2, t3, t5`.
   - Because **`t4` and `t6` are now preserved** across `mulmod`, `CODE_poly_at` holds `(cur, base)` in `(t4, t6)` and spills only `ra` at `-8(sp)` (inside `stk s 32`), deleting `addi sp, ±32` and all `s0, s1` saves/restores: **`21w → 15w` (`-24 B`)** with zero caller ABI changes (**`-48 B` total**).
2. **Speculative `+159` mod `2^128 - 159` addition (`CODE_SG_seed_d`, `-20 B`, `-1.5M` cyc):**
   - Uses $a + b \ge 2^{128} - 159 \iff a + b + 159 \ge 2^{128}$. Because high carries `ch0, ch1` are mutually exclusive, `ch0 | ch1 != 0` reduces to a single `bne t3, t5, store` (`17w → 13w`, `-16 B`), plus `addi a1, a3, -16` replacing `lui+addi` (`-4 B`).
3. **End-around carry + `s4` fusion modulo `2^128 - 1 = 5 · PK_MOD` (`CODE_pk_chainV`, `-8 B` / `-4 B`):**
   - Because `rootFold(n)` is a multiple of `5` ($\le 2^{128} - 6$ unless equal to $2^{128} - 1$), adding `s4 ∈ [0, 4]` **before** the end-around carry fold (`add a5, a5, s4`) handles all three wraparound cases in a single fold (`13w → 11w`, **`-8 B`**, `-2` cyc; branchless variant saves another `-4 B` when replacing `and/addi/bne/li/li`).
   - Paired with algebraic negation mod 5 in `CODE_vf_join_top`: since $4 \equiv -1 \pmod 5$ and $a_0 + 4 a_1 < 2^{48} < 2^{64}$, `remu; addi 5; sub; remu` (`4w`, `10` cyc) collapses to `slli a1, a1, 2; add a0, a0, a1; remu a0, a0, a7` (`3w`, `6` cyc, **`-4 B`**).

## 3. Fused End-Around Carry, `hash64_copy_zero` Elimination, and `< 4,800 B` Native Verifier (`4,768 B`)

Combining verified verifier cuts on `HEAD` (`S = 2,755`, `b2_verify`) compresses `verifyImage` from `7,913 B` (`6d5b009a`) and `5,038 B` (`#925`/`#932`) down to **`4,768 B`** (`1,076w` = `4,304 B` code + `464 B` `bootData`, `<= 501,633` worst tampered cycles `<= 551,000`):
- **`CODE_pk_chainV` (`61w → 48w`) & `hash64` zero-copy fusion:** Inlines `CODE_hash64_copy_zero` (`-6w = -24 B`) as a 2-iteration `pk_hloop` (`t1 = 0x80003a00`, `t1 += 1 << 33`) calling `hash_merge_mV_z48` (relying on `hz56`), and fuses `s8 = pkUnpackSum pk` directly into the branchless `2^128 - 1` end-around carry fold (`add a5, a5, s8`).
- **Compact mixed-radix limb division (`CODE_unpack_sig`, `110w → 85w`):** Uses `39`-limb `sw` writes (relying on zero-initialized upper halves in `0x1800..0x1937`), `CODE_vf_bits128` (`15w`) + `CODE_vf_bits_pair` (`10w`, replacing `load_le_bytesV` + `vf_read_pair` for `-29w` across callers), `a3 = 15960` carry-through into `CODE_vf_start`, and direct 92-bit salt handoff into `8(gp)/16(gp)`.

| Transform | Target Routine(s) | Savings | Cycle Δ | Exact Verified Mechanism |
|---|---|---:|---:|---|
| **Bit-window shift fusion** | `CODE_vf_start` (`174..203`) | **`-16 B`** (`-4w`) | **`-144`** | Move `sub a3, a3, t4` before 192→128b load/right-shift (`t4 ∈ {0,4..9}`, `a3 ≥ 408` ⇒ in-bounds); delete 6w 128-bit left-shift, replace with `srl t1, t1, t4; sll t1, t1, t4`. |
| **Mod-64 negation shift mask** | `CODE_vf_start` (`80..83`) | **`-4 B`** (`-1w`) | `-1` | Replace `li -1; sll; xori -1; and` (`4w`) with `sub t4, zero, t2; sll t3, t3, t4; srl t3, t3, t4` (`3w`, `t2 ∈ {4,5,6}`). |
| **`hz56` zero-slot invariant** | `CODE_hash_merge_mV[11]`, `CODE_run_chainV[5]` | **`-8 B`** (`-2w`) | **`-2,258`** | `VerifyTopStart.lean:1817` already proves `hz56 : t.getMem 0x1038#64 = 0#64`; nothing in verify writes nonzero to `0x1038`, so both `sd zero, 56(gp)` stores are dead. |
| **`Q3*MID` + `VfRodataAt` (`bootData`)** | `bootData` (`517 → 464 B`), `check_hmsg` | **`-53 B`** vs `HEAD` | **`-251`** | Drop 5B zero pad + optimal `NibbleTail` DP (`101 B`) + `Rodec` (`221 B`) + `mtPacked` (`142 B`); compute `Q3*MID = t1*t2` & `Q2*MID = (Q3*MID)>>1` live in `check_hmsg`; precompute `vfMetaRow[5,12]` and wildcard dead `RO_SW` bytes. |
| **5 dead reloads + 2 `htL` reloads + inline `unrank_wotsV`** | `CODE_vf_start`, `CODE_ht_verify`, `CODE_unrank_wotsV` | **`-40 B`** (`-10w`) | `-37` | Keep `72/80/88(gp)`, `HMSG_T`, `lf3` live (`-20 B`); load `htL` once into `s4` (`-8 B`); compute `divmod_144_nhtx` rem in `a1` + inline `unrank_wotsV` (`-8 B`); drop redundant `remu t0, a1, a2` where `a1 < a2` (`-4 B`). |
| **`lhu`/`lwu`/`sh`/`sb` subword access** | `NAT_CODE_ms_search`, `ms_link`, `ms_mark`, `ms_next_pair`, `ms_read`, `ht_verify`, `SG_ms_f` | **`-40 to -108 B`** | Net faster | Replace `ld + slli + srli` with `lhu`/`lwu` (`-1..-2w` each); replace `li 1; slli 48` + 2×`ld;or;sd` (`8w`) with `sb a7, 22(a3); sb a7, 22(a4)` (`2w`, `-6w`); delete 2 residual `nop`s `[208, 230]`. |
| **`li 24; mul` stride folding** | `ms_kids`, `ms_search`, `u1_offers`, `ms_append` | **`-24 to -36 B`** | `+1..3`/call | Replace 3-word `slli r,x,1; add r,r,x; slli r,r,3` (`3` cyc) with 2-word `li tmp, 24; mul r, x, tmp` (`5` cyc). |
| **Sign-bit dispatch (`slli 62; blt`)** | `CODE_bgs_verify` (`58..60`), `CODE_SG_sm` | **`-4 B`** each | `-12` | Replace `andi 3; sltiu 2; beq` (`3w`) with `slli t1, t1, 62; blt t1, zero, target` (`2w`), preserving subsequent `bne t1, zero` test. |
| **Fetch-fault rejection (`0xffc`)** | All 11 `verify` reject branches (`76f65be6`, `b9e1a0a0`, `#919`) | **`-12 B`** | `-3` on reject | Jump rejecting paths directly to unmapped fetch address `0xffc` (fails at `0` extra cycles per `RULES.md`), deleting 3-word `li/li/ecall` fail stub. |
| **Dead `nop`s, `u2_root`/`stubR20`, `ht_tree` cuts** | `#931`, `#933`, `#934`, `#938` | **`-8 B` to `-236 B`** | Neutral / faster | `#931`: 2 dead `nop`s (`-8 B`); `#934`: `u2_root` 54w tail (`-216 B`) + `stubR20` 6w split (`-20 B`) + 18 verify `nop`s (`-72 B`); `#933`: `9w/img` precomputed-leaf removal (`-72 B`) + `41w` `TreeAllK` specialization (`-164 B`); `#938`: 5w nonce stub into `ht_verify` 8-NOP hole (`-20 B`). |
| **`natSgCode` & `192 - w` imm cuts** | `#940` (`cdb2e9f8`), `#942` (`af0327b7`) | **`-96 B` total** | `+3` `ms_kids` | `#940`: drop `x3/x4` loads (`-8 B`), `hout_nodem`+`hash_merge_m` (`-12 B`), callback base `0xfd9000` (`-4 B`), `poly_at` direct `j 0x130c` (`-4 B`), `ms_kids` 24B-stride share (`-12 B`), `13w` descending `LWU/SW` `divmod` (`-20 B`), `72w` `SrTwins` native sort (`-24 B`); `#942`: `192 - w` raw-width imm decode (`-4 B` `SgVm`) + `151w` `KgVm` (`-8 B` code). |
| **Wave `#944`–`#964` verifier & native cuts** | `#944`–`#964` (`#953`, `#959`, `#964`) | **`-4` to `-24 B` each** | Net equal/faster | **VF (`5,038 → 5,018 B`):** `#945` `vf_sib_ord`/`vf_lr_ord` `andi t0,s9,1` (`-4 B`); `#947` `hash64_copy_zero`→`hash_merge_m+24` (`-8 B`); `#950` `unrank_wotsV` `a1` direct (`-4 B`); `#953` inline `Q3*MID`/`Q2*MID` (`494 B` data, `-16 B`); `#959` `CODE_smV` pre-shifted tail (`-16 B`) + `divmod_limbs32V` `t2` direct (`-4 B`). **SG (`vmSgCode`/`natSgCode`):** `#944` dead `sw x11,0(x7)` (`-4 B`); `#959` dead boot `sd sp` (`-4 B`) + `M_FTS=37,748,736` (`-220 B` net); `#953` `194w` `vmSgCode` (`beq t3,zero`, `s8` `cbKeepOutRegs`, `13w` `poly_at`, `-12 B`); `#946`/`#954`/`#958` `ms_search_u` (`-12 B`); `#951`/`#956`/`#961` `bgs_climb` (`-12 B`); `#960` `try_loop` `0x1000000` negative offsets (`-4 B`); `#963` 15w `seed_d_loop` (`-8 B`); `#964` 48w `mulmodC2` shared `m=-(u<135)` (`-8 B`). |
| **Interpreter fallthrough dispatch** | `vmSgCode` (`119..175`), `vmKgCode` (`150w`) | **`-40 to -68 B`** | Negligible | Mirror `vmKgCode` (`57w → 47w`) + `b3_keygen` VM-aware pruning (`no XORI/ORI/SLTIU`, `153w → 150w`). |
| **`NAT_try_loop` hoisting & bitmap fusion** | `NAT_CODE_NAT_try_loop` | **`-16 B`** | **`206–229` cyc** | Fold `srl; andi 1; bne` + `sltu a0, s2, s3`; hoist `t0=0, a1=64, a2=0x1040` and `0x1000000` negative offsets across `HASH` `ecall`. |

## 4. Combined Yield on the `S = 2,755` Frontier

Stacking our verified native, interpreter, and `bootData` cuts onto our **`18,927 B`** bundle (`4,768` `b2_verify` + `2,550` `b3_keygen` + `11,609` `b4_sign` `clean-rc-v2`, which *already* includes `#933`'s `M_FTS = 37,277,696` and `44w` `mulmod`)—specifically adding `#945` (`-4 B` `b2_verify`), migrating `NAT_coefs` (`81w`) + `seed_d_emit` (`34w`) into `CtxRC-v5` (`-280..-340 B` net inside `+5.64B–6.65B` spare cycles), stripping `sgData` zero padding (`-37 B`), porting `#940` `natSgCode` cuts (`-44..-56 B`), and tightening `vmSgCode` (`297w` toward `#953` `194w` / `#959` `199w`, `-150..-250 B`)—projects **`~18,244–18,416 B` (`-126` to `-298 B` below `#962` `18,542 B`)**, before Wave-2 absorbed-state rANS.

## Related Pages
- [04-octopus-merkle-merging](04-octopus-merkle-merging.md) — `r = 1` `CODE_smV` unification (`-36..-40 B`) and `CODE_run_foldV` copy loop (`-12 B`).
- [05-lead-absorbed-state-rans](05-lead-absorbed-state-rans.md) — Freeing `52,000+` verify cycles to enable additional size-for-cycles trades.
- [06-harvard-bytecode-vm-proofs](06-harvard-bytecode-vm-proofs.md) — `vmKgCode` vs. `vmSgCode` interpreter layouts.
