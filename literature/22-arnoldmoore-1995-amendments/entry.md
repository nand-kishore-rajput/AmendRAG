## 22. Arnold-Moore 1995: Automatically Processing Amendments to Legislation

| Field | Value |
|---|---|
| Authors | Timothy Arnold-Moore (Royal Melbourne Institute of Technology) |
| Year | 1995 |
| Venue | Proceedings of the 5th International Conference on Artificial Intelligence and Law (ICAIL '95), pp. 297–306, ACM |
| Theme | Legal consolidation |
| Type | peer-reviewed paper |
| Landing page | <https://dl.acm.org/doi/10.1145/222092.222264>: the headless browser was blocked by Cloudflare on 2026-12-13. On 2026-12-14 the interactive Playwright browser opened it: title, sole author and ICAIL '95 match. The proposal's ResearchGate link returns 403 and was not used. |
| Downloaded from | <https://dl.acm.org/doi/pdf/10.1145/222092.222264> (ACM "Free Access"; fetched in the interactive browser) |
| File | `22-arnoldmoore-1995-amendments/arnold-moore-1995.pdf` (10 pages) |
| Code / data | none |
| Cite as | Arnold-Moore, T. (1995). Automatically processing amendments to legislation. In *Proceedings of the 5th International Conference on Artificial Intelligence and Law (ICAIL '95)* (pp. 297–306). ACM. https://doi.org/10.1145/222092.222264 |

### Summary

The paper describes an Amendment Processing System (APS). It takes Australian Amending Acts encoded in SGML and produces a database holding every resulting version of the Principal Act (abstract, p. 297).

- Motivation (pp. 297–298). Lawyers need "the law as it was" on the date of the facts, not the current text. The paper's example is an accident on 1 June 1981. Manual consolidations were not reprinted after every amendment.
- Parser. A natural-language module built on an augmented transition network (ATN), written in NU-Prolog, parses each amending section into a *frame*. The frame records: the source element, the target element, the commencement time, the amendment type, the old text and which occurrence of it, the new text, and the text before and after it (p. 299). The frames then become database transactions that add new versions.
- Commencement. Section 4.3 (p. 302) treats commencement explicitly. A day is the smallest unit of time. Different elements can commence at different times. An amending Act can come into force after a later amendment to the same Act, and Australian legislation can be retrospective. In those cases the amendments must be applied to several versions, by undoing later changes and re-applying them.
- Evaluation (p. 305). Informal: 10 small federal Acts. After small extensions to the ATN for the first four amending Acts, all later ones were handled with one exception. That exception was an amending section whose wording depended on when another Act commenced.

### Relevance to AmendRAG

- Historical root of the change event. The thesis's change event (target, operation, effective date, source passage) closely matches Arnold-Moore's amendment frame (target, type, commencement time, source element, old and new text). The thesis should credit this lineage.
- Already raises hard cases from the thesis. It covers elements commencing at different times, out-of-order and retrospective commencement, and wording conditional on another Act's commencement. That last one is the case the parser failed on. It concerns *versions of text*, though. There is no applicability scope over cases, no transitional regimes that co-exist, and no question answering.

### Checks

The citation is confirmed on the ACM page and the PDF's first page. The DOI was missing from the proposal's citation: 10.1145/222092.222264. The proposal's general claim, that applying amendments to produce the in-force text is a decades-old task, is supported. The earlier version of this entry was written from secondary sources only and has been replaced with this full-text summary.
