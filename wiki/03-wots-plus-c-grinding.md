---
slug: 03-wots-plus-c-grinding
title: Zero-Checksum WOTS+C Grinding, Cycle Budgets, and Exponential Moments
kind: concept
status: verified
licence: CC-BY-4.0
cites:
  - bos1992provably
  - dods2005hash
  - huelsing2013wotsplus
  - schalkwijk1972algorithm
  - cover1973enumerative
  - perin2021wotscs
  - kudinov2021wotsplus
  - huelsing2022sphincsplusc
  - zhang2022sphincsalpha
  - zhang2023revisiting
  - qin2025cedrus
  - zambonin2026iwoca
relations:
  - rel: depends_on
    target: 01-scoring-and-s2755-frontier
---

# Zero-Checksum WOTS+C Grinding, Cycle Budgets, and Exponential Moments

Winternitz one-time signatures with checksum elimination (`WOTS+C` / `WOTS-CS`) are the core hypertree authentication primitive in `shrincspl-us`. The `S = 2,755` design pushes beyond published `SPHINCS+C` (`ePrint 2022/778`) by eliminating explicit sent counters altogether while staying inside both the `< 2^36` universal signing cycle limit and the `λ = 16` exponential-moment compression budgets.

## 1. Zero-Checksum, Zero-Counter WOTS+C Geometry

Classical W-OTS+ (`ePrint 2011/191`, `2017/938`) appends checksum chains to prevent an attacker from advancing chain indices. Following Bos & Chaum (1992), `Wots-cs` (Perin et al., *JCEN* 2021), `SPHINCS+C` (Hülsing et al., *IEEE S&P* 2023), `SPHINCS-α` (Zhang, Cui & Yu, ePrint `2023/850`), and `CEDRUS` (Qin et al., ePrint `2025/2236`), `shrincspl-us` restricts valid codewords to a constant-sum antichain and alternates chain geometries across the four unbalanced hypertree layers (`SkelParams.lean`):

| HT Layer `l` | Leaves `htN l` | Chains `htL l` | Alphabet `htW l` | Fixed Sum `htV l` | Split `(htLeft, htRight)` | `htCarryT l` | `mTop l` (Top Pairs Offered) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| `0` | `512` | `21` | `54` | `440` | `(11, 10)` | `49,902` | `1,179,380` |
| `1` | `992` | `22` | `43` | `399` | `(11, 11)` | `54,132` | `1,184,951` |
| `2` | `512` | `21` | `54` | `440` | `(11, 10)` | `49,902` | `1,293,503` |
| `3` | `412` | `22` | `43` | `399` | `(11, 11)` | `54,132` | `1` (first pair) |

**Surpassing `SPHINCS+C` via zero sent counters:** Instead of grinding and transmitting an explicit counter per hypertree layer, `shrincspl-us` fixes `htMaxCtr l = 1` (zero bits sent per layer). The lower tree `l` offers up to `mTop l` candidate top pairs (`mF = 1,184,951` for the few-time top `kind 4`) to the message hash of the leaf above, carrying the winning index through `auth0` / `authTop` remainders. Failure probabilities per layer satisfy `2^(-htB l)` with `htB = [34, 31, 34, 34]`.

## 2. Bounded-Composition Unranking: Why 1-Level Balanced Split Beats PIE and Full $\mathcal{H}(k)$

Both `sign` and `verify` unrank a 144-bit target integer into a bounded composition $(d_0, \dots, d_{L-1}) \in [0, W)^L$ summing to `htV l` (`WotsDp`: `CODE_build_dp0_only`, `CODE_unrank_wots`, `CODE_unrank_half`, `CODE_divmod_128_64`, `CODE_divmod_144_nhtx`, totaling `1,164 B` in `35dcd5a9` with `0 B` of static DP tables).

Literature evaluation against RV64IM (`4 B/insn`, `4`-cycle `MUL`/`DIVU`) establishes a sharp architectural verdict:
1. **1-level balanced split (`htLeft = 11`, `htRight ∈ {10, 11}`) + 64-bit sliding-window DP (deployed):** Optimal for RV64IM `A` and verify cycles.
2. **Binomial Inclusion-Exclusion (PIE)** (Perin et al. 2021; Zhang, Cui & Yu `2023/850`; Cover 1973; Schalkwijk 1972): Computing $C_w(k,s) = \sum_{t=0}^{\lfloor s/w \rfloor} (-1)^t \binom{k}{t}\binom{s - tw + k - 1}{k-1}$ overflows 64 bits ($\binom{450}{10} \approx 2^{65}$, $\binom{461}{21} \approx 2^{119}$), requiring >250 B/image of 128-bit arithmetic and >150,000 verify cycles—**strictly worse** on both `A` and `C`.
3. **Full iterated-halving decomposition $\mathcal{H}(k)$** (Zambonin, Rosa, Custódio & Panario, *IWOCA 2026*): For $k = 22$, $\mathcal{H}(22) = \{11, 6, 5, 3, 2, 1\}$ saves 5 RAM rows (which cost `0 B` in `A` because rows are computed dynamically) while inflating RV64IM code size and adding `DIVU` calls—**strictly worse** for `A`.
4. **Immediate verified code-size win (`CODE_build_dp0_only` 4× → 1×):** `35dcd5a9` unrolls `CODE_build_dp0_only` 4× (`dp0..dp3`, `188 B`/image = `60 B` unrolling overhead per image). De-unrolling saves **60 B** immediately in `sign` (where cycles are free vs. `2^36`), and another **60 B** (**120 B** total) in `verify` once verify cycles are freed (e.g., via absorbed-state rANS; see [05-lead-absorbed-state-rans](05-lead-absorbed-state-rans.md)), while simplifying `WotsDpTab.lean`.

## 3. `NAT_try_loop` Grinding Budget Under `< 2^36` Cycles

Every program must terminate in fewer than `CYCLE_LIMIT = 2^36 = 68,719,476,736` cycles on **every** oracle and input—including worst-case retry cutoffs. In `sign`, the dominant hot loop is `NAT_try_loop`, which executes up to `M_FTS = 66,000,000` message-digest grinding trials (fused from `sg_start`, `check_hmsg`, and `salt_tail` in `~92–96` native RV64IM words):

| Proof / Submission Baseline | Proved `try_loop` Cost / Trial | Total Proved Sign Cycles | Spare Headroom Below `2^36` |
|---|---:|---:|---:|
| `35dcd5a9` (`6d5b009a`, native `master`) | `260` cyc (`SignTopLoop`; `SignTopAtt` proves `239`) | `68,545,397,333` | `+174.1M` cyc |
| `3e1b5f06` (`3f24492b`, `S=2756` Hybrid VM) | `238` cyc (fused `NAT_try_loop`) | `< 2^36` | `+1.6B+` cyc |
| `f48b7081` tightening (applied to `S=2755`) | **`234` cyc/trial** (`-26` cyc × `66M` = **`-1.716B` cyc!**) | — | **`~1.89–2.15B` cyc** (with `SG_D` `+48.8M`, `ownK`, `hyb_seqM_run1`) |
| `96230b51` (`S=2755, A=19,286` Hybrid VM) | Fused native hot closure (`725w`) | **`68,437,809,018`** (`33.63B` steps) | **`+281.67M` cyc** (`+35.09B` steps) |

Because cold guest uops in `SgVm` cost `~27–30×` host cycles/uop, tightening `NAT_try_loop` from `260 → 234` cycles/trial alongside exact per-round `ownK` and split opened/unopened leaf bounds (`hyb_seqM_run1`, `-236.6M` cyc) is the primary enabler that unlocks migrating `~2,150–3,500+` warm/cold signer words from native RV64IM into compressed bytecode (see [06-harvard-bytecode-vm-proofs](06-harvard-bytecode-vm-proofs.md)).

## 4. Exponential Moment Budgets at `λ = 16`

Unlike average-case benchmarks, `ShrincsGolf/Statements.lean` enforces exponential moment bounds at `COMPRESSION_TAIL_PARAMETER = 16`:

$$\mathbb{E}_{H, M}\!\left[2^{16 \cdot N_P / \text{BUDGET}_P}\right] \le 2^{16}, \quad \text{BUDGET}_{\text{keygen}} = 395{,}263, \quad \text{BUDGET}_{\text{sign}} = 3{,}744{,}996$$

By Markov's inequality, $\Pr[N_P \ge t \cdot \text{BUDGET}_P] \le 2^{-16(t-1)}$, capping the probability of exceeding $2\times$ budget at $2^{-16}$. At `S = 2,755`, the proved scheme sits at `394,457 / 395,263` (`0.20%` slack) for keygen and `3,738,205 / 3,744,996` (`0.18%` slack) for signing. Because rare grinding tails are penalized exponentially ($2^{16 t}$), even a `1`-bit increase in grinding difficulty across WOTS+C or FTS matching explodes the moment beyond `3,744,996`.

## Related Pages
- [01-scoring-and-s2755-frontier](01-scoring-and-s2755-frontier.md) — Global contract ceilings and why `0.18–0.20%` moment slack blocks `S = 2,754`.
- [02-bgs-cc-and-unsenttab60](02-bgs-cc-and-unsenttab60.md) — `BudCode` DP and `UnsentTab60` rational moment hulls.
- [05-lead-absorbed-state-rans](05-lead-absorbed-state-rans.md) — Freeing verify cycles to unlock 1× `build_dp0_only`.
- [06-harvard-bytecode-vm-proofs](06-harvard-bytecode-vm-proofs.md) — Spending freed `< 2^36` signing cycles on compressed `SgVm` bytecode.
