## 65. Open Legal Data: Towards an Open Platform for Legal Information

| Field | Value |
|---|---|
| Authors | Malte Ostendorff, Till Blume, Saskia Ostendorff (all Open Justice e.V., per the PDF) |
| Year | 2020 |
| Venue | Proceedings of the ACM/IEEE Joint Conference on Digital Libraries in 2020 (JCDL '20), Virtual Event, pp. 385–388, ACM, DOI 10.1145/3383583.3398616 (per Crossref); also arXiv:2005.13342v1 (comment: "Accepted at ACM/IEEE Joint Conference on Digital Libraries (JCDL) 2020") |
| Theme | Legal NLP and legal QA |
| Type | peer-reviewed paper (short paper, 4 pages) |
| Landing page | <https://arxiv.org/abs/2005.13342>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; arXiv metadata carries DOI 10.1145/3383583.3398616. ACM page <https://doi.org/10.1145/3383583.3398616> → dl.acm.org: BLOCKED (Cloudflare "Just a moment…", HTTP 403, checked 2026-12-14). JCDL pages and venue were verified through Crossref. |
| Downloaded from | <https://arxiv.org/pdf/2005.13342v1> (only version; the PDF footer calls it a "Preprint from https://ostendorff.org/pub/") |
| File | `65-ostendorff-2020-open-legal-data/open-legal-data.pdf` (4 pages) |
| Code / data | Opened 2026-12-13/14: <https://github.com/openlegaldata> (organisation; `oldp` platform code under the MIT License per its README; `legal-reference-extraction`; `oldp-toolkit`). <https://de.openlegaldata.io/> serves German laws and court decisions through a REST API and an MCP server. The site says its datasets are under the Open Database License (ODbL 1.0) and its code under MIT. Dumps are on Hugging Face, e.g. <https://huggingface.co/datasets/openlegaldata/court-decisions-germany> (German, 100K–1M rows, gated: you must accept conditions to access the files). The 2019 release (<https://openlegaldata.io/research/2019/02/19/court-decision-dataset.html>) has 100,000 decisions and 444,000 citations; its page states no licence. |
| Cite as | Ostendorff, M., Blume, T., & Ostendorff, S. (2020). Towards an open platform for legal information. In *Proceedings of the ACM/IEEE Joint Conference on Digital Libraries in 2020 (JCDL '20)* (pp. 385–388). ACM. https://doi.org/10.1145/3383583.3398616 |

### Summary

The short paper argues that legal information systems are mostly commercial, country-specific, closed-source, or do not provide the raw data. It presents Open Legal Data, an open-source platform (Django-based) that harvests, processes and serves German legal open data (p. 1; Fig. 1, p. 2). The sources are court collaborations, crawling of official federal sites (gesetze-im-internet.de for "the latest version of federal legislation", rechtsprechung-im-internet.de for federal decisions), EUR-Lex, legal blogs and Linked Open Data. Court decisions are de-duplicated via ECLI (p. 2). The processing pipeline does reference extraction (hybrid rule-based plus learned), German NER with spaCy and entity linking, and keyword and title generation (CF-IDF). Services include Elasticsearch full-text search, a recommender, an annotation environment and citation-network visualisation (pp. 3–4). As proof of concept, the authors implemented six technologies and generated metadata for "more than 250,000 German laws and court decisions" (abstract, p. 1). The paper has no quantitative evaluation.

### Relevance to AmendRAG

- Candidate data source: it offers free, machine-readable German federal laws and court decisions through an API, MCP server and Hugging Face dumps, licensed under ODbL. Its reference-extraction tool could help link amendment acts to the provisions they change.
- What it leaves open: the platform harvests "the latest version" of federal legislation (p. 2) and says nothing about historical versions, amendment acts or change histories. On its own it cannot supply amendment histories. The thesis would still need versioned sources, e.g. Bundesgesetzblatt amendment acts or dated consolidated versions, and would need to check whether Open Legal Data keeps old versions.

### Checks

- "JCDL 2020 (verify)": confirmed. JCDL '20, pp. 385–388, DOI 10.1145/3383583.3398616 (Crossref and the arXiv comment). The ACM page itself was blocked.
- "Note what data it offers and under what licence": in 2020 the paper offered laws and court decisions with extracted metadata (more than 250,000 documents), citations and NER, plus source code. The paper states no licence. Today the platform says its datasets are ODbL 1.0 and its code is MIT; the Hugging Face dumps are gated behind accepting conditions. ODbL is share-alike for databases, which matters if the thesis benchmark redistributes derived data. Historical law versions are not mentioned in the paper or on the home page; this is unverified.
