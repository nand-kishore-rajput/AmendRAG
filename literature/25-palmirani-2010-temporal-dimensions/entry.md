## 25. Temporal dimensions: Temporal Dimensions in Rules Modelling

| Field | Value |
|---|---|
| Authors | Monica Palmirani, Guido Governatori, Giuseppe Contissa |
| Year | 2010 |
| Venue | Legal Knowledge and Information Systems: JURIX 2010 (ed. R. Winkels), Frontiers in Artificial Intelligence and Applications vol. 223, IOS Press, pp. 159–162 (short paper) |
| Theme | Models of legal change and time |
| Type | peer-reviewed paper (4-page short paper) |
| Landing page | <https://doi.org/10.3233/978-1-60750-682-9-159> (resolves to <https://ebooks.iospress.nl/publication/6309>): checked 2026-12-13 with Playwright: HTTP 200, title, authors, pages 159–162 and FAIA vol. 223 match. Not open access at IOS Press (guest access shows the abstract only). |
| Downloaded from | <http://www.governatori.net/papers/2010/jurix2010dimensions.pdf> (author's copy, linked from <http://www.governatori.net/publications.html>) |
| File | `25-palmirani-2010-temporal-dimensions/temporal-dimensions.pdf` (4 pages) |
| Code / data | none found |
| Cite as | Palmirani, M., Governatori, G., & Contissa, G. (2010). Temporal dimensions in rules modelling. In R. Winkels (Ed.), *Legal Knowledge and Information Systems: JURIX 2010* (Frontiers in Artificial Intelligence and Applications, Vol. 223, pp. 159–162). IOS Press. https://doi.org/10.3233/978-1-60750-682-9-159 |

### Summary

The paper extends LKIF-Rules, the rule markup language of the ESTRELLA project, with a native model of legal time (p. 1). It argues that rule standards such as RIF, RuleML and LKIF-Rules let users define temporal predicates but have no built-in temporal model, and that the legal domain needs at least three time axes: time in force, time of efficacy and time of application, each an interval bounded by start and end events (p. 1, point b). The extension adds a `meta` block with `sources` (links from rule sentences to text fragments by URI), `events` (dated events) and `timesInfo` (intervals typed as `inforce`, `efficacy` or `application`, optionally with a duration), and attaches these time blocks separately to the rule, its head and its body sentences (pp. 2–3, Figs. 1–5). A worked example models the 2007 UK order that suspended Section 25 of the Terrorism Act 2006, so that a reasoner can answer "14 days" or "28 days" for the detention term depending on the date (p. 3, Figs. 5–6). There is no evaluation; future work points to non-monotonic reasoning about retroactivity, suspension and annulment (p. 4).

### Relevance to AmendRAG

- Positioning and vocabulary: it is a compact source for the distinction between when a provision is in force, when it is effective and when it applies, which maps onto the thesis's split between effective date and case anchor date (transitional applicability).
- It is a hand-written markup proposal with no extraction from text and no QA evaluation. The thesis automates the step from amendment text to time-stamped change events and evaluates it on questions.

### Checks

Proposal claim "Distinguishes a norm's time in force, its efficacy and its application": confirmed (p. 1, point b; `timeType` values `inforce`, `efficacy`, `application` on p. 2). Citation (authors, year, pages 159–162, IOS Press) confirmed against the IOS Press page. The academia.edu link from the proposal could not be opened: it shows a Cloudflare bot check (BLOCKED, <https://www.academia.edu/73798237/Temporal_Dimensions_in_Rules_Modelling>); a web search listing for that URL shows the same title and abstract, so it very likely points to this paper, but this was not verified on the page itself. The PDF was taken from the second author's website, not from academia.edu. The EUI Cadmus record gives a wrong DOI suffix (…-163); the correct DOI per IOS Press is 10.3233/978-1-60750-682-9-159. The author copy has a JURIX 2010 / IOS Press footer but no page numbers.
