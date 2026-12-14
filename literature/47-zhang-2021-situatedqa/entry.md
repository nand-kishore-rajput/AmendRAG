## 47. SituatedQA: Incorporating Extra-Linguistic Contexts into QA

| Field | Value |
|---|---|
| Authors | Michael J.Q. Zhang, Eunsol Choi (ACL Anthology metadata: "Michael Zhang", Eunsol Choi) |
| Year | 2021 |
| Venue | Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing (EMNLP 2021), pp. 7371–7387 |
| Theme | Temporal QA and temporal reasoning |
| Type | peer-reviewed paper (benchmark) |
| Landing page | <https://aclanthology.org/2021.emnlp-main.586/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2109.06157> (HTTP 200, only v1, 13 Sep 2021; comment "Accepted at EMNLP 2021") |
| Downloaded from | <https://aclanthology.org/2021.emnlp-main.586.pdf> |
| File | `47-zhang-2021-situatedqa/situatedqa.pdf` (17 pages) |
| Code / data | <https://situatedqa.github.io/> (opened, HTTP 200, project page with data, code and datasheet) |
| Cite as | Zhang, M. J. Q., & Choi, E. (2021). SituatedQA: Incorporating extra-linguistic contexts into QA. In *Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing* (pp. 7371–7387). Association for Computational Linguistics. https://doi.org/10.18653/v1/2021.emnlp-main.586 |

### Summary

The paper argues that many open-retrieval questions have answers that depend on when (TEMP) or where (GEO) they are asked. It defines two tasks: situated QA, where the model gets a question plus a context value (a date or a location) and must give the answer for that context, and context-dependent question identification (p. 2–3). Annotators labelled 9K questions for temporal dependence and 2K for geographic dependence; about 16.5% of NQ-Open questions have context-dependent answers (abstract, p. 1), and identification agreement is Fleiss' κ 0.62 (TEMP) and 0.56 (GEO) (Table 2, p. 5). On situated QA, the best retrieval-based model reaches 23.0 EM on TEMP and 26.5 EM on GEO, against estimated human 57.0 and 34.0 (Table 5, p. 7). With an updated Feb 2021 Wikipedia corpus, a retrieval model scores 26.6 EM on stable answers but only 11.5 on answers that changed after 2018, the "roughly 15 point drop" (Table 9, p. 8).

### Relevance to AmendRAG

- Positioning: it is a standard citation for "the correct answer depends on a context value", which matches the thesis's reference-date (and case anchor date) conditioning. Table 9 also supports the claim that swapping in a newer corpus does not by itself make retrieval systems answer with the current state.
- It always supplies the context value as input and returns one answer. It does not produce conditional answers ("if before X … else …") when the date is missing, and it does not model partial amendments or transitional rules. Those gaps are what the thesis targets.

### Checks

Citation confirmed: authors, year and venue (EMNLP 2021 main) match. The "why" claim ("answers depend on temporal or geographic context, which relates to giving date-conditional answers") is confirmed for the first half. The relation to date-conditional answers is indirect: the dataset gives the date and expects a single answer. It does not generate answers that branch on an unknown date. The Anthology lists the first author as "Michael Zhang"; the PDF uses "Michael J.Q. Zhang".
