## 48. Time-aware LMs: Time-Aware Language Models as Temporal Knowledge Bases

| Field | Value |
|---|---|
| Authors | Bhuwan Dhingra, Jeremy R. Cole, Julian Martin Eisenschlos, Daniel Gillick, Jacob Eisenstein, William W. Cohen (ACL Anthology lists "Dan Gillick" and "William Cohen") |
| Year | 2022 |
| Venue | Transactions of the Association for Computational Linguistics, vol. 10, pp. 257–273 (published 3/2022) |
| Theme | Temporal QA and temporal reasoning |
| Type | peer-reviewed paper (journal) |
| Landing page | <https://aclanthology.org/2022.tacl-1.15/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2106.15110> (HTTP 200, latest v2, 23 Apr 2022; comment "Version accepted to TACL"; journal-ref TACL 10, 257–273) |
| Downloaded from | <https://aclanthology.org/2022.tacl-1.15.pdf> |
| File | `48-dhingra-2022-time-aware-lms/time-aware-lms.pdf` (17 pages) |
| Code / data | TempLAMA: <https://github.com/google-research/language/tree/master/language/templama> (opened, HTTP 200) |
| Cite as | Dhingra, B., Cole, J. R., Eisenschlos, J. M., Gillick, D., Eisenstein, J., & Cohen, W. W. (2022). Time-aware language models as temporal knowledge bases. *Transactions of the Association for Computational Linguistics, 10*, 257–273. https://doi.org/10.1162/tacl_a_00459 |

### Summary

Language models are trained on a snapshot of text, but many facts are valid only for a time span. The authors name three problems: averaging over conflicting facts, forgetting facts from under-represented periods, and poor calibration for future periods (p. 1). They build TempLAMA, 50,310 cloze queries from Wikidata across 11 years, where each query is paired with a year and the answer changes over time (p. 4). Their fix is to prefix each training example with its year ("year: 2018") during T5 training (p. 2). On TempLAMA this Temporal model reaches 28.2 F1 overall, against 26.6 for the same model trained without time and 27.3 for a 6.6B-parameter ensemble of yearly models (Table 2, p. 5). The paper also shows that time-aware models can be "refreshed" with new data without retraining from scratch (abstract, p. 1).

### Relevance to AmendRAG

- Motivation and positioning: it documents that parametric knowledge blurs time-scoped facts ("averaging") and goes stale, which supports storing sources unchanged and reconstructing the state for a reference date outside the model.
- It works in the closed-book setting and conditions on a single timestamp. The authors say they did not test "before" or "during" expressions (p. 9), and it has no notion of partial change, reversal or a case anchor date that differs from the question date.

### Checks

Citation confirmed: TACL vol. 10 (2022), pp. 257–273, DOI 10.1162/tacl_a_00459. The proposal's "et al." hides five co-authors; the full list is above. arXiv v1 dates from June 2021, but 2022 is the correct year for the journal version.
