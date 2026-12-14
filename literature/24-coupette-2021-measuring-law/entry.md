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
