## 52. Entity-based knowledge conflicts: Entity-Based Knowledge Conflicts in Question Answering

| Field | Value |
|---|---|
| Authors | Shayne Longpre, Kartik Perisetla, Anthony Chen, Nikhil Ramesh, Chris DuBois, Sameer Singh |
| Year | 2021 |
| Venue | Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing (EMNLP 2021), pp. 7052–7063 |
| Theme | Knowledge conflicts and outdated context |
| Type | peer-reviewed paper |
| Landing page | <https://aclanthology.org/2021.emnlp-main.565/>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2109.05052> (HTTP 200, latest v2, 12 Jan 2022; comment "Accepted to Empirical Methods in Natural Language Processing (EMNLP) 2021") |
| Downloaded from | <https://aclanthology.org/2021.emnlp-main.565.pdf> |
| File | `52-longpre-2021-knowledge-conflicts/knowledge-conflicts.pdf` (12 pages) |
| Code / data | <https://github.com/apple/ml-knowledge-conflicts> (opened, HTTP 200; now served as apple-aiml-research/ml-knowledge-conflicts) |
| Cite as | Longpre, S., Perisetla, K., Chen, A., Ramesh, N., DuBois, C., & Singh, S. (2021). Entity-based knowledge conflicts in question answering. In *Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing* (pp. 7052–7063). Association for Computational Linguistics. https://doi.org/10.18653/v1/2021.emnlp-main.565 |

### Summary

The paper defines knowledge conflicts as cases where the passage given at inference time contradicts what the model learned in training (p. 1). It builds conflicts automatically by replacing every mention of a named-entity answer in the gold passage with another entity, so the correct answer changes (Figure 1 and §2, p. 1–2). It measures a "memorization ratio" MR = p_o / (p_o + p_s), the share of predictions that return the original (memorised) answer rather than the substituted one (p. 5). A T5 reader trained on NQ has MR 30% on NQ train and 27% on NQ dev with answer overlap; a NewsQA-trained reader has MR up to 94% (Figure 3, p. 5). MR rises with model size, from under 15% to 50% or more (p. 6). Adding substituted examples to training cuts MR to near zero (for example 29.5 → 2.6 on NQ train) and improves EM on out-of-distribution sets by 7.1 (NQ dev NAO) and 4.4 (NewsQA) points (Table 4, p. 9).

### Relevance to AmendRAG

- Motivation: when an amendment changes a rule the model has memorised, the model may ignore the retrieved amended text and answer from memory. This supports deterministic reconstruction from stored change events instead of trusting the LLM to prefer the context.
- Its conflicts are artificial single-entity swaps in one passage, with a single correct context. Amendment collections contain several legitimate versions at once (old rule, new rule, transitional rule), and the right one depends on dates. That is an inter-context, time-scoped conflict, which this paper does not study.

### Checks

Citation confirmed: EMNLP 2021, ACL Anthology page found (<https://aclanthology.org/2021.emnlp-main.565/>, DOI 10.18653/v1/2021.emnlp-main.565). Minor internal inconsistency in the paper: the abstract and introduction say the mitigation improves out-of-distribution results "by 4%–7%" (F1 in the introduction), but Table 4 reports EM gains of +4.4 and +7.1. No other issues.
