## 77. Krippendorff's alpha: Computing Krippendorff's Alpha-Reliability

| Field | Value |
|---|---|
| Authors | Klaus Krippendorff |
| Year | 2011 (version dated 2011.1.25 on the title page; repository "date issued" 2011-01-25) |
| Venue | University of Pennsylvania ScholarlyCommons, Departmental Papers (ASC), Annenberg School for Communication, item 42 (not peer reviewed) |
| Theme | Significance, power and annotator agreement |
| Type | technical note / departmental working paper |
| Landing page | <https://repository.upenn.edu/asc_papers/43> (redirects to <https://repository.upenn.edu/items/034a6030-c584-4d14-9d3d-7b7e8d16df20>; permalink <https://repository.upenn.edu/handle/20.500.14332/2089>): checked 2026-12-13 with Playwright: HTTP 200, title and author match. Full record: dc.date.issued 2011-01-25, dc.date.submitted 2008-01-22, collection "Departmental Papers (ASC)", file `mwebreliability4.pdf` (355.92 KB). |
| Downloaded from | <https://repository.upenn.edu/bitstreams/0421f871-f005-4322-b06a-a66bec328e3b/download> (served from `https://repository.upenn.edu/server/api/core/bitstreams/0421f871-f005-4322-b06a-a66bec328e3b/content`) |
| File | `77-krippendorff-2011-alpha/alpha.pdf` (10 pages) |
| Code / data | none in the note itself; it points to Andrew Hayes's KALPHA SPSS/SAS macros at http://www.afhayes.com (p. 10; link not opened) |
| Cite as | Krippendorff, K. (2011). *Computing Krippendorff's alpha-reliability* (Departmental Papers, ASC, No. 43). University of Pennsylvania, Annenberg School for Communication. https://repository.upenn.edu/handle/20.500.14332/2089 |

### Summary

This short note shows step by step how to compute Krippendorff's alpha, defined as alpha = 1 − D_o/D_e, observed over expected disagreement (p. 1). Alpha is 1 for perfect agreement and 0 for chance-level agreement. It handles any number of observers, any number of categories, nominal, ordinal, interval, ratio (and circular and bipolar) metrics, missing data, and small or large samples (p. 1). The computation has four steps: a reliability data matrix, a coincidence matrix of value pairs within units, a metric difference function, and alpha (p. 2). Worked examples give alpha = 0.095 for binary data with two observers (p. 3) and 0.692 for nominal data with two observers (p. 4). One 4-observer data set with missing values gives 0.743 as nominal, 0.815 as ordinal, 0.849 as interval and 0.797 as ratio data (p. 4–8). A general form that bypasses coincidence matrices follows (p. 9). The note does not discuss acceptance thresholds or confidence intervals; it refers to Krippendorff (2004) and Hayes and Krippendorff (2007) for these (p. 10).

### Relevance to AmendRAG

- The computational reference for the agreement statistic of the thesis's second (human) review. Alpha fits because it allows more than two reviewers, missing ratings and ordinal scales (e.g. correct / partly correct / wrong).
- It should be cited together with Artstein & Poesio (entry 76) for interpretation (0.8 threshold) and with Hayes & Krippendorff (2007) for bootstrapped confidence intervals, which this note does not cover.

### Checks

- Official repository page and PDF: found (UPenn ScholarlyCommons, asc_papers/43; PDF from the repository bitstream).
- Year: 2011 confirmed for this version (title page "2011.1.25", repository date issued 2011-01-25). The record was first submitted in 2008, so earlier versions existed. A later revision with a literature update dated 2013.9.13 is reported on the Annenberg School site (<https://www.asc.upenn.edu/sites/default/files/2021-03/Computing%20Krippendorff%27s%20Alpha-Reliability.pdf>). That page was BLOCKED by a Cloudflare bot check on 2026-12-13, so the 2013 version was not verified or downloaded.
- Type: a departmental note, not peer reviewed. The citation as "departmental paper" is correct.
- Version label: the repository file name is `mwebreliability4.pdf`; the PDF itself has no version number. A "postprint" label mentioned elsewhere online was not visible in the record fields read here.
