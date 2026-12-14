## 26. Norm modifications: Norm Modifications in Defeasible Logic

| Field | Value |
|---|---|
| Authors | Guido Governatori, Monica Palmirani, Régis Riveret, Antonino Rotolo, Giovanni Sartor |
| Year | 2005 |
| Venue | Legal Knowledge and Information Systems: JURIX 2005, the Eighteenth Annual Conference (eds. M.-F. Moens and P. Spyns), Frontiers in Artificial Intelligence and Applications vol. 134, IOS Press, pp. 13–22 |
| Theme | Models of legal change and time |
| Type | peer-reviewed paper |
| Landing page | <https://jurix.nl/pdf/j05-03.pdf>: checked 2026-12-13 with Playwright: HTTP 200, serves the PDF directly (JURIX Foundation site); title and all five authors match. No IOS Press DOI page was found for this volume. Pages 13–22 confirmed from the DBLP table of contents (<https://vldb.org/dblp/db/conf/jurix/jurix2005.html>, via WebFetch) and the first author's publication list (<http://www.governatori.net/publications.html>). |
| Downloaded from | <https://jurix.nl/pdf/j05-03.pdf> |
| File | `26-governatori-2005-norm-modifications/norm-modifications.pdf` (10 pages) |
| Code / data | none found |
| Cite as | Governatori, G., Palmirani, M., Riveret, R., Rotolo, A., & Sartor, G. (2005). Norm modifications in defeasible logic. In M.-F. Moens & P. Spyns (Eds.), *Legal Knowledge and Information Systems: JURIX 2005* (Frontiers in Artificial Intelligence and Applications, Vol. 134, pp. 13–22). IOS Press. |

### Summary

The paper builds a temporalised Defeasible Logic in which rules, literals and rule validity carry time stamps, written `(a:t ⇒ b:t′):t″`, where t″ is the time the rule is in force (p. 2). It sorts norm modifications into four categories: textual changes (repeal, replacement, integration, relocation), changes of scope (derogation, extension), temporal changes (to the dates of force, efficacy or application) and changes to the normative system (p. 1). It then formalises three of them as meta-rules that output rules: annulment (the rule is replaced by the empty rule, ex tunc), partial and total substitution, and derogation (pp. 4–5). Table 1 lists the basic conflicts between these modifications, which arise only when two modifications apply at the same instant (p. 6). Section 5 shows how retroactive annulment, substitution and derogation are handled by evaluating conclusions from a "viewpoint" time, which gives branching version chains (pp. 9–10). There is no implementation or evaluation.

### Relevance to AmendRAG

- Positioning and vocabulary: its split into textual, scope and temporal changes and its explicit treatment of partial substitution and derogation match the thesis's change-event operations (replace part of a rule, narrow its scope) and its notion of partial supersession.
- The viewpoint time (which version of the system one reasons from) versus the time a conclusion holds is the logical counterpart of the thesis's reference date versus case anchor date. The paper does not extract modifications from text and has no QA or retrieval component; the thesis fills that gap.

### Checks

Proposal claim "Splits norm modifications into changes of text, scope and time": partly confirmed. The paper names four categories, not three: textual changes, changes of scope, temporal changes and normative-system changes (p. 1), and it then formalises only substitution, derogation and annulment. Page numbers: the proposal gives none; the correct range is pp. 13–22 (DBLP and author's list). The jurix.nl PDF is a pre-publication copy: its header reads "Book Title / Book Editors / IOS Press, 2003" and pages are numbered 1–10, and it misspells the fourth author's first name as "Antonio" (correct: Antonino). The EUI Cadmus record wrongly lists the paper under JURIX 2006 (ed. van Engers) with year 2006; the correct volume is JURIX 2005 (eds. Moens and Spyns, FAIA 134).
