---
slug: 01-scoring-and-s2755-frontier
title: Scoring Contract, Resource Ceilings, and the S = 2,755 Frontier
kind: concept
status: verified
licence: CC-BY-4.0
cites:
  - bernstein2019sphincsplus
  - nist2024fips205
  - huelsing2022sphincsplusc
  - zhang2022sphincsalpha
  - zhang2023revisiting
  - fluhrer2024smaller
  - koelbl2022note
  - kudinov2025shrincs
  - qin2025cedrus
  - ren2026bporsfp
  - ren2026sphincspe
  - wang2026bporscbfp
  - ren2026bgscc
  - cohen2026layeredring
relations:
  - rel: bounds
    target: 02-bgs-cc-and-unsenttab60
  - rel: bounds
    target: 03-wots-plus-c-grinding
---

# Scoring Contract, Resource Ceilings, and the `S = 2,755` Frontier

The `shrincspl-us` (`eigenlabs/shrincspl-us`, repository `Layr-Labs/shrincs.golf`) `full` track asks for a **stateless** hash-based signature scheme implemented as three RV64IM programs (`keygen`, `sign`, `verify`) with a Lean 4 kernel-verified certificate (`ShrincsGolf.Certificate`) proving completeness, classical strong unforgeability in the shared random-oracle model, exponential compression tail bounds, universal verification ceilings, and universal termination.

## 1. Ranking Formula and Formal Contract Parameters

Submissions are ranked lexicographically—signature bytes `S` first, total program bytes `A` second (lower wins):

$$\text{score} = (S \ll 26) \mid A$$

where $A = \text{byteSize}(\text{keygen}) + \text{byteSize}(\text{sign}) + \text{byteSize}(\text{verify})$, and each image's size is $4 \times (\text{instruction count}) + (\text{embedded data bytes})$, including any data duplicated across images. Verification cycles `C` do not break ties.

| Contract Parameter (`ShrincsGolf/Parameters.lean`) | Exact Value / Inequality | Meaning |
|---|---|---|
| Primary ranking | `(S << 26) \| A` | Signature bytes `S` (`≤ 16 KiB`), then total image bytes `A` (`< 3 × 2^20`) |
| Object byte sizes | `msg = 32`, `sk = 32`, `pk = 16`, `sig = S` | Fixed memory buffers at 8-byte-aligned non-overlapping offsets |
| Security target (`SECURITY_BITS`) | `Pr[Adv wins] ≤ Q / 2^127` | Classical strong unforgeability (SUF-CMA) in shared ROM over `LIFETIME = 2^40` queries |
| Completeness (`FAILURE`) | `Pr_H[∀ m, experiment succeeds] ≥ 1 − 2^(-128)` | Holds for every `sk` over the random oracle `H` |
| Keygen compression tail (`BUDGET_KEYGEN`, `λ = 16`) | `E[2^(16 · N_kg / 395,263)] ≤ 2^16` | Implies `Pr[N_kg ≥ t · 395,263] ≤ 2^(-16(t−1))` |
| Sign compression tail (`BUDGET_SIGN`, `λ = 16`) | `E[2^(16 · N_sg / 3,744,996)] ≤ 2^16` | Honest uniform-message tail bound; `Pr[N_sg ≥ 2 · B] ≤ 2^(-16)` |
| Universal verify cycle ceiling | `C ≤ 200 · S` | For every oracle `H` and arbitrary `(m, pk, sig)` (including rejects/faults) |
| Universal verify compression ceiling | `5,024 · N_v ≤ 4,121 · S` | Exact integer inequality (`≈ 0.82026` compressions/byte); no rounding |
| Universal termination (`CYCLE_LIMIT`) | `< 2^36` cycles (`68,719,476,736`) | Every program terminates for every input and oracle |
| RV64IM cost model (`ShrincsGolf/Riscv.lean`) | RV64I = `1`, M-ext = `4`, `HASH` = `130/comp`, `HALT` = `1` | `HASH` processes `64·k` bytes (`k ≥ 1` compressions) |
| CI verification sandbox | `24 GiB` RAM, `10 h`, `2` CPUs, `≤ 1,000` entries | Ubuntu 26.04 KVM guest, Landlock + systemd, Lean `v4.33.1`, `comparator` replay |

At **`S = 2,755` bytes** (`22,040` bits), the universal verification caps evaluate to:

- Maximum verification cycles: $C \le 200 \times 2{,}755 = 551{,}000$.
- Maximum verification compressions: $N_v \le \lfloor 4{,}121 \times 2{,}755 / 5{,}024 \rfloor = 2{,}259$ (charging $2{,}259 \times 130 = 293{,}670$ hash cycles, leaving **$257{,}330$ non-hash cycles**).
- Note that at $S = 2{,}754$, $\lfloor 4{,}121 \times 2{,}754 / 5{,}024 \rfloor = 2{,}259$ still preserves the $2{,}259$-compression cap (18 numerator units spare) and lowers $C$ by only $200$ cycles to $550{,}800$. Thus the barrier at `S ≤ 2,754` is **not** the verification compression ratio—it is cryptographic information-theoretic and moment-budget exhaustion.

## 2. Quantitative Proof Why `S ≤ 2,754` Is Blocked

Across all **960+ Yukon submissions** (`245` promoted milestones through `#937`), **zero** submissions have achieved or attempted a proved `S ≤ 2,754` construction (only one speculative note, `36e957eb`, mentioned an unproved float model). Auditing the promoted `S = 2,755` lineage (`6d5b009a` / `d333153e` / `1770d4f4` / `38b26240`, carrying matejbester's `51500e80` scheme) and `@jccombrink-spec`'s independent `#933` slack audit demonstrates that all four independent margins are simultaneously saturated:

### 2.1 Zero Lossless Wire-Packing Slack (`0.0063` Bits)
In `SkelParams.lean` and `Bind2Codec.lean`, the 156-byte (`1,248`-bit) mixed-radix suffix `smallRad` encodes 185 digits with radices `[1,1,1,1, 8,3,8,5,5, 524, 89,82,89,82, 32, 1, 143] ++ [135]^168`. Its exact information content is:

$$\log_2\!\left(\prod_{i} r_i\right) = 1{,}247.993704\text{ bits vs. }1{,}248\text{ bits available} \implies \mathbf{0.006296\text{ bits slack}}$$

Moreover, all five carried top-digit ceilings (`524` vs. `523.81`, `89` vs. `88.65`, `82` vs. `81.72`) waste `< 0.02` bits combined. Shaving 1 byte (`22,040 → 22,032` bits) therefore requires removing **≥ 7.994 genuine cryptographic bits**—pure encoding compression cannot cross `S = 2,755 → 2,754`.

### 2.2 Security Reduction Exhaustion (`94.81%` `J9Bill`, `1.53e-6` Window Slack)
- **`HI_A` node radix (`135`):** `MERKLE_RADIX = 135 · 2^120` uses $128/135 = \mathbf{94.81\%}$ of the `1 / 2^127` per-query `J9Bill` security budget (`S2795/RedBillMass.lean`, `Match/J9Bill.lean`); total per-call charge plus window excess sits at **`0.9994 × 2^(-127)`** (`< 0.0006 × 2^(-127)` slack, `#933`). Lowering `HI_A` from `135 → 130` would save $168 \log_2(135/130) + \log_2(524/505) = 9.20$ bits, but pushes `1 / MERKLE_RADIX` to $128/130 = \mathbf{98.46\%}$, violating the remaining budget.
- **`SALT_BITS` (`92`):** Lowering `SALT_BITS` from `92 → 84` inflates the early-digest Chernoff cap $2^{128 - \text{SALT\_BITS}}$ by $2^8\times$ (`6.9e10 → 1.76e13`), breaking `J9Table92` (whose Window G relative slack is already `~1.53e-6`).
- **`PK_R` (`5`):** Raising `PK_R` from `5 → 15` or `17` saves only `1.58–1.77` bits while shrinking `PK_MOD = (2^128 − 1)/PK_R` from $2^{125.68}$ to $\le 2^{124.09}$, violating the $Q / 2^{127}$ root-collision/preimage ceiling.

### 2.3 Exponential Moment Saturation (`< 0.20%` Slack at `λ = 16`)
Verified directly from `Next60Num.lean`, `UnsentBud60Main.lean`, and `#933`'s 1,000-seed emulator calibration:
- **Keygen budget:** `394,457 / 395,263` compressions (**`806` blocks = `0.20%` slack**; adding one more top-tree leaf costs `925` blocks).
- **Signing budget:** `3,738,205 / 3,744,996` compressions (**`6,791` blocks = `0.18%` slack**; proved moment `64,231.2 ≤ 65,536`, `0.029` bits slack), matching the measured 1,000-run empirical mean of `3,696,486 ± 5,209` compressions and empirical moment `(1.017 ± 0.034) × 2^16`.
Increasing `mBits`, `HMSG_T`, or `htCarryT` to recover 8 signature bits costs `~24k` compressions (`~17k–20k` deficit), violating these bounds and requiring full regeneration of the 4,043-line rational convex-hull table (`UnsentTab60`). Note also (`#933`) that lowering the `M_FTS` salt-retry cap moves only the `< 2^36` worst-case cycle bound, not the expected-cost moment.

### 2.4 Exhaustion of the 1992–2026 Stateless HBS Literature
Every known stateless size-reduction primitive through late 2026 is already deployed or outperformed at `S = 2,755`: constant-sum WOTS+C / WOTS-CS (`2022/778`, `2023/850`), Octopus path deduplication (`2017/933`), CEDRUS inhomogeneous trees/chains (`2025/2236`), PORS+FP (`2025/2069`), BPORS+FP bucket thinning (`2026/1328`), BPORS-C+BFP leaf chains (`2026/2374`), and BGS-CC guarded DAG sharing (`2026/2502`). Smaller-signature schemes in the literature are either **stateful/ineligible** under the stateless `sign(sk, msg)` contract (`SHRINCS` `2025/2203`, `SHRIMPS` 2026, `SPHINCS-PE` `2026/1708`) or exceed the signing budget without a tight proof (Cohen's Dec 2026 2,561 B layered-ring point requires ~8× signing work).

## 3. Strategic Consequence

Because `S = 2,755` sits at a four-way cryptographic boundary (`0.0063` bits wire slack, `94.81%` `J9Bill`, `0.18–0.20%` moment slack, exhausted stateless literature), **minimizing program bytes `A` at `S = 2,755`** is decisively the optimal frontier strategy—reducing `A` from `39,684 B` (`271e22c9`) and `31,534 B` (`6d5b009a`) down to `22,684 B` (`#920` `d333153e`), `19,190 B` (`#932` `1770d4f4`), **`19,062 B`** (promoted `master` `#937` `38b26240`, merged `18:33:56Z`), and **`18,542 B`** (open validating frontier `#962` `8c57cd0c`, stacking `#952` `KgVm` onto `#959` `3538cd2c` `18,558 B` via `M_FTS = 37,748,736`), while in-house prototypes (`18,927 B`, `b2_verify 4,768` + `b3_keygen 2,550` + `b4_sign 11,609`) project cleanly into **`~18,244–18,416 B`**.

## Related Pages
- [02-bgs-cc-and-unsenttab60](02-bgs-cc-and-unsenttab60.md) — Cryptographic DAG, moment hulls, and `Bind2Codec` layout enforcing `S = 2,755`.
- [03-wots-plus-c-grinding](03-wots-plus-c-grinding.md) — WOTS+C chains, `< 2^36` grinding cycles, and `λ = 16` moment budgets.
- [05-lead-absorbed-state-rans](05-lead-absorbed-state-rans.md) — Wave-2 rANS codec fitting inside the `0.0063`-bit wire slack.
- [11-yukon-submission-evolution](11-yukon-submission-evolution.md) — Historical compression trajectory across 875+ submissions.
