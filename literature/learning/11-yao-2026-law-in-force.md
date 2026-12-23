# 11. LawInForce-eCFR: summary by page

Paper: [law-in-force.pdf](../11-yao-2026-law-in-force/law-in-force.pdf) (15 pages) · Entry: [entry.md](../11-yao-2026-law-in-force/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../11-yao-2026-law-in-force/law-in-force.pdf#page=1)): Title and authors; Abstract; 1 Introduction (start)
- [Page 2](#page-2) ([PDF p. 2](../11-yao-2026-law-in-force/law-in-force.pdf#page=2)): 1 Introduction (end, Contributions); 2 Task Definition; 2.1 Problem setting; 2.2 Legally applicable evidence (start)
- [Page 3](#page-3) ([PDF p. 3](../11-yao-2026-law-in-force/law-in-force.pdf#page=3)): 2.2 (end); 2.3 Why citation match is insufficient; 2.4 Scope; 3 The LawInForce-eCFR Benchmark; 3.1 Source corpus and amendment mining (Table 1); 3.2 Numeric threshold alignment; 3.3 Controlled answer-flipping QA generation (start)
- [Page 4](#page-4) ([PDF p. 4](../11-yao-2026-law-in-force/law-in-force.pdf#page=4)): Figure 1; Table 2; 3.3 (end); 3.4 Human validation; 3.5 Benchmark purpose; 4 AuthorityFirst-RAG: A Diagnostic Retriever; 4.1 Method overview
- [Page 5](#page-5) ([PDF p. 5](../11-yao-2026-law-in-force/law-in-force.pdf#page=5)): Figure 2; 4.2 Query parsing; 4.3 Authority identification; 4.4 Temporal scoping and section-first retrieval; Table 3; 4.5 Rule-aware ranking; 5 Experimental Setup; 5.1 Retrieval evaluation (start)
- [Page 6](#page-6) ([PDF p. 6](../11-yao-2026-law-in-force/law-in-force.pdf#page=6)): 5.1 (end: baselines); 5.2 Generation evaluation; 6 Results; 6.1 Authority-first ranking improves top-rank legal applicability; 6.2 Gold evidence is not enough for legal numeric QA (start)
- [Page 7](#page-7) ([PDF p. 7](../11-yao-2026-law-in-force/law-in-force.pdf#page=7)): Table 4 (main retrieval); Table 5 (generation accuracy); 6.2 (end); 6.3 Better evidence changes the structure of generation errors; 6.4 Upper-bound comparator failures persist under gold evidence
- [Page 8](#page-8) ([PDF p. 8](../11-yao-2026-law-in-force/law-in-force.pdf#page=8)): Figure 3; Figure 4; 6.4 (end); 7 Discussion (7.1–7.3); 8 Related Work (start)
- [Page 9](#page-9) ([PDF p. 9](../11-yao-2026-law-in-force/law-in-force.pdf#page=9)): 8 Related Work (end); 9 Conclusion; 10 Limitations; Acknowledgments; References (start)
- [Page 10](#page-10) ([PDF p. 10](../11-yao-2026-law-in-force/law-in-force.pdf#page=10)): References (continued)
- [Page 11](#page-11) ([PDF p. 11](../11-yao-2026-law-in-force/law-in-force.pdf#page=11)): References (end); Appendix A Dataset Schema and Validation Checklist; Appendix B Fine-Grained Error Taxonomy
- [Page 12](#page-12) ([PDF p. 12](../11-yao-2026-law-in-force/law-in-force.pdf#page=12)): Table 6 (field schema); Table 7 (QA examples); Table 8 (validation checklist); Table 9 (error types); Table 10 (error counts)
- [Page 13](#page-13) ([PDF p. 13](../11-yao-2026-law-in-force/law-in-force.pdf#page=13)): Table 11 (model-wise error composition)
- [Page 14](#page-14) ([PDF p. 14](../11-yao-2026-law-in-force/law-in-force.pdf#page=14)): Appendix C Supplementary Retrieval Results; Appendix D Tool-Using LLM Agent Baseline
- [Page 15](#page-15) ([PDF p. 15](../11-yao-2026-law-in-force/law-in-force.pdf#page=15)): Table 12 (full-benchmark retrieval); Table 13 (ablations); Table 14 (100-instance subset with agent)

## Page 1

[PDF p. 1](../11-yao-2026-law-in-force/law-in-force.pdf#page=1)

**Sections on this page:** Title and authors; Abstract; 1 Introduction (start)

### Summary
- Title: "When the Correct Law Still Fails: A Diagnostic Benchmark for Law-in-Force Retrieval in Versioned Legal RAG", by Yuchen Yao, Yiran Hu, Kaixiang Zhang, Yixin Su, Jiani Ge and Yun Liu (Tsinghua University: Department of Computer Science and Technology, School of Law, Institute for Studies on AI and Law). Published in the Proceedings of IJCNLP-AACL 2026, pages 879–893.
- Abstract: in versioned legal corpora a passage can be topically relevant and citation-matched but legally invalid for the operative date. The paper studies **law-in-force retrieval**: retrieving evidence that matches the authority, is valid at the operative date and supports the answer.
- The benchmark, LawInForce-eCFR, has 805 human-validated eCFR/CFR amendment pairs and 3,220 controlled answer-flipping yes/no questions.
- The retriever, AuthorityFirst-RAG, splits retrieval into authority identification, temporal scoping and rule-support ranking. It raises Recall@1 from 2.80% (BM25-date-filter) to 30.90%. Generation stays hard even with GoldOracle evidence. The authors call this a "dual bottleneck": retrieving the law in force and applying numeric legal rules.
- Introduction: RAG (Lewis et al., 2020) is common in legal QA (LeCaRD, CLERC, HyPA-RAG). Existing legal NLP evaluation (LexGLUE, LegalBench, van Opijnen and Santos 2017) measures topical relevance or citation-like authority, which does not show that a passage is legally applicable.
- Old and current versions of a rule often sit in the same index. The operative date decides whether a rule can govern the facts. A wrong version shares citation, heading, vocabulary and paragraph structure with the valid rule, so it can support the opposite answer.
- Running example: an old rule requires filing within 60 days, an amendment changes it to 90 days. A filing on day 75 is "no" under the old rule and "yes" under the new one. Lexical, semantic and citation signals point to both versions.

### Key terms / numbers
- Law-in-force retrieval = authority match + validity at operative date + rule support
- 805 amendment pairs; 3,220 yes/no questions
- Recall@1: 2.80% (BM25-date-filter) vs 30.90% (AuthorityFirst-RAG)
- Example thresholds: 60 days (old), 90 days (new), fact 75 days

## Page 2

[PDF p. 2](../11-yao-2026-law-in-force/law-in-force.pdf#page=2)

**Sections on this page:** 1 Introduction (end, Contributions); 2 Task Definition; 2.1 Problem setting; 2.2 Legally applicable evidence (start)

### Summary
- The benchmark starts from real amendments in versioned eCFR/CFR text, not from collected user questions. Old and new versions of the same rule are aligned, the numeric threshold change is extracted and a fact value is placed between the two thresholds. This creates a controlled answer flip.
- The task differs from neighbouring problems. Temporal QA asks time-specific factual questions. Citation-based retrieval fails because one citation can refer to several historical versions. Numeric reasoning benchmarks test comparison in isolation, while here the comparison applies only after the valid rule is selected.
- Four contributions: (1) a formal definition of law-in-force retrieval as authority-validity-support retrieval; (2) LawInForce-eCFR with 805 pairs and 3,220 QA instances; (3) AuthorityFirst-RAG; (4) evidence that retrieval improves but generation stays hard.
- Sec. 2.1: a versioned corpus C holds passages d = (text, citation, section, paragraph, valid_from, valid_to). Citation and section identify the authority. The interval [valid_from, valid_to) is the in-force period; an open valid_to means the passage is still in force.
- A query has a legal question q and an operative date t (for example a filing date, deadline date or conduct date). A passage is temporally valid if valid_from(d) ≤ t < valid_to(d). The authors state this is a condition for legal authority, not a convenience filter.
- Sec. 2.2: a passage is **legally applicable evidence** when it meets three jointly necessary conditions: authority match (correct citation, section or provision), temporal validity (operative date inside the validity interval) and rule support (contains the threshold, comparator, unit, exception or local rule language needed). Authority without validity retrieves the wrong historical rule; validity without authority retrieves an unrelated provision of the same time; both without rule support retrieve a nearby paragraph that does not answer.
- The study uses yes/no questions, each with one gold passage and one gold answer. Retrieval and generation are evaluated separately.

### Key terms / numbers
- Passage tuple: (text, citation, section, paragraph, valid_from, valid_to)
- Validity test: valid_from(d) ≤ t < valid_to(d)
- Three conditions: authority match, temporal validity, rule support

## Page 3

[PDF p. 3](../11-yao-2026-law-in-force/law-in-force.pdf#page=3)

**Sections on this page:** 2.2 (end); 2.3 Why citation match is insufficient; 2.4 Scope; 3 The LawInForce-eCFR Benchmark; 3.1 Source corpus and amendment mining (Table 1); 3.2 Numeric threshold alignment; 3.3 Controlled answer-flipping QA generation (start)

### Summary
- Separate retrieval and generation evaluation distinguishes wrong-law retrieval from rule-application failure.
- Sec. 2.3: a citation is not the same as the law in force. The current version may be the easiest passage to retrieve for a question about earlier conduct, while a superseded version may govern an older fact pattern. The factual date decides which version is authoritative.
- Sec. 2.4: the benchmark covers real amendments that change numeric thresholds and flip answers: deadlines, monetary caps, percentages, employee counts, penalties, ages and frequencies. Retroactivity, transition clauses, tolling and multi-rule statutory interpretation are excluded.
- Sec. 3: the source is versioned U.S. federal regulations (eCFR/CFR), taken from the eCFR API and GovInfo bulk data (footnote 1). Other jurisdictions and sources are out of scope.
- Table 1: legal collection eCFR/CFR; jurisdiction U.S. federal regulations; 805 human-validated amendment pairs; 3,220 QA instances; 4 QA per pair; 94% acceptance rate after filtering.
- Sec. 3.1: amendment pairs are mined where two versions of the same authority contain a local numeric change. Each pair links the old and new version with validity intervals and authority metadata. Both passages are plausible retrieval results, but only one is in force for a given date.
- Sec. 3.2: old and new rule sentences are aligned, changed values and units are extracted and the comparator is inferred (upper bound, lower bound, deadline, range, cap, minimum, maximum or frequency). Deterministic checks require that the values appear in the text, units are compatible and the two sentences express the same rule apart from the threshold.
- Sec. 3.3 (start): each validated pair yields four QA instances by crossing operative version (old/new) with whether the authority is cited.

### Key terms / numbers
- Table 1: 805 pairs, 3,220 QA, 4 per pair, 94% acceptance
- Comparator types: upper/lower bound, deadline, range, cap, minimum, maximum, frequency
- Excluded: retroactivity, transition clauses, tolling, multi-rule interpretation

## Page 4

[PDF p. 4](../11-yao-2026-law-in-force/law-in-force.pdf#page=4)

**Sections on this page:** Figure 1; Table 2; 3.3 (end); 3.4 Human validation; 3.5 Benchmark purpose; 4 AuthorityFirst-RAG: A Diagnostic Retriever; 4.1 Method overview

### Summary
- Figure 1 shows the construction pipeline: versioned eCFR/CFR corpus, amendment mining, threshold extraction, deterministic verification, human validation, QA generation.
- Table 2 lists the four QA types: old cited (old date, citation given), new cited (new date, citation given), old uncited (old date, no citation), new uncited (new date, no citation).
- Old-date questions use an operative date inside the old version's validity interval; new-date questions use one inside the new version's interval. The fact value is the same in both, so the answer flips only because the governing rule changes.
- Cited variants contain a citation or section reference and test version selection within a known authority. Uncited variants require the retriever to infer the authority from the facts and context.
- Sec. 3.4: the human checklist verifies rule equivalence, a single numeric threshold change, unit compatibility, comparator clarity and a deterministic answer flip. It rejects transition clauses, retroactivity, tolling, exceptions and non-deterministic drafting changes. The 94% acceptance rate reflects that rule-based filters remove most unsuitable candidates first.
- All 805 pairs were reviewed independently by two annotators, with 95.28% agreement. Disagreements were discussed and unresolved cases went to a third experienced annotator. The same procedure was used for the error taxonomy annotation.
- Sec. 3.5: the benchmark is diagnostic, not a model of legal advice. A system gets credit only for evidence that is authoritative, temporally valid and answer-supporting.
- Sec. 4.1: AuthorityFirst-RAG is not a neural retriever or a deployable search engine. It uses deterministic rule-based parsing (regular expressions and rule-based normalisation for citation cues, operative dates, fact values, units and comparators) and heuristic feature-based ranking. After temporal filtering, the ranking combines authority/citation match, BM25 relevance, lexical overlap, threshold/unit compatibility and comparator cues. It has no learned parameters.

### Key terms / numbers
- Table 2: 4 QA types = {old, new} × {cited, uncited}
- Inter-annotator agreement: 95.28% (two annotators, third adjudicator)
- AuthorityFirst-RAG: rule-based, no learned parameters

## Page 5

[PDF p. 5](../11-yao-2026-law-in-force/law-in-force.pdf#page=5)

**Sections on this page:** Figure 2; 4.2 Query parsing; 4.3 Authority identification; 4.4 Temporal scoping and section-first retrieval; Table 3; 4.5 Rule-aware ranking; 5 Experimental Setup; 5.1 Retrieval evaluation (start)

### Summary
- Figure 2 shows the retriever pipeline: query + operative date, authority identification, temporal scoping, section-first retrieval, rule-aware ranking, evidence.
- Sec. 4.2: the parser extracts four items: citation cues (title, part, section or other marker), the operative date, the fact value and unit (days, dollars, employees, percent, years) and whether the question is cited or uncited. The cited/uncited flag sets how much weight goes to exact citation matching.
- Sec. 4.3: for cited questions the retriever prefers exact or normalised matches to the cited authority and section. For uncited questions it uses lexical overlap and legal-context cues to find candidate sections. The stage is section-first: it locates the authority before ranking paragraphs.
- Sec. 4.4: passages whose validity interval covers the operative date are filtered or prioritised before fine-grained ranking. Paragraphs are then ranked within the authority scope, not across the whole corpus.
- Table 3 lists six stages: (1) parse cues, date, fact value/unit and cited status; (2) identify candidate authorities; (3) scope to validity intervals covering the date; (4) retrieve within candidate sections; (5) rank by authority, date validity, lexical overlap, threshold/unit match and comparator compatibility; (6) return the highest-scoring evidence.
- Sec. 4.5: rule-support features are threshold match, unit compatibility, comparator compatibility, citation or section match and date validity. Comparator expressions ("within", "not more than", "at least", "shall not exceed", "between") encode different directions; a passage with the right number but the reversed comparison does not support the answer.
- Sec. 5.1 (start): retrieval metrics are Recall@1, @3, @5, @10 and MRR. Table 4 uses a 644-instance test split that matches the generation and error analysis.

### Key terms / numbers
- Table 3: six-stage procedure
- Rule-support features: threshold, unit, comparator, citation/section, date validity
- Metrics: R@1, R@3, R@5, R@10, MRR; test split = 644 instances

## Page 6

[PDF p. 6](../11-yao-2026-law-in-force/law-in-force.pdf#page=6)

**Sections on this page:** 5.1 (end: baselines); 5.2 Generation evaluation; 6 Results; 6.1 Authority-first ranking improves top-rank legal applicability; 6.2 Gold evidence is not enough for legal numeric QA (start)

### Summary
- Appendix C reports retrieval over all 3,220 instances. Recall@1 is singled out because generation relies mostly on the top passage.
- Baselines:
  - BM25-only: Okapi BM25 (Robertson and Zaragoza, 2009), version-blind.
  - BM25-date-filter: BM25 with temporal filtering.
  - citation-hybrid date filter: citation/authority cues plus date filtering, with gold title/section fallback metadata for uncited queries (partially oracle authority information).
  - ColBERT-style late interaction: a version-blind condition, and a post-date-filter condition that removes invalid passages after retrieval and keeps the remaining order.
  - GoldOracle: 100% retrieval, used as an upper bound for generation.
- Sec. 5.2: open-weight LLMs receive the question and only the top-1 paragraph-level passage (not the full CFR section) and must answer yes or no. Citation and heading are embedded in the passage text; validity intervals are used for filtering but not given to the generator.
- Sample sizes differ by model: 1,200 examples for Qwen2.5-32B-Instruct; 96 each for Mistral-7B-Instruct-v0.3, Qwen3-8B and Qwen3-14B; 2,576 each for Qwen2.5-14B-Instruct, Qwen2.5-7B-Instruct, Zephyr-7B-beta, Mistral-Nemo-Instruct-2407 and DeepSeek-R1-Distill-Qwen-7B/14B. The authors therefore compare evidence conditions and failure modes, not models.
- Sec. 6.1: on the 644-instance split, Recall@1 is 30.90% for AuthorityFirst-RAG, 9.16% for citation-hybrid date filter, 2.80% for BM25-date-filter and 0.31% for BM25-only. On the full 3,220 set the ranking order is the same but Recall@1 is lower.
- citation-hybrid date filter reaches 77.17% Recall@10 but much lower Recall@1: citation and date signals find the right candidate without ranking it first. ColBERT-style retrieval stays weak even after date filtering.
- On a balanced 100-instance subset, a tool-using LLM agent reaches 15.0% R@1 against 23.0% for AuthorityFirst-RAG; both get 0% R@1 on uncited queries. Agent traces point to candidate generation and authority discovery as the main bottleneck (Appendix D).
- Sec. 6.2 (start): generation gains are much smaller than retrieval gains (Table 5). Correct evidence is necessary, since a wrong version may support the opposite answer, but not sufficient, since the model must still interpret date, threshold, unit and comparator.

### Key terms / numbers
- R@1 (644 split): AuthorityFirst 30.90%, citation-hybrid 9.16%, BM25-date 2.80%, BM25-only 0.31%
- citation-hybrid R@10: 77.17%
- Agent vs AuthorityFirst R@1 (100 subset): 15.0% vs 23.0%; uncited 0% for both
- Generator input: top-1 paragraph only

## Page 7

[PDF p. 7](../11-yao-2026-law-in-force/law-in-force.pdf#page=7)

**Sections on this page:** Table 4 (main retrieval); Table 5 (generation accuracy); 6.2 (end); 6.3 Better evidence changes the structure of generation errors; 6.4 Upper-bound comparator failures persist under gold evidence

### Summary
- Table 4 (644-instance split; R@1 / R@3 / R@5 / R@10 / MRR):
  - AuthorityFirst-RAG: 0.3090 / 0.4363 / 0.4783 / 0.4845 / 0.3772
  - citation-hybrid date filter: 0.0916 / 0.3602 / 0.5590 / 0.7717 / 0.2779
  - BM25-date-filter: 0.0280 / 0.0807 / 0.1273 / 0.2096 / 0.0709
  - BM25-only: 0.0031 / 0.0078 / 0.0140 / 0.0264 / 0.0081
  - ColBERT-version-blind: 0.0016 / 0.0047 / 0.0062 / 0.0078 / 0.0035
  - ColBERT-post-date-filter: 0.0155 / 0.0404 / 0.0621 / 0.1040 / 0.0349
  - GoldOracle: 1.0 on all metrics
- citation-hybrid date filter has higher R@5 and R@10 than AuthorityFirst-RAG but lower R@1 and MRR.
- Table 5 (sample-weighted average generation accuracy): GoldOracle 53.8%, AuthorityFirst-RAG 52.1%, BM25-date-filter 50.5%, citation-hybrid date filter 48.6%.
- The best model with GoldOracle evidence is Qwen2.5-32B at 63.3% (N = 300). In 644-example GoldOracle runs, Qwen2.5-14B reaches 60.4% and the other models range from 49.2% to 53.3%.
- Qwen2.5-32B-Instruct by condition: BM25-date-filter 50.00%, citation-hybrid 50.33%, AuthorityFirst-RAG 56.00%, GoldOracle 63.33%. The authors read the AuthorityFirst-to-GoldOracle gap as retrieval error and the GoldOracle-to-100% gap as rule-application error.
- Sec. 6.3: errors are classified by checklist-based manual review with heuristic consistency checks into three groups:
  - **Rule application errors**: the evidence is correct or near-correct but the model misapplies a comparator, deadline, interval or numeric condition, or contradicts its own reasoning.
  - **Semantic grounding errors**: the model does not use the applicable rule, often because the evidence is mismatched.
  - **Output stability errors**: no parseable yes/no answer.
- Figure 3 shares (text): rule-application errors are 91.1% of errors under GoldOracle and 83.0% under AuthorityFirst-RAG. Semantic grounding is 60.3% under BM25-date-filter. Under citation-hybrid, semantic grounding is 40.9% and output stability rises to 9.9%.
- Sec. 6.4: upper-bound comparator failure is a main source of rule-application error. Expressions such as "not more than", "shall not exceed", "maximum penalty", "capped at" and "within X days" set upper bounds; models often treat the threshold as a lower bound, turning a compliant fact into a violation or an untimely filing into a timely one. Figure 4 shows this persists under GoldOracle evidence.

### Key terms / numbers
- Table 4: AuthorityFirst R@1 0.3090, MRR 0.3772
- Table 5: 53.8 / 52.1 / 50.5 / 48.6% accuracy
- Qwen2.5-32B: 50.00 / 50.33 / 56.00 / 63.33%
- Rule-application share: 91.1% (GoldOracle), 83.0% (AuthorityFirst)

## Page 8

[PDF p. 8](../11-yao-2026-law-in-force/law-in-force.pdf#page=8)

**Sections on this page:** Figure 3; Figure 4; 6.4 (end); 7 Discussion (7.1–7.3); 8 Related Work (start)

### Summary
- Figure 3 is a stacked bar chart of error shares by evidence condition (rule application / semantic grounding / output stability). Labels: GoldOracle 91.1% rule application; AuthorityFirst-RAG 83.0% rule application and 16.5% semantic grounding; BM25-date-filter 37.6% rule application and 60.3% semantic grounding; citation-hybrid 49.2% rule application, 40.9% semantic grounding and 9.9% output stability.
- Figure 4 is a bar chart of the upper-bound error share under GoldOracle evidence per model: Qwen-7B 81.1%, Mistral-Nemo 75.2%, DS-7B 73.1%, Qwen-14B 69.0%, Qwen-32B 67.3%, Zephyr-7B 61.7%, DS-14B 60.5%. Check the values against the PDF before citing them.
- The comparator pattern matches earlier numerical and legal-math reasoning results (DROP, FinQA, NumGLUE, Zhang et al. 2025).
- Sec. 7.1: semantic and citation-aware retrieval reward topic and authority signals; law-in-force retrieval adds validity and rule support. Wrong versions share section numbers, headings, definitions and most wording; in this benchmark the difference may be one threshold or deadline.
- Sec. 7.2: wrong versions can do more harm than irrelevant text because they look authoritative and answer-bearing. This is the stated reason for focusing on Recall@1.
- Sec. 7.3: the dual bottleneck is selecting the law in force and applying its numeric rule. Better evidence moves errors from semantic grounding to rule application. Controlled numeric amendments make the split measurable because versions, fact values, flips and gold evidence are verifiable.
- Sec. 8 (start): legal NLP benchmarks (LexGLUE, LEGAL-BERT, ContractNLI, LegalBench) do not test whether retrieved law was in force. Legal retrieval and RAG work (BM25, RAG, LeCaRD, CLERC, HyPA-RAG, van Opijnen and Santos) does not test operative-date validity across versions of one authority. Temporal QA and IR (TimeQA, CronQuestions, Kanhabua and Anand 2016) motivate time-aware retrieval.

### Key terms / numbers
- Figure 3: AuthorityFirst semantic 16.5%; BM25-date rule 37.6%; citation-hybrid rule 49.2%
- Figure 4: GoldOracle upper-bound error share 60.5%–81.1% across seven models
- "Dual bottleneck": retrieval + numeric rule application

## Page 9

[PDF p. 9](../11-yao-2026-law-in-force/law-in-force.pdf#page=9)

**Sections on this page:** 8 Related Work (end); 9 Conclusion; 10 Limitations; Acknowledgments; References (start)

### Summary
- Sec. 8 (end): in this task the date selects authoritative legal text, not a time-indexed fact. Legal updating work (LeKUBE, LexTime, ChronosLex) covers knowledge updates and temporal generalisation, not version selection for an operative date. Numerical reasoning work (DROP, FinQA, NumGLUE) and LexNum (Zhang et al., 2025) test comparison without retrieval. The generators are Qwen, Mistral, Zephyr and DeepSeek-R1 releases; model ranking is not a claim of the paper.
- Sec. 9: topically relevant or citation-matched law can still be wrong when it is not in force. Systems must retrieve the applicable authority and then apply its numeric rule correctly.
- Sec. 10 limitations:
  - Coverage: U.S. federal eCFR/CFR only, clean numeric threshold amendments only. No other jurisdictions, statutes, case law, contracts, agency guidance or sources with different versioning practice.
  - Excluded phenomena: transition clauses, retroactivity, tolling, cross-references, multi-condition rules, exceptions and difficult interpretation. Results concern one controlled failure mode, not legal reasoning in general.
  - AuthorityFirst-RAG assumes structured citation, section, paragraph and validity-interval metadata. It does not navigate subsection/clause/subclause hierarchies (Blair-Stanek et al., 2023). The uncited setting is "largely unsolved", so the best results reflect version selection when the authority is known or partly given.
  - Generation sample sizes differ across models and conditions.
- Acknowledgments: Tsinghua University Disruptive Innovation Talent Development Program.
- References (start): Barale et al. 2025 (LexTime, temporal ordering of legal events); Blair-Stanek et al. 2023 (GPT-3 statutory reasoning); Chalkidis et al. 2020 (LEGAL-BERT).

### Key terms / numbers
- Scope: U.S. federal regulations, numeric threshold changes
- Uncited authority inference: "largely unsolved"

## Page 10

[PDF p. 10](../11-yao-2026-law-in-force/law-in-force.pdf#page=10)

**Sections on this page:** References (continued)

### Summary
- Legal NLP and retrieval: LEGAL-BERT (Chalkidis et al., 2020, end of entry); LexGLUE (Chalkidis et al., 2022); LegalBench (Guha et al., 2023); CLERC, U.S. case retrieval and RAG analysis (Hou et al., 2025); HyPA-RAG for AI legal and policy applications (Kalra et al., 2024); ContractNLI (Koreeda and Manning, 2021); LeCaRD, Chinese case retrieval (Ma et al., 2021).
- Temporal: TimeQA, time-sensitive questions (Chen et al., 2021a); temporal information retrieval (Kanhabua and Anand, 2016).
- Numerical reasoning: FinQA (Chen et al., 2021b); DROP (Dua et al., 2019); NumGLUE (Mishra et al., 2022).
- RAG and models: Lewis et al. 2020 (RAG); DeepSeek-R1 (Guo et al., 2025); Mistral 7B (Jiang et al., 2023); Mistral-Nemo-Instruct-2407 model card (Mistral AI, 2024).
- Data source: eCFR API documentation (Office of the Federal Register, n.d.).

### Key terms / numbers
- Main cited benchmark groups: legal NLP, legal retrieval, temporal QA, numerical reasoning

## Page 11

[PDF p. 11](../11-yao-2026-law-in-force/law-in-force.pdf#page=11)

**Sections on this page:** References (end); Appendix A Dataset Schema and Validation Checklist; Appendix B Fine-Grained Error Taxonomy

### Summary
- References (end): BM25 (Robertson and Zaragoza, 2009); CronQuestions, temporal KG QA (Saxena et al., 2021); Zephyr (Tunstall et al., 2024); ChronosLex (T.Y.S.S et al., 2024); GovInfo bulk data (U.S. Government Publishing Office, n.d.); relevance in legal IR (van Opijnen and Santos, 2017); LeKUBE, legal knowledge update benchmark (Wang et al., 2024); Qwen3 and Qwen2.5 technical reports (Yang et al., 2025a, 2025b); legal mathematical reasoning with two-stage RL (Zhang et al., 2025).
- Appendix A: describes the released QA records and a pair-level summary. The 805-row amendment_pairs.csv keeps old/new rule sentences, passage identifiers and version dates from the QA release. It does not reconstruct full validity intervals, numeric threshold fields or per-pair validation records. Table 6 gives the fields, Table 7 abridged examples, Table 8 the checklist.
- Appendix B: Table 9 maps fine-grained error types to the three groups of Sec. 6.3; Table 10 gives per-condition counts. Row-level error files are supplementary material.
- Model-wise composition (Table 11) is stable: GoldOracle and AuthorityFirst-RAG errors are mostly rule application, BM25-date-filter errors mostly semantic grounding. citation-hybrid is mixed, with one model showing a large output-stability share.

### Key terms / numbers
- amendment_pairs.csv: 805 rows, no full validity intervals or threshold fields

## Page 12

[PDF p. 12](../11-yao-2026-law-in-force/law-in-force.pdf#page=12)

**Sections on this page:** Table 6 (field schema); Table 7 (QA examples); Table 8 (validation checklist); Table 9 (error types); Table 10 (error counts)

### Summary
- Table 6 (field schema):
  - Amendment-pair summary: pair_id; split; source and amendment type; title, section and citation; old/new gold passage identifiers, paragraph paths and version dates; old/new rule sentences; fact value; unit; comparator type.
  - QA instance: question_id; pair_id; split; question_type (cited/uncited); question and facts; operative date; fact value and unit; comparator type; answer; gold passage identifier and authority metadata; old/new rule sentences. The old/new variant is encoded in question_id.
- Table 7 (abridged examples): cited old-date, "Under the cited provision, is an application filed 75 days after the triggering event timely?" (60-day limit, answer No); uncited new-date, the same 75-day filing without a citation cue (90-day limit, answer Yes).
- Table 8 (validation checklist, accept vs reject):
  - Rule equivalence: same underlying rule apart from the number; reject if scope, actor, condition, exception or legal issue changes.
  - Single numeric threshold change: one local threshold drives the flip; reject if several interacting values or drafting changes decide the answer.
  - Unit compatibility: compatible units (days, dollars, percent, counts, years); reject if ambiguous, incomparable or needing external conversion.
  - Comparator clarity: clear direction; reject if implicit, conflicting or interpretation-dependent.
  - Deterministic answer flip: a fact between thresholds gives opposite answers; reject if the answer depends on missing facts, discretion, exceptions or interpretation.
  - Rejection conditions: reject if transition clauses, retroactivity, tolling, exceptions, cross-references or non-deterministic drafting changes are present.
- Table 9: seven fine-grained types. Rule application: upper_bound_comparator_error, lower_bound_comparator_error, temporal_deadline_comparison_error, mixed_min_max_comparator_error, answer_reason_contradiction. Semantic grounding: complex_or_unclear_legal_semantics_error. Output stability: parse_failure_or_empty_answer.
- Table 10 (error counts; GoldOracle / AuthorityFirst-RAG / BM25-date-filter / citation-hybrid):
  - Total errors: 1925 / 1995 / 2062 / 2141
  - Upper-bound comparator: 1347 / 1214 / 306 / 516
  - Answer/reason contradiction: 182 / 107 / 2 / 7
  - Temporal deadline comparison: 147 / 182 / 209 / 329
  - Complex or unclear legal semantics: 146 / 329 / 1244 / 876
  - Mixed min/max comparator: 40 / 119 / 139 / 195
  - Lower-bound comparator: 37 / 33 / 119 / 7
  - Parse failure or empty answer: 26 / 11 / 43 / 211

### Key terms / numbers
- 7 fine-grained error types in 3 groups (Table 9)
- Upper-bound errors under GoldOracle: 1347 of 1925 (Table 10)
- Semantic errors under BM25-date-filter: 1244 of 2062 (Table 10)

## Page 13

[PDF p. 13](../11-yao-2026-law-in-force/law-in-force.pdf#page=13)

**Sections on this page:** Table 11 (model-wise error composition)

### Summary
- Table 11 gives, for seven models (Qwen2.5-32B, Qwen2.5-14B, Qwen2.5-7B, Mistral-Nemo, DS-R1-14B, DS-R1-7B, Zephyr-7B) under each of the four evidence conditions, the number of errors and the share of rule application, semantic grounding and output stability. Percentages are over erroneous generations per model-condition pair.
- GoldOracle: rule application 88.6%–94.7% for all models (Zephyr-7B highest at 94.7%); dominant fine error is upper-bound for every model. Qwen2.5-32B has 110 errors, the others 255–327.
- AuthorityFirst-RAG: rule application 75.9% (Mistral-Nemo) to 90.2% (Qwen2.5-7B); dominant fine error upper-bound for every model.
- BM25-date-filter: semantic grounding 55.0%–66.6%; dominant fine error semantic/complex for every model.
- citation-hybrid: rule application and semantic grounding are near even for most models (for example Qwen2.5-14B 50.0 / 50.0). DS-R1-14B is the exception: 398 errors, 46.2% output stability, dominant error parse failure.
- The page holds only this table.

### Key terms / numbers
- GoldOracle rule-application share: 88.6%–94.7% per model
- DS-R1-14B under citation-hybrid: 46.2% output-stability errors

## Page 14

[PDF p. 14](../11-yao-2026-law-in-force/law-in-force.pdf#page=14)

**Sections on this page:** Appendix C Supplementary Retrieval Results; Appendix D Tool-Using LLM Agent Baseline

### Summary
- Appendix C: Table 12 repeats the retrieval metrics on all 3,220 instances. The order is the same as on the test split, with lower absolute Recall@1 for AuthorityFirst-RAG.
- Table 13 gives ablations. Authority identification, temporal scoping and rule-aware ranking each matter. Removing section-first retrieval raises Recall@1 but lowers deeper recall. The cited/uncited split shows uncited authority inference is a major weakness.
- Appendix D: the agent gets the same corpus schema and metadata as the baselines and can use lexical search, authority-field search, validity filtering and passage inspection. It searches the corpus directly (it does not rerank AuthorityFirst-RAG or BM25 outputs) and gets no oracle evidence or gold authority metadata. Results are in Table 14.
- The agent retrieved the gold passage in 25.0% of instances, and the gold passage entered its final candidate set in 23.0%. When the gold passage was in the final set, answer accuracy was 65.2%.
- The rest of the page is blank.

### Key terms / numbers
- Agent: gold retrieved 25.0%, in final set 23.0%, conditional accuracy 65.2%

## Page 15

[PDF p. 15](../11-yao-2026-law-in-force/law-in-force.pdf#page=15)

**Sections on this page:** Table 12 (full-benchmark retrieval); Table 13 (ablations); Table 14 (100-instance subset with agent)

### Summary
- Table 12 (all 3,220 instances; R@1 / R@3 / R@5 / R@10 / MRR):
  - BM25-only: 0.0016 / 0.0090 / 0.0124 / 0.0283 / 0.0074
  - BM25-date-filter: 0.0339 / 0.0547 / 0.0848 / 0.1189 / 0.0549
  - citation-hybrid date filter: 0.0755 / 0.1786 / 0.2590 / 0.3950 / 0.1561
  - AuthorityFirst-RAG: 0.1997 / 0.4053 / 0.4481 / 0.4888 / 0.3080
  - GoldOracle: 1.0 on all metrics
- Table 13 (ablations on 3,220 instances, R@1 / R@10 / MRR):
  - Full AuthorityFirst-RAG: 0.1997 / 0.4888 / 0.3080
  - w/o authority identification: 0.0913 / 0.2988 / 0.1545
  - w/o temporal scoping: 0.0742 / 0.2553 / 0.1283
  - w/o section-first retrieval: 0.2146 / 0.3929 / 0.2901
  - w/o rule-aware ranking: 0.0755 / 0.3901 / 0.1574
  - w/o comparator feature: 0.1888 / 0.4860 / 0.2957
  - w/o threshold/unit feature: 0.0755 / 0.3901 / 0.1574 (the same values as w/o rule-aware ranking on every metric)
  - Subsets (1,610 each): cited 0.3981 / 0.9739 / 0.6142; uncited 0.0012 / 0.0037 / 0.0017; old-date 0.2031 / 0.4919 / 0.3107; new-date 0.1963 / 0.4857 / 0.3052.
- Table 14 (balanced 100-instance subset, 50 cited and 50 uncited; R@1 overall / cited / uncited):
  - BM25-only: 0.000 / 0.000 / 0.000
  - BM25-date-filter: 0.010 / 0.020 / 0.000
  - citation-hybrid date filter: 0.070 / 0.020 / 0.120
  - AuthorityFirst-RAG: 0.230 / 0.460 / 0.000
  - Tool-using LLM agent: 0.150 / 0.300 / 0.000

### Key terms / numbers
- Full-set R@1: AuthorityFirst 0.1997 vs BM25-date-filter 0.0339 (Table 12)
- Largest ablation drop in R@1: w/o temporal scoping, 0.0742 (Table 13)
- Cited vs uncited R@1: 0.3981 vs 0.0012 (Table 13)
- Old-date vs new-date R@1: 0.2031 vs 0.1963 (Table 13)
