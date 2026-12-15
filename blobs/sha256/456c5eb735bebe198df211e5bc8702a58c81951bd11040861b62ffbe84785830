---
slug: 06-harvard-bytecode-vm-proofs
title: Harvard Bytecode VMs (KgVm and Hybrid SgVm) and Lean 4 Operational Semantics
kind: concept
status: verified
licence: CC-BY-4.0
cites:
  - ernst1997code
  - proebsting1995superoperators
  - demoura2021lean4
relations:
  - rel: depends_on
    target: 03-wots-plus-c-grinding
  - rel: depends_on
    target: 07-lz-package-merge-vmslot
---

# Harvard Bytecode VMs (`KgVm` and Hybrid `SgVm`) and Lean 4 Operational Semantics

Every native RV64IM instruction costs `4` uncompressed bytes (`RVC` compressed instructions are excluded by `RULES.md`), whereas the benchmark's `CYCLE_LIMIT = 2^36` (`68.7B`) leaves billions of spare cycles in `keygen` and `sign`. The single largest `A`-reduction breakthrough in `shrincspl-us` (`ea40090b`, PR 832)—and the **decisive `S = 2,755` VM-Convergence Wave** grafting `matejbester`'s checksumless fractional-codec scheme onto hybrid/pure RV64IM bytecode VMs (`#920` `d333153e` `22,684 B` → `#932` `1770d4f4` `19,190 B` → `#937` `38b26240` **`19,062 B`** promoted `master` → `#940` `18,822 B` → `#942` `18,806 B` → `#959` `3538cd2c` `18,558 B` → `#962` `8c57cd0c` **`18,542 B`**)—compresses cold/warm RV64IM routines from `4.0 B/word` down to **`~1.6–2.1 B/word`** while preserving modular Lean 4 simulation proofs.

## 1. Why Harvard Separation Eliminates Decoding Hazards in Lean 4

`ShrincsGolf/Riscv.lean` already models the host RV64IM machine as a **strict Harvard architecture**:
- Host instructions live in a separate, immutable instruction space at `0x1000 + 4 * i`.
- Read/write data memory occupies `0x000000 .. 0xFFFFFF` (`16 MiB`), with embedded data loaded at `data_base = 16 * floor((0x1000000 - D) / 16)`.

Because host code cannot be written at runtime, self-extracting native RV64IM decompressors are impossible. Instead, `KgVm` and `SgVm` unpack a compressed bitstream into an array of fixed-width **64-bit guest uops** in a private high-RAM window `[VM_LO, VM_HI) = [0xfd0000, 0xfe0000)` (e.g., `END = 0xfce000 + 8 * N_UOPS < 0xfd8000` with `VM_REGS` at `x9 = END`) and interpret those uops via a compact host fetch-decode-execute loop.

This **two-tier Harvard separation** provides three decisive formal-verification advantages in Lean 4:
1. **Zero self-modifying-code or instruction-decoding hazards:** Unpacked guest uops are immutable `Word` pairs in `[VM_LO, VM_HI)`. Once the boot decoder proves `uopMem` matches the exact guest instruction list (`KgVmBoot.lean`, `SgVmBoot.lean`), the interpreter's `vmStep` theorem never re-decodes bit-packed RV64IM encodings—each 64-bit uop carries pre-unpacked `(handler_off, rd, rs1, rs2, imm)`.
2. **Disjoint-memory frame isolation (`VmSafe.lean`):** Existing native crypto proofs (`ExecSim` / `Steps`) do not need to be rewritten from scratch. `VmSafe.lean` introduces `SafeWord (a : Word) : Prop := a.toNat < 0xfd0000 ∨ 0xfe0000 ≤ a.toNat`, `SafeSteps`, and `SafeSimRun0`/`SafeSimRun` (with `SafeHash` on oracle queries) **without modifying `Rv.lean` or `S2795/Machine/Base.lean`**. Any guest routine proved safe outside `[0xfd0000, 0xfe0000)` automatically preserves the VM's uop buffer and register file across every guest step!
3. **1-to-1 guest PC correspondence:** Because every guest uop corresponds to one original RV64IM instruction slot (`kgUops_len`, `sgCheckAll`), existing symbolic block proofs (`shrincs_block`, `symRun_reloc`) lift directly through the VM simulation invariant (`KgVmExec.lean`, `SgVmExec.lean`).

## 2. `KgVm`: Full Cold Interpreter for Keygen (`3,092 → 2,972 B` at `S = 2,755`)

Key generation runs once and has ample cycle headroom (`~93.3M` native cycles vs. `2^36`), so **100% of keygen** executes inside `KgVm`:
- **Promoted/Validating Frontier (`vmKgCode`):** `153w` (`612 B`) in `#932` `1770d4f4` (`3,092 B`) and promoted `#937` `38b26240` (`153w + 2,384 B = 2,996 B`), tightened via `#940` (`154w + 2,368 B = 2,984 B`), `#942` (`151w + 2,368 B = 2,972 B`, `192 - w` immediate decode + `wb_st` compaction), and **`#952`/`#962`** (`8c57cd0c`, **`151w` = `604 B` + `2,352 B` data at `0xfff6d0` = `2,956 B`** via re-encoded `KgVm` stream).
- **Tier-2 `KgVm` Horizon (`b3_keygen`, `2,550 B`):** VM-aware opcode pruning (eliminating `XORI`, `ORI`, `SLTIU` from the guest) trims `vmKgCode` to **`150w` (`600 B`)**, while specializing Layer-3 (`htN = 412`, `dblN 3 = 0`, `17w` `CODE_ms_fix_compact`, `14 B` `kgData` + `68w` `CODE_kg_rodec_rows`, `44w` `mulmod` + `13w` `poly_at`) shrinks the guest from `1,430w + 256 B` (`5,976 B`) to `943w + 14 B` (`3,786 B` native → `1,950 B` `vmKgData`), reaching **`2,550 B`** (`16/16` bit-exact at `643.9M–692.7M` cycles, `99.2×` below `2^36`).
- **Aggressive handler fallthroughs:** `vmKgCode` eliminates `jal x0, fetch` jumps via zero-operand fallthroughs (`ld`/`lhu`/`lb`/`lbu` with `rs2 = x0` falling into `add`/`sll`/`srl`/`or`/`xor`, stores/branch-misses with `rd = x0` falling into ALU + `beq x28, x0, fetch`, `x9 = END` end-pointer reuse from `e054994a`, `x21` link reuse from `60803f79`, and `ecall` fallthrough).
- **`S = 2,755` layer-3 keygen porting deltas:** Layer 3 has `412` leaves (`5`-bit leaf nonce, all **9** rows of `MsTabAt` active instead of 8), actively executes `CODE_ms_fix` (`packed i ↔ T.tip0 = 412 ∧ 206 ≤ i < 256`), and replaces `CODE_KG_dbl` (`28w`) with `CODE_KG_tip_pad` (`36w`). All layer-3 addresses (`MS_TAB_END = 0xdd3000`, `ADDR_L3_HEAP`, `KG_SP69 ∈ {0xfffd00, 0xfffd80}`) stay strictly outside `[0xfd0000, 0xfe0000)`.

## 3. Hybrid `SgVm` + `natSgCode` (`11,028 B` Promoted `#937` → `10,568 B` Validating `#959`/`#962`)

Running the entire signer inside a `~27–30×` bytecode interpreter would blow `CYCLE_LIMIT = 2^36`. `HybridSafe.lean` solves this with a **Hybrid VM + Native Hot Closure + 1-Level Callback Trampoline**:

```text
emuSignImage (#937 38b26240 promoted: 11,028 B | #959/#962: 10,568 B)
+---------------------------------------------------------------+
| 0x001000  vmSgCode (#937: 204w = 816 B | #959/#962: 199w = 796 B; #953: 194w = 776 B)
|           Cold bytecode interpreter (~27-30x cycles, ~2 B/op) |
|             | NATIVE_CALL (emu_sg_nat_enter)  ^ 1-level cb    |
|             v                                 | (NAT_PC_vm_cb)|
|           natSgCode (#937: 725w = 2,900 B | #959/#962: 615w = 2,460 B)
|           Native hot closure (1x speed: try_loop, ms_search,  |
|           inner hash/chain/field/tree loops)                  |
+---------------------------------------------------------------+
| vmSgData  #937: 7,312 B | #959/#962: 7,312 B (6,656 B + 656 B)|
+---------------------------------------------------------------+
Proved sign cycles (#959/#962): < 67,338,550,938 < 2^36 (+1.38B spare at M_FTS=37,748,736)
Proved sign steps  (#959/#962): 38.71B <= 2^36
```

### Proof Architecture in `HybridSafe.lean` & `LazyTop` vs. `BatchTop` Factoring
- **`coldSlot` / `ColdPC` / `ColdSteps`:** A decidable predicate `coldSlot (i : Nat) : Bool` identifies every guest slot guaranteed to execute in interpreted cold mode (verified once via `slotsOk` against `sgUopsOpt`).
- **`HybRun`:** Parameterized by the guest machine state `g` via `SgHostMatches`, composing:
  1. Cold interpreted steps (`ColdSteps`, cold `HASH` ECALLs);
  2. Direct native hot-loop calls (`emu_sg_nat_enter` → native `SimRun emuSignImage` at `1×` host speed → `emu_sg_nat_exit`);
  3. One-level callback trampolines (`NAT_PC_vm_cb` / `cb_exit`) so hot native loops (such as `u1_offers`, `4.84M` calls/attempt) can invoke rare cold handlers (`u_word`, `u_hit`) inside `SgVm`;
  4. Direct halting into `ExecSim (Riscv.execute emuSignImage CYCLE_LIMIT (emuSgInit sk msg)) ideal`.
- **`LazyTop` (native) vs. `BatchTop` (VM guest) phase factoring (`nat_clean_v2.py`):** Profiling `ms_search` shows why splitting at the `SrAll` / `SrTopMain` boundary is clean and cycle-optimal: `ms_fix` lazy hooks (`FIX_632/633/635/637/640`, factored to `49w` `FIX_CHK`) are called `~700,000×` per signature inside native `ms_lazy` and **must stay native** (VM round trips would blow `2^36`), while `BatchTop` (rare collision fallback `258w`, never hit in normal runs) and outer setup/search drivers (`ms_batch2`, `ms_htip`) move cleanly into `SgVm`.
- **Native hot closure sizing & `#959`/`#953` VM interpreter cuts:** Splitting warm drivers shrank `natSgCode` from `725w` (`2,900 B`, `#932`/`#937`) to `706w` (`2,824 B`, `#940`), `695w` (`2,780 B`, `#964`), and **`615w` (`2,460 B`, `#959`/`#962`)** by lowering `M_FTS` (`66M → 37,748,736`) to demote `seed_d_loop` (`37w`) + `bgs_climb` (`54w`) into the VM (`-220 B` net, `10,568 B` total `SG` with `SG_OFF_T_REG = 80`). On the interpreter itself, `vmSgCode` dropped from `204w` (`#937`) to `199w` (`#959`: `192 - w` `#942` + `#944` dead `sw x11, 0(x7)` handler drop + dead boot `sd s2, 96(s1)` drop) and **`194w` (`776 B`, `#953` `@ArtSabintsev`)** via `beq t3, zero` writeback skip, five short fallthrough collapses, preserving `s8` across `NAT_CALL` (`cbKeepOutRegs`, `-12 B`), and reversed `CODE_restore` loads. Meanwhile our in-house `b4_sign` (`sign_clean_rc_v2.bin`, `11,609 B`) already executes **`ms_search_u`, `bgs_climb`, and `ms_go`** in `CtxRC-v5` while retaining `+5.64B–6.65B` spare cycles (`M_FTS = 37,277,696`), ready to demote `NAT_coefs` (`81w`) + `seed_d_emit` (`34w`) and tighten `vmSgCode` (`297w`).

## 4. Why a Cold Verifier Bytecode VM Is Refuted

Unlike `keygen` and `sign`, `verify` is strictly bounded by `C ≤ 551,000` (`257,330` non-hash cycles). Disassembly of `3e1b5f06` confirms that only **`~372` cold words** (`vf_start`, `pk_chainV`, `vf_join_top`, `smV`) exist in `verify`:
- At `~50%` compression, gross payload savings are only `~744 B`, which is offset by `~640–840 B` of VM interpreter + header overhead (`0` net gain or worse).
- Worse, VM boot decompression + `~28×` interpreted execution of cold verifier paths would exceed the `257,330` non-hash cycle ceiling.
Consequently, **native RV64IM + compressed `bootData` (`5,038 B` in `96230b51`, targeting `~4,830–4,900 B`)** is strictly superior for `verify`.

## Related Pages
- [03-wots-plus-c-grinding](03-wots-plus-c-grinding.md) — How `< 2^36` cycle tightening funds `SgVm` warm-routine migration.
- [07-lz-package-merge-vmslot](07-lz-package-merge-vmslot.md) — Bitstream compression inside `vmKgData` and `vmSgData`.
- [08-entropy-coding-crossover-and-negatives](08-entropy-coding-crossover-and-negatives.md) — Why expanding `SgVm` past `N* ≈ 2,200–2,400` uops crosses over to `RvExactRange`.
- [09-rv64im-superoptimization-catalog](09-rv64im-superoptimization-catalog.md) — `vmSgCode` fallthroughs (`-40 B`) and native closure superoptimizations.
