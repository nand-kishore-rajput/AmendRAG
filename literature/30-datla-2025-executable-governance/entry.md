## 30. Executable governance (P2T): Executable Governance for AI: Translating Policies into Rules Using LLMs

| Field | Value |
|---|---|
| Authors | Gautam Varma Datla, Anudeep Vurity, Tejaswani Dash, Tazeem Ahmad, Mohd Adnan, Saima Rafi |
| Year | 2025 |
| Venue | preprint (arXiv); accepted to the AAAI-26 AI Governance Workshop (per arXiv comment) |
| Theme | Models of legal change and time |
| Type | preprint (workshop paper) |
| Landing page | <https://arxiv.org/abs/2512.04408>: checked 2026-12-13 with Playwright: HTTP 200, title and all six authors match. Only v1 exists (submitted 4 Dec 2025). arXiv comment: "Accepted to AAAI-26 AI Governance Workshop (in-person presentation); 10 pages, 5 figures" (read with WebFetch). |
| Downloaded from | <https://arxiv.org/pdf/2512.04408v1> |
| File | `30-datla-2025-executable-governance/executable-governance.pdf` (7 pages) |
| Code / data | <https://github.com/gautamvarmadatla/Policy-Tests-P2T-for-operationalizing-AI-governance> (opened 2026-12-14: HTTP 200, public repository with folders such as `Annotator Data`, `agents`, `policy_tests_out`) |
| Cite as | Datla, G. V., Vurity, A., Dash, T., Ahmad, T., Adnan, M., & Rafi, S. (2025). *Executable governance for AI: Translating policies into rules using LLMs* (arXiv:2512.04408). arXiv. https://doi.org/10.48550/arXiv.2512.04408 |

### Summary

The paper presents Policy→Tests (P2T), a pipeline that turns AI policy documents into machine-readable, testable rules (p. 1). Deterministic steps handle chunking (paragraph-level spans worked best), clause mining and de-duplication; an LLM extracts atomic rules under a strict JSON schema, followed by an LLM judge, minimal repair, and optional SMT contradiction checks, evidence gating and counterfactual probing (pp. 2–4, Fig. 1). Each rule records provenance (document, citation, span id), scope (actor, data domain, context), hazard, conditions, exceptions, requirement, evidence and testability (p. 3). On four documents (EU AI Act Arts. 8–15, NIST AI RMF profiles, HIPAA Privacy Rule, Microsoft Responsible AI Standard v2), the pipeline extracted 522 rules, 427 after de-duplication (Table 1, p. 3); span F1 per document ranged from 0.75 to 0.84 (Table 2, p. 4). With GPT-5-mini, adding judge and repair raised span F1 from 0.9714 to 0.9784 and slot similarity from 0.3641 to 0.3886, while de-duplication lowered coverage slightly (Table 3, p. 5); inter-annotator agreement was span κ = 0.83 (p. 5). In an appendix case study, three HIPAA-derived rules enforced as guardrails cut the overall violation rate on 60 prompts from 0.34 to 0.05 (Table 4, p. 7). The authors list as limitations that ambiguous language yields incomplete rules and that the compact DSL may not capture temporal constraints (p. 5).

### Relevance to AmendRAG

- Method component: it is a close analogue to the thesis's extraction step: an LLM emits schema-validated records with scope, conditions, exceptions and source provenance, followed by judge/repair and deterministic checks. Its evaluation design (gold set with two annotators plus adjudication, κ and α, ablations, cost per document in Table 5) is a usable template.
- It extracts static rules from a single version of each policy. It has no notion of amendments, effective dates or which version applies; the authors name temporal constraints as out of scope for the DSL (p. 5). The thesis adds change events over time and reconstruction by reference date.

### Checks

Proposal claim "LLM extraction of rules with scope, conditions and exceptions": confirmed in the text (DSL description p. 3; per-field similarities for conditions and exceptions in Table 3, p. 5). Caveat: the JSON Schema printed in the appendix ("ultra-mini", p. 7) has no `conditions` or `exceptions` fields, only `rule_id`, `source`, `scope`, `hazard`, `requirement`, `severity`, `is_testable`, `testability`, so the published schema does not match the description. Other inconsistencies: Table 2's coverage and testability-accuracy columns are identical for every document (p. 4); the text reports "five source-specific gold sets (nrules=427; per-doc n={51, 117, 42, 77, 140})" although only four documents are evaluated (p. 5). Venue: the proposal's "AAAI-26 AI Governance Workshop" is confirmed only by the arXiv comment; no workshop proceedings page was found. The arXiv comment says 10 pages and 5 figures, while v1 has 7 pages and 1 figure.
