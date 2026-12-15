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

## 3. Bit-Window Fusion, `hz56`, Rodata Elimination, and Subword Stride Folding

| Transform | Target Routine(s) | Savings | Cycle Δ | Exact Verified Mechanism |
|---|---|---:|---:|---|
| **Bit-window shift fusion** | `CODE_vf_start` (`174..203`) | **`-16 B`** (`-4w`) | **`-144`** | Move `sub a3, a3, t4` before 192→128b load/right-shift (`t4 ∈ {0,4..9}`, `a3 ≥ 408` ⇒ in-bounds); delete 6w 128-bit left-shift, replace with `srl t1, t1, t4; sll t1, t1, t4`. |
| **Mod-64 negation shift mask** | `CODE_vf_start` (`80..83`) | **`-4 B`** (`-1w`) | `-1` | Replace `li -1; sll; xori -1; and` (`4w`) with `sub t4, zero, t2; sll t3, t3, t4; srl t3, t3, t4` (`3w`, `t2 ∈ {4,5,6}`). |
| **`hz56` zero-slot invariant** | `CODE_hash_merge_mV[11]`, `CODE_run_chainV[5]` | **`-8 B`** (`-2w`) | **`-2,258`** | `VerifyTopStart.lean:1817` already proves `hz56 : t.getMem 0x1038#64 = 0#64`; nothing in verify writes nonzero to `0x1038`, so both `sd zero, 56(gp)` stores are dead. |
| **`Q3*MID` / `Q2*MID` + dead `roWords` zeroing** | `bootData` (`517 → 475 B`), `check_hmsg` | **`-42 B`** (`0` net code w!) | **`-20..-40`** | Drop 5B zero pad + optimal `NibbleTail` DP (`-9 B`, `5c875ca7`); zero dead `w[64]` (`-7 B`), `metaRow[7]` (`-6 B`), `metaRow[1]` (`-2 B`), 2 unused `RO_SW` bytes (`-2 B`); compute `Q3*MID = t1*t2` & `Q2*MID = (Q3*MID)>>1` live in `check_hmsg` (`-16 B` zeroing `w[65], w[71]`, cancelling 2 later loads). |
| **5 dead reloads + 2 `htL` reloads + inline `unrank_wotsV`** | `CODE_vf_start`, `CODE_ht_verify`, `CODE_unrank_wotsV` | **`-40 B`** (`-10w`) | `-37` | Keep `72/80/88(gp)`, `HMSG_T`, `lf3` live (`-20 B`); load `htL` once into `s4` (`-8 B`); compute `divmod_144_nhtx` rem in `a1` + inline `unrank_wotsV` (`-8 B`); drop redundant `remu t0, a1, a2` where `a1 < a2` (`-4 B`). |
| **`lhu`/`lwu`/`sh`/`sb` subword access** | `NAT_CODE_ms_search`, `ms_link`, `ms_mark`, `ms_next_pair`, `ms_read`, `ht_verify`, `SG_ms_f` | **`-40 to -108 B`** | Net faster | Replace `ld + slli + srli` with `lhu`/`lwu` (`-1..-2w` each); replace `li 1; slli 48` + 2×`ld;or;sd` (`8w`) with `sb a7, 22(a3); sb a7, 22(a4)` (`2w`, `-6w`); delete 2 residual `nop`s `[208, 230]`. |
| **`li 24; mul` stride folding** | `ms_kids`, `ms_search`, `u1_offers`, `ms_append` | **`-24 to -36 B`** | `+1..3`/call | Replace 3-word `slli r,x,1; add r,r,x; slli r,r,3` (`3` cyc) with 2-word `li tmp, 24; mul r, x, tmp` (`5` cyc). |
| **Sign-bit dispatch (`slli 62; blt`)** | `CODE_bgs_verify` (`58..60`), `CODE_SG_sm` | **`-4 B`** each | `-12` | Replace `andi 3; sltiu 2; beq` (`3w`) with `slli t1, t1, 62; blt t1, zero, target` (`2w`), preserving subsequent `bne t1, zero` test. |
| **Fetch-fault rejection (`0xffc`)** | All 11 `verify` reject branches (`76f65be6`, `b9e1a0a0`) | **`-12 B`** | `-3` on reject | Jump rejecting paths directly to unmapped fetch address `0xffc` (fails at `0` extra cycles per `RULES.md`), deleting 3-word `li/li/ecall` fail stub. |
| **Interpreter fallthrough dispatch** | `vmSgCode` (`119..175`) | **`-40 to -68 B`** | Negligible | Mirror `vmKgCode` (`57w → 47w`): 4 loads (`rs2=x0`) fall through into `{sll,srl,or,xor}`; `sb` + 4 branch-misses (`rd=x0`) fall through into ALU + `j wb`; `jal`/`ecall` fallthroughs. |
| **`NAT_try_loop` bitmap & flag fusion** | `NAT_CODE_NAT_try_loop` (`70..94`) | **`-16 B`** (`-4w`) | Faster (`-2`/cand) | Fold `srl; andi 1; bne` into helper `0x164` (`-3w`) and replace `li 1` / `li 0` with single `sltu a0, s2, s3` (`-1w`). |

## 4. Combined Yield on the `S = 2,755` Frontier

Stacking these verified native, interpreter, and `bootData` cuts yields **`~220–280 B`** of immediate, zero-wire-change savings on top of `96230b51` (`A = 19,286 B`): `-76 to -88 B` in `verifyCode` + `-35 B` in `bootData`, `-40 B` in `vmSgCode`, and `-100 to -180 B` across `natSgCode`—before adding encoder-side VM stream compression or Wave-2 absorbed-state rANS.

## Related Pages
- [04-octopus-merkle-merging](04-octopus-merkle-merging.md) — `r = 1` `CODE_smV` unification (`-36..-40 B`) and `CODE_run_foldV` copy loop (`-12 B`).
- [05-lead-absorbed-state-rans](05-lead-absorbed-state-rans.md) — Freeing `52,000+` verify cycles to enable additional size-for-cycles trades.
- [06-harvard-bytecode-vm-proofs](06-harvard-bytecode-vm-proofs.md) — `vmKgCode` vs. `vmSgCode` interpreter layouts.
