## 14. Legal-R1: Agentic Retrieval for Evidence-Based Legal Reasoning

| Field | Value |
|---|---|
| Authors | Huaiwen Pang, Jiale Han, Junying Chen, Wenjun Xiao, Benyou Wang |
| Year | 2026 (v1) |
| Venue | Preprint (arXiv); no venue given (no arXiv comment) |
| Theme | Agentic retrieval |
| Type | Preprint |
| Landing page | <https://arxiv.org/abs/2610.18611>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. v1 of 13 Oct 2026 is the only version. |
| Downloaded from | <https://arxiv.org/pdf/2610.18611v1> |
| File | `14-pang-2026-legal-r1/legal-r1.pdf` (21 pages) |
| Code / data | <https://github.com/killerqueen-wonder/Legal-R1> (loads; "agentic retrieval for legal LLM") |
| Cite as | Pang, H., Han, J., Chen, J., Xiao, W., & Wang, B. (2026). Legal-R1: Agentic retrieval for evidence-based legal reasoning. arXiv:2610.18611v1. |

### Summary

The paper treats legal QA as evidence construction: the answer must rest on valid, authoritative and diverse evidence, which one-shot semantic retrieval does not ensure (pp. 1–2). Legal-R1 splits the work into three agents: a *Lawyer* agent that chooses at each turn between STATUTE, PRECEDENT and STOP and writes the query; a *Legal Assistant* that retrieves statutes (with an LLM reranker conditioned on the Lawyer's stated intent) and precedents (with an MMR score that mixes relevance, court-level authority and diversity of sentencing severity); and a *Judge* that writes the final answer from the whole trajectory (Section 3.2). Only the Lawyer (Qwen3-8B) is trained, with evidence-masked SFT on teacher trajectories and then GRPO with a multi-part reward (Section 3.3). The statute corpus holds 296 active laws (43,117 articles) and 555 judicial interpretations, and the precedent corpus 53,277 criminal judgments from LeCaRDv2 (Section 4.1). On LawBench and LexEval it averages 60.28, against 45.59 for the best RAG baseline (R-Search) and 56.87 for GPT-5.4-Mini, behind DeepSeek-V4-Flash-Preview (66.47) (Table 1, p. 6). Adaptive retrieval beats fixed one-turn and three-turn retrieval on LawBench (57.36 against 53.95 and 54.65; Table 4).

### Relevance to AmendRAG

- Positioning for the agentic variant. A trained agent that decides *when* to retrieve, *which source*, and *when to stop* is the "control" part of an agentic design. The thesis can cite it for that pattern.
- No temporal applicability. The corpus holds only current law ("296 active laws"), each article annotated with an effective date, but the method never filters or reasons by date. The authors state the system is "strictly tailored to the contemporary Chinese legal framework" and that "outdated legal contexts could produce entirely invalid results" (p. 17). In an appendix example, retrieval returns the *current* text of an article, and the model without retrieval produces an older version (p. 12). So the paper treats older versions as errors, not as possibly applicable law. This is the gap the thesis fills.
- "Authority" here means court hierarchy for precedents, not the hierarchy of norms or amendment order.
- No abstention: STOP means "evidence is sufficient", not "cannot answer".

### Checks

- "A trained agent decides when and where to retrieve": confirmed (Lawyer agent, action space {STATUTE, PRECEDENT, STOP}, Section 3.2.1).
- "Selection weighs legal authority and applicability": partly confirmed. Authority: yes, as a court-level score in precedent reranking (Section 3.2.2). Applicability: named in the abstract and introduction, but implemented only as an LLM reranker conditioned on the retrieval intent (statutes). The intro lists "temporal validity" as a constraint (p. 1), but nothing in the method handles it. ("Task-driven applicability gating" in Section 4.2 and Appendix G.3 is a training-data filter, not retrieval.)
- Inconsistency in the paper: Section 5.1 names Qwen3-8B as the judge model, while the captions of Tables 1 and 2 say results are judged by DeepSeek-V4-Flash-Preview.
- Citation (Pang et al., 2026, arXiv:2610.18611): confirmed.
