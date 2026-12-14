## 18. Agentic RAG survey: Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG

| Field | Value |
|---|---|
| Authors | Aditi Singh, Abul Ehtesham, Saket Kumar, Tala Talaei Khoei, Athanasios V. Vasilakos |
| Year | 2026 (v4, 1 Apr 2026); first version 2025 (v1, 15 Jan 2025) |
| Venue | Preprint (arXiv); no venue given |
| Theme | Agentic retrieval (survey) |
| Type | Survey (preprint) |
| Landing page | <https://arxiv.org/abs/2501.09136>: checked 2026-12-13 with Playwright: HTTP 200, title and five authors match. Versions: v1 15 Jan 2025, v2 3 Feb 2025, v3 4 Feb 2025, v4 1 Apr 2026 (latest). |
| Downloaded from | <https://arxiv.org/pdf/2501.09136v4> |
| File | `18-singh-2025-agentic-rag-survey/agentic-rag-survey.pdf` (42 pages, v4) |
| Code / data | <https://github.com/asinghcsu/AgenticRAG-Survey> (loads; reading list) |
| Cite as | Singh, A., Ehtesham, A., Kumar, S., Talaei Khoei, T., & Vasilakos, A. V. (2026). Agentic retrieval-augmented generation: A survey on agentic RAG (Version 4). arXiv:2501.09136v4. (Originally posted 2025.) |

### Summary

The survey defines agentic RAG as RAG with autonomous agents that use four patterns: reflection, planning, tool use and multi-agent collaboration (Section 3). It traces RAG from naïve, advanced, modular and graph RAG to agentic RAG (Section 2.3). It lists five workflow patterns: prompt chaining, routing, parallelization, orchestrator–workers and evaluator–optimizer (Section 4). Its taxonomy (Section 5) has seven architecture types: single-agent router, multi-agent, hierarchical, agentic corrective RAG, adaptive agentic RAG (a classifier picks no retrieval, single-step or multi-step by query complexity), graph-based agentic RAG (Agent-G, GeAR), and agentic document workflows. v4 adds a taxonomy-driven comparison (Table 3, p. 33) and "lessons learned" (Section 10). It is a qualitative survey with no experiments of its own.

Taxonomy the thesis could use (Table 3, p. 33). Dimensions: agent cardinality (single / multiple / tiered), control structure (centralized / flat / hierarchical or evaluator-based / adaptive or structured), knowledge representation (unstructured / hybrid / graph or document-centric), knowledge dependency, reasoning mode (implicit LLM-driven / distributed / supervisory / "relational or symbolic + LLM"), reasoning depth, retrieval adaptivity, scalability, latency and engineering complexity. Placing the thesis's agentic variant: a single agent with centralized control, over structured knowledge (change events and reconstructed claims, close to the "graph-based / document-centric" column), with "symbolic + LLM" reasoning, since the reconstruction is deterministic code. A schema-validation and abstain step adds an evaluator (corrective) element. Section 10 supports this choice: "Agentic RAG is not always the right default" (10.1), "retrieval quality remains the primary bottleneck" (10.3), autonomy needs "explicit stopping criteria" (10.4), and evaluation should cover the process, not just outcomes (10.5).

### Relevance to AmendRAG

- Gives vocabulary and a citable taxonomy to place the agentic variant (above) and to justify keeping a non-agentic pipeline as the main method.
- Gap: the survey does not address time, document versions or conflicting sources at all (no section on temporal or versioned retrieval); its legal section (7.3) covers only contract review.

### Checks

- Latest version: v4 (1 Apr 2026), as requested. The citation year 2025 refers to v1; v4 is dated 2026.
- Authors: confirmed (the landing page metadata writes "Khoei, Tala Talaei"; the PDF writes "Tala Talaei Khoei").
- Small inconsistency in v4: the abstract says the taxonomy is based on "agent cardinality, control structure, autonomy, and knowledge representation", but Table 3 has no separate "autonomy" row (it uses retrieval adaptivity and reasoning mode instead). Sections 6 and 9 both carry the title "Comparative Analysis of Agentic RAG Frameworks".
