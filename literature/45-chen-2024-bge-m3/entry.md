## 45. BGE-M3: M3-Embedding: Multi-Linguality, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation

| Field | Value |
|---|---|
| Authors | Jianlv Chen, Shitao Xiao, Peitian Zhang, Kun Luo, Defu Lian, Zheng Liu (the ACL Anthology spells the first author "Jianlyu Chen"; arXiv and both PDFs say "Jianlv") |
| Year | 2024 (Findings of ACL 2024); the arXiv v5 file is dated 12 Dec 2025 |
| Venue | Findings of the Association for Computational Linguistics: ACL 2024, pp. 2318–2335 (Bangkok, August 2024) |
| Theme | Sparse, dense and hybrid retrieval |
| Type | peer-reviewed paper |
| Landing page | <https://arxiv.org/abs/2402.03216>: checked 2026-12-13 with Playwright: HTTP 200, title and all 6 authors match; latest version v5 (12 Dec 2025); no journal reference or comment on arXiv. Venue confirmed on <https://aclanthology.org/2024.findings-acl.137/> (checked 2026-12-13 with Playwright: HTTP 200, same six authors, pages 2318–2335, DOI 10.18653/v1/2024.findings-acl.137; PDF first page: "Findings of the Association for Computational Linguistics: ACL 2024, pages 2318–2335") |
| Downloaded from | <https://arxiv.org/pdf/2402.03216v5> (main file); <https://aclanthology.org/2024.findings-acl.137.pdf> (published version) |
| File | `45-chen-2024-bge-m3/bge-m3.pdf` (18 pages, arXiv v5) and `45-chen-2024-bge-m3/bge-m3-findings-acl2024.pdf` (18 pages, Findings version). A word-level diff shows the two differ only in headers, page numbers and a few reference fixes. Page numbers below are Findings pages |
| Code / data | <https://github.com/FlagOpen/FlagEmbedding> (named in the paper; HTTP 200 on 2026-12-13); model <https://huggingface.co/BAAI/bge-m3> (HTTP 200 on 2026-12-13) |
| Cite as | Chen, J., Xiao, S., Zhang, P., Luo, K., Lian, D., & Liu, Z. (2024). M3-Embedding: Multi-linguality, multi-functionality, multi-granularity text embeddings through self-knowledge distillation. In *Findings of the Association for Computational Linguistics: ACL 2024* (pp. 2318–2335). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.findings-acl.137 |

### Summary

M3-Embedding (released as BGE-M3) is one XLM-RoBERTa-based model that supports more than 100 languages, inputs up to 8,192 tokens, and three retrieval modes from the same forward pass: dense ([CLS] vector), lexical/sparse (a learned weight per token, scored over shared tokens) and multi-vector (ColBERT-style late interaction) (pp. 2318, 2321). The modes can be combined by a weighted sum s = w1·s_dense + w2·s_lex + w3·s_mul, with weights chosen per use case (Eq. 1, p. 2321). Training uses 1.2 billion text pairs in 194 languages (p. 2320) and *self-knowledge distillation*, where the combined score is the teacher for each mode. On MIRACL (nDCG@10, 18 languages) the average is 69.2 dense, 53.9 sparse and 71.5 for all three combined, against 31.9 for BM25 and 66.6 for mE5-large (Table 1, p. 2323). For German, MKQA cross-lingual Recall@100 (German queries, English passages) is 76.2 dense vs. 35.4 BM25 (Table 2, p. 2324), and MLDR long-document nDCG@10 is 46.1 dense, 53.0 sparse, 56.4 dense+sparse and 57.9 all, vs. 52.6 BM25 (Table 3, p. 2325).

### Relevance to AmendRAG

- Method or baseline component: a candidate embedder for German statutes that yields dense and sparse scores from one model, so the hybrid baseline can be built from one model or compared against classic BM25 + dense with RRF (entries 42–44). The long-document results suggest the sparse and combined modes matter for long legal texts.
- What it leaves open: all benchmarks are general-domain (Wikipedia, news, books); there are no legal or versioned corpora, and the authors themselves say generalisation to other datasets and per-language variation need more study (Limitations, p. 2326). Embedding similarity also cannot tell two near-identical versions of a section apart, which is the core retrieval problem in amendment histories.

### Checks

Venue confirmed: Findings of ACL 2024, pp. 2318–2335, DOI 10.18653/v1/2024.findings-acl.137, so "(verify)" can be dropped. Description "multilingual (German) embedder that produces dense and sparse vectors" confirmed: German is covered in MIRACL, MKQA and MLDR (Tables 1–3), and the model outputs dense, sparse and multi-vector representations (p. 2321). arXiv v5 (Dec 2025) is much later than the publication; cite the Findings version. Author-name spelling differs between arXiv ("Jianlv") and the ACL Anthology metadata ("Jianlyu").
