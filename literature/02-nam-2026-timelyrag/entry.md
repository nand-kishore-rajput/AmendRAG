## 02. TimelyRAG: Semantic-Temporal Hybrid Retrieval for Time-Critical Question Answering in Overlapping-Evolving Documents

| Field | Value |
|---|---|
| Authors | Youngeun Nam, Joeun Kim, Hwanjun Song, Susik Yoon, Jae-Gil Lee, Byung Suk Lee |
| Year | 2026 |
| Venue | Findings of the Association for Computational Linguistics: EMNLP 2026, pp. 8414–8430 (ACL Anthology 2026.findings-emnlp.398); also arXiv:2609.11572v1 |
| Theme | Version- and time-aware RAG |
| Type | peer-reviewed paper (with synthetic benchmark) |
| Landing page | <https://arxiv.org/abs/2609.11572>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Published version: <https://aclanthology.org/2026.findings-emnlp.398/> (HTTP 200, same title and six authors, DOI 10.18653/2026.findings-emnlp.398 as given in the page metadata) |
| Downloaded from | <https://arxiv.org/pdf/2609.11572v1> |
| File | `02-nam-2026-timelyrag/timelyrag.pdf` (17 pages) |
| Code / data | <https://github.com/kaist-dmlab/TimelyRAG> (opened 2026-12-13): code plus `datasets.zip` and `TimelyQABench_datasets.py`; README lists four domains with 30,000 documents and 3,000 queries each. No LICENSE file in the repo, although the paper's Ethics Statement (p. 10) says resources are released "under a permissive open-source license". Data are Korean and LLM-generated. |
| Cite as | Nam, Y., Kim, J., Song, H., Yoon, S., Lee, J.-G., & Lee, B. S. (2026). TimelyRAG: Semantic-temporal hybrid retrieval for time-critical question answering in overlapping-evolving documents. In *Findings of the Association for Computational Linguistics: EMNLP 2026* (pp. 8414–8430). Association for Computational Linguistics. https://aclanthology.org/2026.findings-emnlp.398/ |

### Summary

The paper separates "disjoint-evolving" corpora (independent snapshots) from "overlapping-evolving" corpora, where amendments change a few clauses and keep most text (pp. 1–2). TimelyRAG is a retriever-agnostic two-stage reranker: a base retriever returns top-N candidates, then each candidate is rescored as (1−α(Q))·semantic + α(Q)·temporal compatibility, where temporal distance is zero when the query's event time falls inside a clause's validity interval (Eqs. 2–6, pp. 3–4). The authors also build TimelyQABench: 12,000 synthetic Korean QA instances (3,000 per domain: law, university, company policy, terms of service) generated with Llama-3.3-70B and filtered by three LLM validators (pp. 5–6). Gains are consistent but absolute scores stay low, e.g. BM25 nDCG@10 on University rises from .197 to .246 and BGE-Gemma2 on Terms of Service from .068 to .088 (+28.6%, Table 4, p. 7); averaged over domains, BM25 nDCG@5 goes from 0.2087 to 0.2821, against an oracle temporal filter at 0.3323 (Table 5, p. 8).

### Relevance to AmendRAG

- Positioning and a possible baseline idea: it is the clearest example of "rank versions by temporal fit" in amended corpora. Its "Legacy Exception Rules" category (older rules still valid for an older cohort) is close to the thesis's transitional applicability.
- What it leaves open: it ranks whole document versions and never builds the rule state that applies to a case. It has no change events, no reversal handling, no abstention or conditional answers, and its benchmark is synthetic, Korean and judged by LLMs. Its own Limitations section names complex temporal logic and real versioned corpora as future work, which the thesis addresses directly.

### Checks

- "Reranks candidates by clause-level temporal compatibility in amended corpora": confirmed (Sec. 3.1–3.3, pp. 3–4). The temporal score uses clause validity intervals (DET), but the ranked unit is a document version.
- "Its synthetic benchmark includes legacy rules that stay valid for older cases": confirmed. "Legacy Exception Rules" is one of six query categories, e.g. "Students enrolled before 2021 follow the old graduation rules" (Table 1, p. 6; p. 5).
- "Ranks documents and does not build a rule state": confirmed. It is a reranker; the top-k documents are passed to Llama-3.3-70B, with GPT-5 as a pairwise judge (p. 7). No consolidation or state construction is described.
- "The authors name complex temporal logic and real corpora as future work": confirmed (Limitations, p. 10: "extending it to model complex temporal logic, causal relations, and multi-event dependencies remains future work"; "Extending it with real-world versioned corpora is an important future direction").
- Citation: venue "Findings of EMNLP 2026" is correct (ACL Anthology). The arXiv comment does not mention the venue. The file is arXiv v1; the Anthology PDF (pp. 8414–8430) is the version of record and has the same page count. The GitHub README title says "with Evolving Documents" instead of "in Overlapping-Evolving Documents". Human validation covered only 50 sampled queries (Table 13, p. 14).
