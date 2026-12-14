## 16. IRCoT: Interleaving Retrieval with Chain-of-Thought Reasoning for Knowledge-Intensive Multi-Step Questions

| Field | Value |
|---|---|
| Authors | Harsh Trivedi, Niranjan Balasubramanian, Tushar Khot, Ashish Sabharwal |
| Year | 2023 |
| Venue | Proceedings of the 61st Annual Meeting of the ACL (Volume 1: Long Papers), pp. 10014–10037 |
| Theme | Agentic retrieval (foundation) |
| Type | Peer-reviewed paper |
| Landing page | <https://aclanthology.org/2023.acl-long.557/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; DOI 10.18653/v1/2023.acl-long.557 |
| Downloaded from | <https://aclanthology.org/2023.acl-long.557.pdf> |
| File | `16-trivedi-2023-ircot/ircot.pdf` (24 pages) |
| Code / data | <https://github.com/stonybrooknlp/ircot> (loads) |
| Cite as | Trivedi, H., Balasubramanian, N., Khot, T., & Sabharwal, A. (2023). Interleaving retrieval with chain-of-thought reasoning for knowledge-intensive multi-step questions. In *Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 10014–10037). https://doi.org/10.18653/v1/2023.acl-long.557 |

### Summary

One retrieval step with the question as query is not enough for multi-step QA, because what to retrieve depends on what has already been inferred (abstract). IRCoT first retrieves K paragraphs for the question, then alternates two steps: generate the next chain-of-thought sentence from everything retrieved so far, and use that sentence as the next BM25 query. It stops when the CoT says "answer is" or after 8 steps, with at most 15 paragraphs (Section 3.1, Fig. 2). A separate reader then answers. It needs only few-shot prompting, no training. Against one-step retrieval, recall rises by 11.3, 22.6, 12.5 and 21.2 points with GPT3 on HotpotQA, 2WikiMultihopQA, MuSiQue and IIRC; answer F1 rises by 7.1, 13.2 and 7.1 (no gain on IIRC), and by up to 15.3 with Flan-T5-XXL (Section 5, Figs. 3–4). Compared with one-step retrieval, it reduces factual errors in the generated CoT by 50% on HotpotQA and 40% on 2WikiMultihopQA (manual check of 40 questions per dataset; p. 7).

### Relevance to AmendRAG

- Foundation for iterative retrieval. IRCoT is the simplest "reason, then retrieve again" design without an explicit action space. For amendment chains, each step ("§ X was changed by Act Y in 2017") can drive the next lookup ("what did Act Y change in § X?"). It is a candidate *lightweight* agentic baseline or design reference.
- Limits stated by the authors. One LLM call per CoT sentence adds cost, and future work should "dynamically decide when to retrieve" (Limitations, p. 9). Retrieval is BM25 over Wikipedia with no metadata (no dates or versions), and there is no abstention.

### Checks

Citation (authors, ACL 2023, Anthology ID): confirmed. No issues.
