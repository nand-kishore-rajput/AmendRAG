## 64. GerLayQA: Answering legal questions from laymen in German civil law system

| Field | Value |
|---|---|
| Authors | Marius Büttner, Ivan Habernal |
| Year | 2024 |
| Venue | Proceedings of the 18th Conference of the European Chapter of the Association for Computational Linguistics (EACL 2024), Volume 1: Long Papers, pp. 2015–2027, St. Julian's, Malta. ACL Anthology 2024.eacl-long.122 |
| Theme | Legal NLP and legal QA |
| Type | peer-reviewed paper (with dataset) |
| Landing page | <https://aclanthology.org/2024.eacl-long.122/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; DOI 10.18653/v1/2024.eacl-long.122, pp. 2015–2027 |
| Downloaded from | <https://aclanthology.org/2024.eacl-long.122.pdf> |
| File | `64-buttner-2024-gerlayqa/gerlayqa.pdf` (13 pages) |
| Code / data | <https://github.com/trusthlt/eacl24-german-legal-questions> (opened 2026-12-13): `data/` holds GerLayQA.json, BGB train/dev/eval splits, `bgb.json` (BGB paragraphs as the retrieval collection), StGB and ZPO QA files, and an extended `bgb_eval_qa.json`. The repository's LICENSE file is Apache-2.0. The README states no separate data licence. It says the authors "do not claim ownership or hold any copyrights over the data", that the data is "strictly for non-commercial, scientific research purposes", and that commercial use "is expressly prohibited". |
| Cite as | Büttner, M., & Habernal, I. (2024). Answering legal questions from laymen in German civil law system. In *Proceedings of the 18th Conference of the European Chapter of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 2015–2027). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.eacl-long.122 |

### Summary

The paper builds GerLayQA from the paid Q&A forum frage-einen-anwalt.de, where laypeople ask questions and lawyers answer (p. 2). More than 180,000 scraped items were filtered to answers that cite legal paragraphs and are rated at least 3/5, with questions up to 500 tokens. Because the data spans 2004–2023, the authors also "excluded answers that referred to outdated or modified laws", leaving 43,612 samples (p. 2). The released corpus is the BGB (Civil Code) subset, split 17,230 / 2,154 / 2,154 into train, validation and test; StGB and ZPO subsets are left for future work (p. 3, Table 1 p. 4). Paragraph retrieval is hard: at top-10, the best model, OpenAI text-embedding-ada-002, reaches recall 0.226 and MRR 0.146, against an oracle recall of 0.831 (Table 2, p. 5). For answer generation, GPT-3.5-turbo with the gold paragraphs scores ROUGE-L 0.1244 and BERTScore 0.6550, against 0.1078 and 0.6364 without them and an upper bound of 0.3747 and 0.7478 (Table 3, p. 7). The authors note that the gold answers come from one lawyer each and were not checked by a second lawyer. The team had no legal experts for the evaluation, and the results only cover the BGB (Limitations, pp. 9–10).

### Relevance to AmendRAG

- Dataset and positioning: one of the few German legal QA datasets, grounded in BGB paragraph citations. It could provide realistic German question phrasing or a retrieval sanity check. Its weak paragraph-retrieval scores support a structured, citation-based approach over plain dense retrieval.
- What it leaves open: it treats time as noise. Answers citing outdated or modified law were *removed* (p. 2) rather than modelled, and the BGB collection is a single unversioned snapshot. It has no notion of the law in force at a reference date, which is exactly what the thesis adds. Its removed "outdated law" items could even be a source of naturally time-dependent questions, if the raw data could be obtained, but its licence status would need checking.

### Checks

- "EACL 2024 (verify; find the ACL Anthology page)": confirmed (ACL Anthology 2024.eacl-long.122, Long Papers, pp. 2015–2027).
- "The dataset is called GerLayQA": confirmed. Note that the abstract says "21k", the introduction says 21,538 examples (p. 1), and Sec. 3 says the BGB subset has 21,540 samples (p. 3). The splits in Table 1 sum to 21,538.
- "Note its licence": the code repository is Apache-2.0. The data has no explicit licence: the README disclaims ownership of the scraped forum content and restricts use to non-commercial scientific research. Treat it as research-only, with unclear redistribution rights. Do not redistribute it as part of a thesis benchmark without checking the forum's terms.
