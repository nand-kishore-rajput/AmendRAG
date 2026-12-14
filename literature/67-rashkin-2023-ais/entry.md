## 67. AIS: Measuring Attribution in Natural Language Generation Models

| Field | Value |
|---|---|
| Authors | Hannah Rashkin, Vitaly Nikolaev, Matthew Lamm, Lora Aroyo, Michael Collins, Dipanjan Das, Slav Petrov, Gaurav Singh Tomar, Iulia Turc, David Reitter |
| Year | 2023 |
| Venue | Computational Linguistics 49(4), pp. 777–840 (MIT Press); earlier preprint arXiv:2112.12870 (v2, Aug 2022) |
| Theme | Attribution evaluation and LLM-as-judge |
| Type | peer-reviewed paper (journal article) |
| Landing page | <https://aclanthology.org/2023.cl-4.2/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. DOI 10.1162/coli_a_00486. arXiv page <https://arxiv.org/abs/2112.12870> also HTTP 200, same 10 authors. |
| Downloaded from | <https://aclanthology.org/2023.cl-4.2.pdf> |
| File | `67-rashkin-2023-ais/ais.pdf` (64 pages) |
| Code / data | <https://github.com/google-research-datasets/AIS> (annotation guidelines and annotated data; opened, HTTP 200) |
| Cite as | Rashkin, H., Nikolaev, V., Lamm, M., Aroyo, L., Collins, M., Das, D., Petrov, S., Tomar, G. S., Turc, I., & Reitter, D. (2023). Measuring attribution in natural language generation models. *Computational Linguistics, 49*(4), 777–840. https://doi.org/10.1162/coli_a_00486 |

### Summary

The article defines Attributable to Identified Sources (AIS): a generated sentence is AIS if its explicature (its meaning made explicit in context) is a standalone proposition and a generic hearer would affirm "According to P, s", with s read relative to a time t (Definition 8, PDF p. 10–11 / journal p. 786–787). It turns the definition into a two-stage human annotation: annotators first judge whether the output is interpretable without the source, then whether it is fully supported by the identified source; five annotators judge each example (PDF p. 13). The authors apply it to conversational QA (QReCC, WoW), summarisation (CNN/DM) and table-to-text (ToTTo), with 200 examples per model. A sanity check works as expected: on QReCC a fine-tuned T5 with evidence reaches 87–88% AIS on interpretable outputs, while the same model without the document reaches about 22–25% (Table 3, PDF p. 18). Inter-annotator Krippendorff's alpha on the AIS question ranges from 0.69 (CNN/DM) to 0.79 (WoW), while alpha on interpretability is as low as 0.46 for summarisation (Table 7, PDF p. 21). The authors note that n-gram or NLI models could serve as automatic AIS judges for extractive output, but leave this to future work (PDF p. 33).

### Relevance to AmendRAG

- Gives the formal yardstick for the thesis's provenance measure: a cited passage counts only if, "according to" it, the claim holds. The definition already ties interpretation to a time t, which fits claims that hold only on a reference date.
- AIS asks only whether the cited source supports the claim. It does not ask whether that source is still in force or applies to the case's anchor date. The thesis must add a validity and scope check on top of AIS; a superseded passage can be perfectly "attributable".
- The agreement methods and numbers (Krippendorff's alpha per question type, Table 7) are a reference point for the thesis's second-review agreement.

### Checks

- Venue Computational Linguistics 49(4): confirmed (pp. 777–840, published December 2023, DOI 10.1162/coli_a_00486). The peer-reviewed version is open access (CC BY-NC-ND 4.0) on the ACL Anthology and was downloaded instead of arXiv.
- Author list: confirmed, 10 authors.
- "Evaluating whether cited passages support claims (provenance correctness)": confirmed. Note that AIS is a human-annotation framework; it does not provide an automatic metric (discussed only as future work, PDF p. 33).
- Version note: the arXiv preprint (v2, 2 Aug 2022) predates the journal revision (received 17 Mar 2023, accepted 10 May 2023, PDF p. 1); cite the journal version.
