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

Every native RV64IM instruction costs `4` uncompressed bytes (`RVC` compressed instructions are excluded by `RULES.md`), whereas the benchmark's `CYCLE_LIMIT = 2^36` (`68.7B`) leaves billions of spare cycles in `keygen` and `sign`. The single largest `A`-reduction breakthrough in `shrincspl-us` (`ea40090b`, PR 832; carried to `S = 2,755` in `96230b51` at `A = 19,286 B`) is embedding tiny **Harvard-architecture bytecode virtual machines** (`KgVm` and Hybrid `SgVm` + `natSgCode`) that compress cold/warm RV64IM routines from `4.0 B/word` down to **`~1.8–2.1 B/word`** while preserving modular Lean 4 simulation proofs.

## 1. Why Harvard Separation Eliminates Decoding Hazards in Lean 4

`ShrincsGolf/Riscv.lean` already models the host RV64IM machine as a **strict Harvard architecture**:
- Host instructions live in a separate, immutable instruction space at `0x1000 + 4 * i`.
- Read/write data memory occupies `0x000000 .. 0xFFFFFF` (`16 MiB`), with embedded data loaded at `data_base = 16 * floor((0x1000000 - D) / 16)`.

Because host code cannot be written at runtime, self-extracting native RV64IM decompressors are impossible. Instead, `KgVm` and `SgVm` unpack a compressed bitstream into an array of fixed-width **64-bit guest uops** in a private high-RAM window `[VM_LO, VM_HI) = [0xfd0000, 0xfe0000)` (e.g., `END = 0xfce000 + 8 * N_UOPS < 0xfd8000` with `VM_REGS` at `x9 = END`) and interpret those uops via a compact host fetch-decode-execute loop.

This **two-tier Harvard separation** provides three decisive formal-verification advantages in Lean 4:
1. **Zero self-modifying-code or instruction-decoding hazards:** Unpacked guest uops are immutable `Word` pairs in `[VM_LO, VM_HI)`. Once the boot decoder proves `uopMem` matches the exact guest instruction list (`KgVmBoot.lean`, `SgVmBoot.lean`), the interpreter's `vmStep` theorem never re-decodes bit-packed RV64IM encodings—each 64-bit uop carries pre-unpacked `(handler_off, rd, rs1, rs2, imm)`.
2. **Disjoint-memory frame isolation (`VmSafe.lean`):** Existing native crypto proofs (`ExecSim` / `Steps`) do not need to be rewritten from scratch. `VmSafe.lean` introduces `SafeWord (a : Word) : Prop := a.toNat < 0xfd0000 ∨ 0xfe0000 ≤ a.toNat`, `SafeSteps`, and `SafeSimRun0`/`SafeSimRun` (with `SafeHash` on oracle queries) **without modifying `Rv.lean` or `S2795/Machine/Base.lean`**. Any guest routine proved safe outside `[0xfd0000, 0xfe0000)` automatically preserves the VM's uop buffer and register file across every guest step!
3. **1-to-1 guest PC correspondence:** Because every guest uop corresponds to one original RV64IM instruction slot (`kgUops_len`, `sgCheckAll`), existing symbolic block proofs (`shrincs_block`, `symRun_reloc`) lift directly through the VM simulation invariant (`KgVmExec.lean`, `SgVmExec.lean`).

## 2. `KgVm`: Full Cold Interpreter for Keygen (`3,092 B` at `S = 2,755`)

Key generation runs once and has ample cycle headroom (`~93.3M` native cycles vs. `2^36`), so **100% of keygen** executes inside `KgVm`:
- **Interpreter size (`vmKgCode`):** `153` RV64IM words (**`612 B`**) in both `3e1b5f06` (`S = 2,756`, total `2,851 B`) and `96230b51` (`S = 2,755`, total **`3,092 B`** = `612 B` `vmKgCode` + `2,480 B` `vmKgData`, `-2,884 B` vs. `6d5b009a`'s `5,976 B` native keygen).
- **Aggressive handler fallthroughs:** `vmKgCode` eliminates `jal x0, fetch` jumps via zero-operand fallthroughs (`ld`/`lhu`/`lb`/`lbu` with `rs2 = x0` falling into `add`/`sll`/`srl`/`or`/`xor`, stores/branch-misses with `rd = x0` falling into ALU + `beq x28, x0, fetch`, `x9 = END` end-pointer reuse from `e054994a`, `x21` link reuse from `60803f79`, and a further `-4 B` `ecall` fallthrough to `152w`).
- **`S = 2,755` layer-3 keygen porting deltas:** Layer 3 has `412` leaves (`5`-bit leaf nonce, all **9** rows of `MsTabAt` active instead of 8), actively executes `CODE_ms_fix` (`packed i ↔ T.tip0 = 412 ∧ 206 ≤ i < 256`), and replaces `CODE_KG_dbl` (`28w`) with `CODE_KG_tip_pad` (`36w`). All layer-3 addresses (`MS_TAB_END = 0xdd3000`, `ADDR_L3_HEAP`, `KG_SP69 ∈ {0xfffd00, 0xfffd80}`) stay strictly outside `[0xfd0000, 0xfe0000)`.

## 3. Hybrid `SgVm` + `natSgCode` (`11,156 B` at `S = 2,755`)

Running the entire signer inside a `~27–30×` bytecode interpreter would blow `CYCLE_LIMIT = 2^36`. `HybridSafe.lean` solves this with a **Hybrid VM + Native Hot Closure + 1-Level Callback Trampoline**:

```text
emuSignImage (96230b51: 11,156 B total, -6,489 B vs 6d5b009a's 17,645 B)
+---------------------------------------------------------------+
| 0x001000  vmSgCode (204w = 816 B)                             |
|           Cold bytecode interpreter (~27-30x cycles, ~2 B/op) |
|             | NATIVE_CALL (emu_sg_nat_enter)  ^ 1-level cb    |
|             v                                 | (NAT_PC_vm_cb)|
|           natSgCode (725w = 2,900 B)                          |
|           Native hot closure (1x speed: try_loop, ms_search,  |
|           inner hash/chain/field/tree loops)                  |
+---------------------------------------------------------------+
| vmSgData  7,440 B (6,784 B compressed blob + 656 B sgData656) |
+---------------------------------------------------------------+
Proved sign cycles: 68,437,809,018 < 2^36 (+281.67M spare)
Proved sign steps:  33,632,487,493 <= 2^36 (+35.09B spare)
```

### Proof Architecture in `HybridSafe.lean`
- **`coldSlot` / `ColdPC` / `ColdSteps`:** A decidable predicate `coldSlot (i : Nat) : Bool` identifies every guest slot guaranteed to execute in interpreted cold mode (verified once via `slotsOk` against `sgUopsOpt`).
- **`HybRun`:** Parameterized by the guest machine state `g` via `SgHostMatches`, composing:
  1. Cold interpreted steps (`ColdSteps`, cold `HASH` ECALLs);
  2. Direct native hot-loop calls (`emu_sg_nat_enter` → native `SimRun emuSignImage` at `1×` host speed → `emu_sg_nat_exit`);
  3. One-level callback trampolines (`NAT_PC_vm_cb` / `cb_exit`) so hot native loops (such as `u1_offers`, `4.84M` calls/attempt) can invoke rare cold handlers (`u_word`, `u_hit`) inside `SgVm`;
  4. Direct halting into `ExecSim (Riscv.execute emuSignImage CYCLE_LIMIT (emuSgInit sk msg)) ideal`.
- **Native hot closure sizing:** Naive ports keep large warm routines native (`d333153e`: `2,139w` `natSgCode`, `sign = 14,075 B`; `3e1b5f06`: `1,624w` `natSgCode`, `sign = 11,305 B`). By tightening `NAT_try_loop` (`260 → 234` cyc/trial, freeing `1.716B` cycles) and splitting warm drivers (`SgMerge`, `bbo`, `coefs`, `run_fold`, `SG_seed_d`, `SG_trace`), `96230b51` shrinks `natSgCode` to just **`725w` (`2,900 B`)**—and porting `vmKgCode`'s fallthrough dispatch to `vmSgCode` cuts another **`-40 to -68 B`** (`57w → 47w` dispatch table).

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
