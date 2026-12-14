## 28. Temporal XML norms: Temporal Modelling and Management of Normative Documents in XML Format

| Field | Value |
|---|---|
| Authors | Fabio Grandi, Federica Mandreoli, Paolo Tiberio |
| Year | 2005 |
| Venue | Data & Knowledge Engineering 54(3), pp. 327–354 (Elsevier) |
| Theme | Models of legal change and time |
| Type | peer-reviewed paper (journal article) |
| Landing page | <https://doi.org/10.1016/j.datak.2004.11.002>: checked 2026-12-13 with Playwright: resolves to linkinghub.elsevier.com (HTTP 200), but ScienceDirect served an error page ("There was a problem providing the content you requested"), which blocks automated browsers, so the publisher page could not be read. Title, the three authors, volume 54(3) and the DOI are confirmed by the first author's publication list (<https://www-db.disi.unibo.it/people/fgrandi/papers/pubs.html>) and by DBLP (journals/dke/GrandiMT05, seen in search results; dblp.org returned a bot block). Pages 327–354 come from DBLP; the author's list has a typo ("pp. 327-254"). |
| Downloaded from | <https://www-db.disi.unibo.it/people/fgrandi/papers/DKE-TNorm.pdf> (author's preprint, linked from the author's publication list) |
| File | `28-grandi-2005-temporal-xml-norms/temporal-xml-norms.pdf` (33 pages) |
| Code / data | none found |
| Cite as | Grandi, F., Mandreoli, F., & Tiberio, P. (2005). Temporal modelling and management of normative documents in XML format. *Data & Knowledge Engineering, 54*(3), 327–354. https://doi.org/10.1016/j.datak.2004.11.002 |

### Summary

The paper presents a temporal XML data model for versioned Italian norms, built in an Italian research project on "the dynamics of norms in time" (pp. 2–3). It uses four time dimensions: publication time (fixed, global to the document), validity time (when a norm part is in force), efficacy time (when it can be applied to a case; an abrogated norm may keep efficacy for pending cases) and transaction time (when it is stored in the system) (pp. 4–5). Each version of an XML node is stamped with a temporal element in the three-dimensional space validity × efficacy × transaction, with inheritance constraints between parent and child nodes (pp. 5–9, Figs. 1–2). All modification types (abrogation, substitution, integration, prorogation, suspension) are mapped onto two lossless operators, `changeText` and `changeTime` (pp. 10–18, Figs. 6–7), and queries combine keywords with temporal constraints, returning reconstructed ("timesliced") versions (Section 4, pp. 18–20). A prototype on Oracle was tested on synthetic collections of 1,000 to 5,000 generated documents (24–120 MB); selection took 343 ms to 1.096 s on the smallest and 1.432 to 4.064 s on the largest set, temporal metadata columns made queries up to 127 times faster than plain XPath over the XML, and reconstructing a norm took about 1 second on average (pp. 23–25, Fig. 9). The authors note that tests on a real legal repository are future work (p. 29).

### Relevance to AmendRAG

- Method component and positioning: this is the classic database treatment of point-in-time reconstruction of consolidated norm text. Its example (a court today judging a 2001 act must use the version in force in 2001, p. 3) and its separation of validity and efficacy time are close to the thesis's case-anchor-date question. Its transaction time corresponds to the thesis's provenance of when a change was recorded.
- It assumes modifications are already structured (operator calls with paths and time parameters); it does not extract them from amendment text, has no notion of applicability scope beyond time, and is evaluated only for speed on synthetic data. The thesis adds LLM extraction of change events, scope conditions and QA evaluation.

### Checks

Authors: the full list is Fabio Grandi, Federica Mandreoli, Paolo Tiberio (three authors; the proposal's "verify the full author list" is now resolved, no further authors). The proposal's description "multi-dimensional time for versioned norms (publication, validity, efficacy, transaction)" is confirmed (abstract p. 1; definitions p. 4). Note that publication time is kept outside the versioning mechanism; versions are stamped only on validity, efficacy and transaction time (p. 5). The downloaded file is the authors' preprint ("Preprint submitted to Elsevier Science 9 July 2004", p. 1), so its page numbers (1–33) differ from the journal's 327–354. Access: the version of record is paywalled on ScienceDirect; use the university library via the DOI.
