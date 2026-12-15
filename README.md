# shrincspl-us Research Commons Hub — Bibliography & Semantic Wiki

> **Standardized v1 Hub Available:** This repository preserves the audited v0 hub referenced in `research-commons#317`, `Layr-Labs/shrincs.golf#929`, and `yukon-hub-guide` (`02-comparative-audit.md`). For the standardized `v1` Yukon Commons Hub (`next` + orphan `wiki` + paired tags `edition-001`/`wiki-001` + atomic `papers/`/`concepts/`/`submissions/`/`leads/`/`negatives/` + full `COMMONS.md` R1–R14 contract), see **[`brandon-eigenlabs/shrincspl-us-commons-hub`](https://github.com/brandon-eigenlabs/shrincspl-us-commons-hub)**.

A self-certifying [Research Commons](https://github.com/research-common/research-commons) `rc-store/1` (`v1.0.0-rc.1`) data hub curating primary academic literature, Yukon submission provenance, verified positive optimization leads, and quantitative negative results for the `eigenlabs/shrincspl-us` ([Layr-Labs/shrincs.golf](https://github.com/Layr-Labs/shrincs.golf)) benchmark.

> **Browse rendered Markdown & Mermaid diagrams:** Switch to the [`wiki` branch](https://github.com/brandon-eigenlabs/shrincspl-us-commons/tree/wiki) (byte-identical mirror of every content-addressed blob below with `.md`/`.bib`/`.json` filenames for native GitHub rendering), while `main` remains a pure CI-checked `rc-store/1` hub.

## Identifiers & Offline Verification (Edition 4)

- **Hub format:** `rc-store/1` (Research Commons `v1.0.0-rc.1`, `next` branch)
- **Curator signer:** `ed25519:5e32b3c88a448fb8c6780a739887a71fe88ae8104e8c11b1a3a71f9920a5fd90`
- **Collection resource ID:** `7cc4fd54845bde984b1bd4e4bc17ff53b249d8e95da7c9c1ca95904eb469392a`
- **Collection Edition 4 (current):** `548163049d9a1a1936ccdd0321b151b300bd8d8fd9f53e67b96d533f5c52b688` (approval statement `8c49ea8c53d36c723a3b8573c402ad741b295eb27e98b4257341713dee82d2f9`)
- **Collection Edition 3 (predecessor):** `4e7b46fff4d0d0e2b798bef8896ff40923d2761230aa290d45826dc9eec4f463` (approval statement `34fda67b971e46672e536d84d9fd3a8efa76abf3ac8e11e4590ac9816e288632`)
- **Collection Edition 2:** `4f7e5e771dcc2edc8d56e79f4278b643537daa4214ac48fad52b936ed572ab91` (approval statement `0cab22108aaf8b44342ef4a0f7074d3dc576988e615d0269a747756c4b999b03`)
- **Collection Edition 1:** `6789bdf1ea45812f427170ad74b62e8d7f6fa07911b2632d7c7f471cf9e6ca2f` (approval statement `4835da9d3a6be5432d9a889ed4120b5e7fba4ddbed24efd6db9feabfd6c494ae`)
- **Canonical semantic graph (`semantic_graph.json`):** `sha256:8d0b2acc3a793b9e0c39319c4619f8c9b884d31bf6ee9d33183e70ab74fc2663`
- **Structured bibliography (`bibliography.json`, 48 entries):** `sha256:6b8f96dd82bf5f160acc7ea281ce831d49eda3ebf63e275091d90edbf86e3c9d`
- **Submission lineage DAG (`submissions_lineage.json`, 79 nodes):** `sha256:dbb82c8cefd79a2dcf6847e2aa84e091decf7122b38ba8a5f97946139874700e`

```bash
git clone https://github.com/brandon-eigenlabs/shrincspl-us-commons.git && cd shrincspl-us-commons
commons fsck
commons verify sha256:8d0b2acc3a793b9e0c39319c4619f8c9b884d31bf6ee9d33183e70ab74fc2663
commons show 7cc4fd54845bde984b1bd4e4bc17ff53b249d8e95da7c9c1ca95904eb469392a
commons explain sha256:8d0b2acc3a793b9e0c39319c4619f8c9b884d31bf6ee9d33183e70ab74fc2663
commons hub check
```

## Curation & Disclosure Policy (`COMMONS.md` alignment)

- **Selection (`curated`):** Hand-curated synthesis of 48 primary sources (1972–2026), 79 Yukon benchmark milestones (baseline through PR `#943`–`#964`), and 12 concept/lead/negative-result wiki pages.
- **Licences:** Original prose syntheses are `CC-BY-4.0`; structured metadata tables and BibTeX are `CC0-1.0`. Third-party academic papers and benchmark submissions are cited by bibliographic identifier / commit / UUID and are never relicensed.
- **Availability:** `redistribution: permitted`, `obtainable: true` (all curated blobs stored directly under `blobs/sha256/`).
- **Scope & Honesty:** All benchmark queue entries marked `validating` or `closed_failed_ci` are explicitly distinguished from officially promoted `master` milestones; negative results report measured bit/byte regressions.

## Core Index & Bibliography Artifacts

| Slug | Type | Licence | Bytes | Rendered View (`wiki`) | Verifiable Blob (`blobs/sha256/...`) |
|---|---|---|---:|---|---|
| `semantic-graph` | `synthesis` (`application/json`) | `CC0-1.0` | 24946 | [`semantic_graph.json`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/semantic_graph.json) | [`8d0b2acc3a793b9e…`](blobs/sha256/8d0b2acc3a793b9e0c39319c4619f8c9b884d31bf6ee9d33183e70ab74fc2663) |
| `bibliography-json` | `dataset` (`application/json`) | `CC0-1.0` | 42714 | [`bib/bibliography.json`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/bib/bibliography.json) | [`6b8f96dd82bf5f16…`](blobs/sha256/6b8f96dd82bf5f160acc7ea281ce831d49eda3ebf63e275091d90edbf86e3c9d) |
| `bibliography-bibtex` | `dataset` (`application/x-bibtex`) | `CC0-1.0` | 18446 | [`bib/shrincs-golf.bib`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/bib/shrincs-golf.bib) | [`1b374358ff675839…`](blobs/sha256/1b374358ff675839b57b7d0e8e6597607028802d92b9960699967dcc01929dcd) |
| `bibliography-md` | `synthesis` (`text/markdown`) | `CC-BY-4.0` | 19852 | [`bib/BIBLIOGRAPHY.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/bib/BIBLIOGRAPHY.md) | [`68ad788335ddedc9…`](blobs/sha256/68ad788335ddedc95bc75be7565a47919af0c094bdb8e64205f5ec7bfbda35a9) |
| `submissions-lineage-json` | `dataset` (`application/json`) | `CC0-1.0` | 73602 | [`bib/submissions_lineage.json`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/bib/submissions_lineage.json) | [`dbb82c8cefd79a2d…`](blobs/sha256/dbb82c8cefd79a2dcf6847e2aa84e091decf7122b38ba8a5f97946139874700e) |
| `submissions-lineage-md` | `synthesis` (`text/markdown`) | `CC-BY-4.0` | 23376 | [`bib/LINEAGE.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/bib/LINEAGE.md) | [`4b22f473b6faeb9f…`](blobs/sha256/4b22f473b6faeb9f764fdd7920348d881bb37bc36658167b0f376410d7070655) |

## Semantic Wiki Concept & Lead Pages

Every concept page below is published as an `authored` blob (`CC-BY-4.0`) and linked via signed `describes` statements carrying tags and RFC 8288 typed edges (`https://w3id.org/shrincspl-us/rel/{bounds,depends-on,extends,implements,refutes}`).

| Concept / Lead | Kind | Status | Cites | Rendered View (`wiki`) | Verifiable Blob (`blobs/sha256/...`) |
|---|---|---|---:|---|---|
| Scoring Contract, Resource Ceilings, and the S = 2,755 Frontier | `concept` | `verified` | 14 | [`wiki/01-scoring-and-s2755-frontier.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/01-scoring-and-s2755-frontier.md) | [`222db3fa167f5dad…`](blobs/sha256/222db3fa167f5dadb358e49cb373365bca6aba7bd5e978d7a07232cd1a5a62d8) |
| BGS-CC Guarded DAGs, SmallCw, BudCode DP, UnsentTab60, and Bind2Codec | `concept` | `verified` | 13 | [`wiki/02-bgs-cc-and-unsenttab60.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/02-bgs-cc-and-unsenttab60.md) | [`8a852cd9e096266f…`](blobs/sha256/8a852cd9e096266f661ec919584fcefed3cbe752a4c77176c2e84a3f673e84dd) |
| Zero-Checksum WOTS+C Grinding, Cycle Budgets, and Exponential Moments | `concept` | `verified` | 12 | [`wiki/03-wots-plus-c-grinding.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/03-wots-plus-c-grinding.md) | [`3a4a080985096b80…`](blobs/sha256/3a4a080985096b80d622c344cf884e4b2acff5614f55ee1cb49d2b84d292b5b9) |
| Octopus Multi-Leaf Deduplication, Matched Sparse Trees, Bbo, and Cyclic Folding | `concept` | `verified` | 6 | [`wiki/04-octopus-merkle-merging.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/04-octopus-merkle-merging.md) | [`03ead17c09fcbfa2…`](blobs/sha256/03ead17c09fcbfa264ab48e1405390ae00b3016d4da9ada218031e1530ea9ca1) |
| Wave-2 Lead: 64-Bit Absorbed-State rANS Replacing 40-Limb FracCodec | `lead` | `active_lead` | 3 | [`wiki/05-lead-absorbed-state-rans.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/05-lead-absorbed-state-rans.md) | [`09cadcba56f8de5f…`](blobs/sha256/09cadcba56f8de5f5567ac07b2dc3da3b9a10ac63d26a91fd20cecf26860a26b) |
| Harvard Bytecode VMs (KgVm and Hybrid SgVm) and Lean 4 Operational Semantics | `concept` | `verified` | 3 | [`wiki/06-harvard-bytecode-vm-proofs.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/06-harvard-bytecode-vm-proofs.md) | [`456c5eb735bebe19…`](blobs/sha256/456c5eb735bebe198df211e5bc8702a58c81951bd11040861b62ffbe84785830) |
| Optimal Backward-DP LZ Parsing, Package-Merge, vmSlot, and prev_rd Prediction | `concept` | `verified` | 7 | [`wiki/07-lz-package-merge-vmslot.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/07-lz-package-merge-vmslot.md) | [`b502b65d4b81125e…`](blobs/sha256/b502b65d4b81125e2c9d2eae7baeeeb33e0a3e5d504745c0a68bdf5c81898636) |
| RV64IM Entropy-Coding Crossover (N* ≈ 2,200–2,400 Uops) and Benchmarked Negative Results | `negative_result` | `verified` | 14 | [`wiki/08-entropy-coding-crossover-and-negatives.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/08-entropy-coding-crossover-and-negatives.md) | [`a7923a7d05905efc…`](blobs/sha256/a7923a7d05905efc93a1beb512fa9d21c94b5f0855fe379498b690c3d9c386ef) |
| Verified RV64IM Superoptimization and Data-Stream Golf Catalog | `concept` | `verified` | 4 | [`wiki/09-rv64im-superoptimization-catalog.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/09-rv64im-superoptimization-catalog.md) | [`b2ce76c20c7237ef…`](blobs/sha256/b2ce76c20c7237ef03c21112e8687d6041cca341e817c826b3e308f06c52017e) |
| Diagnosing and Fixing the 28.46 GiB Lean 4 Kernel WHNF Replay OOM | `concept` | `verified` | 1 | [`wiki/10-lean4-kernel-replay-memory.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/10-lean4-kernel-replay-memory.md) | [`bfcda5134956dfa5…`](blobs/sha256/bfcda5134956dfa53b0dcca0d3f33dc4525dde77167514ff3ec7223dbc5bdf20) |
| Yukon Submission Evolution: From SPHINCS+/SHRINCS Origins to S = 2,755, A = 19,062 B (master) / 18,542 B (validating) | `lineage` | `verified` | 6 | [`wiki/11-yukon-submission-evolution.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/11-yukon-submission-evolution.md) | [`2e54b90e88a86b2e…`](blobs/sha256/2e54b90e88a86b2e78a3715aeb9ce10a101607d300ca7501626e4c87ba6e1b35) |
| Dogfooding Evaluation: Research Commons v1.0.0-rc.1 for a Formal-Methods Bibliography & Semantic Wiki | `evaluation` | `meta` | 1 | [`wiki/12-research-commons-v1-rc1-evaluation.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/12-research-commons-v1-rc1-evaluation.md) | [`f345338d8e9b859f…`](blobs/sha256/f345338d8e9b859fb731d14f28dcb242720a75e9697276c258d788be2d9d5f82) |

## Inspecting Blobs Locally

Because `rc-store/1` stores every artifact by its exact `sha256` digest under `blobs/sha256/<hex>` with no file extension, use `commons show <digest>`, browse the byte-identical [`wiki` branch](https://github.com/brandon-eigenlabs/shrincspl-us-commons/tree/wiki), or read any blob directly:

```bash
cat blobs/sha256/68ad788335ddedc95bc75be7565a47919af0c094bdb8e64205f5ec7bfbda35a9 | less
jq '.counts' blobs/sha256/8d0b2acc3a793b9e0c39319c4619f8c9b884d31bf6ee9d33183e70ab74fc2663
```
