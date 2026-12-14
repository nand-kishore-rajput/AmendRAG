## 63. Legal RAG hallucinations: Hallucination-Free? Assessing the Reliability of Leading AI Legal Research Tools

| Field | Value |
|---|---|
| Authors | Varun Magesh, Faiz Surani, Matthew Dahl, Mirac Suzgun, Christopher D. Manning, Daniel E. Ho |
| Year | 2025 (journal); the downloaded arXiv v1 is from 30 May 2024 |
| Venue | Journal of Empirical Legal Studies 22(2), 216–242 (2025), DOI 10.1111/jels.12413 (per Crossref, licence CC BY-NC 4.0); also arXiv:2405.20362v1 |
| Theme | Legal NLP and legal QA |
| Type | peer-reviewed paper (journal); file is the preprint |
| Landing page | <https://arxiv.org/abs/2405.20362>: checked 2026-12-13 with Playwright: HTTP 200, title and six authors match. Journal page <https://doi.org/10.1111/jels.12413> → onlinelibrary.wiley.com: BLOCKED (Cloudflare "Just a moment…", HTTP 403, checked 2026-12-14). Journal metadata was verified through Crossref. |
| Downloaded from | <https://arxiv.org/pdf/2405.20362v1> (only arXiv version) |
| File | `63-magesh-2025-legal-hallucinations/legal-hallucinations.pdf` (38 pages) |
| Code / data | none found. The arXiv comment says "Our dataset, tool outputs, and labels will be made available upon publication"; I did not locate the release. |
| Cite as | Magesh, V., Surani, F., Dahl, M., Suzgun, M., Manning, C. D., & Ho, D. E. (2025). Hallucination-free? Assessing the reliability of leading AI legal research tools. *Journal of Empirical Legal Studies, 22*(2), 216–242. https://doi.org/10.1111/jels.12413 |

### Summary

The paper is the first preregistered evaluation of commercial RAG-based legal research tools: Lexis+ AI, Westlaw AI-Assisted Research and Ask Practical Law AI, with GPT-4 as a reference. It uses a hand-built set of just over 200 US legal queries (p. 3). The query categories are general legal research (80, 39.6%), jurisdiction- or time-specific questions such as overruled cases or circuit splits (70, 34.7%), false-premise questions (22, 10.9%) and factual recall (30, 14.9%) (table on p. 11). Responses are labelled correct, incomplete or hallucinated, where a hallucination means incorrect or misgrounded. Agreement with a fourth, independent labeller is Cohen's κ = 0.77 (85.4%) (p. 13). Lexis+ AI is accurate on 65% of queries, Westlaw AI-AR on 42% and Practical Law on 20%. The hallucination rates are 17%, 33% and 17%, against 43% for GPT-4 (Fig. 4, p. 14). The text on p. 13 gives Westlaw as 41% and Practical Law as 19%; a footnote says revalidation moved Practical Law from 19% to 20%. Error causes in hallucinated answers are naive retrieval (Lexis 0.47), inapplicable authority, i.e. wrong jurisdiction or overruled (0.38 / 0.23 / 0.34), and reasoning errors (Westlaw 0.61) (Table 6, p. 20). The authors argue that general RAG evaluations wrongly assume retrieved documents are true and applicable, whereas "Legal documents often contain outdated information" (pp. 19–20).

### Relevance to AmendRAG

- Motivation and evaluation design: it is direct evidence that RAG alone does not stop legal hallucinations, and that "inapplicable authority" (outdated or wrong-scope sources) is a major failure cause. That is the failure mode the thesis's scope- and date-aware reconstruction targets. Its correct/incomplete/hallucinated labels, κ-based agreement check and query size (~200) fit the thesis's planned human review and benchmark size.
- What it leaves open: it is a black-box audit of US case-law tools. It does not model statute versions or amendments, has no transitional-applicability questions, and offers no method to fix the problem. The thesis proposes and tests such a method on German statutory amendments.

### Checks

- "Journal of Empirical Legal Studies (verify)": confirmed through Crossref: JELS 22(2), 216–242, issued 2025-04-23, DOI 10.1111/jels.12413. The Wiley page itself was blocked. The file is arXiv v1 (May 2024), whose comment says it already includes the Westlaw AI-AR evaluation. The journal version may differ in numbers and wording, which I did not check.
- Authors: confirmed (six, Magesh first).
- Internal inconsistency in the arXiv text: Westlaw accuracy is 42% on p. 3 and in Fig. 4 but 41% on p. 13; Practical Law is 20% in the figure and 19% on p. 13 (footnote 18 explains the latter).
