## 55. Lost in the Middle: How Language Models Use Long Contexts

| Field | Value |
|---|---|
| Authors | Nelson F. Liu, Kevin Lin, John Hewitt, Ashwin Paranjape, Michele Bevilacqua, Fabio Petroni, Percy Liang |
| Year | 2024 |
| Venue | Transactions of the Association for Computational Linguistics, vol. 12, pp. 157–173 (published 2/2024) |
| Theme | Long-context LLMs vs. RAG |
| Type | peer-reviewed paper (journal) |
| Landing page | <https://aclanthology.org/2024.tacl-1.9/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2307.03172> (HTTP 200, latest v3, 20 Nov 2023; comment "Accepted for publication in … TACL, 2023") |
| Downloaded from | <https://aclanthology.org/2024.tacl-1.9.pdf> |
| File | `55-liu-2024-lost-in-the-middle/lost-in-the-middle.pdf` (17 pages) |
| Code / data | The paper points to nelsonliu.me/papers/lost-in-the-middle (not opened); the code repository <https://github.com/nelson-liu/lost-in-the-middle> was opened (HTTP 200, "Code and data for 'Lost in the Middle …'") |
| Cite as | Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F., & Liang, P. (2024). Lost in the middle: How language models use long contexts. *Transactions of the Association for Computational Linguistics, 12*, 157–173. https://doi.org/10.1162/tacl_a_00638 |

### Summary

The paper tests how well LLMs use information at different positions in a long input. It uses two controlled tasks: multi-document QA (one answer-bearing Wikipedia passage among 10, 20 or 30 distractors, based on NaturalQuestions-Open) and synthetic key-value retrieval (p. 1–3). Models tested include MPT-30B-Instruct, LongChat-13B (16K), GPT-3.5-Turbo and Claude-1.3 (p. 1). Accuracy follows a U-shape: highest when the relevant passage is first or last, lowest in the middle (Figure 1, p. 2). GPT-3.5-Turbo's accuracy can drop by more than 20 points, and in the 20- and 30-document settings it falls below its closed-book score of 56.1% (Table 1 and p. 6). Extended-context variants perform about the same as their shorter-context versions (p. 6). In open-domain QA, reader accuracy saturates long before retriever recall: going beyond 20 retrieved documents adds about 1.5% for GPT-3.5-Turbo and about 1% for Claude-1.3 (Figure 11, p. 10).

### Relevance to AmendRAG

- Baseline design: the ordered-evidence long-context baseline puts a full amendment history into the prompt. This paper predicts that the model will under-use events placed in the middle of a long history. The baseline should therefore report the position of the decisive amendment, or test more than one ordering (chronological, reverse-chronological).
- The study uses one relevant passage among unrelated distractors. In amendment histories, all passages are relevant, and the answer depends on combining them in date order. The paper does not test that kind of multi-passage temporal combination, so it motivates the thesis's baseline but cannot predict its full difficulty.

### Checks

Citation confirmed: TACL vol. 12 (2024), pp. 157–173, DOI 10.1162/tacl_a_00638. The proposal's "why" claim (relevant to the ordered-evidence long-context baseline) is reasonable and matches the paper's content. The arXiv comment says "TACL, 2023", but the journal issue is 2024; cite 2024. No other issues.
