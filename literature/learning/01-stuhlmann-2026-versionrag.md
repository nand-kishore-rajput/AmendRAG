# 01. VersionRAG: summary by page

Paper: [versionrag-v2.pdf](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf) (28 pages) · Entry: [entry.md](../01-stuhlmann-2026-versionrag/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=1)): Title and authors; Abstract; 1 Introduction (start); Figure 1
- [Page 2](#page-2) ([PDF p. 2](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=2)): 1 Introduction (continued); 2 Related Work (start: Retrieval-Augmented Generation)
- [Page 3](#page-3) ([PDF p. 3](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=3)): 2 Related Work (continued: Graph-Enhanced Retrieval; Temporal and Version-Aware Approaches; Change Mining; Comparison with Existing Approaches); 3 Problem and Data Structure; 3.1 Problem Formulation
- [Page 4](#page-4) ([PDF p. 4](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=4)): 3.1 (end); 3.2 Version-Aware Graph Structure; 4 VersionRAG; 4.1 Indexing Pipeline; 4.2 Hybrid Retrieval Strategy (start); Figure 2
- [Page 5](#page-5) ([PDF p. 5](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=5)): 4.2 Hybrid Retrieval Strategy (end); 4.3 Generation; 5 Dataset Construction (start); Figure 3
- [Page 6](#page-6) ([PDF p. 6](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=6)): 5 Dataset Construction (end); 6 Experimental Evaluation; 6.1 Experimental Setup; 6.2 Overall Results; 6.3 Decomposing the Advantage (start)
- [Page 7](#page-7) ([PDF p. 7](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=7)): Table 1; 6.3 Decomposing the Advantage: Structure vs. Change Layer; Table 2; 6.4 Why Implicit Change Is Materialized at Index Time
- [Page 8](#page-8) ([PDF p. 8](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=8)): 6.4 (end); 6.5 Where Routing Fails; Table 3; 6.6 Robustness to Incomplete Version Histories; Table 4; 6.7 Validating the LLM-as-a-Judge
- [Page 9](#page-9) ([PDF p. 9](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=9)): 6.8 Why the Graph Baselines Fail (incl. Indexing Cost); 6.9 Domain Transfer: Legal; Table 5; 7 Conclusion; Acknowledgments
- [Page 10](#page-10) ([PDF p. 10](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=10)): Limitations; Ethical Considerations (start)
- [Page 11](#page-11) ([PDF p. 11](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=11)): Ethical Considerations (end: Data Privacy, Transparency and Accountability, Broader Impacts, Human Annotation, AI Assistants); References (start)
- [Page 12](#page-12) ([PDF p. 12](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=12)): References (continued)
- [Page 13](#page-13) ([PDF p. 13](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=13)): References (end); Appendix A Additional Related Work; A.1 Evolution of RAG Systems (start)
- [Page 14](#page-14) ([PDF p. 14](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=14)): A.1 Evolution of RAG Systems (end); A.2 Graph-Based Retrieval Systems; A.3 Temporal Reasoning in NLP; A.4 Domain Adaptation in RAG; A.5 RAG Evaluation and Analysis; B Implementation Details; B.1 Document Processing (start)
- [Page 15](#page-15) ([PDF p. 15](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=15)): Table 6; B.1 (Chunking); B.2 Indexing; B.3 Retrieval; B.4 Query-Parser Routing Accuracy (start)
- [Page 16](#page-16) ([PDF p. 16](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=16)): Table 7; B.4 (end); B.5 Attribute Extraction: Parser vs. LLM; Table 8
- [Page 17](#page-17) ([PDF p. 17](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=17)): Table 9; B.6 Baseline and Ablation Configurations; B.7 Resource Tracking (start)
- [Page 18](#page-18) ([PDF p. 18](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=18)): Table 10; B.7 Resource Tracking (end); B.8 Prompts
- [Page 19](#page-19) ([PDF p. 19](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=19)): Table 11; B.8 Prompts (legal variants); B.9 Worked End-to-End Examples (Path 1; Path 2 start)
- [Page 20](#page-20) ([PDF p. 20](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=20)): Figure 4; B.9 Worked End-to-End Examples (Path 2 end; Path 3 start)
- [Page 21](#page-21) ([PDF p. 21](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=21)): Figure 5; Figure 6; B.9 Worked End-to-End Examples (Path 3 end; remaining labels); B.10 Models, Endpoints, and Versions (start)
- [Page 22](#page-22) ([PDF p. 22](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=22)): Figure 7; Table 12; B.10 (continued); C Paired Change-Layer Effects; D Judge Audit Protocol (start)
- [Page 23](#page-23) ([PDF p. 23](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=23)): Table 13; Table 14; D Judge Audit Protocol (end); E Dataset Construction and Examples; E.1 Software Corpus; E.2 Legal Corpus (start)
- [Page 24](#page-24) ([PDF p. 24](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=24)): Table 15; Table 16; E.2 (end); E.3 Question Categories; E.4 Gold-Answer Audit
- [Page 25](#page-25) ([PDF p. 25](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=25)): Table 17; Table 18; Table 19; Table 20; E.4 (end); E.5 Generation Prompt Templates
- [Page 26](#page-26) ([PDF p. 26](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=26)): Table 21; Figure 8; E.5 (end); E.6 Question and Answer Examples; E.7 Why the Legal Task Is Harder (start)
- [Page 27](#page-27) ([PDF p. 27](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=27)): Figure 9; E.7 (end); E.8 A Worked Legal Amendment
- [Page 28](#page-28) ([PDF p. 28](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=28)): Table 22; Table 23 (E.6 examples)

## Page 1

[PDF p. 1](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=1)

**Sections on this page:** Title and authors; Abstract; 1 Introduction (start); Figure 1

### Summary
- Title: "VersionRAG: Version-Aware Retrieval-Augmented Generation for Evolving Documents". Authors: Linus Stuhlmann, Kajaluxan Mathitharan, Daniel Huwiler, Kurt Stockinger, Jonathan Fürst (corresponding author). Affiliations: Zurich University of Applied Sciences; Institute of Science Tokyo. arXiv:2510.08109v2 [cs.IR], 27 Nov 2026.
- Abstract, the problem: versioned corpora hold the same fact in mutually contradicting states. The version identifier is only a weak signal for embedding similarity, so standard RAG asked about one version retrieves all versions with similar scores and can give an arbitrary answer.
- Approach: VersionRAG models the corpus as an explicit version lineage and routes queries to the relevant versions by intent.
- Two new datasets: VersionQA-Software (869 questions, 882 document versions) and VersionQA-Legal (547 questions, 355 versions of amended UK legislation).
- Abstract claims: VersionRAG is the most accurate system in both domains across four LLMs and four baselines, with up to 94.4% QA accuracy. The version lineage alone adds +21 to +47 points over flat retrieval. The change layer adds a further +12 to +15 points on explicit-change questions and +21 to +36 on implicit-change questions. Indexing changes beats both generic entity graphs and temporal entity graphs.
- Intro example: `torch.nn.Transformer` gained a `bias` parameter (default True) in PyTorch 2.1, and 2.0 has none. Asked about 2.0, standard RAG ranks the 2.1–2.5 pages on top because the version ID is too weak a signal (Figure 1a). Versioning is common in technical docs, API references, legal codes and standards.
- Figure 1 shows two failure modes. (a) Version conflation: by cosine similarity, v2.5 ranks first and v2.0 (the version asked for) ranks last. (b) Untracked implicit change, for "When was NVFP4 KV Cache added to TensorRT-LLM?": every version from v1.2.0rc6 onward contains the feature and they all tie, but the answer is the step from v1.2.0rc5 to v1.2.0rc6, which no single chunk contains.
- Research question: how should a RAG system represent and access knowledge that exists in multiple, conflicting states because of document versioning? Challenge 1 (Version Conflation) begins: standard RAG ranks the 2.0 page last of seven.

### Key terms / numbers
- VersionQA-Software: 869 questions / 882 versions; VersionQA-Legal: 547 questions / 355 versions
- Best accuracy: 94.4%
- Lineage gain: +21 to +47 pts; change layer: +12 to +15 (explicit), +21 to +36 (implicit)

## Page 2

[PDF p. 2](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=2)

**Sections on this page:** 1 Introduction (continued); 2 Related Work (start: Retrieval-Augmented Generation)

### Summary
- Challenge 1, continued: the 2.1–2.5 pages score highest, and their top chunk documents `bias` with default True, so the retrieved context describes a parameter that 2.0 does not have. Version conflation gives incorrect or contradictory answers to version-specific queries.
- Challenge 2, No Tracking of Implicit Changes: an *implicit* change is a fact that exists in no single document. "Added in version X" describes the boundary between two versions and appears in neither. GraphRAG models semantic relations between concepts and cannot capture version transitions. Temporal graph methods such as TG-RAG rely on timestamps, but version order is not time order: Python 3.8.10 and 3.9.5 shipped on the same day, and the 3.6.15 docs postdate the 3.8.10 docs.
- VersionRAG builds a hierarchical graph at indexing time that captures (1) version sequences and relationships, (2) explicit and implicit changes between versions, and (3) version-specific content boundaries. Queries are classified by intent into (i) content retrieval, (ii) version listing, or (iii) change retrieval, then routed to specialised paths with version-aware filtering.
- VersionQA-Legal is described as structurally different, because amendments replace changelogs. Baselines: Naive RAG, TG-RAG, a component ablation (both domains), and GraphRAG (Neo4j; software only). VersionRAG is the most accurate system in all eight domain×backbone cells. Every pairwise advantage on software is significant under Holm-corrected McNemar tests (p < 10^-4).
- Ablation preview: the version-shaped index with version-scoped filtering lifts flat retrieval by 21–47 points. A graph-free metadata filter reaches 85.5%, against 86.1% for the graph ablation (p = 0.48). The gain therefore comes from the version-aware *representation*, not the graph. The graph's own advantage is the materialised change layer, which covers implicit changes.
- Four contributions: (1) a formalised versioned-document QA task with three query types (Sec. 3); (2) VersionRAG (Sec. 4); (3) the VersionQA datasets, the first for this task (Sec. 5); (4) an evaluation showing 94.4% accuracy, 27–54 points over flat retrieval on software, at 3–4% of GraphRAG's index-time LLM token cost (Sec. 6). Code: github.com/jofulab/versionrag; data: huggingface.co/VersionRAG.
- Related Work, RAG: Lewis et al. 2020 and Gao et al. 2024; Active RAG and R²AG refine retrieval but assume static corpora. Agentic and deep-search RAG are mentioned (continued on page 3).

### Key terms / numbers
- Implicit change: a fact that does not exist in a single document
- Metadata-Filter 85.5% vs. VersionRAG w/o Change 86.1% (p = 0.48)
- Index cost: 3–4% of GraphRAG's index-time LLM tokens

## Page 3

[PDF p. 3](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=3)

**Sections on this page:** 2 Related Work (continued: Graph-Enhanced Retrieval; Temporal and Version-Aware Approaches; Change Mining; Comparison with Existing Approaches); 3 Problem and Data Structure; 3.1 Problem Formulation

### Summary
- Agentic and deep-search RAG improve the control loop over a fixed corpus, but an agent "still sees conflicting versions". VersionRAG is orthogonal to them and can serve as a version-consistent back-end. Long-context LLMs have the same gap, because implicit changes appear in no document. HoH (Ouyang et al. 2025) confirms that standard RAG fails on outdated information.
- Graph-enhanced retrieval: GraphRAG struggles with temporal dynamics (Han et al. 2026). LightRAG and HippoRAG lower construction cost but keep a flat entity-relation ontology with no version sequences or change nodes. They still extract per chunk, so index cost still scales with the number of versions.
- Temporal approaches: Time-Aware LMs need retraining and work in continuous time. CronKGQA assumes a pre-existing temporal KG. TempRALM targets chronological grounding ("what happened in 2023?"). TG-RAG, the closest method, uses a bi-level temporal graph; it is a baseline here, and its time axis does not transfer to version lineages because semantic version IDs are not dates.
- Change mining (Change Distilling, RefactoringMiner, semantic versioning) is complementary; VersionRAG's change-extraction component could use such a miner as a back-end. The authors claim VersionRAG is the first RAG system designed for versioned documents (Appendix A, Table 6).
- Formalisation (Sec. 3.1): a collection D = {d1..dn}; each document has a totally ordered version sequence V_d = (v1 ≺ … ≺ v_md); c(d,v) is the text at version v; chunks x ∈ X carry provenance meta(x) = (d,v). For each consecutive pair, the change set Δ(d, vj, vj+1) holds atomic change facts δ (additions, removals, modifications). δ is *explicit* if some chunk states it (e.g. a changelog), and *implicit* if no chunk in X entails it.
- Three answer types: (1) Content Retrieval from c(d,v) under a version constraint; (2) Version Retrieval, i.e. the inventory V_d or its metadata; (3) Change Retrieval, a δ ∈ Δ.
- Argument: sim(q,x) is effectively version-invariant, so near-duplicate chunks from different versions score alike. For implicit-change queries no x entails the answer, so no retriever over X can supply it at any context length. Version constraints must be *hard filters* on meta(x), not soft similarity.

### Key terms / numbers
- meta(x) = (d, v); change set Δ(d, vj, vj+1); explicit vs. implicit change fact δ
- Query types: Content / Version / Change retrieval

## Page 4

[PDF p. 4](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=4)

**Sections on this page:** 3.1 (end); 3.2 Version-Aware Graph Structure; 4 VersionRAG; 4.1 Indexing Pipeline; 4.2 Hybrid Retrieval Strategy (start); Figure 2

### Summary
- Implicit change facts must be derived from version pairs rather than retrieved; VersionRAG materialises them at indexing time.
- Graph G = (N, E) with five node types: Category, Document, Version, Content (references to embedded chunks, with meta(x) as a filterable payload) and Change (change facts from changelogs = explicit, or from diffing consecutive versions = implicit). Containment edges run Category → Document → Version → Content. NEXT edges encode the version order. Each Change node connects the version pair it describes. Figure 2 shows the five-level hierarchy with attributes such as name, description, file link and source page.
- Access paths: (i) a version-constrained content query resolves the Version node, then runs a vector search filtered on meta(x); (ii) a version-listing query enumerates the Version nodes; (iii) a change query looks up Change nodes directly.
- System parts: indexing, retrieval (intent detection, mode selection, version-aware filtering), and generation over version-specific context.
- Indexing has five steps. (1) Attribute extraction (title, version, type): parsed at zero LLM cost when filenames or `Version:` headers carry versions, otherwise extracted by an LLM; the two approaches are equivalent within ±3 pp (App. B.5). (2) Document clustering groups versions into lineages and categories by semantic similarity. (3) Graph construction with version sequencing. (4) Content indexing: chunks and embeddings stored in a vector DB with version metadata. (5) Change extraction from changelogs, or from DeepDiff between consecutive versions followed by LLM-written descriptions. Components are modular, so rule-based extractors or change miners can be swapped in.
- Retrieval: (1) an LLM parses the query to classify its type and extract category, document and version; (2) mode selection picks graph traversal (version/change queries) or vector search (content queries); (3) version-aware filtering follows (continued on page 5).

### Key terms / numbers
- N = N_cat ∪ N_doc ∪ N_ver ∪ N_cont ∪ N_chg
- NEXT edges = version order; DeepDiff used for implicit diffs

## Page 5

[PDF p. 5](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=5)

**Sections on this page:** 4.2 Hybrid Retrieval Strategy (end); 4.3 Generation; 5 Dataset Construction (start); Figure 3

### Summary
- Figure 3 shows the whole framework. Indexing covers attribute extraction, document and category clustering, basic graph construction, content indexing, change-level construction, a changelog generator and a changelog extractor. Retrieval covers question parsing, deriving the retrieval mode and context forwarding against a version-aware database (retrieve versions / changes / content). Generation is a prompt plus an LLM.
- Version-aware filtering: "What is the stability of assert.CallTracker in Node.js 15.14.0?" parses to version-specific content retrieval (doc=assert, version=15.14.0). The vector search then uses a payload filter that admits only chunks of that version. "When was assert.CallTracker removed?" is routed to graph traversal over Change nodes (examples in App. B.9).
- Generation: the LLM receives the query and version-specific context, with instructions to ground its answer. Because the context matches the query's version, answers are consistent.
- VersionQA-Software: 869 questions over 882 document versions covering 50 documentation topics from open-source projects. 313 files are versioned documentation and 569 are changelogs, taken from disjoint project sets so explicit and implicit change items have disjoint sources. It carries the full evaluation (every system, every backbone).
- VersionQA-Legal: 547 questions over 355 point-in-time versions of five amended UK Public General Acts (legislation.gov.uk). Amendments arrive as in-place edits to dense, self-similar statutory prose rather than as release notes. It is used to test transfer, and its absolute accuracies are read as a harder operating point.
- Both datasets share six categories that refine the three query types, sampled near-uniformly by design; four require version-aware reasoning (details in App. E, Table 20).
- Questions were generated with Claude Opus 4.8 from author-written per-category templates (App. E.5). Each pair is re-scored against its sources. Items in the three structure-dependent categories are re-validated against the index, which drops ambiguous items and corrects wrong golds. Implicit-change items are additionally checked by hand (continued on page 6).

### Key terms / numbers
- Software: 50 topics; 313 doc files + 569 changelog files = 882
- Legal: 5 UK Acts, 355 versions, 547 questions
- Question generator: Claude Opus 4.8

## Page 6

[PDF p. 6](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=6)

**Sections on this page:** 5 Dataset Construction (end); 6 Experimental Evaluation; 6.1 Experimental Setup; 6.2 Overall Results; 6.3 Decomposing the Advantage (start)

### Summary
- Gold audit: two annotators checked a stratified sample of 120 released golds (10 per category per domain). They found two version-ordering errors in VersionQA-Software: 1.7% over the 120 items, 3.3% on software. Two further items were partly correct. Inter-annotator agreement was 39 of 40 (Gwet's AC1 = 0.97). In 9 of 10 sampled legal implicit-change items, the change is stated in an earlier version's amendment annotation. In the legal set, "implicit" therefore holds for the version diff but not always for the indexed text (App. E.4).
- Central question: where does version-aware accuracy come from?
- Six systems. (1) Naive RAG: 512-token chunks, dense retrieval, no version awareness. (2) GraphRAG: neo4j-graphrag with SimpleKGPipeline and HybridCypherRetriever, building a generic entity-relation graph. (3) TG-RAG: a bi-level temporal hierarchy over timestamped quadruples. (4) Metadata-Filter: graph-free; the same parser resolves document and version, then retrieves densely within that version, with the graph DB stopped. (5) VersionRAG w/o Change: no Change nodes. (6) Full VersionRAG.
- Configuration: four generator backbones (gpt-5.4-nano, gpt-5.4-mini, mistral-small-2603 [Mistral Small 4, 119B MoE], qwen3-32b) with text-embedding-3-small. One model serves both indexing and generation. Neo4j and Qdrant; line-based chunks of at most 1,024 characters with no overlap; DeepDiff; few-shot prompting. VersionQA-Legal is used only for generalisation, because of token cost.
- Metrics: accuracy as judged by gpt-5.4 (binary, answer-gold matching); 95% Wilson intervals, corroborated by a 10k bootstrap; paired McNemar tests, Holm-corrected within each domain × generator family. Judge validation: all 26,022 answers re-scored with an NLI mutual-entailment metric, plus a blind human adjudication of 306 software answers (Sec. 6.7).
- Overall results (Table 1): VersionRAG is best on all four backbones, with 94.4% on gpt-5.4-mini. VersionRAG > w/o Change > every baseline, with non-overlapping intervals.
- Significance, worst cell per comparison: vs. Naive p = 3.3×10^-35; vs. GraphRAG p = 1.0×10^-75; vs. TG-RAG p = 6.9×10^-96; vs. its own ablation p = 5.9×10^-5 (the gap is only +5.4 to +7.9 points, yet p < 10^-4 in all four cells).

### Key terms / numbers
- Gold error rate 1.7% (3.3% on software); Gwet's AC1 = 0.97
- 26,022 scored answers; 306 hand-adjudicated
- Chunking: ≤1,024 chars, no overlap (VersionRAG); Naive RAG uses 512-token chunks

## Page 7

[PDF p. 7](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=7)

**Sections on this page:** Table 1; 6.3 Decomposing the Advantage: Structure vs. Change Layer; Table 2; 6.4 Why Implicit Change Is Materialized at Index Time

### Summary
- Table 1, overall accuracy (%) on VersionQA-Software for nano / mini / Mistral Small 4 / qwen3-32b:
  - Naive RAG: 44.8 / 40.5 / 34.3 / 57.6
  - GraphRAG: 31.2 / 24.1 / 26.1 / 39.0
  - TG-RAG: 47.1 / 52.1 / 40.7 / 34.0
  - VersionRAG w/o Change: 82.0 / 87.4 / 79.3 / 78.8
  - VersionRAG: 89.4 / 94.4 / 87.2 / 84.2
  
  GraphRAG and TG-RAG are untuned and are included to characterise non-version ontologies; the main claim rests on the ablation.
- Step 1, version-lineage structure: going from flat retrieval to a version-shaped graph with version-scoped filtering adds 21.1–46.9 points; the change layer adds a further +5.4 to +7.9. The gain needs three properties: per-chunk (d,v) provenance, a router that resolves (document, version), and a canonically ordered lineage. These are properties of the representation, not of search tuning.
- "The structure, not the graph": on a shared index with gpt-5.4-mini, the graph-free Metadata-Filter scores 85.5% against 86.1% for w/o Change re-run on that index (87.4% in Table 1). The 0.6-point gap is not significant (p = 0.48); the full system reaches 94.4%. In that comparison the change layer is worth +14 points on explicit and +27 on implicit change. This arm was run on gpt-5.4-mini only.
- Table 2, capability-level accuracy, VersionRAG → w/o Change. Content and version listing move by ≤1 point. Explicit change: 95→80, 97→83, 90→78, 85→72 (mean Δ −13.6). Implicit change: 77→48, 86→59, 73→37, 76→55 (mean Δ −28.3).
- Sec. 6.4 mechanism: "PYTHON_PRESITE was added in 3.13" describes the delta between 3.12 and 3.13 and appears in neither text. A chunk tagged 3.13 proves presence in 3.13, not absence in 3.12. "A single chunk is a point; 'added in X' is a boundary between two points." The ablation therefore guesses: about 88% of its software change failures are confident-but-wrong answers, not abstentions (in one case it answered 3.7; gold 3.13). Change nodes pre-compute the boundary at index time.

### Key terms / numbers
- Lineage gain 21.1–46.9 pts; change-layer gain +5.4 to +7.9 overall
- Mean Δ from removing change layer: −13.6 (explicit), −28.3 (implicit)
- ~88% of ablation change failures are confident-but-wrong

## Page 8

[PDF p. 8](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=8)

**Sections on this page:** 6.4 (end); 6.5 Where Routing Fails; Table 3; 6.6 Robustness to Incomplete Version Histories; Table 4; 6.7 Validating the LLM-as-a-Judge

### Summary
- Paired evidence: across generators, the change layer fixes 3–12× more software change questions than it breaks. On implicit change it gives 151 fixes against 23 regressions (6.6×; App. C). Explicit changes degrade less without the layer because changelog text remains in the vector index. Implicit changes have no textual fallback.
- Routing (Table 3): the parser's accuracy on all 869 software questions is ≥96.5% for every category except explicit change, at 70.5–77.9%. Explicit-change questions sit on a changelog page and usually name a version, which also triggers the version-specific rule. Implicit change is never misrouted (100% on all backbones). Overall routing accuracy: 94.9 (nano), 94.4 (mini), 94.7 (Mistral S4), 95.3 (qwen3-32b).
- Robustness (Table 4): intermediate versions are dropped, the change layer is rebuilt, and 107 of 143 implicit-change questions are re-run with gpt-5.4-mini. Strict accuracy (names the gold version) / interval-correct accuracy (names the correct boundary among remaining versions): 100% coverage 82.2 / 82.2; 66% coverage 61.7 / 80.4; 26% coverage 19.6 / 85.0.
- The strict collapse happens because the gold version is no longer in the corpus. On questions whose gold version is still indexed at 66% coverage, accuracy is unchanged (84.0% vs. 84.0%). Missing versions cost *resolution*, not correctness.
- Judge validation: all 26,022 answers were re-scored with an NLI mutual-entailment metric (dleemiller/ModernCE-large-nli). The system ranking is preserved. Disagreement is asymmetric: on 17,377 software answers there are 4,521 judge-correct/NLI-incorrect cases against 405 the other way (κ = 0.457). NLI is the stricter surface-form test, and the top systems paraphrase more.
- Human adjudication of 306 software answers, stratified by judge verdict × NLI agreement: the judge is wrong on 2.50% [0.22, 4.78] of the answers it accepts and 5.52% [0.75, 10.29] of those it rejects. None of the 144 adjudicated acceptances for VersionRAG or its ablation was wrong, against 9 of 30 for TG-RAG.

### Key terms / numbers
- Implicit-change fixes vs. regressions: 151 vs. 23 (6.6×)
- Explicit-change routing accuracy 70.5–77.9%
- Judge false-positive 2.50%, false-negative 5.52%; NLI κ = 0.457

## Page 9

[PDF p. 9](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=9)

**Sections on this page:** 6.8 Why the Graph Baselines Fail (incl. Indexing Cost); 6.9 Domain Transfer: Legal; Table 5; 7 Conclusion; Acknowledgments

### Summary
- TG-RAG "has the right idea on the wrong axis": version order is not time order. Over this corpus its graph has 732 date nodes and only 5 version nodes, because its normaliser rejects semantic-version strings as dates. GraphRAG builds entity-relation triples per chunk with no version ordering or change nodes, so at scale the neighbourhood of an entity mixes all versions. Neither can be fixed by retuning; adding the missing structure would amount to rebuilding VersionRAG's representation.
- Indexing cost per additional version: GraphRAG 135–175K LLM tokens, TG-RAG 49–63K, VersionRAG 5.2–5.7K (one attribute call per version, one change call per consecutive pair). Over the whole corpus (5.29M tokens of text), GraphRAG spends 22–29×, TG-RAG 8–10× and VersionRAG 0.87–0.95× the corpus size.
- Legal transfer (Table 5), accuracy % for nano / mini / Mistral S4 / qwen3-32b:
  - Naive RAG: 24.5 / 24.5 / 20.7 / 26.0
  - TG-RAG: 13.2 / 32.2 / 22.9 / 18.3
  - w/o Change: 65.8 / 70.4 / 65.8 / 64.5
  - VersionRAG: 67.6 / 74.8 / 74.4 / 72.0
  
  GraphRAG was evaluated on software only.
- VersionRAG leads flat retrieval by 43.1–53.7 points (all p < 10^-51) and TG-RAG by 42.6–54.4, even though legal versions are ISO dates that TG-RAG accepts. The legal corpus has no changelogs; amendments are micro-edits inside much longer documents.
- Change-layer benefit on legal: significant for Mistral Small 4 (+8.6 pp, p = 4×10^-6), qwen3-32b (+7.5, p = 4×10^-5) and gpt-5.4-mini (+4.4, p = 0.023); neutral for nano (+1.8, n.s.).
- The value of the change layer depends on domain and generator. Ablation-only legal accuracy is generator-insensitive (64.5–70.4%). Full-system legal change accuracy orders with capability: 47% nano, 61% mini, 65% qwen3-32b, 70% Mistral S4. Legal Change nodes are long amendment records that weaker generators cannot use.
- Conclusion: VersionRAG is the most accurate system in every domain×backbone combination, and the ranking holds under a validated judge. Version-axis indexing adds 21–47 points; the change layer adds change retrieval, concentrated in implicit changes. Funding: DataGEMS (EU Horizon Europe, grant 101188416).

### Key terms / numbers
- TG-RAG graph: 732 date nodes vs. 5 version nodes
- Per-version index cost: 5.2–5.7K (VersionRAG) vs. 135–175K (GraphRAG) vs. 49–63K (TG-RAG)
- Legal: VersionRAG 67.6–74.8% vs. Naive 20.7–26.0%

## Page 10

[PDF p. 10](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=10)

**Sections on this page:** Limitations; Ethical Considerations (start)

### Summary
- Branching version histories: the model assumes a total order per document, but real software versioning is often a DAG (parallel release lines, backports). The software corpus projects such histories onto one order (e.g. Python 3.8–3.15 lines maintained in parallel). The data model could absorb branching, since a NEXT edge can become a parent-to-child relation with several successors. The query semantics cannot: "the previous version" stops being unique, and "first added in X" needs a per-branch answer. Branching histories are not evaluated.
- Single constraint axis: version is the only axis modelled; real docs vary by version × platform × locale × edition. Filtering generalises cheaply (one more conjunct on chunk tags). Change materialisation does not, because the pairs to diff grow with the product of the axes, and no cross-axis differences are modelled (e.g. Linux vs. Windows build of one release).
- Fixed embedding model and judge: only text-embedding-3-small and the gpt-5.4 judge are used, with no ablation; the judge is validated by NLI and a 306-answer audit.
- Gold-answer error rate: golds are model-generated, not expert-authored. The audit gives an error rate of 1.7% [0.5–5.9], plus 1.7% partly correct; accuracy differences narrower than that margin should not be read as established. Agreement was measured on the 40 doubly labelled items, which cover the two version-order categories.
- Change detection: DeepDiff may miss semantic changes that do not show up as textual differences (e.g. the security implication of a changed default). In the legal domain, micro-amendments are harder to detect.
- Scope of the legal evaluation: it shows only that version-shaped retrieval transfers. Its questions come from the same automated pipeline and were not reviewed by legal practitioners. "A thorough treatment of statutory QA, covering practitioner-validated items, in-force-date semantics, and the distinction between enacted text and editorial annotation, is future work."
- Temporal scope and error propagation: the system handles discrete version IDs, not continuous timestamps; "What features were added in Q3 2023?" is unsupported. Because it is a pipeline, change-extraction errors "persist in the graph until reindexing rather than being corrected at query time".
- Ethics: indexing costs 0.87–0.95× the corpus in tokens (3–4% of GraphRAG). Performance inherits LLM biases; only English is evaluated; the change layer's benefit scales with generator capability. Data privacy: versioned documents may contain sensitive information (continued on page 11).

### Key terms / numbers
- Gold error 1.7% [0.5–5.9] + 1.7% partly correct
- Unsupported: branching (DAG) histories, multi-axis variation, date-to-version mapping

## Page 11

[PDF p. 11](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=11)

**Sections on this page:** Ethical Considerations (end: Data Privacy, Transparency and Accountability, Broader Impacts, Human Annotation, AI Assistants); References (start)

### Summary
- Data privacy: the implementation sends document content to hosted LLM APIs for indexing and generation, so organisations must choose which documents to include and control access to the resulting graph. A self-hosted backbone removes the first concern but not the second.
- Transparency: residual errors, especially in change detection, could lead to wrong technical or legal decisions. The authors recommend showing the source document and version of every retrieved passage, which the graph's provenance makes possible.
- Broader impacts: the same capability applies to security documentation, so access controls are needed.
- The authors carried out the gold-answer and judge audits themselves. Claude Opus models were used for coding, dataset construction and refining the writing, and the authors verified all final text.
- References, alphabetical from Adjali et al. 2024 to Gu et al. 2026. Notable entries: DeepDiff (Dehpour 2025); Dhingra et al. 2022 (Time-aware LMs); Edge et al. 2024 (GraphRAG); Fan et al. 2024 (RAG survey); Fluri et al. 2007 (Change Distilling); Gade et al. 2025 (TempRALM); Gao et al. 2024 (RAG survey); Gu et al. 2026 (LLM-as-a-judge survey).

## Page 12

[PDF p. 12](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=12)

**Sections on this page:** References (continued)

### Summary
- Reference list, alphabetical from Guo et al. 2025 to Neo4j 2024.
- Notable entries: LightRAG (Guo et al. 2025); HippoRAG (Gutiérrez et al. 2024); REALM (Guu et al. 2020); "RAG vs. GraphRAG" systematic evaluation (Haoyu Han et al., KDD 2026); TG-RAG, "RAG meets temporal graphs" (Jiale Han et al. 2025, arXiv:2510.13590); Holm 1979; Active RAG (Jiang et al. 2023); DPR (Karpukhin et al. 2020); ColBERT; Lewis et al. 2020 (original RAG); McNemar 1947; ModernCE NLI (Miller 2025); Mistral Small 4 (2026); Neo4j GraphRAG Python docs.

## Page 13

[PDF p. 13](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=13)

**Sections on this page:** References (end); Appendix A Additional Related Work; A.1 Evolution of RAG Systems (start)

### Summary
- References, alphabetical from Neo4j 2025 to Zhao et al. 2024. Notable entries: OpenAI GPT-5.4 / -mini / -nano (2026); HoH benchmark on outdated information (Ouyang et al., ACL 2025); Qdrant 1.17.0; TimeR4 (Qian et al. 2024); ARES (Saad-Falcon et al. 2024); CronKGQA (Saxena et al. 2021); agentic RAG survey (Singh et al. 2026); legislation.gov.uk (The National Archives 2026); RefactoringMiner 2.0; Wilson 1927; Qwen3 technical report; R²AG; RAG privacy (Zeng et al. 2024); GraphRAG survey (Zhang et al. 2025); LongRAG (Zhao et al. 2024).
- Appendix A extends the related-work discussion of Section 2. A.1 begins: REALM pioneered retrieval-enhanced pre-training (continued on page 14).

## Page 14

[PDF p. 14](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=14)

**Sections on this page:** A.1 Evolution of RAG Systems (end); A.2 Graph-Based Retrieval Systems; A.3 Temporal Reasoning in NLP; A.4 Domain Adaptation in RAG; A.5 RAG Evaluation and Analysis; B Implementation Details; B.1 Document Processing (start)

### Summary
- A.1: dense retrieval (DPR) and ColBERT improved retrieval quality. RICHES unifies retrieval and generation, and Multi-Level Information RAG adds entity retrieval with query expansion. None address versioning.
- A.2: TRACE (KG generator plus reasoning chains), KG-enhanced LLMs with question decomposition, and Q-KGR (question-guided re-scoring) focus on semantic relations, not version-specific ones. They keep a flat entity-relation ontology, and building them costs an LLM pass over every chunk.
- A.3: TimeR4, Time Matters (temporal claim verification) and Natural Evolution-based TKG reasoning handle *continuous* time (dates, periods), not discrete version IDs. Semantic versioning (major.minor.patch) encodes compatibility and change severity, which calendar-time systems cannot capture; this matches the TG-RAG results.
- A.4: RAG-Studio, LongRAG and Unified Active Retrieval improve domain-specific performance but do not address versioning, where the answer depends on the version context.
- A.5: ARES is an automated RAG evaluation framework. Li et al. 2024b find long-context models beat RAG on average when resourced, but RAG keeps a large cost advantage. RAG systems can leak their retrieval databases (Zeng et al. 2024); VersionRAG does not address this.
- B.1: the system accepts PDF and Markdown input; PDFs are converted to Markdown to keep their structure.

## Page 15

[PDF p. 15](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=15)

**Sections on this page:** Table 6; B.1 (Chunking); B.2 Indexing; B.3 Retrieval; B.4 Query-Parser Routing Accuracy (start)

### Summary
- Table 6 compares methods on six properties: version awareness, change tracking, temporal filtering, graph reasoning, hybrid retrieval and efficient indexing. VersionRAG has every property except temporal filtering. Standard RAG has only efficient indexing. GraphRAG has graph reasoning and hybrid retrieval. TG-RAG has temporal filtering, graph reasoning and hybrid retrieval, but not efficient indexing. Time-Aware LM, CronKGQA and TempRALM each have temporal filtering plus little else. No other method has version awareness or change tracking.
- Chunking: line by line into chunks of ≤1,024 characters (~250 tokens), split preferably at headings and never inside a code block, with no overlap and nothing dropped.
- Attribute extraction: topic title, summary and version are taken from the opening pages, parsed where machine-readable markers exist and LLM-extracted otherwise. At least the first ten pages are inspected to classify a file as changelog or general documentation. That class decides whether change extraction reads explicit entries or computes diffs.
- Clustering: documents are grouped into version lineages by title similarity and into categories by topic similarity.
- Change detection: explicit changes come from changelogs. Implicit changes come from line-level DeepDiff between consecutive versions plus an LLM interpretation into a natural-language description attached to the Change node.
- Retrieval modes: CONTENTRETRIEVAL, VERSIONRETRIEVAL, CHANGERETRIEVAL. VERSIONRETRIEVAL uses graph traversal over Version nodes; CHANGERETRIEVAL uses lookup or semantic search over Change nodes; CONTENTRETRIEVAL uses vector search, with a version payload filter whenever the query carries a version constraint.
- Prompting: instruction prompts with in-prompt exemplars, no fine-tuning, temperature 0. Classification/parameter extraction, attribute extraction and change interpretation are decoded under a JSON schema derived from a Pydantic model, so out-of-vocabulary labels are impossible. Answer generation is unconstrained.
- B.4 (start): the parser's query_type is scored against the gold category of all 869 questions. The two content categories map to one label, giving 5 rows (content row = 150 + 139 = 289). Explicit-change questions often name a version and so trigger the version-specific rule.

## Page 16

[PDF p. 16](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=16)

**Sections on this page:** Table 7; B.4 (end); B.5 Attribute Extraction: Parser vs. LLM; Table 8

### Summary
- Table 7 gives per-backbone confusion matrices of the query parser. Explicit-change questions correctly routed: 116/149 (nano), 105 (mini), 106 (Mistral S4), 109 (qwen3-32b). Implicit change is 143/143 on every backbone.
- Three backbones lose most misrouted explicit-change questions to ver-spec (26, 24 and 34 questions). gpt-5.4-mini over-applies the implicit-change rule instead, sending 29 explicit-change questions to chg (i). That makes it the weakest router (94.4%) despite being the strongest generator. The implicit-change rule is tested first, and its phrasing ("in which version did X change") is distinctive.
- B.5: both released corpora have machine-readable version markers, so the software corpus was indexed twice, once with the deterministic parser and once with the LLM extractor, and the full system evaluated on all 869 questions each time.
- Table 8: LLM extractor 86.88% [84.5–89.0]; deterministic parser 87.57% [85.2–89.6].
- The paired difference is +0.69 pp in the parser's favour: 811 concordant pairs and 58 discordant (32 parser-only correct, 26 LLM-only correct). Exact McNemar p = 0.512; bootstrap 95% CI [−1.04, +2.42] pp. TOST equivalence: p = 0.004 at a ±3 pp margin, p < 0.0001 at ±5 pp. The claim is equivalence within ±3 pp.
- Per category (Table 9), one cell survives Holm correction: Content Retrieval Complex, +5.8 pp for the parser (p = 0.047). The largest raw effect for the LLM, −6.3 pp on implicit change, does not survive. No category has LLM extraction significantly ahead, so using the LLM extractor everywhere costs no measurable accuracy.

### Key terms / numbers
- Routing accuracy, explicit change: 116 / 105 / 106 / 109 out of 149
- Parser vs. LLM: 87.57% vs. 86.88%, p = 0.512; TOST p = 0.004 (±3 pp)

## Page 17

[PDF p. 17](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=17)

**Sections on this page:** Table 9; B.6 Baseline and Ablation Configurations; B.7 Resource Tracking (start)

### Summary
- Table 9, per-category paired comparison of parser vs. LLM extraction (b = parser-only correct, c = LLM-only correct):

  | Category | b | c | Δ | raw p | Holm p |
  |---|---|---|---|---|---|
  | Content Retrieval Complex | 8 | 0 | +5.8 | 0.0078 | 0.047 |
  | Implicit change | 6 | 15 | −6.3 | 0.078 | 0.392 |
  | Version Listing | 4 | 0 | +2.8 | | 0.500 |
  | Explicit change | 7 | 2 | +3.4 | | 0.539 |
  | Version-Specific | 5 | 7 | −1.4 | | 1.000 |
  | Content Retrieval | 2 | 2 | 0 | | 1.000 |
  | Overall | 32 | 26 | +0.7 | 0.512 | |

- Naive RAG: dense top-k retrieval with the same embedding model and no metadata filtering, a deliberately minimal configuration representing common production practice.
- GraphRAG: neo4j-graphrag with SimpleKGPipeline (indexing) and HybridCypherRetriever (vector search plus graph expansion along extracted relations). An LLM extracts entities and relations from every chunk. Follows the Neo4j documentation, untuned.
- TG-RAG: the published implementation, a bi-level temporal hierarchy (year → quarter → month) over timestamped relation quadruples extracted per chunk, run untuned. The authors deliberately do not remap semantic versions onto synthetic timestamps. That would supply the version ordering being tested, and it cannot be done faithfully because release dates do not order versions (Python 3.8.10 and 3.9.5 shipped the same day). TG-RAG is reported as evidence about the temporal axis, not as an upper bound for a version-adapted temporal graph.
- VersionRAG w/o Change is identical to the full system except that no Change nodes are built.
- B.7: every run records input/output tokens, API cost, wall-clock time per phase and graph size. VersionRAG makes 2,195–2,199 index-time calls: one attribute call per version (882) plus one change call per consecutive pair (1,316). That is 5,200–5,700 tokens per version, of which 0.70–1.03M tokens per run are generated output. Per-chunk extraction re-derives nearly the same entities for every version of a self-overlapping corpus; VersionRAG pays once per version and once per pair.

## Page 18

[PDF p. 18](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=18)

**Sections on this page:** Table 10; B.7 Resource Tracking (end); B.8 Prompts

### Summary
- Table 10, index-time LLM tokens on the software corpus (882 versions), embeddings excluded:

  | Backbone | VersionRAG (attr. / chglog / diff = total) | GraphRAG | TG-RAG |
  |---|---|---|---|
  | gpt-5.4-nano | 1.96 / 1.06 / 1.60 = 4.62M | 154M | 50.8M |
  | gpt-5.4-mini | 4.92M | 154M | 43.7M |
  | Mistral S4 | 4.96M | 119M | 43.0M |
  | qwen3-32b | 5.04M | 143M | 55.5M |

  Per indexed version: 5.2–5.7K / 135–175K / 49–63K. As a multiple of corpus size: 0.87–0.95 / 22–29 / 8–10.
- VersionRAG's whole index budget is less than one pass over the 5.29M-token corpus, because attribute extraction reads only the head of each file and change extraction reads only changelog entries or diffs.
- Three qualifications. (1) The comparison is about ontology, not implementation; LightRAG and HippoRAG lower the constant but not the scaling. (2) VersionRAG's index is deliberately narrower: it builds no entity-relation graph, so it cannot serve entity-centric multi-hop queries. (3) Costs are reported in tokens, not currency, because prices vary by route.
- B.8: five prompts, released in the repo. Four design decisions matter. (1) Schema-constrained decoding against Pydantic models stops out-of-taxonomy labels and prevents one document being filed under two categories, which would split its lineage. (2) The five classifier rules are applied in fixed order, first match wins, and the implicit-change rule is tested *before* the version-specific rule. So "in which version was sync.Map.Clear added" routes to change retrieval, and version_from/version_to may not be populated for implicit-change queries. (3) The classifier prompt includes a rendering of the documents currently in the graph, so document identity is resolved against the index, enabling exact-match payload filters. (4) Change interpretation is selected by doc_type: changelogs go to a release-note reader, documentation to a DeepDiff reader.

## Page 19

[PDF p. 19](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=19)

**Sections on this page:** Table 11; B.8 Prompts (legal variants); B.9 Worked End-to-End Examples (Path 1; Path 2 start)

### Summary
- Table 11 lists the five prompts:
  - Attribute extraction (indexing): file path + first 2,000 chars → {title, version, doc_type, category_hint, confidence}
  - Change interpretation (indexing): changelog text or diff JSON → list of {name, description}
  - Classification + parameters (query): question + document catalog → {query_type, document, version, version_from, version_to, category}
  - Answer generation: free-form answer
  - Judge: 1 or 0
- The legal corpus swaps three prompts. Versions are ISO dates, so extraction normalises date forms to YYYY-MM-DD. change_retrieval_explicit is redefined as "what changed between two dated versions" and needs both endpoints, because UK Acts have no changelogs. The generation and judge prompts are the same for both corpora.
- B.9: the classifier emits five labels that the router collapses onto three paths (version listing and both change classes go to the graph; both content classes go to the vector store). The traces are real items from the gpt-5.4-mini run.
- Path 1, version listing: "What is the latest numpy version you know of?" parses to version_listing, document = "numpy", all version fields null. The catalog has exactly one "numpy" entry (21 files mapped). A one-hop Cypher query over HAS_VERSION is ordered by an integer sort_key, and all 21 versions come back (2.0.0–2.4.0). Numeric sort keys (2.4.0 → 20400; 2.10.0 → 21000) avoid lexicographic errors. The answer is "2.4.0", judged correct, latency 1.58 s. Content-similarity retrieval cannot answer this reliably, because the answer is a property of the corpus.
- Path 2, implicit change: "In which Go version was the Map.Clear method added to the sync package?" parses to change_retrieval_implicit, document = "golang_sync", version fields null. Pinning a version would restrict retrieval to the model's own guess. The query is routed to GraphRetriever.retrieve_changes, which runs a full-text branch over Change nodes scoped to the document (continued on page 20).

### Key terms / numbers
- Sort key example: 2.4.0 → 20 400; 2.10.0 → 21 000

## Page 20

[PDF p. 20](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=20)

**Sections on this page:** Figure 4; B.9 Worked End-to-End Examples (Path 2 end; Path 3 start)

### Summary
- Figure 4, Path 1: the query "Which Node.js versions about Errors are you aware of?" is answered by traversing the Version nodes of the addressed document. A sibling document's versions are reachable but out of scope.
- Path 2 Cypher: a full-text query on `change_fulltext_idx` matches Change nodes linked by CHANGED_TO / CHANGED_FROM edges to their version pair, filtered by document and category, LIMIT 40. The document filter keeps this tractable, since unscoped, "Clear" and "Map" match thousands of Change nodes. The ≤40 candidates are re-ranked by cosine similarity of the question embedding to each "name – description" string, keeping the top 8; the semantic re-rank promotes Map.Clear over sibling Map methods.
- For the 1.22.0 → 1.23.0 pair, DeepDiff yields 193 entries (23.9 kB of JSON). One is dropped as noise and the rest are chunked into 5 pieces sent in parallel to the implicit-change prompt. The answer-bearing entries include "func (*Map) Clear … added in go1.23.0".
- The extractor creates one Change node for (*Map) Clear (change_type = implicit, source = file_diff), wired as (v:1.22.0)-[:CHANGED_TO]->(c)<-[:CHANGED_FROM]-(v:1.23.0). The version endpoints are structural, so the generator reads version_to off the edge. Answer: "added in Go 1.23.0", judged correct, latency 2.50 s. The ablation scores 27 points lower on implicit change.
- Path 3, version-specific content: "What is the default value of the dim_feedforward parameter in torch.nn.Transformer in PyTorch version 2.5?" parses to content_version_specific, document = "pytorch_transformer", version = "2.5", category = "pytorch". This is the same kind of identifier as Path 2, but here the version plays the opposite role. The version string is normalised to match the payload written at indexing.
- A hard Qdrant payload filter (must: version = "2.5", document = "pytorch_transformer", category = "pytorch", all exact MatchValue) is enforced by the store, not suggested to the ranker. Up to 15 chunks are retrieved by dense similarity under the filter. The top chunk is the class signature from transformer_25.md.

### Key terms / numbers
- Full-text candidates ≤40 → top 8 after semantic re-rank
- DeepDiff 1.22.0→1.23.0: 193 entries, 23.9 kB, 5 chunks

## Page 21

[PDF p. 21](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=21)

**Sections on this page:** Figure 5; Figure 6; B.9 Worked End-to-End Examples (Path 3 end; remaining labels); B.10 Models, Endpoints, and Versions (start)

### Summary
- Figure 5, Path 2, change retrieval: "What dependency was upgraded in Apache Spark 3.5.5?" The router bypasses vector search and reads the Change nodes attached to the addressed version. The document shown is illustrative and not in the released corpus.
- Figure 6, Path 3: "What is the stability level of the assert.partialDeepStrictEqual method in Node.js version 23.11.0?" The extracted version becomes a hard payload filter. The retrieved chunk says "1_2 - Release candidate" with score 0.92.
- Path 3, end: the top chunk shows `dim_feedforward=2048`. Six other versions (2.0–2.6) contain the same parameter list in the same prose; "the payload filter is the only thing keeping their chunks out of the context window". Answer: 2048, judged correct, latency 2.10 s. Figures 6 and 7 contrast this with flat retrieval, where two chunks from different versions tie at 0.92 with contradictory answers.
- content_retrieval uses the same vector path without the version condition (document and category filters still apply). change_retrieval_explicit uses the Path 2 graph path, but when the question names a version it takes an exact-edge branch with no ranking step. If a change query returns no Change nodes, the router falls back to vector retrieval, so the query degrades to naive-RAG behaviour rather than returning nothing.
- B.10: each backbone is a single substitution; one model serves classification, generation and both index-time extraction tasks. The judge is fixed at gpt-5.4, and embeddings are always text-embedding-3-small. Model IDs containing "/" go to OpenRouter, others to the OpenAI client. Structured output uses native JSON-schema decoding on OpenAI and tool-calling mode on OpenRouter (continued on page 22).

## Page 22

[PDF p. 22](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=22)

**Sections on this page:** Figure 7; Table 12; B.10 (continued); C Paired Change-Layer Effects; D Judge Audit Protocol (start)

### Summary
- Figure 7: a version-specific query under flat retrieval. Two versions of assert.partialDeepStrictEqual ("1_2 - Release candidate" and "1_0 - Early development") tie at 0.92 with contradictory answers. The authors call this "version conflation in its minimal form", since the similarity function is effectively version-invariant.
- Table 12, model per subtask: classification + parameters (LLM_MODEL_FAST), answer generation (LLM_MODEL_STANDARD), attribute extraction (LLM_MODEL_EXTRACT) and change interpretation (LLM_MODEL_CHANGE) all use the backbone. Scoring (LLM_MODEL_STRONG) is gpt-5.4, fixed, free-form, 1 token. Embeddings: text-embedding-3-small (1536-d, dense).
- API details: OpenRouter rejects json_object output unless "json" appears in the messages. The output cap is max_completion_tokens (OpenAI GPT-5.x) or max_tokens (OpenRouter). OpenRouter calls set provider.require_parameters = true and allow at most 10 requests in flight. Schema-constrained calls retry up to 3 times; embedding calls up to 8 times with exponential backoff.
- Infrastructure: Neo4j over Bolt (localhost:7687) and Qdrant over HTTP (localhost:6333) via docker-compose. Served by uvicorn with endpoints POST /query, POST /query/retrieve-only, POST /indexing/run, /indexing/add, GET /indexing/status and GET /health. Evaluation calls POST /query once per question.
- Appendix C: Table 16 gives per-backbone counts of implicit-change questions that the change layer fixes vs. regresses. It fixes far more than it breaks on every backbone.
- Appendix D: 306 software answers were hand-adjudicated against human-verified references, blind to verdict and system, with zero abstentions. The frame is 17,377 answers in four cells (judge verdict × NLI corroboration), oversampled where errors are likely and population-weighted. Targets were ±2 pp on false positives and ±5 pp on false negatives; achieved ±2.3 and ±4.8. Four verdicts were dropped because of a GraphRAG×qwen3-32b re-run.
- Cell B (judge rejects, NLI accepts) has the highest error rate, 57.9% [42.2, 72.1]. It is only 5.3% of rejected answers but contributes 3.1 of the 5.5 pp false-negative rate; the other 2.4 pp comes from cell D.

## Page 23

[PDF p. 23](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=23)

**Sections on this page:** Table 13; Table 14; D Judge Audit Protocol (end); E Dataset Construction and Examples; E.1 Software Corpus; E.2 Legal Corpus (start)

### Summary
- Table 13: gpt-5.4-nano and gpt-5.4-mini are served by OpenAI; mistralai/mistral-small-2603 and qwen/qwen3-32b by OpenRouter; the gpt-5.4 judge and text-embedding-3-small by OpenAI. Temperature is 0 everywhere (omitted for nano, which rejects the parameter); output is capped at 12,000 tokens.
- Table 14, versions (Python 3.12): Neo4j 5.x community; neo4j driver 6.1.0; Qdrant v1.17.0 with qdrant-client 1.17.1; openai 2.30.0; instructor 1.15.1; pydantic 2.12.5; deepdiff 9.0.0; pymupdf4llm 1.27.2.2 (PDF to Markdown); fastapi 0.135.3 / uvicorn 0.42.0.
- Audit end: false negatives are concentrated in a stratum NLI can identify in advance; false positives are not. Cell C (both metrics accept) has 0 errors in 63 verdicts. The audit sample, verdicts, coding rule, analysis script and NLI scores are released.
- E.1: the 882 software files are split into a documentation bucket and a changelog bucket. Explicit-change questions come only from changelogs, and implicit-change questions only from diffs between consecutive documentation versions. Sources are official project sites under permissive licences (BSD-3, MIT, Apache-2.0, PSF, CC BY 4.0, PostgreSQL, GPLv2 for Wireshark), recorded in LICENSES.md and SOURCES.md. There is no user-generated or private content, only contributor credits.
- E.2, legal corpus: versions are the distinct `RestrictStartDate` values within a Part, i.e. the *in-force* axis rather than publication date. Parts with fewer than three version dates are discarded. Parts outside 5–250 KB after Markdown conversion are dropped. Each Part is capped at four versions (oldest, newest, evenly spaced middles) so the Income Tax Act does not dominate. Both ordinary sections and schedule Parts are kept as retrieval units.
- Legal texts are Crown copyright from legislation.gov.uk under the Open Government Licence v3.0; the derived Markdown and QA pairs are released under the same terms.

### Key terms / numbers
- Legal version = distinct RestrictStartDate per Part (in-force axis); ≥3 dates; 5–250 KB; ≤4 versions per Part

## Page 24

[PDF p. 24](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=24)

**Sections on this page:** Table 15; Table 16; E.2 (end); E.3 Question Categories; E.4 Gold-Answer Audit

### Summary
- Table 15, hyper-parameters:
  - Chunking: lossless, line-based, fence-aware; min / soft-max / hard-max = 250 / 800 / 1024 characters.
  - Attribute extraction: prefix of 2,000 characters.
  - Change interpretation: changelog budget 6,000 characters; diff chunk budget 40 entries or 8,000 characters; noise filter drops whitespace-only lines and digit/punctuation-only edits.
  - Vector retrieval: 15 chunks, dense, under payload filter.
  - Graph retrieval: exact-edge cap 50; full-text candidates 40; 8 kept after semantic re-rank.
  - All LLM calls: temperature 0, no reasoning, max 12,000 output tokens, 3 schema retries.
- Table 16, implicit-change fixes vs. regressions: nano 35 vs. 3 (11.7×); mini 36 vs. 4 (9.0×); Mistral S4 52 vs. 9 (5.8×); qwen3-32b 28 vs. 7 (4.0×); total 151 vs. 23 (6.6×).
- Legislation text carries no personal data.
- E.3: both datasets use the same six-category taxonomy (definitions in Table 21). The two "not version-sensitive" categories are version-agnostic only in wording: each is generated from a single file, i.e. one version's text. The authors do not check that the answer holds in every version.
- E.4: a stratified sample of 120 items (10 per category per domain, fixed seed), labelled with a codebook (correct / wrong / ambiguous / unverifiable) in a tool that lists versions in order, counts search terms per version and diffs consecutive versions. The 40 implicit-change and version-listing items were doubly labelled; the other 80 were split.
- Results: 39 of 40 agreement (97.5%; Cohen's κ = 0.79, Gwet's AC1 = 0.97). 2 of 120 golds are wrong (1.7%, Wilson [0.5, 5.9]): 3.3% on software, 0.0% on legal. Both errors are implicit-change items with a wrong version order (a release candidate placed after the release; v1.32 named for a line already present in v1.31). Two more golds are partly correct, so 3.3% [1.3, 8.3] are wrong or partly correct. Reported accuracies use the original golds.

## Page 25

[PDF p. 25](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=25)

**Sections on this page:** Table 17; Table 18; Table 19; Table 20; E.4 (end); E.5 Generation Prompt Templates

### Summary
- Table 17, judge error rates over the software population:
  - False positive = 2.5% [0.2, 4.8]. Cell A (judge 1, NLI 0): 4,521 answers, 9 of 166 wrong (5.4%). Cell C (judge 1, NLI 1): 5,283 answers, 0 of 63 wrong.
  - False negative = 5.5% [0.8, 10.3]. Cell B (judge 0, NLI 1): 405 answers, 22 of 38 wrong (57.9%). Cell D (judge 0, NLI 0): 7,168 answers, 1 of 39 wrong (2.6%).
- Table 18, software projects. Documentation (313 files): Python, Node.js, Go, PyTorch, pandas, Kubernetes, ROS 2, NVIDIA TensorRT-LLM. Changelogs (569 files): Docker Compose, Docker Engine, Java JDK, MySQL, NumPy, pandas, PostgreSQL, SciPy, TensorFlow, Wireshark. pandas appears in both.
- Table 19, VersionQA-Legal, 5 UK Acts with 355 versions over 96 Parts: Income Tax (Earnings and Pensions) Act 2003 (137 files / 37 Parts); Equality Act 2010 (74 / 21); Finance Act 2003 (67 / 18); Data Protection Act 2018 (45 / 12); Localism Act 2011 (32 / 8).
- Table 20, questions per category (SW / LG; version-sensitive?): Content Retrieval 150 / 93 (no); Content Retrieval Complex 139 / 86 (no); Version-Specific 143 / 97 (yes); Version Listing 145 / 95 (yes); Explicit change 149 / 91 (yes); Implicit change 143 / 85 (yes). Totals 869 / 547.
- E.4, end: whether some file states the transition in words holds for 1 of 10 sampled software implicit-change items but 9 of 10 legal items, where an earlier version carries an annotation such as "inserted (1.10.2012)". Legal implicit-change items are implicit with respect to the version diff, not necessarily the indexed text.
- E.5: one fixed, author-written template per category, sharing a skeleton (Task, Constraints, few-shot example, JSON-only output, input). The input payload is one version's text for content types, the list of version dates for version listing, one pairwise diff for explicit change, and the full chain of consecutive transitions for implicit change.
- Three key constraints. (1) Nothing may be produced that is absent from the sources. (2) An implicit change must be localisable to exactly one transition; defaulting to the newest version is forbidden, and whitespace, renumbering and citation-reformatting diffs are excluded. (3) The two change templates are separated by question form (continued on page 26).

## Page 26

[PDF p. 26](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=26)

**Sections on this page:** Table 21; Figure 8; E.5 (end); E.6 Question and Answer Examples; E.7 Why the Legal Task Is Harder (start)

### Summary
- Table 21, category definitions:
  - Content Retrieval: version-agnostic question from one file.
  - Content Retrieval Complex: multi-step reasoning over several passages of the same file.
  - Version-Specific: names a version, and the answer reflects that version. With p = 0.3 the generator instead produces a feature-absence item over two versions.
  - Version Listing & Inquiry: latest, oldest, or count of versions, drawn from the changelog bucket.
  - Explicit change: grounded in one changelog page.
  - Implicit change: "in which version did a behavioural change first appear", grounded in a chain of up to six consecutive diffs.
- Figure 8 shows the TASK/CONSTRAINTS blocks for the three non-change legal categories. Content Retrieval must not reference a version or date. Version-Specific must name the act title and version date (e.g. "What did Section 7 of X say in the YYYY-MM-DD version?"). Version Listing must list all dates from the input. The software templates differ only in using project and release IDs instead of act titles and in-force dates.
- E.5, end: explicit-change questions name a version date and ask what differs; implicit-change questions name the change and ask when it first appears.
- E.6: examples are in Tables 22–23. Version-specific items include feature-absence items with gold "No information available."; 112 of 143 software items in that category are positive.
- Legal answers are long: the median gold is 281 characters and 437 of 547 exceed 120, so the judge accepts minor paraphrase. Both legal change categories come from the same diffs and differ only by question form; in software the split follows the changelog/documentation partition.
- E.7: legal is harder for three reasons. Statutory prose is dense and self-similar, with near-identical boilerplate across versions. There are no changelogs, so every change has to be recovered as a diff between two long texts. Amendments are micro-edits (a redefined term, an inserted subsection) inside much longer documents (continued on page 27).

## Page 27

[PDF p. 27](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=27)

**Sections on this page:** Figure 9; E.7 (end); E.8 A Worked Legal Amendment

### Summary
- Figure 9, legal change templates. Explicit: given a diff between two versions, ask about a documented amendment in the newer version's amendment notes, footnotes or commencement information (e.g. "inserted by 2020 c. 12 s. 5"), referencing the act title and at least one version date, preferably version_to. Implicit: given consecutive diffs, ask "in which version was X added/removed/changed" about a substantive change (at least one sentence) that first appears at exactly one transition. The answer names that transition's `to` date, and the generator must never default to the latest version. Trivial changes are skipped (whitespace, citation reformatting, footnote renumbering, S.I. number-only updates).
- E.8: Schedule 4, Part 1 of the Localism Act 2011 is kept at four version dates. Between 2012-11-22 (104.9 KB) and 2022-05-05 (106.0 KB), the enacted text differs only in paragraph 38(2). It is omitted in the later version, with the annotation "Sch. 4 para. 38(2) omitted (5.5.2022) by virtue of Local Government and Elections (Wales) Act…". Four of 351 non-empty lines change, an edit three orders of magnitude smaller than the document.
- Across all 259 consecutive legal version pairs: because of the four-version cap, retained neighbours are years apart and each pair aggregates many amendments. The median pair changes 21.4% of non-empty lines, and only 14 pairs change under 1%. 12 pairs (4.6%) differ in no enacted text, only in editorial "Valid from" markers.
- Amendment annotations are in the indexed text: legislation.gov.uk's TEXTUAL AMENDMENTS and COMMENCEMENT INFORMATION blocks survive Markdown conversion. 257 of 355 legal files contain at least one. In 161 of 259 consecutive pairs (62.2%), the newer version's added text states an amendment dated exactly that version's date (e.g. "S. 7(1)(ba) inserted (25.1.2023) by…"). Version-scoped vector search alone can therefore partly answer legal change questions.

### Key terms / numbers
- 259 consecutive legal pairs; median 21.4% of lines changed; 14 pairs <1%; 12 pairs (4.6%) only editorial
- 257/355 files have amendment annotations; 161/259 pairs (62.2%) self-date their amendment

## Page 28

[PDF p. 28](../01-stuhlmann-2026-versionrag/versionrag-v2.pdf#page=28)

**Sections on this page:** Table 22; Table 23 (E.6 examples)

### Summary
- Table 22, one verbatim example per category from VersionQA-Software:
  - Content: what happens if WaitGroup.Add makes the counter negative → "Add panics".
  - Complex: compare kind and minikube for running Kubernetes locally (kind requires Docker or Podman).
  - Version-specific: stability of async_hooks in Node.js 8.x → "1 - Experimental".
  - Version listing: oldest java_jdk version → "17".
  - Explicit change: dependency upgraded in Docker Compose 2.38.1 → compose-go bumped to v2.7.1.
  - Implicit change: Go version that added strings.Lines → 1.24.0.
- Table 23, one verbatim example per category from VersionQA-Legal:
  - Content: protected characteristics excluded from Part 6 Ch. 1 of the Equality Act 2010 → age, and marriage and civil partnership.
  - Complex: how ITEPA 2003 s.716(4) defines "the employment change" → same meaning as in Chapter 7 of Part 4 (s.275).
  - Version-specific: the general power of competence under s.1 of the Localism Act 2011 as in force on 15 Nov 2011.
  - Version listing: how many versions of Localism Act 2011 Part 6 → four.
  - Explicit change: what changed in Finance Act 2003 Sch. 15 para 11(2C) between the 2014-07-17 and 2025-03-19 versions → the reference to "6B" was omitted.
  - Implicit change: in which version of ITEPA 2003 Sch. 5 Part 7 was para 48(3) omitted → the version dated 2009-04-01.
- Legal version-specific questions are phrased as "as in force on <date>", and legal versions are identified by date.
