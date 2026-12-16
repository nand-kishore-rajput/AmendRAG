# Public document collections with explicit amendments for AmendRAG (German focus), as of 15 Dec 2026

Sources: the proposal (Sections 1, 4 and 6.1) and the literature review (entries 03, 08, 11, 19, 20, 23, 24, 65). Web sources were checked on 2026-12-15. The GEG/GModG analysis is not taken from secondary summaries. It rests on the XML of three versions: the current version from gesetze-im-internet.de, and the QuantLaw snapshots tagged 2021-01-04 and 2026-07-01. The counts below come from that XML.

## 1. What "gif" most likely means

### Takeaway
"gif" has two plausible readings. (a) **GII = "Gesetze im Internet"**, the federal consolidated-law portal whose daily snapshots (QuantLaw) the proposal already names as its German source. This fits "stay with gif **and alike** public documents". (b) **GEG = Gebäudeenergiegesetz**, which fits the proposal's building-themed running example and the supervisor's "if the building is built before …" example. Both readings lead to the same practical choice: use federal law from gesetze-im-internet.de, with the GEG (now GModG) as the first document family. No German legal acronym "GIF" was found.

### Cited Findings
- The proposal's natural-history plan names German federal law, the 908 pairs of Prior et al. and "daily consolidated snapshots … (QuantLaw archive, BSD-3 licence)". These snapshots are snapshots of gesetze-im-internet.de — proposal Section 6.1 (local file); [QuantLaw/gesetze-im-internet](https://github.com/QuantLaw/gesetze-im-internet)
- The proposal's running example is about building requirements: smoke detectors in residential buildings, with regimes depending on the building's completion date. This is close in kind to GEG/Landesbauordnung rules — proposal Section 1 (local file)
- In the literature review, QuantLaw's repository is literally named "gesetze-im-internet", and Prior et al. (2025) built their data from "daily snapshots of 'Gesetze im Internet' (2019–2025)" — [Prior et al. 2025, NLLP](https://aclanthology.org/2025.nllp-1.29/)

### Inferences
- Neither reading is a one-key typo of "gif" on a QWERTZ keyboard, so the keyboard does not settle it. "Stay with" suggests something already in the proposal, which favours GII. "They contain clearer amendments" fits either reading. Darko should be asked which he meant. The recommendation below satisfies both readings.

### Gaps
- No German law, gazette or document series abbreviated "GIF" was found. The search was limited, so this is a negative result and not proof that none exists.

## 2. GEG (now "Gebäudemodernisierungsgesetz – GModG"): history, amendments, transitional rules, availability

### Takeaway
The GEG is an unusually good fit, and it changed a lot in 2026. The same principal act (BJNR172810020, enacted 8 Aug 2020) has had **7 amending acts**: 2020 original, 2022, 2023 "Heizungsgesetz", Jan 2026, Jun 2026, and the 23 Jul 2026 act in four staged articles. These give **10 dated change events**, including **3 future-dated stages (1 Jan 2027, 1 Jan 2028, 1 Jan 2030) that have not yet taken effect**. On 29 Jul 2026 the act was **renamed GModG**. The same act repealed the 65 % heating rule (§ 71) and the boiler operating ban (§ 72), and renumbered sections: for example, retrofit duty § 47 became § 35. The GEG contains real date-conditional rules that fit "if installed/applied/owned before X … else …" questions:
- § 72: boilers installed before 1 Jan 1991, or 30 years after installation
- § 73/§ 35(3): owner-occupied since 1 Feb 2002
- § 111: the version in force at the date of the building application applies
- § 112: energy certificates issued 30 Sep 2007 – 1 May 2014
- new § 43: gas/oil heating installed after 29 Jul 2026 must reach a rising bio-share of 10/15/30/60 % from 2029/2030/2035/2040

### Cited Findings

**Origin and identity**
- The current consolidated text on gesetze-im-internet.de gives Ausfertigungsdatum 08.08.2020 and Vollzitat "Gebäudemodernisierungsgesetz vom 8. August 2020 (BGBl. I S. 1728)". The heading was changed by Art. 1 Nr. 1 G v. 23.7.2026 I Nr. 226, "wirksam ab 29.7.2026". In force since 1.11.2020 — [gesetze-im-internet.de/geg](https://www.gesetze-im-internet.de/geg/BJNR172810020.html)
- The URL slug is still `/geg/` and the document ID is still BJNR172810020, but the download is now named "GModG.pdf". The long title is "Gesetz zur Einsparung von Energie und zur Modernisierung der Wärmeversorgung in Gebäuden" — [gesetze-im-internet.de/geg/](https://www.gesetze-im-internet.de/geg/)
- The GEG was Art. 1 of the "Gesetz zur Vereinheitlichung des Energieeinsparrechts für Gebäude und zur Änderung weiterer Gesetze" of 08.08.2020 (BGBl. I S. 1728), in force 01.11.2020 — [buzer.de change list](https://www.buzer.de/gesetz/14072/l.htm)
- It merged EnEG, EnEV and EEWärmeG. This is consistent with § 112 still referring to the "Energieeinsparverordnung", which remained applicable for some certificates until 1 May 2021 — [GModG XML, § 112(2)](https://www.gesetze-im-internet.de/geg/xml.zip). The merger itself was not checked against the primary source (see Gaps).

**Amendment history (buzer.de list, which separates staged in-force dates)**
- 29.07.2022 and 01.01.2023: Art. 18a, Gesetz zu Sofortmaßnahmen für einen beschleunigten Ausbau der erneuerbaren Energien … of 20.07.2022 (BGBl. I S. 1237). The 2022 stage affects only § 102 — [buzer.de](https://www.buzer.de/gesetz/14072/l.htm)
- 01.01.2024 and 01.10.2024: Art. 1, Gesetz zur Änderung des Gebäudeenergiegesetzes, des BGB, der HeizkostenV, BetrKV und KÜO of 16.10.2023 (BGBl. 2023 I Nr. 280), the "Heizungsgesetz". The 1.10.2024 stage covers §§ 60b, 60c — [buzer.de](https://www.buzer.de/gesetz/14072/l.htm); the stage is confirmed by the GII "Sonst" note "Die §§ 60b u. 60c treten gem. Art. 6 Abs. 2 G v. 16.10.2023 I Nr. 280 am 1.10.2024 in Kraft" — [GII XML](https://www.gesetze-im-internet.de/geg/xml.zip)
- 15.01.2026: Art. 3, Gesetz zur Anpassung des Bauproduktengesetzes … an die Verordnung (EU) 2024/3110 of 09.01.2026 (BGBl. 2026 I Nr. 4) — [buzer.de](https://www.buzer.de/gesetz/14072/l.htm)
- 27.06.2026: Art. 8, Gesetz zur Modernisierung der nationalen Umsetzung von europäischen Regelungen zum Ökodesign … of 22.06.2026 (BGBl. 2026 I Nr. 191) — [buzer.de](https://www.buzer.de/gesetz/14072/l.htm). A law firm describes a June 2026 change postponing the 65 % rule from 1 Jul 2026 to 31 Oct/1 Nov 2026. The firm itself is inconsistent about whether that change was made in May or in the 22 Jun 2026 act — [Görg](https://www.goerg.de/aktuelles/veroeffentlichungen/17-07-2026/gebaeudemodernisierungsgesetz-gmodg-schafft-geg-ab-was-sich-aendert-und-was-bleibt)
- 29.07.2026 (Art. 1), 01.01.2027 (Art. 2), 01.01.2028 (Art. 3), 01.01.2030 (Art. 4): "Gesetz zur Änderung des Gebäudeenergiegesetzes, zur Änderung des Gebäude-Elektromobilitätsinfrastruktur-Gesetzes und zur Änderung weiterer Vorschriften im Wärmebereich" of 23.07.2026 (BGBl. 2026 I Nr. 226) — [buzer.de](https://www.buzer.de/gesetz/14072/l.htm)
- buzer.de lists 11 entries: 10 change events plus the original entry into force — [buzer.de](https://www.buzer.de/gesetz/14072/l.htm)
- The Bundestag passed the GModG on 10 July 2026, and the Bundesrat did not call the mediation committee — [Görg](https://www.goerg.de/aktuelles/veroeffentlichungen/17-07-2026/gebaeudemodernisierungsgesetz-gmodg-schafft-geg-ab-was-sich-aendert-und-was-bleibt); [Bundestag text archive kw28](https://www.bundestag.de/dokumente/textarchiv/2026/kw28-de-heizungsgesetz-1194534)
- Die Linke filed a constitutional complaint against the legislative procedure. Its outcome is not reported in the sources found — [zdfheute](https://www.zdfheute.de/politik/deutschland/heizungsgesetz-bundestag-aenderungen-oel-gas-mieter-100.html) and related reports (taken from search-result summaries; the articles were not read individually)

**Partial supersession, reversal and repeal visible in the versions (from the XML snapshots)**
- 2021-01-04 snapshot, § 72 "Betriebsverbot für Heizkessel, Ölheizungen":
  - (1) Liquid- or gas-fired boilers "vor dem 1. Januar 1991 eingebaut oder aufgestellt" may no longer be operated.
  - (2) Boilers installed "ab dem 1. Januar 1991" may not be operated "nach Ablauf von 30 Jahren nach Einbau oder Aufstellung".
  - (3) Exemptions: low-temperature/condensing boilers, and units under 4 kW or over 400 kW.
  - (4) From 1 Jan 2026, oil and solid-fossil boilers may be installed only under conditions.
  
  Source: [QuantLaw snapshot 2021-01-04](https://raw.githubusercontent.com/QuantLaw/gesetze-im-internet/2021-01-04/data/items/geg/BJNR172810020.xml)
- 2026-07-01 snapshot: § 72(3) has been extended with a third exemption, hybrid heating systems. This is partial supersession by the 2023 act. § 71 now holds the 65 % renewable rule, and § 71i a 5-year transitional period after a heating replacement — [QuantLaw snapshot 2026-07-01](https://raw.githubusercontent.com/QuantLaw/gesetze-im-internet/2026-07-01/data/items/geg/BJNR172810020.xml)
- Current version: §§ 47–55 and §§ 71–73 are all "(weggefallen)". The retrofit duty formerly in § 47 is now § 35 "Nachrüstung eines bestehenden Gebäudes", with the same text including the 1 Feb 2002 owner-occupier rule. The new § 43 applies to gas/oil/LPG heating "nach dem 29. Juli 2026 in ein bestehendes Gebäude neu eingebaut". From 1 Jan 2029 it requires ≥10 %, from 1 Jan 2030 ≥15 %, from 1 Jan 2035 ≥30 % and from 1 Jan 2040 ≥60 % bio/hydrogen-based heat. Solar-thermal and heat-recovery alternatives count "vom 1. Januar 2029 bis zum Ablauf des 31. Dezember 2034" — [GII current XML](https://www.gesetze-im-internet.de/geg/xml.zip)
- The GModG removed the 65 % obligation and the § 72(4) fossil-heating operating ban (2045) — [Görg](https://www.goerg.de/aktuelles/veroeffentlichungen/17-07-2026/gebaeudemodernisierungsgesetz-gmodg-schafft-geg-ab-was-sich-aendert-und-was-bleibt)

**Transitional and date-conditional provisions (from the XML)**
- § 111 Allgemeine Übergangsvorschriften:
  - (1) The act does not apply to projects whose building application, approval application or notification was filed before its entry into force. Those projects stay under the replaced regulations "in den zum Zeitpunkt der Bauantragstellung … jeweils geltenden Fassungen".
  - (2) Projects are governed by "dieses Gesetz in der zum Zeitpunkt der Bauantragstellung, des Antrags auf Zustimmung oder der Bauanzeige geltenden Fassung". For permit-free projects, the relevant date is the start of construction.
  - (3) The applicant can opt into the new law while no final decision has been made.
  
  Source: [GII XML](https://www.gesetze-im-internet.de/geg/xml.zip)
- § 112 Energieausweise:
  - Certificates issued after 1 Nov 2020 for buildings under old law must state the applied version.
  - EnEV rules continue for certain certificates until 1 May 2021.
  - Special rules apply to certificates issued "nach dem 30. September 2007 und vor dem 1. Mai 2014".
  - Modernisation recommendations under the EnEV versions in force 1 Oct 2007 / 1 Oct 2009 must be handed over.
  
  Source: [GII XML](https://www.gesetze-im-internet.de/geg/xml.zip)
- §§ 113 (Aussteller), 114 (DIBt interim tasks) and 110 (EU ecodesign precedence) complete Teil 9 "Übergangsvorschriften" — [gesetze-im-internet.de/geg/](https://www.gesetze-im-internet.de/geg/)
- Cut-off phrases such as "vor/nach/bis zum/ab dem <date>" in section bodies, excluding citation dates ("vom …"):

  | Version | Cut-off phrases | Sections |
  |---|---|---|
  | 2021-01-04 | 28 | 17 |
  | 2026-07-01 (with §§ 71–71o) | 51 | 24 |
  | current | 46 | 21 (§ 43 alone: 11) |

  Sources: count over [2021 snapshot](https://raw.githubusercontent.com/QuantLaw/gesetze-im-internet/2021-01-04/data/items/geg/BJNR172810020.xml), [2026-07 snapshot](https://raw.githubusercontent.com/QuantLaw/gesetze-im-internet/2026-07-01/data/items/geg/BJNR172810020.xml), [current](https://www.gesetze-im-internet.de/geg/xml.zip)

**Where amendments and versions are available**
- gesetze-im-internet.de offers the current consolidated version only, as HTML, PDF, EPUB and XML (xml.zip). The XML follows the public DTD gii-norm.dtd 1.01, and there is a daily XML table of contents, gii-toc.xml. The texts are "nicht amtliche Texte". Later-effective changes are incorporated only when they enter into force. The page says nothing about archived earlier versions — [GII Hinweise](https://www.gesetze-im-internet.de/hinweise.html); [gesetze-im-internet.de/geg/](https://www.gesetze-im-internet.de/geg/)
- The XML carries a `<standangabe>` element ("Zuletzt geändert durch Art. 4 G v. 23.7.2026 I Nr. 226"; "Sonst …"). The 2026-07-01 snapshot also carries the "Hinweis: Änderung durch Art. 8 G v. 22.6.2026 I Nr. 191 textlich nachgewiesen, dokumentarisch noch nicht abschließend bearbeitet". This is machine-readable provenance pointing to the amending act — [GII XML](https://www.gesetze-im-internet.de/geg/xml.zip); [QuantLaw 2026-07-01](https://raw.githubusercontent.com/QuantLaw/gesetze-im-internet/2026-07-01/data/items/geg/BJNR172810020.xml)
- Historical versions: the QuantLaw archive has 2,185 date tags from 2019-06-10 to 2026-12-13. It is weekly until May 2020 and daily after that, and stores the GII XML plus attachments. A GEG snapshot sits at `data/items/geg/BJNR172810020.xml` under each tag — [QuantLaw repo](https://github.com/QuantLaw/gesetze-im-internet); tag count and latest tag as of 2026-12-15
- Amending acts (the instructions): since 1 Jan 2023 the Bundesgesetzblatt is published electronically and with legal force on recht.bund.de. The search covers 2023 onwards, and older issues are in an "Archiv vor 2023" / bgbl.de — [recht.bund.de](https://recht.bund.de/en/home/home_node.html); [GII Hinweise](https://www.gesetze-im-internet.de/hinweise.html). The site has a "Datenabruf" (webservice) menu entry, but no XML/LegalDocML download or API could be confirmed — [recht.bund.de](https://recht.bund.de/en/home/home_node.html)
- buzer.de: per-law change lists with staged in-force dates, plus "Frühere Fassungen" per paragraph with synopses ("Bundesrecht – tagaktuell konsolidiert – alle Fassungen seit 2006"). It is a private, unofficial site — [buzer.de GEG changes](https://www.buzer.de/gesetz/14072/l.htm); [buzer.de § 22 history](https://www.buzer.de/gesetz/14072/al249597.htm). Prior et al. (2026) took their historical versions from buzer.de because "Germany has no official machine-readable historical consolidation" — [Prior et al. 2026](https://arxiv.org/abs/2605.23497)
- NeuRIS / rechtsinformationen.bund.de: an API ("Federal Legal Data Portal") from BMJV/BfJ. It is still labelled "a trial service", and its "dataset is not yet complete". Formats are XML, HTML and JSON. "Versioning of norms" is listed as future development. No licence yet: "The licence is expected to be determined by 2028" — [docs.rechtsinformationen.bund.de](https://docs.rechtsinformationen.bund.de/)
- The GII "Hinweise" page announces no migration to NeuRIS. gesetze-im-internet.de is still live and current (GModG Stand July 2026) — [GII Hinweise](https://www.gesetze-im-internet.de/hinweise.html)
- LegalDocML.de 1.0 is the German application profile of OASIS LegalDocML (Akoma Ntoso), dated 27.03.2020, and is used in federal e-legislation — [LegalDocML.de 1.0 spec (FragDenStaat copy)](https://media.frag-den-staat.de/files/foi/540122/LegalDocML.de_1.0_Spezifikation.pdf); [Bundestag hib 90/2021](https://www.bundestag.de/presse/hib/818262-818262). A third-party MCP project shows ELI paths with a date segment on the NeuRIS test API (`/v1/legislation/eli/bund/bgbl-1/2006/s2748/2025-05-01/1/deu`). This suggests expression-level versions are planned, but it is not official; the source file was seen only as a search-result excerpt — [glama.ai MCP source](https://glama.ai/mcp/servers/@wolfgangihloff/rechtsinformationen-bund-de-mcp/blob/9cbfa2090d120d9ba47e6b5b09135704c58e0311/src/index.ts)
- Drafting rules make amending instructions regular. One article per amended act. Fixed verbs: replace/insert/delete/renumber. Transitional rules must be placed in the principal act, usually in its final provisions, tied to a cut-off date — [Handbuch der Rechtsförmlichkeit 2024, Rn. 462, 559–568](https://www.bmjv.de/SharedDocs/Downloads/DE/Fachpublikationen/HdR_2024.pdf) (via literature entry 23)

### Inferences
- The GEG/GModG gives every phenomenon in the proposal within one document family:
  - partial supersession: § 72(3) exemption extended in 2023
  - repeal and reversal-like change: the 65 % rule was introduced in 2023, its start was postponed in 2026, and it was repealed in July 2026 before it ever applied to most buildings; § 72 was repealed
  - transitional applicability keyed to case dates: installation date, building-application date, owner-occupancy date, certificate issue date
  - future-dated stages: 2027, 2028, 2030
- It also gives the supervisor's question type directly. "Must my gas boiler be replaced?" asked without dates should yield: "if installed before 1 Jan 1991 … (until 29 Jul 2026); if installed after 1 Jan 1991, after 30 years …; since 29 Jul 2026 the ban no longer applies".
- Main difficulty: the July 2026 restructuring breaks section identity (§ 47 → § 35; § 71 ff. → § 43 ff.). Alignment across versions cannot assume stable § numbers. This is a genuine research challenge but adds annotation effort. Section 4 of the proposal prefers stable identifiers.
- § 111(2) ("the version in force at the date of the building application") is a dynamic, recursive applicability rule. It is a strong test item, and one the proposal's scope representation must be able to express.
- With 10 dated change events and about 20–24 sections carrying cut-offs per version, the GEG alone could yield about 40–80 natural questions. That is an estimate, not a count.

### Gaps
- The full text of each amending act (BGBl 2022 S. 1237 Art. 18a; 2023 I Nr. 280; 2026 I Nr. 4, 191, 226) was not opened, so the number of individual amending instructions per act is unknown.
- Not confirmed whether recht.bund.de provides the BGBl in XML/LegalDocML.de or only PDF.
- The EnEG/EnEV/EEWärmeG merger rests on background knowledge and the § 112 wording. It was not checked against the 2020 BGBl.
- The GII "Stand" names Art. 4 of the 2026 act, while buzer.de dates Art. 4 to 1 Jan 2030. Whether GII already incorporates future-dated text was not checked.
- The exact Verkündung date of BGBl. 2026 I Nr. 226 was not confirmed; reports say 28 or 29 Jul 2026.

## 3. Other German candidates (LBauO RLP, BauGB/EStG, Prüfungsordnungen, DIN)

### Takeaway
University examination regulations at RPTU have very explicit amendment chains and enrolment-date cut-offs, but they come as PDFs and need manual work. The current RPTU Master PO Informatik also has almost no grandfathering. LBauO RLP has a classic date-keyed retrofit duty (smoke detectors, existing flats by 12 Jul 2012) and 2025–2026 amendments with split in-force dates, but there is no confirmed open bulk access. BauGB/EStG are available in the same GII/QuantLaw pipeline as the GEG. DIN standards are copyrighted and should be avoided.

### Cited Findings

**Prüfungsordnungen (RPTU Kaiserslautern-Landau, Informatik)**
- The previous Master PO Informatik und Sozioinformatik "vom 16. Juli 2018" was amended by Ordnungen of 29.07.2019, 26.01.2023 and 10.07.2023, each with an official gazette reference (Verkündungsblatt / Amtliche Bekanntmachung). § 25 says it applies to Informatik students enrolling from WS 2018/19 and Sozioinformatik students enrolling from WS 2019/20. Earlier students "können einen Wechsel in diese Prüfungsordnung beim Prüfungsausschuss beantragen" — [RPTU MPO 2018 i.d.F. 10.07.2023](https://www.cs.rptu.de/studium/studierende/ordnungen/inf-ma/Master-PO_Inf_u_Sozioinf.pdf)
- The new Master PO Informatik "vom 17.11.2025 (Amtliche Bekanntmachung Nr. 8 vom 03.12.2025, S. 28)", § 25: (1) applies to students enrolling from WS 2025/26; (2) from the WS 2025/26 exam period it also applies to students enrolled earlier. So there is no grandfathering — [RPTU MPO 2025](https://www.cs.rptu.de/studium/studierende/ordnungen/inf-ma-vor/Master-PO_Informatik.pdf)
- Older FPO versions (2009, 2010, 2012, 2013, 2022) are archived on cs.rptu.de. A consolidated "Lesefassung 2025-10-16" exists with placeholder date "vom TT.MM.2025". Amendment ordinances are published as PDF in the "Amtliche Bekanntmachungen" on KLUEDO — [search results incl. cs.rptu.de archive and KLUEDO](https://kluedo.ub.rptu.de/files/9329/Amtliche%20Bekanntmachung_8_2025_12_03.pdf); [Lesefassung](https://cs.rptu.de/studium/studierende/ordnungen/inf-ma-vor/MA_Informatik_Lesefassung_2025_10_16.pdf)

**Landesbauordnung Rheinland-Pfalz (LBauO)**
- The smoke-detector duty has existed since Dec 2003. Existing flats had to be retrofitted "bis spätestens zum 12. Juli 2012", originally as a five-year transition in § 44 Abs. 8 LBauO, now § 44 Abs. 7 — [FM RLP FAQ (Dec 2020)](https://fm.rlp.de/fileadmin/04/Themen/Baurecht_und_Bautechnik/Bauvorschriften/Rauchwarnmelder/FAQ_Rauchmelderpflicht_in_RLP_Stand_20_12_04__003_.pdf); [FM RLP brochure](https://fm.rlp.de/fileadmin/04/Service/Broschueren__Infomaterial/Rauchmelder_Rauchwarnmelder_Rauchwarnmelderpflicht.pdf). A consumer site claims a different deadline (31 Dec 2020), which conflicts with the state sources — [test.de](https://www.test.de/Rauchmelderpflicht-Welche-Vorschriften-in-Ihrem-Bundesland-gelten-4485955-0/)
- Recent amendments:
  - "Zweites Landesgesetz zur Änderung baurechtlicher Vorschriften" of 22 Sep 2025
  - a law of 19 Nov 2025 amending the LBauO, among other laws
  
  The ministry published a synopsis separating changes in force 1 Nov 2025 from those in force 1 Jan 2026. Earlier synopses exist for 2019 and Feb 2021, and archived full texts for 1961 and 1995 — [FM RLP Synopse 2.0](https://fm.rlp.de/fileadmin/04/Themen/Baurecht_und_Bautechnik/Bauvorschriften/Bauordnungsrecht/Synopse_mit_unterschiedlichen_Inkrafttretenszeitpunkten_2.0.pdf); [Synopse 2019](https://fm.rlp.de/fileadmin/04/Themen/Baurecht_und_Bautechnik/Bauvorschriften/Bauordnungsrecht/Synopse_LBauO_2019.pdf); [GVBl. Nr. 02/2025](https://gvbl.rlp.de/fileadmin/gvbl/2025/GVBl.Nr._02_vom_07.02.2025.pdf)
- Other states' portals show historical versions: Saxony's REVOSax has "Historische Fassung war gültig vom … bis …", and NRW lists dated Fassungen of the BauO NRW — [REVOSax](https://revosax.sachsen.de/vorschrift/16260.1); [recht.nrw.de](https://recht.nrw.de/lrgv/gesetz/08122020-bauordnung-fuer-das-land-nordrhein-westfalen-landesbauordnung-2018-bauo-nrw/)

**BauGB, EStG and other federal statutes**
- Prior et al. (2026) built 312 questions (295 distinct) over six federal statutes (BGB, StPO, AO, EStG, BauGB, HGB) from buzer.de versions. The data repository has no licence — [Prior et al. 2026](https://arxiv.org/abs/2605.23497); [TUMLegalTech/temporal_bias](https://github.com/TUMLegalTech/temporal_bias) (via literature entry 03)

### Inferences
- Prüfungsordnungen are attractive for "enrolled before WS X → old PO, else new PO" questions, and the gazette references make each amendment explicit. On the downside, the 2025 RPTU PO shows that transitional rules can be one sentence of "applies to everyone". The documents are PDF-only, with no API or XML, and each PO family has only about 3–5 amendments. Amendment ordinances are short "Artikel"-style texts, so alignment is manual but small.
- University statutes (Satzungen) of public universities are very likely "amtliche Werke" under § 5 UrhG (see Section 5). This needs confirming with the university.
- LBauO RLP is the thematically closest match to the running example, which is about smoke detectors. Its open-access and versioning situation is unverified, so it is better as a secondary or case-study family than as the main corpus.
- DIN standards: avoid. They are copyrighted, paid documents, and § 5(3) UrhG explicitly keeps copyright for private standards referenced in laws. This was not checked against the statute text (see Gaps).

### Gaps
- The terms of use and the historical-version support of landesrecht.rlp.de (the juris-based Landesrecht portal) were not checked.
- The RPTU Änderungsordnungen 2019/2023 themselves were not read, so their drafting style (instruction-based vs. restatement) is not known.
- § 5 Abs. 3 UrhG (private standards) and DIN licensing were not checked against primary sources.
- Other RPTU or university POs were not checked for richer grandfathering clauses (e.g. "Studierende, die vor … eingeschrieben wurden, können ihr Studium bis … nach der bisherigen Ordnung abschließen"). This pattern is common, but no example source is cited here.

## 4. Public versioned corpora and tools: licence, versioning, amendment metadata

### Takeaway
For Germany, the only free route to complete historical versions is the **QuantLaw daily GII archive**: BSD-3, 2019-06-10 to 2026-12-13, XML. Paired with the BGBl amending acts on recht.bund.de, it gives both explicit amendment instructions and the resulting text.

Of the foreign options, **legislation.gov.uk** is the only one with official, structured amendment metadata ("effects": type, affecting/affected provision, in-force dates) and point-in-time URIs under the OGL v3.0. **eCFR** offers a keyless point-in-time API. **EUR-Lex** has consolidated versions plus CELEX-linked amending acts.

NeuRIS is still a trial without versioning or a licence. Open Legal Data and C-DBR are current-version only.

### Cited Findings
- QuantLaw/gesetze-im-internet: XML plus attachments from GII, weekly from 10 Jun 2019, daily since May 2020. Repository licence BSD-3-Clause; nothing is said about the texts' licence — [QuantLaw repo](https://github.com/QuantLaw/gesetze-im-internet). It has 2,185 tags, the latest 2026-12-13 (as of 2026-12-15).
- Prior et al. (2025) linked 148 Gazettes to snapshot diffs and processed 140 of them into 908 paragraph-level pairs. The pairs are not public. Retroactive amendments were excluded. The best LLM consolidation matched 50.33 % for single amendments and 20.51 % for chains — [Prior et al. 2025](https://aclanthology.org/2025.nllp-1.29/) (via literature entry 19)
- C-DBR (Corpus des Deutschen Bundesrechts): 6,811 federal statutes and ordinances from GII, snapshot 7 Jan 2025, updated about quarterly. Formats CSV/PDF/EPUB/TXT/XML. CC0 1.0. Consolidated current versions; historical versions not stated — [Zenodo C-DBR](https://zenodo.org/records/14592346)
- Open Legal Data: German laws and decisions via REST API and MCP server, with datasets under ODbL 1.0 and code under MIT. It harvests "the latest version" of federal legislation and has no amendment history — [de.openlegaldata.io](https://de.openlegaldata.io/) (via literature entry 65)
- Coupette et al. publish annual German and US snapshots (1998–2019) as graphs. The German raw text came from juris. Licence CC BY-NC-ND 4.0, which does not allow derivatives — [Zenodo 4660133](https://doi.org/10.5281/zenodo.4660133) (via literature entry 24)
- NeuRIS: trial API, versioning planned, no licence until about 2028 — [docs.rechtsinformationen.bund.de](https://docs.rechtsinformationen.bund.de/)
- legislation.gov.uk:
  - Point-in-time versions by date in the URI. The base date is 1 Feb 1991; earlier dates redirect to the base version. `/prospective` versions are available.
  - Data via `/data.xml` and content negotiation.
  - "All content is available under the Open Government Licence v3.0 except where otherwise stated."
  
  Source: [legislation.gov.uk URI docs](https://www.legislation.gov.uk/developer/uris)
- legislation.gov.uk "effects": each effect records the effect type ("inserted", "words substituted", "repealed", …), the affecting and affected provisions, savings, in-force dates (possibly several per extent or purpose), the commencement authority, extent, and "applied"/"requires applied" flags. It links to, but does not contain, machine-readable amending text — [effects data model](https://legislation.github.io/data-documentation/model/effects.html)
- Limitations: unapplied effects are visible only in latest or prospective views, not in point-in-time views. Effects are captured only for certain legislation types — [legislation.gov.uk limitations](https://www.legislation.gov.uk/developer/limitations); [API overview](https://legislation.github.io/data-documentation/api/overview.html)
- VersionQA-Legal: 547 questions over amended UK Acts, under the OGL — [Stuhlmann et al. 2026](https://arxiv.org/abs/2510.08109) (via proposal 6.1 / literature entry 01)
- eCFR Versioner API: base `https://www.ecfr.gov/api/versioner/v1`, with no API key. Endpoints include `/full/{date}/title-{n}.xml`, `/versions/title-{n}.json` and `/structure/{date}/title-{n}.json` — [eCFR developer resources](https://www.ecfr.gov/reader-aids/ecfr-developer-resources); endpoint list from a third-party catalog, [apis.io](https://apis.io/apis/ecfr/ecfr-versioner-service-api/)
- LawInForce-eCFR has 805 numeric-threshold amendment pairs and 3,220 QA items, but the data was not found online — [LawInForce-eCFR](https://aclanthology.org/2026.aacl-long.42.pdf) (via literature entry 11)
- EUR-Lex: Commission Decision 2011/833/EU sets the conditions for reusing Commission documents, generally without individual application, except where third-party rights apply — [ELI 2011/833](https://eur-lex.europa.eu/eli/dec/2011/833/oj/eng)
- French comparison sets: FiscalQA Pro (32,436 CGI article versions, CC BY 4.0) — [arXiv 2608.09393](https://arxiv.org/abs/2608.09393); Etcheverry et al. consolidation triplets (3,124), HF licence "ludov.1.0" — [HF DoctrineAI/legal_consolidation](https://huggingface.co/datasets/DoctrineAI/legal_consolidation) (via literature entries 08, 20)

### Inferences
- QuantLaw + BGBl can automatically provide the version timeline (diff of daily snapshots) and the `<standangabe>` pointer to the amending act. The amendment instructions themselves are PDFs on recht.bund.de, so linking requires PDF parsing, or LLM extraction as in Prior et al.
- legislation.gov.uk is the strongest source of fully automatic amendment metadata. It is a good second (contrast) corpus if the thesis wants delta metadata without PDF parsing, but it is English and outside the German focus.

### Gaps
- Not checked against the primary source:
  - the EUR-Lex legal notice text (whether reuse is "authorised provided the source is acknowledged", and the "documentation only" status of consolidated texts)
  - the CELLAR SPARQL details
  - the eCFR licence statement (US federal works are generally public domain)
- Whether the NeuRIS production API already serves past versions for some norms is unclear. The docs say no, and a third-party test-environment URL suggests dated ELIs.

## 5. Copyright: may German statutes and GII texts be reused?

### Takeaway
Federal and state statutes, ordinances and official notices have no copyright under § 5(1) UrhG, so the texts can be redistributed. Other official works published for general information (§ 5(2)) are also free, subject to the no-alteration and source-citation rules. GII states no licence for its consolidated texts. Downstream compilations carry their own licences: QuantLaw BSD-3, C-DBR CC0, Open Legal Data ODbL.

### Cited Findings
- § 5(1) UrhG: "Gesetze, Verordnungen, amtliche Erlasse und Bekanntmachungen sowie Entscheidungen und amtlich verfaßte Leitsätze zu Entscheidungen genießen keinen urheberrechtlichen Schutz." — [gesetze-im-internet.de/urhg/__5](https://www.gesetze-im-internet.de/urhg/__5.html)
- § 5(2) UrhG: the same applies to "andere amtliche Werke, die im amtlichen Interesse zur allgemeinen Kenntnisnahme veröffentlicht worden sind", subject to §§ 62(1)–(3) and 63(1)–(2) (no alteration, cite the source) — [gesetze-im-internet.de/urhg/__5](https://www.gesetze-im-internet.de/urhg/__5.html)
- GII states no licence or copyright terms, explicitly allows deep links, and calls its consolidations "nicht amtlich" — [GII Hinweise](https://www.gesetze-im-internet.de/hinweise.html)
- The C-DBR author releases the GII-derived corpus under CC0 and calls it free of copyright — [Zenodo C-DBR](https://zenodo.org/records/14592346)
- The Prior et al. (2026) questions have no licence, and the statute versions come from buzer.de, a private site — [temporal_bias repo](https://github.com/TUMLegalTech/temporal_bias) (via literature entry 03)

### Inferences
- The consolidated GII text is unofficial, but its content is the statute text, which § 5(1) covers. A database-maker right (§ 87a ff. UrhG) for the compiler cannot be ruled out. The established public archives (QuantLaw BSD-3, C-DBR CC0) suggest the community treats the texts as freely reusable. Redistributing a small benchmark of excerpts plus questions is low-risk. Copying buzer.de's compiled histories wholesale is riskier than rebuilding from QuantLaw/GII.

### Gaps
- No legal opinion was found on § 87a database rights in GII or buzer.de compilations, or on the status of NeuRIS data before its licence is set (around 2028).

## 6. Which corpus is best, and what does a 50–150-question benchmark cost?

### Takeaway
Recommendation: **German federal law via the QuantLaw GII archive plus BGBl amending acts.** Use the **GEG/GModG as the anchor family** (10 dated change events 2020–2030, explicit Übergangsvorschriften, many installation/application-date cut-offs, a 2026 repeal and reversal, and future-dated stages). Add **2–4 further federal families** with transitional rules, such as BauGB (§§ 233 ff.) or EStG (§ 52), to reach a small family-level split. A **RPTU Prüfungsordnung chain** can serve as a small hand-built case study. 50–150 questions are feasible over about 3–5 families. The proposal's "15–20 families" would no longer be needed.

### Cited Findings
- Comparison:

  | Corpus | Amendment form | Historical versions | Format / access | Licence | Date-conditional rules | Fit |
  |---|---|---|---|---|---|---|
  | GEG/GModG (GII + QuantLaw + BGBl) | Instruction-based amending acts in the BGBl; 7 acts, 10 dated events incl. 2027/2028/2030 stages | Daily snapshots 2019-06-10 → 2026-12-13 | XML (gii-norm DTD); BGBl from 2023 on recht.bund.de (format unconfirmed) | § 5 UrhG; QuantLaw BSD-3 | 46–51 cut-off phrases in 21–24 §§ per version; § 111 application-date rule | Best |
  | Other federal laws (BauGB, EStG …) | Same pipeline | Same | Same | Same | Not counted | Good additional families |
  | LBauO RLP | Landesgesetze in GVBl; ministry synopses | Archive PDFs 1961/1995; portal unverified | PDF/portal | § 5 UrhG (portal terms unverified) | Retrofit by 12 Jul 2012; 2025/26 split in-force dates | Thematically ideal, access uncertain |
  | RPTU Prüfungsordnungen | Änderungsordnungen in Amtl. Bekanntmachungen (3 for MPO 2018) | Archived POs on cs.rptu.de | PDF only | Likely § 5 UrhG (unverified) | Enrolment-semester cut-offs; weak grandfathering in 2025 PO | Case study |
  | legislation.gov.uk | Structured effects records plus amending Acts | Point-in-time since 1991 | XML / API | OGL v3.0 | Not counted | Best metadata, not German |
  | eCFR | Amendments via Federal Register | Point-in-time API | XML/JSON, no key | Not verified (likely public domain) | Not counted | Contrast only |
  | NeuRIS | — | Planned | XML/HTML/JSON | None until ~2028 | — | Not yet usable |

  Sources: as cited in Sections 2–5.
- The literature review notes that with under 200 questions only large differences are detectable (about 7–13 points at n = 198, Miller), and recommends family-level clustering — literature/README.md "Evaluation design" (local file; entries 72, 75)

### Inferences
- **Effort estimate** (rough; judgment, not measured):
  - Pipeline setup: about 1–2 weeks. Pull GEG and 2–4 other laws from QuantLaw tags, deduplicate identical versions, diff at § level, read `<standangabe>` for the amending act, fetch the BGBl PDFs.
  - Annotating about 10 change events per family, with scopes and transitional rules: about 1–2 days per family.
  - Writing and second-reviewing about 30 questions per family: about 2–3 days per family.
  - Total for 100–120 questions over 4 families: about 4–6 weeks for one person. This fits the supervisor's smaller target.
- **Question design for date-less queries:** GEG gives natural conditional answers. For example: "Does a gas boiler have to be shut down?" → "If installed before 1 Jan 1991 … ; if after, after 30 years …; since 29 Jul 2026 the duty no longer exists." Or: "Which GEG version applies to my new build?" → "The version in force when the building application was filed (§ 111(2))."
- Risks:
  - The July 2026 renumbering (identity alignment).
  - Partially unverified BGBl machine formats (PDF parsing may be needed).
  - Little GEG case law or expert commentary to validate answers.
  
  To mitigate the last risk, use the GEG's own transitional texts as gold, and get one legally trained reviewer to check a sample.
- If the thesis needs a corpus with automatically extractable amendment metadata and no PDF parsing, legislation.gov.uk (OGL) is the fallback contrast corpus. It does not meet the German focus.

### Gaps
- Transitional cut-offs for BauGB, EStG or other candidate families were not counted, so these families are not ranked here.
- Whether BGBl 2023+ issues are downloadable as XML was not checked. This decides whether amendment extraction is XML- or PDF-based.
- The effort figures are estimates, not measurements.
