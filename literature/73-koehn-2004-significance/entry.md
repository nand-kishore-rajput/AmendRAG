## 73. Paired bootstrap: Statistical Significance Tests for Machine Translation Evaluation

| Field | Value |
|---|---|
| Authors | Philipp Koehn |
| Year | 2004 |
| Venue | Proceedings of the 2004 Conference on Empirical Methods in Natural Language Processing (EMNLP 2004), pp. 388–395, Barcelona |
| Theme | Significance, power and annotator agreement |
| Type | peer-reviewed paper |
| Landing page | <https://aclanthology.org/W04-3250/>: checked 2026-12-13 with Playwright: HTTP 200, title and author match. No DOI listed. |
| Downloaded from | <https://aclanthology.org/W04-3250.pdf> |
| File | `73-koehn-2004-significance/significance.pdf` (8 pages) |
| Code / data | none found |
| Cite as | Koehn, P. (2004). Statistical significance tests for machine translation evaluation. In *Proceedings of the 2004 Conference on Empirical Methods in Natural Language Processing* (pp. 388–395). Association for Computational Linguistics. https://aclanthology.org/W04-3250/ |

### Summary

BLEU is a corpus-level score, not a mean of per-sentence scores, so the usual t-based confidence interval does not apply (p. 5). Koehn proposes bootstrap resampling: draw test sets of the same size with replacement from the one test set (e.g. 1,000 times) and take the 2.5th and 97.5th percentiles as a 95% interval (p. 5–6). For comparing two systems, paired bootstrap resampling scores both systems on each resampled set and declares one better at 95% if it wins in at least 95% of samples (p. 6). Experiments use Europarl systems and split a 30,000-sentence test set into many smaller test sets. With 300 sentences, the 95% interval misses the near-true score in 3 of 100 sets (Figure 6, p. 6), and the stated significance levels are slightly conservative: conclusions at 90–94.9% are correct 95% of the time (Table 4, p. 7). Power depends on the true difference: for a 2.0 BLEU gap, 300-sentence sets yield a significant result 65% of the time; for a 0.5 BLEU gap only 12% (Table 3, p. 8). Koehn also shows that sentences drawn in consecutive blocks vary much more than "broad samples" drawn across the corpus, because neighbouring sentences are correlated (p. 3–4).

### Relevance to AmendRAG

- The origin of paired bootstrap resampling in NLP, which the thesis plans to use (at the family level) to compare its method with the baselines on the same questions.
- The point about correlated neighbouring sentences supports resampling whole document families rather than single questions.
- Table 3 shows that small test sets detect only large differences. With under 200 questions, the thesis should expect to detect only large gaps and should say so.

### Checks

- Venue EMNLP 2004 and URL: confirmed (pp. 388–395, July 2004).
- "Paired bootstrap resampling": confirmed (Section 6, p. 6).
- Note: Koehn resamples individual sentences; he does not propose cluster (block) resampling. The family-level variant is the thesis's own adaptation and should cite a cluster-bootstrap or clustered-SE source as well (see entry 75).
- The PDF has no proceedings header or page numbers; page numbers 388–395 come from the Anthology.
