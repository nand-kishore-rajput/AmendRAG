## 61. Legal NLP survey: Natural Language Processing in the Legal Domain

| Field | Value |
|---|---|
| Authors | Dirk Hartung, Daniel Martin Katz, Michael J. Bommarito, Lauritz Gerlach, Abhik Jana, Jerrold Soh (v2; Hartung and Katz share first authorship, per a footnote on p. 1) |
| Year | 2026 (arXiv v2, 11 May 2026); v1 dated 23 Feb 2023 |
| Venue | preprint (arXiv); no venue in the arXiv comment or journal reference. v2 reads like an anonymised submission draft. |
| Theme | Legal NLP and legal QA |
| Type | survey (preprint) |
| Landing page | <https://arxiv.org/abs/2302.12039>: checked 2026-12-13 with Playwright: HTTP 200, title matches. Author list differs from the citation: v2 lists Hartung first and adds Jerrold Soh. <https://arxiv.org/abs/2302.12039v1> (HTTP 200) lists Daniel Martin Katz, Dirk Hartung, Lauritz Gerlach, Abhik Jana, Michael J. Bommarito II, matching the citation given. |
| Downloaded from | <https://arxiv.org/pdf/2302.12039v2> |
| File | `61-hartung-2026-legal-nlp/legal-nlp.pdf` (15 pages) |
| Code / data | Not opened. The paper's dataset link is a Google Drive folder for reviewers (p. 2), which Sec. 10 (p. 11) says holds full-text PDFs to be treated as confidential, "only for peer review purposes". The final Zenodo/GitHub links are hidden for anonymisation. |
| Cite as | Hartung, D., Katz, D. M., Bommarito, M. J., Gerlach, L., Jana, A., & Soh, J. (2026). *Natural language processing in the legal domain* (arXiv:2302.12039v2). arXiv. https://doi.org/10.48550/arXiv.2302.12039. For v1: Katz, D. M., Hartung, D., Gerlach, L., Jana, A., & Bommarito, M. J., II (2023). |

### Summary

The paper surveys Legal NLP through a hand-curated corpus of technical papers published 2013–2024. The papers come from 21 publication outlets, search-engine queries and snowball sampling, screened by legally trained assistants. The final dataset has 932 papers (p. 2). Volume grew about sevenfold between 2013 and 2024 and doubles roughly every three years; more than a third of the corpus dates from after 2022 (p. 2, Fig. 1). Papers are labelled with an engineering-task taxonomy of seven categories, which includes "Legal Question Answering" under Information Retrieval and "Event Extraction" under Information Extraction (Table 1, p. 3). Since 2023 more than half of the papers span several categories (p. 4). English accounts for 54% of papers, Chinese for 10%, and German, French, Portuguese, Japanese and Italian for 3–5% each (pp. 6–7). Papers with no usable replication resources (Class I) fell from 92% in 2013 to 20% in 2022, and fully documented code plus data (Class III) rose from 4% to 46.1% (p. 9).

### Relevance to AmendRAG

- Positioning and motivation: a broad map of the field that places legal QA and legal IE as established tasks. It shows that German is a minor language in legal NLP (3–5%), which supports building a German amendment benchmark. Its reproducibility trend supports releasing the thesis's data and code.
- What it leaves open: it is bibliometric and does not discuss amendments, temporal validity of rules, or versioned legal corpora as a task. The thesis's problem does not appear as a category in its taxonomy.

### Checks

- "Verify the author order: the arXiv metadata may list Hartung first": confirmed. The latest version (v2, 11 May 2026) lists Hartung, Katz, Bommarito, Gerlach, Jana, Soh, with Hartung and Katz as equal first authors. v1 (2023) lists Katz, Hartung, Gerlach, Jana, Bommarito II, which matches the proposal's citation exactly. Either cite v1 as given, or update to v2's six authors, the year 2026, and Hartung first. The folder slug keeps "katz-2023" as assigned.
- Content changed between versions: the v1 abstract describes "more than six hundred" papers "over the past decade". v2 has 932 papers covering 2013–2024 (p. 2).
- Venue: none found. v2 contains anonymisation placeholders ("[Citation removed to avoid de-anonymization]", p. 2), which suggests it is under review somewhere.
