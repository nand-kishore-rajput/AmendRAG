## 70. LLM-as-a-judge: Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena

| Field | Value |
|---|---|
| Authors | Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, Siyuan Zhuang, Zhanghao Wu, Yonghao Zhuang, Zi Lin, Zhuohan Li, Dacheng Li, Eric P. Xing, Hao Zhang, Joseph E. Gonzalez, Ion Stoica |
| Year | 2023 |
| Venue | Advances in Neural Information Processing Systems 36 (NeurIPS 2023), Datasets and Benchmarks Track, pp. 46595–46623; preprint arXiv:2306.05685 (v4, 24 Dec 2023) |
| Theme | Attribution evaluation and LLM-as-judge |
| Type | peer-reviewed paper / benchmark |
| Landing page | <https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract-Datasets_and_Benchmarks.html>: checked 2026-12-13 with Playwright: HTTP 200, title and 13 authors match; page states "Datasets and Benchmarks Track". DOI 10.52202/075280-2020. arXiv page <https://arxiv.org/abs/2306.05685> also HTTP 200. |
| Downloaded from | <https://proceedings.neurips.cc/paper_files/paper/2023/file/91f18a1287b398d378ef22505bf41832-Paper-Datasets_and_Benchmarks.pdf> |
| File | `70-zheng-2023-llm-as-judge/llm-as-judge.pdf` (29 pages) |
| Code / data | <https://github.com/lm-sys/FastChat/tree/main/fastchat/llm_judge> (MT-bench questions, 3K expert votes, 30K Arena conversations; opened, HTTP 200) |
| Cite as | Zheng, L., Chiang, W.-L., Sheng, Y., Zhuang, S., Wu, Z., Zhuang, Y., Lin, Z., Li, Z., Li, D., Xing, E. P., Zhang, H., Gonzalez, J. E., & Stoica, I. (2023). Judging LLM-as-a-judge with MT-Bench and Chatbot Arena. In *Advances in Neural Information Processing Systems 36 (NeurIPS 2023), Datasets and Benchmarks Track* (pp. 46595–46623). https://doi.org/10.52202/075280-2020 |

### Summary

The paper asks whether strong LLMs can replace humans in judging open-ended chat answers. It introduces MT-bench (80 two-turn questions in 8 categories, p. 3–4) and Chatbot Arena (about 30K crowd votes from anonymous pairwise battles, p. 4). It documents judge biases (p. 5, Tables 2–4). Position bias: with the default prompt, GPT-4 gives the same verdict after the two answers are swapped in only 65.0% of cases, Claude-v1 in 23.8%. Verbosity bias: a padded "repetitive list" answer fools Claude-v1 and GPT-3.5 in 91.3% of 23 cases and GPT-4 in 8.7%. On math questions, the default GPT-4 judge fails on 14 of 20 cases; this drops to 3 of 20 when its own reference answer is given (Table 4). Self-enhancement bias is suggested (GPT-4 about 10% and Claude-v1 about 25% higher self win rate) but the authors say their data cannot confirm it (p. 5). Mitigations are swapping positions and counting inconsistent verdicts as ties, few-shot prompts and reference-guided grading (p. 6). With these, GPT-4 agrees with experts on 85% of non-tie MT-bench votes, versus 81% human–human agreement (Table 5, p. 8).

### Relevance to AmendRAG

- The main source for the known biases of LLM judges (position, verbosity, self-enhancement, weak grading of reasoning). It supports the thesis choice to score answers deterministically on key fields, using an LLM judge at most as a secondary signal.
- The reference-guided result (14/20 → 3/20 failures) supports giving any LLM judge the gold state as a reference rather than asking it to judge freely.
- The paper targets open-ended helpfulness without reference answers and notes that rule-based scoring is hard there (p. 4). The thesis questions do have gold states, which is why deterministic scoring is feasible.

### Checks

- Venue NeurIPS 2023 Datasets and Benchmarks: confirmed by the proceedings page ("Datasets and Benchmarks Track"). The peer-reviewed proceedings PDF was downloaded.
- "Covers the biases of LLM judges": confirmed (position, verbosity, self-enhancement, limited math/reasoning grading; Section 3.3).
- Over 80% agreement claim: confirmed (85% GPT-4 vs. humans, 81% human vs. human, setup S2 without ties, Table 5). With ties included (setup S1) agreement is 66% (GPT-4 vs. human) and 63% (human vs. human), which is worth citing alongside.
- Self-enhancement bias is not established by the paper; it states its data cannot determine it (p. 5).
