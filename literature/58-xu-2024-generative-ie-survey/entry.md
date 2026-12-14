## 58. Generative IE survey: Large Language Models for Generative Information Extraction: A Survey

| Field | Value |
|---|---|
| Authors | Derong Xu, Wei Chen, Wenjun Peng, Chao Zhang, Tong Xu, Xiangyu Zhao, Xian Wu, Yefeng Zheng, Yang Wang, Enhong Chen |
| Year | 2024 (arXiv v3, 31 Oct 2024; journal version online 11 Nov 2024, issue Dec 2024) |
| Venue | Frontiers of Computer Science 18(6), article 186357 (Springer / Higher Education Press), DOI 10.1007/s11704-024-40555-y; also arXiv:2312.17617v3 |
| Theme | LLM information extraction and structured output |
| Type | survey |
| Landing page | <https://arxiv.org/abs/2312.17617>: checked 2026-12-13 with Playwright: HTTP 200, title and ten authors match. Journal page <https://link.springer.com/article/10.1007/s11704-024-40555-y> (HTTP 200): same title and authors, vol. 18, issue 6, article 186357. Crossref lists a CC BY 4.0 licence. |
| Downloaded from | <https://arxiv.org/pdf/2312.17617v3> |
| File | `58-xu-2024-generative-ie-survey/generative-ie-survey.pdf` (47 pages) |
| Code / data | <https://github.com/quqxui/Awesome-LLM4IE-Papers> (opened 2026-12-13): the paper list the survey calls its "LLM4IE repository" (p. 1). No code or data of its own. |
| Cite as | Xu, D., Chen, W., Peng, W., Zhang, C., Xu, T., Zhao, X., Wu, X., Zheng, Y., Wang, Y., & Chen, E. (2024). Large language models for generative information extraction: A survey. *Frontiers of Computer Science, 18*(6), 186357. https://doi.org/10.1007/s11704-024-40555-y |

### Summary

The survey reviews work that uses LLMs to *generate* structured output (entities, relations, events) instead of tagging spans (pp. 1–3). It organises the field in two taxonomies: IE subtasks (NER, RE, event extraction, universal IE) and techniques (supervised fine-tuning, few-shot and zero-shot prompting, data augmentation, constrained decoding), plus domain applications, legal among them (Fig. 2, p. 5; p. 16). Its comparison tables show that fine-tuned models still lead. On ACE05 event extraction, argument classification reaches 72.94 Micro-F1 for InstructUIE (SFT, Flan-T5-11B), against 36.0 zero-shot and 58.5 in-context for Code4Struct (Code-davinci-002) (Table 4, p. 9). The evaluation section reports that ChatGPT "mostly performs worse than BERT-based models in the standard IE setting" and still struggles with event extraction (Sec. 6, p. 18). Constrained decoding (grammar-constrained decoding, e.g. Geng et al.) is one technique for keeping output in a valid structure (Sec. 4.4, p. 15). Open problems include "misalignment of structured output" and long-context input (Sec. 7, p. 18).

### Relevance to AmendRAG

- Method background for the change-event extractor: it places "LLM extracts a typed event record (operation, scope, effective date, source passage)" within event extraction and universal IE. It gives the main design options (prompting vs. fine-tuning, code-style vs. natural-language schemas, constrained decoding) and evidence that zero-shot extraction of event arguments is weak without schema support.
- What it leaves open: it covers news and general benchmarks (ACE05 etc.). It has no amendment-style events, no temporal scoping of extracted facts, and no deterministic downstream use of the extracted records. Schema validation plus reconstruction in the thesis goes past extraction accuracy alone.

### Checks

- Venue "Frontiers of Computer Science (verify)": confirmed. FCS 18(6), article 186357, 2024, DOI 10.1007/s11704-024-40555-y (Springer page and Crossref). The arXiv comment says the FCS version can be cited.
- Authors and year: confirmed (10 authors, first author Derong Xu, with Xu and Chen as equal first authors). The arXiv v1 is from December 2023. The file is v3 (31 Oct 2024).
- No issues with the citation apart from completing it with volume, issue, article number and DOI.
