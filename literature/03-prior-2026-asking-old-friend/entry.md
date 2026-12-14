## 03. Asking For An Old Friend: Diagnosing and Mitigating Temporal Failure Modes in LLM-based Statutory Question Answering

| Field | Value |
|---|---|
| Authors | Max Prior, Andreas Schultz, Matthias Grabmair |
| Year | 2026 |
| Venue | ICAIL 2026 (International Conference on Artificial Intelligence and Law, June 8–12, Singapore, ACM), per the PDF running header and the arXiv comment ("Accepted as full paper at ICAIL 2026. Nominated for the Best Paper Award") |
| Theme | Version- and time-aware RAG |
| Type | peer-reviewed paper (with benchmark) |
| Landing page | <https://arxiv.org/abs/2605.23497>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. v1 22 May 2026; v2 25 Sep 2026 |
| Downloaded from | <https://arxiv.org/pdf/2605.23497v2> |
| File | `03-prior-2026-asking-old-friend/asking-old-friend.pdf` (10 pages) |
| Code / data | <https://github.com/TUMLegalTech/temporal_bias> (opened 2026-12-13): `qa_set.xlsx` (the 312 QA pairs) and `Prompts/`. No LICENSE file and no licence in the sidebar, so reuse terms are unclear. The README says BauGB rows 19–35 duplicate rows 2–18 and that removing them leaves 295 distinct questions. Statute versions are not included; they come from buzer.de, a private site of unofficial consolidated versions. |
| Cite as | Prior, M., Schultz, A., & Grabmair, M. (2026). Asking for an old friend: Diagnosing and mitigating temporal failure modes in LLM-based statutory question answering. In *Proceedings of the International Conference on Artificial Intelligence and Law (ICAIL 2026)*. ACM. arXiv:2605.23497 |

### Summary

The paper studies two failure modes in German statutory QA: post-cutoff staleness and recency bias (p. 1). The authors built 312 questions (115 post-cutoff amendment, 113 pre-amendment, 84 multi-provision pre-amendment). Gemini 3 Pro Preview generated them from consolidated historical versions of six federal statutes taken from buzer.de (BGB, StPO, AO, EStG, BauGB, HGB). Legal experts (two senior law students and one qualified lawyer) accepted 312 of 697 generated pairs (pp. 3, 5). Two RAG variants (RAG-kNN and RAG-ToC) extract an "as-of" date from the question with a regex and filter to paragraph versions valid on that date (p. 6). Scoring uses Gemini 3 Flash as an LLM judge, validated against an expert on 192 answers (κ = 0.751, p. 8). On post-cutoff questions, both RAG variants score 0.78–0.88 against 0.08–0.11 for vanilla Claude Sonnet 3.7 on reasoning and version application (p. 6, Fig. 4). On multi-provision questions, the drop is significant only for ChatGPT-5.2 with RAG-kNN (0.73 → 0.60, p = 0.048; p. 8).

### Relevance to AmendRAG

- Directly relevant: German federal law (including the BauGB), fact-date anchoring, and a date-filtered RAG that matches the thesis's "date-filtered RAG" baseline. Its 312 questions are a candidate source of natural German items, but there is no licence and the statute texts are not included.
- What it leaves open: it relies on third-party consolidated versions and one regex-extracted date per question. It does not extract change events, handle transitional provisions or several anchor dates, or answer date-less questions conditionally. Its multi-provision result (some provisions old, some current) is the case the thesis's reconstruction targets.

### Checks

- "Extracts the fact date from the question and filters to the statute version valid on that date": confirmed (p. 6, Fig. 3: a regex extracts the as-of date and filters to paragraph versions valid in that period; an LLM identifies the statute). Removing the filter caused a "substantial drop" (p. 8, ablation on a subset, no numbers given).
- "Tested on 312 expert-validated German questions": confirmed (pp. 1, 5). The questions are LLM-generated and expert-filtered (312 of 697). The paper reports 39 near-duplicate pairs (p. 5); the repository README reports 17 exact duplicate rows (295 distinct).
- "Needs consolidated historical versions and assumes one date selects the regime": the first part is confirmed (p. 3: "we required historical, time-stamped consolidated versions", from buzer.de, because Germany has no official machine-readable historical consolidation). The second part is our inference from the design (one regex date filters all provisions), not a limitation the authors state.
- "The authors report a reasoning ceiling when provisions changed at different times": confirmed (p. 10: "a reasoning ceiling when models must synthesize multiple historical provisions that changed asynchronously"; also p. 8). They call the gap "modest", and it is statistically significant for only one model–method pair.
- Citation: authors and title match. No ACM DOI was found as of 2026-12-13. The judge is an LLM, which matters for comparisons (paper 08 criticises this).
