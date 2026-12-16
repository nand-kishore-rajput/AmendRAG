# 04. DeepKnown: Version- and Scope-Aware QA over Normative Documents: summary by page

Paper: [deepknown.pdf](../04-wang-2026-deepknown/deepknown.pdf) (9 pages) · Entry: [entry.md](../04-wang-2026-deepknown/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../04-wang-2026-deepknown/deepknown.pdf#page=1)): Title, authors and affiliations; Abstract; Deployed system / benchmark links; Introduction (start)
- [Page 2](#page-2) ([PDF p. 2](../04-wang-2026-deepknown/deepknown.pdf#page=2)): Introduction (continued; contributions); The Deployed Application (Deployment record; Operational evidence and benchmark evidence; A single interaction)
- [Page 3](#page-3) ([PDF p. 3](../04-wang-2026-deepknown/deepknown.pdf#page=3)): The Deployed Application (continued: Alternatives in the design space; Why the error budget is small); Normative Knowledge as an Application Requirement
- [Page 4](#page-4) ([PDF p. 4](../04-wang-2026-deepknown/deepknown.pdf#page=4)): Figure 1; AI Approach and Design Rationale (Governance occurs at ingestion; Decision 1; Decision 2 start)
- [Page 5](#page-5) ([PDF p. 5](../04-wang-2026-deepknown/deepknown.pdf#page=5)): AI Approach and Design Rationale (Decision 2 continued; Decision 3; What the design costs); Evaluation Methodology (Systems, Corpus, and Controls; Question Set)
- [Page 6](#page-6) ([PDF p. 6](../04-wang-2026-deepknown/deepknown.pdf#page=6)): Evaluation Methodology (Scoring and Rule-Assigned Records; Why End-to-End Scores); Table 1; Reproducibility; Results (The measured difference; Anatomy of the gap, start)
- [Page 7](#page-7) ([PDF p. 7](../04-wang-2026-deepknown/deepknown.pdf#page=7)): Tables 2 and 3; Results (Anatomy of the gap, continued; Where the difference appears; Scope); Lessons Learned (start)
- [Page 8](#page-8) ([PDF p. 8](../04-wang-2026-deepknown/deepknown.pdf#page=8)): Lessons Learned (continued); Related Work (QA over legal and normative text; Evidence support and end-to-end evaluation; Hosted retrieval services; Positioning); References (start)
- [Page 9](#page-9) ([PDF p. 9](../04-wang-2026-deepknown/deepknown.pdf#page=9)): References (continued, end)

## Page 1

[PDF p. 1](../04-wang-2026-deepknown/deepknown.pdf#page=1)

**Sections on this page:** Title, authors and affiliations; Abstract; Deployed system / benchmark links; Introduction (start)

### Summary
- Title: "Version- and Scope-Aware Question Answering over Normative Documents: A Deployed System and an End-to-End Evaluation at Production Scale". Authors: Liuyin Wang, Shuaipeng Jin, Jiwei Shi, Jensen Hsu (Beijing Caizhi Technology Co., Ltd.; Hsu also dknownAI). arXiv:2609.18769v1 [cs.AI], 16 Sep 2026. The footer carries an AAAI copyright line ("Copyright © 2027, AAAI").
- Abstract: correct answers over normative documents depend on information outside any single passage: whether the document is the version currently in force; whether it applies to the jurisdiction, subject (e.g. an institution or applicant) and date at issue; and whether each normative claim traces to its source text.
- Hosted retrieval services have made "upload the documents and ask" a common default. The paper evaluates this default on about 73,000 candidate normative documents supplied to a production deployment, using a stratified sample of 200 questions from the authors' published benchmark. Each question has a gold source document, and the sampling rule reads no system outputs or scores.
- The governed system resolves version and scope through explicit rules before generation and scores 97.7 overall, against 88.1 for the hosted service. The gap is 9.6 points, computed from unrounded means. The question set, the answer text evaluated, the scores and the reproduction scripts are public.
- Deployment: commercial product since January 2026 with 1,126 registered users. Named customers are Zhipu AI and Lecheng Health. Volume was about 100,000 calls per workday by mid-April 2026.
- Introduction: motivating example of a Chinese public-service window (talent subsidy eligibility, filing deadline, competent authority). The answer sits in one article of one document among tens of thousands of national, provincial and municipal documents. The system must confirm the document is the currently effective version, not an older one it replaced or a newer one that replaced it, and that its scope covers this applicant, region and date. An error becomes an incorrect normative statement made with the window's authority and can propagate.
- Effective status, issuing authority, applicable region and period, and amendment/repeal relations are metadata or cross-document relations. Passage-level semantic similarity gives no mechanism for identifying them (Lewis et al. 2020; Karpukhin et al. 2020). Among the 191 distinct source documents behind the question set, many share generic title frames such as "Notice on ...", often differing only in date or issuer.
- Hosted services (e.g. Gemini File Search) remove the need to implement chunking, embedding, indexing or reranking, but are often shown on showcase corpora rather than an operator's production-scale set. The authors ran both systems on the same ~73,000-document candidate set, which includes near-duplicates, superseded versions and higher-level documents, under the same scoring protocol (Zheng et al. 2023). The governed system is named DeepKnown.

### Key terms / numbers
- ~73,000 candidate normative documents; 200 questions; 191 distinct source documents
- DeepKnown 97.7 vs hosted service 88.1; gap 9.6
- 1,126 registered users; ~100,000 calls/workday by mid-April 2026
- Deployed system: https://yun.dknowc.cn/wlcb/dknowc-chat/ ; benchmark: https://github.com/ASI2030/normative-qa-benchmark/tree/main/subset-200

## Page 2

[PDF p. 2](../04-wang-2026-deepknown/deepknown.pdf#page=2)

**Sections on this page:** Introduction (continued; contributions); The Deployed Application (Deployment record; Operational evidence and benchmark evidence; A single interaction)

### Summary
- The comparison is between two deliverable systems, as an operator choosing between them would face it. The systems differ not only in explicit version/scope resolution but also in retriever, generator and index. Questions and expected answer points were built through a rule-guided, AI-assisted process grounded in original evidence and reviewed by the business owner.
- The operator also reports lower token use in the knowledge-interpretation stage. The comparison baseline and measurement rule are not reported, so the authors treat this as qualitative only.
- Contributions: (i) a deployed normative-document QA system in which version, scope and effective status are resolved by an explicit governance layer, not expected to emerge from retrieval; (ii) a benchmark of 200 Chinese normative-document questions (simple, complex, partial-answer) released with expected answer points, gold source documents, the answer text given to the judge, citation counts, scores and judge rationales for both systems, plus `scripts/make_subset.py` and `scripts/reproduce_200.py`; (iii) an end-to-end evaluation at the scale of the deployment's candidate set, decomposed by question type and credit outcome.
- Deployed application: answers questions about normative documents (notices, service catalogs, implementing measures, product terms, fee schedules) that enterprises and government bodies issue, revise, withdraw or repeal. It neither formulates norms nor decides cases. Its job is to put the currently effective, scope-matched clause in front of the person who must answer. The candidate set comes from government public-service operations. Users are service-window and hotline staff, and normative-document consultants and caseworkers who need the citation as much as the answer.
- Deployment record: live since 1 January 2026, as an upgrade to an existing service. As of 7 September 2026 it had 1,126 registered users, with Zhipu AI (z.ai) and Lecheng Health named as customers; registration is self-service. Monitoring from 1 Jan to 19 Apr 2026 shows workday volume rising from ~10,000–20,000 to ~100,000 calls/day, a five- to tenfold increase; one late workday had ~98,000 calls. Volume dips at Spring Festival and on weekends, which suggests it follows the work calendar. A "call" is a service invocation, not necessarily a distinct question.
- Operational records establish live use; answer quality is measured separately on the benchmark under controlled conditions. The claimed improvement is the 97.7 vs 88.1 benchmark result, which can be recomputed from public per-question records.
- A single interaction: questions often arrive underspecified (missing year, jurisdiction or applicant category). Retrieval runs over segmented documents, but retrieval results alone do not decide admissibility. A governance layer filters candidates on two dimensions. **Version-awareness**: whether a clause belongs to the currently effective version rather than a superseded, expired or repealed one. **Scope-awareness**: whether the document applies to the jurisdiction, applicant category and time period asked about.

### Key terms / numbers
- Version-awareness and scope-awareness (definitions above)
- Live since 2026-01-01; 1,126 users as of 2026-09-07
- Workday calls: ~10k–20k (Jan) to ~100k (mid-Apr); ~98k on a late workday
- 191 distinct source documents for the 200 questions

## Page 3

[PDF p. 3](../04-wang-2026-deepknown/deepknown.pdf#page=3)

**Sections on this page:** The Deployed Application (continued: Alternatives in the design space; Why the error budget is small); Normative Knowledge as an Application Requirement

### Summary
- Generation is confined to the admissible evidence set, and each assertion has an inline marker pointing to its supporting clause. When evidence is insufficient, the system abstains and states the missing information rather than giving the nearest plausible figure (Feng et al. 2024).
- Three cheaper design alternatives were rejected on architectural grounds: (1) leave version and scope to general-purpose retrieval, which reads them as ordinary words (this is the hosted baseline measured); (2) write lineage as a provenance header in chunk text rather than as typed fields; (3) let the generator declare answerability rather than gating it with an evidence test over the filtered set (Wen et al. 2025). Each is cheaper to build, but the cost shows up later in the pipeline.
- Small error budget: a figure stated at a service window is treated as an official commitment, and reversing it requires an administrative proceeding. The dangerous failure is a fluent wrong answer with a real-looking citation, documented for general-purpose models on legal questions (Dahl et al. 2024) and for commercial legal research tools (Magesh et al. 2025). Answers therefore begin with a fixed notice telling the reader to consult the cited original text.
- General vs normative knowledge: general knowledge (natural regularities, scientific facts, linguistic competence) is validated by objective validation, consensus or logic. Normative knowledge is human-designed, stipulated or codified within a domain. A set of formal documents is its authoritative basis, and any answer must trace to source text whose scope applies. This covers not only law and policy but also industry standards, service catalogs, operating procedures, product terms, customer-service rules and manuals.
- Correctness of normative knowledge depends on issuing authority, effective status and date, applicable jurisdiction and subject, and replacement and hierarchical relations. Near-identical wording can lead to different conclusions under different versions or scopes. Similarity-only retrieval cannot reliably establish that a passage is in force and applicable.
- Two core requirements: (1) preserve complete normative documents, their effective versions and applicability boundaries so that ongoing addition, amendment, replacement and repeal can be handled ("detached summaries or internal states are not sufficient"); (2) exclude content that lacks source-text support, is no longer in force, or is out of scope. Every claim should be traceable to its issuer, source document, provision, version and scope. DeepKnown implements this via ingestion-time governance, hard predicates, version lineage and an external evidence test.

### Key terms / numbers
- Normative knowledge: human-created, document-grounded, scope-bound, source-traceable
- Four mechanisms: ingestion-time governance, hard predicates, version lineage, external evidence test

## Page 4

[PDF p. 4](../04-wang-2026-deepknown/deepknown.pdf#page=4)

**Sections on this page:** Figure 1; AI Approach and Design Rationale (Governance occurs at ingestion; Decision 1; Decision 2 start)

### Summary
- Figure 1 ("General Knowledge vs. Normative Knowledge: How Agents Form Correct Answers") is a table comparing the two kinds along four rows: knowledge basis, conceptual knowledge, factual knowledge and agent output. For normative knowledge the path is: request and scope, then combined document passages, then LLM interpretation; establish concept boundary, then version and applicable scope, then source facts and evidence. The output is "applicable meaning + scope-correct facts + source traceability". The figure notes that similarity-only retrieval cannot reliably satisfy this requirement.
- Both systems are retrieval-augmented (Lewis et al. 2020). They differ in where and how applicability constraints are represented and enforced: jurisdiction, issuer, level of issuing authority, effective date, supersession and regulated subject. The hosted service exposes no version-lineage, scope or effective-status logic as enforceable predicates, and any filtering inside its managed ranker cannot be inspected. The governed system extracts constraints at ingest, stores them as typed fields, and enforces them as predicates *before* ranking when extraction confidence is sufficient.
- Governance at ingestion: attribute extraction (issuer, document number, promulgation and effective dates, document type), version-lineage resolution, and scope annotation along three axes (geography, time, regulated subject). Extraction is model-assisted and human-reviewed. Segmentation follows the document's article structure rather than a fixed token window, so each chunk inherits a coherent set of attributes.
- Decision 1 (hard predicates rather than similarity signals): the rejected design was a single dense index with metadata as a soft ranking weight. Many documents are nearly identical in wording but disjoint in scope (successive versions, parallel municipal measures), so no fixed similarity margin separates them. A soft weight can be offset by other signals; a hard predicate cannot. Accepted cost: possible recall loss, since an extraction error can remove the correct document. Filters are relaxed one dimension at a time in a fixed order. If admissible evidence still cannot be assembled, the system outputs no unsupported conclusion.
- Decision 2 (version lineage as a field, not chunk text): the rejected alternative is a provenance line in the chunk (e.g. "issued in 2019; superseded by X"). Reason 1: the generator would have to trust that line over lexically stronger matches, and this degrades with distractors and long contexts (Cuconasu et al. 2024; Liu et al. 2024). Reason 2 (continues on p. 5): supersession is discovered *after* the superseded document has been ingested.

### Key terms / numbers
- Typed fields: issuer, document number, promulgation date, effective date, document type, version lineage, scope (geography / time / regulated subject)
- Article-structure segmentation
- Fixed-order, one-dimension-at-a-time filter relaxation

## Page 5

[PDF p. 5](../04-wang-2026-deepknown/deepknown.pdf#page=5)

**Sections on this page:** AI Approach and Design Rationale (Decision 2 continued; Decision 3; What the design costs); Evaluation Methodology (Systems, Corpus, and Controls; Question Set)

### Summary
- Decision 2, continued: with provenance headers, a newly arriving file would force re-vectorizing a whole lineage; the field-based approach updates only one relation edge. Reason 3: free text expresses partial supersession poorly. Example G-044: a 2023 municipal guideline expired in May 2025, after which a separate 2024 document governed. Both systems answered it correctly, so it illustrates the task form, not a result. Because extraction is fallible, attributes exclude documents only above a confidence threshold and otherwise only adjust ranking.
- Decision 3 (external evidence test, not model self-assessment): instead of letting the generator judge its own support (prompting, or Self-RAG-style reflection tokens; Asai et al. 2024), evidence sufficiency is a property of the filtered candidate set. Generation starts only when the retained evidence satisfies the question's scope and version constraints. Self-judgment is affected by retrieval noise, and models do not reliably report their competence limits (Wen et al. 2025; Kirichenko et al. 2025). In the evaluation the hosted service gave no output on 6 questions and uncited answers on 2, all scored zero under the prespecified rules.
- Costs: per-domain schema definition, ingest latency, and a review loop that does not go away; some applications would reasonably decline these. DeepKnown got full credit on 189/200 questions; the other 11 (3 simple, 6 complex, 2 partial-answer) got partial credit and none got zero. The claim is not that governance is always warranted, only that in this domain and at this scale the applicability constraints are worth enforcing where they can be inspected.
- Systems: DeepKnown vs Google Gemini File Search (gemini-3.5-flash with gemini-embedding-2), used with its managed pipeline and no added version, scope or lineage rules. The systems differ in governance layer, base model, ingestion pipeline, index and answer template.
- Single experimental condition: both systems got the same ~73,000 candidate documents and the same 200 questions. Each applied its own parsing and quality pipeline, so a few very low-quality or unparseable files may have been excluded. 73,000 is the size of the shared candidate set, not a claim about either final index. Corpus size is a fixed operating condition, not a variable.
- Question set: 106 *simple* (single provision), 81 *complex* (multiple constraints, conditions or documents), 13 *partial-answer* (corpus supports only part; a correct response must separate supported from unsupported parts). Each has a gold source document and expected answer points.
- Sampling: a stratified random sample of the 420 answerable items in a published 460-item release. Strata are question type and the jurisdiction in the gold source, with proportional allocation and a seed fixed before any output was inspected; selection reads no scores, answers, citations or rationales. `scripts/make_subset.py -check` regenerates `subset-200/` byte for byte.
- Construction: rule-guided and AI-assisted, grounded in original evidence, reviewed by the business owner. The owner defined the type criteria, scope and current-effectiveness conventions and the evidentiary boundary. A model built questions from extracted passages and items were frozen by script. Programmatic checks covered source existence, scope, current effectiveness, title conflicts, evidence and format, followed by human spot-checking and anomaly review.

### Key terms / numbers
- Question G-044 (whole-document succession example)
- Hosted service: 6 empty outputs, 2 uncited answers (all scored 0)
- DeepKnown: 189 full, 11 partial (3/6/2), 0 zero
- 106 simple / 81 complex / 13 partial-answer; sample of 420 answerable out of 460
- Baseline: gemini-3.5-flash + gemini-embedding-2

## Page 6

[PDF p. 6](../04-wang-2026-deepknown/deepknown.pdf#page=6)

**Sections on this page:** Evaluation Methodology (Scoring and Rule-Assigned Records; Why End-to-End Scores); Table 1; Reproducibility; Results (The measured difference; Anatomy of the gap, start)

### Summary
- Two-layer scoring. A deterministic rule layer, run by the scorecard rather than the judge, assigns scores to records that meet objective conditions: an empty answer or one with no citation gets 0.0, because "an answer without provenance counts as wrong". All other records are scored by an LLM judge against expected answer points with partial credit (Zheng et al. 2023). Of 400 records (2 systems × 200), 8 were rule-assigned, all from the hosted service (6 empty, 2 uncited). No score is missing.
- Scores are per-question means on a 0–100 scale; 30 of the 400 judgments are fractional. Uncertainty uses 95% percentile bootstrap CIs, resampling by question with the systems paired. The script recomputes every cell of Tables 1–3 and exits non-zero on disagreement.
- Judge: GPT-5.5 via an OpenAI-compatible endpoint at temperature 0, with no system label. The prompt holds only the question, the first 1,500 characters of the answer and the expected points; system identity and citation fields are excluded, so the provenance rule is enforced by the scorecard, not the model. Score = proportion of expected points covered. One prompt-wording revision between batches was applied to both systems symmetrically.
- Why end-to-end: the primary metric is the answer the user receives, not a retrieval proxy such as gold-file hit rate. For superseded versions, scope mismatches, incomplete points or citation/conclusion inconsistency, hitting a relevant file does not guarantee a correct answer, and retrieval-side metrics (Es et al. 2024, RAGAs) cannot replace answer scoring. Citation forms differ: the hosted service reports a grounded-citation count, DeepKnown reports the cited document title. Retrieval metrics would need traces that the two systems do not expose in a common format.
- Table 1: on all 200 questions, DeepKnown 97.7, Gemini 88.1, gap +9.6 with 95% CI [5.7, 13.8], computed from unrounded means.
- Reproducibility: public items are `subset-200/`, per-question records (judge-input answer text, citation counts, scores, rationales), `scripts/make_subset.py`, `scripts/reproduce_200.py` and the full 460-item release. Readers can rescore, swap the judge, or recompute Tables 1–3.
- Results: 97.7 is mean per-question credit, not the share of fully correct answers. The CI excludes zero. DeepKnown is near ceiling: 189 full and 0 zero, against 166 full and 15 zero for the hosted service.
- Anatomy of the gap (begins): the hosted service's 15 zero-credit items are 6 empty returns, 2 uncited answers, and 7 cited answers judged substantively wrong, which cited 13 documents on average. Example begins: asked for a prefecture's 2017 affordable-housing targets, the hosted service cited 35 documents (continues p. 7).

### Key terms / numbers
- Table 1: DeepKnown 97.7 / Gemini 88.1 / +9.6 [5.7, 13.8], n = 200
- 8 rule-assigned zeros (hosted only); 30/400 fractional judgments
- Judge: GPT-5.5, temperature 0, first 1,500 characters of the answer
- Full / zero credit: DeepKnown 189 / 0; hosted 166 / 15

## Page 7

[PDF p. 7](../04-wang-2026-deepknown/deepknown.pdf#page=7)

**Sections on this page:** Tables 2 and 3; Results (Anatomy of the gap, continued; Where the difference appears; Scope); Lessons Learned (start)

### Summary
- Table 2 (scores by type, DeepKnown vs hosted): Simple (n = 106) 99.0 vs 91.1; Complex (81) 96.8 vs 86.6; Partial (13) 92.3 vs 73.1; All (200) 97.7 vs 88.1.
- Table 3 (credit breakdown, full/partial/zero). DeepKnown: Simple 103/3/0, Complex 75/6/0, Partial 11/2/0, All 189/11/0. Gemini: Simple 95/3/8, Complex 65/9/7, Partial 6/7/0, All 166/19/15.
- Examples of cited but wrong hosted answers. The 2017 affordable-housing case returned county-level figures inconsistent with the city-wide targets in the source. For Shenzhen Longhua District's talent allowance for a full-time doctoral graduate of a top-500 university, it answered RMB 80,000 where the source says RMB 200,000. For the central affordable-housing subsidy allocation weights it gave 80% for both items, where the rule says 30% for old-community renovation and 10% for shantytown redevelopment. Each answer is fluent and cited, but the conclusion is wrong.
- On partial-answer items DeepKnown gets full credit on 11/13, the hosted service on 6/13.
- Where the difference appears: the hosted service is furthest behind on partial-answer items, then complex, and closest on simple. Partial-answer items are the hardest class for both. Per-type 95% CIs are [7.7, 30.8] partial, [3.5, 18.0] complex and [3.2, 13.3] simple. All exclude zero but overlap, so the direction holds for every type while the ordering of gap sizes is not established.
- A hypothesised structural explanation: partial-answer items need a decision about the admissible evidence set, not just the best-matching passage. A system without an admissibility test may complete the answer from retrieved context, whereas the governance layer stops at the evidence boundary. Testing this would require per-item retrieval traces (future work).
- Scope of the claim: one question set, one domain, one corpus, one comparison pair. The comparison is whole-system, differing in governance layer, base model, ingestion, index and answer template. Supported claim: under this protocol the governed configuration is 9.6 points higher overall and higher on all three types. Deployment facts are restated (live since 1 Jan 2026, 1,126 users, ~100k calls/workday by April, qualitative token-use claim).
- Lesson 1, governance belongs at ingestion, not in the prompt: simple questions still show a 7.9-point gap and complex a 10.3-point gap, computed from unrounded means; DeepKnown's simple-question score is 99.0. Even simple lookups are not solved by similarity retrieval when version and scope decide applicability.
- Lesson 2, measure end to end under operating conditions: buy-or-build decisions should use the real corpus and the delivered answer, not demo sets or retrieval proxies.
- Lesson 3 (begins): distinguish empty returns, uncited answers and cited errors. The hosted service's 15 zeros split 6 / 2 / 7; they score the same in aggregate but correspond to different failure points.

### Key terms / numbers
- Table 2: 99.0/91.1 simple; 96.8/86.6 complex; 92.3/73.1 partial; 97.7/88.1 all
- Table 3: see above
- Per-type gap CIs: partial [7.7, 30.8], complex [3.5, 18.0], simple [3.2, 13.3]
- Gaps: simple 7.9, complex 10.3 (unrounded)

## Page 8

[PDF p. 8](../04-wang-2026-deepknown/deepknown.pdf#page=8)

**Sections on this page:** Lessons Learned (continued); Related Work (QA over legal and normative text; Evidence support and end-to-end evaluation; Hosted retrieval services; Positioning); References (start)

### Summary
- Lesson 3, continued: a deployment evaluation should record output status, citation status and answer content separately. It should also keep the candidate set behind each answer, so errors can be traced to retrieval, version/scope resolution or generation.
- Lesson 4, question sets need business ownership and programmatic checks: expected answer points drift in ways general annotators miss (a point from a superseded version, a point out of scope, an OCR character error). Business-owner review sets the conventions; programmatic checks (source existence, scope, current effectiveness, title conflicts, evidence, format) enforce them item by item and keep the set maintainable as the corpus changes.
- Lesson 5, cost matters alongside accuracy: during five- to tenfold growth over the first fifteen weeks, the operator reported lower token use in knowledge interpretation. This is qualitative only, with no baseline or measurement rule, and the benchmark does not isolate its cause.
- Related work, legal/normative QA: LegalBench, CUAD, LawBench and LexEval emphasise reasoning and clause extraction but do not isolate version- and scope-awareness. Corpora of tens of thousands of documents accumulate superseded texts, near-duplicates and cross-jurisdictional look-alikes. The closest work is Magesh et al. (2025), who audit commercial legal research tools and find residual hallucination; Dahl et al. (2024) document fabricated legal citations. Neither reports what a governed alternative achieves on the same questions.
- Evidence support and evaluation: RAGAs (Es et al. 2024) and statement-level citation support (Gao et al. 2023); in-generation checks such as Self-RAG (Asai et al. 2024) and CRAG (Yan et al. 2024). DeepKnown instead filters before generation and measures the final answer.
- Hosted retrieval services (Gemini File Search, OpenAI File Search) manage the whole pipeline behind an API. Vendors present them as products, not as systems evaluated end to end. Indirect evidence: lost-in-the-middle (Liu et al. 2024); high-scoring irrelevant passages hurt more than random ones (Cuconasu et al. 2024); a qualitative failure taxonomy (Barnett et al. 2024). None reports end-to-end quality on an operator's production corpus.
- Positioning: the retrieval components are standard; the innovation is *where* normative constraints are represented (typed fields enforced as predicates before ranking when confidence suffices). The authors also count the measurement setting as a contribution. The comparison is whole-system by design.
- References begin: Asai et al. 2024 (Self-RAG, ICLR); Barnett et al. 2024 (Seven Failure Points, CAIN).

### Key terms / numbers
- Benchmarks cited: LegalBench, CUAD, LawBench, LexEval
- Methods cited: RAGAs, statement-level citation support (Gao et al. 2023), Self-RAG, CRAG

## Page 9

[PDF p. 9](../04-wang-2026-deepknown/deepknown.pdf#page=9)

**Sections on this page:** References (continued, end)

### Summary
- Reference list, continued from p. 8 (Barnett et al. 2024 through Zheng et al. 2023). Entries are unnumbered and listed alphabetically.
- Notable: Cuconasu et al. 2024 (The Power of Noise, SIGIR); Dahl et al. 2024 (Large Legal Fictions, J. Legal Analysis); Es et al. 2024 (RAGAs, EACL demos); Fei et al. 2024 (LawBench, EMNLP); Feng et al. 2024 (Don't Hallucinate, Abstain, ACL); Gao et al. 2023 (citation generation, EMNLP); Google 2026 (Gemini File Search docs, accessed 2026-09-04); Guha et al. 2023 (LegalBench, NeurIPS D&B); Hendrycks et al. 2021 (CUAD); Karpukhin et al. 2020 (DPR, EMNLP).
- Also: Kirichenko et al. 2025 (AbstentionBench, NeurIPS D&B); Lewis et al. 2020 (RAG, NeurIPS); Li et al. 2024 (LexEval, NeurIPS D&B); Liu et al. 2024 (Lost in the Middle, TACL); Magesh et al. 2025 (Hallucination-Free?, J. Empirical Legal Studies); OpenAI 2026 (File search docs); Wen et al. 2025 (abstention survey, TACL); Yan et al. 2024 (CRAG, arXiv); Zheng et al. 2023 (LLM-as-a-Judge, MT-Bench, NeurIPS D&B).
- No appendix; the paper ends on this page.
