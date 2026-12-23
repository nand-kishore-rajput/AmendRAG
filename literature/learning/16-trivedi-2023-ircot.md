# 16. IRCoT: Interleaving Retrieval with Chain-of-Thought Reasoning: summary by page

Paper: [ircot.pdf](../16-trivedi-2023-ircot/ircot.pdf) (24 pages) · Entry: [entry.md](../16-trivedi-2023-ircot/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../16-trivedi-2023-ircot/ircot.pdf#page=1)): Title and authors; Abstract; 1 Introduction (start); Figure 1
- [Page 2](#page-2) ([PDF p. 2](../16-trivedi-2023-ircot/ircot.pdf#page=2)): 1 Introduction (running example, method outline, contributions); 2 Related Work (Prompting for Open-Domain QA)
- [Page 3](#page-3) ([PDF p. 3](../16-trivedi-2023-ircot/ircot.pdf#page=3)): 2 Related Work (multi-step prompting systems, Supervised Multi-Step Open-Domain QA); 3 Chain-of-Thought-Guided Retrieval and Open-Domain QA; 3.1 Interleaving Retrieval with Chain-of-Thought Reasoning (start)
- [Page 4](#page-4) ([PDF p. 4](../16-trivedi-2023-ircot/ircot.pdf#page=4)): Figure 2; 3.1 (end: reason and retrieve steps, termination); 3.2 Question Answering Reader; 4 Experimental Setup (start)
- [Page 5](#page-5) ([PDF p. 5](../16-trivedi-2023-ircot/ircot.pdf#page=5)): 4 Experimental Setup (data splits); 4.1 Models (retrievers, demonstrations, retrieval metric, QA reader, ODQA models, IIRC); 5 Results (start)
- [Page 6](#page-6) ([PDF p. 6](../16-trivedi-2023-ircot/ircot.pdf#page=6)): Figure 3; Figure 4; 5 Results (retrieval, QA, OOD setting, factual errors start)
- [Page 7](#page-7) ([PDF p. 7](../16-trivedi-2023-ircot/ircot.pdf#page=7)): Figure 5; Figure 6; Figure 7; 5 Results (factual errors end, smaller models start)
- [Page 8](#page-8) ([PDF p. 8](../16-trivedi-2023-ircot/ircot.pdf#page=8)): Figure 8; Figure 9; 5 Results (smaller models end, comparison with other systems); Table 1; 6 Conclusions (start)
- [Page 9](#page-9) ([PDF p. 9](../16-trivedi-2023-ircot/ircot.pdf#page=9)): Table 2; 6 Conclusions (end); Limitations (start)
- [Page 10](#page-10) ([PDF p. 10](../16-trivedi-2023-ircot/ircot.pdf#page=10)): Limitations (end); Ethical Considerations; Acknowledgments; References (start)
- [Page 11](#page-11) ([PDF p. 11](../16-trivedi-2023-ircot/ircot.pdf#page=11)): References (continued)
- [Page 12](#page-12) ([PDF p. 12](../16-trivedi-2023-ircot/ircot.pdf#page=12)): References (end)
- [Page 13](#page-13) ([PDF p. 13](../16-trivedi-2023-ircot/ircot.pdf#page=13)): Appendix A Constructing Retrieval Corpora; Appendix B Special Handling of Models for IIRC; Appendix C Comparison with Previous Systems for ODQA with LLMs (start)
- [Page 14](#page-14) ([PDF p. 14](../16-trivedi-2023-ircot/ircot.pdf#page=14)): Table 3; Table 4; Appendix C (end); Appendix D Additional CoT Generation Examples (start)
- [Page 15](#page-15) ([PDF p. 15](../16-trivedi-2023-ircot/ircot.pdf#page=15)): Table 5; Appendix D (end); Appendix E Direct vs CoT Prompting Readers; Appendix F Separate Reader in IRCoT QA (Table 6); Appendix G Prompts (start)
- [Page 16](#page-16) ([PDF p. 16](../16-trivedi-2023-ircot/ircot.pdf#page=16)): Appendix G Prompts (end)
- [Page 17](#page-17) ([PDF p. 17](../16-trivedi-2023-ircot/ircot.pdf#page=17)): Listing 1 CoT annotations for HotpotQA (start)
- [Page 18](#page-18) ([PDF p. 18](../16-trivedi-2023-ircot/ircot.pdf#page=18)): Listing 1 (end); Listing 2 CoT annotations for 2WikiMultihopQA (start)
- [Page 19](#page-19) ([PDF p. 19](../16-trivedi-2023-ircot/ircot.pdf#page=19)): Listing 2 (end); Listing 3 CoT annotations for MuSiQue (start)
- [Page 20](#page-20) ([PDF p. 20](../16-trivedi-2023-ircot/ircot.pdf#page=20)): Listing 3 (end); Listing 4 CoT annotations for IIRC (start)
- [Page 21](#page-21) ([PDF p. 21](../16-trivedi-2023-ircot/ircot.pdf#page=21)): Listing 4 (continued)
- [Page 22](#page-22) ([PDF p. 22](../16-trivedi-2023-ircot/ircot.pdf#page=22)): Listing 4 (end)
- [Page 23](#page-23) ([PDF p. 23](../16-trivedi-2023-ircot/ircot.pdf#page=23)): ACL 2023 Responsible NLP Checklist (A, B, C start)
- [Page 24](#page-24) ([PDF p. 24](../16-trivedi-2023-ircot/ircot.pdf#page=24)): ACL 2023 Responsible NLP Checklist (C end, D)

## Page 1

[PDF p. 1](../16-trivedi-2023-ircot/ircot.pdf#page=1)

**Sections on this page:** Title and authors; Abstract; 1 Introduction (start); Figure 1

### Summary
- Title: "Interleaving Retrieval with Chain-of-Thought Reasoning for Knowledge-Intensive Multi-Step Questions", by Harsh Trivedi and Niranjan Balasubramanian (Stony Brook University) and Tushar Khot and Ashish Sabharwal (Allen Institute for AI). Published in Proceedings of the 61st Annual Meeting of the ACL (Volume 1: Long Papers), pages 10014–10037, July 9–14, 2023.
- Problem stated in the abstract: prompted LLMs can generate chains of thought (CoT) for multi-step QA, but fail when the needed knowledge is missing from their parameters or out of date. One-step retrieve-and-read, with the question as the query, is not enough for multi-step QA, because what to retrieve depends on what has already been derived.
- Method: IRCoT interleaves retrieval with the sentences of a CoT. The CoT guides retrieval, and the retrieved results improve the CoT.
- Headline results with GPT3: retrieval improves by up to 21 points and downstream QA by up to 15 points on HotpotQA, 2WikiMultihopQA, MuSiQue and IIRC. Similar gains hold out of distribution (OOD) and with smaller models such as Flan-T5-large, without training. IRCoT reduces hallucination in the CoT.
- Code, data and prompts: https://github.com/stonybrooknlp/ircot (footnote 1).
- Introduction: CoT works when all needed information is in the context or in the model's parameters. For many open-domain questions the knowledge is missing or out of date, so retrieval from external sources helps (Lazaridou et al., 2022; Kasai et al., 2022). One-shot retrieval based on the question works for many factoid tasks (Lewis et al., 2020; Guu et al., 2020; Borgeaud et al., 2022; Izacard et al., 2022), but not for complex multi-step questions.
- Figure 1 shows the loop for "In what country was Lost Gravity manufactured?": the CoT sentence "The Lost Gravity was manufactured by Mack Rides." triggers a retrieval, then "Mack Rides is a company from Germany." triggers another, then "The answer is Germany." stops the process. Retrieved documents accumulate after each step.

### Key terms / numbers
- IRCoT = Interleaved Retrieval guided by Chain-of-Thought
- Gains with GPT3: up to 21 points recall, up to 15 points QA
- Four datasets: HotpotQA, 2WikiMultihopQA, MuSiQue, IIRC

## Page 2

[PDF p. 2](../16-trivedi-2023-ircot/ircot.pdf#page=2)

**Sections on this page:** 1 Introduction (running example, method outline, contributions); 2 Related Work (Prompting for Open-Domain QA)

### Summary
- Running example: the Wikipedia document retrieved with the question (about the roller coaster Lost Gravity) does not say where it was made. The model must first infer the manufacturer (Mack Rides) and then retrieve again with that name to find the country.
- Argument: without retrieval, the model is likely to hallucinate a reasoning step. Without the first reasoning step, the text for the second step is hard to find because it has no lexical or semantic overlap with the question.
- Method outline: retrieve a base set of paragraphs with the question. Then alternate (i) extend CoT: generate the next CoT sentence from the question, the paragraphs collected so far and the CoT so far; and (ii) expand retrieved information: use the last CoT sentence as the query for more paragraphs. Stop when the CoT reports an answer or the maximum number of steps is reached. All collected paragraphs are the retrieval result, and a reader answers with direct prompting (Brown et al., 2020) or CoT prompting (Wei et al., 2022).
- Setup in brief: open-domain versions of HotpotQA (Yang et al., 2018), 2WikiMultihopQA (Ho et al., 2020), MuSiQue (Trivedi et al., 2022) and IIRC (Ferguson et al., 2020), with OpenAI GPT3 (code-davinci-002).
- Results in brief: IRCoT beats one-step question-based retrieval by 11–21 recall points under a fixed-budget optimal recall setup. With a prompting-based reader, QA improves by up to 15 F1 points, and factual errors in the CoT fall by up to 50%. The method also works with Flan-T5 at 11B, 3B and 0.7B. Flan-T5-XL (3B) with IRCoT beats the 58 times larger GPT3 with one-step retrieval. Gains hold OOD. QA scores exceed those reported by Khot et al. (2023), Press et al. (2022) and Yao et al. (2022), though the authors state the comparison is not like for like (Appendix C).
- Contributions: IRCoT (1) improves retrieval and few-shot QA on several multi-step open-domain datasets, in IID and OOD settings; (2) reduces factual errors in CoTs; (3) works with 175B models and with Flan-T5 models of 11B or fewer parameters, without training.
- Related work, prompting for open-domain QA: few-shot prompting (Brown et al., 2020) and CoT with few or zero demonstrations (Wei et al., 2022; Kojima et al., 2022) have been applied to open-domain QA (Lazaridou et al., 2022; Sun et al., 2022; Yu et al., 2023). Their value for retrieval in multi-step open-domain QA is described as underexplored.

### Key terms / numbers
- Recall gain over one-step retrieval: 11–21 points
- QA gain: up to 15 F1; CoT factual errors: down by up to 50%
- Flan-T5-XL (3B) + IRCoT > GPT3 (175B) + one-step retrieval

## Page 3

[PDF p. 3](../16-trivedi-2023-ircot/ircot.pdf#page=3)

**Sections on this page:** 2 Related Work (multi-step prompting systems, Supervised Multi-Step Open-Domain QA); 3 Chain-of-Thought-Guided Retrieval and Open-Domain QA; 3.1 Interleaving Retrieval with Chain-of-Thought Reasoning (start)

### Summary
- Three prompting systems for multi-step open-domain QA:
  - SelfAsk (Press et al., 2022) decomposes the question into subquestions and answers each with a Google Search API call.
  - DecomP (Khot et al., 2023) decomposes a task and delegates sub-tasks to sub-models, with a BM25 retriever.
  - ReAct (Yao et al., 2022) generates a sequence of reasoning and action steps. It relies on PaLM-540B and needs fine-tuning to beat CoT on multi-step ODQA.
- The authors state that SelfAsk and DecomP are not built for CoT reasoning, do not focus on retrieval and need a single-hop QA model. None of the three is shown to work with small models without training. A direct comparison is not straightforward, but IRCoT's ODQA scores are higher than all their reported numbers where available (Section 5).
- Supervised iterative retrieval: Das et al. (2019) update a neural query from a reader's output; Feldman and El-Yaniv (2019) reformulate neural queries for multi-hop QA; Xiong et al. (2021) extend DPR (Karpukhin et al., 2020) to multi-hop, later improved by Khattab et al. (2021); Asai et al. (2020) use the Wikipedia entity-link graph; GoldEn (Qi et al., 2019) generates text queries but needs training data; Nakano et al. (2021) use GPT3 with a browser and human annotations. All need large-scale supervised training and do not extend easily to few-shot use.
- Section 3: the goal is to answer a multi-step question Q few-shot using a large document collection, in a retrieve-and-read paradigm (Zhu et al., 2021). The contribution is in the retrieve step (Section 3.1); the read step uses standard prompting (Section 3.2).
- Section 3.1: IRCoT has three ingredients: (i) a base retriever that returns a given number of paragraphs for a query; (ii) an LM with zero- or few-shot CoT ability; (iii) a few annotated questions with natural-language reasoning steps and supporting paragraphs.
- IRCoT first retrieves K paragraphs with Q, then alternates "reason" and "retrieve". The reason step generates the next CoT sentence from the question, the paragraphs collected so far and the CoT so far. The prompt lists paragraphs as "Wikipedia Title: <Page Title>" followed by the paragraph text, then "Q: <Question>" and "A: <CoT-Sent-1> ... <CoT-Sent-n>". Demonstrations contain the complete CoT.

### Key terms / numbers
- Three ingredients: base retriever, CoT-capable LM, few annotated CoT examples
- K = number of paragraphs retrieved per step
- Prompt format: Wikipedia title + paragraph, then Q and A

## Page 4

[PDF p. 4](../16-trivedi-2023-ircot/ircot.pdf#page=4)

**Sections on this page:** Figure 2; 3.1 (end: reason and retrieve steps, termination); 3.2 Question Answering Reader; 4 Experimental Setup (start)

### Summary
- Figure 2 shows IRCoT on "Who wrote the 1970 international hit song that Murray Head is most recognized for?". Retrieve(Q) gives a first set of paragraphs. T1 = Reason(Q, paragraphs, no CoT) gives "The 1970 international hit song that Murray Head is most recognized for is 'Super Star'". Retrieve(T1) adds paragraphs. T2 = "'Super Star' was written by Andrew Lloyd Webber and Tim Rice." Retrieve(T2) adds more. T3 = "So the answer is: Andrew Lloyd Webber and Tim Rice." and the process stops. The union of all retrieved paragraphs is returned.
- At test time, the model sees only the CoT generated so far and completes it. Only the first generated sentence is kept at each reason step; the rest is discarded.
- Demonstration paragraphs are the gold supporting paragraphs plus M randomly sampled paragraphs, shuffled. At test time the model sees all paragraphs collected in previous retrieve steps.
- Termination: the generated sentence contains "answer is:", or the maximum number of steps is reached (8 in the experiments, footnote 4).
- Retrieve step: the last CoT sentence is the query, and its results are added to the collected set. The total number of collected paragraphs is capped (15, footnote 5) so that a few demonstrations still fit in the context.
- Section 3.2, reader: two prompting strategies. CoT Prompting (Wei et al., 2022) generates a full CoT from scratch, whose last sentence should have the form "answer is: ..."; otherwise the whole generation is the answer. Direct Prompting (Brown et al., 2020) uses the same template with only the final answer after "A:". Details in Appendix G.
- Section 4: open-domain versions of HotpotQA, 2WikiMultihopQA, the answerable subset of MuSiQue and the answerable subset of IIRC. HotpotQA uses its own Wikipedia corpus. For the other three datasets, which come in a reading comprehension or mixed setting, the associated contexts are used to build a corpus.

### Key terms / numbers
- Maximum reasoning steps: 8
- Maximum collected paragraphs: 15
- M = number of distractor paragraphs in demonstrations
- Stop string: "answer is:"

## Page 5

[PDF p. 5](../16-trivedi-2023-ircot/ircot.pdf#page=5)

**Sections on this page:** 4 Experimental Setup (data splits); 4.1 Models (retrievers, demonstrations, retrieval metric, QA reader, ODQA models, IIRC); 5 Results (start)

### Summary
- Data: per dataset, 100 randomly sampled development questions for hyperparameter tuning and 500 other random questions as the test set. Corpus construction is in Appendix A.
- Base retriever: BM25 (Robertson et al., 2009) in Elasticsearch. Two retriever systems are compared:
  - One-step Retriever (OneR): the question retrieves K paragraphs, with K in {5, 7, 9, 11, 13, 15} chosen on the dev set.
  - IRCoT Retriever: BM25 plus a CoT generator, either GPT3 (code-davinci-002) or Flan-T5 (Chung et al., 2022) of different sizes.
- Demonstrations: the authors wrote CoTs for 20 questions per dataset (Appendix G). Three demonstration sets of 15 questions each are sampled. Hyperparameters are tuned with the first set, and each set is run on the test set; the paper reports mean and standard deviation over the three runs.
- Context: as many demonstrations as fit. GPT3 has an 8K word-piece limit. Flan-T5 has no hard limit (relative position embeddings) but is capped at 6K word pieces, the maximum that fit on 80G A100 GPUs.
- IRCoT hyperparameters: K in {2, 4, 6, 8} paragraphs per step, and M in {1, 2, 3} distractor paragraphs in demonstrations.
- Retrieval metric: at most 15 paragraphs for every retriever, scored by recall of the gold paragraphs. K (and M) are chosen to maximise dev recall, so the metric is the "fixed-budget optimal recall". Footnote 7: retrieved documents are not ranked and the number per question varies, so MAP, DCG, Recall@k and Precision@k do not apply.
- QA reader: the same LM as the reason step. Flan-T5 readers work better with Direct Prompting and GPT3 with CoT Prompting (Appendix E), so those are used. Reader hyperparameter M in {1, 2, 3}, tied to the CoT generator's M when used with IRCoT. Footnote 8: the answer could be read from IRCoT's own CoT, but a separate reader works better (Appendix F).
- ODQA models: OneR QA, IRCoT QA (same LM for generator and reader) and NoR QA, a reader with no retrieval that tests parametric knowledge. K and M are chosen to maximise dev answer F1.
- IIRC questions are grounded in a main passage, so retrievers and readers are modified (Appendix B).
- Section 5 starts: Fig. 3 compares OneR with IRCoT retrievers built on Flan-T5-XXL and GPT3.

### Key terms / numbers
- Splits: 100 dev, 500 test questions per dataset
- 20 hand-written CoTs per dataset; 3 demonstration sets of 15
- OneR K in {5, ..., 15}; IRCoT K in {2, 4, 6, 8}; M in {1, 2, 3}
- Context: GPT3 8K, Flan-T5 capped at 6K word pieces

## Page 6

[PDF p. 6](../16-trivedi-2023-ircot/ircot.pdf#page=6)

**Sections on this page:** Figure 3; Figure 4; 5 Results (retrieval, QA, OOD setting, factual errors start)

### Summary
- Figure 3 (retrieval recall, OneR vs IRCoT):
  - Flan-T5-XXL: HotpotQA 61.5 vs 69.4; 2WikiMultihopQA 68.1 vs 82.4; MuSiQue 44.6 vs 48.1; IIRC 38.4 vs 48.6.
  - GPT3: HotpotQA 61.5 vs 72.8; 2WikiMultihopQA 68.1 vs 90.7; MuSiQue 44.6 vs 57.1; IIRC 36.0 vs 57.2.
- The text states the gains: 7.9, 14.3, 3.5 and 10.2 points for Flan-T5-XXL, and 11.3, 22.6, 12.5 and 21.2 points for GPT3 (HotpotQA, 2WikiMultihopQA, MuSiQue, IIRC).
- Figure 4 (answer F1, NoR QA / OneR QA / IRCoT QA):
  - Flan-T5-XXL: HotpotQA 25.3 / 49.7 / 59.1; 2WikiMultihopQA 32.7 / 51.2 / 66.5; MuSiQue 13.7 / 25.8 / 30.8; IIRC 28.9 / 40.0 / 42.5.
  - GPT3: HotpotQA 47.5 / 53.6 / 60.7; 2WikiMultihopQA 41.2 / 54.8 / 68.0; MuSiQue 25.2 / 29.4 / 36.5; IIRC 52.1 / 49.8 / 49.9.
- IRCoT QA beats OneR QA by 9.4, 15.3, 5.0 and 2.5 F1 with Flan-T5-XXL, and by 7.1, 13.2 and 7.1 F1 with GPT3 (HotpotQA, 2WikiMultihopQA, MuSiQue). With GPT3 on IIRC there is no QA gain despite a 21-point retrieval gain. The authors attribute this to IIRC knowledge already being in GPT3, since its NoR QA score is similar.
- OOD setting: demonstrations from one dataset are used to evaluate on another, with the evaluation dataset's corpus for retrieval (footnote 9). IIRC is left out (footnote 10). For all pairs and both models, IRCoT retrieval beats OneR (Fig. 5) and IRCoT QA beats OneR QA and NoR QA (Fig. 6).
- Factual errors (start): the authors manually annotated CoTs from NoR QA, OneR QA and IRCoT QA with GPT3 for 40 random questions per dataset.

### Key terms / numbers
- GPT3 recall gains: 11.3 / 22.6 / 12.5 / 21.2 points
- Flan-T5-XXL F1 gains: 9.4 / 15.3 / 5.0 / 2.5
- GPT3 F1 gains: 7.1 / 13.2 / 7.1; none on IIRC (49.8 vs 49.9)

## Page 7

[PDF p. 7](../16-trivedi-2023-ircot/ircot.pdf#page=7)

**Sections on this page:** Figure 5; Figure 6; Figure 7; 5 Results (factual errors end, smaller models start)

### Summary
- Figure 5 (OOD retrieval recall, OneR vs IRCoT; X→Y means demonstrations from X, evaluation on Y):
  - Flan-T5-XXL: 2W→HQ 61.5 vs 69.0; MQ→HQ 61.5 vs 69.2; HQ→2W 68.1 vs 82.9; MQ→2W 68.1 vs 80.2; HQ→MQ 44.6 vs 49.0; 2W→MQ 44.6 vs 48.9.
  - GPT3: 2W→HQ 61.5 vs 73.9; MQ→HQ 61.5 vs 74.4; HQ→2W 68.1 vs 86.8; MQ→2W 68.1 vs 88.9; HQ→MQ 44.6 vs 53.0; 2W→MQ 44.6 vs 54.4.
- Figure 6 (OOD answer F1, NoR QA / OneR QA / IRCoT QA): IRCoT QA is highest in all six pairs for both models. IRCoT QA F1 for Flan-T5-XXL is 59.6, 59.3, 63.8, 63.1, 31.3 and 29.9, and for GPT3 59.0, 59.2, 62.3, 62.1, 29.8 and 32.6 (same pair order as Fig. 5). Some bar labels in Figure 6 overlap; check the values against the PDF before citing them.
- A CoT has a factual error if at least one of its facts (all sentences before the final "answer is:" sentence) is false. A factual error does not always mean a wrong answer, and the reverse (footnotes 11 and 12).
- Figure 7 (questions out of 40 with at least one factual error, NoR / OneR / IRCoT): HotpotQA 15 / 10 / 5; 2WikiMultihopQA 29 / 23 / 14; MuSiQue 28 / 27 / 23; IIRC 15 / 14 / 11. IRCoT cuts factual errors over OneR by 50% on HotpotQA and 40% on 2WikiMultihopQA.
- Qualitative pattern (Table 2): NoR often errs in the first sentence and derails the CoT; OneR gets the facts closest to the question right but errs later; IRCoT often avoids errors at each step.
- Smaller models (start): recall of OneR and IRCoT is compared for Flan-T5 base (0.2B), large (0.7B), XL (3B), XXL (11B) and GPT3 code-davinci-002 (175B). IIRC is skipped because small models are poor at identifying Wikipedia titles (footnote 13). IRCoT with the smallest model is already better than OneR.

### Key terms / numbers
- Factual errors out of 40 (IRCoT): 5, 14, 23, 11
- Error reduction vs OneR: 50% (HotpotQA), 40% (2WikiMultihopQA)
- OOD pairs: 6 (HQ, 2W, MQ)

## Page 8

[PDF p. 8](../16-trivedi-2023-ircot/ircot.pdf#page=8)

**Sections on this page:** Figure 8; Figure 9; 5 Results (smaller models end, comparison with other systems); Table 1; 6 Conclusions (start)

### Summary
- Figure 8 (retrieval recall by model size; OneR is constant because it uses no LM): IRCoT recall at 0.2B / 0.7B / 3B / 11B / 175B is HotpotQA 64.9 / 68.6 / 71.5 / 69.4 / 72.8 (OneR 61.5); 2WikiMultihopQA 74.4 / 82.6 / 83.8 / 82.4 / 90.7 (OneR 68.1); MuSiQue 46.8 / 48.9 / 52.1 / 48.1 / 57.1 (OneR 44.6). IRCoT beats OneR at every size, and the gap roughly grows with size. The figure captions call the smallest model 0.3B; the main text calls it 0.2B.
- Figure 9 (answer F1 by model size, OneR QA vs IRCoT QA): at 0.7B / 3B / 11B / 175B, HotpotQA is 43.5 / 44.3 / 49.7 / 53.6 vs 51.4 / 56.7 / 59.1 / 60.7; 2WikiMultihopQA 40.0 / 46.3 / 51.2 / 54.8 vs 50.2 / 55.1 / 66.5 / 68.0; MuSiQue 17.5 / 22.8 / 25.8 / 29.4 vs 25.2 / 32.3 / 30.8 / 36.5. IRCoT QA is better at all sizes except the smallest. The labels for the smallest model overlap; check the values against the PDF before citing them.
- IRCoT with the 3B model beats OneR and NoR with the 58 times larger 175B GPT3 on all three datasets.
- Comparison with five LLM-based ODQA systems: Internet-Augmented QA (Lazaridou et al., 2022), RECITE (Sun et al., 2022), ReAct (Yao et al., 2022), SelfAsk (Press et al., 2022) and DecomP (Khot et al., 2022). The authors state these are not head-to-head comparisons (different APIs, knowledge sources and LLMs; Appendix C).
- Table 1 (EM | F1; "−" = not reported):
  - InterAug: HotpotQA 30.3 EM. RECITE: HotpotQA 37.1 | 48.4. ReAct: HotpotQA 35.1 EM.
  - SelfAsk: 2WikiMQA 40.1 EM; MuSiQue 2-hop 15.2 EM. DecomP: HotpotQA bridge subset 50.0 F1; 2WikiMQA 59.3 F1.
  - IRCoT QA (GPT3): HotpotQA bridge 45.8 | 58.5; HotpotQA 49.3 | 60.7; 2WikiMQA 57.7 | 68.0; MuSiQue 2-hop 34.2 | 43.8.
- The authors claim a new state of the art for retrieval-augmented LLMs without supervised training. Appendix C has updated numbers (footnote 14).

### Key terms / numbers
- GPT3 IRCoT recall: 72.8 (HQ), 90.7 (2W), 57.1 (MQ)
- 3B IRCoT QA vs 175B OneR QA: 56.7 vs 53.6 (HQ), 55.1 vs 54.8 (2W), 32.3 vs 29.4 (MQ)
- Table 1 IRCoT QA HotpotQA: 49.3 EM / 60.7 F1

## Page 9

[PDF p. 9](../16-trivedi-2023-ircot/ircot.pdf#page=9)

**Sections on this page:** Table 2; 6 Conclusions (end); Limitations (start)

### Summary
- Table 2 gives GPT3 CoTs from the three methods for one question per dataset:
  - HotpotQA, "The tap dancing soloist in My Feet Keep Dancing also starred in what 1935 MGM musical?" (gold: Fayard Nicholas, An All-Colored Vaudeville Show). NoR names Eleanor Powell and answers "Broadway Melody of 1936". OneR gets Fayard Nicholas but answers "Top Hat". IRCoT answers "An All-Colored Vaudeville Show".
  - 2WikiMultihopQA, "Who is the father-in-law of Queen Hyojeong?" (gold: wife of King Heonjong of Joseon, son of Crown Prince Hyomyeong). NoR answers "Heungseon Daewongun" via King Gojong. OneR gets King Heonjong but answers "King Sejo of Joseon". IRCoT answers "Crown Prince Hyomyeong".
  - MuSiQue, "What is the name of the castle in the city where the performer of A Collection 1984–1989 was born?" (gold: Jane Siberry, Toronto, Casa Loma). NoR answers "the Tower of London" via The The. OneR reaches Toronto but answers "Peqin Castle". IRCoT answers "Casa Loma".
- Conclusions: one-step question-based retrieval is insufficient for knowledge-intensive multi-step open-domain QA. IRCoT, with interleaved CoT and retrieval steps, improves retrieval and QA on four datasets for large and smaller LMs, and its CoTs contain fewer factual errors.
- Limitations stated by the authors:
  - IRCoT needs an LM with zero- or few-shot CoT ability, common above 100B parameters but less common below 20B. They expect smaller models to gain this ability (Tay et al., 2023; Magister et al., 2022; Ho et al., 2022).
  - IRCoT needs long inputs to hold several paragraphs plus demonstrations (GPT3 allows 8K tokens; Flan-T5 is limited by GPU memory). Future work could rerank and select paragraphs instead of passing all of them.
  - IRCoT costs more compute, because it makes a separate LM call for each CoT sentence. Future work could decide dynamically when to retrieve and when to reason with the current information.

### Key terms / numbers
- Table 2: 3 example questions, one each from HotpotQA, 2WikiMQA, MuSiQue
- CoT ability: common above 100B, less common below 20B
- One LM call per CoT sentence

## Page 10

[PDF p. 10](../16-trivedi-2023-ircot/ircot.pdf#page=10)

**Sections on this page:** Limitations (end); Ethical Considerations; Acknowledgments; References (start)

### Summary
- Limitations (end): part of the experiments used code-davinci-002, which OpenAI deprecated after submission, so those runs are hard to reproduce. The authors expect the trend IRCoT > OneR > NoR to hold. The Flan-T5 experiments show similar trends and stay reproducible because the weights are public.
- Ethical considerations: LMs can hallucinate incorrect and biased content. Retrieval grounding reduces this to some extent but does not solve it, so care is needed in user-facing deployments.
- Licences: HotpotQA CC BY-SA 4.0; 2WikiMultihopQA Apache-2.0; MuSiQue and IIRC CC BY 4.0; Flan-T5 models Apache-2.0.
- Acknowledgments: OpenAI for access to code-davinci-002; funding from AFRL and DARPA (KAIROS program, agreement FA8750-19-2-1003), NSF award IIS #2007290 and the Stony Brook Trustees Faculty Awards Program.
- References (start, alphabetical A–G): Asai et al. 2020 (retrieving reasoning paths over the Wikipedia graph); Borgeaud et al. 2022 (RETRO, retrieval from trillions of tokens); Brown et al. 2020 (GPT-3 few-shot learning); Chen et al. 2021 (Codex, LLMs trained on code); Chung et al. 2022 (instruction-finetuned models, Flan-T5); Das et al. 2019 (multi-step retriever-reader interaction); Feldman and El-Yaniv 2019 (multi-hop paragraph retrieval); Ferguson et al. 2020 (IIRC dataset); Guu et al. 2020 (REALM).

### Key terms / numbers
- code-davinci-002 deprecated after submission
- Licences: CC BY-SA 4.0, Apache-2.0, CC BY 4.0

## Page 11

[PDF p. 11](../16-trivedi-2023-ircot/ircot.pdf#page=11)

**Sections on this page:** References (continued)

### Summary
- References H–T. Datasets and benchmarks: Ho et al. 2020 (2WikiMultihopQA, COLING); Kasai et al. 2022 (RealTime QA); Trivedi et al. 2022 (MuSiQue, TACL 10:539–554).
- Retrieval and retrieval-augmented models: Izacard et al. 2022 (Atlas); Karpukhin et al. 2020 (Dense Passage Retrieval); Khattab et al. 2021 (Baleen, multi-hop retrieval); Lewis et al. 2020 (RAG); Qi et al. 2019 (iterative query generation, GoldEn); Robertson and Zaragoza 2009 (BM25); Nakano et al. 2021 (WebGPT).
- Prompting and reasoning: Khattab et al. 2023 (Demonstrate-Search-Predict); Khot et al. 2022 and 2023 (Decomposed Prompting, the 2023 version at ICLR); Kojima et al. 2022 (zero-shot reasoners); Lazaridou et al. 2022 (internet-augmented LMs); Press et al. 2022 (compositionality gap, SelfAsk); Sun et al. 2022 (recitation-augmented LMs).
- Smaller reasoning models and training: Ho et al. 2022 (LLMs as reasoning teachers); Magister et al. 2022 (teaching small LMs to reason); Tay et al. 2023 (UL2); Ouyang et al. 2022 (instruction following with human feedback).

### Key terms / numbers
- Covers dataset papers (2WikiMultihopQA, MuSiQue), retrievers (DPR, BM25, Baleen) and prompting systems (DecomP, DSP, SelfAsk)

## Page 12

[PDF p. 12](../16-trivedi-2023-ircot/ircot.pdf#page=12)

**Sections on this page:** References (end)

### Summary
- Final six references: Wei et al. 2022 (chain-of-thought prompting); Xiong et al. 2021 (multi-hop dense retrieval); Yang et al. 2018 (HotpotQA); Yao et al. 2022 (ReAct); Yu et al. 2023 (generate rather than retrieve); Zhu et al. 2021 (survey of retrieve-and-read open-domain QA).
- The rest of the page is blank.

### Key terms / numbers
- Last references: CoT (Wei et al.), HotpotQA, ReAct

## Page 13

[PDF p. 13](../16-trivedi-2023-ircot/ircot.pdf#page=13)

**Sections on this page:** Appendix A Constructing Retrieval Corpora; Appendix B Special Handling of Models for IIRC; Appendix C Comparison with Previous Systems for ODQA with LLMs (start)

### Summary
- Appendix A: HotpotQA's own Wikipedia corpus is used. 2WikiMultihopQA and MuSiQue questions come with 10 and 20 paragraphs respectively, 2–4 of them supporting. For each, one corpus is built from all supporting and non-supporting paragraphs of all questions in train, dev and test. For IIRC, the corpus is all paragraphs from all Wikipedia pages in the dataset. The main passage is assumed available, but its Wikipedia links are not used.
- Corpus sizes (footnote 18): HotpotQA 5,233,329; 2WikiMultihopQA 430,225; MuSiQue 139,416; IIRC 1,882,415 paragraphs.
- Footnote 19: in IIRC, most supporting paragraphs sit in the first positions of a page, so paragraphs are shuffled before indexing and positional information is not used.
- Appendix B, IIRC handling: (i) the main passage is always part of the model input; (ii) for all retrieval methods, the model first generates Wikipedia page titles from the main passage and question. These are mapped to the nearest corpus titles with BM25, and later paragraph queries are restricted to those pages.
- Title prompt: main page title and paragraph, then "Q: The question is: '<Question>'. Generate titles of <N> Wikipedia pages that have relevant information to answer this question." and "A: ["<Title-1>", "<Title-2>", ...]". In demonstrations N (at most 3) is the number of supporting pages; at test time N is fixed at 3, which gave better recall than letting the model choose.
- Appendix C (start), the compared systems:
  - Internet-Augmented QA: one-step Google Search plus LLM-based filtering, Gopher 280B.
  - RECITE: no retrieval; the LLM recites passages from memory and then answers; best variant code-davinci-002.
  - ReAct: reasoning and action traces with a Wikipedia API that returns page summaries, PaLM 540B.
  - SelfAsk: subquestions answered with Google Search, GPT3 text-davinci-002.
  - DecomP: task decomposition with BM25 and GPT3 code-davinci-002, the same as IRCoT.

### Key terms / numbers
- Corpus sizes: 5,233,329 / 430,225 / 139,416 / 1,882,415
- IIRC title generation: N = 3 at test time

## Page 14

[PDF p. 14](../16-trivedi-2023-ircot/ircot.pdf#page=14)

**Sections on this page:** Table 3; Table 4; Appendix C (end); Appendix D Additional CoT Generation Examples (start)

### Summary
- Table 3 extends Table 1 with published numbers as of May 25, 2023 (EM | F1), adding a full MuSiQue column and two newer systems:
  - DecomP (Khot et al., 2023): HotpotQA 53.5 F1; 2WikiMQA 70.8 F1; MuSiQue 30.9 F1.
  - DSP (Khattab et al., 2023): HotpotQA 51.4 | 62.9.
  - IRCoT QA: MuSiQue 26.5 | 36.5 (other values as in Table 1).
- Per the text, IRCoT remains best on MuSiQue. DSP beats it on HotpotQA by 2.0 points, and the newer DecomP beats it on 2WikiMultihopQA by 2.8 points. The authors suggest DecomP gains on 2WikiMultihopQA because that dataset has a few easy-to-predict decomposition patterns. DSP uses GPT3.5 with ColBERT retrieval and is hard-coded for 2-hop questions. Systems differ in knowledge sources, LLMs and test subsets, so the comparison is not fair in a strict sense.
- Table 4 (answer F1 by reader type, Direct / CoT, mean ± std):

| Model | Reader | Flan-T5-XXL HotpotQA | 2WikiMQA | MuSiQue | IIRC | GPT3 HotpotQA | 2WikiMQA | MuSiQue | IIRC |
|---|---|---|---|---|---|---|---|---|---|
| ZeroR QA | Direct | 25.3 ± 0.3 | 32.7 ± 0.3 | 13.7 ± 0.3 | 28.9 ± 0.3 | 41.0 ± 1.1 | 38.5 ± 1.1 | 19.0 ± 1.2 | 40.9 ± 0.7 |
| ZeroR QA | CoT | 22.9 ± 0.1 | 31.7 ± 1.5 | 10.3 ± 0.5 | 24.4 ± 0.1 | 47.5 ± 0.4 | 41.2 ± 1.0 | 25.2 ± 1.2 | 52.1 ± 0.1 |
| OneR QA | Direct | 49.7 ± 0.5 | 51.2 ± 0.3 | 25.8 ± 0.6 | 40.0 ± 1.3 | 50.7 ± 0.1 | 46.4 ± 2.9 | 20.4 ± 0.3 | 40.1 ± 0.9 |
| OneR QA | CoT | 43.1 ± 0.7 | 47.8 ± 0.9 | 17.6 ± 0.2 | 34.5 ± 1.5 | 53.6 ± 0.7 | 54.8 ± 2.1 | 29.4 ± 0.8 | 49.8 ± 2.3 |
| IRCoT QA | Direct | 59.1 ± 0.9 | 66.5 ± 1.4 | 30.8 ± 0.2 | 42.5 ± 2.1 | 60.6 ± 1.0 | 63.5 ± 2.7 | 36.0 ± 0.5 | 47.9 ± 2.3 |
| IRCoT QA | CoT | 52.0 ± 0.6 | 55.1 ± 1.0 | 24.9 ± 1.0 | 36.5 ± 1.3 | 60.7 ± 1.1 | 68.0 ± 1.5 | 36.5 ± 1.2 | 49.9 ± 1.1 |

- Direct is the better reader for Flan-T5-XXL and CoT for GPT3. The order IRCoT QA > OneR QA > ZeroR QA holds for either reader.
- Appendix D (start): Table 5 adds CoT examples. NoR often errs in the first sentence; OneR fixes the facts closest to the question but not all errors.

### Key terms / numbers
- Table 3 IRCoT MuSiQue: 26.5 EM / 36.5 F1
- DSP HotpotQA: 51.4 / 62.9; DecomP (2023) 2WikiMQA F1: 70.8
- ZeroR QA in Table 4 is the same baseline as NoR QA in the main text

## Page 15

[PDF p. 15](../16-trivedi-2023-ircot/ircot.pdf#page=15)

**Sections on this page:** Table 5; Appendix D (end); Appendix E Direct vs CoT Prompting Readers; Appendix F Separate Reader in IRCoT QA (Table 6); Appendix G Prompts (start)

### Summary
- Table 5, more GPT3 CoTs:
  - HotpotQA, "What was the island, on which Marinelli Glacier is located, formerly known as?" (gold: Tierra del Fuego, formerly Isla de Xativa). NoR answers "Graham's Land", OneR "Tierra del Fuego", IRCoT "Isla de Xativa".
  - 2WikiMultihopQA, "Who is the child of the director of film Mukhyamantri (1996 Film)?" (gold: Anjan Choudhury, child Sandip Choudhury). NoR answers "S. V. Rajendra Singh Babu", OneR "Aniruddha Choudhury", IRCoT "Sandip Choudhury".
  - MuSiQue, "When did the Governorship end of the city where the author of Sacerdotii Nostri Primordia died?" (gold: Pope John XXIII, Vatican City, 1952). NoR (via Pope Pius IX, Rome) and OneR (via Rome) answer 1870; IRCoT answers 1952.
- Appendix D (end): because IRCoT retrieves after each step, it can fix errors at each step.
- Appendix E: Table 4 shows Flan-T5-XXL works better with Direct and GPT3 with CoT readers, so these choices are used in the main paper.
- Appendix F, Table 6 (answer F1 with and without a separate reader; without it, the answer comes from the retrieval-time CoT):
  - Flan-T5-XXL: IRCoT QA 59.1 / 66.5 / 30.8 / 42.5 vs without reader 52.6 / 60.9 / 24.9 / 40.3 (HotpotQA / 2WikiMQA / MuSiQue / IIRC).
  - GPT3: IRCoT QA 60.7 / 68.0 / 36.5 / 49.9 vs without reader 61.0 / 70.4 / 31.5 / 48.4.
  - A separate reader helps clearly for Flan-T5-XXL. For GPT3 it is better or close, so the reader is kept.
- Appendix G (start): the hand-written CoT annotations are in Listings 1–4. GPT3 CoT prompts add Wikipedia paragraphs above each question (the paragraphs are omitted from the paper and available in the released code, footnote 20). GPT3 Direct prompts put the answer directly after "A:".

### Key terms / numbers
- Without reader, GPT3 2WikiMQA: 70.4 (vs 68.0 with reader)
- Without reader, Flan-T5-XXL MuSiQue: 24.9 (vs 30.8 with reader)

## Page 16

[PDF p. 16](../16-trivedi-2023-ircot/ircot.pdf#page=16)

**Sections on this page:** Appendix G Prompts (end)

### Summary
- Flan-T5 prompts differ from GPT3 prompts in the question line. CoT Prompting uses "Q: Answer the following question by reasoning step-by-step. <actual-question>". Direct Prompting uses "Q: Answer the following question. <actual-question>".
- This follows Flan-T5's training format, and the authors found it helped CoT generation.
- The rest of the page is blank.

### Key terms / numbers
- Flan-T5 CoT prefix: "Answer the following question by reasoning step-by-step."

## Page 17

[PDF p. 17](../16-trivedi-2023-ircot/ircot.pdf#page=17)

**Sections on this page:** Listing 1 CoT annotations for HotpotQA (start)

### Summary
- Listing 1 gives the hand-written HotpotQA demonstrations, each as "Q:" plus a CoT ending in "So the answer is: ...".
- Examples include bridge questions ("In what country was Lost Gravity manufactured?" via Mack Rides to Germany; "What was the 2014 population of the city where Lake Wales Medical Center is located?" to 15,140) and comparison questions ("Who was born first? Jan de Bont or Raoul Walsh?" to Raoul Walsh; "Were Lonny and Allure both founded in the 1990s?" to no).
- Other items cover shared professions, film inspirations, episode counts, band membership counts and founding years.
- The page ends mid-question ("The actor that stars as Joe Proctor on the series 'Power' ...").

### Key terms / numbers
- Answer format in every demonstration: "So the answer is: ..."

## Page 18

[PDF p. 18](../16-trivedi-2023-ircot/ircot.pdf#page=18)

**Sections on this page:** Listing 1 (end); Listing 2 CoT annotations for 2WikiMultihopQA (start)

### Summary
- Listing 1 ends with four more HotpotQA examples, among them the Joe Proctor question (Jerry Ferrara, answer "Assante") and "who is older Jeremy Horn or Renato Sobral?" (Jeremy Horn).
- Listing 2 starts the 2WikiMultihopQA demonstrations. The questions follow fixed templates: when or where a film's director died, whether two directors have the same nationality, whether two places are in the same country, who was born first, which film or album came out first, and kinship questions (Boraqchin's father-in-law, answer Genghis Khan).
- Comparison CoTs state both facts with dates and then compare them, e.g. Martin Hodge (4 February 1959) and Ivania Martinich (25 July 1995).

### Key terms / numbers
- 2WikiMultihopQA questions are template-based (director, nationality, birth date, kinship)

## Page 19

[PDF p. 19](../16-trivedi-2023-ircot/ircot.pdf#page=19)

**Sections on this page:** Listing 2 (end); Listing 3 CoT annotations for MuSiQue (start)

### Summary
- Listing 2 ends with more 2WikiMultihopQA templates: a director's date of birth (Norman Jewison, July 21, 1926), whose director was born first, a grandchild question (Krishna Shah to Prithvipati Shah), and whether two directors come from the same country.
- Listing 3 starts the MuSiQue demonstrations, which chain two to four hops. Examples: "When did the first large winter carnival take place in the city where CIMI-FM is licensed to broadcast?" (Quebec City, 1894); "What is the headquarters for the organization who sets the standards for ISO 21500?" (ISO, Geneva); a four-hop question about the America-Lite author's university and a weekly publication in New Haven (Yale Herald).

### Key terms / numbers
- MuSiQue demonstrations: 2 to 4 hops per question

## Page 20

[PDF p. 20](../16-trivedi-2023-ircot/ircot.pdf#page=20)

**Sections on this page:** Listing 3 (end); Listing 4 CoT annotations for IIRC (start)

### Summary
- Listing 3 ends with more MuSiQue chains, e.g. "When did Britain withdraw from the country containing Hoora?" (Bahrain, 1971), "How long is the US border with the country that borders the state where Finding Dory takes place?" (California, Mexico, 1,989 mi), and a question about the number of UN member states in Asia (53).
- Listing 4 starts the IIRC demonstrations. Several require arithmetic on retrieved facts: the age difference between the Chargers' kicker and quarterback (1982 vs 1981, answer 1), the years a ship was in service (1864 − 1811 = 53), and how long Milan had been established when Nava returned (continues on the next page).

### Key terms / numbers
- IIRC demonstrations include arithmetic steps (differences between years)

## Page 21

[PDF p. 21](../16-trivedi-2023-ircot/ircot.pdf#page=21)

**Sections on this page:** Listing 4 (continued)

### Summary
- More IIRC demonstrations. Arithmetic examples: Milan established 1899, Nava returned 1990, answer 91; First Battle of Bull Run casualties 460 + 387 = 847; Robert Radcliffe lived 59 years and Henry VIII 56, answer "yes"; Tommy John surgery 2012 − 1974 = 38.
- Lookup examples: the town Scott was born in (Cooksville, founded 1882); the Wannsee Conference attendance (15); Julius Caesar's birth year (100 BC); the earliest-founded school Fiser is affiliated with (Croatian Music Institute, 1827).
- One demonstration CoT computes "2018 − 1983 = 34" although it states the induction year as 2017; the page prints it this way.
- The page ends mid-question (players who scored in PAOK's sixth final).

### Key terms / numbers
- IIRC examples mix lookups, comparisons and sums or differences

## Page 22

[PDF p. 22](../16-trivedi-2023-ircot/ircot.pdf#page=22)

**Sections on this page:** Listing 4 (end)

### Summary
- The last IIRC demonstration: the two scorers in PAOK's sixth final are Koudas (born 23 November 1946) and Matzourakis (born 6 June 1949), so the older is Koudas.
- The rest of the page is blank.

### Key terms / numbers
- End of the prompt listings (Listings 1–4)

## Page 23

[PDF p. 23](../16-trivedi-2023-ircot/ircot.pdf#page=23)

**Sections on this page:** ACL 2023 Responsible NLP Checklist (A, B, C start)

### Summary
- Section A: limitations are described (section 7), risks discussed (section 8) and main claims summarised in the abstract and introduction (section 1). A4 (use of AI writing assistants) is answered no.
- Section B: the authors use scientific artifacts (section 4), cite their creators (section 4), discuss licences (section 8) and intended use (section 8), and report dataset statistics and splits (section 4). B4 (personal or offensive data) and B5 (artifact documentation) are marked not applicable.
- Section C: computational experiments are run (section 4), and model sizes and infrastructure are reported (sections 4 and 5).
- A footnote states that the ACL 2023 checklist is adopted from NAACL 2022 with an added question on AI writing assistance.

### Key terms / numbers
- A4 (AI writing assistants): no

## Page 24

[PDF p. 24](../16-trivedi-2023-ircot/ircot.pdf#page=24)

**Sections on this page:** ACL 2023 Responsible NLP Checklist (C end, D)

### Summary
- C2: experimental setup and hyperparameter search are described in section 4. C3: descriptive statistics (error bars, mean over runs) are in section 5. C4 (existing packages) is marked not applicable.
- Section D (human annotators or participants) is answered no, and D1–D5 (instructions, recruitment and pay, consent, ethics approval, annotator demographics) are marked not applicable.
- The rest of the page is blank.

### Key terms / numbers
- Human annotators or participants: no
