## 74. Statistical power: With Little Power Comes Great Responsibility

| Field | Value |
|---|---|
| Authors | Dallas Card, Peter Henderson, Urvashi Khandelwal, Robin Jia, Kyle Mahowald, Dan Jurafsky |
| Year | 2020 |
| Venue | Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP 2020), pp. 9263–9274 (online) |
| Theme | Significance, power and annotator agreement |
| Type | peer-reviewed paper |
| Landing page | <https://aclanthology.org/2020.emnlp-main.745/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. DOI 10.18653/v1/2020.emnlp-main.745. |
| Downloaded from | <https://aclanthology.org/2020.emnlp-main.745.pdf> |
| File | `74-card-2020-statistical-power/statistical-power.pdf` (12 pages) |
| Code / data | <https://github.com/dallascard/NLP-power-analysis> (power-analysis notebooks; opened, HTTP 200) |
| Cite as | Card, D., Henderson, P., Khandelwal, U., Jia, R., Mahowald, K., & Jurafsky, D. (2020). With little power comes great responsibility. In *Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP)* (pp. 9263–9274). Association for Computational Linguistics. https://doi.org/10.18653/v1/2020.emnlp-main.745 |

### Summary

The paper argues that many NLP experiments are underpowered: they are unlikely to detect real but small improvements, and the significant results they do find tend to exaggerate or even reverse the true effect (Type-M and Type-S errors, p. 2). It gives a simulation-based recipe for power analysis (Figure 2, p. 3) and applies it to three settings. For paired accuracy comparisons with McNemar's test, power depends on test-set size, the expected accuracy difference and the models' agreement rate (Figure 3). On GLUE, the minimum detectable effect at 80% power is +5.26 points for WNLI (147 test items) against an average reported gain of +1.72 (Table 2, p. 5). For MT, a typical 2,000-sentence test set has about 75% power to detect a 1 BLEU difference (abstract, p. 1). For human Likert evaluations at EMNLP 2019, 69% of studies used 100 or fewer items and only 18% more than 200 (p. 7). The common design of 3 raters × 100 items is underpowered unless the effect is about 0.2 or more on a 0–1 scale (p. 9). The authors recommend power analysis before evaluation and mixed-effects models for human ratings (p. 9).

### Relevance to AmendRAG

- The thesis caps its benchmark at about 200 questions. This paper gives the method (simulate or compute the minimum detectable effect before running) to show which accuracy gaps between the method and each baseline such a benchmark can detect.
- The McNemar-based power analysis fits the thesis's binary per-question correctness; the paper's point that high model agreement raises power favours paired designs.
- Its human-evaluation results warn that the second review (human correctness review) on a small subset will have low power. Use it for validation and agreement, not for fine-grained system comparison.

### Checks

- Venue EMNLP 2020 and URL: confirmed (main conference, pp. 9263–9274).
- Authors: confirmed, 6 authors.
- "Statistical power with fewer than 200 test questions": partly confirmed. The paper has no analysis specific to under-200-question QA benchmarks. The closest evidence is WNLI (147 items, MDE +5.26 points, Table 2), the human-evaluation survey (69% of studies used ≤100 items), and the general simulation method, which the thesis can apply to its own n.
