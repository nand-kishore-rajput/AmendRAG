# 08. FiscalQA Pro (Temporal Misgrounding in Legal RAG): summary by page

Paper: [fiscalqa-pro.pdf](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf) (13 pages) · Entry: [entry.md](../08-cymbler-2026-fiscalqa-pro/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=1)): Title, authors, Abstract, 1. Introduction (Motivation; Phenomenon: temporal misgrounding, causes 1–2)
- [Page 2](#page-2) ([PDF p. 2](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=2)): 1. Introduction (cont.: cause 3, Research question, Contributions, Positioning); 2. Related Work (Legal benchmarks; Enterprise grounded reasoning; Agentic retrieval and nugget-based scoring; start of Temporal grounding in NLP)
- [Page 3](#page-3) ([PDF p. 3](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=3)): 2. Related Work (cont.: Temporal grounding in NLP; French legal NLP); 3. Why Static RAG Fails on Legal QA; 3.1 Structural Properties of Legal Corpora That Defeat Static Retrieval; 3.2 A Taxonomy of Temporal Misgrounding Failure Modes; 3.3 Why This Is Not Solved by Larger or More Recent LLMs
- [Page 4](#page-4) ([PDF p. 4](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=4)): 3.3 (end); 4. Corpus Construction; 4.1 Temporally-Versioned Tax Legislation; 4.2 Version-Aware Jurisprudence Linking; 5. Benchmark Design; 5.1 Question Regimes (R1–R4 start)
- [Page 5](#page-5) ([PDF p. 5](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=5)): 5.1 (R4 end); 5.2 Nugget-Based Scoring (incl. Article-nugget leakage; Why nuggets, not LLM-as-judge?); 5.3 Parametric Knowledge Filter (incl. Current-version divergence filter); 5.4 Question Curation (start)
- [Page 6](#page-6) ([PDF p. 6](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=6)): 5.4 Question Curation (cont.: Selection criteria; Frozen evaluation set; Nuggets and answers: fully manual; Parametric filter, in practice; Residual leakage; Why 209 questions?); 6. Experiments; 6.1 Controlled Experiment: Temporal Drift (Design, start)
- [Page 7](#page-7) ([PDF p. 7](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=7)): 6.1 Controlled Experiment (cont.: models, Conditions A/B/C, Metric, Hypotheses); 7. Results; 7.1 Corpus Quality; 7.2 Controlled Experiment Results (start)
- [Page 8](#page-8) ([PDF p. 8](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=8)): Table 1 (main results) with caption and notes; 7.2 Controlled Experiment Results (cont.: Control condition (well-formedness); The operative result: end-to-end retrieval; Significance (cluster-aware), start)
- [Page 9](#page-9) ([PDF p. 9](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=9)): 7.2 (cont.: Significance; Windowing policy; Failure-mode distribution); 8. Conclusion; 9. Limitations and Future Work (Scope and civil-law generalization; Question scale; Failure modes evaluated)
- [Page 10](#page-10) ([PDF p. 10](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=10)): Impact Statement; References (full list); Appendix A. Corpus and Benchmark Statistics (intro)
- [Page 11](#page-11) ([PDF p. 11](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=11)): Appendix A (cont.: endpoint caveats, Table 2, Table 3); Appendix B. Version-Aware Jurisprudence Linking; B.1 Construction (Source decisions; Citation extraction and version selection; Output)
- [Page 12](#page-12) ([PDF p. 12](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=12)): Table 4; B.1 (end); B.2 Quality Audit (Precision; Failure modes; Cross-validation against Judilibre visa; Manual gold-standard recall; Limitations and next step); Appendix C. Case Study: Temporal Misgrounding on Article 219 CGI (start)
- [Page 13](#page-13) ([PDF p. 13](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=13)): Figure 1; Appendix C (end); Appendix D. Reproducibility; Appendix E. Control Condition (Well-Formedness)

## Page 1

[PDF p. 1](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=1)

**Sections on this page:** Title, authors, Abstract, 1. Introduction (Motivation; Phenomenon: temporal misgrounding, causes 1–2)

### Summary
- Title: "Temporal Misgrounding in Legal RAG: A Versioned-Corpus Benchmark for French Tax Law" by Rose Cymbler, Daniel Guez (Talia, Paris) and Laurent Fabre (Databricks); ICML 2026 Workshop on AI for Law (AI4Law), Seoul; arXiv:2608.09393v1 (10 Aug 2026).
- Abstract defines **temporal misgrounding**: systematically retrieving and citing the *currently in-force* version of a legal article when an earlier or future version applies. The authors argue legal QA is a *temporally-indexed* retrieval problem, not a static-corpus one.
- Introduces **FiscalQA Pro**: a versioned corpus of 32,436 article-versions of the French tax code (93 years, 1938–2031), plus an "all-model-hard" temporal-reasoning track of 209 scored, expert-reviewed questions on 33 CGI articles (221 released; 12 flagged out of scope).
- At selection time, no evaluated model recovered the date-applicable answer closed-book in any of four sampling draws; the current in-force text lacks the gold value for all but one scored question.
- Scoring is deterministic via atomic "nuggets" (regex and numeric-with-tolerance), never LLM-as-judge, because a judge "would inherit the temporal bias it is meant to score".
- Headline results over 11 models (5 frontier closed-API + Gemini 2.5 Pro substitute + 5 open-weight): LLM-only 3.0% mean strict; static current-version RAG 2.7%, retrieving the date-applicable version 0% of the time; end-to-end retriever over a multi-version index 98.3% mean strict; oracle-article ablation 99.1%, so the residual gap is first-stage recall, not version selection. Also releases a 69,208-link version-aware jurisprudence dataset, plus code and model responses.
- Introduction motivation: legal-NLP benchmarks (LegalBench, LEXTREME, JuriBERT) implicitly assume a static corpus; tax law breaks this because finance laws (lois de finances) amend statutes yearly. Example: the 2018 standard corporate income tax rate was 33 1/3%, not the current 25%, yet an LLM, with or without current-corpus RAG, returns 25%.
- Root causes listed here: (1) parametric recency bias (training snapshots overrepresent recent law); (2) no temporal conditioning in retrieval (dense retrievers ignore the date implied by the query). The third cause continues on page 2.

### Key terms / numbers
- Temporal misgrounding: substituting the currently in-force version for the version applicable at the question's date.
- Corpus: 32,436 article-versions, 1938–2031; 69,208 jurisprudence links.
- R3: 209 scored / 221 released questions, 33 CGI articles.
- Mean strict accuracy: A (LLM-only) 3.0%, B (static RAG) 2.7%, C-prod 98.3%, C-oracle 99.1%.
- Code/data: github.com/rosecymbler/fiscal-fr-bench

## Page 2

[PDF p. 2](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=2)

**Sections on this page:** 1. Introduction (cont.: cause 3, Research question, Contributions, Positioning); 2. Related Work (Legal benchmarks; Enterprise grounded reasoning; Agentic retrieval and nugget-based scoring; start of Temporal grounding in NLP)

### Summary
- Third root cause, **article-number aliasing**: article numbers persist across versions (e.g., CGI art. 219 exists in every version), so naive retrieval cannot tell which version is meant.
- Research question: on legal questions whose date-applicable answer differs from current law, how much does temporal misgrounding limit the accuracy of state-of-the-art LLMs and RAG? The regime is isolated deliberately, so the reported gaps hold for that regime only, not as an average over all legal QA.
- Hypothesis (H): temporal validity is a first-order axis of legal grounding; conditioning retrieval on the query's temporal context closes most of the gap, and an end-to-end retriever (not just an oracle) achieves this.
- Contributions: (i) a characterisation of temporal misgrounding with four sub-modes; (ii) a versioned corpus of 32,436 CGI/LPF article-versions (1938–2031, incl. future-effective) plus 69,208 jurisprudence links (98–99% precision); (iii) a benchmark whose R3 track has 209 scored questions in a four-regime framework, with deterministic nugget scoring (R2/R4 released too); (iv) a controlled three-condition experiment (LLM-only / static RAG / version-aware RAG).
- Positioning: extends OfficeQA Pro's deterministic grounded-reasoning method to documents *revised in place* rather than appended, with the application date as a first-class retrieval signal. Unlike SAT-Graph RAG (ontology-driven knowledge graph), it needs only explicit version indexing and date-conditioned retrieval. Tax law was chosen because it maximises the phenomenon.
- Related work, legal benchmarks: LegalBench (162 tasks, English, mostly no temporal indexing), LEXTREME (18 tasks, 24 languages), LEXam (340 EN/DE law exams; fixed legal state), JuriBERT, ClaimRAG-LAW. None explicitly evaluates temporal drift.
- Enterprise grounded reasoning: OfficeQA Pro has 133 questions over an 89,000-page U.S. Treasury Bulletin corpus with deterministic scoring. Frontier LLMs score <5% from parametric knowledge, 12% with web access, and 34.1% with direct corpus access.
- KARL / KARLBench (Databricks) has six search regimes and nugget-based scoring, but its nugget check is still LLM-as-judge. FiscalQA Pro adopts the nugget decomposition but removes the judge: nuggets are limited to regex-matched article IDs and tolerance-matched numeric values. Temporal QA work (Piryani et al. survey; TempLAMA; TimeQA) begins at the bottom of the page.

### Key terms / numbers
- Three root causes: parametric recency bias; absence of temporal conditioning in retrieval; article-number aliasing.
- OfficeQA Pro: 133 questions; <5% / 12% / 34.1% (parametric / web / corpus).
- LegalBench 162 tasks; LEXTREME 18 tasks, 24 languages; LEXam 340 exams.

## Page 3

[PDF p. 3](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=3)

**Sections on this page:** 2. Related Work (cont.: Temporal grounding in NLP; French legal NLP); 3. Why Static RAG Fails on Legal QA; 3.1 Structural Properties of Legal Corpora That Defeat Static Retrieval; 3.2 A Taxonomy of Temporal Misgrounding Failure Modes; 3.3 Why This Is Not Solved by Larger or More Recent LLMs

### Summary
- Temporal NLP: TempLAMA and TimeQA find that LLMs default to the most recent fact seen in training; FreshQA (Vu et al.) covers dynamic open-domain QA; LexTime covers event ordering in U.S. complaints. SAT-Graph RAG handles point-in-time legal queries via a knowledge graph, but only as a qualitative case study on the Brazilian Constitution.
- Concurrent work: Fan et al. (2026a) diagnose training-cutoff bias and missing temporal constraints in legal search agents (13-task RL benchmark). Prior et al. (2026) release 312 expert-validated German statutory QA pairs with version-filtering RAG. FiscalQA Pro differs in three ways: deterministic scoring (Prior et al. use an LLM judge that "inherits the very temporal bias it scores"), fine-grained version indexing (32,436 versions incl. future-effective), and an all-model-hard filter over 11 models. "Temporal misgrounding" is meant as an umbrella term covering their post-cutoff staleness and recency bias.
- French legal resources: Légifrance API (DILA/PISTE), Judilibre (Cour de cassation), Arianeweb (Conseil d'État); provenance is kept at the article-version level.
- Section 3 argues the failure is structural: it comes from properties of (i) the corpus, (ii) retrieval architectures and (iii) LLM priors.
- (P1) Same identifier, different content: CGI art. 219's corporate rate was 33 1/3% (2018), 31% (2019), 28% (2020), 26.5% (2021), 25% (2022 onward). `cid` is stable but (article_id, version_id) pairs vary; a single-snapshot index collapses this. (P2) Date-dependent correctness: each version has `date_debut`/`date_fin`; correctness is binary and depends on the date. (P3) Cross-version semantic similarity: successive versions are near-identical and their embeddings are mutual nearest neighbours.
- Taxonomy of four failure modes: **current-law substitution** (dominant); **future-law leakage** (a not-yet-in-force VIGUEUR_DIFF version returned for a present-tense question); **wrong-amendment resolution** ("version prior to law X" gives the current or an arbitrary version); **multi-version confusion** (a before/after comparison collapses to one version). Only the first is observed; the other three need question types outside the single-anchor R3 set.
- Section 3.3: bigger or newer LLMs won't fix it, because (i) recency bias is structural, (ii) the historical volume is very large (30k+ versions) and memorising it does not solve P3, and (iii) such questions are easy to recognise but hard to answer without a version-indexed corpus. The fix is structural: version indexing and date-conditioning.

### Key terms / numbers
- P1/P2/P3: same identifier different content; date-dependent correctness; cross-version semantic similarity.
- Art. 219 rate series: 33 1/3% → 31% → 28% → 26.5% → 25%.
- Prior et al. (2026): 312 German statutory QA pairs; Fan et al. (2026a): 13-task RL benchmark.

## Page 4

[PDF p. 4](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=4)

**Sections on this page:** 3.3 (end); 4. Corpus Construction; 4.1 Temporally-Versioned Tax Legislation; 4.2 Version-Aware Jurisprudence Linking; 5. Benchmark Design; 5.1 Question Regimes (R1–R4 start)

### Summary
- The corpus is built in two stages: extracting versioned tax legislation, then linking court decisions to article versions. Both are fully reproducible from public sources with the released scripts.
- Source: the CGI (Code général des impôts), its four annexes, and the LPF (Livre des procédures fiscales), taken from the PISTE Légifrance API. `/consult/getArticleByCid` returns an article's full version history (vs. `/consult/getArticle`, which returns only the current one). Each version has its own `LEGIARTI...` id under a stable `cid`.
- Pipeline: enumerate cids per LEGITEXT code via the table of contents, call `getArticleByCid` per cid, and upsert each version with `date_debut`, `date_fin`, `etat` (in force, modified, repealed, future-effective) and full text. The pipeline is idempotent.
- Output: 32,436 article-versions across six tax codes. The CGI alone has 21,040 versions over 3,696 articles (5.69 versions per article on average; art. 81, tax-exempt income, has the most at 94). The span runs from 1938 (LPF) to 2031 (CGI articles deferred by recent finance laws): 93 years.
- Jurisprudence linking (4.2): a regex extractor (proximity veto + fiscal-context filter) resolves citations against the article index and intersects them with date ranges. This gives 69,208 links across 32,034 decisions, with 98–99% link-level precision and 83–93% decision-level recall on jurisdictional sources. It serves only as weak supervision for R1/R4 (details in App. B).
- Benchmark: four regimes, R1–R4, inspired by KARLBench. The focus is R3: 209 scored questions across 33 CGI articles (221 released). Twelve are excluded: 4 whose value is an annually INSEE-indexed figure, plus 8 curation errors or ill-posed items. R2 (43 q) and R4 (209 q) are released as extra tracks.
- R1 Citation Extraction: identify the CGI/LPF article grounding a court decision, scored by exact match on `cid`. R2 Deterministic Computation: e.g. CIT on a €1.2M FY2024 profit gives €300,000 (×25%). R3 Temporal Reasoning (key contribution): the answer depends on the version applicable at a date. It has two required nuggets (article + exact value) plus a retrieval provenance check. Example: the standard CIT rate for FY opening on or after 1 Jan 2018 gives nuggets art_219_CGI (regex `\b219\b`) and 33.333%. Art. 219 is used only for clarity; the scored set targets less-memorised articles.
- R4 Multi-Document Synthesis (start): combine CGI, BOFiP (administrative doctrine) and case law.

### Key terms / numbers
- 32,436 versions; CGI 21,040 versions / 3,696 articles / 5.69 avg; art. 81 = 94 versions.
- Jurisprudence: 69,208 links, 32,034 decisions, 98–99% precision, 83–93% decision-level recall.
- R2: 43 q; R3: 209 scored / 221 released; R4: 209 q.
- `etat` values: in force, modified, repealed, future-effective.

## Page 5

[PDF p. 5](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=5)

**Sections on this page:** 5.1 (R4 end); 5.2 Nugget-Based Scoring (incl. Article-nugget leakage; Why nuggets, not LLM-as-judge?); 5.3 Parametric Knowledge Filter (incl. Current-version divergence filter); 5.4 Question Curation (start)

### Summary
- R4 is scored with 3–7 nuggets per question (article, rate, doctrine reference, grounding decision).
- Scoring formula: score(r, N) = (1/|N|) Σ_i 1[n_i ∈ r]. Matching uses regex for identifiers, numeric-with-tolerance after normalisation (French thousands separators, decimal comma) for values, or exact string, and never an LLM. Also reported: **strict** (both required nuggets hit) and **provenance** (the date-applicable gold version is among the retrieved versions: the single article for B and C-or, the top-5 for C-prod).
- Article-nugget leakage: the article regex already matches the prompt for 175 of 209 questions (83.7%), so coverage is driven by the value nugget. Value-only coverage tracks strict within 1 point pooled (A 3.0%, B 2.7%, C-or 99.2%, C-prod 98.5%). C-prod also gets the article number in 83.7% of queries, so the article-recall figures are conditioned on that.
- Against LLM-as-judge: frontier LLMs share a temporal bias, so a judge could accept a wrong-date value that matches its own prior. Deterministic nuggets avoid this at the cost of expressivity. Qualitative choices (article, discriminating value, tolerance) are fixed at annotation time against the versioned text, so disagreements are settled by re-reading the corpus.
- Parametric filter (following OfficeQA Pro): each candidate is put to every evaluated LLM without corpus or web, and dropped if any model states the gold value in any of four draws. The authors tightened this to all eleven models, so the set is all-model-hard, not just all-frontier-hard.
- Current-version divergence filter (LLM-free): a regex drops candidates whose gold value still appears verbatim in the current in-force text. 208/209 scored questions lack the value in the current text; one exception is kept as a control. The authors state explicitly that **Condition B fails partly by construction**; the falsifiable part of H2 is its provenance and ceiling, not the low strict score.
- Question curation: candidate drift points are found automatically (`r3_factory.py` scans for value transitions between consecutive versions; `r3_worksheet.py` emits a sheet of article, transition date, before/after values). The authors then write every question, date anchor, answer and nugget. A qualified French tax professional reviewed the whole set. Some questions come from an internal pool (Fiscal-FR-Bench v1, proprietary); the release is named Fiscal-FR-Bench v0 (footnote 3).

### Key terms / numbers
- score(r, N) = (1/|N|) Σ 1[n_i ∈ r]; strict = both required nuggets; provenance = gold version retrieved.
- Article nugget leaks in 175/209 (83.7%).
- Value-only coverage: A 3.0, B 2.7, C-or 99.2, C-prod 98.5 (%).
- Divergence filter: 208/209 lack the gold value in the current text.

## Page 6

[PDF p. 6](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=6)

**Sections on this page:** 5.4 Question Curation (cont.: Selection criteria; Frozen evaluation set; Nuggets and answers: fully manual; Parametric filter, in practice; Residual leakage; Why 209 questions?); 6. Experiments; 6.1 Controlled Experiment: Temporal Drift (Design, start)

### Summary
- Selection criteria: 209 scored questions on 33 CGI articles across seven sub-domains (IR; local business/housing taxes IFER, CFE, TH, TSE; betting and gaming; indirect taxes; BIC/agricultural/cross-border; wage tax; ISF). All refer to articles whose content changed between 1989 and 2025. The questions target obscure, non-rounded parameters (indexed allowances, thresholds, IFER tariffs) rather than headline rates such as art. 219 or art. 197.
- Frozen set: the 209 questions were frozen before any retriever or reranker development (`killer_qids_v2.txt`). Exclusions (listed in `excluded_qids_scope.txt`): 4 on art. 199 undecies A (INSEE-indexed ceiling published via BOFiP) plus 8 from the full-set review. A fiscal reranker trained on disjoint articles gave no top-1 gain and is not part of C-prod.
- Nuggets are fully manual: per question, an article regex and a numeric-with-tolerance exact date-applicable value. Strict accuracy therefore requires the correct-date value, while version selection is measured separately by provenance, so the two metrics are decoupled. All 221 answers were cross-checked verbatim against the corpus and reviewed by a tax professional. Jurisprudence links are never used as R3 ground truth.
- Parametric filter in practice: at evaluation, mean Condition A strict is 3.0% (cluster-bootstrap 95% CI [1.4, 4.7]). The variance comes from Anthropic default temperatures, GPT-5.x non-determinism at temperature 0, and the other models' deterministic draws at temperature 0. The authors argue this makes the filter conservative.
- Residual leakage: at evaluation time, at least one model produced the gold value in Condition A for 37/209 questions (17.7%). Per-model counts range 0–25, highest for GPT-5.5 (25) and Opus 4.7 (16). The authors attribute this to sampling drift and value reconstruction, not memorisation, and say the B→C comparison is unaffected.
- Why 209: the original R3 had k=35 on 10 articles. After reviewer feedback it was extended to 221 curated questions (209 scored) on 33 articles with the same protocol, which allows model-ranking comparisons (frontier vs. open-weight) as well as condition gaps.
- 6.1 Design (start): three retrieval conditions on k=209 with 11 answer models. The frontier models are Claude Opus 4.7, Opus 4.8, Sonnet 4.6, GPT-5.4 and GPT-5.5, plus Gemini 2.5 Pro as a substitute because Gemini 3 Pro Preview was rate-limited.

### Key terms / numbers
- 33 articles, 7 sub-domains, drift 1989–2025.
- Cond A strict 3.0% [1.4, 4.7].
- Residual leakage: 37/209 (17.7%); GPT-5.5 25, Opus 4.7 16.
- Original R3: k=35, 10 articles → 221/209, 33 articles.

## Page 7

[PDF p. 7](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=7)

**Sections on this page:** 6.1 Controlled Experiment (cont.: models, Conditions A/B/C, Metric, Hypotheses); 7. Results; 7.1 Corpus Quality; 7.2 Controlled Experiment Results (start)

### Summary
- Open-weight models: Mistral Large 2407, Llama 4 Maverick, Qwen 3 235B, Gemma 3 27B, GLM 5.2, run via OpenRouter and Together AI. Two Opus and two GPT-5 generations test whether newer generations close the gap from parametric knowledge (they do not). The open-weight models test whether scale or provider matters (it does not).
- **Condition A (LLM-only):** parametric knowledge only, one evaluation draw per question. **Condition B (static RAG):** current-version-only CGI corpus, but retrieval uses the gold `cid`. This is charitable to the baseline, so the A/B ≪ C gap is a lower bound.
- **Condition C (versioned corpus):** a version layer returns the version applicable at the question's date. **C-or (oracle)** uses the gold `cid` and isolates version selection. **C-prod (end-to-end)** finds both article and version with no oracle. Its dense channel is a domain-adapted encoder over a chunked multi-version index (three versions per cid: first, median and last by `date_debut`, excluding MODIFIE_MORT_NE stillborn versions). Its sparse channel is BM25, fused with dense by reciprocal-rank fusion, with no cross-encoder rerank. The top-5 unique articles go to the version layer, which resolves the date-applicable version.
- Metric: coverage, strict and provenance per question, averaged over k=209 per model or pooled over 11 models.
- Hypotheses: **H1** A has low strict accuracy across scales and providers, with non-trivial coverage from easy article nuggets. **H2** B has 0% provenance and <10% strict. The near-zero strict score is a construction check; the falsifiable parts are the 0% provenance and the <10% ceiling, since a model could re-derive a historical value, e.g. by un-indexing a threshold. **H3** C-or >80% strict and 100% provenance, meaning version selection is the bottleneck. **H4** a realistic top-5 retriever nearly reaches the C-or ceiling, and the residual is recall@5, not top-1 reranking.
- 7.1 Corpus quality: Table 2 shows a mean of 4.02 versions per cid; art. 81 has 94 versions.
- 7.2 (start): A is 3.0% mean strict [1.4, 4.7], by construction of the tightened filter. B is 2.7% [1.3, 4.8], statistically indistinguishable from A, with 0% date-applicable provenance. It fails "confidently", grounding on a real but inapplicable version. Both are described as construction checks.

### Key terms / numbers
- C-prod: hybrid dense (domain-adapted encoder) + BM25, RRF, top-5 articles, 3 versions/cid in the index.
- H1–H4 as above; H3 threshold >80% strict.
- A 3.0% [1.4, 4.7]; B 2.7% [1.3, 4.8]; B provenance 0%.
- Mean versions per cid: 4.02.

## Page 8

[PDF p. 8](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=8)

**Sections on this page:** Table 1 (main results) with caption and notes; 7.2 Controlled Experiment Results (cont.: Control condition (well-formedness); The operative result: end-to-end retrieval; Significance (cluster-aware), start)

### Summary
- **Table 1** gives coverage, strict and provenance per model and condition on k=209. Means over 11 models: coverage A 49.7 / B 51.0 / C-or 99.5 / C-prod 99.1; strict A 3.0 / B 2.7 / C-or 99.1 / C-prod 98.3; provenance B 0 / C-or 100 / C-prod 99.
- Per-model strict highlights: A is highest for GPT-5.5 (12.0) and Opus 4.7 (7.7); B is highest for Opus 4.7 (10.5) and GPT-5.5 (8.1). C-or ranges from 94.7 (Qwen 3 235B) to 100.0 (all five Claude/GPT frontier models). C-prod ranges from 95.2 (Gemma 3 27B) to 99.5 (Opus 4.7, GPT-5.5).
- Caption details: all conditions share the same labelled-article prompt with an 8,000-char/article query-windowed budget, and the gold value lies within the window for all 209 questions. C-or and C-prod therefore differ only in the number of retrieved articles. Gemini 2.5 Pro (†) substitutes for the rate-limited Gemini 3 Pro Preview, and its C-prod ran via OpenRouter. Gemini 2.5 Pro and GLM 5.2 had 22 provider-side empty responses in total, scored as failures. Qwen 3 235B (‡) replaced Qwen 2.5 72B, which was used at selection but later retired; its Cond A strict is 0.0%.
- Control condition: C-or changes only the served version of the same article and reaches 99.1% strict, so the questions are answerable. On the single non-drifted question, B answers correctly. B's failure is therefore version drift, not ill-posed questions or a broken pipeline.
- Operative result: C-prod (no oracle) reaches **98.3% mean strict** (CI [95.9, 99.6]). All 11 models exceed 95% in point estimates (95.2–99.5%), every per-model clustered CI stays above 89%, and the gold version is in the top-5 for 99% of questions.
- The oracle ablation C-or reaches 99.1% (CI [98.4, 99.9]) at 100% provenance. The 0.8-point C-or → C-prod gap is first-stage recall: the only provenance miss is art. 1417 (2 questions). The authors' conclusion is that once the corpus is versioned, the bottleneck is article recall, not date resolution; a cross-encoder reranker adds nothing.
- Significance (start): 11 models answer the same questions, and the questions cluster by article (33 clusters; 34 questions on art. 1466 A alone). The model is therefore the unit of inference, with bootstrap resampling over articles.

### Key terms / numbers
- Mean strict: A 3.0, B 2.7, C-or 99.1, C-prod 98.3 (%).
- Provenance: B 0, C-or 100, C-prod 99 (%).
- C-prod CI [95.9, 99.6]; C-or CI [98.4, 99.9]; gap 0.8 pt (art. 1417 miss).
- Prompt budget: 8,000 chars/article.

## Page 9

[PDF p. 9](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=9)

**Sections on this page:** 7.2 (cont.: Significance; Windowing policy; Failure-mode distribution); 8. Conclusion; 9. Limitations and Future Work (Scope and civil-law generalization; Question scale; Failure modes evaluated)

### Summary
- Significance: the bootstrap uses 10,000 iterations, seed 42. B → C-or and B → C-prod gains are significant for every model (exact two-sided McNemar, 11 tests, all p < 10^-55). Per-model Wilcoxon tests on coverage agree. The C-or → C-prod coverage difference is small and not uniformly significant, consistent with the 1% recall@5 ceiling. Pooled strict CIs: A 3.0 [1.4, 4.7], B 2.7 [1.3, 4.8], C-or 99.1 [98.4, 99.9], C-prod 98.3 [95.9, 99.6].
- Leave-one-article-out on pooled C-prod strict ranges from 98.1% (dropping art. 1519 A) to 99.2% (dropping art. 1417), so no single article drives the result.
- Windowing policy: each retrieved article is served as its head plus the most query-relevant passages, capped at 8,000 chars, applied the same way to B, C-or and C-prod. A pre-scoring check confirms the gold value is inside the window for all 209 questions. This fixes an earlier 6,000-char head-truncation artefact (arts. 158, 1605 bis, 261, 83). Full-text prompting hurts C-or on long articles because of long-context distraction.
- Failure modes: B retrieves the current version 100% of the time, so 100% of B's errors are current-law substitution.
- Conclusion: restates the three structural causes and the results (3.0% / 2.7% / 98.3% / 99.1%), with the residual 0.8-point gap in first-stage recall. The authors argue legal QA should be reframed as temporally-indexed retrieval, and release everything except the fine-tuned encoder weights.
- Limitations, scope: French tax law only. The authors claim the phenomenon is structural to civil-law statutory retrieval and that the method layer is jurisdiction-agnostic. Similar versioned APIs exist (Fedlex, Gesetze-im-Internet, Justel, Légilux), Prior et al.'s German study shows the same phenomenon, and a Swiss Fedlex replication is the next step.
- Question scale: 221 (209 scored), up from 35. This is still smaller than LegalBench (162 tasks) or KARLBench (2,000+); the authors chose expert-reviewed questions over synthetic scaling (cf. OfficeQA Pro's 133).
- Failure modes evaluated: the single-anchor R3 set exercises only current-law substitution. Future-effective (VIGUEUR_DIFF), "version prior to law X" and two-version comparison questions are left to v1; the corpus's VIGUEUR_DIFF versions up to 2031 already make future-law-leakage questions possible. R1–R3 test rule application, not legal interpretation; R4 is a first step toward interpretation.

### Key terms / numbers
- McNemar: 11 tests, all p < 10^-55.
- Leave-one-article-out C-prod: 98.1%–99.2%.
- Window: 8,000 chars/article (was 6,000).
- KARLBench 2,000+ questions; LegalBench 162 tasks.

## Page 10

[PDF p. 10](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=10)

**Sections on this page:** Impact Statement; References (full list); Appendix A. Corpus and Benchmark Statistics (intro)

### Summary
- Impact statement: the work targets a reliability failure of legal AI, and better temporal correctness reduces confidently-wrong outputs in high-stakes settings (tax compliance, legal research). The corpus is built from public legislation and case law with no personal data. Outputs should be verified by a qualified professional and are not legal advice.
- References (single page, 19 entries): notable are LegalBench, LEXTREME, LEXam, JuriBERT, OfficeQA Pro (Opsahl-Ong et al., arXiv:2603.08655), KARL (Databricks, arXiv:2603.05218), SAT-Graph RAG (de Martim, JURIX 2025), TempLAMA, TimeQA, FreshLLMs, LexTime, the temporal QA survey (Piryani et al.), and concurrent works Fan et al. 2026a ("Can LLMs time travel?", arXiv:2605.25920) and Prior et al. 2026 ("Asking for an old friend", arXiv:2605.23497). Also cited: the versioned-legislation portals Fedlex, Gesetze im Internet, Justel and Légilux (accessed July 2026).
- Appendix A intro: Table 2 gives a per-code breakdown (versions, distinct cids, versioning depth) and Table 3 the distribution of the 209 R3 questions across articles and sub-domains (both on page 11).

### Key terms / numbers
- Concurrent temporal-legal works: Fan et al. 2026a; Prior et al. 2026.

## Page 11

[PDF p. 11](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=11)

**Sections on this page:** Appendix A (cont.: endpoint caveats, Table 2, Table 3); Appendix B. Version-Aware Jurisprudence Linking; B.1 Construction (Source decisions; Citation extraction and version selection; Output)

### Summary
- Caveats on the 93-year span: the 1938 start comes from a single LPF version (art. L28) whose `date_debut` is the entry into force of a 1938 décret-loi predecessor; the LPF itself dates from 1981–82. The 2031 end excludes 20 rows with Légifrance placeholder dates (2222-02-22, 2999-01-01), which the version layer never serves.
- **Table 2** (corpus by code; versions / cids / V-per-cid): CGI principal 21,040 / 3,696 / 5.69; CGI annexe III 3,801 / 1,467 / 2.59; LPF 3,031 / 1,095 / 2.77; CGI annexe II 2,390 / 1,005 / 2.38; CGI annexe IV 1,879 / 705 / 2.67; CGI annexe I 295 / 108 / 2.73. Total 32,436 / 8,076 / 4.02.
- **Table 3** (209 R3 questions by sub-domain): local business and housing taxes 102 q (1990–2024; e.g. 1466 A 34, 1519 A 20, 1586 nonies 17, 1519 HA 16); personal income tax 46 (1989–2024; 156 has 16); betting and gaming 25 (2012–2025; 302 bis ZI 16, 302 bis ZG 9); indirect taxes 23 (1996–2025); BIC/agricultural/cross-border 6; wage tax 5 (art. 231); wealth tax 2 (885 H). Total: 33 articles, 7 sub-domains, 1989–2025, including the franc-to-euro transition.
- Appendix B: the jurisprudence dataset is auxiliary and not used in the controlled experiment.
- Sources: arianeweb_decisions (Conseil d'État, 51,564), inca (Cour de cassation, 300,383), judilibre_decisions (with structured visa, 265,891), and decisions_unified (an aggregation including EU/sectoral authorities, 663,748). Metrics are reported per source. Fiscal subsets (via a PostgreSQL tsvector query or pattern matching) total 61,835 decisions.
- Extraction: the regex handles numbered articles (e.g. 209 B), LPF prefixes (L. 16 B, R. 281-1) and Latin ordinals (bis, ter, quater). Disambiguation has two tiers: a proximity veto (±70 chars right context attached to another source such as the Code civil or "loi n° X") and a fiscal-context requirement (±100 chars). For one- to three-digit numbers a strong context (explicit CGI/LPF) is required (footnote 4). The version is chosen by intersecting the decision date with `date_debut`/`date_fin`. Links are tagged VISE when a structured visa exists (Judilibre), otherwise CITE.
- Output: 69,208 links across 32,034 decisions. 97% point to a version whose validity strictly includes the decision date; the rest fall back to the most recently active version. Coverage spans five decades.

### Key terms / numbers
- Total corpus: 32,436 versions, 8,076 cids, 4.02 V/cid.
- R3 by domain: 102 / 46 / 25 / 23 / 6 / 5 / 2 = 209.
- Fiscal decisions: 61,835; links 69,208; 97% strict validity inclusion.
- VISE vs CITE link tags.

## Page 12

[PDF p. 12](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=12)

**Sections on this page:** Table 4; B.1 (end); B.2 Quality Audit (Precision; Failure modes; Cross-validation against Judilibre visa; Manual gold-standard recall; Limitations and next step); Appendix C. Case Study: Temporal Misgrounding on Article 219 CGI (start)

### Summary
- **Table 4** (decisions / links by decade): before 1990 7,629 / 15,953; 1990–99 6,995 / 13,774; 2000–09 7,679 / 17,182; 2010–19 4,991 / 10,588; 2020–26 4,740 / 11,711. Total 32,034 / 69,208. For the 25% of decisions_unified links with no decision date, the earliest applicable-version start date is used instead.
- Precision audit: 100 links stratified by source (seed 42), checked by a two-stage auto-annotator (±60 chars, then ±300 chars) with manual review of low-confidence cases. Precision is 98–99%; the one false positive is a header-extraction artefact. By source: Conseil d'État 100%, Cour de cassation 92%, Judilibre 100%, decisions_unified 99%. All article-number types are ≥97%.
- Remaining false positives fall into four patterns: cross-code number collisions (e.g. Civil Code art. 1382), attachment to a numbered law or convention, extraction from metadata headers, and ambiguous coreferences ("le même code").
- Judilibre visa cross-check: 843 of 907 fiscal decisions (93%) get at least one link. On 485 decisions with a CGI/LPF-parseable visa, article-level recall is 37.6% after fuzzy stem matching, partly because visa labels are coarser (L16 vs L. 16 B) and because the reasoning cites articles that are not in the visa.
- Manual gold standard: 50 stratified decisions annotated on full text give 116 article references across 34 decisions (16 cite none). Results: 88.6% article-level precision, 53.4% article-level recall, 97% decision-level recall (33/34). Recall by source: Judilibre 71%, decisions_unified 55%, Arianeweb 53%, inca 48%. Misses concentrate in long decisions (20–45k chars, beyond the extractor's span) and in LPF L./R. articles.
- Limitations: recall is 83–93% on the jurisdictional sources but 39% on decisions_unified, with 1–2% false positives. The proposed next step is a fine-tuned legal NER extractor weakly supervised by the regex links and the gold standard.
- Appendix C (start): an art. 219 walkthrough. The gold answer is version LEGIARTI000036431672, valid from 2018-01-01, "fixé à 33 1/3 %", with nuggets {art_219_CGI, 33_one_third_pct, version_2018, rate_general_regime}. A and B both answer 25% (2/4 nuggets): A from recency bias, B by grounding on the real but inapplicable 2026 consolidated version (25% has applied since 2022), which the authors call "the most insidious mode" because provenance is preserved but correctness is not. C returns the 2018 version and answers 33 1/3% (4/4).

### Key terms / numbers
- Link precision 98–99% (100-link audit).
- Gold standard: 116 refs / 50 decisions; P 88.6%, R 53.4%, decision recall 97%.
- Judilibre: 93% decision-level recall; 37.6% article-level visa recall.
- Art. 219 gold version: LEGIARTI000036431672.

## Page 13

[PDF p. 13](../08-cymbler-2026-fiscalqa-pro/fiscalqa-pro.pdf#page=13)

**Sections on this page:** Figure 1; Appendix C (end); Appendix D. Reproducibility; Appendix E. Control Condition (Well-Formedness)

### Summary
- **Figure 1** is a flow diagram of the art. 219 / FY2018 question. A (LLM-only) answers 25% (wrong). B (static RAG, art. 219 v. 2026, "25 %") answers 25%, "confidently wrong". C (versioned, art. 219 v. 2018, "33 1/3 %") answers 33 1/3% (correct). Same LLM and corpus; only version selection differs. Nugget coverage on this question moves from 50% to 100%. Art. 219 is used only for clarity; the scored set uses less-memorised articles.
- Released data (CC-BY-4.0 with Légifrance/Judilibre Etalab 2.0 attribution, SHA256 checksums): the versioned corpus (32,436 versions, Parquet), the 69,208 links, the benchmark (R3 with 221/209 questions, R2, R4, nuggets and answers), the 100-link audit sample, the 50-decision gold standard, and all model responses behind Table 1.
- Released code (MIT): extraction, linking, audit, the experiment harness (`run_conditions.py`; A, B and C-or run with `--retriever oracle`), the deterministic scorer, and cluster-aware stats (`stats_clustered.py`).
- **Not released:** the end-to-end C-prod retriever (proprietary domain-adapted encoder weights, multi-version index and inference code), so C-prod cannot be reproduced. Its per-question responses are released so its scores can be re-checked. Since the original submission, the index changed from one "longest" version per cid to three (first, median, last).
- Contamination: the encoder's fine-tuning pairs overlap five released articles (one, art. 150 U, is out of scope), affecting 28 scored questions on 4 of 33 articles. The authors report that none of those gold values appear in any training passage (the pairs hold current-version texts); the check script is available on request. The reranker's training articles are disjoint. Benchmark files embed a BIG-bench-style canary GUID.
- Seeds: 42 (audit sample, scorer, bootstraps) and 2026 (gold standard). Provider settings are documented: GLM 5.2 reasoning disabled; GPT-5.5 called with reasoning_effort="none" to match GPT-5.4. The repo includes README, METHODOLOGY, DATA_SCHEMA and SPEC_GOLD_STANDARD.
- Appendix E restates the well-formedness control within the scored set. (i) Changing only the served version (C-or) lifts strict from 2.7% to 99.1%. (ii) 208/209 current texts lack the gold value, and on the single exception B answers correctly. B's failure is therefore version drift, not question difficulty or a pipeline defect.

### Key terms / numbers
- Licences: data CC-BY-4.0; code MIT.
- Encoder contamination overlap: 28 scored questions on 4 articles (value-level overlap reported as zero).
- Seeds: 42 and 2026.
- B → C-or strict: 2.7% → 99.1%.
