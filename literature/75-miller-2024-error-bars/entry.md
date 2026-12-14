## 75. Error bars for evals: Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations

| Field | Value |
|---|---|
| Authors | Evan Miller (Anthropic) |
| Year | 2024 |
| Venue | preprint (arXiv), arXiv:2411.00640 [stat.AP], v1 (1 Nov 2024; PDF dated 4 Nov 2024); no peer-reviewed venue found |
| Theme | Significance, power and annotator agreement |
| Type | preprint |
| Landing page | <https://arxiv.org/abs/2411.00640>: checked 2026-12-13 with Playwright: HTTP 200, title and author match. Only v1 exists; arXiv comment "14 pages". |
| Downloaded from | <https://arxiv.org/pdf/2411.00640v1> |
| File | `75-miller-2024-error-bars/error-bars.pdf` (14 pages) |
| Code / data | none found in the paper |
| Cite as | Miller, E. (2024). *Adding error bars to evals: A statistical approach to language model evaluations* (arXiv:2411.00640). arXiv. https://doi.org/10.48550/arXiv.2411.00640 |

### Summary

The paper treats eval questions as a random sample from an unseen super-population and gives formulas for standard errors, model comparison and sample size (p. 2–3). It makes five recommendations: CLT-based standard errors, clustered standard errors when questions come in related groups, variance reduction by resampling answers or using next-token probabilities, paired analysis of per-question differences when comparing two models, and power analysis (p. 2). For clustered evals such as DROP, RACE or MGSM, it gives a cluster-adjusted standard error (Eq. 4, p. 4) and shows on real Anthropic-model data that it is 3.05× the naive SE on DROP, 1.88× on MGSM and 1.10× on RACE-H (Table 4, p. 4). Paired differences reduce variance whenever two models agree on which questions are hard; a paired-and-clustered SE is given in Eq. 8 (p. 8). The sample-size formula (Eq. 9, p. 9) implies about 969 independent questions to detect a 3-point difference with 80% power in a worked example. In another example with n = 198, resampling each answer 10 times lowers the minimum detectable effect from 13.2% to 7.5% (p. 10). The paper regards bootstrapping as unnecessary unless the sampling scheme or estimator is complicated (p. 3).

### Relevance to AmendRAG

- Directly matches the thesis design: questions are clustered by document family, so standard errors and paired differences should be clustered at the family level (Eqs. 4 and 8). This is an analytic alternative, or a cross-check, to a family-level bootstrap.
- The worked example at n = 198 is close to the thesis's ~200-question cap. It shows that only large differences (around 7–13 points under the example's assumptions) are detectable, which the thesis should state upfront.
- Recommends reporting n, the number of clusters, SEs in parentheses, paired differences and score correlations (Tables 2, 3 and 5), a template for the thesis's results tables.

### Checks

- Citation (Miller 2024, arXiv:2411.00640): confirmed. Only one version (v1). No journal or conference version was found (arXiv lists only "14 pages"; searches showed no proceedings entry), so cite as an arXiv preprint.
- "Clustered standard errors": confirmed (Section 2.2, Eq. 4; paired version Eq. 8; cluster-adjusted sample-size formulas in Appendix C).
- Note: Miller argues that the CLT makes bootstrapping unnecessary in most cases (p. 3), which is relevant to the proposal's bootstrap plan; clustered SEs need a reasonable number of clusters, which the paper does not quantify.
