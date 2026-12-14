## 04. DeepKnown: Version- and Scope-Aware Question Answering over Normative Documents: A Deployed System and an End-to-End Evaluation at Production Scale

| Field | Value |
|---|---|
| Authors | Liuyin Wang, Shuaipeng Jin, Jiwei Shi, Jensen Hsu (Beijing Caizhi Technology Co., Ltd.; Hsu also dknownAI) |
| Year | 2026 |
| Venue | preprint (arXiv). The PDF uses the AAAI template with a "Copyright © 2027, AAAI" line, but neither the PDF nor the arXiv comment ("9 pages, 1 figure, 3 tables") states an acceptance |
| Theme | Version- and time-aware RAG |
| Type | preprint (deployed system + benchmark) |
| Landing page | <https://arxiv.org/abs/2609.18769>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match (v1, 16 Sep 2026) |
| Downloaded from | <https://arxiv.org/pdf/2609.18769v1> |
| File | `04-wang-2026-deepknown/deepknown.pdf` (9 pages) |
| Code / data | <https://github.com/ASI2030/normative-qa-benchmark> (opened 2026-12-13): the 460-question Chinese benchmark (`data/questions.json`), the 200-question subset, per-question answers, scores and judge rationales for both systems, and the scripts `make_subset.py` and `reproduce_200.py`. Licence per README: question set and records CC BY 4.0, scripts MIT. The ~73,000-document corpus and the DeepKnown system are not released; DeepKnown is a commercial service (<https://yun.dknowc.cn/wlcb/dknowc-chat/>). |
| Cite as | Wang, L., Jin, S., Shi, J., & Hsu, J. (2026). *Version- and scope-aware question answering over normative documents: A deployed system and an end-to-end evaluation at production scale* (arXiv:2609.18769). arXiv. https://arxiv.org/abs/2609.18769 |

### Summary

The paper describes DeepKnown, a commercial QA system for Chinese normative documents (notices, implementing measures, service catalogues, fee schedules). It adds a "governance layer" between retrieval and generation (pp. 1–2). At ingestion, a model-assisted and human-reviewed step extracts typed fields: issuer, document number, promulgation and effective dates, type, version lineage, and scope along geography, time and regulated subject. Documents are segmented by article (p. 4). At query time, these fields act as hard predicates before ranking when extraction confidence is high enough; filters are relaxed one dimension at a time. The system generates only from the admissible evidence set, puts an inline citation on each assertion, and abstains and names the missing information when evidence is insufficient (pp. 2–5). On 200 stratified questions over about 73,000 candidate documents, DeepKnown scores 97.7 against 88.1 for Gemini File Search: a gap of +9.6 with a paired bootstrap 95% CI of [5.7, 13.8] (Table 1, p. 6). The gap is largest on partial-answer items (92.3 vs 73.1; Table 2, p. 7). The judge is GPT-5.5 plus a deterministic rule that scores empty or uncited answers 0 (p. 6).

### Relevance to AmendRAG

- Closest prior work, with substantial overlap: (1) version and scope are explicit, typed metadata extracted by a model at ingestion, not left to similarity ranking; (2) scope has a time axis as well as jurisdiction and subject; (3) source documents are kept whole and linked by version-lineage edges; (4) each claim carries a clause-level citation; (5) the system abstains on insufficient evidence; (6) the evaluation uses a benchmark of about 200 questions with a deterministic rule layer, an LLM judge and paired bootstrap CIs. The thesis must position against this explicitly.
- Where the thesis differs: DeepKnown's unit of change is a document version or a whole-document supersession ("relation edge"); it filters existing text and never composes a rule's content from partial amendments. Its target is mainly the *currently* effective version ("current effectiveness" is a benchmark convention, p. 5), with no case anchor date, transitional coexistence of old and new rules, or reversal handling. Underspecified questions lead to abstention, where the thesis gives conditional answers. Metadata extraction is human-reviewed, where the thesis aims for minimal manual indexing. It has no PROV-style provenance model, it reports no state accuracy, and its comparison is whole-system (model, index and template all differ), so the effect of governance is not isolated. The thesis can add the missing ablation: the same pipeline with and without reconstruction.

### Checks

- Name "DeepKnown": confirmed. The paper calls the governed system DeepKnown throughout (pp. 1, 3, 5–7); the title does not use the name. Citing it as "DeepKnown (Wang et al., 2026)" is fine.
- "Resolves version and scope by explicit rules before generation": confirmed (abstract; p. 4 "enforces them as predicates before ranking"). Nuance: predicates are hard only above an extraction-confidence threshold and otherwise only adjust ranking (p. 5), and filters are relaxed in a fixed order (p. 4).
- "Selects versions of text or whole documents": confirmed. Version-awareness means "whether a clause belongs to the currently effective version of a document rather than a superseded, expired, or repealed version" (p. 2). The filtering unit is article-segmented chunks that inherit document attributes (p. 4).
- "Does not report composing a rule from partial amendments": confirmed. The paper says free text "expresses partial supersession poorly" (p. 5), but its example (G-044) is whole-document succession: a 2023 guideline expired and a separate 2024 document governs. No composition of rule content is described or evaluated.
- Other: the 200 questions are a stratified sample of the 420 answerable items in a 460-item release (p. 5). Questions were built with AI assistance and reviewed by the business owner, not by independent annotators. Venue: no acceptance stated (AAAI-style copyright line only).
