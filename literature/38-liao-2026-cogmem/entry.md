## 38. Liao et al. 2026: From Retrieval to Reconstruction: Constructing Evolvable Cognitive Memory for Long-Term Dialogue

| Field | Value |
|---|---|
| Authors | Zirui Liao, Zhengxian Wu, Zhuohong Chen, Yunyao Yu, Xiaoyu Liu, Yifan Xu, Haoqian Wang (Tsinghua University Shenzhen International Graduate School). The landing page spells the second author "ZhengXian Wu". |
| Year | 2026 |
| Venue | Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing (EMNLP 2026), main conference, pp. 23325–23345, ACL |
| Theme | Temporal memory and knowledge graphs (contrast only) |
| Type | peer-reviewed paper |
| Landing page | <https://aclanthology.org/2026.emnlp-main.1014/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match |
| Downloaded from | <https://aclanthology.org/2026.emnlp-main.1014.pdf> |
| File | `38-liao-2026-cogmem/cogmem.pdf` (21 pages) |
| Code / data | Code: <https://github.com/Silent-Rain02/CogMem> (from the abstract; checked via the GitHub API on 2026-12-13: public, MIT, last push 2026-11-16). Benchmarks: LoCoMo and LongMemEval. |
| Cite as | Liao, Z., Wu, Z., Chen, Z., Yu, Y., Liu, X., Xu, Y., & Wang, H. (2026). From retrieval to reconstruction: Constructing evolvable cognitive memory for long-term dialogue. In *Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing* (pp. 23325–23345). Association for Computational Linguistics. https://doi.org/10.18653/2026.emnlp-main.1014 |

### Summary

CogMem is a training-free memory architecture for long-term dialogue agents. It is built on a "PEC2F" (Person–Event–Concept–Claim–Fact) graph schema. The aim is to keep source-attributed opinions (Claims) separate from event and fact records, which avoids what the authors call "semantic collapse". In a probe, flat retrieval misattributed an opinion as a record in 64 of 150 cases (42.7%) (p. 1). Each dialogue turn is turned into graph nodes that keep the source-turn ID and timestamp (p. 5). Repeated events are consolidated into Fact nodes with a validity envelope (valid_from/valid_to) and SUPPORTED_BY provenance edges to their evidence (p. 6). Claims that share the same source, target and predicate are ordered in time and reconciled into a derived view labelled CURRENT, SUPERSEDED or CONFLICTING. The original Claims are kept, and Claims from different speakers are never merged (p. 6; prompts pp. 19–20). Retrieval combines four deterministic graph operators: anchoring, traversal, intersection and evidence grounding. A rule-based controller, driven by LLM intent parsing, chooses the operators (pp. 5–6). With GPT-4o-mini it reaches 68.40% on LongMemEval and 66.50% with Qwen2.5-14B, the best of all baselines (Table 4, p. 8). On LoCoMo with GPT-4o-mini, F1 is 50.70 for multi-hop and 63.80 for temporal questions (Table 3, p. 7). Removing Claim nodes lowers knowledge-update accuracy from 73.08% to 56.67% (p. 8).

### Relevance to AmendRAG

- Contrast and positioning: like the thesis, it keeps raw sources, extracts typed records with provenance and validity intervals, and resolves conflicting updates without deleting history. Its retrieval also uses deterministic operators chosen by an LLM-driven controller, which is a useful precedent for the thesis's agentic variant.
- What it leaves open: supersession is per (source, target, predicate) claim in personal dialogue. There are no conditional rules with applicability scopes, no partial amendment of a rule's sub-parts, no transitional co-existence tied to a case anchor date, and no reversal semantics beyond relabelling the latest claim. It is evaluated only on English dialogue benchmarks (p. 9).

### Checks

- System name: confirmed as "CogMem" (abstract, p. 1). The schema is called PEC2F.
- Claim "Validity intervals, provenance links, and supersession of an earlier fact by a later one": confirmed, with nuances. Validity intervals: consolidated Facts and reconciled Claim views carry valid_from/valid_to (p. 6; prompts p. 20). Provenance: source-turn IDs plus SUPPORTED_BY edges (pp. 5–6). Supersession: same-source Claims are marked CURRENT/SUPERSEDED/CONFLICTING. This is a derived view, and originals are never overwritten (p. 6).
- Claim "Supersedes whole facts between entities in dialogue or narrative corpora; conditional rules with scopes are not modelled": broadly confirmed. Supersession applies to whole Claims keyed by source, target and predicate, between persons and concepts (p. 6). The data is dialogue only (LoCoMo, LongMemEval; Limitations, pp. 9–10). Neither conditional rules nor scopes are modelled. "Narrative corpora" is not evaluated. One nuance: supersession is applied to Claims, while Facts are consolidated rather than superseded.
- Citation: authors, year and venue match. Page range 23325–23345, missing from the given citation. DOI: the landing page gives 10.18653/2026.emnlp-main.1014 (no "v1/"). That form resolves (302 to the landing page); the "v1/" form returns 404.
- The abstract on the landing page is worded differently from the abstract in the PDF; the content is the same. The PDF wording is used here.
