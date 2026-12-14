## 80. Datasheets: Datasheets for Datasets

| Field | Value |
|---|---|
| Authors | Timnit Gebru, Jamie Morgenstern, Briana Vecchione, Jennifer Wortman Vaughan, Hanna Wallach, Hal Daumé III, Kate Crawford |
| Year | 2021 (arXiv v8; first draft March 2018) |
| Venue | Communications of the ACM 64(12), pp. 86–92 (December 2021); downloaded file is arXiv v8, which says "Published in CACM in December, 2021" |
| Theme | Synthetic benchmarks and data contamination |
| Type | peer-reviewed paper (journal article) |
| Landing page | <https://arxiv.org/abs/1803.09010>: checked 2026-12-13 with Playwright: HTTP 200, title and all seven authors match; latest version v8 (1 Dec 2021); comment "Published in CACM in December, 2021". The CACM DOI page <https://doi.org/10.1145/3458723> was BLOCKED (redirects to dl.acm.org, HTTP 403, Cloudflare "Just a moment…"); journal, volume 64, issue 12, pages 86–92 and authors were confirmed through the Crossref API instead. |
| Downloaded from | <https://arxiv.org/pdf/1803.09010v8> |
| File | `80-gebru-2021-datasheets/datasheets.pdf` (18 pages) |
| Code / data | none (the paper is a question template; an example datasheet for the Pang and Lee polarity dataset is in the appendix, pp. 14–18) |
| Cite as | Gebru, T., Morgenstern, J., Vecchione, B., Vaughan, J. W., Wallach, H., Daumé III, H., & Crawford, K. (2021). Datasheets for datasets. *Communications of the ACM, 64*(12), 86–92. https://doi.org/10.1145/3458723 |

### Summary

The paper proposes that every dataset ship with a "datasheet", by analogy with electronic components, documenting its motivation, composition, collection process, recommended uses and so on (pp. 1–2). The two target groups are dataset creators, who should reflect on assumptions, risks and implications, and dataset consumers, who need enough information to choose datasets and avoid misuse; a secondary aim is reproducibility (p. 2). The questions were refined over about two years through example datasheets, pilots with product teams at two large US technology companies, public feedback and a legal review; the authors state that creating a datasheet is deliberately not meant to be automated (pp. 3–4). The questions are grouped by lifecycle stage: motivation, composition, collection process, preprocessing/cleaning/labeling, uses, distribution and maintenance (Section 3, pp. 4–10). The paper reports adoption (e.g. pilots at Microsoft, Google and IBM; follow-up work such as model cards) and names challenges: adapting the questions to organisations, dynamic datasets (updated versions need updated datasheets), and the time cost (Section 4, pp. 10–11). There are no quantitative results.

### Relevance to AmendRAG

- Evaluation and release: the thesis releases a benchmark of under about 200 questions over natural and LLM-generated amendment histories. A datasheet structured by these seven sections is a ready template for documenting it: source laws and dates (composition), how synthetic histories were generated and by which model (collection process), the annotation and adjudication protocol (labeling), and intended and unsuitable uses.
- The paper does not cover synthetic data or contamination specifically. The thesis datasheet should add items for these: generator model and prompts, which items are synthetic, and the training-data cutoff dates of the evaluated models relative to the source texts (compare entry 79).

### Checks

Citation confirmed: Communications of the ACM 64(12), December 2021, pp. 86–92 (pages added via Crossref), DOI 10.1145/3458723. "Gebru, T., et al." expands to the seven authors above. The downloaded file is arXiv v8 (the latest), which is the CACM-era version but not the CACM typeset version; page numbers in this entry refer to the arXiv PDF. The ACM Digital Library page could not be opened by the checker (Cloudflare), so the CACM version itself was not inspected. No issues with the stated reason for inclusion.
