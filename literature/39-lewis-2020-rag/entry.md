## 39. RAG: Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks

| Field | Value |
|---|---|
| Authors | Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, Sebastian Riedel, Douwe Kiela |
| Year | 2020 |
| Venue | Advances in Neural Information Processing Systems 33 (NeurIPS 2020), pp. 9459–9474 |
| Theme | Foundations: LLMs and RAG |
| Type | peer-reviewed paper |
| Landing page | <https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html>: checked 2026-12-13 with Playwright: HTTP 200, title and all 12 authors match; volume 33, pages 9459–9474. Also checked <https://arxiv.org/abs/2005.11401> (HTTP 200, latest v4 of 12 Apr 2021, comment "Accepted at NeurIPS 2020") |
| Downloaded from | <https://proceedings.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf> |
| File | `39-lewis-2020-rag/rag.pdf` (16 pages, NeurIPS proceedings version, main paper and references) |
| Code / data | Code link in the paper (footnote 1, p. 2), <https://github.com/huggingface/transformers/blob/master/examples/rag/>, returns HTTP 404 (checked 2026-12-13); the example has moved out of that path |
| Cite as | Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., Küttler, H., Lewis, M., Yih, W., Rocktäschel, T., Riedel, S., & Kiela, D. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. In *Advances in Neural Information Processing Systems 33* (pp. 9459–9474). Curran Associates. |

### Summary

Pre-trained language models store knowledge in their parameters but cannot easily revise it or show provenance for their answers (p. 1). RAG couples a pre-trained DPR retriever over a dense index of the December 2018 Wikipedia dump (21M 100-word passages) with a BART generator, treats the retrieved passage as a latent variable, and fine-tunes both end to end; RAG-Sequence uses one passage per answer and RAG-Token may switch passages per token (pp. 2–4). RAG sets the state of the art on open-domain QA in their comparison, e.g. NQ exact match 44.5 (RAG-Seq.) vs. 41.5 for DPR, and WebQuestions 45.5 (RAG-Token) (Table 1, p. 6). Swapping the index updates knowledge without retraining: with 82 world leaders, accuracy is 70% (2016 index, 2016 leaders) and 68% (2018 index, 2018 leaders), but only 12% and 4% with mismatched indices (pp. 7–8). Replacing the dense retriever by a fixed BM25 retriever is best on FEVER-3 (75.1 vs. 74.5 label accuracy) but much worse on QA, e.g. NQ dev exact match 29.7 vs. 43.5 for RAG-Token (Table 6, p. 8).

### Relevance to AmendRAG

- Positioning and baseline: the "dense RAG" baseline descends from this design (dense retriever + generator over a passage index); it is the standard citation for RAG.
- What it leaves open: the index-swap experiment updates knowledge by replacing the whole index with a newer snapshot; it has no notion of several versions being valid at once, of partial amendments, or of an anchor date. That is the gap AmendRAG addresses. RAG also gives no explicit citation to source passages beyond the latent retrieved documents.

### Checks

Page numbers 9459–9474 confirmed on the NeurIPS landing page (citation_firstpage/lastpage), and the 16-page PDF matches that range. Author list and NeurIPS 33 confirmed. The proposal's "Lewis et al. (2020)" is correct; the arXiv version is v4 (2021). The paper's code link is dead (404). No other issues.
