## 76. Inter-coder agreement: Survey Article: Inter-Coder Agreement for Computational Linguistics

| Field | Value |
|---|---|
| Authors | Ron Artstein, Massimo Poesio |
| Year | 2008 |
| Venue | Computational Linguistics 34(4), pp. 555–596 (MIT Press) |
| Theme | Significance, power and annotator agreement |
| Type | survey (peer-reviewed journal article) |
| Landing page | <https://aclanthology.org/J08-4004/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Anthology title carries the prefix "Survey Article:". DOI 10.1162/coli.07-034-R2. |
| Downloaded from | <https://aclanthology.org/J08-4004.pdf> |
| File | `76-artstein-2008-inter-coder-agreement/inter-coder-agreement.pdf` (42 pages) |
| Code / data | none found |
| Cite as | Artstein, R., & Poesio, M. (2008). Inter-coder agreement for computational linguistics. *Computational Linguistics, 34*(4), 555–596. https://doi.org/10.1162/coli.07-034-R2 |

### Summary

The article surveys chance-corrected agreement coefficients for corpus annotation: S, Scott's pi, Cohen's kappa, their multi-coder versions (including Siegel and Castellan's K, which is really Fleiss's multi-pi), and weighted coefficients, especially Krippendorff's alpha and weighted kappa (Section 2). A worked example on 100 items shows how the coefficients differ (Section 2.7: observed agreement 0.88, pi ≈ 0.80, kappa ≈ 0.80, alpha ≈ 0.82). It discusses annotator bias and prevalence (Section 3), and Krippendorff's conditions for usable reliability data: an exhaustive written scheme fixed in advance, clearly chosen coders, and independent coding by three or more coders (PDF p. 20–21 / journal p. 574–575). Testing agreement against chance is "not enough"; confidence intervals are the relevant measure, and for alpha they must be bootstrapped because its distribution is unknown (PDF p. 21–22 / journal p. 575–576). The authors recommend alpha when categories are not equally distinct, and suggest 0.8 as a threshold if one is needed, while warning against a single cutoff for all purposes (Section 5, PDF p. 36–37 / journal p. 590–591).

### Relevance to AmendRAG

- The standard CL reference for the thesis's inter-annotator agreement on the human review of answers and on the gold change-event annotations.
- Gives the reporting checklist the thesis should follow: number of coders, whether they coded independently with a fixed manual, the coefficient, its bootstrap confidence interval, and a confusion matrix.
- Its distinction between agreement and validity, and its call for an independent task evaluation, supports pairing agreement scores with the deterministic key-field checks.

### Checks

- Citation (Computational Linguistics 34(4), 555–596, URL J08-4004): confirmed.
- Authors and year: confirmed. Received 26 Aug 2005, accepted 28 Jan 2008 (PDF p. 1).
- The official title includes the prefix "Survey Article:"; most citations drop it, which is acceptable.
- The PDF text layer has missing spaces between words; the content is complete.
