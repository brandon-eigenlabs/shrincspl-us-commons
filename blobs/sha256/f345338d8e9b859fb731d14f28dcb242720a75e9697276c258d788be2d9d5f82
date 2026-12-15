---
slug: 12-research-commons-v1-rc1-evaluation
title: "Dogfooding Evaluation: Research Commons v1.0.0-rc.1 for a Formal-Methods Bibliography & Semantic Wiki"
kind: evaluation
status: meta
licence: CC-BY-4.0
cites:
  - demoura2021lean4
relations:
  - rel: extends
    target: 11-yukon-submission-evolution
---

# Dogfooding Evaluation: `research-commons` `v1.0.0-rc.1` for a Formal-Methods Bibliography & Semantic Wiki

We dogfooded `research-commons@next` (`v1.0.0-rc.1`, commit `3dace0af297157f8b3f63d6a7faf544d63896761`, Go `1.27.2`, store layout `rc-store/1`) as the publication and curation substrate for a multi-domain bibliography, Yukon submission lineage DAG, and 12-page semantic research wiki documenting `shrincspl-us` (`Layr-Labs/shrincs.golf`).

**Overall Viability Verdict: Viable and architecturally sound as a tamper-evident, content-addressed knowledge ledger; ergonomic gaps remain for human web browsing and typed-graph querying.**

## 1. Architectural Strengths Verified on `v1.0.0-rc.1`

1. **Self-Certifying Content Addressing (`blobs/sha256/<64 hex>`):** Every wiki page, bibliography JSON, BibTeX file, and lineage graph is addressed by its full OCI-style SHA-256 digest (`sha256:<64 lowercase hex>`). Two contributors publishing identical synthesis bytes deduplicate automatically with no shared mutable manifest (`DESIGN-notes-claims-model.md` I1, §4).
2. **Per-Key Append-Only Hash-Chained Signed Logs (`statements/<signer>/<id>`):** Every statement is framed with DSSE v1.0.2 PAE (`application/vnd.research-commons.<kind>.v<major>+json`), serialized in RFC 8785 JCS canonical I-JSON (integers only, `|n| ≤ 2^53 − 1`, duplicate keys refused), and signed with pinned FIPS 186-5 Ed25519 (default) or EIP-191 secp256k1. Putting `seq` and `prev` inside the signature guarantees forks are visible (`FORK`), never relayer rewrites (I3).
3. **Strict Data-vs-Control-Plane Separation (`commons hub check --base`):** `CLI-CONTRACT.md` (H-12, H-31, H-32) reads `hub-policy.json` from the `--base` git object database (never the PR head), enforces append-only data paths (`blobs/` and `statements/`), and runs offline with zero network calls or code execution (`no registry change; no fetch; no cache`, H-14). A single validation core serves `pull`, `push`, and `hub check`.
4. **Epistemic Hygiene (`authored` vs. `observed`, Disclosures Separate from Grades):** Distinguishing `authored` syntheses (this wiki, `CC-BY-4.0`; structured metadata tables, `CC0-1.0`) from `observed` external benchmark captures—and carrying SPDX `licence` and `availability` beside grades without contaminating verification exit codes (I6)—maps cleanly onto formal-benchmark scholarship where third-party papers and submissions must never be relicensed (`COMMONS-TEMPLATE.md` R1–R8).
5. **Honest Documented Limits (`KNOWN-LIMITS.md`, I11):** Every open gap (`L-01` through `L-27`) is pinned by a failing conformance test so documentation cannot drift silently from implementation.

## 2. Concrete Friction Points Discovered During `v1.0.0-rc.1` Dogfooding

### F1. Data-Only Hub Surface vs. GitHub Web-Browsable Markdown (`CLI-CONTRACT.md` H-31 / H-32)
- **Observation:** The hub data surface permits only extensionless `blobs/sha256/<64 hex>` and `statements/<signer>/<id>`. On GitHub, clicking a `blobs/sha256/...` file displays raw text rather than rendered Markdown, and relative links between wiki pages do not resolve in GitHub's web UI.
- **Tension:** Publishing human-readable mirrored Markdown under a directory like `wiki/` requires declaring it in `hub-policy.json`'s `control_plane`, committing it in a **separate PR** from any data-surface commit (H-32 refuses mixed control-plane + data-surface PRs), and maintaining a generator so the mirror cannot drift from the signed `blobs/sha256/` source of truth.
- **Suggested upstream improvement:** An official static read-only renderer (e.g., `commons export-site` / GitHub Pages action reading only signed `authored` + `edition` blobs) that keeps the hub git tree 100% pure `rc-store/1` while giving humans a clickable web view with verified digest badges.

### F2. No Native Typed-Link Graph, Tag-Filter, or Backlink Query CLI
- **Observation:** `commons list` prints flat blob/resource rows, and `commons show <digest>` inspects statements targeting one blob. There is no CLI command to query all blobs carrying a given `describes.tags` value, list incoming backlinks (`describes.links` pointing to `<digest>`), or dump the typed relation graph (`authored.extends`, `authored.supersedes`, `describes.links`, `refutes`) as JSON/DOT/Mermaid.
- **Impact on semantic wikis:** Building a wiki navigation index or checking dangling edges requires writing custom scripts over `statements/` or maintaining an auxiliary manifest (`wiki_edges.json`) outside `commons`.

### F3. `describes` CLI Flag Gaps & Single-Target `authored` Lineage
- **Observation:**
  1. `commons publish --kind describes` exposes `--about` and `--note`, but has **no CLI flags for `--tags` or `--links`** (verified in `commons help publish`). Publishing typed semantic-wiki edges or topic tags therefore requires generating temporary `--draft` JSON files for every edge.
  2. `authored` allows at most one `extends` digest and one `supersedes` digest (single-parent chain, not a multi-parent synthesis DAG—e.g., a wiki page synthesizing 3 prior concepts cannot express all 3 in `authored.extends`).
  3. `describes.links[].rel` restricts values to IANA Link Relations (RFC 8288 §2.1.1) or full URIs (§2.1.2), and resolvers explicitly ignore `rel` (`DESIGN-notes-wire-format.md` §5). Expressing research-graph edges such as `depends_on`, `bounds`, `implements`, or `refutes` requires minting custom URI predicates (e.g., `https://w3id.org/...` or a hub-scoped URI), whereas `refutes` is a separate statement kind (`kind: "refutes"`, which targets a *statement id*, not a content digest!).

### F4. Schema / Rule Dialects (`L-06`), `--json` Versioning (`L-12`), and Auxiliary CLI Rough Edges
- **`L-06` (no rule/schema dialect):** Collection editions can reference a `schema` blob or `rules`, but `v1.0.0-rc.1` leaves them `unchecked`—meaning CI cannot yet enforce domain JSON schemas (such as I-JSON bibliography fields or required wiki frontmatter) on `intended_for` contributions.
- **`L-12` (unversioned `--json`):** Automation scripts consuming `commons list --json` / `show --json` lack a `schema` version token.
- **`L-16` & `L-17`:** `publish` does not automatically run `anchor stamp` (requiring a manual second step before `push`), and `push` works only inside a git checkout of the hub (`push --out` package archive not yet implemented).
- **`L-25` (external signing gap):** `publish --prepare` refuses bare `authored` and `describes` statements unless acting under a fixed-root identity grant (`--as`), adding ceremony for hardware-wallet-signed solo wiki hubs.
- **Minor CLI & docs polish:**
  - `commons version` exits `2` (`unknown command`) while `commons --version` works; aliasing `version` as a subcommand would reduce user friction.
  - `docs/COLLABORATING.md` still shows the 0.4 alpha CLI (`registry/`, `store/`, `--link`) behind a top deprecation banner; shipping a 1.0 `COLLABORATING.md` walkthrough for `next` hub maintainers would prevent copy-paste errors.
  - Strict integer-only I-JSON (`DESIGN-notes-wire-format.md` §1) is a strong canonicalization choice, but requires explicit tooling guidance for scientific metrics (`"0.0063"` bits, `"16.91"` GiB encoded as decimal strings + unit fields rather than JSON floats).

## 3. Practical Recommendations for `shrincspl-us` and Yukon Workflows

1. **Hub Ingestion Topology (Works Cleanly Today on `v1.0.0-rc.1`):**
   - Publish each wiki page (`text/markdown`, `type: "report"` / `"synthesis"`, `licence: "CC-BY-4.0"`) and each structured dataset (`bibliography.json`, `submissions_lineage.json`, `wiki_edges.json`, `application/json`, `licence: "CC0-1.0"`) as signed `authored` statements.
   - Publish typed cross-links and topic tags via `describes` `--draft` statements referencing exact `sha256:` digests, using IANA relations (`related`, `describes`, `cite-as`) plus stable extension URIs for typed graph edges (`extends`, `depends_on`, `bounds`, `implements`, `refutes`).
   - Bind all artifacts into a curated `genesis` + `edition` collection resource (`type: "collection"`, `selection: "curated"`, member roles `wiki-page`, `bibliography`, `lineage`, `graph-index`), and verify the whole hub offline via `commons fsck` and `commons hub check`.
2. **Linking from Yukon Public Submission Notes (`Layr-Labs/shrincs.golf`):**
   - Cite the hub repository URL, the collection **genesis resource id** (64-hex), the current **edition id**, and the exact `sha256:` content digests of relevant wiki pages (e.g., `10-lean4-kernel-replay-memory` or `05-lead-absorbed-state-rans`) inside the prose provenance section of Yukon notes (`sig-golf-presentation` stays concise and spec-compliant).
   - Because `sha256:` digests are immutable and offline-verifiable (`commons verify <digest>`), readers and judges can audit cited negative results, superoptimization proofs, and literature mappings years later without link rot.
3. **Linking in GitHub Issues (`Layr-Labs/shrincs.golf` & `research-common/research-commons#241`):**
   - Present the hub as a companion community knowledge base (zero changes to `shrincs.golf` competition rules or code) and share the concrete `v1.0.0-rc.1` ergonomic findings upstream on `research-common/research-commons#241` per `COMMONS-TEMPLATE.md` R14 ("record gaps upstream, do not work around silently").

## Related Pages
- [01-scoring-and-s2755-frontier](01-scoring-and-s2755-frontier.md) — Domain benchmarks captured in this hub.
- [11-yukon-submission-evolution](11-yukon-submission-evolution.md) — Submission provenance graph curated in this hub.
