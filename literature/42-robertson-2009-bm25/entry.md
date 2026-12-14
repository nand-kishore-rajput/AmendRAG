## 42. BM25: The Probabilistic Relevance Framework: BM25 and Beyond

| Field | Value |
|---|---|
| Authors | Stephen Robertson, Hugo Zaragoza |
| Year | 2009 |
| Venue | Foundations and Trends in Information Retrieval 3(4), 333–389 (as printed on p. 333 of the PDF) |
| Theme | Sparse, dense and hybrid retrieval |
| Type | survey (peer-reviewed monograph) |
| Landing page | <https://doi.org/10.1561/1500000019>: checked 2026-12-13 with Playwright: HTTP 403, redirects to www.emerald.com (the FnT journals are now on Emerald) and shows a Cloudflare "Just a moment..." bot check (BLOCKED). nowpublishers.com/article/Details/INR-019 redirects to the same blocked page. Title and authors confirmed through Crossref and the PDF itself |
| Downloaded from | <https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf> (first author Stephen Robertson's own staff site at City, University of London) |
| File | `42-robertson-2009-bm25/bm25.pdf` (59 pages; publisher-typeset version with the FnTIR header "Vol. 3, No. 4 (2009) 333–389", DOI 10.1561/1500000019) |
| Code / data | none (the monograph lists open-source implementations in Section 3.9, p. 369) |
| Cite as | Robertson, S., & Zaragoza, H. (2009). The probabilistic relevance framework: BM25 and beyond. *Foundations and Trends in Information Retrieval, 3*(4), 333–389. https://doi.org/10.1561/1500000019 |

### Summary

The monograph presents the Probabilistic Relevance Framework (PRF), the 1970s–80s probabilistic model of retrieval that led to BM25 and BM25F (abstract, p. 333). Starting from the Probability Ranking Principle (p. 337), it derives the binary independence model and relevance feedback, then the eliteness model, in which a term's contribution *saturates* as term frequency grows (pp. 352–358). Adding soft document-length normalisation gives the classic BM25 term weight, tf / (k1((1−b) + b·dl/avdl) + tf) × w_RSJ (Equations 3.12–3.15, pp. 359–360). The model gives no guidance on k1 and b; experiments suggest 0.5 < b < 0.8 and 1.2 < k1 < 2 work well in many settings (p. 360). BM25F extends the model to documents with several fields or streams (Section 3.6, p. 361), and later sections cover non-textual features and parameter optimisation (Sections 3.7, 5).

### Relevance to AmendRAG

- Baseline component: BM25 is the sparse half of the date-filtered hybrid (BM25 + dense) baseline. This is the reference that defines the scoring function and its k1 and b parameters, which the thesis should report.
- What it leaves open: BM25 ranks by term overlap and has no notion of time or validity; any date filtering has to be added outside the model. BM25F's per-field weighting (p. 361) could matter for statutes, where section titles and body text carry different weight.

### Checks

Citation confirmed against the PDF: FnTIR Vol. 3, No. 4 (2009), pp. 333–389, DOI 10.1561/1500000019. Discrepancy: the current Crossref record (publisher now Emerald) gives volume 4, issue 1–2, pages 1–174 and a 17 Sep 2009 date; this conflicts with the printed header and looks like a metadata error after the move to Emerald, so cite 3(4), 333–389. Access: the publisher page is BLOCKED by a Cloudflare check; the copy used is the first author's self-hosted PDF of the typeset version. The file name "foundations_bm25_review.pdf" suggests a review copy, but its header, DOI and page numbering (333–389) match the published version; I did not compare it line by line with the publisher PDF.
