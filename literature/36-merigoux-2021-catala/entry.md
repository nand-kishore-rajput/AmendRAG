## 36. Catala: A Programming Language for the Law

| Field | Value |
|---|---|
| Authors | Denis Merigoux, Nicolas Chataing, Jonathan Protzenko |
| Year | 2021 |
| Venue | Proceedings of the ACM on Programming Languages 5 (ICFP), Article 77, 29 pp. (article number from a search result quoting the HAL record; the ACM page was blocked, see Checks) |
| Theme | Neuro-symbolic methods and rules as code |
| Type | Peer-reviewed paper (journal-published conference paper) |
| Landing page | <https://arxiv.org/abs/2103.03198>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; links DOI 10.1145/3473582. 🚫 BLOCKED: <https://doi.org/10.1145/3473582> → dl.acm.org showed a Cloudflare "Just a moment..." page (HTTP 403). HAL (hal.inria.fr/hal-03159939) and DBLP were blocked by an Anubis bot check. Microsoft Research page <https://www.microsoft.com/en-us/research/publication/catala-a-programming-language-for-the-law/> loads and says "ICFP 2021, July 2021". |
| Downloaded from | <https://arxiv.org/pdf/2103.03198v2> |
| File | `36-merigoux-2021-catala/catala.pdf` (29 pages, arXiv v2 of 2 Jul 2021) |
| Code / data | <https://github.com/CatalaLang/catala> (loads; compiler); artifact <https://doi.org/10.5281/zenodo.4775161> (loads; Zenodo, v1.0.0, 20 May 2021) |
| Cite as | Merigoux, D., Chataing, N., & Protzenko, J. (2021). Catala: A programming language for the law. *Proceedings of the ACM on Programming Languages, 5*(ICFP), Article 77. https://doi.org/10.1145/3473582 |

### Summary

Catala is a domain-specific language for turning statutes that are "algorithms in disguise" (tax, benefits) into executable code, written as literate programs next to the legal text (Sections 1, 3). Its core is *prioritized default logic*: statutes state a general case first and exceptions later, so a variable can have a default definition plus any tree of exceptions, including exceptions to exceptions (Sections 2.7, 3.4). If two definitions apply at run time and neither is marked as an exception to the other, execution aborts with a conflict error; "any violation of that rule indicates either programmer error, or a fatal flaw in the law" (p. 10). Definitions can appear in any order, like statutory cross-references, and the compiler orders them. The compiler goes Catala → scope language → default calculus → lambda calculus with exceptions, and the last step is proven correct in F* (Section 4). Case studies: US IRC Section 121 formalized up to (b)(4), about 15% of the section in ~350 lines (Section 6.2); the full French family benefits computation in ~1,500 lines covering 27 articles, which matched the official simulator and revealed a missing overseas-territory rule (Art. L755-12) in OpenFisca, later fixed (Section 6.3). In a small study with 18 law students, 2 of the 7 who said they could certify the code found a deliberately planted bug (pp. 23–25).

How Catala handles exceptions and legal change over time (the question on the list).
- Exceptions: yes, centrally. The `exception` keyword gives a definition higher priority than the one it overrides; conditions use `under condition … consequence`. Backpatching ("paragraph (1) shall be applied by substituting $500,000 for $250,000") is modelled as an exception to the original definition (Sections 2.3, 3.4).
- Time inside a rule: partly. Dates and durations are built-in types, and date conditions such as "the 5-year period ending on the date of the sale" are encoded as ordinary inputs (Sections 2.1, 3.1). Paragraph (4)'s "requirements met immediately before such date of death" is modelled by re-running a scope in a different context (Section 2.6).
- Amendments and versions over time: not handled in this paper. Legal change is named only as motivation ("laws are, over time, amended, revoked and modified", p. 1) and as background for family benefits, which "have been regularly amended" and use "a coefficient updated each year" (p. 25). The paper describes no mechanism for multiple versions of a provision, effective dates, transitional provisions or choosing the version that applies to a case date. (Later Catala releases may have added such features; I did not check them.)

### Relevance to AmendRAG

- Rules-as-code reference. It shows legal text with exceptions becoming executable rules, by hand, with lawyer–programmer pair programming. The thesis instead extracts structure automatically with an LLM and keeps the rules as data (change events), not code.
- Default/exception logic maps onto partial supersession. An amendment that changes one condition of a rule behaves like an exception or override of part of a definition. Catala's conflict error (two applicable definitions without priority) is a useful model for when the thesis's reconstruction should abstain rather than guess.
- Gap. No versioning across amendments, no case anchor date, no retrieval or provenance to source passages beyond literate co-location of text and code.

### Checks

- Citation (authors, 2021, PACMPL 5 ICFP, arXiv:2103.03198): confirmed from the arXiv page (DOI 10.1145/3473582) and the Microsoft Research page (ICFP 2021). Article number 77 (pp. 77:1–29) comes from a web-search result quoting the HAL record; I could not open ACM, HAL or DBLP to confirm it.
- BLOCKED: <https://doi.org/10.1145/3473582> (ACM DL, Cloudflare). The publisher's open-access PDF (<https://dl.acm.org/doi/pdf/10.1145/3473582>) was also blocked; arXiv v2 (2 Jul 2021) was used instead. arXiv v2 carries no PACMPL header, so page layout and minor wording may differ from the published version.
- "Note how Catala handles exceptions and legal change over time": exceptions confirmed as the core feature; change over time not addressed in this paper (see above).
