## 49. Test of Time: A Benchmark for Evaluating LLMs on Temporal Reasoning

| Field | Value |
|---|---|
| Authors | Bahare Fatemi, Mehran Kazemi (ICLR proceedings: Seyed Mehran Kazemi), Anton Tsitsulin, Karishma Malkan, Jinyeong Yim, John Palowitch, Sungyong Seo, Jonathan Halcrow, Bryan Perozzi |
| Year | 2025 |
| Venue | International Conference on Learning Representations (ICLR 2025), conference paper |
| Theme | Temporal QA and temporal reasoning |
| Type | peer-reviewed paper (benchmark) |
| Landing page | <https://proceedings.iclr.cc/paper_files/paper/2025/hash/eb7295a8bc613b375726659c2ecd6f14-Abstract-Conference.html>: checked 2026-12-13 with Playwright: HTTP 200, title and authors match. Also checked <https://arxiv.org/abs/2406.09170> (HTTP 200, only v1, 13 Jun 2024, no venue comment). OpenReview was not checked: it showed a "Verifying your browser" page |
| Downloaded from | <https://proceedings.iclr.cc/paper_files/paper/2025/file/eb7295a8bc613b375726659c2ecd6f14-Paper-Conference.pdf> |
| File | `49-fatemi-2025-test-of-time/test-of-time.pdf` (22 pages) |
| Code / data | <https://huggingface.co/datasets/baharef/ToT> (opened, HTTP 200) |
| Cite as | Fatemi, B., Kazemi, S. M., Tsitsulin, A., Malkan, K., Yim, J., Palowitch, J., Seo, S., Halcrow, J., & Perozzi, B. (2025). Test of Time: A benchmark for evaluating LLMs on temporal reasoning. In *International Conference on Learning Representations (ICLR 2025)*. https://proceedings.iclr.cc/paper_files/paper/2025/hash/eb7295a8bc613b375726659c2ecd6f14-Abstract-Conference.html |

### Summary

The authors argue that temporal-reasoning benchmarks built on real knowledge-graph facts let LLMs answer from memorised knowledge, so they build synthetic tests instead (p. 1–2). ToT-Semantic gives the model a list of anonymised time-stamped facts and asks eight question types (for example EventAtTimeT, BeforeAfter, Timeline), 2,800 questions in total (p. 5); ToT-Arithmetic has 1,850 crowd-sourced questions on date and duration arithmetic (p. 6). Across five LLMs, questions that need one fact are easier than multi-fact ones: EventAtWhatTime averages 91.94% but Timeline only 31.66% (Table 6, p. 8). The order of the facts in the prompt matters: average accuracy is 58.82% with shuffled facts and 71.95% when facts are sorted by target entity and start time (Table 8, p. 9). Duration questions in ToT-Arithmetic average 15.40% (Table 9, p. 10).

### Relevance to AmendRAG

- Evaluation design and baseline: Table 8 is direct evidence for how to order evidence in the ordered-evidence long-context baseline (sorted beats shuffled by about 13 points on average). The finding that "is date T inside interval [T1, T2]" is harder than reading a date off a fact (p. 9) supports doing the date logic deterministically rather than in the LLM.
- Its facts are synthetic, anonymised, one fact per sentence (Appendix H, p. 21–22), with no amendments, partial changes, reversals or source documents. The thesis's natural amendment histories test what ToT leaves out.

### Checks

Proposal cites "Fatemi, B., et al. (2024) … arXiv:2406.09170" and asks to check for ICLR 2025. Confirmed: published at ICLR 2025 (proceedings page and PDF header "Published as a conference paper at ICLR 2025"). The citation year should be 2025 for the peer-reviewed version; the folder slug keeps 2024 as assigned. arXiv has only v1 (June 2024); I did not compare it with the ICLR version, so numbers above are from the ICLR PDF only.
