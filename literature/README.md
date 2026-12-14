# Literature review: AmendRAG

This is the literature for the master's thesis on scope-aware reconstruction of amended requirements. It has 80 papers in 20 themes, numbered 01 to 80 in theme order.

Each paper has a folder named `NN-firstauthor-year-shortname`, where the year is the year used in the citation. The folder holds the paper as a PDF, `entry.md` (the entry below) and `entry.bib` (its BibTeX record). All records are collected in [`references.bib`](references.bib). The "Full text" column links to the source each PDF was downloaded from. The PDFs of 21, 29 and 60 are not in the repository, because they came through a university library subscription whose licence does not allow redistribution; use the link instead.

Last checked: 2026-12-14.

## How many papers

A planning pass recommended about 80 references, of which about 22 are core papers for the related-work chapter. Department guidelines for computer-science master's theses give lower numbers:

- TU Berlin's telecommunication networks group suggests 30 to 40 ([guide](https://www.tkn.tu-berlin.de/theses/info.shtml)).
- Linköping's computer science department asks for at least 10 peer-reviewed references and says good theses have many more ([guide](https://www.ida.liu.se/~chrke55/exjobb/writing.html)).
- OVGU Magdeburg's parallel computing group gives related work 5 to 10% of the thesis ([guide](https://parcio.ovgu.de/-p-178.html)).

This thesis cites more because it draws on four fields (retrieval, legal informatics, temporal data and provenance, evaluation statistics), and because it has five baselines and its own benchmark. The supervisor should confirm the target.

Suggested core papers: 01 to 14, 19, 23, 25, 26, 35, 50, 55 and 67.

## How each paper was checked

1. The landing page was opened in a headless browser (Playwright) to confirm title, authors, year and venue.
2. The PDF came from arXiv, the ACL Anthology, conference proceedings, an author or institutional repository, or the publisher. Three papers (21, 29 and 60) are publisher copies obtained through the University of Kaiserslautern library subscription; their entries say so.
3. The PDF was read. Every claim the thesis proposal makes about a paper was checked against it, and each number in an entry has a page or table reference.

Three papers had no accessible full text and were dropped: Palmirani and Vitali (2011) on Akoma Ntoso, Eastman et al. (2009), and Zhang and El-Gohary (2016).

## Findings that affect the thesis

VersionRAG (01) changed after the proposal cited it. Version 2 adds amended UK legislation and two new benchmarks, so the citation, the numbers and the positioning need updating.

DeepKnown (04) is the closest prior system. It extracts typed version and scope fields at ingest, links versions, cites each claim, abstains when evidence is missing, and evaluates on 200 questions with a paired bootstrap. It does not compose a rule from partial amendments, use a case anchor date, handle transitional rules or reversal, give conditional answers, or avoid manual review at indexing. The thesis contribution has to be stated against these points.

No agentic paper walks an amendment history. LegalSearch-R1 (13) runs date-filtered retrieval inside a ReAct agent, and Legal-R1 (14) covers current law only.

Three papers support the transitional-applicability case. Bae (12) gains 5.1 points in the affected years by modelling one transitional provision, and states that picking the version in force on the date "handles none of these". TALD-Bench (10) reports above 70% accuracy on new-law cases and below 25% on old-law cases. Arnold-Moore (22) met wording that depended on another Act's commencement in 1995.

The German drafting handbook (23, 4th edition, 2024) defines the operations used in amending instructions in Part D. Rn. 549 and 553 cover temporary changes that are later undone, which matches reversal. Rn. 567 and 568 cover transitional rules tied to a cut-off date.

Data the thesis can reuse:

- German: the 908 amendment pairs of Prior et al. (19) are not public, but the QuantLaw daily snapshots of German federal law they were built from are (BSD-3 licence). The questions of Prior et al. (03) include the German Building Code but carry no licence.
- With a clear licence: FiscalQA Pro (08, CC BY 4.0), DeepKnown's benchmark (04, CC BY 4.0), VersionQA-Legal (01, Open Government Licence) and the French consolidation set of Etcheverry et al. (20, Hugging Face).

Evaluation design:

- With under 200 questions, only large differences are detectable. Miller (75) puts the detectable difference at about 7 to 13 points for n = 198. The thesis should state this.
- Dror et al. (72) call the bootstrap weak for small test sets. Back the family-level bootstrap with clustered standard errors (75) or a permutation test.
- AIS (67), ALCE (68), RAGAS (69) and DPR's answer-string retrieval metric (43) do not check whether a cited passage is in force on the question date. A version-aware measure of provenance and retrieval is a contribution the thesis can claim.
- Evidence order changes results. Test of Time (49) scores 71.95% with sorted facts and 58.82% with shuffled facts, and Xie et al. (53) report shifts of more than 30 points. The ordered-evidence baseline needs a fixed ordering.

Claims in the proposal that the papers do not support (details in each entry under Checks):

- VersionRAG (01): the proposal describes version 1.
- SAT-Graph RAG (05): it does build a provision's state from component versions, and it was peer-reviewed at JURIX 2025.
- Bacellar (07): supersession is of whole documents, and the legal data is case law.
- TALD-Bench (10): it compares predecessor statutes with the Civil Code, not two versions of the Civil Code.
- Governatori et al. (26): the paper names four categories of modification, not three.
- LegalRuleML (29): the tutorial names validity and efficacy, not a separate application time.

## Paper list

| # | Paper | Year | Venue | Full text |
|---|---|---|---|---|
| | *Version- and time-aware RAG* | | | |
| [01](#01-versionrag-version-aware-retrieval-augmented-generation-for-evolving-documents) | VersionRAG: Version-Aware Retrieval-Augmented Generation for Evolving Documents | 2026 | Preprint | [link](https://arxiv.org/pdf/2510.08109v2) |
| [02](#02-timelyrag-semantic-temporal-hybrid-retrieval-for-time-critical-question-answering-in-overlapping-evolving-documents) | TimelyRAG: Semantic-Temporal Hybrid Retrieval for Time-Critical Question Answering in Overlapping-Evolving Documents | 2026 | Findings of the Association for Computational Linguistics: EMNLP 2026 | [link](https://arxiv.org/pdf/2609.11572v1) |
| [03](#03-asking-for-an-old-friend-diagnosing-and-mitigating-temporal-failure-modes-in-llm-based-statutory-question-answering) | Asking For An Old Friend: Diagnosing and Mitigating Temporal Failure Modes in LLM-based Statutory Question Answering | 2026 | ICAIL 2026 | [link](https://arxiv.org/pdf/2605.23497v2) |
| [04](#04-deepknown-version--and-scope-aware-question-answering-over-normative-documents-a-deployed-system-and-an-end-to-end-evaluation-at-production-scale) | DeepKnown: Version- and Scope-Aware Question Answering over Normative Documents: A Deployed System and an End-to-End Evaluation at Production Scale | 2026 | Preprint | [link](https://arxiv.org/pdf/2609.18769v1) |
| [05](#05-sat-graph-rag-an-ontology-driven-graph-rag-for-legal-norms-a-structural-temporal-and-deterministic-approach) | SAT-Graph RAG: An Ontology-Driven Graph RAG for Legal Norms: A Structural, Temporal, and Deterministic Approach | 2025 | ArXiv preprint | [link](https://arxiv.org/pdf/2505.00039v5) |
| [06](#06-sat-graph-api-deterministic-legal-agents-a-canonical-primitive-api-for-auditable-reasoning-over-temporal-knowledge-graphs) | SAT-Graph API: Deterministic Legal Agents: A Canonical Primitive API for Auditable Reasoning over Temporal Knowledge Graphs | 2026 | Preprint | [link](https://arxiv.org/pdf/2510.06002v3) |
| [07](#07-car-controlling-authority-retrieval-a-missing-retrieval-objective-for-authority-governed-knowledge) | CAR: Controlling Authority Retrieval: A Missing Retrieval Objective for Authority-Governed Knowledge | 2026 | Preprint | [link](https://arxiv.org/pdf/2604.14488v3) |
| | *Benchmarks: which version of a rule applies* | | | |
| [08](#08-fiscalqa-pro-temporal-misgrounding-in-legal-rag-a-versioned-corpus-benchmark-for-french-tax-law) | FiscalQA Pro: Temporal Misgrounding in Legal RAG: A Versioned-Corpus Benchmark for French Tax Law | 2026 | ICML 2026 Workshop on AI for Law | [link](https://arxiv.org/pdf/2608.09393v1) |
| [09](#09-tide-time-present-and-time-past-benchmarking-large-language-models-on-temporally-evolving-document-understanding) | TIDE: Time Present and Time Past: Benchmarking Large Language Models on Temporally Evolving Document Understanding | 2026 | Preprint | [link](https://arxiv.org/pdf/2608.08512v3) |
| [10](#10-tald-bench-when-do-llms-apply-the-wrong-law-diagnosing-llm-failures-in-temporal-legal-reasoning) | TALD-Bench: When Do LLMs Apply the Wrong Law? Diagnosing LLM Failures in Temporal Legal Reasoning | 2026 | Preprint | [link](https://arxiv.org/pdf/2608.14610v2) |
| [11](#11-lawinforce-ecfr-when-the-correct-law-still-fails-a-diagnostic-benchmark-for-law-in-force-retrieval-in-versioned-legal-rag) | LawInForce-eCFR: When the Correct Law Still Fails: A Diagnostic Benchmark for Law-in-Force Retrieval in Versioned Legal RAG | 2026 | Proceedings of IJCNLP-AACL 2026 | [link](https://aclanthology.org/2026.aacl-long.42.pdf) |
| [12](#12-lextemporis-grading-executable-legal-rules-against-independent-records-transitional-provisions-and-korean-sme-status) | LexTemporis: Grading Executable Legal Rules Against Independent Records: Transitional Provisions and Korean SME Status | 2026 | Preprint | [link](https://arxiv.org/pdf/2611.24055v1) |
| | *Agentic retrieval* | | | |
| [13](#13-legalsearch-r1-can-llms-time-travel-enhancing-temporal-consistency-in-legal-agentic-search-through-reinforcement-learning) | LegalSearch-R1: Can LLMs Time Travel? Enhancing Temporal Consistency in Legal Agentic Search through Reinforcement Learning | 2026 | Proceedings of the Natural Legal Language Processing Workshop 2026 | [link](https://arxiv.org/pdf/2605.25920v2) |
| [14](#14-legal-r1-agentic-retrieval-for-evidence-based-legal-reasoning) | Legal-R1: Agentic Retrieval for Evidence-Based Legal Reasoning | 2026 | Preprint | [link](https://arxiv.org/pdf/2610.18611v1) |
| [15](#15-react-synergizing-reasoning-and-acting-in-language-models) | ReAct: Synergizing Reasoning and Acting in Language Models | 2023 | ICLR 2023 | [link](https://arxiv.org/pdf/2210.03629v3) |
| [16](#16-ircot-interleaving-retrieval-with-chain-of-thought-reasoning-for-knowledge-intensive-multi-step-questions) | IRCoT: Interleaving Retrieval with Chain-of-Thought Reasoning for Knowledge-Intensive Multi-Step Questions | 2023 | Proceedings of the 61st Annual Meeting of the ACL | [link](https://aclanthology.org/2023.acl-long.557.pdf) |
| [17](#17-self-rag-learning-to-retrieve-generate-and-critique-through-self-reflection) | Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection | 2024 | ICLR 2024 | [link](https://proceedings.iclr.cc/paper_files/paper/2024/file/25f7be9694d7b32d5cc670927b8091e1-Paper-Conference.pdf) |
| [18](#18-agentic-rag-survey-agentic-retrieval-augmented-generation-a-survey-on-agentic-rag) | Agentic RAG survey: Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG | 2026 | Preprint | [link](https://arxiv.org/pdf/2501.09136v4) |
| | *Legal consolidation and German amendment drafting* | | | |
| [19](#19-prior-et-al-2025-risks-and-limits-of-automatic-consolidation-of-statutes) | Prior et al. 2025: Risks and Limits of Automatic Consolidation of Statutes | 2025 | Proceedings of the Natural Legal Language Processing Workshop 2025 | [link](https://aclanthology.org/2025.nllp-1.29.pdf) |
| [20](#20-etcheverry-et-al-2024-algorithm-for-automatic-legislative-text-consolidation) | Etcheverry et al. 2024: Algorithm for Automatic Legislative Text Consolidation | 2024 | Proceedings of the Natural Legal Language Processing Workshop 2024 | [link](https://aclanthology.org/2024.nllp-1.13.pdf) |
| [21](#21-ogawa-et-al-2008-automatic-consolidation-of-japanese-statutes-based-on-formalization-of-amendment-sentences) | Ogawa et al. 2008: Automatic Consolidation of Japanese Statutes Based on Formalization of Amendment Sentences | 2008 | New Frontiers in Artificial Intelligence: JSAI 2007 Conference and Wor… | [link](https://link.springer.com/content/pdf/10.1007/978-3-540-78197-4_34.pdf) |
| [22](#22-arnold-moore-1995-automatically-processing-amendments-to-legislation) | Arnold-Moore 1995: Automatically Processing Amendments to Legislation | 1995 | Proceedings of the 5th International Conference on Artificial Intellig… | [link](https://dl.acm.org/doi/pdf/10.1145/222092.222264) |
| [23](#23-bmj-2024-handbuch-der-rechtsförmlichkeit-4th-edition) | BMJ 2024: Handbuch der Rechtsförmlichkeit (4th edition) | 2024 | Official handbook, BMJV (Bundesanzeiger) | [link](https://www.bmjv.de/SharedDocs/Downloads/DE/Fachpublikationen/HdR_2024.pdf?__blob=publicationFile&v=4) |
| [24](#24-coupette-et-al-2021-measuring-law-over-time-a-network-analytical-framework-with-an-application-to-statutes-and-regulations-in-the-united-states-and-germany) | Coupette et al. 2021: Measuring Law Over Time: A Network Analytical Framework with an Application to Statutes and Regulations in the United States and Germany | 2021 | Frontiers in Physics | [link](https://www.frontiersin.org/journals/physics/articles/10.3389/fphy.2021.658463/pdf) |
| | *Models of legal change and time* | | | |
| [25](#25-temporal-dimensions-temporal-dimensions-in-rules-modelling) | Temporal dimensions: Temporal Dimensions in Rules Modelling | 2010 | Legal Knowledge and Information Systems: JURIX 2010 | [link](http://www.governatori.net/papers/2010/jurix2010dimensions.pdf) |
| [26](#26-norm-modifications-norm-modifications-in-defeasible-logic) | Norm modifications: Norm Modifications in Defeasible Logic | 2005 | Legal Knowledge and Information Systems: JURIX 2005 | [link](https://jurix.nl/pdf/j05-03.pdf) |
| [27](#27-abrogation-and-annulment-changing-legal-systems-legal-abrogations-and-annulments-in-defeasible-logic) | Abrogation and annulment: Changing Legal Systems: Legal Abrogations and Annulments in Defeasible Logic | 2010 | Logic Journal of the IGPL 18 | [link](http://www.governatori.net/papers/2010/igpl10normchange.pdf) |
| [28](#28-temporal-xml-norms-temporal-modelling-and-management-of-normative-documents-in-xml-format) | Temporal XML norms: Temporal Modelling and Management of Normative Documents in XML Format | 2005 | Data & Knowledge Engineering 54 | [link](https://www-db.disi.unibo.it/people/fgrandi/papers/DKE-TNorm.pdf) |
| [29](#29-legalruleml-from-metamodel-to-use-cases) | LegalRuleML: From Metamodel to Use Cases | 2013 | RuleML 2013, LNCS 8035 | [link](https://link.springer.com/content/pdf/10.1007/978-3-642-39617-5_4.pdf) |
| [30](#30-executable-governance-p2t-executable-governance-for-ai-translating-policies-into-rules-using-llms) | Executable governance (P2T): Executable Governance for AI: Translating Policies into Rules Using LLMs | 2025 | Preprint | [link](https://arxiv.org/pdf/2512.04408v1) |
| | *Temporal data and provenance* | | | |
| [31](#31-allen-intervals-maintaining-knowledge-about-temporal-intervals) | Allen intervals: Maintaining knowledge about temporal intervals | 1983 | Communications of the ACM 26 | [link](https://dl.acm.org/doi/pdf/10.1145/182.358434) |
| [32](#32-temporal-glossary-the-consensus-glossary-of-temporal-database-concepts--february-1998-version) | Temporal glossary: The consensus glossary of temporal database concepts — February 1998 version | 1998 | Temporal Databases: Research and Practice, LNCS 1399 | [link](https://www2.cs.arizona.edu/~rts/pubs/LNCS1399.pdf) |
| [33](#33-why-and-where-provenance-why-and-where-a-characterization-of-data-provenance) | Why and where provenance: Why and Where: A Characterization of Data Provenance | 2001 | Database Theory — ICDT 2001 | [link](https://homepages.inf.ed.ac.uk/opb/papers/ICDT2001.pdf) |
| [34](#34-prov-o-prov-o-the-prov-ontology) | PROV-O: PROV-O: The PROV Ontology | 2013 | W3C Recommendation | [link](https://www.w3.org/TR/2013/REC-prov-o-20130430/) |
| | *Neuro-symbolic methods and rules as code* | | | |
| [35](#35-logic-lm-empowering-large-language-models-with-symbolic-solvers-for-faithful-logical-reasoning) | Logic-LM: Empowering Large Language Models with Symbolic Solvers for Faithful Logical Reasoning | 2023 | Findings of the Association for Computational Linguistics: EMNLP 2023 | [link](https://aclanthology.org/2023.findings-emnlp.248.pdf) |
| [36](#36-catala-a-programming-language-for-the-law) | Catala: A Programming Language for the Law | 2021 | Proceedings of the ACM on Programming Languages 5 | [link](https://arxiv.org/pdf/2103.03198v2) |
| | *Temporal memory and knowledge graphs (contrast)* | | | |
| [37](#37-rasmussen-et-al-2025-zep-a-temporal-knowledge-graph-architecture-for-agent-memory) | Rasmussen et al. 2025: Zep: A Temporal Knowledge Graph Architecture for Agent Memory | 2025 | Preprint | [link](https://arxiv.org/pdf/2501.13956v1) |
| [38](#38-liao-et-al-2026-from-retrieval-to-reconstruction-constructing-evolvable-cognitive-memory-for-long-term-dialogue) | Liao et al. 2026: From Retrieval to Reconstruction: Constructing Evolvable Cognitive Memory for Long-Term Dialogue | 2026 | Proceedings of the 2026 Conference on Empirical Methods in Natural Lan… | [link](https://aclanthology.org/2026.emnlp-main.1014.pdf) |
| | *Foundations: LLMs and RAG* | | | |
| [39](#39-rag-retrieval-augmented-generation-for-knowledge-intensive-nlp-tasks) | RAG: Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks | 2020 | Advances in Neural Information Processing Systems 33 | [link](https://proceedings.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf) |
| [40](#40-rag-survey-retrieval-augmented-generation-for-large-language-models-a-survey) | RAG survey: Retrieval-Augmented Generation for Large Language Models: A Survey | 2024 | Preprint | [link](https://arxiv.org/pdf/2312.10997v5) |
| [41](#41-hallucination-survey-a-survey-on-hallucination-in-large-language-models-principles-taxonomy-challenges-and-open-questions) | Hallucination survey: A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions | 2025 | ACM Transactions on Information Systems 43 | [link](https://arxiv.org/pdf/2311.05232v2) |
| | *Sparse, dense and hybrid retrieval* | | | |
| [42](#42-bm25-the-probabilistic-relevance-framework-bm25-and-beyond) | BM25: The Probabilistic Relevance Framework: BM25 and Beyond | 2009 | Foundations and Trends in Information Retrieval 3 | [link](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf) |
| [43](#43-dpr-dense-passage-retrieval-for-open-domain-question-answering) | DPR: Dense Passage Retrieval for Open-Domain Question Answering | 2020 | Proceedings of the 2020 Conference on Empirical Methods in Natural Lan… | [link](https://aclanthology.org/2020.emnlp-main.550.pdf) |
| [44](#44-rrf-reciprocal-rank-fusion-outperforms-condorcet-and-individual-rank-learning-methods) | RRF: Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods | 2009 | Proceedings of the 32nd International ACM SIGIR Conference on Research… | [link](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf) |
| [45](#45-bge-m3-m3-embedding-multi-linguality-multi-functionality-multi-granularity-text-embeddings-through-self-knowledge-distillation) | BGE-M3: M3-Embedding: Multi-Linguality, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation | 2024 | Findings of the Association for Computational Linguistics: ACL 2024 | [link](https://arxiv.org/pdf/2402.03216v5) |
| | *Temporal QA and temporal reasoning* | | | |
| [46](#46-timeqa-a-dataset-for-answering-time-sensitive-questions) | TimeQA: A Dataset for Answering Time-Sensitive Questions | 2021 | NeurIPS 2021 Track on Datasets and Benchmarks | [link](https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/file/1f0e3dad99908345f7439f8ffabdffc4-Paper-round2.pdf) |
| [47](#47-situatedqa-incorporating-extra-linguistic-contexts-into-qa) | SituatedQA: Incorporating Extra-Linguistic Contexts into QA | 2021 | Proceedings of the 2021 Conference on Empirical Methods in Natural Lan… | [link](https://aclanthology.org/2021.emnlp-main.586.pdf) |
| [48](#48-time-aware-lms-time-aware-language-models-as-temporal-knowledge-bases) | Time-aware LMs: Time-Aware Language Models as Temporal Knowledge Bases | 2022 | Transactions of the Association for Computational Linguistics | [link](https://aclanthology.org/2022.tacl-1.15.pdf) |
| [49](#49-test-of-time-a-benchmark-for-evaluating-llms-on-temporal-reasoning) | Test of Time: A Benchmark for Evaluating LLMs on Temporal Reasoning | 2025 | International Conference on Learning Representations | [link](https://proceedings.iclr.cc/paper_files/paper/2025/file/eb7295a8bc613b375726659c2ecd6f14-Paper-Conference.pdf) |
| | *Conditional answers and abstention* | | | |
| [50](#50-conditionalqa-a-complex-reading-comprehension-dataset-with-conditional-answers) | ConditionalQA: A Complex Reading Comprehension Dataset with Conditional Answers | 2022 | Proceedings of the 60th Annual Meeting of the Association for Computat… | [link](https://aclanthology.org/2022.acl-long.253.pdf) |
| [51](#51-abstention-survey-know-your-limits-a-survey-of-abstention-in-large-language-models) | Abstention survey: Know Your Limits: A Survey of Abstention in Large Language Models | 2025 | Transactions of the Association for Computational Linguistics | [link](https://aclanthology.org/2025.tacl-1.26.pdf) |
| | *Knowledge conflicts and outdated context* | | | |
| [52](#52-entity-based-knowledge-conflicts-entity-based-knowledge-conflicts-in-question-answering) | Entity-based knowledge conflicts: Entity-Based Knowledge Conflicts in Question Answering | 2021 | Proceedings of the 2021 Conference on Empirical Methods in Natural Lan… | [link](https://aclanthology.org/2021.emnlp-main.565.pdf) |
| [53](#53-adaptive-chameleon-or-stubborn-sloth-revealing-the-behavior-of-large-language-models-in-knowledge-conflicts) | Adaptive chameleon or stubborn sloth: Revealing the Behavior of Large Language Models in Knowledge Conflicts | 2024 | International Conference on Learning Representations | [link](https://proceedings.iclr.cc/paper_files/paper/2024/file/99261adc8a6356b38bcf999bba9a26dc-Paper-Conference.pdf) |
| [54](#54-knowledge-conflicts-survey-knowledge-conflicts-for-llms-a-survey) | Knowledge conflicts survey: Knowledge Conflicts for LLMs: A Survey | 2024 | Proceedings of the 2024 Conference on Empirical Methods in Natural Lan… | [link](https://aclanthology.org/2024.emnlp-main.486.pdf) |
| | *Long-context LLMs vs. RAG* | | | |
| [55](#55-lost-in-the-middle-how-language-models-use-long-contexts) | Lost in the Middle: How Language Models Use Long Contexts | 2024 | Transactions of the Association for Computational Linguistics | [link](https://aclanthology.org/2024.tacl-1.9.pdf) |
| [56](#56-self-route-retrieval-augmented-generation-or-long-context-llms-a-comprehensive-study-and-hybrid-approach) | Self-Route: Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach | 2024 | Proceedings of the 2024 Conference on Empirical Methods in Natural Lan… | [link](https://aclanthology.org/2024.emnlp-industry.66.pdf) |
| [57](#57-loft-scalable-and-more-realistic-long-context-evaluation-arxiv-title-can-long-context-language-models-subsume-retrieval-rag-sql-and-more) | LOFT: Scalable and More Realistic Long-Context Evaluation (arXiv title: Can Long-Context Language Models Subsume Retrieval, RAG, SQL, and More?) | 2025 | Findings of the Association for Computational Linguistics: NAACL 2025 | [link](https://aclanthology.org/2025.findings-naacl.374.pdf) |
| | *LLM information extraction and structured output* | | | |
| [58](#58-generative-ie-survey-large-language-models-for-generative-information-extraction-a-survey) | Generative IE survey: Large Language Models for Generative Information Extraction: A Survey | 2024 | Frontiers of Computer Science 18 | [link](https://arxiv.org/pdf/2312.17617v3) |
| [59](#59-guided-generation-outlines-efficient-guided-generation-for-large-language-models) | Guided generation (Outlines): Efficient Guided Generation for Large Language Models | 2023 | Preprint | [link](https://arxiv.org/pdf/2307.09702v4) |
| [60](#60-heideltime-multilingual-and-cross-domain-temporal-tagging) | HeidelTime: Multilingual and Cross-Domain Temporal Tagging | 2013 | Language Resources and Evaluation 47 | [link](https://link.springer.com/content/pdf/10.1007/s10579-012-9179-y.pdf) |
| | *Legal NLP and legal QA* | | | |
| [61](#61-legal-nlp-survey-natural-language-processing-in-the-legal-domain) | Legal NLP survey: Natural Language Processing in the Legal Domain | 2026 | Preprint | [link](https://arxiv.org/pdf/2302.12039v2) |
| [62](#62-legalbench-a-collaboratively-built-benchmark-for-measuring-legal-reasoning-in-large-language-models) | LegalBench: A Collaboratively Built Benchmark for Measuring Legal Reasoning in Large Language Models | 2023 | Advances in Neural Information Processing Systems 36 | [link](https://arxiv.org/pdf/2308.11462v1) |
| [63](#63-legal-rag-hallucinations-hallucination-free-assessing-the-reliability-of-leading-ai-legal-research-tools) | Legal RAG hallucinations: Hallucination-Free? Assessing the Reliability of Leading AI Legal Research Tools | 2025 | Journal of Empirical Legal Studies 22 | [link](https://arxiv.org/pdf/2405.20362v1) |
| [64](#64-gerlayqa-answering-legal-questions-from-laymen-in-german-civil-law-system) | GerLayQA: Answering legal questions from laymen in German civil law system | 2024 | Proceedings of the 18th Conference of the European Chapter of the Asso… | [link](https://aclanthology.org/2024.eacl-long.122.pdf) |
| [65](#65-open-legal-data-towards-an-open-platform-for-legal-information) | Open Legal Data: Towards an Open Platform for Legal Information | 2020 | Proceedings of the ACM/IEEE Joint Conference on Digital Libraries in 2… | [link](https://arxiv.org/pdf/2005.13342v1) |
| | *Building-code and regulatory compliance checking* | | | |
| [66](#66-building-code-review-automatic-building-code-review-a-case-study) | Building code review: Automatic Building Code Review: A Case Study | 2025 | Preprint | [link](https://arxiv.org/pdf/2510.02634v1) |
| | *Attribution evaluation and LLM-as-judge* | | | |
| [67](#67-ais-measuring-attribution-in-natural-language-generation-models) | AIS: Measuring Attribution in Natural Language Generation Models | 2023 | Computational Linguistics 49 | [link](https://aclanthology.org/2023.cl-4.2.pdf) |
| [68](#68-alce-enabling-large-language-models-to-generate-text-with-citations) | ALCE: Enabling Large Language Models to Generate Text with Citations | 2023 | Proceedings of the 2023 Conference on Empirical Methods in Natural Lan… | [link](https://aclanthology.org/2023.emnlp-main.398.pdf) |
| [69](#69-ragas-automated-evaluation-of-retrieval-augmented-generation) | RAGAS: Automated Evaluation of Retrieval Augmented Generation | 2024 | Proceedings of the 18th Conference of the European Chapter of the Asso… | [link](https://aclanthology.org/2024.eacl-demo.16.pdf) |
| [70](#70-llm-as-a-judge-judging-llm-as-a-judge-with-mt-bench-and-chatbot-arena) | LLM-as-a-judge: Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena | 2023 | Advances in Neural Information Processing Systems 36 | [link](https://proceedings.neurips.cc/paper_files/paper/2023/file/91f18a1287b398d378ef22505bf41832-Paper-Datasets_and_Benchmarks.pdf) |
| [71](#71-judge-bench-llms-instead-of-human-judges-a-large-scale-empirical-study-across-20-nlp-evaluation-tasks) | Judge-Bench: LLMs instead of Human Judges? A Large Scale Empirical Study across 20 NLP Evaluation Tasks | 2025 | Proceedings of the 63rd Annual Meeting of the Association for Computat… | [link](https://aclanthology.org/2025.acl-short.20.pdf) |
| | *Significance, power and annotator agreement* | | | |
| [72](#72-hitchhikers-guide-the-hitchhikers-guide-to-testing-statistical-significance-in-natural-language-processing) | Hitchhiker's guide: The Hitchhiker's Guide to Testing Statistical Significance in Natural Language Processing | 2018 | Proceedings of the 56th Annual Meeting of the Association for Computat… | [link](https://aclanthology.org/P18-1128.pdf) |
| [73](#73-paired-bootstrap-statistical-significance-tests-for-machine-translation-evaluation) | Paired bootstrap: Statistical Significance Tests for Machine Translation Evaluation | 2004 | Proceedings of the 2004 Conference on Empirical Methods in Natural Lan… | [link](https://aclanthology.org/W04-3250.pdf) |
| [74](#74-statistical-power-with-little-power-comes-great-responsibility) | Statistical power: With Little Power Comes Great Responsibility | 2020 | Proceedings of the 2020 Conference on Empirical Methods in Natural Lan… | [link](https://aclanthology.org/2020.emnlp-main.745.pdf) |
| [75](#75-error-bars-for-evals-adding-error-bars-to-evals-a-statistical-approach-to-language-model-evaluations) | Error bars for evals: Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations | 2024 | Preprint | [link](https://arxiv.org/pdf/2411.00640v1) |
| [76](#76-inter-coder-agreement-survey-article-inter-coder-agreement-for-computational-linguistics) | Inter-coder agreement: Survey Article: Inter-Coder Agreement for Computational Linguistics | 2008 | Computational Linguistics 34 | [link](https://aclanthology.org/J08-4004.pdf) |
| [77](#77-krippendorffs-alpha-computing-krippendorffs-alpha-reliability) | Krippendorff's alpha: Computing Krippendorff's Alpha-Reliability | 2011 | University of Pennsylvania ScholarlyCommons | [link](https://repository.upenn.edu/bitstreams/0421f871-f005-4322-b06a-a66bec328e3b/download) |
| | *Synthetic benchmarks and data contamination* | | | |
| [78](#78-synthetic-data-survey-on-llms-driven-synthetic-data-generation-curation-and-evaluation-a-survey) | Synthetic data survey: On LLMs-Driven Synthetic Data Generation, Curation, and Evaluation: A Survey | 2024 | Findings of the Association for Computational Linguistics: ACL 2024 | [link](https://aclanthology.org/2024.findings-acl.658.pdf) |
| [79](#79-contamination-position-paper-nlp-evaluation-in-trouble-on-the-need-to-measure-llm-data-contamination-for-each-benchmark) | Contamination position paper: NLP Evaluation in trouble: On the Need to Measure LLM Data Contamination for each Benchmark | 2023 | Findings of the Association for Computational Linguistics: EMNLP 2023 | [link](https://aclanthology.org/2023.findings-emnlp.722.pdf) |
| [80](#80-datasheets-datasheets-for-datasets) | Datasheets: Datasheets for Datasets | 2021 | Communications of the ACM 64 | [link](https://arxiv.org/pdf/1803.09010v8) |

---

# Version- and time-aware RAG

## 01. VersionRAG: Version-Aware Retrieval-Augmented Generation for Evolving Documents

| Field | Value |
|---|---|
| Authors | Linus Stuhlmann, Kajaluxan Mathitharan, Daniel Huwiler, Kurt Stockinger, Jonathan Fürst |
| Year | 2026 (v2; v1 was 2025) |
| Venue | Preprint (arXiv); accepted to Findings of EACL 2027 per the arXiv comment |
| Theme | Version- and time-aware RAG |
| Type | Preprint (accepted conference paper) |
| Landing page | <https://arxiv.org/abs/2510.08109>: checked 2026-12-13 with Playwright: HTTP 200, title matches. v2 has five authors, while the proposal cites three (v1). |
| Downloaded from | <https://arxiv.org/pdf/2510.08109v2> and <https://arxiv.org/pdf/2510.08109v1> |
| File | `01-stuhlmann-2026-versionrag/versionrag-v2.pdf` (28 pages); `versionrag-v1.pdf` (25 pages, the version the proposal cites) |
| Code / data | <https://github.com/jofulab/versionrag> (loads); <https://huggingface.co/VersionRAG> (loads). The legal data is Crown copyright, released under the Open Government Licence v3.0. |
| Cite as | Stuhlmann, L., Mathitharan, K., Huwiler, D., Stockinger, K., & Fürst, J. (2026). VersionRAG: Version-aware retrieval-augmented generation for evolving documents. *Findings of EACL 2027*. arXiv:2510.08109v2. |

### Summary

Standard RAG confuses versions: the version number in a question barely affects embedding similarity, so all versions come back with similar scores. It also misses *implicit* changes, facts such as "added in version X" that appear in no single document (pp. 1–2).

VersionRAG builds a hierarchical graph of categories, documents, versions, content and change nodes, with NEXT edges in version order. Change nodes come from changelogs or from diffing consecutive versions with an LLM. Queries are routed by intent: content (a vector search filtered to the resolved version), version listing, or change (a graph lookup) (Sections 3–4).

Results:
- Software: 84.2–94.4% on VersionQA-Software (869 questions), against 34.3–57.6% for naive RAG (Table 1).
- Legal: 67.6–74.8% on VersionQA-Legal (547 questions over 355 point-in-time versions of five UK Acts), against 20.7–26.0% for naive RAG (Table 5).
- Ablation: a graph-free metadata filter scores about the same as the graph without change nodes (85.5% against 86.1%, p = 0.48). The gain comes from version-aware filtering. The change layer adds +13.6 points on explicit-change and +28.3 on implicit-change questions (Table 2).

### Relevance to AmendRAG

- This is baseline B2, and the gap still holds. VersionRAG selects a *version*, under one total order and one constraint axis. Its limitations section leaves "in-force-date semantics" for statutes as future work (p. 10). It has no applicability scopes and no case anchor date, so it cannot represent co-existing regimes.
- VersionQA-Legal fits the snapshot condition. Its versions are consolidated snapshots taken along the in-force date axis (Appendix E.2), which is the thesis's *snapshot* condition (H2). It is redistributable, so it can serve as a ready-made snapshot dataset and as the B2 sanity check.
- Support for H2. The metadata-filter result suggests that, once versions are filtered correctly, extra structure adds little for point-in-time lookups.
- Free change events. In 9 of 10 sampled legal implicit-change items, an earlier version carries an amendment annotation such as "inserted (1.10.2012)" (p. 6). legislation.gov.uk's annotations are therefore a source of explicit change events at no extraction cost.
- Agentic variant. The authors call agentic RAG orthogonal: an agent "still sees conflicting versions", so VersionRAG "can serve as a version-consistent back-end" (pp. 2–3). They also note that pipeline extraction errors "persist in the graph until reindexing rather than being corrected at query time" (p. 10). That argues for some reasoning at question time.

### Checks

The proposal cites v1 (Huwiler, Stockinger & Fürst, 2025). v2 (27 Nov 2026) is substantially different:

| Point | Proposal (from v1) | v2 (current) |
|---|---|---|
| Authors | Huwiler, Stockinger, Fürst | Stuhlmann, Mathitharan, Huwiler, Stockinger, Fürst |
| Benchmark | VersionQA, 100 questions over 34 technical documents | VersionQA-Software (869 q) and VersionQA-Legal (547 q, amended UK legislation) |
| Headline result | 90% against 58% for naive RAG | Up to 94.4% (software); 67.6–74.8% (legal) |
| Domain | "Built for versioned technical documentation" | Software *and* amended UK legislation |

What this means for the proposal:
- The proposal's claim that amendment semantics are "outside its scope" no longer holds.
- Section 6.2 checks the B2 reproduction "on VersionQA"; it needs to say which of the two datasets.
- v2 scores answers with an LLM judge (gpt-5.4), checked afterwards with an NLI metric and a 306-answer human audit (Section 6.7). The proposal prefers deterministic key-field scoring.

---

## 02. TimelyRAG: Semantic-Temporal Hybrid Retrieval for Time-Critical Question Answering in Overlapping-Evolving Documents

| Field | Value |
|---|---|
| Authors | Youngeun Nam, Joeun Kim, Hwanjun Song, Susik Yoon, Jae-Gil Lee, Byung Suk Lee |
| Year | 2026 |
| Venue | Findings of the Association for Computational Linguistics: EMNLP 2026, pp. 8414–8430 (ACL Anthology 2026.findings-emnlp.398); also arXiv:2609.11572v1 |
| Theme | Version- and time-aware RAG |
| Type | peer-reviewed paper (with synthetic benchmark) |
| Landing page | <https://arxiv.org/abs/2609.11572>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Published version: <https://aclanthology.org/2026.findings-emnlp.398/> (HTTP 200, same title and six authors, DOI 10.18653/2026.findings-emnlp.398 as given in the page metadata) |
| Downloaded from | <https://arxiv.org/pdf/2609.11572v1> |
| File | `02-nam-2026-timelyrag/timelyrag.pdf` (17 pages) |
| Code / data | <https://github.com/kaist-dmlab/TimelyRAG> (opened 2026-12-13): code plus `datasets.zip` and `TimelyQABench_datasets.py`; README lists four domains with 30,000 documents and 3,000 queries each. No LICENSE file in the repo, although the paper's Ethics Statement (p. 10) says resources are released "under a permissive open-source license". Data are Korean and LLM-generated. |
| Cite as | Nam, Y., Kim, J., Song, H., Yoon, S., Lee, J.-G., & Lee, B. S. (2026). TimelyRAG: Semantic-temporal hybrid retrieval for time-critical question answering in overlapping-evolving documents. In *Findings of the Association for Computational Linguistics: EMNLP 2026* (pp. 8414–8430). Association for Computational Linguistics. https://aclanthology.org/2026.findings-emnlp.398/ |

### Summary

The paper separates "disjoint-evolving" corpora (independent snapshots) from "overlapping-evolving" corpora, where amendments change a few clauses and keep most text (pp. 1–2). TimelyRAG is a retriever-agnostic two-stage reranker: a base retriever returns top-N candidates, then each candidate is rescored as (1−α(Q))·semantic + α(Q)·temporal compatibility, where temporal distance is zero when the query's event time falls inside a clause's validity interval (Eqs. 2–6, pp. 3–4). The authors also build TimelyQABench: 12,000 synthetic Korean QA instances (3,000 per domain: law, university, company policy, terms of service) generated with Llama-3.3-70B and filtered by three LLM validators (pp. 5–6). Gains are consistent but absolute scores stay low, e.g. BM25 nDCG@10 on University rises from .197 to .246 and BGE-Gemma2 on Terms of Service from .068 to .088 (+28.6%, Table 4, p. 7); averaged over domains, BM25 nDCG@5 goes from 0.2087 to 0.2821, against an oracle temporal filter at 0.3323 (Table 5, p. 8).

### Relevance to AmendRAG

- Positioning and a possible baseline idea: it is the clearest example of "rank versions by temporal fit" in amended corpora. Its "Legacy Exception Rules" category (older rules still valid for an older cohort) is close to the thesis's transitional applicability.
- What it leaves open: it ranks whole document versions and never builds the rule state that applies to a case. It has no change events, no reversal handling, no abstention or conditional answers, and its benchmark is synthetic, Korean and judged by LLMs. Its own Limitations section names complex temporal logic and real versioned corpora as future work, which the thesis addresses directly.

### Checks

- "Reranks candidates by clause-level temporal compatibility in amended corpora": confirmed (Sec. 3.1–3.3, pp. 3–4). The temporal score uses clause validity intervals (DET), but the ranked unit is a document version.
- "Its synthetic benchmark includes legacy rules that stay valid for older cases": confirmed. "Legacy Exception Rules" is one of six query categories, e.g. "Students enrolled before 2021 follow the old graduation rules" (Table 1, p. 6; p. 5).
- "Ranks documents and does not build a rule state": confirmed. It is a reranker; the top-k documents are passed to Llama-3.3-70B, with GPT-5 as a pairwise judge (p. 7). No consolidation or state construction is described.
- "The authors name complex temporal logic and real corpora as future work": confirmed (Limitations, p. 10: "extending it to model complex temporal logic, causal relations, and multi-event dependencies remains future work"; "Extending it with real-world versioned corpora is an important future direction").
- Citation: venue "Findings of EMNLP 2026" is correct (ACL Anthology). The arXiv comment does not mention the venue. The file is arXiv v1; the Anthology PDF (pp. 8414–8430) is the version of record and has the same page count. The GitHub README title says "with Evolving Documents" instead of "in Overlapping-Evolving Documents". Human validation covered only 50 sampled queries (Table 13, p. 14).

---

## 03. Asking For An Old Friend: Diagnosing and Mitigating Temporal Failure Modes in LLM-based Statutory Question Answering

| Field | Value |
|---|---|
| Authors | Max Prior, Andreas Schultz, Matthias Grabmair |
| Year | 2026 |
| Venue | ICAIL 2026 (International Conference on Artificial Intelligence and Law, June 8–12, Singapore, ACM), per the PDF running header and the arXiv comment ("Accepted as full paper at ICAIL 2026. Nominated for the Best Paper Award") |
| Theme | Version- and time-aware RAG |
| Type | peer-reviewed paper (with benchmark) |
| Landing page | <https://arxiv.org/abs/2605.23497>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. v1 22 May 2026; v2 25 Sep 2026 |
| Downloaded from | <https://arxiv.org/pdf/2605.23497v2> |
| File | `03-prior-2026-asking-old-friend/asking-old-friend.pdf` (10 pages) |
| Code / data | <https://github.com/TUMLegalTech/temporal_bias> (opened 2026-12-13): `qa_set.xlsx` (the 312 QA pairs) and `Prompts/`. No LICENSE file and no licence in the sidebar, so reuse terms are unclear. The README says BauGB rows 19–35 duplicate rows 2–18 and that removing them leaves 295 distinct questions. Statute versions are not included; they come from buzer.de, a private site of unofficial consolidated versions. |
| Cite as | Prior, M., Schultz, A., & Grabmair, M. (2026). Asking for an old friend: Diagnosing and mitigating temporal failure modes in LLM-based statutory question answering. In *Proceedings of the International Conference on Artificial Intelligence and Law (ICAIL 2026)*. ACM. arXiv:2605.23497 |

### Summary

The paper studies two failure modes in German statutory QA: post-cutoff staleness and recency bias (p. 1). The authors built 312 questions (115 post-cutoff amendment, 113 pre-amendment, 84 multi-provision pre-amendment). Gemini 3 Pro Preview generated them from consolidated historical versions of six federal statutes taken from buzer.de (BGB, StPO, AO, EStG, BauGB, HGB). Legal experts (two senior law students and one qualified lawyer) accepted 312 of 697 generated pairs (pp. 3, 5). Two RAG variants (RAG-kNN and RAG-ToC) extract an "as-of" date from the question with a regex and filter to paragraph versions valid on that date (p. 6). Scoring uses Gemini 3 Flash as an LLM judge, validated against an expert on 192 answers (κ = 0.751, p. 8). On post-cutoff questions, both RAG variants score 0.78–0.88 against 0.08–0.11 for vanilla Claude Sonnet 3.7 on reasoning and version application (p. 6, Fig. 4). On multi-provision questions, the drop is significant only for ChatGPT-5.2 with RAG-kNN (0.73 → 0.60, p = 0.048; p. 8).

### Relevance to AmendRAG

- Directly relevant: German federal law (including the BauGB), fact-date anchoring, and a date-filtered RAG that matches the thesis's "date-filtered RAG" baseline. Its 312 questions are a candidate source of natural German items, but there is no licence and the statute texts are not included.
- What it leaves open: it relies on third-party consolidated versions and one regex-extracted date per question. It does not extract change events, handle transitional provisions or several anchor dates, or answer date-less questions conditionally. Its multi-provision result (some provisions old, some current) is the case the thesis's reconstruction targets.

### Checks

- "Extracts the fact date from the question and filters to the statute version valid on that date": confirmed (p. 6, Fig. 3: a regex extracts the as-of date and filters to paragraph versions valid in that period; an LLM identifies the statute). Removing the filter caused a "substantial drop" (p. 8, ablation on a subset, no numbers given).
- "Tested on 312 expert-validated German questions": confirmed (pp. 1, 5). The questions are LLM-generated and expert-filtered (312 of 697). The paper reports 39 near-duplicate pairs (p. 5); the repository README reports 17 exact duplicate rows (295 distinct).
- "Needs consolidated historical versions and assumes one date selects the regime": the first part is confirmed (p. 3: "we required historical, time-stamped consolidated versions", from buzer.de, because Germany has no official machine-readable historical consolidation). The second part is our inference from the design (one regex date filters all provisions), not a limitation the authors state.
- "The authors report a reasoning ceiling when provisions changed at different times": confirmed (p. 10: "a reasoning ceiling when models must synthesize multiple historical provisions that changed asynchronously"; also p. 8). They call the gap "modest", and it is statistically significant for only one model–method pair.
- Citation: authors and title match. No ACM DOI was found as of 2026-12-13. The judge is an LLM, which matters for comparisons (paper 08 criticises this).

---

## 04. DeepKnown: Version- and Scope-Aware Question Answering over Normative Documents: A Deployed System and an End-to-End Evaluation at Production Scale

| Field | Value |
|---|---|
| Authors | Liuyin Wang, Shuaipeng Jin, Jiwei Shi, Jensen Hsu (Beijing Caizhi Technology Co., Ltd.; Hsu also dknownAI) |
| Year | 2026 |
| Venue | preprint (arXiv). The PDF uses the AAAI template with a "Copyright © 2027, AAAI" line, but neither the PDF nor the arXiv comment ("9 pages, 1 figure, 3 tables") states an acceptance |
| Theme | Version- and time-aware RAG |
| Type | preprint (deployed system + benchmark) |
| Landing page | <https://arxiv.org/abs/2609.18769>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match (v1, 16 Sep 2026) |
| Downloaded from | <https://arxiv.org/pdf/2609.18769v1> |
| File | `04-wang-2026-deepknown/deepknown.pdf` (9 pages) |
| Code / data | <https://github.com/ASI2030/normative-qa-benchmark> (opened 2026-12-13): the 460-question Chinese benchmark (`data/questions.json`), the 200-question subset, per-question answers, scores and judge rationales for both systems, and the scripts `make_subset.py` and `reproduce_200.py`. Licence per README: question set and records CC BY 4.0, scripts MIT. The ~73,000-document corpus and the DeepKnown system are not released; DeepKnown is a commercial service (<https://yun.dknowc.cn/wlcb/dknowc-chat/>). |
| Cite as | Wang, L., Jin, S., Shi, J., & Hsu, J. (2026). *Version- and scope-aware question answering over normative documents: A deployed system and an end-to-end evaluation at production scale* (arXiv:2609.18769). arXiv. https://arxiv.org/abs/2609.18769 |

### Summary

The paper describes DeepKnown, a commercial QA system for Chinese normative documents (notices, implementing measures, service catalogues, fee schedules). It adds a "governance layer" between retrieval and generation (pp. 1–2). At ingestion, a model-assisted and human-reviewed step extracts typed fields: issuer, document number, promulgation and effective dates, type, version lineage, and scope along geography, time and regulated subject. Documents are segmented by article (p. 4). At query time, these fields act as hard predicates before ranking when extraction confidence is high enough; filters are relaxed one dimension at a time. The system generates only from the admissible evidence set, puts an inline citation on each assertion, and abstains and names the missing information when evidence is insufficient (pp. 2–5). On 200 stratified questions over about 73,000 candidate documents, DeepKnown scores 97.7 against 88.1 for Gemini File Search: a gap of +9.6 with a paired bootstrap 95% CI of [5.7, 13.8] (Table 1, p. 6). The gap is largest on partial-answer items (92.3 vs 73.1; Table 2, p. 7). The judge is GPT-5.5 plus a deterministic rule that scores empty or uncited answers 0 (p. 6).

### Relevance to AmendRAG

- Closest prior work, with substantial overlap: (1) version and scope are explicit, typed metadata extracted by a model at ingestion, not left to similarity ranking; (2) scope has a time axis as well as jurisdiction and subject; (3) source documents are kept whole and linked by version-lineage edges; (4) each claim carries a clause-level citation; (5) the system abstains on insufficient evidence; (6) the evaluation uses a benchmark of about 200 questions with a deterministic rule layer, an LLM judge and paired bootstrap CIs. The thesis must position against this explicitly.
- Where the thesis differs: DeepKnown's unit of change is a document version or a whole-document supersession ("relation edge"); it filters existing text and never composes a rule's content from partial amendments. Its target is mainly the *currently* effective version ("current effectiveness" is a benchmark convention, p. 5), with no case anchor date, transitional coexistence of old and new rules, or reversal handling. Underspecified questions lead to abstention, where the thesis gives conditional answers. Metadata extraction is human-reviewed, where the thesis aims for minimal manual indexing. It has no PROV-style provenance model, it reports no state accuracy, and its comparison is whole-system (model, index and template all differ), so the effect of governance is not isolated. The thesis can add the missing ablation: the same pipeline with and without reconstruction.

### Checks

- Name "DeepKnown": confirmed. The paper calls the governed system DeepKnown throughout (pp. 1, 3, 5–7); the title does not use the name. Citing it as "DeepKnown (Wang et al., 2026)" is fine.
- "Resolves version and scope by explicit rules before generation": confirmed (abstract; p. 4 "enforces them as predicates before ranking"). Nuance: predicates are hard only above an extraction-confidence threshold and otherwise only adjust ranking (p. 5), and filters are relaxed in a fixed order (p. 4).
- "Selects versions of text or whole documents": confirmed. Version-awareness means "whether a clause belongs to the currently effective version of a document rather than a superseded, expired, or repealed version" (p. 2). The filtering unit is article-segmented chunks that inherit document attributes (p. 4).
- "Does not report composing a rule from partial amendments": confirmed. The paper says free text "expresses partial supersession poorly" (p. 5), but its example (G-044) is whole-document succession: a 2023 guideline expired and a separate 2024 document governs. No composition of rule content is described or evaluated.
- Other: the 200 questions are a stratified sample of the 420 answerable items in a 460-item release (p. 5). Questions were built with AI assistance and reviewed by the business owner, not by independent annotators. Venue: no acceptance stated (AAAI-style copyright line only).

---

## 05. SAT-Graph RAG: An Ontology-Driven Graph RAG for Legal Norms: A Structural, Temporal, and Deterministic Approach

| Field | Value |
|---|---|
| Authors | Hudson de Martim (Federal Senate of Brazil) |
| Year | 2025 |
| Venue | arXiv preprint (v5, 11 Sep 2025). A 6-page version appears in *Legal Knowledge and Information Systems (JURIX 2025)*, Frontiers in Artificial Intelligence and Applications vol. 416, IOS Press, pp. 282–287, DOI 10.3233/FAIA251598, under a slightly different title: "… A Hierarchical, Temporal, and Deterministic Approach" |
| Theme | Version- and time-aware RAG |
| Type | preprint (extended version of a peer-reviewed short paper); conceptual framework |
| Landing page | <https://arxiv.org/abs/2505.00039>: checked 2026-12-13 with Playwright: HTTP 200, title and author match. JURIX page <https://doi.org/10.3233/FAIA251598> → ebooks.iospress.nl: HTTP 200, title differs ("Hierarchical" instead of "Structural") |
| Downloaded from | <https://arxiv.org/pdf/2505.00039v5> |
| File | `05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf` (22 pages) |
| Code / data | None found for this paper; v5 describes only a "conceptual architecture" (arXiv comment). The follow-up API specification is at <https://github.com/hmartim/sat-graph-api> (MIT; see entry 06). arXiv licence CC BY 4.0. |
| Cite as | de Martim, H. (2025). An ontology-driven graph RAG for legal norms: A hierarchical, temporal, and deterministic approach. In *Legal Knowledge and Information Systems (JURIX 2025)* (Frontiers in Artificial Intelligence and Applications, Vol. 416, pp. 282–287). IOS Press. https://doi.org/10.3233/FAIA251598. Extended version: arXiv:2505.00039v5 |

### Summary

SAT-Graph RAG models statutes as a knowledge graph based on LRMoo. Abstract Norms and Components (Works) are separated from dated Component Temporal Versions (CTVs) and language versions, and text chunks attach to the language versions (Sec. 3.2–3.3, pp. 4–7). When one component is amended, a new CTV is created for it. Parent versions are built as aggregations that reuse the unchanged children's CTVs, so the full text of any provision on a date can be reconstructed deterministically (Sec. 3.4, pp. 7–8). Each change is reified as an Action node that links the amending provision, the terminated version and the new version (Sec. 3.5.1, p. 9). A planner LLM turns queries into structural and temporal constraints, selects valid CTVs by `valid_start ≤ t < valid_end` under a disclosed policy (default SnapshotLast), and generates cited answers (Sec. 4.3–4.4, pp. 14–18). Evaluation is a qualitative case study on the Brazilian Constitution that contrasts designed behaviour with a flat-RAG baseline; no system is run and no numbers are reported (Sec. 4.3, p. 14).

### Relevance to AmendRAG

- Closest conceptual ancestor for the thesis's change events and provenance: amendment events as first-class nodes, component-level versions, deterministic point-in-time selection, and policy disclosure in answers. It also distinguishes promulgation from validity dates (p. 15).
- What it leaves open: no implementation or quantitative evaluation (the author calls for a benchmark, p. 19). Each version's text comes from the official multi-temporal compiled (consolidated) text (p. 13), not from applying an amendment's operation to the prior text. It has no applicability scope beyond structure and time, no case anchor date or transitional rules, no reversal handling, and population needs a parser or fine-tuned LLM "ideally followed by human review" (p. 5).

### Checks

- "Component-level temporal versions, amendment events as graph nodes and deterministic point-in-time retrieval": confirmed (Sec. 3.2–3.5; Query Pattern 1, pp. 14–15).
- "Evaluated qualitatively; calls for a benchmark": confirmed (p. 14 "We evaluate this capability qualitatively"; p. 19 "requires a dedicated benchmark"; Future Work, p. 21). Stronger than the claim: v5 reports no running implementation ("could be implemented", p. 12).
- "Does not report composing a rule from partial amendments": partly wrong; reword. The model does compose a provision's state on a date from component-level versions: an amendment to one child creates a new child CTV, and the parent state aggregates it with the unchanged siblings' CTVs (Sec. 3.4, pp. 7–8, Figs. 5–6). What it does not do is derive the new wording by applying the amendment's change operation; new CTV texts come from the consolidated compilation. Suggested wording: "composes provision states from component versions taken from consolidated texts; does not derive them from amendment operations or handle applicability scope."
- Citation: the proposal cites only arXiv. The peer-reviewed JURIX 2025 version has a different title word ("Hierarchical") and is 6 pages; author name is "de Martim" (lowercase "de").

---

## 06. SAT-Graph API: Deterministic Legal Agents: A Canonical Primitive API for Auditable Reasoning over Temporal Knowledge Graphs

| Field | Value |
|---|---|
| Authors | Hudson de Martim (Federal Senate of Brazil) |
| Year | 2026 (v3, 28 Apr 2026; v1 7 Oct 2025) |
| Venue | preprint (arXiv) |
| Theme | Version- and time-aware RAG / agentic |
| Type | preprint (specification) |
| Landing page | <https://arxiv.org/abs/2510.06002>: checked 2026-12-13 with Playwright: HTTP 200, title and author match |
| Downloaded from | <https://arxiv.org/pdf/2510.06002v3> |
| File | `06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf` (31 pages) |
| Code / data | <https://github.com/hmartim/sat-graph-api> (opened 2026-12-13): OpenAPI 3.x specification and docs, MIT licence. No implementation, graph data or evaluation data. arXiv licence CC BY 4.0. |
| Cite as | de Martim, H. (2026). *Deterministic legal agents: A canonical primitive API for auditable reasoning over temporal knowledge graphs* (arXiv:2510.06002v3). arXiv. https://arxiv.org/abs/2510.06002 |

### Summary

The paper specifies the SAT-Graph API, a typed library of read-only primitives through which an LLM agent queries a SAT-Graph (entry 05) instead of writing SQL, SPARQL or Cypher (pp. 1–3, 14). Under its "Probability Isolation" principle, only intent translation, initial semantic anchoring and final narration are stochastic; temporal, structural and causal traversal over canonical IDs is deterministic (Sec. 3.3). The data model has Item, Version, TextUnit, Action and Relation. A Version carries a `validityInterval` and an optional `applicabilityInterval` (for example vacatio legis), plus the Actions that produced and terminated it (pp. 9–11). Primitives include `resolveItemReference`, `getValidVersions` (with a bi-temporal `observerTime`), `getApplicableVersions`, `getItemVersions`, `getItemHistory`, `getActionsBySource` and `queryActions` (Table 2, p. 14; pp. 15–19). Use cases show execution plans only; Sec. 5.2 states an "Empirical Evaluation Gap" (p. 28).

### Relevance to AmendRAG

- Directly relevant to the supervisor's agentic variant: it is a ready-made tool vocabulary for an agent that reasons over a rule's amendment history at question time. Its separation of validity from applicability maps onto the thesis's transitional applicability.
- What it leaves open: no implementation or evaluation. It assumes a curated graph already exists (the "Dependence on Graph Quality" limitation, p. 28), whereas the thesis builds the event store automatically with LLM extraction. `getValidVersions` returns possibly several versions and "does not decide which version controls" (p. 16), which leaves the reconstruction the thesis targets to the agent.

### Checks

- "Defines agent tools for point-in-time retrieval, version history and provenance": confirmed (Sec. 3.6.2–3.6.4; Table 2, p. 14).
- "A specification, not evaluated": confirmed (abstract: "not an empirical benchmark, but a formal architectural specification"; Sec. 5.2, p. 28).
- "A follow-up to SAT-Graph RAG": confirmed (abstract; Sec. 1, p. 2).
- Citation: the given year 2025 is the v1 date; the downloaded v3 is from 28 Apr 2026 and was substantially revised (arXiv comment). Cite v3 or note the version.

---

## 07. CAR: Controlling Authority Retrieval: A Missing Retrieval Objective for Authority-Governed Knowledge

| Field | Value |
|---|---|
| Authors | Andre Bacellar (no affiliation given) |
| Year | 2026 |
| Venue | preprint (arXiv), v3, 28 Apr 2026 |
| Theme | Version- and time-aware RAG |
| Type | preprint (theory + benchmarks) |
| Landing page | <https://arxiv.org/abs/2604.14488>: checked 2026-12-13 with Playwright: HTTP 200, title and author match |
| Downloaded from | <https://arxiv.org/pdf/2604.14488v3> |
| File | `07-bacellar-2026-controlling-authority/controlling-authority.pdf` (22 pages) |
| Code / data | <https://github.com/andremir/car-retrieval> (opened 2026-12-13): MIT licence (repo-wide; no separate data licence). Datasets: FinSuperQA (1,000 synthetic SEC-compliance examples), GHSA security advisories (159 pairs), SCOTUS overruling pairs (122 pairs, 244 opinions), FDA drug recalls (500 pairs), plus a scorer and reference implementations. |
| Cite as | Bacellar, A. (2026). *Controlling authority retrieval: A missing retrieval objective for authority-governed knowledge* (arXiv:2604.14488v3). arXiv. https://arxiv.org/abs/2604.14488 |

### Summary

The paper formalises Controlling Authority Retrieval (CAR). In authority-governed corpora, a later document can formally void an earlier one while being semantically distant from it. The retrieval target is the "active frontier" of the authority closure of the query's anchor documents, not the most similar document (pp. 1–3). Theorem 4 gives the necessary and sufficient conditions for Temporal Compliance Accuracy (TCA) = 1: the retrieved set must include the whole active frontier, and every superseded document in it must be accompanied by a superseder (p. 5). Theorem 1 shows that TCA and Recall@k can decouple. A two-stage pipeline (a dense or BM25 anchor, then an entity-indexed probe for later same-scope documents, optionally with a rule-based supersession graph) raises TCA@5 from 0.270 to 0.975 on GHSA, from 0.172 to 0.926 on SCOTUS and from 0.064 to 0.774 on FDA (Table 13, p. 17). In a GPT-4o-mini test, dense RAG asserts "not patched" for 39% of queries where a patch exists; the two-stage pipeline cuts this to 16% (p. 2).

### Relevance to AmendRAG

- Positioning and evaluation ideas: it shows formally why similarity retrieval misses superseding amendments, and TCA's "no ignored superseder" condition is a useful retrieval-side check for the thesis's evidence sets.
- What it leaves open: supersession is whole-document (A voids B), judged at the current state, with hand-written type rules (R1–R10). There is no partial amendment, no point-in-time or anchor-date question, no reversal, and no statute corpora; the "legal" set is SCOTUS case law. The author notes that the authority relation is not plain timestamp order (pp. 17–18), which echoes the thesis's effective-date versus publication-date distinction.

### Checks

- "Retrieves only the rules still in force once newer ones override older ones": partly wrong. The objective is to *include* the active (non-superseded) frontier and never leave out a superseder. Superseded documents may stay in the retrieved set if a superseder is also present (Theorem 4 and the note on strength, p. 5). The units are documents (advisories, opinions, recalls, compliance events), not statutory rules, and the setting is the current state, not a reference date.
- "Not agentic": confirmed. The systems are fixed pipelines (BM25/dense → entity-index probe → rule-based RSSG; Sec. 5, p. 10). The paper cites agentic work (LedgerRAG) only as related work (p. 17).
- Citation: correct. The arXiv comment says 23 pages; the v3 PDF has 22. The paper calls SAT-Graph RAG (entry 05) "the closest prior work" (p. 18).

---

# Benchmarks: which version of a rule applies

## 08. FiscalQA Pro: Temporal Misgrounding in Legal RAG: A Versioned-Corpus Benchmark for French Tax Law

| Field | Value |
|---|---|
| Authors | Rose Cymbler, Daniel Guez, Laurent Fabre (Talia, Paris; Databricks) |
| Year | 2026 |
| Venue | ICML 2026 Workshop on AI for Law (AI4Law), Seoul (per the PDF footer and the arXiv comment) |
| Theme | Benchmarks: which version applies |
| Type | benchmark (workshop paper) |
| Landing page | <https://arxiv.org/abs/2608.09393>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match (v1, 10 Aug 2026) |
| Downloaded from | <https://arxiv.org/pdf/2608.09393v1> |
| File | `08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf` (13 pages) |
| Code / data | <https://github.com/rosecymbler/fiscal-fr-bench> (opened 2026-12-13): code MIT (`LICENSE`); data CC BY 4.0 (`LICENSE-DATA`), with Légifrance/Judilibre Etalab 2.0 attribution. It includes the 32,436 article-version corpus (Parquet), 69,208 jurisprudence links, R3 (221 questions), R2 (43) and R4 (209) tracks with nuggets, and all model responses. Not released: the end-to-end Cprod retriever (proprietary encoder, index and code; App. D, p. 12). Released under the name "Fiscal-FR-Bench v0" (p. 5, footnote 3). |
| Cite as | Cymbler, R., Guez, D., & Fabre, L. (2026). Temporal misgrounding in legal RAG: A versioned-corpus benchmark for French tax law. *ICML 2026 Workshop on AI for Law (AI4Law)*, Seoul. arXiv:2608.09393 |

### Summary

The paper names "temporal misgrounding": retrieving and citing the currently in-force article version when an earlier or future version applies (p. 1). It builds a corpus of 32,436 versions of French tax-code articles (CGI, annexes, LPF, 1938–2031) from the Légifrance API (Sec. 4.1, p. 4). The R3 track has 209 scored questions on 33 CGI articles, written by the authors from automatically detected value changes, reviewed by a tax professional, and filtered so that no model answered closed-book and the current text lacks the gold value (Sec. 5, pp. 4–6). Scoring is deterministic: regex and numeric "nuggets", with no LLM judge (Sec. 5.2, p. 5). Averaged over 11 models, strict accuracy is 3.0% LLM-only, 2.7% for static current-version RAG (0% date-applicable provenance), 99.1% with the oracle article plus the date-applicable version, and 98.3% for the end-to-end versioned retriever (Table 1, p. 8).

### Relevance to AmendRAG

- Candidate dataset and baseline evidence: an openly licensed (CC BY 4.0) versioned statute corpus with validity dates, and a deterministic scoring scheme close to the thesis's key-field match. It shows that a version-indexed corpus plus date filtering nearly solves *single-anchor value lookups*, so the thesis should target harder cases.
- What it leaves open: every question has one date anchor and one article, and only "current-law substitution" is exercised. The authors leave future-effective, "version prior to law X" and two-version comparison questions to v1 (Sec. 9, p. 9). Versions are consolidated texts from Légifrance, so there is no reconstruction from amendments, partial supersession, reversal, scope or transitional rules. The near-ceiling scores imply that the thesis needs phenomena that consolidated versions do not answer directly.

### Checks

- "With every article version stored as text, version-aware retrieval reaches 98.3% strict accuracy; static RAG reaches 2.7%": confirmed (Table 1, p. 8; abstract). Nuances: these are means over 11 models. Static RAG was given the gold article ID. Its low score is "largely a construction check", because questions were filtered so the current text lacks the gold value (pp. 5, 7). The 98.3% retriever is proprietary and not reproducible (p. 12), and its encoder's fine-tuning data overlap 28 scored questions at the article level (p. 12). The article number appears in 175 of 209 questions (p. 5).
- "209 scored questions": confirmed (221 released, 12 out of scope; pp. 4, 6).
- "An LLM judge can share the temporal bias it is supposed to detect": confirmed as the authors' argument (abstract; Sec. 5.2, p. 5); it is not measured empirically. They make this criticism of Prior et al. (entry 03) on p. 3.
- Name "FiscalQA Pro": confirmed. The GitHub release is also called "Fiscal-FR-Bench v0".

---

## 09. TIDE: Time Present and Time Past: Benchmarking Large Language Models on Temporally Evolving Document Understanding

| Field | Value |
|---|---|
| Authors | Mahbub E Sobhani, Md. Faiyaz Abdullah Sayeedi, Fahmid Hasan Chowdhury, Md Adnan Arefeen, Farig Sadeque, Md. Faizul Bari, Swakkhar Shatabda (BRAC University; North South University; Spectrum Software & Consulting) |
| Year | 2026 |
| Venue | preprint (arXiv, v3, 25 Aug 2026). The GitHub repo description says "[EACL'27 (Findings)]"; neither the PDF nor the arXiv record states an acceptance |
| Theme | Benchmarks |
| Type | benchmark (preprint) |
| Landing page | <https://arxiv.org/abs/2608.08512>: checked 2026-12-13 with Playwright: HTTP 200, title and all seven authors match |
| Downloaded from | <https://arxiv.org/pdf/2608.08512v3> |
| File | `09-sobhani-2026-tide/tide.pdf` (36 pages) |
| Code / data | <https://github.com/icsetepa44/TIDE> (pipeline code and a "TIDE DATA" folder; MIT licence) and <https://huggingface.co/datasets/mahbubhimel/TIDE> (HTTP 200, gated: users must accept conditions; card says MIT). Licence conflict: the paper (App. A.2.1, p. 13) says the data are released under CC BY-NC-SA 4.0 because the National Board of Revenue's permission covers academic research only. Treat the data as research-only and non-commercial. |
| Cite as | Sobhani, M. E., Sayeedi, M. F. A., Chowdhury, F. H., Arefeen, M. A., Sadeque, F., Bari, M. F., & Shatabda, S. (2026). *Time present and time past: Benchmarking large language models on temporally evolving document understanding* (arXiv:2608.08512v3). arXiv. https://arxiv.org/abs/2608.08512 |

### Summary

TIDE frames "version resolution" (finding the version in force on the queried date) as the core difficulty of evolving documents. Amendments state what they replace and when they take effect, and earlier versions stay correct for their own period (pp. 1–2). The corpus is 644 official Bangladesh customs instruments (3 Acts, 20 General Orders, 609 SROs, 12 Rules; 1969–2025). The texts are code-mixed Bangla–English, and 97% carry dates in two calendars. QA pairs were generated by Gemini 3.1 Pro from "evolving concept threads" built by entity clustering (pp. 2–4). The 3,050 pairs cover eight task types (Table 2, p. 5). Two subject-matter experts rated 94.89% correct on the first pass (κ = 0.91); pairs rated 2 were repaired and pairs rated 1 rewritten (App. A.3, p. 14). Nine LLMs were tested with parametric, RAG (semantic top-10 clauses, no temporal reranking) and gold-context (ICL) access. Free-form answers are scored by a three-LLM council with a hard date gate (pp. 5–6). The best macro average is 68.49% (GPT-5.2, ICL). Context Misalignment (a misleading wrong-version premise) never exceeds 27.62% strict (Table 3, p. 7; p. 8).

### Relevance to AmendRAG

- Benchmark design and motivation: it is real amendment data (including repeals and reverts) with a Temporal Scenario task (value in force on date t across ≥2 instruments) and a date-gated metric. Both resemble the thesis's state-accuracy and key-field scoring. It shows that even gold context does not solve version resolution, which supports explicit reconstruction.
- What it leaves open: it tests LLMs and offers no method. There is no applicability scope or case anchor date beyond the query date, and scoring partly relies on an LLM council. The licence is research-only and the domain is Bangladeshi customs, so it is usable as a secondary out-of-domain test at most.

### Checks

- "3,050 expert-verified questions over 644 customs instruments": confirmed (abstract; Sec. 2.1, 2.6). Nuance: the questions are LLM-generated, then checked and repaired by two experts (App. A.3).
- "The best model averages 68.5% even with the gold documents in context": confirmed. GPT-5.2 under ICL scores a 68.49% strict macro average over eight tasks (73.11% with partial credit) (Table 3, p. 7). The "gold documents" are the full source documents used to build each pair, including unrelated clauses and tables (p. 7).
- Name "TIDE" is confirmed ("Temporal Information Drift in Evolving Documents", p. 2). Venue claim (Findings of EACL 2027) appears only in the GitHub description; unverified. The data licence statements disagree (paper: CC BY-NC-SA 4.0; repo and HF card: MIT).

---

## 10. TALD-Bench: When Do LLMs Apply the Wrong Law? Diagnosing LLM Failures in Temporal Legal Reasoning

| Field | Value |
|---|---|
| Authors | Yiqian Huang, Yang Zhou, Qianying Liu, Shaowen Peng, Yuntao Kong, Kotaro Funakoshi, Chuan Xiao, Manabu Okumura, Yang Cao, Shuyuan Zheng (Institute of Science Tokyo; Osaka University; NII LLMC; University of Tokyo; NAIST; ROIS-DS) |
| Year | 2026 |
| Venue | preprint (arXiv, v2, 15 Oct 2026; no venue in the arXiv record or PDF) |
| Theme | Benchmarks |
| Type | benchmark (preprint) |
| Landing page | <https://arxiv.org/abs/2608.14610>: checked 2026-12-13 with Playwright: HTTP 200, title and all ten authors match |
| Downloaded from | <https://arxiv.org/pdf/2608.14610v2> |
| File | `10-huang-2026-tald-bench/tald-bench.pdf` (19 pages) |
| Code / data | none found. Footnote 1 (p. 1): "Our code and data will be released upon acceptance." The source judgments are public on China Judgments Online (wenshu.court.gov.cn); the authors note official judicial texts are excluded from copyright under Art. 5 of the PRC Copyright Law (p. 9). |
| Cite as | Huang, Y., Zhou, Y., Liu, Q., Peng, S., Kong, Y., Funakoshi, K., Xiao, C., Okumura, M., Cao, Y., & Zheng, S. (2026). *When do LLMs apply the wrong law? Diagnosing LLM failures in temporal legal reasoning* (arXiv:2608.14610v2). arXiv. https://arxiv.org/abs/2608.14610 |

### Summary

The paper defines Temporal Applicable-Law Determination (TALD): given case facts, a legal question and candidate provisions, pick the applicable provisions and their statutory version. Under non-retroactivity, the version depends on when the legally relevant events occurred, subject to exceptions (Sec. 2, pp. 2–3). TALD-Bench contains 51,956 Chinese civil judgments (2022–2024) around the 2021 Civil Code. Labels are the provisions the court cited. The benchmark is split evenly into old-law cases (citing predecessor statutes such as the Contract Law and Property Law) and new-law cases (citing the Civil Code), 25,978 each (Sec. 3.2, p. 3). Experiments sample 100 cases per split over four seeds (p. 4). All nine models score above 0.70 on new-law cases (0.701–0.843) and below 0.25 on old-law cases (0.014–0.237). Old-to-new errors make up 69–94% of weighted errors (Fig. 2, p. 4). Models still score 0.88–1.00 on a statutory-version probe and above 0.80 on a temporal-effect-rule probe (Fig. 3, p. 5). Simple temporal-law hints raise old-law accuracy, e.g. Gemini-3.1-Pro from 0.146 to 0.501 (Table 1, p. 6).

### Relevance to AmendRAG

- Motivation: strong evidence of a newer-law bias when the case's event date, not the question date, selects the regime. This is exactly the thesis's transitional-applicability phenomenon and its anchor-date idea.
- What it leaves open: no retrieval or method (it diagnoses LLMs only), and a single codification switch rather than piece-wise amendments. Labels come from cited provisions, and the data are not yet released. It supports the thesis's argument for deterministic reconstruction rather than relying on LLM reasoning.

### Checks

- "Decides which law version governs a case by event date (old vs. new Civil Code)": mostly confirmed, with a wording fix. The choice is between the pre-2021 predecessor statutes (Contract Law, Property Law, etc.) and the Civil Code, not between an "old" and "new" Civil Code. The governing version depends on when the legally relevant events occurred, subject to retroactivity exceptions (pp. 1–3).
- "Accuracy >70% on new-law cases but <25% on old-law cases": confirmed (abstract; Finding 1 and Fig. 2a, p. 4). These are TALD scores on 100-case samples per split, averaged over four seeds.
- Citation: the full author list has ten authors. No venue. The arXiv page lists v1 as submitted 8 Jul 2026, which is unusual for a 2608.* identifier; reported as shown.

---

## 11. LawInForce-eCFR: When the Correct Law Still Fails: A Diagnostic Benchmark for Law-in-Force Retrieval in Versioned Legal RAG

| Field | Value |
|---|---|
| Authors | Yuchen Yao, Yiran Hu, Kaixiang Zhang, Yixin Su, Jiani Ge, Yun Liu (Tsinghua University) |
| Year | 2026 |
| Venue | Proceedings of IJCNLP-AACL 2026 (15th IJCNLP and 5th AACL), Volume 1: Long Papers, pp. 879–893 |
| Theme | Benchmarks |
| Type | peer-reviewed paper (benchmark) |
| Landing page | <https://aclanthology.org/2026.aacl-long.42/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; DOI 10.18653/2026.aacl-long.42 (from page metadata) |
| Downloaded from | <https://aclanthology.org/2026.aacl-long.42.pdf> |
| File | `11-yao-2026-law-in-force/law-in-force.pdf` (15 pages) |
| Code / data | none found. App. A (p. 12) describes "released QA records" and an 805-row `amendment_pairs.csv`, but neither the paper nor the Anthology page gives a link, and a web search found no repository (2026-12-13). The source (eCFR/GovInfo) is public-domain US federal text. The paper itself is CC BY 4.0 (Anthology). |
| Cite as | Yao, Y., Hu, Y., Zhang, K., Su, Y., Ge, J., & Liu, Y. (2026). When the correct law still fails: A diagnostic benchmark for law-in-force retrieval in versioned legal RAG. In *Proceedings of the 15th International Joint Conference on Natural Language Processing and the 5th Conference of the Asia-Pacific Chapter of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 879–893). Association for Computational Linguistics. https://aclanthology.org/2026.aacl-long.42/ |

### Summary

The paper defines law-in-force retrieval as retrieving evidence that matches the authority, is valid at the operative date (`valid_from ≤ t < valid_to`) and supports the answer (Sec. 2, pp. 1–2). LawInForce-eCFR is mined from real eCFR/CFR amendments in which a single numeric threshold changed. A fact value placed between the old and new thresholds makes the yes/no answer flip with the operative date. The result is 805 human-validated amendment pairs (two annotators, 95.28% agreement) and 3,220 questions (old/new date × cited/uncited) (Sec. 3, Tables 1–2, pp. 3–4). AuthorityFirst-RAG (authority identification → temporal scoping → section-first, rule-aware ranking) raises Recall@1 on a 644-instance test split from 2.80% (BM25 with date filter) to 30.90%; a tool-using LLM agent reaches 15.0% R@1 against 23.0% on a 100-item subset (Table 4, pp. 6–7). Generation gains are small: average accuracy is 50.5% with BM25-date-filter evidence, 52.1% with AuthorityFirst and 53.8% with gold evidence; the best model reaches 63.3% with gold evidence (Table 5, p. 7).

### Relevance to AmendRAG

- Baselines and benchmark design: it is a ready "date-filtered BM25" baseline and shows that date filtering alone gives poor top-1 ranking. The controlled answer-flip construction (same facts, different operative dates) is a model for the thesis's controlled amendment histories and key-field scoring. It also reports an agentic retriever doing worse than a pipeline.
- What it leaves open: one numeric change per pair, consolidated version texts, and no partial supersession across clauses, reversal or scope. Transition clauses and retroactivity are explicitly excluded (Sec. 2.4, Sec. 10). Those are the thesis's target phenomena.

### Checks

- "Built from 805 amendment pairs of US federal regulations (eCFR)": confirmed (abstract; Table 1, p. 3). The 805 pairs are human-validated and restricted to clean numeric-threshold changes; they yield 3,220 QA instances.
- "Retrieving the law in force and applying it are both bottlenecks": confirmed. The paper calls this a "dual bottleneck" (abstract; Sec. 6.2 and 7.3), and gold evidence gives only 53.8% average accuracy (Table 5, p. 7).
- Citation: correct (AACL-IJCNLP 2026 long, pp. 879–893). The Anthology page lists the second author as "Yiran HU". The dataset's public availability could not be verified.

---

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

---

# Agentic retrieval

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

---

## 14. Legal-R1: Agentic Retrieval for Evidence-Based Legal Reasoning

| Field | Value |
|---|---|
| Authors | Huaiwen Pang, Jiale Han, Junying Chen, Wenjun Xiao, Benyou Wang |
| Year | 2026 (v1) |
| Venue | Preprint (arXiv); no venue given (no arXiv comment) |
| Theme | Agentic retrieval |
| Type | Preprint |
| Landing page | <https://arxiv.org/abs/2610.18611>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. v1 of 13 Oct 2026 is the only version. |
| Downloaded from | <https://arxiv.org/pdf/2610.18611v1> |
| File | `14-pang-2026-legal-r1/legal-r1.pdf` (21 pages) |
| Code / data | <https://github.com/killerqueen-wonder/Legal-R1> (loads; "agentic retrieval for legal LLM") |
| Cite as | Pang, H., Han, J., Chen, J., Xiao, W., & Wang, B. (2026). Legal-R1: Agentic retrieval for evidence-based legal reasoning. arXiv:2610.18611v1. |

### Summary

The paper treats legal QA as evidence construction: the answer must rest on valid, authoritative and diverse evidence, which one-shot semantic retrieval does not ensure (pp. 1–2). Legal-R1 splits the work into three agents: a *Lawyer* agent that chooses at each turn between STATUTE, PRECEDENT and STOP and writes the query; a *Legal Assistant* that retrieves statutes (with an LLM reranker conditioned on the Lawyer's stated intent) and precedents (with an MMR score that mixes relevance, court-level authority and diversity of sentencing severity); and a *Judge* that writes the final answer from the whole trajectory (Section 3.2). Only the Lawyer (Qwen3-8B) is trained, with evidence-masked SFT on teacher trajectories and then GRPO with a multi-part reward (Section 3.3). The statute corpus holds 296 active laws (43,117 articles) and 555 judicial interpretations, and the precedent corpus 53,277 criminal judgments from LeCaRDv2 (Section 4.1). On LawBench and LexEval it averages 60.28, against 45.59 for the best RAG baseline (R-Search) and 56.87 for GPT-5.4-Mini, behind DeepSeek-V4-Flash-Preview (66.47) (Table 1, p. 6). Adaptive retrieval beats fixed one-turn and three-turn retrieval on LawBench (57.36 against 53.95 and 54.65; Table 4).

### Relevance to AmendRAG

- Positioning for the agentic variant. A trained agent that decides *when* to retrieve, *which source*, and *when to stop* is the "control" part of an agentic design. The thesis can cite it for that pattern.
- No temporal applicability. The corpus holds only current law ("296 active laws"), each article annotated with an effective date, but the method never filters or reasons by date. The authors state the system is "strictly tailored to the contemporary Chinese legal framework" and that "outdated legal contexts could produce entirely invalid results" (p. 17). In an appendix example, retrieval returns the *current* text of an article, and the model without retrieval produces an older version (p. 12). So the paper treats older versions as errors, not as possibly applicable law. This is the gap the thesis fills.
- "Authority" here means court hierarchy for precedents, not the hierarchy of norms or amendment order.
- No abstention: STOP means "evidence is sufficient", not "cannot answer".

### Checks

- "A trained agent decides when and where to retrieve": confirmed (Lawyer agent, action space {STATUTE, PRECEDENT, STOP}, Section 3.2.1).
- "Selection weighs legal authority and applicability": partly confirmed. Authority: yes, as a court-level score in precedent reranking (Section 3.2.2). Applicability: named in the abstract and introduction, but implemented only as an LLM reranker conditioned on the retrieval intent (statutes). The intro lists "temporal validity" as a constraint (p. 1), but nothing in the method handles it. ("Task-driven applicability gating" in Section 4.2 and Appendix G.3 is a training-data filter, not retrieval.)
- Inconsistency in the paper: Section 5.1 names Qwen3-8B as the judge model, while the captions of Tables 1 and 2 say results are judged by DeepSeek-V4-Flash-Preview.
- Citation (Pang et al., 2026, arXiv:2610.18611): confirmed.

---

## 15. ReAct: Synergizing Reasoning and Acting in Language Models

| Field | Value |
|---|---|
| Authors | Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, Yuan Cao |
| Year | 2023 (arXiv v3, 10 Mar 2023) |
| Venue | ICLR 2023 (the PDF header reads "Published as a conference paper at ICLR 2023") |
| Theme | Agentic retrieval (foundation) |
| Type | Peer-reviewed paper |
| Landing page | <https://arxiv.org/abs/2210.03629>: checked 2026-12-13 with Playwright: HTTP 200, title and all seven authors match. The OpenReview forum <https://openreview.net/forum?id=WE_vluYUL-X> returned a "Verifying your browser" page (BLOCKED for the headless browser). |
| Downloaded from | <https://arxiv.org/pdf/2210.03629v3> |
| File | `15-yao-2023-react/react.pdf` (33 pages, incl. appendices) |
| Code / data | <https://react-lm.github.io/> (project page, loads; links code) |
| Cite as | Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2023). ReAct: Synergizing reasoning and acting in language models. *International Conference on Learning Representations (ICLR 2023)*. arXiv:2210.03629. |

### Summary

ReAct prompts an LLM to interleave free-form reasoning ("thoughts") with actions and their observations, so that reasoning decides what to look up and observations ground the reasoning (Section 2). For knowledge tasks the action space is a minimal Wikipedia API: `search[entity]`, `lookup[string]`, `finish[answer]` (Section 3.1). With PaLM-540B, ReAct alone scores 27.4 EM on HotpotQA and 60.9 accuracy on FEVER; CoT scores 29.4 and 56.3. Combined with self-consistent CoT it reaches 35.1 (ReAct→CoT-SC, HotpotQA) and 64.6 (CoT-SC→ReAct, FEVER) (Table 1, p. 5). In a manual study of HotpotQA errors, hallucination causes 56% of CoT failures and 0% of ReAct failures, while uninformative search causes 23% of ReAct failures (Table 2, p. 6). On ALFWorld and WebShop, ReAct beats imitation and RL baselines by 34 and 10 points absolute success rate (71% vs 37% for BUTLER; 40.0% vs 30.1%; Tables 3–4, p. 8).

### Relevance to AmendRAG

- Foundation for the agentic variant. ReAct is the standard thought–action–observation loop. LegalSearch-R1 (#13) builds directly on it. An agent that walks a rule's amendment history would use tools like "list change events for this provision" or "reconstruct state at date d" inside this loop.
- Lessons the thesis can use. Search quality drives ReAct's failures (23% of errors), and ReAct loops by repeating thoughts and actions (Section 3.3). Both argue for deterministic tools with structured outputs (e.g. a reconstructed claim set) over free-text search.
- Gap. No notion of time, versions or applicability; no abstention (the agent always calls `finish`).

### Checks

- Authors, year, venue (ICLR 2023), arXiv ID: confirmed.
- The preferred OpenReview/ICLR camera-ready PDF could not be fetched: OpenReview served a browser check (HTTP 403 on the PDF), and proceedings.iclr.cc has no ICLR 2023 volume (HTTP 404). The arXiv comment says "v3 is the ICLR camera ready version with some typos fixed", and the PDF carries the ICLR 2023 header, so arXiv v3 stands in for the camera-ready.

---

## 16. IRCoT: Interleaving Retrieval with Chain-of-Thought Reasoning for Knowledge-Intensive Multi-Step Questions

| Field | Value |
|---|---|
| Authors | Harsh Trivedi, Niranjan Balasubramanian, Tushar Khot, Ashish Sabharwal |
| Year | 2023 |
| Venue | Proceedings of the 61st Annual Meeting of the ACL (Volume 1: Long Papers), pp. 10014–10037 |
| Theme | Agentic retrieval (foundation) |
| Type | Peer-reviewed paper |
| Landing page | <https://aclanthology.org/2023.acl-long.557/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; DOI 10.18653/v1/2023.acl-long.557 |
| Downloaded from | <https://aclanthology.org/2023.acl-long.557.pdf> |
| File | `16-trivedi-2023-ircot/ircot.pdf` (24 pages) |
| Code / data | <https://github.com/stonybrooknlp/ircot> (loads) |
| Cite as | Trivedi, H., Balasubramanian, N., Khot, T., & Sabharwal, A. (2023). Interleaving retrieval with chain-of-thought reasoning for knowledge-intensive multi-step questions. In *Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 10014–10037). https://doi.org/10.18653/v1/2023.acl-long.557 |

### Summary

One retrieval step with the question as query is not enough for multi-step QA, because what to retrieve depends on what has already been inferred (abstract). IRCoT first retrieves K paragraphs for the question, then alternates two steps: generate the next chain-of-thought sentence from everything retrieved so far, and use that sentence as the next BM25 query. It stops when the CoT says "answer is" or after 8 steps, with at most 15 paragraphs (Section 3.1, Fig. 2). A separate reader then answers. It needs only few-shot prompting, no training. Against one-step retrieval, recall rises by 11.3, 22.6, 12.5 and 21.2 points with GPT3 on HotpotQA, 2WikiMultihopQA, MuSiQue and IIRC; answer F1 rises by 7.1, 13.2 and 7.1 (no gain on IIRC), and by up to 15.3 with Flan-T5-XXL (Section 5, Figs. 3–4). Compared with one-step retrieval, it reduces factual errors in the generated CoT by 50% on HotpotQA and 40% on 2WikiMultihopQA (manual check of 40 questions per dataset; p. 7).

### Relevance to AmendRAG

- Foundation for iterative retrieval. IRCoT is the simplest "reason, then retrieve again" design without an explicit action space. For amendment chains, each step ("§ X was changed by Act Y in 2017") can drive the next lookup ("what did Act Y change in § X?"). It is a candidate *lightweight* agentic baseline or design reference.
- Limits stated by the authors. One LLM call per CoT sentence adds cost, and future work should "dynamically decide when to retrieve" (Limitations, p. 9). Retrieval is BM25 over Wikipedia with no metadata (no dates or versions), and there is no abstention.

### Checks

Citation (authors, ACL 2023, Anthology ID): confirmed. No issues.

---

## 17. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection

| Field | Value |
|---|---|
| Authors | Akari Asai, Zeqiu Wu, Yizhong Wang, Avirup Sil, Hannaneh Hajishirzi |
| Year | 2024 |
| Venue | ICLR 2024; the PDF header reads "Published as a conference paper at ICLR 2024" |
| Theme | Agentic retrieval; deciding when to retrieve and when to abstain |
| Type | Peer-reviewed paper |
| Landing page | <https://arxiv.org/abs/2310.11511>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match (arXiv v1 only). OpenReview <https://openreview.net/forum?id=hSyW5go0v8> returned a "Verifying your browser" page (BLOCKED for the headless browser). |
| Downloaded from | <https://proceedings.iclr.cc/paper_files/paper/2024/file/25f7be9694d7b32d5cc670927b8091e1-Paper-Conference.pdf> |
| File | `17-asai-2024-self-rag/self-rag.pdf` (30 pages, ICLR proceedings version) |
| Code / data | <https://selfrag.github.io/> (project page, loads; links code, 7B and 13B models, data) |
| Cite as | Asai, A., Wu, Z., Wang, Y., Sil, A., & Hajishirzi, H. (2024). Self-RAG: Learning to retrieve, generate, and critique through self-reflection. *International Conference on Learning Representations (ICLR 2024)*. arXiv:2310.11511. |

### Summary

Self-RAG trains one LM (Llama2 7B/13B, on 150k instruction–output pairs) to emit special *reflection tokens* alongside its text (p. 7). `Retrieve` (yes/no/continue) decides whether to retrieve for the next segment; `IsRel` judges whether a passage is relevant; `IsSup` whether the output is fully, partially or not supported by the passage; `IsUse` rates usefulness 1–5 (Table 1, p. 3). The tokens are inserted into training data offline by a critic model distilled from GPT-4, so no critic runs at inference (Section 3.2). At inference, retrieval is triggered when P(Retrieve=Yes) passes a threshold δ, and candidate segments are ranked by a weighted sum of critique-token probabilities; the weights can be changed at test time (Section 3.3). Self-RAG 13B scores 55.8 on PopQA, 74.5 on PubHealth and 73.1 on ARC, and reaches 70.3 citation precision on ASQA against 65.1 for retrieval-augmented ChatGPT (Table 2, p. 8). Always using the top-1 passage instead drops PopQA from 45.5 to 41.8 and ASQA from 32.1 to 28.6 (7B, 50k-sample ablation; Fig. 3a).

### Relevance to AmendRAG

- Deciding when to retrieve. The Retrieve token with a tunable threshold is the reference design for adaptive retrieval; Fig. 3c shows the trade-off between retrieval frequency and accuracy.
- Support checking as an abstention signal. `IsSup` scores whether the answer is supported by the cited passage. The thesis's abstention could use the same idea, but on structured claims: abstain if no reconstructed claim covers the case's scope and date.
- Gap. Self-RAG does not abstain: it always produces an answer. There is no notion of time, versions or conflicting sources; a passage is either relevant or not, not "superseded" or "applicable to a different period".

### Checks

- Citation (authors, ICLR 2024, arXiv:2310.11511, proceedings PDF URL): confirmed.
- "Deciding when to retrieve": confirmed. "When to abstain": not in the paper. The PDF contains no abstention mechanism or discussion (no occurrence of "abstain", "refuse" or "unanswerable"); only support/utility critique.

---

## 18. Agentic RAG survey: Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG

| Field | Value |
|---|---|
| Authors | Aditi Singh, Abul Ehtesham, Saket Kumar, Tala Talaei Khoei, Athanasios V. Vasilakos |
| Year | 2026 (v4, 1 Apr 2026); first version 2025 (v1, 15 Jan 2025) |
| Venue | Preprint (arXiv); no venue given |
| Theme | Agentic retrieval (survey) |
| Type | Survey (preprint) |
| Landing page | <https://arxiv.org/abs/2501.09136>: checked 2026-12-13 with Playwright: HTTP 200, title and five authors match. Versions: v1 15 Jan 2025, v2 3 Feb 2025, v3 4 Feb 2025, v4 1 Apr 2026 (latest). |
| Downloaded from | <https://arxiv.org/pdf/2501.09136v4> |
| File | `18-singh-2025-agentic-rag-survey/agentic-rag-survey.pdf` (42 pages, v4) |
| Code / data | <https://github.com/asinghcsu/AgenticRAG-Survey> (loads; reading list) |
| Cite as | Singh, A., Ehtesham, A., Kumar, S., Talaei Khoei, T., & Vasilakos, A. V. (2026). Agentic retrieval-augmented generation: A survey on agentic RAG (Version 4). arXiv:2501.09136v4. (Originally posted 2025.) |

### Summary

The survey defines agentic RAG as RAG with autonomous agents that use four patterns: reflection, planning, tool use and multi-agent collaboration (Section 3). It traces RAG from naïve, advanced, modular and graph RAG to agentic RAG (Section 2.3). It lists five workflow patterns: prompt chaining, routing, parallelization, orchestrator–workers and evaluator–optimizer (Section 4). Its taxonomy (Section 5) has seven architecture types: single-agent router, multi-agent, hierarchical, agentic corrective RAG, adaptive agentic RAG (a classifier picks no retrieval, single-step or multi-step by query complexity), graph-based agentic RAG (Agent-G, GeAR), and agentic document workflows. v4 adds a taxonomy-driven comparison (Table 3, p. 33) and "lessons learned" (Section 10). It is a qualitative survey with no experiments of its own.

Taxonomy the thesis could use (Table 3, p. 33). Dimensions: agent cardinality (single / multiple / tiered), control structure (centralized / flat / hierarchical or evaluator-based / adaptive or structured), knowledge representation (unstructured / hybrid / graph or document-centric), knowledge dependency, reasoning mode (implicit LLM-driven / distributed / supervisory / "relational or symbolic + LLM"), reasoning depth, retrieval adaptivity, scalability, latency and engineering complexity. Placing the thesis's agentic variant: a single agent with centralized control, over structured knowledge (change events and reconstructed claims, close to the "graph-based / document-centric" column), with "symbolic + LLM" reasoning, since the reconstruction is deterministic code. A schema-validation and abstain step adds an evaluator (corrective) element. Section 10 supports this choice: "Agentic RAG is not always the right default" (10.1), "retrieval quality remains the primary bottleneck" (10.3), autonomy needs "explicit stopping criteria" (10.4), and evaluation should cover the process, not just outcomes (10.5).

### Relevance to AmendRAG

- Gives vocabulary and a citable taxonomy to place the agentic variant (above) and to justify keeping a non-agentic pipeline as the main method.
- Gap: the survey does not address time, document versions or conflicting sources at all (no section on temporal or versioned retrieval); its legal section (7.3) covers only contract review.

### Checks

- Latest version: v4 (1 Apr 2026), as requested. The citation year 2025 refers to v1; v4 is dated 2026.
- Authors: confirmed (the landing page metadata writes "Khoei, Tala Talaei"; the PDF writes "Tala Talaei Khoei").
- Small inconsistency in v4: the abstract says the taxonomy is based on "agent cardinality, control structure, autonomy, and knowledge representation", but Table 3 has no separate "autonomy" row (it uses retrieval adaptivity and reasoning mode instead). Sections 6 and 9 both carry the title "Comparative Analysis of Agentic RAG Frameworks".

---

# Legal consolidation and German amendment drafting

## 19. Prior et al. 2025: Risks and Limits of Automatic Consolidation of Statutes

| Field | Value |
|---|---|
| Authors | Max Prior, Adrian Hof, Niklas Wais, Matthias Grabmair |
| Year | 2025 |
| Venue | Proceedings of the Natural Legal Language Processing Workshop 2025 (NLLP 2025), pp. 396–407, ACL |
| Theme | Legal consolidation |
| Type | peer-reviewed paper (workshop) |
| Landing page | <https://aclanthology.org/2025.nllp-1.29/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match |
| Downloaded from | <https://aclanthology.org/2025.nllp-1.29.pdf> |
| File | `19-prior-2025-consolidation-risks/consolidation-risks.pdf` (12 pages) |
| Code / data | No code or dataset link in the paper or on the landing page. The raw input is the daily archive <https://github.com/QuantLaw/gesetze-im-internet> (opened 2026-12-13: public, BSD-3-Clause, snapshots kept as git tags, 2,185 tags). The 908-pair benchmark itself was not found online. |
| Cite as | Prior, M., Hof, A., Wais, N., & Grabmair, M. (2025). Risks and limits of automatic consolidation of statutes. In *Proceedings of the Natural Legal Language Processing Workshop 2025* (pp. 396–407). Association for Computational Linguistics. https://doi.org/10.18653/v1/2025.nllp-1.29 |

### Summary

The paper tests whether an LLM can produce consolidated German federal statutes by applying amending instructions to an earlier text. The authors built a dataset from daily snapshots of "Gesetze im Internet" (2019–2025). They removed duplicate versions and linked each change to its Federal Law Gazette amendment, using GPT-4.1 to extract the amendment text and the effective dates (pp. 3–4, Fig. 1). The result is 908 paragraph-level amendment–law pairs from 140 Gazette documents across four codes: BGB 177, StGB 162, HGB 254, EStG 315 (p. 4). They then applied the amendments with GPT-4.1-mini. Single amendments reached 50.33% exact match overall, ranging from 75.93% (StGB) to 30.16% (EStG), while BERTScore F1 was 0.978 (Table 1, p. 5). Over 117 multi-step chains with a mean length of 2.79, exact match fell to 20.51%, ranging from 55.56% (BGB) to 2.36% (EStG) (Table 2, p. 7). Legal experts reviewed 100 imperfect outputs: 12% had rights-critical (S4) errors, none had S5 errors, and 78% needed only trivial corrections (C0–C2) (Sec. 5.3, p. 6). The authors conclude that outputs must be treated as drafts that need human review.

### Relevance to AmendRAG

- Closest prior work on German federal law. It gives the thesis a direct "consolidate-then-retrieve" reference point and evidence that LLM text application compounds errors over amendment chains. This supports storing sources unchanged and reconstructing state deterministically from structured change events.
- It leaves open what the thesis addresses. It only produces text versions: no applicability scope, no case anchor dates and no question answering. Retroactive amendments were excluded (5 Gazettes) because the ground truth cannot reflect them (Sec. 4.2, p. 5). Partial supersession of conditional rules and transitional provisions are not modelled.

### Checks

- Claim "An LLM applying German amendments matched the reference text exactly for 50.3% of single amendments and 20.5% of chains": confirmed. The values are 50.33% (Table 1) and 20.51% (Table 2), with GPT-4.1-mini, at paragraph level, over 117 chains. Note that the reference text is the unofficial "Gesetze im Internet" consolidation, not an official ground truth (pp. 4–5).
- Claim "Paired daily consolidated snapshots with Federal Law Gazette amendments into 908 amendment and law pairs": confirmed. The snapshots are daily, 2019–2025, matched to Gazette entries (p. 3). The 908 pairs are paragraph-level comparisons drawn from 140 processed Gazettes; 148 were collected, and 8 were dropped (3 exceeded the context window, 5 were retroactive; Sec. 4.2, p. 5).
- Dataset availability (the thesis wants to reuse it): not public as far as can be verified. The paper gives no repository, data statement or licence for the 908-pair dataset; the ethics statement only says it uses publicly available Gazettes and official consolidations (p. 9). A web search found no release. The snapshot source (QuantLaw/gesetze-im-internet) is public under BSD-3-Clause; that licence covers the repository, and I did not verify the terms for the snapshot content. To reuse the benchmark, contact the authors (TUM, Grabmair group) or rebuild it from the QuantLaw archive.
- Citation metadata (authors, venue, pages 396–407, URL) matches. DOI: 10.18653/v1/2025.nllp-1.29.

---

## 20. Etcheverry et al. 2024: Algorithm for Automatic Legislative Text Consolidation

| Field | Value |
|---|---|
| Authors | Matias Etcheverry, Thibaud Real, Pauline Chavallard |
| Year | 2024 |
| Venue | Proceedings of the Natural Legal Language Processing Workshop 2024 (NLLP 2024), pp. 166–175, ACL. Also posted as arXiv:2501.16794v1 (28 Jan 2025). |
| Theme | Legal consolidation |
| Type | peer-reviewed paper (workshop) |
| Landing page | <https://aclanthology.org/2024.nllp-1.13/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match |
| Downloaded from | <https://aclanthology.org/2024.nllp-1.13.pdf> |
| File | `20-etcheverry-2024-consolidation/consolidation.pdf` (10 pages) |
| Code / data | Dataset: <https://huggingface.co/datasets/DoctrineAI/legal_consolidation> (link taken from the arXiv HTML footnote; checked via the HF API on 2026-12-13: public, not gated, French, licence "ludov.1.0" (presumably Etalab Licence Ouverte; LICENSE file not opened), last modified 2024-03-18). No code found. |
| Cite as | Etcheverry, M., Real, T., & Chavallard, P. (2024). Algorithm for automatic legislative text consolidation. In *Proceedings of the Natural Legal Language Processing Workshop 2024* (pp. 166–175). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.nllp-1.13 |

### Summary

The paper automates consolidation of French legislation, with a focus on the annual finance bill (PLF), which amends the General Tax Code. Each sample is a triplet (existing article, modification section, modified article) built from Légifrance links. Only articles modified once were kept, giving 3,124 triplets, and a curated subset of 1,784 (pp. 3–4, 6). The authors fine-tune 4-bit-quantised OpenLLaMA models with LoRA to generate the amended article directly. They compare this with a CamemBERT span-extraction baseline and with GPT-3.5 and GPT-4. On a harder test set drawn from the previous year's PLF, average word error was 36.2 for span extraction (single modifications only), 20.7 for OpenLLaMA-13b, 44.8 for GPT-3.5 and 9.41 for GPT-4 (Table 5, p. 7). In a live run on the 2024 finance bill (1,399 simple modifications to 606 articles), OpenLLaMA-13b could process only 49.8% of cases because of its context size, and 63.2% of those were correct. GPT-4 failed on 8.7% of cases (all involving tables) and was correct on 61.4% (pp. 7–8).

### Relevance to AmendRAG

- A second consolidation baseline from another civil-law system. Its three operation types (deletion, addition, substitution; p. 1) match the "streichen / einfügen / ersetzen" vocabulary of German amending instructions. It also offers a public, openly licensed triplet dataset that could be used for a cross-jurisdiction sanity check.
- It only rewrites article text, and only for articles amended once. It does not model effective dates, chains of amendments, applicability scope or question answering, all of which the thesis targets.

### Checks

No proposal claims were given for this item. The citation (authors, title, venue, pages 166–175, URL) matches the landing page. A later arXiv copy exists (2501.16794v1, 2025) whose comment field states the NLLP 2024 publication. Cite the ACL version. The dataset link is not visible in the PDF text (it is a hyperlink on "Link to dataset"); I took it from the arXiv HTML. The "ludov.1.0" licence identifier was read from the HF card metadata; I did not open the LICENSE file.

---

## 21. Ogawa et al. 2008: Automatic Consolidation of Japanese Statutes Based on Formalization of Amendment Sentences

| Field | Value |
|---|---|
| Authors | Yasuhiro Ogawa, Shintaro Inagaki, Katsuhiko Toyama (Nagoya University) |
| Year | 2008 |
| Venue | New Frontiers in Artificial Intelligence: JSAI 2007 Conference and Workshops, LNCS 4914, pp. 363–376, Springer |
| Theme | Legal consolidation and German amendment drafting |
| Type | peer-reviewed paper |
| Landing page | <https://doi.org/10.1007/978-3-540-78197-4_34>: checked 2026-12-13 with Playwright: HTTP 200, title, all three authors and pages 363–376 match |
| Downloaded from | <https://link.springer.com/content/pdf/10.1007/978-3-540-78197-4_34.pdf>. This is the publisher PDF, fetched 2026-12-14 through the University of Kaiserslautern library subscription. It is not open access. |
| File | `21-ogawa-2008-japanese-consolidation/japanese-consolidation.pdf` (14 pages, licensed publisher copy) |
| Code / data | none |
| Cite as | Ogawa, Y., Inagaki, S., & Toyama, K. (2008). Automatic consolidation of Japanese statutes based on formalization of amendment sentences. In *New Frontiers in Artificial Intelligence: JSAI 2007* (LNCS 4914, pp. 363–376). Springer. https://doi.org/10.1007/978-3-540-78197-4_34 |

Access: Springer subscription. The copy here came through the university library.

### Summary

The paper restores former versions of Japanese statutes by applying amendment acts to the original text one after another. For this it formalises Japanese amending clauses (abstract, p. 363).

- Corpus (pp. 365–367). 8,114 amendment sentences from 192 acts enacted in 2002 use only six main verbs: replace, add, delete, set, attach and shift. "Replace" is the most frequent at 52.0% (Table 1). An extraction tool recovers amendment sentences with 98.6% recall and 99.0% precision.
- Method. Every amendment clause matches one of sixteen regular expressions (Table 2). A matched clause becomes one of eleven *function forms* (Table 3), which a consolidator applies to an XML tree of the statute. Clauses are applied in order of the amendment acts' enforcement dates, then in their order of appearance.
- Experiment (Section 4, pp. 372–373). The first versions of 17 acts were consolidated with 1 to 16 amendment acts each: 965 clauses, giving 1,164 function forms. The result was compared with the current versions in an existing database: 4,332 of 4,355 leaf texts were identical. Of the 23 errors, 19 were typos in the source texts and only 2 were system errors (Table 5).

### Relevance to AmendRAG

- A small operation set. Amending instructions use a small, closed set of operations (replace, add, delete, renumber, attach, shift). That supports the thesis's constrained change-event operations. The German *Handbuch der Rechtsförmlichkeit* (entry 23) gives the German counterpart.
- What it leaves open. It produces consolidated *text*, ordered by enforcement date. It has no applicability scopes, no transitional regimes co-existing for different cases, and no QA. This is exactly the "consolidation is decades-old" prior work the proposal cites, and it fits the consolidate-then-retrieve baseline (B4).

### Checks

The citation in the proposal is confirmed (LNCS 4914, pp. 363–376). The DOI was missing: 10.1007/978-3-540-78197-4_34. The proposal's general claim, that applying amendments to produce the in-force text is a decades-old task, is supported.

---

## 22. Arnold-Moore 1995: Automatically Processing Amendments to Legislation

| Field | Value |
|---|---|
| Authors | Timothy Arnold-Moore (Royal Melbourne Institute of Technology) |
| Year | 1995 |
| Venue | Proceedings of the 5th International Conference on Artificial Intelligence and Law (ICAIL '95), pp. 297–306, ACM |
| Theme | Legal consolidation |
| Type | peer-reviewed paper |
| Landing page | <https://dl.acm.org/doi/10.1145/222092.222264>: the headless browser was blocked by Cloudflare on 2026-12-13. On 2026-12-14 the interactive Playwright browser opened it: title, sole author and ICAIL '95 match. The proposal's ResearchGate link returns 403 and was not used. |
| Downloaded from | <https://dl.acm.org/doi/pdf/10.1145/222092.222264> (ACM "Free Access"; fetched in the interactive browser) |
| File | `22-arnoldmoore-1995-amendments/arnold-moore-1995.pdf` (10 pages) |
| Code / data | none |
| Cite as | Arnold-Moore, T. (1995). Automatically processing amendments to legislation. In *Proceedings of the 5th International Conference on Artificial Intelligence and Law (ICAIL '95)* (pp. 297–306). ACM. https://doi.org/10.1145/222092.222264 |

### Summary

The paper describes an Amendment Processing System (APS). It takes Australian Amending Acts encoded in SGML and produces a database holding every resulting version of the Principal Act (abstract, p. 297).

- Motivation (pp. 297–298). Lawyers need "the law as it was" on the date of the facts, not the current text. The paper's example is an accident on 1 June 1981. Manual consolidations were not reprinted after every amendment.
- Parser. A natural-language module built on an augmented transition network (ATN), written in NU-Prolog, parses each amending section into a *frame*. The frame records: the source element, the target element, the commencement time, the amendment type, the old text and which occurrence of it, the new text, and the text before and after it (p. 299). The frames then become database transactions that add new versions.
- Commencement. Section 4.3 (p. 302) treats commencement explicitly. A day is the smallest unit of time. Different elements can commence at different times. An amending Act can come into force after a later amendment to the same Act, and Australian legislation can be retrospective. In those cases the amendments must be applied to several versions, by undoing later changes and re-applying them.
- Evaluation (p. 305). Informal: 10 small federal Acts. After small extensions to the ATN for the first four amending Acts, all later ones were handled with one exception. That exception was an amending section whose wording depended on when another Act commenced.

### Relevance to AmendRAG

- Historical root of the change event. The thesis's change event (target, operation, effective date, source passage) closely matches Arnold-Moore's amendment frame (target, type, commencement time, source element, old and new text). The thesis should credit this lineage.
- Already raises hard cases from the thesis. It covers elements commencing at different times, out-of-order and retrospective commencement, and wording conditional on another Act's commencement. That last one is the case the parser failed on. It concerns *versions of text*, though. There is no applicability scope over cases, no transitional regimes that co-exist, and no question answering.

### Checks

The citation is confirmed on the ACM page and the PDF's first page. The DOI was missing from the proposal's citation: 10.1145/222092.222264. The proposal's general claim, that applying amendments to produce the in-force text is a decades-old task, is supported. The earlier version of this entry was written from secondary sources only and has been replaced with this full-text summary.

---

## 23. BMJ 2024: Handbuch der Rechtsförmlichkeit (4th edition)

| Field | Value |
|---|---|
| Authors | Bundesministerium der Justiz (ed.). Prepared by Referat DA1 "Rechtsprüfung; Gesetzesredaktion" (foreword by Marco Buschmann; introduction signed by Wiebke Gerds, pp. 3–5) |
| Year | 2024 (4th, fully revised edition; previous edition 2008; first edition 1991; p. 2) |
| Venue | Published in the Bundesanzeiger as BAnz AT 31.10.2024 B4 (31 October 2024). Issued as recommendations under § 42(4) and § 62(2) GGO (p. 1). |
| Theme | Legal consolidation and German amendment drafting |
| Type | standard (official federal drafting guide) |
| Landing page | <https://www.bmjv.de/SharedDocs/Downloads/DE/Fachpublikationen/HdR_2024.pdf> (official BMJV publication page): checked 2026-12-13 with Playwright: HTTP 200, title "Handbuch der Rechtsförmlichkeit", "4. vollständig überarbeitete Auflage 2024". The HTML edition <https://hdr4.bmj.de/Webs/HDR/DE/Home/home_node.html> also answered HTTP 200 with the same edition. <https://hdr.bmj.de/> refused the connection. |
| Downloaded from | <https://www.bmjv.de/SharedDocs/Downloads/DE/Fachpublikationen/HdR_2024.pdf?__blob=publicationFile&v=4> |
| File | `23-bmj-2024-handbuch-rechtsfoermlichkeit/handbuch-rechtsfoermlichkeit.pdf` (412 pages; the Bundesanzeiger print, "Seite n von 412"; printed page numbers equal PDF page numbers) |
| Code / data | none (the official Bundesanzeiger PDF of the same text also exists: <https://www.bundesanzeiger.de/pub/publication/E65nEInC0DOv7NpXRZh/content/240911001484M001/BAnzAT31102024B400.pdf>, HTTP 200, PDF, not saved) |
| Cite as | Bundesministerium der Justiz (Ed.). (2024). *Handbuch der Rechtsförmlichkeit: Empfehlungen des Bundesministeriums der Justiz für die rechtsförmliche Gestaltung von Gesetzen und Rechtsverordnungen nach § 42 Absatz 4 und § 62 Absatz 2 der Gemeinsamen Geschäftsordnung der Bundesministerien* (4th ed.). Bundesanzeiger, BAnz AT 31.10.2024 B4. https://www.bmjv.de/SharedDocs/Downloads/DE/Fachpublikationen/HdR_2024.pdf |

### Summary

This is the federal government's official drafting guide. Part D (Teil D, pp. 238–326) covers amending laws. References below use the handbook's margin numbers (Rn.) and page numbers.

*Amendment technique.* An amending law is divided into articles, one per amended principal act (Stammgesetz). Each article holds all changes to that act that take effect at the same time (Rn. 462, p. 242). Each article starts with a standard opening sentence (Eingangssatz): the full citation of the act, with the date of the last complete text, the Gazette reference and the last amendment, followed by "wird wie folgt geändert:" (Rn. 465–466, p. 243). Each amending instruction (Änderungsbefehl) must state, without room for interpretation, three things: the place (Änderungsstelle), the type of change, and the exact text that is removed or added (Rn. 468, p. 245). The guide prefers replacing a whole structural unit (Revision) over word-level edits inside a unit (Binnenrevision) (Rn. 464, pp. 242–243).

*Operations.* The 4th edition reduces the standard instructions to four (Rn. 469, pp. 245–246):
- "… wird/werden … gestrichen" (delete; Rn. 482 ff., p. 253);
- "… wird/werden … eingefügt" (insert, anchored with "Nach …" or, as an exception, "Vor …"; Rn. 491 ff., pp. 256–257);
- "… wird/werden durch … ersetzt" (replace; in effect delete plus insert; Rn. 500 ff., p. 261);
- "… wird/werden zu …" (renumber, shifting units up or down; Rn. 508 ff., pp. 265–266).

The older verbs "aufheben", "voranstellen", "anfügen" and "fassen" were dropped because they caused errors (p. 246). Repeal of a whole act is no longer an amending instruction. It is done by an Außerkrafttreten provision (pp. 255–256; Rn. 554, 601).

*How targets are cited.* Targets are named by structural units written out in full: § 2 Absatz 3 Satz 1 Nummer 2 Buchstabe a Doppelbuchstabe bb (Rn. 77, p. 77). Several units are combined with plural and "bis", and "§§" is doubled (Rn. 78). For word-level edits the instruction starts "In [unit] wird die Angabe „…" …". Any quoted text fragment is called an "Angabe"; the old distinctions between word, phrase and wording were abolished (Rn. 476–477, pp. 249–250). "jeweils" marks a change to every occurrence (Rn. 479, p. 252). Sentences are counted but never renumbered; "neu" marks a sentence that has shifted (Rn. 480, p. 252). Instructions follow the order of the text and are numbered 1., a), aa), aaa) (Rn. 470–472, pp. 246–247).

*In-force dates.* Every law should state its in-force date (Art. 82(2) GG). The default is the 14th day after the Gazette issue (Rn. 156, p. 109). The standard forms are: "tritt am Tag nach der Verkündung in Kraft" (Rn. 161); a fixed date, effective at 0:00 (Rn. 162); or a dating instruction (Datierungsbefehl) that the Gazette office resolves to a date (Rn. 164–165, p. 112). Further cases are conditional (Rn. 169), split (gespaltenes) (Rn. 171 ff.) and retroactive (Rn. 175 ff.) entry into force. In an omnibus law (Mantelgesetz), the last article, "Inkrafttreten", must give the date for every article and may name individual instructions, e.g. "Artikel 2 Nummer 7" (Rn. 596–598, pp. 312–313). Changes to the same text at different dates need separate articles in chronological order. The later article opens with a shortened sentence that points to the earlier article (Mehrfachänderung, Rn. 539–540, pp. 283–284). A change that is promulgated but not yet in force is "schwebend wirksam". If it must be overtaken, a three-step procedure is prescribed (Rn. 541–543, pp. 285–287). Changes taking effect on the same day apply in order of promulgation (Rn. 545, p. 288). Amending instructions may not be time-limited (Rn. 551). A temporary change is written as a second, opposite instruction with a later in-force date, which restores the earlier text (Rn. 548–553, pp. 289–291).

*Transitional provisions.* Transitional provisions always go into the principal act, usually in the final provisions, and never into a separate article of the amending law (no "Regelungsreste") (Rn. 559–560, pp. 297–298). They should be tied to facts or legal relationships that already exist at the date of change. They usually name the cut-off date or a dating instruction, for example "Anlagen, die vor dem … errichtet wurden …" (Rn. 567, pp. 300–301). They should name the old version that still applies, for example "in der bis einschließlich … geltenden Fassung weiter anzuwenden" (Rn. 568, p. 301). They may also adapt the new law (Rn. 569, p. 302). Rn. 157 (p. 109) separates the existence of a law (promulgation), its validity (in force) and its application (application rules).

### Relevance to AmendRAG

- The authoritative source for the change-operation vocabulary (delete / insert / replace / renumber) and for how targets, in-force dates and transitional rules are expressed in German federal amending laws. It can serve directly as the schema and extraction guideline for change events.
- It names the phenomena the thesis models. Reversal appears as temporary amendments undone by opposite instructions (Rn. 549, 553). Transitional applicability tied to a case's anchor date appears in Rn. 567–568. Validity is kept apart from application in Rn. 157. The thesis can cite these to justify that its scopes and dates come from the drafting rules themselves.

### Checks

- Edition: the 4th, fully revised edition of 2024 is confirmed on the title page (p. 1), the BMJV page and the hdr4 HTML edition. Published as BAnz AT 31.10.2024 B4. No 5th edition was found (web search, 2026-12-13; the BMJV page lists only the 4th).
- The ministry is now called "Bundesministerium der Justiz und für Verbraucherschutz" (BMJV): bmj.de redirects to bmjv.de. The 2024 edition was issued under the name "Bundesministerium der Justiz".
- Rn. numbering changed from the 3rd edition (2008), so older citations (e.g. "3. Auflage Rn. 629") do not carry over.
- Text extraction: headings and margin numbers in the PDF use a shifted font encoding. I decoded them by shifting each character back one position, then checked against the table of contents and in-text cross-references. Recheck section numbers in the PDF before quoting.

---

## 24. Coupette et al. 2021: Measuring Law Over Time: A Network Analytical Framework with an Application to Statutes and Regulations in the United States and Germany

| Field | Value |
|---|---|
| Authors | Corinna Coupette, Janis Beckedorf, Dirk Hartung, Michael Bommarito, Daniel Martin Katz (Coupette and Beckedorf share first authorship) |
| Year | 2021 (received 25 Jan 2021, accepted 29 Apr 2021, published 28 May 2021) |
| Venue | Frontiers in Physics, Vol. 9, Article 658463 (Social Physics section; Research Topic "The Physics of the Law") |
| Theme | Legal consolidation and German amendment drafting |
| Type | peer-reviewed paper (journal article, open access, CC BY) |
| Landing page | <https://doi.org/10.3389/fphy.2021.658463> → <https://www.frontiersin.org/journals/physics/articles/10.3389/fphy.2021.658463/full>: checked 2026-12-13 with Playwright: HTTP 200, title, authors, volume 9 and article 658463 match |
| Downloaded from | <https://www.frontiersin.org/journals/physics/articles/10.3389/fphy.2021.658463/pdf> |
| File | `24-coupette-2021-measuring-law/measuring-law.pdf` (23 pages) |
| Code / data | Dataset (preprocessed graphs, US and DE): <https://doi.org/10.5281/zenodo.4660133> (checked via the Zenodo API: open access, licence CC BY-NC-ND 4.0, one 17.7 GB zip). Code: <https://github.com/QuantLaw/Measuring-Law-Over-Time> (public; GitHub reports licence "Other"), release <https://doi.org/10.5281/zenodo.4660191> (CC BY 4.0). Further repositories (legal-data-preprocessing, legal-data-clustering) are listed in the Data Availability Statement (pp. 21–22). |
| Cite as | Coupette, C., Beckedorf, J., Hartung, D., Bommarito, M., & Katz, D. M. (2021). Measuring law over time: A network analytical framework with an application to statutes and regulations in the United States and Germany. *Frontiers in Physics, 9*, Article 658463. https://doi.org/10.3389/fphy.2021.658463 |

### Summary

The paper models codified law as dynamic, multi-dimensional document networks. Nodes are structural elements, and edges are hierarchy, sequence and resolved section-level references. It applies the model to annual end-of-year snapshots of US federal law (USC, CFR) and German federal statutes and regulations for 1998–2019 (pp. 3–4). The German raw data came from juris GmbH under licence (p. 4). Between 1998 and 2019, German statutes grew from 5.0M to 7.7M tokens (+54%) and from 86.4K to 144.6K references (+67%). German regulations grew from 3.9M to 5.4M tokens (+39%) (Table 2, p. 8). In the US, CFR tokens grew from 43.9M to 84.3M (+92%) and CFR references by 159% (Table 2). The authors conclude that US federal law is increasingly dominated by regulations, while German federal law remains driven by statutes (abstract, p. 9). German totals fell from 2005 to 2006, which the authors attribute to eight legal clean-up laws (Rechtsbereinigungsgesetze) in 2006 (p. 9). The framework also tracks individual documents over time through clustering (pp. 5–7).

### Relevance to AmendRAG

- Motivation: it quantifies how much and how fast German federal law changes, which supports the claim that amendment-aware QA matters.
- As a data source it is limited. The released data are annual, end-of-year graph snapshots of the whole corpus (preprocessed; German raw text from juris is not public). They are not amendment-level version histories with Gazette links or in-force dates. They give no partial supersession, transitional provisions or scope. For German version data, the QuantLaw daily "gesetze-im-internet" archive (used by item 19) is the closer fit.

### Checks

Authors, volume (9) and article number (658463) are confirmed against the PDF (p. 1) and the landing page metadata. Publication date: 28 May 2021. The landing page's `citation_online_date` of 2021-04-29 is the acceptance date. The given citation lacks the volume and article number; add "9, Article 658463". Dataset licence is CC BY-NC-ND 4.0, which forbids derivatives and commercial use; this matters if the thesis wants to redistribute a modified subset. The German raw input is not public (Data Availability Statement, p. 21).

---

# Models of legal change and time

## 25. Temporal dimensions: Temporal Dimensions in Rules Modelling

| Field | Value |
|---|---|
| Authors | Monica Palmirani, Guido Governatori, Giuseppe Contissa |
| Year | 2010 |
| Venue | Legal Knowledge and Information Systems: JURIX 2010 (ed. R. Winkels), Frontiers in Artificial Intelligence and Applications vol. 223, IOS Press, pp. 159–162 (short paper) |
| Theme | Models of legal change and time |
| Type | peer-reviewed paper (4-page short paper) |
| Landing page | <https://doi.org/10.3233/978-1-60750-682-9-159> (resolves to <https://ebooks.iospress.nl/publication/6309>): checked 2026-12-13 with Playwright: HTTP 200, title, authors, pages 159–162 and FAIA vol. 223 match. Not open access at IOS Press (guest access shows the abstract only). |
| Downloaded from | <http://www.governatori.net/papers/2010/jurix2010dimensions.pdf> (author's copy, linked from <http://www.governatori.net/publications.html>) |
| File | `25-palmirani-2010-temporal-dimensions/temporal-dimensions.pdf` (4 pages) |
| Code / data | none found |
| Cite as | Palmirani, M., Governatori, G., & Contissa, G. (2010). Temporal dimensions in rules modelling. In R. Winkels (Ed.), *Legal Knowledge and Information Systems: JURIX 2010* (Frontiers in Artificial Intelligence and Applications, Vol. 223, pp. 159–162). IOS Press. https://doi.org/10.3233/978-1-60750-682-9-159 |

### Summary

The paper extends LKIF-Rules, the rule markup language of the ESTRELLA project, with a native model of legal time (p. 1). It argues that rule standards such as RIF, RuleML and LKIF-Rules let users define temporal predicates but have no built-in temporal model, and that the legal domain needs at least three time axes: time in force, time of efficacy and time of application, each an interval bounded by start and end events (p. 1, point b). The extension adds a `meta` block with `sources` (links from rule sentences to text fragments by URI), `events` (dated events) and `timesInfo` (intervals typed as `inforce`, `efficacy` or `application`, optionally with a duration), and attaches these time blocks separately to the rule, its head and its body sentences (pp. 2–3, Figs. 1–5). A worked example models the 2007 UK order that suspended Section 25 of the Terrorism Act 2006, so that a reasoner can answer "14 days" or "28 days" for the detention term depending on the date (p. 3, Figs. 5–6). There is no evaluation; future work points to non-monotonic reasoning about retroactivity, suspension and annulment (p. 4).

### Relevance to AmendRAG

- Positioning and vocabulary: it is a compact source for the distinction between when a provision is in force, when it is effective and when it applies, which maps onto the thesis's split between effective date and case anchor date (transitional applicability).
- It is a hand-written markup proposal with no extraction from text and no QA evaluation. The thesis automates the step from amendment text to time-stamped change events and evaluates it on questions.

### Checks

Proposal claim "Distinguishes a norm's time in force, its efficacy and its application": confirmed (p. 1, point b; `timeType` values `inforce`, `efficacy`, `application` on p. 2). Citation (authors, year, pages 159–162, IOS Press) confirmed against the IOS Press page. The academia.edu link from the proposal could not be opened: it shows a Cloudflare bot check (BLOCKED, <https://www.academia.edu/73798237/Temporal_Dimensions_in_Rules_Modelling>); a web search listing for that URL shows the same title and abstract, so it very likely points to this paper, but this was not verified on the page itself. The PDF was taken from the second author's website, not from academia.edu. The EUI Cadmus record gives a wrong DOI suffix (…-163); the correct DOI per IOS Press is 10.3233/978-1-60750-682-9-159. The author copy has a JURIX 2010 / IOS Press footer but no page numbers.

---

## 26. Norm modifications: Norm Modifications in Defeasible Logic

| Field | Value |
|---|---|
| Authors | Guido Governatori, Monica Palmirani, Régis Riveret, Antonino Rotolo, Giovanni Sartor |
| Year | 2005 |
| Venue | Legal Knowledge and Information Systems: JURIX 2005, the Eighteenth Annual Conference (eds. M.-F. Moens and P. Spyns), Frontiers in Artificial Intelligence and Applications vol. 134, IOS Press, pp. 13–22 |
| Theme | Models of legal change and time |
| Type | peer-reviewed paper |
| Landing page | <https://jurix.nl/pdf/j05-03.pdf>: checked 2026-12-13 with Playwright: HTTP 200, serves the PDF directly (JURIX Foundation site); title and all five authors match. No IOS Press DOI page was found for this volume. Pages 13–22 confirmed from the DBLP table of contents (<https://vldb.org/dblp/db/conf/jurix/jurix2005.html>, via WebFetch) and the first author's publication list (<http://www.governatori.net/publications.html>). |
| Downloaded from | <https://jurix.nl/pdf/j05-03.pdf> |
| File | `26-governatori-2005-norm-modifications/norm-modifications.pdf` (10 pages) |
| Code / data | none found |
| Cite as | Governatori, G., Palmirani, M., Riveret, R., Rotolo, A., & Sartor, G. (2005). Norm modifications in defeasible logic. In M.-F. Moens & P. Spyns (Eds.), *Legal Knowledge and Information Systems: JURIX 2005* (Frontiers in Artificial Intelligence and Applications, Vol. 134, pp. 13–22). IOS Press. |

### Summary

The paper builds a temporalised Defeasible Logic in which rules, literals and rule validity carry time stamps, written `(a:t ⇒ b:t′):t″`, where t″ is the time the rule is in force (p. 2). It sorts norm modifications into four categories: textual changes (repeal, replacement, integration, relocation), changes of scope (derogation, extension), temporal changes (to the dates of force, efficacy or application) and changes to the normative system (p. 1). It then formalises three of them as meta-rules that output rules: annulment (the rule is replaced by the empty rule, ex tunc), partial and total substitution, and derogation (pp. 4–5). Table 1 lists the basic conflicts between these modifications, which arise only when two modifications apply at the same instant (p. 6). Section 5 shows how retroactive annulment, substitution and derogation are handled by evaluating conclusions from a "viewpoint" time, which gives branching version chains (pp. 9–10). There is no implementation or evaluation.

### Relevance to AmendRAG

- Positioning and vocabulary: its split into textual, scope and temporal changes and its explicit treatment of partial substitution and derogation match the thesis's change-event operations (replace part of a rule, narrow its scope) and its notion of partial supersession.
- The viewpoint time (which version of the system one reasons from) versus the time a conclusion holds is the logical counterpart of the thesis's reference date versus case anchor date. The paper does not extract modifications from text and has no QA or retrieval component; the thesis fills that gap.

### Checks

Proposal claim "Splits norm modifications into changes of text, scope and time": partly confirmed. The paper names four categories, not three: textual changes, changes of scope, temporal changes and normative-system changes (p. 1), and it then formalises only substitution, derogation and annulment. Page numbers: the proposal gives none; the correct range is pp. 13–22 (DBLP and author's list). The jurix.nl PDF is a pre-publication copy: its header reads "Book Title / Book Editors / IOS Press, 2003" and pages are numbered 1–10, and it misspells the fourth author's first name as "Antonio" (correct: Antonino). The EUI Cadmus record wrongly lists the paper under JURIX 2006 (ed. van Engers) with year 2006; the correct volume is JURIX 2005 (eds. Moens and Spyns, FAIA 134).

---

## 27. Abrogation and annulment: Changing Legal Systems: Legal Abrogations and Annulments in Defeasible Logic

| Field | Value |
|---|---|
| Authors | Guido Governatori, Antonino Rotolo |
| Year | 2010 |
| Venue | Logic Journal of the IGPL 18(1), pp. 157–194 (Oxford University Press) |
| Theme | Models of legal change and time |
| Type | peer-reviewed paper (journal article) |
| Landing page | <https://doi.org/10.1093/jigpal/jzp075>: checked 2026-12-13 with Playwright: BLOCKED (redirects to academic.oup.com, HTTP 403, Cloudflare "Just a moment…" page), so title and authors could not be confirmed on the publisher page. Volume 18(1), pages 157–194 and the DOI are confirmed by the first author's publication list (<http://www.governatori.net/publications.html>) and by DBLP (journals/igpl/GovernatoriR10, seen in search results; dblp.org itself returned a bot block). |
| Downloaded from | <http://www.governatori.net/papers/2010/igpl10normchange.pdf> (author's preprint, linked from the author's publication list) |
| File | `27-governatori-2010-abrogation-annulment/abrogation-annulment.pdf` (41 pages) |
| Code / data | none found |
| Cite as | Governatori, G., & Rotolo, A. (2010). Changing legal systems: Legal abrogations and annulments in defeasible logic. *Logic Journal of the IGPL, 18*(1), 157–194. https://doi.org/10.1093/jigpal/jzp075 |

### Summary

The paper asks how to represent two kinds of norm removal in Defeasible Logic: annulment, which works ex tunc and removes all of a norm's effects, and abrogation, which works ex nunc, so a case whose facts predate the abrogation can still be decided under the old norm (pp. 2–4). It first tries belief-set revision and base revision of defeasible theories and concludes that both capture these changes only partially and cannot express retroactivity (Section 3, pp. 6–17; conclusion p. 35). It then models a legal system as a time series of versions ("norm repositories") LS(t1), LS(t2), …, with two time-lines: an outer one across versions and an inner one within each version, so that retroactive changes are reasoned about "from the viewpoint" of the current version (Section 4, pp. 17–18, Fig. 1). A Temporal Defeasible Logic labels rules with validity and effectiveness times and supports meta-rules whose conclusions are rules (Section 5, pp. 19–29). Abrogation is modelled by replacing a rule's content with the empty rule from a given time, while annulment additionally blocks the persistence of derived conclusions across repositories, using auxiliary rules that mark direct and indirect effects as revoked (Section 6, pp. 29–34, Fig. 4, Example 5). The work is purely formal; there is no implementation or evaluation.

### Relevance to AmendRAG

- Method component and terminology: the two time-lines (version of the legal system vs. time within that version) and the ex nunc vs. ex tunc distinction give a formal basis for the thesis's repeal semantics and for answering by case anchor date: an abrogated rule still applies to facts dated before the abrogation (p. 3, p. 32).
- It notes that an annulment can itself be "subsequently undone" (p. 32) but does not model such reversals in detail; the thesis handles reversal (a later amendment restoring an earlier rule) operationally, through deterministic replay of extracted change events. The paper has no text extraction, retrieval or QA.

### Checks

The proposal's description ("formalises abrogation vs. annulment") is confirmed. Citation details (authors, Logic Journal of the IGPL 18(1):157–194, 2010, DOI 10.1093/jigpal/jzp075) agree with the author's list and DBLP. The downloaded file is the authors' preprint; its first page states "This is the preprint version of the article … accepted for publication in the Logic Journal of the IGLP [sic] © Oxford University Press, 2010" (p. 1), so its page numbers (1–41) differ from the journal's 157–194. Access: the publisher page is behind a Cloudflare check for automated browsers and is paywalled; use the university library via the DOI for the version of record.

---

## 28. Temporal XML norms: Temporal Modelling and Management of Normative Documents in XML Format

| Field | Value |
|---|---|
| Authors | Fabio Grandi, Federica Mandreoli, Paolo Tiberio |
| Year | 2005 |
| Venue | Data & Knowledge Engineering 54(3), pp. 327–354 (Elsevier) |
| Theme | Models of legal change and time |
| Type | peer-reviewed paper (journal article) |
| Landing page | <https://doi.org/10.1016/j.datak.2004.11.002>: checked 2026-12-13 with Playwright: resolves to linkinghub.elsevier.com (HTTP 200), but ScienceDirect served an error page ("There was a problem providing the content you requested"), which blocks automated browsers, so the publisher page could not be read. Title, the three authors, volume 54(3) and the DOI are confirmed by the first author's publication list (<https://www-db.disi.unibo.it/people/fgrandi/papers/pubs.html>) and by DBLP (journals/dke/GrandiMT05, seen in search results; dblp.org returned a bot block). Pages 327–354 come from DBLP; the author's list has a typo ("pp. 327-254"). |
| Downloaded from | <https://www-db.disi.unibo.it/people/fgrandi/papers/DKE-TNorm.pdf> (author's preprint, linked from the author's publication list) |
| File | `28-grandi-2005-temporal-xml-norms/temporal-xml-norms.pdf` (33 pages) |
| Code / data | none found |
| Cite as | Grandi, F., Mandreoli, F., & Tiberio, P. (2005). Temporal modelling and management of normative documents in XML format. *Data & Knowledge Engineering, 54*(3), 327–354. https://doi.org/10.1016/j.datak.2004.11.002 |

### Summary

The paper presents a temporal XML data model for versioned Italian norms, built in an Italian research project on "the dynamics of norms in time" (pp. 2–3). It uses four time dimensions: publication time (fixed, global to the document), validity time (when a norm part is in force), efficacy time (when it can be applied to a case; an abrogated norm may keep efficacy for pending cases) and transaction time (when it is stored in the system) (pp. 4–5). Each version of an XML node is stamped with a temporal element in the three-dimensional space validity × efficacy × transaction, with inheritance constraints between parent and child nodes (pp. 5–9, Figs. 1–2). All modification types (abrogation, substitution, integration, prorogation, suspension) are mapped onto two lossless operators, `changeText` and `changeTime` (pp. 10–18, Figs. 6–7), and queries combine keywords with temporal constraints, returning reconstructed ("timesliced") versions (Section 4, pp. 18–20). A prototype on Oracle was tested on synthetic collections of 1,000 to 5,000 generated documents (24–120 MB); selection took 343 ms to 1.096 s on the smallest and 1.432 to 4.064 s on the largest set, temporal metadata columns made queries up to 127 times faster than plain XPath over the XML, and reconstructing a norm took about 1 second on average (pp. 23–25, Fig. 9). The authors note that tests on a real legal repository are future work (p. 29).

### Relevance to AmendRAG

- Method component and positioning: this is the classic database treatment of point-in-time reconstruction of consolidated norm text. Its example (a court today judging a 2001 act must use the version in force in 2001, p. 3) and its separation of validity and efficacy time are close to the thesis's case-anchor-date question. Its transaction time corresponds to the thesis's provenance of when a change was recorded.
- It assumes modifications are already structured (operator calls with paths and time parameters); it does not extract them from amendment text, has no notion of applicability scope beyond time, and is evaluated only for speed on synthetic data. The thesis adds LLM extraction of change events, scope conditions and QA evaluation.

### Checks

Authors: the full list is Fabio Grandi, Federica Mandreoli, Paolo Tiberio (three authors; the proposal's "verify the full author list" is now resolved, no further authors). The proposal's description "multi-dimensional time for versioned norms (publication, validity, efficacy, transaction)" is confirmed (abstract p. 1; definitions p. 4). Note that publication time is kept outside the versioning mechanism; versions are stamped only on validity, efficacy and transaction time (p. 5). The downloaded file is the authors' preprint ("Preprint submitted to Elsevier Science 9 July 2004", p. 1), so its page numbers (1–33) differ from the journal's 327–354. Access: the version of record is paywalled on ScienceDirect; use the university library via the DOI.

---

## 29. LegalRuleML: From Metamodel to Use Cases

| Field | Value |
|---|---|
| Authors | Tara Athan, Harold Boley, Guido Governatori, Monica Palmirani, Adrian Paschke, Adam Wyner |
| Year | 2013 |
| Venue | RuleML 2013 (Theory, Practice, and Applications of Rules on the Web), L. Morgenstern et al. (eds.), LNCS 8035, pp. 13–18, Springer (tutorial paper) |
| Theme | Models of legal change and time |
| Type | peer-reviewed paper (6-page tutorial) |
| Landing page | <https://doi.org/10.1007/978-3-642-39617-5_4> → <https://link.springer.com/chapter/10.1007/978-3-642-39617-5_4>: checked 2026-12-13 with Playwright: HTTP 200, title and all six authors match, pp. 13–18 |
| Downloaded from | <https://link.springer.com/content/pdf/10.1007/978-3-642-39617-5_4.pdf>. This is the publisher PDF, fetched 2026-12-14 through the University of Kaiserslautern library subscription. It is not open access. |
| File | `29-athan-2013-legalruleml/legalruleml.pdf` (6 pages, licensed publisher copy) |
| Code / data | The OASIS LegalRuleML Core Specification is the standard this tutorial introduces (not opened here). |
| Cite as | Athan, T., Boley, H., Governatori, G., Palmirani, M., Paschke, A., & Wyner, A. (2013). LegalRuleML: From metamodel to use cases. In *Theory, Practice, and Applications of Rules on the Web: RuleML 2013* (LNCS 8035, pp. 13–18). Springer. https://doi.org/10.1007/978-3-642-39617-5_4 |

Access: Springer subscription. The copy here came through the university library.

### Summary

This is a 6-page tutorial paper (read in full) introducing LegalRuleML, the OASIS standard that extends RuleML to legal norms. The committee's goals (pp. 13–14) are:
- to link natural-language provisions with formal rules;
- to combine NLP and information extraction with Semantic Web technology;
- to provide an XML standard expressive enough for legal reasoning;
- to support Linked Open Data.

The model (pp. 14–15) covers:
- the qualification of norms;
- defeasibility, so that exceptions are natural to express;
- deontic operators;
- temporal management;
- jurisdiction;
- an *isomorphism* that links each rule to the text units it formalises. That link must follow the norm's lifecycle, as it is "created, enter[s] into force, can be modified, and can be repealed";
- authorial tracking of who interpreted the rules.

Section 4 (pp. 15–16) shows the RDF-based metamodel, with `LegalSources` and `TimeInstants`/`TemporalCharacteristics` blocks. In the example, a rule becomes `Efficacious`, with `Starts` set at a given instant. The paper reports no evaluation.

### Relevance to AmendRAG

- Point of comparison. LegalRuleML is the main standard for machine-readable legal rules, with metadata for sources, authority, time and lifecycle. It is the natural comparison point for the thesis's change-event and scoped-claim schema. Its isomorphism between rule and text is the same idea as the thesis's link from each claim to its source passage.
- A lighter target. The thesis does not author full LegalRuleML. It extracts lighter change events with an LLM. LegalRuleML's defeasibility and exceptions show what a fuller representation would need to capture.

### Checks

The citation is confirmed on the PDF's first page (L. Morgenstern et al. (Eds.), RuleML 2013, LNCS 8035, pp. 13–18).

The proposal claims "Separate times for force, efficacy and application". This is partly confirmed:
- the tutorial says norms "are affected over the time in their validity and efficacy";
- its example temporal parameters are publication, suspension and efficacy "but not applicability" (pp. 14–15);
- its code example shows entry into force and efficacy (p. 15).

So it names applicability only to exclude it from those parameters; it does not define application time as a third dimension. Cite Palmirani, Governatori & Contissa (2010, entry 25) or the OASIS LegalRuleML Core Specification for all three time types.

---

## 30. Executable governance (P2T): Executable Governance for AI: Translating Policies into Rules Using LLMs

| Field | Value |
|---|---|
| Authors | Gautam Varma Datla, Anudeep Vurity, Tejaswani Dash, Tazeem Ahmad, Mohd Adnan, Saima Rafi |
| Year | 2025 |
| Venue | preprint (arXiv); accepted to the AAAI-26 AI Governance Workshop (per arXiv comment) |
| Theme | Models of legal change and time |
| Type | preprint (workshop paper) |
| Landing page | <https://arxiv.org/abs/2512.04408>: checked 2026-12-13 with Playwright: HTTP 200, title and all six authors match. Only v1 exists (submitted 4 Dec 2025). arXiv comment: "Accepted to AAAI-26 AI Governance Workshop (in-person presentation); 10 pages, 5 figures" (read with WebFetch). |
| Downloaded from | <https://arxiv.org/pdf/2512.04408v1> |
| File | `30-datla-2025-executable-governance/executable-governance.pdf` (7 pages) |
| Code / data | <https://github.com/gautamvarmadatla/Policy-Tests-P2T-for-operationalizing-AI-governance> (opened 2026-12-14: HTTP 200, public repository with folders such as `Annotator Data`, `agents`, `policy_tests_out`) |
| Cite as | Datla, G. V., Vurity, A., Dash, T., Ahmad, T., Adnan, M., & Rafi, S. (2025). *Executable governance for AI: Translating policies into rules using LLMs* (arXiv:2512.04408). arXiv. https://doi.org/10.48550/arXiv.2512.04408 |

### Summary

The paper presents Policy→Tests (P2T), a pipeline that turns AI policy documents into machine-readable, testable rules (p. 1). Deterministic steps handle chunking (paragraph-level spans worked best), clause mining and de-duplication; an LLM extracts atomic rules under a strict JSON schema, followed by an LLM judge, minimal repair, and optional SMT contradiction checks, evidence gating and counterfactual probing (pp. 2–4, Fig. 1). Each rule records provenance (document, citation, span id), scope (actor, data domain, context), hazard, conditions, exceptions, requirement, evidence and testability (p. 3). On four documents (EU AI Act Arts. 8–15, NIST AI RMF profiles, HIPAA Privacy Rule, Microsoft Responsible AI Standard v2), the pipeline extracted 522 rules, 427 after de-duplication (Table 1, p. 3); span F1 per document ranged from 0.75 to 0.84 (Table 2, p. 4). With GPT-5-mini, adding judge and repair raised span F1 from 0.9714 to 0.9784 and slot similarity from 0.3641 to 0.3886, while de-duplication lowered coverage slightly (Table 3, p. 5); inter-annotator agreement was span κ = 0.83 (p. 5). In an appendix case study, three HIPAA-derived rules enforced as guardrails cut the overall violation rate on 60 prompts from 0.34 to 0.05 (Table 4, p. 7). The authors list as limitations that ambiguous language yields incomplete rules and that the compact DSL may not capture temporal constraints (p. 5).

### Relevance to AmendRAG

- Method component: it is a close analogue to the thesis's extraction step: an LLM emits schema-validated records with scope, conditions, exceptions and source provenance, followed by judge/repair and deterministic checks. Its evaluation design (gold set with two annotators plus adjudication, κ and α, ablations, cost per document in Table 5) is a usable template.
- It extracts static rules from a single version of each policy. It has no notion of amendments, effective dates or which version applies; the authors name temporal constraints as out of scope for the DSL (p. 5). The thesis adds change events over time and reconstruction by reference date.

### Checks

Proposal claim "LLM extraction of rules with scope, conditions and exceptions": confirmed in the text (DSL description p. 3; per-field similarities for conditions and exceptions in Table 3, p. 5). Caveat: the JSON Schema printed in the appendix ("ultra-mini", p. 7) has no `conditions` or `exceptions` fields, only `rule_id`, `source`, `scope`, `hazard`, `requirement`, `severity`, `is_testable`, `testability`, so the published schema does not match the description. Other inconsistencies: Table 2's coverage and testability-accuracy columns are identical for every document (p. 4); the text reports "five source-specific gold sets (nrules=427; per-doc n={51, 117, 42, 77, 140})" although only four documents are evaluated (p. 5). Venue: the proposal's "AAAI-26 AI Governance Workshop" is confirmed only by the arXiv comment; no workshop proceedings page was found. The arXiv comment says 10 pages and 5 figures, while v1 has 7 pages and 1 figure.

---

# Temporal data and provenance

## 31. Allen intervals: Maintaining knowledge about temporal intervals

| Field | Value |
|---|---|
| Authors | James F. Allen |
| Year | 1983 (CACM, November 1983); the downloaded file is University of Rochester TR 86 (revised), October 1983 |
| Venue | Communications of the ACM 26(11), 832–843 |
| Theme | Temporal data and provenance |
| Type | peer-reviewed paper |
| Landing page | <https://doi.org/10.1145/182.358434>: checked 2026-12-13 with Playwright: HTTP 403, Cloudflare "Just a moment..." bot check on dl.acm.org (BLOCKED). Title, author, volume, issue and pages confirmed through Crossref metadata (api.crossref.org/works/10.1145/182.358434) instead |
| Downloaded from | <https://dl.acm.org/doi/pdf/10.1145/182.358434> (CACM version, ACM open archive; fetched 2026-12-14 in the interactive browser) and <https://urresearch.rochester.edu/fileDownloadForInstitutionalItem.action?itemId=10182&itemFileId=22361> (UR Research, University of Rochester institutional repository; link found through the Semantic Scholar open-access record) |
| File | `31-allen-1983-temporal-intervals/allen-1983-cacm.pdf` (12 pages, the published CACM article); also `temporal-intervals-tr86.pdf` (45 pages, the author's technical report) |
| Code / data | none found |
| Cite as | Allen, J. F. (1983). Maintaining knowledge about temporal intervals. *Communications of the ACM, 26*(11), 832–843. https://doi.org/10.1145/182.358434 |

### Summary

Allen argues that date lines and time instants cannot represent temporal knowledge that is imprecise or only relative (PDF p. 2, abstract). He takes the interval as the primitive and defines thirteen mutually exclusive relations between an ordered pair of intervals: before, meets, overlaps, starts, during, finishes, equals and their inverses (PDF p. 8). Known relations are stored in a network whose arcs carry sets of possible relations, and new facts are added by constraint propagation over a transitivity table. Each addition costs O(N) on average, but the network needs O(N²) space, and the algorithm only guarantees consistency of three-node subnetworks; full consistency checking is exponential (PDF pp. 11–12). Reference intervals group intervals into a hierarchy to limit propagation and space (Section V, PDF pp. 12–16).

### Relevance to AmendRAG

- Method component: the thirteen relations give a precise vocabulary for comparing validity periods of change events (an amendment's effective period *overlaps*, *meets* or is *during* another) and for matching a case's anchor date against transitional scopes.
- Allen's reasoning is qualitative and works with unknown dates. AmendRAG mostly has explicit dates, so a simpler point-and-interval comparison may be enough; the thesis can cite Allen for the vocabulary rather than the propagation algorithm.

### Checks

Citation confirmed against Crossref: single author James F. Allen, CACM 26(11), 832–843, November 1983. The claim "interval relations for validity periods and scopes" fits the paper (thirteen relations, PDF p. 8). Access: the ACM DL landing page and PDF (https://dl.acm.org/doi/pdf/10.1145/182.358434) returned HTTP 403 behind Cloudflare; the ACM DL itself should offer the PDF (pre-2001 ACM backfile) when opened in a normal browser. No PDF is hosted on Allen's own home page (cs.rochester.edu/u/james lists the paper without a link). The saved file is the Rochester technical report TR 86 (revised, October 1983), which says "To appear, Commun. of the ACM, 1984" on PDF p. 2; page numbers in this entry are PDF pages of that report, not CACM pages. The repository record page for the file could not be located (the itemId in the link does not map to a public view page). A third-party copy of the CACM version exists at cse.unl.edu (a course page, not the author's), which was not used.
- Update 2026-12-14: the published CACM PDF was fetched from the ACM DL with the interactive browser and added. Page references in this entry refer to the technical report unless they say otherwise.

---

## 32. Temporal glossary: The consensus glossary of temporal database concepts — February 1998 version

| Field | Value |
|---|---|
| Authors | Christian S. Jensen and Curtis E. Dyreson (editors); Michael Böhlen, James Clifford, Ramez Elmasri, Shashi K. Gadia, Fabio Grandi, Pat Hayes, Sushil Jajodia, Wolfgang Käfer, Nick Kline, Nikos Lorentzos, Yannis Mitsopoulos, Angelo Montanari, Daniel Nonen, Elisa Peressi, Barbara Pernici, John F. Roddick, Nandlal L. Sarda, Maria Rita Scalas, Arie Segev, Richard T. Snodgrass, Mike D. Soo, Abdullah Tansel, Paolo Tiberio, Gio Wiederhold |
| Year | 1998 |
| Venue | In O. Etzion, S. Jajodia & S. Sripada (Eds.), *Temporal Databases: Research and Practice*, LNCS 1399, pp. 367–405. Springer |
| Theme | Temporal data and provenance |
| Type | book chapter |
| Landing page | <https://doi.org/10.1007/BFb0053710>: checked 2026-12-13 with Playwright: HTTP 200, title, all 26 authors, book title and pages 367–405 match |
| Downloaded from | <https://www2.cs.arizona.edu/~rts/pubs/LNCS1399.pdf> (publication page of co-author Richard T. Snodgrass, University of Arizona) |
| File | `32-jensen-1998-temporal-glossary/temporal-glossary.pdf` (39 pages, scan of the Springer chapter) |
| Code / data | none |
| Cite as | Jensen, C. S., Dyreson, C. E. (Eds.), Böhlen, M., Clifford, J., Elmasri, R., Gadia, S. K., Grandi, F., Hayes, P., Jajodia, S., Käfer, W., Kline, N., Lorentzos, N., Mitsopoulos, Y., Montanari, A., Nonen, D., Peressi, E., Pernici, B., Roddick, J. F., Sarda, N. L., Scalas, M. R., Segev, A., Snodgrass, R. T., Soo, M. D., Tansel, A., Tiberio, P., & Wiederhold, G. (1998). The consensus glossary of temporal database concepts — February 1998 version. In O. Etzion, S. Jajodia, & S. Sripada (Eds.), *Temporal Databases: Research and Practice* (LNCS 1399, pp. 367–405). Springer. https://doi.org/10.1007/BFb0053710 |

### Summary

The glossary fixes agreed names and definitions for temporal database concepts; it grew out of a consensus effort started in 1992 and subsumes the versions in SIGMOD Record (September 1992, March 1994) (p. 367). Entries are grouped into concepts of general database interest, of general temporal database interest, and of specialized interest, and each entry gives a definition, earlier names and the reasons for the chosen name (pp. 367–368). *Valid time* is "the time when the fact is true in the modeled reality" and is usually supplied by the user (p. 370). *Transaction time* is the time when a fact is current in the database; it cannot extend into the future and past transaction times cannot be changed (p. 371). A *bitemporal relation* has exactly one valid time and one transaction time (p. 373), and the valid-timeslice and transaction-timeslice operators reduce a relation to the given times (pp. 379–380). It is a terminology document, so it reports no experiments.

### Relevance to AmendRAG

- Method component and terminology: an amendment's effective date maps to valid time, and its promulgation or recording date maps to transaction time, so the change-event store is a bitemporal relation. "State on a reference date" is a valid-timeslice; "what the corpus said as of date X" is a transaction-timeslice.
- What it leaves open: the glossary models when facts hold, not *to which cases* they apply. Transitional applicability (an anchor date such as a building's completion date that differs from the question date) and partial supersession need the thesis's scope model on top. "Relative time" (p. 382) is a useful term for rules whose validity depends on another fact's time.

### Checks

Used the glossary itself, not the Snodgrass (1999) book: a legal open copy exists on co-author Snodgrass's own page. Citation confirmed: LNCS 1399, pp. 367–405, Springer, 1998, DOI 10.1007/BFb0053710. The proposal's "Jensen, Dyreson, et al." is acceptable, but Jensen and Dyreson are named as *editors* of the glossary, followed by 24 contributors. The book editors (Etzion, Jajodia, Sripada) are missing from the given citation. DBLP files the chapter under a Dagstuhl seminar key ending in "97" (conf/dagstuhl/JensenDBCEGGHJKKLMMNPPRSSSSSTTW97, seen in search results, not opened); the chapter itself says 1998 (p. 367). The claim "valid time vs. transaction time, maps to effective date vs. recording date" is confirmed by the definitions (pp. 370–371). The scan's OCR garbles some names (e.g. "BShlen", "K~ifer"); names above are taken from the Springer landing page. Fallback not needed: Snodgrass's book PDF is also hosted at https://www2.cs.arizona.edu/~rts/tdbbook.pdf (served as a PDF on 2026-12-13, not downloaded).

---

## 33. Why and where provenance: Why and Where: A Characterization of Data Provenance

| Field | Value |
|---|---|
| Authors | Peter Buneman, Sanjeev Khanna, Wang-Chiew Tan |
| Year | 2001 |
| Venue | Database Theory — ICDT 2001 (8th International Conference on Database Theory), LNCS 1973, pp. 316–330. Springer |
| Theme | Temporal data and provenance |
| Type | peer-reviewed paper |
| Landing page | <https://doi.org/10.1007/3-540-44503-X_20>: checked 2026-12-13 with Playwright: HTTP 200 (Springer Nature Link), title, authors, ICDT 2001 and pages 316–330 match. Note: Springer's metadata lists the third author as "Wang-Chiew, Tan" (given and family name swapped) |
| Downloaded from | <https://homepages.inf.ed.ac.uk/opb/papers/ICDT2001.pdf> (Peter Buneman's own publication list, University of Edinburgh) |
| File | `33-buneman-2001-why-where-provenance/why-where-provenance.pdf` (15 pages, authors' version with its own page numbers 1–15) |
| Code / data | none |
| Cite as | Buneman, P., Khanna, S., & Tan, W.-C. (2001). Why and where: A characterization of data provenance. In J. Van den Bussche & V. Vianu (Eds.), *Database Theory — ICDT 2001* (LNCS 1973, pp. 316–330). Springer. https://doi.org/10.1007/3-540-44503-X_20 |

### Summary

The paper asks which parts of a source database D contributed to a piece of data in a view Q(D) (p. 2). It separates *why-provenance*, the source data that influenced the existence of the output, from *where-provenance*, the locations in the source from which a value was copied (pp. 1–2). The authors use a deterministic, path-addressed tree model that covers relational and XML-like data, so every value has a location (pp. 3–5), and a query language (DQL) with a normal form and a strongly normalising rewrite system (Theorem 1, p. 7). Why-provenance is defined as a *witness basis*, which is invariant under equivalent query rewriting for well-defined queries (Theorems 2–3, pp. 10–11). Where-provenance is harder: constants hard-wired into a query and equivalent but differently written queries can give different answers (p. 12), so invariance is shown only for a restricted class of *traceable* queries (Definition 9 and Proposition 2, p. 14). The paper is theoretical and has no experiments.

### Relevance to AmendRAG

- Method component: the thesis's provenance for an answer is where-provenance in this sense: each reconstructed claim must point to the exact location (statute, section, sentence) of the source passage it was copied from, and each change event to the amending passage. Why-provenance corresponds to the set of change events that made the claim hold on the reference date.
- What it leaves open: the paper assumes data produced by a known database query; in AmendRAG the "query" includes LLM extraction, which is not a deterministic query, so the thesis must record the source passage explicitly (as PROV-O entities) rather than derive it syntactically. Its observation that where-provenance is fragile under rewriting supports storing provenance at extraction time.

### Checks

Citation confirmed: Buneman, Khanna & Tan, ICDT 2001, LNCS 1973, pp. 316–330, DOI 10.1007/3-540-44503-X_20. The claim "where-provenance of the source passages an answer cites" is confirmed as a fair use of the term (definition on pp. 1–2), with the caveat that the paper defines it for database queries, not for text passages or LLM outputs. The open copy is the authors' version from Buneman's Edinburgh page; the UPenn ScholarlyCommons record (https://repository.upenn.edu/cis_papers/210, HTTP 200) also lists the paper. Page numbers above are those of the authors' version (1–15), not LNCS pages. The PDF text layer is poorly encoded (ligatures and spaces broken), but the content is readable.

---

## 34. PROV-O: PROV-O: The PROV Ontology

| Field | Value |
|---|---|
| Authors | Editors: Timothy Lebo (Rensselaer Polytechnic Institute), Satya Sahoo (Case Western Reserve University), Deborah McGuinness (Rensselaer Polytechnic Institute). Contributors: Khalid Belhajjame, James Cheney, David Corsar, Daniel Garijo, Stian Soiland-Reyes, Stephan Zednik, Jun Zhao |
| Year | 2013 |
| Venue | W3C Recommendation, 30 April 2013 (W3C Provenance Working Group) |
| Theme | Temporal data and provenance |
| Type | standard |
| Landing page | <https://www.w3.org/TR/prov-o/>: checked 2026-12-13 with Playwright: HTTP 200, title "PROV-O: The PROV Ontology", "W3C Recommendation 30 April 2013", editors Lebo, Sahoo and McGuinness match. Dated version: <http://www.w3.org/TR/2013/REC-prov-o-20130430/>. |
| Downloaded from | <https://www.w3.org/TR/2013/REC-prov-o-20130430/> (rendered to PDF with the helper's `printpdf`; W3C publishes no PDF) |
| File | `34-lebo-2013-prov-o/prov-o.pdf` (60 pages, A4 print of the HTML) |
| Code / data | OWL file of the ontology at the namespace <http://www.w3.org/ns/prov#> (listed in the spec, p. 2; not opened) |
| Cite as | Lebo, T., Sahoo, S., & McGuinness, D. (Eds.). (2013). *PROV-O: The PROV Ontology* (W3C Recommendation, 30 April 2013). World Wide Web Consortium. https://www.w3.org/TR/2013/REC-prov-o-20130430/ |

### Summary

PROV-O is the OWL2 encoding of the W3C PROV Data Model for describing provenance (p. 2). Its terms fall into three groups: Starting Point terms, Expanded terms and Qualified terms (p. 3). The Starting Point classes are `prov:Entity` ("a physical, digital, conceptual, or other kind of thing with some fixed aspects"), `prov:Activity` ("something that occurs over a period of time and acts upon or with entities") and `prov:Agent`. They are linked by `prov:used`, `prov:wasGeneratedBy`, `prov:wasInformedBy`, `prov:wasDerivedFrom`, `prov:wasAssociatedWith`, `prov:wasAttributedTo` and `prov:actedOnBehalfOf`, and activities carry `prov:startedAtTime` and `prov:endedAtTime` (p. 3, Fig. 1). Expanded terms add subtypes of derivation (`prov:wasRevisionOf`, `prov:wasQuotedFrom`, `prov:hadPrimarySource`) and entity lifetimes (`prov:generatedAtTime`, `prov:invalidatedAtTime`, `prov:wasInvalidatedBy`) (pp. 5–6). Qualified terms such as `prov:Derivation` and `prov:Revision` let users attach details (time, activity, plan) to a relation (p. 3). As a specification it reports no experiments.

### Relevance to AmendRAG

- Method component: the thesis models provenance after PROV-O. Source documents map to `prov:Entity`, extraction and reconstruction runs to `prov:Activity`, the LLM and pipeline versions to `prov:Agent`, and each reconstructed claim can point to its source passage with `prov:wasDerivedFrom` / `prov:hadPrimarySource`. A new rule version maps to `prov:wasRevisionOf`, and a repeal to `prov:wasInvalidatedBy` with `prov:invalidatedAtTime`.
- PROV-O records when an entity was generated or invalidated, but it has no notion of legal validity, efficacy or applicability, or of a case anchor date. The thesis must add those as its own properties (compare entries 25 and 28).

### Checks

Editors confirmed: Timothy Lebo, Satya Sahoo, Deborah McGuinness (spec p. 1). Date and status (W3C Recommendation, 30 April 2013) confirmed. Proposal claim "Entity, activity and derivation as provenance terms": confirmed (`prov:Entity`, `prov:Activity` and `prov:wasDerivedFrom` are Starting Point terms, p. 3; the qualified class `prov:Derivation` also exists, p. 3). The spec notes there are errata, which may include normative corrections (p. 1); the errata were not checked. The PDF is a browser rendering, so page numbers refer to that file, not to an official pagination.

---

# Neuro-symbolic methods and rules as code

## 35. Logic-LM: Empowering Large Language Models with Symbolic Solvers for Faithful Logical Reasoning

| Field | Value |
|---|---|
| Authors | Liangming Pan, Alon Albalak, Xinyi Wang, William Yang Wang (the Anthology lists "William Wang") |
| Year | 2023 |
| Venue | Findings of the Association for Computational Linguistics: EMNLP 2023, pp. 3806–3824 |
| Theme | Neuro-symbolic methods and rules as code |
| Type | Peer-reviewed paper |
| Landing page | <https://aclanthology.org/2023.findings-emnlp.248/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; DOI 10.18653/v1/2023.findings-emnlp.248. arXiv <https://arxiv.org/abs/2305.12295> (v2, 19 Oct 2023; comment "EMNLP 2023 (Findings, long paper)") also checked. |
| Downloaded from | <https://aclanthology.org/2023.findings-emnlp.248.pdf> |
| File | `35-pan-2023-logic-lm/logic-lm.pdf` (19 pages) |
| Code / data | <https://github.com/teacherpeterpan/Logic-LLM> (loads) |
| Cite as | Pan, L., Albalak, A., Wang, X., & Wang, W. Y. (2023). Logic-LM: Empowering large language models with symbolic solvers for faithful logical reasoning. In *Findings of the Association for Computational Linguistics: EMNLP 2023* (pp. 3806–3824). https://doi.org/10.18653/v1/2023.findings-emnlp.248 |

### Summary

Logic-LM splits logical reasoning into three stages: an LLM *problem formulator* translates the natural-language problem into a symbolic form with few-shot prompts; a deterministic *symbolic reasoner* solves it; a *result interpreter* maps the result back to an answer (Section 3). It uses four formalisms and solvers: logic programming (Pyke) for ProntoQA and ProofWriter, first-order logic (Prover9) for FOLIO, constraint satisfaction (python-constraint) for LogicalDeduction, and SAT/SMT (Z3) for AR-LSAT (Table 1). A *self-refiner* feeds solver error messages back to the LLM to fix non-executable formulas (Section 3.3). If the formula still cannot run, the system falls back to chain-of-thought (p. 7). With GPT-4, Logic-LM reaches 79.66 on ProofWriter (CoT 68.11), 78.92 on FOLIO (70.58), 87.63 on LogicalDeduction (75.25) and 43.04 on AR-LSAT (35.06), but 83.20 on ProntoQA, below CoT's 98.79 (Table 2, p. 7). Translation is the bottleneck on real-world problems: GPT-4 produces executable formulas for only 79.9% of FOLIO and 32.6% of AR-LSAT problems, but those that run are mostly correct (80.4% and 60.0% accuracy; Table 3).

### Relevance to AmendRAG

- Supports the design "the LLM extracts structure, symbolic code reasons". Logic-LM is the standard citation for this split and shows that faithfulness improves when inference is done by a solver rather than by the LLM.
- Supports schema validation with repair. The self-refiner (solver errors → LLM fix) parallels validating extracted change events against a schema and re-prompting on failure. Self-refinement raises GPT-4's executable rate on FOLIO from 79.9% to 85.8% and AR-LSAT from 32.6% to 39.8% (Table 3).
- Warning for the thesis. The extraction step decides the result: on real text, many formulas do not execute or are wrong, and the fallback to CoT hides this. The thesis should report extraction validity separately and abstain (not fall back) when extraction fails.
- Gap. Puzzle-style datasets with self-contained premises; no documents, retrieval, time or provenance.

### Checks

- Citation (authors, Findings of EMNLP 2023, arXiv:2305.12295): confirmed. ACL Anthology page found: 2023.findings-emnlp.248.
- The abstract's "39.2% over standard prompting and 18.4% over CoT" are *average relative* gains. The text on p. 7 says "With GPT-3.5 ... average improvement of 39.2%", but recomputing from Table 2 gives 39.2% and 18.4% only when averaging per-dataset relative gains over all three LLMs (ChatGPT 45.2% / 25.1%, GPT-3.5 47.5% / 19.6%, GPT-4 25.0% / 10.4%). Quote them as averages over three LLMs and five datasets, and note that the Table 2 results exclude self-refinement.

---

## 36. Catala: A Programming Language for the Law

| Field | Value |
|---|---|
| Authors | Denis Merigoux, Nicolas Chataing, Jonathan Protzenko |
| Year | 2021 |
| Venue | Proceedings of the ACM on Programming Languages 5 (ICFP), Article 77, 29 pp. (article number from a search result quoting the HAL record; the ACM page was blocked, see Checks) |
| Theme | Neuro-symbolic methods and rules as code |
| Type | Peer-reviewed paper (journal-published conference paper) |
| Landing page | <https://arxiv.org/abs/2103.03198>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; links DOI 10.1145/3473582. 🚫 BLOCKED: <https://doi.org/10.1145/3473582> → dl.acm.org showed a Cloudflare "Just a moment..." page (HTTP 403). HAL (hal.inria.fr/hal-03159939) and DBLP were blocked by an Anubis bot check. Microsoft Research page <https://www.microsoft.com/en-us/research/publication/catala-a-programming-language-for-the-law/> loads and says "ICFP 2021, July 2021". |
| Downloaded from | <https://arxiv.org/pdf/2103.03198v2> |
| File | `36-merigoux-2021-catala/catala.pdf` (29 pages, arXiv v2 of 2 Jul 2021) |
| Code / data | <https://github.com/CatalaLang/catala> (loads; compiler); artifact <https://doi.org/10.5281/zenodo.4775161> (loads; Zenodo, v1.0.0, 20 May 2021) |
| Cite as | Merigoux, D., Chataing, N., & Protzenko, J. (2021). Catala: A programming language for the law. *Proceedings of the ACM on Programming Languages, 5*(ICFP), Article 77. https://doi.org/10.1145/3473582 |

### Summary

Catala is a domain-specific language for turning statutes that are "algorithms in disguise" (tax, benefits) into executable code, written as literate programs next to the legal text (Sections 1, 3). Its core is *prioritized default logic*: statutes state a general case first and exceptions later, so a variable can have a default definition plus any tree of exceptions, including exceptions to exceptions (Sections 2.7, 3.4). If two definitions apply at run time and neither is marked as an exception to the other, execution aborts with a conflict error; "any violation of that rule indicates either programmer error, or a fatal flaw in the law" (p. 10). Definitions can appear in any order, like statutory cross-references, and the compiler orders them. The compiler goes Catala → scope language → default calculus → lambda calculus with exceptions, and the last step is proven correct in F* (Section 4). Case studies: US IRC Section 121 formalized up to (b)(4), about 15% of the section in ~350 lines (Section 6.2); the full French family benefits computation in ~1,500 lines covering 27 articles, which matched the official simulator and revealed a missing overseas-territory rule (Art. L755-12) in OpenFisca, later fixed (Section 6.3). In a small study with 18 law students, 2 of the 7 who said they could certify the code found a deliberately planted bug (pp. 23–25).

How Catala handles exceptions and legal change over time (the question on the list).
- Exceptions: yes, centrally. The `exception` keyword gives a definition higher priority than the one it overrides; conditions use `under condition … consequence`. Backpatching ("paragraph (1) shall be applied by substituting $500,000 for $250,000") is modelled as an exception to the original definition (Sections 2.3, 3.4).
- Time inside a rule: partly. Dates and durations are built-in types, and date conditions such as "the 5-year period ending on the date of the sale" are encoded as ordinary inputs (Sections 2.1, 3.1). Paragraph (4)'s "requirements met immediately before such date of death" is modelled by re-running a scope in a different context (Section 2.6).
- Amendments and versions over time: not handled in this paper. Legal change is named only as motivation ("laws are, over time, amended, revoked and modified", p. 1) and as background for family benefits, which "have been regularly amended" and use "a coefficient updated each year" (p. 25). The paper describes no mechanism for multiple versions of a provision, effective dates, transitional provisions or choosing the version that applies to a case date. (Later Catala releases may have added such features; I did not check them.)

### Relevance to AmendRAG

- Rules-as-code reference. It shows legal text with exceptions becoming executable rules, by hand, with lawyer–programmer pair programming. The thesis instead extracts structure automatically with an LLM and keeps the rules as data (change events), not code.
- Default/exception logic maps onto partial supersession. An amendment that changes one condition of a rule behaves like an exception or override of part of a definition. Catala's conflict error (two applicable definitions without priority) is a useful model for when the thesis's reconstruction should abstain rather than guess.
- Gap. No versioning across amendments, no case anchor date, no retrieval or provenance to source passages beyond literate co-location of text and code.

### Checks

- Citation (authors, 2021, PACMPL 5 ICFP, arXiv:2103.03198): confirmed from the arXiv page (DOI 10.1145/3473582) and the Microsoft Research page (ICFP 2021). Article number 77 (pp. 77:1–29) comes from a web-search result quoting the HAL record; I could not open ACM, HAL or DBLP to confirm it.
- BLOCKED: <https://doi.org/10.1145/3473582> (ACM DL, Cloudflare). The publisher's open-access PDF (<https://dl.acm.org/doi/pdf/10.1145/3473582>) was also blocked; arXiv v2 (2 Jul 2021) was used instead. arXiv v2 carries no PACMPL header, so page layout and minor wording may differ from the published version.
- "Note how Catala handles exceptions and legal change over time": exceptions confirmed as the core feature; change over time not addressed in this paper (see above).

---

# Temporal memory and knowledge graphs (contrast)

## 37. Rasmussen et al. 2025: Zep: A Temporal Knowledge Graph Architecture for Agent Memory

| Field | Value |
|---|---|
| Authors | Preston Rasmussen, Pavlo Paliychuk, Travis Beauvais, Jack Ryan, Daniel Chalef (all Zep AI) |
| Year | 2025 (arXiv v1, 20 Jan 2025; only version) |
| Venue | preprint (arXiv), cs.CL |
| Theme | Temporal memory and knowledge graphs (contrast only) |
| Type | preprint (industry system paper) |
| Landing page | <https://arxiv.org/abs/2501.13956>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; no later version |
| Downloaded from | <https://arxiv.org/pdf/2501.13956v1> |
| File | `37-rasmussen-2025-zep/zep.pdf` (12 pages) |
| Code / data | Graphiti engine: <https://github.com/getzep/graphiti> (opened 2026-12-13: HTTP 200, Apache-2.0). Zep itself is a commercial service. Benchmarks used: DMR (from MemGPT) and LongMemEval. The paper says its experiment notebooks "will be made publicly available" (p. 5); not checked further. |
| Cite as | Rasmussen, P., Paliychuk, P., Beauvais, T., Ryan, J., & Chalef, D. (2025). *Zep: A temporal knowledge graph architecture for agent memory* (arXiv:2501.13956). arXiv. https://doi.org/10.48550/arXiv.2501.13956 |

### Summary

Zep is a memory layer for LLM agents built on Graphiti, a temporally aware knowledge graph. The graph has three tiers (p. 1). An episode subgraph keeps raw messages, text or JSON unchanged. A semantic subgraph holds entities and fact edges extracted by an LLM. A community subgraph holds clusters. Zep is bi-temporal (p. 2). Timeline T orders events. Timeline T′ records when facts were ingested. Each fact edge carries t_valid and t_invalid, and t′created and t′expired (p. 3). Episodic edges keep two-way links between facts and their source episodes, "for citation or quotation" (p. 3). When an LLM finds that a new edge contradicts an existing edge whose time range overlaps, the old edge is invalidated: its t_invalid is set to the new edge's t_valid, and newer information always wins (p. 3). Results: on DMR, 94.8% with gpt-4-turbo against 93.4% for MemGPT, and 98.2% with gpt-4o-mini (Table 1, p. 6). On LongMemEval, 71.2% against a 60.2% full-context baseline with gpt-4o (+18.5%), using about 1.6k instead of 115k context tokens. Latency fell about 90% (Table 2, p. 7). Single-session-assistant questions got worse: −17.7% with gpt-4o (Table 3, pp. 7–8).

### Relevance to AmendRAG

- Contrast and positioning: the closest general-purpose analogue to the thesis's idea of storing sources unchanged, extracting dated facts with provenance, and letting later facts supersede earlier ones.
- What it leaves open: supersession is all-or-nothing at the level of a whole entity–relation edge, and newer facts always win. There is no notion of conditional rules, applicability scope, partial amendment of a rule, reversal back to an earlier rule, or transitional co-existence that depends on a case's anchor date. It is evaluated only on conversational memory benchmarks.

### Checks

- Claim "Validity intervals, provenance links, and supersession of an earlier fact by a later one": confirmed. Validity intervals come from t_valid/t_invalid in the bi-temporal model (pp. 2–3). Provenance comes from episodic edges with two-way indices to source episodes (p. 3). Supersession works by edge invalidation on temporally overlapping contradictions (p. 3, Sec. 2.2.3).
- Claim "Supersedes whole facts between entities in dialogue or narrative corpora; conditional rules with scopes are not modelled": confirmed, with one nuance. Invalidation acts on whole fact edges between entities (p. 3). The paper never mentions conditions, scopes or exceptions; I checked by searching the full text. Episodes may also be text or JSON business data (p. 2), but all experiments use conversations (DMR, LongMemEval; pp. 5–8). "Dialogue" is accurate for the evaluation. "Narrative corpora" is not something the paper evaluates.
- The citation matches: authors, year, arXiv:2501.13956. There is no peer-reviewed venue.

---

## 38. Liao et al. 2026: From Retrieval to Reconstruction: Constructing Evolvable Cognitive Memory for Long-Term Dialogue

| Field | Value |
|---|---|
| Authors | Zirui Liao, Zhengxian Wu, Zhuohong Chen, Yunyao Yu, Xiaoyu Liu, Yifan Xu, Haoqian Wang (Tsinghua University Shenzhen International Graduate School). The landing page spells the second author "ZhengXian Wu". |
| Year | 2026 |
| Venue | Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing (EMNLP 2026), main conference, pp. 23325–23345, ACL |
| Theme | Temporal memory and knowledge graphs (contrast only) |
| Type | peer-reviewed paper |
| Landing page | <https://aclanthology.org/2026.emnlp-main.1014/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match |
| Downloaded from | <https://aclanthology.org/2026.emnlp-main.1014.pdf> |
| File | `38-liao-2026-cogmem/cogmem.pdf` (21 pages) |
| Code / data | Code: <https://github.com/Silent-Rain02/CogMem> (from the abstract; checked via the GitHub API on 2026-12-13: public, MIT, last push 2026-11-16). Benchmarks: LoCoMo and LongMemEval. |
| Cite as | Liao, Z., Wu, Z., Chen, Z., Yu, Y., Liu, X., Xu, Y., & Wang, H. (2026). From retrieval to reconstruction: Constructing evolvable cognitive memory for long-term dialogue. In *Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing* (pp. 23325–23345). Association for Computational Linguistics. https://doi.org/10.18653/2026.emnlp-main.1014 |

### Summary

CogMem is a training-free memory architecture for long-term dialogue agents. It is built on a "PEC2F" (Person–Event–Concept–Claim–Fact) graph schema. The aim is to keep source-attributed opinions (Claims) separate from event and fact records, which avoids what the authors call "semantic collapse". In a probe, flat retrieval misattributed an opinion as a record in 64 of 150 cases (42.7%) (p. 1). Each dialogue turn is turned into graph nodes that keep the source-turn ID and timestamp (p. 5). Repeated events are consolidated into Fact nodes with a validity envelope (valid_from/valid_to) and SUPPORTED_BY provenance edges to their evidence (p. 6). Claims that share the same source, target and predicate are ordered in time and reconciled into a derived view labelled CURRENT, SUPERSEDED or CONFLICTING. The original Claims are kept, and Claims from different speakers are never merged (p. 6; prompts pp. 19–20). Retrieval combines four deterministic graph operators: anchoring, traversal, intersection and evidence grounding. A rule-based controller, driven by LLM intent parsing, chooses the operators (pp. 5–6). With GPT-4o-mini it reaches 68.40% on LongMemEval and 66.50% with Qwen2.5-14B, the best of all baselines (Table 4, p. 8). On LoCoMo with GPT-4o-mini, F1 is 50.70 for multi-hop and 63.80 for temporal questions (Table 3, p. 7). Removing Claim nodes lowers knowledge-update accuracy from 73.08% to 56.67% (p. 8).

### Relevance to AmendRAG

- Contrast and positioning: like the thesis, it keeps raw sources, extracts typed records with provenance and validity intervals, and resolves conflicting updates without deleting history. Its retrieval also uses deterministic operators chosen by an LLM-driven controller, which is a useful precedent for the thesis's agentic variant.
- What it leaves open: supersession is per (source, target, predicate) claim in personal dialogue. There are no conditional rules with applicability scopes, no partial amendment of a rule's sub-parts, no transitional co-existence tied to a case anchor date, and no reversal semantics beyond relabelling the latest claim. It is evaluated only on English dialogue benchmarks (p. 9).

### Checks

- System name: confirmed as "CogMem" (abstract, p. 1). The schema is called PEC2F.
- Claim "Validity intervals, provenance links, and supersession of an earlier fact by a later one": confirmed, with nuances. Validity intervals: consolidated Facts and reconciled Claim views carry valid_from/valid_to (p. 6; prompts p. 20). Provenance: source-turn IDs plus SUPPORTED_BY edges (pp. 5–6). Supersession: same-source Claims are marked CURRENT/SUPERSEDED/CONFLICTING. This is a derived view, and originals are never overwritten (p. 6).
- Claim "Supersedes whole facts between entities in dialogue or narrative corpora; conditional rules with scopes are not modelled": broadly confirmed. Supersession applies to whole Claims keyed by source, target and predicate, between persons and concepts (p. 6). The data is dialogue only (LoCoMo, LongMemEval; Limitations, pp. 9–10). Neither conditional rules nor scopes are modelled. "Narrative corpora" is not evaluated. One nuance: supersession is applied to Claims, while Facts are consolidated rather than superseded.
- Citation: authors, year and venue match. Page range 23325–23345, missing from the given citation. DOI: the landing page gives 10.18653/2026.emnlp-main.1014 (no "v1/"). That form resolves (302 to the landing page); the "v1/" form returns 404.
- The abstract on the landing page is worded differently from the abstract in the PDF; the content is the same. The PDF wording is used here.

---

# Foundations: LLMs and RAG

## 39. RAG: Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks

| Field | Value |
|---|---|
| Authors | Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, Sebastian Riedel, Douwe Kiela |
| Year | 2020 |
| Venue | Advances in Neural Information Processing Systems 33 (NeurIPS 2020), pp. 9459–9474 |
| Theme | Foundations: LLMs and RAG |
| Type | peer-reviewed paper |
| Landing page | <https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html>: checked 2026-12-13 with Playwright: HTTP 200, title and all 12 authors match; volume 33, pages 9459–9474. Also checked <https://arxiv.org/abs/2005.11401> (HTTP 200, latest v4 of 12 Apr 2021, comment "Accepted at NeurIPS 2020") |
| Downloaded from | <https://proceedings.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf> |
| File | `39-lewis-2020-rag/rag.pdf` (16 pages, NeurIPS proceedings version, main paper and references) |
| Code / data | Code link in the paper (footnote 1, p. 2), <https://github.com/huggingface/transformers/blob/master/examples/rag/>, returns HTTP 404 (checked 2026-12-13); the example has moved out of that path |
| Cite as | Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., Küttler, H., Lewis, M., Yih, W., Rocktäschel, T., Riedel, S., & Kiela, D. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. In *Advances in Neural Information Processing Systems 33* (pp. 9459–9474). Curran Associates. |

### Summary

Pre-trained language models store knowledge in their parameters but cannot easily revise it or show provenance for their answers (p. 1). RAG couples a pre-trained DPR retriever over a dense index of the December 2018 Wikipedia dump (21M 100-word passages) with a BART generator, treats the retrieved passage as a latent variable, and fine-tunes both end to end; RAG-Sequence uses one passage per answer and RAG-Token may switch passages per token (pp. 2–4). RAG sets the state of the art on open-domain QA in their comparison, e.g. NQ exact match 44.5 (RAG-Seq.) vs. 41.5 for DPR, and WebQuestions 45.5 (RAG-Token) (Table 1, p. 6). Swapping the index updates knowledge without retraining: with 82 world leaders, accuracy is 70% (2016 index, 2016 leaders) and 68% (2018 index, 2018 leaders), but only 12% and 4% with mismatched indices (pp. 7–8). Replacing the dense retriever by a fixed BM25 retriever is best on FEVER-3 (75.1 vs. 74.5 label accuracy) but much worse on QA, e.g. NQ dev exact match 29.7 vs. 43.5 for RAG-Token (Table 6, p. 8).

### Relevance to AmendRAG

- Positioning and baseline: the "dense RAG" baseline descends from this design (dense retriever + generator over a passage index); it is the standard citation for RAG.
- What it leaves open: the index-swap experiment updates knowledge by replacing the whole index with a newer snapshot; it has no notion of several versions being valid at once, of partial amendments, or of an anchor date. That is the gap AmendRAG addresses. RAG also gives no explicit citation to source passages beyond the latent retrieved documents.

### Checks

Page numbers 9459–9474 confirmed on the NeurIPS landing page (citation_firstpage/lastpage), and the 16-page PDF matches that range. Author list and NeurIPS 33 confirmed. The proposal's "Lewis et al. (2020)" is correct; the arXiv version is v4 (2021). The paper's code link is dead (404). No other issues.

---

## 40. RAG survey: Retrieval-Augmented Generation for Large Language Models: A Survey

| Field | Value |
|---|---|
| Authors | Yunfan Gao, Yun Xiong, Xinyu Gao, Kangxiang Jia, Jinliu Pan, Yuxi Bi, Yi Dai, Jiawei Sun, Meng Wang, Haofen Wang |
| Year | 2024 (v5 of 27 Mar 2024; v1 posted 18 Dec 2023) |
| Venue | preprint (arXiv); arXiv comment "Ongoing Work"; no journal reference |
| Theme | Foundations: LLMs and RAG |
| Type | survey (preprint) |
| Landing page | <https://arxiv.org/abs/2312.10997>: checked 2026-12-13 with Playwright: HTTP 200, title and all 10 authors match; latest version v5 (27 Mar 2024) |
| Downloaded from | <https://arxiv.org/pdf/2312.10997v5> |
| File | `40-gao-2024-rag-survey/rag-survey.pdf` (21 pages, arXiv v5) |
| Code / data | <https://github.com/Tongji-KGLLM/RAG-Survey> (resource list named in footnote 1, p. 1; HTTP 200 on 2026-12-13) |
| Cite as | Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., Dai, Y., Sun, J., Wang, M., & Wang, H. (2024). *Retrieval-augmented generation for large language models: A survey* (arXiv:2312.10997v5). arXiv. https://doi.org/10.48550/arXiv.2312.10997 |

### Summary

The survey reviews over 100 RAG studies and groups them into three paradigms: Naive RAG (index, retrieve, generate), Advanced RAG (pre- and post-retrieval optimisation) and Modular RAG (re-orderable modules such as routing, memory and iterative retrieval) (pp. 1–4, Fig. 3). It then covers retrieval (sources, chunking, metadata, query rewriting, embeddings, hybrid sparse+dense retrieval), generation (re-ranking, context compression, fine-tuning) and augmentation (iterative, recursive and adaptive retrieval) (Sections III–V, pp. 5–11). It notes that chunks can carry metadata such as timestamps so that retrieval can be filtered or time-weighted ("time-aware RAG") (p. 8). The evaluation section lists 26 tasks and nearly 50 datasets (p. 2) and names three quality scores (context relevance, answer faithfulness, answer relevance) and four abilities (noise robustness, negative rejection, information integration, counterfactual robustness) (p. 12). It reports no experiments of its own.

### Relevance to AmendRAG

- Positioning: the standard citation for the RAG design space; the date-filtered hybrid baseline is an instance of its "metadata filter" plus "hybrid retrieval" (pp. 8–9), and the agentic variant fits its adaptive or iterative retrieval patterns (Section V).
- What it leaves open: it treats time as a freshness weight or metadata filter on chunks; it does not discuss several versions being valid at once, partial amendments, or answers that depend on a case's anchor date. Its "negative rejection" ability is close to the thesis's abstention measure.

### Checks

Citation "Gao, Y., et al. (2023), arXiv:2312.10997" confirmed; the latest version is v5 (27 Mar 2024), so cite the year as 2024 for v5 or 2023 for v1, and state the version. It is not peer-reviewed (arXiv comment "Ongoing Work"). No issues otherwise.

---

## 41. Hallucination survey: A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions

| Field | Value |
|---|---|
| Authors | Lei Huang, Weijiang Yu, Weitao Ma, Weihong Zhong, Zhangyin Feng, Haotian Wang, Qianglong Chen, Weihua Peng, Xiaocheng Feng, Bing Qin, Ting Liu |
| Year | 2025 (ACM TOIS 43(2), online 24 Jan 2025, print issue 31 Mar 2025, per Crossref); the downloaded arXiv v2 is dated 19 Nov 2024 |
| Venue | ACM Transactions on Information Systems 43(2), pp. 1–55, DOI 10.1145/3703155; arXiv comment "Accepted by ACM Transactions on Information Systems (TOIS)" |
| Theme | Foundations: LLMs and RAG |
| Type | survey (peer-reviewed journal article) |
| Landing page | <https://arxiv.org/abs/2311.05232>: checked 2026-12-13 with Playwright: HTTP 200, title and all 11 authors match; latest v2 (19 Nov 2024); related DOI 10.1145/3703155. Journal volume, issue and pages taken from Crossref (api.crossref.org/works/10.1145/3703155); the ACM DL page itself was not opened (dl.acm.org shows a Cloudflare check to the helper) |
| Downloaded from | <https://arxiv.org/pdf/2311.05232v2> |
| File | `41-huang-2025-hallucination-survey/hallucination-survey.pdf` (58 pages, arXiv v2 in ACM TOIS format) |
| Code / data | none found in the PDF |
| Cite as | Huang, L., Yu, W., Ma, W., Zhong, W., Feng, Z., Wang, H., Chen, Q., Peng, W., Feng, X., Qin, B., & Liu, T. (2025). A survey on hallucination in large language models: Principles, taxonomy, challenges, and open questions. *ACM Transactions on Information Systems, 43*(2), 1–55. https://doi.org/10.1145/3703155 |

### Summary

The survey proposes a taxonomy that splits LLM hallucination into *factuality* hallucination (factual contradiction, factual fabrication) and *faithfulness* hallucination (instruction inconsistency, context inconsistency, logical inconsistency) (pp. 2, 6–7). It traces causes to data, training and inference, including the knowledge boundary of pre-training data and knowledge that becomes outdated after training (Section 3.1.2, pp. 9–10). It reviews detection methods and benchmarks (Section 4, Table 4, p. 17) and mitigation methods (Section 5). A dedicated section explains why retrieval-augmented LLMs still hallucinate: *retrieval failure* (including sources that are incorrect or outdated) and a *generation bottleneck* caused by noisy context, context conflicts and poor use of context (Section 6, pp. 27–31); it also reviews source attribution in RAG (p. 32). It reports no experiments of its own.

### Relevance to AmendRAG

- Motivation and terminology: answers that state a superseded rule are factuality errors caused by outdated or conflicting retrieved context; answers that misreport a cited passage are faithfulness (context inconsistency) errors. The thesis can use this vocabulary when it classifies errors in its evaluation.
- What it leaves open: the survey treats outdated knowledge as a property of the source or the model, not as a structured history where several versions are valid for different cases. Deterministic reconstruction plus citation and abstention is one mitigation the survey's RAG section does not cover.

### Checks

Venue and year verified: ACM TOIS, volume 43, issue 2, pages 1–55, published online 24 January 2025 (Crossref), so "ACM Transactions on Information Systems (2025)" is correct. The arXiv v2 PDF carries a placeholder ACM footer ("Vol. 1, No. 1, Article 1, January 2024", p. 1); do not cite those numbers. The article number could not be verified (not in the Crossref record I read, and the ACM page is behind a bot check).

---

# Sparse, dense and hybrid retrieval

## 42. BM25: The Probabilistic Relevance Framework: BM25 and Beyond

| Field | Value |
|---|---|
| Authors | Stephen Robertson, Hugo Zaragoza |
| Year | 2009 |
| Venue | Foundations and Trends in Information Retrieval 3(4), 333–389 (as printed on p. 333 of the PDF) |
| Theme | Sparse, dense and hybrid retrieval |
| Type | survey (peer-reviewed monograph) |
| Landing page | <https://doi.org/10.1561/1500000019>: checked 2026-12-13 with Playwright: HTTP 403, redirects to www.emerald.com (the FnT journals are now on Emerald) and shows a Cloudflare "Just a moment..." bot check (BLOCKED). nowpublishers.com/article/Details/INR-019 redirects to the same blocked page. Title and authors confirmed through Crossref and the PDF itself |
| Downloaded from | <https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf> (first author Stephen Robertson's own staff site at City, University of London) |
| File | `42-robertson-2009-bm25/bm25.pdf` (59 pages; publisher-typeset version with the FnTIR header "Vol. 3, No. 4 (2009) 333–389", DOI 10.1561/1500000019) |
| Code / data | none (the monograph lists open-source implementations in Section 3.9, p. 369) |
| Cite as | Robertson, S., & Zaragoza, H. (2009). The probabilistic relevance framework: BM25 and beyond. *Foundations and Trends in Information Retrieval, 3*(4), 333–389. https://doi.org/10.1561/1500000019 |

### Summary

The monograph presents the Probabilistic Relevance Framework (PRF), the 1970s–80s probabilistic model of retrieval that led to BM25 and BM25F (abstract, p. 333). Starting from the Probability Ranking Principle (p. 337), it derives the binary independence model and relevance feedback, then the eliteness model, in which a term's contribution *saturates* as term frequency grows (pp. 352–358). Adding soft document-length normalisation gives the classic BM25 term weight, tf / (k1((1−b) + b·dl/avdl) + tf) × w_RSJ (Equations 3.12–3.15, pp. 359–360). The model gives no guidance on k1 and b; experiments suggest 0.5 < b < 0.8 and 1.2 < k1 < 2 work well in many settings (p. 360). BM25F extends the model to documents with several fields or streams (Section 3.6, p. 361), and later sections cover non-textual features and parameter optimisation (Sections 3.7, 5).

### Relevance to AmendRAG

- Baseline component: BM25 is the sparse half of the date-filtered hybrid (BM25 + dense) baseline. This is the reference that defines the scoring function and its k1 and b parameters, which the thesis should report.
- What it leaves open: BM25 ranks by term overlap and has no notion of time or validity; any date filtering has to be added outside the model. BM25F's per-field weighting (p. 361) could matter for statutes, where section titles and body text carry different weight.

### Checks

Citation confirmed against the PDF: FnTIR Vol. 3, No. 4 (2009), pp. 333–389, DOI 10.1561/1500000019. Discrepancy: the current Crossref record (publisher now Emerald) gives volume 4, issue 1–2, pages 1–174 and a 17 Sep 2009 date; this conflicts with the printed header and looks like a metadata error after the move to Emerald, so cite 3(4), 333–389. Access: the publisher page is BLOCKED by a Cloudflare check; the copy used is the first author's self-hosted PDF of the typeset version. The file name "foundations_bm25_review.pdf" suggests a review copy, but its header, DOI and page numbering (333–389) match the published version; I did not compare it line by line with the publisher PDF.

---

## 43. DPR: Dense Passage Retrieval for Open-Domain Question Answering

| Field | Value |
|---|---|
| Authors | Vladimir Karpukhin, Barlas Oguz, Sewon Min, Patrick Lewis, Ledell Wu, Sergey Edunov, Danqi Chen, Wen-tau Yih |
| Year | 2020 |
| Venue | Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP), pp. 6769–6781 |
| Theme | Sparse, dense and hybrid retrieval |
| Type | peer-reviewed paper |
| Landing page | <https://aclanthology.org/2020.emnlp-main.550/>: checked 2026-12-13 with Playwright: HTTP 200, title and all 8 authors match; EMNLP 2020, pages 6769–6781, DOI 10.18653/v1/2020.emnlp-main.550 |
| Downloaded from | <https://aclanthology.org/2020.emnlp-main.550.pdf> |
| File | `43-karpukhin-2020-dpr/dpr.pdf` (13 pages, ACL Anthology version) |
| Code / data | <https://github.com/facebookresearch/DPR> (named in the paper, footnote 1; HTTP 200 on 2026-12-13; archived by the owner on 31 Oct 2023, read-only) |
| Cite as | Karpukhin, V., Oguz, B., Min, S., Lewis, P., Wu, L., Edunov, S., Chen, D., & Yih, W. (2020). Dense passage retrieval for open-domain question answering. In *Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP)* (pp. 6769–6781). Association for Computational Linguistics. https://doi.org/10.18653/v1/2020.emnlp-main.550 |

### Summary

The paper asks whether open-domain QA can drop sparse retrieval (TF-IDF, BM25) for dense retrieval alone (p. 6769). DPR trains two BERT encoders, one for questions and one for passages, so that relevant pairs have a high dot product; training uses in-batch negatives plus one BM25 hard negative per question, over 21,015,324 Wikipedia passages (pp. 6771–6773). Top-20 retrieval accuracy on Natural Questions rises from 59.1 (BM25) to 78.4 (DPR, single-dataset) and 79.4 (multi-dataset); DPR beats BM25 on every dataset except SQuAD (63.2 vs. 68.8 top-20) (Table 2, p. 6773). A hybrid that reranks the union of the BM25 and DPR top-2000 lists by BM25(q,p) + 1.1·sim(q,p) helps on some datasets (TREC top-20 85.2 vs. 79.8 single) and not others (NQ 76.6 vs. 78.4) (p. 6773, Table 2). With a reader, end-to-end exact match on NQ is 41.5 (Table 4, p. 6776).

### Relevance to AmendRAG

- Baseline component: DPR defines the dual-encoder dense retriever behind the dense RAG baseline and RAG (entry 39). Its BM25+DPR linear score fusion is an alternative to RRF (entry 44) for the hybrid baseline, and the paper shows hybrid gains are dataset-dependent.
- What it leaves open: DPR's accuracy measure is "the passage contains the answer string" (Table 2 caption). With amended rules, several versions contain a plausible answer string, so this measure cannot tell the valid version from a superseded one. The thesis needs a stricter, version-aware retrieval measure.

### Checks

Citation confirmed: EMNLP 2020, ACL Anthology 2020.emnlp-main.550, pages 6769–6781, eight authors. The proposal gives only "Karpukhin, V., et al. (2020)"; add the page range and DOI. No other issues.

---

## 44. RRF: Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods

| Field | Value |
|---|---|
| Authors | Gordon V. Cormack, Charles L. A. Clarke, Stefan Büttcher |
| Year | 2009 |
| Venue | Proceedings of the 32nd International ACM SIGIR Conference on Research and Development in Information Retrieval (SIGIR '09), Boston, pp. 758–759 (short paper / poster, 2 pages) |
| Theme | Sparse, dense and hybrid retrieval |
| Type | peer-reviewed paper (2-page short paper) |
| Landing page | <https://doi.org/10.1145/1571941.1572114>: checked 2026-12-13 with Playwright: HTTP 403, Cloudflare "Just a moment..." bot check on dl.acm.org (BLOCKED). Title, three authors, proceedings title and pages 758–759 confirmed through Crossref (api.crossref.org/works/10.1145/1571941.1572114) |
| Downloaded from | <https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf> (first author's own home page at the University of Waterloo; the old URL plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf redirects there) |
| File | `44-cormack-2009-rrf/rrf.pdf` (2 pages, author's copy with the SIGIR'09 copyright block but no proceedings page numbers) |
| Code / data | none |
| Cite as | Cormack, G. V., Clarke, C. L. A., & Büttcher, S. (2009). Reciprocal rank fusion outperforms Condorcet and individual rank learning methods. In *Proceedings of the 32nd International ACM SIGIR Conference on Research and Development in Information Retrieval* (pp. 758–759). ACM. https://doi.org/10.1145/1571941.1572114 |

### Summary

The authors look for an unsupervised way to combine rankings from several retrieval systems (p. 1). Reciprocal Rank Fusion scores each document by the sum over input rankings of 1/(k + rank), with k = 60 fixed in a pilot study; the score uses only ranks, not the systems' raw scores (p. 1). In the pilot, MAP varies little for k between 10 and 100 (.2123–.2147), so the choice of k is not critical (Table 1, p. 2). On fused TREC submissions, RRF beats Condorcet Fuse on all four collections and the best individual run on three (e.g. TREC 5 MAP .3394 vs. .3165), while CombMNZ is slightly better on TREC 3 (.4381 vs. .4350) (Table 2, p. 2). On LETOR 3, fusing the baseline learning-to-rank runs gives MAP 0.6051, better than every individual method (p < .003), and CombMNZ is slightly higher (0.6107, p ≈ .2, not significant) (Table 3, p. 2).

### Relevance to AmendRAG

- Baseline component: RRF is the fusion method in the date-filtered hybrid (BM25 + dense) baseline. It needs no score calibration between BM25 and dense similarity, which is why it is the usual default; the thesis should report k = 60.
- What it leaves open: the evidence comes from fusing many (up to 30) ad hoc retrieval runs on TREC and LETOR, not from fusing two retrievers (sparse + dense) for QA. Like any fusion method it cannot fix a ranking where all inputs prefer a superseded version; date filtering must happen before or after fusion.

### Checks

Citation confirmed through Crossref and the PDF: three authors, SIGIR 2009, DOI 10.1145/1571941.1572114, pages 758–759. The proposal's reason ("the fusion method in the hybrid baseline") fits the paper. Access: ACM DL BLOCKED by Cloudflare for the helper; the copy used is the first author's self-hosted PDF. The PDF lists Büttcher's affiliation as "Google, Redmond, WA", while Crossref says "Google, Mountain View, CA"; this does not affect the citation.

---

## 45. BGE-M3: M3-Embedding: Multi-Linguality, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation

| Field | Value |
|---|---|
| Authors | Jianlv Chen, Shitao Xiao, Peitian Zhang, Kun Luo, Defu Lian, Zheng Liu (the ACL Anthology spells the first author "Jianlyu Chen"; arXiv and both PDFs say "Jianlv") |
| Year | 2024 (Findings of ACL 2024); the arXiv v5 file is dated 12 Dec 2025 |
| Venue | Findings of the Association for Computational Linguistics: ACL 2024, pp. 2318–2335 (Bangkok, August 2024) |
| Theme | Sparse, dense and hybrid retrieval |
| Type | peer-reviewed paper |
| Landing page | <https://arxiv.org/abs/2402.03216>: checked 2026-12-13 with Playwright: HTTP 200, title and all 6 authors match; latest version v5 (12 Dec 2025); no journal reference or comment on arXiv. Venue confirmed on <https://aclanthology.org/2024.findings-acl.137/> (checked 2026-12-13 with Playwright: HTTP 200, same six authors, pages 2318–2335, DOI 10.18653/v1/2024.findings-acl.137; PDF first page: "Findings of the Association for Computational Linguistics: ACL 2024, pages 2318–2335") |
| Downloaded from | <https://arxiv.org/pdf/2402.03216v5> (main file); <https://aclanthology.org/2024.findings-acl.137.pdf> (published version) |
| File | `45-chen-2024-bge-m3/bge-m3.pdf` (18 pages, arXiv v5) and `45-chen-2024-bge-m3/bge-m3-findings-acl2024.pdf` (18 pages, Findings version). A word-level diff shows the two differ only in headers, page numbers and a few reference fixes. Page numbers below are Findings pages |
| Code / data | <https://github.com/FlagOpen/FlagEmbedding> (named in the paper; HTTP 200 on 2026-12-13); model <https://huggingface.co/BAAI/bge-m3> (HTTP 200 on 2026-12-13) |
| Cite as | Chen, J., Xiao, S., Zhang, P., Luo, K., Lian, D., & Liu, Z. (2024). M3-Embedding: Multi-linguality, multi-functionality, multi-granularity text embeddings through self-knowledge distillation. In *Findings of the Association for Computational Linguistics: ACL 2024* (pp. 2318–2335). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.findings-acl.137 |

### Summary

M3-Embedding (released as BGE-M3) is one XLM-RoBERTa-based model that supports more than 100 languages, inputs up to 8,192 tokens, and three retrieval modes from the same forward pass: dense ([CLS] vector), lexical/sparse (a learned weight per token, scored over shared tokens) and multi-vector (ColBERT-style late interaction) (pp. 2318, 2321). The modes can be combined by a weighted sum s = w1·s_dense + w2·s_lex + w3·s_mul, with weights chosen per use case (Eq. 1, p. 2321). Training uses 1.2 billion text pairs in 194 languages (p. 2320) and *self-knowledge distillation*, where the combined score is the teacher for each mode. On MIRACL (nDCG@10, 18 languages) the average is 69.2 dense, 53.9 sparse and 71.5 for all three combined, against 31.9 for BM25 and 66.6 for mE5-large (Table 1, p. 2323). For German, MKQA cross-lingual Recall@100 (German queries, English passages) is 76.2 dense vs. 35.4 BM25 (Table 2, p. 2324), and MLDR long-document nDCG@10 is 46.1 dense, 53.0 sparse, 56.4 dense+sparse and 57.9 all, vs. 52.6 BM25 (Table 3, p. 2325).

### Relevance to AmendRAG

- Method or baseline component: a candidate embedder for German statutes that yields dense and sparse scores from one model, so the hybrid baseline can be built from one model or compared against classic BM25 + dense with RRF (entries 42–44). The long-document results suggest the sparse and combined modes matter for long legal texts.
- What it leaves open: all benchmarks are general-domain (Wikipedia, news, books); there are no legal or versioned corpora, and the authors themselves say generalisation to other datasets and per-language variation need more study (Limitations, p. 2326). Embedding similarity also cannot tell two near-identical versions of a section apart, which is the core retrieval problem in amendment histories.

### Checks

Venue confirmed: Findings of ACL 2024, pp. 2318–2335, DOI 10.18653/v1/2024.findings-acl.137, so "(verify)" can be dropped. Description "multilingual (German) embedder that produces dense and sparse vectors" confirmed: German is covered in MIRACL, MKQA and MLDR (Tables 1–3), and the model outputs dense, sparse and multi-vector representations (p. 2321). arXiv v5 (Dec 2025) is much later than the publication; cite the Findings version. Author-name spelling differs between arXiv ("Jianlv") and the ACL Anthology metadata ("Jianlyu").

---

# Temporal QA and temporal reasoning

## 46. TimeQA: A Dataset for Answering Time-Sensitive Questions

| Field | Value |
|---|---|
| Authors | Wenhu Chen, Xinyi Wang, William Yang Wang |
| Year | 2021 |
| Venue | NeurIPS 2021 Track on Datasets and Benchmarks (Proceedings of the NeurIPS Track on Datasets and Benchmarks, vol. 1, round 2) |
| Theme | Temporal QA and temporal reasoning |
| Type | peer-reviewed paper (benchmark) |
| Landing page | <https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/hash/1f0e3dad99908345f7439f8ffabdffc4-Abstract-round2.html>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match (the page metadata lists William Yang Wang twice, a proceedings-site glitch). Also checked <https://arxiv.org/abs/2108.06314> (HTTP 200, latest v5, 25 Oct 2021; comment "Accepted to NeurIPS21 (dataset track)") and <https://neurips.cc/virtual/2021/29880> (HTTP 200) |
| Downloaded from | <https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/file/1f0e3dad99908345f7439f8ffabdffc4-Paper-round2.pdf> |
| File | `46-chen-2021-timeqa/timeqa.pdf` (13 pages) |
| Code / data | <https://github.com/wenhuchen/Time-Sensitive-QA> (opened, HTTP 200: "Code and Data for NeurIPS2021 Paper") |
| Cite as | Chen, W., Wang, X., & Wang, W. Y. (2021). A dataset for answering time-sensitive questions. In *Proceedings of the Neural Information Processing Systems Track on Datasets and Benchmarks* (Vol. 1). https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/hash/1f0e3dad99908345f7439f8ffabdffc4-Abstract-round2.html |

### Summary

The paper builds TimeQA, a reading-comprehension dataset where the answer depends on a time specifier in the question ("in 2007", "between 1778 and 1781", "before 1778"). Time-evolving facts are mined from Wikidata (start, end and point-in-time qualifiers), aligned with Wikipedia pages, and checked by crowd workers; 41.6% of segments were revised, giving 5,060 facts, and 12% of fact segments are "[unanswerable]" (p. 4). Questions come from templates in an easy version (time specifier on a fact boundary) and a hard version (specifier inside a span, or before/after), about 20K questions each (Table 1, p. 5). The best model, FiD fine-tuned on NQ + TimeQA, reaches 60.5 EM on easy test and 46.8 EM on hard test, against human 89.0 and 87.0 EM (Table 2, p. 8). Only 66% of correct predictions stay correct when the time specifier is perturbed within the same span (p. 9).

### Relevance to AmendRAG

- Positioning and motivation: it shows that QA models fail when the answer depends on which time interval a reference date falls into, which is the core of reconstructing "the rule in force on date X".
- It covers facts that change by full replacement (one object per interval) in encyclopedic text. It does not model partial supersession, reversal, or transitional rules where the applicable version depends on a case anchor date, which the thesis addresses. Its "[unanswerable]" segments are a precedent for abstention when no state is known.

### Checks

Citation confirmed: authors, year and venue (NeurIPS 2021 Datasets and Benchmarks Track) match. The proposal gives no "why" text for this item. Downloaded the proceedings PDF rather than arXiv v5; I did not diff the two versions. The "46% vs 87%" figures in the abstract match Table 2 (FiD hard-test EM 46.8; human 87.0).

---

## 47. SituatedQA: Incorporating Extra-Linguistic Contexts into QA

| Field | Value |
|---|---|
| Authors | Michael J.Q. Zhang, Eunsol Choi (ACL Anthology metadata: "Michael Zhang", Eunsol Choi) |
| Year | 2021 |
| Venue | Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing (EMNLP 2021), pp. 7371–7387 |
| Theme | Temporal QA and temporal reasoning |
| Type | peer-reviewed paper (benchmark) |
| Landing page | <https://aclanthology.org/2021.emnlp-main.586/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2109.06157> (HTTP 200, only v1, 13 Sep 2021; comment "Accepted at EMNLP 2021") |
| Downloaded from | <https://aclanthology.org/2021.emnlp-main.586.pdf> |
| File | `47-zhang-2021-situatedqa/situatedqa.pdf` (17 pages) |
| Code / data | <https://situatedqa.github.io/> (opened, HTTP 200, project page with data, code and datasheet) |
| Cite as | Zhang, M. J. Q., & Choi, E. (2021). SituatedQA: Incorporating extra-linguistic contexts into QA. In *Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing* (pp. 7371–7387). Association for Computational Linguistics. https://doi.org/10.18653/v1/2021.emnlp-main.586 |

### Summary

The paper argues that many open-retrieval questions have answers that depend on when (TEMP) or where (GEO) they are asked. It defines two tasks: situated QA, where the model gets a question plus a context value (a date or a location) and must give the answer for that context, and context-dependent question identification (p. 2–3). Annotators labelled 9K questions for temporal dependence and 2K for geographic dependence; about 16.5% of NQ-Open questions have context-dependent answers (abstract, p. 1), and identification agreement is Fleiss' κ 0.62 (TEMP) and 0.56 (GEO) (Table 2, p. 5). On situated QA, the best retrieval-based model reaches 23.0 EM on TEMP and 26.5 EM on GEO, against estimated human 57.0 and 34.0 (Table 5, p. 7). With an updated Feb 2021 Wikipedia corpus, a retrieval model scores 26.6 EM on stable answers but only 11.5 on answers that changed after 2018, the "roughly 15 point drop" (Table 9, p. 8).

### Relevance to AmendRAG

- Positioning: it is a standard citation for "the correct answer depends on a context value", which matches the thesis's reference-date (and case anchor date) conditioning. Table 9 also supports the claim that swapping in a newer corpus does not by itself make retrieval systems answer with the current state.
- It always supplies the context value as input and returns one answer. It does not produce conditional answers ("if before X … else …") when the date is missing, and it does not model partial amendments or transitional rules. Those gaps are what the thesis targets.

### Checks

Citation confirmed: authors, year and venue (EMNLP 2021 main) match. The "why" claim ("answers depend on temporal or geographic context, which relates to giving date-conditional answers") is confirmed for the first half. The relation to date-conditional answers is indirect: the dataset gives the date and expects a single answer. It does not generate answers that branch on an unknown date. The Anthology lists the first author as "Michael Zhang"; the PDF uses "Michael J.Q. Zhang".

---

## 48. Time-aware LMs: Time-Aware Language Models as Temporal Knowledge Bases

| Field | Value |
|---|---|
| Authors | Bhuwan Dhingra, Jeremy R. Cole, Julian Martin Eisenschlos, Daniel Gillick, Jacob Eisenstein, William W. Cohen (ACL Anthology lists "Dan Gillick" and "William Cohen") |
| Year | 2022 |
| Venue | Transactions of the Association for Computational Linguistics, vol. 10, pp. 257–273 (published 3/2022) |
| Theme | Temporal QA and temporal reasoning |
| Type | peer-reviewed paper (journal) |
| Landing page | <https://aclanthology.org/2022.tacl-1.15/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2106.15110> (HTTP 200, latest v2, 23 Apr 2022; comment "Version accepted to TACL"; journal-ref TACL 10, 257–273) |
| Downloaded from | <https://aclanthology.org/2022.tacl-1.15.pdf> |
| File | `48-dhingra-2022-time-aware-lms/time-aware-lms.pdf` (17 pages) |
| Code / data | TempLAMA: <https://github.com/google-research/language/tree/master/language/templama> (opened, HTTP 200) |
| Cite as | Dhingra, B., Cole, J. R., Eisenschlos, J. M., Gillick, D., Eisenstein, J., & Cohen, W. W. (2022). Time-aware language models as temporal knowledge bases. *Transactions of the Association for Computational Linguistics, 10*, 257–273. https://doi.org/10.1162/tacl_a_00459 |

### Summary

Language models are trained on a snapshot of text, but many facts are valid only for a time span. The authors name three problems: averaging over conflicting facts, forgetting facts from under-represented periods, and poor calibration for future periods (p. 1). They build TempLAMA, 50,310 cloze queries from Wikidata across 11 years, where each query is paired with a year and the answer changes over time (p. 4). Their fix is to prefix each training example with its year ("year: 2018") during T5 training (p. 2). On TempLAMA this Temporal model reaches 28.2 F1 overall, against 26.6 for the same model trained without time and 27.3 for a 6.6B-parameter ensemble of yearly models (Table 2, p. 5). The paper also shows that time-aware models can be "refreshed" with new data without retraining from scratch (abstract, p. 1).

### Relevance to AmendRAG

- Motivation and positioning: it documents that parametric knowledge blurs time-scoped facts ("averaging") and goes stale, which supports storing sources unchanged and reconstructing the state for a reference date outside the model.
- It works in the closed-book setting and conditions on a single timestamp. The authors say they did not test "before" or "during" expressions (p. 9), and it has no notion of partial change, reversal or a case anchor date that differs from the question date.

### Checks

Citation confirmed: TACL vol. 10 (2022), pp. 257–273, DOI 10.1162/tacl_a_00459. The proposal's "et al." hides five co-authors; the full list is above. arXiv v1 dates from June 2021, but 2022 is the correct year for the journal version.

---

## 49. Test of Time: A Benchmark for Evaluating LLMs on Temporal Reasoning

| Field | Value |
|---|---|
| Authors | Bahare Fatemi, Mehran Kazemi (ICLR proceedings: Seyed Mehran Kazemi), Anton Tsitsulin, Karishma Malkan, Jinyeong Yim, John Palowitch, Sungyong Seo, Jonathan Halcrow, Bryan Perozzi |
| Year | 2025 |
| Venue | International Conference on Learning Representations (ICLR 2025), conference paper |
| Theme | Temporal QA and temporal reasoning |
| Type | peer-reviewed paper (benchmark) |
| Landing page | <https://proceedings.iclr.cc/paper_files/paper/2025/hash/eb7295a8bc613b375726659c2ecd6f14-Abstract-Conference.html>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2406.09170> (HTTP 200, only v1, 13 Jun 2024, no venue comment). OpenReview was not checked: it showed a "Verifying your browser" page |
| Downloaded from | <https://proceedings.iclr.cc/paper_files/paper/2025/file/eb7295a8bc613b375726659c2ecd6f14-Paper-Conference.pdf> |
| File | `49-fatemi-2025-test-of-time/test-of-time.pdf` (22 pages) |
| Code / data | <https://huggingface.co/datasets/baharef/ToT> (opened, HTTP 200) |
| Cite as | Fatemi, B., Kazemi, S. M., Tsitsulin, A., Malkan, K., Yim, J., Palowitch, J., Seo, S., Halcrow, J., & Perozzi, B. (2025). Test of Time: A benchmark for evaluating LLMs on temporal reasoning. In *International Conference on Learning Representations (ICLR 2025)*. https://proceedings.iclr.cc/paper_files/paper/2025/hash/eb7295a8bc613b375726659c2ecd6f14-Abstract-Conference.html |

### Summary

The authors argue that temporal-reasoning benchmarks built on real knowledge-graph facts let LLMs answer from memorised knowledge, so they build synthetic tests instead (p. 1–2). ToT-Semantic gives the model a list of anonymised time-stamped facts and asks eight question types (for example EventAtTimeT, BeforeAfter, Timeline), 2,800 questions in total (p. 5); ToT-Arithmetic has 1,850 crowd-sourced questions on date and duration arithmetic (p. 6). Across five LLMs, questions that need one fact are easier than multi-fact ones: EventAtWhatTime averages 91.94% but Timeline only 31.66% (Table 6, p. 8). The order of the facts in the prompt matters: average accuracy is 58.82% with shuffled facts and 71.95% when facts are sorted by target entity and start time (Table 8, p. 9). Duration questions in ToT-Arithmetic average 15.40% (Table 9, p. 10).

### Relevance to AmendRAG

- Evaluation design and baseline: Table 8 is direct evidence for how to order evidence in the ordered-evidence long-context baseline (sorted beats shuffled by about 13 points on average). The finding that "is date T inside interval [T1, T2]" is harder than reading a date off a fact (p. 9) supports doing the date logic deterministically rather than in the LLM.
- Its facts are synthetic, anonymised, one fact per sentence (Appendix H, p. 21–22), with no amendments, partial changes, reversals or source documents. The thesis's natural amendment histories test what ToT leaves out.

### Checks

Proposal cites "Fatemi, B., et al. (2024) … arXiv:2406.09170" and asks to check for ICLR 2025. Confirmed: published at ICLR 2025 (proceedings page and PDF header "Published as a conference paper at ICLR 2025"). The citation year should be 2025 for the peer-reviewed version; the folder slug keeps 2024 as assigned. arXiv has only v1 (June 2024); I did not compare it with the ICLR version, so numbers above are from the ICLR PDF only.

---

# Conditional answers and abstention

## 50. ConditionalQA: A Complex Reading Comprehension Dataset with Conditional Answers

| Field | Value |
|---|---|
| Authors | Haitian Sun, William W. Cohen (ACL Anthology: William Cohen), Ruslan Salakhutdinov |
| Year | 2022 |
| Venue | Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (ACL 2022), Volume 1: Long Papers, pp. 3627–3637, Dublin |
| Theme | Conditional answers and abstention |
| Type | peer-reviewed paper (benchmark) |
| Landing page | <https://aclanthology.org/2022.acl-long.253/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2110.06884> (HTTP 200, only v1, 13 Oct 2021, no venue comment) |
| Downloaded from | <https://aclanthology.org/2022.acl-long.253.pdf> |
| File | `50-sun-2022-conditionalqa/conditionalqa.pdf` (11 pages) |
| Code / data | <https://haitian-sun.github.io/conditionalqa/> (opened, HTTP 200, "ConditionalQA Homepage") |
| Cite as | Sun, H., Cohen, W. W., & Salakhutdinov, R. (2022). ConditionalQA: A complex reading comprehension dataset with conditional answers. In *Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 3627–3637). Association for Computational Linguistics. https://doi.org/10.18653/v1/2022.acl-long.253 |

### Summary

ConditionalQA is a reading-comprehension dataset over 652 UK public-policy pages from gov.uk (the ShARC corpus), where many answers hold only under conditions the user has not stated (p. 2, p. 5). Each example has a long document, a user scenario and a question; the model must return all answers that fit the scenario, each with the list of conditions it depends on (p. 3–4). Answer format: an answer is "yes"/"no", an extracted text span, or "not answerable"; each answer carries a list of conditions, and a condition is a whole HTML element of the document (for example a `<p>` or `<li>`) that must hold but is not covered by the scenario; deterministic answers have an empty list (§3.3, p. 4; examples in Table 1, p. 6). Conditions are scored as element-level F1 and multiplied into answer EM ("EM w/ conditions") (§3.4, p. 4). There are 3,427 questions (2,338/285/804 train/dev/test, p. 6); 803 have conditional answers and 122 yes/no questions have both "yes" and "no" under different conditions (Table 5 and Appendix A, p. 11). The best baseline reaches 64.9% on yes/no (majority baseline 62.2%) and 25.2 EM on extractive answers; with conditions the best scores are 49.1 and 22.5, and conditional-answer EM with conditions is at most 4.7 against 48.3 for humans (Table 2, p. 7).

### Relevance to AmendRAG

- Closest analogue for the thesis's conditional answers ("if built before 2017 … else …"): its "answer + list of conditions" output and the "EM with conditions" metric can be reused or adapted for the date-less questions in the benchmark, and its "not answerable" label is a precedent for abstention.
- Its conditions are eligibility facts within one static document version (relationship to the deceased, country of residence). It has no time dimension: no amendments, effective dates or transitional rules. The thesis's conditions are mainly anchor-date ranges that come from amendment history, and they are derived by deterministic reconstruction instead of being selected as HTML elements.

### Checks

Citation confirmed: authors, year and venue (ACL 2022, long papers) match. The "why" claim ("conditional answers over UK policy documents") is confirmed: the corpus is UK government public-policy web pages (gov.uk), not statutes. The question count of 3,427 is my sum of the three splits on p. 6; Table 5 counts answer types and is not a question total.

---

## 51. Abstention survey: Know Your Limits: A Survey of Abstention in Large Language Models

| Field | Value |
|---|---|
| Authors | Bingbing Wen, Jihan Yao, Shangbin Feng, Chenjun Xu, Yulia Tsvetkov, Bill Howe, Lucy Lu Wang |
| Year | 2025 |
| Venue | Transactions of the Association for Computational Linguistics, vol. 13, pp. 529–556 (published 6/2025) |
| Theme | Conditional answers and abstention |
| Type | survey (peer-reviewed journal) |
| Landing page | <https://aclanthology.org/2025.tacl-1.26/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2407.18418> (HTTP 200, latest v3, 12 Feb 2025; comment "TACL 2024") |
| Downloaded from | <https://aclanthology.org/2025.tacl-1.26.pdf> |
| File | `51-wen-2025-abstention-survey/abstention-survey.pdf` (28 pages) |
| Code / data | Paper list: <https://github.com/chenjux/abstention> (opened, HTTP 200) |
| Cite as | Wen, B., Yao, J., Feng, S., Xu, C., Tsvetkov, Y., Howe, B., & Wang, L. L. (2025). Know your limits: A survey of abstention in large language models. *Transactions of the Association for Computational Linguistics, 13*, 529–556. https://doi.org/10.1162/tacl_a_00754 |

### Summary

The survey defines abstention as an LLM's refusal to answer a query. It treats abstention as a spectrum that includes expressing uncertainty and "partial abstention" (answering and abstaining in one response) (p. 2). It proposes a framework with three perspectives: the query (ambiguous or incomplete, unanswerable, insufficient context, knowledge conflicts), the model's confidence, and human values (Figure 1 and §2.1, p. 2–3). It groups methods by lifecycle stage: pretraining, alignment and inference (§3). It reviews benchmarks (§4.1, Table 3) and metrics built on an abstention confusion matrix (Table 1, p. 10): abstention accuracy, precision, recall and F1, coverage, reliable accuracy (R-Acc), effective reliability, and risk-coverage curves (p. 10–11). It also discusses over-abstention, abstention as a trigger for follow-up questions or retrieval, and personalised abstention (§5, p. 12–13). It is a survey and reports no new experiments.

### Relevance to AmendRAG

- Evaluation method: the confusion matrix and metrics (abstention precision and recall, coverage, R-Acc) give a ready, citable definition for the thesis's abstention measure. The query-side reasons (incomplete query, insufficient context, knowledge conflict) match the thesis's abstain triggers: missing anchor date, missing amendment, or unresolved conflicting change events.
- The survey treats abstention as binary or partial refusal. It does not cover conditional answering, where the system answers for every possible value of a missing fact ("if built before 2017 … else …") instead of abstaining. The thesis can position conditional answers as an alternative to the follow-up questions described on p. 13.

### Checks

Proposal cites "Wen, B., et al. (2025) … TACL (verify)". Confirmed: TACL vol. 13 (2025), pp. 529–556, DOI 10.1162/tacl_a_00754. The arXiv comment says "TACL 2024", but the published version is 2025, so cite 2025. The PDF footer reads "Submission batch: 8/2024; Revision batch: 12/2025; Published 6/2025". The revision date after the publication date looks like a typo in the PDF. Page numbers above are PDF pages (the journal pagination starts at 529).

---

# Knowledge conflicts and outdated context

## 52. Entity-based knowledge conflicts: Entity-Based Knowledge Conflicts in Question Answering

| Field | Value |
|---|---|
| Authors | Shayne Longpre, Kartik Perisetla, Anthony Chen, Nikhil Ramesh, Chris DuBois, Sameer Singh |
| Year | 2021 |
| Venue | Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing (EMNLP 2021), pp. 7052–7063 |
| Theme | Knowledge conflicts and outdated context |
| Type | peer-reviewed paper |
| Landing page | <https://aclanthology.org/2021.emnlp-main.565/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2109.05052> (HTTP 200, latest v2, 12 Jan 2022; comment "Accepted to Empirical Methods in Natural Language Processing (EMNLP) 2021") |
| Downloaded from | <https://aclanthology.org/2021.emnlp-main.565.pdf> |
| File | `52-longpre-2021-knowledge-conflicts/knowledge-conflicts.pdf` (12 pages) |
| Code / data | <https://github.com/apple/ml-knowledge-conflicts> (opened, HTTP 200; now served as apple-aiml-research/ml-knowledge-conflicts) |
| Cite as | Longpre, S., Perisetla, K., Chen, A., Ramesh, N., DuBois, C., & Singh, S. (2021). Entity-based knowledge conflicts in question answering. In *Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing* (pp. 7052–7063). Association for Computational Linguistics. https://doi.org/10.18653/v1/2021.emnlp-main.565 |

### Summary

The paper defines knowledge conflicts as cases where the passage given at inference time contradicts what the model learned in training (p. 1). It builds conflicts automatically by replacing every mention of a named-entity answer in the gold passage with another entity, so the correct answer changes (Figure 1 and §2, p. 1–2). It measures a "memorization ratio" MR = p_o / (p_o + p_s), the share of predictions that return the original (memorised) answer rather than the substituted one (p. 5). A T5 reader trained on NQ has MR 30% on NQ train and 27% on NQ dev with answer overlap; a NewsQA-trained reader has MR up to 94% (Figure 3, p. 5). MR rises with model size, from under 15% to 50% or more (p. 6). Adding substituted examples to training cuts MR to near zero (for example 29.5 → 2.6 on NQ train) and improves EM on out-of-distribution sets by 7.1 (NQ dev NAO) and 4.4 (NewsQA) points (Table 4, p. 9).

### Relevance to AmendRAG

- Motivation: when an amendment changes a rule the model has memorised, the model may ignore the retrieved amended text and answer from memory. This supports deterministic reconstruction from stored change events instead of trusting the LLM to prefer the context.
- Its conflicts are artificial single-entity swaps in one passage, with a single correct context. Amendment collections contain several legitimate versions at once (old rule, new rule, transitional rule), and the right one depends on dates. That is an inter-context, time-scoped conflict, which this paper does not study.

### Checks

Citation confirmed: EMNLP 2021, ACL Anthology page found (<https://aclanthology.org/2021.emnlp-main.565/>, DOI 10.18653/v1/2021.emnlp-main.565). Minor internal inconsistency in the paper: the abstract and introduction say the mitigation improves out-of-distribution results "by 4%–7%" (F1 in the introduction), but Table 4 reports EM gains of +4.4 and +7.1. No other issues.

---

## 53. Adaptive chameleon or stubborn sloth: Revealing the Behavior of Large Language Models in Knowledge Conflicts

| Field | Value |
|---|---|
| Authors | Jian Xie, Kai Zhang, Jiangjie Chen, Renze Lou, Yu Su |
| Year | 2024 |
| Venue | International Conference on Learning Representations (ICLR 2024), conference paper (spotlight, per arXiv comment) |
| Theme | Knowledge conflicts and outdated context |
| Type | peer-reviewed paper |
| Landing page | <https://proceedings.iclr.cc/paper_files/paper/2024/hash/99261adc8a6356b38bcf999bba9a26dc-Abstract-Conference.html>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2305.13300> (HTTP 200, latest v4, 27 Feb 2024; comment "ICLR 2024 (Spotlight)"). OpenReview (<https://openreview.net/forum?id=auKAUJZMO6>, ID from the code repository's BibTeX) was not checked: it showed a "Verifying your browser" page |
| Downloaded from | <https://proceedings.iclr.cc/paper_files/paper/2024/file/99261adc8a6356b38bcf999bba9a26dc-Paper-Conference.pdf> |
| File | `53-xie-2024-knowledge-conflicts/knowledge-conflicts.pdf` (24 pages) |
| Code / data | <https://github.com/OSU-NLP-Group/LLM-Knowledge-Conflict> (opened, HTTP 200) |
| Cite as | Xie, J., Zhang, K., Chen, J., Lou, R., & Su, Y. (2024). Adaptive chameleon or stubborn sloth: Revealing the behavior of large language models in knowledge conflicts. In *International Conference on Learning Representations (ICLR 2024)*. https://proceedings.iclr.cc/paper_files/paper/2024/hash/99261adc8a6356b38bcf999bba9a26dc-Abstract-Conference.html |

### Summary

The paper asks how LLMs react when retrieved evidence contradicts what they believe ("counter-memory") (p. 1). It first elicits each model's own answer and a supporting "parametric memory" passage on PopQA and StrategyQA. It then has ChatGPT write a coherent passage that supports a different answer, and keeps only pairs that pass entailment and consistency checks (Figure 1, §3, p. 3–5). It ends up with, for example, 7,947 PopQA and 1,245 StrategyQA examples for ChatGPT (Table 4, p. 5). When a coherent counter-memory passage is the only evidence, LLMs mostly accept it; entity-substitution evidence in the style of Longpre et al. (2021) is more often ignored (Figure 2, p. 6–7). When evidence for both sides is shown, models show confirmation bias. GPT-4's memorization ratio rises from 8.9% with no supporting passage to 50.3% with one supporting passage out of three (Table 6, PopQA, p. 8), and reaches 80% for the most popular questions (p. 8). Evidence order also matters: for Llama2-7B on PopQA the ratio is 33.3% when the parametric-memory passage comes first and 82.8% when the counter-memory passage comes first (Table 5, p. 8).

### Relevance to AmendRAG

- Motivation: an amended rule is "counter-memory" to an LLM that learned the old rule. The confirmation-bias result (models side with the passage they already believe when both old and new versions are retrieved) is exactly the risk in plain RAG over amendment histories, where old and new rule texts are both retrieved. This supports resolving versions deterministically before generation.
- The order-sensitivity result (Table 5) is relevant to the ordered-evidence long-context baseline. The paper's conflicts are about a single "true" fact; it does not consider conflicts that are both valid for different dates or cases, which is the thesis's setting.

### Checks

Citation confirmed: authors, year and venue (ICLR 2024) match; arXiv comment adds "Spotlight". Downloaded the ICLR proceedings PDF ("Published as a conference paper at ICLR 2024"). No issues.

---

## 54. Knowledge conflicts survey: Knowledge Conflicts for LLMs: A Survey

| Field | Value |
|---|---|
| Authors | Rongwu Xu, Zehan Qi, Zhijiang Guo, Cunxiang Wang, Hongru Wang, Yue Zhang, Wei Xu |
| Year | 2024 |
| Venue | Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing (EMNLP 2024), pp. 8541–8565, Miami |
| Theme | Knowledge conflicts and outdated context |
| Type | survey (peer-reviewed conference paper) |
| Landing page | <https://aclanthology.org/2024.emnlp-main.486/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2403.08319> (HTTP 200, latest v2, 22 Jun 2024; same seven authors; no venue in the arXiv comment) |
| Downloaded from | <https://aclanthology.org/2024.emnlp-main.486.pdf> |
| File | `54-xu-2024-knowledge-conflicts-survey/knowledge-conflicts-survey.pdf` (25 pages) |
| Code / data | Paper list: <https://github.com/pillowsofwind/Knowledge-Conflicts-Survey> (opened, HTTP 200, "[EMNLP 2024] The official GitHub repo …") |
| Cite as | Xu, R., Qi, Z., Guo, Z., Wang, C., Wang, H., Zhang, Y., & Xu, W. (2024). Knowledge conflicts for LLMs: A survey. In *Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing* (pp. 8541–8565). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.emnlp-main.486 |

### Summary

The survey sorts knowledge conflicts into three types: context-memory (retrieved or given text contradicts the model's parametric knowledge), inter-context (retrieved texts contradict each other) and intra-memory (the model gives inconsistent answers to paraphrased questions) (Figure 1, p. 1). For each type it reviews causes, model behaviour and solutions (Figure 2, p. 2). It names temporal misalignment as a cause of context-memory conflict, where the newer context is treated as correct (§2.1, p. 2–3). It names outdated information as a cause of inter-context conflict: "retrieved documents may contain updated and outdated information … simultaneously" (§3.1, p. 5). Its future directions call for conflicts "in the wild" rather than artificial misinformation, for finer-grained solutions that recognise "outdated facts, or partially correct data", and for evaluation on downstream tasks such as legal document analysis (§5, p. 7–8). Appendix tables list datasets (Table 1, p. 21) and compare reported results (Tables 2–3). It is a survey and reports no new experiments.

### Relevance to AmendRAG

- Positioning: the thesis's core problem is an inter-context conflict caused by outdated information (base rule vs. amendments in one collection), together with context-memory conflict when the model has learned an old rule. The survey gives the vocabulary and the reference list for this framing.
- The survey treats conflicts as something to detect and resolve toward one correct answer. It does not cover the legal case where several versions are valid at once and the right one depends on a case anchor date (transitional applicability), nor partial supersession or reversal. Its §5 call for "partially correct data" and legal evaluation is an opening the thesis can cite.

### Checks

Proposal cites "Xu, R., et al. (2024) … EMNLP 2024 (verify; find the ACL Anthology page)". Confirmed: EMNLP 2024 main conference, pp. 8541–8565, ACL Anthology <https://aclanthology.org/2024.emnlp-main.486/>, DOI 10.18653/v1/2024.emnlp-main.486. I did not check whether arXiv v1 had a different author list; v2 matches the Anthology.

---

# Long-context LLMs vs. RAG

## 55. Lost in the Middle: How Language Models Use Long Contexts

| Field | Value |
|---|---|
| Authors | Nelson F. Liu, Kevin Lin, John Hewitt, Ashwin Paranjape, Michele Bevilacqua, Fabio Petroni, Percy Liang |
| Year | 2024 |
| Venue | Transactions of the Association for Computational Linguistics, vol. 12, pp. 157–173 (published 2/2024) |
| Theme | Long-context LLMs vs. RAG |
| Type | peer-reviewed paper (journal) |
| Landing page | <https://aclanthology.org/2024.tacl-1.9/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2307.03172> (HTTP 200, latest v3, 20 Nov 2023; comment "Accepted for publication in … TACL, 2023") |
| Downloaded from | <https://aclanthology.org/2024.tacl-1.9.pdf> |
| File | `55-liu-2024-lost-in-the-middle/lost-in-the-middle.pdf` (17 pages) |
| Code / data | The paper points to nelsonliu.me/papers/lost-in-the-middle (not opened); the code repository <https://github.com/nelson-liu/lost-in-the-middle> was opened (HTTP 200, "Code and data for 'Lost in the Middle …'") |
| Cite as | Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F., & Liang, P. (2024). Lost in the middle: How language models use long contexts. *Transactions of the Association for Computational Linguistics, 12*, 157–173. https://doi.org/10.1162/tacl_a_00638 |

### Summary

The paper tests how well LLMs use information at different positions in a long input. It uses two controlled tasks: multi-document QA (one answer-bearing Wikipedia passage among 10, 20 or 30 distractors, based on NaturalQuestions-Open) and synthetic key-value retrieval (p. 1–3). Models tested include MPT-30B-Instruct, LongChat-13B (16K), GPT-3.5-Turbo and Claude-1.3 (p. 1). Accuracy follows a U-shape: highest when the relevant passage is first or last, lowest in the middle (Figure 1, p. 2). GPT-3.5-Turbo's accuracy can drop by more than 20 points, and in the 20- and 30-document settings it falls below its closed-book score of 56.1% (Table 1 and p. 6). Extended-context variants perform about the same as their shorter-context versions (p. 6). In open-domain QA, reader accuracy saturates long before retriever recall: going beyond 20 retrieved documents adds about 1.5% for GPT-3.5-Turbo and about 1% for Claude-1.3 (Figure 11, p. 10).

### Relevance to AmendRAG

- Baseline design: the ordered-evidence long-context baseline puts a full amendment history into the prompt. This paper predicts that the model will under-use events placed in the middle of a long history. The baseline should therefore report the position of the decisive amendment, or test more than one ordering (chronological, reverse-chronological).
- The study uses one relevant passage among unrelated distractors. In amendment histories, all passages are relevant, and the answer depends on combining them in date order. The paper does not test that kind of multi-passage temporal combination, so it motivates the thesis's baseline but cannot predict its full difficulty.

### Checks

Citation confirmed: TACL vol. 12 (2024), pp. 157–173, DOI 10.1162/tacl_a_00638. The proposal's "why" claim (relevant to the ordered-evidence long-context baseline) is reasonable and matches the paper's content. The arXiv comment says "TACL, 2023", but the journal issue is 2024; cite 2024. No other issues.

---

## 56. Self-Route: Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach

| Field | Value |
|---|---|
| Authors | Zhuowan Li, Cheng Li, Mingyang Zhang, Qiaozhu Mei, Michael Bendersky |
| Year | 2024 |
| Venue | Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing: Industry Track (EMNLP 2024 Industry), pp. 881–893, Miami |
| Theme | Long-context LLMs vs. RAG |
| Type | peer-reviewed paper (industry track) |
| Landing page | <https://aclanthology.org/2024.emnlp-industry.66/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2407.16833> (HTTP 200, latest v2, 17 Oct 2024; comment "Accepted to EMNLP 2024 industry track") |
| Downloaded from | <https://aclanthology.org/2024.emnlp-industry.66.pdf> |
| File | `56-li-2024-self-route/self-route.pdf` (13 pages) |
| Code / data | none found (the paper uses public LongBench and ∞Bench data; no code link in the PDF) |
| Cite as | Li, Z., Li, C., Zhang, M., Mei, Q., & Bendersky, M. (2024). Retrieval augmented generation or long-context LLMs? A comprehensive study and hybrid approach. In *Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing: Industry Track* (pp. 881–893). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.emnlp-industry.66 |

### Summary

The paper compares RAG with full long-context (LC) prompting on nine LongBench and ∞Bench datasets with Gemini-1.5-Pro, GPT-4O and GPT-3.5-Turbo (§3, p. 2–3). RAG uses 300-word chunks and the top-5 chunks from Contriever or Dragon (p. 3). With enough context window, LC beats RAG on average by 7.6 points for Gemini-1.5-Pro, 13.1 for GPT-4O and 3.6 for GPT-3.5-Turbo (p. 3; Table 1, p. 4). For 63% of queries, the RAG and LC predictions are identical (p. 4). This motivates Self-Route: the model first answers from retrieved chunks with the instruction "Write unanswerable if the query can not be answered based on the provided text", and only queries it declines go to full LC (§4.2, p. 4). Self-Route scores 46.41 vs. LC 49.70 for Gemini-1.5-Pro while using 38.39% of LC's tokens, and 48.89 vs. 48.67 for GPT-4O with 61.40% of the tokens (Table 1, p. 4). RAG failures are grouped as multi-step, general, long/complex and implicit queries (p. 5–6).

### Relevance to AmendRAG

- Baselines and cost measure: it justifies including both a RAG baseline and a long-context baseline, and reporting tokens as a cost measure. Self-Route's "answer or say unanswerable, then fall back" is a simple pattern for the thesis's abstention and for an agentic variant that escalates to the full amendment history only when needed.
- Its datasets are general reading comprehension (NarrativeQA, Qasper, HotpotQA, etc.), with no versioned or amended documents. Amendment questions look like its "multi-step" and "implicit" failure types (you must find every later change to a rule), so its conclusion that RAG suffices for most queries may not carry over. The thesis can test this.

### Checks

Proposal cites "Li, Z., et al. (2024) … EMNLP 2024 Industry Track (verify)". Confirmed: EMNLP 2024 Industry Track, pp. 881–893, DOI 10.18653/v1/2024.emnlp-industry.66. One inconsistency inside the paper: the text says 82% of queries are solved in the RAG-and-Route step for Gemini-1.5-Pro (p. 4), but Table 1 reports 76.78% "answerable" for Gemini-1.5-Pro with Contriever (77.88% with Dragon, Table 2). No code repository found.

---

## 57. LOFT: Scalable and More Realistic Long-Context Evaluation (arXiv title: Can Long-Context Language Models Subsume Retrieval, RAG, SQL, and More?)

| Field | Value |
|---|---|
| Authors | Jinhyuk Lee, Anthony Chen, Zhuyun Dai, Dheeru Dua, Devendra Singh Sachan, Michael Boratko, Yi Luan, Sébastien M. R. Arnold (Anthology: Séb Arnold), Vincent Perot, Siddharth Dalmia, Hexiang Hu, Xudong Lin, Panupong Pasupat, Aida Amini, Jeremy R. Cole, Sebastian Riedel, Iftekhar Naim, Ming-Wei Chang, Kelvin Guu |
| Year | 2025 |
| Venue | Findings of the Association for Computational Linguistics: NAACL 2025, pp. 6713–6738 (published under the new title "LOFT: Scalable and More Realistic Long-Context Evaluation") |
| Theme | Long-context LLMs vs. RAG |
| Type | peer-reviewed paper (benchmark) |
| Landing page | <https://aclanthology.org/2025.findings-naacl.374/>: checked 2026-12-13 with Playwright: HTTP 200; same 19 authors and same abstract as the arXiv preprint, but a different title. Also checked <https://arxiv.org/abs/2406.13121> (HTTP 200, only v1, 19 Jun 2024; comment "29 pages. Dataset available at …"; no venue). An OpenReview version titled "Can Long-Context Language Models Subsume Retrieval, SQL, and More?" exists (<https://openreview.net/forum?id=FjeJB0OUhN>) but could not be opened: browser-verification page, and HTTP 403 on the PDF |
| Downloaded from | <https://aclanthology.org/2025.findings-naacl.374.pdf> |
| File | `57-lee-2025-loft/loft.pdf` (26 pages) |
| Code / data | <https://github.com/google-deepmind/loft> (opened, HTTP 200, "LOFT: A 1 Million+ Token Long-Context Benchmark"; its README still cites the arXiv preprint) |
| Cite as | Lee, J., Chen, A., Dai, Z., Dua, D., Sachan, D. S., Boratko, M., Luan, Y., Arnold, S. M. R., Perot, V., Dalmia, S., Hu, H., Lin, X., Pasupat, P., Amini, A., Cole, J. R., Riedel, S., Naim, I., Chang, M.-W., & Guu, K. (2025). LOFT: Scalable and more realistic long-context evaluation. In *Findings of the Association for Computational Linguistics: NAACL 2025* (pp. 6713–6738). Association for Computational Linguistics. https://doi.org/10.18653/v1/2025.findings-naacl.374 |

### Summary

LOFT is a benchmark of 6 task types and 35 datasets in text, image, video and audio. It tests whether a long-context LM can do retrieval, RAG, SQL-like reasoning and many-shot in-context learning with the whole corpus in its prompt, at 32k, 128k or 1M tokens (p. 1–4, Table 1). The authors' "Corpus-in-Context" (CiC) prompting puts the corpus with document IDs, instructions and few-shot examples into one prompt (§3, p. 4–5). At 128k tokens, Gemini 1.5 Pro averages 0.77 Recall@1 on text retrieval vs. 0.76 for the specialised Gecko retriever, and 0.53 on RAG vs. 0.52 for a retrieve-then-read pipeline (Table 2, p. 7). It is much weaker on SQL-like tasks: 0.38 average accuracy vs. 0.65 for a specialised pipeline (Table 2). Performance drops when the corpus grows to 1M tokens (Figure 4) and when the gold document sits later in the corpus (positional analysis, p. 5). The limitations section notes the cost: the 128k test sets need about 448M input tokens, which cost $1,568 with Gemini 1.5 Pro at the time of writing (p. 10).

### Relevance to AmendRAG

- Baseline: it supports the "put everything in context" option behind the ordered-evidence long-context baseline. It shows such a baseline can match RAG at 128k on general QA, so it is a fair comparison, not a straw man. Its cost figures support the thesis's cost measure.
- Its weak point, compositional SQL-like reasoning over structured data, is close to what amendment reconstruction needs: applying ordered change operations and filtering by dates. This supports the thesis's choice to do that step deterministically. LOFT has no versioned or time-scoped corpora.

### Checks

Proposal cites "Lee, J., et al. (2024). Can long-context language models subsume retrieval, RAG, SQL, and more? (LOFT). arXiv:2406.13121" and asks to check the venue. Venue found: published as Findings of NAACL 2025 under a new title, "LOFT: Scalable and More Realistic Long-Context Evaluation". The title, year (2025) and venue in the citation should be updated. The folder slug keeps "2024" as assigned. I did not compare the arXiv v1 with the NAACL version; all numbers above come from the NAACL PDF. I could not confirm whether the OpenReview version was a NeurIPS 2024 submission, because OpenReview blocked automated access.

---

# LLM information extraction and structured output

## 58. Generative IE survey: Large Language Models for Generative Information Extraction: A Survey

| Field | Value |
|---|---|
| Authors | Derong Xu, Wei Chen, Wenjun Peng, Chao Zhang, Tong Xu, Xiangyu Zhao, Xian Wu, Yefeng Zheng, Yang Wang, Enhong Chen |
| Year | 2024 (arXiv v3, 31 Oct 2024; journal version online 11 Nov 2024, issue Dec 2024) |
| Venue | Frontiers of Computer Science 18(6), article 186357 (Springer / Higher Education Press), DOI 10.1007/s11704-024-40555-y; also arXiv:2312.17617v3 |
| Theme | LLM information extraction and structured output |
| Type | survey |
| Landing page | <https://arxiv.org/abs/2312.17617>: checked 2026-12-13 with Playwright: HTTP 200, title and ten authors match. Journal page <https://link.springer.com/article/10.1007/s11704-024-40555-y> (HTTP 200): same title and authors, vol. 18, issue 6, article 186357. Crossref lists a CC BY 4.0 licence. |
| Downloaded from | <https://arxiv.org/pdf/2312.17617v3> |
| File | `58-xu-2024-generative-ie-survey/generative-ie-survey.pdf` (47 pages) |
| Code / data | <https://github.com/quqxui/Awesome-LLM4IE-Papers> (opened 2026-12-13): the paper list the survey calls its "LLM4IE repository" (p. 1). No code or data of its own. |
| Cite as | Xu, D., Chen, W., Peng, W., Zhang, C., Xu, T., Zhao, X., Wu, X., Zheng, Y., Wang, Y., & Chen, E. (2024). Large language models for generative information extraction: A survey. *Frontiers of Computer Science, 18*(6), 186357. https://doi.org/10.1007/s11704-024-40555-y |

### Summary

The survey reviews work that uses LLMs to *generate* structured output (entities, relations, events) instead of tagging spans (pp. 1–3). It organises the field in two taxonomies: IE subtasks (NER, RE, event extraction, universal IE) and techniques (supervised fine-tuning, few-shot and zero-shot prompting, data augmentation, constrained decoding), plus domain applications, legal among them (Fig. 2, p. 5; p. 16). Its comparison tables show that fine-tuned models still lead. On ACE05 event extraction, argument classification reaches 72.94 Micro-F1 for InstructUIE (SFT, Flan-T5-11B), against 36.0 zero-shot and 58.5 in-context for Code4Struct (Code-davinci-002) (Table 4, p. 9). The evaluation section reports that ChatGPT "mostly performs worse than BERT-based models in the standard IE setting" and still struggles with event extraction (Sec. 6, p. 18). Constrained decoding (grammar-constrained decoding, e.g. Geng et al.) is one technique for keeping output in a valid structure (Sec. 4.4, p. 15). Open problems include "misalignment of structured output" and long-context input (Sec. 7, p. 18).

### Relevance to AmendRAG

- Method background for the change-event extractor: it places "LLM extracts a typed event record (operation, scope, effective date, source passage)" within event extraction and universal IE. It gives the main design options (prompting vs. fine-tuning, code-style vs. natural-language schemas, constrained decoding) and evidence that zero-shot extraction of event arguments is weak without schema support.
- What it leaves open: it covers news and general benchmarks (ACE05 etc.). It has no amendment-style events, no temporal scoping of extracted facts, and no deterministic downstream use of the extracted records. Schema validation plus reconstruction in the thesis goes past extraction accuracy alone.

### Checks

- Venue "Frontiers of Computer Science (verify)": confirmed. FCS 18(6), article 186357, 2024, DOI 10.1007/s11704-024-40555-y (Springer page and Crossref). The arXiv comment says the FCS version can be cited.
- Authors and year: confirmed (10 authors, first author Derong Xu, with Xu and Chen as equal first authors). The arXiv v1 is from December 2023. The file is v3 (31 Oct 2024).
- No issues with the citation apart from completing it with volume, issue, article number and DOI.

---

## 59. Guided generation (Outlines): Efficient Guided Generation for Large Language Models

| Field | Value |
|---|---|
| Authors | Brandon T. Willard, Rémi Louf (both Normal Computing, per the PDF) |
| Year | 2023 (arXiv v4, 19 Aug 2023; the PDF itself is dated 2023-07-14) |
| Venue | preprint (arXiv); no journal reference or venue comment on arXiv |
| Theme | LLM information extraction and structured output |
| Type | preprint |
| Landing page | <https://arxiv.org/abs/2307.09702>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match |
| Downloaded from | <https://arxiv.org/pdf/2307.09702v4> |
| File | `59-willard-2023-guided-generation/guided-generation.pdf` (18 pages) |
| Code / data | <https://github.com/dottxt-ai/outlines> (opened 2026-12-13): repository titled "Structured Outputs", 16.1k stars, actively maintained. The paper cites the older location `github.com/normal-computing/outlines` (p. 17). |
| Cite as | Willard, B. T., & Louf, R. (2023). *Efficient guided generation for large language models* (arXiv:2307.09702). arXiv. https://doi.org/10.48550/arXiv.2307.09702 |

### Summary

Guided generation masks tokens that would break a constraint at each decoding step. The usual approach scans the whole vocabulary at every step, an O(N) cost per token, where N is the vocabulary size (p. 2). The paper recasts regular-expression constraints as a finite-state machine and precomputes an index from FSM states to the vocabulary tokens each state accepts. Finding the valid next tokens then costs O(1) on average (pp. 2, 6–7; Fig. 1 on p. 6 shows the masking). The same indexing is extended to context-free grammars through LALR(1) parsers, which covers formats such as JSON, Python and SQL (p. 2; Sec. 4, pp. 12–15). The only empirical evaluation is one plot comparing the Guidance library and Outlines on GPT-2 with a single regex: Guidance's runtime grows with the number of generated tokens, while Outlines' stays near flat (Sec. 3.2, pp. 10–12). It reports no exact timings and no accuracy evaluation on downstream tasks. The authors report naive indices for a slightly augmented Python grammar at about 50 MB (p. 16).

### Relevance to AmendRAG

- Method component: it is the basis for schema-constrained decoding of change events. A JSON schema (operation, scope, effective date, source passage) can be enforced at generation time, so every extracted event parses and validates. Remaining errors are then about content, not format. This complements post-hoc schema validation.
- What it leaves open: it guarantees syntax only, not correct content. A well-formed event can still carry the wrong date or scope. It has no extraction benchmark, so it gives no evidence on extraction quality. The thesis still needs validation against source passages and its own accuracy measurement.

### Checks

- "The paper behind the Outlines library": confirmed. The abstract and p. 1 state "An implementation is provided in the open source Python library Outlines".
- "Schema-constrained decoding": partly confirmed. The paper covers regex and CFG constraints and names JSON as a CFG target (p. 2). It does not describe JSON Schema or Pydantic models specifically; that support lives in the library, not the paper.
- Citation: authors and arXiv ID are correct. It is a preprint with no peer-reviewed venue found. The file is v4.

---

## 60. HeidelTime: Multilingual and Cross-Domain Temporal Tagging

| Field | Value |
|---|---|
| Authors | Jannik Strötgen, Michael Gertz (Heidelberg University) |
| Year | 2013 (published online 8 May 2012) |
| Venue | Language Resources and Evaluation 47(2), 269–298 |
| Theme | LLM information extraction and structured output |
| Type | peer-reviewed journal article |
| Landing page | <https://doi.org/10.1007/s10579-012-9179-y> → <https://link.springer.com/article/10.1007/s10579-012-9179-y>: checked 2026-12-13 with Playwright: HTTP 200, title, authors, volume, issue and pages match |
| Downloaded from | <https://link.springer.com/content/pdf/10.1007/s10579-012-9179-y.pdf>. This is the publisher PDF, fetched 2026-12-14 through the University of Kaiserslautern library subscription. It is not open access; the authors' former self-archived copy now returns 404. |
| File | `60-strotgen-2013-heideltime/heideltime.pdf` (30 pages, licensed publisher copy) |
| Code / data | <https://github.com/HeidelTime/heideltime> (opened 2026-12-13; public repository with per-language `resources/`). The German WikiWarsDE corpus is public, according to the paper. |
| Cite as | Strötgen, J., & Gertz, M. (2013). Multilingual and cross-domain temporal tagging. *Language Resources and Evaluation, 47*(2), 269–298. https://doi.org/10.1007/s10579-012-9179-y |

Access: Springer subscription. The copy here came through the university library.

### Summary

The paper treats the extraction and normalisation of temporal expressions as a prerequisite for information extraction, question answering and summarisation. It reviews the challenges of temporal tagging across domains, annotated corpora and existing taggers. It then presents HeidelTime, a rule-based tagger whose code is kept strictly separate from its language resources (patterns, normalisation rules), so new languages are easy to add.

The authors developed resources for English and German. They also built the German WikiWarsDE corpus: 22 documents, 100,699 tokens and 2,240 temporal expressions (Table 2, p. 278). They evaluate HeidelTime across languages and domains (news, narratives and others), including the TempEval-2 competition.

Note: the result tables were not re-read for this entry, so no per-language scores are quoted.

### Relevance to AmendRAG

- A deterministic date normaliser for German. It can normalise German dates in amendment text, such as effective dates or "mit Wirkung vom …" and cut-off dates, before or alongside LLM change-event extraction. It can also cross-check the dates the LLM extracts.
- What it leaves open. It normalises date expressions but does not link a date to an operation or a scope. Relative legal references ("am Tag nach der Verkündung", or dates defined in another article) need document context that a tagger does not have. The thesis's change-event schema handles that.

### Checks

- The citation is confirmed: LRE 47(2), 269–298. It was published online in 2012, so some indexes list the year as 2012.
- "Temporal tagging of German dates" is confirmed. The paper states "we developed resources for English and German" and describes the public German corpus WikiWarsDE (pp. 270, 277–278).

---

# Legal NLP and legal QA

## 61. Legal NLP survey: Natural Language Processing in the Legal Domain

| Field | Value |
|---|---|
| Authors | Dirk Hartung, Daniel Martin Katz, Michael J. Bommarito, Lauritz Gerlach, Abhik Jana, Jerrold Soh (v2; Hartung and Katz share first authorship, per a footnote on p. 1) |
| Year | 2026 (arXiv v2, 11 May 2026); v1 dated 23 Feb 2023 |
| Venue | preprint (arXiv); no venue in the arXiv comment or journal reference. v2 reads like an anonymised submission draft. |
| Theme | Legal NLP and legal QA |
| Type | survey (preprint) |
| Landing page | <https://arxiv.org/abs/2302.12039>: checked 2026-12-13 with Playwright: HTTP 200, title matches. Author list differs from the citation: v2 lists Hartung first and adds Jerrold Soh. <https://arxiv.org/abs/2302.12039v1> (HTTP 200) lists Daniel Martin Katz, Dirk Hartung, Lauritz Gerlach, Abhik Jana, Michael J. Bommarito II, matching the citation given. |
| Downloaded from | <https://arxiv.org/pdf/2302.12039v2> |
| File | `61-hartung-2026-legal-nlp/legal-nlp.pdf` (15 pages) |
| Code / data | Not opened. The paper's dataset link is a Google Drive folder for reviewers (p. 2), which Sec. 10 (p. 11) says holds full-text PDFs to be treated as confidential, "only for peer review purposes". The final Zenodo/GitHub links are hidden for anonymisation. |
| Cite as | Hartung, D., Katz, D. M., Bommarito, M. J., Gerlach, L., Jana, A., & Soh, J. (2026). *Natural language processing in the legal domain* (arXiv:2302.12039v2). arXiv. https://doi.org/10.48550/arXiv.2302.12039. For v1: Katz, D. M., Hartung, D., Gerlach, L., Jana, A., & Bommarito, M. J., II (2023). |

### Summary

The paper surveys Legal NLP through a hand-curated corpus of technical papers published 2013–2024. The papers come from 21 publication outlets, search-engine queries and snowball sampling, screened by legally trained assistants. The final dataset has 932 papers (p. 2). Volume grew about sevenfold between 2013 and 2024 and doubles roughly every three years; more than a third of the corpus dates from after 2022 (p. 2, Fig. 1). Papers are labelled with an engineering-task taxonomy of seven categories, which includes "Legal Question Answering" under Information Retrieval and "Event Extraction" under Information Extraction (Table 1, p. 3). Since 2023 more than half of the papers span several categories (p. 4). English accounts for 54% of papers, Chinese for 10%, and German, French, Portuguese, Japanese and Italian for 3–5% each (pp. 6–7). Papers with no usable replication resources (Class I) fell from 92% in 2013 to 20% in 2022, and fully documented code plus data (Class III) rose from 4% to 46.1% (p. 9).

### Relevance to AmendRAG

- Positioning and motivation: a broad map of the field that places legal QA and legal IE as established tasks. It shows that German is a minor language in legal NLP (3–5%), which supports building a German amendment benchmark. Its reproducibility trend supports releasing the thesis's data and code.
- What it leaves open: it is bibliometric and does not discuss amendments, temporal validity of rules, or versioned legal corpora as a task. The thesis's problem does not appear as a category in its taxonomy.

### Checks

- "Verify the author order: the arXiv metadata may list Hartung first": confirmed. The latest version (v2, 11 May 2026) lists Hartung, Katz, Bommarito, Gerlach, Jana, Soh, with Hartung and Katz as equal first authors. v1 (2023) lists Katz, Hartung, Gerlach, Jana, Bommarito II, which matches the proposal's citation exactly. Either cite v1 as given, or update to v2's six authors, the year 2026, and Hartung first. The folder slug keeps "katz-2023" as assigned.
- Content changed between versions: the v1 abstract describes "more than six hundred" papers "over the past decade". v2 has 932 papers covering 2013–2024 (p. 2).
- Venue: none found. v2 contains anonymisation placeholders ("[Citation removed to avoid de-anonymization]", p. 2), which suggests it is under review somewhere.

---

## 62. LegalBench: A Collaboratively Built Benchmark for Measuring Legal Reasoning in Large Language Models

| Field | Value |
|---|---|
| Authors | Neel Guha, Julian Nyarko, Daniel E. Ho, Christopher Ré, Adam Chilton, Aditya Narayana, Alex Chohlas-Wood, Austin Peters, Brandon Waldon, Daniel N. Rockmore, Diego Zambrano, Dmitry Talisman, Enam Hoque, Faiz Surani, Frank Fagan, Galit Sarfaty, Gregory M. Dickinson, Haggai Porat, Jason Hegland, Jessica Wu, Joe Nudell, Joel Niklaus, John Nay, Jonathan H. Choi, Kevin Tobia, Margaret Hagan, Megan Ma, Michael Livermore, Nikon Rasumov-Rahe, Nils Holzenberger, Noam Kolt, Peter Henderson, Sean Rehaag, Sharad Goel, Shang Gao, Spencer Williams, Sunny Gandhi, Tom Zur, Varun Iyer, Zehua Li (40 authors) |
| Year | 2023 |
| Venue | Advances in Neural Information Processing Systems 36 (NeurIPS 2023), Datasets and Benchmarks Track; also arXiv:2308.11462v1 |
| Theme | Legal NLP and legal QA |
| Type | benchmark (peer-reviewed) |
| Landing page | <https://arxiv.org/abs/2308.11462>: checked 2026-12-13 with Playwright: HTTP 200, title and 40 authors match. Proceedings page <https://proceedings.neurips.cc/paper_files/paper/2023/hash/89e44582fd28ddfea1ea4dcb0ebbf4b0-Abstract-Datasets_and_Benchmarks.html> (HTTP 200, checked 2026-12-14): same title, track "Datasets_and_Benchmarks", publication date 2023-12-15. It lists the 6th author as "Aditya K", not "Aditya Narayana". OpenReview showed a browser check and was not needed. |
| Downloaded from | <https://arxiv.org/pdf/2308.11462v1> (only version). The NeurIPS proceedings PDF is at <https://proceedings.neurips.cc/paper_files/paper/2023/file/89e44582fd28ddfea1ea4dcb0ebbf4b0-Paper-Datasets_and_Benchmarks.pdf> (not downloaded). |
| File | `62-guha-2023-legalbench/legalbench.pdf` (143 pages) |
| Code / data | <https://github.com/HazyResearch/legalbench> (opened 2026-12-13; 665 stars; tasks, evaluation code, CHANGELOG). <https://huggingface.co/datasets/nguha/legalbench> (opened 2026-12-13): 162 subsets, licence tag cc-by-4.0. Per-task licences vary: CC BY 4.0, CC BY-NC 4.0, CC BY-SA 4.0, CC BY-NC-SA 4.0, MIT and CC BY-NC 3.0 (Table 8, p. 34). |
| Cite as | Guha, N., Nyarko, J., Ho, D. E., Ré, C., Chilton, A., Narayana, A., Chohlas-Wood, A., Peters, A., Waldon, B., Rockmore, D. N., Zambrano, D., Talisman, D., Hoque, E., Surani, F., Fagan, F., Sarfaty, G., Dickinson, G. M., Porat, H., Hegland, J., … Li, Z. (2023). LegalBench: A collaboratively built benchmark for measuring legal reasoning in large language models. In *Advances in Neural Information Processing Systems 36 (NeurIPS 2023), Datasets and Benchmarks Track*. https://proceedings.neurips.cc/paper_files/paper/2023/hash/89e44582fd28ddfea1ea4dcb0ebbf4b0-Abstract-Datasets_and_Benchmarks.html |

### Summary

LegalBench is a legal reasoning benchmark of 162 tasks, built mostly by legal professionals who designed or contributed the tasks, plus restructured existing legal datasets (abstract, p. 1; p. 4). The tasks follow the IRAC framework lawyers use: issue-spotting, rule-recall, rule-application, rule-conclusion, plus interpretation and rhetorical understanding (Sec. 3, pp. 6–8). The authors evaluate 20 LLMs with few-shot prompts. GPT-4 leads in most categories (issue 82.9, rule-recall 59.2, conclusion 89.9, interpretation 75.2, rhetorical 79.4). Rule-recall is the weakest category for every model, e.g. GPT-3.5 at 46.3 and LLaMA-2-13B at 37.7 (Table 2, p. 14). Rule-application was graded by hand for the three largest models only: GPT-4 scores 82.2 correctness and 79.7 analysis, GPT-3.5 scores 58.5 and 44.2 (Table 3, p. 14). The authors list these limitations: no long-document tasks (statutory codes are named as an example), a skew towards US federal law, and no non-English tasks (App. B, p. 28).

### Relevance to AmendRAG

- Positioning and evaluation design: it is the reference benchmark for LLM legal reasoning. It shows that rule-recall (stating the right rule) is the weakest skill of LLMs, which motivates retrieving and reconstructing the applicable rule instead of relying on model memory. Its per-task licence table and datasheet (App. C–D) are a model for documenting the thesis benchmark.
- What it leaves open: tasks are short, English-language and mostly US law. None involves rule versions, amendment histories or an applicability date. Rule-recall treats the rule as fixed. The thesis targets exactly that missing temporal dimension, in German.

### Checks

- "NeurIPS 2023 Datasets and Benchmarks (verify)": confirmed on proceedings.neurips.cc (Datasets and Benchmarks track, NeurIPS 2023 = Advances in NeurIPS 36).
- Author list and year: confirmed (40 authors, 2023). The NeurIPS proceedings metadata gives "Aditya K" where arXiv and the PDF have "Aditya Narayana". The arXiv version is v1 only (143 pages, dated August 23, 2023 on p. 1). The proceedings version may differ in length.

---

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

---

## 64. GerLayQA: Answering legal questions from laymen in German civil law system

| Field | Value |
|---|---|
| Authors | Marius Büttner, Ivan Habernal |
| Year | 2024 |
| Venue | Proceedings of the 18th Conference of the European Chapter of the Association for Computational Linguistics (EACL 2024), Volume 1: Long Papers, pp. 2015–2027, St. Julian's, Malta. ACL Anthology 2024.eacl-long.122 |
| Theme | Legal NLP and legal QA |
| Type | peer-reviewed paper (with dataset) |
| Landing page | <https://aclanthology.org/2024.eacl-long.122/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; DOI 10.18653/v1/2024.eacl-long.122, pp. 2015–2027 |
| Downloaded from | <https://aclanthology.org/2024.eacl-long.122.pdf> |
| File | `64-buttner-2024-gerlayqa/gerlayqa.pdf` (13 pages) |
| Code / data | <https://github.com/trusthlt/eacl24-german-legal-questions> (opened 2026-12-13): `data/` holds GerLayQA.json, BGB train/dev/eval splits, `bgb.json` (BGB paragraphs as the retrieval collection), StGB and ZPO QA files, and an extended `bgb_eval_qa.json`. The repository's LICENSE file is Apache-2.0. The README states no separate data licence. It says the authors "do not claim ownership or hold any copyrights over the data", that the data is "strictly for non-commercial, scientific research purposes", and that commercial use "is expressly prohibited". |
| Cite as | Büttner, M., & Habernal, I. (2024). Answering legal questions from laymen in German civil law system. In *Proceedings of the 18th Conference of the European Chapter of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 2015–2027). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.eacl-long.122 |

### Summary

The paper builds GerLayQA from the paid Q&A forum frage-einen-anwalt.de, where laypeople ask questions and lawyers answer (p. 2). More than 180,000 scraped items were filtered to answers that cite legal paragraphs and are rated at least 3/5, with questions up to 500 tokens. Because the data spans 2004–2023, the authors also "excluded answers that referred to outdated or modified laws", leaving 43,612 samples (p. 2). The released corpus is the BGB (Civil Code) subset, split 17,230 / 2,154 / 2,154 into train, validation and test; StGB and ZPO subsets are left for future work (p. 3, Table 1 p. 4). Paragraph retrieval is hard: at top-10, the best model, OpenAI text-embedding-ada-002, reaches recall 0.226 and MRR 0.146, against an oracle recall of 0.831 (Table 2, p. 5). For answer generation, GPT-3.5-turbo with the gold paragraphs scores ROUGE-L 0.1244 and BERTScore 0.6550, against 0.1078 and 0.6364 without them and an upper bound of 0.3747 and 0.7478 (Table 3, p. 7). The authors note that the gold answers come from one lawyer each and were not checked by a second lawyer. The team had no legal experts for the evaluation, and the results only cover the BGB (Limitations, pp. 9–10).

### Relevance to AmendRAG

- Dataset and positioning: one of the few German legal QA datasets, grounded in BGB paragraph citations. It could provide realistic German question phrasing or a retrieval sanity check. Its weak paragraph-retrieval scores support a structured, citation-based approach over plain dense retrieval.
- What it leaves open: it treats time as noise. Answers citing outdated or modified law were *removed* (p. 2) rather than modelled, and the BGB collection is a single unversioned snapshot. It has no notion of the law in force at a reference date, which is exactly what the thesis adds. Its removed "outdated law" items could even be a source of naturally time-dependent questions, if the raw data could be obtained, but its licence status would need checking.

### Checks

- "EACL 2024 (verify; find the ACL Anthology page)": confirmed (ACL Anthology 2024.eacl-long.122, Long Papers, pp. 2015–2027).
- "The dataset is called GerLayQA": confirmed. Note that the abstract says "21k", the introduction says 21,538 examples (p. 1), and Sec. 3 says the BGB subset has 21,540 samples (p. 3). The splits in Table 1 sum to 21,538.
- "Note its licence": the code repository is Apache-2.0. The data has no explicit licence: the README disclaims ownership of the scraped forum content and restricts use to non-commercial scientific research. Treat it as research-only, with unclear redistribution rights. Do not redistribute it as part of a thesis benchmark without checking the forum's terms.

---

## 65. Open Legal Data: Towards an Open Platform for Legal Information

| Field | Value |
|---|---|
| Authors | Malte Ostendorff, Till Blume, Saskia Ostendorff (all Open Justice e.V., per the PDF) |
| Year | 2020 |
| Venue | Proceedings of the ACM/IEEE Joint Conference on Digital Libraries in 2020 (JCDL '20), Virtual Event, pp. 385–388, ACM, DOI 10.1145/3383583.3398616 (per Crossref); also arXiv:2005.13342v1 (comment: "Accepted at ACM/IEEE Joint Conference on Digital Libraries (JCDL) 2020") |
| Theme | Legal NLP and legal QA |
| Type | peer-reviewed paper (short paper, 4 pages) |
| Landing page | <https://arxiv.org/abs/2005.13342>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match; arXiv metadata carries DOI 10.1145/3383583.3398616. ACM page <https://doi.org/10.1145/3383583.3398616> → dl.acm.org: BLOCKED (Cloudflare "Just a moment…", HTTP 403, checked 2026-12-14). JCDL pages and venue were verified through Crossref. |
| Downloaded from | <https://arxiv.org/pdf/2005.13342v1> (only version; the PDF footer calls it a "Preprint from https://ostendorff.org/pub/") |
| File | `65-ostendorff-2020-open-legal-data/open-legal-data.pdf` (4 pages) |
| Code / data | Opened 2026-12-13/14: <https://github.com/openlegaldata> (organisation; `oldp` platform code under the MIT License per its README; `legal-reference-extraction`; `oldp-toolkit`). <https://de.openlegaldata.io/> serves German laws and court decisions through a REST API and an MCP server. The site says its datasets are under the Open Database License (ODbL 1.0) and its code under MIT. Dumps are on Hugging Face, e.g. <https://huggingface.co/datasets/openlegaldata/court-decisions-germany> (German, 100K–1M rows, gated: you must accept conditions to access the files). The 2019 release (<https://openlegaldata.io/research/2019/02/19/court-decision-dataset.html>) has 100,000 decisions and 444,000 citations; its page states no licence. |
| Cite as | Ostendorff, M., Blume, T., & Ostendorff, S. (2020). Towards an open platform for legal information. In *Proceedings of the ACM/IEEE Joint Conference on Digital Libraries in 2020 (JCDL '20)* (pp. 385–388). ACM. https://doi.org/10.1145/3383583.3398616 |

### Summary

The short paper argues that legal information systems are mostly commercial, country-specific, closed-source, or do not provide the raw data. It presents Open Legal Data, an open-source platform (Django-based) that harvests, processes and serves German legal open data (p. 1; Fig. 1, p. 2). The sources are court collaborations, crawling of official federal sites (gesetze-im-internet.de for "the latest version of federal legislation", rechtsprechung-im-internet.de for federal decisions), EUR-Lex, legal blogs and Linked Open Data. Court decisions are de-duplicated via ECLI (p. 2). The processing pipeline does reference extraction (hybrid rule-based plus learned), German NER with spaCy and entity linking, and keyword and title generation (CF-IDF). Services include Elasticsearch full-text search, a recommender, an annotation environment and citation-network visualisation (pp. 3–4). As proof of concept, the authors implemented six technologies and generated metadata for "more than 250,000 German laws and court decisions" (abstract, p. 1). The paper has no quantitative evaluation.

### Relevance to AmendRAG

- Candidate data source: it offers free, machine-readable German federal laws and court decisions through an API, MCP server and Hugging Face dumps, licensed under ODbL. Its reference-extraction tool could help link amendment acts to the provisions they change.
- What it leaves open: the platform harvests "the latest version" of federal legislation (p. 2) and says nothing about historical versions, amendment acts or change histories. On its own it cannot supply amendment histories. The thesis would still need versioned sources, e.g. Bundesgesetzblatt amendment acts or dated consolidated versions, and would need to check whether Open Legal Data keeps old versions.

### Checks

- "JCDL 2020 (verify)": confirmed. JCDL '20, pp. 385–388, DOI 10.1145/3383583.3398616 (Crossref and the arXiv comment). The ACM page itself was blocked.
- "Note what data it offers and under what licence": in 2020 the paper offered laws and court decisions with extracted metadata (more than 250,000 documents), citations and NER, plus source code. The paper states no licence. Today the platform says its datasets are ODbL 1.0 and its code is MIT; the Hugging Face dumps are gated behind accepting conditions. ODbL is share-alike for databases, which matters if the thesis benchmark redistributes derived data. Historical law versions are not mentioned in the paper or on the home page; this is unverified.

---

# Building-code and regulatory compliance checking

## 66. Building code review: Automatic Building Code Review: A Case Study

| Field | Value |
|---|---|
| Authors | Hanlong Wan, Weili Xu, Michael Rosenberg, Jian Zhang, Aysha Siddika (Pacific Northwest National Laboratory, per the PDF) |
| Year | 2025 |
| Venue | preprint (arXiv), cs.SE; no venue comment or journal reference. The PDF's DOE notice mentions "the publisher, by accepting the article for publication", but names no venue. |
| Theme | Building-code and regulatory compliance checking |
| Type | preprint (case study) |
| Landing page | <https://arxiv.org/abs/2510.02634>: checked 2026-12-13 with Playwright: HTTP 200, title and five authors match |
| Downloaded from | <https://arxiv.org/pdf/2510.02634v1> (only version) |
| File | `66-wan-2025-building-code-review/building-code-review.pdf` (19 pages) |
| Code / data | none found (no repository or data link in the paper) |
| Cite as | Wan, H., Xu, W., Rosenberg, M., Zhang, J., & Siddika, A. (2025). *Automatic building code review: A case study* (arXiv:2510.02634). arXiv. https://doi.org/10.48550/arXiv.2510.02634 |

### Summary

The paper proposes an agent framework for automated code review in which LLM agents extract building attributes from BIM and other files (geometry, schedules, system attributes) (abstract, p. 2). Compliance is then checked in two ways: (i) an MCP agent that calls the US DOE COMcheck API, a deterministic rule engine for ASHRAE 90.1 and IECC, and (ii) a RAG pipeline that retrieves and reasons over code text (pp. 2, 10). The evaluation is a set of case demonstrations, not a benchmark. The central example is one query: "What is the lighting power allowance for a 500-square-meter bank according to ASHRAE Standard 90.1-2022?" (pp. 10, 14). Through the COMcheck MCP agent, the answer is consistently the correct 3,019 W. Under RAG or direct LLM queries, different LLMs return 5,500, 7,585, 5,400 or 3,019 W, depending on whether they pick Table 9.5.1 or Appendix G3.8 (pp. 12–13, Fig. 7). A model comparison on two RAG prompts reports only response time and token use, with no accuracy: GPT-4o is fastest and most stable, o4-mini the most variable, and o3-mini failed to produce valid output (Sec. 4.1, pp. 11–12, Fig. 6). The authors conclude that the agent pipeline gives rigour and reproducibility but only covers what COMcheck encodes; they suggest a hybrid (pp. 13–14). Future work names tracking "jurisdiction- or state-specific amendments, and new editions of regulatory codes" with version-tracking "similar to those used in software repositories" (p. 15).

### Relevance to AmendRAG

- Positioning for the agentic variant and the RAG baselines: it is a recent, concrete example of plain RAG over a building code giving unstable answers because the model picks the wrong table or provision, while a deterministic engine reached through tool calls answers consistently. That supports the thesis's design: deterministic reconstruction behind an LLM interface, with an agentic variant calling tools. It also names local amendments and code editions as unsolved (pp. 5, 15).
- What it leaves open: the "evaluation" is one query on one code edition, with no accuracy metric, no statistics, and no amendment or version handling. The determinism comes from a hand-built external rule engine (COMcheck), which the thesis wants to avoid needing. The thesis supplies the systematic benchmark and the version-aware reconstruction this paper lists as future work.

### Checks

- Search-summary claim "Compares tool-calling agents over MCP with RAG for ASHRAE 90.1-2022 compliance": broadly confirmed, but it overstates the evidence. The MCP-vs-RAG comparison is a qualitative demonstration on a single lighting-power query (Fig. 7, pp. 12–14), not a systematic comparison. The cross-model test measures latency and tokens only (Fig. 6). The abstract's claim that "MCP agent pipelines perform better than RAG reasoning pipelines" rests on that one example.
- Citation: authors, title and arXiv ID are correct; it is a 2025 preprint (v1, 3 Oct 2025) with no venue found. The PDF has a broken cross-reference ("Error! Reference source not found.", p. 12).

---

# Attribution evaluation and LLM-as-judge

## 67. AIS: Measuring Attribution in Natural Language Generation Models

| Field | Value |
|---|---|
| Authors | Hannah Rashkin, Vitaly Nikolaev, Matthew Lamm, Lora Aroyo, Michael Collins, Dipanjan Das, Slav Petrov, Gaurav Singh Tomar, Iulia Turc, David Reitter |
| Year | 2023 |
| Venue | Computational Linguistics 49(4), pp. 777–840 (MIT Press); earlier preprint arXiv:2112.12870 (v2, Aug 2022) |
| Theme | Attribution evaluation and LLM-as-judge |
| Type | peer-reviewed paper (journal article) |
| Landing page | <https://aclanthology.org/2023.cl-4.2/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. DOI 10.1162/coli_a_00486. arXiv page <https://arxiv.org/abs/2112.12870> also HTTP 200, same 10 authors. |
| Downloaded from | <https://aclanthology.org/2023.cl-4.2.pdf> |
| File | `67-rashkin-2023-ais/ais.pdf` (64 pages) |
| Code / data | <https://github.com/google-research-datasets/AIS> (annotation guidelines and annotated data; opened, HTTP 200) |
| Cite as | Rashkin, H., Nikolaev, V., Lamm, M., Aroyo, L., Collins, M., Das, D., Petrov, S., Tomar, G. S., Turc, I., & Reitter, D. (2023). Measuring attribution in natural language generation models. *Computational Linguistics, 49*(4), 777–840. https://doi.org/10.1162/coli_a_00486 |

### Summary

The article defines Attributable to Identified Sources (AIS): a generated sentence is AIS if its explicature (its meaning made explicit in context) is a standalone proposition and a generic hearer would affirm "According to P, s", with s read relative to a time t (Definition 8, PDF p. 10–11 / journal p. 786–787). It turns the definition into a two-stage human annotation: annotators first judge whether the output is interpretable without the source, then whether it is fully supported by the identified source; five annotators judge each example (PDF p. 13). The authors apply it to conversational QA (QReCC, WoW), summarisation (CNN/DM) and table-to-text (ToTTo), with 200 examples per model. A sanity check works as expected: on QReCC a fine-tuned T5 with evidence reaches 87–88% AIS on interpretable outputs, while the same model without the document reaches about 22–25% (Table 3, PDF p. 18). Inter-annotator Krippendorff's alpha on the AIS question ranges from 0.69 (CNN/DM) to 0.79 (WoW), while alpha on interpretability is as low as 0.46 for summarisation (Table 7, PDF p. 21). The authors note that n-gram or NLI models could serve as automatic AIS judges for extractive output, but leave this to future work (PDF p. 33).

### Relevance to AmendRAG

- Gives the formal yardstick for the thesis's provenance measure: a cited passage counts only if, "according to" it, the claim holds. The definition already ties interpretation to a time t, which fits claims that hold only on a reference date.
- AIS asks only whether the cited source supports the claim. It does not ask whether that source is still in force or applies to the case's anchor date. The thesis must add a validity and scope check on top of AIS; a superseded passage can be perfectly "attributable".
- The agreement methods and numbers (Krippendorff's alpha per question type, Table 7) are a reference point for the thesis's second-review agreement.

### Checks

- Venue Computational Linguistics 49(4): confirmed (pp. 777–840, published December 2023, DOI 10.1162/coli_a_00486). The peer-reviewed version is open access (CC BY-NC-ND 4.0) on the ACL Anthology and was downloaded instead of arXiv.
- Author list: confirmed, 10 authors.
- "Evaluating whether cited passages support claims (provenance correctness)": confirmed. Note that AIS is a human-annotation framework; it does not provide an automatic metric (discussed only as future work, PDF p. 33).
- Version note: the arXiv preprint (v2, 2 Aug 2022) predates the journal revision (received 17 Mar 2023, accepted 10 May 2023, PDF p. 1); cite the journal version.

---

## 68. ALCE: Enabling Large Language Models to Generate Text with Citations

| Field | Value |
|---|---|
| Authors | Tianyu Gao, Howard Yen, Jiatong Yu, Danqi Chen |
| Year | 2023 |
| Venue | Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing (EMNLP 2023), pp. 6465–6488; preprint arXiv:2305.14627 (v2, 31 Oct 2023) |
| Theme | Attribution evaluation and LLM-as-judge |
| Type | peer-reviewed paper / benchmark |
| Landing page | <https://aclanthology.org/2023.emnlp-main.398/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. DOI 10.18653/v1/2023.emnlp-main.398. arXiv page <https://arxiv.org/abs/2305.14627> also HTTP 200. |
| Downloaded from | <https://aclanthology.org/2023.emnlp-main.398.pdf> |
| File | `68-gao-2023-alce/alce.pdf` (24 pages) |
| Code / data | <https://github.com/princeton-nlp/ALCE> (opened, HTTP 200) |
| Cite as | Gao, T., Yen, H., Yu, J., & Chen, D. (2023). Enabling large language models to generate text with citations. In *Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing* (pp. 6465–6488). Association for Computational Linguistics. https://doi.org/10.18653/v1/2023.emnlp-main.398 |

### Summary

ALCE is a benchmark in which a system must retrieve passages from a large corpus, answer a question, and cite passages for each statement. It uses 1,000 development examples each from ASQA, QAMPARI and ELI5 (p. 3). It scores fluency (MAUVE), correctness (exact-match recall of short answers, or NLI-based claim recall for ELI5) and citation quality (p. 3–5). Citation recall is 1 for a statement if the concatenation of its cited passages entails it, judged by the TRUE NLI model (T5-11B), "in accordance with" AIS. A citation counts against precision if it does not support the statement alone and the others still do without it (p. 4–5, Figure 3). Even strong models fall short: on ELI5, ChatGPT VANILLA reaches 51.1 citation recall and 50.0 precision (Table 6, p. 7); on ASQA, closed-book answers with post-hoc citations get only 26.7 citation recall against 73.6 for VANILLA (Table 4, p. 6). The automatic citation scores agree with human judgments with Cohen's kappa 0.698 for recall and 0.525 for precision (p. 9, Tables 8–9).

### Relevance to AmendRAG

- Gives operational definitions of citation recall and precision that the thesis can adapt for its provenance measure, and an NLI-based automatic judge as a cheaper alternative to full human review.
- Shows that post-hoc citing gives poor citation quality (Table 4), which supports the thesis design of carrying source passages through change events into the answer.
- ALCE checks only entailment by the cited text. It does not check whether the cited passage is the version in force for the question's date or scope, which is the thesis's gap.

### Checks

- Venue EMNLP 2023: confirmed. ACL Anthology page: <https://aclanthology.org/2023.emnlp-main.398/> (main conference, pp. 6465–6488).
- Authors and year: confirmed.
- "ALCE: citation recall and precision": confirmed (Section 3.3, p. 4–5). Note that both are computed with an NLI model (TRUE), and the paper reports the NLI model cannot detect "partial support", which lowers precision relative to humans (Limitations, p. 10).
- No issues otherwise.

---

## 69. RAGAS: Automated Evaluation of Retrieval Augmented Generation

| Field | Value |
|---|---|
| Authors | Shahul Es, Jithin James, Luis Espinosa Anke, Steven Schockaert (arXiv spells "Espinosa-Anke") |
| Year | 2024 |
| Venue | Proceedings of the 18th Conference of the European Chapter of the Association for Computational Linguistics: System Demonstrations (EACL 2024 Demos), pp. 150–158; preprint arXiv:2309.15217 (v2, 28 Apr 2025) |
| Theme | Attribution evaluation and LLM-as-judge |
| Type | peer-reviewed paper (system demonstration) |
| Landing page | <https://aclanthology.org/2024.eacl-demo.16/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match (Anthology title casing "RAGAs"). DOI 10.18653/v1/2024.eacl-demo.16. arXiv page <https://arxiv.org/abs/2309.15217> also HTTP 200. |
| Downloaded from | <https://aclanthology.org/2024.eacl-demo.16.pdf> |
| File | `69-es-2024-ragas/ragas.pdf` (9 pages) |
| Code / data | <https://github.com/explodinggradients/ragas> (opened; now redirects to <https://github.com/vibrantlabsai/ragas>); WikiEval dataset <https://huggingface.co/datasets/explodinggradients/WikiEval> (opened; redirects to `vibrantlabsai/WikiEval`) |
| Cite as | Es, S., James, J., Espinosa Anke, L., & Schockaert, S. (2024). RAGAs: Automated evaluation of retrieval augmented generation. In *Proceedings of the 18th Conference of the European Chapter of the Association for Computational Linguistics: System Demonstrations* (pp. 150–158). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.eacl-demo.16 |

### Summary

RAGAS is a toolkit for reference-free evaluation of RAG pipelines, with three LLM-computed metrics (p. 3–4). Faithfulness: an LLM splits the answer into statements and checks each against the retrieved context; the score is supported statements over all statements. Answer relevance: an LLM generates questions from the answer, and the score is their mean embedding cosine to the original question. Context relevance: the share of context sentences an LLM extracts as needed. All prompts use gpt-3.5-turbo-16k (p. 3). The authors build WikiEval, 50 Wikipedia pages on events since 2022 with two human annotators, who agreed in about 95% of cases on faithfulness and context relevance and about 90% on answer relevance (p. 4). In pairwise comparisons, RAGAS matches the human choice with accuracy 0.95 (faithfulness), 0.78 (answer relevance) and 0.70 (context relevance), above direct GPT scoring (0.72/0.52/0.63) (Table 4, p. 6). The authors find context relevance the hardest dimension, and note the toolkit depends on the judging LLM (Limitations, p. 7).

### Relevance to AmendRAG

- A widely used off-the-shelf evaluator that the thesis can position against: its faithfulness metric checks grounding in retrieved context, not correctness against a gold state.
- Faithfulness to retrieved context is the wrong target when the retrieved context is outdated: an answer faithfully grounded in a superseded rule scores high. This motivates the thesis's deterministic key-field scoring against the reconstructed state.
- The paper itself names law as a domain "where information is constantly evolving" (p. 3), but does not address versioning.

### Checks

- Venue EACL 2024 System Demonstrations: confirmed (pp. 150–158, March 2024).
- Authors: confirmed; the Anthology spells "Luis Espinosa Anke" (no hyphen), arXiv uses "Espinosa-Anke".
- Title casing differs by source: "RAGAs" (Anthology metadata), "RAGAS" (PDF), "Ragas" (arXiv).
- The arXiv v2 (Apr 2025) postdates the conference paper; the peer-reviewed Anthology PDF was used.
- WikiEval is small (50 questions), and evaluation is pairwise accuracy, not correlation with graded human scores.

---

## 70. LLM-as-a-judge: Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena

| Field | Value |
|---|---|
| Authors | Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, Siyuan Zhuang, Zhanghao Wu, Yonghao Zhuang, Zi Lin, Zhuohan Li, Dacheng Li, Eric P. Xing, Hao Zhang, Joseph E. Gonzalez, Ion Stoica |
| Year | 2023 |
| Venue | Advances in Neural Information Processing Systems 36 (NeurIPS 2023), Datasets and Benchmarks Track, pp. 46595–46623; preprint arXiv:2306.05685 (v4, 24 Dec 2023) |
| Theme | Attribution evaluation and LLM-as-judge |
| Type | peer-reviewed paper / benchmark |
| Landing page | <https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract-Datasets_and_Benchmarks.html>: checked 2026-12-13 with Playwright: HTTP 200, title and 13 authors match; page states "Datasets and Benchmarks Track". DOI 10.52202/075280-2020. arXiv page <https://arxiv.org/abs/2306.05685> also HTTP 200. |
| Downloaded from | <https://proceedings.neurips.cc/paper_files/paper/2023/file/91f18a1287b398d378ef22505bf41832-Paper-Datasets_and_Benchmarks.pdf> |
| File | `70-zheng-2023-llm-as-judge/llm-as-judge.pdf` (29 pages) |
| Code / data | <https://github.com/lm-sys/FastChat/tree/main/fastchat/llm_judge> (MT-bench questions, 3K expert votes, 30K Arena conversations; opened, HTTP 200) |
| Cite as | Zheng, L., Chiang, W.-L., Sheng, Y., Zhuang, S., Wu, Z., Zhuang, Y., Lin, Z., Li, Z., Li, D., Xing, E. P., Zhang, H., Gonzalez, J. E., & Stoica, I. (2023). Judging LLM-as-a-judge with MT-Bench and Chatbot Arena. In *Advances in Neural Information Processing Systems 36 (NeurIPS 2023), Datasets and Benchmarks Track* (pp. 46595–46623). https://doi.org/10.52202/075280-2020 |

### Summary

The paper asks whether strong LLMs can replace humans in judging open-ended chat answers. It introduces MT-bench (80 two-turn questions in 8 categories, p. 3–4) and Chatbot Arena (about 30K crowd votes from anonymous pairwise battles, p. 4). It documents judge biases (p. 5, Tables 2–4). Position bias: with the default prompt, GPT-4 gives the same verdict after the two answers are swapped in only 65.0% of cases, Claude-v1 in 23.8%. Verbosity bias: a padded "repetitive list" answer fools Claude-v1 and GPT-3.5 in 91.3% of 23 cases and GPT-4 in 8.7%. On math questions, the default GPT-4 judge fails on 14 of 20 cases; this drops to 3 of 20 when its own reference answer is given (Table 4). Self-enhancement bias is suggested (GPT-4 about 10% and Claude-v1 about 25% higher self win rate) but the authors say their data cannot confirm it (p. 5). Mitigations are swapping positions and counting inconsistent verdicts as ties, few-shot prompts and reference-guided grading (p. 6). With these, GPT-4 agrees with experts on 85% of non-tie MT-bench votes, versus 81% human–human agreement (Table 5, p. 8).

### Relevance to AmendRAG

- The main source for the known biases of LLM judges (position, verbosity, self-enhancement, weak grading of reasoning). It supports the thesis choice to score answers deterministically on key fields, using an LLM judge at most as a secondary signal.
- The reference-guided result (14/20 → 3/20 failures) supports giving any LLM judge the gold state as a reference rather than asking it to judge freely.
- The paper targets open-ended helpfulness without reference answers and notes that rule-based scoring is hard there (p. 4). The thesis questions do have gold states, which is why deterministic scoring is feasible.

### Checks

- Venue NeurIPS 2023 Datasets and Benchmarks: confirmed by the proceedings page ("Datasets and Benchmarks Track"). The peer-reviewed proceedings PDF was downloaded.
- "Covers the biases of LLM judges": confirmed (position, verbosity, self-enhancement, limited math/reasoning grading; Section 3.3).
- Over 80% agreement claim: confirmed (85% GPT-4 vs. humans, 81% human vs. human, setup S2 without ties, Table 5). With ties included (setup S1) agreement is 66% (GPT-4 vs. human) and 63% (human vs. human), which is worth citing alongside.
- Self-enhancement bias is not established by the paper; it states its data cannot determine it (p. 5).

---

## 71. Judge-Bench: LLMs instead of Human Judges? A Large Scale Empirical Study across 20 NLP Evaluation Tasks

| Field | Value |
|---|---|
| Authors | Anna Bavaresco, Raffaella Bernardi, Leonardo Bertolazzi, Desmond Elliott, Raquel Fernández, Albert Gatt, Esam Ghaleb, Mario Giulianelli, Michael Hanna, Alexander Koller, André F. T. Martins, Philipp Mondorf, Vera Neplenbroek, Sandro Pezzelle, Barbara Plank, David Schlangen, Alessandro Suglia, Aditya K Surikuchi, Ece Takmaz, Alberto Testoni (alphabetical order, per the paper) |
| Year | 2025 |
| Venue | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (ACL 2025), Volume 2: Short Papers, pp. 238–255; preprint arXiv:2406.18403 (v3, 2 Jun 2025) |
| Theme | Attribution evaluation and LLM-as-judge |
| Type | peer-reviewed paper / benchmark |
| Landing page | <https://aclanthology.org/2025.acl-short.20/>: checked 2026-12-13 with Playwright: HTTP 200, title and 20 authors match. DOI 10.18653/v1/2025.acl-short.20. arXiv page <https://arxiv.org/abs/2406.18403> also HTTP 200. |
| Downloaded from | <https://aclanthology.org/2025.acl-short.20.pdf> |
| File | `71-bavaresco-2025-llm-judges/llm-judges.pdf` (18 pages) |
| Code / data | <https://github.com/dmg-illc/JUDGE-BENCH> (opened, HTTP 200) |
| Cite as | Bavaresco, A., Bernardi, R., Bertolazzi, L., Elliott, D., Fernández, R., Gatt, A., Ghaleb, E., Giulianelli, M., Hanna, M., Koller, A., Martins, A. F. T., Mondorf, P., Neplenbroek, V., Pezzelle, S., Plank, B., Schlangen, D., Suglia, A., Surikuchi, A. K., Takmaz, E., & Testoni, A. (2025). LLMs instead of human judges? A large scale empirical study across 20 NLP evaluation tasks. In *Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 2: Short Papers)* (pp. 238–255). Association for Computational Linguistics. https://doi.org/10.18653/v1/2025.acl-short.20 |

### Summary

The paper builds JUDGE-BENCH, 20 English (or English-paired) datasets with human annotations and over 70,000 test instances, and asks 11 open and proprietary LLMs to reproduce the human judgments using the original annotation instructions (p. 2–3). Agreement is Cohen's kappa for categorical and Spearman's rho for graded judgments. Averaged over datasets, the best models reach only kappa 0.28 (GPT-4o and Llama-3.1-70B) and rho 0.50 (GPT-4o), with large spread across datasets, from about 0.84 kappa on LLMBar-natural to negative values on DICES safety data (Table 1, p. 3). Models agree more with non-expert than expert annotators, and more on human-written than on model-generated text (Figures 2 and 4, p. 4–5). Chain-of-thought and few-shot prompting do not reliably help (p. 3, 5). The authors conclude that LLM judges must be validated against task-specific human judgments before use (p. 5).

### Relevance to AmendRAG

- Supports the thesis's choice of deterministic key-field scoring plus human review over an unvalidated LLM judge: agreement varies too much across tasks to assume it transfers to legal state questions.
- If the thesis uses an LLM judge at all (e.g. for free-text conditional answers), this paper is the argument for calibrating it against the human-reviewed subset and reporting kappa.
- Lower agreement with experts than with lay annotators is a warning for an expert domain such as amended statutes.

### Checks

- Venue ACL 2025: confirmed, and more precisely the Short Papers volume (Volume 2), pp. 238–255. The citation should say "short paper".
- Authors: confirmed, 20 authors, listed alphabetically.
- Version note: arXiv v1 (June 2024) had a stronger conclusion than the published one; the published abstract says LLMs "should be carefully validated against human judgments before being used as evaluators" (p. 1). Cite the ACL version.

---

# Significance, power and annotator agreement

## 72. Hitchhiker's guide: The Hitchhiker's Guide to Testing Statistical Significance in Natural Language Processing

| Field | Value |
|---|---|
| Authors | Rotem Dror, Gili Baumer, Segev Shlomov, Roi Reichart |
| Year | 2018 |
| Venue | Proceedings of the 56th Annual Meeting of the Association for Computational Linguistics (ACL 2018), Volume 1: Long Papers, pp. 1383–1392 |
| Theme | Significance, power and annotator agreement |
| Type | peer-reviewed paper (position/survey paper) |
| Landing page | <https://aclanthology.org/P18-1128/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. DOI 10.18653/v1/P18-1128. |
| Downloaded from | <https://aclanthology.org/P18-1128.pdf> |
| File | `72-dror-2018-significance/significance.pdf` (10 pages) |
| Code / data | <https://github.com/rtmdrr/testSignificanceNLP> (implementations of the tests; opened, HTTP 200) |
| Cite as | Dror, R., Baumer, G., Shlomov, S., & Reichart, R. (2018). The hitchhiker's guide to testing statistical significance in natural language processing. In *Proceedings of the 56th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 1383–1392). Association for Computational Linguistics. https://doi.org/10.18653/v1/P18-1128 |

### Summary

The paper explains how to choose a significance test when comparing two NLP systems on the same test set. It surveys parametric tests (paired t-test), sampling-free non-parametric tests (sign test, McNemar, Wilcoxon signed-rank) and sampling-based tests (permutation/approximate randomisation, paired bootstrap) (p. 4–6). Its decision tree says: use a parametric test if the test statistic's distribution is known; otherwise use bootstrap or randomisation for small data and sampling-free tests for very large data (Figure 1, p. 6). It also warns that bootstrap "is less effective for small test sets" (p. 6), and footnote 3 counts a bootstrap on a small test set as an inappropriate choice (p. 7). A survey of 2017 papers finds that only 63 of 180 experimental ACL long papers reported significance, 21 of those did not name the test, and 6 of the 42 that did used a wrong test; in TACL 15 of 33 reported none (Table 2, p. 7). Open issues are dependent (non-i.i.d.) test examples, for example sentences from the same article, and cross-validation (p. 8).

### Relevance to AmendRAG

- Guides the thesis's choice of paired test. For binary per-question correctness, McNemar's test is the standard paired test; for small benchmarks (under 200 questions), approximate randomisation is preferred over a plain bootstrap.
- Explicitly names dependence between test items from the same document as an unsolved problem (p. 8). The thesis's questions are clustered by document family, so a family-level (cluster) resampling or clustered standard errors (see entry 75) is needed.
- The survey numbers give the motivation for reporting tests explicitly, including the test's name.

### Checks

- Venue ACL 2018 and URL: confirmed (Long Papers, pp. 1383–1392).
- Authors and year: confirmed.
- Caution for the thesis: Dror et al. treat bootstrap on small test sets as weak (p. 6) and as a misuse (footnote 3, p. 7). The proposal's "family-level bootstrap" with fewer than 200 questions should be justified or complemented by a permutation/randomisation test.

---

## 73. Paired bootstrap: Statistical Significance Tests for Machine Translation Evaluation

| Field | Value |
|---|---|
| Authors | Philipp Koehn |
| Year | 2004 |
| Venue | Proceedings of the 2004 Conference on Empirical Methods in Natural Language Processing (EMNLP 2004), pp. 388–395, Barcelona |
| Theme | Significance, power and annotator agreement |
| Type | peer-reviewed paper |
| Landing page | <https://aclanthology.org/W04-3250/>: checked 2026-12-13 with Playwright: HTTP 200, title and author match. No DOI listed. |
| Downloaded from | <https://aclanthology.org/W04-3250.pdf> |
| File | `73-koehn-2004-significance/significance.pdf` (8 pages) |
| Code / data | none found |
| Cite as | Koehn, P. (2004). Statistical significance tests for machine translation evaluation. In *Proceedings of the 2004 Conference on Empirical Methods in Natural Language Processing* (pp. 388–395). Association for Computational Linguistics. https://aclanthology.org/W04-3250/ |

### Summary

BLEU is a corpus-level score, not a mean of per-sentence scores, so the usual t-based confidence interval does not apply (p. 5). Koehn proposes bootstrap resampling: draw test sets of the same size with replacement from the one test set (e.g. 1,000 times) and take the 2.5th and 97.5th percentiles as a 95% interval (p. 5–6). For comparing two systems, paired bootstrap resampling scores both systems on each resampled set and declares one better at 95% if it wins in at least 95% of samples (p. 6). Experiments use Europarl systems and split a 30,000-sentence test set into many smaller test sets. With 300 sentences, the 95% interval misses the near-true score in 3 of 100 sets (Figure 6, p. 6), and the stated significance levels are slightly conservative: conclusions at 90–94.9% are correct 95% of the time (Table 4, p. 7). Power depends on the true difference: for a 2.0 BLEU gap, 300-sentence sets yield a significant result 65% of the time; for a 0.5 BLEU gap only 12% (Table 3, p. 8). Koehn also shows that sentences drawn in consecutive blocks vary much more than "broad samples" drawn across the corpus, because neighbouring sentences are correlated (p. 3–4).

### Relevance to AmendRAG

- The origin of paired bootstrap resampling in NLP, which the thesis plans to use (at the family level) to compare its method with the baselines on the same questions.
- The point about correlated neighbouring sentences supports resampling whole document families rather than single questions.
- Table 3 shows that small test sets detect only large differences. With under 200 questions, the thesis should expect to detect only large gaps and should say so.

### Checks

- Venue EMNLP 2004 and URL: confirmed (pp. 388–395, July 2004).
- "Paired bootstrap resampling": confirmed (Section 6, p. 6).
- Note: Koehn resamples individual sentences; he does not propose cluster (block) resampling. The family-level variant is the thesis's own adaptation and should cite a cluster-bootstrap or clustered-SE source as well (see entry 75).
- The PDF has no proceedings header or page numbers; page numbers 388–395 come from the Anthology.

---

## 74. Statistical power: With Little Power Comes Great Responsibility

| Field | Value |
|---|---|
| Authors | Dallas Card, Peter Henderson, Urvashi Khandelwal, Robin Jia, Kyle Mahowald, Dan Jurafsky |
| Year | 2020 |
| Venue | Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP 2020), pp. 9263–9274 (online) |
| Theme | Significance, power and annotator agreement |
| Type | peer-reviewed paper |
| Landing page | <https://aclanthology.org/2020.emnlp-main.745/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. DOI 10.18653/v1/2020.emnlp-main.745. |
| Downloaded from | <https://aclanthology.org/2020.emnlp-main.745.pdf> |
| File | `74-card-2020-statistical-power/statistical-power.pdf` (12 pages) |
| Code / data | <https://github.com/dallascard/NLP-power-analysis> (power-analysis notebooks; opened, HTTP 200) |
| Cite as | Card, D., Henderson, P., Khandelwal, U., Jia, R., Mahowald, K., & Jurafsky, D. (2020). With little power comes great responsibility. In *Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP)* (pp. 9263–9274). Association for Computational Linguistics. https://doi.org/10.18653/v1/2020.emnlp-main.745 |

### Summary

The paper argues that many NLP experiments are underpowered: they are unlikely to detect real but small improvements, and the significant results they do find tend to exaggerate or even reverse the true effect (Type-M and Type-S errors, p. 2). It gives a simulation-based recipe for power analysis (Figure 2, p. 3) and applies it to three settings. For paired accuracy comparisons with McNemar's test, power depends on test-set size, the expected accuracy difference and the models' agreement rate (Figure 3). On GLUE, the minimum detectable effect at 80% power is +5.26 points for WNLI (147 test items) against an average reported gain of +1.72 (Table 2, p. 5). For MT, a typical 2,000-sentence test set has about 75% power to detect a 1 BLEU difference (abstract, p. 1). For human Likert evaluations at EMNLP 2019, 69% of studies used 100 or fewer items and only 18% more than 200 (p. 7). The common design of 3 raters × 100 items is underpowered unless the effect is about 0.2 or more on a 0–1 scale (p. 9). The authors recommend power analysis before evaluation and mixed-effects models for human ratings (p. 9).

### Relevance to AmendRAG

- The thesis caps its benchmark at about 200 questions. This paper gives the method (simulate or compute the minimum detectable effect before running) to show which accuracy gaps between the method and each baseline such a benchmark can detect.
- The McNemar-based power analysis fits the thesis's binary per-question correctness; the paper's point that high model agreement raises power favours paired designs.
- Its human-evaluation results warn that the second review (human correctness review) on a small subset will have low power. Use it for validation and agreement, not for fine-grained system comparison.

### Checks

- Venue EMNLP 2020 and URL: confirmed (main conference, pp. 9263–9274).
- Authors: confirmed, 6 authors.
- "Statistical power with fewer than 200 test questions": partly confirmed. The paper has no analysis specific to under-200-question QA benchmarks. The closest evidence is WNLI (147 items, MDE +5.26 points, Table 2), the human-evaluation survey (69% of studies used ≤100 items), and the general simulation method, which the thesis can apply to its own n.

---

## 75. Error bars for evals: Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations

| Field | Value |
|---|---|
| Authors | Evan Miller (Anthropic) |
| Year | 2024 |
| Venue | preprint (arXiv), arXiv:2411.00640 [stat.AP], v1 (1 Nov 2024; PDF dated 4 Nov 2024); no peer-reviewed venue found |
| Theme | Significance, power and annotator agreement |
| Type | preprint |
| Landing page | <https://arxiv.org/abs/2411.00640>: checked 2026-12-13 with Playwright: HTTP 200, title and author match. Only v1 exists; arXiv comment "14 pages". |
| Downloaded from | <https://arxiv.org/pdf/2411.00640v1> |
| File | `75-miller-2024-error-bars/error-bars.pdf` (14 pages) |
| Code / data | none found in the paper |
| Cite as | Miller, E. (2024). *Adding error bars to evals: A statistical approach to language model evaluations* (arXiv:2411.00640). arXiv. https://doi.org/10.48550/arXiv.2411.00640 |

### Summary

The paper treats eval questions as a random sample from an unseen super-population and gives formulas for standard errors, model comparison and sample size (p. 2–3). It makes five recommendations: CLT-based standard errors, clustered standard errors when questions come in related groups, variance reduction by resampling answers or using next-token probabilities, paired analysis of per-question differences when comparing two models, and power analysis (p. 2). For clustered evals such as DROP, RACE or MGSM, it gives a cluster-adjusted standard error (Eq. 4, p. 4) and shows on real Anthropic-model data that it is 3.05× the naive SE on DROP, 1.88× on MGSM and 1.10× on RACE-H (Table 4, p. 4). Paired differences reduce variance whenever two models agree on which questions are hard; a paired-and-clustered SE is given in Eq. 8 (p. 8). The sample-size formula (Eq. 9, p. 9) implies about 969 independent questions to detect a 3-point difference with 80% power in a worked example. In another example with n = 198, resampling each answer 10 times lowers the minimum detectable effect from 13.2% to 7.5% (p. 10). The paper regards bootstrapping as unnecessary unless the sampling scheme or estimator is complicated (p. 3).

### Relevance to AmendRAG

- Directly matches the thesis design: questions are clustered by document family, so standard errors and paired differences should be clustered at the family level (Eqs. 4 and 8). This is an analytic alternative, or a cross-check, to a family-level bootstrap.
- The worked example at n = 198 is close to the thesis's ~200-question cap. It shows that only large differences (around 7–13 points under the example's assumptions) are detectable, which the thesis should state upfront.
- Recommends reporting n, the number of clusters, SEs in parentheses, paired differences and score correlations (Tables 2, 3 and 5), a template for the thesis's results tables.

### Checks

- Citation (Miller 2024, arXiv:2411.00640): confirmed. Only one version (v1). No journal or conference version was found (arXiv lists only "14 pages"; searches showed no proceedings entry), so cite as an arXiv preprint.
- "Clustered standard errors": confirmed (Section 2.2, Eq. 4; paired version Eq. 8; cluster-adjusted sample-size formulas in Appendix C).
- Note: Miller argues that the CLT makes bootstrapping unnecessary in most cases (p. 3), which is relevant to the proposal's bootstrap plan; clustered SEs need a reasonable number of clusters, which the paper does not quantify.

---

## 76. Inter-coder agreement: Survey Article: Inter-Coder Agreement for Computational Linguistics

| Field | Value |
|---|---|
| Authors | Ron Artstein, Massimo Poesio |
| Year | 2008 |
| Venue | Computational Linguistics 34(4), pp. 555–596 (MIT Press) |
| Theme | Significance, power and annotator agreement |
| Type | survey (peer-reviewed journal article) |
| Landing page | <https://aclanthology.org/J08-4004/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Anthology title carries the prefix "Survey Article:". DOI 10.1162/coli.07-034-R2. |
| Downloaded from | <https://aclanthology.org/J08-4004.pdf> |
| File | `76-artstein-2008-inter-coder-agreement/inter-coder-agreement.pdf` (42 pages) |
| Code / data | none found |
| Cite as | Artstein, R., & Poesio, M. (2008). Inter-coder agreement for computational linguistics. *Computational Linguistics, 34*(4), 555–596. https://doi.org/10.1162/coli.07-034-R2 |

### Summary

The article surveys chance-corrected agreement coefficients for corpus annotation: S, Scott's pi, Cohen's kappa, their multi-coder versions (including Siegel and Castellan's K, which is really Fleiss's multi-pi), and weighted coefficients, especially Krippendorff's alpha and weighted kappa (Section 2). A worked example on 100 items shows how the coefficients differ (Section 2.7: observed agreement 0.88, pi ≈ 0.80, kappa ≈ 0.80, alpha ≈ 0.82). It discusses annotator bias and prevalence (Section 3), and Krippendorff's conditions for usable reliability data: an exhaustive written scheme fixed in advance, clearly chosen coders, and independent coding by three or more coders (PDF p. 20–21 / journal p. 574–575). Testing agreement against chance is "not enough"; confidence intervals are the relevant measure, and for alpha they must be bootstrapped because its distribution is unknown (PDF p. 21–22 / journal p. 575–576). The authors recommend alpha when categories are not equally distinct, and suggest 0.8 as a threshold if one is needed, while warning against a single cutoff for all purposes (Section 5, PDF p. 36–37 / journal p. 590–591).

### Relevance to AmendRAG

- The standard CL reference for the thesis's inter-annotator agreement on the human review of answers and on the gold change-event annotations.
- Gives the reporting checklist the thesis should follow: number of coders, whether they coded independently with a fixed manual, the coefficient, its bootstrap confidence interval, and a confusion matrix.
- Its distinction between agreement and validity, and its call for an independent task evaluation, supports pairing agreement scores with the deterministic key-field checks.

### Checks

- Citation (Computational Linguistics 34(4), 555–596, URL J08-4004): confirmed.
- Authors and year: confirmed. Received 26 Aug 2005, accepted 28 Jan 2008 (PDF p. 1).
- The official title includes the prefix "Survey Article:"; most citations drop it, which is acceptable.
- The PDF text layer has missing spaces between words; the content is complete.

---

## 77. Krippendorff's alpha: Computing Krippendorff's Alpha-Reliability

| Field | Value |
|---|---|
| Authors | Klaus Krippendorff |
| Year | 2011 (version dated 2011.1.25 on the title page; repository "date issued" 2011-01-25) |
| Venue | University of Pennsylvania ScholarlyCommons, Departmental Papers (ASC), Annenberg School for Communication, item 42 (not peer reviewed) |
| Theme | Significance, power and annotator agreement |
| Type | technical note / departmental working paper |
| Landing page | <https://repository.upenn.edu/asc_papers/43> (redirects to <https://repository.upenn.edu/items/034a6030-c584-4d14-9d3d-7b7e8d16df20>; permalink <https://repository.upenn.edu/handle/20.500.14332/2089>): checked 2026-12-13 with Playwright: HTTP 200, title and author match. Full record: dc.date.issued 2011-01-25, dc.date.submitted 2008-01-22, collection "Departmental Papers (ASC)", file `mwebreliability4.pdf` (355.92 KB). |
| Downloaded from | <https://repository.upenn.edu/bitstreams/0421f871-f005-4322-b06a-a66bec328e3b/download> (served from `https://repository.upenn.edu/server/api/core/bitstreams/0421f871-f005-4322-b06a-a66bec328e3b/content`) |
| File | `77-krippendorff-2011-alpha/alpha.pdf` (10 pages) |
| Code / data | none in the note itself; it points to Andrew Hayes's KALPHA SPSS/SAS macros at http://www.afhayes.com (p. 10; link not opened) |
| Cite as | Krippendorff, K. (2011). *Computing Krippendorff's alpha-reliability* (Departmental Papers, ASC, No. 43). University of Pennsylvania, Annenberg School for Communication. https://repository.upenn.edu/handle/20.500.14332/2089 |

### Summary

This short note shows step by step how to compute Krippendorff's alpha, defined as alpha = 1 − D_o/D_e, observed over expected disagreement (p. 1). Alpha is 1 for perfect agreement and 0 for chance-level agreement. It handles any number of observers, any number of categories, nominal, ordinal, interval, ratio (and circular and bipolar) metrics, missing data, and small or large samples (p. 1). The computation has four steps: a reliability data matrix, a coincidence matrix of value pairs within units, a metric difference function, and alpha (p. 2). Worked examples give alpha = 0.095 for binary data with two observers (p. 3) and 0.692 for nominal data with two observers (p. 4). One 4-observer data set with missing values gives 0.743 as nominal, 0.815 as ordinal, 0.849 as interval and 0.797 as ratio data (p. 4–8). A general form that bypasses coincidence matrices follows (p. 9). The note does not discuss acceptance thresholds or confidence intervals; it refers to Krippendorff (2004) and Hayes and Krippendorff (2007) for these (p. 10).

### Relevance to AmendRAG

- The computational reference for the agreement statistic of the thesis's second (human) review. Alpha fits because it allows more than two reviewers, missing ratings and ordinal scales (e.g. correct / partly correct / wrong).
- It should be cited together with Artstein & Poesio (entry 76) for interpretation (0.8 threshold) and with Hayes & Krippendorff (2007) for bootstrapped confidence intervals, which this note does not cover.

### Checks

- Official repository page and PDF: found (UPenn ScholarlyCommons, asc_papers/43; PDF from the repository bitstream).
- Year: 2011 confirmed for this version (title page "2011.1.25", repository date issued 2011-01-25). The record was first submitted in 2008, so earlier versions existed. A later revision with a literature update dated 2013.9.13 is reported on the Annenberg School site (<https://www.asc.upenn.edu/sites/default/files/2021-03/Computing%20Krippendorff%27s%20Alpha-Reliability.pdf>). That page was BLOCKED by a Cloudflare bot check on 2026-12-13, so the 2013 version was not verified or downloaded.
- Type: a departmental note, not peer reviewed. The citation as "departmental paper" is correct.
- Version label: the repository file name is `mwebreliability4.pdf`; the PDF itself has no version number. A "postprint" label mentioned elsewhere online was not visible in the record fields read here.

---

# Synthetic benchmarks and data contamination

## 78. Synthetic data survey: On LLMs-Driven Synthetic Data Generation, Curation, and Evaluation: A Survey

| Field | Value |
|---|---|
| Authors | Lin Long, Rui Wang, Ruixuan Xiao, Junbo Zhao, Xiao Ding, Gang Chen, Haobo Wang |
| Year | 2024 |
| Venue | Findings of the Association for Computational Linguistics: ACL 2024 (Bangkok), pp. 11065–11082 |
| Theme | Synthetic benchmarks and data contamination |
| Type | survey (peer-reviewed, Findings) |
| Landing page | <https://aclanthology.org/2024.findings-acl.658/>: checked 2026-12-13 with Playwright: HTTP 200, title and all seven authors match, Findings of ACL 2024, pages 11065–11082, DOI 10.18653/v1/2024.findings-acl.658. arXiv page <https://arxiv.org/abs/2406.15126> also checked (HTTP 200, same title and authors, only v1, 14 Jun 2024). |
| Downloaded from | <https://aclanthology.org/2024.findings-acl.658.pdf> |
| File | `78-long-2024-synthetic-data-survey/synthetic-data-survey.pdf` (18 pages) |
| Code / data | none found (the paper links no repository) |
| Cite as | Long, L., Wang, R., Xiao, R., Zhao, J., Ding, X., Chen, G., & Wang, H. (2024). On LLMs-driven synthetic data generation, curation, and evaluation: A survey. In *Findings of the Association for Computational Linguistics: ACL 2024* (pp. 11065–11082). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.findings-acl.658 |

### Summary

The survey organises work on generating datasets with LLMs around one generic workflow, written as D_gen ← M_p(T, D_sup): a model M, prompted with p, produces data for a task T, optionally from seed data D_sup (Section 2.1, p. 2 / 11066). It names two core requirements for generated data: faithfulness (coherent, correct labels, no hallucinated facts) and diversity (variation in length, topic and style), and notes that faithfulness problems grow for long, complex or domain-specific data (Section 2.2, pp. 2–3). The workflow has three stages (taxonomy in Fig. 2, p. 3): generation, through prompt engineering (task specification, generation conditions, in-context demonstrations) and multi-step generation that decomposes a dataset or a sample into sub-tasks (Section 3.1, pp. 3–6); curation, through sample filtering and label enhancement (Section 3.2); and evaluation, either direct (faithfulness via human or model checks on samples, diversity via vocabulary statistics or sample similarity) or indirect (benchmark or open evaluation of models trained on the data) (Section 3.3, p. 8, Fig. 5). As a survey it reports no new experiments; future directions include complex task decomposition, knowledge enhancement, and human–model collaboration (Section 4, pp. 8–9). Its stated limitation is a focus on text data (p. 10).

### Relevance to AmendRAG

- Evaluation method: the thesis generates controlled amendment histories with an LLM. The survey's framing gives the vocabulary for describing that generator (task specification plus generation conditions, multi-step generation of base rule, then amendments, then questions) and for checking it (direct faithfulness checks on samples by humans or a model; diversity statistics).
- It does not address benchmarks whose ground truth must be exact and verifiable. In the thesis the generator's specification (the planned change events) is itself the answer key, so faithfulness can be checked deterministically. The survey offers no method for that, nor for temporal or legal data.

### Checks

Venue: the proposal's "Findings of ACL 2024 (verify)" is confirmed (ACL Anthology 2024.findings-acl.658, pp. 11065–11082). Authors: "Long, L., et al." expands to the seven authors above. The arXiv version (2406.15126) has only v1; the ACL Anthology version was downloaded as the version of record. No issues with the stated reason for inclusion.

---

## 79. Contamination position paper: NLP Evaluation in trouble: On the Need to Measure LLM Data Contamination for each Benchmark

| Field | Value |
|---|---|
| Authors | Oscar Sainz, Jon Ander Campos, Iker García-Ferrero, Julen Etxaniz, Oier Lopez de Lacalle, Eneko Agirre |
| Year | 2023 |
| Venue | Findings of the Association for Computational Linguistics: EMNLP 2023, pp. 10776–10787 |
| Theme | Synthetic benchmarks and data contamination |
| Type | peer-reviewed paper (position paper, Findings) |
| Landing page | <https://aclanthology.org/2023.findings-emnlp.722/>: checked 2026-12-13 with Playwright: HTTP 200, title and all six authors match (the Anthology lists the second author as "Jon Campos"; the PDF and arXiv give "Jon Ander Campos"), Findings of EMNLP 2023, pages 10776–10787, DOI 10.18653/v1/2023.findings-emnlp.722. arXiv page <https://arxiv.org/abs/2310.18018> also checked (HTTP 200, same title and authors, only v1, 27 Oct 2023). |
| Downloaded from | <https://aclanthology.org/2023.findings-emnlp.722.pdf> |
| File | `79-sainz-2023-contamination/contamination.pdf` (12 pages) |
| Code / data | LM Contamination Index (registry of contamination evidence, cited on p. 1): <https://hitz-zentroa.github.io/lm-contamination/> (opened 2026-12-14: HTTP 200, "LM Contamination Index") |
| Cite as | Sainz, O., Campos, J. A., García-Ferrero, I., Etxaniz, J., Lopez de Lacalle, O., & Agirre, E. (2023). NLP evaluation in trouble: On the need to measure LLM data contamination for each benchmark. In *Findings of the Association for Computational Linguistics: EMNLP 2023* (pp. 10776–10787). Association for Computational Linguistics. https://doi.org/10.18653/v1/2023.findings-emnlp.722 |

### Summary

This position paper argues that benchmark evaluation of LLMs is compromised when a model has seen a benchmark during training, which overestimates its performance and can lead to wrong scientific conclusions (abstract, p. 1). It defines three types of contamination: guideline contamination (the annotation guidelines were seen), raw-text contamination (the unannotated source text was seen, e.g. Wikipedia-based datasets) and annotation contamination (labels were seen; exposure of the test split invalidates the experiment, exposure of train or dev splits invalidates zero- and few-shot claims) (Section 3, pp. 2–3). Contamination can enter at pre-training, at instruction tuning (including distillation from closed models) and after deployment through user inputs (Section 4, p. 3). For open models it proposes measuring benchmark overlap with the pre-training data; for closed models it proposes using memorisation, defining the degree of contamination as the share of benchmark examples that the model regenerates when prompted with the preceding examples (Section 5, p. 4). Appendix A shows ChatGPT, WizardCoder and GitHub Copilot reproducing the first lines of the CoNLL-2003 training split (pp. 11–12, Figs. 1–3). The paper ends with a call for detection tools, a public registry, and checks during peer review (Section 6, pp. 4–5); it has no quantitative experiments.

### Relevance to AmendRAG

- Motivation and evaluation design: German federal law is public and widely crawled, so the natural part of the benchmark risks raw-text contamination in this paper's sense: the model may know the current consolidated text or the amendment history and answer without retrieval. This supports the thesis's LLM-generated controlled amendment histories, and reporting results separately for natural and synthetic subsets.
- The paper gives a usable check: a memorisation probe (prompt with preceding text, see if the model completes the provision or a past version), plus a closed-book baseline. It does not address time-dependent knowledge, where a contaminated model may also be biased towards the current version of a law, not the version valid at the case anchor date; the thesis has to handle that itself.

### Checks

Venue: the proposal's "Findings of EMNLP 2023 (verify)" is confirmed (ACL Anthology 2023.findings-emnlp.722, pp. 10776–10787). Authors: "Sainz, O., et al." expands to the six authors above. The arXiv version (2310.18018) has only v1; the ACL Anthology version was downloaded as the version of record. No issues with the stated reason for inclusion.

---

## 80. Datasheets: Datasheets for Datasets

| Field | Value |
|---|---|
| Authors | Timnit Gebru, Jamie Morgenstern, Briana Vecchione, Jennifer Wortman Vaughan, Hanna Wallach, Hal Daumé III, Kate Crawford |
| Year | 2021 (arXiv v8; first draft March 2018) |
| Venue | Communications of the ACM 64(12), pp. 86–92 (December 2021); downloaded file is arXiv v8, which says "Published in CACM in December, 2021" |
| Theme | Synthetic benchmarks and data contamination |
| Type | peer-reviewed paper (journal article) |
| Landing page | <https://arxiv.org/abs/1803.09010>: checked 2026-12-13 with Playwright: HTTP 200, title and all seven authors match; latest version v8 (1 Dec 2021); comment "Published in CACM in December, 2021". The CACM DOI page <https://doi.org/10.1145/3458723> was BLOCKED (redirects to dl.acm.org, HTTP 403, Cloudflare "Just a moment…"); journal, volume 64, issue 12, pages 86–92 and authors were confirmed through the Crossref API instead. |
| Downloaded from | <https://arxiv.org/pdf/1803.09010v8> |
| File | `80-gebru-2021-datasheets/datasheets.pdf` (18 pages) |
| Code / data | none (the paper is a question template; an example datasheet for the Pang and Lee polarity dataset is in the appendix, pp. 14–18) |
| Cite as | Gebru, T., Morgenstern, J., Vecchione, B., Vaughan, J. W., Wallach, H., Daumé III, H., & Crawford, K. (2021). Datasheets for datasets. *Communications of the ACM, 64*(12), 86–92. https://doi.org/10.1145/3458723 |

### Summary

The paper proposes that every dataset ship with a "datasheet", by analogy with electronic components, documenting its motivation, composition, collection process, recommended uses and so on (pp. 1–2). The two target groups are dataset creators, who should reflect on assumptions, risks and implications, and dataset consumers, who need enough information to choose datasets and avoid misuse; a secondary aim is reproducibility (p. 2). The questions were refined over about two years through example datasheets, pilots with product teams at two large US technology companies, public feedback and a legal review; the authors state that creating a datasheet is deliberately not meant to be automated (pp. 3–4). The questions are grouped by lifecycle stage: motivation, composition, collection process, preprocessing/cleaning/labeling, uses, distribution and maintenance (Section 3, pp. 4–10). The paper reports adoption (e.g. pilots at Microsoft, Google and IBM; follow-up work such as model cards) and names challenges: adapting the questions to organisations, dynamic datasets (updated versions need updated datasheets), and the time cost (Section 4, pp. 10–11). There are no quantitative results.

### Relevance to AmendRAG

- Evaluation and release: the thesis releases a benchmark of under about 200 questions over natural and LLM-generated amendment histories. A datasheet structured by these seven sections is a ready template for documenting it: source laws and dates (composition), how synthetic histories were generated and by which model (collection process), the annotation and adjudication protocol (labeling), and intended and unsuitable uses.
- The paper does not cover synthetic data or contamination specifically. The thesis datasheet should add items for these: generator model and prompts, which items are synthetic, and the training-data cutoff dates of the evaluated models relative to the source texts (compare entry 79).

### Checks

Citation confirmed: Communications of the ACM 64(12), December 2021, pp. 86–92 (pages added via Crossref), DOI 10.1145/3458723. "Gebru, T., et al." expands to the seven authors above. The downloaded file is arXiv v8 (the latest), which is the CACM-era version but not the CACM typeset version; page numbers in this entry refer to the arXiv PDF. The ACM Digital Library page could not be opened by the checker (Cloudflare), so the CACM version itself was not inspected. No issues with the stated reason for inclusion.

---
