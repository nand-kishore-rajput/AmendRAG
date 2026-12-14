## 78. Synthetic data survey: On LLMs-Driven Synthetic Data Generation, Curation, and Evaluation: A Survey

| Field | Value |
|---|---|
| Authors | Lin Long, Rui Wang, Ruixuan Xiao, Junbo Zhao, Xiao Ding, Gang Chen, Haobo Wang |
| Year | 2024 |
| Venue | Findings of the Association for Computational Linguistics: ACL 2024 (Bangkok), pp. 11065–11082 |
| Theme | Synthetic benchmarks and data contamination |
| Type | survey (peer-reviewed, Findings) |
| Landing page | <https://aclanthology.org/2024.findings-acl.658/>: checked 2026-12-13 with Playwright: HTTP 200, title and all seven authors match, Findings of ACL 2024, pages 11065–11082, DOI 10.18653/v1/2024.findings-acl.658. arXiv page <https://arxiv.org/abs/2406.15126> also checked (HTTP 200, same title and authors, only v1, 14 Jun 2024). |
| Downloaded from | <https://aclanthology.org/2024.findings-acl.658.pdf> |
| File | `78-long-2024-synthetic-data-survey/synthetic-data-survey.pdf` (18 pages) |
| Code / data | none found (the paper links no repository) |
| Cite as | Long, L., Wang, R., Xiao, R., Zhao, J., Ding, X., Chen, G., & Wang, H. (2024). On LLMs-driven synthetic data generation, curation, and evaluation: A survey. In *Findings of the Association for Computational Linguistics: ACL 2024* (pp. 11065–11082). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.findings-acl.658 |

### Summary

The survey organises work on generating datasets with LLMs around one generic workflow, written as D_gen ← M_p(T, D_sup): a model M, prompted with p, produces data for a task T, optionally from seed data D_sup (Section 2.1, p. 2 / 11066). It names two core requirements for generated data: faithfulness (coherent, correct labels, no hallucinated facts) and diversity (variation in length, topic and style), and notes that faithfulness problems grow for long, complex or domain-specific data (Section 2.2, pp. 2–3). The workflow has three stages (taxonomy in Fig. 2, p. 3): generation, through prompt engineering (task specification, generation conditions, in-context demonstrations) and multi-step generation that decomposes a dataset or a sample into sub-tasks (Section 3.1, pp. 3–6); curation, through sample filtering and label enhancement (Section 3.2); and evaluation, either direct (faithfulness via human or model checks on samples, diversity via vocabulary statistics or sample similarity) or indirect (benchmark or open evaluation of models trained on the data) (Section 3.3, p. 8, Fig. 5). As a survey it reports no new experiments; future directions include complex task decomposition, knowledge enhancement, and human–model collaboration (Section 4, pp. 8–9). Its stated limitation is a focus on text data (p. 10).

### Relevance to AmendRAG

- Evaluation method: the thesis generates controlled amendment histories with an LLM. The survey's framing gives the vocabulary for describing that generator (task specification plus generation conditions, multi-step generation of base rule, then amendments, then questions) and for checking it (direct faithfulness checks on samples by humans or a model; diversity statistics).
- It does not address benchmarks whose ground truth must be exact and verifiable. In the thesis the generator's specification (the planned change events) is itself the answer key, so faithfulness can be checked deterministically. The survey offers no method for that, nor for temporal or legal data.

### Checks

Venue: the proposal's "Findings of ACL 2024 (verify)" is confirmed (ACL Anthology 2024.findings-acl.658, pp. 11065–11082). Authors: "Long, L., et al." expands to the seven authors above. The arXiv version (2406.15126) has only v1; the ACL Anthology version was downloaded as the version of record. No issues with the stated reason for inclusion.
