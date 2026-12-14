## 44. RRF: Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods

| Field | Value |
|---|---|
| Authors | Gordon V. Cormack, Charles L. A. Clarke, Stefan Büttcher |
| Year | 2009 |
| Venue | Proceedings of the 32nd International ACM SIGIR Conference on Research and Development in Information Retrieval (SIGIR '09), Boston, pp. 758–759 (short paper / poster, 2 pages) |
| Theme | Sparse, dense and hybrid retrieval |
| Type | peer-reviewed paper (2-page short paper) |
| Landing page | <https://doi.org/10.1145/1571941.1572114>: checked 2026-12-13 with Playwright: HTTP 403, Cloudflare "Just a moment..." bot check on dl.acm.org (BLOCKED). Title, three authors, proceedings title and pages 758–759 confirmed through Crossref (api.crossref.org/works/10.1145/1571941.1572114) |
| Downloaded from | <https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf> (first author's own home page at the University of Waterloo; the old URL plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf redirects there) |
| File | `44-cormack-2009-rrf/rrf.pdf` (2 pages, author's copy with the SIGIR'09 copyright block but no proceedings page numbers) |
| Code / data | none |
| Cite as | Cormack, G. V., Clarke, C. L. A., & Büttcher, S. (2009). Reciprocal rank fusion outperforms Condorcet and individual rank learning methods. In *Proceedings of the 32nd International ACM SIGIR Conference on Research and Development in Information Retrieval* (pp. 758–759). ACM. https://doi.org/10.1145/1571941.1572114 |

### Summary

The authors look for an unsupervised way to combine rankings from several retrieval systems (p. 1). Reciprocal Rank Fusion scores each document by the sum over input rankings of 1/(k + rank), with k = 60 fixed in a pilot study; the score uses only ranks, not the systems' raw scores (p. 1). In the pilot, MAP varies little for k between 10 and 100 (.2123–.2147), so the choice of k is not critical (Table 1, p. 2). On fused TREC submissions, RRF beats Condorcet Fuse on all four collections and the best individual run on three (e.g. TREC 5 MAP .3394 vs. .3165), while CombMNZ is slightly better on TREC 3 (.4381 vs. .4350) (Table 2, p. 2). On LETOR 3, fusing the baseline learning-to-rank runs gives MAP 0.6051, better than every individual method (p < .003), and CombMNZ is slightly higher (0.6107, p ≈ .2, not significant) (Table 3, p. 2).

### Relevance to AmendRAG

- Baseline component: RRF is the fusion method in the date-filtered hybrid (BM25 + dense) baseline. It needs no score calibration between BM25 and dense similarity, which is why it is the usual default; the thesis should report k = 60.
- What it leaves open: the evidence comes from fusing many (up to 30) ad hoc retrieval runs on TREC and LETOR, not from fusing two retrievers (sparse + dense) for QA. Like any fusion method it cannot fix a ranking where all inputs prefer a superseded version; date filtering must happen before or after fusion.

### Checks

Citation confirmed through Crossref and the PDF: three authors, SIGIR 2009, DOI 10.1145/1571941.1572114, pages 758–759. The proposal's reason ("the fusion method in the hybrid baseline") fits the paper. Access: ACM DL BLOCKED by Cloudflare for the helper; the copy used is the first author's self-hosted PDF. The PDF lists Büttcher's affiliation as "Google, Redmond, WA", while Crossref says "Google, Mountain View, CA"; this does not affect the citation.
