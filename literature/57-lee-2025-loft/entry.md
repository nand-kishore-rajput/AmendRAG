## 57. LOFT: Scalable and More Realistic Long-Context Evaluation (arXiv title: Can Long-Context Language Models Subsume Retrieval, RAG, SQL, and More?)

| Field | Value |
|---|---|
| Authors | Jinhyuk Lee, Anthony Chen, Zhuyun Dai, Dheeru Dua, Devendra Singh Sachan, Michael Boratko, Yi Luan, Sébastien M. R. Arnold (Anthology: Séb Arnold), Vincent Perot, Siddharth Dalmia, Hexiang Hu, Xudong Lin, Panupong Pasupat, Aida Amini, Jeremy R. Cole, Sebastian Riedel, Iftekhar Naim, Ming-Wei Chang, Kelvin Guu |
| Year | 2025 |
| Venue | Findings of the Association for Computational Linguistics: NAACL 2025, pp. 6713–6738 (published under the new title "LOFT: Scalable and More Realistic Long-Context Evaluation") |
| Theme | Long-context LLMs vs. RAG |
| Type | peer-reviewed paper (benchmark) |
| Landing page | <https://aclanthology.org/2025.findings-naacl.374/>: checked 2026-12-13 with Playwright: HTTP 200; same 19 authors and same abstract as the arXiv preprint, but a different title. Also checked <https://arxiv.org/abs/2406.13121> (HTTP 200, only v1, 19 Jun 2024; comment "29 pages. Dataset available at …"; no venue). An OpenReview version titled "Can Long-Context Language Models Subsume Retrieval, SQL, and More?" exists (<https://openreview.net/forum?id=FjeJB0OUhN>) but could not be opened: browser-verification page, and HTTP 403 on the PDF |
| Downloaded from | <https://aclanthology.org/2025.findings-naacl.374.pdf> |
| File | `57-lee-2025-loft/loft.pdf` (26 pages) |
| Code / data | <https://github.com/google-deepmind/loft> (opened, HTTP 200, "LOFT: A 1 Million+ Token Long-Context Benchmark"; its README still cites the arXiv preprint) |
| Cite as | Lee, J., Chen, A., Dai, Z., Dua, D., Sachan, D. S., Boratko, M., Luan, Y., Arnold, S. M. R., Perot, V., Dalmia, S., Hu, H., Lin, X., Pasupat, P., Amini, A., Cole, J. R., Riedel, S., Naim, I., Chang, M.-W., & Guu, K. (2025). LOFT: Scalable and more realistic long-context evaluation. In *Findings of the Association for Computational Linguistics: NAACL 2025* (pp. 6713–6738). Association for Computational Linguistics. https://doi.org/10.18653/v1/2025.findings-naacl.374 |

### Summary

LOFT is a benchmark of 6 task types and 35 datasets in text, image, video and audio. It tests whether a long-context LM can do retrieval, RAG, SQL-like reasoning and many-shot in-context learning with the whole corpus in its prompt, at 32k, 128k or 1M tokens (p. 1–4, Table 1). The authors' "Corpus-in-Context" (CiC) prompting puts the corpus with document IDs, instructions and few-shot examples into one prompt (§3, p. 4–5). At 128k tokens, Gemini 1.5 Pro averages 0.77 Recall@1 on text retrieval vs. 0.76 for the specialised Gecko retriever, and 0.53 on RAG vs. 0.52 for a retrieve-then-read pipeline (Table 2, p. 7). It is much weaker on SQL-like tasks: 0.38 average accuracy vs. 0.65 for a specialised pipeline (Table 2). Performance drops when the corpus grows to 1M tokens (Figure 4) and when the gold document sits later in the corpus (positional analysis, p. 5). The limitations section notes the cost: the 128k test sets need about 448M input tokens, which cost $1,568 with Gemini 1.5 Pro at the time of writing (p. 10).

### Relevance to AmendRAG

- Baseline: it supports the "put everything in context" option behind the ordered-evidence long-context baseline. It shows such a baseline can match RAG at 128k on general QA, so it is a fair comparison, not a straw man. Its cost figures support the thesis's cost measure.
- Its weak point, compositional SQL-like reasoning over structured data, is close to what amendment reconstruction needs: applying ordered change operations and filtering by dates. This supports the thesis's choice to do that step deterministically. LOFT has no versioned or time-scoped corpora.

### Checks

Proposal cites "Lee, J., et al. (2024). Can long-context language models subsume retrieval, RAG, SQL, and more? (LOFT). arXiv:2406.13121" and asks to check the venue. Venue found: published as Findings of NAACL 2025 under a new title, "LOFT: Scalable and More Realistic Long-Context Evaluation". The title, year (2025) and venue in the citation should be updated. The folder slug keeps "2024" as assigned. I did not compare the arXiv v1 with the NAACL version; all numbers above come from the NAACL PDF. I could not confirm whether the OpenReview version was a NeurIPS 2024 submission, because OpenReview blocked automated access.
