## 06. SAT-Graph API: Deterministic Legal Agents: A Canonical Primitive API for Auditable Reasoning over Temporal Knowledge Graphs

| Field | Value |
|---|---|
| Authors | Hudson de Martim (Federal Senate of Brazil) |
| Year | 2026 (v3, 28 Apr 2026; v1 7 Oct 2025) |
| Venue | preprint (arXiv) |
| Theme | Version- and time-aware RAG / agentic |
| Type | preprint (specification) |
| Landing page | <https://arxiv.org/abs/2510.06002>: checked 2026-12-13 with Playwright: HTTP 200, title and author match |
| Downloaded from | <https://arxiv.org/pdf/2510.06002v3> |
| File | `06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf` (31 pages) |
| Code / data | <https://github.com/hmartim/sat-graph-api> (opened 2026-12-13): OpenAPI 3.x specification and docs, MIT licence. No implementation, graph data or evaluation data. arXiv licence CC BY 4.0. |
| Cite as | de Martim, H. (2026). *Deterministic legal agents: A canonical primitive API for auditable reasoning over temporal knowledge graphs* (arXiv:2510.06002v3). arXiv. https://arxiv.org/abs/2510.06002 |

### Summary

The paper specifies the SAT-Graph API, a typed library of read-only primitives through which an LLM agent queries a SAT-Graph (entry 05) instead of writing SQL, SPARQL or Cypher (pp. 1–3, 14). Under its "Probability Isolation" principle, only intent translation, initial semantic anchoring and final narration are stochastic; temporal, structural and causal traversal over canonical IDs is deterministic (Sec. 3.3). The data model has Item, Version, TextUnit, Action and Relation. A Version carries a `validityInterval` and an optional `applicabilityInterval` (for example vacatio legis), plus the Actions that produced and terminated it (pp. 9–11). Primitives include `resolveItemReference`, `getValidVersions` (with a bi-temporal `observerTime`), `getApplicableVersions`, `getItemVersions`, `getItemHistory`, `getActionsBySource` and `queryActions` (Table 2, p. 14; pp. 15–19). Use cases show execution plans only; Sec. 5.2 states an "Empirical Evaluation Gap" (p. 28).

### Relevance to AmendRAG

- Directly relevant to the supervisor's agentic variant: it is a ready-made tool vocabulary for an agent that reasons over a rule's amendment history at question time. Its separation of validity from applicability maps onto the thesis's transitional applicability.
- What it leaves open: no implementation or evaluation. It assumes a curated graph already exists (the "Dependence on Graph Quality" limitation, p. 28), whereas the thesis builds the event store automatically with LLM extraction. `getValidVersions` returns possibly several versions and "does not decide which version controls" (p. 16), which leaves the reconstruction the thesis targets to the agent.

### Checks

- "Defines agent tools for point-in-time retrieval, version history and provenance": confirmed (Sec. 3.6.2–3.6.4; Table 2, p. 14).
- "A specification, not evaluated": confirmed (abstract: "not an empirical benchmark, but a formal architectural specification"; Sec. 5.2, p. 28).
- "A follow-up to SAT-Graph RAG": confirmed (abstract; Sec. 1, p. 2).
- Citation: the given year 2025 is the v1 date; the downloaded v3 is from 28 Apr 2026 and was substantially revised (arXiv comment). Cite v3 or note the version.
