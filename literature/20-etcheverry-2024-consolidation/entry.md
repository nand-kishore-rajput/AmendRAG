## 20. Etcheverry et al. 2024: Algorithm for Automatic Legislative Text Consolidation

| Field | Value |
|---|---|
| Authors | Matias Etcheverry, Thibaud Real, Pauline Chavallard |
| Year | 2024 |
| Venue | Proceedings of the Natural Legal Language Processing Workshop 2024 (NLLP 2024), pp. 166–175, ACL. Also posted as arXiv:2501.16794v1 (28 Jan 2025). |
| Theme | Legal consolidation |
| Type | peer-reviewed paper (workshop) |
| Landing page | <https://aclanthology.org/2024.nllp-1.13/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match |
| Downloaded from | <https://aclanthology.org/2024.nllp-1.13.pdf> |
| File | `20-etcheverry-2024-consolidation/consolidation.pdf` (10 pages) |
| Code / data | Dataset: <https://huggingface.co/datasets/DoctrineAI/legal_consolidation> (link taken from the arXiv HTML footnote; checked via the HF API on 2026-12-13: public, not gated, French, licence "ludov.1.0" (presumably Etalab Licence Ouverte; LICENSE file not opened), last modified 2024-03-18). No code found. |
| Cite as | Etcheverry, M., Real, T., & Chavallard, P. (2024). Algorithm for automatic legislative text consolidation. In *Proceedings of the Natural Legal Language Processing Workshop 2024* (pp. 166–175). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.nllp-1.13 |

### Summary

The paper automates consolidation of French legislation, with a focus on the annual finance bill (PLF), which amends the General Tax Code. Each sample is a triplet (existing article, modification section, modified article) built from Légifrance links. Only articles modified once were kept, giving 3,124 triplets, and a curated subset of 1,784 (pp. 3–4, 6). The authors fine-tune 4-bit-quantised OpenLLaMA models with LoRA to generate the amended article directly. They compare this with a CamemBERT span-extraction baseline and with GPT-3.5 and GPT-4. On a harder test set drawn from the previous year's PLF, average word error was 36.2 for span extraction (single modifications only), 20.7 for OpenLLaMA-13b, 44.8 for GPT-3.5 and 9.41 for GPT-4 (Table 5, p. 7). In a live run on the 2024 finance bill (1,399 simple modifications to 606 articles), OpenLLaMA-13b could process only 49.8% of cases because of its context size, and 63.2% of those were correct. GPT-4 failed on 8.7% of cases (all involving tables) and was correct on 61.4% (pp. 7–8).

### Relevance to AmendRAG

- A second consolidation baseline from another civil-law system. Its three operation types (deletion, addition, substitution; p. 1) match the "streichen / einfügen / ersetzen" vocabulary of German amending instructions. It also offers a public, openly licensed triplet dataset that could be used for a cross-jurisdiction sanity check.
- It only rewrites article text, and only for articles amended once. It does not model effective dates, chains of amendments, applicability scope or question answering, all of which the thesis targets.

### Checks

No proposal claims were given for this item. The citation (authors, title, venue, pages 166–175, URL) matches the landing page. A later arXiv copy exists (2501.16794v1, 2025) whose comment field states the NLLP 2024 publication. Cite the ACL version. The dataset link is not visible in the PDF text (it is a hyperlink on "Link to dataset"); I took it from the arXiv HTML. The "ludov.1.0" licence identifier was read from the HF card metadata; I did not open the LICENSE file.
