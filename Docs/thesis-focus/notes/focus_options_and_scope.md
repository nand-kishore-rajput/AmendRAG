# Thesis focus after supervisor feedback: candidate focuses, scope and evaluation size

Status: 2026-12-15. Local sources: the proposal (`Docs/Scope-Aware Reconstruction .../...md`), `Docs/Summarized Idea/Summarized Idea.md` (supervisor comments), `Docs/open-items.md`, `literature/README.md` (entries 01–14, 50, 72–75) and `literature/learning/01–10`. Numbers about papers 01–14, 50 and 72–75 come from the checked literature entries (page or table references are in those entries). Web sources were added for German thesis rules, GEG/GModG, venues and small-benchmark statistics. Statements marked **(judgment)** are assessments, not sourced facts.

Abbreviations for the supervisor's comments used below:
- **S1** broader title; stay flexible.
- **S2** public data such as the GEG ("gif" in the comment is read as GEG, the Gebäudeenergiegesetz) rather than SecondBrain.
- **S3a** as little explicit information in indexing as possible, ideally no manual input.
- **S3b** prepared change evaluations or agentic reasoning at retrieval time; not necessarily classical RAG.
- **S3c** automatic per-page amendment metadata at indexing time.
- **S3d** prepared change history given to the LLM at retrieval time, if not already prior work.
- **S4** date-less questions should get date-conditional answers ("if built before 2017 … else …").
- **S5** 200–300 questions is probably too many.

## Key question 1: Which candidate focus has a real gap in the literature, and how does each fit the supervisor's comments, feasibility and risk?

### Takeaway
Three gaps are still open as of mid-December 2026. (1) No agent walks a rule's amendment history at query time. (2) No system gives date-conditional answers to date-less questions over amended rules. (3) No method composes case-specific applicability, meaning transitional regimes with a case anchor date, from amendments. Automatic per-chunk version/validity metadata (C on its own) and "give the LLM the change history" (S3d) are largely prior work: VersionRAG, DeepKnown, LegalSearch-R1, and the proposal's own B3 baseline. **(judgment)** The best fit is a hybrid (D), framed around E. The thesis asks where amendment reasoning should happen: at indexing (C), at query time by an agent (B), or both. Date-conditional answers are the target output. Deterministic reconstruction (A) is kept only as an oracle or upper bound on a small subset with gold change events.

### Cited Findings

**What prior work already covers (relevant to S3c/S3d and option C)**
- VersionRAG v2 indexes versions with LLM-extracted attributes and change nodes, without manual input. The cost is 5.2–5.7K LLM tokens per added version, 0.87–0.95× the corpus size. Change nodes add +13.6 points on explicit-change questions and +28.3 on implicit-change questions. A graph-free metadata filter scores about the same as the graph without change nodes (85.5% vs 86.1%, p = 0.48). On VersionQA-Legal (547 questions, five amended UK Acts) it scores 67.6–74.8% vs 20.7–26.0% for naive RAG. It selects one version under a single total order, has no applicability scopes or case anchor date, and leaves "in-force-date semantics" to future work. — [VersionRAG, Stuhlmann et al. 2026](https://arxiv.org/abs/2510.08109)
- VersionRAG's authors call agentic RAG orthogonal, since an agent "still sees conflicting versions". They note that pipeline extraction errors "persist in the graph until reindexing rather than being corrected at query time" (p. 10). That is an argument for some query-time reasoning. — [VersionRAG](https://arxiv.org/abs/2510.08109)
- DeepKnown extracts typed version and scope fields at ingest (dates, lineage, geography, time, subject) and uses them as hard predicates before ranking. It cites each claim and abstains on insufficient evidence. On 200 questions it scores 97.7 vs 88.1 for Gemini File Search (+9.6, paired bootstrap 95% CI [5.7, 13.8]). Its extraction is **model-assisted and human-reviewed**, and the authors list "a review loop that does not go away" as a cost. Its unit of change is a whole document or version, and its target is the currently effective version. Underspecified questions get abstention, not conditional answers. — [DeepKnown, Wang et al. 2026](https://arxiv.org/abs/2609.18769)
- LegalSearch-R1 attaches validity windows (t_from, t_to) to every article chunk of 16 Chinese statutes in all historical versions. A ReAct agent trained with GRPO learns to put dates into its queries: 502 time-constrained queries vs 97–227 for baseline agents. The time logic sits in a deterministic date-filter tool. The agent never sees change events, and 1,098 of 1,664 test questions carry a date. There is no handling of date-less questions. — [LegalSearch-R1, Fan et al. 2026](https://arxiv.org/abs/2605.25920)
- Prior et al. extract an as-of date from the question with a regex and filter German paragraph versions (BGB, StPO, AO, EStG, BauGB, HGB) to that date. Their 312 expert-accepted questions show post-cutoff gains (0.78–0.88 vs 0.08–0.11 for vanilla LLM). On multi-provision questions they report a "reasoning ceiling" (0.73 → 0.60, significant for one model only). They needed third-party consolidated versions (buzer.de) because Germany has no official machine-readable historical consolidation. — [Prior et al. 2026, ICAIL](https://arxiv.org/abs/2605.23497)
- SAT-Graph RAG composes provision states from component-level temporal versions and reifies each change as an Action node. Version texts come from consolidated compilations, not from applying amendments. It is evaluated only qualitatively; a 6-page version appeared at JURIX 2025. — [de Martim 2025](https://arxiv.org/abs/2505.00039)
- The SAT-Graph API specifies agent tools (`getValidVersions`, `getApplicableVersions`, `getItemHistory`, `getActionsBySource`, …). It separates validity from applicability intervals and states an "Empirical Evaluation Gap". It assumes a curated graph. `getValidVersions` "does not decide which version controls". — [de Martim 2026](https://arxiv.org/abs/2510.06002)
- Legal-R1 trains a Lawyer agent to choose STATUTE / PRECEDENT / STOP, but its corpus holds current law only ("296 active laws"). It treats older versions as errors, not as possibly applicable law. — [Legal-R1, Pang et al. 2026](https://arxiv.org/abs/2610.18611)
- LawInForce-eCFR (805 human-validated numeric threshold amendments, 3,220 questions): a tool-using LLM agent reaches 15.0% Recall@1 vs 23.0% for a fixed pipeline on a 100-item subset. Generation accuracy is 50.5% with BM25+date-filter evidence and only 53.8% with gold evidence. Transition clauses and retroactivity are explicitly excluded. — [Yao et al. 2026, AACL](https://aclanthology.org/2026.aacl-long.42/)

**Evidence that the targeted phenomena are unsolved (supports B, D and E)**
- TALD-Bench (51,956 Chinese judgments): all nine models score >0.70 on new-law cases and <0.25 on old-law cases. 69–94% of weighted errors are old-to-new. Simple temporal-law hints raise old-law accuracy (e.g. 0.146 → 0.501). — [Huang et al. 2026](https://arxiv.org/abs/2608.14610)
- TIDE (644 customs instruments, 3,050 QA): the best model averages 68.49% strict **with gold documents in context**. — [Sobhani et al. 2026](https://arxiv.org/abs/2608.08512)
- FiscalQA Pro: with every article version stored, a version-aware retriever reaches 98.3% strict accuracy vs 2.7% for static RAG on single-anchor value lookups. The authors leave future-effective, "version prior to law X" and two-version comparison questions as future work. — [Cymbler et al. 2026](https://arxiv.org/abs/2608.09393)
- Bae (LexTemporis): modelling one transitional provision raises agreement by 5.1 points in the affected years. "Selecting 'the version in force on the date' handles none of these on its own." Korean addenda are not merged into consolidated text. An "addenda reader" extracted all 24 gold end dates and 22/24 start dates correctly. — [Bae 2026](https://arxiv.org/abs/2611.24055)
- TimelyRAG reranks by clause validity intervals. Its synthetic benchmark contains "Legacy Exception Rules" (older rules valid for an older cohort). Its absolute scores stay low: averaged BM25 nDCG@5 0.2087 → 0.2821 vs 0.3323 for an oracle temporal filter. — [Nam et al. 2026](https://arxiv.org/abs/2609.11572)

**Date-conditional answers (option E / S4)**
- ConditionalQA (3,427 questions over gov.uk pages) defines "answer + list of conditions" and the metric "EM with conditions". Its conditions are eligibility facts in one static document, with no time dimension. The best conditional-answer EM with conditions is ≤4.7 vs 48.3 for humans. — [Sun et al. 2022](https://aclanthology.org/2022.acl-long.253/)
- Wallat et al. argue that when dates are removed and questions become underspecified, a robust model should give the answer that holds regardless of date or ask for more information. That is a nearby but different stance from enumerating date-conditional regimes. — [Wallat et al. 2025, Findings of ACL](https://aclanthology.org/2025.findings-acl.810.pdf)
- A search in December 2026 found no paper with an agent that walks amendment histories or gives date-conditional answers over amended law. The closest new hits are LabourCrew, which pins statute texts to version identifiers in a multi-agent system, and LIRAS, an agentic source-selection framework for case retrieval. — [LabourCrew](https://arxiv.org/html/2609.27814v1); [LIRAS](https://arxiv.org/html/2612.21490); another hit was [LawCompass](https://arxiv.org/pdf/2610.01027)

**Public data for S2 (GEG and its amendments)**
- The GEG replaced EnEG, EnEV and EEWärmeG and came into force on 1 Nov 2020. The amending act of 16 Oct 2023 (BGBl. I 2023 Nr. 280, the "Heizungsgesetz") has applied since 1 Jan 2024. Its 65% renewable-heating rule applies first in new-build areas and outside them on dates tied to municipal heat planning: 30 Jun 2026 for cities over 100,000 inhabitants and 30 Jun 2028 for smaller ones. — [Haufe GEG 2024](https://www.haufe.de/id/beitrag/gebaeudeenergiegesetz-geg-2024-HI15782841.html); [IHK Pfalz](https://www.ihk.de/pfalz/innovation-umwelt-und-existenzgruendung/energie-und-umwelt/energie/energierecht/gebaeudeenergiegesetz-geg-5428484); [haufe.de](https://www.haufe.de/immobilien/wirtschaft-politik/neues-gebaeudeenergiegesetz_84342_491404.html)
- The GEG was amended and renamed Gebäudemodernisierungsgesetz (GModG). It was promulgated on 28 Jul 2026 (BGBl. 2026 I Nr. 226) and took effect on 29 Jul 2026. §§ 71, 71b–71p and 72 GEG were deleted "ersatzlos", so gas and oil heating is "im Ersatzfall grundsätzlich wieder zulässig". Further amending articles take effect on 1 Jan 2028 (Art. 3) and 1 Jan 2030 (Art. 4). Some rules depend on case dates: cost splitting for new buildings applies only if they are erected and first used by 31 Dec 2029, and the "Bio-Treppe" applies to fossil heating installed after entry into force. — [Gleiss Lutz overview](https://www.gleisslutz.com/de/know-how/ueberblick-ueber-das-neue-gebaeudemodernisierungsgesetz); [Haufe Synopse GEG/GModG](https://www.haufe.de/id/beitrag/synopse-geg-gmodg-HI15764696.html); [Verbraucherzentrale](https://www.verbraucherzentrale.de/wissen/energie/energetische-sanierung/gmodg-was-steht-im-gebaeudemodernisierungsgesetz-13886). Some sources give slightly different dates (one Bavarian page also lists 27 Jun 2026 for a different change) — [Umweltpakt Bayern](https://www.umweltpakt.bayern.de/energie_klima/recht/bund/442/gmodg-gebaeudemodernisierungsgesetz). Verify against the BGBl text.
- The German drafting handbook (Part D) defines amending-instruction operations, including temporary changes that are later undone (Rn. 549, 553) and transitional rules tied to a cut-off date (Rn. 567–568). — [BMJ 2024 Handbuch der Rechtsförmlichkeit](https://www.bmjv.de/SharedDocs/Downloads/DE/Fachpublikationen/HdR_2024.pdf)
- LLM consolidation of German amendments matched the reference exactly for 50.33% of single amendments and 20.51% of amendment chains. This shows that turning amending instructions into exact state is hard. — [Prior et al. 2025, NLLP](https://aclanthology.org/2025.nllp-1.29/)

### Inferences

**Assessment of candidate focuses (all judgments).** Fit: ++ strong, + partial, 0 neutral, − conflicts.

| | A. Deterministic scope-aware reconstruction (current) | B. Agentic query-time amendment reasoning | C. Change-aware indexing + prepared change history | D. Hybrid: C-indexing + B-agent, A as oracle/ablation | E. Date-conditional answers as central contribution |
|---|---|---|---|---|---|
| Novelty vs literature | Real but narrow gap: SAT-Graph composes from consolidated components, consolidation (Prior 2025) produces text; nobody does case-scoped regimes. Reviewers may see it as "SAT-Graph + scopes". | Clear gap: LegalSearch-R1 only date-filters inside the agent, Legal-R1 is current law only, SAT-Graph API is unevaluated. No agent keeps a working rule state over an amendment history. | Weak alone: automatic version/change metadata is VersionRAG, validity windows are LegalSearch-R1/Prior 2026, typed scope fields are DeepKnown (human-reviewed). What's new is only *automatic* links from base-text chunks to amending and transitional provisions, plus evaluation on scoped and date-less questions. | Strongest combined claim: the first comparison of where amendment reasoning should live (index vs query time) on scoped and date-less questions, with an oracle bound. Each component alone is incremental; the comparison is the contribution. | Clear gap: ConditionalQA has no time; DeepKnown abstains; LegalSearch-R1 and Prior 2026 assume a date. Thin alone for a CS thesis unless paired with a method (B or C). |
| S1 flexible title | − (title and method are narrow) | + | + | ++ | + |
| S2 public GEG-like data | + (works on GEG amending acts) | ++ | ++ | ++ | ++ |
| S3a minimal manual input | − (structured scope extraction plus schema validation is a lot of explicit indexing information; validated events are manual) | ++ (needs only raw texts and amendment links) | + (automatic, but adds indexing machinery) | + (automatic index; the manual gold events are only for the oracle subset) | 0 (depends on method) |
| S3b agentic / not classic RAG | − | ++ | + ("prepared change evaluations") | ++ | 0 |
| S3c per-page amendment metadata | + (indirectly) | 0 | ++ | ++ | 0 |
| S3d prepared change history | + (B3 baseline already does this) | + (agent assembles it on demand) | ++ (but prior work: VersionRAG change nodes, the proposal's B3) | ++ (one arm of the comparison) | 0 |
| S4 conditional answers | + (step 3 of 5.4) | ++ (the agent can branch per regime) | + (LLM must derive branches from metadata) | ++ | ++ |
| S5 fewer questions | − (24-cell controlled grid of about 240 plus 150–200 natural) | + | + | + (if the controlled grid is dropped) | ++ (a focused question type) |
| Feasibility, 24 weeks, one student | Medium–low: representation, extraction, alignment, reconstruction engine, 5 baselines and a benchmark. Extraction of partial changes is the bottleneck (cf. 50.33% / 20.51% exact consolidation). | Medium–high: agent with 3–5 tools over a provision/amendment store. The store can come from buzer.de snapshots plus BGBl amending acts. Main cost is engineering of tools and prompts plus repeated runs. | High: LLM metadata extraction per chunk plus a context builder; reuses standard RAG code. | Medium: C + B share one store; the A-oracle only on about 30–50 gold-annotated items (hand-encode the events, no extractor). Needs a strict freeze date. | High for task, benchmark and metric. Still needs a system; E alone risks being a benchmark thesis. |
| Evaluation (size, design) | Needs the controlled grid to show chain-length effects, so large. | About 100–150 natural GEG-family questions, paired vs 3 baselines, k = 3–5 runs per question because agents are stochastic. | Same size; deterministic, so 1–3 runs. | About 100–150 natural + optional 40–80 programmatically generated controlled items; 4 systems + oracle. | About 80–120 questions, stratified by date-given vs date-less. |
| Main risks | Low coverage of the representation; extraction errors; reviewers see it as narrow; conflicts with S3a. | Agents can underperform pipelines (LawInForce 15.0 vs 23.0 R@1); cost/latency; nondeterminism; hard to attribute errors. | Thin novelty; ceiling when date-filtered RAG is already strong (FiscalQA 98.3%). | Scope creep. Mitigate by fixing the core as C vs B vs B+C and making A and VersionRAG optional. | Limited novelty claim; scoring conditional answers needs a careful metric. |
| Workshop-paper fit | JURIX (representation/legal informatics) | NLLP (empirical, agentic RAG) | NLLP short paper | NLLP long or JURIX | NLLP short paper / resource track |

Further inferences:
- **(judgment) Recommended framing:** D with E as the task definition. Research question: "For questions over amended regulations, does change-aware indexing, query-time agentic reasoning over the amendment history, or their combination give more correct, date-sensitive and better-evidenced answers than date-filtered retrieval, and on which question types?" The three phenomena from the proposal (partial supersession, reversal, transitional applicability) become question strata instead of the method's representation. This keeps the proposal's main insight (retrieving versions ≠ knowing which regime applies to a case) while meeting S1–S5.
- **(judgment) Possible additional option F:** an "agent over a deterministic tool layer" (SAT-Graph-API style), where the deterministic reconstruction from A becomes a *tool* the agent may call, as in de Martim's Probability Isolation. This is a middle path between A and B. It is the first empirical test of a SAT-Graph-API-style design on real amendments. Risk: it re-imports A's extraction burden. Use it only if the event store can be built cheaply from consolidated versions (buzer.de) by diffing, rather than from amending instructions.
- **(judgment)** S3d says "if not already done in prior work". Giving the LLM the ordered change history *is* largely prior work: VersionRAG's change nodes and the proposal's own B3 ordered-evidence baseline. So in D it should be a baseline or an arm, not the claimed contribution. The new part is *scoped* and *case-anchored* change evaluation and conditional output.
- **(judgment)** GEG → GEG 2024 → GModG 2026 (with staged changes in 2027, 2028 and 2030) contains all three phenomena: partial supersession (threshold changes, e.g. the 45% → 30% direct-electric-heating rule), reversal (deletion of §§ 71–72 restoring permission for gas and oil heating), and transitional applicability tied to case dates (installation date, first use by 31 Dec 2029, heat-planning deadlines by municipality size). It is also the domain of the supervisor's "built before 2017" example. One law family gives few independent clusters, though. Add 2–4 related public German rule families (e.g. BauGB, used by Prior et al. 2026, or other energy/building ordinances) or cluster by provision.
- **(judgment)** Dropping SecondBrain as the main dataset removes the data-access risk in the proposal's risk table. Organization documents can stay as a qualitative case study.

### Gaps
- Whether any paper from 1–15 Dec 2026 overlaps with B, D or E beyond the search hits listed was not checked. The monthly re-check in the proposal is still needed.
- Whether historical GEG versions on buzer.de or similar can legally be redistributed was not checked. Prior et al. (2026) used buzer.de but released no texts.
- The exact GModG transitional clauses (§ numbers, cut-off conditions) come from law-firm and consumer summaries, not from the BGBl text. Verify them before writing questions.
- Which year/feature the supervisor's "before 2017" example refers to is unclear. It may be illustrative only.

## Key question 2: What benchmark size is typical and statistically defensible, what effect sizes are detectable, and how can a small benchmark be made credible?

### Takeaway
Recent papers in this niche use 100–600 evaluation questions. Expert-reviewed sets cluster around 200: DeepKnown 200, FiscalQA Pro 209, Prior et al. 312, TALD-Bench 100 per split × 4 seeds. With about 100–150 paired questions, only differences of roughly 10–17 points are detectable at 80% power (calculation below). That is enough here, because the targeted failure modes in the literature are 20–70 points wide. A credible small benchmark needs: questions frozen before development, paired comparisons, clustered standard errors by provision/family, 3–5 repeated runs for stochastic systems, one pre-registered primary comparison with Holm correction for the rest, and deterministic key-field scoring.

### Cited Findings
- **Typical sizes:**
  - DeepKnown: 200 questions (stratified from 420 answerable items), paired bootstrap CI — [Wang et al. 2026](https://arxiv.org/abs/2609.18769)
  - FiscalQA Pro: 209 scored questions on 33 articles, grown from k = 35 after reviewer feedback. The authors chose expert-reviewed over synthetic scaling (cf. OfficeQA Pro's 133). — [Cymbler et al. 2026](https://arxiv.org/abs/2608.09393)
  - Prior et al.: 312 questions (115/113/84 per type) — [ICAIL 2026](https://arxiv.org/abs/2605.23497)
  - TALD-Bench experiments: 100 cases per split over 4 seeds — [Huang et al. 2026](https://arxiv.org/abs/2608.14610)
  - LawInForce-eCFR: agent comparison on a 100-item subset — [Yao et al. 2026](https://aclanthology.org/2026.aacl-long.42/)
  - TimelyRAG: human validation covered only 50 sampled queries — [Nam et al. 2026](https://arxiv.org/abs/2609.11572)
- **Statistics:**
  - Miller recommends CLT-based SEs, **clustered SEs** when questions come in related groups (3.05× naive SE on DROP, 1.88× on MGSM), **paired** per-question differences, and power analysis. In a worked example with n = 198, resampling each answer 10 times lowers the minimum detectable effect from 13.2% to 7.5%. About 969 independent questions would be needed to detect a 3-point difference with 80% power. Bootstrapping is unnecessary unless the estimator is complicated. — [Miller 2024](https://arxiv.org/abs/2411.00640)
  - Card et al.: many NLP experiments are underpowered. On GLUE's WNLI (147 test items) the minimum detectable effect at 80% power is +5.26 points. 69% of EMNLP 2019 human evaluations used ≤100 items. Higher model agreement raises power in paired McNemar designs. The authors recommend power analysis before evaluation. — [Card et al. 2020, EMNLP](https://aclanthology.org/2020.emnlp-main.745/)
  - Dror et al.: the bootstrap "is less effective for small test sets". They recommend permutation/approximate randomisation for small data and name dependence between items from the same document as an open problem. — [Dror et al. 2018](https://aclanthology.org/P18-1128/)
  - Koehn: with 300-sentence test sets, a 2.0 BLEU gap is significant 65% of the time, a 0.5 gap only 12%. Correlated neighbouring items inflate variance. — [Koehn 2004](https://aclanthology.org/W04-3250/)
  - FiscalQA Pro treats 33 article clusters as the resampling unit: cluster bootstrap with 10,000 iterations, exact McNemar per model and Wilcoxon on coverage. It froze the question set before any retriever development and scored with deterministic regex/numeric nuggets, no LLM judge. — [Cymbler et al. 2026](https://arxiv.org/abs/2608.09393)
  - tinyBenchmarks: 100 curated items estimate full-MMLU accuracy within about 2% average error (IRT-based selection). Plain stratified sampling can have large error. This shows that small curated sets can be informative, though it is about estimating a level, not comparing two systems. — [Maia Polo et al. 2024, ICML](https://proceedings.mlr.press/v235/maia-polo24a.html)
- **Effect sizes reported on the target phenomena (for power planning):**
  - TALD-Bench: new-law >0.70 vs old-law <0.25 — [Huang et al. 2026](https://arxiv.org/abs/2608.14610)
  - VersionRAG legal: 67.6–74.8% vs naive RAG 20.7–26.0%; change layer +13.6 / +28.3 points — [Stuhlmann et al. 2026](https://arxiv.org/abs/2510.08109)
  - DeepKnown: +9.6 [5.7, 13.8] at n = 200 — [Wang et al. 2026](https://arxiv.org/abs/2609.18769)
  - Prior et al.: multi-provision drop 0.73 → 0.60, significant for one model only at n = 84 for that type — [Prior et al. 2026](https://arxiv.org/abs/2605.23497)
  - LawInForce-eCFR: generation 50.5% vs 53.8% with gold evidence (small effect) — [Yao et al. 2026](https://aclanthology.org/2026.aacl-long.42/)

### Inferences
- **Power calculation** (normal approximation following Miller's paired formula; two-sided α = 0.05, 80% power; both systems near 70% accuracy; ρ = correlation of per-question correctness between systems; last column adds a design effect of 1.7 for clustering, assuming about 8 questions per cluster and ICC 0.1). Minimum detectable difference in percentage points:

| n questions | ρ = 0 | ρ = 0.3 | ρ = 0.5 | ρ = 0.5, clustered |
|---|---|---|---|---|
| 40 | 28.7 | 24.0 | 20.3 | 26.5 |
| 60 | 23.4 | 19.6 | 16.6 | 21.6 |
| 80 | 20.3 | 17.0 | 14.4 | 18.7 |
| 100 | 18.2 | 15.2 | 12.8 | 16.7 |
| 120 | 16.6 | 13.9 | 11.7 | 15.3 |
| 150 | 14.8 | 12.4 | 10.5 | 13.7 |
| 200 | 12.8 | 10.7 | 9.1 | 11.8 |

  This roughly matches Miller's 13.2-point example at n = 198. The assumptions are illustrative and should be replaced by pilot estimates.
- **(judgment) Recommended size:**
  - About 100–150 natural, manually verified questions over about 25–40 provisions (clusters) from GEG/GModG and 1–3 related public rule families. This is within S5 ("200–300 too many") and comparable to DeepKnown/FiscalQA.
  - Optionally 40–80 programmatically generated controlled items. The generator gives gold, so they are cheap to annotate. They target long chains or reversal where natural data are sparse and are reported separately as exploratory.
  - Drop the 24-cell × 10 controlled grid (about 240 items). It cannot support per-cell inference anyway: about 10 items per cell gives an MDE of about 50 points.
- **(judgment) The primary hypothesis should target a stratum where large effects are plausible.** For example, the proposed system vs date-filtered RAG on transitional and date-less questions. Pre-register it as the single primary comparison and give it about 60–80 of the questions. All other system pairs and strata are secondary (Holm-corrected or reported descriptively). With five baselines and several strata, uncorrected tests would produce false positives.
- **(judgment) Credibility checklist for a small benchmark:**
  - Freeze the questions before system development (FiscalQA practice) and split dev/test by provision family.
  - Score with deterministic key fields (dates, thresholds, permitted/forbidden, regime list). For conditional answers, use ConditionalQA-style "answer + conditions" with condition F1.
  - Run k = 3–5 times per question for LLM/agent systems and average per question (Miller's variance reduction).
  - Report paired differences with clustered SEs, plus an exact McNemar or permutation test as a cross-check (Dror).
  - Get a second annotator for at least 25% of items and report agreement.
  - Release the questions under a clear licence; the Prior et al. set has none.

### Gaps
- No source was found that states a norm for benchmark size specifically in master's theses or NLLP/JURIX workshop papers. The sizes above are from recent papers in the niche.
- Miller does not quantify the minimum number of clusters for clustered SEs to be reliable. The "≥25 clusters" figure is a rule of thumb, not sourced.
- The Card et al. ACL Anthology URL was not checked beyond the local entry's confirmation of venue EMNLP 2020 (pp. 9263–9274). The Koehn URL is inferred from its Anthology ID pattern; the local entry 73 confirms venue EMNLP 2004, pp. 388–395.

## Key question 3: What do German CS master's theses in this area look like (RPTU rules, DFKI practice, scope and number of baselines), and what is feasible in 24 weeks?

### Takeaway
At RPTU, the Informatik master's thesis runs **six months** with a **900-hour** workload. The supervisor is obliged to limit topic, task and scope so it fits that time. The topic can be returned once within the first two weeks, and the title must be given in German and English. This matches the supervisor's "only the title needs to be fixed" remark. No public DFKI-specific guidance or examples were found. **(judgment)** One proposed system with 1–2 variants, 3–4 baselines and a benchmark of about 100–150 questions is a realistic scope for 24 weeks. The current five baselines plus about 400 questions plus extraction plus reconstruction engine is not.

### Cited Findings
- RPTU Prüfungsordnung Master Informatik of 17.11.2025 (Amtliche Bekanntmachung Nr. 8 of 03.12.2025), § 16 Masterarbeit und Kolloquium — [RPTU PO Master Informatik](https://www.cs.rptu.de/studium/studierende/ordnungen/inf-ma-vor/Master-PO_Informatik.pdf):
  - § 16(5): "Der Zeitraum von der Ausgabe des Themas … bis zur Ablieferung der Masterarbeit beträgt sechs Monate. Thema, Aufgabenstellung und Umfang der Masterarbeit und die Vorbereitungszeit für das Kolloquium sind von der Betreuerin oder dem Betreuer so zu begrenzen, dass der Workload von 900 Stunden eingehalten und innerhalb des Bearbeitungszeitraumes erbracht werden kann." Extension of up to three months is possible on request with the supervisor's consent.
  - § 16(6): the topic can be returned only once and only within the first two weeks.
  - § 16(8): the thesis can be written in German or English; "der Titel ist in deutscher und englischer Sprache anzugeben".
  - § 16(1): the thesis includes a colloquium (oral presentation of results).
  - § 16(3): admission requires at least 60 ECTS.
  - § 16(11): the thesis is graded by the supervisor and usually a second examiner; at least one must be a professor of the RPTU Informatik department (relevant for DFKI-supervised theses, see § 16(9) on theses carried out outside the department).
- Reference-count guidance from other German/European CS departments, collected in the local literature README: TU Berlin TKN suggests 30–40 references; Linköping asks for at least 10 peer-reviewed references; OVGU Magdeburg gives related work 5–10% of the thesis. — [TU Berlin TKN](https://www.tkn.tu-berlin.de/theses/info.shtml); [Linköping IDA](https://www.ida.liu.se/~chrke55/exjobb/writing.html); [OVGU parcio](https://parcio.ovgu.de/-p-178.html)
- Example master's theses on legal RAG found by search (not DFKI): Leiden (attributed QA for Dutch law with RAG and an automated evaluation framework), NOVA Lisbon (graph-based RAG over Portuguese legal documents), ISCTE (RAG extraction from Portuguese judgments). Each centres on one pipeline and a handful of configurations. — [Leiden LIACS](https://theses.liacs.nl/pdf/2023-2024-RedelaarFFelicia.pdf); [NOVA](https://run.unl.pt/bitstream/10362/181479/1/2023_24_Fall_47285.pdf); [ISCTE](https://repositorio.iscte-iul.pt/bitstream/10071/36334/1/master_igor_cunha_caetano.pdf). These were not read in full; the characterisation rests on search-result excerpts only.

### Inferences
- **(judgment)** Six months is about 26 weeks. The proposal's 24-week plan leaves about 2 weeks for writing slack and colloquium preparation. The 900-hour budget is about 35 h/week, with no room for a large annotation effort on top of building three systems.
- **(judgment)** The proposal's scope has: representation, LLM extraction, alignment, a reconstruction engine, 5 baselines (incl. porting VersionRAG), about 150–200 natural plus 240 controlled questions with double annotation, 4 ablations and an optional extension. That exceeds what § 16(5) asks a supervisor to allow. The supervisor's "narrowed too much" refers to the title and method commitment, and "200–300 too many" refers to the evaluation load. Both point to fewer committed components.
- **(judgment) Rough week budget for option D:**
  - Weeks 1–3: data audit of GEG family and question pilot (go/no-go).
  - Weeks 4–6: provision/amendment store and date-filtered RAG baseline.
  - Weeks 7–9: change-aware index (C).
  - Weeks 10–13: agent (B) and conditional-answer output.
  - Weeks 14–15: oracle subset (A) and freeze.
  - Weeks 16–19: test runs (k = 3–5) and analysis.
  - Weeks 20–24: writing.
  - Annotation of about 120 questions runs in parallel from week 2 (≈ 20–30 min per question incl. verification ≈ 40–60 h, plus second review of 25%).
  - These per-item times are estimates, not sourced.
- **(judgment) Baselines:** three are enough and defensible:
  - plain dense/hybrid RAG over all versions (floor);
  - as-of date-filtered RAG (Prior et al. 2026 style; strong);
  - ordered-evidence long-context LLM, i.e. "give the LLM the change history" (S3d).
  - VersionRAG becomes optional and time-boxed. Consolidate-then-retrieve can be dropped, because historical consolidated GEG versions already exist, so date-filtered RAG over them *is* consolidate-then-retrieve with gold consolidation.

### Gaps
- No DFKI-specific thesis guidelines or list of DFKI master's theses on RAG were found. Ask the supervisor for 1–2 recent example theses from the group.
- Whether the student is enrolled under the 2025 PO or an older PO (e.g. the 2018 PO for Informatik/Sozioinformatik) was not determined. The six-month rule should be confirmed for the applicable PO.
- The thesis start date is unknown, which affects workshop timing (Key question 4).

## Key question 4: Which option best fits a follow-up workshop or conference paper (NLLP 2027, JURIX 2027, ICAIL)?

### Takeaway
NLLP takes 8-page long and 4-page short papers, lists legal IR/QA "incl. retrieval-augmented generation" and groundedness as topics, and allows non-archival submissions. An empirical comparison of index-time vs query-time amendment reasoning with conditional answers (D/B/E) fits NLLP best. A representation-centred A fits JURIX. No 2027 calls are published yet. Past cycles suggest NLLP deadlines in August and JURIX deadlines in early September, which fit a thesis finishing in mid-2027. An ICAIL 2027 deadline around January 2027 (unverified) would be too early.

### Cited Findings
- NLLP 2026 (at EMNLP 2026): long papers up to 8 pages, short up to 4. Topics include "Information retrieval and question-answering (incl. retrieval-augmented generation)" and groundedness/attributability. Non-archival submissions are accepted. The submission deadline was 11 Aug 2026 and the workshop 28/29 Oct 2026. — [ACL portal NLLP 2026 CfP](https://www.aclweb.org/portal/content/nllp-2026)
- LegalSearch-R1 appeared at NLLP 2026 (the proceedings hold a one-page abstract). Prior et al. 2025's consolidation paper and Etcheverry et al. 2024 appeared at NLLP, so the amendment/temporal topic has a track record there. — [LegalSearch-R1](https://arxiv.org/abs/2605.25920); [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/); [Etcheverry et al. 2024](https://aclanthology.org/2024.nllp-1.13/)
- No NLLP 2027 call was found. ACL's joint call for 2027 workshop proposals (EACL, COLING, NAACL, ACL, EMNLP 2027) had a proposal deadline of 4 Sep 2026. — [ACL joint call for workshop proposals 2027](https://www.aclweb.org/portal/content/joint-call-workshops-proposals-2027)
- JURIX 2026: Toulouse, 8–10 Dec 2026, paper submission 5 Sep 2026. JURIX 2025 had long/short/poster tracks with a deadline of 4 Sep, extended to 11 Sep 2025. SAT-Graph RAG's short version appeared at JURIX 2025 (6 pages). No JURIX 2027 call was found. — [JURIX 2026 CfP](https://jurix.nl/?p=705); [JURIX 2025 call](https://jurix2025.di.unito.it/calls/papers); [de Martim 2025](https://arxiv.org/abs/2505.00039)
- ICAIL 2027: IAAIL invited bids, with a "strong preference" for June 2027. An aggregator lists Vienna, submission 28 Jan 2027 and conference 5 Jul 2027; this is not confirmed by an official source and conflicts with the June preference. Prior et al. appeared at ICAIL 2026. — [IAAIL call for bids](https://groups.google.com/g/jurix-foundation/c/tMDTuYhFqN4); [myhuiban aggregator](https://www.myhuiban.com/conference/5671.md)

### Inferences
- **(judgment)** D (or B with E) gives a clean empirical story for an 8-page NLLP long paper: one task (date-sensitive QA over amended German regulation), three architectural choices, a released benchmark of about 100–150 items with a clear licence, and a failure analysis. E alone suits a 4-page short paper or resource paper.
- **(judgment)** JURIX's audience values formal models of norm change (Governatori, Palmirani). A paper on A, or on F with the deterministic tool layer, fits JURIX better and could cite the BMJ drafting operations.
- **(judgment)** If the thesis runs about Jan–Jun 2027, ICAIL 2027 (if the deadline is about Jan 2027) is not reachable with results. NLLP 2027 (if about Aug 2027) and JURIX 2027 (if about early Sep 2027) are. Results frozen around week 19 would allow a workshop draft in parallel with thesis writing.

### Gaps
- 2027 deadlines for NLLP, JURIX and ICAIL are not published; dates above are extrapolations from prior cycles.
- Whether DFKI or the supervisor has a venue preference is unknown.

## Key question 5: Which broader thesis titles keep the options open?

### Takeaway
Under RPTU § 16(8) the title must be fixed at registration in German and English. The title should therefore name the problem (questions over amended rules, date-sensitive answers) and not the method (deterministic scope-aware reconstruction). Three candidates are below; all are **(judgment)**.

### Cited Findings
- The supervisor asked to "stay a little bit more flexible in the title"; only the title must be fixed for registration. — local file `Docs/Summarized Idea/Summarized Idea.md` ("Comments from Darko")
- The title must be given in German and English. — [RPTU PO Master Informatik § 16(8)](https://www.cs.rptu.de/studium/studierende/ordnungen/inf-ma-vor/Master-PO_Informatik.pdf)
- Open item 1 in `Docs/open-items.md` lists "a broader title" as not yet done.

### Inferences
**(judgment) Candidate titles** (English / German):
1. **"Question Answering over Amended Regulations: Change-Aware Retrieval and Reasoning with Large Language Models"** / „Fragebeantwortung über geänderte Regelwerke: Änderungsbewusstes Retrieval und Schlussfolgern mit Large Language Models"
   - Covers A–F. It does not commit to RAG vs agent vs reconstruction. "Regulations" fits GEG and organizational rules.
2. **"Which Rule Applies? Date-Sensitive Answers from Evolving Regulatory Documents"** / „Welche Regel gilt? Zeitabhängige Antworten aus sich ändernden Regelwerken"
   - Puts E (conditional, date-sensitive answers) and transitional applicability in front. It is still method-neutral.
3. **"Amendment-Aware Retrieval-Augmented Generation for Evolving Legal and Regulatory Texts"** / „Änderungsbewusste Retrieval-Augmented Generation für sich weiterentwickelnde Rechts- und Regeltexte"
   - Closest to the current proposal's community (RAG). "RAG" may be read as excluding agentic designs, which S3b explicitly allows, so titles 1 or 2 are safer.

Avoid in the title: "deterministic", "reconstruction", "partial supersession", "SecondBrain", and a specific dataset name. Keep these for the abstract and the research questions, which can still change after registration.

### Gaps
- Whether the RPTU examination office allows minor title changes after registration was not found in § 16. Confirm with the Prüfungsamt or the supervisor.
