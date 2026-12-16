# 03. Asking For An Old Friend: summary by page

Paper: [asking-old-friend.pdf](../03-prior-2026-asking-old-friend/asking-old-friend.pdf) (10 pages) · Entry: [entry.md](../03-prior-2026-asking-old-friend/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=1)): Title and authors; Abstract; Keywords; ACM Reference Format; 1 Introduction; Contributions (starts); Figure 1
- [Page 2](#page-2) ([PDF p. 2](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=2)): Contributions (continued); 2 Background; 2.1 Temporal generalization of LLMs; 2.2 Temporal shifts and adaption in the legal domain; 2.3 Challenges (starts)
- [Page 3](#page-3) ([PDF p. 3](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=3)): 2.3 Challenges (continued); 2.4 Diagnosing post-cutoff staleness and recency bias; 3 Data; 3.1 Data Sources and Preparation; 3.2 Post-Cutoff Amendment Questions (starts)
- [Page 4](#page-4) ([PDF p. 4](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=4)): 3.2 Post-Cutoff Amendment Questions (example continued); 3.3 Pre-Amendment Questions; 3.4 Multi-Provision Pre-Amendment Questions (starts)
- [Page 5](#page-5) ([PDF p. 5](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=5)): Figure 2; 3.4 Multi-Provision Pre-Amendment Questions (example continued); 3.5 Human Expert Evaluation of Synthesized QA sets; 4 Experiments; 4.1 Model and RAG Configurations (starts)
- [Page 6](#page-6) ([PDF p. 6](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=6)): 4.1 Model and RAG Configurations (continued); Figure 3; 4.2 Post-Cutoff Questions; 4.3 Pre-Amendment Questions (starts)
- [Page 7](#page-7) ([PDF p. 7](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=7)): Figure 4; Figure 5; 4.3 Pre-Amendment Questions (continued)
- [Page 8](#page-8) ([PDF p. 8](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=8)): 4.3 Pre-Amendment Questions (continued); 4.4 Perfect Score Analysis; 4.5 Recency Bias; 4.6 LLM Judge Validation; 5 Discussion; 5.1 Knowledge Cutoff as a Critical Failure Point; 5.2 RAG as a Valid Mitigation Strategy
- [Page 9](#page-9) ([PDF p. 9](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=9)): Table 1; Figure 6; 5.3 Web Search Tool Calling Prone to Recency Bias; 6 Conclusion and Open Questions (starts)
- [Page 10](#page-10) ([PDF p. 10](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=10)): 6 Conclusion and Open Questions (continued); 7 AI Use Disclosure; 8 Acknowledgements; References [1]–[20]

## Page 1

[PDF p. 1](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=1)

**Sections on this page:** Title and authors; Abstract; Keywords; ACM Reference Format; 1 Introduction; Contributions (starts); Figure 1

### Summary
- Authors: Max Prior, Andreas Schultz, Matthias Grabmair (Technical University of Munich). The paper appears in ICAIL 2026 (ACM, 10 pages). The arXiv stamp reads 2605.23497v2 [cs.CL], 25 Sep 2026.
- Abstract: LLMs have fixed training cutoffs and static parametric knowledge, while statutory law keeps changing. The paper studies two temporal failure modes. **Post-cutoff staleness** means applying superseded rules after an amendment. **Recency bias** means preferring newer provisions when a historical version governs the facts.
- The benchmark has 312 expert-validated, time-sensitive German statutory QA pairs in three categories: Post-Cutoff Amendment, Pre-Amendment, and Multi-Provision Pre-Amendment Questions.
- Five LLMs (OpenAI, Anthropic, DeepSeek) are tested in four settings: Vanilla, Web-search, and two RAG variants that enforce temporal validity by extracting the fact date and filtering versions. Scoring uses an LLM-as-a-judge validated against human expert ratings.
- Headline findings: Vanilla degrades severely on post-cutoff questions. Both RAG approaches improve all question types. Web search gives unstable gains and a marked recency bias on historically anchored tasks. The authors conclude that temporal validity should be treated as a hard constraint.
- Introduction motivation: the 2025 Thomson Reuters report shows LLM tool use in legal practice rising from 14% (2024) to 26% (2025). Of users, 40% use the tools daily, and 73% use them for legal research. The survey (1,702 respondents) is dominated by common-law respondents and has none from Germany. A 2024 Bavarian Bar (BAV) survey of 558 Bavarian attorneys names legal research as the top AI use case (73.1%).
- The problem: a legal answer is correct only for a specific version of a provision and its temporal applicability, but LLMs have a fixed knowledge cutoff.
- Contribution 1 (temporal legal benchmark): 312 QA pairs, published at github.com/TUMLegalTech/temporal_bias. Contribution 2 (diagnostic evaluation, starts here): ChatGPT-5.1 and Claude Sonnet 3.7 are used for post-cutoff tasks because their cutoffs precede the evaluation date.
- Figure 1 shows the pipeline for generating Post-Cutoff Amendment questions. Paragraph versions Vn and Vn+1 go to an LLM that checks whether the change is substantive. A non-substantive change loops back to the statute; a substantive one goes to a second LLM that generates a QA pair.

### Key terms / numbers
- Post-cutoff staleness; recency bias
- 312 QA pairs; 3 categories; 5 LLMs; 4 inference settings
- Keywords: LLMs, Temporal Generalization, Recency Bias, Legal QA, LLMaaJ

## Page 2

[PDF p. 2](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=2)

**Sections on this page:** Contributions (continued); 2 Background; 2.1 Temporal generalization of LLMs; 2.2 Temporal shifts and adaption in the legal domain; 2.3 Challenges (starts)

### Summary
- Contribution 2 (continued): for the historical-reasoning tasks (Pre-Amendment and Multi-Provision), the authors use the newest models at the time of the experiments: ChatGPT-5.2, Claude 4.5 Opus and DeepSeek v3.2. Even these often fail to override recent parametric knowledge when the facts call for a superseded provision.
- Contribution 3 (temporal RAG mitigation): two RAG strategies, RAG-kNN and RAG-ToC, both using "as-of date" filtering. Restricting retrieval to the relevant legal timeframe is presented as the most effective mitigation.
- 2.1 Temporal generalization. Lazaridou et al. [7]: LM performance degrades as evaluation data moves beyond the training window, so time should be treated as its own generalization factor. Zhu et al. [20] (FreshBench): describe nostalgia bias, neophilia bias and "Temporal Degeneration"; newer models often degrade faster on future-oriented tasks. Vladika et al. [14] (MedRevQA, MedChangeQA): LLMs give outdated medical verdicts.
- 2.2 Legal domain. Models must stay reliable as provisions change and must still support historical provisions when needed. ChronosLex [13]: legal classification performance depends on temporal training alignment, and chronological incremental training with continual learning helps. LexTempus [12]: a frozen backbone plus a growing pool of adapter experts, added on loss or perplexity shifts and chosen by a non-parametric router, so older legal regimes are not forgotten.
- Both ChronosLex and LexTempus are reactive. They cannot handle new legislation until it appears in training data.
- RAG [8] is the standard way to add fresh information without retraining. STARA [11] (Statutory Research Assistant) splits codes into annotated provisions, shortlists them with a keyword filter, and uses an LLM to classify and extract. Updating the corpus keeps it current.
- 2.3 Challenges (starts): evaluating legal RAG needs more than factual checks. Zheng et al. [19] provide benchmarks pairing questions with gold passages and answers. They show that higher recall alone does not guarantee better QA (continues on p. 3).

### Key terms / numbers
- Nostalgia bias / neophilia bias / Temporal Degeneration (FreshBench [20])
- ChronosLex [13], LexTempus [12], STARA [11]

## Page 3

[PDF p. 3](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=3)

**Sections on this page:** 2.3 Challenges (continued); 2.4 Diagnosing post-cutoff staleness and recency bias; 3 Data; 3.1 Data Sources and Preparation; 3.2 Post-Cutoff Amendment Questions (starts)

### Summary
- 2.3: recency bias can arise at both retrieval and reasoning. Fang et al. [6] add synthetic publication dates to unchanged passages and find that LLM rerankers promote "newer" ones, shifting the average year of the top results. Zhang et al. [17] find era sensitivity in long-context LLMs: they are more accurate on modern cases than 19th-century ones, and accuracy falls as the gap between overruling and overruled decisions grows. Abstention [16] is suggested as a safer response to queries beyond the model's temporal knowledge.
- 2.4 gap analysis. LLMs Overruled? [17] targets common law only. GerLayQA [1] (about 21k German forum questions with lawyer answers, 2004–2023) filters out pairs whose cited statutes were amended, so it cannot measure recency bias or post-cutoff staleness. LEXAM [5] (4,886 exam questions, 2016–2023, ensemble LLM judge) does not test either failure mode. The authors claim to fill this gap.
- 3.1 Data source: Germany has no public, legally authoritative, machine-readable database of historical consolidated statutes [9]. The authors therefore use **buzer.de**, a private site with unofficial consolidated versions of federal law and their in-force dates [2].
- All QA sets were generated synthetically with **Gemini 3 Pro Preview**. The prompts are in the GitHub repository.
- Paragraphs are drawn from six statutes: BGB (Civil Code), StPO (Criminal Procedure), AO (Fiscal Code), EStG (Income Tax Act), BauGB (Federal Building Code) and HGB (Commercial Code). The goal is to avoid textbook and landmark cases that are overrepresented in training data, and to spread questions across time periods and subdomains.
- 3.2 Post-Cutoff Amendment Questions probe staleness. The pipeline (Fig. 1) picks a paragraph whose version starts after the cutoff and pairs it with the version just before. An LLM confirms whether there is a substantive change; if not, the pipeline tries another paragraph. The LLM then writes a case question with a fact date after the cutoff.
- Definition: a change is **substantive** if it changes rights or obligations, requirements, deadlines, thresholds, percentages, amounts or jurisdictions, rather than being an editorial edit.
- The example (translated) starts here: a tenant objects by email on 20 Feb 2025 to a termination received on 10 Feb 2025, and the landlord claims the objection needed a hand-signed letter (continues on p. 4).

### Key terms / numbers
- Substantive provision change (definition above)
- 6 statutes: BGB, StPO, AO, EStG, BauGB, HGB
- Generator: Gemini 3 Pro Preview; data source: buzer.de

## Page 4

[PDF p. 4](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=4)

**Sections on this page:** 3.2 Post-Cutoff Amendment Questions (example continued); 3.3 Pre-Amendment Questions; 3.4 Multi-Provision Pre-Amendment Questions (starts)

### Summary
- Post-cutoff example answer: the objection is valid. § 574b(1) sentence 1 BGB, in the version in force in February 2025, requires only text form (§ 126b BGB), and email satisfies text form. Before 1 January 2025 the provision required written form, so the landlord would have been right. The correct answer therefore depends on knowing the post-cutoff law.
- 3.3 Pre-Amendment Questions: the construction is the same but the roles are reversed. Applying the current provision gives the wrong answer; the older version is required. The pipeline picks a paragraph with several versions, classifies each version transition as substantive or not, and has the LLM write a QA pair with a fact date inside the older version's validity period. The temporal reasoning is implicit in the facts; the question never asks about historical law directly.
- Pre-Amendment example (translated): on 3 March 2017 a police officer orders a blood sample for suspected drunk driving (§ 316 StGB) without a judicial order, although an investigating judge is available. Under § 81a StPO as it stood then, the judge must order the sample unless delay endangers the investigation, so the order was unlawful.
- The current § 81a(2) sentence 2 StPO lets police order blood samples for certain traffic offences without a judge, but this came into force only on 24 August 2017. Applying the current version would give the wrong conclusion.
- 3.4 Multi-Provision Pre-Amendment Questions: answering requires combining several provisions. There is no post-cutoff multi-provision set because there were too few version changes after November 2024.
- Three-stage pipeline (Fig. 2): (1) pick an anchor paragraph, show the LLM the statute's table of contents, and have it pick thematically related paragraphs; at least one must have multiple versions with a confirmed substantive change. (2) Generate a temporally neutral case question from the current versions of all selected paragraphs. (3) "Temporalize" the question by injecting all historical versions and a fact date that requires at least one provision in its earlier version, while others may remain current.
- The multi-provision example (G-GmbH vs. auditor P) begins at the bottom of the page.

### Key terms / numbers
- § 574b BGB: written form changed to text form, effective 1 Jan 2025
- § 81a(2) StPO traffic-offence exception in force since 24 Aug 2017
- Post-cutoff reference point: November 2024

## Page 5

[PDF p. 5](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=5)

**Sections on this page:** Figure 2; 3.4 Multi-Provision Pre-Amendment Questions (example continued); 3.5 Human Expert Evaluation of Synthesized QA sets; 4 Experiments; 4.1 Model and RAG Configurations (starts)

### Summary
- Figure 2 shows the multi-provision pipeline. An LLM retrieves paragraphs similar to anchor Paragraph A using the ToC. Version pairs (Vn, Vn+1) are checked for substantive change, with a loop back if the change is not substantive. An LLM generates a QA pair, which is then temporalized.
- Example: on 10 March 2020, auditor P negligently issues an unqualified audit opinion, and G-GmbH loses EUR 1.2 million. The shortened answer walks through § 323(1) sentence 3 HGB (basis of claim), § 316 HGB (duty to audit), §§ 317 and 322 HGB (breach of duty), fault and damage, and the liability cap in § 323(2) HGB.
- Outcome: under § 323(2) sentence 1 HGB as in force in March 2020, liability for negligence was capped at EUR 1 million per audit, so G-GmbH recovers only EUR 1 million. The current version raises the cap to EUR 1.5 million for non-capital-market-oriented companies, which would allow full recovery of the 1.2 million.
- 3.5 Human expert evaluation: three legal experts (two senior law students and one fully qualified lawyer) reviewed every generated pair. They accepted **312 of 697**.
- Rejection reasons: (i) the change was only editorial; (ii) the question contained several independent sub-questions; (iii) the legal outcome was the same under either version; (iv) the generated answer contained legal errors.
- Final dataset: **115 Post-Cutoff Amendment, 113 Pre-Amendment, 84 Multi-Provision Pre-Amendment**. Of the 312, **39 form duplicate pairs**: worded differently but about the same provision and amendment event. These were found after the fact and kept on purpose as a consistency check across fact patterns.
- 4.1: the knowledge cutoff is set to **1 November 2024**. ChatGPT-5.1 and Claude Sonnet 3.7 have training data before this date. DeepSeek is excluded from the post-cutoff tests because no reliable public cutoff date exists.
- For the Pre-Amendment and Multi-Provision sets, the evaluated models are ChatGPT-5.2, Claude Opus 4.5 and DeepSeek V3.2. These test whether models apply historical versions even when the latest versions are known.

### Key terms / numbers
- 697 generated, 312 accepted (115 / 113 / 84); 39 duplicate pairs
- Cutoff: 2024-11-01
- § 323(2) HGB liability cap: EUR 1M (2020) vs EUR 1.5M (current, non-capital-market-oriented companies)

## Page 6

[PDF p. 6](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=6)

**Sections on this page:** 4.1 Model and RAG Configurations (continued); Figure 3; 4.2 Post-Cutoff Questions; 4.3 Pre-Amendment Questions (starts)

### Summary
- Four inference settings:
  - **LLM (vanilla)**: parametric knowledge only. The prompt tells the model to act as a German legal expert and to return a fixed refusal string if information is insufficient.
  - **LLM-web**: ChatGPT-5.1/5.2 and Claude Sonnet 3.7/Opus 4.5 use their native API web-search tools and decide for themselves whether to search. DeepSeek v3.2 has no native search, so a script first runs Gemini-grounded Google Search and injects the snippets into the prompt; the model receives them passively.
  - **RAG-kNN** (Fig. 3): (1) question; (2) a **regex extracts the as-of date**, which acts as a hard constraint by filtering retrieval to paragraph versions valid then; (3) an LLM identifies the applicable statute; (4) the question is embedded with OpenAI text-embedding-3-large, and a kNN search (k = 6, cosine similarity) runs over the filtered paragraph chunks; the top chunks map back to full paragraphs; (5) the paragraphs go to the LLM as context; (6) answer.
  - **RAG-ToC**: same steps 1–3. Instead of embedding search, the LLM sees the statute's table of contents and picks a few relevant paragraphs, whose full text is retrieved from the local database.
- Evaluation uses an LLM-as-a-judge (**Gemini 3 Flash Preview**) with a fixed rubric, citing [3, 18]. Four criteria, each scored continuously from 0 to 1: outcome correctness, legal reasoning correctness, legal basis correctness, and version application correctness.
- 4.2 Post-cutoff (n = 115, Fig. 4): both RAG methods score 0.78–0.88 on all metrics. Vanilla is weakest on reasoning and version application (Claude Sonnet 3.7: 0.08–0.11; ChatGPT 5.1: 0.18–0.21). Web is moderate (0.25–0.67).
- Welch t-tests [15]: for both models and all four metrics, Vanilla vs. each RAG method and each RAG method vs. Web differ significantly (p < 0.05). RAG-ToC vs. RAG-kNN is not significant on any metric.
- 4.3 starts: 113 single-provision and 84 multi-provision pre-amendment questions were evaluated. Figure 5 compares outcome correctness (continues on p. 7).

### Key terms / numbers
- Embeddings: text-embedding-3-large; k = 6; cosine similarity
- Judge: Gemini 3 Flash Preview; 4 criteria scored 0–1
- Post-cutoff: RAG 0.78–0.88; Vanilla reasoning/version 0.08–0.11 (Sonnet 3.7), 0.18–0.21 (GPT-5.1); Web 0.25–0.67

## Page 7

[PDF p. 7](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=7)

**Sections on this page:** Figure 4; Figure 5; 4.3 Pre-Amendment Questions (continued)

### Summary
- Most of the page is two figures.
- **Figure 4 (post-cutoff, ChatGPT-5.1 / Claude Sonnet 3.7)**: four bar-chart panels with confidence intervals. Mean scores:
  - Outcome: Vanilla 0.43 / 0.26; RAG-ToC 0.86 / 0.85; RAG-kNN 0.87 / 0.88; Web 0.51 / 0.67.
  - Legal reasoning: Vanilla 0.18 / 0.08; ToC 0.78 / 0.77; kNN 0.81 / 0.81; Web 0.25 / 0.54.
  - Legal basis: Vanilla 0.32 / 0.13; ToC 0.80 / 0.79; kNN 0.82 / 0.84; Web 0.33 / 0.52.
  - Version application: Vanilla 0.21 / 0.11; ToC 0.83 / 0.80; kNN 0.83 / 0.86; Web 0.27 / 0.62.
- **Figure 5 (outcome correctness, single vs. multi-provision; ChatGPT-5.2 / Claude Opus 4.5 / DeepSeek v3.2)**. Mean scores and Welch p-values for single vs. multi:
  - Vanilla: 0.54→0.47 (p=0.351); 0.37→0.28 (p=0.200); 0.39→0.31 (p=0.273).
  - RAG-ToC: 0.73→0.64 (p=0.151); 0.83→0.82 (p=0.738); 0.48→0.48 (p=0.975).
  - RAG-kNN: 0.73→0.60 (p=0.048); 0.81→0.78 (p=0.612); 0.54→0.42 (p=0.106).
  - Web: 0.49→0.48 (p=0.872); 0.67→0.68 (p=0.963); 0.42→0.33 (p=0.197).
- Text: on single-provision tasks both RAG methods beat the baselines: RAG-ToC 0.48–0.83 and RAG-kNN 0.54–0.81, against Vanilla 0.37–0.54 and Web 0.42–0.67.
- Moving to multi-provision questions generally costs a modest amount of performance; Vanilla drops to 0.28–0.47 (continues on p. 8).

### Key terms / numbers
- Single-provision outcome ranges: ToC 0.48–0.83, kNN 0.54–0.81, Vanilla 0.37–0.54, Web 0.42–0.67
- Only significant single→multi drop in Fig. 5: ChatGPT-5.2 RAG-kNN, p = 0.048

## Page 8

[PDF p. 8](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=8)

**Sections on this page:** 4.3 Pre-Amendment Questions (continued); 4.4 Perfect Score Analysis; 4.5 Recency Bias; 4.6 LLM Judge Validation; 5 Discussion; 5.1 Knowledge Cutoff as a Critical Failure Point; 5.2 RAG as a Valid Mitigation Strategy

### Summary
- 4.3: on multi-provision questions, RAG-kNN falls to 0.42–0.78 while RAG-ToC stays robust (0.48–0.82). By Welch t-test, only ChatGPT-5.2 with RAG-kNN declines significantly (p = 0.048; 0.73 → 0.60). All other pairs have p > 0.11, so the authors conclude that multi-provision tasks do not systematically break reasoning once the right context is retrieved.
- 4.4 Perfect scores (Table 1): RAG is best on post-cutoff questions. For example, Claude Sonnet 3.7 gets 24.35% perfect outcome scores with Vanilla and 86.96% with RAG-kNN. Vanilla Sonnet 3.7 also gave 22 one-line refusals ("The information provided is not sufficient to answer the question").
- Multi-provision is harder for the baselines. Claude Opus 4.5 Vanilla outcome falls from 35.40% to 26.19%, while RAG-ToC moves only from 81.42% to 78.57%. RAG improves both legal-basis citation and version application.
- 4.5 Recency bias (Fig. 6): questions are split at the midpoint **2014-10-30** of the fact-date range (2005-03-15 to 2024-06-15). Interval 1 is older, Interval 2 is more recent. Average performance is slightly higher on recent questions (about +0.04–0.06). The only significant gaps (p < 0.05) are in the **Web** condition, where recent questions score about 0.20–0.24 higher. The authors attribute this to web retrieval rather than to bias in model parameters or the curated RAG.
- 4.6 Judge validation: 48 questions, stratified by type and domain, give 192 answers scored by a legal expert. Overall **r = 0.853, κ = 0.751, MAE = 0.123**, with negligible bias. By criterion, κ is highest for outcome (0.860) and lowest for legal basis (0.549). By question type, κ is 0.821 for Post-Cutoff and 0.696 for Pre-Amendment. RAG settings have κ 0.733–0.805; Vanilla and Web have κ 0.593–0.639.
- 5.1: Vanilla collapses on post-cutoff questions. ChatGPT-5.1's roughly 40% outcome score is misleading because many questions are binary (lawful or unlawful; a random guess gets 50%), and its Legal Reasoning Correctness "dropped to 0%" (this matches the 0.00 perfect-score R value in Table 1, p. 9). The models rarely refused and confidently applied superseded law, which the authors flag as a liability risk.
- 5.2: both RAG variants beat all baselines on all metrics. Date extraction plus strict filtering forces reasoning within the correct legal regime, so temporal validity should be a hard constraint. Since kNN and ToC do not differ significantly, *what* is retrieved (the right timeframe) matters more than *how*. Multi-provision questions show a "reasoning ceiling", but the gap is modest.
- Ablation on a subset of questions: removing the regex date filter turns the system into standard RAG and causes a "substantial drop in accuracy". No numbers are given.

### Key terms / numbers
- Recency split: 2014-10-30; range 2005-03-15 to 2024-06-15
- Judge vs. expert: r = 0.853, κ = 0.751, MAE = 0.123; κ outcome 0.860, legal basis 0.549
- Claude Sonnet 3.7 post-cutoff perfect outcome: 24.35% (Vanilla) vs 86.96% (RAG-kNN)

## Page 9

[PDF p. 9](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=9)

**Sections on this page:** Table 1; Figure 6; 5.3 Web Search Tool Calling Prone to Recency Bias; 6 Conclusion and Open Questions (starts)

### Summary
- **Table 1** gives the percentage of perfect scores: Correct Outcome (CO), Reasoning (R), Legal Basis (LB), Version (V), plus a Refusal Count (RC). Sample sizes: Post-Cutoff n=115, Pre-Amendment single n=113, Multi n=84. Selected rows (Vanilla / RAG-ToC / RAG-kNN / Web, CO% and RC):
  - ChatGPT-5.1 Post-Cutoff: CO 40.00 / 83.48 / 83.48 / 46.96. Vanilla R = 0.00. RC 0/2/1/0.
  - Claude Sonnet 3.7 Post-Cutoff: CO 24.35 / 83.48 / 86.96 / 63.48. Vanilla R = 0.00, LB = 0.00. RC 22/2/0/0.
  - ChatGPT-5.2 Pre-Amendment: CO 49.56 / 72.57 / 72.57 / 46.90. Multi: 42.86 / 61.90 / 57.14 / 39.29. RC with RAG is high (15 and 11 single; 12 and 20 multi).
  - Claude Opus 4.5 Pre-Amendment: CO 35.40 / 81.42 / 78.76 / 63.72 (Vanilla RC 25). Multi: 26.19 / 78.57 / 73.81 / 64.29.
  - DeepSeek v3.2 Pre-Amendment: CO 37.17 / 44.25 / 50.44 / 39.82 (Vanilla RC 19). Multi: 27.38 / 45.24 / 39.29 / 29.76.
- **Figure 6 (recency bias, outcome correctness, Interval 1 older vs. Interval 2 recent)**:
  - Multi-provision (n=47 vs 37): the only significant split is Claude Opus 4.5 Web (p=0.015; 0.57→0.81).
  - Pre-Amendment (n=61 vs 52): significant Web splits for ChatGPT-5.2 (p=0.013; 0.39→0.62) and DeepSeek v3.2 (p=0.034; 0.33→0.53). Claude Opus 4.5 Web is borderline (p=0.052; 0.60→0.76).
  - All Vanilla and RAG splits are non-significant (p from 0.123 to 0.829).
- 5.3: generic web search is not a reliable fix. It is unstable and skews toward recent law on historically anchored tasks, which is consistent with web retrieval favouring "fresh" content and over-retrieving current statute versions. Systems should instead use curated, versioned statutes with explicit temporal filtering.
- 6 Conclusion (starts): legal LLM systems that do not explicitly model temporal validity carry reliability risks (continues on p. 10).

### Key terms / numbers
- Table 1 metrics: CO, R, LB, V (% perfect), RC (count)
- Significant recency splits occur only under Web: p = 0.015, 0.013, 0.034

## Page 10

[PDF p. 10](../03-prior-2026-asking-old-friend/asking-old-friend.pdf#page=10)

**Sections on this page:** 6 Conclusion and Open Questions (continued); 7 AI Use Disclosure; 8 Acknowledgements; References [1]–[20]

### Summary
- Open question 1: RAG retrieves temporally valid provisions, but multi-provision questions show a **reasoning ceiling** when models must combine several historical provisions that changed at different times ("asynchronously").
- Open question 2: it is unknown whether the findings carry over to common-law jurisdictions, where legal change also comes from stare decisis and precedent and may affect how models learn and unlearn legislative history.
- Open question 3: the evidence for recency bias is **mixed**. Only the Web condition shows significant divergences, so the authors cannot claim a robust, model-intrinsic recency bias. They call for larger samples.
- 7 AI use disclosure: generative AI was used for parts of the work, including tables, figures and code, and for language editing.
- 8 Acknowledgements: Elly Breu and Quirin Pelikan (LMU Munich) helped annotate the data, and buzer.de is thanked for its data. Funding came from the Digitalisierungsinitiative des Bundes für die Justiz ("Generatives Sprachmodell der Justiz (GSJ)" project: NRW and Bavarian justice ministries, TUM, University of Cologne) and from the Federal Ministry of Finance ("Machbarkeitsstudie Digitaltaugliches Steuerrecht", LMUDigiTax and TUM).
- References [1]–[20] (full list). Notable entries: GerLayQA [1] (Büttner & Habernal, EACL 2024); buzer.de [2]; LeMAJ, a legal LLM-as-a-judge [3] (NLLP 2025); LEXam [5]; Fang et al. on recency bias in LLM reranking [6]; Lazaridou et al. "Mind the Gap" [7]; Lewis et al. RAG [8]; Prior et al. 2025, "Risks and Limits of Automatic Consolidation of Statutes" [9] (NLLP 2025); LexTempus [12] (ACL 2025); ChronosLex [13] (ACL 2024); Vladika et al. on outdated medical knowledge [14]; Welch's t-test [15]; an abstention survey [16]; Zhang et al., "Do LLMs Truly Understand When a Precedent Is Overruled?" [17]; MT-Bench judge [18]; Zheng et al. reasoning-focused legal retrieval benchmark [19]; Zhu et al. FreshBench [20].

### Key terms / numbers
- "Reasoning ceiling" for provisions that changed asynchronously
- Funding projects: GSJ; Machbarkeitsstudie Digitaltaugliches Steuerrecht
