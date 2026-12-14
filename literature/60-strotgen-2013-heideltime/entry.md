## 60. HeidelTime: Multilingual and Cross-Domain Temporal Tagging

| Field | Value |
|---|---|
| Authors | Jannik Strötgen, Michael Gertz (Heidelberg University) |
| Year | 2013 (published online 8 May 2012) |
| Venue | Language Resources and Evaluation 47(2), 269–298 |
| Theme | LLM information extraction and structured output |
| Type | peer-reviewed journal article |
| Landing page | <https://doi.org/10.1007/s10579-012-9179-y> → <https://link.springer.com/article/10.1007/s10579-012-9179-y>: checked 2026-12-13 with Playwright: HTTP 200, title, authors, volume, issue and pages match |
| Downloaded from | <https://link.springer.com/content/pdf/10.1007/s10579-012-9179-y.pdf>. This is the publisher PDF, fetched 2026-12-14 through the University of Kaiserslautern library subscription. It is not open access; the authors' former self-archived copy now returns 404. |
| File | `60-strotgen-2013-heideltime/heideltime.pdf` (30 pages, licensed publisher copy) |
| Code / data | <https://github.com/HeidelTime/heideltime> (opened 2026-12-13; public repository with per-language `resources/`). The German WikiWarsDE corpus is public, according to the paper. |
| Cite as | Strötgen, J., & Gertz, M. (2013). Multilingual and cross-domain temporal tagging. *Language Resources and Evaluation, 47*(2), 269–298. https://doi.org/10.1007/s10579-012-9179-y |

Access: Springer subscription. The copy here came through the university library.

### Summary

The paper treats the extraction and normalisation of temporal expressions as a prerequisite for information extraction, question answering and summarisation. It reviews the challenges of temporal tagging across domains, annotated corpora and existing taggers. It then presents HeidelTime, a rule-based tagger whose code is kept strictly separate from its language resources (patterns, normalisation rules), so new languages are easy to add.

The authors developed resources for English and German. They also built the German WikiWarsDE corpus: 22 documents, 100,699 tokens and 2,240 temporal expressions (Table 2, p. 278). They evaluate HeidelTime across languages and domains (news, narratives and others), including the TempEval-2 competition.

Note: the result tables were not re-read for this entry, so no per-language scores are quoted.

### Relevance to AmendRAG

- A deterministic date normaliser for German. It can normalise German dates in amendment text, such as effective dates or "mit Wirkung vom …" and cut-off dates, before or alongside LLM change-event extraction. It can also cross-check the dates the LLM extracts.
- What it leaves open. It normalises date expressions but does not link a date to an operation or a scope. Relative legal references ("am Tag nach der Verkündung", or dates defined in another article) need document context that a tagger does not have. The thesis's change-event schema handles that.

### Checks

- The citation is confirmed: LRE 47(2), 269–298. It was published online in 2012, so some indexes list the year as 2012.
- "Temporal tagging of German dates" is confirmed. The paper states "we developed resources for English and German" and describes the public German corpus WikiWarsDE (pp. 270, 277–278).
