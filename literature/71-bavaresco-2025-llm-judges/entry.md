## 71. Judge-Bench: LLMs instead of Human Judges? A Large Scale Empirical Study across 20 NLP Evaluation Tasks

| Field | Value |
|---|---|
| Authors | Anna Bavaresco, Raffaella Bernardi, Leonardo Bertolazzi, Desmond Elliott, Raquel Fernández, Albert Gatt, Esam Ghaleb, Mario Giulianelli, Michael Hanna, Alexander Koller, André F. T. Martins, Philipp Mondorf, Vera Neplenbroek, Sandro Pezzelle, Barbara Plank, David Schlangen, Alessandro Suglia, Aditya K Surikuchi, Ece Takmaz, Alberto Testoni (alphabetical order, per the paper) |
| Year | 2025 |
| Venue | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (ACL 2025), Volume 2: Short Papers, pp. 238–255; preprint arXiv:2406.18403 (v3, 2 Jun 2025) |
| Theme | Attribution evaluation and LLM-as-judge |
| Type | peer-reviewed paper / benchmark |
| Landing page | <https://aclanthology.org/2025.acl-short.20/>: checked 2026-12-13 with Playwright: HTTP 200, title and 20 authors match. DOI 10.18653/v1/2025.acl-short.20. arXiv page <https://arxiv.org/abs/2406.18403> also HTTP 200. |
| Downloaded from | <https://aclanthology.org/2025.acl-short.20.pdf> |
| File | `71-bavaresco-2025-llm-judges/llm-judges.pdf` (18 pages) |
| Code / data | <https://github.com/dmg-illc/JUDGE-BENCH> (opened, HTTP 200) |
| Cite as | Bavaresco, A., Bernardi, R., Bertolazzi, L., Elliott, D., Fernández, R., Gatt, A., Ghaleb, E., Giulianelli, M., Hanna, M., Koller, A., Martins, A. F. T., Mondorf, P., Neplenbroek, V., Pezzelle, S., Plank, B., Schlangen, D., Suglia, A., Surikuchi, A. K., Takmaz, E., & Testoni, A. (2025). LLMs instead of human judges? A large scale empirical study across 20 NLP evaluation tasks. In *Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 2: Short Papers)* (pp. 238–255). Association for Computational Linguistics. https://doi.org/10.18653/v1/2025.acl-short.20 |

### Summary

The paper builds JUDGE-BENCH, 20 English (or English-paired) datasets with human annotations and over 70,000 test instances, and asks 11 open and proprietary LLMs to reproduce the human judgments using the original annotation instructions (p. 2–3). Agreement is Cohen's kappa for categorical and Spearman's rho for graded judgments. Averaged over datasets, the best models reach only kappa 0.28 (GPT-4o and Llama-3.1-70B) and rho 0.50 (GPT-4o), with large spread across datasets, from about 0.84 kappa on LLMBar-natural to negative values on DICES safety data (Table 1, p. 3). Models agree more with non-expert than expert annotators, and more on human-written than on model-generated text (Figures 2 and 4, p. 4–5). Chain-of-thought and few-shot prompting do not reliably help (p. 3, 5). The authors conclude that LLM judges must be validated against task-specific human judgments before use (p. 5).

### Relevance to AmendRAG

- Supports the thesis's choice of deterministic key-field scoring plus human review over an unvalidated LLM judge: agreement varies too much across tasks to assume it transfers to legal state questions.
- If the thesis uses an LLM judge at all (e.g. for free-text conditional answers), this paper is the argument for calibrating it against the human-reviewed subset and reporting kappa.
- Lower agreement with experts than with lay annotators is a warning for an expert domain such as amended statutes.

### Checks

- Venue ACL 2025: confirmed, and more precisely the Short Papers volume (Volume 2), pp. 238–255. The citation should say "short paper".
- Authors: confirmed, 20 authors, listed alphabetically.
- Version note: arXiv v1 (June 2024) had a stronger conclusion than the published one; the published abstract says LLMs "should be carefully validated against human judgments before being used as evaluators" (p. 1). Cite the ACL version.
