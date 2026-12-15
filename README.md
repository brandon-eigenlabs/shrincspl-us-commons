# shrincspl-us Research Commons Hub — Bibliography & Semantic Wiki

A self-certifying [Research Commons](https://github.com/research-common/research-commons) `rc-store/1` (`v1.0.0-rc.1`) data hub curating primary academic literature, Yukon submission provenance, verified positive optimization leads, and quantitative negative results for the `eigenlabs/shrincspl-us` ([Layr-Labs/shrincs.golf](https://github.com/Layr-Labs/shrincs.golf)) benchmark.

> **Browse rendered Markdown & Mermaid diagrams:** Switch to the [`wiki` branch](https://github.com/brandon-eigenlabs/shrincspl-us-commons/tree/wiki) (byte-identical mirror of every content-addressed blob below with `.md`/`.bib`/`.json` filenames for native GitHub rendering), while `main` remains a pure CI-checked `rc-store/1` hub.

## Identifiers & Offline Verification (Edition 2)

- **Hub format:** `rc-store/1` (Research Commons `v1.0.0-rc.1`, `next` branch)
- **Curator signer:** `ed25519:5e32b3c88a448fb8c6780a739887a71fe88ae8104e8c11b1a3a71f9920a5fd90`
- **Collection resource ID:** `7cc4fd54845bde984b1bd4e4bc17ff53b249d8e95da7c9c1ca95904eb469392a`
- **Collection Edition 2 (current):** `4f7e5e771dcc2edc8d56e79f4278b643537daa4214ac48fad52b936ed572ab91` (approval statement `0cab22108aaf8b44342ef4a0f7074d3dc576988e615d0269a747756c4b999b03`)
- **Collection Edition 1 (predecessor):** `6789bdf1ea45812f427170ad74b62e8d7f6fa07911b2632d7c7f471cf9e6ca2f` (approval statement `4835da9d3a6be5432d9a889ed4120b5e7fba4ddbed24efd6db9feabfd6c494ae`)
- **Canonical semantic graph (`semantic_graph.json`):** `sha256:d4d2026c822e7c0ae869235f053c3f99fa4cd3a0b19a8b598efdf7c9881d6554`
- **Structured bibliography (`bibliography.json`, 48 entries):** `sha256:6b8f96dd82bf5f160acc7ea281ce831d49eda3ebf63e275091d90edbf86e3c9d`
- **Submission lineage DAG (`submissions_lineage.json`, 50 nodes):** `sha256:a25cdbda73bfbcaed94f848e2d230c23a7d536e3442c290089d281259fdf2c4a`

```bash
git clone https://github.com/brandon-eigenlabs/shrincspl-us-commons.git && cd shrincspl-us-commons
commons fsck
commons verify sha256:d4d2026c822e7c0ae869235f053c3f99fa4cd3a0b19a8b598efdf7c9881d6554
commons show 7cc4fd54845bde984b1bd4e4bc17ff53b249d8e95da7c9c1ca95904eb469392a
commons explain sha256:d4d2026c822e7c0ae869235f053c3f99fa4cd3a0b19a8b598efdf7c9881d6554
commons hub check
```

## Curation & Disclosure Policy (`COMMONS.md` alignment)

- **Selection (`curated`):** Hand-curated synthesis of 48 primary sources (1972–2026), 50 Yukon benchmark milestones (baseline through PR `#919`–`#935`), and 12 concept/lead/negative-result wiki pages.
- **Licences:** Original prose syntheses are `CC-BY-4.0`; structured metadata tables and BibTeX are `CC0-1.0`. Third-party academic papers and benchmark submissions are cited by bibliographic identifier / commit / UUID and are never relicensed.
- **Availability:** `redistribution: permitted`, `obtainable: true` (all curated blobs stored directly under `blobs/sha256/`).
- **Scope & Honesty:** All benchmark queue entries marked `validating` or `closed_failed_ci` are explicitly distinguished from officially promoted `master` milestones; negative results report measured bit/byte regressions.

## Core Index & Bibliography Artifacts

| Slug | Type | Licence | Bytes | Rendered View (`wiki`) | Verifiable Blob (`blobs/sha256/...`) |
|---|---|---|---:|---|---|
| `semantic-graph` | `synthesis` (`application/json`) | `CC0-1.0` | 24851 | [`semantic_graph.json`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/semantic_graph.json) | [`d4d2026c822e7c0a…`](blobs/sha256/d4d2026c822e7c0ae869235f053c3f99fa4cd3a0b19a8b598efdf7c9881d6554) |
| `bibliography-json` | `dataset` (`application/json`) | `CC0-1.0` | 42714 | [`bib/bibliography.json`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/bib/bibliography.json) | [`6b8f96dd82bf5f16…`](blobs/sha256/6b8f96dd82bf5f160acc7ea281ce831d49eda3ebf63e275091d90edbf86e3c9d) |
| `bibliography-bibtex` | `dataset` (`application/x-bibtex`) | `CC0-1.0` | 18446 | [`bib/shrincs-golf.bib`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/bib/shrincs-golf.bib) | [`1b374358ff675839…`](blobs/sha256/1b374358ff675839b57b7d0e8e6597607028802d92b9960699967dcc01929dcd) |
| `bibliography-md` | `synthesis` (`text/markdown`) | `CC-BY-4.0` | 19852 | [`bib/BIBLIOGRAPHY.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/bib/BIBLIOGRAPHY.md) | [`68ad788335ddedc9…`](blobs/sha256/68ad788335ddedc95bc75be7565a47919af0c094bdb8e64205f5ec7bfbda35a9) |
| `submissions-lineage-json` | `dataset` (`application/json`) | `CC0-1.0` | 46980 | [`bib/submissions_lineage.json`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/bib/submissions_lineage.json) | [`a25cdbda73bfbcae…`](blobs/sha256/a25cdbda73bfbcaed94f848e2d230c23a7d536e3442c290089d281259fdf2c4a) |
| `submissions-lineage-md` | `synthesis` (`text/markdown`) | `CC-BY-4.0` | 19144 | [`bib/LINEAGE.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/bib/LINEAGE.md) | [`c0cb8038a9218dc0…`](blobs/sha256/c0cb8038a9218dc0f06bb51e35db9c52c264ec32464c9ba10651c77e0c6d137d) |

## Semantic Wiki Concept & Lead Pages

Every concept page below is published as an `authored` blob (`CC-BY-4.0`) and linked via signed `describes` statements carrying tags and RFC 8288 typed edges (`https://w3id.org/shrincspl-us/rel/{bounds,depends-on,extends,implements,refutes}`).

| Concept / Lead | Kind | Status | Cites | Rendered View (`wiki`) | Verifiable Blob (`blobs/sha256/...`) |
|---|---|---|---:|---|---|
| Scoring Contract, Resource Ceilings, and the S = 2,755 Frontier | `concept` | `verified` | 14 | [`wiki/01-scoring-and-s2755-frontier.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/01-scoring-and-s2755-frontier.md) | [`4c3ffb0fbefc2d18…`](blobs/sha256/4c3ffb0fbefc2d1886c3a63cc9ab5517fee58129629e0e06a50025ba4cabdb0a) |
| BGS-CC Guarded DAGs, SmallCw, BudCode DP, UnsentTab60, and Bind2Codec | `concept` | `verified` | 13 | [`wiki/02-bgs-cc-and-unsenttab60.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/02-bgs-cc-and-unsenttab60.md) | [`8a852cd9e096266f…`](blobs/sha256/8a852cd9e096266f661ec919584fcefed3cbe752a4c77176c2e84a3f673e84dd) |
| Zero-Checksum WOTS+C Grinding, Cycle Budgets, and Exponential Moments | `concept` | `verified` | 12 | [`wiki/03-wots-plus-c-grinding.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/03-wots-plus-c-grinding.md) | [`437ba839aefdf10e…`](blobs/sha256/437ba839aefdf10ef1537aaf317d34ad6d5de1787709c1da01703c4e8b05dc68) |
| Octopus Multi-Leaf Deduplication, Matched Sparse Trees, Bbo, and Cyclic Folding | `concept` | `verified` | 6 | [`wiki/04-octopus-merkle-merging.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/04-octopus-merkle-merging.md) | [`03ead17c09fcbfa2…`](blobs/sha256/03ead17c09fcbfa264ab48e1405390ae00b3016d4da9ada218031e1530ea9ca1) |
| Wave-2 Lead: 64-Bit Absorbed-State rANS Replacing 40-Limb FracCodec | `lead` | `active_lead` | 3 | [`wiki/05-lead-absorbed-state-rans.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/05-lead-absorbed-state-rans.md) | [`09cadcba56f8de5f…`](blobs/sha256/09cadcba56f8de5f5567ac07b2dc3da3b9a10ac63d26a91fd20cecf26860a26b) |
| Harvard Bytecode VMs (KgVm and Hybrid SgVm) and Lean 4 Operational Semantics | `concept` | `verified` | 3 | [`wiki/06-harvard-bytecode-vm-proofs.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/06-harvard-bytecode-vm-proofs.md) | [`8e64b49702a5b091…`](blobs/sha256/8e64b49702a5b091ad9c46b6bd09429aa7468c6e72877efbe4ab1dc059793848) |
| Optimal Backward-DP LZ Parsing, Package-Merge, vmSlot, and prev_rd Prediction | `concept` | `verified` | 7 | [`wiki/07-lz-package-merge-vmslot.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/07-lz-package-merge-vmslot.md) | [`52116b7d45aa9068…`](blobs/sha256/52116b7d45aa906896c8f5603180e8890b4d3a7a0899051316db48ddfd56747a) |
| RV64IM Entropy-Coding Crossover (N* ≈ 2,200–2,400 Uops) and Benchmarked Negative Results | `negative_result` | `verified` | 14 | [`wiki/08-entropy-coding-crossover-and-negatives.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/08-entropy-coding-crossover-and-negatives.md) | [`a7923a7d05905efc…`](blobs/sha256/a7923a7d05905efc93a1beb512fa9d21c94b5f0855fe379498b690c3d9c386ef) |
| Verified RV64IM Superoptimization and Data-Stream Golf Catalog | `concept` | `verified` | 4 | [`wiki/09-rv64im-superoptimization-catalog.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/09-rv64im-superoptimization-catalog.md) | [`33af2fb6f41f1eff…`](blobs/sha256/33af2fb6f41f1eff160c60f84346bd55427f760b5ba7a92c6b3636ecc24c4134) |
| Diagnosing and Fixing the 28.46 GiB Lean 4 Kernel WHNF Replay OOM | `concept` | `verified` | 1 | [`wiki/10-lean4-kernel-replay-memory.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/10-lean4-kernel-replay-memory.md) | [`a1bbe3597fc20a31…`](blobs/sha256/a1bbe3597fc20a3190bc28ff533606a85eff6144fb1b0c2f0ed9ecbcf3d25f4f) |
| Yukon Submission Evolution: From SPHINCS+/SHRINCS Origins to S = 2,755, A = 19,190 B | `lineage` | `verified` | 6 | [`wiki/11-yukon-submission-evolution.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/11-yukon-submission-evolution.md) | [`52a9f7673cb1df3b…`](blobs/sha256/52a9f7673cb1df3b871dc80b8933a98e14589de023c6682050d968d34f8784e5) |
| Dogfooding Evaluation: Research Commons v1.0.0-rc.1 for a Formal-Methods Bibliography & Semantic Wiki | `evaluation` | `meta` | 1 | [`wiki/12-research-commons-v1-rc1-evaluation.md`](https://github.com/brandon-eigenlabs/shrincspl-us-commons/blob/wiki/wiki/12-research-commons-v1-rc1-evaluation.md) | [`f345338d8e9b859f…`](blobs/sha256/f345338d8e9b859fb731d14f28dcb242720a75e9697276c258d788be2d9d5f82) |

## Inspecting Blobs Locally

Because `rc-store/1` stores every artifact by its exact `sha256` digest under `blobs/sha256/<hex>` with no file extension, use `commons show <digest>`, browse the byte-identical [`wiki` branch](https://github.com/brandon-eigenlabs/shrincspl-us-commons/tree/wiki), or read any blob directly:

```bash
cat blobs/sha256/68ad788335ddedc95bc75be7565a47919af0c094bdb8e64205f5ec7bfbda35a9 | less
jq '.counts' blobs/sha256/d4d2026c822e7c0ae869235f053c3f99fa4cd3a0b19a8b598efdf7c9881d6554
```
