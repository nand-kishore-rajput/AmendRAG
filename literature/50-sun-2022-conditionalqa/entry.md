## 50. ConditionalQA: A Complex Reading Comprehension Dataset with Conditional Answers

| Field | Value |
|---|---|
| Authors | Haitian Sun, William W. Cohen (ACL Anthology: William Cohen), Ruslan Salakhutdinov |
| Year | 2022 |
| Venue | Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (ACL 2022), Volume 1: Long Papers, pp. 3627–3637, Dublin |
| Theme | Conditional answers and abstention |
| Type | peer-reviewed paper (benchmark) |
| Landing page | <https://aclanthology.org/2022.acl-long.253/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2110.06884> (HTTP 200, only v1, 13 Oct 2021, no venue comment) |
| Downloaded from | <https://aclanthology.org/2022.acl-long.253.pdf> |
| File | `50-sun-2022-conditionalqa/conditionalqa.pdf` (11 pages) |
| Code / data | <https://haitian-sun.github.io/conditionalqa/> (opened, HTTP 200, "ConditionalQA Homepage") |
| Cite as | Sun, H., Cohen, W. W., & Salakhutdinov, R. (2022). ConditionalQA: A complex reading comprehension dataset with conditional answers. In *Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 3627–3637). Association for Computational Linguistics. https://doi.org/10.18653/v1/2022.acl-long.253 |

### Summary

ConditionalQA is a reading-comprehension dataset over 652 UK public-policy pages from gov.uk (the ShARC corpus), where many answers hold only under conditions the user has not stated (p. 2, p. 5). Each example has a long document, a user scenario and a question; the model must return all answers that fit the scenario, each with the list of conditions it depends on (p. 3–4). Answer format: an answer is "yes"/"no", an extracted text span, or "not answerable"; each answer carries a list of conditions, and a condition is a whole HTML element of the document (for example a `<p>` or `<li>`) that must hold but is not covered by the scenario; deterministic answers have an empty list (§3.3, p. 4; examples in Table 1, p. 6). Conditions are scored as element-level F1 and multiplied into answer EM ("EM w/ conditions") (§3.4, p. 4). There are 3,427 questions (2,338/285/804 train/dev/test, p. 6); 803 have conditional answers and 122 yes/no questions have both "yes" and "no" under different conditions (Table 5 and Appendix A, p. 11). The best baseline reaches 64.9% on yes/no (majority baseline 62.2%) and 25.2 EM on extractive answers; with conditions the best scores are 49.1 and 22.5, and conditional-answer EM with conditions is at most 4.7 against 48.3 for humans (Table 2, p. 7).

### Relevance to AmendRAG

- Closest analogue for the thesis's conditional answers ("if built before 2017 … else …"): its "answer + list of conditions" output and the "EM with conditions" metric can be reused or adapted for the date-less questions in the benchmark, and its "not answerable" label is a precedent for abstention.
- Its conditions are eligibility facts within one static document version (relationship to the deceased, country of residence). It has no time dimension: no amendments, effective dates or transitional rules. The thesis's conditions are mainly anchor-date ranges that come from amendment history, and they are derived by deterministic reconstruction instead of being selected as HTML elements.

### Checks

Citation confirmed: authors, year and venue (ACL 2022, long papers) match. The "why" claim ("conditional answers over UK policy documents") is confirmed: the corpus is UK government public-policy web pages (gov.uk), not statutes. The question count of 3,427 is my sum of the three splits on p. 6; Table 5 counts answer types and is not a question total.
