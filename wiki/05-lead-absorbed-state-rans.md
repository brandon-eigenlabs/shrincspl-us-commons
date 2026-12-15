---
slug: 05-lead-absorbed-state-rans
title: "Wave-2 Lead: 64-Bit Absorbed-State rANS Replacing 40-Limb FracCodec"
kind: lead
status: active_lead
licence: CC-BY-4.0
cites:
  - duda2009ans
  - duda2013ans
  - zambonin2026iwoca
relations:
  - rel: depends_on
    target: 01-scoring-and-s2755-frontier
  - rel: extends
    target: 02-bgs-cc-and-unsenttab60
  - rel: extends
    target: 03-wots-plus-c-grinding
---

# Wave-2 Lead: 64-Bit Absorbed-State rANS Replacing 40-Limb `FracCodec`

Among all untapped ideas from the 1992–2026 coding literature, **64-bit absorbed-state range Asymmetric Numeral Systems (rANS)** (Duda, `arXiv:0902.0271`, `arXiv:1311.2540` §2–3) is the highest-leverage Wave-2 architectural lead for `S = 2,755` `A`-minimization. It simultaneously cuts code size directly (**`-150 to -280 B`**) and frees **`~52,000+` verification cycles**, unlocking secondary size-over-cycles optimizations (including `1×` de-unrolled `CODE_build_dp0_only` for **`-120 B`**).

## 1. Current Cost of `FracCodec` in `35dcd5a9`

In the `S = 2,755` baseline (`35dcd5a9` / `6d5b009a`), the 156-byte (`1,248`-bit) mixed-radix suffix `smallRad` (`185` digits, `180` non-unit digits) is encoded and decoded via multi-precision 40-limb big-integer division/multiplication (`FracCodec` in `S2795/CodecProof.lean` and `Match/Bind2Codec.lean`):
- **Total code footprint in `A` (`35dcd5a9`):** `2,040 B` across `verify` (`unpack_sig` `692 B` + `divmod_limbs32` `64 B` + `load_le_15` `172 B` + `load_le_bytes` `44 B`) and `sign` (`pack_sig` `984 B` + `muladd_limbs32` `60 B` + `store_le_bytes` `24 B`). Even after `3e1b5f06`'s compact `unpack_sig` (`89w`), the 39/40-limb loop dominates verify execution.
- **Verify cycle bottleneck:** `unpack_sig` performs 73 passes over 40 × 32-bit limbs, budgeted at **`58,000` cycles** in `35dcd5a9` (`47,243` cycles in `3e1b5f06`) out of only `257,330` non-hash cycles allowed (`VF_OWN = 256,422` in `35dcd5a9`, leaving just `908` cycles of slack; `VF_OWN = 255,350` in `96230b51`, leaving `1,980` cycles of slack).

## 2. The Naive rANS Pitfall and the Absorbed-State Fix

`smallRad.prod` has exact entropy $\log_2 P = 1{,}247.993704$ bits vs. $1{,}248.0$ bits available—leaving only **`0.006296` bits** of slack (see [01-scoring-and-s2755-frontier](01-scoring-and-s2755-frontier.md)).

- **Why naive streaming rANS fails:** Starting a fixed-initial-state rANS encoder at $x_0 = L$ flushes $\log_2 L \approx 38\text{–}53$ bits of state overhead into the bitstream, immediately overflowing `S = 2,755` by 5–7 bytes.
- **The fix — Initial-State Payload Absorption:** Absorb **`32` raw bits (`4` bytes)** of the immediately adjacent `128`-bit `mid` field (`OFF_MID = 20,664..20,792`) directly into the initial 64-bit rANS state:

$$x_0 = L_0 + u, \qquad u \in [0, 2^{32}), \qquad B = 2^{32}, \qquad L_0 = 2^{24}$$

This packs `small` (`156 B`) + 4 absorbed bytes of `mid` into exactly **`160 B` = `40 × 32`-bit words** while keeping `max_state < 2^57 < 2^64` (zero 128-bit arithmetic; every step uses a single RV64IM `DIVU`/`REMU` at `4` cycles!).

### Exact Step Invariant and Canonical Non-Malleability Check
For each non-unit radix $r_i \in \text{smallRad}$ (in reverse decoding order), define exact per-step renormalization thresholds:

$$q_i = \lceil L_0 / r_i \rceil, \qquad L_{i+1} = q_i \cdot r_i$$

- **Encode (per digit $d_i \in [0, r_i)$):**
  1. If $x \ge B \cdot q_i$: emit `x % B` as a 32-bit word (`emit32`) and set $x \leftarrow \lfloor x / B \rfloor$.
  2. Update $x \leftarrow x \cdot r_i + d_i$.
  - Maintains exact invariant $L_{i+1} \le x < B \cdot L_{i+1}$ throughout.
- **Decode (reverse order):**
  1. $d_i \leftarrow x \bmod r_i$, $x \leftarrow \lfloor x / r_i \rfloor$.
  2. If $x < L_i$: pull one 32-bit word `w = pop32()` and set $x \leftarrow x \cdot B + w$.
- **Exact canonical / strong-unforgeability check:**
  1. Load top word `w[39]`; if $x < L_{\text{fin}}$, pull `w[38]`; reject unless $L_{\text{fin}} \le x < B \cdot L_{\text{fin}}$.
  2. Decode all `180` non-unit digits.
  3. Require `ptr == 0 ∧ L_0 ≤ x < L_0 + 2^32`, recovering the exact 32-bit `mid` slice $u = x - L_0$.

Note that for the `168` identical `r = 135` digits, $L_{135} = \lceil L_0 / 135 \rceil \cdot 135$ is a **single constant**; grouping `135^3` is unnecessary (and counterproductive for both code size and overflow at $L_0 = 2^{24}$).

### Verified Parameter Points
Python round-trip verification across all boundary cases (`0`, `max`, random vectors, and all-ones canonical rejection) confirms two exact zero-overflow operating points:

| Parameterization | Word Width & Count | Overhead Loss (bits) | Fits `0.006296`-Bit Slack? | Notes |
|---|---|---:|:---:|---|
| **`B = 2^32, L_0 = 2^24, 32b` absorbed** | `40 × 32`-bit words (`160 B`) | **`< 0.002` bits** | **Yes** | Primary target: `L_fin = 2^24`, `max_state < 2^57 < 2^64` |
| `B = 2^16, L_0 = 2^33, 48b` absorbed | `81 × 16`-bit words (`162 B`) | `0.000044` bits | **Yes** | Ultra-low-loss fallback (`6` bytes of `mid` absorbed) |

## 3. Projected `A`, Cycle, and Lean Proof Impact

| Impact Dimension | Quantitative Estimate | Mechanism / Scope |
|---|---|---|
| Direct code savings in `A` | **`-150 to -280 B`** | Deletes `divmod_limbs32` (`64 B`), `muladd_limbs32` (`60 B`), 40-limb buffer setup/teardown, and triple-`135^3` packing/unpacking in both `unpack_sig` and `pack_sig`. |
| Verify cycle savings (`C`) | **`~-52,000+` cycles** (`~55k → 2–3k`) | Replaces 73 × 40-limb loops with 180 single-word `DIVU`/`REMU` steps (`~2,000–3,000` cycles). |
| Unlocked secondary win #1 | **`-120 B`** (`-60 B` sign + `-60 B` verify) | De-unrolling `CODE_build_dp0_only` `4× → 1×` (`+15–28k` verify cycles easily paid by `-52k` headroom!). |
| Unlocked secondary win #2 | **`-80 to -140 B`** (`-1,400` verify cyc) | Runtime inhomogeneous `cw` DP generator (`roBytes[832..1280]`) + folding `RO_SB` (`35 B × 2`) into `Rodec` to delete `NibbleTail` LZ77 (`vfWords`, `112 B`). |
| Combined Wave-2 stack | **`~-350 to -540 B`** (net `-25k..-40k` verify cyc) | All localized to `Bind2Codec`/`Machine/`; zero changes to `J9`, `CodeW`, or `UnsentTab60`. |
| Lean 4 proof tractability | **High** | Security/budget proofs depend ONLY on `encodeSig`/`decodeSig` being a canonical bijection (`Bind2Codec`/`Bind2Wire`). A 1-register 64-bit invariant (`L_i ≤ x < B · L_i`) is strictly simpler than 40-limb arithmetic! |

## 4. Scope Boundary: Negative Result on `mtPacked`

By contrast, an entropy audit of the four 256-byte monotone inverse-CDF tables in `mtPacked` (`142 B × 2 = 284 B` stored via Elias-Fano-style 1-bit step masks + 14-B sparse jump table) shows that rANS/tANS is **net-negative** there:
- `r0Bytes`: $H_2 = 31.34$ B vs. `32 B` (`0.66 B` slack); `r1Bytes`: $H_2 = 29.75$ B (`2.25 B` slack); `r14Bytes`: $H_2 = 31.65$ B (`0.35 B` slack); `mtBytes`: $H_2 = 21.70$ B (`10.30 B` slack).
- Total theoretical entropy gain across all four tables is only `~14–22 B`/image (`~28–44 B` in `A`), which is far smaller than the RV64IM code footprint (`120–240 B`) of an entropy decoder. Thus rANS is a **decisive win** for `FracCodec` (`smallRad`) and a **verified non-goal** for `mtPacked`.

## 5. Caveat for Wave-1 vs. Wave-2 Execution

Because replacing `FracCodec` changes the wire representation of the final `160 B` (`mid[96..128]` + `small`), it requires updating `Bind2Codec.lean` / `Bind2Wire.lean` and regenerating golden signature test vectors—making it an ideal **Wave-2** upgrade once Wave-1 wire-preserving machine optimizations (`verifyCode`, `vmSgCode`, `natSgCode`, `bootData`) are banked.

## Related Pages
- [01-scoring-and-s2755-frontier](01-scoring-and-s2755-frontier.md) — The `0.006296`-bit `smallRad` wire slack constraint.
- [02-bgs-cc-and-unsenttab60](02-bgs-cc-and-unsenttab60.md) — `Bind2Codec` layout and `mid`/`small` adjacency (`OFF_MID`, `OFF_SMALL`).
- [03-wots-plus-c-grinding](03-wots-plus-c-grinding.md) — `CODE_build_dp0_only` `4× → 1×` de-unrolling unlocked by freed verify cycles.
- [08-entropy-coding-crossover-and-negatives](08-entropy-coding-crossover-and-negatives.md) — Contrast with static rANS on bytecode streams (negative result).
