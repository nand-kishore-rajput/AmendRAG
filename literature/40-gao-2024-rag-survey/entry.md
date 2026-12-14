## 40. RAG survey: Retrieval-Augmented Generation for Large Language Models: A Survey

| Field | Value |
|---|---|
| Authors | Yunfan Gao, Yun Xiong, Xinyu Gao, Kangxiang Jia, Jinliu Pan, Yuxi Bi, Yi Dai, Jiawei Sun, Meng Wang, Haofen Wang |
| Year | 2024 (v5 of 27 Mar 2024; v1 posted 18 Dec 2023) |
| Venue | preprint (arXiv); arXiv comment "Ongoing Work"; no journal reference |
| Theme | Foundations: LLMs and RAG |
| Type | survey (preprint) |
| Landing page | <https://arxiv.org/abs/2312.10997>: checked 2026-12-13 with Playwright: HTTP 200, title and all 10 authors match; latest version v5 (27 Mar 2024) |
| Downloaded from | <https://arxiv.org/pdf/2312.10997v5> |
| File | `40-gao-2024-rag-survey/rag-survey.pdf` (21 pages, arXiv v5) |
| Code / data | <https://github.com/Tongji-KGLLM/RAG-Survey> (resource list named in footnote 1, p. 1; HTTP 200 on 2026-12-13) |
| Cite as | Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., Dai, Y., Sun, J., Wang, M., & Wang, H. (2024). *Retrieval-augmented generation for large language models: A survey* (arXiv:2312.10997v5). arXiv. https://doi.org/10.48550/arXiv.2312.10997 |

### Summary

The survey reviews over 100 RAG studies and groups them into three paradigms: Naive RAG (index, retrieve, generate), Advanced RAG (pre- and post-retrieval optimisation) and Modular RAG (re-orderable modules such as routing, memory and iterative retrieval) (pp. 1–4, Fig. 3). It then covers retrieval (sources, chunking, metadata, query rewriting, embeddings, hybrid sparse+dense retrieval), generation (re-ranking, context compression, fine-tuning) and augmentation (iterative, recursive and adaptive retrieval) (Sections III–V, pp. 5–11). It notes that chunks can carry metadata such as timestamps so that retrieval can be filtered or time-weighted ("time-aware RAG") (p. 8). The evaluation section lists 26 tasks and nearly 50 datasets (p. 2) and names three quality scores (context relevance, answer faithfulness, answer relevance) and four abilities (noise robustness, negative rejection, information integration, counterfactual robustness) (p. 12). It reports no experiments of its own.

### Relevance to AmendRAG

- Positioning: the standard citation for the RAG design space; the date-filtered hybrid baseline is an instance of its "metadata filter" plus "hybrid retrieval" (pp. 8–9), and the agentic variant fits its adaptive or iterative retrieval patterns (Section V).
- What it leaves open: it treats time as a freshness weight or metadata filter on chunks; it does not discuss several versions being valid at once, partial amendments, or answers that depend on a case's anchor date. Its "negative rejection" ability is close to the thesis's abstention measure.

### Checks

Citation "Gao, Y., et al. (2023), arXiv:2312.10997" confirmed; the latest version is v5 (27 Mar 2024), so cite the year as 2024 for v5 or 2023 for v1, and state the version. It is not peer-reviewed (arXiv comment "Ongoing Work"). No issues otherwise.
