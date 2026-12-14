## 11. LawInForce-eCFR: When the Correct Law Still Fails: A Diagnostic Benchmark for Law-in-Force Retrieval in Versioned Legal RAG

| Field | Value |
|---|---|
| Authors | Yuchen Yao, Yiran Hu, Kaixiang Zhang, Yixin Su, Jiani Ge, Yun Liu (Tsinghua University) |
| Year | 2026 |
| Venue | Proceedings of IJCNLP-AACL 2026 (15th IJCNLP and 5th AACL), Volume 1: Long Papers, pp. 879–893 |
| Theme | Benchmarks |
| Type | peer-reviewed paper (benchmark) |
| Landing page | <https://aclanthology.org/2026.aacl-long.42/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; DOI 10.18653/2026.aacl-long.42 (from page metadata) |
| Downloaded from | <https://aclanthology.org/2026.aacl-long.42.pdf> |
| File | `11-yao-2026-law-in-force/law-in-force.pdf` (15 pages) |
| Code / data | none found. App. A (p. 12) describes "released QA records" and an 805-row `amendment_pairs.csv`, but neither the paper nor the Anthology page gives a link, and a web search found no repository (2026-12-13). The source (eCFR/GovInfo) is public-domain US federal text. The paper itself is CC BY 4.0 (Anthology). |
| Cite as | Yao, Y., Hu, Y., Zhang, K., Su, Y., Ge, J., & Liu, Y. (2026). When the correct law still fails: A diagnostic benchmark for law-in-force retrieval in versioned legal RAG. In *Proceedings of the 15th International Joint Conference on Natural Language Processing and the 5th Conference of the Asia-Pacific Chapter of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 879–893). Association for Computational Linguistics. https://aclanthology.org/2026.aacl-long.42/ |

### Summary

The paper defines law-in-force retrieval as retrieving evidence that matches the authority, is valid at the operative date (`valid_from ≤ t < valid_to`) and supports the answer (Sec. 2, pp. 1–2). LawInForce-eCFR is mined from real eCFR/CFR amendments in which a single numeric threshold changed. A fact value placed between the old and new thresholds makes the yes/no answer flip with the operative date. The result is 805 human-validated amendment pairs (two annotators, 95.28% agreement) and 3,220 questions (old/new date × cited/uncited) (Sec. 3, Tables 1–2, pp. 3–4). AuthorityFirst-RAG (authority identification → temporal scoping → section-first, rule-aware ranking) raises Recall@1 on a 644-instance test split from 2.80% (BM25 with date filter) to 30.90%; a tool-using LLM agent reaches 15.0% R@1 against 23.0% on a 100-item subset (Table 4, pp. 6–7). Generation gains are small: average accuracy is 50.5% with BM25-date-filter evidence, 52.1% with AuthorityFirst and 53.8% with gold evidence; the best model reaches 63.3% with gold evidence (Table 5, p. 7).

### Relevance to AmendRAG

- Baselines and benchmark design: it is a ready "date-filtered BM25" baseline and shows that date filtering alone gives poor top-1 ranking. The controlled answer-flip construction (same facts, different operative dates) is a model for the thesis's controlled amendment histories and key-field scoring. It also reports an agentic retriever doing worse than a pipeline.
- What it leaves open: one numeric change per pair, consolidated version texts, and no partial supersession across clauses, reversal or scope. Transition clauses and retroactivity are explicitly excluded (Sec. 2.4, Sec. 10). Those are the thesis's target phenomena.

### Checks

- "Built from 805 amendment pairs of US federal regulations (eCFR)": confirmed (abstract; Table 1, p. 3). The 805 pairs are human-validated and restricted to clean numeric-threshold changes; they yield 3,220 QA instances.
- "Retrieving the law in force and applying it are both bottlenecks": confirmed. The paper calls this a "dual bottleneck" (abstract; Sec. 6.2 and 7.3), and gold evidence gives only 53.8% average accuracy (Table 5, p. 7).
- Citation: correct (AACL-IJCNLP 2026 long, pp. 879–893). The Anthology page lists the second author as "Yiran HU". The dataset's public availability could not be verified.
