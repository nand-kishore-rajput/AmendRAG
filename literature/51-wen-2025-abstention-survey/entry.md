## 51. Abstention survey: Know Your Limits: A Survey of Abstention in Large Language Models

| Field | Value |
|---|---|
| Authors | Bingbing Wen, Jihan Yao, Shangbin Feng, Chenjun Xu, Yulia Tsvetkov, Bill Howe, Lucy Lu Wang |
| Year | 2025 |
| Venue | Transactions of the Association for Computational Linguistics, vol. 13, pp. 529–556 (published 6/2025) |
| Theme | Conditional answers and abstention |
| Type | survey (peer-reviewed journal) |
| Landing page | <https://aclanthology.org/2025.tacl-1.26/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2407.18418> (HTTP 200, latest v3, 12 Feb 2025; comment "TACL 2024") |
| Downloaded from | <https://aclanthology.org/2025.tacl-1.26.pdf> |
| File | `51-wen-2025-abstention-survey/abstention-survey.pdf` (28 pages) |
| Code / data | Paper list: <https://github.com/chenjux/abstention> (opened, HTTP 200) |
| Cite as | Wen, B., Yao, J., Feng, S., Xu, C., Tsvetkov, Y., Howe, B., & Wang, L. L. (2025). Know your limits: A survey of abstention in large language models. *Transactions of the Association for Computational Linguistics, 13*, 529–556. https://doi.org/10.1162/tacl_a_00754 |

### Summary

The survey defines abstention as an LLM's refusal to answer a query. It treats abstention as a spectrum that includes expressing uncertainty and "partial abstention" (answering and abstaining in one response) (p. 2). It proposes a framework with three perspectives: the query (ambiguous or incomplete, unanswerable, insufficient context, knowledge conflicts), the model's confidence, and human values (Figure 1 and §2.1, p. 2–3). It groups methods by lifecycle stage: pretraining, alignment and inference (§3). It reviews benchmarks (§4.1, Table 3) and metrics built on an abstention confusion matrix (Table 1, p. 10): abstention accuracy, precision, recall and F1, coverage, reliable accuracy (R-Acc), effective reliability, and risk-coverage curves (p. 10–11). It also discusses over-abstention, abstention as a trigger for follow-up questions or retrieval, and personalised abstention (§5, p. 12–13). It is a survey and reports no new experiments.

### Relevance to AmendRAG

- Evaluation method: the confusion matrix and metrics (abstention precision and recall, coverage, R-Acc) give a ready, citable definition for the thesis's abstention measure. The query-side reasons (incomplete query, insufficient context, knowledge conflict) match the thesis's abstain triggers: missing anchor date, missing amendment, or unresolved conflicting change events.
- The survey treats abstention as binary or partial refusal. It does not cover conditional answering, where the system answers for every possible value of a missing fact ("if built before 2017 … else …") instead of abstaining. The thesis can position conditional answers as an alternative to the follow-up questions described on p. 13.

### Checks

Proposal cites "Wen, B., et al. (2025) … TACL (verify)". Confirmed: TACL vol. 13 (2025), pp. 529–556, DOI 10.1162/tacl_a_00754. The arXiv comment says "TACL 2024", but the published version is 2025, so cite 2025. The PDF footer reads "Submission batch: 8/2024; Revision batch: 12/2025; Published 6/2025". The revision date after the publication date looks like a typo in the PDF. Page numbers above are PDF pages (the journal pagination starts at 529).
