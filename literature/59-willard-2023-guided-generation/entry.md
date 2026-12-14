## 59. Guided generation (Outlines): Efficient Guided Generation for Large Language Models

| Field | Value |
|---|---|
| Authors | Brandon T. Willard, Rémi Louf (both Normal Computing, per the PDF) |
| Year | 2023 (arXiv v4, 19 Aug 2023; the PDF itself is dated 2023-07-14) |
| Venue | preprint (arXiv); no journal reference or venue comment on arXiv |
| Theme | LLM information extraction and structured output |
| Type | preprint |
| Landing page | <https://arxiv.org/abs/2307.09702>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match |
| Downloaded from | <https://arxiv.org/pdf/2307.09702v4> |
| File | `59-willard-2023-guided-generation/guided-generation.pdf` (18 pages) |
| Code / data | <https://github.com/dottxt-ai/outlines> (opened 2026-12-13): repository titled "Structured Outputs", 16.1k stars, actively maintained. The paper cites the older location `github.com/normal-computing/outlines` (p. 17). |
| Cite as | Willard, B. T., & Louf, R. (2023). *Efficient guided generation for large language models* (arXiv:2307.09702). arXiv. https://doi.org/10.48550/arXiv.2307.09702 |

### Summary

Guided generation masks tokens that would break a constraint at each decoding step. The usual approach scans the whole vocabulary at every step, an O(N) cost per token, where N is the vocabulary size (p. 2). The paper recasts regular-expression constraints as a finite-state machine and precomputes an index from FSM states to the vocabulary tokens each state accepts. Finding the valid next tokens then costs O(1) on average (pp. 2, 6–7; Fig. 1 on p. 6 shows the masking). The same indexing is extended to context-free grammars through LALR(1) parsers, which covers formats such as JSON, Python and SQL (p. 2; Sec. 4, pp. 12–15). The only empirical evaluation is one plot comparing the Guidance library and Outlines on GPT-2 with a single regex: Guidance's runtime grows with the number of generated tokens, while Outlines' stays near flat (Sec. 3.2, pp. 10–12). It reports no exact timings and no accuracy evaluation on downstream tasks. The authors report naive indices for a slightly augmented Python grammar at about 50 MB (p. 16).

### Relevance to AmendRAG

- Method component: it is the basis for schema-constrained decoding of change events. A JSON schema (operation, scope, effective date, source passage) can be enforced at generation time, so every extracted event parses and validates. Remaining errors are then about content, not format. This complements post-hoc schema validation.
- What it leaves open: it guarantees syntax only, not correct content. A well-formed event can still carry the wrong date or scope. It has no extraction benchmark, so it gives no evidence on extraction quality. The thesis still needs validation against source passages and its own accuracy measurement.

### Checks

- "The paper behind the Outlines library": confirmed. The abstract and p. 1 state "An implementation is provided in the open source Python library Outlines".
- "Schema-constrained decoding": partly confirmed. The paper covers regex and CFG constraints and names JSON as a CFG target (p. 2). It does not describe JSON Schema or Pydantic models specifically; that support lives in the library, not the paper.
- Citation: authors and arXiv ID are correct. It is a preprint with no peer-reviewed venue found. The file is v4.
