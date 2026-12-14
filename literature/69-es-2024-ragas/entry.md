## 69. RAGAS: Automated Evaluation of Retrieval Augmented Generation

| Field | Value |
|---|---|
| Authors | Shahul Es, Jithin James, Luis Espinosa Anke, Steven Schockaert (arXiv spells "Espinosa-Anke") |
| Year | 2024 |
| Venue | Proceedings of the 18th Conference of the European Chapter of the Association for Computational Linguistics: System Demonstrations (EACL 2024 Demos), pp. 150–158; preprint arXiv:2309.15217 (v2, 28 Apr 2025) |
| Theme | Attribution evaluation and LLM-as-judge |
| Type | peer-reviewed paper (system demonstration) |
| Landing page | <https://aclanthology.org/2024.eacl-demo.16/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match (Anthology title casing "RAGAs"). DOI 10.18653/v1/2024.eacl-demo.16. arXiv page <https://arxiv.org/abs/2309.15217> also HTTP 200. |
| Downloaded from | <https://aclanthology.org/2024.eacl-demo.16.pdf> |
| File | `69-es-2024-ragas/ragas.pdf` (9 pages) |
| Code / data | <https://github.com/explodinggradients/ragas> (opened; now redirects to <https://github.com/vibrantlabsai/ragas>); WikiEval dataset <https://huggingface.co/datasets/explodinggradients/WikiEval> (opened; redirects to `vibrantlabsai/WikiEval`) |
| Cite as | Es, S., James, J., Espinosa Anke, L., & Schockaert, S. (2024). RAGAs: Automated evaluation of retrieval augmented generation. In *Proceedings of the 18th Conference of the European Chapter of the Association for Computational Linguistics: System Demonstrations* (pp. 150–158). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.eacl-demo.16 |

### Summary

RAGAS is a toolkit for reference-free evaluation of RAG pipelines, with three LLM-computed metrics (p. 3–4). Faithfulness: an LLM splits the answer into statements and checks each against the retrieved context; the score is supported statements over all statements. Answer relevance: an LLM generates questions from the answer, and the score is their mean embedding cosine to the original question. Context relevance: the share of context sentences an LLM extracts as needed. All prompts use gpt-3.5-turbo-16k (p. 3). The authors build WikiEval, 50 Wikipedia pages on events since 2022 with two human annotators, who agreed in about 95% of cases on faithfulness and context relevance and about 90% on answer relevance (p. 4). In pairwise comparisons, RAGAS matches the human choice with accuracy 0.95 (faithfulness), 0.78 (answer relevance) and 0.70 (context relevance), above direct GPT scoring (0.72/0.52/0.63) (Table 4, p. 6). The authors find context relevance the hardest dimension, and note the toolkit depends on the judging LLM (Limitations, p. 7).

### Relevance to AmendRAG

- A widely used off-the-shelf evaluator that the thesis can position against: its faithfulness metric checks grounding in retrieved context, not correctness against a gold state.
- Faithfulness to retrieved context is the wrong target when the retrieved context is outdated: an answer faithfully grounded in a superseded rule scores high. This motivates the thesis's deterministic key-field scoring against the reconstructed state.
- The paper itself names law as a domain "where information is constantly evolving" (p. 3), but does not address versioning.

### Checks

- Venue EACL 2024 System Demonstrations: confirmed (pp. 150–158, March 2024).
- Authors: confirmed; the Anthology spells "Luis Espinosa Anke" (no hyphen), arXiv uses "Espinosa-Anke".
- Title casing differs by source: "RAGAs" (Anthology metadata), "RAGAS" (PDF), "Ragas" (arXiv).
- The arXiv v2 (Apr 2025) postdates the conference paper; the peer-reviewed Anthology PDF was used.
- WikiEval is small (50 questions), and evaluation is pairwise accuracy, not correlation with graded human scores.
