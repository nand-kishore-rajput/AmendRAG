# 13. LegalSearch-R1: summary by page

Paper: [legalsearch-r1.pdf](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf) (18 pages) · Entry: [entry.md](../13-fan-2026-legalsearch-r1/entry.md)

Proceedings abstract: [legalsearch-r1-nllp.pdf](../13-fan-2026-legalsearch-r1/legalsearch-r1-nllp.pdf) (1 page, NLLP 2026). The summary below follows the arXiv full paper.

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=1)): Title and authors; Abstract; Epigraph; Figure 1; 1 Introduction (start)
- [Page 2](#page-2) ([PDF p. 2](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=2)): 1 Introduction (two challenges, proposed method, contributions); 2 Related Work; 2.1 Large Language Models in Law (start)
- [Page 3](#page-3) ([PDF p. 3](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=3)): 2.1 (end); 2.2 Agentic Search for Legal Reasoning; 3 Preliminaries; 3.1 Task Formulation (Eqs. 1–2); Figure 2; Figure 3
- [Page 4](#page-4) ([PDF p. 4](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=4)): Figure 4; 3.2 Basic Agentic Modules; 4 Temporally-Indexed Legal Tasks (Table 1); 4.1 In-Domain Tasks (start)
- [Page 5](#page-5) ([PDF p. 5](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=5)): 4.1 In-Domain Tasks (end, Legal Article Recitation); 4.2 Out-of-Domain Tasks; 5 Methodology; 5.1 Agentic Legal Toolset (start)
- [Page 6](#page-6) ([PDF p. 6](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=6)): 5.1 (end: RRF, Eq. 3); 5.2 Agentic RL Training (Eqs. 4–7); 6 Experiments; 6.1 Baselines; 6.2 Datasets and Metrics (start)
- [Page 7](#page-7) ([PDF p. 7](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=7)): Table 2 (in-domain results); Figure 5; 6.2 (end); 6.3 Main Results (in-domain, out-of-domain start)
- [Page 8](#page-8) ([PDF p. 8](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=8)): 6.3 (out-of-domain end); 6.4 Temporal Consistency Analysis; 6.5 Effect of Temporal-Enhanced RAG (Figure 6); 6.6 Case Study; 7 Conclusion
- [Page 9](#page-9) ([PDF p. 9](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=9)): Limitations; Ethics Statement; References (start)
- [Page 10](#page-10) ([PDF p. 10](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=10)): References (continued)
- [Page 11](#page-11) ([PDF p. 11](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=11)): References (end); Appendix A Implementation Details (start)
- [Page 12](#page-12) ([PDF p. 12](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=12)): Appendix A (end, Table 3); B Tool Schema; C System Prompt; D Tool-Specific Prompts; E Out-of-Domain Results; F Task Examples
- [Page 13](#page-13) ([PDF p. 13](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=13)): Appendix G Annotation Guidelines for Legal Article Recitation; H Case Study (introduction)
- [Page 14](#page-14) ([PDF p. 14](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=14)): Table 4 (out-of-domain results); Figure 7 (system prompt)
- [Page 15](#page-15) ([PDF p. 15](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=15)): Figure 8 (reading agent prompt); Figure 9 (RAG query analysis prompt)
- [Page 16](#page-16) ([PDF p. 16](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=16)): Figure 10 (tool schema); Figure 11 (in-domain task examples)
- [Page 17](#page-17) ([PDF p. 17](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=17)): Figure 12 (out-of-domain task examples); Figure 13 (LAR annotation guidelines)
- [Page 18](#page-18) ([PDF p. 18](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=18)): Figure 14 (case study trajectory)

## Page 1

[PDF p. 1](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=1)

**Sections on this page:** Title and authors; Abstract; Epigraph; Figure 1; 1 Introduction (start)

### Summary
- Title: "Can LLMs Time Travel? Enhancing Temporal Consistency in Legal Agentic Search through Reinforcement Learning", by Wei Fan, Yining Zhou, Mufan Zhang, Yanbing Weng, Yiran Hu, Tianshi Zheng, Baixuan Xu, Chunyang Li, Jianhui Yang, Haoran Li and Yangqiu Song (HKUST; School of Law, Tsinghua University; University of Waterloo). arXiv:2605.25920v2 [cs.CL], 19 Sep 2026.
- Abstract, problem: applicable law must match the temporal context of each case, because retroactive application of statutes violates core legal principles. The authors report three observations: legal LLMs have a temporal bias anchored to their training cutoff, search agents rarely put temporal constraints into their queries, and web search alone does not return the precise statute and precedent citations that legal reasoning needs.
- Abstract, method: LegalSearch-R1 is an end-to-end reinforcement learning (RL) framework. It pairs a local statute RAG for article matching with online web search for broader legal knowledge, and is trained on temporally indexed data that spans several amendment periods.
- Abstract, claims: on a benchmark of 13 legal tasks, the 7B agent beats deep research frameworks and legal LLMs by 12.9% to 29.8% and beats baselines by 57.7% to 80.3% on temporal consistency. The abstract also claims out-of-domain generalization. Code and data: https://github.com/HKUST-KnowComp/LegalSearch-R1.
- Epigraph: "A retroactive law is truly a monstrosity." (Lex retro non agit), Lon L. Fuller, The Morality of Law (1969).
- Figure 1 (running example): in May 2010, YAO led a criminal group in non-violent fraud, confessed, returned the proceeds, compensated the victims and had no prior convictions. Question: is he eligible for probation?
  - A time-unaware agent searches "The criminal code articles on probation" and retrieves Art. 74 of the Chinese Criminal Law in its 2023 amendment ("Probation shall NOT apply to recidivists AND ringleaders of criminal groups"). It answers "not eligible".
  - The ground truth uses the 2009 amendment, which excludes only recidivists, so YAO is eligible.
- Introduction (start): legal reasoning applies rules from statutes and precedents, and practitioners must identify the applicable authority and its temporal alignment with the facts. LLMs, legal LLMs, RAG and deep research agents are introduced as prior work on judgment prediction, question answering and statute retrieval.

### Key terms / numbers
- Benchmark: 13 legal tasks
- Abstract claims: +12.9% to +29.8% over deep research frameworks and legal LLMs; +57.7% to +80.3% on temporal consistency
- Running example: Art. 74 Chinese Criminal Law, 2009 vs 2023 amendment, case date May 2010

## Page 2

[PDF p. 2](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=2)

**Sections on this page:** 1 Introduction (two challenges, proposed method, contributions); 2 Related Work; 2.1 Large Language Models in Law (start)

### Summary
- RL-based search agents (Search-R1, R1-Searcher, EvolveSearch) report strong results on open-domain benchmarks. The paper names two challenges that arise when such systems are applied to law.
- Challenge 1, temporal consistency: legal knowledge changes through discrete, authoritative amendments. A 2010 case must be judged under the 2009 version of Art. 74, and the 2023 version gives the opposite result (Figure 1). Models peak on provisions near their training cutoff (2021–2022) and degrade on earlier and later versions (Figure 2). Search agents rarely add temporal constraints to queries (Figure 3).
- Challenge 2, precise legal knowledge retrieval: legal reasoning needs article-level statutory text. Web search finds analyses but returns noisy results that truncate provisions and mix them with commentary. Earlier legal RAG systems for case retrieval and document generation are static pipelines without temporal filtering, so they cannot tell superseded from current provisions.
- Proposed method, two mechanisms:
  - Temporally indexed training data over several amendment periods, with GRPO training so that the agent identifies the temporal context of each query.
  - A dual-tool design: local RAG over a curated statute corpus plus online web search for judicial interpretations.
  - Entropy-based advantage shaping (from DeepPlanner, Fan et al. 2025) speeds up learning of temporal query formulation, which the paper treats as a planning-stage decision.
- The benchmark has 7 in-domain and 6 out-of-domain tasks. The +12.9% to +29.8% and +57.7% to +80.3% claims from the abstract are repeated.
- Contributions: (1) temporal inconsistency identified and verified as a failure mode of legal agentic search; (2) LegalSearch-R1, described as the first end-to-end RL framework combining local statute RAG with web search; (3) a temporally indexed benchmark of 13 tasks with in-domain and out-of-domain results.
- 2.1 (start): legal LLMs built by domain-adaptive pre-training and instruction tuning (ChatLaw, Lawyer LLaMA, DISC-LawLLM, LawGPT, InternLM-Law, SaulLM for English) and RL-trained legal models (LegalDelta, Unilaw-R1, SyLeR). All have parametric knowledge fixed at the training cutoff, which becomes misaligned as statutes are amended (Wang et al., 2024, LeKUBE). ChronosLex and LexTempus show degradation on temporally shifted legal inputs, and FreshLLMs and LexTime show that LLMs struggle with time-sensitive knowledge.

### Key terms / numbers
- Training algorithm: GRPO (Shao et al., 2024)
- Training cutoff peak: 2021–2022 (Figure 2)
- Tasks: 7 in-domain + 6 out-of-domain = 13

## Page 3

[PDF p. 3](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=3)

**Sections on this page:** 2.1 (end); 2.2 Agentic Search for Legal Reasoning; 3 Preliminaries; 3.1 Task Formulation (Eqs. 1–2); Figure 2; Figure 3

### Summary
- 2.1 (end): retrieval approaches such as SAILER (legal case retrieval), LeCaRD (Chinese legal retrieval benchmark) and LRAGE (RAG evaluation) treat retrieval as a static, one-shot process without temporal filtering or multi-turn reasoning.
- 2.2: Open Deep Search uses hand-engineered interaction patterns. Search-R1, R1-Searcher and DeepResearcher train LLMs with outcome-based RL to interleave search and reasoning. EvolveSearch alternates SFT and RL, ReSearch treats search as part of reasoning, WebThinker browses autonomously, and DeepPlanner adds advantage shaping for planning. Legal agents LRAS and L-MARS move legal LLMs to agentic search. The authors state that none of these enforces temporal consistency during training, and that they rely on web search without structured statute retrieval.
- 3.1 Task formulation: the agent receives a temporally contextualized query (q | t_q), where q is the legal question and t_q is the temporal context, "typically the year in which the legal events occurred". t_q decides which statute version governs; Art. 74 with t_q = 2009 versus t_q = 2023 gives opposite answers (Figure 1).
- The agent follows ReAct with a system prompt p (Appendix C). The trajectory is τ = {(s_0, e_0, a_0), ..., (s_T, e_T, a_T), R} (Eq. 1). The state s_t contains p, q, t_q, the reasoning segments e_i, the action tokens a_i and the tool responses o_i up to t−1 (Eq. 2). Each action is either a high-level plan or a low-level execution. R is the terminal reward on the final answer.
- Figure 2 (heatmap, LAR ROUGE-L by amendment version year 2000, 2004, 2008, 2009, 2012, 2013, 2015, 2016, 2018, 2020, 2021, 2022, 2025) for six models:
  - DISC-LawLLM peaks at 72 (2022) and drops to 16 in 2025.
  - LegalDelta peaks at 85 (2021) and drops to 20 in 2025.
  - Qwen-2.5-7B peaks at 65 (2021); its 2025 score is 14.
  - Qwen-3-8B peaks at 65 (2022); its 2025 score is 11.
  - o4-mini peaks at 38 (2021); its 2025 score is 10.
  - DeepSeek-V3.2 peaks at 86 (2022), has 30 for 2000 and 25 for 2025.
  - The caption states that all models peak near the 2021–2022 training cutoff and degrade on post-cutoff provisions.
- Figure 3 (number of search queries with explicit temporal references; test sets with 527 in-domain and 571 out-of-domain temporal questions), in-domain / OOD:
  - Search-R1 (base): 108 / 97
  - Search-R1 (instruct): 148 / 136
  - DeepResearcher: 132 / 119
  - DeepPlanner: 227 / 213
  - LegalSearch-R1: 502 / 537

### Key terms / numbers
- Query form: (q | t_q), t_q = year of the legal events
- Figure 2: 13 amendment version years, 2000–2025
- Figure 3: LegalSearch-R1 502 / 537 temporal queries vs 97–227 for baselines

## Page 4

[PDF p. 4](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=4)

**Sections on this page:** Figure 4; 3.2 Basic Agentic Modules; 4 Temporally-Indexed Legal Tasks (Table 1); 4.1 In-Domain Tasks (start)

### Summary
- Figure 4 (overview) walks through the YAO case:
  - The agent writes a time-aware plan with four steps: web search around 2010, browse a page, local RAG for provisions valid in 2010, then reasoning and answer.
  - The web query is "2010 probation criminal law". Results carry dates (2023-06-19, 2007-06-19). Browsing a court.gov.cn page points to Art. 72 and Art. 74.
  - The RAG query "2010 Criminal Law Art.72 Art.74 probation" is analysed into time info 2010-01 to 2010-12, article info Art. 72 and Art. 74, and keywords "Probation|Criminal".
  - Temporal and article filtering over versions of Art. 74 (1997, 2009, 2011, 2023) keeps only the 2009 version.
  - Hybrid retrieval with reranking combines keyword match, BM25 (Jieba tokenization) and dense retrieval (FAISS + text2vec). It returns Art. 72 and Art. 74 (2009 amendment), both "valid: 2009-02 ~ 2011-04".
  - Final answer: YAO is eligible for probation.
- Figure 4 caption: the RAG module extracts temporal references and keywords with an LLM, filters candidates to provisions valid at the query time, then fuses keyword, dense and BM25 channels by Reciprocal Rank Fusion.
- 3.2 Basic agentic modules. Each step has four possible outputs:
  - Think: reasoning in <think> tags.
  - Plan: a research strategy in <plan> tags. It is required in the first round and may be refined later.
  - Tool Call: one of {web_search, rag_retrieve, browse_webpage} in <tool_call> tags (schema in Appendix B). web_search and rag_retrieve form a hybrid online-local retrieval design.
  - Answer: the termination action in <answer> tags, which triggers the reward R.
- Section 4: the benchmark is built from over 100,000 candidate questions from LawBench, LexEval, DISC-LawEval and the authors' own annotations. Construction "explicitly reinforces temporal context" in the selected questions.
- Table 1 (benchmark statistics; #Temp. = questions with explicit temporal context, i.e. mentioning a specific year). Train #All / #Temp., test #All / #Temp.:
  - KQA (LawBench): 512 / 11; 128 / 5
  - CCP (LawBench): 512 / 501; 128 / 125
  - PTP (LawBench): 512 / 501; 128 / 125
  - LCA (LawBench): 512 / 71; 128 / 16
  - LCS (LawBench): 512 / 15; 128 / 5
  - LAP (LexEval): 512 / 493; 128 / 123
  - LAR (Ours): 512 / 512; 128 / 128
  - Out-of-domain, 6 tasks (DISC-Law): test only, 768 / 571
  - Total: 3,584 / 2,104 train; 1,664 / 1,098 test
- 4.1 (start): five LawBench tasks that need external knowledge. KQA tests factual legal knowledge by multiple choice; CCP identifies applicable charges from case facts (continues on p. 5).

### Key terms / numbers
- RAG channels: keyword match, BM25 (Jieba), dense (FAISS + text2vec), fused by RRF
- Candidate pool: over 100,000 questions
- Train 3,584 (2,104 temporal); test 1,664 (1,098 temporal)
- KQA, LCA and LCS have few temporal questions (test: 5, 16, 5)

## Page 5

[PDF p. 5](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=5)

**Sections on this page:** 4.1 In-Domain Tasks (end, Legal Article Recitation); 4.2 Out-of-Domain Tasks; 5 Methodology; 5.1 Agentic Legal Toolset (start)

### Summary
- Remaining in-domain tasks: Prison Term Prediction (PTP) predicts the sentence length; Legal Case Analysis (LCA) selects the correct legal conclusion from options; Legal Consultation (LCS) has real legal questions scored by an LLM judge on answer and legal-basis quality; Legal Article Prediction (LAP, from LexEval) predicts the applicable articles. Purely arithmetic tasks are excluded, and sampling is balanced across temporal contexts.
- Legal Article Recitation (LAR) is a new task: the agent must recite the exact text of a given article under a given temporal context. It is scored by ROUGE-L. Law students from Chinese law schools annotated provisions with significant textual changes across amendments in the Criminal Law, Criminal Procedure Law and Civil Procedure Law, over 13 amendment versions from 2000 to 2025 (guidelines in Appendix G). Figure 2 is cited again as evidence of the training-cutoff bias.
- 4.2 Out-of-domain tasks: objective multiple-choice questions with identifiable publication dates from DISC-LawEval, in six professional examination domains (CPA, PAE, NJE, UNGEE, LBK, PFE). The publication year is embedded in each prompt. This gives 768 test instances, of which 571 (74%) carry explicit temporal references.
- Section 5 overview: a legal toolset for broad and precise retrieval with temporal awareness (5.1) and an end-to-end RL pipeline (5.2), shown in Figure 4.
- 5.1 Tools: T = {web_search, rag_retrieve, browse_webpage}. browse_webpage and rag_retrieve each use an auxiliary LLM, for content extraction and for query analysis (Appendix A).
  - Web search: queries an online search API (serper.dev) and returns top-k results with title, URL and snippet. The tool schema limits it to legal information not covered by the local RAG corpus, so statutory queries go to RAG.
  - Browse webpage: fetches URLs from earlier search results and extracts content through a legal reading agent whose prompt (Appendix D) requires verbatim statutory text, complete judicial documents and retained temporal metadata. A cross-tool context store keeps a per-instance log of search results.
  - Temporal-enhanced legal statute RAG: a corpus of 16 major Chinese statutes in all historical amendment versions. Each article chunk carries a validity window (t_from, t_to) for the period in which it was in force.
- The RAG pipeline has four stages:
  - (1) An LLM query analyzer extracts temporal references (as standardized dates), article/chapter identifiers and legal keywords.
  - (2) Temporal filtering keeps provisions whose validity windows overlap the extracted temporal context.
  - (3) Three channels score the filtered candidates: keyword exact match (w_k = 3.0), dense retrieval via FAISS with Chinese legal text embeddings (w_d = 2.0) and BM25 (w_s = 1.0).
  - (4) Reciprocal Rank Fusion merges the three rankings (formula on p. 6).

### Key terms / numbers
- LAR: Criminal Law, Criminal Procedure Law, Civil Procedure Law; 13 versions, 2000–2025
- OOD: 768 questions, 571 (74%) with temporal references
- RAG corpus: 16 statutes, all historical versions, validity window (t_from, t_to) per article chunk
- Channel weights: keyword 3.0, dense 2.0, BM25 1.0

## Page 6

[PDF p. 6](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=6)

**Sections on this page:** 5.1 (end: RRF, Eq. 3); 5.2 Agentic RL Training (Eqs. 4–7); 6 Experiments; 6.1 Baselines; 6.2 Datasets and Metrics (start)

### Summary
- RRF (Eq. 3): score(d) = Σ_{c ∈ {k,d,s}} w_c / (K + r_c(d)), where r_c(d) is the rank of document d in channel c and K = 60. The top-k results come back with full article text and explicit temporal provenance. rag_retrieve covers article-level, version-aware statute matching; web_search and browse_webpage cover judicial interpretations, case analyses and commentary outside the corpus.
- 5.2: training is end-to-end with GRPO plus entropy-based advantage shaping (Fan et al., 2025) on data spanning 13 amendment versions.
- Token-level GRPO (as in DAPO, Yu et al. 2025): for each query (q | t_q) the agent samples G rollouts. The clipped objective (Eq. 4) is normalized by the total number of agent-generated tokens, excluding tool responses. The advantage is A_i = (R_i − mean(R)) / std(R) within the group.
- Advantage shaping (Eq. 5): ψ(H_{i,t}) = min(α · H^detach_{i,t}, |A_{i,t}| / κ), and A^EAS_{i,t} = A_{i,t} + ψ(H_{i,t}). H_{i,t} is the per-token entropy (gradient-detached), α the shaping coefficient, and κ > 1 prevents flipping negative advantages to positive. The stated aim is to amplify the signal on high-entropy planning tokens, such as the decision to add a temporal constraint to a query, and to prevent entropy collapse.
- Reward (Eq. 6): R = 0 if the format check fails (balanced XML tags and a plan in the first round), otherwise SCORE(a, a*, task).
- SCORE (Eq. 7), all binary:
  - LAR: 1[character-level ROUGE-L(a, a*) ≥ 0.95]
  - CCP: unordered match with suffix normalization
  - LCS: LLM judge on answer correctness and legal-basis quality
  - Other tasks: exact match a = a*
- 6.1 Baselines, four groups:
  - (1) Legal LLMs: DISC-LawLLM and LegalDelta, each with and without chain of thought.
  - (2) Vanilla LLMs: GPT-4o-mini, Qwen-2.5-7B (the backbone), and Qwen-3 8B, 14B and 30B-A3B.
  - (3) Large reasoning models: o4-mini, QwQ-32B, Qwen-3-30B-A3B with thinking, and DeepSeek-V3.2.
  - (4) Deep research agents: Search-R1 (base and instruct), DeepResearcher and DeepPlanner. All four use the Qwen-2.5-7B-Instruct backbone and are trained on the authors' legal data.
- 6.2 (start): training set 3,584 samples (512 per in-domain task), in-domain test 896 (128 per task), out-of-domain test 768 (128 per task, 6 tasks). LAR is scored by character-level ROUGE-L.

### Key terms / numbers
- RRF smoothing constant K = 60
- κ > 1 in the shaping term
- LAR training reward threshold: ROUGE-L ≥ 0.95
- Splits: train 3,584; in-domain test 896; OOD test 768

## Page 7

[PDF p. 7](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=7)

**Sections on this page:** Table 2 (in-domain results); Figure 5; 6.2 (end); 6.3 Main Results (in-domain, out-of-domain start)

### Summary
- Table 2 (in-domain results). Columns: LAR (ROUGE-L), LCS (column sub-label "MBE", not defined on the page), then KQA, LAP, CCP, PTP and LCA (accuracy), then Avg. The Setting columns mark Think, Web and RAG. The backbone Qwen-2.5-7B row is highlighted. Values (LAR, LCS, KQA, LAP, CCP, PTP, LCA, Avg.):
  - DISC-LawLLM: 37.41, 7.81, 14.84, 46.88, 54.69, 7.81, 27.34, 28.11
  - DISC-LawLLM (think): 35.37, 8.59, 25.00, 39.84, 53.12, 0.00, 19.53, 25.92
  - LegalDelta: 52.30, 24.61, 47.66, 81.25, 60.94, 20.31, 53.91, 48.71
  - LegalDelta (think): 52.31, 26.17, 45.31, 81.25, 60.16, 17.97, 54.69, 48.27
  - GPT-4o-mini: 17.15, 7.42, 29.69, 13.28, 19.53, 10.94, 16.41, 16.35
  - Qwen-2.5-7B: 36.39, 14.84, 35.94, 68.75, 40.62, 9.38, 31.25, 33.88
  - Qwen-3-8B: 33.53, 28.52, 45.31, 78.12, 37.50, 17.19, 46.88, 41.01
  - Qwen-3-14B: 38.74, 33.59, 52.34, 82.81, 46.88, 8.59, 50.78, 44.82
  - Qwen-3-30B-A3B: 51.27, 41.41, 55.47, 85.16, 42.19, 10.16, 48.44, 47.73
  - o4-mini: 19.92, 18.75, 37.50, 57.03, 34.38, 10.16, 33.59, 30.19
  - QwQ-32B: 39.64, 38.67, 55.47, 53.91, 37.50, 10.16, 53.91, 41.32
  - Qwen-3-30B-A3B (think): 43.14, 37.11, 50.78, 82.81, 46.09, 12.50, 53.91, 46.62
  - DeepSeek-V3.2: 63.30, 42.97, 62.50, 78.12, 43.75, 13.28, 50.00, 50.56
  - Search-R1-base (Think, RAG): 21.38, 16.02, 43.75, 64.06, 22.66, 3.91, 36.72, 29.78
  - Search-R1-instruct (Think, RAG): 35.31, 19.53, 32.81, 65.62, 34.38, 14.84, 39.06, 34.51
  - DeepResearcher (Think, Web): 40.51, 18.75, 39.06, 62.50, 38.28, 13.28, 36.72, 35.59
  - DeepPlanner (Think, Web): 54.02, 20.31, 39.84, 75.00, 36.72, 13.28, 35.16, 39.19
  - LegalSearch-R1 (Think, Web, RAG): 96.73, 35.16, 50.00, 87.50, 62.50, 13.28, 46.09, 55.90
- Figure 5 (tool use and temporal awareness over RL training steps):
  - Top panel, tool call counts: web_search calls rise over training and are the most frequent near the end. rag_retrieve calls rise early, then fall in the last steps. browse_webpage stays lowest throughout.
  - Bottom panel: temporally constrained queries (web_search, rag_retrieve and their total) increase over training.
- 6.2 (end): LCS is scored by an LLM judge on answer correctness and legal basis. KQA, LAP, CCP, PTP and LCA use accuracy, as do all out-of-domain tasks. Training rewards differ from evaluation metrics for two tasks:
  - LAR is trained with the binary ROUGE-L ≥ 0.95 reward but evaluated with continuous ROUGE-L.
  - LCS training gives reward 1 only if both answer and legal basis are judged correct, while evaluation reports the mean of the two judge scores.
- 6.3 In-domain results:
  - LegalSearch-R1 averages 55.90. This is 42.7% above the best deep research baseline, DeepPlanner (39.19), and 10.6% above the best reasoning model, DeepSeek-V3.2 (50.56).
  - LegalDelta reaches 48.71 without thinking and 48.27 with it. DISC-LawLLM is below 30 in both settings.
  - Vanilla Qwen models rise from 33.88 (Qwen-2.5-7B) to 47.73 (Qwen-3-30B-A3B).
- On LAR, LegalSearch-R1 reaches 96.73 ROUGE-L, more than 33 points above DeepSeek-V3.2 (63.30) and more than 42 points above every deep research agent. The authors attribute this to the local statute RAG. Without LAR, the agent is still 33.7% above DeepPlanner and "competitive with" DeepSeek-V3.2.
- In Table 2, LegalSearch-R1 has the top score on LAR, LAP (87.50 vs 85.16 for Qwen-3-30B-A3B) and CCP (62.50 vs 60.94 for LegalDelta). On the other four columns it is below the best baseline: LCS 35.16 vs 42.97 (DeepSeek-V3.2), KQA 50.00 vs 62.50 (DeepSeek-V3.2), PTP 13.28 vs 20.31 (LegalDelta) and LCA 46.09 vs 54.69 (LegalDelta with thinking).
- Out-of-domain results start here and continue on p. 8.

### Key terms / numbers
- In-domain Avg.: LegalSearch-R1 55.90; DeepSeek-V3.2 50.56; LegalDelta 48.71; DeepPlanner 39.19; Qwen-2.5-7B 33.88
- LAR ROUGE-L: 96.73 vs 63.30 (DeepSeek-V3.2) vs 54.02 (DeepPlanner)
- Relative gains: +42.7% over DeepPlanner, +10.6% over DeepSeek-V3.2, +33.7% over DeepPlanner without LAR

## Page 8

[PDF p. 8](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=8)

**Sections on this page:** 6.3 (out-of-domain end); 6.4 Temporal Consistency Analysis; 6.5 Effect of Temporal-Enhanced RAG (Figure 6); 6.6 Case Study; 7 Conclusion

### Summary
- Out-of-domain (6 professional examination tasks, Table 4 on p. 14): LegalSearch-R1 scores 63.67. The best deep research baseline is DeepPlanner (53.91) and the best legal LLM is LegalDelta (49.35). Qwen-3-30B-A3B (63.80) and DeepSeek-V3.2 (66.41) score higher; the paper calls the 7B agent "competitive" with these models, which have 4× to 30× more parameters.
- 6.4 Temporal consistency:
  - Over all deep research agents (Figure 3), baselines issue 97 to 227 queries with explicit temporal references, against 502 (in-domain) and 537 (out-of-domain) for LegalSearch-R1, a 121% to 454% increase. The authors attribute the gap to RL training, since all agents share backbone and system prompt.
  - Figure 5 covers 112 training steps; temporal queries rise from about 100 to over 250, with the largest growth in web search temporal queries. The authors state this happens without explicit supervision of query formulation.
  - Combining this with Figure 2, the section states that LegalSearch-R1 achieves a 57.7% to 80.3% improvement on temporal consistency. The page gives no formula for this range.
- 6.5 RAG ablation: a variant without rag_retrieve (only web_search and browse_webpage), with all else equal, reaches a converged training reward of 0.469 against 0.561 with RAG (Figure 6). The section repeats that the full model reaches 96.73 ROUGE-L on LAR while baselines without structured statute retrieval stay below 63.30. Figure 6 shows only training reward curves; the page reports no test scores for the variant without RAG.
- 6.6 Case study (Appendix H): an inheritance dispute with events in 2001–2004.
  - The agent first uses web_search and learns that the priority of notarized wills changed with the 2021 Civil Code. It then calls rag_retrieve.
  - The temporal filter returns the pre-amendment Inheritance Law instead of the post-2021 Civil Code provisions. The agent applies Inheritance Law Art. 20, under which audio-recorded wills cannot override notarized wills, and answers correctly.
  - The authors state that baselines without temporal filtering apply the current Civil Code and reach the opposite conclusion.
- 7 Conclusion: restates the two challenges (temporal inconsistency, imprecise statute matching), the method (temporally indexed RL training, local statute RAG plus web search, entropy-based advantage shaping) and the claim that the agent beats the baselines with out-of-domain generalization.

### Key terms / numbers
- OOD Avg.: LegalSearch-R1 63.67; DeepSeek-V3.2 66.41; Qwen-3-30B-A3B 63.80; DeepPlanner 53.91; LegalDelta 49.35
- Temporal queries: +121% to +454% over baselines
- Training reward with / without RAG: 0.561 / 0.469
- Training length: 112 steps

## Page 9

[PDF p. 9](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=9)

**Sections on this page:** Limitations; Ethics Statement; References (start)

### Summary
- Limitations:
  - All work uses the Chinese legal system and Chinese-language statutes and tasks. Transfer to other systems, especially common law jurisdictions that rely more on precedent, and multilingual performance are not tested.
  - LRAS is excluded as a baseline because its weights are not public.
  - Fuzi-Mingcha and HanFei are excluded because their outputs could not be parsed into the required <answer> format.
  - The RAG corpus indexes only statutory provisions, not judicial precedents or case law. The authors relate this to the civil law tradition and leave case law to future work.
- Ethics statement:
  - Tasks come from public datasets (LawBench, LexEval, DISC-LawEval) under open-source academic licenses.
  - LAR annotators are law students paid 15 USD per hour, which the authors state is above the local minimum wage. The annotated data contains only public statutory text and no personal information.
  - The framework and benchmark are released for academic research only. Search (serper.dev) and LLM APIs (openrouter.ai) were used under their terms of service.
- References (start), alphabetical:
  - General LLMs: GPT-4 technical report, DeepSeek-R1, DeepSeek-V3.
  - Agentic search: Open Deep Search; ReSearch (Chen et al.).
  - Temporal legal benchmark: LexTime (temporal ordering of legal events, Findings of EMNLP 2025).
  - Legal LLMs: Unilaw-R1, SaulLM-7B, ChatLaw, LegalΔ (LegalDelta).
  - The first lines of GoldCoin (Fan et al., 2024, privacy law grounding).

### Key terms / numbers
- Scope: Chinese civil law statutes only; no case law in the RAG corpus
- Annotator pay: 15 USD per hour
- Excluded baselines: LRAS, Fuzi-Mingcha, HanFei

## Page 10

[PDF p. 10](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=10)

**Sections on this page:** References (continued)

### Summary
- References continue (alphabetical, Fan to Shao):
  - GoldCoin (EMNLP 2024, end of entry); DeepPlanner (Fan et al., 2025, advantage shaping for deep research agents).
  - Legal benchmarks and models: LawBench (Fei et al., 2023), InternLM-Law (COLING 2025), LegalBench (Guha et al., 2023), HanFei-1.0, Lawyer LLaMA, LexEval (NeurIPS 2024).
  - Legal retrieval and QA: SAILER (legal case retrieval), LeCaRD (Chinese legal case retrieval, SIGIR 2021), interpretable long-form legal QA with RAG (Louis et al., AAAI 2024), LRAGE (legal RAG evaluation tool).
  - Search agents: Search-R1, WebThinker, Gemini Deep Research, OpenAI Deep Research system card.
  - Foundations: Fuller, The Morality of Law (1969); the RAG survey (Gao et al., 2024); the original RAG paper (Lewis et al.).
  - Models and training: OpenAI o1 system card; Qwen2.5 technical report; VERL (ByteDance Seed, 2025); DeepSeekMath (Shao et al., 2024, the source of GRPO).

### Key terms / numbers
- GRPO source: DeepSeekMath (Shao et al., 2024)
- Training framework cited: VERL (ByteDance Seed, 2025)

## Page 11

[PDF p. 11](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=11)

**Sections on this page:** References (end); Appendix A Implementation Details (start)

### Summary
- References end (Song to Zhou):
  - RL search agents: R1-Searcher, EvolveSearch, DeepResearcher.
  - Temporal generalization of legal models: LexTempus (ACL 2025, dynamic mixture of experts), ChronosLex (ACL 2024, time-aware incremental training). Fresh knowledge: FreshLLMs (Findings of ACL 2024).
  - Legal knowledge update: LeKUBE, a knowledge update benchmark for the legal domain (Wang et al., SIGIR-AP 2024).
  - Legal agents: L-MARS (legal multi-agent workflow with agentic search), LRAS (legal reasoning with agentic search).
  - Legal LLMs and reasoning: Fuzi.mingcha, DISC-LawLLM, SyLeR (syllogistic legal reasoning, CIKM), LawGPT, and interpretable legal judgment prediction (Zhong et al., AAAI 2020).
  - Models and RL: Qwen3 technical report, ReAct, DAPO (RL system at scale).
- Appendix A (start):
  - Backbone: Qwen2.5-7B-Instruct.
  - Auxiliary LLM inside browse_webpage (content extraction) and rag_retrieve (query analysis): Qwen3-30B-A3B.
  - RL uses asynchronous multi-turn rollouts in VERL, with FSDP parameter and optimizer offloading and Ulysses sequence parallelism (size 4), and full-parameter fine-tuning (continues on p. 12).

### Key terms / numbers
- Backbone: Qwen2.5-7B-Instruct; auxiliary tool LLM: Qwen3-30B-A3B
- Sequence parallelism size: 4

## Page 12

[PDF p. 12](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=12)

**Sections on this page:** Appendix A (end, Table 3); B Tool Schema; C System Prompt; D Tool-Specific Prompts; E Out-of-Domain Results; F Task Examples

### Summary
- Appendix A (end): training runs on a single node with 8 NVIDIA H100 GPUs. Evaluation uses temperature 0 (greedy decoding) and one rollout per prompt.
- Table 3 (training configuration):
  - Global batch size 64; concurrent rollouts G = 8; 112 training steps; learning rate 1 × 10^-6.
  - EAS coefficient α = 0.1; clipping factor κ = 2; KL loss coefficient 0; entropy coefficient 0; clip ratio ε = 0.2.
  - Max prompt length 4,096; max response length 28,671; max context length 32,767; max assistant turns 15.
  - Rollout temperature 1.0; top-p 1.0.
- B Tool schema (Figure 10): each tool has a name, a natural-language description and a parameter specification. web_search is limited to legal information not in the local corpus, rag_retrieve to Chinese statutory provisions across all temporal versions, and browse_webpage to URLs from earlier searches. The schemas are part of the system prompt.
- C System prompt (Figure 7): the agent is a Chinese legal research assistant and is told that its parametric legal knowledge may be incomplete or outdated. It may not use information not obtained through tool calls. The required format is think-plan in the first round, think-tool_call in later rounds and think-answer in the final round. Routing rules send statutory queries to rag_retrieve and other legal questions to web_search.
- D Tool-specific prompts:
  - browse_webpage uses a reading agent (Figure 8) that keeps statutory text verbatim, extracts judicial documents completely and keeps temporal metadata such as effective dates and revision history.
  - rag_retrieve uses an LLM query analyzer (Figure 9) that extracts temporal references as standardized date ranges, article/chapter identifiers converted to Chinese numerals, and keywords. Temporal filtering and hybrid search follow.
- E Out-of-domain results: six unseen examination tasks from DISC-LawEval:
  - Certified Public Accountant (CPA), Patent Agent (PAE), National Judicial (NJE), Unified National Graduate Entrance (UNGEE), Legal Basic Knowledge (LBK) and Professional Fundamentals (PFE).
  - They cover areas of Chinese law beyond the criminal and civil focus of the in-domain tasks. Full results are in Table 4 (p. 14).
- F Task examples: one example per task, translated from Chinese, in Figure 11 (in-domain) and Figure 12 (out-of-domain).

### Key terms / numbers
- Hardware: 1 node, 8 × H100
- G = 8 rollouts, 112 steps, lr 1e-6, α = 0.1, κ = 2, max 15 assistant turns
- Evaluation: greedy decoding, temperature 0, single rollout

## Page 13

[PDF p. 13](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=13)

**Sections on this page:** Appendix G Annotation Guidelines for Legal Article Recitation; H Case Study (introduction)

### Summary
- Appendix G: annotators are law students from Chinese law schools paid 15 USD per hour. They identify provisions with significant revisions across amendment versions of the Criminal Law, Criminal Procedure Law and Civil Procedure Law (instructions in Figure 13). The resulting corpus covers 13 amendment versions from 2000 to 2025. Each provision has a validity window (t_from, t_to) for the period in which it was in force.
- Appendix H: introduces the Legal Case Analysis (LCA) example shown in Figure 14 (p. 18). The agent first uses web_search for general legal theory, then rag_retrieve for exact statutory provisions when web results are not precise enough for article-level reasoning.
- The rest of the page is blank.

### Key terms / numbers
- LAR source laws: Criminal Law, Criminal Procedure Law, Civil Procedure Law
- 13 amendment versions, 2000–2025; validity window (t_from, t_to) per provision

## Page 14

[PDF p. 14](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=14)

**Sections on this page:** Table 4 (out-of-domain results); Figure 7 (system prompt)

### Summary
- Table 4 (out-of-domain accuracy on six examination tasks). Values (CPA, PAE, NJE, UNGEE, LBK, PFE, Avg.):
  - DISC-LawLLM: 59.38, 1.56, 3.91, 11.72, 39.84, 41.41, 19.01
  - DISC-LawLLM (think): 39.06, 10.94, 7.03, 35.94, 51.56, 64.06, 34.77
  - LegalDelta: 56.25, 40.62, 34.38, 53.12, 45.31, 50.78, 46.74
  - LegalDelta (think): 59.38, 36.72, 34.38, 57.81, 52.34, 55.47, 49.35
  - GPT-4o-mini: 28.91, 22.66, 23.44, 35.94, 41.41, 44.53, 32.81
  - Qwen-2.5-7B: 58.59, 26.56, 28.12, 53.12, 65.62, 65.62, 49.61
  - Qwen-3-8B: 58.59, 32.03, 39.06, 65.62, 75.00, 79.69, 58.33
  - Qwen-3-14B: 71.09, 42.97, 41.41, 61.72, 76.56, 84.38, 63.02
  - Qwen-3-30B-A3B: 76.56, 43.75, 40.62, 64.84, 72.66, 84.38, 63.80
  - o4-mini: 48.44, 36.72, 28.91, 51.56, 63.28, 66.41, 49.22
  - QwQ-32B: 75.00, 33.59, 38.28, 53.91, 60.94, 81.25, 57.16
  - Qwen-3-30B-A3B (LRM group): 75.78, 44.53, 42.19, 71.09, 78.12, 85.94, 66.28
  - DeepSeek-V3.2: 79.69, 42.19, 42.97, 65.62, 80.47, 87.50, 66.41
  - Search-R1-base: 57.03, 28.12, 24.22, 60.16, 65.62, 78.12, 52.21
  - Search-R1-instruct: 50.00, 25.00, 28.91, 51.56, 61.72, 69.53, 47.79
  - DeepResearcher: 52.34, 23.43, 27.34, 54.69, 60.94, 71.88, 48.43
  - DeepPlanner: 63.28, 27.34, 25.78, 59.38, 67.19, 80.47, 53.91
  - LegalSearch-R1: 70.31, 42.19, 41.41, 70.31, 74.22, 83.59, 63.67
- Two points to note in Table 4:
  - The first DISC-LawLLM row gives Avg. 19.01, but its six listed values average 26.30 (the other rows match their averages). Check the values against the PDF before citing them.
  - In this table the Think column is unchecked for QwQ-32B and Qwen-3-30B-A3B in the LRM group, while Table 2 marks both with Think.
- Per task, LegalSearch-R1 has the best CPA score among the deep research agents (70.31 vs 63.28 for DeepPlanner) but is below DeepSeek-V3.2 (79.69), both Qwen-3-30B-A3B rows (76.56, 75.78), QwQ-32B (75.00) and Qwen-3-14B (71.09). On PAE and NJE it ties or trails the larger Qwen-3 models and DeepSeek-V3.2. Its UNGEE score (70.31) is second after Qwen-3-30B-A3B in the LRM group (71.09).
- Figure 7 (system prompt used in training and evaluation):
  - Background: "Today's date is {current_date}", a professional Chinese legal research assistant whose legal knowledge may be incomplete or outdated, who must use tools to retrieve authentic provisions.
  - Task: no information may be used that was not obtained through search tools. The agent first writes a search plan, then calls tools, then gives a traceable analysis.
  - Mandatory requirements: <think> and <plan> in the first round, every round begins with <think>, and <think> plus <answer> in the final round.
  - Routing rules: questions naming specific provisions ("Article X", "Criminal Law", "Civil Code") go to rag_retrieve. Legal theory, rule-of-law principles, institutional development, case analysis and judicial practice go to web_search.

### Key terms / numbers
- OOD Avg.: LegalSearch-R1 63.67; DeepSeek-V3.2 66.41; Qwen-3-30B-A3B 63.80 (66.28 in the LRM group); DeepPlanner 53.91
- Backbone Qwen-2.5-7B OOD Avg.: 49.61
- System prompt variable: {current_date}

## Page 15

[PDF p. 15](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=15)

**Sections on this page:** Figure 8 (reading agent prompt); Figure 9 (RAG query analysis prompt)

### Summary
- Figure 8 (extraction prompt of the browse_webpage reading agent): the reader gets the main question, the current sub-question, the context so far and one page of a webpage with its index. It extracts information that is new relative to the context and helpful for the question. Special requirements:
  - (1) Keep original Chinese legal provisions (Civil Code, Criminal Law, administrative regulations, judicial interpretations) verbatim.
  - (2) Extract judicial documents, penalty decisions, case details and article-application reasoning as completely as possible.
  - (3) Retain effective dates, version identifiers and revision history.
  - (4) Skip content unrelated to Chinese law but record anything possibly relevant.
  - (5) Extract scholarly interpretations, controversies and expert opinions.
  - Output fields: <extracted_info>, <page_down> (yes/no) and <short_summary>.
- Figure 9 (query analysis prompt of rag_retrieve): returns JSON with three fields:
  - time_info: YYYY-MM-DD dates. A partial date is expanded to a range, e.g. "2024" becomes ["2024-01-01", "2024-12-31"]. All periods mentioned are extracted; the list is empty if none.
  - chapter_info: article or chapter references in full Chinese numeral form, e.g. "Criminal Law Art. 3" becomes "Article Three".
  - keywords: complete legal terms from the query, including sub-terms of compound words (e.g. "intentional homicide" also yields "intentional").
  - Output format: {"time_info": [], "chapter_info": [], "keywords": []}.

### Key terms / numbers
- Query analysis fields: time_info, chapter_info, keywords
- Year-only dates expand to the full calendar year

## Page 16

[PDF p. 16](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=16)

**Sections on this page:** Figure 10 (tool schema); Figure 11 (in-domain task examples)

### Summary
- Figure 10 (tool schema in YAML):
  - web_search: "Search the internet for legal information related to the user's question and legal provisions not covered by rag_retrieve". Parameter query is an array of strings, e.g. "Article 3 of the 2014 Administrative Penalty Law".
  - browse_webpage: parameter url_list; the URLs must come from earlier web_search results.
  - rag_retrieve: retrieves Chinese legal provisions from the local corpus, "covering all temporal versions of 16 statutes including Criminal Law, Civil Code, Criminal/Civil Procedure Law, and others". Parameter query is an array of strings, e.g. "2015 intentional homicide".
- Figure 11 (one in-domain example per task, translated from Chinese):
  - KQA: a multiple-choice question on international factoring (answer ABCD).
  - CCP: forged identity documents used to obtain 6 debit cards (answer: obstructing credit card management).
  - PTP: an unauthorized mountain burn that spread over 97.5 mu (6.5 ha) with 42,000 RMB losses, under Criminal Law Art. 115 (answer: 12 months).
  - LAR: "It is now March 2004. Please recite in full the text of Article 46 of the Criminal Procedure Law currently in effect." The answer is the article text on evidence and confessions.
  - LAP: 26 protected quails caught in the closed season, options Art. 89, 237, 63 and 341 (answer D, Art. 341).
  - LCA: two co-offenders sentenced to 3 and 5 years for the same robbery (answer: equality before criminal law).
  - LCS: severance for an employee in Shanghai. The answer cites Labor Law Art. 47 (one month's salary per year of service).

### Key terms / numbers
- rag_retrieve corpus: all temporal versions of 16 statutes
- LAR prompt pattern: "It is now <month year>. Please recite ... currently in effect."

## Page 17

[PDF p. 17](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=17)

**Sections on this page:** Figure 12 (out-of-domain task examples); Figure 13 (LAR annotation guidelines)

### Summary
- Figure 12 (one out-of-domain example per task, each with an embedded year tag except LBK):
  - CPA [Year 2015]: resource tax on washed coal (answer A, 400).
  - PAE [Year 2021]: non-compliant patent applicant entries (answer ABCD).
  - NJE [Year 2019]: online chocolate purchase with misleading origin (answer AC: return within 7 days, claim 3,000 RMB damages).
  - UNGEE [Year 2017]: first-order heirs after a death in May 2015 (answer ABC).
  - LBK (no year tag shown): warranty against rights defects in a sales contract (answer D).
  - PFE [Year 2017]: which person is not a civil servant (answer C, a state-owned enterprise worker).
- Figure 13 (annotation guidelines for LAR):
  - Objective: identify provisions with significant revisions across amendment versions of the Criminal Law, Criminal Procedure Law and Civil Procedure Law.
  - Selection criteria (at least one must hold): (1) the revised text differs from the original by more than 20% in character count; (2) the revision changes legal meaning or applicability, e.g. adds or removes qualifying conditions, changes sentencing ranges or reverses legal presumptions.
  - Data format: a pre-revision entry (article number, amendment effective date, full text) and a post-revision entry (revised article number if renumbered, amendment effective date, full revised text).

### Key terms / numbers
- LAR selection threshold: more than 20% character-count difference, or a clear semantic change
- Each annotated pair: article number, effective date, full text before and after

## Page 18

[PDF p. 18](../13-fan-2026-legalsearch-r1/legalsearch-r1.pdf#page=18)

**Sections on this page:** Figure 14 (case study trajectory)

### Summary
- Figure 14 (LCA task, answer C): a couple made a holographic will (2001), a notarized will (2002) and an audio-recorded will (2004), each reassigning rooms; both spouses died in 2004. Which will should the court follow? Options: A audio-recorded, B holographic, C notarized, D statutory succession.
- The trajectory:
  - The first <think> notes that the events occurred in 2001–2004 and that the law in force at that time must be determined. The <plan> has three steps: web search on will priority with attention to temporal changes, RAG retrieval with temporal context 2004, then applying the statute in force.
  - web_search with two queries on will priority returns three results. One says that after the Civil Code took effect on 1 January 2021, notarized wills lost automatic priority and Art. 1142 makes the last will prevail. Another says that before the Civil Code, notarized wills had absolute priority under Art. 20 of the Inheritance Law (1985). A third says courts must determine the applicable law by when the testamentary acts occurred.
  - rag_retrieve with ["2004 notarized will", "2004 audio-recorded will"] returns Civil Code Art. 1142 (effective 2021.01.01), Civil Code Art. 1139, and Inheritance Law Art. 20 (effective 1985–2020): "Holographic, dictated, audio-recorded, and oral wills may not revoke or alter a notarized will."
  - The final <think> applies the old Inheritance Law Art. 20 to the 2001–2004 events. The 2004 audio-recorded will cannot override the 2002 notarized will, so the answer is C, marked correct.
- In this trajectory the RAG response also contains the post-2021 Civil Code articles next to the old Inheritance Law article, and the agent itself picks the version that applies to the case dates.
- Caption: the agent combines web_search for general analysis with rag_retrieve for exact statutes and identifies the correct legal regime (pre-Civil Code Inheritance Law) from when the events occurred.

### Key terms / numbers
- Case dates: wills 2001, 2002, 2004; deaths 2004
- Inheritance Law Art. 20 in force 1985–2020; Civil Code Art. 1142 in force from 2021-01-01
