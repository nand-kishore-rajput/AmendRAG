## 35. Logic-LM: Empowering Large Language Models with Symbolic Solvers for Faithful Logical Reasoning

| Field | Value |
|---|---|
| Authors | Liangming Pan, Alon Albalak, Xinyi Wang, William Yang Wang (the Anthology lists "William Wang") |
| Year | 2023 |
| Venue | Findings of the Association for Computational Linguistics: EMNLP 2023, pp. 3806–3824 |
| Theme | Neuro-symbolic methods and rules as code |
| Type | Peer-reviewed paper |
| Landing page | <https://aclanthology.org/2023.findings-emnlp.248/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; DOI 10.18653/v1/2023.findings-emnlp.248. arXiv <https://arxiv.org/abs/2305.12295> (v2, 19 Oct 2023; comment "EMNLP 2023 (Findings, long paper)") also checked. |
| Downloaded from | <https://aclanthology.org/2023.findings-emnlp.248.pdf> |
| File | `35-pan-2023-logic-lm/logic-lm.pdf` (19 pages) |
| Code / data | <https://github.com/teacherpeterpan/Logic-LLM> (loads) |
| Cite as | Pan, L., Albalak, A., Wang, X., & Wang, W. Y. (2023). Logic-LM: Empowering large language models with symbolic solvers for faithful logical reasoning. In *Findings of the Association for Computational Linguistics: EMNLP 2023* (pp. 3806–3824). https://doi.org/10.18653/v1/2023.findings-emnlp.248 |

### Summary

Logic-LM splits logical reasoning into three stages: an LLM *problem formulator* translates the natural-language problem into a symbolic form with few-shot prompts; a deterministic *symbolic reasoner* solves it; a *result interpreter* maps the result back to an answer (Section 3). It uses four formalisms and solvers: logic programming (Pyke) for ProntoQA and ProofWriter, first-order logic (Prover9) for FOLIO, constraint satisfaction (python-constraint) for LogicalDeduction, and SAT/SMT (Z3) for AR-LSAT (Table 1). A *self-refiner* feeds solver error messages back to the LLM to fix non-executable formulas (Section 3.3). If the formula still cannot run, the system falls back to chain-of-thought (p. 7). With GPT-4, Logic-LM reaches 79.66 on ProofWriter (CoT 68.11), 78.92 on FOLIO (70.58), 87.63 on LogicalDeduction (75.25) and 43.04 on AR-LSAT (35.06), but 83.20 on ProntoQA, below CoT's 98.79 (Table 2, p. 7). Translation is the bottleneck on real-world problems: GPT-4 produces executable formulas for only 79.9% of FOLIO and 32.6% of AR-LSAT problems, but those that run are mostly correct (80.4% and 60.0% accuracy; Table 3).

### Relevance to AmendRAG

- Supports the design "the LLM extracts structure, symbolic code reasons". Logic-LM is the standard citation for this split and shows that faithfulness improves when inference is done by a solver rather than by the LLM.
- Supports schema validation with repair. The self-refiner (solver errors → LLM fix) parallels validating extracted change events against a schema and re-prompting on failure. Self-refinement raises GPT-4's executable rate on FOLIO from 79.9% to 85.8% and AR-LSAT from 32.6% to 39.8% (Table 3).
- Warning for the thesis. The extraction step decides the result: on real text, many formulas do not execute or are wrong, and the fallback to CoT hides this. The thesis should report extraction validity separately and abstain (not fall back) when extraction fails.
- Gap. Puzzle-style datasets with self-contained premises; no documents, retrieval, time or provenance.

### Checks

- Citation (authors, Findings of EMNLP 2023, arXiv:2305.12295): confirmed. ACL Anthology page found: 2023.findings-emnlp.248.
- The abstract's "39.2% over standard prompting and 18.4% over CoT" are *average relative* gains. The text on p. 7 says "With GPT-3.5 ... average improvement of 39.2%", but recomputing from Table 2 gives 39.2% and 18.4% only when averaging per-dataset relative gains over all three LLMs (ChatGPT 45.2% / 25.1%, GPT-3.5 47.5% / 19.6%, GPT-4 25.0% / 10.4%). Quote them as averages over three LLMs and five datasets, and note that the Table 2 results exclude self-refinement.
