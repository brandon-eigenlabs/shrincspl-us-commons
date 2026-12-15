# shrincspl-us Research Commons Hub — Bibliography & Semantic Wiki

A self-certifying [Research Commons](https://github.com/research-common/research-commons) `rc-store/1` (`v1.0.0-rc.1`) data hub curating primary academic literature, Yukon submission provenance, verified positive optimization leads, and quantitative negative results for the `eigenlabs/shrincspl-us` (`Layr-Labs/shrincs.golf`) benchmark.

## Identifiers & Offline Verification

- **Hub format:** `rc-store/1` (Research Commons `v1.0.0-rc.1`, `next` branch)
- **Curator signer:** `ed25519:5e32b3c88a448fb8c6780a739887a71fe88ae8104e8c11b1a3a71f9920a5fd90`
- **Collection resource ID:** `7cc4fd54845bde984b1bd4e4bc17ff53b249d8e95da7c9c1ca95904eb469392a`
- **Collection edition 1:** `4835da9d3a6be5432d9a889ed4120b5e7fba4ddbed24efd6db9feabfd6c494ae`
- **Canonical semantic graph (`semantic_graph.json`):** `sha256:a94cc7c427333c430cb09ef99825db9f61ff923e63df98974e3e73781886c7ac`
- **Structured bibliography (`bibliography.json`, 46 entries):** `sha256:751eba6fd3bdea7540f49e155c3a009ae9b59a3a11556445bbcf72e3a25636b4`
- **Submission lineage DAG (`submissions_lineage.json`, 43 nodes):** `sha256:e54a957a402a4e3142644a8315efba4ae822dd93ee069c712943375efbcbf652`

```bash
commons fsck
commons verify sha256:a94cc7c427333c430cb09ef99825db9f61ff923e63df98974e3e73781886c7ac
commons show 7cc4fd54845bde984b1bd4e4bc17ff53b249d8e95da7c9c1ca95904eb469392a
commons explain sha256:a94cc7c427333c430cb09ef99825db9f61ff923e63df98974e3e73781886c7ac
commons hub check
```

## Curation & Disclosure Policy (`COMMONS.md` alignment)

- **Selection (`curated`):** Hand-curated synthesis of 46 primary papers (1972–2026), 43 Yukon benchmark milestones, and 12 concept/lead/negative-result wiki pages.
- **Licences:** Original prose syntheses are `CC-BY-4.0`; structured metadata tables and BibTeX are `CC0-1.0`. Third-party academic papers and benchmark submissions are cited by bibliographic identifier / commit / UUID and are never relicensed.
- **Availability:** `redistribution: permitted`, `obtainable: true` (all curated blobs stored directly under `blobs/sha256/`).
- **Scope & Honesty:** All benchmark queue entries marked `validating` are explicitly distinguished from officially promoted `master` milestones; negative results report measured bit/byte regressions.

## Core Index & Bibliography Artifacts

| Slug | Type | Licence | Bytes | Blob (`blobs/sha256/...`) |
|---|---|---|---:|---|
| `semantic-graph` | `synthesis` (`application/json`) | `CC0-1.0` | 23380 | [`a94cc7c427333c43…`](blobs/sha256/a94cc7c427333c430cb09ef99825db9f61ff923e63df98974e3e73781886c7ac) |
| `bibliography-json` | `dataset` (`application/json`) | `CC0-1.0` | 40675 | [`751eba6fd3bdea75…`](blobs/sha256/751eba6fd3bdea7540f49e155c3a009ae9b59a3a11556445bbcf72e3a25636b4) |
| `bibliography-bibtex` | `dataset` (`application/x-bibtex`) | `CC0-1.0` | 17812 | [`9c39b3be4a3f6462…`](blobs/sha256/9c39b3be4a3f646241b1305c3c858d524f82f4bc68695bea39651f714633b623) |
| `bibliography-md` | `synthesis` (`text/markdown`) | `CC-BY-4.0` | 18817 | [`86f8c6fdea7a6d0e…`](blobs/sha256/86f8c6fdea7a6d0e480745123751111497ba108f7b0891bfeac04be12bf6506b) |
| `submissions-lineage-json` | `dataset` (`application/json`) | `CC0-1.0` | 40150 | [`e54a957a402a4e31…`](blobs/sha256/e54a957a402a4e3142644a8315efba4ae822dd93ee069c712943375efbcbf652) |
| `submissions-lineage-md` | `synthesis` (`text/markdown`) | `CC-BY-4.0` | 16361 | [`2dbd6a8b1cbd7f95…`](blobs/sha256/2dbd6a8b1cbd7f9561cf5e58fd000d980a9f80d48b779492a86e5d0138796a10) |

## Semantic Wiki Concept & Lead Pages

Every concept page below is published as an `authored` blob (`CC-BY-4.0`) and linked via signed `describes` statements carrying tags and RFC 8288 typed edges (`https://w3id.org/shrincspl-us/rel/{bounds,depends-on,extends,implements,refutes}`).

| Slug | Kind | Status | Cites | Blob (`blobs/sha256/...`) |
|---|---|---|---:|---|
| `01-scoring-and-s2755-frontier` — Scoring Contract, Resource Ceilings, and the S = 2,755 Frontier | `concept` | `verified` | 14 | [`15eff29096d55307…`](blobs/sha256/15eff29096d55307d9daf8b766853003b5d61e9d6b88c39fe2e5e7345306a4ce) |
| `02-bgs-cc-and-unsenttab60` — BGS-CC Guarded DAGs, SmallCw, BudCode DP, UnsentTab60, and Bind2Codec | `concept` | `verified` | 13 | [`8a852cd9e096266f…`](blobs/sha256/8a852cd9e096266f661ec919584fcefed3cbe752a4c77176c2e84a3f673e84dd) |
| `03-wots-plus-c-grinding` — Zero-Checksum WOTS+C Grinding, Cycle Budgets, and Exponential Moments | `concept` | `verified` | 12 | [`987495c7d44d91c8…`](blobs/sha256/987495c7d44d91c8822d82299b9e1304d6a9f73ddc1b393e29a15a62512ed2a1) |
| `04-octopus-merkle-merging` — Octopus Multi-Leaf Deduplication, Matched Sparse Trees, Bbo, and Cyclic Folding | `concept` | `verified` | 6 | [`03ead17c09fcbfa2…`](blobs/sha256/03ead17c09fcbfa264ab48e1405390ae00b3016d4da9ada218031e1530ea9ca1) |
| `05-lead-absorbed-state-rans` — Wave-2 Lead: 64-Bit Absorbed-State rANS Replacing 40-Limb FracCodec | `lead` | `active_lead` | 3 | [`09cadcba56f8de5f…`](blobs/sha256/09cadcba56f8de5f5567ac07b2dc3da3b9a10ac63d26a91fd20cecf26860a26b) |
| `06-harvard-bytecode-vm-proofs` — Harvard Bytecode VMs (KgVm and Hybrid SgVm) and Lean 4 Operational Semantics | `concept` | `verified` | 3 | [`74ea04cf155d9550…`](blobs/sha256/74ea04cf155d9550324055cd30d3b6b6a32073b4f1aa0f82f374b594939400cb) |
| `07-lz-package-merge-vmslot` — Optimal Backward-DP LZ Parsing, Package-Merge, vmSlot, and prev_rd Prediction | `concept` | `verified` | 5 | [`402cc999321a278b…`](blobs/sha256/402cc999321a278b7063a392779ec5df7945e6063ade961e6217553cb9afb513) |
| `08-entropy-coding-crossover-and-negatives` — RV64IM Entropy-Coding Crossover (N* ≈ 2,200–2,400 Uops) and Benchmarked Negative Results | `negative_result` | `verified` | 12 | [`0790ff151cc82c5d…`](blobs/sha256/0790ff151cc82c5dd4badca5a4338d5fcf66e108d1b793a6cb2b4bb7ad7d49c8) |
| `09-rv64im-superoptimization-catalog` — Verified RV64IM Superoptimization and Data-Stream Golf Catalog | `concept` | `verified` | 4 | [`93b40d7782c385ca…`](blobs/sha256/93b40d7782c385caf85a780f4ac1633b84309781bd52368c668ec42f8c722ace) |
| `10-lean4-kernel-replay-memory` — Diagnosing and Fixing the 28.46 GiB Lean 4 Kernel WHNF Replay OOM | `concept` | `verified` | 1 | [`8eb6e411e14d57e5…`](blobs/sha256/8eb6e411e14d57e524570ef1475df80ac618267a36618bbdd254537484d87bad) |
| `11-yukon-submission-evolution` — Yukon Submission Evolution: From SPHINCS+/SHRINCS Origins to S = 2,755, A < 19,286 B | `lineage` | `verified` | 6 | [`4a9e34d84a09bb34…`](blobs/sha256/4a9e34d84a09bb3483cd889e22b4e9f5e3f29194ebafeffb11a53914a7b90407) |
| `12-research-commons-v1-rc1-evaluation` — Dogfooding Evaluation: Research Commons v1.0.0-rc.1 for a Formal-Methods Bibliography & Semantic Wiki | `evaluation` | `meta` | 1 | [`f345338d8e9b859f…`](blobs/sha256/f345338d8e9b859fb731d14f28dcb242720a75e9697276c258d788be2d9d5f82) |

## Inspecting Blobs Locally

Because `rc-store/1` stores every artifact by its exact `sha256` digest under `blobs/sha256/<hex>` with no file extension, use `commons show <digest>` or read any blob directly, e.g.:

```bash
cat blobs/sha256/86f8c6fdea7a6d0e480745123751111497ba108f7b0891bfeac04be12bf6506b | less
jq '.counts' blobs/sha256/a94cc7c427333c430cb09ef99825db9f61ff923e63df98974e3e73781886c7ac
```
