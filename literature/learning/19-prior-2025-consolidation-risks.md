# 19. Risks and limits of automatic consolidation of statutes: summary by page

Paper: [consolidation-risks.pdf](../19-prior-2025-consolidation-risks/consolidation-risks.pdf) (12 pages) · Entry: [entry.md](../19-prior-2025-consolidation-risks/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=1)): Title and authors; Abstract; 1 Introduction (start)
- [Page 2](#page-2) ([PDF p. 2](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=2)): 1 Introduction (contributions, paper outline); 2 Background (start)
- [Page 3](#page-3) ([PDF p. 3](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=3)): Figure 1 (dataset pipeline); 2 Background (continued); 3 Data (Steps 1-4)
- [Page 4](#page-4) ([PDF p. 4](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=4)): 3 Data (Step 5); 3.1 Legal Code Selection; 4 Experiments (single-step and multi-step examples)
- [Page 5](#page-5) ([PDF p. 5](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=5)): Table 1 (single-step results); 4 Experiments (multi-step example end); 4.1 Data Challenges; 4.2 Processing and Evaluation (start)
- [Page 6](#page-6) ([PDF p. 6](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=6)): 4.2 Processing and Evaluation (end); 5 Results; 5.1 Single-Step Amendments; 5.2 Multi-Step Amendment Chains; Figure 2 (expert evaluation); 5.3 Legal Expert Validation; 5.4 Interpretation (start)
- [Page 7](#page-7) ([PDF p. 7](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=7)): Table 2 (multi-step results); 5.4 Interpretation (Findings 1 and 2); 6 Prototype for Experimentation (start)
- [Page 8](#page-8) ([PDF p. 8](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=8)): Figure 3 (prototype interface); 6 Prototype for Experimentation (end); 7 Conclusion and Future Work; References (start)
- [Page 9](#page-9) ([PDF p. 9](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=9)): References (end); Limitations; Ethical Statement; Acknowledgements
- [Page 10](#page-10) ([PDF p. 10](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=10)): Appendix A Prompt: Extract amendment from law gazette (start)
- [Page 11](#page-11) ([PDF p. 11](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=11)): Appendix A (end: output format, parameters); Appendix B Prompt: Apply amendment to initial version (start)
- [Page 12](#page-12) ([PDF p. 12](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=12)): Appendix B (end: parameters); Appendix C Legal expert evaluation

## Page 1

[PDF p. 1](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=1)

**Sections on this page:** Title and authors; Abstract; 1 Introduction (start)

### Summary
- Title: "Risks and Limits of Automatic Consolidation of Statutes", by Max Prior, Adrian Hof, Niklas Wais and Matthias Grabmair (Technical University of Munich). Published in the Proceedings of the Natural Legal Language Processing Workshop 2025, pp. 396-407, 8 November 2025, ACL.
- Problem: in Germany, as in many civil law countries, consolidated versions of statutes (statutes with the amendments worked in) are hard to obtain reliably and on time. The paper tests an LLM-based consolidation framework on 908 amendment-law pairs from 140 Federal Law Gazette documents across four codes.
- Abstract results: automated metrics show 93-99% textual similarity for single-step and multi-step chains, but exact match is only 50.3% (single-step) and 20.51% (multi-step). An expert assessment finds that non-trivial errors remain and that small differences can have legal effect. The authors conclude that any deployment must treat outputs as drafts that need human verification.
- Introduction: amending statutes published in the official gazette describe how the current wording changes but do not give the updated version. Consolidation is the process of applying amendments to get the current version.
- Access problem 1, delay: non-authoritative platforms provide current texts and separate authoritative amendment logs, but consolidated texts can lag. Example: the Act on Data Protection and the Protection of Privacy in Telecommunications and Telemedia, in force since 14 May 2024, was not in the consolidated text by 30 July 2025 (footnote 1, gesetze-im-internet.de/ttdsg).
- Court example: in October 2019 the Higher Administrative Court of Baden-Württemberg banned evening and Sunday afternoon matches at SC Freiburg's new stadium using noise limits that a revised regulation had replaced in September 2017. The ruling was challenged because the November 2018 building permit should have been judged under the new regulation, which allowed five extra decibels (footnote 2, lto.de).
- Access problem 2, missing history: there are no historical consolidated versions. In criminal law, courts compare the law at the time of the offence with the law at sentencing and apply the more lenient provision (lex mitior). Using only authoritative sources, a statute has to be rolled back through prior gazette amendments.
- "Our Contribution" (start): prior work runs from rule-based pipelines to machine learning and generative approaches. It shows that computable amendment operations are feasible but that templates are fragile and results depend on document quality.

### Key terms / numbers
- Consolidation: applying amending statutes to a statute's text to get its current version
- Dataset: 908 amendment-law pairs, 140 Gazette documents, 4 codes
- Exact match: 50.3% single-step, 20.51% multi-step; similarity 93-99%
- TTDSG example: in force 14 May 2024, not consolidated by 30 July 2025
- Lex mitior: apply the more lenient of the two laws (offence time vs sentencing time)

## Page 2

[PDF p. 2](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=2)

**Sections on this page:** 1 Introduction (contributions, paper outline); 2 Background (start)

### Summary
- The authors call this the first LLM-based approach to consolidating German law. Four contributions:
  1. Dataset: 908 amendment-law pairs from 140 Federal Law Gazette (Bundesgesetzblatt) PDFs, aligned with consolidated laws from 2019-2025. The dataset can be extended with new amendments.
  2. Framework: GPT-4.1-mini applies amendments to existing laws, for single amendments and for multi-step chains (mean 2.79 amendments per chain).
  3. Evaluation: exact match rates range from 2.36% to 75.93%; semantic similarity is 93-99% across the Civil, Criminal, Commercial and Income Tax codes. Expert review of 100 imperfect consolidations: 51% of errors had minimal to moderate impact and 78% needed only trivial corrections. The authors also report difficulty identifying the ground-truth version of some codes at given dates.
  4. Prototype: a web application to view historical law versions since 2019 (extendable to 1949).
- Paper outline: Sec. 2 background, Sec. 3 dataset, Sec. 4 experimental setup, Sec. 5 evaluation, Sec. 6 prototype, Sec. 7 conclusion.
- Background on German sources: there is no authoritative archive of historical consolidated federal statutes. "Gesetze im Internet" ("Laws on the Internet") gives current federal laws without history. Amendments are published in the Bundesgesetzblatt since 1949 and on recht.bund.de since 2023, but only as amending texts. buzer.de has partial snapshots after 2006. Commercial platforms offer version comparison, but no open consolidated history exists.
- Prior work (start):
  - Arnold-Moore (1995, 1997): a drafting environment in which if-then heuristics recorded editors' edits as machine-readable logs, which allowed automatic consolidation.
  - Ogawa et al. (2008): parsed amendment sentences directly from published Japanese Acts into formal operations, including pre-digital amendments. With sixteen regular expressions the system reached 99.47% accuracy.

### Key terms / numbers
- Bundesgesetzblatt (Federal Law Gazette): official publication of amending statutes, since 1949
- recht.bund.de: amendment publication since 2023
- buzer.de: private snapshots after 2006
- Mean chain length: 2.79
- Exact match range: 2.36%-75.93%
- Ogawa et al. (2008): 16 regular expressions, 99.47% accuracy

## Page 3

[PDF p. 3](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=3)

**Sections on this page:** Figure 1 (dataset pipeline); 2 Background (continued); 3 Data (Steps 1-4)

### Summary
- Figure 1 shows the five-step dataset pipeline: (1) download daily law snapshots 2019-2025; (2) remove duplicates; (3) extract amendment references; (4) download amendments and extract texts and dates; (5) build a dataset of law versions over time with their amendments (timelines for Law1, Law2, Law3, Lawn).
- Prior work (continued):
  - Garofalakis et al. (2016), Greek legislation: a pipeline from downloading amendment PDFs to publishing consolidations, with statistical preprocessing to find characteristic verbs (add, delete, substitute). Accuracy was 37.1% at first and 59.4% with manual corrections. The authors attribute the gap to input quality: structured XML in the Japanese system against inconsistent PDFs in the Greek one.
  - Fabrizi et al. (2021): amendment classification as token labelling with machine learning. The system adapts to new wording by retraining instead of manual template work.
  - Palmirani and Vitali (2012): Legislative XML principles, machine-readable formats for amendment processing and temporal versioning.
  - Etcheverry et al. (2024): the first generative model for consolidation, on French law. Given an initial law and an amendment, the model generates the full consolidated text; datasets are triplets (initial version, amendment, ground truth). Two limits: context window limits blocked over half of the real amendments, and only single amendments were handled, not chains.
- 3 Data:
  - Step 1: daily snapshots of all federal laws from the "Laws on the Internet" repository (github.com/QuantLaw/gesetze-im-internet), 2019-2025. Each snapshot is about 300 MB of XML.
  - Steps 2 and 3: each law's XML files are compared in date order. Identical consecutive versions are reduced to one, so each kept version corresponds to an amendment that changed the content.
  - Step 4: each detected change is matched to its Federal Law Gazette entry. GPT-4.1 with a structured prompt extracts the amendment text and effective dates (prompt in Appendix A).

### Key terms / numbers
- Garofalakis et al. (2016): 37.1% accuracy, 59.4% with manual correction
- Etcheverry et al. (2024): over half of real amendments exceeded the context window
- Snapshot size: about 300 MB XML per day
- Source repository: QuantLaw/gesetze-im-internet
- Extraction model: GPT-4.1

## Page 4

[PDF p. 4](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=4)

**Sections on this page:** 3 Data (Step 5); 3.1 Legal Code Selection; 4 Experiments (single-step and multi-step examples)

### Summary
- Step 5 merges consolidated law versions with their amendments and effective dates into a temporal record. In Figure 1, Law1 has three amendments in the period, Law2 none, and Law3 and Lawn different numbers at different times.
- 3.1 Legal code selection: resource limits led to four codes. Counts are paragraph-level comparisons:
  - Bürgerliches Gesetzbuch (BGB, Civil Code): 177.
  - Strafgesetzbuch (StGB, Criminal Code): 162.
  - Handelsgesetzbuch (HGB, Commercial Code): 254.
  - Einkommensteuergesetz (EStG, Income Tax Act): 315. The paper describes it as highly complex and frequently amended.
  - Total: 908 comparisons.
- 4 Experiments: single-step applies one amendment to an initial version and compares the prediction with the actual next version. Multi-step applies n amendments in sequence and compares only the final prediction with the version after n changes.
- The multi-step setup has two stated purposes: fewer similarity computations, and a test of reconstruction when intermediate versions are not available.
- Error propagation: if Amendment 1 is applied wrongly, Amendment 2 cannot find text that exists only in the amended version.
- Single-step example (adapted from BGB § 31a): "Replace '3,000' with '5,000'" in the liability threshold for volunteer board members.
- Multi-step example (adapted from StGB § 194): Amendment 1 inserts "However, damage exceeding 10,000 euros is prosecuted automatically." Amendment 2 replaces "10,000 euros" in that inserted sentence with "10,000 euros or affecting public infrastructure". The final result continues on p. 5.

### Key terms / numbers
- Single-step: one amendment, compare with next version
- Multi-step: n amendments in sequence, compare final version only
- Code sizes: BGB 177, StGB 162, HGB 254, EStG 315; total 908
- Examples: BGB § 31a (single-step), StGB § 194 (multi-step)

## Page 5

[PDF p. 5](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=5)

**Sections on this page:** Table 1 (single-step results); 4 Experiments (multi-step example end); 4.1 Data Challenges; 4.2 Processing and Evaluation (start)

### Summary
- Table 1, single-step evaluation (mean ± standard deviation):
  - Exact match: Civil Code 59.32%, Criminal Code 75.93%, Commercial Code 52.76%, Income Tax Act 30.16%, overall 50.33%.
  - BLEU-1 overall 0.9411 ± 0.1658; BLEU-4 overall 0.9273 ± 0.1875.
  - ROUGE-1 overall 0.9576; ROUGE-L 0.9530.
  - BERTScore F1: Civil 0.9561, Criminal 0.9765, Commercial 0.9774, Income Tax 0.9898, overall 0.9779 ± 0.0657.
  - The Income Tax Act has the lowest exact match (30.16%) but the highest BERTScore F1 (0.9898) and BLEU-1 (0.9679). The Civil Code has the lowest similarity scores (BLEU-1 0.8755).
- The multi-step example ends with "... damage exceeding 10,000 euros or affecting public infrastructure is prosecuted automatically."
- 4.1 Data challenges, two named:
  - Amendment texts taken from Federal Law Gazette PDFs contain errors, partly due to multi-column layout. The paper compares this to Garofalakis et al. (2016) against XML-based input.
  - There is no official ground-truth dataset of all law versions with in-force intervals, so the authors built one from the gazettes. PDF errors carry into it, which the authors give as the main reason for the weak Income Tax Act results. They describe the system as a starting point, not a mature solution.
- No baseline from prior work is reported: the text argues that earlier systems target other legal systems and languages and would need re-engineering for German amendment wording. The sentence is printed as "We did reimplement approaches from prior work", but the argument and the tables contain no baseline. The authors call their work the first benchmark for LLM-based German consolidation.
- 4.2 Processing and evaluation (start):
  - GPT-4.1-mini applies amendments from 148 Gazette PDFs to laws in XML format, giving 908 amendments.
  - 3 documents exceeded the context window. 5 contained retroactive amendments (in-force date before publication date); "Laws on the Internet" does not reflect backdated changes, so they could not be validated. These 8 were dropped, leaving 140 processed Gazettes. The authors say retroactivity must be handled in practical systems.
  - Prompts are in Appendix B. Only the 908 amended paragraphs are scored, not the whole law text, to avoid inflating accuracy with unchanged text.
  - Metrics: BLEU-1 to BLEU-4 with smoothing (Chen and Cherry, 2014), ROUGE-1, ROUGE-2, ROUGE-L, and BERTScore.

### Key terms / numbers
- Single-step exact match: 50.33% overall; 75.93% StGB, 59.32% BGB, 52.76% HGB, 30.16% EStG
- BERTScore F1 overall: 0.9779
- Gazettes: 148 collected, 3 too long, 5 retroactive, 140 processed
- Application model: GPT-4.1-mini
- Scoring unit: amended paragraph only

## Page 6

[PDF p. 6](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=6)

**Sections on this page:** 4.2 Processing and Evaluation (end); 5 Results; 5.1 Single-Step Amendments; 5.2 Multi-Step Amendment Chains; Figure 2 (expert evaluation); 5.3 Legal Expert Validation; 5.4 Interpretation (start)

### Summary
- Metric definitions end: ROUGE-1 (unigrams), ROUGE-2 (bigrams), ROUGE-L (longest common subsequence); BERTScore (Zhang et al., 2019) compares contextual BERT embeddings.
- **Exact match** is an exact string match after removing non-printable characters and whitespace.
- A legal expert rated 100 randomly selected consolidations that were not exact matches. Each was scored for severity of legal impact (if the text were law) and for correction cost (Appendix C).
- 5.1 Single-step (Table 1): exact match 75.93% (Criminal), 30.16% (Income Tax), 50.33% overall. The text gives 92-95% lexical and 97% semantic similarity. BLEU falls from 0.94 (BLEU-1) to 0.93 (BLEU-4) overall; ROUGE is 0.95-0.96; BERTScore F1 averages 0.978.
- 5.2 Multi-step (Table 2): 117 chains, mean length 2.79. Exact match falls from 55.56% (Civil Code) to 2.36% (Income Tax Act), 20.51% overall. Similarity stays close to single-step: BERTScore F1 97%, BLEU-1 to BLEU-4 90.4% to 87.93%, ROUGE-1 to ROUGE-L 93.9 to 92.57.
- Figure 2 is a heatmap of the 100 expert ratings, severity S0-S5 (x-axis) against cost C0-C4 (y-axis). Cell counts:
  - C4: 0 in all columns.
  - C3: S0 1, S1 1, S2 2, S3 8, S4 10, S5 0.
  - C2: S0 6, S1 2, S2 7, S3 17, S4 2, S5 0.
  - C1: S0 1, S1 9, S2 14, S3 9, S4 1, S5 0.
  - C0: S0 5, S1 2, S2 1, S3 2, S4 0, S5 0.
  - The most frequent cell is S3/C2 with 17.
- 5.3 Legal expert validation (text):
  - Severity: S0 13%, S1 14%, S2 24%, S3 36%, S4 12%, S5 0%.
  - Cost: 78% need only C0-C2 effort, 22 cases need C3 (section-wide redraft), none C4.
  - The S4 column of Figure 2 sums to 13, against the 12% in the text; check the values against the PDF before citing them.

### Key terms / numbers
- Exact match definition: string equality after removing whitespace and non-printable characters
- Multi-step: 117 chains, mean length 2.79, exact match 20.51% overall (55.56% BGB, 2.36% EStG)
- Expert sample: 100 non-exact outputs
- Severity shares: S2 24%, S3 36%, S4 12%, S5 0%
- Cost: C0-C2 78%, C3 22 cases, C4 0

## Page 7

[PDF p. 7](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=7)

**Sections on this page:** Table 2 (multi-step results); 5.4 Interpretation (Findings 1 and 2); 6 Prototype for Experimentation (start)

### Summary
- Table 2, multi-step evaluation (mean ± standard deviation):
  - Chains: Civil 9, Criminal 28, Commercial 37, Income Tax 43, total 117.
  - Mean chain length: 2.11 ± 0.33, 2.50 ± 0.92, 2.70 ± 1.00, 3.19 ± 1.24; overall 2.79 ± 1.09.
  - Exact match: 55.56%, 28.67%, 27.02%, 2.36%; overall 20.51%.
  - BLEU-1 overall 0.9040 ± 0.1650; BLEU-4 overall 0.8793 ± 0.1830.
  - ROUGE-1 overall 0.9390; ROUGE-L overall 0.9257.
  - BERTScore F1: Civil 0.9588, Criminal 0.9652, Commercial 0.9761, Income Tax 0.9783; overall 0.9734 ± 0.0550.
  - The Income Tax Act has the longest chains (3.19) and the lowest exact match (2.36%).
- Finding 1 (technical view): 93-99% semantic similarity and near-equal single-step and multi-step similarity scores suggest that sequential application preserves meaning. The authors note that versions before 2006 are not available on existing platforms and that chains of four or more amendments would be needed to reconstruct decades of history.
- Finding 2 (legal view): exact match rates of 50.3% and 20.51% call for caution. Similarity scores mislead because legal terms have fixed meanings that synonyms cannot replace (Behnke and Wais, 2023). The expert review found that most mistakes changed the meaning of the statute.
- Correction costs were rated manageable. The authors add that amendments usually change little, so errors tend to be easy to fix. No S5 errors and few S4 errors suggest bounded failure modes.
- Severity depends on the area of law: errors in criminal law are generally more rights-critical than in civil law, and the model had the best exact match on criminal law.
- Hypothesis: error rate rises with provision complexity, which is low in criminal law and high in business law (Katz et al., 2020) and in tax law.
- 6 Prototype (start): a web application planned for public use, with a three-step workflow:
  - The user selects one of the four codes.
  - The system runs twelve automated steps, taking 10-30 minutes depending on the law.
  - The user sees all versions with timestamps and validity status.
- Version histories use the enforcement dates extracted during amendment processing. Each version is marked historical or currently valid. Coverage starts in 2019 and could extend to amendments since 1949.

### Key terms / numbers
- Chains per code: 9 / 28 / 37 / 43 (total 117)
- Multi-step exact match: 55.56% / 28.67% / 27.02% / 2.36% (overall 20.51%)
- Multi-step BERTScore F1 overall: 0.9734
- Prototype: 12 processing steps, 10-30 minutes per law

## Page 8

[PDF p. 8](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=8)

**Sections on this page:** Figure 3 (prototype interface); 6 Prototype for Experimentation (end); 7 Conclusion and Future Work; References (start)

### Summary
- Figure 3 shows the prototype interface in three panels:
  - "Start Consolidation": a law selector (BGB, StGB, HGB, EStG) and an optional OpenAI API key field.
  - "Processing": a progress bar at 33%, step 5 of 12, "Add version information".
  - Results: "Law Versions - STGB" with 15 versions available, a ZIP download, and a version list with date ranges (for example 01.04.2024-17.06.2024 marked "Historical", "since 13.11.2024" marked "Currently valid").
- Section 6 ends: users can download any version as an archive.
- 7 Conclusion: the framework processed 140 of 148 Gazette documents (94.5%) and reached 93-99% semantic similarity with chains averaging 2.79 amendments. Exact match stayed at 50.3% (single-step) and 20.51% (multi-step).
- The conclusion states that 53% of the 100 reviewed discrepancies were S0-S2. The contributions list on p. 2 gives 51%, and the shares in Sec. 5.3 (13% + 14% + 24%) also sum to 51%. It repeats 78% at C0-C2 and no validity-threatening errors.
- The authors conclude that relying on lexical or semantic scores alone would overestimate performance, and recommend strict oversight.
- Future work, two directions:
  - Chunking strategies for documents that exceed the context window (3 documents did).
  - An agentic setup that picks a smaller model for simple substitutions and a larger one for amendments with cross-references or dependency chains.
- References (start): Arnold-Moore (1995, ICAIL) on automatically processing amendments; Arnold-Moore (1997, ICAIL) on generating amendment legislation; Behnke and Wais (2023, ICAIL) on the semantic difference of judicial and standard language; Chen and Cherry (2014, WMT) on smoothing for sentence-level BLEU.

### Key terms / numbers
- Processed Gazettes: 140 of 148 (94.5%)
- Expert S0-S2 share: 53% in the conclusion, 51% on p. 2 and in Sec. 5.3
- Prototype example: StGB, 15 versions, current version since 13.11.2024

## Page 9

[PDF p. 9](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=9)

**Sections on this page:** References (end); Limitations; Ethical Statement; Acknowledgements

### Summary
- References (end), by topic:
  - Consolidation systems: Etcheverry et al. (2024, NLLP) on French legislative text consolidation; Fabrizi et al. (2021, TechReg) on classifying textual modifications; Garofalakis et al. (2016, PCI) on Greek consolidation; Ogawa et al. (2008, JSAI/LNCS 4914) on Japanese statutes.
  - Legislative XML: Palmirani and Vitali (2012).
  - Growth of law: Katz et al. (2020, Scientific Reports) on complex societies and the growth of the law.
  - Metrics: Lin (2004) ROUGE; Papineni et al. (2002) BLEU; Zhang et al. (2019) BERTScore.
  - Ogawa (2024, PACLIC) is a paper on Japanese passives. The text on p. 5 cites it as an XML-based consolidation system.
- Limitations, as listed:
  - 3 documents exceeded GPT-4.1-mini's context window.
  - Errors in the amendment texts taken from Gazette PDFs carried through the pipeline, mainly affecting the Income Tax Act.
  - Without an official ground truth for historical versions, the authors built their own, which limits validation accuracy.
  - Only 50.3% (single-step) and 20.5% (multi-step) matched exactly.
  - Retroactive amendments cannot be processed.
  - All outputs must be treated as drafts that need expert review.
- Ethical statement:
  - Generative AI was used for code and drafting.
  - The dataset contains only public Federal Law Gazettes and official consolidated laws, with no personal data.
  - Deployments should carry disclaimers and expert review, especially for criminal law. The framework is a support tool, not a legal authority.
  - No licence or download location for the dataset is given.
- Acknowledgements: the work is part of the project "Generatives Sprachmodell der Justiz (GSJ)" (generative language model for the judiciary). Partners:
  - The Ministerium der Justiz des Landes Nordrhein-Westfalen (Ministry of Justice of North Rhine-Westphalia).
  - The Bayerisches Staatsministerium der Justiz (Bavarian State Ministry of Justice).
  - TUM and the University of Cologne as scientific partners.
  - Funding comes from the Digitalisierungsinitiative des Bundes für die Justiz (federal digitalisation initiative for the judiciary).

### Key terms / numbers
- Limitations: context window (3 documents), errors in Gazette PDF text, self-built ground truth, no retroactive amendments
- Exact match in limitations: 50.3% / 20.5%
- Funding project: GSJ (NRW and Bavarian justice ministries, TUM, University of Cologne)

## Page 10

[PDF p. 10](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=10)

**Sections on this page:** Appendix A Prompt: Extract amendment from law gazette (start)

### Summary
- Appendix A gives the GPT-4.1 prompt that turns a Gazette document into structured amendment records.
- System message: the model is "an expert in German law and JSON formatting". It must copy the complete content of each article without shortening; placeholders such as "text as above" or "..." are forbidden. The effective date must never be null; the model is told to look in the last article on "Entry into Force".
- Main extraction prompt: find all articles ("Article" plus a number). For each, extract:
  - Number and title.
  - Full content.
  - The amended law (phrases like "is amended as follows").
  - All amended paragraphs, each starting with §.
- The prompt also asks for the effective date and the detailed effective-date rules.
- FNA assignment (when the -fna parameter is given): an article that explicitly amends the target law gets zugeordnete_fna ("assigned FNA") set to the target code; one that amends another law gets null. At least one article must be assigned, and at most one uncertain article. FNA is the classification number of a federal law; the paper does not expand the abbreviation.
- Output format (start): JSON with standard_inkrafttreten (default entry-into-force date, ISO timestamp), inkrafttreten_regeln (entry-into-force rules), and an artikel (articles) list with nummer, titel and inhalt (number, title, content).

### Key terms / numbers
- Extraction model: GPT-4.1
- Inkrafttreten (entry into force): the date field the prompt requires to be non-null
- FNA filter: assigns articles to the target law

## Page 11

[PDF p. 11](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=11)

**Sections on this page:** Appendix A (end: output format, parameters); Appendix B Prompt: Apply amendment to initial version (start)

### Summary
- Appendix A output format (end): each article also has geaendertes_gesetz_name (name of the amended law), zugeordnete_fna (FNA code or null) and geaenderte_paragraphen (list of amended paragraphs, for example "§ X").
- Appendix A parameters:
  - Model GPT-4.1, temperature 0, response format JSON object.
  - Variables: {year}, {pdf_text} (preprocessed PDF content), {target_fna} (optional FNA filter), {fna_info} (list of FNA codes with law names).
- Appendix B gives the GPT-4.1-mini prompts that apply an amendment.
- System message (all prompts): "You are a precise legal text processor for {JURABK}. Preserve all existing structure exactly while making only necessary changes."
- Prompt 1, modifying existing legal text: the model receives the paragraph's original XML and the legal change description ({CHANGE_CONTENT}). It must:
  - Follow the original XML as a template.
  - Keep all tags, attributes and indentation.
  - Keep the metadata fields builddate, doknr, jurabk, enbez and titel.
  - Add new elements only where the change requires them, in matching style.
  - Return the complete modified XML.
- Prompt 2, creating new legal paragraphs (start): the model builds the XML of a new paragraph from the change description and an XML template.

### Key terms / numbers
- Extraction parameters: GPT-4.1, temperature 0, JSON output
- Unit of application: one paragraph's XML plus one change description
- Two application prompts: modify existing paragraph, create new paragraph

## Page 12

[PDF p. 12](../19-prior-2025-consolidation-risks/consolidation-risks.pdf#page=12)

**Sections on this page:** Appendix B (end: parameters); Appendix C Legal expert evaluation

### Summary
- Appendix B (end): Prompt 2 asks for the complete XML with proper formatting.
- Appendix B parameters:
  - Model GPT-4.1-mini, temperature 0.1.
  - Variables: {JURABK} (code, e.g. BGB, StGB), {PARAGRAPH} (section number), {ORIGINAL_XML} (current law XML), {CHANGE_CONTENT} (amendment text), {XML_TEMPLATE} (structure for new paragraphs).
- Appendix C defines the expert rating scales. Severity S0-S5 is the legal impact if the model text were law, using the highest level that fits:
  - S0: cosmetic only (spelling, punctuation, layout).
  - S1: minimal debate risk; meaning effectively unchanged.
  - S2: limited or technical effect (minor content or cross-reference; similar outcome likely).
  - S3: material change within the section, affecting Tatbestand (legal elements), thresholds, exceptions, addressees or Rechtsfolge (legal consequence).
  - S4: major or rights-critical change. Examples: modal verbs "may" (kann/darf), "should" (soll), "must" (muss); "and"/"or" (und/oder); sanctions or competence; broad scope.
  - S5: critical or validity risk, such as a conflict with the Grundgesetz (Basic Law) or EU law, or with the Bestimmtheit (legal clarity) requirement.
- Cost C0-C4 is the effort to align the output with the ground truth, separate from legal impact:
  - C0: trivial patch (single token or punctuation).
  - C1: single-sentence edit, no propagation.
  - C2: local multi-sentence or structure fix, local renumbering or cross-reference.
  - C3: section-wide redraft or propagated references and definitions.
  - C4: cross-instrument or systemic overhaul, affecting Verordnungen (regulations), annexes or sanction scales.
- The rest of the page is blank.

### Key terms / numbers
- Application parameters: GPT-4.1-mini, temperature 0.1
- Severity scale: S0-S5
- Cost scale: C0-C4
