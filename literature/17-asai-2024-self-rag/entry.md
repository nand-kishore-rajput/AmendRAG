## 17. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection

| Field | Value |
|---|---|
| Authors | Akari Asai, Zeqiu Wu, Yizhong Wang, Avirup Sil, Hannaneh Hajishirzi |
| Year | 2024 |
| Venue | ICLR 2024; the PDF header reads "Published as a conference paper at ICLR 2024" |
| Theme | Agentic retrieval; deciding when to retrieve and when to abstain |
| Type | Peer-reviewed paper |
| Landing page | <https://arxiv.org/abs/2310.11511>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match (arXiv v1 only). OpenReview <https://openreview.net/forum?id=hSyW5go0v8> returned a "Verifying your browser" page (BLOCKED for the headless browser). |
| Downloaded from | <https://proceedings.iclr.cc/paper_files/paper/2024/file/25f7be9694d7b32d5cc670927b8091e1-Paper-Conference.pdf> |
| File | `17-asai-2024-self-rag/self-rag.pdf` (30 pages, ICLR proceedings version) |
| Code / data | <https://selfrag.github.io/> (project page, loads; links code, 7B and 13B models, data) |
| Cite as | Asai, A., Wu, Z., Wang, Y., Sil, A., & Hajishirzi, H. (2024). Self-RAG: Learning to retrieve, generate, and critique through self-reflection. *International Conference on Learning Representations (ICLR 2024)*. arXiv:2310.11511. |

### Summary

Self-RAG trains one LM (Llama2 7B/13B, on 150k instruction–output pairs) to emit special *reflection tokens* alongside its text (p. 7). `Retrieve` (yes/no/continue) decides whether to retrieve for the next segment; `IsRel` judges whether a passage is relevant; `IsSup` whether the output is fully, partially or not supported by the passage; `IsUse` rates usefulness 1–5 (Table 1, p. 3). The tokens are inserted into training data offline by a critic model distilled from GPT-4, so no critic runs at inference (Section 3.2). At inference, retrieval is triggered when P(Retrieve=Yes) passes a threshold δ, and candidate segments are ranked by a weighted sum of critique-token probabilities; the weights can be changed at test time (Section 3.3). Self-RAG 13B scores 55.8 on PopQA, 74.5 on PubHealth and 73.1 on ARC, and reaches 70.3 citation precision on ASQA against 65.1 for retrieval-augmented ChatGPT (Table 2, p. 8). Always using the top-1 passage instead drops PopQA from 45.5 to 41.8 and ASQA from 32.1 to 28.6 (7B, 50k-sample ablation; Fig. 3a).

### Relevance to AmendRAG

- Deciding when to retrieve. The Retrieve token with a tunable threshold is the reference design for adaptive retrieval; Fig. 3c shows the trade-off between retrieval frequency and accuracy.
- Support checking as an abstention signal. `IsSup` scores whether the answer is supported by the cited passage. The thesis's abstention could use the same idea, but on structured claims: abstain if no reconstructed claim covers the case's scope and date.
- Gap. Self-RAG does not abstain: it always produces an answer. There is no notion of time, versions or conflicting sources; a passage is either relevant or not, not "superseded" or "applicable to a different period".

### Checks

- Citation (authors, ICLR 2024, arXiv:2310.11511, proceedings PDF URL): confirmed.
- "Deciding when to retrieve": confirmed. "When to abstain": not in the paper. The PDF contains no abstention mechanism or discussion (no occurrence of "abstain", "refuse" or "unanswerable"); only support/utility critique.
