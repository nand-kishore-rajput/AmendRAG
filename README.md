# AmendRAG

AmendRAG is a master's thesis project on question answering over amended documents. In a collection of laws or regulations that change through amendments, the rule that applies to a case is often written in no single place: a base text is changed piece by piece, and an older rule can stay valid for older cases while a newer rule covers later ones. The thesis asks how a retrieval-augmented system built on large language models can answer such questions correctly and cite the passages that establish the answer.

The repository holds the thesis proposal, the literature review and the documents that set the thesis focus. It has no code yet.

## Status

| Part | State |
|---|---|
| Thesis proposal | Written; updated with the literature findings on 2026-12-14. The supervisor's comments of late November 2026 are not yet applied |
| Literature review | 80 papers checked against their full text (2026-12-14) |
| Page-by-page paper summaries | Papers 01 to 20 |
| Thesis focus | Recommendation written (2026-12-15), to be discussed with the supervisor |
| Prototype and benchmark | Not started |

## Repository layout

| Path | Content |
|---|---|
| [`Docs/Scope-Aware Reconstruction …/`](Docs/Scope-Aware%20Reconstruction%20of%20Amended%20Requirements%20Partial%20Supersession%20and%20Transitional%20Applicability%20in%20Retrieval-Augmented%20Question%20Answering/Scope-Aware%20Reconstruction%20of%20Amended%20Requirements%3A%20Partial%20Supersession%20and%20Transitional%20Applicability%20in%20Retrieval-Augmented%20Question%20Answering.md) | Thesis proposal "Scope-Aware Reconstruction of Amended Requirements", exported from Docmost, with its pipeline figure |
| [`Docs/thesis-focus/report.md`](Docs/thesis-focus/report.md) | Recommended thesis focus after the supervisor's comments: date-conditional answers over amended public regulations, dataset, systems compared and benchmark size |
| [`Docs/thesis-focus/notes/`](Docs/thesis-focus/notes/) | Background notes for that recommendation: related work, public German amendment corpora, extraction accuracy, scope options |
| [`literature/README.md`](literature/README.md) | Literature review: 80 papers in 20 themes, how each was checked, and findings that affect the thesis |
| `literature/NN-author-year-name/` | One folder per paper: the PDF, `entry.md` (summary, relevance, checks) and `entry.bib` |
| [`literature/references.bib`](literature/references.bib) | All BibTeX records |
| [`literature/learning/`](literature/learning/) | Page-by-page summaries, one file per paper; each page section links to that page of the PDF |

## Licence

The repository's own text is under the Apache License 2.0 ([`LICENSE`](LICENSE)). The papers in `literature/` stay under their publishers' and authors' terms. The PDFs of papers 21, 29 and 60 are publisher copies obtained through the university library subscription (see `literature/README.md`).
