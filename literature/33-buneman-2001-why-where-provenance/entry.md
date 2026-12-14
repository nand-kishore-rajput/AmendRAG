## 33. Why and where provenance: Why and Where: A Characterization of Data Provenance

| Field | Value |
|---|---|
| Authors | Peter Buneman, Sanjeev Khanna, Wang-Chiew Tan |
| Year | 2001 |
| Venue | Database Theory — ICDT 2001 (8th International Conference on Database Theory), LNCS 1973, pp. 316–330. Springer |
| Theme | Temporal data and provenance |
| Type | peer-reviewed paper |
| Landing page | <https://doi.org/10.1007/3-540-44503-X_20>: checked 2026-12-13 with Playwright: HTTP 200 (Springer Nature Link), title, authors, ICDT 2001 and pages 316–330 match. Note: Springer's metadata lists the third author as "Wang-Chiew, Tan" (given and family name swapped) |
| Downloaded from | <https://homepages.inf.ed.ac.uk/opb/papers/ICDT2001.pdf> (Peter Buneman's own publication list, University of Edinburgh) |
| File | `33-buneman-2001-why-where-provenance/why-where-provenance.pdf` (15 pages, authors' version with its own page numbers 1–15) |
| Code / data | none |
| Cite as | Buneman, P., Khanna, S., & Tan, W.-C. (2001). Why and where: A characterization of data provenance. In J. Van den Bussche & V. Vianu (Eds.), *Database Theory — ICDT 2001* (LNCS 1973, pp. 316–330). Springer. https://doi.org/10.1007/3-540-44503-X_20 |

### Summary

The paper asks which parts of a source database D contributed to a piece of data in a view Q(D) (p. 2). It separates *why-provenance*, the source data that influenced the existence of the output, from *where-provenance*, the locations in the source from which a value was copied (pp. 1–2). The authors use a deterministic, path-addressed tree model that covers relational and XML-like data, so every value has a location (pp. 3–5), and a query language (DQL) with a normal form and a strongly normalising rewrite system (Theorem 1, p. 7). Why-provenance is defined as a *witness basis*, which is invariant under equivalent query rewriting for well-defined queries (Theorems 2–3, pp. 10–11). Where-provenance is harder: constants hard-wired into a query and equivalent but differently written queries can give different answers (p. 12), so invariance is shown only for a restricted class of *traceable* queries (Definition 9 and Proposition 2, p. 14). The paper is theoretical and has no experiments.

### Relevance to AmendRAG

- Method component: the thesis's provenance for an answer is where-provenance in this sense: each reconstructed claim must point to the exact location (statute, section, sentence) of the source passage it was copied from, and each change event to the amending passage. Why-provenance corresponds to the set of change events that made the claim hold on the reference date.
- What it leaves open: the paper assumes data produced by a known database query; in AmendRAG the "query" includes LLM extraction, which is not a deterministic query, so the thesis must record the source passage explicitly (as PROV-O entities) rather than derive it syntactically. Its observation that where-provenance is fragile under rewriting supports storing provenance at extraction time.

### Checks

Citation confirmed: Buneman, Khanna & Tan, ICDT 2001, LNCS 1973, pp. 316–330, DOI 10.1007/3-540-44503-X_20. The claim "where-provenance of the source passages an answer cites" is confirmed as a fair use of the term (definition on pp. 1–2), with the caveat that the paper defines it for database queries, not for text passages or LLM outputs. The open copy is the authors' version from Buneman's Edinburgh page; the UPenn ScholarlyCommons record (https://repository.upenn.edu/cis_papers/210, HTTP 200) also lists the paper. Page numbers above are those of the authors' version (1–15), not LNCS pages. The PDF text layer is poorly encoded (ligatures and spaces broken), but the content is readable.
