## 56. Self-Route: Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach

| Field | Value |
|---|---|
| Authors | Zhuowan Li, Cheng Li, Mingyang Zhang, Qiaozhu Mei, Michael Bendersky |
| Year | 2024 |
| Venue | Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing: Industry Track (EMNLP 2024 Industry), pp. 881–893, Miami |
| Theme | Long-context LLMs vs. RAG |
| Type | peer-reviewed paper (industry track) |
| Landing page | <https://aclanthology.org/2024.emnlp-industry.66/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2407.16833> (HTTP 200, latest v2, 17 Oct 2024; comment "Accepted to EMNLP 2024 industry track") |
| Downloaded from | <https://aclanthology.org/2024.emnlp-industry.66.pdf> |
| File | `56-li-2024-self-route/self-route.pdf` (13 pages) |
| Code / data | none found (the paper uses public LongBench and ∞Bench data; no code link in the PDF) |
| Cite as | Li, Z., Li, C., Zhang, M., Mei, Q., & Bendersky, M. (2024). Retrieval augmented generation or long-context LLMs? A comprehensive study and hybrid approach. In *Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing: Industry Track* (pp. 881–893). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.emnlp-industry.66 |

### Summary

The paper compares RAG with full long-context (LC) prompting on nine LongBench and ∞Bench datasets with Gemini-1.5-Pro, GPT-4O and GPT-3.5-Turbo (§3, p. 2–3). RAG uses 300-word chunks and the top-5 chunks from Contriever or Dragon (p. 3). With enough context window, LC beats RAG on average by 7.6 points for Gemini-1.5-Pro, 13.1 for GPT-4O and 3.6 for GPT-3.5-Turbo (p. 3; Table 1, p. 4). For 63% of queries, the RAG and LC predictions are identical (p. 4). This motivates Self-Route: the model first answers from retrieved chunks with the instruction "Write unanswerable if the query can not be answered based on the provided text", and only queries it declines go to full LC (§4.2, p. 4). Self-Route scores 46.41 vs. LC 49.70 for Gemini-1.5-Pro while using 38.39% of LC's tokens, and 48.89 vs. 48.67 for GPT-4O with 61.40% of the tokens (Table 1, p. 4). RAG failures are grouped as multi-step, general, long/complex and implicit queries (p. 5–6).

### Relevance to AmendRAG

- Baselines and cost measure: it justifies including both a RAG baseline and a long-context baseline, and reporting tokens as a cost measure. Self-Route's "answer or say unanswerable, then fall back" is a simple pattern for the thesis's abstention and for an agentic variant that escalates to the full amendment history only when needed.
- Its datasets are general reading comprehension (NarrativeQA, Qasper, HotpotQA, etc.), with no versioned or amended documents. Amendment questions look like its "multi-step" and "implicit" failure types (you must find every later change to a rule), so its conclusion that RAG suffices for most queries may not carry over. The thesis can test this.

### Checks

Proposal cites "Li, Z., et al. (2024) … EMNLP 2024 Industry Track (verify)". Confirmed: EMNLP 2024 Industry Track, pp. 881–893, DOI 10.18653/v1/2024.emnlp-industry.66. One inconsistency inside the paper: the text says 82% of queries are solved in the RAG-and-Route step for Gemini-1.5-Pro (p. 4), but Table 1 reports 76.78% "answerable" for Gemini-1.5-Pro with Contriever (77.88% with Dragon, Table 2). No code repository found.
