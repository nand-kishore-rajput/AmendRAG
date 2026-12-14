## 79. Contamination position paper: NLP Evaluation in trouble: On the Need to Measure LLM Data Contamination for each Benchmark

| Field | Value |
|---|---|
| Authors | Oscar Sainz, Jon Ander Campos, Iker García-Ferrero, Julen Etxaniz, Oier Lopez de Lacalle, Eneko Agirre |
| Year | 2023 |
| Venue | Findings of the Association for Computational Linguistics: EMNLP 2023, pp. 10776–10787 |
| Theme | Synthetic benchmarks and data contamination |
| Type | peer-reviewed paper (position paper, Findings) |
| Landing page | <https://aclanthology.org/2023.findings-emnlp.722/>: checked 2026-12-13 with Playwright: HTTP 200, title and all six authors match (the Anthology lists the second author as "Jon Campos"; the PDF and arXiv give "Jon Ander Campos"), Findings of EMNLP 2023, pages 10776–10787, DOI 10.18653/v1/2023.findings-emnlp.722. arXiv page <https://arxiv.org/abs/2310.18018> also checked (HTTP 200, same title and authors, only v1, 27 Oct 2023). |
| Downloaded from | <https://aclanthology.org/2023.findings-emnlp.722.pdf> |
| File | `79-sainz-2023-contamination/contamination.pdf` (12 pages) |
| Code / data | LM Contamination Index (registry of contamination evidence, cited on p. 1): <https://hitz-zentroa.github.io/lm-contamination/> (opened 2026-12-14: HTTP 200, "LM Contamination Index") |
| Cite as | Sainz, O., Campos, J. A., García-Ferrero, I., Etxaniz, J., Lopez de Lacalle, O., & Agirre, E. (2023). NLP evaluation in trouble: On the need to measure LLM data contamination for each benchmark. In *Findings of the Association for Computational Linguistics: EMNLP 2023* (pp. 10776–10787). Association for Computational Linguistics. https://doi.org/10.18653/v1/2023.findings-emnlp.722 |

### Summary

This position paper argues that benchmark evaluation of LLMs is compromised when a model has seen a benchmark during training, which overestimates its performance and can lead to wrong scientific conclusions (abstract, p. 1). It defines three types of contamination: guideline contamination (the annotation guidelines were seen), raw-text contamination (the unannotated source text was seen, e.g. Wikipedia-based datasets) and annotation contamination (labels were seen; exposure of the test split invalidates the experiment, exposure of train or dev splits invalidates zero- and few-shot claims) (Section 3, pp. 2–3). Contamination can enter at pre-training, at instruction tuning (including distillation from closed models) and after deployment through user inputs (Section 4, p. 3). For open models it proposes measuring benchmark overlap with the pre-training data; for closed models it proposes using memorisation, defining the degree of contamination as the share of benchmark examples that the model regenerates when prompted with the preceding examples (Section 5, p. 4). Appendix A shows ChatGPT, WizardCoder and GitHub Copilot reproducing the first lines of the CoNLL-2003 training split (pp. 11–12, Figs. 1–3). The paper ends with a call for detection tools, a public registry, and checks during peer review (Section 6, pp. 4–5); it has no quantitative experiments.

### Relevance to AmendRAG

- Motivation and evaluation design: German federal law is public and widely crawled, so the natural part of the benchmark risks raw-text contamination in this paper's sense: the model may know the current consolidated text or the amendment history and answer without retrieval. This supports the thesis's LLM-generated controlled amendment histories, and reporting results separately for natural and synthetic subsets.
- The paper gives a usable check: a memorisation probe (prompt with preceding text, see if the model completes the provision or a past version), plus a closed-book baseline. It does not address time-dependent knowledge, where a contaminated model may also be biased towards the current version of a law, not the version valid at the case anchor date; the thesis has to handle that itself.

### Checks

Venue: the proposal's "Findings of EMNLP 2023 (verify)" is confirmed (ACL Anthology 2023.findings-emnlp.722, pp. 10776–10787). Authors: "Sainz, O., et al." expands to the six authors above. The arXiv version (2310.18018) has only v1; the ACL Anthology version was downloaded as the version of record. No issues with the stated reason for inclusion.
