# 02. TimelyRAG: summary by page

Paper: [timelyrag.pdf](../02-nam-2026-timelyrag/timelyrag.pdf) (17 pages) · Entry: [entry.md](../02-nam-2026-timelyrag/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../02-nam-2026-timelyrag/timelyrag.pdf#page=1)): Title and authors; Abstract; 1 Introduction
- [Page 2](#page-2) ([PDF p. 2](../02-nam-2026-timelyrag/timelyrag.pdf#page=2)): 1 Introduction (continued); 2 Related Works; 2.1 Time-Aware RAG Methods; 2.2 Temporal KG Reasoning (start)
- [Page 3](#page-3) ([PDF p. 3](../02-nam-2026-timelyrag/timelyrag.pdf#page=3)): 2.2 Temporal KG Reasoning (continued); 2.3 Time-Sensitive QA Benchmarks; 3 TimelyRAG Framework (Problem Formulation); 3.1 Semantic-Temporal Hybrid Retrieval
- [Page 4](#page-4) ([PDF p. 4](../02-nam-2026-timelyrag/timelyrag.pdf#page=4)): 3.2 Stage 1: Semantic Retrieval; 3.3 Stage 2: Temporal Re-Ranking; 3.3.1 Temporal Signal Handling; 3.3.2 Temporal Compatibility; 3.3.3 Balancing Semantic/Temporal Signals (start)
- [Page 5](#page-5) ([PDF p. 5](../02-nam-2026-timelyrag/timelyrag.pdf#page=5)): 3.3.3 Balancing Semantic/Temporal Signals (continued); 4 TimelyQABench Construction; 4.1 Domain-Specific QA Creation; 4.2 Corpus Generation (start)
- [Page 6](#page-6) ([PDF p. 6](../02-nam-2026-timelyrag/timelyrag.pdf#page=6)): 4.2 Corpus Generation (continued); 4.3 Multi-Dimensional Validation; 4.4 TimelyQABench Analysis (start); Tables 1–3
- [Page 7](#page-7) ([PDF p. 7](../02-nam-2026-timelyrag/timelyrag.pdf#page=7)): 4.4 TimelyQABench Analysis (continued); 5 Experimental Results; 5.1 Experimental Setup; 5.2 Retrieval Performance Comparison; 5.2.1 Overlapping-Evolving Benchmark; Table 4
- [Page 8](#page-8) ([PDF p. 8](../02-nam-2026-timelyrag/timelyrag.pdf#page=8)): 5.2.1 (continued); 5.2.2 Disjoint-Evolving Benchmark; 5.2.3 General RAG Benchmark; 5.3 Generation Evaluation; 5.4 Temporal Sensitivity Analysis; 5.5 Ablation Study (start); Tables 5–7; Figure 4
- [Page 9](#page-9) ([PDF p. 9](../02-nam-2026-timelyrag/timelyrag.pdf#page=9)): 5.5 Ablation Study (continued); 5.6 Computational Overhead; 5.7 Candidate-Pool Sensitivity; 6 Conclusion; Acknowledgments; Figure 5; Tables 8–10
- [Page 10](#page-10) ([PDF p. 10](../02-nam-2026-timelyrag/timelyrag.pdf#page=10)): Limitations; Ethics Statement; References (start)
- [Page 11](#page-11) ([PDF p. 11](../02-nam-2026-timelyrag/timelyrag.pdf#page=11)): References (continued, end)
- [Page 12](#page-12) ([PDF p. 12](../02-nam-2026-timelyrag/timelyrag.pdf#page=12)): Appendix A Temporal Granularity; A.1 Final Granularity; A.2 Query-Side Estimation; A.3 Document-Side Estimation; B Multi-Dimensional Validation Results (start); Table 11
- [Page 13](#page-13) ([PDF p. 13](../02-nam-2026-timelyrag/timelyrag.pdf#page=13)): B Multi-Dimensional Validation Results (continued); C Additional Experimental Results; C.1 Backbone Retrievers; C.2 Datasets; Table 12
- [Page 14](#page-14) ([PDF p. 14](../02-nam-2026-timelyrag/timelyrag.pdf#page=14)): C.3 Results and Analysis; C.4 Human Validation; C.5 Category-Wise Analysis; C.6 Expanded Ablation; D Prompts; D.1 Benchmark Dataset Generation Prompt (start); Tables 13–15
- [Page 15](#page-15) ([PDF p. 15](../02-nam-2026-timelyrag/timelyrag.pdf#page=15)): D.1 Benchmark Dataset Generation Prompt (continued); D.2 Benchmark Validation Prompt
- [Page 16](#page-16) ([PDF p. 16](../02-nam-2026-timelyrag/timelyrag.pdf#page=16)): Appendix D, Table 16 (generation prompt)
- [Page 17](#page-17) ([PDF p. 17](../02-nam-2026-timelyrag/timelyrag.pdf#page=17)): Appendix D, Table 17 (validation prompt)

## Page 1

[PDF p. 1](../02-nam-2026-timelyrag/timelyrag.pdf#page=1)

**Sections on this page:** Title and authors; Abstract; 1 Introduction

### Summary
- Title: "TimelyRAG: Semantic-Temporal Hybrid Retrieval for Time-Critical Question Answering in Overlapping-Evolving Documents", by Youngeun Nam, Joeun Kim, Hwanjun Song, Susik Yoon, Jae-Gil Lee (corresponding author), Byung Suk Lee (KAIST, Korea University, University of Vermont). arXiv:2609.11572v1 [cs.IR], 10 Sep 2026.
- Abstract: LLMs and RAG are unreliable when documents evolve through amendments. Existing time-sensitive retrieval handles only the *disjoint-evolving* environment, where each update is an independent snapshot. Laws, policies and regulations are *overlapping-evolving*: amendments override earlier clauses but keep most content, so versions overlap strongly in meaning.
- Contributions named in the abstract: TimelyRAG, a retriever-agnostic framework that adds temporal distance to ranking, and TimelyQABench, described as the first benchmark for regulation-heavy domains with overlapping-evolving challenges. Reported gains reach +28.6% nDCG@10. Code: github.com/kaist-dmlab/TimelyRAG.
- Intro: LLM QA is limited in *time-critical* scenarios, where correctness depends on topical relevance and also on document validity at query time and on explicit temporal references. Amendments keep most content but revise key clauses, which makes it hard to tell which version is the supporting evidence.
- Fine-tuning LLMs to track changing knowledge is costly. RAG is the practical alternative, but lexical and semantic retrievers have no temporal awareness. Existing time-sensitive methods use coarse cues (typically year-level annotations), which are not enough when amendments change clause-level conditions.
- The intro defines the two environments. Disjoint-evolving: independent editions over time, e.g. yearly rankings or one-off event results. Overlapping-evolving: incremental amendments where selected clauses change, e.g. graduation requirements. Validity is encoded through issuance dates, amendment dates, effective periods or retroactive clauses, either as metadata or as formulaic text.
- Prior benchmarks (TimeQA, RealTime QA, TS-Retriever, CRAG) cover encyclopedic facts, news freshness, timestamp-supervised retrieval or dynamic domains, but they mainly reflect disjoint-evolving settings.

### Key terms / numbers
- Disjoint-evolving vs. overlapping-evolving environments
- Time-critical QA
- Headline result: up to +28.6% nDCG@10

## Page 2

[PDF p. 2](../02-nam-2026-timelyrag/timelyrag.pdf#page=2)

**Sections on this page:** 1 Introduction (continued); 2 Related Works; 2.1 Time-Aware RAG Methods; 2.2 Temporal KG Reasoning (start)

### Summary
- Figure 1 contrasts the two environments. Disjoint: Nobel Prize in Physics for 2024, 2025 and 2026 as independent records. Overlapping: graduation requirement versions 1 (2024), 2 (2025, amended) and 3 (2026, amended). Per the figure, previous works "work" on disjoint settings but "fail" on overlapping ones; TimelyRAG works on both.
- In overlapping-evolving settings, correct retrieval must match the query's event time to a version's validity interval *at the clause level*, not to a document-level date. Freshness heuristics fail when versions share keywords, when insertion and effective dates differ, or when retroactive exceptions apply.
- TimelyRAG combines semantic similarity with a *temporal distance* between the query time (or a referenced event time) and a candidate's effective interval. The distance is minimal when the query time falls inside a clause's effective interval and grows as the two diverge.
- Figure 2 example (English graduation exam): Doc A (basic regulations, issued 2018, revised 2022), Doc B (COVID-19 exception, 2021), Doc C (revised regulation, 2023), Doc D (conditional retroactive exemption for Medicine students admitted 2021, issued 2024). Traditional retrievers return similar but invalid versions. Document-level time-sensitive retrievers also go wrong ("Recent first", "Simple match"). Clause-level TimelyRAG retrieves the valid document for both a 2020-entrant Chemistry student and a 2021-entrant Medicine student.
- TimelyQABench targets overlapping-evolving, regulation-focused domains in which successive amendments are highly similar in meaning.
- Listed contributions: TimelyRAG, TimelyQABench, and gains of up to +28.6% nDCG@10 and +19.1% Hit@10 across retrievers.
- 2.1: TS-Retriever uses contrastive learning with timestamp supervision; MRAG combines question processing, retrieval, summarization and semantic-temporal hybrid ranking. Both mainly target the disjoint setting, where temporal reasoning reduces to picking the right edition.
- 2.2: Temporal KGQA (CronKGQA/CronQuestions, ...) answers time-dependent questions over structured facts.

### Key terms / numbers
- Up to +28.6% nDCG@10 and +19.1% Hit@10
- Clause-level vs. document-level temporal matching

## Page 3

[PDF p. 3](../02-nam-2026-timelyrag/timelyrag.pdf#page=3)

**Sections on this page:** 2.2 Temporal KG Reasoning (continued); 2.3 Time-Sensitive QA Benchmarks; 3 TimelyRAG Framework (Problem Formulation); 3.1 Semantic-Temporal Hybrid Retrieval

### Summary
- Temporal KG methods (EXAQT, TempoQR, SubGTR) are described as complementary: they assume structured temporal facts in a KG, whereas TimelyRAG retrieves clause-valid versions from overlapping textual amendments.
- 2.3 surveys benchmarks: TimeQA (timestamped Wikipedia questions), RealTime QA (updated news), TS-Retriever (timestamp supervision), TimeR4 (temporal KGQA), CRAG (finance and news), ChronoQA (large-scale news with explicit and implicit temporal expressions). All rely on general-purpose corpora and mostly reflect disjoint evolution.
- Problem formulation: a *time-critical query* is one whose correct answer depends on the temporal validity of the evidence. A document can be topically relevant yet invalid because the needed clause was not in effect in the query's temporal context.
- Four temporal signals: QIT (query insert time), QET (explicit time expressions in the query), DIT (document insertion timestamp into the database), DET (time expressions extracted from document content). These signals may be explicit, implicit, ambiguous or missing, so the framework uses fallback-aware scoring.
- Retrieval objective (Eq. 1): f(Q, Q_T, D) = argmax over d of [S(Q,d) + T(Q_T, D_T; d)], where S is semantic similarity and T is temporal compatibility; Q_T = (QIT, QET) and D_T = (DIT, DET).
- 3.1: a two-stage pipeline. (1) A base retriever (sparse, dense or late-interaction) ranks by S(Q,d) and keeps the top-N. (2) A temporal re-ranking stage combines S with T. The design is retriever-agnostic.
- Stated limitation: as a reranker, TimelyRAG cannot recover a gold document that is missing from the first-stage pool. Its goal is to resolve version-level ambiguity among relevant candidates.

### Key terms / numbers
- QIT, QET, DIT, DET
- Eq. (1): f = argmax_d [S(Q,d) + T(Q_T, D_T; d)]

## Page 4

[PDF p. 4](../02-nam-2026-timelyrag/timelyrag.pdf#page=4)

**Sections on this page:** 3.2 Stage 1: Semantic Retrieval; 3.3 Stage 2: Temporal Re-Ranking; 3.3.1 Temporal Signal Handling; 3.3.2 Temporal Compatibility; 3.3.3 Balancing Semantic/Temporal Signals (start)

### Summary
- Stage 1 builds the candidate pool C_N(Q) from textual relevance only. N is much larger than the evaluation cutoff. Final rankings can be cut at k ∈ {3, 5, 10}; retrieval metrics are reported at k = 10. Candidate recall of C_N(Q) is analysed separately.
- Stage 2 final score (Eq. 2): Score(Q,d) = (1 − α(Q))·S(Q,d) + α(Q)·T(Q_T, D_T; d), with α(Q) ∈ [0,1].
- DIT normally comes from corpus metadata. DET comes from explicit metadata, rule-based temporal parsing, or offline normalization of formulaic expressions.
- Signal handling (3.3.1): event times are preferred because they capture validity directly. If an event time is missing, ambiguous or low-confidence, the insertion time is substituted only in the affected distance term, and the candidate is kept. A causality constraint DIT ≤ QIT applies when insertion times are used, so future documents cannot support past queries.
- Eq. 3: a clause's validity is the interval DET(d) = [s_d, e_d]. The distance Δ(QET, DET) = 0 if QET ∈ [s_d, e_d]; otherwise it is min(|QET − s_d|, |QET − e_d|). For point timestamps this reduces to absolute difference.
- Eq. 4: δ(Q,d) = Δ(QET, DET) + λ1|QIT − DIT| + λ2·Δ(QIT, DET) + λ3|QET − DIT|, where the λs weight auxiliary alignments.
- Eq. 5 min-max normalizes δ within the candidate pool to give z(Q,d), with ε to avoid division by zero. Eq. 6: T = exp(−γ·z(Q,d)), γ > 0, where γ is the temporal penalty strength.
- 3.3.3 begins: α(Q) sets how strongly temporal compatibility affects ranking. It is not a fixed weight for all queries (continued on next page).

### Key terms / numbers
- Eq. (2) hybrid score; Eq. (3) interval distance; Eq. (4) combined distance with λ1–λ3; Eq. (5) pool-level min-max normalization; Eq. (6) T = exp(−γz)
- Causality constraint: DIT ≤ QIT

## Page 5

[PDF p. 5](../02-nam-2026-timelyrag/timelyrag.pdf#page=5)

**Sections on this page:** 3.3.3 Balancing Semantic/Temporal Signals (continued); 4 TimelyQABench Construction; 4.1 Domain-Specific QA Creation; 4.2 Corpus Generation (start)

### Summary
- Figure 3 gives an overview of TimelyQABench. Domain selection covers Company Policy, Law, Terms of Service and University Regulations. There are six query categories. The pipeline has three steps: (1) QA pair generation with Llama 3.3 70B (example: "What are the English-proficiency test requirements for my graduation in 2022?", QET 2022, QIT 2024); (2) corpus generation of overlapping-evolving regulations (a graduation-policy family from 2017 to 2024 with Override, Revisions, Emergency/COVID-19, Reinstatement and Exception/Foreign versions, each tagged with DIT and DET); (3) multi-dimensional validation on Relevance, Domain Specificity, Derivability and Time Sensitivity.
- α(Q) is query-adaptive: explicit or fine-grained temporal expressions call for stronger temporal weighting, while weak or absent cues lean on semantics.
- Eq. 7: α(Q) = σ(γ1·1[has ET(Q)] + γ2·Gran(Q)), where the indicator marks an explicit event time, Gran(Q) encodes temporal granularity, and γ1, γ2 ≥ 0.
- TimelyQABench is a controlled, *synthetic* benchmark with strong semantic overlap, explicit amendment histories and gold labels for the version valid under each query's time context. Its three stages are QA generation, evolving-family corpus construction with hard negatives, and validation.
- 4.1: the four domains were chosen because they are authoritative, frequently amended and need strict temporal validity. The six categories (Table 1) cover exemptions, amendments, validity periods, event-based conditions, version overrides and scope restrictions. Examples: legacy exception rules require an older clause still valid for a specific population; emergency rules are valid only for a limited period.
- Korean QA instances are generated with Llama-3.3-70B. Each has a query, QIT, an answer and gold document IDs, where the gold documents are the minimal evidence under the query's temporal context. There are 3,000 instances per domain, 12,000 in total. Prompts are in Appendix D.
- 4.2: each policy theme gets an evolving document family of temporally ordered versions. Versions share the topic and most content; selected clauses change in eligibility, scope, effective period, exception conditions or required actions. This produces hard negatives, i.e. similar but temporally invalid documents. Each version has a DIT, and clauses carry event-time expressions (continues on the next page).

### Key terms / numbers
- Eq. (7): α(Q) = σ(γ1·1_hasET + γ2·Gran(Q))
- 4 domains × 3,000 = 12,000 Korean QA instances
- Generator: Llama-3.3-70B

## Page 6

[PDF p. 6](../02-nam-2026-timelyrag/timelyrag.pdf#page=6)

**Sections on this page:** 4.2 Corpus Generation (continued); 4.3 Multi-Dimensional Validation; 4.4 TimelyQABench Analysis (start); Tables 1–3

### Summary
- Table 1 lists the six query categories with examples:
  - Multi-Version Policy Rules: probation GPA requirement changed from 2.0 to 2.5 after 2022.
  - Legacy Exception Rules: students enrolled before 2021 follow the old graduation rules ("Do students enrolled in 2020 need a thesis?").
  - Policy Name/Code Revisions: "Data Security 301" renamed to "Data Privacy 401" in 2024.
  - Emergency/Temporary Rules: pass/fail grading allowed during COVID-19.
  - Historical, Retrospective Fact: tuition of $5,000 in 2015 rising to $6,000 in 2018.
  - Implicit Time Context: encryption rules revised in 2023 ("What are the encryption rules for banks?").
- Clauses carry DET expressions or validity intervals. Example: a refund window of 30 days is later shortened to 14 days or restricted to annual subscriptions.
- Each query has `gold_docs` (the minimal versions needed). Other versions in the same family serve as temporally challenging `non_gold_docs`.
- 4.3: GPT-4o, Claude-3.7-Sonnet and Qwen2.5-72B act as independent validators, with multi-model agreement used as a consistency filter. The criteria are Relevance (does the query match its category), Derivability (is the answer fully supported by gold_docs), Time Sensitivity (number of time types and change frequency) and Domain Specificity. An instance is kept only if the validators agree that the answer is supported and that temporal reasoning is required.
- Table 2 (benchmark comparison, judged with Qwen2.5-72B). TimelyQABench has 2.04–2.32 required time types, 100% availability of required time types, and domain specificity 4.20–4.83. Prior benchmarks: TimeR4 (2.36 / 29.51% / 2.44), CRAG (2.91 / 7.58% / 3.04), TS-Retriever (2.26 / 3.98% / 2.81), RealTime QA (2.01 / 95.53% / 3.12), TimeQA (2.17 / 21.33% / 2.53).
- Table 3 (BGE similarity among candidate documents): TimelyQABench Company 0.71, Law 0.61, Terms of Service 0.73, University 0.68 (3,000 queries each). Others: StreamingQA 0.35, CRAG 0.36, RealTimeQA 0.35, TS-Retriever 0.58, TimeR4 0.34.

### Key terms / numbers
- Validators: GPT-4o, Claude-3.7-Sonnet, Qwen2.5-72B
- BGE overlap: 0.61–0.73 (TimelyQABench) vs. 0.34–0.58 (others)

## Page 7

[PDF p. 7](../02-nam-2026-timelyrag/timelyrag.pdf#page=7)

**Sections on this page:** 4.4 TimelyQABench Analysis (continued); 5 Experimental Results; 5.1 Experimental Setup; 5.2 Retrieval Performance Comparison; 5.2.1 Overlapping-Evolving Benchmark; Table 4

### Summary
- TimelyQABench annotates every time type for clause-level alignment. Its high BGE similarity within policy families (Table 3) shows that semantic matching alone cannot solve it.
- Setup: the backbones are BM25, BGE-M3, NV-Embed-V2 and BGE-Gemma2, with TimelyRAG applied as a reranker on each fixed first-stage retriever. Datasets: TimelyQABench (overlapping-evolving), TS-Retriever (disjoint-evolving) and FiQA from BEIR (non-evolving). Metrics: nDCG@k, MAP@k, Recall@k, Hit@k.
- Generation evaluation: baseline RAG and TimelyRAG-augmented RAG both use the Llama-3.3-70B generator. GPT-5 serves as a pairwise judge of correctness and temporal validity and reports win/tie/lose.
- α(Q) is set by "the first heuristic" for 5.2.1 and by "the second heuristic" for 5.2.2 and 5.2.3. The page does not define these heuristics further.
- Table 4 (baseline / +TimelyRAG, nDCG@10). Law: BM25 .174/.189, BGE-M3 .172/.179, NV-Embed-V2 .179/.221, BGE-Gemma2 .183/.224. University: BM25 .197/.246, BGE-M3 .173/.213, NV .183/.222, Gemma2 .181/.216. Company: BM25 .226/.227, BGE-M3 .197/.200, NV .195/.228, Gemma2 .197/.230. Terms of Service: BM25 .113/.134, BGE-M3 .059/.071, NV .062/.078, Gemma2 .068/.088. MAP, Recall and Hit@10 rise in the same direction; one cell is unchanged (Company BGE-Gemma2 Recall@10, .183/.183).
- The largest gains are +24.8% nDCG@10 for BM25 on University and +28.6% for BGE-Gemma2 on Terms of Service.
- Four extra time-aware baselines are introduced: Temporal Query Rewriting (adds temporal context at several granularities), Rule-based Effective-Date Filtering (hard constraints), LLM-based Temporal Reranking (GPT-4o-mini), and Oracle Temporal Filtering (gold temporal info, upper bound only).

### Key terms / numbers
- Best gains: +24.8% (BM25, University), +28.6% (BGE-Gemma2, Terms of Service), nDCG@10
- Generator Llama-3.3-70B; judge GPT-5

## Page 8

[PDF p. 8](../02-nam-2026-timelyrag/timelyrag.pdf#page=8)

**Sections on this page:** 5.2.1 (continued); 5.2.2 Disjoint-Evolving Benchmark; 5.2.3 General RAG Benchmark; 5.3 Generation Evaluation; 5.4 Temporal Sensitivity Analysis; 5.5 Ablation Study (start); Tables 5–7; Figure 4

### Summary
- Table 5 (TimelyQABench, nDCG@5 / MAP@5): Vanilla BM25 0.2087/0.1846 and BGE-M3 0.1784/0.1594; Temporal Query Rewriting 0.1486/0.1314 (BM25) and 0.1351/0.1205 (BGE-M3); Rule-based Effective-Date Filtering 0.1683/0.1500 and 0.1386/0.1237; LLM-based Temporal Reranking 0.1948/0.1775; **TimelyRAG** 0.2821/0.2607 (BM25) and 0.2326/0.2154 (BGE-M3); Oracle Temporal Filtering 0.3323/0.3066 and 0.2771/0.2537.
- TimelyRAG beats every deployable time-aware baseline. Query rewriting and rule-based filtering actually score below the vanilla retrievers. The oracle gap suggests further gains are possible with more accurate temporal information.
- Table 6 (TS-Retriever dataset, disjoint-evolving), nDCG@3 / @5: TS-Retriever 0.539/0.547; BM25 0.022 → +TimelyRAG 0.641 (@5: 0.025 → 0.679); SentenceBERT 0.392 → 0.811; BGE-M3 0.716 → 0.874 (@5 0.729 → 0.875). Some Recall values fall: BM25+TimelyRAG Recall@5 is 0.391 vs. TS-Retriever's 0.527, and BGE-M3 Recall@5 drops from 0.528 to 0.451.
- Table 7 (BEIR-FiQA, non-temporal): scores are identical with and without TimelyRAG (BM25 nDCG@10 0.199, SentenceBERT 0.485, BGE-M3 0.729), because time-aware scoring is inactive when there is no temporal context.
- Figure 4 (GPT-5 pairwise win/tie/lose, %). Law: BM25+TimelyRAG 58.3/27.9/13.8, BGE-M3 55.6/29.7/14.7. University: 61.4/25.8/12.8 and 57.2/28.9/13.9. Company: 63.5/23.7/12.8 and 66.1/21.3/12.6. Terms of Service: 60.7/26.4/12.9 and 56.8/29.1/14.1. TimelyRAG wins most comparisons in every domain.
- 5.4: on TimelyQABench-University the optimal α(Q) values cluster near 1.0 (84.6% for BM25, 85.0% for BGE-M3). The authors read this as the benchmark requiring clause-level temporal validity.
- 5.5 begins the ablation with three variants: Naive-Dist (uniform weighting of all Eq. 4 terms, no causal constraint), without the event-time indicator in Eq. 7, and without Gran(Q).

### Key terms / numbers
- Averaged BM25 nDCG@5: 0.2087 → 0.2821 (oracle 0.3323)
- FiQA: zero change
- Optimal α near 1.0 for 84.6% / 85.0% of queries

## Page 9

[PDF p. 9](../02-nam-2026-timelyrag/timelyrag.pdf#page=9)

**Sections on this page:** 5.5 Ablation Study (continued); 5.6 Computational Overhead; 5.7 Candidate-Pool Sensitivity; 6 Conclusion; Acknowledgments; Figure 5; Tables 8–10

### Summary
- Figure 5 shows histograms of the best α(Q) on the University dataset for BM25+TimelyRAG and BGE-M3+TimelyRAG. Most mass sits at α = 1.0 (84.6% and 85.0%); other bins are around 1–3%.
- Table 8 (ablation, University, BM25, nDCG@10 / MAP@10 / Recall@10 / Hit@10): Naive-Dist 0.202/0.162/0.240/0.320; w/o 1_hasET 0.205/0.166/0.238/0.319; w/o Gran(Q) 0.206/0.168/0.237/0.318; full TimelyRAG 0.246/0.213/0.250/0.340. Each component is reported to help. Full results are in Appendix C.6.
- 5.6 / Table 9 (averaged over four domains): overhead is 2.15 ms/query on BM25 (nDCG@5 0.2087 → 0.2821) and 2.64 ms/query on BGE-M3 (0.1783 → 0.2326; MAP@5 0.1593 → 0.2156). The temporal module needs about 5.9 × 10^3 CPU-side operations per query, against 1.23 × 10^8 FLOPs/query for dense similarity. Document encoding is offline and excluded.
- 5.7 / Table 10 (pool size N, nDCG@5). BM25: N=10 0.2646, 50 0.2821, 100 0.2830, 250 0.2820. BGE-M3: 10 0.2176, 50 0.2328, 100 0.2342, 250 0.2353. Going from 10 to 50 helps a lot; beyond 50 gains are marginal.
- Conclusion: combining semantic relevance with clause-level temporal compatibility separates similar versions that differ in validity. The authors argue that reliable QA over evolving documents needs version-valid, clause-level temporal retrieval.
- Acknowledgments: funding from Korean MSIT/IITP (Top-Tier AI Global HRD), KISTI (KONI LLM project) and MSIT & Gwangju (AICA).

### Key terms / numbers
- Overhead: 2.15 ms (BM25), 2.64 ms (BGE-M3) per query
- Ablation: full 0.246 vs. best partial variant 0.206 nDCG@10
- Pool saturation around N = 50

## Page 10

[PDF p. 10](../02-nam-2026-timelyrag/timelyrag.pdf#page=10)

**Sections on this page:** Limitations; Ethics Statement; References (start)

### Summary
- Limitation 1: the temporal distance function is interpretable but simple. Modelling complex temporal logic, causal relations and multi-event dependencies is left to future work.
- Limitation 2: as a reranker, TimelyRAG depends on the first-stage retriever including the relevant versions in the candidate pool.
- Limitation 3: temporal signals are harder to obtain in documents without explicit amendment or effective-date conventions. Regulation-heavy corpora usually provide them through metadata or formulaic text, and the fallback and adaptive weighting partly mitigate the problem.
- Limitation 4: TimelyQABench is synthetic. Extending it with real-world versioned corpora is named as an important future direction.
- Ethics: there is no personal or human-subject data. Because the data are LLM-generated and LLM-validated, they may carry model and prompt biases; multi-model validation and released prompts are the mitigation. Human validation was done by two annotators from the authors' group on 50 random instances. The tool is not a substitute for professional legal or regulatory advice. The benchmark, prompts and scripts are released "under a permissive open-source license".
- References begin: Brown et al. 2020 (GPT-3), Chen et al. 2024a (M3-embedding/BGE-M3), Chen et al. 2021 (TimeQA), Chen et al. 2024b (FlexiQA), Chen et al. 2025 (ChronoQA, Scientific Data), Chen et al. 2022 (SubGTR), Chung et al. 2024, Grattafiori et al. 2024 (Llama 3), Izacard et al. 2022/2023 (Contriever), Jia et al. 2021 (EXAQT).

### Key terms / numbers
- Human validation: 2 annotators, 50 instances

## Page 11

[PDF p. 11](../02-nam-2026-timelyrag/timelyrag.pdf#page=11)

**Sections on this page:** References (continued, end)

### Summary
- This page holds the rest of the reference list, alphabetical from Jia et al. (cont.) to Zhang et al.
- Notable entries: Kamalloo et al. 2023 (open-domain QA evaluation in the LLM era); Karpukhin et al. 2020 (DPR); Kasai et al. 2023 (RealTime QA); Lee et al. 2025 (NV-Embed, ICLR); Lewis et al. 2020 (RAG); Liska et al. 2022 (StreamingQA, ICML); Mavromatis et al. 2022 (TempoQR); Qian et al. 2024 (TimeR4, EMNLP); Reimers & Gurevych 2019 (Sentence-BERT); Robertson et al. 2009 and Robertson & Walker 1994 (BM25); Santhanam et al. 2022 (ColBERTv2); Saxena et al. 2021 (CronKGQA); Thakur et al. 2021 (BEIR); Wu et al. 2024 (TS-Retriever, CIKM); Yang et al. 2024 (CRAG, NeurIPS); Zhang et al. 2024 (MRAG, arXiv 2412.15540).

## Page 12

[PDF p. 12](../02-nam-2026-timelyrag/timelyrag.pdf#page=12)

**Sections on this page:** Appendix A Temporal Granularity; A.1 Final Granularity; A.2 Query-Side Estimation; A.3 Document-Side Estimation; B Multi-Dimensional Validation Results (start); Table 11

### Summary
- Granularity sets the resolution for interpreting time expressions and feeds the α(Q) gate in Eq. 7. Finer granularity (e.g. hour) means a stronger temporal constraint.
- A.1: Gran(Q) ∈ {hour, day, month, year}, with ordinal φ(year)=0, φ(month)=1, φ(day)=2, φ(hour)=3. The final value takes the finer of the query-side and document-side granularities. If the two differ by Δ ≥ 2 levels, one is pulled one level toward the finer side so that the jump is not abrupt (e.g. year directly to day). Gran(Q) sets the time unit used in Eq. 4, and a finer Gran gives a higher α(Q).
- Defaults: if QET is missing, Gran defaults to month and insertion times substitute for the missing event terms. Missing document times fall back to DIT under DIT < QIT. When there are multiple QET or DET values, the pair that minimizes Eq. 4 is chosen.
- A.2: query granularity is detected with regex-like patterns from fine to coarse (YYYY-MM-DD HH:MM, YYYY-MM-DD, YYYY-MM, YYYY). The finest match wins; with no match the default is month.
- A.3: document granularity uses the top-N candidates' DIT/DET. It computes the fractions p_hour (nonzero hour or minute), p_day (day ≠ 1) and p_month (month ≠ 1), and picks the finest level whose fraction is at least τ = 0.7; otherwise year.
- Table 11 (Qwen2.5-72B validation, 3,000 queries per domain): Relevance (out of 5) is Law 4.98, University 4.90, Company 4.88, Terms of Service 4.94. Derivability (number of docs) is 3.45, 3.05, 2.82, 3.09.

### Key terms / numbers
- τ = 0.7; default granularity = month
- Relevance 4.88–4.98; derivability 2.82–3.45 documents

## Page 13

[PDF p. 13](../02-nam-2026-timelyrag/timelyrag.pdf#page=13)

**Sections on this page:** B Multi-Dimensional Validation Results (continued); C Additional Experimental Results; C.1 Backbone Retrievers; C.2 Datasets; Table 12

### Summary
- Table 12 (extra retrievers on TimelyQABench, nDCG@10). Law: TS-Retriever 0.0188; DPR 0.0007 → 0.0009; Contriever 0.0023 → 0.0026; ColBERT 0.0350 → 0.0410. University: TS-Retriever 0.0301; DPR 0.0001 → 0.0002; Contriever 0.0044 → 0.0056; ColBERT 0.0812 → 0.0972. Company: TS-Retriever 0.0205; ColBERT 0.0622 → 0.0722. Terms of Service: TS-Retriever 0.0375; ColBERT 0.0555 → 0.0651. These absolute scores are very low.
- Appendix B: average relevance across domains is 4.93 out of 5. On average 3.10 passages are needed to derive an answer, which the authors attribute to having to consult several revised versions.
- Hardware: a single NVIDIA RTX 6000 Ada Generation server.
- C.1 backbones: BM25, BGE-M3 (dense, sparse and multi-vector), Sentence-BERT, DPR, Contriever (unsupervised) and ColBERT (late interaction). Each is tested vanilla and with TimelyRAG.
- C.2 datasets: TimelyQABench (four regulation domains); TS-Retriever (Wikipedia revisions with timestamped questions); FiQA from BEIR (financial questions on stock markets and financial regulations).

### Key terms / numbers
- Mean relevance 4.93; mean derivability 3.10 passages
- ColBERT University nDCG@10: 0.0812 → 0.0972

## Page 14

[PDF p. 14](../02-nam-2026-timelyrag/timelyrag.pdf#page=14)

**Sections on this page:** C.3 Results and Analysis; C.4 Human Validation; C.5 Category-Wise Analysis; C.6 Expanded Ablation; D Prompts; D.1 Benchmark Dataset Generation Prompt (start); Tables 13–15

### Summary
- C.3: baseline absolute scores in Table 12 are "strikingly low" because versions overlap heavily and often differ only in validity periods, effective dates or scope. Every retriever, including DPR and Contriever, improves with TimelyRAG.
- C.4 / Table 13 (pilot human evaluation on 50 random queries by two annotators from the authors' group). Human vs. LLM: time types 2.73 vs. 2.15; domain specificity 4.38 vs. 4.40; relevance 4.74 vs. 4.93; derivability 3.39 vs. 3.10. The authors report no substantial discrepancy.
- C.5 / Table 14 (Company, nDCG@10, BM25 → +TimelyRAG and BGE-M3 → +TimelyRAG):
  - Multi-Version 0.222 → 0.225 and 0.171 → 0.181
  - Legacy Exception 0.263 → 0.271 and 0.246 → 0.246
  - Name/Code Revisions 0.201 → 0.214 and 0.155 → 0.156
  - Emergency 0.287 → 0.297 and 0.300 → 0.304
  - Historical/Retrospective 0.186 → 0.157 and 0.133 → 0.130 (degrades)
  - Implicit Time 0.197 → 0.199 and 0.176 → 0.182
- The only clear degradation is in Historical/Retrospective Fact. The authors suggest retrospective queries need more precise handling of past validity intervals.
- C.6 / Table 15 (nDCG@5; Naive-Dist / w/o ET / w/o Gran / TimelyRAG). Company BM25 0.203/0.214/0.221/0.227; Law BM25 0.162/0.174/0.183/0.189; Terms BM25 0.113/0.123/0.129/0.134; University BM25 0.202/0.205/0.206/0.246; BGE-M3 rows follow the same ordering. The full model is best in all eight settings.
- D.1 starts describing Table 16, the prompt for generating time-sensitive Korean QA in regulation domains. The text says it reflects temporal variability "in corporate policies".

### Key terms / numbers
- Human pilot: n = 50, 2 annotators
- Historical/Retrospective is the one category where TimelyRAG hurts

## Page 15

[PDF p. 15](../02-nam-2026-timelyrag/timelyrag.pdf#page=15)

**Sections on this page:** D.1 Benchmark Dataset Generation Prompt (continued); D.2 Benchmark Validation Prompt

### Summary
- D.1 (end): the generation prompt sets structured requirements for the query timestamp, semantically overlapping but temporally distinct documents, and gold document labels, to keep instances consistent and temporally grounded.
- D.2: Table 17 is the validation prompt. "Annotators" (the validators) score the query's relevance to its category, identify the documents needed to derive the answer, determine which temporal types (QIT, QET, DIT, DET) are involved, describe how often the answer may change, and rate how domain-specific the language is.
- The rest of the page (lower left column and the whole right column) is blank.

## Page 16

[PDF p. 16](../02-nam-2026-timelyrag/timelyrag.pdf#page=16)

**Sections on this page:** Appendix D, Table 16 (generation prompt)

### Summary
- The whole page is Table 16, "Time-critical Korean QA and corpus benchmark generation prompt".
- Step 1, Role and Purpose: the model is an expert dataset builder for *Korean corporate HR policies* in a RAG system. It must generate realistic, time-sensitive samples showing how regulations change over time and how that affects answerability. Output is in Korean.
- Step 2, Components: `category`; `query_ko` (specific, realistic and time-sensitive; avoid "what changed"; vary roles, years, departments and contract types; answerable only with the correct versions); `query_insert_time` (YYYY-MM-DD HH:MM:SS); `answer` (fully supported by the documents); `docs_ko` (a list of **10** Korean policy passages on a common topic whose content varies to simulate revisions, each with `text` and `doc_insert_time`); `gold_docs` (0-based indices).
- Step 3, Constraints: no repeated queries, no boilerplate, distinct questions, raw JSON only.
- Step 4 gives the JSON output schema.

### Key terms / numbers
- 10 candidate passages per generated sample
- Timestamps at second granularity (YYYY-MM-DD HH:MM:SS)

## Page 17

[PDF p. 17](../02-nam-2026-timelyrag/timelyrag.pdf#page=17)

**Sections on this page:** Appendix D, Table 17 (validation prompt)

### Summary
- The whole page is Table 17, "Validation prompt used to annotate time-critical QA samples across four dimensions".
- Step 1, Role: a professional Korean benchmark evaluator for time-sensitive document QA within RAG.
- Step 2: note the topic domain (e.g. HR, legal, university regulations).
- Step 3 defines the time types: QIT (when the user created the query), QET (temporal expressions in the query), DIT (when the document was added to the database), DET (time expressions inside the document).
- Step 4, Dimensions: Relevance (1–5, does the query match its category); Derivability (indices of the required documents, returned as `supporting_docs`); Time Sensitivity (which time types are involved); Domain Specificity (1–5).
- Step 5 gives the JSON output with score/reason fields, `supporting_docs`, and `available_time_types` / `required_time_types` lists.
- This is the last page of the PDF.
