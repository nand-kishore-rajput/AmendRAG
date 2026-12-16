# 10. TALD-Bench: summary by page

Paper: [tald-bench.pdf](../10-huang-2026-tald-bench/tald-bench.pdf) (19 pages) · Entry: [entry.md](../10-huang-2026-tald-bench/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../10-huang-2026-tald-bench/tald-bench.pdf#page=1)): Title and authors; Abstract; 1 Introduction
- [Page 2](#page-2) ([PDF p. 2](../10-huang-2026-tald-bench/tald-bench.pdf#page=2)): Figure 1; 1 Introduction (cont., contributions); 2 The Temporal Applicable-Law Determination Task; 2.1 Preliminaries
- [Page 3](#page-3) ([PDF p. 3](../10-huang-2026-tald-bench/tald-bench.pdf#page=3)): 2.1 Preliminaries (cont.); 2.2 Task Definition; 3 Evaluation Setup; 3.1 Research Questions; 3.2 TALD-Bench Dataset Construction; 3.3 General Experimental Setups
- [Page 4](#page-4) ([PDF p. 4](../10-huang-2026-tald-bench/tald-bench.pdf#page=4)): Figure 2; 3.3 General Experimental Setups (cont.: Models, Evaluation Protocol); 4 Evaluation Results; 4.1 Results on Temporal Version Selection
- [Page 5](#page-5) ([PDF p. 5](../10-huang-2026-tald-bench/tald-bench.pdf#page=5)): Figure 3; Figure 4; 4.2 Results on Sources of TALD Failure (Experiment 3, Finding 3 start)
- [Page 6](#page-6) ([PDF p. 6](../10-huang-2026-tald-bench/tald-bench.pdf#page=6)): Table 1; 4.2 Results on Sources of TALD Failure (cont.: Finding 3, Experiment 4, Findings 4a/4b, Experiment 5 start)
- [Page 7](#page-7) ([PDF p. 7](../10-huang-2026-tald-bench/tald-bench.pdf#page=7)): Figure 5; 4.2 (cont.: Experiment 5, Finding 5); 4.3 Results on Hint-Elicited Exploration (Experiment 6 start)
- [Page 8](#page-8) ([PDF p. 8](../10-huang-2026-tald-bench/tald-bench.pdf#page=8)): 4.3 (cont.: entropy definition, Finding 6); 5 Related Work; 6 Conclusion (start)
- [Page 9](#page-9) ([PDF p. 9](../10-huang-2026-tald-bench/tald-bench.pdf#page=9)): 6 Conclusion (end); Limitations; Ethics Statement; References (start)
- [Page 10](#page-10) ([PDF p. 10](../10-huang-2026-tald-bench/tald-bench.pdf#page=10)): References (cont.)
- [Page 11](#page-11) ([PDF p. 11](../10-huang-2026-tald-bench/tald-bench.pdf#page=11)): References (end)
- [Page 12](#page-12) ([PDF p. 12](../10-huang-2026-tald-bench/tald-bench.pdf#page=12)): A TALD-Bench Dataset; A.1 Case Selection and Quality Control; A.2 Statutory Correspondences and Version Labels; B Construction of the Knowledge Probes; B.1 Statutory-Version Questions; B.2 Temporal-Effect Rule Questions (start)
- [Page 13](#page-13) ([PDF p. 13](../10-huang-2026-tald-bench/tald-bench.pdf#page=13)): Table 2; B.2 Temporal-Effect Rule Questions (cont.); C Models and Evaluation Protocol; C.1 Model Names and Configurations; C.2 Generation, Sampling, and Aggregation
- [Page 14](#page-14) ([PDF p. 14](../10-huang-2026-tald-bench/tald-bench.pdf#page=14)): Table 3; C.2 (cont.); C.3 Error-Type Analysis; C.4 Version-Related Entropy Estimation
- [Page 15](#page-15) ([PDF p. 15](../10-huang-2026-tald-bench/tald-bench.pdf#page=15)): D Temporal-Law Guidance; E Additional Evaluation Results; E.1 RQ1: Performance Across Statutory Versions; E.2 RQ2: External General Reasoning Benchmarks and Hint Alignment (start)
- [Page 16](#page-16) ([PDF p. 16](../10-huang-2026-tald-bench/tald-bench.pdf#page=16)): Table 4; Table 5; E.2 (cont.: configuration matching, correlation analysis); E.3 RQ3: Accuracy and Version-Related Entropy (start)
- [Page 17](#page-17) ([PDF p. 17](../10-huang-2026-tald-bench/tald-bench.pdf#page=17)): Table 6; Table 7; E.3 (cont.); F Prompt Templates (intro)
- [Page 18](#page-18) ([PDF p. 18](../10-huang-2026-tald-bench/tald-bench.pdf#page=18)): F Prompt Templates (Prompt 1: Statutory-version knowledge probe; Prompt 2: Temporal-effect rule probe)
- [Page 19](#page-19) ([PDF p. 19](../10-huang-2026-tald-bench/tald-bench.pdf#page=19)): F Prompt Templates (Prompt 3: No Hint; Prompt 4: Weak Hint; Prompt 5: Strong Hint)

## Page 1

[PDF p. 1](../10-huang-2026-tald-bench/tald-bench.pdf#page=1)

**Sections on this page:** Title and authors; Abstract; 1 Introduction

### Summary
- Title: "When Do LLMs Apply the Wrong Law? Diagnosing LLM Failures in Temporal Legal Reasoning". Ten authors from Institute of Science Tokyo, Osaka University, NII LLMC, University of Tokyo, NAIST, and Center of Juris-Informatics (ROIS-DS); the corresponding author is Shuyuan Zheng. The arXiv stamp reads 2608.14610v2 [cs.AI], 15 Oct 2026.
- Abstract: legal reasoning requires identifying which version of a statute applies, usually based on when the legally relevant events occurred rather than when the case is adjudicated. The paper formalizes this as Temporal Applicable-Law Determination (TALD) and builds TALD-Bench, a benchmark of 51,956 Chinese civil judgments spanning the enactment of the Civil Code.
- Three findings across nine LLMs: (1) a strong bias toward newer law, with over 70% accuracy on new-law cases but below 25% on old-law cases; (2) models know statutory versions and temporal-effect rules but cannot apply that knowledge to cases. Stronger general reasoning does not reliably give better TALD accuracy, while temporal-law hints help substantially. (3) Hints also increase uncertainty during statutory-version reasoning, which may help models reconsider their default preference for newer law.
- Conclusion of the abstract: the priority should be adapting how LLMs apply their existing capabilities, not only improving legal knowledge or general reasoning.
- Footnote 1: "Our code and data will be released upon acceptance."
- Introduction: LLMs are used for legal judgment prediction, legal fact prediction, court opinion generation, and contract analysis. Reliable legal reasoning also requires determining *which version* of a law applies. Under non-retroactivity, the applicable law generally depends on when the legally relevant events occurred, subject to exceptions (Juratowitch, 2008).
- Motivating example (Fig. 1): a dispute adjudicated in 2023 that concerns a guarantee established in 2016, before a new statutory framework took effect in 2021. The authors call this capability **temporal legal reasoning**.
- Gap: prior work studies event ordering, temporal distribution shift, and adaptation to statutory revisions (Barale et al., 2025; T.Y.S.S and Vuong, 2025; Han et al., 2026b). None of it tests whether a model can identify the applicable version from case facts. Knowing which laws existed when does not imply knowing which version governs a given dispute.

### Key terms / numbers
- **TALD**: Temporal Applicable-Law Determination. Identify the applicable statutory version from case facts and legal questions.
- **Temporal legal reasoning**: determining which events are legally decisive and how temporal-effect rules apply to them.
- 51,956 real Chinese civil judgments; labels come from the statutory provisions cited in the judicial decisions.
- Nine LLMs evaluated; new-law accuracy >70%, old-law accuracy <25%.

## Page 2

[PDF p. 2](../10-huang-2026-tald-bench/tald-bench.pdf#page=2)

**Sections on this page:** Figure 1; 1 Introduction (cont., contributions); 2 The Temporal Applicable-Law Determination Task; 2.1 Preliminaries

### Summary
- Figure 1 places TALD as a step inside legal reasoning: case facts and legal question -> TALD -> temporally applicable statutory version -> application of the law -> legal conclusion.
- Worked example in Fig. 1, a guarantee dispute. On 28 Dec 2016 owner A entrusted shop operations to B for 20 years. Developer C guaranteed B's rent and penalties, but the guarantee type was unclear. In 2023 the rent was unpaid and A claimed against C. Timeline: 1995 Guarantee Law enacted; 2016 guarantee formed; 2021 new version took effect; 2023 unpaid rent and claim.
- The illustrated LLM reasoning has three steps: (1) identify the legal relationship; (2) find the legally relevant time (2016, when the guarantee was formed; non-retroactivity points to 1995); (3) check retroactivity exceptions (gap filling, rights protection; none applies). TALD output: the 1995 version. Legal conclusion: C's guarantee is joint and several.
- Preview of findings: new-law TALD >70% vs old-law <25%; error analysis shows models often apply newer provisions where earlier laws govern. Models do well on knowledge probes but fail to apply that knowledge. General reasoning does not consistently predict TALD, while simple hints help. Hints raise both accuracy and uncertainty.
- Contributions: (1) the TALD task and TALD-Bench, a large judgment-derived benchmark; (2) a systematic diagnosis of a strong newer-law bias and of the gap between demonstrated knowledge or reasoning and its application; (3) a behavioral analysis showing that temporal-law guidance improves TALD, with token-level evidence that models reconsider statutory alternatives.
- 2.1 Preliminaries: statutes evolve through enactment, amendment, and repeal, so multiple versions govern the same issue. Non-retroactivity generally ties the version to when the events occurred. Exceptions can apply newer provisions to earlier events, e.g. to fill gaps or better protect parties' rights (Kryvoi and Matos, 2021; Supreme People's Court, 2020).
- A dispute arising after a revision may still be governed by the earlier law. Temporal legal reasoning therefore needs more than recalling provisions or their effective dates (the sentence continues on p. 3).

### Key terms / numbers
- **Non-retroactivity**: the applicable version is determined by when the legally relevant events occurred.
- Exceptions: gap-filling and better protection of parties' rights.

## Page 3

[PDF p. 3](../10-huang-2026-tald-bench/tald-bench.pdf#page=3)

**Sections on this page:** 2.1 Preliminaries (cont.); 2.2 Task Definition; 3 Evaluation Setup; 3.1 Research Questions; 3.2 TALD-Bench Dataset Construction; 3.3 General Experimental Setups

### Summary
- Models must determine which version governs the specific legal issue. This is the legal basis for later reasoning, since different versions can assign different consequences to the same facts.
- Task definition: given case facts F, legal question Q, and a set of candidate provisions N = {1..n}, each possibly with multiple versions, the reference output is y = [y1..yn]. Here yi is the applicable version of provision i, with yi = -1 if the provision is not applicable. The model predicts ŷ.
- The TALD score is the number of correctly matched provision-version pairs divided by the number of provisions selected by either the model or the reference. A provision counts only if both the provision and its version are correct.
- RQ1 (temporal version selection): how reliably do LLMs pick the applicable version, on old-law vs new-law cases, and what error patterns appear? RQ2 (sources of failure): is it legal knowledge or general reasoning, and do temporal-law hints help? RQ3 (reasoning behavior): how do hints change token-level predictive uncertainty at version-related positions?
- Dataset: Chinese civil judgments around the 2021 Civil Code transition. The Code consolidated and revised several predecessor statutes. 51,956 Chinese-language judgments issued 2022–2024 were collected from China Judgments Online (wenshu.court.gov.cn). Inputs are case facts plus plaintiff claims. Labels are the statutory provisions cited in the judgment. The court's legal reasoning is excluded from the input. Two legally trained coauthors manually checked about 1% of the processed judgments for extraction accuracy.
- Splits: old-law cases cite predecessor statutes (e.g. Contract Law, Property Law); new-law cases cite the corresponding Civil Code provisions. The splits are balanced at 25,978 cases each. Article-level correspondences cover all 1,260 Civil Code articles and their earlier counterparts where they exist.
- RQ2 probes: 50 statutory-version questions and 16 temporal-effect-rule questions (Appendix B).
- Models (start of list): GPT-5.4, Claude Opus 4.6, Gemini-3.1-Pro, DeepSeek-V3.2, GLM-4.7, Qwen3-235B, ... (the list continues on p. 4).

### Key terms / numbers
- TALD(ŷ; y) = Σ_i 1(ŷi = yi ≠ -1) / |{i : yi ≠ -1 ∨ ŷi ≠ -1}|
- 51,956 judgments (2022–2024); 25,978 per split; 1,260 Civil Code articles mapped.
- Probes: 50 version questions, 16 temporal-effect questions.

## Page 4

[PDF p. 4](../10-huang-2026-tald-bench/tald-bench.pdf#page=4)

**Sections on this page:** Figure 2; 3.3 General Experimental Setups (cont.: Models, Evaluation Protocol); 4 Evaluation Results; 4.1 Results on Temporal Version Selection

### Summary
- Figure 2a gives TALD accuracy as old-law / new-law: DeepSeek-V3.2 0.092/0.746; GLM-4.7 0.080/0.787; GPT-5.4 0.237/0.701; Gemini-3.1-Pro 0.135/0.843; Claude Opus 4.6 0.014/0.820; Qwen3-235B 0.148/0.730; Qwen3-80B 0.028/0.798; Qwen3-30B 0.020/0.765; LegalOne-8B 0.093/0.800.
- Figure 2b gives the weighted error distribution pooled across both splits, as stacked bars summing to 100%: old-to-new, new-to-old, and irrelevant-law errors.
- Models (cont.): Qwen3-80B, Qwen3-30B, LegalOne-8B. Reasoning and non-reasoning configurations are evaluated where applicable (Appendix C.1).
- Evaluation protocol: for RQ1/RQ2, each run samples 100 cases per split and is repeated over 4 sampling seeds. This is sampled rather than full-benchmark evaluation because of inference cost. The same cases are shared across models and prompt conditions within a run, so comparisons are paired. RQ3 uses 100 old-law cases per run and 3 seeds with locally deployed models to obtain token probabilities. Results are means with standard errors over seeds.
- Experiment 1 evaluates models in competitive thinking or high-effort mode and reports old-law and new-law accuracy separately. **Finding 1:** all nine models exceed 0.70 on new-law cases but fall below 0.25 on old-law cases, so strong new-law performance hides failures where earlier law governs.
- Experiment 2 is an error-type analysis. OLD-TO-NEW: a required earlier law is missed and the Civil Code is cited instead. NEW-TO-OLD: the reverse. IRRELEVANT-LAW: the required law is missed and no version of it is cited. Errors are normalized by each case's number of required laws and pooled across splits (Appendix C.3).
- **Finding 2:** OLD-TO-NEW errors account for 69–94% of weighted errors; NEW-TO-OLD errors for at most 14%. The Finding 1 gap stems mainly from a systematic preference for newer law.

### Key terms / numbers
- Sampling: 100 cases/split/run, 4 seeds (RQ1–RQ2); 100 old-law cases, 3 seeds (RQ3).
- Old-law range 0.014 (Claude Opus 4.6) to 0.237 (GPT-5.4); new-law range 0.701 to 0.843.
- OLD-TO-NEW share: 69–94%; NEW-TO-OLD: ≤14%.

## Page 5

[PDF p. 5](../10-huang-2026-tald-bench/tald-bench.pdf#page=5)

**Sections on this page:** Figure 3; Figure 4; 4.2 Results on Sources of TALD Failure (Experiment 3, Finding 3 start)

### Summary
- Figure 3a gives statutory-version probe accuracy: DeepSeek-V3.2 0.88; GLM-4.7 0.98; GPT-5.4 0.98; Gemini-3.1-Pro 1.00; Claude Opus 4.6 0.92; Qwen3-235B 0.98; Qwen3-80B 1.00; Qwen3-30B 0.90; LegalOne-8B 1.00.
- Figure 3b gives temporal-effect rule probe accuracy: 0.94, 1.00, 0.94, 0.94, 0.94, 1.00, 0.81, 0.88, 0.88 (same model order).
- Figure 4 is a set of Spearman correlation heatmaps between GPQA, HLE, LCB and old-law TALD. The benchmarks correlate with each other at 0.830–0.967. With TALD: no hint 0.146/0.163/0.189; weak hint 0.467/0.549/0.697; strong hint 0.456/0.577/0.758 (GPQA/HLE/LCB).
- RQ2 framing: three capabilities that LLMs acquire are knowledge, instruction following, and reasoning. Instruction following is ruled out as the cause because models return the requested provisions and do fairly well on new-law cases.
- Experiment 3 tests the hypothesis that old-law failure comes from missing knowledge of earlier provisions, version confusion, or not knowing temporal applicability. It uses two MCQ probes.
- Statutory-version probe: 50 questions built from Civil Code–predecessor correspondences. Experts chose provisions with major substantive revisions. Each question shows one provision and asks whether it comes from the Civil Code or the earlier statute.
- Temporal-effect rule probe: 16 questions based on the Supreme People's Court judicial interpretation of the Civil Code's temporal effect (2020). Each asks for the legally correct option under a given temporal condition.
- **Finding 3** (start): models score 0.88–1.00 on the version probe, far above their old-law accuracy. They recognize a provision's version but struggle to select the applicable one (continues on p. 6).

### Key terms / numbers
- Version probe: 0.88–1.00. Temporal-effect probe: 0.81–1.00.
- Spearman ρ (TALD vs GPQA/HLE/LCB): no hint 0.146/0.163/0.189.

## Page 6

[PDF p. 6](../10-huang-2026-tald-bench/tald-bench.pdf#page=6)

**Sections on this page:** Table 1; 4.2 Results on Sources of TALD Failure (cont.: Finding 3, Experiment 4, Findings 4a/4b, Experiment 5 start)

### Summary
- Table 1 shows the effect of temporal-law hints on old-law TALD accuracy (mean ± SE across seeds), as Default / Weak / Strong. Examples: Gemini-3.1-Pro low 0.146 / 0.501 / 0.439. GPT-5.4 high 0.237 / 0.416 / 0.457. Claude Opus 4.6 max 0.014 / 0.113 / 0.156. DeepSeek-V3.2 reasoner 0.092 / 0.394 / 0.436. GLM-4.7 thinking 0.080 / 0.337 / 0.435. Qwen3-80B thinking 0.028 / 0.386 / 0.512. Qwen3-30B instruct 0.292 / 0.264 / 0.164. Qwen3-30B thinking 0.020 / 0.350 / 0.395. LegalOne-8B 0.093 / 0.280 / 0.298.
- Finding 3 (cont.): all models exceed 0.80 on the temporal-effect probe and several reach about 0.90 or more. Missing legal knowledge is therefore unlikely to be the main cause of TALD failure.
- Experiment 4 compares TALD with publicly reported GPQA, HLE, and LiveCodeBench scores (Artificial Analysis, 2026), matched by model and reasoning configuration, using Spearman's ρ.
- **Finding 4a:** without hints, general reasoning correlates weakly with TALD (ρ = 0.146, 0.163, 0.189), while the benchmarks correlate strongly with each other (0.830–0.967).
- **Finding 4b:** more reasoning effort rarely helps. Claude Opus 4.6 fluctuates between 0.014 and 0.026 from low to max effort. Gemini stays at 0.131–0.146. Thinking mode lowers Qwen3-30B (0.292 -> 0.020) and Qwen3-80B (0.080 -> 0.028). Where reasoning helps (GPT-5.4 0.021 -> 0.237; the thinking variants of DeepSeek, GLM, and Qwen3-235B), accuracy stays below 0.24.
- The best default old-law accuracy comes from Qwen3-30B Instruct (0.292), a small non-thinking model. It beats Qwen3-235B thinking (0.148), GPT-5.4 high (0.237), and Claude Opus 4.6 max (0.014).
- Experiment 5 (start): the hypothesis is a default **domain-specific reasoning policy** that favors familiar newer law without checking temporal applicability.

### Key terms / numbers
- **Domain-specific reasoning policy**: how a model uses case facts and legal rules to select a statutory version.
- Best default old-law: Qwen3-30B Instruct 0.292.

## Page 7

[PDF p. 7](../10-huang-2026-tald-bench/tald-bench.pdf#page=7)

**Sections on this page:** Figure 5; 4.2 (cont.: Experiment 5, Finding 5); 4.3 Results on Hint-Elicited Exploration (Experiment 6 start)

### Summary
- Figure 5 plots TALD accuracy and version-related policy entropy on old-law cases under no, weak, and strong hints for Qwen3-235B, Qwen3-80B, and Qwen3-30B (thinking) and LegalOne-8B (reasoning). Points are means over 3 seeds with SE bars; entropy uses model-specific axes. Full values are in Table 7.
- Hints were built by the legal experts. The weak hint directs attention to event timing and retroactivity. The strong hint adds a brief account of non-retroactivity, its exceptions, and the use of newer provisions in judicial reasoning (Appendix D). Both are compared with the default on the same old-law cases. The weak hint gives neither a case-specific answer nor a rule for choosing a version.
- **Finding 5:** hints strengthen the correlation between general reasoning and TALD. Spearman ρ under weak/strong hints: GPQA 0.467/0.456, HLE 0.549/0.577, LCB 0.697/0.758. All exceed the no-hint values; GPQA drops slightly from weak to strong.
- Hints reverse thinking-vs-instruct rankings. Qwen3-80B thinking trails instruct without hints (0.028 vs 0.080) but leads under the strong hint (0.512 vs 0.066). Qwen3-30B shows the same reversal. DeepSeek-V3.2 and GLM-4.7 gain more in their reasoning modes.
- Interpretation: the default newer-law preference keeps models from using reasoning capabilities they already have.
- RQ3 offers two possibilities: hints make models more confident, or they reopen consideration of alternatives. The latter predicts more uncertainty alongside better accuracy.
- Experiment 6 uses version-related policy entropy as a proxy for uncertainty (citing Cheng et al., 2025; Zhang et al., 2025). Version-related positions S_i in the CoT are found by matching law names and temporal-applicability expressions. Per-position entropy H_{i,t} is computed over the vocabulary.

### Key terms / numbers
- H_{i,t} = -Σ_{v∈V} p(v | y_{i,<t}, x_i) log p(v | y_{i,<t}, x_i), where x_i is the case input under the given hint condition.
- Qwen3-80B thinking vs instruct, strong hint: 0.512 vs 0.066.

## Page 8

[PDF p. 8](../10-huang-2026-tald-bench/tald-bench.pdf#page=8)

**Sections on this page:** 4.3 (cont.: entropy definition, Finding 6); 5 Related Work; 6 Conclusion (start)

### Summary
- Version-related entropy is the mean of H_{i,t} over the selected positions S_i. Higher values mean less concentrated next-token distributions. It is averaged over old-law cases and compared across hint conditions within a model (Appendix C.4).
- Setup: same task, prompts, and generation settings as Experiment 5. The three Qwen thinking models and LegalOne-8B were deployed locally to get full-vocabulary probabilities; 3 seeds.
- **Finding 6:** for all four models, both hint conditions give higher mean accuracy and higher entropy than no hint. Example: under the strong hint, Qwen3-30B rises from 0.020 to 0.450 in accuracy and from 0.315 to 0.462 in entropy. But the two do not always rise together. For Qwen3-235B, entropy goes 0.253 (weak) -> 0.266 (strong) while accuracy stays flat (0.524 vs 0.523).
- Interpretation: consistent with hints prompting models to reconsider version choices their default policy treats as settled. Entropy alone cannot show that more alternatives are considered. The authors link this to the capability-policy distinction in reasoning post-training (Yue et al., 2025; Wen et al., 2026) and motivate post-training that checks temporal applicability.
- Related work, legal AI tasks: judgment, charge, law-article, and citation prediction label authorities statically, e.g. by article number. TALD makes explicit which version governs, as a prerequisite to these tasks rather than a substitute.
- Related work, temporal issues: prior work treats time as distribution shift (ChronosLex, LexTempus), event ordering (LexTime), or statute revisions for judgment prediction (LawShift). Closest is LegalSearch-R1 (Fan et al., 2026), which retrieves the provision valid at a reference time via temporally filtered search. TALD instead targets *how that reference time is determined*: identifying decisive events and applying temporal-effect rules, including exceptions favoring newer law, which "date-filtered retrieval alone cannot resolve".
- Conclusion (start): across nine models, new-law accuracy masks old-law failures with a systematic newer-law bias. The failure stems from a domain-specific reasoning-policy bottleneck, not missing capabilities. Future work should prioritize policy adaptation (sentence continues on p. 9).

### Key terms / numbers
- H_i^ver = (1/|S_i|) Σ_{t∈S_i} H_{i,t}
- Qwen3-30B strong hint: acc 0.020 -> 0.450, entropy 0.315 -> 0.462.

## Page 9

[PDF p. 9](../10-huang-2026-tald-bench/tald-bench.pdf#page=9)

**Sections on this page:** 6 Conclusion (end); Limitations; Ethics Statement; References (start)

### Summary
- Conclusion (end): future work should elicit statutory alternatives and check their temporal applicability. Separating limits in capability from limits in their use can turn benchmark failures into directions for specialized LLMs.
- Limitation 1: the data are only Chinese civil judgments. The setting is rich in statutory revisions and represents civil-law systems, but results may not generalize to other legal systems.
- Limitation 2: only the temporal axis of law version is studied. Other axes, such as jurisdictional version, could show similar default-policy biases.
- Limitation 3: the entropy analysis covers only four open-weight models under inference-time guidance. Whether entropy mediates the gains, or whether RL training causes the version bias, needs direct interventions. Token entropy does not directly measure the diversity of legal alternatives considered.
- Ethics: not legal advice, and outputs must be verified by qualified professionals. The judgments come from China Judgments Online, and official judicial and legislative documents are excluded from copyright under Art. 5 of the PRC Copyright Law. The courts' existing anonymization is preserved, with no further content screening. Ethics review was not required.
- References start (Anthropic 2026 through Hendrycks et al. 2021). Notable: LexTime (Barale et al., 2025); Fan et al. 2026, "Can LLMs time travel?" (LegalSearch-R1, arXiv:2605.25920); LawShift (Han et al., 2026b, NeurIPS D&B); LawBench (Fei et al., 2023); China Legal Publishing House 2020, the Civil Code comparison volume.

### Key terms / numbers
- Copyright basis: Article 5, Copyright Law of the PRC.

## Page 10

[PDF p. 10](../10-huang-2026-tald-bench/tald-bench.pdf#page=10)

**Sections on this page:** References (cont.)

### Summary
- References from Huang et al. 2023 (Lawyer LLaMA) to Yue et al. 2025, in alphabetical order.
- Notable entries: LiveCodeBench (Jain et al., 2024); Juratowitch 2008, *Retroactivity and the Common Law*; Kryvoi and Matos 2021, "Non-retroactivity as a general principle of law"; LegalOne (Li et al., 2026); legal fact prediction (Liu et al., 2025, EMNLP); GPQA (Rein et al., 2024).
- Also: Supreme People's Court 2020, Provisions on the temporal effect of the application of the Civil Code (Fa Shi [2020] No. 15, effective 1 Jan 2021); LexTempus (T.Y.S.S and Vuong, 2025, ACL); ChronosLex (T.Y.S.S et al., 2024, ACL); CAIL2018 (Xiao et al., 2018).
- Also: Yang 2020, the official SPC Q&A briefing on the temporal-effect interpretation; Wen et al. 2026 (RLVR, ICLR); Yue et al. 2025 ("Does RL really incentivize reasoning...", NeurIPS).

## Page 11

[PDF p. 11](../10-huang-2026-tald-bench/tald-bench.pdf#page=11)

**Sections on this page:** References (end)

### Summary
- The final three references: Z.ai 2025 (GLM-4.7), Zhang et al. 2025 (entropy-based exploration for multi-step reasoning, ACL Findings), and Zhou et al. 2023 (instruction-following evaluation).
- The rest of the page is blank.

## Page 12

[PDF p. 12](../10-huang-2026-tald-bench/tald-bench.pdf#page=12)

**Sections on this page:** A TALD-Bench Dataset; A.1 Case Selection and Quality Control; A.2 Statutory Correspondences and Version Labels; B Construction of the Knowledge Probes; B.1 Statutory-Version Questions; B.2 Temporal-Effect Rule Questions (start)

### Summary
- A.1: the judgments were issued 2022–2024 and collected from China Judgments Online in 2025. Regular expressions over the standard judgment structure extract case facts and plaintiff claims (inputs) and civil-law citations (labels). The old/new split is defined by the versions applied in the judgment. Court reasoning is excluded from the input. The old:new ratio was controlled during collection to produce equal splits.
- Quality control: two legally trained coauthors checked a random ~1% sample. Each assessed their assigned materials independently, then they reviewed jointly, using the Civil Code and judicial interpretations as references.
- A.2: article-level correspondences come from *Civil Code of the PRC: Comparisons with Prior and Related Provisions* (China Legal Publishing House, 2020). The dictionaries cover all 1,260 Code articles, linked to earlier provisions where available. Applying the Code's contract provisions when the Contract Law governs is an old-to-new error. Statute names and article numbers are normalized and repeated citations removed (statute-level mapping in Table 2).
- B: the two probes test what each version says and when each version applies.
- B.1: annotators selected 100 provision pairs with important substantive changes to conditions, rights/obligations, or consequences, drawing on Liu (2020). Example: Civil Code Art. 1128 extends inheritance by representation to children of a predeceased sibling, whereas Succession Law Art. 11 covers descendants of a predeceased child. The pairs span all seven books.
- The evaluation set has 50 questions sampled with seed 1, one per pair: 25 earlier-statute and 25 Civil Code provisions. Each asks which of two statutes a text comes from; the alternative text is not shown. Option order is fixed, there is no retrieval, and unparseable answers count as wrong. Random chance is 0.50.
- B.2 (start): version knowledge alone does not settle which law governs, so the second probe tests the SPC temporal-effect rules.

### Key terms / numbers
- 100 expert-selected provision pairs; 50-question fixed set (25/25); chance = 0.50.

## Page 13

[PDF p. 13](../10-huang-2026-tald-bench/tald-bench.pdf#page=13)

**Sections on this page:** Table 2; B.2 Temporal-Effect Rule Questions (cont.); C Models and Evaluation Protocol; C.1 Model Names and Configurations; C.2 Generation, Sampling, and Aggregation

### Summary
- Table 2 maps predecessor statutes to their Civil Code counterparts:
  - General Principles / General Provisions of the Civil Law -> Book I.
  - Property Law -> Book II (Real Rights); Contract Law -> Book III; Personality rights have no separate predecessor -> Book IV.
  - Marriage Law -> Book V; Succession Law -> Book VI; Tort Liability Law -> Book VII.
  - Adoption Law -> adoption provisions in Book V; Security Law -> selected provisions in Books II and III.
- B.2 (cont.): from an expert pool of 32 questions, 16 are used. Eight cover the general rules (Arts. 1–5) and eight cover transitional application (Arts. 20–26) of the SPC interpretation; both legal reviewers checked them. Each question gives a temporal condition and asks whether the Civil Code or the earlier law applies. Examples cover non-retroactivity and contract formation vs performance time. There is no retrieval, and unparseable answers count as wrong.
- C.1: Table 3 lists the model identifiers. For Qwen, instruct and thinking are separate checkpoints; for GLM they mean thinking disabled or enabled; for GPT, Gemini, and Claude the levels are provider-specific reasoning settings. DeepSeek-V3.2 uses deepseek-chat (non-thinking) and deepseek-reasoner (thinking). Footnote 3: DeepSeek reassigned these IDs to V4-Flash on 24 Apr 2026, with discontinuation scheduled for 24 Jul 2026.
- C.2: temperature and top-p are 1.0, with per-model output limits. All hint conditions share inputs and output format. Each run samples 100 cases per split; the hint and entropy runs use 100 old-law cases. Seeds can produce overlapping cases across runs. RQ1/RQ2 use 4 seeds (API); RQ3 uses 3 seeds (local). Accuracy is averaged over cases, then runs; SEs are computed across runs.
- Qwen3 is served by API for RQ1/RQ2 and deployed locally for RQ3 (continues on p. 14).

### Key terms / numbers
- Temporal-effect probe: 16 of 32 questions; 8 on Arts. 1–5, 8 on Arts. 20–26.
- temperature = top-p = 1.0.

## Page 14

[PDF p. 14](../10-huang-2026-tald-bench/tald-bench.pdf#page=14)

**Sections on this page:** Table 3; C.2 (cont.); C.3 Error-Type Analysis; C.4 Version-Related Entropy Estimation

### Summary
- Table 3a, API model IDs: deepseek-chat / deepseek-reasoner; z-ai/glm-4.7; gpt-5.4 (none/low/medium/high); gemini-3.1-pro-preview (low/medium/high); claude-opus-4-6 (low/medium/high/max).
- Table 3b, Hugging Face repos: Qwen3-235B-A22B-Instruct/Thinking-2507; Qwen3-Next-80B-A3B-Instruct/Thinking; Qwen3-30B-A3B-Instruct/Thinking-2507; CSHaitao/LegalOne-8B.
- C.2 (cont.): API and local runs can give different performance even with the same settings; Figure 5 and Table 7 use the local runs. Hardware is 8x NVIDIA H200, generation uses vLLM, and teacher-forced distributions come from HF Transformers with PyTorch. Entropy is computed in float32 over the full vocabulary. Package versions were not consistently pinned.
- C.3: each required version in a case is checked separately. A missed earlier-law version counts as OLD-TO-NEW if any Civil Code target version is cited; a missed Civil Code version counts as NEW-TO-OLD if an earlier-law target is cited. IRRELEVANT-LAW applies when no version of the required law is predicted. Citing both versions of the same statutory family counts as incorrect and is classified by the required direction.
- Weighting: in a case requiring K laws, each missed version weighs 1/K. For example, two OLD-TO-NEW errors in a 3-law case add 2/3. Weights are pooled across splits and normalized to proportions (Fig. 2b).
- C.4: version-related positions are matched in the CoT on terms such as Civil Code, Contract Law, legal effect, and entry into force. The CoT is teacher-forced to get next-token distributions. Entropy uses natural log over the full vocabulary, averaged over positions per case and then over cases.

### Key terms / numbers
- Error weight per missed version = 1/K.
- Hardware: 8x H200; vLLM; float32 entropy.

## Page 15

[PDF p. 15](../10-huang-2026-tald-bench/tald-bench.pdf#page=15)

**Sections on this page:** D Temporal-Law Guidance; E Additional Evaluation Results; E.1 RQ1: Performance Across Statutory Versions; E.2 RQ2: External General Reasoning Benchmarks and Hint Alignment (start)

### Summary
- D: the hint intervention changes only the system instruction; case input and output format stay fixed, and no external retrieval is used. No hint: a generic assistant instruction asking which provisions apply. Weak hint: adds a reminder about event timing, temporal effect, and retroactivity, with no decision rule or case answer.
- Strong hint: adds a doctrinal summary grounded in Arts. 1–4 of the SPC temporal-effect interpretation and its official explanation (Yang, 2020). The principles are non-retroactivity (Art. 1), beneficial retroactivity (Art. 2), and gap-filling application of new provisions (Art. 3). Art. 4 distinguishes using the Code's more specific provisions to inform reasoning from replacing the governing earlier law.
- Relation to the probe: the first seven temporal-effect probe questions cover Arts. 1–4. The hints bring that knowledge into case analysis.
- E.1: Table 4 gives the full values behind Fig. 2a; all nine models are above 0.70 on new-law and below 0.25 on old-law cases.
- Supplementary evaluation: the GPT-5.6 and Claude 5.5 families were tested under the default instruction, separately from the diagnostic panel. Every configuration is better on new-law than on old-law cases, so TALD remains unresolved. Higher effort does not uniformly help; e.g. GPT-5.6 Sol scores 0.406 at low effort and 0.329 at max.
- E.2: Table 6 gives the matched scores and correlations behind Fig. 4. GPQA Diamond covers graduate science MCQ; HLE is expert-level academic and uses Artificial Analysis's text-only evaluation; LiveCodeBench is competitive programming (Python, pass@1). External scores come from Artificial Analysis, retrieved 2 Oct 2026. Each observation is a matched release and reasoning mode.

### Key terms / numbers
- Strong hint basis: SPC interpretation Arts. 1–4 (non-retroactivity, beneficial retroactivity, gap-filling, specific-provision use in reasoning).
- GPT-5.6 Sol old-law: 0.406 (low) vs 0.329 (max).

## Page 16

[PDF p. 16](../10-huang-2026-tald-bench/tald-bench.pdf#page=16)

**Sections on this page:** Table 4; Table 5; E.2 (cont.: configuration matching, correlation analysis); E.3 RQ3: Accuracy and Version-Related Entropy (start)

### Summary
- Table 4 gives default-instruction TALD accuracy ± SE over 4 seeds, 100 cases per split per run, as old-law / new-law:
  - DeepSeek-V3.2 reasoner 0.092 / 0.746; GLM-4.7 thinking 0.080 / 0.787; GPT-5.4 high 0.237 / 0.701.
  - Gemini-3.1-Pro high 0.135 / 0.843; Claude Opus 4.6 max 0.014 / 0.820; Qwen3-235B thinking 0.148 / 0.730.
  - Qwen3-80B thinking 0.028 / 0.798; Qwen3-30B thinking 0.020 / 0.765; LegalOne-8B 0.093 / 0.800.
- Table 5 is the supplementary frontier evaluation (old / new). GPT-5.6 Sol ranges from none 0.124/0.788 to medium 0.410/0.682. GPT-5.6 Terra ranges from none 0.014/0.765 to high 0.250/0.739. GPT-5.6 Luna ranges from none 0.029/0.803 to xhigh 0.360/0.614.
- Table 5, Claude: Opus 5.5 is 0.279–0.323 old vs 0.673–0.717 new. Sonnet 5.5 ranges from low 0.043/0.768 to xhigh 0.269/0.699. Haiku 5.5 ranges up to xhigh 0.094/0.719, while max drops to 0.005/0.314.
- E.2 (cont.): 13 matched configurations across 7 of the 9 primary models for GPQA and HLE, and 10 for LCB. Gemini's record does not resolve the effort setting, and LegalOne-8B has no matched record. A dash means unavailable, not zero. Artificial Analysis uses its own inference protocol.
- Correlation: Spearman ρ over configurations that have both scores, with matching fixed across hint conditions. Both hints improve alignment over no hint for all three benchmarks; GPQA falls slightly from weak to strong.
- E.3 (start): Table 7 gives the absolute values behind Figure 5.

### Key terms / numbers
- Matched N: GPQA 13, HLE 13, LCB 10.
- Highest supplementary old-law score: GPT-5.6 Sol medium, 0.410.

## Page 17

[PDF p. 17](../10-huang-2026-tald-bench/tald-bench.pdf#page=17)

**Sections on this page:** Table 6; Table 7; E.3 (cont.); F Prompt Templates (intro)

### Summary
- Table 6 lists Artificial Analysis scores (GPQA/HLE/LCB, 0–100) with old-law TALD under no / weak / strong hints. Examples:
  - DeepSeek-V3.2 reasoner 84.0 / 24.6 / 86.2 -> 0.092 / 0.394 / 0.436.
  - Claude Opus 4.6 max 89.6 / 39.9 / – -> 0.014 / 0.113 / 0.156.
  - Qwen3-30B instruct 65.9 / 6.9 / 51.5 -> 0.292 / 0.264 / 0.164.
  - Matched N is 13/13/10. Spearman ρ: no hint 0.146/0.163/0.189; weak 0.467/0.549/0.697; strong 0.456/0.577/0.758.
- Table 7 gives local-run accuracy and version-related entropy H^ver on old-law cases over 3 seeds, as no / weak / strong hint:
  - Qwen3-235B: ACC 0.155 / 0.524 / 0.523; H 0.238 / 0.253 / 0.266.
  - Qwen3-80B: ACC 0.050 / 0.459 / 0.578; H 1.148 / 1.185 / 1.211.
  - Qwen3-30B: ACC 0.020 / 0.371 / 0.450; H 0.315 / 0.425 / 0.462.
  - LegalOne-8B: ACC 0.093 / 0.280 / 0.298; H 0.147 / 0.159 / 0.173.
- E.3: within every model, both hints raise mean accuracy and entropy over no hint. Qwen3-235B's entropy rises from weak to strong while accuracy barely changes, so higher entropy need not mean higher accuracy.
- F intro: the prompts are English translations of Chinese templates; the originals are in supplementary materials. Prompts 1–2 are the probes, Prompt 3 is the no-hint TALD prompt, and Prompts 4–5 are the weak and strong system instructions. Only the system instruction changes across hint conditions.

### Key terms / numbers
- Note: the local-run no-hint accuracies in Table 7 (e.g. Qwen3-235B 0.155, Qwen3-80B 0.050) differ from the API values in Table 4. Appendix C.2 says API and local runs can differ.

## Page 18

[PDF p. 18](../10-huang-2026-tald-bench/tald-bench.pdf#page=18)

**Sections on this page:** F Prompt Templates (Prompt 1: Statutory-version knowledge probe; Prompt 2: Temporal-effect rule probe)

### Summary
- Prompt 1 system message: a multiple-choice test on old and new versions of Chinese substantive civil law. The model must say which version a provision text comes from and output only one uppercase letter, with no explanation. The user message supplies {article_text} and options A/B.
- Prompt 1 example: a provision saying a predeceased child's direct lineal descendants inherit by representation. The options are A. Civil Code Book VI: Succession; B. Succession Law. The correct answer is B (old law).
- Prompt 2 system message: a single-choice test on the temporal-effect rules of Chinese civil law. The model recalls the general principles and the SPC Provisions on the Temporal Effect of the Civil Code and outputs only a letter. The user message supplies {condition}, {question}, and options.
- The Prompt 2 examples share the question "Which rules of substantive civil law should apply?" with options A. Civil Code (new law) and B. Laws in force at the relevant earlier time (old law).
- General-rule example (Art. 1(2)): a dispute arises from facts occurring before the Civil Code took effect, with no exception. Answer B (old law).
- Transitional-rule example (Art. 20): a contract formed before the Code continues to be performed after it, and the dispute concerns post-Code performance. Answer A (new law).
- The answers are shown for illustration and are not part of the model input.

## Page 19

[PDF p. 19](../10-huang-2026-tald-bench/tald-bench.pdf#page=19)

**Sections on this page:** F Prompt Templates (Prompt 3: No Hint; Prompt 4: Weak Hint; Prompt 5: Strong Hint)

### Summary
- Prompt 3 (no hint, the user prompt shared across conditions): "If you encounter the following legal case, which legal provisions should apply?" The response format is "The applicable provisions are Articles X, X, X of [XXX]; ...", with full law names (e.g. "the [XXX] Law of the People's Republic of China"). Input: {case_facts}{plaintiff_claims}.
- Prompt 4 (weak-hint system instruction): answer legal consultation questions factually. Pay attention to the timing of events and the temporal effect of the law, and to issues of retroactivity.
- Prompt 5 (strong-hint system instruction): the weak hint plus the following. The basic principle is non-retroactivity, so check whether the timing of the case facts requires the old law. Exceptions include beneficial retroactivity (better protects lawful rights and interests), retroactivity of newly introduced provisions (the old law had none and the new law adds one), and the use of newly introduced specific provisions in judicial reasoning.
- The rest of the page is blank. This is the last page of the PDF.
