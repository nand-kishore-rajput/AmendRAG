# 05. SAT-Graph RAG: summary by page

Paper: [sat-graph-rag.pdf](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf) (22 pages) · Entry: [entry.md](../05-demartim-2025-sat-graph-rag/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=1)): Title and author block; Abstract; Keywords; 1 Introduction (begins)
- [Page 2](#page-2) ([PDF p. 2](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=2)): 1 Introduction (continued); 2 Related Work (begins)
- [Page 3](#page-3) ([PDF p. 3](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=3)): 2 Related Work (continued, incl. "Summary" paragraph); 3 The Proposed Framework (begins); 3.1 Design Rationale: From Entity-Centric to Structural-Temporal RAG (begins)
- [Page 4](#page-4) ([PDF p. 4](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=4)): 3.1 Design Rationale (continued); 3.2 Ontological Foundation and Graph Construction (begins)
- [Page 5](#page-5) ([PDF p. 5](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=5)): 3.2 Ontological Foundation and Graph Construction (continued); 3.3 Graph Construction: From Text to a Structured Knowledge Graph (begins); Figure 1
- [Page 6](#page-6) ([PDF p. 6](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=6)): 3.3 Graph Construction (continued); Figure 2
- [Page 7](#page-7) ([PDF p. 7](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=7)): 3.3 Graph Construction (end); Figures 3–4; 3.4 Temporal Versions as Aggregations, Not Compositions (begins)
- [Page 8](#page-8) ([PDF p. 8](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=8)): 3.4 Temporal Versions as Aggregations, Not Compositions (continued); Figures 5–6
- [Page 9](#page-9) ([PDF p. 9](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=9)): 3.5 Modeling Causality and Metadata as Retrievable Units; 3.5.1 Normative Events as Actions; Figure 7; footnote 1
- [Page 10](#page-10) ([PDF p. 10](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=10)): 3.5.2 Metadata as Text Units for Multi-Aspect Retrieval; Figure 8; 3.6 Structure-Aware Retrieval via Curated Communities (begins)
- [Page 11](#page-11) ([PDF p. 11](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=11)): 3.6 Structure-Aware Retrieval via Curated Communities (continued); Figure 9; 4 Case Study: Modeling and Querying Legal Evolution (begins)
- [Page 12](#page-12) ([PDF p. 12](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=12)): Figure 10; 4.1 Dataset and Conceptual Architecture
- [Page 13](#page-13) ([PDF p. 13](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=13)): 4.1 Dataset and Conceptual Architecture (end); 4.2 Modeling a Legislative Amendment: The Case of Article 6; Figure 11
- [Page 14](#page-14) ([PDF p. 14](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=14)): 4.2 (end); 4.3 Qualitative Evaluation: Answering Complex Temporal Queries; Query Pattern 1: Point-in-Time Retrieval (Generic Strategy) (begins)
- [Page 15](#page-15) ([PDF p. 15](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=15)): 4.3 Query Pattern 1 (continued, incl. Exemplary Answer and Robustness notes); Query Pattern 2: Hierarchical Impact Analysis (begins)
- [Page 16](#page-16) ([PDF p. 16](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=16)): Query Pattern 2: Hierarchical Impact Analysis (continued, incl. Exemplary Output); Query Pattern 3: Provenance and Causal-Lineage Reconstruction (begins)
- [Page 17](#page-17) ([PDF p. 17](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=17)): Query Pattern 3 (continued: steps, Note on Planner Flexibility, Exemplary Output)
- [Page 18](#page-18) ([PDF p. 18](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=18)): 4.4 A unified execution strategy (incl. Operational Defaults and Disclosures; Benefits)
- [Page 19](#page-19) ([PDF p. 19](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=19)): 5 Discussion (Scalability and Maintenance; Dependence on Upstream Data Quality; Scope, Adaptability, and Generalization; Evaluation and Metrics, begins)
- [Page 20](#page-20) ([PDF p. 20](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=20)): 5 Discussion (Evaluation and Metrics, continued; Implications for Legal Practice and Ethical Considerations); 6 Conclusion (begins)
- [Page 21](#page-21) ([PDF p. 21](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=21)): 6 Conclusion (continued); Future Work; References (begins, [1]–[4])
- [Page 22](#page-22) ([PDF p. 22](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=22)): References (continued, [5]–[17])

## Page 1

[PDF p. 1](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=1)

**Sections on this page:** Title and author block; Abstract; Keywords; 1 Introduction (begins)

### Summary
- Title: "An Ontology-Driven Graph RAG for Legal Norms: A Structural, Temporal, and Deterministic Approach", by Hudson de Martim (Federal Senate of Brazil); arXiv:2505.00039v5 [cs.CL], 11 Sep 2025.
- Problem stated in the abstract: flat-text RAG cannot see the hierarchical, diachronic and causal structure of law, so it gives anachronistic and unreliable answers.
- Proposes the Structure-Aware Temporal Graph RAG (SAT-Graph RAG). It is an ontology-driven framework based on an LRMoo-inspired model that separates abstract legal Works from their versioned Expressions.
- Temporal states are modelled as aggregations that reuse the versioned expressions (CTVs) of unchanged components. Legislative events are reified as first-class `Action` nodes, which makes causality queryable.
- A planner-guided query strategy applies explicit policies to deterministically handle (i) point-in-time retrieval, (ii) hierarchical impact analysis and (iii) auditable provenance reconstruction.
- A case study on the Brazilian Constitution is claimed to show a verifiable, temporally correct substrate for LLMs that "drastically" reduces factual-error risk.
- Introduction: legal norms have a formal hierarchy (titles, chapters, articles), dense cross-references and diachronic evolution (amendments, repeals, consolidations). A "temporally-naïve" system cannot deterministically retrieve the version valid on a historical date. Following [2], the paper argues that a formal component-level versioning model is a prerequisite.

### Key terms / numbers
- SAT-Graph RAG = Structure-Aware Temporal Graph RAG
- CTV = Component Temporal Version (versioned expression)
- Keywords: Graph RAG, Legal Knowledge Graphs, Temporal Modeling, Provenance Reconstruction, Computational Law, Legal Ontology, Deterministic Retrieval, LRMoo

## Page 2

[PDF p. 2](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=2)

**Sections on this page:** 1 Introduction (continued); 2 Related Work (begins)

### Summary
- The approach departs from standard Graph RAG [3]: it uses the curated, intrinsic hierarchy of legal norms as the community structure instead of algorithmic community detection.
- It lists four contributions of the LRMoo-inspired knowledge graph [4]:
  - a multi-layered representation (building on [2]) separating abstract Works from versioned, time-stamped Expressions;
  - an aggregation model for propagating changes hierarchically that reuses unchanged versioned components;
  - reification of legislative events as first-class retrievable entities;
  - multi-aspect retrieval that textualises structured metadata and events.
- Two facets are named. "Structure-Aware Graph RAG" uses the document's own hierarchy as the graph backbone, while standard Graph RAG derives a semantic hierarchy from content. "Temporal Graph RAG" models the diachronic evolution of those structural components. SAT-Graph RAG integrates both.
- Paper roadmap: Sec. 2 related work, Sec. 3 framework, Sec. 4 Brazilian Constitution case study with *qualitative* evaluation, Sec. 5 discussion/limitations, Sec. 6 conclusion and future work.
- Related Work: original RAG [1] couples parametric LMs with a retriever, which gives provenance and updateability. Graph RAG [3] builds an intermediate KG for corpus-level sensemaking.
- In legal RAG, LegalBench-RAG [5] shows retrieval is a critical bottleneck. Structure-enriched retrieval (graphs of articles and links) improves statutory article retrieval and legal QA [6, 7, 8].
- The KG literature has turned towards Temporal Knowledge Graphs (TKGs); the text continues on the next page.

## Page 3

[PDF p. 3](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=3)

**Sections on this page:** 2 Related Work (continued, incl. "Summary" paragraph); 3 The Proposed Framework (begins); 3.1 Design Rationale: From Entity-Centric to Structural-Temporal RAG (begins)

### Summary
- TKG surveys [9] note robust representation techniques but gaps in evaluation and datasets. Reviews [10] find little work that integrates the hierarchical and cross-referential structure of normative texts with secure retrieval of provenance and historical versions.
- Legislative standards such as Akoma Ntoso [11] show that representing legislation involves hierarchy, cross-references, amendments and conditional versions, which needs a KG with explicit temporal and hierarchical support [12].
- Three gaps are identified:
  - (i) legal RAG treats documents as flat chunks and rarely uses the normative hierarchy;
  - (ii) TKG work focuses on representation and link prediction, and rarely combines normative evolution with RAG at scale and with provenance;
  - (iii) there are no benchmarks or datasets that combine legal retrieval with temporal and hierarchical requirements [5, 13, 9].
- The proposed "Graph RAG for Legal Norms" responds with:
  - (a) an LRMoo-inspired ontology for hierarchy and versioning;
  - (b) deterministic, temporally aware retrieval with auditable provenance (example: "what was the applicable text on 2018-05-01?");
  - (c) local (article-level) and global (corpus-level) analysis through structure-aware aggregation.
- It directly targets gaps (i) and (ii). For gap (iii) it only "lays the groundwork" by proposing evaluation tasks.
- The work is positioned within hybrid KG + RAG + vector pipelines [14], tailored to the granularity and temporality of legislation.
- Sec. 3 / 3.1 opening: standard Graph RAG is entity-centric [3]. Named entities and concepts become nodes, and co-occurrences or inferred relations become edges.

## Page 4

[PDF p. 4](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=4)

**Sections on this page:** 3.1 Design Rationale (continued); 3.2 Ontological Foundation and Graph Construction (begins)

### Summary
- The entity-centric model is "blind" to the document's formal hierarchy. For law this matters because a provision's position within a chapter or title defines its scope and meaning.
- NER targets proper nouns, which are sparse in impersonal statutory text. Law's semantics live in legal concepts ("administrative act", "due process") that NER misses, so an entity-extraction graph would be sparse and impoverished. The author therefore moves to a top-down, structure-based model.
- Structural perspective: hierarchical components (Titles, Chapters, Articles, Items) become nodes, and parent-child relations are the primary edges.
- Temporal perspective: each version of a structural component over time becomes a distinct addressable node, by separating abstract components from time-stamped Temporal Versions (CTVs). Combining both gives SAT-Graph RAG.
- Sec. 3.2: the model is grounded in IFLA LRMoo [4]. LRMoo is preferred over Akoma Ntoso [11], which keeps the FRBR/LRM layers (Work, Expression, Manifestation) mainly as metadata identifiers in its `<meta>` block. Here they become first-class ontological entities that form traversable version chains, following [2].
- The first two of four node types are defined:
  1. **Norm (as a Work):** the abstract legal norm (e.g., the 1988 Brazilian Federal Constitution), corresponding to LRMoo F1 Work.
  2. **Component (as a Component Work):** an abstract hierarchical element (title, chapter, article) whose identity persists as its text evolves.

### Key terms / numbers
- LRMoo F1 Work: Norm
- Component Work: part of a Norm with stable identity

## Page 5

[PDF p. 5](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=5)

**Sections on this page:** 3.2 Ontological Foundation and Graph Construction (continued); 3.3 Graph Construction: From Text to a Structured Knowledge Graph (begins); Figure 1

### Summary
- Node types 3 and 4:
  3. **Temporal Version (TV / CTV):** a language-agnostic "temporal snapshot" of a Norm or Component at a point in time (LRMoo F2 Expression). A CTV is the TV of a Component.
  4. **Language Version (LV / CLV):** the concrete text of a TV in a particular language (e.g., Portuguese text of the 1988-10-05 version of an article). A CLV is the LV of a CTV. It is also an F2 Expression derived from one TV.
- The layers model the "what" (Norm/Component), the "when" (TV) and the "how" (LV text). Monolingual examples merge TV + LV into a single "Version".
- Sec. 3.3: construction starts with structure-aware **semantic segmentation** rather than naive chunking. Raw legal text is parsed into segments matching hierarchical elements (titles, chapters, articles, paragraphs), using a specialised parser or a fine-tuned LLM, "ideally followed by human review".
- Figure 1 shows Art. 12 of the 1988 Brazilian Constitution annotated with component types: Título (Title) > Capítulo (Chapter) > Artigo (Article) > Caput > Inciso (Item) > Alínea (Subitem).
- Segmentation also extracts the abstract entities: one Norm (Work) node and many Component (Work) nodes per norm, which form the backbone (Figure 2).
- Linking a text chunk directly to a timeless Component (Work) is called conceptually flawed; the argument continues on the next page.

## Page 6

[PDF p. 6](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=6)

**Sections on this page:** 3.3 Graph Construction (continued); Figure 2

### Summary
- Figure 2 shows hierarchical segmentation of part of the 1988 Brazilian Constitution (Preamble, Títulos I–II, Capítulo I, Art. 5 and its incisos I–VII). The Norm (Work) is in green and the Components are in blue.
- A direct chunk-to-Component link would miss diachrony: the abstract Component is permanent, but its wording changes with each amendment and can exist in several languages.
- For each Component and each moment its text was enacted or amended, the model creates (1) a CTV node for the semantic content on that date and (2) a CLV node for the wording in a given language.
- The text chunk, called a **Text Unit**, attaches only to the most specific layer, the Language Version node. Every retrievable piece of content is therefore tied to a semantic state (CTV) and a linguistic expression (CLV) (Figure 3). The paper calls the result a verifiable point-in-time "ground truth".
- Multilingual example: adding an official English translation of an existing temporal version leaves Norm, Component and TV/CTV nodes untouched. It only adds a new English LV for the norm and English CLVs per component, linked to the existing CTVs, with the English Text Units on those CLVs (Figure 4).

### Key terms / numbers
- Text Unit: the retrievable text chunk, linked exclusively to a Language Version (CLV)

## Page 7

[PDF p. 7](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=7)

**Sections on this page:** 3.3 Graph Construction (end); Figures 3–4; 3.4 Temporal Versions as Aggregations, Not Compositions (begins)

### Summary
- Figure 3 shows the multi-layer chain. The Norm `urn:lex:br:federal:constituicao:1988-10-05;1988` has Components tit2 > tit2_cap2 > art6 > art6_cpt (caput). Each has a 1988-10-05 CTV (e.g., `…@1988-10-05!art6`), a Portuguese CLV (e.g., `…@1988-10-05~texto;pt!art6`) and a linked Text Unit.
- Figure 4 shows the same structure with both Portuguese (`~texto;pt`) and English (`~texto;en`) CLVs hanging off a single CTV for tit2 and tit2_cap2.
- The separation lets the graph scale to many languages without duplicating structural information.
- Sec. 3.4: when one component is amended on a date, a new CTV is created for it. The change must propagate to its ancestors, up to the Norm, to represent the new consolidated state on that date.
- The naive alternative, **Composition**, would build a new parent CTV from newly created CTVs for *all* children, including unchanged ones. The paper calls this highly inefficient (continued on the next page).

### Key terms / numbers
- Identifier pattern: `urn:lex:br:federal:constituicao:1988-10-05;1988!art6` (component), `…@<date>!<component>` (CTV), `…@<date>~texto;<lang>!<component>` (CLV)

## Page 8

[PDF p. 8](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=8)

**Sections on this page:** 3.4 Temporal Versions as Aggregations, Not Compositions (continued); Figures 5–6

### Summary
- Composition creates redundant data and hides which components actually changed.
- **Aggregation** instead: a new parent CTV on date D_n aggregates the *most recent available* CTV of each child. It points to the new CTV of the amended child and reuses the older CTVs of unchanged children.
- Figure 5 shows Title II (tit2) CTVs on 1988-10-05, 1993-09-14 and 1994-06-07, built from chapter CTVs. Only changed chapters get new CTVs (cap4 on 1993-09-14; cap3 and cap4 on 1994-06-07). For example, the 1988-10-05 CTV of tit2_cap2 is reused in the 1993-09-14 CTV of tit2.
- A child CTV is not owned by a single parent version and can be reused by several parent versions over time (Figure 6).
- The paper says this mechanism is critical for RAG because it allows deterministic reconstruction of the full, correct text of any provision on a given date by retrieving the right aggregation of child versions.
- Figure 6 is an abstract diagram with orange aggregation edges: the v2 CTV of c1 aggregates the new v2 CTV of C2 and reuses the existing v1 CTV of unchanged C3.

### Key terms / numbers
- Aggregation (reuse unchanged child CTVs) vs Composition (re-create all child CTVs)
- Example dates in Fig. 5: 1988-10-05, 1993-09-14, 1994-06-07

## Page 9

[PDF p. 9](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=9)

**Sections on this page:** 3.5 Modeling Causality and Metadata as Retrievable Units; 3.5.1 Normative Events as Actions; Figure 7; footnote 1

### Summary
- Sec. 3.5 adds retrievable Text Units for two further kinds of information: normative events and structured metadata.
- A legislative event drives each TV's creation and termination. An **Action** node is created for each granular change (grounded in event-centric legal ontologies [2, 15]). It represents a command from a normative instrument: amendment, repeal or original enactment.
- An Action links (1) the source provision that dictates the change, (2) the TV it terminates, if any, and (3) the new TV it creates.
- Figure 7 shows the Action commanded by the caput of Art. 1 of Constitutional Amendment 26 (EC 26, 14/02/2000). It terminates the original 1988-10-05 CTV of Art. 6's caput and produces the new 2000-02-14 CTV. Edges are labelled "terminated the validity of" / "validity terminated by" and "produced" / "was produced by".
- Each Action also gets a descriptive natural-language Text Unit. Example: CA 26 of 14 Feb 2000, via Art. 1 caput, gave new wording to Art. 6 caput. The original 1988-10-05 version's validity ended on 2000-02-14, and a new version took effect from 2000-02-15 with text listing education, health, work, housing, leisure, security, social security, protection of motherhood and childhood, and assistance to the destitute.
- Embedding this Text Unit makes the event itself semantically searchable, so the system can answer questions about the law's history and the acts that caused changes.
- Footnote 1: the link structure depends on the action type. An amendment connects the instrument, the old CTV and the new CTV. An original enactment has no prior version and no separate instrument; it only produces the initial CTVs of a new norm and its components.

### Key terms / numbers
- Action: reified legislative event (amendment, repeal, original enactment)
- Example dates: termination 2000-02-14; new version effective 2000-02-15 (in the Text Unit); new CTV labelled 2000-02-14

## Page 10

[PDF p. 10](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=10)

**Sections on this page:** 3.5.2 Metadata as Text Units for Multi-Aspect Retrieval; Figure 8; 3.6 Structure-Aware Retrieval via Curated Communities (begins)

### Summary
- Metadata such as publication date, alternative titles and relationships to other laws (succession, correlation) is usually stored in structured form and is invisible to text retrieval. It is converted into natural-language **Metadata Text Units**.
- For each Norm, Component or TV, separate Text Units are generated for each structured property or "informative relationship". Unlike a versioning Action, an informative relationship links distinct entities and does not create a new version.
- Examples: "The 1967 Constitution of Brazil succeeded the 1946 Constitution of the United States of Brazil." (succession ends the former Work as a whole and creates no new version) and "The 1988 Constitution of Brazil was published on October 5, 1988."
- This applies multi-aspect embeddings [16]: one vector for content, one per causal Action, and several for metadata and relationships. Users can then find a law by its content, properties or connections.
- Figure 8 shows Text Units coming from Language Versions (content) and from Norm, Component, TV and Action nodes (metadata and relationships).
- Sec. 3.6: instead of Graph RAG's algorithmic community detection, two curated communities are used. The first is **Internal Hierarchy (Structural Communities)**: each grouping component (e.g., a Title) is a community containing all its descendants. The second, External Thematic Classification, starts at the bottom of the page.

### Key terms / numbers
- Metadata Text Unit; informative relationship (vs versioning Action); multi-aspect embeddings

## Page 11

[PDF p. 11](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=11)

**Sections on this page:** 3.6 Structure-Aware Retrieval via Curated Communities (continued); Figure 9; 4 Case Study: Modeling and Querying Legal Evolution (begins)

### Summary
- **External Thematic Classification (Topical Communities):** human-curated taxonomies or thesauri (e.g., "Social Security", "Environmental Law") become high-level **Theme** nodes. Each has a Text Unit with a human-authored topic description and links to relevant Norm and Component nodes, forming cross-document communities (Figure 9; Themes in orange).
- Scoped retrieval: the user picks an entry point (Theme, Norm, Component or a specific Temporal Version). The system traverses from it to collect all Text Units of the node and its descendants, then runs vector search only over that pre-filtered subset (Figure 10).
- The paper says this turns flat search into "semantic navigation" and claims it is more efficient and more precise, because search is constrained a priori to a relevant subgraph.
- Sec. 4: the case study is the Brazilian Federal Constitution of 1988, with "over one hundred amendments" since enactment, chosen as a stress test.
- Three capabilities are to be shown: deterministic point-in-time retrieval, hierarchical impact analysis and auditable provenance reconstruction. The paper claims these are "inherently unattainable" for flat RAG.

### Key terms / numbers
- Theme node: curated topical community with descriptive Text Unit
- Brazilian Constitution 1988: >100 amendments

## Page 12

[PDF p. 12](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=12)

**Sections on this page:** Figure 10; 4.1 Dataset and Conceptual Architecture

### Summary
- Figure 10 illustrates choosing a scope (Theme, Norm, Component or Version) and retrieving the Text Units or vectors beneath it.
- Data: official texts of the 1988 Brazilian Federal Constitution and all Constitutional Amendments enacted as of early 2024. They "would" be preprocessed into structure-aware segments. The architecture is described in conditional terms ("potential implementation", "could be").
- Component 1, the relational-vector knowledge store: e.g., Oracle Database 23ai. Theme, Norm_Component, Temporal Version, Language Version and Action are tables. Relationships use auxiliary tables and foreign keys. The Text Unit table has a vector column, so no dedicated property-graph engine is needed.
- Component 2, the embedding model: e.g., Qwen3 Embedding, chosen for multilingual performance and self-hosting (privacy and control).
- Component 3, the generation LLM: e.g., Google Gemini 1.5 Flash, chosen for long context and efficiency.
- The framework is said to be tool-agnostic. Alternatives named: graph DBs (Neo4j), vector stores (Pinecone, FAISS) and other LLMs.

### Key terms / numbers
- Corpus: 1988 Constitution + amendments up to early 2024
- Candidate stack: Oracle Database 23ai, Qwen3 Embedding, Gemini 1.5 Flash

## Page 13

[PDF p. 13](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=13)

**Sections on this page:** 4.1 Dataset and Conceptual Architecture (end); 4.2 Modeling a Legislative Amendment: The Case of Article 6; Figure 11

### Summary
- Population would use a semi-automated pipeline over the official **multi-temporal compiled version** of the Constitution and its amendments, applying the segmentation rules of Sec. 3.2. Events in each amendment become Action nodes linking source provisions to the target components.
- Sec. 4.2 focuses on the caput of Art. 6 (social rights), which has been amended several times.
- Figure 11 is a table of events and content: the original 1988 text, then CA 26 of 14/02/2000 (adds "a moradia", housing), CA 64 of 04/02/2010 (adds "a alimentação", food) and CA 90 of 15/09/2015 (adds "o transporte", transport).
- Modelling of CA 26:
  - an Action node with a descriptive Text Unit is created;
  - the Action terminates the validity of the original 1988-10-05 CTV of Art. 6 caput;
  - it produces a new 2000-02-14 CTV;
  - a new CLV holds the updated text in its Text Unit;
  - new TVs propagate up to Chapter, Title, etc., reusing unchanged sibling versions (aggregation, Sec. 3.4).
- The paper says the graph "would contain" a deterministic, fully traceable record linking cause (Action) to effect (termination of one state and creation of another).

### Key terms / numbers
- Art. 6 amendments: CA 26/2000 (housing), CA 64/2010 (food), CA 90/2015 (transport)

## Page 14

[PDF p. 14](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=14)

**Sections on this page:** 4.2 (end); 4.3 Qualitative Evaluation: Answering Complex Temporal Queries; Query Pattern 1: Point-in-Time Retrieval (Generic Strategy) (begins)

### Summary
- Evaluation is explicitly **qualitative**. It contrasts the *designed behaviour* of the system with a "standard RAG" baseline: a flat index of chunks from the *current* Constitution, with no diachronic model.
- Query Pattern 1 example: "What were the social rights listed in Article 6 of the Brazilian Constitution in 1999?"
- Baseline behaviour (argued, not measured): it retrieves the current, most similar text. Even if amending acts are indexed, retrieval ignores validity intervals, so the LLM would give anachronistic answers (e.g., including housing or food, which were added later).
- SAT-Graph RAG plan, step 1 (query planning): a schema-aware LLM planner extracts:
  - the structural target, mapped to a canonical ComponentID (e.g., `urn:lex:br:federal:constituicao:1988-10-05;1988!art6`) with alias handling;
  - the temporal scope: "in 1999" means t ∈ [1999-01-01, 1999-12-31], an interval rather than an arbitrary cutoff; if no date is given, t = now();
  - optional language and format constraints (e.g., caput vs. full list of items).
- Step 2 (temporal scoping via graph traversal) is the core deterministic step. From the ComponentID it traverses down to gather the component and all text-bearing descendants (Art. 6, its caput, items…); continued on the next page.

### Key terms / numbers
- Baseline = flat RAG over current text
- Default temporal scope when unspecified: t = now()

## Page 15

[PDF p. 15](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=15)

**Sections on this page:** 4.3 Query Pattern 1 (continued, incl. Exemplary Answer and Robustness notes); Query Pattern 2: Hierarchical Impact Analysis (begins)

### Summary
- Step 2 (continued): for each target component, walk its CTV chain and select versions with `tv.valid_start ≤ t < coalesce(tv.valid_end, +∞)`. If several CTVs fall within the interval, the temporal-resolution policy **SnapshotLast** (default) picks t* = sup{t ∈ [t1, t2]} and returns the CTV valid at t*. The policy is disclosed with the answer. Aggregation (Sec. 3.4) gives a single canonical representation for any component at any time.
- Step 3: retrieve the CLVs of the valid CTVs in the requested language, then the relevant Text Units.
- Step 4 (fact-grounded generation): for enumerations the LLM produces copy-based (extractive) answers that keep the original list, with citations to the CTV/CLV. It may optionally expose the Action that created or terminated the version.
- Exemplary answer for 1999: education, health, work, leisure, security, social security, protection of motherhood and childhood, assistance to the destitute [cited from the CTV valid in 1999].
- Robustness notes: the strategy supports (i) intervals t ∈ [t1, t2], (ii) the distinction between promulgation and validity dates, (iii) multilingual retrieval with fallback policies and (iv) any scope by changing the entry node (item up to Chapter or Title, or a Theme such as 'Social Security'). Current-law queries default to the present date.
- Query Pattern 2 example: "Provide a summary of all textual changes made to the components within Chapter II ('On Social Rights') … after the year 2010."
- Baseline is called "fundamentally incapable": it cannot even identify which provisions belong to Chapter II. The SAT-Graph process is deterministic and treats the hierarchy as a queryable structure (steps on the next page).

### Key terms / numbers
- Validity condition: tv.valid_start ≤ t < coalesce(tv.valid_end, +∞)
- SnapshotLast: t* = sup{t ∈ [t1, t2]}

## Page 16

[PDF p. 16](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=16)

**Sections on this page:** Query Pattern 2: Hierarchical Impact Analysis (continued, incl. Exemplary Output); Query Pattern 3: Provenance and Causal-Lineage Reconstruction (begins)

### Summary
- QP2 steps:
  1. Scope identification and policy selection. The planner identifies the Chapter II Component and the window "after 2010", and picks a **scope-membership policy** to handle structural reorganisation. The default is "snapshot-anchored" (components in Chapter II at the start of the window). Alternatives are action-time and lifetime. The chosen policy is always disclosed.
  2. Descendant retrieval: traverse down from Chapter II to the components that satisfy the policy (e.g., Art. 6, Art. 7).
  3. Causal event aggregation: gather all Action nodes that acted on those components' CTVs within the window.
  4. Hierarchical summary: aggregate the Actions' descriptive Text Units. The LLM groups changes by component and adds a timeline of impact dates.
- Illustrative output, Chapter II (2010–2019): Art. 6 caput had 2 amendments (CA 64/2010 added "food"; CA 90/2015 added "transportation"). Art. 7 had 1 (CA 72/2013 extended domestic workers' rights). Chapter-level impact dates: {2010-02-04, 2013-04-02, 2015-09-15}.
- QP3 example: "Trace the full legislative lineage that introduced the term 'food' in Article 6 …"
- Baseline is "provenance-naïve": it may find fragments but cannot attribute the change to an instrument or order the edits. Provenance requires linking text spans across versions to discrete Actions.
- Because both a structural target ("Article 6") and a textual target ("food") are given, the planner picks a **structure-first** strategy.

### Key terms / numbers
- Scope-membership policies: snapshot-anchored (default), action-time, lifetime
- Impact dates: 2010-02-04, 2013-04-02, 2015-09-15

## Page 17

[PDF p. 17](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=17)

**Sections on this page:** Query Pattern 3 (continued: steps, Note on Planner Flexibility, Exemplary Output)

### Summary
- QP3 steps:
  1. Constraint extraction: the structural target (ComponentID for Art. 6) and the textual target ("food"), without fixing an execution order yet.
  2. Hierarchical scope resolution: the component plus its whole descendant subtree (caput, paragraphs, items).
  3. Constrained span location: lexical and semantic search for "food" only within the version history of the in-scope components.
  4. Causal Action identification: for each span, find the Action that created the CTV containing it.
  5. Causal chain assembly: follow Actions backwards in time for that component, building an ordered, deterministic DAG.
  6. Provenance report: the ordered Actions plus before/after snippets go to the LLM, which writes a chronological narrative with citations and a machine-readable annex.
- Planner flexibility: without a structural constraint (e.g., "lineage of 'food' in social rights"), the planner switches to **span-first**. It searches the whole corpus first (unconstrained step 3), then runs steps 4–6 per location.
- Abridged example output for "food" in the Art. 6 caput:
  - pre-state valid until 2010-02-03, last changed by CA 26/2000 (source CTV `…2000-02-14!art6_cpt`);
  - causal event: Action from CA 64/2010, effective 2010-02-04, which inserted "food";
  - post-state valid from 2010-02-04 (CTV `…2010-02-04!art6_cpt`);
  - causal chain: [Action(CA 26/2000)] → [Action(CA 64/2010)]; match confidence "Exact (1.0)"; full JSON annex.
- Claim: explicit causality, explicit versioning and strategy selection give deterministic, auditable provenance reports that baseline RAG cannot reliably produce.

### Key terms / numbers
- Strategies: structure-first vs span-first
- Match Confidence: Exact (1.0), illustrative

## Page 18

[PDF p. 18](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=18)

**Sections on this page:** 4.4 A unified execution strategy (incl. Operational Defaults and Disclosures; Benefits)

### Summary
- One planner-guided pipeline, deterministic and configurable, with eight composable steps:
  1. canonicalisation of structural, temporal and textual constraints;
  2. scope resolution over the hierarchy with a declared membership policy;
  3. strategy selection (structure-first / span-first / time-first);
  4. deterministic CTV selection under a temporal policy (e.g., SnapshotLast);
  5. scoped retrieval of Text Units (structural and temporal filters, then vector/lexical ranking);
  6. causal aggregation of Actions and their Text Units;
  7. provenance chain assembly (DAG of Actions);
  8. fact-grounded generation with policy disclosure and a JSON annex holding the provenance trace and confidence scores.
- Step sequences per pattern: point-in-time uses 1, 2, 3, 4, 5, 8; hierarchical impact uses 1, 2, 3, 6, 5, 8; provenance uses 1, 2, 3, 5, 6, 7, 8.
- The planner records the chosen policies (membership, temporal, retrieval k, etc.) with every response for auditability and reproducibility.
- Operational defaults a reference implementation "should" report. Examples: embedding model and dimension (Qwen-3, 256 dims), similarity and depth (cosine, k = 8), and temporal policy (SnapshotLast). Answers must state the policies used and attach a JSON provenance annex when Actions are involved.
- Benefits claimed: deterministic point-in-time answers, scalable hierarchical aggregation and auditable provenance from one pipeline, extensible to other jurisdictions and corpora.

### Key terms / numbers
- Example defaults: Qwen-3 embeddings (256-d), cosine similarity, k = 8, SnapshotLast

## Page 19

[PDF p. 19](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=19)

**Sections on this page:** 5 Discussion (Scalability and Maintenance; Dependence on Upstream Data Quality; Scope, Adaptability, and Generalization; Evaluation and Metrics, begins)

### Summary
- The paper says the query patterns "demonstrate" a more capable, deterministic substrate than flat RAG. Explicit policies (SnapshotLast, snapshot-anchored membership) make outputs reproducible, explainable and traceable, which it presents as a contribution to explainable legal AI [17].
- Scalability and maintenance: national-scale use needs significant engineering and governance. Suggested strategies are automated ingestion with human-in-the-loop validation, precomputed indexes, materialised common snapshots and incremental processing of new legislation. The paper frames this as a deliberate trade-off of curation and storage cost for determinism.
- Upstream data quality: determinism makes upstream errors more visible. Wrong validity intervals or Action metadata cause systematically wrong retrievals. Suggested mitigations are multi-source corroboration, confidence scores and validation/rollback workflows.
- Scope: the model suits statutory corpora with explicit, canonical hierarchy and amendment actions.
  - Case law would need citation graphs, judicial hierarchies and doctrinal drift.
  - Contracts and regulations may need bespoke segmentation rules.
  - Outside law, commercial contracts (amendments and restatements) and technical documentation (releases, API changes) are named as good fits.
- Evaluation: rigorous quantitative validation needs a dedicated benchmark, which the paper calls a notable gap. It proposes a ground-truth testbed of curated query-answer pairs over a corpus with complex amendment history, plus metrics (listed on the next page).

## Page 20

[PDF p. 20](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=20)

**Sections on this page:** 5 Discussion (Evaluation and Metrics, continued; Implications for Legal Practice and Ethical Considerations); 6 Conclusion (begins)

### Summary
- Proposed metrics. None are measured in the paper.
  - QP1: **Temporal Precision** (fraction of retrieved CTVs actually valid for the target date or interval) and **Temporal Recall** (fraction of ground-truth relevant CTVs retrieved).
  - QP2: **Action-Attribution Accuracy** (F1 for identifying all Actions on in-scope CTVs within the window) and **Summary Completeness** (% of ground-truth changes in the summary).
  - QP3: **Causal-Chain Completeness** (% of the ground-truth Action sequence correctly reconstructed).
  - User-centred measures: user studies on time-to-answer reduction and perceived trustworthiness and auditability.
- The author calls for a public annotated benchmark to enable reproducible comparison of temporally aware legal retrieval systems.
- Practice and ethics: outputs are "verifiable assistant outputs", not legal advice, and the paper advises conservative operational policies. Three principles are listed:
  - policy transparency (users must know the temporal and membership rules used);
  - data equity and access (risk of a "justice gap" if only well-funded jurisdictions have machine-readable law);
  - curation and auditability (immutable audit logs for all curation and graph updates).
- Conclusion (start): SAT-Graph RAG treats formal structure, temporal versions and legislative Actions as first-class interconnected entities. The paper says this turns legal IR "from a probabilistic search into a deterministic, auditable process".

### Key terms / numbers
- Proposed metrics: Temporal Precision/Recall; Action-Attribution F1; Summary Completeness; Causal-Chain Completeness

## Page 21

[PDF p. 21](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=21)

**Sections on this page:** 6 Conclusion (continued); Future Work; References (begins, [1]–[4])

### Summary
- Five principal contributions are restated:
  - a multi-layered representation (based on [2]) separating Works from Temporal and Language Expressions;
  - a version-aggregation strategy that reuses unchanged components;
  - reified legislative Actions as retrievable entities that form auditable provenance chains (building on [2]);
  - multi-aspect retrieval that textualises metadata and events into Text Units;
  - a unified, policy-driven query framework for point-in-time, hierarchical impact and causal-lineage queries.
- The approach is acknowledged to need "principled investment in data curation and governance". It is presented as a foundation for trustworthy legal AI in high-stakes decisions.
- Future work:
  - publish a formal OWL ontology;
  - build annotated benchmarks;
  - adapt the framework to other domains;
  - develop hybrid models combining the top-down structural graph with bottom-up entity graphs as in Graph RAG [3];
  - create interactive provenance-visualisation and workflow tooling.
- References [1]–[4]: Lewis et al. 2020 (RAG, NeurIPS); de Martim 2025 (LRMoo-based component-level, event-centric legal KG, arXiv:2506.07853); Edge et al. 2024 (Graph RAG, arXiv:2404.16130); IFLA LRMoo v1.0 (2024).

## Page 22

[PDF p. 22](../05-demartim-2025-sat-graph-rag/sat-graph-rag.pdf#page=22)

**Sections on this page:** References (continued, [5]–[17])

### Summary
- References [5]–[17]; the rest of the page is blank.
- Legal retrieval and RAG: LegalBench-RAG (Pipitone and Houir Alami 2024, arXiv:2408.10343) [5]; statutory article retrieval with GNNs (Louis et al. 2023) [6]; heterogeneous graph with statute hierarchy for Chinese case retrieval (Hei et al. 2024, IEEE Access) [7]; legal structure in RAG for copyright fair use (Ho et al. 2025, arXiv:2505.02164) [8].
- Temporal KGs: TKG survey (Cai et al. 2024) [9]; temporal data in KGs review protocol (Hooshafza et al. 2022) [10]; TKG generation dataset distantly supervised by LLMs (Zhu et al. 2025, Scientific Data) [13].
- Legislative modelling: Legislative XML (Palmirani and Vitali 2012) [11]; LegalHTML (Stellato et al., ESWC 2023) [12]; "Moving in the time" ontology for identifying legal resources (de Oliveira Lima, Palmirani and Vitali 2008) [15].
- Other: hybrid RAG with vector stores, KGs and hierarchical NMF (Barron et al. 2025, arXiv:2502.20364) [14]; multi-aspect network embedding (Park et al., KDD 2020) [16]; explainable AI and law survey (Richmond et al. 2024, Digital Society) [17].
