## 12. LexTemporis: Grading Executable Legal Rules Against Independent Records: Transitional Provisions and Korean SME Status

| Field | Value |
|---|---|
| Authors | Jinhyung Bae |
| Year | 2026 (v1) |
| Venue | Preprint (arXiv); "Submitted to Artificial Intelligence and Law" per the arXiv comment (not yet accepted) |
| Theme | Benchmarks: which version applies |
| Type | Preprint (benchmark / test bed) |
| Landing page | <https://arxiv.org/abs/2611.24055>: checked 2026-12-13 with Playwright: HTTP 200, title and author match. Single author; v1 of 18 Nov 2026 is the only version. |
| Downloaded from | <https://arxiv.org/pdf/2611.24055v1> |
| File | `12-bae-2026-transitional-provisions/transitional-provisions.pdf` (51 pages) |
| Code / data | <https://github.com/nepersoned/lextemporis> (loads; code, data, prompts and model responses). The repo title uses an older paper title ("LexTemporis: Grading Executable Legal Rules Against Answer Keys Independent of the Grader's Reading"). |
| Cite as | Bae, J. (2026). Grading executable legal rules against independent records: Transitional provisions and Korean SME status. arXiv:2611.24055v1. |

### Summary

The paper asks how to grade programs that decide a legal status as of a date, when LLMs write those programs. Its test bed, LexTemporis, grades them against what firms actually disclosed: 10,901 firm-years (1,677 Korean listed firms, FY2015–2023) of self-reported SME status, with a version store of 39 versions of the act and 45 of the decree (pp. 10–11, Table 4). The author's hand-written reference rule agrees with the disclosures on 89.1% of firm-years (95% CI 0.879–0.903, p. 14). Modelling the 2014 transitional addendum (which keeps firms SMEs under the old rules until 31 March 2018) plus the "grace period once only" rule raises agreement from 83–86% to 89–90% in FY2015–2017 (+5.1 points; Table 6, p. 13–14). Replacing the annex revenue ceilings with the 2025 ones changes agreement only from 85.3% to 85.8% (p. 14): the date matters through transitional and status-fixing rules more than through amended amounts. Four LLMs (Gemini 3.8 Flash, Claude Opus 5.5, Claude Haiku 5.5, GPT-OSS 120B) wrote Python rules from six "law bundle" conditions; the pre-registered comparison finds no retrieval condition better across all four models (Section 6.3, Table 7).

How it handles transitional applicability (the question on the list).
- Legal model. It separates a norm being *in force* from being *applicable* to facts of a given time (ultractivity, transitional deeming), citing legal theory (Section 2, pp. 5–6). Table 2 (p. 7) classifies five temporal structures and says what an "in force only" encoding gets wrong: transitional deeming (Korea 2014 addendum), lagged status (status fixed by the previous fiscal year, Decree Art. 3-3), anticipatory delegated parameters (US Revenue Procedures issued the year before), embedded schedules (German transitional clauses), and evaluative standards.
- Anchor date. Each case is decided "as of its own date" (Fig. 1, p. 4); the status in a report applies to an application period starting 1 April after the fiscal year (p. 10). This is a case anchor date, not the question date, as in the thesis.
- Retrieval of addenda. The retriever takes, for decision date d, the article in force on d, linked subordinate articles, annexes, and addenda "alive on d": those with a stated end date on or after d, or transitional rules at most L = 5 years old that mention a retrieved provision (Section 5.1, p. 11). A separate "addenda reader" splits addenda into articles and reads their start and end dates; it reads all 24 gold end dates and 22 of 24 start dates correctly, with precision and recall 1.00 against 0.30/0.52 for the lifespan heuristic (Table A1, pp. 24–25). The synthesis runs used the heuristic, not the reader.
- Key point. Addenda are not merged into the consolidated text; the current decree still carries the expired 2014 addendum (p. 5). "Whether an addendum is still applicable on a date is therefore a legal question, not a lookup" (p. 6). The paper also shows the transitional provision itself has two readings ((a) grace period after the deeming ends, (b) none); the disclosures favour (b) in 130 of 189 diverging firm-years (p. 16).
- What it does not do. No question answering, no natural-language answers, no citations or abstention. The LLM writes one Python function `judge(f)` per condition; it is not an agent that reasons over amendment history. The "agentic" mentions refer only to the CLI clients used to run the models (Section 5.4).

### Relevance to AmendRAG

- Motivation and positioning. Strong evidence that version selection ("the version in force on the date") is not enough: "Selecting 'the version in force on the date' handles none of these on its own" (Section 7, p. 20). It quantifies the effect of one transitional provision (+5.1 points in the affected years). This supports the thesis's transitional-applicability phenomenon and its case anchor date.
- Design input. Its taxonomy of temporal structures (Table 2) and its addenda reader (start/end dates per addendum article) are close to the thesis's change event with an applicability scope. Korean addenda are a real example of transitional measures that stay outside the consolidated text.
- Evaluation lesson. Grading against the author's own reading can overstate accuracy (Section 6.3). The thesis's benchmark answers are written by the thesis author; the paper's point argues for reporting where gold answers rest on one reading of a contested provision.
- Gap left open. Single jurisdiction and statute in the main case; status decisions, not QA; no provenance or abstention; no partial supersession or reversal analysis.

### Checks

- "Covers transitional provisions": confirmed (central topic; Sections 2, 6.1, 6.2).
- "LLMs write executable rules": confirmed (Python functions, four LLMs, Section 5.2).
- "Not agentic": confirmed for the method. The models were run through agentic CLI clients (Antigravity, Claude Code subagents), but only to produce a single function per prompt in isolation.
- Citation title, author, year and arXiv ID: confirmed. Venue: none yet; the arXiv comment says submitted to *Artificial Intelligence and Law*.
- Note: the paper also uses German hospital minimum volumes as a comparison case (7,845 decisions, 24 rule versions; Appendix F), which is German public data the thesis may reuse.
