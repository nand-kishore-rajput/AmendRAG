## 46. TimeQA: A Dataset for Answering Time-Sensitive Questions

| Field | Value |
|---|---|
| Authors | Wenhu Chen, Xinyi Wang, William Yang Wang |
| Year | 2021 |
| Venue | NeurIPS 2021 Track on Datasets and Benchmarks (Proceedings of the NeurIPS Track on Datasets and Benchmarks, vol. 1, round 2) |
| Theme | Temporal QA and temporal reasoning |
| Type | peer-reviewed paper (benchmark) |
| Landing page | <https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/hash/1f0e3dad99908345f7439f8ffabdffc4-Abstract-round2.html>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match (the page metadata lists William Yang Wang twice, a proceedings-site glitch). Also checked <https://arxiv.org/abs/2108.06314> (HTTP 200, latest v5, 25 Oct 2021; comment "Accepted to NeurIPS21 (dataset track)") and <https://neurips.cc/virtual/2021/29880> (HTTP 200) |
| Downloaded from | <https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/file/1f0e3dad99908345f7439f8ffabdffc4-Paper-round2.pdf> |
| File | `46-chen-2021-timeqa/timeqa.pdf` (13 pages) |
| Code / data | <https://github.com/wenhuchen/Time-Sensitive-QA> (opened, HTTP 200: "Code and Data for NeurIPS2021 Paper") |
| Cite as | Chen, W., Wang, X., & Wang, W. Y. (2021). A dataset for answering time-sensitive questions. In *Proceedings of the Neural Information Processing Systems Track on Datasets and Benchmarks* (Vol. 1). https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/hash/1f0e3dad99908345f7439f8ffabdffc4-Abstract-round2.html |

### Summary

The paper builds TimeQA, a reading-comprehension dataset where the answer depends on a time specifier in the question ("in 2007", "between 1778 and 1781", "before 1778"). Time-evolving facts are mined from Wikidata (start, end and point-in-time qualifiers), aligned with Wikipedia pages, and checked by crowd workers; 41.6% of segments were revised, giving 5,060 facts, and 12% of fact segments are "[unanswerable]" (p. 4). Questions come from templates in an easy version (time specifier on a fact boundary) and a hard version (specifier inside a span, or before/after), about 20K questions each (Table 1, p. 5). The best model, FiD fine-tuned on NQ + TimeQA, reaches 60.5 EM on easy test and 46.8 EM on hard test, against human 89.0 and 87.0 EM (Table 2, p. 8). Only 66% of correct predictions stay correct when the time specifier is perturbed within the same span (p. 9).

### Relevance to AmendRAG

- Positioning and motivation: it shows that QA models fail when the answer depends on which time interval a reference date falls into, which is the core of reconstructing "the rule in force on date X".
- It covers facts that change by full replacement (one object per interval) in encyclopedic text. It does not model partial supersession, reversal, or transitional rules where the applicable version depends on a case anchor date, which the thesis addresses. Its "[unanswerable]" segments are a precedent for abstention when no state is known.

### Checks

Citation confirmed: authors, year and venue (NeurIPS 2021 Datasets and Benchmarks Track) match. The proposal gives no "why" text for this item. Downloaded the proceedings PDF rather than arXiv v5; I did not diff the two versions. The "46% vs 87%" figures in the abstract match Table 2 (FiD hard-test EM 46.8; human 87.0).
