## 31. Allen intervals: Maintaining knowledge about temporal intervals

| Field | Value |
|---|---|
| Authors | James F. Allen |
| Year | 1983 (CACM, November 1983); the downloaded file is University of Rochester TR 86 (revised), October 1983 |
| Venue | Communications of the ACM 26(11), 832–843 |
| Theme | Temporal data and provenance |
| Type | peer-reviewed paper |
| Landing page | <https://doi.org/10.1145/182.358434>: checked 2026-12-13 with Playwright: HTTP 403, Cloudflare "Just a moment..." bot check on dl.acm.org (BLOCKED). Title, author, volume, issue and pages confirmed through Crossref metadata (api.crossref.org/works/10.1145/182.358434) instead |
| Downloaded from | <https://dl.acm.org/doi/pdf/10.1145/182.358434> (CACM version, ACM open archive; fetched 2026-12-14 in the interactive browser) and <https://urresearch.rochester.edu/fileDownloadForInstitutionalItem.action?itemId=10182&itemFileId=22361> (UR Research, University of Rochester institutional repository; link found through the Semantic Scholar open-access record) |
| File | `31-allen-1983-temporal-intervals/allen-1983-cacm.pdf` (12 pages, the published CACM article); also `temporal-intervals-tr86.pdf` (45 pages, the author's technical report) |
| Code / data | none found |
| Cite as | Allen, J. F. (1983). Maintaining knowledge about temporal intervals. *Communications of the ACM, 26*(11), 832–843. https://doi.org/10.1145/182.358434 |

### Summary

Allen argues that date lines and time instants cannot represent temporal knowledge that is imprecise or only relative (PDF p. 2, abstract). He takes the interval as the primitive and defines thirteen mutually exclusive relations between an ordered pair of intervals: before, meets, overlaps, starts, during, finishes, equals and their inverses (PDF p. 8). Known relations are stored in a network whose arcs carry sets of possible relations, and new facts are added by constraint propagation over a transitivity table. Each addition costs O(N) on average, but the network needs O(N²) space, and the algorithm only guarantees consistency of three-node subnetworks; full consistency checking is exponential (PDF pp. 11–12). Reference intervals group intervals into a hierarchy to limit propagation and space (Section V, PDF pp. 12–16).

### Relevance to AmendRAG

- Method component: the thirteen relations give a precise vocabulary for comparing validity periods of change events (an amendment's effective period *overlaps*, *meets* or is *during* another) and for matching a case's anchor date against transitional scopes.
- Allen's reasoning is qualitative and works with unknown dates. AmendRAG mostly has explicit dates, so a simpler point-and-interval comparison may be enough; the thesis can cite Allen for the vocabulary rather than the propagation algorithm.

### Checks

Citation confirmed against Crossref: single author James F. Allen, CACM 26(11), 832–843, November 1983. The claim "interval relations for validity periods and scopes" fits the paper (thirteen relations, PDF p. 8). Access: the ACM DL landing page and PDF (https://dl.acm.org/doi/pdf/10.1145/182.358434) returned HTTP 403 behind Cloudflare; the ACM DL itself should offer the PDF (pre-2001 ACM backfile) when opened in a normal browser. No PDF is hosted on Allen's own home page (cs.rochester.edu/u/james lists the paper without a link). The saved file is the Rochester technical report TR 86 (revised, October 1983), which says "To appear, Commun. of the ACM, 1984" on PDF p. 2; page numbers in this entry are PDF pages of that report, not CACM pages. The repository record page for the file could not be located (the itemId in the link does not map to a public view page). A third-party copy of the CACM version exists at cse.unl.edu (a course page, not the author's), which was not used.
- Update 2026-12-14: the published CACM PDF was fetched from the ACM DL with the interactive browser and added. Page references in this entry refer to the technical report unless they say otherwise.
