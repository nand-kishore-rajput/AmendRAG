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
