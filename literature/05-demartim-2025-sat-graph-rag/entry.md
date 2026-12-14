## 05. SAT-Graph RAG: An Ontology-Driven Graph RAG for Legal Norms: A Structural, Temporal, and Deterministic Approach

| Field | Value |
|---|---|
| Authors | Hudson de Martim (Federal Senate of Brazil) |
| Year | 2025 |
| Venue | arXiv preprint (v5, 11 Sep 2025). A 6-page version appears in *Legal Knowledge and Information Systems (JURIX 2025)*, Frontiers in Artificial Intelligence and Applications vol. 416, IOS Press, pp. 282–287, DOI 10.3233/FAIA251598, under a slightly different title: "… A Hierarchical, Temporal, and Deterministic Approach" |
| Theme | Version- and time-aware RAG |
| Type | preprint (extended version of a peer-reviewed short paper); conceptual framework |
| Landing page | <https://arxiv.org/abs/2505.00039>: checked 2026-12-13 with Playwright: HTTP 200, title and author match. JURIX page <https://doi.org/10.3233/FAIA251598> → ebooks.iospress.nl: HTTP 200, title differs ("Hierarchical" instead of "Structural") |
| Downloaded from | <https://arxiv.org/pdf/2505.00039v5> |
| File | `05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf` (22 pages) |
| Code / data | None found for this paper; v5 describes only a "conceptual architecture" (arXiv comment). The follow-up API specification is at <https://github.com/hmartim/sat-graph-api> (MIT; see entry 06). arXiv licence CC BY 4.0. |
| Cite as | de Martim, H. (2025). An ontology-driven graph RAG for legal norms: A hierarchical, temporal, and deterministic approach. In *Legal Knowledge and Information Systems (JURIX 2025)* (Frontiers in Artificial Intelligence and Applications, Vol. 416, pp. 282–287). IOS Press. https://doi.org/10.3233/FAIA251598. Extended version: arXiv:2505.00039v5 |

### Summary

SAT-Graph RAG models statutes as a knowledge graph based on LRMoo. Abstract Norms and Components (Works) are separated from dated Component Temporal Versions (CTVs) and language versions, and text chunks attach to the language versions (Sec. 3.2–3.3, pp. 4–7). When one component is amended, a new CTV is created for it. Parent versions are built as aggregations that reuse the unchanged children's CTVs, so the full text of any provision on a date can be reconstructed deterministically (Sec. 3.4, pp. 7–8). Each change is reified as an Action node that links the amending provision, the terminated version and the new version (Sec. 3.5.1, p. 9). A planner LLM turns queries into structural and temporal constraints, selects valid CTVs by `valid_start ≤ t < valid_end` under a disclosed policy (default SnapshotLast), and generates cited answers (Sec. 4.3–4.4, pp. 14–18). Evaluation is a qualitative case study on the Brazilian Constitution that contrasts designed behaviour with a flat-RAG baseline; no system is run and no numbers are reported (Sec. 4.3, p. 14).

### Relevance to AmendRAG

- Closest conceptual ancestor for the thesis's change events and provenance: amendment events as first-class nodes, component-level versions, deterministic point-in-time selection, and policy disclosure in answers. It also distinguishes promulgation from validity dates (p. 15).
- What it leaves open: no implementation or quantitative evaluation (the author calls for a benchmark, p. 19). Each version's text comes from the official multi-temporal compiled (consolidated) text (p. 13), not from applying an amendment's operation to the prior text. It has no applicability scope beyond structure and time, no case anchor date or transitional rules, no reversal handling, and population needs a parser or fine-tuned LLM "ideally followed by human review" (p. 5).

### Checks

- "Component-level temporal versions, amendment events as graph nodes and deterministic point-in-time retrieval": confirmed (Sec. 3.2–3.5; Query Pattern 1, pp. 14–15).
- "Evaluated qualitatively; calls for a benchmark": confirmed (p. 14 "We evaluate this capability qualitatively"; p. 19 "requires a dedicated benchmark"; Future Work, p. 21). Stronger than the claim: v5 reports no running implementation ("could be implemented", p. 12).
- "Does not report composing a rule from partial amendments": partly wrong; reword. The model does compose a provision's state on a date from component-level versions: an amendment to one child creates a new child CTV, and the parent state aggregates it with the unchanged siblings' CTVs (Sec. 3.4, pp. 7–8, Figs. 5–6). What it does not do is derive the new wording by applying the amendment's change operation; new CTV texts come from the consolidated compilation. Suggested wording: "composes provision states from component versions taken from consolidated texts; does not derive them from amendment operations or handle applicability scope."
- Citation: the proposal cites only arXiv. The peer-reviewed JURIX 2025 version has a different title word ("Hierarchical") and is 6 pages; author name is "de Martim" (lowercase "de").
