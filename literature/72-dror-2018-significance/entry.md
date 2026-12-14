## 72. Hitchhiker's guide: The Hitchhiker's Guide to Testing Statistical Significance in Natural Language Processing

| Field | Value |
|---|---|
| Authors | Rotem Dror, Gili Baumer, Segev Shlomov, Roi Reichart |
| Year | 2018 |
| Venue | Proceedings of the 56th Annual Meeting of the Association for Computational Linguistics (ACL 2018), Volume 1: Long Papers, pp. 1383–1392 |
| Theme | Significance, power and annotator agreement |
| Type | peer-reviewed paper (position/survey paper) |
| Landing page | <https://aclanthology.org/P18-1128/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. DOI 10.18653/v1/P18-1128. |
| Downloaded from | <https://aclanthology.org/P18-1128.pdf> |
| File | `72-dror-2018-significance/significance.pdf` (10 pages) |
| Code / data | <https://github.com/rtmdrr/testSignificanceNLP> (implementations of the tests; opened, HTTP 200) |
| Cite as | Dror, R., Baumer, G., Shlomov, S., & Reichart, R. (2018). The hitchhiker's guide to testing statistical significance in natural language processing. In *Proceedings of the 56th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 1383–1392). Association for Computational Linguistics. https://doi.org/10.18653/v1/P18-1128 |

### Summary

The paper explains how to choose a significance test when comparing two NLP systems on the same test set. It surveys parametric tests (paired t-test), sampling-free non-parametric tests (sign test, McNemar, Wilcoxon signed-rank) and sampling-based tests (permutation/approximate randomisation, paired bootstrap) (p. 4–6). Its decision tree says: use a parametric test if the test statistic's distribution is known; otherwise use bootstrap or randomisation for small data and sampling-free tests for very large data (Figure 1, p. 6). It also warns that bootstrap "is less effective for small test sets" (p. 6), and footnote 3 counts a bootstrap on a small test set as an inappropriate choice (p. 7). A survey of 2017 papers finds that only 63 of 180 experimental ACL long papers reported significance, 21 of those did not name the test, and 6 of the 42 that did used a wrong test; in TACL 15 of 33 reported none (Table 2, p. 7). Open issues are dependent (non-i.i.d.) test examples, for example sentences from the same article, and cross-validation (p. 8).

### Relevance to AmendRAG

- Guides the thesis's choice of paired test. For binary per-question correctness, McNemar's test is the standard paired test; for small benchmarks (under 200 questions), approximate randomisation is preferred over a plain bootstrap.
- Explicitly names dependence between test items from the same document as an unsolved problem (p. 8). The thesis's questions are clustered by document family, so a family-level (cluster) resampling or clustered standard errors (see entry 75) is needed.
- The survey numbers give the motivation for reporting tests explicitly, including the test's name.

### Checks

- Venue ACL 2018 and URL: confirmed (Long Papers, pp. 1383–1392).
- Authors and year: confirmed.
- Caution for the thesis: Dror et al. treat bootstrap on small test sets as weak (p. 6) and as a misuse (footnote 3, p. 7). The proposal's "family-level bootstrap" with fewer than 200 questions should be justified or complemented by a permutation/randomisation test.
