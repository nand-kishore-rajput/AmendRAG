## 53. Adaptive chameleon or stubborn sloth: Revealing the Behavior of Large Language Models in Knowledge Conflicts

| Field | Value |
|---|---|
| Authors | Jian Xie, Kai Zhang, Jiangjie Chen, Renze Lou, Yu Su |
| Year | 2024 |
| Venue | International Conference on Learning Representations (ICLR 2024), conference paper (spotlight, per arXiv comment) |
| Theme | Knowledge conflicts and outdated context |
| Type | peer-reviewed paper |
| Landing page | <https://proceedings.iclr.cc/paper_files/paper/2024/hash/99261adc8a6356b38bcf999bba9a26dc-Abstract-Conference.html>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2305.13300> (HTTP 200, latest v4, 27 Feb 2024; comment "ICLR 2024 (Spotlight)"). OpenReview (<https://openreview.net/forum?id=auKAUJZMO6>, ID from the code repository's BibTeX) was not checked: it showed a "Verifying your browser" page |
| Downloaded from | <https://proceedings.iclr.cc/paper_files/paper/2024/file/99261adc8a6356b38bcf999bba9a26dc-Paper-Conference.pdf> |
| File | `53-xie-2024-knowledge-conflicts/knowledge-conflicts.pdf` (24 pages) |
| Code / data | <https://github.com/OSU-NLP-Group/LLM-Knowledge-Conflict> (opened, HTTP 200) |
| Cite as | Xie, J., Zhang, K., Chen, J., Lou, R., & Su, Y. (2024). Adaptive chameleon or stubborn sloth: Revealing the behavior of large language models in knowledge conflicts. In *International Conference on Learning Representations (ICLR 2024)*. https://proceedings.iclr.cc/paper_files/paper/2024/hash/99261adc8a6356b38bcf999bba9a26dc-Abstract-Conference.html |

### Summary

The paper asks how LLMs react when retrieved evidence contradicts what they believe ("counter-memory") (p. 1). It first elicits each model's own answer and a supporting "parametric memory" passage on PopQA and StrategyQA. It then has ChatGPT write a coherent passage that supports a different answer, and keeps only pairs that pass entailment and consistency checks (Figure 1, §3, p. 3–5). It ends up with, for example, 7,947 PopQA and 1,245 StrategyQA examples for ChatGPT (Table 4, p. 5). When a coherent counter-memory passage is the only evidence, LLMs mostly accept it; entity-substitution evidence in the style of Longpre et al. (2021) is more often ignored (Figure 2, p. 6–7). When evidence for both sides is shown, models show confirmation bias. GPT-4's memorization ratio rises from 8.9% with no supporting passage to 50.3% with one supporting passage out of three (Table 6, PopQA, p. 8), and reaches 80% for the most popular questions (p. 8). Evidence order also matters: for Llama2-7B on PopQA the ratio is 33.3% when the parametric-memory passage comes first and 82.8% when the counter-memory passage comes first (Table 5, p. 8).

### Relevance to AmendRAG

- Motivation: an amended rule is "counter-memory" to an LLM that learned the old rule. The confirmation-bias result (models side with the passage they already believe when both old and new versions are retrieved) is exactly the risk in plain RAG over amendment histories, where old and new rule texts are both retrieved. This supports resolving versions deterministically before generation.
- The order-sensitivity result (Table 5) is relevant to the ordered-evidence long-context baseline. The paper's conflicts are about a single "true" fact; it does not consider conflicts that are both valid for different dates or cases, which is the thesis's setting.

### Checks

Citation confirmed: authors, year and venue (ICLR 2024) match; arXiv comment adds "Spotlight". Downloaded the ICLR proceedings PDF ("Published as a conference paper at ICLR 2024"). No issues.
