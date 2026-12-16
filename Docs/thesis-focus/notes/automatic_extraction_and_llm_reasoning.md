# Automatic extraction of amendments, dates and scopes, and LLM reasoning over amendment chains

Scope: how accurately amendments (operation, target), effective dates and applicability scopes can be extracted from amending documents with no manual input; how well LLMs apply amendments (consolidation) and reason over amendment histories; what this means for the AmendRAG proposal (Sections 5 and 6.4: LLM-extracted change events + schema validation + deterministic reconstruction). Local sources: proposal `.md` (Docs/ folder) and literature review `literature/README.md`. Figures from Prior et al. 2025 were checked against the full PDF. Preprints are marked [preprint]. Status: 2026-12-15.

## Q1. How accurately can amending instructions be extracted and applied (rule-based vs. LLM), and how does accuracy change with chain length?

### Takeaway
Rule-based parsing of a closed amendment grammar from clean structured input is almost perfect (Japanese: 99.47% identical leaf texts over chains of 1 to 16 amending acts). End-to-end LLM consolidation of German law is not: GPT-4.1-mini matched the reference exactly for 50.33% of single paragraph amendments and 20.51% of chains (mean length 2.79). BERTScore stayed at about 0.98, which hides the failures. Nobody has published accuracy for extracting German *change events* (operation + target + new text) as structured records, as opposed to generating consolidated text.

### Cited Findings
**Prior et al. 2025 (NLLP 2025, peer-reviewed workshop; German federal law, GPT-4.1-mini). Checked against the full PDF.**
- Data: daily "Gesetze im Internet" snapshots 2019–2025 linked to Federal Law Gazette (BGBl) PDFs. GPT-4.1 extracted "amendment text and effective dates" with a structured prompt (Sec. 3, p. 3–4). 148 Gazettes were collected and 140 processed: 3 exceeded the context window and 5 were retroactive (in-force date before publication), so the daily ground truth could not validate them. This gives 908 paragraph-level comparisons: BGB 177, StGB 162, HGB 254, EStG 315 (Sec. 3.1, 4.2, pp. 4–5) — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)
- Single-step exact match (Table 1, p. 5): BGB 59.32%, StGB 75.93%, HGB 52.76%, EStG 30.16%, overall 50.33%. BERTScore F1 overall 0.9779, ROUGE-L 0.953, BLEU-4 0.927 — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)
- Multi-step chains (Table 2, p. 7): 117 chains, mean length 2.79 ± 1.09. Per code: BGB 9 chains (mean length 2.11), EM 55.56%; StGB 28 chains (2.50), EM 28.67%; HGB 37 chains (2.70), EM 27.02%; EStG 43 chains (3.19), EM 2.36%; overall EM 20.51%. BERTScore F1 stayed around 0.97 — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)
- Failure mechanism named by the authors: dependency chains. If amendment 1 is applied wrongly, amendment 2 "cannot … locate the text" it must edit, "propagating mistakes down the chain" (Sec. 4, p. 4) — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)
- Data-side failure: PDF extraction from multi-column Gazettes was "particularly problematic". The authors say these propagated errors "particularly explain" the poor EStG results (Sec. 4.1, p. 5; Limitations) — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)
- Expert review of 100 non-exact outputs (Sec. 5.3, Fig. 2, App. C). Severity: S0 13%, S1 14%, S2 24%, S3 36% (material change within the section: elements, thresholds, exceptions, addressees, legal consequence), S4 12% (rights-critical, e.g. may/must, and/or, sanctions, broad scope), S5 0%. Correction cost: C0–C2 78%, C3 22 cases, C4 none. The authors' hypothesis is that error rate grows with provision complexity: low in criminal law, high in business and tax law (p. 6–7) — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)
- The paper reports no accuracy for the GPT-4.1 extraction of amendment text and effective dates. The appendix prompt forces a value ("EFFECTIVE DATE NEVER NULL! … THERE MUST ALWAYS BE A DATE!", App. A) — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)
- The authors did not reimplement rule-based approaches for German. They argue that adapting them "would require re-engineering" (Sec. 4.1) — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)

**Etcheverry et al. 2024 (NLLP 2024; French finance bills → General Tax Code).**
- 3,124 triplets (existing article, modification, modified article) from articles modified once, with a curated subset of 1,784. On a harder test set from the previous year's finance bill, average word error was: CamemBERT span extraction 36.2 (single modifications only), LoRA OpenLLaMA-13b 20.7, GPT-3.5 44.8, GPT-4 9.41 (Table 5, p. 7) — [Etcheverry et al. 2024](https://aclanthology.org/2024.nllp-1.13/)
- Live run on the 2024 finance bill (1,399 simple modifications to 606 articles): OpenLLaMA-13b could process only 49.8% of cases (context size), and 63.2% of those were correct. GPT-4 failed on 8.7% (all involving tables) and was correct on 61.4% (pp. 7–8) — [Etcheverry et al. 2024](https://aclanthology.org/2024.nllp-1.13/); dataset: [HF DoctrineAI/legal_consolidation](https://huggingface.co/datasets/DoctrineAI/legal_consolidation)

**Ogawa et al. 2008 (JSAI 2007 / LNCS 4914; Japanese statutes, rule-based).**
- 8,114 amendment sentences from 192 acts (2002) use only six main verbs, with "replace" at 52.0% (Table 1). Sixteen regular expressions (Table 2) map every clause to one of eleven function forms (Table 3). The amendment-sentence extraction tool reached 98.6% recall and 99.0% precision (pp. 365–367) — [Ogawa et al. 2008](https://doi.org/10.1007/978-3-540-78197-4_34)
- Consolidating 17 acts with 1 to 16 amendment acts each (965 clauses → 1,164 function forms) gave 4,332 of 4,355 leaf texts identical to the reference database (99.47%). Of the 23 mismatches, 19 were typos in the sources and only 2 were system errors (Table 5, pp. 372–373). Chain length did not visibly degrade accuracy, because application is deterministic — [Ogawa et al. 2008](https://doi.org/10.1007/978-3-540-78197-4_34)

**Arnold-Moore 1995 (ICAIL '95; Australian Acts, ATN parser in NU-Prolog).**
- Parses each amending section into a frame: source, target, commencement time, amendment type, old text and occurrence, new text, context (p. 299). Section 4.3 handles commencement explicitly: different elements commence at different times, out-of-order commencement and retrospective Acts (p. 302) — [Arnold-Moore 1995](https://dl.acm.org/doi/10.1145/222092.222264)
- Evaluation was informal, on 10 small federal Acts. After small grammar extensions for the first four amending Acts, all later ones parsed, with one exception: wording that depended on when another Act commenced (p. 305) — [Arnold-Moore 1995](https://dl.acm.org/doi/10.1145/222092.222264)

**Other jurisdictions (rule-based / classical ML).**
- Greek (Garofalakis et al. 2016, as reported by Prior et al.): a rule-based pipeline from PDFs reached 37.1% accuracy, rising to 59.4% with manual corrections. Prior et al. attribute the gap to inconsistent PDFs versus Japanese XML input (Sec. 2). This is a secondary report; the original was not checked — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)
- Italian (Fabrizi et al. 2021, CLiC-it 2021): token-labelling classification of textual modifications. Per-subtask test F1 (best model): replacement 0.902 (CRF), addition 0.823 (CRF), repeal 0.924 (CRF), abolition 0.931 (NN), "from–to" span 0.899 (CRF) (Table 4). The dataset is small: 308 replacements, 96 additions, 93 repeals, 92 abolitions, 95 from–to, 34 replacement-ref (Table 1) — [Fabrizi et al. 2021](https://aclanthology.org/2021.clicit-1.24)
- French rule-based (Silber 2023, "Legistix", POPL 2023 PLLaw workshop [preprint]): chained regular-expression grammars plus a typed change language. Only "preliminary results", with no accuracy or coverage numbers — [Silber 2023](https://arxiv.org/abs/2301.06469)

**Newer 2025–2026 work.**
- A 2026 study of LLM judges for "document currency" [preprint] cites the German ~50% / ~21% exact-match result and argues that amendment records are often incomplete — [arXiv 2611.01311](https://arxiv.org/pdf/2611.01311) (search snippet only; not read in full)
- LegisLLM (TUM/BMF, KIR 8/2025, German law journal; drafting support, not consolidation) generates a *consolidated* draft. It names converting that draft into Änderungsbefehle "per LLM oder regelbasiert" as a possible future function. No quantitative evaluation (pp. 297–298) — [Schultz/Pospisil/Jennrich/Grabmair 2025](https://tumlegaltech.de/assets/pdf/legisllm.pdf)
- VersionRAG [preprint; accepted to Findings of EACL 2027 per arXiv] builds change nodes from changelogs or by LLM diffing of consecutive versions. Change nodes add +13.6 points on explicit-change and +28.3 on implicit-change questions (Table 2). Legal accuracy on 547 questions over five UK Acts is 67.6–74.8% (Table 5) — [VersionRAG](https://arxiv.org/abs/2510.08109)
- DeepKnown [preprint] extracts version and scope fields at ingest with a "model-assisted and human-reviewed" step. It reports end-to-end QA (97.7 vs 88.1 for Gemini File Search on 200 questions), not extraction accuracy (Table 1, p. 6) — [DeepKnown](https://arxiv.org/abs/2609.18769)

### Inferences
- The two lines of evidence agree on one point: errors come from free-form text *application* and from noisy input, not from recognising the operation. Japanese closed-grammar parsing on XML gave about 99.5%. LLM text rewriting from PDFs gave about 50% exact match per step. The proposal's design (extract structured events, then apply them deterministically) sits on the reliable side of this split, as long as event extraction itself is accurate.
- Prior et al.'s chain results fit roughly with independent per-step errors compounding. Calculation under that assumption: 0.5033^2.79 ≈ 14.7% expected against 20.51% observed. Per code: BGB 0.5932^2.11 ≈ 33% vs 55.6% observed (n = 9 chains); StGB 0.7593^2.5 ≈ 50% vs 28.7%; HGB 0.5276^2.7 ≈ 18% vs 27.0%; EStG 0.3016^3.19 ≈ 2.2% vs 2.4%. The chain counts are small, and code is confounded with chain length, so this table cannot isolate a clean "accuracy by chain length" curve. Nobody reports EM at length 1, 2, 3, 4+ separately.
- Exact match on regenerated text is too strict a metric for a structured-event pipeline. The thesis should report event-level precision and recall (operation, target, new text, date) *and* downstream state accuracy. Only the second can be compared with Prior et al.
- Prior et al.'s "never null" date prompt contradicts the proposal's rule that a missing effective date stays unknown (Sec. 5.1). A forced date is a silent error source and should not be copied.
- Prior et al. cite "Ogawa (2024)" for an XML-input result, but the reference list entry is an unrelated psycholinguistics paper (Masataka Ogawa 2024, PACLIC). It looks like a citation error; do not propagate it.

### Gaps
- No published precision/recall for extracting German Änderungsbefehle into structured records (operation, target path, old/new text), by rules or by LLMs. Prior et al. measure only consolidated text.
- No study reports consolidation accuracy separately for chain lengths 1, 2, 3, 4+ with the code held fixed.
- The 908-pair German dataset is not public (per the literature review). Italian Normattiva / Akoma Ntoso LLM consolidation: no 2025–2026 paper with numbers found. The Bologna ECAI 2025 tutorial slides (Corazza) cover reference suggestion and reporting-requirement extraction, not modification extraction.
- Garofalakis et al. 2016 was not checked in the original.

## Q2. Are German amending instructions regular enough for rule-based parsing, and does any official tooling already emit machine-readable amendment commands?

### Takeaway
The drafting rules are regular. The 4th edition of the Handbuch der Rechtsförmlichkeit (2024) prescribes exactly four standard operations, fully spelled-out structural target paths, and a fixed opening sentence. The verbs changed in 2024, though ("fassen", "aufheben", "anfügen" and "voranstellen" were dropped), so a parser over historical Gazettes must cover both vocabularies. E-Gesetzgebung plans semi-automatic, LegalDocML.de-annotated Änderungsbefehle with automatic downstream consolidation, but this is listed as a maturity requirement, not as a deployed source of historical data. Akoma Ntoso already has a modification-metadata model (textualMod, scopeMod, forceMod, efficacyMod).

### Cited Findings
- HdR 2024, Part D: each Änderungsbefehl must state the place, the type of change and the exact text "without room for interpretation" (Rn. 468, p. 245). There are four standard instructions: "… gestrichen", "… eingefügt" (anchored by "Nach …"/"Vor …"), "… durch … ersetzt", "… wird/werden zu …" (Rn. 469, pp. 245–246). The older verbs "aufheben", "voranstellen", "anfügen" and "fassen" were dropped because they caused errors (p. 246) — [BMJ, HdR 4th ed. 2024](https://www.bmjv.de/SharedDocs/Downloads/DE/Fachpublikationen/HdR_2024.pdf) (via literature review entry 23)
- Targets are written out in full ("§ 2 Absatz 3 Satz 1 Nummer 2 Buchstabe a Doppelbuchstabe bb", Rn. 77). Quoted fragments are "Angabe" (Rn. 476–477). "jeweils" means every occurrence (Rn. 479). Sentences are never renumbered, and "neu" marks a shifted sentence (Rn. 480). Instructions are numbered 1., a), aa), aaa) in text order (Rn. 470–472). The opening sentence (Eingangssatz) cites the act and its last amendment and ends "wird wie folgt geändert:" (Rn. 465–466) — [BMJ, HdR 2024](https://www.bmjv.de/SharedDocs/Downloads/DE/Fachpublikationen/HdR_2024.pdf)
- In-force dates are not in the instructions. They are in the omnibus law's final "Inkrafttreten" article, which may refer to single instructions ("Artikel 2 Nummer 7") (Rn. 596–598). Other forms: "am Tag nach der Verkündung" (Rn. 161), fixed dates (Rn. 162), Datierungsbefehle resolved by the Gazette office (Rn. 164–165), conditional, split and retroactive entry into force (Rn. 169, 171 ff., 175 ff.), and changes to the same text at different dates as separate articles (Rn. 539–540). Changes on the same day apply in promulgation order (Rn. 545) — [BMJ, HdR 2024](https://www.bmjv.de/SharedDocs/Downloads/DE/Fachpublikationen/HdR_2024.pdf)
- E-Gesetzgebung (BT-Drs. 20/13400, 18.10.2024, "Eckpunkte zur einheitlichen Nutzung der E-Gesetzgebung", Anlage, p. 8) lists the following as conditions for the Editor's "functional maturity":
  - Work with Änderungsbefehle "erfolgt halbautomatisch".
  - Instructions are generated from an editable copy of current law taken from NeuRIS, "bei automatischer Ausgabe der Änderungsstelle bis zur Ebene des juristischen Absatzes".
  - Manual adjustment is possible.
  - "Die automatische Konsolidierung in nachgelagerte Systeme wird unter Berücksichtigung des jeweils in einem Änderungsbefehl genutzten Operators gemäß den HdR-Vorgaben durchgeführt."
  - Generated instructions carry "alle relevanten Metadaten gemäß dem Standard LegalDocML.de".
  - Uniform use starts only after a cabinet decision on maturity plus a 12–18-month transition phase (p. 2).
  - Source: [Deutscher Bundestag, Drs. 20/13400](https://dserver.bundestag.de/btd/20/134/2013400.pdf)
- LegalDocML.de is the XML content standard of E-Gesetzgebung, a German application profile of OASIS LegalDocML (Akoma Ntoso). Spec 1.0 is dated 27.03.2020 — [LegalDocML.de 1.0 spec (via FragDenStaat)](https://media.frag-den-staat.de/files/foi/540122/LegalDocML.de_1.0_Spezifikation.pdf) (from a summary of the spec; spec not read in full)
- Akoma Ntoso models modifications as metadata. `activeModifications` (in the amending document) can contain textualMod, meaningMod, scopeMod, forceMod, efficacyMod and legalSystemMod. `textualMod/@type` is an enumeration: repeal, substitution, insertion, replacement, renumbering, split, join — [OASIS AKN 1.0 Part 2: activeModifications](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/os/part2-specs/os-part2-specs_xsd_Element_activeModifications.html); [textualMod](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/os/part2-specs/os-part2-specs_xsd_Element_textualMod.html); [TextualMods type](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/os/part2-specs/os-part2-specs_xsd_Simple_Type_TextualMods.html)
- Since 1 January 2023 the binding BGBl is published electronically on recht.bund.de. Prior et al. note that it publishes only amending texts, not consolidations (Sec. 2) — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)
- The closest analogue for regularity is Japanese: six verbs and sixteen regexes covered all 8,114 clauses of one year's acts — [Ogawa et al. 2008](https://doi.org/10.1007/978-3-540-78197-4_34). A Greek pipeline on PDFs with more varied language reached only 37.1% (59.4% with manual fixes) (secondary, via [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)).

### Inferences
- Word-level instructions like "nach dem Wort X wird Y eingefügt" and the structural address "§ 5 Absatz 2 Satz 1" fit a small grammar: target path + operation + quoted Angabe(n) + optional anchor. Most of German federal amending text is probably parseable by rules with an LLM fallback. This is an inference from the HdR rules and the Japanese/Greek contrast, not a measured German coverage figure.
- "wird wie folgt gefasst" is pre-2024 vocabulary (3rd edition, 2008). Any corpus from 2019–2025 Gazettes, including Prior et al.'s, is dominated by it. The grammar must cover old and new forms, plus "aufgehoben", "angefügt" and "vorangestellt".
- The harder parts for rules are not the verbs. They are (i) linking each instruction to its date via the Inkrafttreten article (article- or number-level), (ii) Datierungsbefehle and conditional entry into force, (iii) "jeweils" and multiple occurrences, and (iv) cross-act or Maßgabe formulations. These are where an LLM proposal plus schema validation is most useful.
- Input quality matters as much as the parser. The Greek, German (EStG) and French (tables) failures are mostly about PDF or table input. Prefer XML sources: GII XML snapshots for principal acts, and BGBl from recht.bund.de if machine-readable. The BGBl format was not checked.
- E-Gesetzgebung does not remove the need for extraction in a thesis on historical amendments. Even when machine-readable Änderungsbefehle exist, the BT-Drs text describes structural targets down to Absatz level and does not mention transitional scopes. Still, it is an argument that "change events as structured records" is the direction official German tooling is taking, which supports the deterministic route.

### Gaps
- No German rule-based parser with published coverage or accuracy was found.
- Not confirmed: whether E-Gesetzgebung's Änderungsbefehl generation and LegalDocML.de-annotated BGBl output are in production as of late 2026, and whether recht.bund.de or NeuRIS (rechtsinformationen.bund.de) exposes amendment-level XML with modification metadata. A summary of the eNorm "Bestandsrecht-Konverter" manual says consolidating Änderungsbefehle still has to be done manually in the working document. The manual itself was not read, so this is not checked against the primary source ([eNorm manual](https://www.enorm.bund.de/eNorm/DE/Download/Anleitung_zum_eNorm-Bestandsrecht-Konverter.pdf?__blob=publicationFile&v=5)).
- LegalDocML.de's exact elements for Änderungsbefehle (whether it keeps AKN `mod`/`textualMod`) were not checked in the spec.

## Q3. How well can effective dates and applicability scopes, including transitional cut-offs tied to case attributes, be extracted automatically?

### Takeaway
A search up to 15 Dec 2026 found no benchmark that measures LLM extraction of effective dates or transitional cut-offs ("für Gebäude, deren Bauantrag vor dem … gestellt wurde") from amending laws. The available proxies are weak:
- An addenda date reader got 24/24 end dates and 22/24 start dates on author-made gold.
- LLMs miss about one third of answer-relevant conditions on ConditionalQA.
- Slot-level similarity for LLM-extracted rule records is low even when span detection is near perfect.

Scope and transitional extraction is the least-evidenced and likely the weakest step.

### Cited Findings
- Prior et al. extracted effective dates with GPT-4.1 but report no accuracy for that step. They excluded the 5 Gazettes with retroactive entry into force because the ground truth could not reflect them (Sec. 4.2) — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)
- LexTemporis (Bae 2026) [preprint; submitted to AI and Law]: an "addenda reader" splits Korean addenda into articles and reads start and end dates. It read all 24 gold end dates and 22 of 24 start dates correctly, and scored P/R 1.00 against 0.30/0.52 for a lifespan heuristic (Table A1, pp. 24–25). The gold labels were written by the author after the reader was built, with "no independent human annotation". A blind LLM second annotator agreed on the end date for only 5 of 8 articles (Sec. 8 / App. A) — [Bae 2026](https://arxiv.org/abs/2611.24055)
- LexTemporis: modelling one transitional addendum (old rules apply until 31 March 2018) plus a "grace period once only" rule raised agreement with independent records from 83–86% to 89–90% in FY2015–2017 (+5.1 points; Table 6). Swapping in the 2025 amount ceilings changed agreement only from 85.3% to 85.8%. The paper says whether an addendum still applies on a date is "a legal question, not a lookup" (p. 6). The transitional provision itself has two readings, and the records favour one in 130 of 189 diverging firm-years (p. 16) — [Bae 2026](https://arxiv.org/abs/2611.24055)
- LexTemporis: four LLMs wrote executable rules from six "law bundle" retrieval conditions. The pre-registered comparison finds no retrieval condition better across all four models (Sec. 6.3, Table 7) — [Bae 2026](https://arxiv.org/abs/2611.24055)
- P2T / Executable governance (AAAI-26 AI Governance Workshop) [preprint]: LLM extraction of schema-validated rules (scope, conditions, exceptions, provenance). With GPT-5-mini, span F1 was 0.9714 → 0.9784 with judge and repair, but *slot similarity* was only 0.3641 → 0.3886 (Table 3, p. 5). Per-document span F1 was 0.75–0.84 (Table 2). The authors list temporal constraints as outside their DSL (p. 5) — [Datla et al. 2025](https://arxiv.org/abs/2512.04408)
- Chain of Condition (arXiv 2408.05442 v2; venue not verified): on ConditionalQA, condition-identification recall is GPT 67%, Llama-2-70B 63%, Llama-2-13B 52%, Mistral 39% (Table 12). Averaged error breakdown over four models (Table 11): 44.4% false-positive conditions, 42.2% identification errors (missed), 13.4% verification errors. "Most errors occur during the condition identification step" — [Chain of Condition](https://arxiv.org/html/2408.05442v2)
- DeepKnown extracts effective dates and scope (geography, time, regulated subject) at ingest with a model-assisted *and human-reviewed* step, and uses them as hard filters only when extraction confidence is high (p. 4) — [DeepKnown](https://arxiv.org/abs/2609.18769) [preprint]
- HdR 2024: transitional provisions go *into the principal act* (usually its final provisions), never into a separate article of the amending law (Rn. 559–560). They tie old law to facts existing at a cut-off date ("Anlagen, die vor dem … errichtet wurden", Rn. 567) and name the old version that still applies ("in der bis einschließlich … geltenden Fassung weiter anzuwenden", Rn. 568). Rn. 157 separates existence, validity (in force) and application — [BMJ, HdR 2024](https://www.bmjv.de/SharedDocs/Downloads/DE/Fachpublikationen/HdR_2024.pdf)
- Date normalisation can be deterministic. HeidelTime has German resources and a rule-based normaliser. Relative legal dates ("am Tag nach der Verkündung") need document context it does not have — [Strötgen & Gertz 2013](https://doi.org/10.1007/s10579-012-9179-y) (per literature review; scores not re-read)
- TALD-Bench [preprint]: models score 0.88–1.00 on a statutory-version probe and above 0.80 on a temporal-effect-rule probe, but below 0.25 on old-law cases (Fig. 2–3). Knowing the transition rule is not the same as applying it to case facts — [TALD-Bench](https://arxiv.org/abs/2608.14610)
- Arnold-Moore's only parse failure was wording that depended on when another Act commenced (p. 305) — [Arnold-Moore 1995](https://dl.acm.org/doi/10.1145/222092.222264)

### Inferences
- In German law, "change event" and "applicability scope" come from different places. Operation and target are in the amending article. The effective date is in the Inkrafttreten article and may be a Datierungsbefehl. The transitional cut-off is in the principal act's Anwendungs- or Übergangsvorschrift (e.g. § 52 EStG; BauGB §§ 233 ff.). The cut-off is itself introduced by an amendment, but it does not sit next to the instruction it governs. Scope extraction therefore needs cross-provision linking, which a per-instruction extractor will not do.
- Cut-off sentences are formulaic ("vor dem [Datum] [Verb: gestellt/errichtet/beantragt] … in der bis zum … geltenden Fassung"). A pattern-plus-LLM extractor with a closed scope schema (attribute, comparator, date, old-version reference) is plausible. There are no accuracy numbers for it, so the thesis would produce the first.
- The ConditionalQA and P2T numbers suggest that LLM-only scope extraction loses about one third of conditions and gets slot values only partly right. This is the most likely bottleneck for a "no manual input" pipeline.

### Gaps
- No benchmark or paper with numbers for LLM extraction of (a) German entry-into-force dates per instruction or (b) transitional cut-offs tied to case attributes. A search for "LLM extraction effective date entry into force transitional provisions evaluation" found no evaluation.
- No German data on how often transitional rules are phrased in the HdR standard forms (Rn. 567–568) versus free text.

## Q4. How well do LLMs reason over ordered amendment evidence, and does a supplied structured history help? How does accuracy fall with chain length and with old and new regimes co-existing?

### Takeaway
When a deterministic step hands the LLM the one correct version, answers are near ceiling (FiscalQA Pro: 99.1% with oracle date-applicable version). When the LLM must itself select or compose across versions, even with gold context, accuracy is low:
- TIDE best macro score is 68.49%.
- LawInForce gold-evidence average is 53.8%.
- TALD-Bench old-law cases score below 0.25.
- Prior et al.'s chains fall to 20.5% exact match.

Accuracy falls with the number of facts or updates to combine and with evidence order, and LLMs are biased toward the newer regime.

### Cited Findings
- FiscalQA Pro (ICML 2026 AI4Law workshop): averaged over 11 models, strict accuracy is 3.0% LLM-only, 2.7% static current-version RAG, 99.1% with the oracle article plus date-applicable version, and 98.3% with an end-to-end versioned retriever (Table 1, p. 8). The questions are single-anchor value lookups — [FiscalQA Pro](https://arxiv.org/abs/2608.09393)
- TIDE [preprint; EACL'27 Findings per repo]: 3,050 QA pairs over 644 Bangladeshi customs instruments. The best macro average is 68.49% (GPT-5.2, gold context/ICL). On the Context Misalignment task (a misleading wrong-version premise) no model exceeds 27.62% strict (Table 3, pp. 7–8) — [TIDE](https://arxiv.org/abs/2608.08512)
- TALD-Bench [preprint]: on new-law cases all nine models score 0.701–0.843; on old-law cases they score 0.014–0.237. Old-to-new errors make up 69–94% of weighted errors (Fig. 2). A simple temporal-law hint raises Gemini-3.1-Pro on old-law cases from 0.146 to 0.501 (Table 1) — [TALD-Bench](https://arxiv.org/abs/2608.14610)
- LawInForce-eCFR (IJCNLP-AACL 2026): generation accuracy averages 50.5% with date-filtered BM25 evidence, 52.1% with AuthorityFirst and 53.8% with gold evidence; the best model reaches 63.3% with gold evidence (Table 5). A tool-using agent scored 15.0% R@1 against 23.0% for the pipeline on a 100-item subset (Table 4) — [LawInForce-eCFR](https://aclanthology.org/2026.aacl-long.42/)
- "Asking for an old friend" (Prior et al., ICAIL 2026; German statutes): on post-cutoff questions, date-filtered RAG scores 0.78–0.88 against 0.08–0.11 for vanilla Claude Sonnet 3.7 (Fig. 4). On multi-provision questions (some provisions old, some current) the drop is significant only for ChatGPT-5.2 with RAG-kNN (0.73 → 0.60, p = 0.048) — [Prior et al. 2026](https://arxiv.org/abs/2605.23497)
- Test of Time (ICLR 2025): single-fact questions are easy and multi-fact ones hard. EventAtWhatTime averages 91.94% but Timeline only 31.66% (Table 6). Average accuracy is 58.82% with shuffled facts and 71.95% with facts sorted by entity and start time (Table 8). "Is date T inside [T1, T2]" is harder than reading a date off a fact (p. 9) — [Fatemi et al. 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/eb7295a8bc613b375726659c2ecd6f14-Abstract-Conference.html)
- Knowledge conflicts (ICLR 2024): with evidence for both sides, GPT-4's memorization ratio rises from 8.9% to 50.3% when one of three passages supports its prior (Table 6). For Llama2-7B, order shifts the ratio from 33.3% to 82.8% (Table 5) — [Xie et al. 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/99261adc8a6356b38bcf999bba9a26dc-Abstract-Conference.html)
- Lost in the Middle (TACL 2024): accuracy follows a U-shape over position. GPT-3.5-Turbo can fall more than 20 points, below its closed-book 56.1% (Table 1) — [Liu et al. 2024](https://aclanthology.org/2024.tacl-1.9/)
- Prior et al. 2025 chains (see Q1): 50.33% single-step → 20.51% for chains of mean length 2.79. Per code, EM falls as mean chain length rises (BGB 2.11 → 55.6%; EStG 3.19 → 2.4%), confounded by code complexity (Table 2) — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)
- DSV-Mem [preprint, arXiv 2610.08102; abstract-level only]: "accuracy generally declines with more governing state updates across models". The main failures are lost or collapsed updates (30% of errors) and stale values (27.1%), and context length had little effect (45.3–48.3%). The authors tie difficulty to "integrating governing updates" more than to context length — [DSV-Mem](https://arxiv.org/pdf/2610.08102) (tables not checked)
- VersionRAG [preprint]: an explicit change layer adds +13.6 points on explicit-change and +28.3 on implicit-change questions over version filtering alone (Table 2) — [VersionRAG](https://arxiv.org/abs/2510.08109)
- LexTemporis: in the affected years, the gain from modelling the transitional rule (+5.1 points) exceeds the gain from using the right amounts (+0.5) — [Bae 2026](https://arxiv.org/abs/2611.24055)

### Inferences
- FiscalQA Pro at 99.1% (oracle single version) against TIDE at 68.49% (gold context with all instruments) is the clearest evidence for this thesis. Reading a resolved state is solved. Selecting and composing versions is not. This supports the proposal's design (deterministic reconstruction, generator sees only the resolved state) and its ablation "LLM interpretation of the same evidence", which should show a large gap.
- The structured-history-vs-raw-text contrast exists only indirectly: Test of Time sorted vs shuffled (+13 points), VersionRAG change nodes (+13.6/+28.3), TALD hints (0.146 → 0.501). No paper gives an LLM the same amendment chain once as raw amending text and once as typed change events and measures accuracy by chain length. The thesis could contribute this, as the ablation in 6.4 plus a chain-length breakdown.
- Old and new regimes co-existing (transitional applicability) is where LLMs fail worst (TALD old-law < 0.25; TIDE misalignment ≤ 27.6%). It is the strongest case for deterministic scope evaluation.

### Gaps
- No study reports LLM accuracy on legal amendment chains separately by length (1, 2, 3, 4+) with the domain held fixed. Nor does any compare an LLM given a structured change log with one given raw amending texts on the same items.
- TG-LLM (Xiong et al. 2024, arXiv 2401.06853; text → temporal graph → CoT) is relevant to "structured history helps", but its numbers were not checked — [TG-LLM](https://arxiv.org/abs/2401.06853)

## Q5. How do LLMs do on conditional answers (answer + conditions) and temporally underspecified questions?

### Takeaway
Conditional answers are much harder than plain answers. On ConditionalQA, GPT-4 with the best prompting reaches 70.8/79.5 EM/F1 overall but only 56.9/63.0 when conditions must also be right. Zero-shot GPT-3.5 gets 23.9/29.5 with conditions. When the date is removed from a question, model scores drop by about 40–49% (relative). Models tend to pick one answer rather than list the valid alternatives, and no paper counts how often they do.

### Cited Findings
- ConditionalQA: 803 of 3,278 questions (about 24.5%) are conditional (Table 9; the text's total of 3,427 does not match) — [Chain of Condition](https://arxiv.org/html/2408.05442v2)
- GPT-4 (oracle docs, Chain of Condition) overall EM/F1 is 70.8/79.5; with conditions it is 56.9/63.0. Supervised baselines with conditions: SDHG 39.0/46.0, TReasoner 46.1/51.9, LSD+Longformer 45.0/50.5 (Table 3) — [Chain of Condition](https://arxiv.org/html/2408.05442v2)
- GPT-3.5 (Table 14): zero-shot overall 59.5/71.0, but with conditions only 23.9/29.5. For yes/no, zero-shot reaches 82.1 EM but only 17.0 EM with conditions. Chain of Condition raises yes/no-with-conditions to 67.1 and overall-with-conditions to 52.9/61.0. Removing the identification step lowers conditional EM from 52.9 to 35.9 (Table 4) — [Chain of Condition](https://arxiv.org/html/2408.05442v2)
- Wallat et al. 2025 [preprint], "A Study into Investigating Temporal Robustness of LLMs": removing the year from about 3k ArchivalQA questions drops OE scores for every model, e.g. GPT-4 43.3 → 23.0 (−46.9%) and Llama 3.1 8B 26.3 → 13.7 (−48.0%), with a range of −39.5% to −48.9% (Table 3, Sec. 4.2). Relative expressions ("5 years ago") instead of absolute years cost 28–50% (Sec. 4.1). The paper argues a robust model should give all valid answers or ask for clarification, but only says qualitatively that models "might just pick one … likely, the most common one" — [Wallat et al. 2025](https://arxiv.org/abs/2503.17073)
- The proposal's Sec. 4 / 5.4 step 3 rule (return every regime with its condition when an attribute or date is missing) follows ConditionalQA — proposal (local) and [Sun et al. 2022](https://aclanthology.org/2022.acl-long.253/)
- Other 2025 date-ambiguity / implicit-time benchmarks exist but were not read: TIME (38,522 QA pairs, implicit and ambiguous temporal expressions; [arXiv 2505.12891](https://www.arxiv.org/pdf/2505.12891)), TDBench (checks the time references in explanations; [arXiv 2508.02045](https://arxiv.org/html/2508.02045v1)), CondAmbigQA ([arXiv 2502.01523](https://arxiv.org/pdf/2502.01523)), implicit time references ([arXiv 2505.01325](https://arxiv.org/html/2505.01325v1)).

### Inferences
- If the generator is asked to work out conditions itself, expect about 25–35 points lost against plain answer accuracy (ConditionalQA gap). If the reconstruction step hands it the regimes and their conditions explicitly, generation becomes a verbalisation task. This supports keeping condition enumeration deterministic.
- For date-less questions, an LLM-only system will usually answer for the current or most common regime, not both. The conditional-answer behaviour has to be designed in, not prompted for.

### Gaps
- No legal or amendment-specific benchmark for temporally underspecified questions with gold multi-regime answers was found. No paper reports the share of responses that list all valid regimes.

## Q6. Bottom line: is a "no manual input" pipeline realistic for a 24-week thesis, and where is the bottleneck?

### Takeaway
Partly. Automatic extraction of *operation + target + new text* from German amending laws is realistic with a rule grammar plus LLM fallback and schema validation. The literature's 50%/20% failures concern LLM text rewriting, not event extraction, and deterministic application is about 99% accurate when events are right. The likely bottlenecks are elsewhere: (1) effective-date mapping (Inkrafttreten article, Datierungsbefehle, retroactivity) and especially (2) applicability scopes and transitional cut-offs, which live in other provisions and for which no extraction accuracy has been published. Reconstruction and generation are not the bottleneck when given correct events. Evaluation still needs a small human-validated gold set even if indexing is fully automatic.

### Cited Findings
- Deterministic application over a closed operation set is near perfect: 99.47%, with 2 system errors in 4,355 leaves — [Ogawa et al. 2008](https://doi.org/10.1007/978-3-540-78197-4_34)
- LLM end-to-end application is not: 50.33% → 20.51% exact match, with 12% of sampled errors rights-critical — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/)
- Given the correct date-applicable version, generation is near ceiling (99.1%) — [FiscalQA Pro](https://arxiv.org/abs/2608.09393)
- Condition identification is the main error source in conditional QA (recall 39–67%) — [Chain of Condition](https://arxiv.org/html/2408.05442v2)
- Slot-level rule extraction is weak even when spans are found (slot similarity 0.36–0.39 vs span F1 0.97) — [Datla et al. 2025](https://arxiv.org/abs/2512.04408)
- Transitional rules matter more than amended amounts for status outcomes (+5.1 vs +0.5 points) — [Bae 2026](https://arxiv.org/abs/2611.24055)
- The closest deployed system (DeepKnown) still keeps a human-review step for ingest metadata — [DeepKnown](https://arxiv.org/abs/2609.18769)
- Official German tooling is moving toward structured, LegalDocML.de-annotated Änderungsbefehle with operator-based automatic consolidation — [BT-Drs. 20/13400](https://dserver.bundestag.de/btd/20/134/2013400.pdf)
- Public daily GII snapshots (2019–2025) exist as git tags (QuantLaw, BSD-3) — [QuantLaw/gesetze-im-internet](https://github.com/QuantLaw/gesetze-im-internet) (per literature review)

### Inferences
- **Stage ranking by expected error (inference):**
  - Scope/transitional extraction: highest risk, with no published numbers.
  - Effective-date mapping per instruction: moderate to high risk, with no numbers and known hard cases (retroactive, conditional, split entry into force).
  - Alignment of targets to requirement identities: low risk for German statutes, because HdR target paths are explicit; higher for non-statutory documents.
  - Operation/target/text extraction: low to moderate risk with a grammar on clean input; input quality (PDF) matters.
  - Deterministic reconstruction: very low risk given correct events.
  - Generation from the resolved state: low risk.
  - Supporting evidence for the ranking: Q1–Q5 above.
- **A "no manual input" check is possible without labels.** Apply the automatically extracted events deterministically to version *n* and compare the result with the next GII snapshot (version *n+1*). An exact match validates operation, target and text extraction and the date ordering at scale, without manual annotation. A mismatch flags the event for "uncertain" status. This automatic consistency check fits the supervisor's goal and the proposal's schema-validation step. It cannot validate scopes and transitional cut-offs, because consolidated text does not encode them as structure, so those need a small gold set.
- **Implication for thesis focus.** The evidence favours keeping the deterministic route for application and reconstruction, and moving the research weight onto automatic *scope and date* extraction, with the human-validated-events ablation (Sec. 6.4) as the diagnostic. An LLM/agentic route that applies amendments or resolves regimes in-context is contradicted by Prior et al. (chains), TIDE (68.5% with gold context), TALD (old-law < 0.25) and LawInForce (agent < pipeline). It is better framed as a baseline or ablation than as the main method.
- **24-week feasibility.** A grammar for the four or five operations plus legacy verbs, an LLM fallback, the snapshot round-trip check, and LLM scope extraction for one law family's Übergangsvorschriften (e.g. BauGB or EStG § 52) are plausible within the proposal's data-audit and pipeline phases, *if* the corpus is restricted to one or two acts with XML sources. Building a German gold set for scopes is the time risk.
- **Supervisor's per-page amendment metadata idea.** Every extracted change event already names its target path. Inverting that index gives each principal-act provision an automatically derived list of amending events (and their dates), with no manual input. Scope metadata would still depend on the weak step above.

### Gaps
- No end-to-end "no manual input" system for amendment-aware QA with stage-wise error attribution was found. The thesis's error attribution (Sec. 6.4) would be new evidence.
- Not confirmed whether BGBl issues since 2023 are available as structured XML (which would remove the PDF-extraction failure mode that drove Prior et al.'s EStG results).
