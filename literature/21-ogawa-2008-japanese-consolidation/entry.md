## 21. Ogawa et al. 2008: Automatic Consolidation of Japanese Statutes Based on Formalization of Amendment Sentences

| Field | Value |
|---|---|
| Authors | Yasuhiro Ogawa, Shintaro Inagaki, Katsuhiko Toyama (Nagoya University) |
| Year | 2008 |
| Venue | New Frontiers in Artificial Intelligence: JSAI 2007 Conference and Workshops, LNCS 4914, pp. 363–376, Springer |
| Theme | Legal consolidation and German amendment drafting |
| Type | peer-reviewed paper |
| Landing page | <https://doi.org/10.1007/978-3-540-78197-4_34>: checked 2026-12-13 with Playwright: HTTP 200, title, all three authors and pages 363–376 match |
| Downloaded from | <https://link.springer.com/content/pdf/10.1007/978-3-540-78197-4_34.pdf>. This is the publisher PDF, fetched 2026-12-14 through the University of Kaiserslautern library subscription. It is not open access. |
| File | `21-ogawa-2008-japanese-consolidation/japanese-consolidation.pdf` (14 pages, licensed publisher copy) |
| Code / data | none |
| Cite as | Ogawa, Y., Inagaki, S., & Toyama, K. (2008). Automatic consolidation of Japanese statutes based on formalization of amendment sentences. In *New Frontiers in Artificial Intelligence: JSAI 2007* (LNCS 4914, pp. 363–376). Springer. https://doi.org/10.1007/978-3-540-78197-4_34 |

Access: Springer subscription. The copy here came through the university library.

### Summary

The paper restores former versions of Japanese statutes by applying amendment acts to the original text one after another. For this it formalises Japanese amending clauses (abstract, p. 363).

- Corpus (pp. 365–367). 8,114 amendment sentences from 192 acts enacted in 2002 use only six main verbs: replace, add, delete, set, attach and shift. "Replace" is the most frequent at 52.0% (Table 1). An extraction tool recovers amendment sentences with 98.6% recall and 99.0% precision.
- Method. Every amendment clause matches one of sixteen regular expressions (Table 2). A matched clause becomes one of eleven *function forms* (Table 3), which a consolidator applies to an XML tree of the statute. Clauses are applied in order of the amendment acts' enforcement dates, then in their order of appearance.
- Experiment (Section 4, pp. 372–373). The first versions of 17 acts were consolidated with 1 to 16 amendment acts each: 965 clauses, giving 1,164 function forms. The result was compared with the current versions in an existing database: 4,332 of 4,355 leaf texts were identical. Of the 23 errors, 19 were typos in the source texts and only 2 were system errors (Table 5).

### Relevance to AmendRAG

- A small operation set. Amending instructions use a small, closed set of operations (replace, add, delete, renumber, attach, shift). That supports the thesis's constrained change-event operations. The German *Handbuch der Rechtsförmlichkeit* (entry 23) gives the German counterpart.
- What it leaves open. It produces consolidated *text*, ordered by enforcement date. It has no applicability scopes, no transitional regimes co-existing for different cases, and no QA. This is exactly the "consolidation is decades-old" prior work the proposal cites, and it fits the consolidate-then-retrieve baseline (B4).

### Checks

The citation in the proposal is confirmed (LNCS 4914, pp. 363–376). The DOI was missing: 10.1007/978-3-540-78197-4_34. The proposal's general claim, that applying amendments to produce the in-force text is a decades-old task, is supported.
