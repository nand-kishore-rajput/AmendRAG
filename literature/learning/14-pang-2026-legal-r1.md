# 14. Legal-R1: Agentic Legal Retrieval: summary by page

Paper: [legal-r1.pdf](../14-pang-2026-legal-r1/legal-r1.pdf) (21 pages) · Entry: [entry.md](../14-pang-2026-legal-r1/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../14-pang-2026-legal-r1/legal-r1.pdf#page=1)): Title and authors; Abstract; Figure 1; 1 Introduction (start)
- [Page 2](#page-2) ([PDF p. 2](../14-pang-2026-legal-r1/legal-r1.pdf#page=2)): 1 Introduction (end, contributions); 2 Related Work (Retrieval-Augmented Generation; Tool-Augmented Agents, start)
- [Page 3](#page-3) ([PDF p. 3](../14-pang-2026-legal-r1/legal-r1.pdf#page=3)): Figure 2; 2 Related Work (Tool-Augmented Agents, end; LLMs and Agents in the Legal Domain); 3 Method; 3.1 Problem Formulation; 3.2 Agentic Legal Retrieval (start)
- [Page 4](#page-4) ([PDF p. 4](../14-pang-2026-legal-r1/legal-r1.pdf#page=4)): 3.2 (continued); 3.2.1 Lawyer Agent; 3.2.2 Legal Assistant Agent; 3.2.3 Judge Agent; 3.3 Lawyer Agent Training (start)
- [Page 5](#page-5) ([PDF p. 5](../14-pang-2026-legal-r1/legal-r1.pdf#page=5)): 3.3 (Trajectory Synthesis, Evidence-Masked SFT, Trajectory-Aware RL); Figure 3; 4 Data Construction; 4.1 Legal Knowledge Base (start)
- [Page 6](#page-6) ([PDF p. 6](../14-pang-2026-legal-r1/legal-r1.pdf#page=6)): Table 1 (main results); 4.1 (end: authority and sentencing annotations); 4.2 Training Data Construction; 5 Experiments; 5.1 Setup (start)
- [Page 7](#page-7) ([PDF p. 7](../14-pang-2026-legal-r1/legal-r1.pdf#page=7)): Figure 4; Figure 5; 5.1 Setup (end: implementation, baselines); 5.2 Results and Discussion (main results, efficiency, ablation study start)
- [Page 8](#page-8) ([PDF p. 8](../14-pang-2026-legal-r1/legal-r1.pdf#page=8)): Table 2 (ablation); Table 3 (case study); Table 4 (LawBench ablations); Table 5 (statute retrieval); 5.2 (ablation end, adaptive retrieval, statute retrieval quality, case study start)
- [Page 9](#page-9) ([PDF p. 9](../14-pang-2026-legal-r1/legal-r1.pdf#page=9)): Table 6 (SFT vs RL); 5.2 (case study end, SFT vs RL); 6 Conclusion; Limitations; References (start)
- [Page 10](#page-10) ([PDF p. 10](../14-pang-2026-legal-r1/legal-r1.pdf#page=10)): References (continued)
- [Page 11](#page-11) ([PDF p. 11](../14-pang-2026-legal-r1/legal-r1.pdf#page=11)): References (end); Appendix A Prompts (A.1–A.3); Appendix B Reproducibility (B.1, B.2 start)
- [Page 12](#page-12) ([PDF p. 12](../14-pang-2026-legal-r1/legal-r1.pdf#page=12)): B.2 (end: reward weights); B.3 System Deployment and Inference Pipeline; B.4 Serving Cost and Throughput; Appendix C LawBench Efficiency Analysis; Appendix D LawBench 1-1 Statute Retrieval Case Study (start)
- [Page 13](#page-13) ([PDF p. 13](../14-pang-2026-legal-r1/legal-r1.pdf#page=13)): Table 7 (accuracy-cost); Appendix D (end); Appendix E Full Trajectory on Case Study; Appendix F Legal Knowledge Base Annotation Details (F.1 Authority Tier, F.2 PSI start)
- [Page 14](#page-14) ([PDF p. 14](../14-pang-2026-legal-r1/legal-r1.pdf#page=14)): F.2 (end); Appendix G Details of Training Data Construction (G.1, G.2, G.3 start)
- [Page 15](#page-15) ([PDF p. 15](../14-pang-2026-legal-r1/legal-r1.pdf#page=15)): Table 8 (PSI examples); G.3 (end); G.4 Fingerprint-Based Data Contamination Filtering; G.5 Answer Leakage Suppression (start)
- [Page 16](#page-16) ([PDF p. 16](../14-pang-2026-legal-r1/legal-r1.pdf#page=16)): Table 9 (training data distribution); G.5 (end); G.6 Rule-Driven Heuristic Distractor Design (start)
- [Page 17](#page-17) ([PDF p. 17](../14-pang-2026-legal-r1/legal-r1.pdf#page=17)): G.6 (end); G.7 Quality Control and Final Dataset Assembly; Appendix H The Use of Large Language Models; Appendix I Potential Risks
- [Page 18](#page-18) ([PDF p. 18](../14-pang-2026-legal-r1/legal-r1.pdf#page=18)): Figure 6 (full case-study trajectory)
- [Page 19](#page-19) ([PDF p. 19](../14-pang-2026-legal-r1/legal-r1.pdf#page=19)): Figure 7 (normative evidence reranking prompt)
- [Page 20](#page-20) ([PDF p. 20](../14-pang-2026-legal-r1/legal-r1.pdf#page=20)): Figure 8 (precedent summarization prompt); Figure 9 (judge answer prompt)
- [Page 21](#page-21) ([PDF p. 21](../14-pang-2026-legal-r1/legal-r1.pdf#page=21)): Figure 10 (case-study trajectory, same content as Figure 6)

## Page 1

[PDF p. 1](../14-pang-2026-legal-r1/legal-r1.pdf#page=1)

**Sections on this page:** Title and authors; Abstract; Figure 1; 1 Introduction (start)

### Summary
- Title: "Legal-R1: Agentic Retrieval for Evidence-Based Legal Reasoning", by Huaiwen Pang, Jiale Han, Junying Chen, Wenjun Xiao and Benyou Wang (The Chinese University of Hong Kong, Shenzhen; Shenzhen Loop Area Institute; Shenzhen Shenten Digital Technology Co., Ltd.). arXiv:2610.18611v1 [cs.CL], 13 Oct 2026. Pang and Han are equal contributors; Han and Wang are corresponding authors.
- Abstract: legal answers must rest on "legally valid and citable evidence". One-shot semantic matching in standard RAG is called insufficient when evidence must be selected by authority, applicability and diversity across heterogeneous sources.
- Legal-R1 splits legal reasoning into three agents:
  - a Lawyer agent that learns when to retrieve, which legal source to query, what evidence to seek and when the evidence is sufficient;
  - a Legal Assistant agent that retrieves from normative sources and precedent cases with authority-aware and diversity-aware selection;
  - a Judge agent that writes the final answer from the full evidence trajectory.
- Only the Lawyer agent is post-trained, with masked supervised fine-tuning and trajectory-aware reinforcement learning. The abstract reports gains over general-purpose, legal-specific and retrieval-augmented baselines on Chinese legal benchmarks.
- Code, model and data: github.com/killerqueen-wonder/Legal-R1 (footnote 1).
- Figure 1 contrasts three set-ups: no retrieval (question to LLM to answer; labelled "hallucinated, no evidence"), one-shot retrieval (question, search, LLM, answer; labelled "partial, low-authority") and Legal-R1 (a multi-turn think, retrieval, response loop run by the Lawyer agent; labelled "comprehensive, authoritative, diverse").
- Introduction: a trustworthy legal answer needs evidence that is valid, applicable and citable. The evidence is spread over laws, judicial interpretations and precedent cases. It must meet constraints named as "authority hierarchy, temporal validity, jurisdictional fit, and applicability to the target facts" (citing Van Opijnen and Santos, 2017). The authors call legal QA "a problem of evidence construction rather than plain information lookup".
- Problems with current LLMs: parametric legal knowledge can be "incomplete, outdated, or unsupported by explicit citations". Conventional RAG retrieves a fixed set of passages and does not decide whether more retrieval is needed. A semantically similar case can miss the legal issue, and retrieved cases can come from lower-authority courts or repeat the same sentencing outcome.

### Key terms / numbers
- Three agents: Lawyer, Legal Assistant, Judge
- Only the Lawyer agent is trained
- Constraints named in the introduction: authority hierarchy, temporal validity, jurisdictional fit, applicability

## Page 2

[PDF p. 2](../14-pang-2026-legal-r1/legal-r1.pdf#page=2)

**Sections on this page:** 1 Introduction (end, contributions); 2 Related Work (Retrieval-Augmented Generation; Tool-Augmented Agents, start)

### Summary
- General agentic retrieval asks what information is needed. Legal agentic retrieval asks which legal norms and precedents are needed to support a verifiable answer. The agent decides whether to retrieve, which source to query, what to retrieve and whether the evidence is sufficient.
- Roles:
  - Lawyer agent: plans multi-turn evidence seeking, identifies missing evidence, chooses a retrieval action, writes source-specific queries and decides when to stop.
  - Legal Assistant agent: searches legal norms (laws and judicial interpretations) and retrieves precedent cases with authority-aware and diversity-aware selection.
  - Judge agent: generates the answer from the question and the complete retrieval trajectory.
- Training only the Lawyer agent separates retrieval planning from answer generation, so the trained Lawyer can be paired with different Judge agents. Training data are multi-turn retrieval trajectories synthesised from a structured legal QA dataset. Masked SFT teaches the retrieval protocol without memorising retrieved evidence, and trajectory-aware RL then improves source selection, query construction and stopping.
- The introduction claims stronger results than RAG-based legal systems on LexEval and LawBench, and that post-training and authority- and diversity-aware precedent reranking each help.
- Three contributions: (1) a multi-agent workflow for evidence planning, retrieval and answer generation; (2) Legal-R1, which post-trains the Lawyer agent to learn an evidence-seeking policy; (3) experiments and ablations on several Chinese legal benchmarks.
- Related work, RAG: RAG has moved from embedding lookup to hybrid lexical-semantic search (Lewis et al., 2020; Karpukhin et al., 2020) and to LLM rerankers (Sun et al., 2023; Nogueira et al., 2020). The authors state that conventional RAG treats documents as independent text blocks and ignores structured attributes such as judicial hierarchy or sentencing variation (Gao et al., 2023). Their reranker adds an authority hierarchy score and a punishment severity index (PSI) to a modified maximal marginal relevance (MMR) formula (Carbonell and Goldstein, 1998).
- Related work, tool-augmented agents (start): agents call external APIs and solve multi-step tasks (Yao et al., 2022; Schick et al., 2023).

### Key terms / numbers
- PSI = punishment severity index
- MMR = maximal marginal relevance
- Benchmarks: LexEval, LawBench

## Page 3

[PDF p. 3](../14-pang-2026-legal-r1/legal-r1.pdf#page=3)

**Sections on this page:** Figure 2; 2 Related Work (Tool-Augmented Agents, end; LLMs and Agents in the Legal Domain); 3 Method; 3.1 Problem Formulation; 3.2 Agentic Legal Retrieval (start)

### Summary
- Figure 2 (workflow overview):
  - The legal database has three parts: Chinese laws and regulations, judicial interpretations of Chinese law, and Chinese criminal case judgments.
  - The Lawyer agent ("Direct Court Proceedings") runs a think, case retrieval or law retrieval, rethink loop.
  - Law retrieval goes to a Legal Assistant path: retrieval query and context, then hybrid retrieval, then LLM rerank and filter.
  - Case retrieval goes to a second Legal Assistant path: target cases and circumstances, then hybrid retrieval, then MMR rerank, then LLM summary.
  - After rethink, the Judge agent ("Final Judgement") produces the answer.
- Tool-augmented agents (end): RL post-training such as GRPO (Shao et al., 2024; Guo et al., 2025) has mostly been applied in verifiable settings such as maths and code (Cobbe et al., 2021). Law has no such verification function. The authors adapt GRPO through "a multi-tier dense reward function anchored by a fine-tuned critique model".
- Legal LLMs and agents: prior work prompts general models or fine-tunes on legal corpora (Xiao et al., 2018; Fei et al., 2024). Multi-agent legal pipelines and synthetic training data exist (Yue et al., 2023; Wang et al., 2023), but the authors say legal models are mostly single-turn and synthetic data risk train-test contamination and option overlap (Xu et al., 2024). Their data pipeline adds fingerprint-based contamination filtering and heuristic distractor sampling.
- 3.1 Problem formulation: given a legal question q, generate an evidence-grounded answer a from a knowledge base K = K_norm ∪ K_case. K_norm holds laws, regulations and judicial interpretations; K_case holds criminal judgment cases.
- Evidence quality is defined by three properties: comprehensive (covers the key legal issues in q), authoritative (valid, authoritative sources) and diverse (precedents that vary in fact pattern and outcome). The task is to decide what to retrieve, from which source, and when to stop.

### Key terms / numbers
- K = K_norm ∪ K_case
- Evidence properties: comprehensive, authoritative, diverse
- GRPO = Group Relative Policy Optimization

## Page 4

[PDF p. 4](../14-pang-2026-legal-r1/legal-r1.pdf#page=4)

**Sections on this page:** 3.2 (continued); 3.2.1 Lawyer Agent; 3.2.2 Legal Assistant Agent; 3.2.3 Judge Agent; 3.3 Lawyer Agent Training (start)

### Summary
- 3.2 overview: the Lawyer agent is the central planner. The Legal Assistant executes requests; the overview sentence names only statutes and judicial interpretations, although 3.2.2 also covers precedents. The Judge synthesises the answer. Only the Lawyer is the learnable component.
- 3.2.1 Lawyer agent: builds a trajectory τ = (r_1, u_1, s_1, e_1, ..., r_T, u_T, s_T, e_T), where r_j is the reasoning state, u_j the retrieval action, s_j the query and e_j the retrieved evidence at turn j.
  - Action space: u_j ∈ {STATUTE, PRECEDENT, STOP}. STATUTE requests provisions or judicial interpretations; PRECEDENT requests analogous criminal cases; STOP means the evidence is sufficient.
  - After each evidence unit, a "rethink" step decides whether to continue with the same source, switch source or stop.
- 3.2.2 Legal Assistant agent:
  - Intent-aware statute retrieval: the Lawyer sends a query plus a short retrieval intent (for example a sentencing range, offence elements or an exception clause). Candidates come from K_norm and are reranked by an LLM normative reranker L_norm conditioned on that intent.
  - Authority-aware diverse precedent retrieval: a candidate set C is retrieved from K_case using the target facts and optional circumstances. An adapted MMR score selects cases:
    - Base(d_i) = α·Rel(d_i) + (1 − α)·Auth(d_i), with Rel the retrieval relevance and Auth the normalised court-authority score.
    - M(d_i | S) = Base(d_i) − β·max over d_j ∈ S of Sim_PSI(d_i, d_j), with β the diversity penalty.
    - Sim_PSI(d_i, d_j) = 1 − |PSI_i − PSI_j| / (d_max + ε), a similarity in sentencing severity.
  - An LLM case summariser L_case condenses each selected precedent into key facts, court level, judgment outcome and sentencing.
- 3.2.3 Judge agent: a = L_Judge(q, τ). The prompt tells it to answer from the retrieved norms and precedents (full prompt in Appendix A).
- 3.3 (start): the Lawyer agent learns when to retrieve, what to seek, how to revise queries and when to stop.

### Key terms / numbers
- Actions: STATUTE, PRECEDENT, STOP
- Precedent score: relevance and court authority (weight α), minus β times maximum PSI similarity to already selected cases
- L_norm (statute reranker), L_case (case summariser), L_Judge (answer model)

## Page 5

[PDF p. 5](../14-pang-2026-legal-r1/legal-r1.pdf#page=5)

**Sections on this page:** 3.3 (Trajectory Synthesis, Evidence-Masked SFT, Trajectory-Aware RL); Figure 3; 4 Data Construction; 4.1 Legal Knowledge Base (start)

### Summary
- Trajectory synthesis: a teacher model L_Teacher plays the Lawyer agent and produces r_j, u_j and s_j. When u_j ≠ STOP, the Legal Assistant returns e_j. The process ends when the teacher emits STOP and a final answer a. The dataset is D = {(q, r_1, u_1, s_1, e_1, ..., r_T, u_T, s_T, e_T, a)} over N instances, with T_i retrieval turns in instance i. The page does not name the teacher model.
- Evidence-masked SFT: the loss is L_SFT = −Σ m_t · log p_θ(x_t | x_<t), with m_t = 0 for tokens of retrieved evidence e_j and 1 otherwise. Training therefore covers reasoning states, actions and query revisions, not the retrieved statutes or cases.
- Trajectory-aware RL: GRPO starts from the SFT model. Reward:
  - R = w1·R_acc(â, a) + w2·R_align(τ̂, τ) + w3·R_gain(ê, a) + w4·R_query(ŝ) + R_fmt(τ̂, â) − ρ(τ̂, â) − η·KL.
  - R_acc scores the answer, R_align compares the sampled trajectory with the synthesised one, R_gain checks whether retrieved evidence supports the answer, R_query rates query quality, R_fmt checks tool-use format, ρ penalises verbosity and repeated retrieval loops, and KL is the GRPO regulariser.
- Figure 3: training data by category, ordered by increasing difficulty:
  - Retrieval 1,300 (6.9%): clause recall, clause retrieval.
  - Understanding 7,423 (39.2%): concept, subject, reading, event, trigger, opinion.
  - Reasoning 4,707 (24.9%): scenario, legal calculation, multi-hop.
  - Generation 2,928 (15.5%): document summarisation, opinion summarisation, translation.
  - Consultation 2,582 (13.6%): user consultation, judgment.
- 4.1 Normative corpus: built from the National Database of Laws and Regulations (flk.npc.gov.cn). Each article or judicial interpretation is one retrieval unit, annotated with law title, chapter, section, article number and effective date. The corpus has 296 active laws with 43,117 articles and 555 judicial interpretations with 6,370 articles.
- 4.1 Precedent corpus: built from LeCaRDv2 (github.com/THUIR/LeCaRDv2), 53,277 criminal judgment records, each one retrieval unit with structured attributes starting with court level.

### Key terms / numbers
- Evidence mask: m_t = 0 on retrieved-evidence tokens
- Reward terms: R_acc, R_align, R_gain, R_query, R_fmt, ρ, KL
- K_norm: 296 active laws (43,117 articles); 555 judicial interpretations (6,370 articles); each unit has an effective date
- K_case: 53,277 criminal judgments (LeCaRDv2)

## Page 6

[PDF p. 6](../14-pang-2026-legal-r1/legal-r1.pdf#page=6)

**Sections on this page:** Table 1 (main results); 4.1 (end: authority and sentencing annotations); 4.2 Training Data Construction; 5 Experiments; 5.1 Setup (start)

### Summary
- Table 1 (LawBench and LexEval, each with a traditional score and an LLM-judge score; caption: "Judge by DeepSeek-V4-Flash-Preview"). Values are LawBench Trad / LawBench Judge / LexEval Trad / LexEval Judge / Avg:
  - LawGPT (no retrieval, 7B): 11.33 / 13.76 / 9.49 / 9.18 / 10.94
  - Luwen (no retrieval, 7B): 30.06 / 32.77 / 14.03 / 16.97 / 23.45
  - LegalOne (no retrieval, 8B): 23.25 / 41.02 / 35.30 / 43.79 / 35.84
  - Qwen3-8B (no retrieval): 24.70 / 40.20 / 18.04 / 28.47 / 27.85
  - A2search (retrieval, 7B): 46.82 / 49.14 / 35.23 / 37.94 / 42.28
  - R-Search (retrieval, 7B): 43.01 / 47.44 / 45.05 / 46.85 / 45.59
  - Qwen3-8B-Embedding (retrieval, 8B): 32.92 / 43.25 / 35.79 / 41.40 / 38.34
  - Llama-Embed-Nemotron (retrieval, 8B): 32.23 / 42.28 / 36.45 / 41.77 / 38.19
  - DeepSeek-V4-Flash-Preview (no retrieval, 284B): 62.40 / 68.77 / 61.81 / 72.90 / 66.47
  - GPT-5.4-Mini (no retrieval, size not given): 54.83 / 62.83 / 50.50 / 59.32 / 56.87
  - Legal-R1 (retrieval, 8B): 57.36 / 63.97 / 56.54 / 63.28 / 60.28
- Authority annotation: cases are grouped by court level (high people's courts; intermediate people's courts; primary people's courts or other local tribunals), and each group maps to an authority score (values in Appendix F).
- Punishment Severity Index: PSI = D·γ·ϕ + ΣS_sup, where D is the day-equivalent main penalty, γ the penalty-type coefficient, ϕ the suspension factor and S_sup supplementary penalties such as fines or deprivation of political rights. Appendix F writes the same coefficient as α.
- 4.2 Training data: collected from CAIL (Xiao et al., 2018), DISC-LawLLM (Yue et al., 2023), CrimeKgAssitant and the National Unified Legal Professional Qualification Examination, plus synthetic problem sets. The pipeline applies task-driven applicability gating, N-gram fingerprint matching against held-out benchmarks, automatic leakage detection and rule-based distractor construction. The result is 18,940 QA instances in five major categories and 29 subcategories (Figure 3, Appendix G).
- 5.1 Benchmarks: LexEval (Li et al., 2024a) has 23 tasks and 14,150 questions over six legal cognitive abilities. LawBench (Fei et al., 2024) has 20 tasks over three judicial cognitive dimensions, from multiple choice to reading comprehension, criminal amount calculation and legal consultation.
- Metrics: performance (benchmark default score and an LLM-as-a-judge score) and efficiency (retrieval turns, execution time, tool-invocation time, token consumption).

### Key terms / numbers
- Legal-R1 average 60.28; R-Search 45.59; GPT-5.4-Mini 56.87; DeepSeek-V4-Flash-Preview 66.47 (Table 1)
- PSI = D·γ·ϕ + ΣS_sup
- Training set: 18,940 instances, 5 categories, 29 subcategories
- LexEval: 23 tasks, 14,150 questions; LawBench: 20 tasks

## Page 7

[PDF p. 7](../14-pang-2026-legal-r1/legal-r1.pdf#page=7)

**Sections on this page:** Figure 4; Figure 5; 5.1 Setup (end: implementation, baselines); 5.2 Results and Discussion (main results, efficiency, ablation study start)

### Summary
- Figure 4: bar chart of scores for all models on five LexEval categories (Know., Under., Reason., Gen., Con.) and the average. The figure has no printed values.
- Figure 5: average retrieval turns by task category on LexEval and LawBench, with an average trend line. The bar labels read about 1.23 and 1.40 (Know.), 2.25 and 1.27 (Under.), 3.96 and 3.19 (Reason.), 4.33 and 3.74 (Gen.), and 3.71 and 4.00 (Con.) for LexEval and LawBench; check the values against the PDF before citing them.
- Implementation: Legal-R1 starts from Qwen3-8B. SFT runs 3 epochs with learning rate 5×10^-6 and batch size 32. GRPO uses learning rate 1×10^-6, batch size 32, 8 rollouts and η = 0.08. Training uses four NVIDIA H20 GPUs. At inference, a hybrid retriever and a Qwen3-8B assistant model refine evidence, and another Qwen3-8B model is the judge that writes the final answer.
- Baselines: general LLMs (DeepSeek-V4-Flash-Preview, GPT-5.4-Mini), legal LLMs (LawGPT, LegalOne, Luwen) and RAG-based LLMs (A2search, R-Search). RAG baselines use the same knowledge base as Legal-R1. All models and the judge model, named here as Qwen3-8B, run on vLLM. The Table 1 and Table 2 captions name DeepSeek-V4-Flash-Preview as the judge.
- Main results (Table 1): Legal-R1 averages 60.28, 14.69 points above R-Search and 3.41 above GPT-5.4-Mini, and second to DeepSeek-V4-Flash-Preview (284B).
- Efficiency (Figure 5): the text states 1.2–1.7 turns on average for Knowledge and Understanding tasks and 3.1–4.3 turns for Reasoning, Generation and Consultation, on both benchmarks. Against Qwen3-8B w/ hybrid, Legal-R1 raises the average score from 55.91 to 60.28, while LawBench turns rise from 0.35 to 2.33 and LawBench tokens from 5,196.62 to 10,861.85 (Appendix C).
- Ablation (start, Table 2): adding hybrid retrieval to plain Qwen3-8B raises the average from 27.85 to 55.91.

### Key terms / numbers
- SFT: 3 epochs, lr 5×10^-6, batch 32; GRPO: lr 1×10^-6, batch 32, 8 rollouts, η = 0.08
- Hardware: 4 × NVIDIA H20
- Legal-R1 vs R-Search: +14.69; vs GPT-5.4-Mini: +3.41
- LawBench turns 0.35 to 2.33; tokens 5,196.62 to 10,861.85

## Page 8

[PDF p. 8](../14-pang-2026-legal-r1/legal-r1.pdf#page=8)

**Sections on this page:** Table 2 (ablation); Table 3 (case study); Table 4 (LawBench ablations); Table 5 (statute retrieval); 5.2 (ablation end, adaptive retrieval, statute retrieval quality, case study start)

### Summary
- Table 2 (ablation; LawBench Trad / LawBench Judge / LexEval Trad / LexEval Judge / Avg):
  - Qwen3-8B: 24.70 / 40.20 / 18.04 / 28.47 / 27.85
  - Qwen3-8B w/ post-train (no retrieval): 26.24 / 38.98 / 55.51 / 62.78 / 45.88
  - Qwen3-8B w/ hybrid: 52.02 / 59.85 / 50.52 / 61.49 / 55.91
  - Qwen3-8B w/ rerank: 53.28 / 57.97 / 50.12 / 57.31 / 54.67
  - Legal-R1 w/ hybrid: 57.08 / 63.69 / 55.47 / 61.96 / 59.55
  - Legal-R1 w/ rerank: 57.36 / 63.97 / 56.54 / 63.28 / 60.28
- Post-training without retrieval adds 18.03 points on average. The full system combines post-training, the multi-stage RAG pipeline and GRPO.
- Table 3 (case study, short form): query "Will a debtor automatically be blacklisted if they fail to repay a debt within the court's 25-day deadline?". The trajectory retrieves Article 1, Article 2 and Article 3, then a precedent. The answer: blacklisting is not automatic and depends on wilful refusal despite capability, absent exemptions. The caption points to "Table 6" for the full trajectory, but the full trajectory is Figure 6 (p. 18) and Figure 10 (p. 21).
- Table 4 (LawBench only; LLM Judge / Trad. Score): fixed 1-turn retrieval 61.70 / 53.95; fixed 3-turn 62.75 / 54.65; w/ hybrid 63.69 / 57.08; w/o LLM rerank 62.99 / 57.35; w/o summarisation 61.44 / 52.95; full 63.97 / 57.36. The authors note that the fixed-round variants also change the prompt and retrieval procedure. Removing summarisation costs the most; removing the LLM reranker barely changes the traditional score (57.35 vs 57.36) but lowers the judge score (62.99 vs 63.97).
- Table 5 (statute retrieval on 769 provision-oriented queries; QA pairs synthesised by DeepSeek-V3 and linked to provisions in the knowledge base). nDCG / Recall / MRR / Hit Rate:
  - text2vec: 0.3187 / 0.4109 / 0.2884 / 0.4109
  - BM25: 0.6993 / 0.7789 / 0.6725 / 0.7789
  - Legal-R1: 0.7659 / 0.8088 / 0.7516 / 0.8088
- The case study text begins: the model starts retrieval loops for a consultation about enforcement penalties.

### Key terms / numbers
- Post-training alone: 27.85 to 45.88 (+18.03)
- Adaptive vs fixed retrieval (LawBench Trad): 57.36 vs 53.95 (1-turn) and 54.65 (3-turn)
- Statute retrieval, 769 queries: nDCG 0.7659 vs BM25 0.6993; MRR 0.7516 vs 0.6725

## Page 9

[PDF p. 9](../14-pang-2026-legal-r1/legal-r1.pdf#page=9)

**Sections on this page:** Table 6 (SFT vs RL); 5.2 (case study end, SFT vs RL); 6 Conclusion; Limitations; References (start)

### Summary
- Table 6 (average score, all with retrieval): Qwen3-8B 54.67; Qwen3-8B-SFT 59.98; Legal-R1 60.28. The Qwen3-8B row equals "Qwen3-8B w/ rerank" in Table 2.
- Case study (end): the model cross-references a general rule (Article 1) and an exception clause (Article 3) and adds a precedent.
- SFT vs RL: SFT adds 5.31 points over the rerank pipeline (54.67 to 59.98); GRPO adds 0.30 more (to 60.28).
- Conclusion: the Lawyer agent is coupled to a multi-stage RAG pipeline (hybrid retrieval, authority- and diversity-aware reranking, LLM filtering and summarisation). Training is evidence-masked SFT followed by GRPO. The authors call the 60.28 average "state-of-the-art" at 8B scale, above GPT-5.4-Mini, and state that retrieval turns scale with task complexity.
- Limitations: multi-turn retrieval adds inference latency compared with single-pass generation; the authors suggest parallel evidence fetching or KV-cache optimisation for real-time use. The model and knowledge base are tailored to the Chinese legal system; multi-jurisdiction and multilingual use is future work.
- References (start): Asai et al. (2024, Self-RAG); Carbonell and Goldstein (1998, MMR); Cobbe et al. (2021, verifiers for maths word problems); Dahl et al. (2024, legal hallucinations in LLMs).

### Key terms / numbers
- SFT gain: +5.31 (54.67 to 59.98); RL gain: +0.30 (59.98 to 60.28)
- Limitations: latency; Chinese law only

## Page 10

[PDF p. 10](../14-pang-2026-legal-r1/legal-r1.pdf#page=10)

**Sections on this page:** References (continued)

### Summary
- Model and benchmark sources: DeepSeek-AI (2026, the reference names DeepSeek-V4-Pro, accessed 2026-05-25); OpenAI (2026, GPT-5.4 mini and nano); Fei et al. (2024, LawBench, EMNLP); Li et al. (2024a, LexEval, NeurIPS); Li et al. (2026, LegalOne); Li et al. (2024b, LeCaRDv2, SIGIR).
- RAG and retrieval: Lewis et al. (2020, RAG); Karpukhin et al. (2020, DPR); Gao et al. (2023, RAG survey); Nogueira et al. (2020, seq2seq document ranking); Sun et al. (2023, LLMs as re-ranking agents).
- Legal QA and legal IR: Louis et al. (2024, interpretable long-form legal QA with RAG, AAAI); Van Opijnen and Santos (2017, relevance in legal information retrieval); Wiratunga et al. (2024, CBR-RAG for legal QA).
- RL and agents: Guo et al. (2025, DeepSeek-R1); Shao et al. (2024, DeepSeekMath, source of GRPO); Ouyang et al. (2022, RLHF); Schick et al. (2023, Toolformer); Wang et al. (2023, Self-Instruct); Hendrycks et al. (2021, MATH dataset).

### Key terms / numbers
- GRPO source: Shao et al. (2024)
- Benchmarks cited: LawBench, LexEval, LeCaRDv2

## Page 11

[PDF p. 11](../14-pang-2026-legal-r1/legal-r1.pdf#page=11)

**Sections on this page:** References (end); Appendix A Prompts (A.1–A.3); Appendix B Reproducibility (B.1, B.2 start)

### Summary
- References (end): Wu et al. (2026, Luwen); Xiao et al. (2018, CAIL2018); Xiao et al. (2026, survey of rubrics for evaluation and agentic AI); Xu et al. (2024, benchmark contamination survey); Yao et al. (2022, ReAct); Yue et al. (2023, DISC-LawLLM); Zhang et al. (2025, A2search); Zhao et al. (2025, R-Search); Zhou et al. (2024, LawGPT).
- Appendix A lists three prompts:
  - A.1 normative reranking prompt for L_norm, which ranks candidate provisions by the requested legal role (offence elements, sentencing ranges, exception clauses); Figure 7.
  - A.2 precedent summarisation prompt for L_case, which keeps key facts, court level, outcome and sentencing; Figure 8.
  - A.3 judge prompt for L_Judge, which answers only from retrieved norms and precedents; Figure 9.
- B.1 Evaluation: decoding temperature 0.0, max_retries 5. Each reported score is the mean of sample-level scores over the test set.
- B.2 Training: Qwen3-8B, SFT 3 epochs (lr 5×10^-6, batch 32), then GRPO (lr 1×10^-6, batch 32, 8 rollouts per prompt). One node with four NVIDIA H20 GPUs (141 GB each). GPUs 0–2 run FSDP training and rollouts. GPU 3 hosts the hybrid retriever (BM25 plus text2vec, about 8 GB) and two Qwen3-8B instances: a Legal Assistant model (filtering, summarisation, reranking) and a reward judge model.

### Key terms / numbers
- Temperature 0.0; max_retries 5
- 4 × H20 (141 GB); hybrid retriever = BM25 + text2vec (about 8 GB)

## Page 12

[PDF p. 12](../14-pang-2026-legal-r1/legal-r1.pdf#page=12)

**Sections on this page:** B.2 (end: reward weights); B.3 System Deployment and Inference Pipeline; B.4 Serving Cost and Throughput; Appendix C LawBench Efficiency Analysis; Appendix D LawBench 1-1 Statute Retrieval Case Study (start)

### Summary
- GPU 3 memory: about 40% for the Legal Assistant model and 50% for the reward judge model.
- Reward weights: w1 = 1.00 (answer accuracy), w2 = 0.08 (trajectory alignment), w3 = 0.32 (information gain), w4 = 0.20 (query quality). The format term checks answer, search and information tags. A small bonus applies when the search count is close to the reference trajectory, a bounded penalty applies to long trajectories, and η = 0.08 for KL.
- B.3 Inference: three vLLM instances, the Legal Assistant (Qwen3-8B), the Judge (Qwen3-8B) and the Lawyer (trained Legal-R1). The hybrid retriever builds a coarse candidate pool, and the Legal Assistant filters and reranks it. The loop continues until the Lawyer decides evidence is sufficient. The full trajectory (question, actions, queries, evidence) then goes to the Judge.
- B.4 Serving: on four NVIDIA A100-SXM4-80GB GPUs, memory use is about 72.2, 70.1, 70.1 and 50.7 GB. Throughput is 239.98 output tokens/s, including reasoning and tool-call tokens.
- Appendix C: LawBench Turns is the mean number of retrieval/reasoning rounds; LawBench Tokens counts input, output, reasoning and retrieval tokens. Legal-R1 uses more turns and tokens than shallow-retrieval baselines, but fewer than the multi-turn AutoRefine-Qwen2.5-7B-Instruct baseline while scoring higher (Table 7, p. 13).
- Appendix D (start): LawBench 1-1 has 500 questions that ask for the original text of legal provisions. With the RAG and reranking pipeline, 364 of 500 questions score higher. Question ID 101 asks for Article 14 of the Consumer Rights Protection Law. Legal-R1 retrieves the current version, which includes the clause that consumers' personal information is protected by law. The post-trained model without RAG produces "an older version that omits this clause". Question ID 12 asks for Article 36 of the Law on Sole Proprietorship Enterprises; Legal-R1 answers correctly with retrieval.

### Key terms / numbers
- Reward weights: 1.00 / 0.08 / 0.32 / 0.20; η = 0.08
- Serving: 4 × A100-80GB; 239.98 output tokens/s
- LawBench 1-1: 364 of 500 questions improve with retrieval
- Q101: retrieval returns the current article text; the model without retrieval gives an older version

## Page 13

[PDF p. 13](../14-pang-2026-legal-r1/legal-r1.pdf#page=13)

**Sections on this page:** Table 7 (accuracy-cost); Appendix D (end); Appendix E Full Trajectory on Case Study; Appendix F Legal Knowledge Base Annotation Details (F.1 Authority Tier, F.2 PSI start)

### Summary
- Table 7 (average score / LawBench turns / LawBench tokens):
  - GPT-5.4-Mini: 56.87 / not reported / 399.23
  - AutoRefine-Qwen2.5-7B-Instruct: 56.03 / 4.35 / 37,226.08
  - Qwen3-8B w/ hybrid: 55.91 / 0.35 / 5,196.62
  - Legal-R1: 60.28 / 2.33 / 10,861.85
- Appendix D (end): for question ID 12, the model without RAG gives the content of Article 32 instead of Article 36. The authors conclude that parametric knowledge "may be outdated or may cite an incorrect provision", and retrieval grounds the answer "in current and verifiable legal text".
- Appendix E.1 repeats the case-study description from p. 9 and points to Figure 10.
- F.1 Authority tiers (court level as a proxy for precedent authority):
  - Level 1, high people's courts: score 1.1, 195 cases in LeCaRDv2.
  - Level 2, intermediate people's courts: score 1.05, 3,731 cases.
  - Level 3, primary people's courts or other local tribunals: score 1.0, 49,351 cases.
  - The scores are a "lightweight prior rather than a hard filter"; lower-court cases can still be chosen if more relevant or if they add distinct sentencing evidence.
- F.2 PSI (start): sentencing text is mapped to a continuous scale, so "three years" and "36 months" give the same value. Main penalties become a day-equivalent D, multiplied by a severity coefficient α (fixed-term imprisonment 1.0, criminal detention 0.8, public surveillance 0.3) and a probation factor ϕ (0.2 for a suspended sentence). Life imprisonment and the death penalty get fixed ordinal values (for example 15,000 to 100,000). Fines and property forfeiture enter through a logarithmic function.

### Key terms / numbers
- Authority scores: 1.1 / 1.05 / 1.0; cases 195 / 3,731 / 49,351 (total 53,277)
- PSI coefficients: α = 1.0, 0.8, 0.3; ϕ = 0.2 if suspended
- Table 7: Legal-R1 2.33 turns, 10,861.85 tokens; AutoRefine 4.35 turns, 37,226.08 tokens

## Page 14

[PDF p. 14](../14-pang-2026-legal-r1/legal-r1.pdf#page=14)

**Sections on this page:** F.2 (end); Appendix G Details of Training Data Construction (G.1, G.2, G.3 start)

### Summary
- F.2 (end): S_fine = 20 × log10(amount + 1). Deprivation of political rights and deportation get fixed weights by statutory duration or severity. Total: PSI = (D·α·ϕ) + ΣS_supplementary.
- G.1 Sources and coverage: 18,940 QA instances, 5 major categories, 29 subcategories (Table 9, p. 16). Sources: CAIL, DISC-LawLLM, CrimeKgAssitant and the National Unified Legal Professional Qualification Examination, with statutory provisions, case facts, criminal, civil and procedural law questions and exam-style multiple-choice questions. Each task type has its own description, input and output format and generation prompt. Tasks include fact understanding, legal norm matching, punishment prediction, legal element identification and multi-step evidence-grounded answering.
- G.2 Pipeline: DeepSeek-V3 at temperature 0.1 generates verifiable QA pairs from materials chosen by task templates. Instances with invalid JSON, missing answers, task-material mismatch or answer leakage are rejected. The four stages are applicability gating, fingerprint-based contamination filtering, answer-leakage suppression and rule-driven distractor design. Formally, each source text x ∈ D_raw and task type τ ∈ T is checked for sufficient information before generation; only instances passing all filters enter D_train.
- G.3 (start): not every source text suits every task (for example, a statutory article may support norm identification but lack facts for punishment prediction). The first gating stage is a coarse task-material check based on metadata, source type and task description.

### Key terms / numbers
- S_fine = 20 × log10(amount + 1)
- QA generator: DeepSeek-V3, temperature 0.1
- Four data-quality stages: gating, contamination filter, leakage suppression, distractor design

## Page 15

[PDF p. 15](../14-pang-2026-legal-r1/legal-r1.pdf#page=15)

**Sections on this page:** Table 8 (PSI examples); G.3 (end); G.4 Fingerprint-Based Data Contamination Filtering; G.5 Answer Leakage Suppression (start)

### Summary
- Table 8 (PSI calculation examples; penalty, calculation, PSI):
  - Death penalty: 100,000 = 100,000.0
  - Life imprisonment with lifelong deprivation of political rights: 15,000 + 2,000 = 17,000.0
  - Fixed-term imprisonment of 15 years: (15 × 12 × 30) × 1.0 = 5,400.0
  - 3 years' imprisonment with 4-year suspension: (3 × 12 × 30) × 1.0 × 0.2 = 216.0
  - Criminal detention of 6 months with a 10,000 RMB fine: (6 × 30) × 0.8 + 20 × log10(10,000 + 1) = 224.0
  - Public surveillance for 1 year: (1 × 12 × 30) × 0.3 = 108.0
  - Deportation: 1,000 = 1,000.0
  - Exemption from criminal punishment: 0 = 0.0
- G.3 (end): the second gating stage is a model-based feasibility check. The model outputs a binary decision and a short justification on whether the text has the factual predicates, legal entities or normative conditions the task needs. Failing tasks are skipped and logged as discarded. Gating happens before generation to save cost.
- G.4 Contamination filtering: all evaluation benchmarks are normalised (whitespace, punctuation, formatting) and split into exact 20-gram fingerprints. A candidate source text whose 20-gram overlap with the benchmark fingerprints exceeds a set threshold is removed before QA synthesis. The check is at source-text level because a generated question may paraphrase contaminated text. The filter targets near-duplicates, not topical similarity.
- G.5 (start): in open-ended QA the question must not reveal the answer, since a leaked answer removes the need to retrieve.

### Key terms / numbers
- One month = 30 days in PSI; one year = 12 × 30 days
- Contamination fingerprints: exact 20-grams

## Page 16

[PDF p. 16](../14-pang-2026-legal-r1/legal-r1.pdf#page=16)

**Sections on this page:** Table 9 (training data distribution); G.5 (end); G.6 Rule-Driven Heuristic Distractor Design (start)

### Summary
- Table 9 (training data by category and subcategory):
  - Knowledge Retrieval, 1,300: clause recall 500; clause retrieval 800.
  - Understanding, 7,423: case similarity 101; dispute identification 300; concept comprehension 1,000; marriage assessment 454; subject identification 1,000; reading comprehension 1,000; event detection 1,000; trigger extraction 1,000; relation understanding 68; plaintiff opinion 1,000; document correction 500.
  - Reasoning, 4,707: charge prediction 460; charge with law prediction 426; amount calculation 401; sentence prediction 420; scenario analysis 1,000; legal calculation 1,000; multi-hop Q&A 1,000.
  - Generation, 2,928: document summarisation 1,000; indictment generation 420; contract generation 8; opinion summarisation 1,000; term translation 500.
  - Consultation, 2,582: user consultation 2,000; evidence opinion 158; case judgment 424.
  - Total: 18,940.
- G.5 (end): answer-leakage suppression has two checks. (1) Direct substring match of the answer in the question (for example the charge, statute number, sentence or conclusion). (2) Regular-expression matching of answer-bearing values such as sentencing expressions, penalty types, durations, fines and suspension conditions. Flagged instances are discarded.
- G.6 (start): distractors for multiple-choice questions are built by rules, not only by free generation. Value swapping reassigns real values (actors, amounts, dates, sentences) to the wrong entity. Wrong label assignment maps a correct textual entity to an incorrect legal label (role, charge or statutory condition).

### Key terms / numbers
- 29 subcategories; total 18,940
- Leakage checks: substring match; regex on answer-bearing values
- Distractor strategies: value swapping; wrong label assignment

## Page 17

[PDF p. 17](../14-pang-2026-legal-r1/legal-r1.pdf#page=17)

**Sections on this page:** G.6 (end); G.7 Quality Control and Final Dataset Assembly; Appendix H The Use of Large Language Models; Appendix I Potential Risks

### Summary
- G.6 (end): distractors must differ from the correct answer and from each other. Options are shuffled and mapped to A–D to avoid positional bias.
- G.7: each instance has the task instruction, question, answer, optional choices, supporting evidence and task metadata; tool-use tasks may add tool-invocation annotations, intermediate evidence or retrieval supervision. Three assembly rules: the instance must be answerable from its evidence or knowledge source; the question must not leak the answer or contain shortcut cues; the answer must be legally valid, concise and match the task type. Violating instances are removed.
- Appendix H: the authors used LLMs for language polishing and sentence-level editing only, and state that this did not affect the content.
- Appendix I, potential risks:
  - Hallucination and misguidance: the system may still produce plausible but wrong legal reasoning in complex or edge cases.
  - Over-reliance: the confident, structured trajectories may lead users to treat the output as legal authority.
  - Jurisdictional and temporal limits: the model and knowledge base are "strictly tailored to the contemporary Chinese legal framework". Use in other jurisdictions, other legal systems (for example common law) or "outdated legal contexts could produce entirely invalid results".
- The authors present Legal-R1 as a support tool for legal professionals, not a replacement for counsel, and recommend disclaimers and human-in-the-loop validation.

### Key terms / numbers
- Three assembly rules: answerable, no leakage, legally valid
- Stated limit: contemporary Chinese law only; outdated legal contexts out of scope

## Page 18

[PDF p. 18](../14-pang-2026-legal-r1/legal-r1.pdf#page=18)

**Sections on this page:** Figure 6 (full case-study trajectory)

### Summary
- Figure 6 is the full case study, captioned "An idealized snapshot" of the thought-retrieval loop.
- User query: a friend borrowed 164,000 RMB in January, did not repay and was sued; the court ordered repayment within 25 days. Will the debtor be automatically blacklisted as a dishonest judgment debtor if they still do not pay?
- Trajectory:
  - Step 1 (statute): Several Provisions of the Supreme People's Court on Publishing Information of the List of Dishonest Judgment Debtors, Article 1.
  - Step 2 (statute): Article 2 of the same provisions, to clarify "the capability to fulfill".
  - Step 3 (statute): Article 3, for procedural guidelines and exemption clauses.
  - Step 4 (precedent): a case in which debtor Xiang Mo did not repay after the judgment took effect and wilfully refused execution after the enforcement notice.
- Judge answer: failure to repay within 25 days does not automatically lead to blacklisting. The test is whether the debtor "has the capability to fulfill but willfully refuses to do so". Under Article 3, sufficient collateral or seized/frozen assets that cover the debt exclude blacklisting. Stated legal basis: Articles 1 and 3 of the provisions.

### Key terms / numbers
- 4 retrieval steps: 3 statute, 1 precedent
- Legal basis cited in the answer: Articles 1 and 3

## Page 19

[PDF p. 19](../14-pang-2026-legal-r1/legal-r1.pdf#page=19)

**Sections on this page:** Figure 7 (normative evidence reranking prompt)

### Summary
- Figure 7 is the prompt for the statute reranker L_norm. The model acts as a "legal document auditor" and selects candidate IDs that are most relevant and meet the statutory requirements.
- Five rules:
  1. Context priority: if the context names a law or article number, the selected text must match it; otherwise return [].
  2. No padding: return at most {topk} segments and never add irrelevant ones to reach {topk}.
  3. Output only a Python list of integers, for example [1] or [1, 2].
  4. No explanation or thinking content.
  5. Index alignment: if the context asks for "Article 2", return the ID of the text that is Article 2.
- Inputs: {query}, {context}, {results} (the candidate pool from coarse retrieval). The caption describes {topk} as "the predefined upper bound of retrieval turns", while the prompt uses it as the maximum number of returned segments.

### Key terms / numbers
- Reranker output: list of candidate IDs, possibly empty
- Inputs: query, context (retrieval intent), candidate texts

## Page 20

[PDF p. 20](../14-pang-2026-legal-r1/legal-r1.pdf#page=20)

**Sections on this page:** Figure 8 (precedent summarization prompt); Figure 9 (judge answer prompt)

### Summary
- Figure 8 (precedent summarisation, L_case): the model acts as a judicial assistant and writes a 150-word case brief comparing the queried facts with a retrieved case. The brief covers (1) facts, stressing similarity to the query; (2) the court's reasoning on key circumstances; (3) the judgment outcome. Inputs: {fact_query}, {doc_fact}, {doc_reason}, {doc_result}.
- Figure 9 (judge answer, L_Judge): the model acts as a legal assistant and writes the final answer from the original query and the "Chain-of-Thought Analysis" (the Lawyer's reasoning and retrieval trajectory). Rules: (1) give an evidence-backed, reasoned, correct answer in professional wording; (2) remove internal tags such as <search>, <syllogism> and <answer> and integrate the relevant statutes and cases; (3) address the user directly without phrases like "According to the system's analysis". Inputs: {query}, {history}.

### Key terms / numbers
- Case brief length: 150 words
- Judge inputs: query and the full Lawyer trajectory

## Page 21

[PDF p. 21](../14-pang-2026-legal-r1/legal-r1.pdf#page=21)

**Sections on this page:** Figure 10 (case-study trajectory, same content as Figure 6)

### Summary
- Figure 10 repeats Figure 6 word for word: the same 164,000 RMB debt query, the same four retrieval steps (Articles 1, 2 and 3 of the Supreme People's Court provisions on the list of dishonest judgment debtors, then the Xiang Mo precedent) and the same Judge answer citing Articles 1 and 3.
- Appendix E.1 (p. 13) refers to Figure 10; Table 3 (p. 8) refers to "Table 6".

### Key terms / numbers
- Same content as Figure 6 (p. 18)
