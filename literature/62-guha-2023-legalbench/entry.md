## 62. LegalBench: A Collaboratively Built Benchmark for Measuring Legal Reasoning in Large Language Models

| Field | Value |
|---|---|
| Authors | Neel Guha, Julian Nyarko, Daniel E. Ho, Christopher Ré, Adam Chilton, Aditya Narayana, Alex Chohlas-Wood, Austin Peters, Brandon Waldon, Daniel N. Rockmore, Diego Zambrano, Dmitry Talisman, Enam Hoque, Faiz Surani, Frank Fagan, Galit Sarfaty, Gregory M. Dickinson, Haggai Porat, Jason Hegland, Jessica Wu, Joe Nudell, Joel Niklaus, John Nay, Jonathan H. Choi, Kevin Tobia, Margaret Hagan, Megan Ma, Michael Livermore, Nikon Rasumov-Rahe, Nils Holzenberger, Noam Kolt, Peter Henderson, Sean Rehaag, Sharad Goel, Shang Gao, Spencer Williams, Sunny Gandhi, Tom Zur, Varun Iyer, Zehua Li (40 authors) |
| Year | 2023 |
| Venue | Advances in Neural Information Processing Systems 36 (NeurIPS 2023), Datasets and Benchmarks Track; also arXiv:2308.11462v1 |
| Theme | Legal NLP and legal QA |
| Type | benchmark (peer-reviewed) |
| Landing page | <https://arxiv.org/abs/2308.11462>: checked 2026-12-13 with Playwright: HTTP 200, title and 40 authors match. Proceedings page <https://proceedings.neurips.cc/paper_files/paper/2023/hash/89e44582fd28ddfea1ea4dcb0ebbf4b0-Abstract-Datasets_and_Benchmarks.html> (HTTP 200, checked 2026-12-14): same title, track "Datasets_and_Benchmarks", publication date 2023-12-15. It lists the 6th author as "Aditya K", not "Aditya Narayana". OpenReview showed a browser check and was not needed. |
| Downloaded from | <https://arxiv.org/pdf/2308.11462v1> (only version). The NeurIPS proceedings PDF is at <https://proceedings.neurips.cc/paper_files/paper/2023/file/89e44582fd28ddfea1ea4dcb0ebbf4b0-Paper-Datasets_and_Benchmarks.pdf> (not downloaded). |
| File | `62-guha-2023-legalbench/legalbench.pdf` (143 pages) |
| Code / data | <https://github.com/HazyResearch/legalbench> (opened 2026-12-13; 665 stars; tasks, evaluation code, CHANGELOG). <https://huggingface.co/datasets/nguha/legalbench> (opened 2026-12-13): 162 subsets, licence tag cc-by-4.0. Per-task licences vary: CC BY 4.0, CC BY-NC 4.0, CC BY-SA 4.0, CC BY-NC-SA 4.0, MIT and CC BY-NC 3.0 (Table 8, p. 34). |
| Cite as | Guha, N., Nyarko, J., Ho, D. E., Ré, C., Chilton, A., Narayana, A., Chohlas-Wood, A., Peters, A., Waldon, B., Rockmore, D. N., Zambrano, D., Talisman, D., Hoque, E., Surani, F., Fagan, F., Sarfaty, G., Dickinson, G. M., Porat, H., Hegland, J., … Li, Z. (2023). LegalBench: A collaboratively built benchmark for measuring legal reasoning in large language models. In *Advances in Neural Information Processing Systems 36 (NeurIPS 2023), Datasets and Benchmarks Track*. https://proceedings.neurips.cc/paper_files/paper/2023/hash/89e44582fd28ddfea1ea4dcb0ebbf4b0-Abstract-Datasets_and_Benchmarks.html |

### Summary

LegalBench is a legal reasoning benchmark of 162 tasks, built mostly by legal professionals who designed or contributed the tasks, plus restructured existing legal datasets (abstract, p. 1; p. 4). The tasks follow the IRAC framework lawyers use: issue-spotting, rule-recall, rule-application, rule-conclusion, plus interpretation and rhetorical understanding (Sec. 3, pp. 6–8). The authors evaluate 20 LLMs with few-shot prompts. GPT-4 leads in most categories (issue 82.9, rule-recall 59.2, conclusion 89.9, interpretation 75.2, rhetorical 79.4). Rule-recall is the weakest category for every model, e.g. GPT-3.5 at 46.3 and LLaMA-2-13B at 37.7 (Table 2, p. 14). Rule-application was graded by hand for the three largest models only: GPT-4 scores 82.2 correctness and 79.7 analysis, GPT-3.5 scores 58.5 and 44.2 (Table 3, p. 14). The authors list these limitations: no long-document tasks (statutory codes are named as an example), a skew towards US federal law, and no non-English tasks (App. B, p. 28).

### Relevance to AmendRAG

- Positioning and evaluation design: it is the reference benchmark for LLM legal reasoning. It shows that rule-recall (stating the right rule) is the weakest skill of LLMs, which motivates retrieving and reconstructing the applicable rule instead of relying on model memory. Its per-task licence table and datasheet (App. C–D) are a model for documenting the thesis benchmark.
- What it leaves open: tasks are short, English-language and mostly US law. None involves rule versions, amendment histories or an applicability date. Rule-recall treats the rule as fixed. The thesis targets exactly that missing temporal dimension, in German.

### Checks

- "NeurIPS 2023 Datasets and Benchmarks (verify)": confirmed on proceedings.neurips.cc (Datasets and Benchmarks track, NeurIPS 2023 = Advances in NeurIPS 36).
- Author list and year: confirmed (40 authors, 2023). The NeurIPS proceedings metadata gives "Aditya K" where arXiv and the PDF have "Aditya Narayana". The arXiv version is v1 only (143 pages, dated August 23, 2023 on p. 1). The proceedings version may differ in length.
