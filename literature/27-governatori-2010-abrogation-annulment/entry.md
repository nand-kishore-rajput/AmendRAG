## 27. Abrogation and annulment: Changing Legal Systems: Legal Abrogations and Annulments in Defeasible Logic

| Field | Value |
|---|---|
| Authors | Guido Governatori, Antonino Rotolo |
| Year | 2010 |
| Venue | Logic Journal of the IGPL 18(1), pp. 157–194 (Oxford University Press) |
| Theme | Models of legal change and time |
| Type | peer-reviewed paper (journal article) |
| Landing page | <https://doi.org/10.1093/jigpal/jzp075>: checked 2026-12-13 with Playwright: BLOCKED (redirects to academic.oup.com, HTTP 403, Cloudflare "Just a moment…" page), so title and authors could not be confirmed on the publisher page. Volume 18(1), pages 157–194 and the DOI are confirmed by the first author's publication list (<http://www.governatori.net/publications.html>) and by DBLP (journals/igpl/GovernatoriR10, seen in search results; dblp.org itself returned a bot block). |
| Downloaded from | <http://www.governatori.net/papers/2010/igpl10normchange.pdf> (author's preprint, linked from the author's publication list) |
| File | `27-governatori-2010-abrogation-annulment/abrogation-annulment.pdf` (41 pages) |
| Code / data | none found |
| Cite as | Governatori, G., & Rotolo, A. (2010). Changing legal systems: Legal abrogations and annulments in defeasible logic. *Logic Journal of the IGPL, 18*(1), 157–194. https://doi.org/10.1093/jigpal/jzp075 |

### Summary

The paper asks how to represent two kinds of norm removal in Defeasible Logic: annulment, which works ex tunc and removes all of a norm's effects, and abrogation, which works ex nunc, so a case whose facts predate the abrogation can still be decided under the old norm (pp. 2–4). It first tries belief-set revision and base revision of defeasible theories and concludes that both capture these changes only partially and cannot express retroactivity (Section 3, pp. 6–17; conclusion p. 35). It then models a legal system as a time series of versions ("norm repositories") LS(t1), LS(t2), …, with two time-lines: an outer one across versions and an inner one within each version, so that retroactive changes are reasoned about "from the viewpoint" of the current version (Section 4, pp. 17–18, Fig. 1). A Temporal Defeasible Logic labels rules with validity and effectiveness times and supports meta-rules whose conclusions are rules (Section 5, pp. 19–29). Abrogation is modelled by replacing a rule's content with the empty rule from a given time, while annulment additionally blocks the persistence of derived conclusions across repositories, using auxiliary rules that mark direct and indirect effects as revoked (Section 6, pp. 29–34, Fig. 4, Example 5). The work is purely formal; there is no implementation or evaluation.

### Relevance to AmendRAG

- Method component and terminology: the two time-lines (version of the legal system vs. time within that version) and the ex nunc vs. ex tunc distinction give a formal basis for the thesis's repeal semantics and for answering by case anchor date: an abrogated rule still applies to facts dated before the abrogation (p. 3, p. 32).
- It notes that an annulment can itself be "subsequently undone" (p. 32) but does not model such reversals in detail; the thesis handles reversal (a later amendment restoring an earlier rule) operationally, through deterministic replay of extracted change events. The paper has no text extraction, retrieval or QA.

### Checks

The proposal's description ("formalises abrogation vs. annulment") is confirmed. Citation details (authors, Logic Journal of the IGPL 18(1):157–194, 2010, DOI 10.1093/jigpal/jzp075) agree with the author's list and DBLP. The downloaded file is the authors' preprint; its first page states "This is the preprint version of the article … accepted for publication in the Logic Journal of the IGLP [sic] © Oxford University Press, 2010" (p. 1), so its page numbers (1–41) differ from the journal's 157–194. Access: the publisher page is behind a Cloudflare check for automated browsers and is paywalled; use the university library via the DOI for the version of record.
