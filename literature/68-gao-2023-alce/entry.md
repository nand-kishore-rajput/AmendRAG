## 68. ALCE: Enabling Large Language Models to Generate Text with Citations

| Field | Value |
|---|---|
| Authors | Tianyu Gao, Howard Yen, Jiatong Yu, Danqi Chen |
| Year | 2023 |
| Venue | Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing (EMNLP 2023), pp. 6465–6488; preprint arXiv:2305.14627 (v2, 31 Oct 2023) |
| Theme | Attribution evaluation and LLM-as-judge |
| Type | peer-reviewed paper / benchmark |
| Landing page | <https://aclanthology.org/2023.emnlp-main.398/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. DOI 10.18653/v1/2023.emnlp-main.398. arXiv page <https://arxiv.org/abs/2305.14627> also HTTP 200. |
| Downloaded from | <https://aclanthology.org/2023.emnlp-main.398.pdf> |
| File | `68-gao-2023-alce/alce.pdf` (24 pages) |
| Code / data | <https://github.com/princeton-nlp/ALCE> (opened, HTTP 200) |
| Cite as | Gao, T., Yen, H., Yu, J., & Chen, D. (2023). Enabling large language models to generate text with citations. In *Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing* (pp. 6465–6488). Association for Computational Linguistics. https://doi.org/10.18653/v1/2023.emnlp-main.398 |

### Summary

ALCE is a benchmark in which a system must retrieve passages from a large corpus, answer a question, and cite passages for each statement. It uses 1,000 development examples each from ASQA, QAMPARI and ELI5 (p. 3). It scores fluency (MAUVE), correctness (exact-match recall of short answers, or NLI-based claim recall for ELI5) and citation quality (p. 3–5). Citation recall is 1 for a statement if the concatenation of its cited passages entails it, judged by the TRUE NLI model (T5-11B), "in accordance with" AIS. A citation counts against precision if it does not support the statement alone and the others still do without it (p. 4–5, Figure 3). Even strong models fall short: on ELI5, ChatGPT VANILLA reaches 51.1 citation recall and 50.0 precision (Table 6, p. 7); on ASQA, closed-book answers with post-hoc citations get only 26.7 citation recall against 73.6 for VANILLA (Table 4, p. 6). The automatic citation scores agree with human judgments with Cohen's kappa 0.698 for recall and 0.525 for precision (p. 9, Tables 8–9).

### Relevance to AmendRAG

- Gives operational definitions of citation recall and precision that the thesis can adapt for its provenance measure, and an NLI-based automatic judge as a cheaper alternative to full human review.
- Shows that post-hoc citing gives poor citation quality (Table 4), which supports the thesis design of carrying source passages through change events into the answer.
- ALCE checks only entailment by the cited text. It does not check whether the cited passage is the version in force for the question's date or scope, which is the thesis's gap.

### Checks

- Venue EMNLP 2023: confirmed. ACL Anthology page: <https://aclanthology.org/2023.emnlp-main.398/> (main conference, pp. 6465–6488).
- Authors and year: confirmed.
- "ALCE: citation recall and precision": confirmed (Section 3.3, p. 4–5). Note that both are computed with an NLI model (TRUE), and the paper reports the NLI model cannot detect "partial support", which lowers precision relative to humans (Limitations, p. 10).
- No issues otherwise.
