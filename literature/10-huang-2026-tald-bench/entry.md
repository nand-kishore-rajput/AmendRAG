## 10. TALD-Bench: When Do LLMs Apply the Wrong Law? Diagnosing LLM Failures in Temporal Legal Reasoning

| Field | Value |
|---|---|
| Authors | Yiqian Huang, Yang Zhou, Qianying Liu, Shaowen Peng, Yuntao Kong, Kotaro Funakoshi, Chuan Xiao, Manabu Okumura, Yang Cao, Shuyuan Zheng (Institute of Science Tokyo; Osaka University; NII LLMC; University of Tokyo; NAIST; ROIS-DS) |
| Year | 2026 |
| Venue | preprint (arXiv, v2, 15 Oct 2026; no venue in the arXiv record or PDF) |
| Theme | Benchmarks |
| Type | benchmark (preprint) |
| Landing page | <https://arxiv.org/abs/2608.14610>: checked 2026-12-13 with Playwright: HTTP 200, title and all ten authors match |
| Downloaded from | <https://arxiv.org/pdf/2608.14610v2> |
| File | `10-huang-2026-tald-bench/tald-bench.pdf` (19 pages) |
| Code / data | none found. Footnote 1 (p. 1): "Our code and data will be released upon acceptance." The source judgments are public on China Judgments Online (wenshu.court.gov.cn); the authors note official judicial texts are excluded from copyright under Art. 5 of the PRC Copyright Law (p. 9). |
| Cite as | Huang, Y., Zhou, Y., Liu, Q., Peng, S., Kong, Y., Funakoshi, K., Xiao, C., Okumura, M., Cao, Y., & Zheng, S. (2026). *When do LLMs apply the wrong law? Diagnosing LLM failures in temporal legal reasoning* (arXiv:2608.14610v2). arXiv. https://arxiv.org/abs/2608.14610 |

### Summary

The paper defines Temporal Applicable-Law Determination (TALD): given case facts, a legal question and candidate provisions, pick the applicable provisions and their statutory version. Under non-retroactivity, the version depends on when the legally relevant events occurred, subject to exceptions (Sec. 2, pp. 2–3). TALD-Bench contains 51,956 Chinese civil judgments (2022–2024) around the 2021 Civil Code. Labels are the provisions the court cited. The benchmark is split evenly into old-law cases (citing predecessor statutes such as the Contract Law and Property Law) and new-law cases (citing the Civil Code), 25,978 each (Sec. 3.2, p. 3). Experiments sample 100 cases per split over four seeds (p. 4). All nine models score above 0.70 on new-law cases (0.701–0.843) and below 0.25 on old-law cases (0.014–0.237). Old-to-new errors make up 69–94% of weighted errors (Fig. 2, p. 4). Models still score 0.88–1.00 on a statutory-version probe and above 0.80 on a temporal-effect-rule probe (Fig. 3, p. 5). Simple temporal-law hints raise old-law accuracy, e.g. Gemini-3.1-Pro from 0.146 to 0.501 (Table 1, p. 6).

### Relevance to AmendRAG

- Motivation: strong evidence of a newer-law bias when the case's event date, not the question date, selects the regime. This is exactly the thesis's transitional-applicability phenomenon and its anchor-date idea.
- What it leaves open: no retrieval or method (it diagnoses LLMs only), and a single codification switch rather than piece-wise amendments. Labels come from cited provisions, and the data are not yet released. It supports the thesis's argument for deterministic reconstruction rather than relying on LLM reasoning.

### Checks

- "Decides which law version governs a case by event date (old vs. new Civil Code)": mostly confirmed, with a wording fix. The choice is between the pre-2021 predecessor statutes (Contract Law, Property Law, etc.) and the Civil Code, not between an "old" and "new" Civil Code. The governing version depends on when the legally relevant events occurred, subject to retroactivity exceptions (pp. 1–3).
- "Accuracy >70% on new-law cases but <25% on old-law cases": confirmed (abstract; Finding 1 and Fig. 2a, p. 4). These are TALD scores on 100-case samples per split, averaged over four seeds.
- Citation: the full author list has ten authors. No venue. The arXiv page lists v1 as submitted 8 Jul 2026, which is unusual for a 2608.* identifier; reported as shown.
