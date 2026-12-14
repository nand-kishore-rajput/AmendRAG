## 34. PROV-O: PROV-O: The PROV Ontology

| Field | Value |
|---|---|
| Authors | Editors: Timothy Lebo (Rensselaer Polytechnic Institute), Satya Sahoo (Case Western Reserve University), Deborah McGuinness (Rensselaer Polytechnic Institute). Contributors: Khalid Belhajjame, James Cheney, David Corsar, Daniel Garijo, Stian Soiland-Reyes, Stephan Zednik, Jun Zhao |
| Year | 2013 |
| Venue | W3C Recommendation, 30 April 2013 (W3C Provenance Working Group) |
| Theme | Temporal data and provenance |
| Type | standard |
| Landing page | <https://www.w3.org/TR/prov-o/>: checked 2026-12-13 with Playwright: HTTP 200, title "PROV-O: The PROV Ontology", "W3C Recommendation 30 April 2013", editors Lebo, Sahoo and McGuinness match. Dated version: <http://www.w3.org/TR/2013/REC-prov-o-20130430/>. |
| Downloaded from | <https://www.w3.org/TR/2013/REC-prov-o-20130430/> (rendered to PDF with the helper's `printpdf`; W3C publishes no PDF) |
| File | `34-lebo-2013-prov-o/prov-o.pdf` (60 pages, A4 print of the HTML) |
| Code / data | OWL file of the ontology at the namespace <http://www.w3.org/ns/prov#> (listed in the spec, p. 2; not opened) |
| Cite as | Lebo, T., Sahoo, S., & McGuinness, D. (Eds.). (2013). *PROV-O: The PROV Ontology* (W3C Recommendation, 30 April 2013). World Wide Web Consortium. https://www.w3.org/TR/2013/REC-prov-o-20130430/ |

### Summary

PROV-O is the OWL2 encoding of the W3C PROV Data Model for describing provenance (p. 2). Its terms fall into three groups: Starting Point terms, Expanded terms and Qualified terms (p. 3). The Starting Point classes are `prov:Entity` ("a physical, digital, conceptual, or other kind of thing with some fixed aspects"), `prov:Activity` ("something that occurs over a period of time and acts upon or with entities") and `prov:Agent`. They are linked by `prov:used`, `prov:wasGeneratedBy`, `prov:wasInformedBy`, `prov:wasDerivedFrom`, `prov:wasAssociatedWith`, `prov:wasAttributedTo` and `prov:actedOnBehalfOf`, and activities carry `prov:startedAtTime` and `prov:endedAtTime` (p. 3, Fig. 1). Expanded terms add subtypes of derivation (`prov:wasRevisionOf`, `prov:wasQuotedFrom`, `prov:hadPrimarySource`) and entity lifetimes (`prov:generatedAtTime`, `prov:invalidatedAtTime`, `prov:wasInvalidatedBy`) (pp. 5–6). Qualified terms such as `prov:Derivation` and `prov:Revision` let users attach details (time, activity, plan) to a relation (p. 3). As a specification it reports no experiments.

### Relevance to AmendRAG

- Method component: the thesis models provenance after PROV-O. Source documents map to `prov:Entity`, extraction and reconstruction runs to `prov:Activity`, the LLM and pipeline versions to `prov:Agent`, and each reconstructed claim can point to its source passage with `prov:wasDerivedFrom` / `prov:hadPrimarySource`. A new rule version maps to `prov:wasRevisionOf`, and a repeal to `prov:wasInvalidatedBy` with `prov:invalidatedAtTime`.
- PROV-O records when an entity was generated or invalidated, but it has no notion of legal validity, efficacy or applicability, or of a case anchor date. The thesis must add those as its own properties (compare entries 25 and 28).

### Checks

Editors confirmed: Timothy Lebo, Satya Sahoo, Deborah McGuinness (spec p. 1). Date and status (W3C Recommendation, 30 April 2013) confirmed. Proposal claim "Entity, activity and derivation as provenance terms": confirmed (`prov:Entity`, `prov:Activity` and `prov:wasDerivedFrom` are Starting Point terms, p. 3; the qualified class `prov:Derivation` also exists, p. 3). The spec notes there are errata, which may include normative corrections (p. 1); the errata were not checked. The PDF is a browser rendering, so page numbers refer to that file, not to an official pagination.
