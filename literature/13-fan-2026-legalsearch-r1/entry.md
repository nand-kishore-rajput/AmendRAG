## 13. LegalSearch-R1: Can LLMs Time Travel? Enhancing Temporal Consistency in Legal Agentic Search through Reinforcement Learning

| Field | Value |
|---|---|
| Authors | Wei Fan, Yining Zhou, Mufan Zhang, Yanbing Weng, Yiran Hu, Tianshi Zheng, Baixuan Xu, Chunyang Li, Jianhui Yang, Haoran Li, Yangqiu Song |
| Year | 2026 (arXiv v2, 19 Sep 2026; v1 25 May 2026) |
| Venue | Proceedings of the Natural Legal Language Processing Workshop 2026 (NLLP, co-located with EMNLP), p. 12, as a one-page abstract. The arXiv comment says "Accepted by EMNLP NLLP 2026". The full paper exists only on arXiv. |
| Theme | Agentic retrieval |
| Type | Peer-reviewed workshop abstract + full preprint |
| Landing page | <https://arxiv.org/abs/2605.25920>: checked 2026-12-13 with Playwright: HTTP 200, title and 11 authors match. Also <https://aclanthology.org/2026.nllp-1.2/>: checked 2026-12-14, HTTP 200, same title and authors, pages 12–12, DOI 10.18653/2026.nllp-1.2 (as printed in the page metadata). |
| Downloaded from | <https://arxiv.org/pdf/2605.25920v2> (full paper); <https://aclanthology.org/2026.nllp-1.2.pdf> (1-page abstract in the proceedings) |
| File | `13-fan-2026-legalsearch-r1/legalsearch-r1.pdf` (18 pages, arXiv v2); `legalsearch-r1-nllp.pdf` (1 page, proceedings abstract) |
| Code / data | <https://github.com/HKUST-KnowComp/LegalSearch-R1> (loads; "official code and dataset"). The arXiv abstract page links <https://github.com/AlexFanw/LegalSearch-R1>, which redirects there. |
| Cite as | Fan, W., Zhou, Y., Zhang, M., Weng, Y., Hu, Y., Zheng, T., Xu, B., Li, C., Yang, J., Li, H., & Song, Y. (2026). Can LLMs time travel? Enhancing temporal consistency in legal agentic search through reinforcement learning. In *Proceedings of the Natural Legal Language Processing Workshop 2026* (p. 12). Full version: arXiv:2605.25920v2. |

### Summary

The paper argues that legal LLMs and search agents ignore which version of a statute governs a case: models score best on provisions near their training cutoff (2021–2022) (Fig. 2, p. 3), and search agents rarely put a time constraint in their queries (Fig. 3). LegalSearch-R1 is a 7B agent (Qwen-2.5-7B) that follows the ReAct loop with three tools: web search, webpage browsing, and a local "temporal-enhanced" statute RAG over 16 Chinese statutes in all historical versions, where each article chunk carries a validity window (t_from, t_to) (Section 5.1, p. 5). The RAG tool uses an LLM to extract dates, article numbers and keywords from the query, keeps only articles whose validity window overlaps the date, then fuses keyword, dense and BM25 rankings (RRF). The agent is trained with GRPO plus entropy-based advantage shaping on 3,584 questions from 7 tasks across 13 amendment versions (2000–2025) (Sections 4–5.2). In-domain it averages 55.90 against 39.19 for the best deep-research baseline (DeepPlanner) and 50.56 for DeepSeek-V3.2; on its new Legal Article Recitation task it reaches 96.73 ROUGE-L against 63.30 at best for baselines (Table 2, p. 7). Out of domain it scores 63.67 (p. 8). It issues 502 (in-domain) and 537 (out-of-domain) time-constrained queries, against 97–227 for baseline agents (Fig. 3, Section 6.4).

### Relevance to AmendRAG

- Closest agentic work, but the agent does not walk an amendment history. The time logic sits in a deterministic tool: a pre-built corpus of whole article versions with validity windows, filtered by date. The agent learns only to *put the date into its queries* and to route statute questions to that tool. It never sees or reasons over change events, the sequence of amendments, or which part of an article changed. This is close to the thesis's *date-filtered RAG* baseline wrapped in an RL-trained ReAct agent, not to an agent that reconstructs a rule from its history.
- Anchor date: partial overlap. The temporal context t_q is "typically the year in which the legal events occurred" (Section 3.1, p. 3), i.e. a case anchor date, like the thesis. But it is a year (or a date range extracted by an LLM), it is assumed to be in the question (1,098 of 1,664 test questions carry one; Table 1), and there is no handling of date-less questions or conditional answers.
- Phenomena not covered. Version = whole article with one validity window. No partial supersession (sub-article changes), no explicit reversal handling, no transitional provisions (the paper does not mention them), no applicability scope beyond time, no abstention. Provenance is the returned article text with its validity window.
- Use in the thesis. Related work for the agentic variant and a motivation source (temporal bias of LLMs, Fig. 2; agents omit dates, Fig. 3). Its validity-window corpus design is what consolidate-then-retrieve or date-filtered baselines assume. The code and data are public; the LAR task (statutory text recitation per version, 13 versions of Chinese Criminal, Criminal Procedure and Civil Procedure Law) is Chinese only, which does not fit the German focus.

### Checks

- "An agentic statute-search agent trained on data spanning several amendment periods": confirmed ("temporally-indexed data spanning 13 amendment versions", Section 5.2).
- "Search agents rarely add time constraints to their queries": confirmed (Fig. 3; abstract).
- Venue "EMNLP NLLP 2026 per the arXiv comment": confirmed, and the proceedings record now exists (2026.nllp-1.2). Note that the proceedings contain only a one-page abstract, so cite the arXiv version for content.
- Authors: the Anthology metadata writes some names in a different form ("ZHOU Yining", "WENG Yanbing", "Yiran HU"); the PDFs use "Yining Zhou", "Yanbing Weng", "Yiran Hu". Same people.
- Code URL differs: the arXiv abstract page gives AlexFanw/LegalSearch-R1, the PDF gives HKUST-KnowComp/LegalSearch-R1; the first redirects to the second.
- The abstract's "12.9% to 29.8%" and "57.7% to 80.3% on temporal consistency" cannot be traced to a specific table. The body gives +42.7% over DeepPlanner and +10.6% over DeepSeek-V3.2 (in-domain, p. 7), and attributes the temporal-consistency range to Figures 2 and 3 without a formula (Section 6.4). Quote the table values, not the abstract ranges.
