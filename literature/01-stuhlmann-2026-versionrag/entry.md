## 01. VersionRAG: Version-Aware Retrieval-Augmented Generation for Evolving Documents

| Field | Value |
|---|---|
| Authors | Linus Stuhlmann, Kajaluxan Mathitharan, Daniel Huwiler, Kurt Stockinger, Jonathan Fürst |
| Year | 2026 (v2; v1 was 2025) |
| Venue | Preprint (arXiv); accepted to Findings of EACL 2027 per the arXiv comment |
| Theme | Version- and time-aware RAG |
| Type | Preprint (accepted conference paper) |
| Landing page | <https://arxiv.org/abs/2510.08109>: checked 2026-12-13 with Playwright: HTTP 200, title matches. v2 has five authors, while the proposal cites three (v1). |
| Downloaded from | <https://arxiv.org/pdf/2510.08109v2> and <https://arxiv.org/pdf/2510.08109v1> |
| File | `01-stuhlmann-2026-versionrag/versionrag-v2.pdf` (28 pages); `versionrag-v1.pdf` (25 pages, the version the proposal cites) |
| Code / data | <https://github.com/jofulab/versionrag> (loads); <https://huggingface.co/VersionRAG> (loads). The legal data is Crown copyright, released under the Open Government Licence v3.0. |
| Cite as | Stuhlmann, L., Mathitharan, K., Huwiler, D., Stockinger, K., & Fürst, J. (2026). VersionRAG: Version-aware retrieval-augmented generation for evolving documents. *Findings of EACL 2027*. arXiv:2510.08109v2. |

### Summary

Standard RAG confuses versions: the version number in a question barely affects embedding similarity, so all versions come back with similar scores. It also misses *implicit* changes, facts such as "added in version X" that appear in no single document (pp. 1–2).

VersionRAG builds a hierarchical graph of categories, documents, versions, content and change nodes, with NEXT edges in version order. Change nodes come from changelogs or from diffing consecutive versions with an LLM. Queries are routed by intent: content (a vector search filtered to the resolved version), version listing, or change (a graph lookup) (Sections 3–4).

Results:
- Software: 84.2–94.4% on VersionQA-Software (869 questions), against 34.3–57.6% for naive RAG (Table 1).
- Legal: 67.6–74.8% on VersionQA-Legal (547 questions over 355 point-in-time versions of five UK Acts), against 20.7–26.0% for naive RAG (Table 5).
- Ablation: a graph-free metadata filter scores about the same as the graph without change nodes (85.5% against 86.1%, p = 0.48). The gain comes from version-aware filtering. The change layer adds +13.6 points on explicit-change and +28.3 on implicit-change questions (Table 2).

### Relevance to AmendRAG

- This is baseline B2, and the gap still holds. VersionRAG selects a *version*, under one total order and one constraint axis. Its limitations section leaves "in-force-date semantics" for statutes as future work (p. 10). It has no applicability scopes and no case anchor date, so it cannot represent co-existing regimes.
- VersionQA-Legal fits the snapshot condition. Its versions are consolidated snapshots taken along the in-force date axis (Appendix E.2), which is the thesis's *snapshot* condition (H2). It is redistributable, so it can serve as a ready-made snapshot dataset and as the B2 sanity check.
- Support for H2. The metadata-filter result suggests that, once versions are filtered correctly, extra structure adds little for point-in-time lookups.
- Free change events. In 9 of 10 sampled legal implicit-change items, an earlier version carries an amendment annotation such as "inserted (1.10.2012)" (p. 6). legislation.gov.uk's annotations are therefore a source of explicit change events at no extraction cost.
- Agentic variant. The authors call agentic RAG orthogonal: an agent "still sees conflicting versions", so VersionRAG "can serve as a version-consistent back-end" (pp. 2–3). They also note that pipeline extraction errors "persist in the graph until reindexing rather than being corrected at query time" (p. 10). That argues for some reasoning at question time.

### Checks

The proposal cites v1 (Huwiler, Stockinger & Fürst, 2025). v2 (27 Nov 2026) is substantially different:

| Point | Proposal (from v1) | v2 (current) |
|---|---|---|
| Authors | Huwiler, Stockinger, Fürst | Stuhlmann, Mathitharan, Huwiler, Stockinger, Fürst |
| Benchmark | VersionQA, 100 questions over 34 technical documents | VersionQA-Software (869 q) and VersionQA-Legal (547 q, amended UK legislation) |
| Headline result | 90% against 58% for naive RAG | Up to 94.4% (software); 67.6–74.8% (legal) |
| Domain | "Built for versioned technical documentation" | Software *and* amended UK legislation |

What this means for the proposal:
- The proposal's claim that amendment semantics are "outside its scope" no longer holds.
- Section 6.2 checks the B2 reproduction "on VersionQA"; it needs to say which of the two datasets.
- v2 scores answers with an LLM judge (gpt-5.4), checked afterwards with an NLI metric and a 306-answer human audit (Section 6.7). The proposal prefers deterministic key-field scoring.
