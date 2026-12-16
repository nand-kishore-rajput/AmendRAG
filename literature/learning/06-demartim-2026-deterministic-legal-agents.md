# 06. Deterministic Legal Agents (SAT-Graph API): summary by page

Paper: [deterministic-legal-agents.pdf](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf) (31 pages) · Entry: [entry.md](../06-demartim-2026-deterministic-legal-agents/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=1)): Title and author block; Abstract; Keywords; 1 Introduction (begins)
- [Page 2](#page-2) ([PDF p. 2](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=2)): 1 Introduction (continued)
- [Page 3](#page-3) ([PDF p. 3](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=3)): 1 Introduction (end: contributions, roadmap); 2 Related Work; 2.1 Legal AI and Legal Knowledge Representation
- [Page 4](#page-4) ([PDF p. 4](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=4)): 2.2 RAG in Legal Domains; 2.3 Knowledge Graphs and Graph RAG; 2.4 Tool-Augmented Agents and Neuro-Symbolic Reasoning; 2.5 Positioning Our Contribution (begins)
- [Page 5](#page-5) ([PDF p. 5](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=5)): 2.5 Positioning Our Contribution (end); 3 Specification of the Canonical Primitive API; 3.1 From Single-Shot Retrieval to Active Agentic Reasoning (begins)
- [Page 6](#page-6) ([PDF p. 6](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=6)): 3.1 (continued); 3.2 Dynamic Context Reconstruction (begins)
- [Page 7](#page-7) ([PDF p. 7](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=7)): 3.2 (end); 3.3 The Probability Isolation Principle
- [Page 8](#page-8) ([PDF p. 8](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=8)): 3.3 (end); 3.4 Design Principles; 3.5 Core Data Models (begins)
- [Page 9](#page-9) ([PDF p. 9](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=9)): 3.5 Core Data Models (continued): Figure 2, Table 1, Item
- [Page 10](#page-10) ([PDF p. 10](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=10)): 3.5 Core Data Models (continued): Item fields, Theme, ItemType, Version (begins)
- [Page 11](#page-11) ([PDF p. 11](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=11)): 3.5 Core Data Models (continued): Version fields, TextUnit, Action (begins)
- [Page 12](#page-12) ([PDF p. 12](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=12)): 3.5 Core Data Models (continued): Action fields, Relation
- [Page 13](#page-13) ([PDF p. 13](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=13)): 3.5 Core Data Models (end: cross-cutting properties); 3.6 Canonical Primitive API Specification (begins)
- [Page 14](#page-14) ([PDF p. 14](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=14)): 3.6 (continued): Table 2, Architectural Rationale; 3.6.1 Discovery and Search Primitives (begins)
- [Page 15](#page-15) ([PDF p. 15](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=15)): 3.6.1 Discovery and Search Primitives (continued)
- [Page 16](#page-16) ([PDF p. 16](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=16)): 3.6.1 (end); 3.6.2 Temporal Resolution Primitives (begins)
- [Page 17](#page-17) ([PDF p. 17](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=17)): 3.6.2 Temporal Resolution Primitives (continued); 3.6.3 Structural Navigation Primitives (begins)
- [Page 18](#page-18) ([PDF p. 18](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=18)): 3.6.3 Structural Navigation Primitives (end); 3.6.4 Causality and Impact Analysis Primitives (begins)
- [Page 19](#page-19) ([PDF p. 19](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=19)): 3.6.4 (end); 3.6.5 Introspection and Self-Discovery Primitives
- [Page 20](#page-20) ([PDF p. 20](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=20)): 3.6.5 (end); 3.6.6 Semantic Traversal Primitives; 3.6.7 Materialization and Hydration Primitives (begins)
- [Page 21](#page-21) ([PDF p. 21](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=21)): 3.6.7 (end); 3.7 The API as a Typed Operational Grammar for Agentic Reasoning; 3.8 Formal OpenAPI Specification (begins)
- [Page 22](#page-22) ([PDF p. 22](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=22)): 3.8 (end); 4 Use Cases and Application; 4.1 Use Case 1: Deterministic Point-in-Time Retrieval
- [Page 23](#page-23) ([PDF p. 23](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=23)): 4.1 Use Case 1 (end); 4.2 Use Case 2: Causal Pinpointing and Version Comparison (begins)
- [Page 24](#page-24) ([PDF p. 24](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=24)): 4.2 Use Case 2 (end); 4.3 Use Case 2-A: Forward Causality and Cascade Impact Analysis (begins)
- [Page 25](#page-25) ([PDF p. 25](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=25)): 4.3 Use Case 2-A (end); 4.4 Use Case 3: Thematic and Hierarchical Impact Analysis (begins)
- [Page 26](#page-26) ([PDF p. 26](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=26)): 4.4 Use Case 3 (end); 5 Conclusion (begins)
- [Page 27](#page-27) ([PDF p. 27](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=27)): 5 Conclusion (continued); 5.1 Implications for Legal AI Architecture; 5.2 Limitations (begins)
- [Page 28](#page-28) ([PDF p. 28](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=28)): 5.2 Limitations; 5.3 Future Directions (begins)
- [Page 29](#page-29) ([PDF p. 29](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=29)): 5.3 Future Directions (end); Closing Remark; References [1]–[3]
- [Page 30](#page-30) ([PDF p. 30](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=30)): References [4]–[15]
- [Page 31](#page-31) ([PDF p. 31](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=31)): References [16]–[26]

## Page 1

[PDF p. 1](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=1)

**Sections on this page:** Title and author block; Abstract; Keywords; 1 Introduction (begins)

### Summary
- Title: "Deterministic Legal Agents: A Canonical Primitive API for Auditable Reasoning over Temporal Knowledge Graphs", Hudson de Martim, Federal Senate of Brazil; arXiv:2510.06002v3 [cs.AI], 28 Apr 2026.
- Problem: in legal domains, retrieval must preserve the hierarchy, temporality and causal provenance of norms in a reproducible, auditable way. Standard RAG based on semantic similarity over text fragments cannot do this reliably.
- Prior SAT-Graph RAG work solved the representation side (structure-aware temporal knowledge graphs). The open question is how an LLM agent can query such a graph without reintroducing unreliability.
- Contribution: the SAT-Graph API, a library of typed, atomic, composable primitives that mediate between a probabilistic LLM and a deterministic symbolic substrate.
- Probability Isolation principle: stochasticity is confined to intent translation, initial semantic anchoring and final narrative synthesis. Structural, temporal and causal traversals run deterministically over canonical identifiers.
- The paper shifts legal RAG from Retrieve-then-Generate to Reason-Act-Observe. It is explicitly "not an empirical benchmark, but a formal architectural specification". It claims the core abstractions (items, versions, textual units, actions, relations) are domain-portable.
- The Introduction opens by noting that RAG dominates for grounding LLM agents [12]. Legal corpora, however, are structured normative systems: hierarchical, evolving over time, and changed by identifiable acts.

### Key terms / numbers
- Keywords: Legal AI, Legal RAG, SAT-Graph, Temporal Knowledge Graphs, Deterministic Legal Agents, Tool-Augmented LMs, Neuro-Symbolic AI, Auditability, Explainable AI, Trustworthy AI.
- Probability Isolation: three bounded stochastic stages around a deterministic core.

## Page 2

[PDF p. 2](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=2)

**Sections on this page:** 1 Introduction (continued)

### Summary
- A provision's meaning depends on its wording, its position in the instrument, its validity at a time, and the acts that produced, amended or repealed it. Flat-text RAG is therefore poorly suited to legal reasoning.
- Three failure modes of flat-text legal retrieval (from [6]): **mereological blindness** (ignores part-whole relations, e.g. clause ⊂ paragraph ⊂ article ⊂ chapter); **diachronic naivety** (conflates superseded and currently valid versions); **causal opacity** (loses legislative provenance). The page links these to fabricated-authority cases in litigation [23, 3].
- SAT-Graph RAG [6] models norms as a structure-aware temporal KG. It has versionable entities and hierarchical containment, separates text from temporal versions, and reifies legislative actions as first-class causal events.
- The interaction problem: an agent limited to semantic search discards the graph's structure. An agent that generates SQL/SPARQL/Cypher risks syntactic confabulation, silent temporal errors, schema coupling and unsafe queries [20].
- The SAT-Graph API is a procedural facade, not an exposed physical schema. Its primitives resolve references, retrieve valid versions, reconstruct hierarchy, trace provenance, find forward impact, search text units under constraints, and hydrate evidence.
- Three layers: SAT-Graph (verifiable substrate), Canonical Primitive API (deterministic protocol), LLM agent (probabilistic planner and narrator).
- Anchoring may use approximate search to find candidate anchors (items, themes, item types, scored text units), not final evidence. Traversal after anchoring is deterministic "conditional on the correctness and completeness of the underlying graph state". This enables Reason-Act-Observe [25] with an auditable execution log.

### Key terms / numbers
- Mereological blindness, diachronic naivety, causal opacity.

## Page 3

[PDF p. 3](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=3)

**Sections on this page:** 1 Introduction (end: contributions, roadmap); 2 Related Work; 2.1 Legal AI and Legal Knowledge Representation

### Summary
- The execution log lets a user see which provision was resolved, which version was selected, which action produced it, which ancestors gave context, and which text units served as evidence.
- Five contributions: (1) a Canonical Primitive API for structure-aware temporal KGs, instantiated for legal norms; (2) the Probability Isolation principle as a neuro-symbolic design pattern; (3) support for Reason-Act-Observe with explicit, auditable execution plans; (4) separation of substrate, API protocol and LLM planner; (5) use cases covering point-in-time retrieval, provenance reconstruction and impact analysis.
- Roadmap: Sec. 2 related work; Sec. 3 foundations, data models, primitives; Sec. 4 use cases; Sec. 5 conclusion, limitations, evaluation directions.
- Related work is framed around one gap: no controlled, auditable interaction protocol between an LLM agent and a temporal KG.
- 2.1: Legal AI ranges from rule-based and logic programming [21] to Legal-BERT [2]. Many systems still treat law as unstructured text. Legal informatics has formal models and ontologies for resource identification and diachronic evolution [13]. SAT-Graph builds on these [6, 5].
- This paper does not propose a new ontology. It specifies the interaction layer for querying one safely.

## Page 4

[PDF p. 4](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=4)

**Sections on this page:** 2.2 RAG in Legal Domains; 2.3 Knowledge Graphs and Graph RAG; 2.4 Tool-Augmented Agents and Neuro-Symbolic Reasoning; 2.5 Positioning Our Contribution (begins)

### Summary
- 2.2: Canonical RAG [12] embeds chunks and retrieves by similarity. Legal correctness can depend on validity at a date, amendment or repeal, the structural container, and the producing event. Legal RAG benchmarks [17, 26] show that retrieval is a bottleneck for temporal and multi-hop tasks. The paper argues the need is to expose structure, validity and provenance as first-class constraints, not just better embeddings.
- 2.3: Graph RAG approaches [14, 7] use graph structure. Legal graphs differ because much of the structure is normatively defined (containment, amendments creating and terminating versions). SAT-Graph RAG therefore builds the graph top-down from instrument structure and legislative causality [6].
- 2.4: Tool-augmented LMs [15, 19], CoT [24], ReAct [25] and Reflexion [22] give general patterns for task decomposition. An agent issuing arbitrary SQL/SPARQL/Cypher may omit temporal validity filters or traverse the wrong relation. Text-to-SQL is still unreliable [18, 20], and legal failures can be silent (well-formed but anachronistic).
- Neuro-symbolic view [9, 1]: neural models handle language and planning; symbolic systems enforce constraints and deterministic execution. In the SAT-Graph API, the agent plans and the API validates and executes typed primitives.
- 2.5 begins: prior work covers either representation (SAT-Graph RAG) or planning (tool-augmented LLMs).

## Page 5

[PDF p. 5](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=5)

**Sections on this page:** 2.5 Positioning Our Contribution (end); 3 Specification of the Canonical Primitive API; 3.1 From Single-Shot Retrieval to Active Agentic Reasoning (begins)

### Summary
- The missing piece is the interaction protocol between representation and planning. The API mediates between the KG and the agent and replaces neither.
- Central thesis: a temporal KG alone is not enough for trustworthy agentic reasoning, because an agent can bypass its guarantees through unconstrained semantic search or generated queries.
- The API is a procedural facade over any storage (graph DB, relational-vector, hybrid). The agent uses a fixed vocabulary of primitives and needs no schema knowledge or query language.
- Two operation classes: **discovery primitives** (semantic search or entity linking producing ranked candidate IDs) and **deterministic primitives** (after a canonical ID is chosen, the same ID, temporal parameters and graph state give the same result). This distinction is the operational basis of Probability Isolation.
- Figure 1 (referenced here, shown on p. 6) shows the architecture: the agent plans, invokes primitives, observes, and synthesises.
- Four foundations are announced: agentic reasoning, dynamic context reconstruction, Probability Isolation, and design principles.
- Footnote 1: "trustworthy" is used in an operational, retrieval-centred sense (the evidentiary basis can be inspected, reproduced, contested and traced to canonical objects). This is narrower than legal correctness.

## Page 6

[PDF p. 6](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=6)

**Sections on this page:** 3.1 (continued); 3.2 Dynamic Context Reconstruction (begins)

### Summary
- Figure 1 caption: "A reasoning agent decomposes a user prompt into tasks executed through primitives provided by the SAT-Graph API."
- In Retrieve-then-Generate, the LLM passively answers from whatever was retrieved, even if it lacks the right version, ancestor or provenance.
- Reason-Act-Observe [25]: the LLM orchestrates. It interprets, plans, invokes primitives, observes and refines. Example sequence: resolve provision, get the version valid at a date, recover ancestors, trace the producing action, then synthesise.
- Legal questions often require checking in-force status, wording changes, scope narrowing by a higher-level title, or termination by a later action.
- 3.2: granular retrieval risks semantic fragmentation, since interpretation needs non-adjacent hierarchical context. Example: Art. 5, II of the 1988 Brazilian Constitution ("no one shall be obliged to do or refrain from doing something except by virtue of law"). Its placement in Title II, Chapter I and Art. 5's caput marks it as a fundamental-rights guarantee.
- Flat RAG uses overlapping chunks or larger windows (physical proximity). The API instead exposes topological proximity: ancestors, descendants, siblings, or a bounded context tree.

## Page 7

[PDF p. 7](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=7)

**Sections on this page:** 3.2 (end); 3.3 The Probability Isolation Principle

### Summary
- Storage and presentation are separated: the graph stores material granularly with precise IDs and versions, and the agent reconstructs context on demand.
- Probability Isolation does not eliminate stochasticity. It confines it to bounded, inspectable stages, while structural, temporal and causal operations stay deterministic.
- **Stage 1, Intent Translation:** the LLM proposes an execution plan. Malformed parameters, non-existent primitive names, invalid dates or bad sequencing can surface as typed validation failures, so they become explicit planning errors rather than silent retrieval errors.
- **Stage 2, Initial Semantic Anchoring:** semantic, lexical or entity-linking search maps references ("Article 6"), topics ("the right to strike") or open questions to candidate anchors. Discovery primitives return ranked candidates with scores. The agent may proceed, combine anchors, or ask for clarification.
- **Deterministic Core, Symbolic Graph Execution:** after the canonical ID and temporal parameters are fixed, version retrieval, ancestor reconstruction, provenance tracing and impact analysis return the same results for the same inputs and graph state. This is conditional on graph correctness and completeness.
- **Stage 3, Narrative Synthesis:** still probabilistic (paraphrase errors, overgeneralisation), but claims can be checked against the execution log.
- Errors become localisable: anchoring errors show in candidate selection, planning errors in the primitive sequence, and synthesis errors by comparing the answer with the evidence. Human review is still needed.

## Page 8

[PDF p. 8](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=8)

**Sections on this page:** 3.3 (end); 3.4 Design Principles; 3.5 Core Data Models (begins)

### Summary
- Residual risk: semantic planning errors, where valid primitives are logically inadequate (wrong instrument, missed related norm). The architecture makes these auditable rather than preventing them. The API is described as "a constrained execution environment": the agent writes the plan, the API validates and executes, and the graph is the deterministic runtime.
- Three design principles:
  - **Determinism after Anchoring:** discovery is uncertain. Anchors can be Item/Theme/ItemType IDs or scored TextUnits linked via `sourceType`/`sourceId`. Once anchor(s) and temporal parameters are fixed, traversals are deterministic read operations.
  - **Composability:** primitives are atomic building blocks. The combining logic belongs to the agent, so the plan is explicit rather than an opaque server-side procedure.
  - **Auditability:** every call can be logged with inputs, outputs, timestamps, and confidence or provenance metadata. The trace shows the entity, version, action, context and text units used.
- 3.5: data models are named above the legal domain (Item, Version, TextUnit, Action, Relation). In law they map to instruments, components, temporal states, textual realisations, legislative events and semantic links. The abstraction decouples the domain ontology from the agent-facing interface.
- Footnote 2 defines an **anchor** as any graph-grounded object that lets the agent move from probabilistic discovery to deterministic traversal: an entity ID, theme, item type, or scored TextUnit linked to a canonical source.

## Page 9

[PDF p. 9](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=9)

**Sections on this page:** 3.5 Core Data Models (continued): Figure 2, Table 1, Item

### Summary
- The SAT-Graph ontology distinguishes norms, components, temporal versions, language versions, legislative events and semantic relations [6, 5]. The API exposes these through a compact vocabulary, and domain detail lives in `type`, `theme`, `predicate` and `metadata` fields.
- Figure 2: "SAT-Graph Ontology as exposed by the API" (diagram not viewable; caption only).
- **Table 1** (Canonical data models), roles and primary agent use:
  - Item: canonical entity with stable identity; used for retrieval, hierarchy and reference resolution.
  - Theme: conceptual category in a thematic taxonomy; scopes search and subject exploration.
  - ItemType: structural type in the schema taxonomy; schema introspection and type-constrained retrieval.
  - Version: time-bound state of an Item; point-in-time retrieval, temporal comparison, validity reasoning.
  - TextUnit: textual or semantic realisation attached to an entity; bridges semantic search, evidence extraction and synthesis.
  - Action: reified state-transition event that produces, terminates or modifies Versions; provenance tracing and forward impact.
  - Relation: first-class semantic edge; citation, implementation, regulation and other cross-references.
- Item definition begins: in the legal-norm submodel, structural Items are commonly Work or Work Component. Other domains may add ItemTypes (institutions, offices, actors, artefacts).

## Page 10

[PDF p. 10](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=10)

**Sections on this page:** 3.5 Core Data Models (continued): Item fields, Theme, ItemType, Version (begins)

### Summary
- **Item fields:** `id`, `typeId` (e.g. "Constitution", "Article", "Paragraph"), `label`, optional `urn` (e.g. a canonical LEX URN), optional `url`, optional `parentId` (single structural parent; a Work has none), optional `metadata` JSON [4].
- **Theme:** conceptual category (e.g. SKOS-like). Themes form a DAG for poly-hierarchy. Fields: `id`, `label`, `urn?`, `url?`, `parentIds?` (multiple parents; roots have an empty list), `childrenIds?`, `metadata?` (synonyms, scope notes).
- **ItemType:** the structural meta-model. It defines taxonomy (Is-A) and composition rules (Allowed-Part-Of) so the agent can introspect the schema. Fields: `id`, `label`, `urn?`, `url?`, `parentIds?`, `childrenIds?`, `allowedPartsIds?` (types permitted as immediate children), `metadata?` (drafting rules, numbering patterns, abbreviations).
- **Version:** a time-bound snapshot of an Item, "the agent's key to the past". It captures structural position and temporal state and is decoupled from text, which is held in TextUnit.

## Page 11

[PDF p. 11](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=11)

**Sections on this page:** 3.5 Core Data Models (continued): Version fields, TextUnit, Action (begins)

### Summary
- **Version fields:** `id`; `itemId`; `type` (discriminator, e.g. statutory); `urn?`; `url?`; `validityInterval` ([date, date], RFC 3339, null end means currently valid); optional `applicabilityInterval`, which separates formal validity from material legal effect (e.g. vacatio legis) and may be treated as equal to validity when absent; `producedByActionId` (backward provenance); optional `terminatedByActionId` (null means in force); optional `usedAsSourceInActionIds` (actions where this version was the authorising command, for forward impact analysis); `metadata?`.
- **TextUnit:** the vectorisable container linking semantic discovery and deterministic traversal. Fields: `id`; `sourceType` (Theme, Item, Version, Action or Relation); `sourceId`; `language` (BCP 47, e.g. pt-BR); `aspect` (canonical text, indexical aliases such as "Clean Record Act", summaries, `textual_metadata`); `content` (raw text, embedded); `metadata?` (original structured properties, for deterministic post-retrieval filtering in hybrid search).
- **Action:** a reified state-transition event, the graph's mutation operator. It is used only when an authority-bearing event produces, terminates or modifies Versions (promulgation, amendment, revocation, correction). It links the authorising command to the topological changes and unifies macro-events (promulgations) with micro-events (atomic changes).

### Key terms / numbers
- Validity vs applicability: formal validity vs material efficacy (vacatio legis example).

## Page 12

[PDF p. 12](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=12)

**Sections on this page:** 3.5 Core Data Models (continued): Action fields, Relation

### Summary
- **Action fields:** `id`; `type` (Promulgation, Amendment, Revocation...); optional `parentId` (parent macro-action, e.g. the promulgating law; null means root macro-event); `eventTime` (formal registration, e.g. official gazette publication date); `validityInterval` (the validity command from which resulting Versions take their bounds); optional `applicabilityInterval` (efficacy command, e.g. vacatio legis); `sourceVersionIds` (the versions of legal text that authorise the change); optional `terminatesVersionIds`; optional `producesVersionIds`; `metadata?`.
- Event types follow from which lists are present: Creation has only `producesVersionIds`; pure Revocation has only `terminatesVersionIds`; a standard Amendment has both.
- Reciprocal links (e.g. `Version.producedByActionId` and `Action.producesVersionIds`) describe the same edge from both ends. The ingestion pipeline maintains both automatically for efficient traversal either way.
- **Relation:** transversal semantic links (citations, regulatory dependencies, implementation, interpretive relations) for "Network Reasoning" beyond the mereological hierarchy. Fields: `id`; polymorphic `sourceId`/`sourceType` (Item or Version); `targetId`/`targetType`; `predicate` (e.g. `eli:cites`); optional `validityInterval`; `metadata?`.

## Page 13

[PDF p. 13](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=13)

**Sections on this page:** 3.5 Core Data Models (end: cross-cutting properties); 3.6 Canonical Primitive API Specification (begins)

### Summary
- **Unified but asymmetric hierarchical navigation:** a single pattern covers structural containment (Items), taxonomic subsumption (Themes, ItemTypes) and temporal aggregation (Versions). High-cardinality Items expose only `parentId`, and descendants come from primitives; low-cardinality Themes and ItemTypes expose both directions. This avoids super-node payloads.
- **Structural sharing:** when an event modifies a component, new versions are created only along the affected path, and unchanged siblings keep their pointers. Historical reconstruction cost depends mainly on the size of the reconstructed structure, not on the number of past events.
- **Bi-temporal foundations [11]:** valid time (when a fact is operative in the domain) vs transaction time (when the system recorded it). This is needed for retroactive events, corrections and annulments, and is exposed through the `at` and `observerTime` parameters.
- **Vector index compaction:** because text sits in TextUnits and is not duplicated per historical state, unchanged provisions are not re-indexed as near-duplicates. This reduces top-k saturation and keeps retrieval diverse. The benefit depends on the indexing implementation.
- 3.6: the primitives form a controlled vocabulary grouped by reasoning intent. The paper presents a representative core subset; the full surface (convenience, batch, admin, extensions) is in the repository.
- Groups: discovery and search, temporal resolution, structural navigation, causality and impact, introspection, semantic traversal, materialisation/hydration.

## Page 14

[PDF p. 14](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=14)

**Sections on this page:** 3.6 (continued): Table 2, Architectural Rationale; 3.6.1 Discovery and Search Primitives (begins)

### Summary
- Primitives over already-resolved canonical IDs are deterministic read operations, conditional on graph state.
- **Table 2** (representative, not exhaustive):
  - Discovery and search: `resolveItemReference`, `searchTextUnits`, `searchItems`. Translate NL into candidate anchors.
  - Temporal resolution: `getValidVersions`, `getApplicableVersions`, `getItemVersions`. Point-in-time state, history, applicability.
  - Structural navigation: `getItemHierarchy`, `getItemChildren`, `getItemAncestors`.
  - Causality and impact: `getItemHistory`, `getActionsBySource`, `queryActions`. Provenance, amendments, revocations, forward impact.
  - Introspection: `getRootItemTypes`, `getRootThemes`, `getSupportedActionTypes`.
  - Semantic traversal: `getRelations`.
  - Hydration and materialisation: `getItemById`, `getVersionById`, `getBatchItems`, `getVersionTextUnits`.
- **Architectural rationale** for primitives instead of raw SQL/SPARQL/Cypher: (1) confabulation in generated queries, especially with temporal filters or recursive joins [18]; (2) temporal resolution should be centralised, not rebuilt in prompts; (3) decoupling from the storage schema (facade pattern [8]); (4) a smaller prompt-injection attack surface through a typed allowlist of read-only primitives [10, 16].
- 3.6.1: discovery primitives are the only ones intentionally under semantic uncertainty. They produce hypotheses to verify, not final evidence. **Identity uncertainty** (which entity?) is handled by ranked reference resolution; **relevance uncertainty** (how well does the text match?) by scored search.

## Page 15

[PDF p. 15](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=15)

**Sections on this page:** 3.6.1 Discovery and Search Primitives (continued)

### Summary
- `resolveItemReference(referenceText, contextId?, at?, topK?) → list[ResolvedItemCandidate]`: time-aware entity linking from an NL reference or URN to ranked Items with confidence scores.
  - `contextId` resolves relative or ambiguous references. `at` handles historically unstable labels and renumbered provisions.
  - It does not force one interpretation. Below a confidence threshold the agent can ask for clarification or ground the reference further.
- `searchTextUnits(itemIds?, themeIds?, itemTypeIds?, metadataFilter?, at?, semanticQuery?, lexicalQuery?, language?, aspects?, topK?) → list[SearchedTextUnitResult]`: hybrid search combining semantic, lexical, structural, temporal and metadata constraints.
  - Structural and thematic filters narrow the space before ranking. `at` restricts to text units of versions valid at that instant; without it, the whole temporal index is searched.
  - Dense (`semanticQuery`) and sparse (`lexicalQuery`) query strings; `aspects` filter (canonical, summary, indexical, textual_metadata).
  - Returns a TextUnit plus score plus its `sourceType`/`sourceId` anchor: scored candidates, not final evidence.

## Page 16

[PDF p. 16](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=16)

**Sections on this page:** 3.6.1 (end); 3.6.2 Temporal Resolution Primitives (begins)

### Summary
- **Search-as-Seed pattern:** `searchTextUnits` results are not injected directly. Each is an anchor from which the agent fetches the owning version, checks validity, reconstructs hierarchy and inspects provenance before using it as evidence.
- Other discovery primitives: `resolveThemeReference` (e.g. "Social Security" to ranked Themes), `resolveItemTypeReference` (e.g. "Article" to ItemTypes), and `searchItems` (hybrid discovery over stable Items that were associated with a concept or pattern at some point in their history).
- **Uncertainty-aware return types:** `Resolved<Entity>Candidate` carries a confidence score (identity); `SearchedTextUnitResult` carries a relevance score. Low identity confidence calls for clarification; low relevance just leads to discarding the candidate.
- 3.6.2: temporal primitives cover valid time and transaction time and are deterministic after anchoring.
- `getValidVersions(itemId, at?, observerTime?) → list[Version]`: `at` is the valid-time coordinate and `observerTime` the transaction-time perspective; both default to the current time.
- The return is plural by design. Usually one version, but several may coexist (e.g. a statutory version plus an interpretive or administrative overlay). The primitive "does not decide which version controls the legal answer"; the agent reasons over type, provenance, authority and aspect.

## Page 17

[PDF p. 17](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=17)

**Sections on this page:** 3.6.2 Temporal Resolution Primitives (continued); 3.6.3 Structural Navigation Primitives (begins)

### Summary
- `getItemVersions(itemId, startAt?, endAt?) → list[Version]`: the chronological version history of an Item. It answers "what is the evolutionary history?", whereas `getValidVersions` answers "which version was valid at t?". Its filter keeps versions whose `validityInterval` overlaps the window.
- **Validity vs applicability:** `getValidVersions` filters on `validityInterval`, and returned versions also expose `applicabilityInterval`. A dedicated `getApplicableVersions(itemId, at?, observerTime?)` applies the same deterministic semantics to applicability, so this filtering does not have to be reimplemented in the prompt and Probability Isolation holds on both temporal dimensions.
- **Bi-temporal semantics:** with `observerTime` in the past, the call returns the historical truth as known then. With the default (now), it returns the present view of the past.
- **Batch retrieval:** `getBatchValidVersions` resolves many items at once. It is a convenience primitive with the same semantics.
- 3.6.3: structural primitives navigate topology after anchoring (document → title → chapter → article → paragraph) without relying on textual adjacency.
- `getItemHierarchy(itemId, depth?) → list[ID]`: descendant IDs only. `depth=1` gives children; omitted or negative depth is fully recursive. Lightweight IDs are returned because subtrees can be large, with hydration as a separate step.

## Page 18

[PDF p. 18](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=18)

**Sections on this page:** 3.6.3 Structural Navigation Primitives (end); 3.6.4 Causality and Impact Analysis Primitives (begins)

### Summary
- `getItemChildren(itemId) → list[Item]` returns hydrated immediate children, since the branching factor is small. `getItemAncestors(itemId) → list[Item]` returns the ordered ancestor chain to the root (the structural "breadcrumb").
- **Payload asymmetry:** deep traversals return IDs and narrow traversals return hydrated objects, which protects the context window.
- Temporally anchored variants `getVersionHierarchy` and `getVersionAncestors(versionId, at?)` exist. Because of structural sharing, a version may belong to several historical reconstructions, so bottom-up navigation needs a temporal anchor to choose the parent path active at that time.
- Taxonomy navigation: `getItemTypeHierarchy`, `getThemeHierarchy`, and `getThemesForItems` (maps items to their themes).
- 3.6.4: causality primitives expose the event layer (what produced or terminated a version, which source authorised it, which targets were affected). Uses include amendment history, revocation tracing, provenance and forward impact.
- `getItemHistory(itemId, startTime?, endTime?, actionTypes?, granularity?) → list[Action]` gives the chronological actions on an Item (retrospective causality). `actionTypes` filters by kind (amendment, revocation, correction). `granularity` separates macro-events (the whole amending act) from micro-events (a specific provision change).
- `getActionsBySource(sourceWorkId, actionTypes?, granularity?) → list[Action]` returns the actions caused or authorised by a source entity.

## Page 19

[PDF p. 19](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=19)

**Sections on this page:** 3.6.4 (end); 3.6.5 Introspection and Self-Discovery Primitives

### Summary
- `getActionsBySource` supports forward causality (e.g. which provisions a constitutional amendment altered), provided the source event is modelled as producing or terminating versions. Targets are exposed via `producesVersionIds` and `terminatesVersionIds`.
- `queryActions(itemIds?, producesVersionIds?, actionTypes?, granularity?, startTime?, endTime?) → list[Action]` filters actions in one structured call for impact analysis at scale. Intersection and filtering are pushed to the backend while the action-level audit trail is kept.
- **Dynamic orchestration:** there is no fixed causal workflow. Examples are a provenance audit (version → producing action) and a cascade analysis (source act → all affected actions and versions). Paths are reproducible, conditional on the correctness of the event model.
- 3.6.5: introspection lets the agent discover schema vocabulary instead of relying on a hard-coded prompt. Primitives: `getRootItemTypes()`, `getRootThemes()`, `getSupportedActionTypes()` (canonical event types for valid causal filters), `getAvailableLanguages()` (BCP 47 codes).
- **Agent bootstrapping:** lazy loading of schema knowledge replaces a long, possibly stale manual in the system prompt.

## Page 20

[PDF p. 20](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=20)

**Sections on this page:** 3.6.5 (end); 3.6.6 Semantic Traversal Primitives; 3.6.7 Materialization and Hydration Primitives (begins)

### Summary
- Lazy vocabulary loading reduces prompt size and the risk of malformed filters caused by "terminological confabulation".
- 3.6.6: horizontal semantic relations (citations, delegations, dependencies, implementation, regulatory and interpretive links) are exposed through typed traversal instead of open-ended graph queries.
- `getRelations(entityId?, entityType?, predicate?, direction?, startTime?, endTime?) → list[Relation]`: anchor-based traversal over typed edges. `direction` is forward, backward or both. `startTime`/`endTime` filter on the relation's own validity interval. Extracted, validated relations can be traversed deterministically.
- **Cross-reference resolution:** statutes cite other statutes, delegate to administrative acts, or import definitions. The agent follows validated edges rather than guessing by similarity. This does not guarantee every cross-reference was extracted, but modelled ones are explicit, typed and auditable.
- 3.6.7: hydration turns lightweight IDs into objects and text, so the agent can explore broadly and hydrate only what synthesis needs. `getItemById(itemId) → Item`; `getVersionById(versionId) → Version` (with validity intervals and causal links).

## Page 21

[PDF p. 21](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=21)

**Sections on this page:** 3.6.7 (end); 3.7 The API as a Typed Operational Grammar for Agentic Reasoning; 3.8 Formal OpenAPI Specification (begins)

### Summary
- Further hydration primitives: `getActionById` (source, produced and terminated versions), `getBatchItems`, `getBatchVersions`, and `getVersionTextUnits(versionId, language?, aspect?) → list[TextUnit]`, which supplies the textual evidence for synthesis.
- **Discovery vs hydration:** explore with IDs or scored anchors, filter by temporal, structural, causal or semantic criteria, then hydrate. This reduces payload and context-window pressure and avoids repeated single-object calls.
- 3.7: the primitives form a typed operational grammar along seven axes: semantic discovery, temporal resolution, structural navigation, causal explanation, semantic traversal, schema introspection and evidence hydration.
- Primitives are low-level. A question becomes an execution plan whose nodes are primitive calls and whose edges are data dependencies (e.g. Item ID → temporal primitive → Version → text hydration; Action → forward-impact query).
- The plan is "the main audit artifact". It can be inspected before execution (validation), during it (monitoring) and after it (review).
- 3.8: the full machine-readable endpoint contract is an OpenAPI 3.0 YAML document in the repository (footnote 3: https://github.com/hmartim/sat-graph-api, which also holds further examples and detailed execution plans).

## Page 22

[PDF p. 22](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=22)

**Sections on this page:** 3.8 (end); 4 Use Cases and Application; 4.1 Use Case 1: Deterministic Point-in-Time Retrieval

### Summary
- The OpenAPI document lets developers inspect request and response schemas, generate SDKs, build test suites, and deploy interactive documentation.
- Sec. 4 mirrors the use-case numbering of the earlier SAT-Graph RAG paper [6]. Use Case 2-A is a forward-causality variant of UC2, not a fourth pattern. Each use case gives the query, the challenge for standard RAG, and an execution plan. The aim is to demonstrate the reasoning grammar, explicitly not to report benchmark results.
- **UC1 query:** "What was the text of the caput of Article 6 of the Brazilian Constitution on May 20th, 2001?"
- Challenge: naive RAG may return a semantically similar but wrong-time version. Even with temporal metadata filters, it still depends on a probabilistic ranking. The API splits the task into resolving the provision, then deterministically retrieving the version valid at the date.
- Plan: (1) `resolveItemReference("Article 6, caput of the Brazilian Constitution")` (probabilistic, auditable via score); (2) `getValidVersions(itemId, at="2001-05-20")` (deterministic); (3) `getVersionTextUnits(versionId, language="pt-BR", aspect="canonical")` (deterministic; continues on p. 23).

## Page 23

[PDF p. 23](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=23)

**Sections on this page:** 4.1 Use Case 1 (end); 4.2 Use Case 2: Causal Pinpointing and Version Comparison (begins)

### Summary
- UC1 outcome: the agent gets a TextUnit tied to a specific Version with validity metadata and synthesises "On May 20, 2001, the caput of Article 6 read: '...'". The log records the resolved provision, temporal query, selected version and evidence.
- **UC2 query:** "What were the exact textual differences in the caput of Article 6 of the Brazilian Constitution before and after the amendment that introduced the right to 'housing' (direito à moradia)?"
- Challenge: the conceptual change must be linked to a specific legislative event, and the versions immediately before and after must be compared. Keyword search for "moradia" does not identify the causal action or the terminated predecessor version.
- Plan, steps 1–4: (1) `resolveItemReference`; (2) `getItemVersions(itemId)` for the chronological history; (3) hydrate canonical pt-BR text for every version and find the first one containing "moradia" (`versionAfter`) and its predecessor (`versionBefore`); (4) `getActionById(versionAfter.producedByActionId)` to hydrate the causal Action.

## Page 24

[PDF p. 24](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=24)

**Sections on this page:** 4.2 Use Case 2 (end); 4.3 Use Case 2-A: Forward Causality and Cascade Impact Analysis (begins)

### Summary
- UC2 plan, continued: (5) a deterministic string-level diff between the canonical texts of `versionBefore` and `versionAfter`, giving the minimal insertion, deletion or substitution; (6) trace the authorising source with `getVersionById(action.sourceVersionIds[0])` and `getItemAncestors(sourceVersion.itemId)` to find the root amending norm (a single source is assumed; multi-source actions iterate over all `sourceVersionIds`).
- Synthesised outcome: before Constitutional Amendment No. 26/2000, Art. 6 caput listed "a educação, a saúde, o trabalho, o lazer, ..."; afterwards it reads "... o trabalho, a moradia, o lazer, ...". The exact difference is the insertion of "a moradia," between "o trabalho," and "o lazer.", and nothing else changed.
- Each claim is traceable to a Version, TextUnit or Action in the log.
- **UC2-A** reverses direction: from the amending norm forward to every provision it altered, added or revoked.
- **Query:** "Which specific provisions of the Brazilian Constitution were altered, added, or revoked by Constitutional Amendment No. 26 of February 14, 2000?"
- Challenge: affected provisions may not mention the amending norm in their text, so the link is causal and structural rather than lexical. Semantic search for "Constitutional Amendment No. 26" finds the amendment, not every affected provision.

### Key terms / numbers
- Constitutional Amendment No. 26 of 14 Feb 2000 inserted "a moradia" into the Art. 6 caput of the Brazilian Constitution.

## Page 25

[PDF p. 25](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=25)

**Sections on this page:** 4.3 Use Case 2-A (end); 4.4 Use Case 3: Thematic and Hierarchical Impact Analysis (begins)

### Summary
- UC2-A plan: the agent traverses the event layer from the source norm to the micro-actions it authorised. (1) `resolveItemReference("Constitutional Amendment No. 26 of 2000")`; (2) `getActionsBySource(sourceWorkId, granularity="micro")` restricts to concrete transformations on target provisions; (3) collect `producesVersionIds` and `terminatesVersionIds` and hydrate with `getBatchVersions`.
- Outcome: a bounded set of versions causally linked to the amendment. The LLM lists the affected provisions and the type of transformation for each, grounded in the event layer, not keyword overlap.
- **UC3 query:** "Summarize the evolution of all provisions related to the theme 'Digital Security' since 2000."
- Challenge: combines thematic discovery, hierarchical expansion and temporal analysis. Semantic RAG may miss provisions under a relevant container that do not repeat the terminology, or retrieve out-of-scope similar text. The relevant set must be bounded first.
- Two-phase plan. Phase 1, scope resolution: (1) `resolveThemeReference("Digital Security")` then `getThemeHierarchy(themeId)` to include sub-themes (continues on p. 26).

## Page 26

[PDF p. 26](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=26)

**Sections on this page:** 4.4 Use Case 3 (end); 5 Conclusion (begins)

### Summary
- UC3, Phase 1 continued: (2) `searchItems(themeIds=[expanded])` finds anchor Items; (3) `getItemHierarchy(anchorId, depth=-1)` for each anchor, pruning anchors already inside another's subtree.
- Phase 2, historical analysis: (4) `queryActions(itemIds=[expanded], startTime="2000-01-01")`; (5) group actions by type, date, source or provision, and hydrate only the most relevant versions and text units.
- Outcome: a longitudinal summary, e.g. "Since 2000 ... affected by X actions involving Y structural components. A major change was Constitutional Amendment No. 115/2022, which introduced data protection as a fundamental right..." Each event traces to an Action, Item and TextUnit.
- Conclusion: the paper addressed the interaction problem left once law is represented as a temporal graph [6]. It defines **deterministic legal agents**: LLM systems whose planning, discovery and synthesis may stay probabilistic but whose retrieval is deterministic once queries are mapped to auditable graph anchors.
- The contribution is restated as a formal interface (resolve references, point-in-time versions, hierarchy, provenance, forward impact, relations, hydration), not a monolithic retrieval engine.

### Key terms / numbers
- Example: Constitutional Amendment No. 115/2022 (data protection as a fundamental right), used illustratively.

## Page 27

[PDF p. 27](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=27)

**Sections on this page:** 5 Conclusion (continued); 5.1 Implications for Legal AI Architecture; 5.2 Limitations (begins)

### Summary
- Restates Probability Isolation: stochasticity is limited to intent translation, anchoring and synthesis. Structural, temporal, causal and hydration primitives are deterministic reads, conditional on graph correctness and completeness.
- Retrieval becomes an auditable execution process, and the execution log is the main audit artefact.
- 5.1 implications:
  - **Decoupling knowledge and reasoning:** the graph (curated substrate), API (typed protocol) and agent (planning, orchestration, synthesis) evolve independently. The graph can be curated without retraining, and the agent improves with LLMs without representation changes.
  - **Auditability as a retrieval property:** procedural rather than post-hoc textual citation. The log shows how evidence was obtained, not just what it was.
  - **Generalisability:** Item, Version, TextUnit, Action and Relation could model technical standards, regulatory compliance, institutional policies and engineering specifications.
  - **Architectural boundaries:** the API is "a controlled evidentiary interface", not legal reasoning. Conflict resolution, weighing authority, analogy and legal opinions stay with the agent and with human professionals.
- 5.2 Limitations begins on this page (items listed on p. 28).

## Page 28

[PDF p. 28](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=28)

**Sections on this page:** 5.2 Limitations; 5.3 Future Directions (begins)

### Summary
- **Dependence on graph quality:** determinism holds only if the graph is correct, complete and granular. A missing event, wrong interval or unextracted cross-reference yields a correct execution over an incomplete or misleading evidentiary basis. Reliability shifts from retrieval to ingestion, curation and validation.
- **Implementation complexity:** production needs middleware, temporal indexing, event modelling, validation pipelines and batch execution. Server-side logic for validity, applicability, retroactivity, structural sharing and causal traversal is non-trivial.
- **Semantic anchoring errors:** discovery exposes uncertainty but does not remove it, so a reference may still resolve to the wrong candidate.
- **Semantic planning errors:** valid but logically inadequate plans (wrong instrument, omitted relation traversal or authority layer) are auditable, not prevented. Better planning, prompting, fine-tuning, tool policies and human-in-the-loop are needed.
- **Empirical evaluation gap:** this is a formal specification, not a benchmark. The use cases do not measure performance against baselines. Accuracy, temporal precision, provenance correctness, latency, robustness and auditability versus standard RAG and Graph RAG remain to be quantified.
- Future directions: **agent planning and text-to-plan learning** (a library of reusable "skills" as canonical primitive sequences; SFT or preference optimisation on query-to-plan pairs to generate compact execution DAGs). **Empirical benchmarking** with proposed metrics: version-selection accuracy, temporal correctness, causal-chain completeness, provenance-attribution accuracy, answer faithfulness, plan validity, latency.

## Page 29

[PDF p. 29](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=29)

**Sections on this page:** 5.3 Future Directions (end); Closing Remark; References [1]–[3]

### Summary
- Existing legal RAG benchmarks (e.g. LegalBench-RAG [17]) are a starting point. New datasets are needed for diachronic, authority-governed tasks that depend on validity intervals, amendments, repeals and provenance.
- **Dataset construction:** a benchmark over an instrument with a dense amendment history (e.g. the Brazilian Constitution or a heavily amended code). It would pair NL questions with gold execution traces, expected versions, relevant actions, textual evidence and final answers, so intermediate retrieval steps can be scored as well as answers.
- **Interpretive and jurisprudential layers:** extend to interpretive overlays, judicial decisions, administrative interpretations and authority conflicts.
- **Runtime monitoring and verification:** use logs to reject plans missing temporal parameters, flag low-confidence anchors, require human approval for ambiguous identity resolution, and check answers against evidence before returning them.
- Closing remark: the API draws an explicit, typed, auditable boundary between probabilistic language understanding and deterministic graph execution. The next step is empirical testing at scale.
- References begin: [1] Besold et al. (neural-symbolic survey), [2] Chalkidis et al. LEGAL-BERT, [3] Dahl et al. "Large legal fictions" (legal hallucinations).

## Page 30

[PDF p. 30](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=30)

**Sections on this page:** References [4]–[15]

### Summary
- Reference list, entries [4]–[15].
- Notable: three of the author's own prior works. [4] Legal KG foundations part I (URI-addressable abstract works, LRMoo F1 to schema.org, arXiv:2508.00827). [5] Modelling the diachronic evolution of legal norms (LRMoo-based, component-level, event-centric, arXiv:2506.07853). [6] the SAT-Graph RAG paper ("An ontology-driven graph RAG for legal norms", arXiv:2505.00039).
- Also: [7] Edge et al. GraphRAG (local to global); [8] Gamma et al. Design Patterns; [9] Garcez et al. neural-symbolic learning; [10] Greshake et al. indirect prompt injection; [11] Kulkarni and Michels, temporal features in SQL:2011 (bi-temporal basis); [12] Lewis et al. RAG; [13] Lima, Palmirani and Vitali, ontology for identifying legal resources over time; [14] Pan et al. LLM+KG roadmap; [15] TALM.

## Page 31

[PDF p. 31](../06-demartim-2026-deterministic-legal-agents/deterministic-legal-agents.pdf#page=31)

**Sections on this page:** References [16]–[26]

### Summary
- Reference list, entries [16]–[26].
- Notable: [16] Perez and Ribeiro "Ignore previous prompt" (prompt injection); [17] LegalBench-RAG (Pipitone and Houir Alami, 2024); [18] DIN-SQL; [19] Toolformer; [20] PICARD (constrained decoding for text-to-SQL); [21] Sergot et al., British Nationality Act as a logic program (1986); [22] Reflexion; [23] Mata v. Avianca (S.D.N.Y. 2023, sanctions for fabricated citations); [24] Chain-of-thought prompting; [25] ReAct; [26] Zheng et al., a reasoning-focused legal retrieval benchmark (CSLAW 2025).
