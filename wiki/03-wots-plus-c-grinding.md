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

## 3. The `2^36` Worst-Case Signer Cycle Budget Frontier

Every program must terminate in fewer than `CYCLE_LIMIT = 2^36 = 68,719,476,736` cycles on **every** oracle and input—including worst-case retry cutoffs. Although all 16 golden vectors and 64 random vectors empirically succeed on **1 attempt** (`~889.7M` native cycles, `~1.19B–1.49B` Hybrid-VM cycles), the Lean termination proof (`SignTop.lean`, `IfaceSign.lean`) must pay for all **`REJ_CAP + 1 = 26` attempts** plus up to `M_FTS` message-digest grinding trials in `NAT_try_loop`.

### 3.1 `#933`'s `M_FTS` Salt-Retry Cap Cut (`66,000,000 → 37,277,696`, Freeing `10.9%` of `2^36`)
In PR `#933` (`fbacfd10` / `47a59c22`, `@jccombrink-spec`; later cancelled after Hybrid-VM entries overtook native `30.65 KB`), tightening `Match/SkelParams.lean: M_FTS` from `66,000,000` down to **`37,277,696 = 0x238D000`** frees **`7,467,799,040` cycles (`~10.9%` of `2^36`)** while saving `1` RV64IM instruction (`lui s3, 0x238d` loads alone without `addi s3, s3, 1152`):
- **Completeness margin (`Match/NumSheet.lean`):** `UnsentCapTab.fuel_num` requires `340 * 2^256 ≤ M_FTS * (Zw * (2^52 * 255^15 * (Q2 * K_MSG)))` (`fuel_exp: 2^483 * 10^340 ≤ 27^340`, `e^-340 ≤ 2^-483`). `66M` carried `601.973` nats vs `340` required; the exact minimum integer is `37,277,428`, and `37,277,696` is the next multiple of `4,096` (keeping the used second conjunct of `NumSheet.fuel` intact and adjusting the unused first conjunct `340 → 280`).
- **Worst-case impact (`Next60Num.sg_sum`, `BudHard.offer_counts`, `IfaceSign.sg_room`):** On the native signer (`171,504,031 + 26 * 1,969,765,127 + M_FTS * 260`), worst-case cycles drop from `68,545,397,333` (`99.75%` of `2^36`, `+174.1M` spare) to **`61,077,598,293` (`88.9%` of `2^36`, `+7,641,878,443` spare)**—expanding per-offer slack from `1` to `60` cycles. Further relaxing failure targets (`2^-483 → 2^-405`, `M_FTS ~ 30.8M`, `REJ_CAP+1: 26 → 22`) projects down to `~51.5B` (`75%`).

### 3.2 Native Hot-Loop Credits: `66M` `NAT_try_loop`, `125.9M` Offers (`PC_NAT = 58`), and `CODE_coefs`
In Hybrid-VM signers (`b4_sign` audit `B4_VERIFY_REPORT.md` & `nat_clean_v2.py`), porting `M_FTS = 37.28M` pairs with three exact cycle accounting levers:
1. **`66M`-multiplier `NAT_try_loop` invariant hoisting:** Because `HASH` `ecall` preserves all registers except memory output, hoisting loop-invariant constants (`t0 = 0`, `a1 = 64`, `a2 = 0x1040`, plus `tp, s4, s5, s8..s11, sp`) out of the retry loop yields a **`206–229` cyc/trial** static worst-case reject path (`nat_clean_v2.py` vs `260` in `IfaceSign.lean`), crediting `(260 - 229) * 66M = +2.046B` cycles even before `#933`'s `M_FTS` cut.
2. **`125.9M`-offer `u_offer` (`PC_NAT = 58`):** Across `26` attempts × `4,842,785` offers (`125,912,410` total offers), `HEAD` `ULoop.lean:748` already proves `PC_NAT = 58` cycles/offer (vs `100` charged in `IfaceSign.lean`), crediting `42 × 125.91M = +5.288B` cycles (or `+7.30B` at custom `42` cyc/offer).
3. **Whole-function `CODE_coefs` promotion (`1.83M` transitions):** Running `coefs_hot` (`11w`) in `SgVm` charges `~53M` VM cycles plus **`1.83M` VM→native `mulmod` round trips** (`19M` bridge cycles/attempt). Promoting whole `CODE_coefs` (`80w`) to `natSgCode` eliminates all `1.83M` cross-boundary transitions per attempt.

| Proof / Submission Baseline | `M_FTS` | Proved `try_loop` / Trial | Total Proved Sign Cycles | Spare Headroom Below `2^36` |
|---|---:|---:|---:|---:|
| `35dcd5a9` (`6d5b009a`, native `master`) | `66,000,000` | `260` cyc (`SignTopLoop`) | `68,545,397,333` (`99.75%`) | `+174.1M` cyc |
| `fbacfd10` (`#933`, native, `M_FTS` cut) | **`37,277,696`** | `260` cyc (`lui` `-4 B`) | **`61,077,598,293` (`88.9%`)** | **`+7,641.9M` cyc (`+10.9%`)** |
| `96230b51` / `1770d4f4` (`#925`/`#932` Hybrid VM) | `66,000,000` | Fused `natSgCode` (`725w`) | `68,437,809,018` (`33.63B` steps) | `+281.67M` cyc (`+35.09B` steps) |
| `b4_sign` `Config A-RC-Clean v2` (`11,609 B`) | **`37,277,696`** | **`206` cyc** (`PC_NAT=58`) | **`63,082,744,875` (`91.80%`)** | **`+5,636.7M` cyc (`+6.65B` tight)** |

Because cold guest uops in `SgVm` cost `~27–30×` host cycles/uop, combining `#933`'s `M_FTS = 37,277,696` cut (`+7.47B` cycles) with hoisted `NAT_try_loop` (`206` cyc static worst-case in `SgOptNatWrap.nat_one_try`), `PC_NAT = 58`, and `26`-cycle `TreeColdLeaf` bounds leaves **`+5.64B` to `+6.65B` provable spare cycles**—funding cold VM migration of `CODE_coefs` (`81w = 324 B` native, `1.92B` worst-case delta) plus `seed_d_emit` (`34w`) in `b4_sign` for **`~-280..-340 B` net** (see [06-harvard-bytecode-vm-proofs](06-harvard-bytecode-vm-proofs.md)). Independently on the `#940` public line, PR `#959` (`3538cd2c`, `@Sikloon-btc`, `A = 18,558 B`, stacked into `#962` `A = 18,542 B`) confirmed this exact `M_FTS` conversion mechanism by lowering `M_FTS` from `66M` to **`37,748,736` (`9 * 2^22`, `38.71B` steps, proved `< 67,338,550,938 < 2^36`, `+1.38B` margin)** to demote `seed_d_loop` (`37w`) and `bgs_climb` (`54w`) (`364 B` native) into the compressed VM stream (`+144 B` blob -> **`-220 B` net**).

## 4. Exponential Moment Budgets at `λ = 16`

Unlike average-case benchmarks, `ShrincsGolf/Statements.lean` enforces exponential moment bounds at `COMPRESSION_TAIL_PARAMETER = 16`:

$$\mathbb{E}_{H, M}\!\left[2^{16 \cdot N_P / \text{BUDGET}_P}\right] \le 2^{16}, \quad \text{BUDGET}_{\text{keygen}} = 395{,}263, \quad \text{BUDGET}_{\text{sign}} = 3{,}744{,}996$$

By Markov's inequality, $\Pr[N_P \ge t \cdot \text{BUDGET}_P] \le 2^{-16(t-1)}$, capping the probability of exceeding $2\times$ budget at $2^{-16}$. At `S = 2,755`, the proved scheme sits at `394,457 / 395,263` (`0.20%` slack) for keygen and `3,738,205 / 3,744,996` (`0.18%` slack) for signing. Because rare grinding tails are penalized exponentially ($2^{16 t}$), even a `1`-bit increase in grinding difficulty across WOTS+C or FTS matching explodes the moment beyond `3,744,996`.

## Related Pages
- [01-scoring-and-s2755-frontier](01-scoring-and-s2755-frontier.md) — Global contract ceilings and why `0.18–0.20%` moment slack blocks `S = 2,754`.
- [02-bgs-cc-and-unsenttab60](02-bgs-cc-and-unsenttab60.md) — `BudCode` DP and `UnsentTab60` rational moment hulls.
- [05-lead-absorbed-state-rans](05-lead-absorbed-state-rans.md) — Freeing verify cycles to unlock 1× `build_dp0_only`.
- [06-harvard-bytecode-vm-proofs](06-harvard-bytecode-vm-proofs.md) — Spending freed `< 2^36` signing cycles on compressed `SgVm` bytecode.
