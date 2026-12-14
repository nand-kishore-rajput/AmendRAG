## 15. ReAct: Synergizing Reasoning and Acting in Language Models

| Field | Value |
|---|---|
| Authors | Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, Yuan Cao |
| Year | 2023 (arXiv v3, 10 Mar 2023) |
| Venue | ICLR 2023 (the PDF header reads "Published as a conference paper at ICLR 2023") |
| Theme | Agentic retrieval (foundation) |
| Type | Peer-reviewed paper |
| Landing page | <https://arxiv.org/abs/2210.03629>: checked 2026-12-13 with Playwright: HTTP 200, title and all seven authors match. The OpenReview forum <https://openreview.net/forum?id=WE_vluYUL-X> returned a "Verifying your browser" page (BLOCKED for the headless browser). |
| Downloaded from | <https://arxiv.org/pdf/2210.03629v3> |
| File | `15-yao-2023-react/react.pdf` (33 pages, incl. appendices) |
| Code / data | <https://react-lm.github.io/> (project page, loads; links code) |
| Cite as | Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2023). ReAct: Synergizing reasoning and acting in language models. *International Conference on Learning Representations (ICLR 2023)*. arXiv:2210.03629. |

### Summary

ReAct prompts an LLM to interleave free-form reasoning ("thoughts") with actions and their observations, so that reasoning decides what to look up and observations ground the reasoning (Section 2). For knowledge tasks the action space is a minimal Wikipedia API: `search[entity]`, `lookup[string]`, `finish[answer]` (Section 3.1). With PaLM-540B, ReAct alone scores 27.4 EM on HotpotQA and 60.9 accuracy on FEVER; CoT scores 29.4 and 56.3. Combined with self-consistent CoT it reaches 35.1 (ReAct→CoT-SC, HotpotQA) and 64.6 (CoT-SC→ReAct, FEVER) (Table 1, p. 5). In a manual study of HotpotQA errors, hallucination causes 56% of CoT failures and 0% of ReAct failures, while uninformative search causes 23% of ReAct failures (Table 2, p. 6). On ALFWorld and WebShop, ReAct beats imitation and RL baselines by 34 and 10 points absolute success rate (71% vs 37% for BUTLER; 40.0% vs 30.1%; Tables 3–4, p. 8).

### Relevance to AmendRAG

- Foundation for the agentic variant. ReAct is the standard thought–action–observation loop. LegalSearch-R1 (#13) builds directly on it. An agent that walks a rule's amendment history would use tools like "list change events for this provision" or "reconstruct state at date d" inside this loop.
- Lessons the thesis can use. Search quality drives ReAct's failures (23% of errors), and ReAct loops by repeating thoughts and actions (Section 3.3). Both argue for deterministic tools with structured outputs (e.g. a reconstructed claim set) over free-text search.
- Gap. No notion of time, versions or applicability; no abstention (the agent always calls `finish`).

### Checks

- Authors, year, venue (ICLR 2023), arXiv ID: confirmed.
- The preferred OpenReview/ICLR camera-ready PDF could not be fetched: OpenReview served a browser check (HTTP 403 on the PDF), and proceedings.iclr.cc has no ICLR 2023 volume (HTTP 404). The arXiv comment says "v3 is the ICLR camera ready version with some typos fixed", and the PDF carries the ICLR 2023 header, so arXiv v3 stands in for the camera-ready.
