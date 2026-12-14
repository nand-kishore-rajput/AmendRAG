## 54. Knowledge conflicts survey: Knowledge Conflicts for LLMs: A Survey

| Field | Value |
|---|---|
| Authors | Rongwu Xu, Zehan Qi, Zhijiang Guo, Cunxiang Wang, Hongru Wang, Yue Zhang, Wei Xu |
| Year | 2024 |
| Venue | Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing (EMNLP 2024), pp. 8541–8565, Miami |
| Theme | Knowledge conflicts and outdated context |
| Type | survey (peer-reviewed conference paper) |
| Landing page | <https://aclanthology.org/2024.emnlp-main.486/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2403.08319> (HTTP 200, latest v2, 22 Jun 2024; same seven authors; no venue in the arXiv comment) |
| Downloaded from | <https://aclanthology.org/2024.emnlp-main.486.pdf> |
| File | `54-xu-2024-knowledge-conflicts-survey/knowledge-conflicts-survey.pdf` (25 pages) |
| Code / data | Paper list: <https://github.com/pillowsofwind/Knowledge-Conflicts-Survey> (opened, HTTP 200, "[EMNLP 2024] The official GitHub repo …") |
| Cite as | Xu, R., Qi, Z., Guo, Z., Wang, C., Wang, H., Zhang, Y., & Xu, W. (2024). Knowledge conflicts for LLMs: A survey. In *Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing* (pp. 8541–8565). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.emnlp-main.486 |

### Summary

The survey sorts knowledge conflicts into three types: context-memory (retrieved or given text contradicts the model's parametric knowledge), inter-context (retrieved texts contradict each other) and intra-memory (the model gives inconsistent answers to paraphrased questions) (Figure 1, p. 1). For each type it reviews causes, model behaviour and solutions (Figure 2, p. 2). It names temporal misalignment as a cause of context-memory conflict, where the newer context is treated as correct (§2.1, p. 2–3). It names outdated information as a cause of inter-context conflict: "retrieved documents may contain updated and outdated information … simultaneously" (§3.1, p. 5). Its future directions call for conflicts "in the wild" rather than artificial misinformation, for finer-grained solutions that recognise "outdated facts, or partially correct data", and for evaluation on downstream tasks such as legal document analysis (§5, p. 7–8). Appendix tables list datasets (Table 1, p. 21) and compare reported results (Tables 2–3). It is a survey and reports no new experiments.

### Relevance to AmendRAG

- Positioning: the thesis's core problem is an inter-context conflict caused by outdated information (base rule vs. amendments in one collection), together with context-memory conflict when the model has learned an old rule. The survey gives the vocabulary and the reference list for this framing.
- The survey treats conflicts as something to detect and resolve toward one correct answer. It does not cover the legal case where several versions are valid at once and the right one depends on a case anchor date (transitional applicability), nor partial supersession or reversal. Its §5 call for "partially correct data" and legal evaluation is an opening the thesis can cite.

### Checks

Proposal cites "Xu, R., et al. (2024) … EMNLP 2024 (verify; find the ACL Anthology page)". Confirmed: EMNLP 2024 main conference, pp. 8541–8565, ACL Anthology <https://aclanthology.org/2024.emnlp-main.486/>, DOI 10.18653/v1/2024.emnlp-main.486. I did not check whether arXiv v1 had a different author list; v2 matches the Anthology.
