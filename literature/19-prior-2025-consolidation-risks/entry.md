## 19. Prior et al. 2025: Risks and Limits of Automatic Consolidation of Statutes

| Field | Value |
|---|---|
| Authors | Max Prior, Adrian Hof, Niklas Wais, Matthias Grabmair |
| Year | 2025 |
| Venue | Proceedings of the Natural Legal Language Processing Workshop 2025 (NLLP 2025), pp. 396–407, ACL |
| Theme | Legal consolidation |
| Type | peer-reviewed paper (workshop) |
| Landing page | <https://aclanthology.org/2025.nllp-1.29/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match |
| Downloaded from | <https://aclanthology.org/2025.nllp-1.29.pdf> |
| File | `19-prior-2025-consolidation-risks/consolidation-risks.pdf` (12 pages) |
| Code / data | No code or dataset link in the paper or on the landing page. The raw input is the daily archive <https://github.com/QuantLaw/gesetze-im-internet> (opened 2026-12-13: public, BSD-3-Clause, snapshots kept as git tags, 2,185 tags). The 908-pair benchmark itself was not found online. |
| Cite as | Prior, M., Hof, A., Wais, N., & Grabmair, M. (2025). Risks and limits of automatic consolidation of statutes. In *Proceedings of the Natural Legal Language Processing Workshop 2025* (pp. 396–407). Association for Computational Linguistics. https://doi.org/10.18653/v1/2025.nllp-1.29 |

### Summary

The paper tests whether an LLM can produce consolidated German federal statutes by applying amending instructions to an earlier text. The authors built a dataset from daily snapshots of "Gesetze im Internet" (2019–2025). They removed duplicate versions and linked each change to its Federal Law Gazette amendment, using GPT-4.1 to extract the amendment text and the effective dates (pp. 3–4, Fig. 1). The result is 908 paragraph-level amendment–law pairs from 140 Gazette documents across four codes: BGB 177, StGB 162, HGB 254, EStG 315 (p. 4). They then applied the amendments with GPT-4.1-mini. Single amendments reached 50.33% exact match overall, ranging from 75.93% (StGB) to 30.16% (EStG), while BERTScore F1 was 0.978 (Table 1, p. 5). Over 117 multi-step chains with a mean length of 2.79, exact match fell to 20.51%, ranging from 55.56% (BGB) to 2.36% (EStG) (Table 2, p. 7). Legal experts reviewed 100 imperfect outputs: 12% had rights-critical (S4) errors, none had S5 errors, and 78% needed only trivial corrections (C0–C2) (Sec. 5.3, p. 6). The authors conclude that outputs must be treated as drafts that need human review.

### Relevance to AmendRAG

- Closest prior work on German federal law. It gives the thesis a direct "consolidate-then-retrieve" reference point and evidence that LLM text application compounds errors over amendment chains. This supports storing sources unchanged and reconstructing state deterministically from structured change events.
- It leaves open what the thesis addresses. It only produces text versions: no applicability scope, no case anchor dates and no question answering. Retroactive amendments were excluded (5 Gazettes) because the ground truth cannot reflect them (Sec. 4.2, p. 5). Partial supersession of conditional rules and transitional provisions are not modelled.

### Checks

- Claim "An LLM applying German amendments matched the reference text exactly for 50.3% of single amendments and 20.5% of chains": confirmed. The values are 50.33% (Table 1) and 20.51% (Table 2), with GPT-4.1-mini, at paragraph level, over 117 chains. Note that the reference text is the unofficial "Gesetze im Internet" consolidation, not an official ground truth (pp. 4–5).
- Claim "Paired daily consolidated snapshots with Federal Law Gazette amendments into 908 amendment and law pairs": confirmed. The snapshots are daily, 2019–2025, matched to Gazette entries (p. 3). The 908 pairs are paragraph-level comparisons drawn from 140 processed Gazettes; 148 were collected, and 8 were dropped (3 exceeded the context window, 5 were retroactive; Sec. 4.2, p. 5).
- Dataset availability (the thesis wants to reuse it): not public as far as can be verified. The paper gives no repository, data statement or licence for the 908-pair dataset; the ethics statement only says it uses publicly available Gazettes and official consolidations (p. 9). A web search found no release. The snapshot source (QuantLaw/gesetze-im-internet) is public under BSD-3-Clause; that licence covers the repository, and I did not verify the terms for the snapshot content. To reuse the benchmark, contact the authors (TUM, Grabmair group) or rebuild it from the QuantLaw archive.
- Citation metadata (authors, venue, pages 396–407, URL) matches. DOI: 10.18653/v1/2025.nllp-1.29.
