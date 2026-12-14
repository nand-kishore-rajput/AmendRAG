## 43. DPR: Dense Passage Retrieval for Open-Domain Question Answering

| Field | Value |
|---|---|
| Authors | Vladimir Karpukhin, Barlas Oguz, Sewon Min, Patrick Lewis, Ledell Wu, Sergey Edunov, Danqi Chen, Wen-tau Yih |
| Year | 2020 |
| Venue | Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP), pp. 6769–6781 |
| Theme | Sparse, dense and hybrid retrieval |
| Type | peer-reviewed paper |
| Landing page | <https://aclanthology.org/2020.emnlp-main.550/>: checked 2026-12-13 with Playwright: HTTP 200, title and all 8 authors match; EMNLP 2020, pages 6769–6781, DOI 10.18653/v1/2020.emnlp-main.550 |
| Downloaded from | <https://aclanthology.org/2020.emnlp-main.550.pdf> |
| File | `43-karpukhin-2020-dpr/dpr.pdf` (13 pages, ACL Anthology version) |
| Code / data | <https://github.com/facebookresearch/DPR> (named in the paper, footnote 1; HTTP 200 on 2026-12-13; archived by the owner on 31 Oct 2023, read-only) |
| Cite as | Karpukhin, V., Oguz, B., Min, S., Lewis, P., Wu, L., Edunov, S., Chen, D., & Yih, W. (2020). Dense passage retrieval for open-domain question answering. In *Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP)* (pp. 6769–6781). Association for Computational Linguistics. https://doi.org/10.18653/v1/2020.emnlp-main.550 |

### Summary

The paper asks whether open-domain QA can drop sparse retrieval (TF-IDF, BM25) for dense retrieval alone (p. 6769). DPR trains two BERT encoders, one for questions and one for passages, so that relevant pairs have a high dot product; training uses in-batch negatives plus one BM25 hard negative per question, over 21,015,324 Wikipedia passages (pp. 6771–6773). Top-20 retrieval accuracy on Natural Questions rises from 59.1 (BM25) to 78.4 (DPR, single-dataset) and 79.4 (multi-dataset); DPR beats BM25 on every dataset except SQuAD (63.2 vs. 68.8 top-20) (Table 2, p. 6773). A hybrid that reranks the union of the BM25 and DPR top-2000 lists by BM25(q,p) + 1.1·sim(q,p) helps on some datasets (TREC top-20 85.2 vs. 79.8 single) and not others (NQ 76.6 vs. 78.4) (p. 6773, Table 2). With a reader, end-to-end exact match on NQ is 41.5 (Table 4, p. 6776).

### Relevance to AmendRAG

- Baseline component: DPR defines the dual-encoder dense retriever behind the dense RAG baseline and RAG (entry 39). Its BM25+DPR linear score fusion is an alternative to RRF (entry 44) for the hybrid baseline, and the paper shows hybrid gains are dataset-dependent.
- What it leaves open: DPR's accuracy measure is "the passage contains the answer string" (Table 2 caption). With amended rules, several versions contain a plausible answer string, so this measure cannot tell the valid version from a superseded one. The thesis needs a stricter, version-aware retrieval measure.

### Checks

Citation confirmed: EMNLP 2020, ACL Anthology 2020.emnlp-main.550, pages 6769–6781, eight authors. The proposal gives only "Karpukhin, V., et al. (2020)"; add the page range and DOI. No other issues.
