## 37. Rasmussen et al. 2025: Zep: A Temporal Knowledge Graph Architecture for Agent Memory

| Field | Value |
|---|---|
| Authors | Preston Rasmussen, Pavlo Paliychuk, Travis Beauvais, Jack Ryan, Daniel Chalef (all Zep AI) |
| Year | 2025 (arXiv v1, 20 Jan 2025; only version) |
| Venue | preprint (arXiv), cs.CL |
| Theme | Temporal memory and knowledge graphs (contrast only) |
| Type | preprint (industry system paper) |
| Landing page | <https://arxiv.org/abs/2501.13956>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; no later version |
| Downloaded from | <https://arxiv.org/pdf/2501.13956v1> |
| File | `37-rasmussen-2025-zep/zep.pdf` (12 pages) |
| Code / data | Graphiti engine: <https://github.com/getzep/graphiti> (opened 2026-12-13: HTTP 200, Apache-2.0). Zep itself is a commercial service. Benchmarks used: DMR (from MemGPT) and LongMemEval. The paper says its experiment notebooks "will be made publicly available" (p. 5); not checked further. |
| Cite as | Rasmussen, P., Paliychuk, P., Beauvais, T., Ryan, J., & Chalef, D. (2025). *Zep: A temporal knowledge graph architecture for agent memory* (arXiv:2501.13956). arXiv. https://doi.org/10.48550/arXiv.2501.13956 |

### Summary

Zep is a memory layer for LLM agents built on Graphiti, a temporally aware knowledge graph. The graph has three tiers (p. 1). An episode subgraph keeps raw messages, text or JSON unchanged. A semantic subgraph holds entities and fact edges extracted by an LLM. A community subgraph holds clusters. Zep is bi-temporal (p. 2). Timeline T orders events. Timeline T′ records when facts were ingested. Each fact edge carries t_valid and t_invalid, and t′created and t′expired (p. 3). Episodic edges keep two-way links between facts and their source episodes, "for citation or quotation" (p. 3). When an LLM finds that a new edge contradicts an existing edge whose time range overlaps, the old edge is invalidated: its t_invalid is set to the new edge's t_valid, and newer information always wins (p. 3). Results: on DMR, 94.8% with gpt-4-turbo against 93.4% for MemGPT, and 98.2% with gpt-4o-mini (Table 1, p. 6). On LongMemEval, 71.2% against a 60.2% full-context baseline with gpt-4o (+18.5%), using about 1.6k instead of 115k context tokens. Latency fell about 90% (Table 2, p. 7). Single-session-assistant questions got worse: −17.7% with gpt-4o (Table 3, pp. 7–8).

### Relevance to AmendRAG

- Contrast and positioning: the closest general-purpose analogue to the thesis's idea of storing sources unchanged, extracting dated facts with provenance, and letting later facts supersede earlier ones.
- What it leaves open: supersession is all-or-nothing at the level of a whole entity–relation edge, and newer facts always win. There is no notion of conditional rules, applicability scope, partial amendment of a rule, reversal back to an earlier rule, or transitional co-existence that depends on a case's anchor date. It is evaluated only on conversational memory benchmarks.

### Checks

- Claim "Validity intervals, provenance links, and supersession of an earlier fact by a later one": confirmed. Validity intervals come from t_valid/t_invalid in the bi-temporal model (pp. 2–3). Provenance comes from episodic edges with two-way indices to source episodes (p. 3). Supersession works by edge invalidation on temporally overlapping contradictions (p. 3, Sec. 2.2.3).
- Claim "Supersedes whole facts between entities in dialogue or narrative corpora; conditional rules with scopes are not modelled": confirmed, with one nuance. Invalidation acts on whole fact edges between entities (p. 3). The paper never mentions conditions, scopes or exceptions; I checked by searching the full text. Episodes may also be text or JSON business data (p. 2), but all experiments use conversations (DMR, LongMemEval; pp. 5–8). "Dialogue" is accurate for the evaluation. "Narrative corpora" is not something the paper evaluates.
- The citation matches: authors, year, arXiv:2501.13956. There is no peer-reviewed venue.
