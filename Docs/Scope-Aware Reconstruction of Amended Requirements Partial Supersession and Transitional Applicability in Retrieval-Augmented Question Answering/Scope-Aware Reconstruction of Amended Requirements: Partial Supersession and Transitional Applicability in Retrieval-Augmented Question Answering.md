# Scope-Aware Reconstruction of Amended Requirements: Partial Supersession and Transitional Applicability in Retrieval-Augmented Question Answering

Master's thesis proposal. Application context: an organizational knowledge assistant (working name: SecondBrain).

## Abstract

In amendment-based document collections, the rule that applies to a given case is rarely written in one place. A base text is changed piece by piece, and older rules often stay valid for older cases while newer rules apply only to later ones. This thesis tests whether explicitly reconstructing the applicable requirement state before answer generation gives more correct and better-evidenced answers than retrieving the relevant versions and leaving their interpretation to a language model.

The proposed method keeps source documents unchanged and aligns requirements across amendments. It represents each amendment as a structured change event with an applicability scope. It then reconstructs, deterministically, which scoped claims apply to a stated case on a stated date. Three phenomena are targeted: partial supersession, reversal, and transitional applicability, where old and new regimes co-exist. Every reconstructed claim keeps links to the passages and amendments that establish it.

The method is compared with dense retrieval, date-filtered hybrid retrieval, VersionRAG, an ordered-evidence language-model baseline and a consolidate-then-retrieve baseline. The benchmark varies history type (full snapshots versus amendment deltas) and amendment-chain length, and reports natural and controlled histories separately. Measures cover answer correctness, requirement-state accuracy, representational coverage, evidence traceability and cost. Extraction errors are separated from reconstruction errors.

The claimed contribution is narrow: scope-aware reconstruction for partially amended and co-existing rules, with evidence on when it beats simpler retrieval and when it does not. Version graphs, temporal knowledge graphs, validity intervals, and typed version and scope metadata with per-claim citations are prior work and are not claimed as novel.

## 1\. Background and motivation

In an amendment-based collection, no single passage states the rule that applies to a given case. Retrieval-augmented generation (RAG) grounds a language model in passages retrieved from an external collection ([Lewis et al., 2020](https://arxiv.org/abs/2005.11401)). Users of an organizational assistant need the applicable fact, such as which requirement a building must meet, not a list of files that mention it.

Amendments break the link between a relevant passage and the applicable rule in three ways:

- **Partial supersession.** An amendment changes one part of a rule, such as a threshold, and leaves the rest in force.
- **Reversal.** A later amendment restores some or all of an earlier rule.
- **Transitional applicability.** A new rule covers new cases only, while the old rule stays valid for cases that began before a cut-off date.

### Running example

The example is hypothetical and will be replaced by audited cases from the real corpus. It follows one smoke-detector requirement, R-7, through three amendments.

| Document | Effective | Text (abridged) | Phenomenon |
| --- | --- | --- | --- |
| Base rule R-7 | 1 Jan 2020 | Residential buildings with more than two storeys must have smoke detectors in all corridors. |     |
| Amendment A1 | 1 Jul 2023 | In R-7, replace "more than two storeys" with "more than one storey". | Partial supersession |
| Amendment A2 | 1 Jan 2027 | For buildings completed on or after 1 Jan 2027, R-7 also requires detectors in all bedrooms. Buildings completed earlier remain subject to R-7 as amended. | Transitional applicability |
| Amendment A3 | 1 Jan 2028 | For buildings completed before 1 Jul 2023, A1 no longer applies. | Reversal for part of the scope |

No document after 2020 restates the rule in full. On 1 March 2028, three regimes are in force at the same time:

| Building completed | Rule that applies on 1 Mar 2028 | Established by |
| --- | --- | --- |
| Before 1 Jul 2023 | Corridor detectors if more than two storeys | Base rule; A1 reversed by A3 |
| 1 Jul 2023 to 31 Dec 2026 | Corridor detectors if more than one storey | Base rule, A1 |
| From 1 Jan 2027 | Corridor and bedroom detectors if more than one storey | Base rule, A1, A2 |

Two questions show why a version filter is not enough. "On 1 March 2028, must a three-storey building completed in 2025 have bedroom detectors?" The answer is no, but a system that filters by the question date retrieves A2 and answers yes.

"On 1 March 2024, did a two-storey building completed in 2020 need corridor detectors?" The answer is yes, but a system that filters by the completion date sees only the base rule and answers no. Neither date filter is right for both questions: the answer depends on the reference date, the date that anchors the case, and the scope of each amendment.

The thesis rests on one distinction: retrieving the relevant versions is not the same as reconstructing the requirement state they jointly establish for a given case. A requirement state means the set of scoped claims that the available documents and their explicit amendment rules support as applicable. It is not independently verified truth, and it is not legal advice.

## 2\. Related work and positioning

Existing work selects the right version, filters or ranks passages by temporal validity and scope, or rebuilds a consolidated text. None of it reconstructs from partial amendments which rule applies to a specific case when old and new regimes co-exist. Benchmarks published in 2026 show that this is where current systems fail.

| Line of work | What it establishes | What it leaves open here |
| --- | --- | --- |
| Version-aware retrieval: [VersionRAG](https://arxiv.org/abs/2510.08109) (Stuhlmann et al., 2026) | Indexes a corpus as a version lineage with change nodes and routes queries by intent. Reaches up to 94.4% on VersionQA-Software (869 questions) and 67.6–74.8% on VersionQA-Legal (547 questions over 355 versions of five amended UK Acts), against 20.7–26.0% for naive RAG on the legal set. A graph-free metadata filter scores about the same as the graph without change nodes (85.5% vs. 86.1%). | Selects one version under a single total order. Its legal versions are consolidated snapshots, and the authors leave in-force-date semantics to future work. No applicability scopes or case anchor dates. |
| Scope-aware QA over normative documents: [DeepKnown](https://arxiv.org/abs/2609.18769) (Wang et al., 2026) | Extracts typed version and scope fields at ingest (dates, lineage, geography, time, subject), filters by them before ranking, cites each claim and abstains when evidence is missing. Scores 97.7 against 88.1 for Gemini File Search on 200 questions, with a paired bootstrap confidence interval. | Its unit of change is a whole document or version, and its target is mainly the currently effective version. It does not compose rules from partial amendments, use case anchor dates, handle transitional regimes or reversal, or give conditional answers. Metadata extraction is human-reviewed. |
| Temporal ranking: [TimelyRAG](https://arxiv.org/abs/2609.11572) (Nam et al., 2026) | Reranks candidates by clause-level temporal compatibility in amended corpora. Its synthetic benchmark includes legacy rules that stay valid for older cases. | Ranks documents and does not build a rule state. The authors name complex temporal logic and real corpora as future work. |
| As-of filtering: [Prior et al. (2026)](https://arxiv.org/abs/2605.23497) | Extracts an as-of date from the question and filters to paragraph versions valid on that date. Tested on 312 expert-accepted German questions over six federal statutes, including the BauGB. | Needs consolidated historical versions and filters by one date. The drop on questions where provisions changed at different times is significant for one model only. The question set has no licence. |
| Deterministic temporal graphs: [SAT-Graph RAG](https://arxiv.org/abs/2505.00039) (de Martim, 2025) | Dated versions per structural component. An amended parent is rebuilt by reusing the unchanged children's versions, and each change is an action node that links the amending provision with the old and new version. Point-in-time retrieval is deterministic. | Builds a provision's text on a date from consolidated component texts, not from amending instructions, and has no case scopes. Evaluated qualitatively; a short version appeared at JURIX 2025. |
| Statute search agents: [LegalSearch-R1](https://arxiv.org/abs/2605.25920) (Fan et al., 2026), [Legal-R1](https://arxiv.org/abs/2610.18611) (Pang et al., 2026), [SAT-Graph API](https://arxiv.org/abs/2510.06002) (de Martim, 2026) | LegalSearch-R1 trains a ReAct agent to add dates to its queries; its statute tool filters article versions by validity window. Legal-R1 trains an agent to decide when and where to retrieve. The SAT-Graph API specifies agent tools for point-in-time retrieval, version history and provenance. | Date filtering inside an agent loop. No agent walks a rule's amendment history, keeps a working rule state or branches on scope. Legal-R1 covers current law only, and the SAT-Graph API is not evaluated. |
| Which-law benchmarks: [FiscalQA Pro](https://arxiv.org/abs/2608.09393) (Cymbler et al., 2026), [TIDE](https://arxiv.org/abs/2608.08512) (Sobhani et al., 2026), [TALD-Bench](https://arxiv.org/abs/2608.14610) (Huang et al., 2026), [LawInForce-eCFR](https://aclanthology.org/2026.aacl-long.42/) (Yao et al., 2026) | With every French tax article version stored as text, a version-aware retriever reaches 98.3% strict accuracy and static RAG 2.7%. On 644 customs instruments, the best model averages 68.49% with the gold documents in context. On 51,956 Chinese judgments, all nine models score above 0.70 on new-law cases and below 0.25 on old-law cases. On 805 eCFR threshold amendments, retrieving the law in force is the bottleneck, and a tool-using agent scores below a fixed pipeline (15.0% vs. 23.0% Recall@1). | Benchmarks, not methods. They show that retrieving or reading the right documents is not enough. FiscalQA Pro's best retriever is proprietary. |
| Transitional provisions: [Bae (2026)](https://arxiv.org/abs/2611.24055) | Grades LLM-written legal-status programs against 10,901 firm-years of disclosures. Modelling one transitional provision raises agreement by 5.1 points in the affected years. | Not question answering. It supports the claim that transitional rules, not version selection, decide many outcomes. |
| Legal consolidation: [Arnold-Moore (1995)](https://doi.org/10.1145/222092.222264), [Ogawa et al. (2008)](https://doi.org/10.1007/978-3-540-78197-4_34), [Etcheverry et al. (2024)](https://aclanthology.org/2024.nllp-1.13/), [Prior et al. (2025)](https://aclanthology.org/2025.nllp-1.29/) | Applying amending instructions to produce the in-force text is a decades-old task. Arnold-Moore parsed Australian amending Acts into frames (target, type, commencement, old and new text). Ogawa et al. cover Japanese amending clauses with 16 regular expressions and reproduce 4,332 of 4,355 texts. An LLM applying German amendments matched the reference exactly for 50.33% of single amendments and 20.51% of chains. | Produces text, not answers, and does not decide which regime applies to a case. It supplies a natural baseline: consolidate first, then retrieve. |
| Temporal memory and knowledge graphs: [Zep](https://arxiv.org/abs/2501.13956) (Rasmussen et al., 2025), [CogMem](https://aclanthology.org/2026.emnlp-main.1014/) (Liao et al., 2026) | Validity intervals, provenance links, and supersession of an earlier fact by a later one. | Supersede whole facts in dialogue memory. Conditional rules with scopes are not modelled. |
| Rule, time and provenance models: [Governatori et al. (2005)](https://jurix.nl/pdf/j05-03.pdf), [Palmirani et al. (2010)](https://doi.org/10.3233/978-1-60750-682-9-159), [LegalRuleML](https://doi.org/10.1007/978-3-642-39617-5_4) (Athan et al., 2013), [PROV-O](https://www.w3.org/TR/prov-o/) (Lebo et al., 2013), [Datla et al. (2025)](https://arxiv.org/abs/2512.04408) | Separate times for force, efficacy and application (Palmirani et al.). Four categories of norm modification: text, scope, time, and the normative system (Governatori et al.). Entity, activity and derivation as provenance terms. LLM extraction of rules with scope, conditions and exceptions. | Vocabulary and extraction techniques. They do not address question answering over amendment histories. |

### The gap this thesis addresses

Three things are missing from this body of work, and together they define the contribution:

- A reconstruction step that starts from amendment deltas, not from consolidated versions, and changes only the part of a rule that an amendment targets. SAT-Graph RAG and DeepKnown select or assemble versions of existing text; neither applies amending instructions.
- Applicability scopes evaluated against a case, so that co-existing regimes are separated by the case's anchor date and attributes instead of by a single date filter. TALD-Bench and Bae (2026) show that this is where models and version selection fail.
- Conditional answers when the question leaves out the date or a needed case attribute, in the format of ConditionalQA (Sun et al., 2022), where DeepKnown abstains.
- A quantitative comparison with strong baselines, with history type and chain length as controlled factors.

### What is not claimed

Storing versions, building a version or change graph, attaching validity intervals, filtering by typed scope metadata, linking claims to sources, abstaining on missing evidence and consolidating amended text are all prior work. At least five closely related papers appeared between August and October 2026, so the positioning will be re-checked against new publications every month.

## 3\. Research objective, questions and hypotheses

The objective is to design, implement and evaluate a method that reconstructs, for a stated case and reference date, the requirement state established by a base document and its amendments. That state is then used for grounded question answering.

**Main research question.** To what extent, and under which conditions, does explicit scope-aware reconstruction improve answer correctness and evidence traceability over retrieval-only approaches on amendment-based document histories?

| Research question | Primary measure | Decided by |
| --- | --- | --- |
| **RQ1 Representation and coverage.** Which representation of requirements, change events and applicability scopes keeps a partial change distinct from a whole-rule change, and what share of real requirements can it express? | Representational coverage; precision and recall of extracted change events and scopes | Data audit and extraction evaluation on natural histories |
| **RQ2 Reconstruction.** How accurately is the applicable state reconstructed end to end, and how does accuracy change with chain length and phenomenon? | Requirement-state accuracy, with automatically extracted and with human-validated changes | Controlled and natural histories, grouped by chain length |
| **RQ3 Answers, evidence and cost.** Does reconstruction improve answer correctness and evidence completeness over the baselines, and at what indexing and query cost? | Answer correctness (primary outcome); provenance completeness; tokens and latency | Paired comparison on held-out questions |

### Hypotheses

- **H1.** On delta histories, reconstruction gives higher answer correctness than date-filtered retrieval and than ordered-evidence interpretation, and the gap widens as amendment chains get longer.
- **H2.** On snapshot histories, where each version restates the full rule, date-filtered retrieval matches reconstruction on point-in-time lookups. This expected null result marks a boundary of the method.
- **H3.** On transitional-applicability questions, systems that filter by a single date make systematic errors that scope evaluation avoids.

These are hypotheses to test. A strong baseline that matches reconstruction at lower cost is a valid and reportable outcome.

## 4\. Scope and assumptions

The core study covers one document domain with linear amendment histories, chosen in the data audit in weeks 1 to 3. Documents with stable requirement identifiers or a consistent section structure are preferred, so that the thesis does not become a study of document parsing or open-ended entity matching.

| Aspect | Core study | Outside the core |
| --- | --- | --- |
| History shape | Linear: one base document and its ordered amendments. Snapshot histories serve as a contrast condition. | Branching and merging histories (excluded) |
| Dates | Explicit effective dates and amendment targets. Publication, effective and recording dates are stored separately. | Inferring undocumented effective dates (excluded). Recording-time questions (optional). |
| Change operations | Add; replace a value or condition; remove by explicit repeal; restrict or extend applicability; restore. | Changes inferred by comparing snapshots (optional) |
| Applicability scopes | Categories, numeric thresholds, date cut-offs on a case anchor, conjunctions and explicit exceptions. | Open-ended interpretation of policy language; legal advice (excluded) |
| Phenomena | Partial supersession, reversal and transitional applicability. | Stale references to superseded rules in other documents (optional) |
| Evidence | Links from every claim to source spans and amendments. | A full organizational knowledge graph (excluded) |
| System | Research prototype and evaluation harness. | Production deployment, user interface, connectors and access control (excluded) |

Optional items start only after the core pipeline and its evaluation are stable. Five assumptions bound the claims:

- A statement the representation cannot express stays available as source evidence. It is not converted into a rule, and it counts against coverage.
- A passage missing from a later version is not treated as repealed unless the document's revision rules say so.
- Precedence between sources follows documented relationships or an explicit corpus policy, never recency alone.
- Case attributes come from the question. If a needed attribute is missing, the system returns each regime with its condition instead of guessing.
- Retroactive amendments are represented, because effective and publication dates are stored separately, but they are not a primary test category.

## 5\. Methodology

![](files/01a1e5f9-854a-74c3-b1ce-be964f443433/Screenshot_2026-11-17_at_01.38.13.png)

The method has an indexing stage that turns documents into change events with scopes, and a question-time stage that reconstructs the applicable state before any answer is generated.

\[embedded content: method pipeline · indexing and question time\]

Indexing writes change events into one graph. At question time the reconstruct step reads that graph, and only its output and the cited passages reach the generator.

### 5.1 Sources and metadata

Every source version is stored unchanged with a stable identifier, a content hash and a version label. Publication, effective and recording dates are separate fields, and a missing effective date stays unknown instead of being replaced by an upload date. For each amendment, the system records which document or requirement it amends and the passage that establishes this.

### 5.2 Requirement alignment and extraction

Requirements are identified and aligned across the base document and its amendments. Explicit requirement identifiers are the preferred signal. Section structure and semantic similarity only propose candidates, and ambiguous matches stay marked as uncertain.

Each extracted claim holds:

- a stable requirement identity;
- structured content: subject category, conditions, the obligation and explicit exceptions;
- an applicability scope: a condition on case attributes, including date cut-offs on a case anchor such as a completion date;
- the period in which the claim is in force;
- links to the exact supporting passages.

A language model proposes the structured extraction. Schema validation and consistency checks then accept or reject it. Development-set review guides refinement, and test annotations stay untouched.

### 5.3 Change events, time and provenance

An amendment is stored as one or more change events. Each event names its target requirement and component, its operation, the scope it affects, its effective date and its supporting passage. Events stated in an amending document are marked as explicit, and events inferred from a comparison are marked as inferred.

Three kinds of time are kept apart, following the legal-informatics distinction between a norm's time in force, its efficacy and its application ([Palmirani et al., 2010](https://www.academia.edu/73798237/Temporal_Dimensions_in_Rules_Modelling)). The operations follow the established split of norm modifications into changes of text, scope and time ([Governatori et al., 2005](https://jurix.nl/pdf/j05-03.pdf)). For German federal law, the operation set and its wording come from Part D of the drafting handbook ([BMJ, 2024](https://www.bmjv.de/SharedDocs/Downloads/DE/Fachpublikationen/HdR_2024.pdf)). It defines how amending instructions insert, replace and repeal text, how temporary changes are undone (Rn. 549, 553) and how transitional rules tie old law to a cut-off date (Rn. 567–568). Earlier consolidation systems used the same kind of closed operation set ([Arnold-Moore, 1995](https://doi.org/10.1145/222092.222264); [Ogawa et al., 2008](https://doi.org/10.1007/978-3-540-78197-4_34)). A reversal creates a new state that points to the one it restores, so the history is never erased.

Provenance uses the PROV-O distinction between entities, activities and derivations ([Lebo et al., 2013](https://www.w3.org/TR/prov-o/)). Source passages are entities, extraction and reconstruction are activities, and every reconstructed claim is a derived entity that points back to its sources.

### 5.4 State reconstruction

Reconstruction takes a requirement, a reference date and the case attributes, and returns the scoped claims that apply.

```latex
S(r,t) = \mathrm{apply}(e_k, \ldots, \mathrm{apply}(e_1, S_0(r))), \qquad \mathrm{eff}(e_i) \le t
```

```latex
A(r,t,c) = \{\, q \in S(r,t) : \mathrm{scope}(q)(c) = \mathrm{true} \,\}
```

S0(r) is the base state of requirement r. The events e1 to ek are its changes in documented order with effective dates up to the reference date t, and c is the case.

1.  Start from the base state and apply every change event effective on or before the reference date, in documented order.
2.  Let each event change only its target component within its scope. When an event covers part of a claim's scope, split the claim into the affected and the unaffected part.
3.  Evaluate each scope against the case and return the matching claims. If a needed attribute or the reference date is missing, return every regime with its condition, as in the conditional answers of ConditionalQA ([Sun et al., 2022](https://aclanthology.org/2022.acl-long.253/)).
4.  Report conflicting events that have no supported precedence relationship as unresolved.

Reconstruction is deterministic once the change events are accepted, and the language model is never asked to invent a missing transition. Comparison questions reconstruct two states and compare their structure, which separates introduced, removed, restored and unchanged conditions.

Each returned claim carries an evidence trail of the passages and amendments that establish it. An explanation of why a rule changed cites the documented event. It does not invent the motive behind it.

### 5.5 Retrieval and answer generation

The query step extracts the requirement, the reference date, the case attributes and the task type. Hybrid retrieval finds the document family. History expansion then follows amendment links to collect the base rule and every amendment that targets it, because a necessary amendment often shares little wording with the question.

The generator receives the reconstructed state, its supporting passages and any unresolved issues. The answer states the reference date and the case assumptions, gives the rule, and cites versions and passages. When the evidence does not establish a unique state, the answer says so and never falls back to the newest passage.

### 5.6 Optional extensions

Two extensions are planned only if time allows. The first checks references in other documents and flags those that present a superseded rule as current guidance, while leaving historical citations alone. The second answers recording-time questions, which needs the history of when each document was recorded and not just one upload timestamp.

## 6\. Experimental design and evaluation

The evaluation compares the proposed method with five baselines on the same questions. It varies the two factors that decide whether reconstruction is needed at all: history type and amendment-chain length.

### 6.1 Corpus and benchmark

The benchmark has two parts, and their results are always reported separately.

- **Natural histories** give realistic wording and incomplete metadata. The planning target is 15 to 20 document families and 150 to 200 manually reviewed questions, to be revised after a pilot. This is in line with DeepKnown (200 questions) and [FiscalQA Pro](https://arxiv.org/abs/2608.09393) (209 scored questions).
- **Controlled histories** are generated forward from a known state. A change is sampled, rendered as amendment text in varied drafting styles, and the resulting state is recorded. Gold states therefore come from the generator, not from the system under test, and a human reviewer checks a sample.

Public, redistributable sources are preferred for the natural part. One candidate is German federal law: [Prior et al. (2025)](https://aclanthology.org/2025.nllp-1.29/) paired daily consolidated snapshots with Federal Law Gazette amendments into 908 amendment and law pairs. That gives real delta histories whose resulting text is known. The pairs are not public, but the daily snapshots they were built from are (QuantLaw archive, BSD-3 licence), so the pairs can be rebuilt. For the snapshot condition, VersionQA-Legal ([Stuhlmann et al., 2026](https://arxiv.org/abs/2510.08109); Open Government Licence) offers 547 questions over amended UK Acts. Authorized material from the organization can add a case study. The corpus and its language are fixed in the data audit.

The controlled part crosses three factors:

| Factor | Levels |
| --- | --- |
| History type | Snapshot: each version restates the full rule. Delta: amendments state only the change. |
| Chain length | 1 to 3 amendments; 4 to 7; 8 to 12 |
| Phenomenon | Full replacement (control); partial supersession; reversal; transitional applicability |

With about ten questions per cell, the 24 cells give roughly 240 controlled questions.

Each question records a reference date, the case attributes, the expected answer or a justified abstention, the gold scoped state, and the passages that suffice to establish it. Question types are point-in-time lookup, case-applicability lookup, comparison across dates, change-history explanation, underspecified case and insufficient evidence.

All ambiguous items and at least 25% of the rest get an independent second review, and agreement and adjudicated disagreements are reported. Development and test sets are split by document family. Test documents can be retrieved, but their annotations are never used to tune prompts or rules.

### 6.2 Systems compared

| System | Role in the experiment |
| --- | --- |
| B0 Dense RAG over all versions | Floor. Shows performance with no version control. |
| B1 Date-filtered hybrid RAG | Strong retrieval baseline. Run once filtered by the reference date and once by the case anchor date, as in the as-of filtering of [Prior et al. (2026)](https://arxiv.org/abs/2605.23497). Temporal reranking in the style of [TimelyRAG](https://arxiv.org/abs/2609.11572) is an option. |
| B2 VersionRAG | Version graph with change retrieval, from the public code. The reproduction is first checked on VersionQA-Legal. |
| B3 Ordered-evidence LLM | The full amendment history of the requirement, in chronological order, given to the same generator. Tests whether the model can do the composition itself. The order is fixed for all runs, because evidence order alone moves accuracy by 13 points on Test of Time ([Fatemi et al., 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/eb7295a8bc613b375726659c2ecd6f14-Abstract-Conference.html)) and by more than 30 points in [Xie et al. (2024)](https://proceedings.iclr.cc/paper_files/paper/2024/hash/99261adc8a6356b38bcf999bba9a26dc-Abstract-Conference.html). |
| B4 Consolidate-then-retrieve | An LLM applies each amendment to produce a consolidated text per effective date, and date-filtered RAG runs over these texts. This is the text-level alternative from legal consolidation. |
| P Scope-aware reconstruction | The proposed method. |

All systems share the generator model, the source collection, the answer instructions and the evidence-token budget. Metadata given to one system is given to all comparable ones, and indexing cost is reported for each. B3 and P are also run with gold evidence, to separate retrieval errors from reasoning errors. Model versions and prompts are fixed at the system freeze and released with the code.

B2 is time-boxed to two weeks. If it cannot be adapted to the corpus, that is reported as a limitation together with its VersionQA check.

### 6.3 Measures

| Measure | What it checks | Scoring |
| --- | --- | --- |
| Answer correctness (primary) | The answer states the rule that applies to the case on the reference date, keeps necessary conditions and exceptions, and contains nothing from an inapplicable regime. | Deterministic match on key fields such as thresholds, categories and dates; human review for the rest |
| Requirement-state accuracy | The reconstructed scoped state equals the gold state. | Exact match and component-level F1 |
| Change precision and recall | Introduced, removed, modified and restored components are identified correctly. | Automatic, against gold events |
| Representational coverage | The share of real requirements and amendments that the representation can express. | Human annotation during the audit |
| Provenance correctness and completeness | Cited passages support the claims, are in force for the case on the reference date, and together contain everything needed to establish the state. Attribution measures such as AIS ([Rashkin et al., 2023](https://aclanthology.org/2023.cl-4.2/)) and ALCE ([Gao et al., 2023](https://aclanthology.org/2023.emnlp-main.398/)) check support only. | Automatic check of the in-force condition; human review of a sample for support |
| Abstention and conditional answers | Conflicting, missing and underspecified cases are handled correctly. | Automatic, with human review |
| Efficiency | Indexing cost, update cost for a new amendment, and tokens and latency per question. | Logged |

Key answer fields are scored deterministically wherever possible. [FiscalQA Pro](https://arxiv.org/abs/2608.09393) gives the reason: an LLM judge can share the temporal bias it is supposed to detect. Human review is the reference for meaning and provenance, and automated judges only assist.

### 6.4 Ablations and error analysis

- Treat every amendment as a whole-rule replacement, which removes scope-aware change handling.
- Skip scope evaluation against the case and use the reference date only.
- Replace deterministic reconstruction with LLM interpretation of the same evidence.
- Replace automatically extracted change events with human-validated ones. This is a diagnostic upper bound, not the main result.

With validated events, reconstruction is a deterministic computation and should be close to perfect within the representation. The informative results are therefore the end-to-end accuracy and the gap between the two conditions, which shows what extraction costs.

Every error is assigned to a stage: alignment, change extraction, scope extraction, temporal interpretation, reconstruction, retrieval or generation.

### 6.5 Statistical analysis

Systems are compared on the same questions with paired tests. Confidence intervals come from bootstrap resampling at the level of document families, because questions from one family are not independent. Clustered standard errors by family are reported alongside ([Miller, 2024](https://arxiv.org/abs/2411.00640)), because the bootstrap is unreliable on small test sets ([Dror et al., 2018](https://aclanthology.org/P18-1128/)). With about 200 natural questions, only differences of roughly 7 to 13 points are detectable (Miller, 2024), so smaller differences are reported as inconclusive. Results on small categories are reported as exploratory.

## 7\. Expected contributions

The thesis contributes a method and the evidence about where it helps, not a guaranteed improvement.

1.  **A constrained representation of requirement evolution.** It links requirement identity, conditions, applicability scopes, change events and supporting passages, and it comes with coverage figures on real documents.
2.  **A scope-aware reconstruction method.** The prototype returns the claims that apply to a case on a reference date, with an inspectable evidence trail, before any answer is generated.
3.  **A benchmark of amendment histories.** It has annotated scoped states and controls history type and chain length. The redistributable part is released with the code.
4.  **Boundary conditions.** Baseline comparisons, ablations and a staged error analysis show when reconstruction pays off and when simpler retrieval is enough.

## 8\. Feasibility, risks and data handling

The project is feasible in 24 weeks if the benchmark reuses public data and the external baseline is time-boxed. Seven risks are tracked:

| Risk | Mitigation or fallback |
| --- | --- |
| Suitable histories from the organization are unavailable or not cleared. | The core study runs on public material. Organization documents are a case study only. |
| The representation covers too few real requirements. | Coverage is measured on a pilot sample during the audit. Week 3 is the go or no-go point: extend the scope types or change the domain. |
| Extraction quality is low. | The representation stays narrow and ambiguous cases are kept as uncertain. The validated-change condition isolates reconstruction, and extraction as the bottleneck is itself a reportable finding. |
| The ordered-evidence baseline is at ceiling on short chains, because a short history fits into the model's context. | Chain length is a controlled factor, with chains of up to 12 amendments. The result is then a boundary of the method, not a failure. |
| Controlled histories are too clean. | Amendment text is rendered in varied drafting styles, and natural histories are reported separately. |
| The workload is too large. | B0, B1 and B3 are cheap to build and B2 is time-boxed. Gold states for controlled histories come from the generator. Optional extensions start only after the system freeze. |
| New publications overlap with the method. | A monthly literature check. The benchmark and the boundary-condition evidence keep their value even if a similar method appears. |

Internal documents are processed only with authorization. Source passages, embeddings, logs and evaluation artifacts follow the same access restrictions as the documents. Private material is not sent to external model services without approval, and public releases contain only material that may be redistributed.

The assistant, under its working name SecondBrain, remains the motivating application. Its user interface, enterprise connectors and access control are outside the thesis. Reconstructed states are what the documents support, and they are not legal advice.

## 9\. Provisional work plan

The plan runs for 24 weeks in six phases, with a go or no-go decision after the data audit and a system freeze before the held-out experiments.

\[embedded content: work plan · 6 phases, 2 gates\]

The audit at the end of week 3 fixes the corpus and the representation, or triggers a change of domain. After the freeze at the end of week 15 no prompt or rule is changed, so the held-out results stay clean.

## 10\. Intended outcome

The thesis delivers a research prototype, a documented representation of evolving requirements, an annotated benchmark and comparative results. Its central result is an evidence-based answer to one question:

When rules are spread across amendments and old and new regimes co-exist, does explicitly reconstructing the applicable state give more correct and auditable answers than retrieving the versions and letting a language model interpret them, and from which chain length and history type onward?

For the organizational assistant, this establishes the value and the limits of a reusable component. The component answers which rule applies to a given case on a given date, and which passages establish that.

## References

- Arnold-Moore, T. (1995). Automatically processing amendments to legislation. In *Proceedings of the 5th International Conference on Artificial Intelligence and Law (ICAIL '95)* (pp. 297–306). ACM. [https://doi.org/10.1145/222092.222264](https://doi.org/10.1145/222092.222264)
- Athan, T., Boley, H., Governatori, G., Palmirani, M., Paschke, A., & Wyner, A. (2013). LegalRuleML: From metamodel to use cases. In *Theory, Practice, and Applications of Rules on the Web: RuleML 2013* (LNCS 8035, pp. 13–18). Springer. [https://doi.org/10.1007/978-3-642-39617-5_4](https://doi.org/10.1007/978-3-642-39617-5_4)
- Bae, J. (2026). Grading executable legal rules against independent records: Transitional provisions and Korean SME status. arXiv:2611.24055v1. [Link](https://arxiv.org/abs/2611.24055)
- Bundesministerium der Justiz (Ed.). (2024). *Handbuch der Rechtsförmlichkeit: Empfehlungen des Bundesministeriums der Justiz für die rechtsförmliche Gestaltung von Gesetzen und Rechtsverordnungen nach § 42 Absatz 4 und § 62 Absatz 2 der Gemeinsamen Geschäftsordnung der Bundesministerien* (4th ed.). Bundesanzeiger, BAnz AT 31.10.2024 B4. [https://www.bmjv.de/SharedDocs/Downloads/DE/Fachpublikationen/HdR_2024.pdf](https://www.bmjv.de/SharedDocs/Downloads/DE/Fachpublikationen/HdR_2024.pdf)
- Cymbler, R., Guez, D., & Fabre, L. (2026). Temporal misgrounding in legal RAG: A versioned-corpus benchmark for French tax law. *ICML 2026 Workshop on AI for Law (AI4Law)*, Seoul. arXiv:2608.09393 [Link](https://arxiv.org/abs/2608.09393)
- Datla, G. V., Vurity, A., Dash, T., Ahmad, T., Adnan, M., & Rafi, S. (2025). *Executable governance for AI: Translating policies into rules using LLMs* (arXiv:2512.04408). arXiv. [https://doi.org/10.48550/arXiv.2512.04408](https://doi.org/10.48550/arXiv.2512.04408)
- de Martim, H. (2025). An ontology-driven graph RAG for legal norms: A hierarchical, temporal, and deterministic approach. In *Legal Knowledge and Information Systems (JURIX 2025)* (Frontiers in Artificial Intelligence and Applications, Vol. 416, pp. 282–287). IOS Press. https://doi.org/10.3233/FAIA251598. Extended version: arXiv:2505.00039v5
- de Martim, H. (2026). *Deterministic legal agents: A canonical primitive API for auditable reasoning over temporal knowledge graphs* (arXiv:2510.06002v3). arXiv. [https://arxiv.org/abs/2510.06002](https://arxiv.org/abs/2510.06002)
- Dror, R., Baumer, G., Shlomov, S., & Reichart, R. (2018). The hitchhiker's guide to testing statistical significance in natural language processing. In *Proceedings of the 56th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 1383–1392). Association for Computational Linguistics. [https://doi.org/10.18653/v1/P18-1128](https://doi.org/10.18653/v1/P18-1128)
- Etcheverry, M., Real, T., & Chavallard, P. (2024). Algorithm for automatic legislative text consolidation. In *Proceedings of the Natural Legal Language Processing Workshop 2024* (pp. 166–175). Association for Computational Linguistics. [https://doi.org/10.18653/v1/2024.nllp-1.13](https://doi.org/10.18653/v1/2024.nllp-1.13)
- Fan, W., Zhou, Y., Zhang, M., Weng, Y., Hu, Y., Zheng, T., Xu, B., Li, C., Yang, J., Li, H., & Song, Y. (2026). Can LLMs time travel? Enhancing temporal consistency in legal agentic search through reinforcement learning. In *Proceedings of the Natural Legal Language Processing Workshop 2026* (p. 12). Full version: arXiv:2605.25920v2. [Link](https://arxiv.org/abs/2605.25920)
- Fatemi, B., Kazemi, S. M., Tsitsulin, A., Malkan, K., Yim, J., Palowitch, J., Seo, S., Halcrow, J., & Perozzi, B. (2025). Test of Time: A benchmark for evaluating LLMs on temporal reasoning. In *International Conference on Learning Representations (ICLR 2025)*. [https://proceedings.iclr.cc/paper_files/paper/2025/hash/eb7295a8bc613b375726659c2ecd6f14-Abstract-Conference.html](https://proceedings.iclr.cc/paper_files/paper/2025/hash/eb7295a8bc613b375726659c2ecd6f14-Abstract-Conference.html)
- Gao, T., Yen, H., Yu, J., & Chen, D. (2023). Enabling large language models to generate text with citations. In *Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing* (pp. 6465–6488). Association for Computational Linguistics. [https://doi.org/10.18653/v1/2023.emnlp-main.398](https://doi.org/10.18653/v1/2023.emnlp-main.398)
- Governatori, G., Palmirani, M., Riveret, R., Rotolo, A., & Sartor, G. (2005). Norm modifications in defeasible logic. In M.-F. Moens & P. Spyns (Eds.), *Legal Knowledge and Information Systems: JURIX 2005* (Frontiers in Artificial Intelligence and Applications, Vol. 134, pp. 13–22). IOS Press. [Link](https://jurix.nl/pdf/j05-03.pdf)
- Huang, Y., Zhou, Y., Liu, Q., Peng, S., Kong, Y., Funakoshi, K., Xiao, C., Okumura, M., Cao, Y., & Zheng, S. (2026). *When do LLMs apply the wrong law? Diagnosing LLM failures in temporal legal reasoning* (arXiv:2608.14610v2). arXiv. [https://arxiv.org/abs/2608.14610](https://arxiv.org/abs/2608.14610)
- Lebo, T., Sahoo, S., & McGuinness, D. (Eds.). (2013). *PROV-O: The PROV Ontology* (W3C Recommendation, 30 April 2013). World Wide Web Consortium. [https://www.w3.org/TR/2013/REC-prov-o-20130430/](https://www.w3.org/TR/2013/REC-prov-o-20130430/)
- Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., Küttler, H., Lewis, M., Yih, W., Rocktäschel, T., Riedel, S., & Kiela, D. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. In *Advances in Neural Information Processing Systems 33* (pp. 9459–9474). Curran Associates. [Link](https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html)
- Liao, Z., Wu, Z., Chen, Z., Yu, Y., Liu, X., Xu, Y., & Wang, H. (2026). From retrieval to reconstruction: Constructing evolvable cognitive memory for long-term dialogue. In *Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing* (pp. 23325–23345). Association for Computational Linguistics. [https://doi.org/10.18653/2026.emnlp-main.1014](https://doi.org/10.18653/2026.emnlp-main.1014)
- Miller, E. (2024). *Adding error bars to evals: A statistical approach to language model evaluations* (arXiv:2411.00640). arXiv. [https://doi.org/10.48550/arXiv.2411.00640](https://doi.org/10.48550/arXiv.2411.00640)
- Nam, Y., Kim, J., Song, H., Yoon, S., Lee, J.-G., & Lee, B. S. (2026). TimelyRAG: Semantic-temporal hybrid retrieval for time-critical question answering in overlapping-evolving documents. In *Findings of the Association for Computational Linguistics: EMNLP 2026* (pp. 8414–8430). Association for Computational Linguistics. [https://aclanthology.org/2026.findings-emnlp.398/](https://aclanthology.org/2026.findings-emnlp.398/)
- Ogawa, Y., Inagaki, S., & Toyama, K. (2008). Automatic consolidation of Japanese statutes based on formalization of amendment sentences. In *New Frontiers in Artificial Intelligence: JSAI 2007* (LNCS 4914, pp. 363–376). Springer. [https://doi.org/10.1007/978-3-540-78197-4_34](https://doi.org/10.1007/978-3-540-78197-4_34)
- Palmirani, M., Governatori, G., & Contissa, G. (2010). Temporal dimensions in rules modelling. In R. Winkels (Ed.), *Legal Knowledge and Information Systems: JURIX 2010* (Frontiers in Artificial Intelligence and Applications, Vol. 223, pp. 159–162). IOS Press. [https://doi.org/10.3233/978-1-60750-682-9-159](https://doi.org/10.3233/978-1-60750-682-9-159)
- Pang, H., Han, J., Chen, J., Xiao, W., & Wang, B. (2026). Legal-R1: Agentic retrieval for evidence-based legal reasoning. arXiv:2610.18611v1. [Link](https://arxiv.org/abs/2610.18611)
- Prior, M., Hof, A., Wais, N., & Grabmair, M. (2025). Risks and limits of automatic consolidation of statutes. In *Proceedings of the Natural Legal Language Processing Workshop 2025* (pp. 396–407). Association for Computational Linguistics. [https://doi.org/10.18653/v1/2025.nllp-1.29](https://doi.org/10.18653/v1/2025.nllp-1.29)
- Prior, M., Schultz, A., & Grabmair, M. (2026). Asking for an old friend: Diagnosing and mitigating temporal failure modes in LLM-based statutory question answering. In *Proceedings of the International Conference on Artificial Intelligence and Law (ICAIL 2026)*. ACM. arXiv:2605.23497 [Link](https://arxiv.org/abs/2605.23497)
- Rashkin, H., Nikolaev, V., Lamm, M., Aroyo, L., Collins, M., Das, D., Petrov, S., Tomar, G. S., Turc, I., & Reitter, D. (2023). Measuring attribution in natural language generation models. *Computational Linguistics, 49*(4), 777–840. [https://doi.org/10.1162/coli_a_00486](https://doi.org/10.1162/coli_a_00486)
- Rasmussen, P., Paliychuk, P., Beauvais, T., Ryan, J., & Chalef, D. (2025). *Zep: A temporal knowledge graph architecture for agent memory* (arXiv:2501.13956). arXiv. [https://doi.org/10.48550/arXiv.2501.13956](https://doi.org/10.48550/arXiv.2501.13956)
- Sobhani, M. E., Sayeedi, M. F. A., Chowdhury, F. H., Arefeen, M. A., Sadeque, F., Bari, M. F., & Shatabda, S. (2026). *Time present and time past: Benchmarking large language models on temporally evolving document understanding* (arXiv:2608.08512v3). arXiv. [https://arxiv.org/abs/2608.08512](https://arxiv.org/abs/2608.08512)
- Stuhlmann, L., Mathitharan, K., Huwiler, D., Stockinger, K., & Fürst, J. (2026). VersionRAG: Version-aware retrieval-augmented generation for evolving documents. *Findings of EACL 2027*. arXiv:2510.08109v2. [Link](https://arxiv.org/abs/2510.08109)
- Sun, H., Cohen, W. W., & Salakhutdinov, R. (2022). ConditionalQA: A complex reading comprehension dataset with conditional answers. In *Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 3627–3637). Association for Computational Linguistics. [https://doi.org/10.18653/v1/2022.acl-long.253](https://doi.org/10.18653/v1/2022.acl-long.253)
- Wang, L., Jin, S., Shi, J., & Hsu, J. (2026). *Version- and scope-aware question answering over normative documents: A deployed system and an end-to-end evaluation at production scale* (arXiv:2609.18769). arXiv. [https://arxiv.org/abs/2609.18769](https://arxiv.org/abs/2609.18769)
- Xie, J., Zhang, K., Chen, J., Lou, R., & Su, Y. (2024). Adaptive chameleon or stubborn sloth: Revealing the behavior of large language models in knowledge conflicts. In *International Conference on Learning Representations (ICLR 2024)*. [https://proceedings.iclr.cc/paper_files/paper/2024/hash/99261adc8a6356b38bcf999bba9a26dc-Abstract-Conference.html](https://proceedings.iclr.cc/paper_files/paper/2024/hash/99261adc8a6356b38bcf999bba9a26dc-Abstract-Conference.html)
- Yao, Y., Hu, Y., Zhang, K., Su, Y., Ge, J., & Liu, Y. (2026). When the correct law still fails: A diagnostic benchmark for law-in-force retrieval in versioned legal RAG. In *Proceedings of the 15th International Joint Conference on Natural Language Processing and the 5th Conference of the Asia-Pacific Chapter of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 879–893). Association for Computational Linguistics. [https://aclanthology.org/2026.aacl-long.42/](https://aclanthology.org/2026.aacl-long.42/)
