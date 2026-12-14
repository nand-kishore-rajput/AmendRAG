## 08. FiscalQA Pro: Temporal Misgrounding in Legal RAG: A Versioned-Corpus Benchmark for French Tax Law

| Field | Value |
|---|---|
| Authors | Rose Cymbler, Daniel Guez, Laurent Fabre (Talia, Paris; Databricks) |
| Year | 2026 |
| Venue | ICML 2026 Workshop on AI for Law (AI4Law), Seoul (per the PDF footer and the arXiv comment) |
| Theme | Benchmarks: which version applies |
| Type | benchmark (workshop paper) |
| Landing page | <https://arxiv.org/abs/2608.09393>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match (v1, 10 Aug 2026) |
| Downloaded from | <https://arxiv.org/pdf/2608.09393v1> |
| File | `08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf` (13 pages) |
| Code / data | <https://github.com/rosecymbler/fiscal-fr-bench> (opened 2026-12-13): code MIT (`LICENSE`); data CC BY 4.0 (`LICENSE-DATA`), with Légifrance/Judilibre Etalab 2.0 attribution. It includes the 32,436 article-version corpus (Parquet), 69,208 jurisprudence links, R3 (221 questions), R2 (43) and R4 (209) tracks with nuggets, and all model responses. Not released: the end-to-end Cprod retriever (proprietary encoder, index and code; App. D, p. 12). Released under the name "Fiscal-FR-Bench v0" (p. 5, footnote 3). |
| Cite as | Cymbler, R., Guez, D., & Fabre, L. (2026). Temporal misgrounding in legal RAG: A versioned-corpus benchmark for French tax law. *ICML 2026 Workshop on AI for Law (AI4Law)*, Seoul. arXiv:2608.09393 |

### Summary

The paper names "temporal misgrounding": retrieving and citing the currently in-force article version when an earlier or future version applies (p. 1). It builds a corpus of 32,436 versions of French tax-code articles (CGI, annexes, LPF, 1938–2031) from the Légifrance API (Sec. 4.1, p. 4). The R3 track has 209 scored questions on 33 CGI articles, written by the authors from automatically detected value changes, reviewed by a tax professional, and filtered so that no model answered closed-book and the current text lacks the gold value (Sec. 5, pp. 4–6). Scoring is deterministic: regex and numeric "nuggets", with no LLM judge (Sec. 5.2, p. 5). Averaged over 11 models, strict accuracy is 3.0% LLM-only, 2.7% for static current-version RAG (0% date-applicable provenance), 99.1% with the oracle article plus the date-applicable version, and 98.3% for the end-to-end versioned retriever (Table 1, p. 8).

### Relevance to AmendRAG

- Candidate dataset and baseline evidence: an openly licensed (CC BY 4.0) versioned statute corpus with validity dates, and a deterministic scoring scheme close to the thesis's key-field match. It shows that a version-indexed corpus plus date filtering nearly solves *single-anchor value lookups*, so the thesis should target harder cases.
- What it leaves open: every question has one date anchor and one article, and only "current-law substitution" is exercised. The authors leave future-effective, "version prior to law X" and two-version comparison questions to v1 (Sec. 9, p. 9). Versions are consolidated texts from Légifrance, so there is no reconstruction from amendments, partial supersession, reversal, scope or transitional rules. The near-ceiling scores imply that the thesis needs phenomena that consolidated versions do not answer directly.

### Checks

- "With every article version stored as text, version-aware retrieval reaches 98.3% strict accuracy; static RAG reaches 2.7%": confirmed (Table 1, p. 8; abstract). Nuances: these are means over 11 models. Static RAG was given the gold article ID. Its low score is "largely a construction check", because questions were filtered so the current text lacks the gold value (pp. 5, 7). The 98.3% retriever is proprietary and not reproducible (p. 12), and its encoder's fine-tuning data overlap 28 scored questions at the article level (p. 12). The article number appears in 175 of 209 questions (p. 5).
- "209 scored questions": confirmed (221 released, 12 out of scope; pp. 4, 6).
- "An LLM judge can share the temporal bias it is supposed to detect": confirmed as the authors' argument (abstract; Sec. 5.2, p. 5); it is not measured empirically. They make this criticism of Prior et al. (entry 03) on p. 3.
- Name "FiscalQA Pro": confirmed. The GitHub release is also called "Fiscal-FR-Bench v0".
