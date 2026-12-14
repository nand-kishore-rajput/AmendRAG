## 32. Temporal glossary: The consensus glossary of temporal database concepts — February 1998 version

| Field | Value |
|---|---|
| Authors | Christian S. Jensen and Curtis E. Dyreson (editors); Michael Böhlen, James Clifford, Ramez Elmasri, Shashi K. Gadia, Fabio Grandi, Pat Hayes, Sushil Jajodia, Wolfgang Käfer, Nick Kline, Nikos Lorentzos, Yannis Mitsopoulos, Angelo Montanari, Daniel Nonen, Elisa Peressi, Barbara Pernici, John F. Roddick, Nandlal L. Sarda, Maria Rita Scalas, Arie Segev, Richard T. Snodgrass, Mike D. Soo, Abdullah Tansel, Paolo Tiberio, Gio Wiederhold |
| Year | 1998 |
| Venue | In O. Etzion, S. Jajodia & S. Sripada (Eds.), *Temporal Databases: Research and Practice*, LNCS 1399, pp. 367–405. Springer |
| Theme | Temporal data and provenance |
| Type | book chapter |
| Landing page | <https://doi.org/10.1007/BFb0053710>: checked 2026-12-13 with Playwright: HTTP 200, title, all 26 authors, book title and pages 367–405 match |
| Downloaded from | <https://www2.cs.arizona.edu/~rts/pubs/LNCS1399.pdf> (publication page of co-author Richard T. Snodgrass, University of Arizona) |
| File | `32-jensen-1998-temporal-glossary/temporal-glossary.pdf` (39 pages, scan of the Springer chapter) |
| Code / data | none |
| Cite as | Jensen, C. S., Dyreson, C. E. (Eds.), Böhlen, M., Clifford, J., Elmasri, R., Gadia, S. K., Grandi, F., Hayes, P., Jajodia, S., Käfer, W., Kline, N., Lorentzos, N., Mitsopoulos, Y., Montanari, A., Nonen, D., Peressi, E., Pernici, B., Roddick, J. F., Sarda, N. L., Scalas, M. R., Segev, A., Snodgrass, R. T., Soo, M. D., Tansel, A., Tiberio, P., & Wiederhold, G. (1998). The consensus glossary of temporal database concepts — February 1998 version. In O. Etzion, S. Jajodia, & S. Sripada (Eds.), *Temporal Databases: Research and Practice* (LNCS 1399, pp. 367–405). Springer. https://doi.org/10.1007/BFb0053710 |

### Summary

The glossary fixes agreed names and definitions for temporal database concepts; it grew out of a consensus effort started in 1992 and subsumes the versions in SIGMOD Record (September 1992, March 1994) (p. 367). Entries are grouped into concepts of general database interest, of general temporal database interest, and of specialized interest, and each entry gives a definition, earlier names and the reasons for the chosen name (pp. 367–368). *Valid time* is "the time when the fact is true in the modeled reality" and is usually supplied by the user (p. 370). *Transaction time* is the time when a fact is current in the database; it cannot extend into the future and past transaction times cannot be changed (p. 371). A *bitemporal relation* has exactly one valid time and one transaction time (p. 373), and the valid-timeslice and transaction-timeslice operators reduce a relation to the given times (pp. 379–380). It is a terminology document, so it reports no experiments.

### Relevance to AmendRAG

- Method component and terminology: an amendment's effective date maps to valid time, and its promulgation or recording date maps to transaction time, so the change-event store is a bitemporal relation. "State on a reference date" is a valid-timeslice; "what the corpus said as of date X" is a transaction-timeslice.
- What it leaves open: the glossary models when facts hold, not *to which cases* they apply. Transitional applicability (an anchor date such as a building's completion date that differs from the question date) and partial supersession need the thesis's scope model on top. "Relative time" (p. 382) is a useful term for rules whose validity depends on another fact's time.

### Checks

Used the glossary itself, not the Snodgrass (1999) book: a legal open copy exists on co-author Snodgrass's own page. Citation confirmed: LNCS 1399, pp. 367–405, Springer, 1998, DOI 10.1007/BFb0053710. The proposal's "Jensen, Dyreson, et al." is acceptable, but Jensen and Dyreson are named as *editors* of the glossary, followed by 24 contributors. The book editors (Etzion, Jajodia, Sripada) are missing from the given citation. DBLP files the chapter under a Dagstuhl seminar key ending in "97" (conf/dagstuhl/JensenDBCEGGHJKKLMMNPPRSSSSSTTW97, seen in search results, not opened); the chapter itself says 1998 (p. 367). The claim "valid time vs. transaction time, maps to effective date vs. recording date" is confirmed by the definitions (pp. 370–371). The scan's OCR garbles some names (e.g. "BShlen", "K~ifer"); names above are taken from the Springer landing page. Fallback not needed: Snodgrass's book PDF is also hosted at https://www2.cs.arizona.edu/~rts/tdbbook.pdf (served as a PDF on 2026-12-13, not downloaded).
