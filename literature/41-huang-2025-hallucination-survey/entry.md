## 41. Hallucination survey: A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions

| Field | Value |
|---|---|
| Authors | Lei Huang, Weijiang Yu, Weitao Ma, Weihong Zhong, Zhangyin Feng, Haotian Wang, Qianglong Chen, Weihua Peng, Xiaocheng Feng, Bing Qin, Ting Liu |
| Year | 2025 (ACM TOIS 43(2), online 24 Jan 2025, print issue 31 Mar 2025, per Crossref); the downloaded arXiv v2 is dated 19 Nov 2024 |
| Venue | ACM Transactions on Information Systems 43(2), pp. 1–55, DOI 10.1145/3703155; arXiv comment "Accepted by ACM Transactions on Information Systems (TOIS)" |
| Theme | Foundations: LLMs and RAG |
| Type | survey (peer-reviewed journal article) |
| Landing page | <https://arxiv.org/abs/2311.05232>: checked 2026-12-13 with Playwright: HTTP 200, title and all 11 authors match; latest v2 (19 Nov 2024); related DOI 10.1145/3703155. Journal volume, issue and pages taken from Crossref (api.crossref.org/works/10.1145/3703155); the ACM DL page itself was not opened (dl.acm.org shows a Cloudflare check to the helper) |
| Downloaded from | <https://arxiv.org/pdf/2311.05232v2> |
| File | `41-huang-2025-hallucination-survey/hallucination-survey.pdf` (58 pages, arXiv v2 in ACM TOIS format) |
| Code / data | none found in the PDF |
| Cite as | Huang, L., Yu, W., Ma, W., Zhong, W., Feng, Z., Wang, H., Chen, Q., Peng, W., Feng, X., Qin, B., & Liu, T. (2025). A survey on hallucination in large language models: Principles, taxonomy, challenges, and open questions. *ACM Transactions on Information Systems, 43*(2), 1–55. https://doi.org/10.1145/3703155 |

### Summary

The survey proposes a taxonomy that splits LLM hallucination into *factuality* hallucination (factual contradiction, factual fabrication) and *faithfulness* hallucination (instruction inconsistency, context inconsistency, logical inconsistency) (pp. 2, 6–7). It traces causes to data, training and inference, including the knowledge boundary of pre-training data and knowledge that becomes outdated after training (Section 3.1.2, pp. 9–10). It reviews detection methods and benchmarks (Section 4, Table 4, p. 17) and mitigation methods (Section 5). A dedicated section explains why retrieval-augmented LLMs still hallucinate: *retrieval failure* (including sources that are incorrect or outdated) and a *generation bottleneck* caused by noisy context, context conflicts and poor use of context (Section 6, pp. 27–31); it also reviews source attribution in RAG (p. 32). It reports no experiments of its own.

### Relevance to AmendRAG

- Motivation and terminology: answers that state a superseded rule are factuality errors caused by outdated or conflicting retrieved context; answers that misreport a cited passage are faithfulness (context inconsistency) errors. The thesis can use this vocabulary when it classifies errors in its evaluation.
- What it leaves open: the survey treats outdated knowledge as a property of the source or the model, not as a structured history where several versions are valid for different cases. Deterministic reconstruction plus citation and abstention is one mitigation the survey's RAG section does not cover.

### Checks

Venue and year verified: ACM TOIS, volume 43, issue 2, pages 1–55, published online 24 January 2025 (Crossref), so "ACM Transactions on Information Systems (2025)" is correct. The arXiv v2 PDF carries a placeholder ACM footer ("Vol. 1, No. 1, Article 1, January 2024", p. 1); do not cite those numbers. The article number could not be verified (not in the Crossref record I read, and the ACM page is behind a bot check).
