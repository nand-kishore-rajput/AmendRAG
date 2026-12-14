## 66. Building code review: Automatic Building Code Review: A Case Study

| Field | Value |
|---|---|
| Authors | Hanlong Wan, Weili Xu, Michael Rosenberg, Jian Zhang, Aysha Siddika (Pacific Northwest National Laboratory, per the PDF) |
| Year | 2025 |
| Venue | preprint (arXiv), cs.SE; no venue comment or journal reference. The PDF's DOE notice mentions "the publisher, by accepting the article for publication", but names no venue. |
| Theme | Building-code and regulatory compliance checking |
| Type | preprint (case study) |
| Landing page | <https://arxiv.org/abs/2510.02634>: checked 2026-12-13 with Playwright: HTTP 200, title and five authors match |
| Downloaded from | <https://arxiv.org/pdf/2510.02634v1> (only version) |
| File | `66-wan-2025-building-code-review/building-code-review.pdf` (19 pages) |
| Code / data | none found (no repository or data link in the paper) |
| Cite as | Wan, H., Xu, W., Rosenberg, M., Zhang, J., & Siddika, A. (2025). *Automatic building code review: A case study* (arXiv:2510.02634). arXiv. https://doi.org/10.48550/arXiv.2510.02634 |

### Summary

The paper proposes an agent framework for automated code review in which LLM agents extract building attributes from BIM and other files (geometry, schedules, system attributes) (abstract, p. 2). Compliance is then checked in two ways: (i) an MCP agent that calls the US DOE COMcheck API, a deterministic rule engine for ASHRAE 90.1 and IECC, and (ii) a RAG pipeline that retrieves and reasons over code text (pp. 2, 10). The evaluation is a set of case demonstrations, not a benchmark. The central example is one query: "What is the lighting power allowance for a 500-square-meter bank according to ASHRAE Standard 90.1-2022?" (pp. 10, 14). Through the COMcheck MCP agent, the answer is consistently the correct 3,019 W. Under RAG or direct LLM queries, different LLMs return 5,500, 7,585, 5,400 or 3,019 W, depending on whether they pick Table 9.5.1 or Appendix G3.8 (pp. 12–13, Fig. 7). A model comparison on two RAG prompts reports only response time and token use, with no accuracy: GPT-4o is fastest and most stable, o4-mini the most variable, and o3-mini failed to produce valid output (Sec. 4.1, pp. 11–12, Fig. 6). The authors conclude that the agent pipeline gives rigour and reproducibility but only covers what COMcheck encodes; they suggest a hybrid (pp. 13–14). Future work names tracking "jurisdiction- or state-specific amendments, and new editions of regulatory codes" with version-tracking "similar to those used in software repositories" (p. 15).

### Relevance to AmendRAG

- Positioning for the agentic variant and the RAG baselines: it is a recent, concrete example of plain RAG over a building code giving unstable answers because the model picks the wrong table or provision, while a deterministic engine reached through tool calls answers consistently. That supports the thesis's design: deterministic reconstruction behind an LLM interface, with an agentic variant calling tools. It also names local amendments and code editions as unsolved (pp. 5, 15).
- What it leaves open: the "evaluation" is one query on one code edition, with no accuracy metric, no statistics, and no amendment or version handling. The determinism comes from a hand-built external rule engine (COMcheck), which the thesis wants to avoid needing. The thesis supplies the systematic benchmark and the version-aware reconstruction this paper lists as future work.

### Checks

- Search-summary claim "Compares tool-calling agents over MCP with RAG for ASHRAE 90.1-2022 compliance": broadly confirmed, but it overstates the evidence. The MCP-vs-RAG comparison is a qualitative demonstration on a single lighting-power query (Fig. 7, pp. 12–14), not a systematic comparison. The cross-model test measures latency and tokens only (Fig. 6). The abstract's claim that "MCP agent pipelines perform better than RAG reasoning pipelines" rests on that one example.
- Citation: authors, title and arXiv ID are correct; it is a 2025 preprint (v1, 3 Oct 2025) with no venue found. The PDF has a broken cross-reference ("Error! Reference source not found.", p. 12).
