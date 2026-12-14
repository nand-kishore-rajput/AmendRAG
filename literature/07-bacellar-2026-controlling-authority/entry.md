## 07. CAR: Controlling Authority Retrieval: A Missing Retrieval Objective for Authority-Governed Knowledge

| Field | Value |
|---|---|
| Authors | Andre Bacellar (no affiliation given) |
| Year | 2026 |
| Venue | preprint (arXiv), v3, 28 Apr 2026 |
| Theme | Version- and time-aware RAG |
| Type | preprint (theory + benchmarks) |
| Landing page | <https://arxiv.org/abs/2604.14488>: checked 2026-12-13 with Playwright: HTTP 200, title and author match |
| Downloaded from | <https://arxiv.org/pdf/2604.14488v3> |
| File | `07-bacellar-2026-controlling-authority/controlling-authority.pdf` (22 pages) |
| Code / data | <https://github.com/andremir/car-retrieval> (opened 2026-12-13): MIT licence (repo-wide; no separate data licence). Datasets: FinSuperQA (1,000 synthetic SEC-compliance examples), GHSA security advisories (159 pairs), SCOTUS overruling pairs (122 pairs, 244 opinions), FDA drug recalls (500 pairs), plus a scorer and reference implementations. |
| Cite as | Bacellar, A. (2026). *Controlling authority retrieval: A missing retrieval objective for authority-governed knowledge* (arXiv:2604.14488v3). arXiv. https://arxiv.org/abs/2604.14488 |

### Summary

The paper formalises Controlling Authority Retrieval (CAR). In authority-governed corpora, a later document can formally void an earlier one while being semantically distant from it. The retrieval target is the "active frontier" of the authority closure of the query's anchor documents, not the most similar document (pp. 1–3). Theorem 4 gives the necessary and sufficient conditions for Temporal Compliance Accuracy (TCA) = 1: the retrieved set must include the whole active frontier, and every superseded document in it must be accompanied by a superseder (p. 5). Theorem 1 shows that TCA and Recall@k can decouple. A two-stage pipeline (a dense or BM25 anchor, then an entity-indexed probe for later same-scope documents, optionally with a rule-based supersession graph) raises TCA@5 from 0.270 to 0.975 on GHSA, from 0.172 to 0.926 on SCOTUS and from 0.064 to 0.774 on FDA (Table 13, p. 17). In a GPT-4o-mini test, dense RAG asserts "not patched" for 39% of queries where a patch exists; the two-stage pipeline cuts this to 16% (p. 2).

### Relevance to AmendRAG

- Positioning and evaluation ideas: it shows formally why similarity retrieval misses superseding amendments, and TCA's "no ignored superseder" condition is a useful retrieval-side check for the thesis's evidence sets.
- What it leaves open: supersession is whole-document (A voids B), judged at the current state, with hand-written type rules (R1–R10). There is no partial amendment, no point-in-time or anchor-date question, no reversal, and no statute corpora; the "legal" set is SCOTUS case law. The author notes that the authority relation is not plain timestamp order (pp. 17–18), which echoes the thesis's effective-date versus publication-date distinction.

### Checks

- "Retrieves only the rules still in force once newer ones override older ones": partly wrong. The objective is to *include* the active (non-superseded) frontier and never leave out a superseder. Superseded documents may stay in the retrieved set if a superseder is also present (Theorem 4 and the note on strength, p. 5). The units are documents (advisories, opinions, recalls, compliance events), not statutory rules, and the setting is the current state, not a reference date.
- "Not agentic": confirmed. The systems are fixed pipelines (BM25/dense → entity-index probe → rule-based RSSG; Sec. 5, p. 10). The paper cites agentic work (LedgerRAG) only as related work (p. 17).
- Citation: correct. The arXiv comment says 23 pages; the v3 PDF has 22. The paper calls SAT-Graph RAG (entry 05) "the closest prior work" (p. 18).
