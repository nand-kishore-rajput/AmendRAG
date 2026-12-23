# 17. Self-RAG: summary by page

Paper: [self-rag.pdf](../17-asai-2024-self-rag/self-rag.pdf) (30 pages) · Entry: [entry.md](../17-asai-2024-self-rag/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../17-asai-2024-self-rag/self-rag.pdf#page=1)): Title and authors; Abstract; 1 Introduction (start)
- [Page 2](#page-2) ([PDF p. 2](../17-asai-2024-self-rag/self-rag.pdf#page=2)): Figure 1 (overview); 1 Introduction (end); 2 Related Work (Retrieval-Augmented Generation, start)
- [Page 3](#page-3) ([PDF p. 3](../17-asai-2024-self-rag/self-rag.pdf#page=3)): Table 1 (reflection tokens); 2 Related Work (end: training and generating with critics); 3 Self-RAG; 3.1 Problem Formalization and Overview (start)
- [Page 4](#page-4) ([PDF p. 4](../17-asai-2024-self-rag/self-rag.pdf#page=4)): Algorithm 1 (inference); 3.1 (end: training overview); 3.2 Self-RAG Training; 3.2.1 Training the Critic Model (start)
- [Page 5](#page-5) ([PDF p. 5](../17-asai-2024-self-rag/self-rag.pdf#page=5)): Figure 2 (training examples); 3.2.1 (end); 3.2.2 Training the Generator Model; 3.3 Self-RAG Inference (start)
- [Page 6](#page-6) ([PDF p. 6](../17-asai-2024-self-rag/self-rag.pdf#page=6)): 3.3 (end: adaptive retrieval, tree-decoding, Eq. 3–4); 4 Experiments; 4.1 Tasks and Datasets; 4.2 Baselines (start)
- [Page 7](#page-7) ([PDF p. 7](../17-asai-2024-self-rag/self-rag.pdf#page=7)): 4.2 Baselines (end); 4.3 Experimental Settings; 5 Results and Analysis; 5.1 Main Results (start)
- [Page 8](#page-8) ([PDF p. 8](../17-asai-2024-self-rag/self-rag.pdf#page=8)): Table 2 (main results); Figure 3 (ablation, customization, retrieval threshold); 5.1 (end)
- [Page 9](#page-9) ([PDF p. 9](../17-asai-2024-self-rag/self-rag.pdf#page=9)): 5.2 Analysis (ablations, inference-time customization, efficiency and accuracy trade-off); 6 Conclusion
- [Page 10](#page-10) ([PDF p. 10](../17-asai-2024-self-rag/self-rag.pdf#page=10)): Ethical Concerns; Acknowledgments; References (start)
- [Page 11](#page-11) ([PDF p. 11](../17-asai-2024-self-rag/self-rag.pdf#page=11)): References (continued)
- [Page 12](#page-12) ([PDF p. 12](../17-asai-2024-self-rag/self-rag.pdf#page=12)): References (continued)
- [Page 13](#page-13) ([PDF p. 13](../17-asai-2024-self-rag/self-rag.pdf#page=13)): References (continued)
- [Page 14](#page-14) ([PDF p. 14](../17-asai-2024-self-rag/self-rag.pdf#page=14)): References (end)
- [Page 15](#page-15) ([PDF p. 15](../17-asai-2024-self-rag/self-rag.pdf#page=15)): Appendix table of contents
- [Page 16](#page-16) ([PDF p. 16](../17-asai-2024-self-rag/self-rag.pdf#page=16)): A Self-RAG Details; A.1 Reflection Tokens; A.2 Advantages of Learning-based Methods (start)
- [Page 17](#page-17) ([PDF p. 17](../17-asai-2024-self-rag/self-rag.pdf#page=17)): Table 3 (generator training data); A.2 (end); A.3 Self-RAG Training (Algorithm 2, seed datasets, critic performance start)
- [Page 18](#page-18) ([PDF p. 18](../17-asai-2024-self-rag/self-rag.pdf#page=18)): Figure 4 (critic accuracy); A.3 (end: generator data creation, down-sampling, Algorithm 3)
- [Page 19](#page-19) ([PDF p. 19](../17-asai-2024-self-rag/self-rag.pdf#page=19)): A.3 training examples pointer; A.4 Self-RAG Inference (score formulas, adaptive retrieval); B Experimental Details; B.1 More Details of Training; B.2 More Details of Evaluations (start)
- [Page 20](#page-20) ([PDF p. 20](../17-asai-2024-self-rag/self-rag.pdf#page=20)): B.2 (end: per-dataset settings, task instructions); C Results; C.1 Analysis
- [Page 21](#page-21) ([PDF p. 21](../17-asai-2024-self-rag/self-rag.pdf#page=21)): Figure 5 (training scale, reflection accuracy); C.2 Human Evaluation; C.3 Qualitative Examples; D Full List of Instructions and Demonstrations for GPT-4
- [Page 22](#page-22) ([PDF p. 22](../17-asai-2024-self-rag/self-rag.pdf#page=22)): Table 4 (training examples)
- [Page 23](#page-23) ([PDF p. 23](../17-asai-2024-self-rag/self-rag.pdf#page=23)): Table 5 (zero-shot evaluation instructions)
- [Page 24](#page-24) ([PDF p. 24](../17-asai-2024-self-rag/self-rag.pdf#page=24)): Table 6 (human evaluation examples)
- [Page 25](#page-25) ([PDF p. 25](../17-asai-2024-self-rag/self-rag.pdf#page=25)): Table 7 (output examples)
- [Page 26](#page-26) ([PDF p. 26](../17-asai-2024-self-rag/self-rag.pdf#page=26)): Table 8 (GPT-4 prompt for Retrieve, input only)
- [Page 27](#page-27) ([PDF p. 27](../17-asai-2024-self-rag/self-rag.pdf#page=27)): Table 9 (GPT-4 prompt for Retrieve, with preceding text and evidence)
- [Page 28](#page-28) ([PDF p. 28](../17-asai-2024-self-rag/self-rag.pdf#page=28)): Table 10 (GPT-4 prompt for IsRel)
- [Page 29](#page-29) ([PDF p. 29](../17-asai-2024-self-rag/self-rag.pdf#page=29)): Table 11 (GPT-4 prompt for IsSup)
- [Page 30](#page-30) ([PDF p. 30](../17-asai-2024-self-rag/self-rag.pdf#page=30)): Table 12 (GPT-4 prompt for IsUse)

## Page 1

[PDF p. 1](../17-asai-2024-self-rag/self-rag.pdf#page=1)

**Sections on this page:** Title and authors; Abstract; 1 Introduction (start)

### Summary
- Title: "Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection", by Akari Asai, Zeqiu Wu, Yizhong Wang, Avirup Sil and Hannaneh Hajishirzi (University of Washington, Allen Institute for AI, IBM Research AI). Published as a conference paper at ICLR 2024.
- Problem stated in the abstract: standard RAG retrieves a fixed number of passages whether or not retrieval is needed and whether or not the passages are relevant. The authors say this reduces LM versatility and can lead to unhelpful output.
- Self-RAG (Self-Reflective Retrieval-Augmented Generation) trains a single LM that retrieves passages on demand and generates and critiques both the passages and its own output with special tokens called **reflection tokens**. Generating these tokens makes the model controllable at inference time.
- The abstract claims that Self-RAG (7B and 13B) outperforms ChatGPT and retrieval-augmented Llama2-chat on open-domain QA, reasoning and fact verification, and improves factuality and citation accuracy in long-form generation.
- Introduction: LLMs still make factual errors despite scale (Mallen et al., 2023; Min et al., 2023). RAG (Lewis et al., 2020; Guu et al., 2020) reduces these errors but retrieves indiscriminately, can add off-topic passages (Shi et al., 2023), and its output is not guaranteed to be consistent with the retrieved passages (Gao et al., 2023).
- Reflection tokens come in two kinds: retrieval tokens (signal the need for retrieval) and critique tokens (signal generation quality). The process has three steps: (1) decide whether retrieval helps and, if so, emit a retrieval token that calls the retriever; (2) process several retrieved passages in parallel, judging relevance and generating outputs; (3) emit critique tokens and pick the best output.
- Code and models: https://selfrag.github.io/ (footnote 1).

### Key terms / numbers
- Reflection tokens = retrieval tokens + critique tokens
- Model sizes: 7B and 13B
- Three steps: retrieve on demand, generate in parallel, critique and select

## Page 2

[PDF p. 2](../17-asai-2024-self-rag/self-rag.pdf#page=2)

**Sections on this page:** Figure 1 (overview); 1 Introduction (end); 2 Related Work (Retrieval-Augmented Generation, start)

### Summary
- Figure 1 contrasts standard RAG with Self-RAG on the prompt "How did US states get their names?".
  - Left (RAG): retrieve K documents, prompt the LM with all of them. The output contains a contradiction (California named after Christopher Columbus) and a claim with no support in the passages.
  - Right (Self-RAG): retrieve on demand, generate one segment per passage in parallel, label each passage Relevant/Irrelevant and each segment Supported/Partially supported, then select the best segment.
  - Bottom: for "Write an essay of your best summer vacation", Self-RAG does not retrieve, while RAG still retrieves.
- Self-RAG gives a citation for each segment together with its own judgment of whether the passage supports the segment.
- Training: reflection tokens are added to an expanded vocabulary and predicted as next tokens. A trained critic model inserts them offline into the training corpus, so no critic is hosted during generator training. The critic is supervised on data collected by prompting GPT-4. The idea is inspired by reward models in RL (Ziegler et al., 2019; Ouyang et al., 2022) and by control tokens (Lu et al., 2022; Keskar et al., 2019).
- Inference: a customizable decoding algorithm can (1) change retrieval frequency per application and (2) change model behaviour through segment-level beam search scored by a weighted linear sum of reflection-token probabilities.
- Results claimed: on six tasks, Self-RAG beats retrieval-augmented ChatGPT on four tasks and beats Llama2-chat and Alpaca on all tasks.
- Related work (start): RAG prepends retrieved passages to the input (Guu et al., 2020; Lewis et al., 2020); Luo et al. (2023) instruction-tune an LM with a fixed number of retrieved passages.

### Key terms / numbers
- Six evaluation tasks
- Self-RAG beats Ret-ChatGPT on 4 of 6 tasks (authors' claim)
- Segment-level beam search with weighted reflection-token scores

## Page 3

[PDF p. 3](../17-asai-2024-self-rag/self-rag.pdf#page=3)

**Sections on this page:** Table 1 (reflection tokens); 2 Related Work (end: training and generating with critics); 3 Self-RAG; 3.1 Problem Formalization and Overview (start)

### Summary
- Table 1 defines four reflection token types (x = input, y = output, d = passage):
  - Retrieve: input x or (x, y); values {yes, no, continue}; decides when to retrieve with the retriever R.
  - IsRel: input (x, d); values {relevant, irrelevant}; whether d gives useful information to solve x.
  - IsSup: input (x, d, y); values {fully supported, partially supported, no support}; whether all verification-worthy statements in y are supported by d.
  - IsUse: input (x, y); values {5, 4, 3, 2, 1}; whether y is a useful response to x.
  - The last three are critique tokens.
- Related work, continued: prior RAG often retrieves once at the start. Jiang et al. (2023) retrieve adaptively on top of a proprietary LLM; Toolformer (Schick et al., 2023) trains an LM to emit API calls. The authors list three costs of these methods: run-time efficiency (Mallen et al., 2023), sensitivity to irrelevant context (Shi et al., 2023) and missing attribution (Liu et al., 2023a; Gao et al., 2023).
- Critics: RLHF with PPO (Schulman et al., 2017) aligns LLMs with preferences. Self-RAG instead trains on examples with critic tokens inserted offline, at a lower training cost than RLHF.
- Section 3.1: given input x, the model M generates output y = [y1, ..., yT] in segments; each segment can contain normal tokens and reflection tokens. In the experiments one segment is one sentence (footnote 2).
- Inference overview: for each x and preceding output y<t, M first decodes a retrieval token. Without retrieval it predicts the next segment as a normal LM. With retrieval it generates an IsRel token for the passage, the next segment, and an IsSup token; at the end an IsUse token rates overall utility. IsUse is a "perceived" utility independent of the passages, following Liu et al. (2023a) (footnote 3).

### Key terms / numbers
- 4 token types: Retrieve, IsRel, IsSup, IsUse
- IsUse scale: 1 to 5
- Segment = one sentence

## Page 4

[PDF p. 4](../17-asai-2024-self-rag/self-rag.pdf#page=4)

**Sections on this page:** Algorithm 1 (inference); 3.1 (end: training overview); 3.2 Self-RAG Training; 3.2.1 Training the Critic Model (start)

### Summary
- Algorithm 1 (Self-RAG inference) needs a generator M, a retriever R and a passage collection {d1, ..., dN}.
  - M predicts Retrieve given (x, y<t).
  - If Retrieve = Yes: R retrieves passages D. For each d in D, M predicts IsRel and the segment yt, then IsSup and IsUse. The candidate segments are ranked on IsRel, IsSup and IsUse (Section 3.3).
  - If Retrieve = No: M predicts yt given x, then IsUse.
- In the Figure 1 example, d1 is chosen because d2 is Irrelevant and d3 is only partially supported.
- Training overview: the generator M is trained on a corpus in which retrieved passages and reflection tokens predicted by a critic C are interleaved (Appendix Algorithm 2). M is trained with the standard LM objective, so it produces reflection tokens itself and needs no critic at inference.
- Critic data: manual annotation per segment is expensive (Wu et al., 2023), and calling GPT-4 for every passage and segment raises API cost and hurts reproducibility (Chen et al., 2023). The authors prompt GPT-4 to create reflection tokens on a sample of the training data and distil this into an in-house critic C.
  - Each token type has its own instruction prompt. The Retrieve prompt is: "Given an instruction, make a judgment on whether finding some external documents from the web helps to generate a better response."
  - GPT-4 predicts the token as text, p(r | I, x, y), from the instruction, few-shot demonstrations and the original input and output.
- Manual checks show high agreement between GPT-4 and human judgments. 4k to 20k training examples are collected per token type (prompts in Appendix D, analysis in A.1).
- Critic learning (Eq. 1): C is initialised from a pre-trained LM and trained to maximise log pC(r | x, y) over the critic data.

### Key terms / numbers
- Critic training data: 4k to 20k examples per token type
- Eq. 1: max E log pC(r | x, y)
- No critic needed at inference

## Page 5

[PDF p. 5](../17-asai-2024-self-rag/self-rag.pdf#page=5)

**Sections on this page:** Figure 2 (training examples); 3.2.1 (end); 3.2.2 Training the Generator Model; 3.3 Self-RAG Inference (start)

### Summary
- Figure 2 shows two augmented training outputs.
  - "Write an essay of your best summer vacation" gets No Retrieval tokens and no passages.
  - "How did US states get their names?" gets Retrieve tokens, inserted passages in <p>...</p>, IsRel = Relevant, IsSup = Supported or Partially, and Util: 5.
  - More examples are in Appendix Table 4.
- The critic is initialised from the same base model as the generator (Llama 2-7B). It agrees with GPT-4 predictions more than 90% of the time on most token categories (Appendix Table 4).
- Generator data: for each segment yt of an input-output pair, C decides whether retrieval would help. If yes, Retrieve = Yes is added and R retrieves the top K passages. C predicts IsRel for each passage and, for relevant passages, IsSup. At the end of the output, C predicts IsUse. The augmented pair is added to the generator data D_gen.
- Generator learning (Eq. 2): maximise log pM(y, r | x) over D_gen. Unlike the critic, M learns to predict both the output text and the reflection tokens. Retrieved text between <p> and </p> is masked out of the loss. The vocabulary is expanded with the Critique and Retrieve tokens.
- Relation to RLHF: PPO needs separate reward models during training. Self-RAG computes critique offline and inserts it into the corpus, which the authors say lowers training cost compared with PPO.
- Section 3.3 (start): for tasks that need factual accuracy, the model should retrieve more often; for open-ended tasks such as a personal essay, it should retrieve less and weight utility more. Self-RAG decides when to retrieve by predicting Retrieve, and a threshold can also be set.

### Key terms / numbers
- Critic base: Llama 2-7B
- Critic-GPT-4 agreement: above 90% on most categories
- Eq. 2: max E log pM(y, r | x)
- Retrieved passages masked from the loss

## Page 6

[PDF p. 6](../17-asai-2024-self-rag/self-rag.pdf#page=6)

**Sections on this page:** 3.3 (end: adaptive retrieval, tree-decoding, Eq. 3–4); 4 Experiments; 4.1 Tasks and Datasets; 4.2 Baselines (start)

### Summary
- Adaptive retrieval: retrieval is triggered when the probability of Retrieve = Yes, normalised over all Retrieve output tokens, is above a threshold (details in Appendix A.4).
- Tree-decoding: at each segment step that needs retrieval, R retrieves K passages and M produces K candidate continuations in parallel. A segment-level beam search with beam size B keeps the top B continuations, and the best full sequence is returned.
- Segment score (Eq. 3): f(yt, d, Critique) = p(yt | x, d, y<t) + S(Critique).
- Critic score (Eq. 4): S(Critique) is the sum over G in {IsRel, IsSup, IsUse} of w_G · s_G_t. Here s_G_t is the probability of the most desirable token in group G (for example IsRel = Relevant), normalised over the N_G tokens of that group.
- The weights w_G are set at inference time. A higher IsSup weight pushes the output towards evidence support. Hard constraints are also possible, for example filtering out any continuation with IsSup = No support.
- Section 4.1: all evaluations are zero-shot (instructions without few-shot examples; Appendix B.1).
  - Closed-set: PubHealth (public-health fact verification; Zhang et al., 2023) and ARC-Challenge (science-exam multiple choice; Clark et al., 2018). Metric: accuracy on the test set, aggregating answer probabilities of target classes (Appendix B.2).
  - Short-form generation: PopQA long-tail subset (1,399 rare-entity queries with monthly Wikipedia page views below 100; Mallen et al., 2023) and TriviaQA-unfiltered (11,313 test queries using the validation/test split of Min et al., 2019 and Guu et al., 2020). A prediction is correct if the gold answer is contained in the generation, not by exact match.
  - Long-form generation: biography generation scored with FactScore (Min et al., 2023), and ALCE-ASQA (Gao et al., 2023; Stelmakh et al., 2022) scored with str-em correctness, MAUVE fluency (Pillutla et al., 2021) and citation precision and recall.
- Section 4.2 (start), baselines without retrieval: Llama2 7B and 13B (Touvron et al., 2023) and Alpaca 7B and 13B (Dubois et al., 2023).

### Key terms / numbers
- Eq. 3–4: segment score = generation probability + weighted critique score
- PopQA long-tail: 1,399 queries
- TriviaQA test: 11,313 queries
- ASQA metrics: str-em, MAUVE, citation precision/recall

## Page 7

[PDF p. 7](../17-asai-2024-self-rag/self-rag.pdf#page=7)

**Sections on this page:** 4.2 Baselines (end); 4.3 Experimental Settings; 5 Results and Analysis; 5.1 Main Results (start)

### Summary
- More baselines without retrieval: the authors' Alpaca replication on Llama2, ChatGPT and Llama2-chat 13B (trained with private data), and CoVE 65B (Dhuliawala et al., 2023), which uses iterative prompting to improve factuality.
- Baselines with retrieval, two groups:
  - Test-time retrieval: Llama2 and Alpaca with the top retrieved documents prepended, using the same retriever as Self-RAG; Llama2-FT (Llama2 fine-tuned on the same training data without reflection tokens or passages); Ret-ChatGPT and Ret-Llama2-chat; and perplexity.ai, an InstructGPT-based production search system.
  - Trained with retrieval: SAIL (Luo et al., 2023), which instruction-tunes on Alpaca data with retrieved documents inserted before instructions, and Toolformer (Schick et al., 2023), which pre-trains with API calls. Their numbers are copied from the papers (footnote 5).
- Training: 150k instruction-output pairs sampled from Open-Instruct (Wang et al., 2023) and knowledge-intensive datasets (Petroni et al., 2021; Stelmakh et al., 2022; Mihaylov et al., 2018). The generators are Llama2 7B and 13B and the critic is Llama2 7B. The retriever is off-the-shelf Contriever-MS MARCO (Izacard et al., 2022a), retrieving up to ten documents per input.
- Inference defaults:
  - Weights IsRel = 1.0, IsSup = 1.0, IsUse = 0.5.
  - Retrieval threshold 0.2 for most tasks and 0 for ALCE (because citations are required).
  - vllm for speed, segment-level beam width 2, greedy token-level decoding.
  - Documents: top five from Contriever-MS MARCO; for biographies and open-domain QA, five more from a web search engine (following Luo et al., 2023); for ASQA, the author-provided top 5 GTR-XXL documents (Ni et al., 2022) for all baselines.
- Section 5.1 (start), without retrieval: Self-RAG outperforms the supervised fine-tuned LLMs on all tasks. It also outperforms ChatGPT on PubHealth, PopQA, biography generation and ASQA (Rouge and MAUVE). On biographies, the 7B and 13B models outperform CoVE (Llama2 65B).
- With retrieval: Self-RAG is best among non-proprietary models on all tasks. Retrieval gives large gains to Llama2-chat and Alpaca, but on PubHealth and ARC-Challenge retrieval baselines barely improve over their no-retrieval versions. The authors attribute this to tasks where the answer cannot be copied from passages. Most retrieval baselines do not improve citation accuracy.

### Key terms / numbers
- Training data: 150k instruction-output pairs
- Retriever: Contriever-MS MARCO; up to 10 documents
- Weights: IsRel 1.0, IsSup 1.0, IsUse 0.5
- Retrieval threshold: 0.2 (0 for ALCE)
- Beam width: 2

## Page 8

[PDF p. 8](../17-asai-2024-self-rag/self-rag.pdf#page=8)

**Sections on this page:** Table 2 (main results); Figure 3 (ablation, customization, retrieval threshold); 5.1 (end)

### Summary
- Table 2 reports results on six tasks. Columns: PopQA (acc), TQA (acc), PubHealth (acc), ARC (acc), Bio (FactScore), and ASQA (em, rouge, MAUVE, citation precision, citation recall). Check the baseline rows against the PDF before citing them. Selected rows:
  - Self-RAG 13B: 55.8 / 69.3 / 74.5 / 73.1 / 80.2 / 31.7 / 37.0 / 71.6 / 70.3 / 71.3.
  - Self-RAG 7B: 54.9 / 66.4 / 72.4 / 67.3 / 81.2 / 30.0 / 35.7 / 74.3 / 66.9 / 67.8.
  - ChatGPT (no retrieval): 29.3 / 74.3 / 70.1 / 75.3 / 71.8 / 35.3 / 36.2 / 68.8 / – / –.
  - Ret-ChatGPT: 50.8 / 65.7 / 54.7 / 75.3 / – / 40.7 / 39.9 / 79.7 / 65.1 / 76.6.
  - Ret-Llama2-chat 13B: 51.8 / 59.8 / 52.1 / 37.9 / 79.9 / 32.8 / 34.8 / 43.8 / 19.8 / 36.1.
  - Perplexity.ai: Bio 71.2 only.
  - Llama2-FT 7B (with retrieval): 48.7 / 57.3 / 64.3 / 65.8 / 78.2 / 31.0 / 35.8 / 51.2 / 5.0 / 7.5.
  - Alpaca 13B (with retrieval): 46.1 / 66.9 / 51.1 / 57.6 / 77.7 / 34.8 / 36.7 / 56.6 / 2.0 / 3.8.
  - Llama2 7B (no retrieval): 14.7 on PopQA; CoVE 65B: Bio 71.2; Toolformer 6B: TQA 48.8; SAIL 7B: PubHealth 69.2, ARC 48.4.
- Figure 3a (ablations, 7B, 50k training examples; PopQA acc / PubHealth acc / ASQA em):
  - Self-RAG (50k): 45.5 / 73.5 / 32.1.
  - Training ablations: No Retriever 43.6 / 67.8 / 31.0; No Critic 42.6 / 72.0 / 18.1.
  - Test-time ablations: No retrieval 24.7 / 73.0 / –; Hard constraints 28.3 / 72.6 / –; Retrieve top1 41.8 / 73.1 / 28.6; Remove IsSup 44.1 / 73.2 / 30.6.
- Figure 3b plots ASQA citation precision and MAUVE against the IsSup weight (from 1 to 2). Figure 3c plots retrieval frequency and normalised accuracy on PubHealth and PopQA against the retrieval threshold (0 to 0.6). Check the plotted values against the PDF before citing them.
- 5.1 (end): on ASQA, Self-RAG has higher citation precision and recall than all models except ChatGPT. Gao et al. (2023) found ChatGPT stronger than smaller LMs on this task. Self-RAG 13B exceeds Ret-ChatGPT on citation precision (70.3 vs 65.1).
- Llama2-FT 7B, trained on the same pairs but without retrieval or reflection and given retrieval only at test time, scores below Self-RAG. The authors conclude that the gains do not come only from the training data.

### Key terms / numbers
- Self-RAG 13B: PopQA 55.8, PubHealth 74.5, ARC 73.1, ASQA citation precision 70.3
- Ret-ChatGPT ASQA citation precision: 65.1
- Ablation (7B, 50k): Retrieve top1 drops PopQA 45.5 to 41.8 and ASQA em 32.1 to 28.6
- No Critic: ASQA em 18.1

## Page 9

[PDF p. 9](../17-asai-2024-self-rag/self-rag.pdf#page=9)

**Sections on this page:** 5.2 Analysis (ablations, inference-time customization, efficiency and accuracy trade-off); 6 Conclusion

### Summary
- Ablation setup (the text calls it Table 3a; it is the table in Figure 3a):
  - No Retriever: standard instruction tuning without passages.
  - No Critic: training with the top-1 retrieved document always added and no reflection tokens. This is similar to SAIL, but on the authors' instruction data, not Alpaca.
  - Inference ablations: No retrieval; Hard constraints (retrieve only when Retrieve = Yes, no adaptive threshold); Retrieve top 1 (always retrieve and use only the top document, as in standard RAG); Remove IsSup (drop the IsSup score from the Eq. 4 beam search).
  - Settings: 50k training examples; datasets PopQA, PubHealth and ASQA. ASQA uses 150 sampled instances and excludes the adaptive and no-retrieval ablations.
- Findings: there is a large gap between Self-RAG and the No Retriever and No Critic variants. Retrieve top 1 causes a large drop on PopQA and ASQA. Removing IsSup lowers ASQA performance. The authors read this as support for selecting generations on several fine-grained criteria instead of using all passages or relevance alone.
- Inference-time customization (Figure 3b, 7B, ASQA): a higher IsSup weight raises citation precision and lowers MAUVE. The authors explain that longer, more fluent output contains more claims not fully supported by citations, consistent with Liu et al. (2023a). The behaviour changes without retraining.
- Efficiency and accuracy (Figure 3c): a larger threshold δ means less retrieval. Retrieval frequency changes strongly on both PubHealth and PopQA as δ varies. Retrieving less costs little accuracy on PubHealth and more on PopQA.
- Conclusion: Self-RAG trains an LM to retrieve, generate and critique by predicting next tokens from the original vocabulary plus reflection tokens, and allows behaviour to be changed at test time. Across six tasks it outperforms LLMs with more parameters and conventional RAG.

### Key terms / numbers
- Ablation training size: 50k examples
- ASQA ablation sample: 150 instances
- Larger δ = less retrieval; accuracy loss larger on PopQA than PubHealth

## Page 10

[PDF p. 10](../17-asai-2024-self-rag/self-rag.pdf#page=10)

**Sections on this page:** Ethical Concerns; Acknowledgments; References (start)

### Summary
- Ethical concerns: the method improves factuality and citation accuracy but can still produce output not fully supported by citations. The authors hope self-reflection and fine-grained attribution help users find factual errors.
- Acknowledgments: Akari Asai is supported by the IBM Fellowship. Compute came from Stability AI, and OpenAI API access from the Microsoft Accelerate Foundation Models Research Program. Funding came from DARPA MCS through NIWC Pacific (N66001-19-2-4031), NSF IIS-2044660 and gifts from AI2.
- References (start, alphabetical, Asai to Dubois):
  - Asai et al. (2020) on retrieving reasoning paths over Wikipedia; Asai et al. (2023a), the ACL tutorial on retrieval-based LMs; Asai et al. (2023b) on task-aware retrieval with instructions.
  - Bohnet et al. (2022) on attributed QA; Chen et al. (2023) on ChatGPT behaviour changing over time; Clark et al. (2018), ARC.
  - Dao et al. (2022), FlashAttention; Dhuliawala et al. (2023), chain-of-verification; Dinan et al. (2019), Wizard of Wikipedia; Dubois et al. (2023), AlpacaFarm (start).

### Key terms / numbers
- Grants: DARPA MCS N66001-19-2-4031; NSF IIS-2044660

## Page 11

[PDF p. 11](../17-asai-2024-self-rag/self-rag.pdf#page=11)

**Sections on this page:** References (continued)

### Summary
- References from Dubois (end) to Liu:
  - Gao et al. (2023) on LLMs generating text with citations (ALCE); Guu et al. (2020), REALM.
  - Izacard et al. (2022a), Contriever; Izacard et al. (2022b), Atlas few-shot retrieval-augmented LMs.
  - Jiang et al. (2023), active retrieval augmented generation; Joshi et al. (2017), TriviaQA.
  - Keskar et al. (2019), CTRL; Korbak et al. (2023), pretraining with human preferences; Kwiatkowski et al. (2019), Natural Questions; Kwon et al. (2023), PagedAttention (vllm).
  - Lewis et al. (2020), RAG; Lin et al. (2023), RA-DIT; Liu et al. (2023a) on verifiability in generative search engines.

### Key terms / numbers
- Topics: retrieval-augmented LMs, citation generation, QA datasets, controllable generation

## Page 12

[PDF p. 12](../17-asai-2024-self-rag/self-rag.pdf#page=12)

**Sections on this page:** References (continued)

### Summary
- References from Liu (2023b) to Petroni:
  - Liu et al. (2023b), G-Eval (NLG evaluation with GPT-4); Lu et al. (2022), QUARK; Luo et al. (2023), SAIL.
  - Mallen et al. (2023) on when not to trust LMs (PopQA); Menick et al. (2022) on supporting answers with verified quotes; Mihaylov et al. (2018), OpenBookQA.
  - Min et al. (2019), hard EM for weakly supervised QA; Min et al. (2023), FactScore.
  - Nakano et al. (2021), WebGPT; Ni et al. (2022), GTR dual encoders; OpenAI (2023), GPT-4 technical report.
  - Ouyang et al. (2022), InstructGPT; Petroni et al. (2021), KILT (start).

### Key terms / numbers
- Topics: attribution, factuality evaluation, instruction following, dense retrievers

## Page 13

[PDF p. 13](../17-asai-2024-self-rag/self-rag.pdf#page=13)

**Sections on this page:** References (continued)

### Summary
- References from Petroni (end) to Wang:
  - Pillutla et al. (2021), MAUVE; Rajbhandari et al. (2020), ZeRO; Ram et al. (2023), in-context retrieval-augmented LMs.
  - Sanh et al. (2022), multitask prompted training (T0); Schick et al. (2023), Toolformer; Schulman et al. (2017), PPO.
  - Shi et al. (2023) on LLMs distracted by irrelevant context; Stelmakh et al. (2022), ASQA; Thorne et al. (2018), FEVER.
  - Touvron et al. (2023), Llama 2; Wang et al. (2023), Open-Instruct ("How far can camels go?").

### Key terms / numbers
- Topics: training infrastructure, RL, distraction by irrelevant context, datasets

## Page 14

[PDF p. 14](../17-asai-2024-self-rag/self-rag.pdf#page=14)

**Sections on this page:** References (end)

### Summary
- Last references: Wei et al. (2022), FLAN; Wu et al. (2023), fine-grained human feedback; Yue et al. (2023), automatic attribution evaluation by LLMs; Zhang et al. (2023), interpretable unified language checking (PubHealth source); Ziegler et al. (2019), fine-tuning LMs from human preferences.
- The rest of the page is blank.

### Key terms / numbers
- Topics: instruction tuning, human feedback, attribution evaluation

## Page 15

[PDF p. 15](../17-asai-2024-self-rag/self-rag.pdf#page=15)

**Sections on this page:** Appendix table of contents

### Summary
- Appendix contents:
  - A Self-RAG Details (p. 16): A.1 Reflection Tokens; A.2 Advantages of Learning-based Methods; A.3 Self-RAG Training (p. 17); A.4 Self-RAG Inference (p. 19).
  - B Experimental Details (p. 19): B.1 More Details of Training; B.2 More Details of Evaluations.
  - C Results (p. 20): C.1 Analysis; C.2 Human Evaluation and C.3 Qualitative Examples (p. 21).
  - D Full List of Instructions and Demonstrations for GPT-4 (p. 21).
- The page numbers listed are the printed page numbers.

### Key terms / numbers
- Appendices A to D

## Page 16

[PDF p. 16](../17-asai-2024-self-rag/self-rag.pdf#page=16)

**Sections on this page:** A Self-RAG Details; A.1 Reflection Tokens; A.2 Advantages of Learning-based Methods (start)

### Summary
- Reflection token definitions. Retrieve, IsRel and IsSup are given per segment; IsUse is given once per output.
  - Retrieve: No means the continuation needs no factual grounding; Yes means retrieval is needed; "continue to use evidence" means the model keeps using the previously retrieved passage over several segments.
  - IsRel: Relevant or Irrelevant.
  - IsSup: attribution, i.e. how much of the output is entailed by the evidence (Menick et al., 2022; Bohnet et al., 2022). Three levels: Fully supported, Partially supported, No support / Contradictory (following Yue et al., 2023; Nakano et al., 2021).
  - IsUse: perceived utility, i.e. whether the response is helpful and informative regardless of whether it is factual (Liu et al., 2023a). This is close to "plausibility" in Menick et al. (2022). Five-point scale.
- GPT-4 data collection: instructions and outputs are separated by "##", with temperature 1 and at most 200 output tokens. Outputs in the wrong format or category are discarded. Collected counts: Retrieve 12,594 (printed as "1,2594"), IsSup 11,181, relevance 19,317, utility 3,831.
- Manual check by the authors on 20 random instances per aspect. Agreement with GPT-4: relevance 95%, retrieval necessity 95%, degree of support 90%, usefulness 80%. Most usefulness disagreements are between 1 and 2 or between 4 and 5. The authors attribute the high agreement to fine-grained absolute scoring instead of pairwise comparison.
- A.2 (start): the prompting-based on-demand retrieval of Jiang et al. (2023) is the alternative. Self-RAG needs multi-aspect fine-grained judgments, which as prompts would need long instructions and few-shot examples and so raise cost and latency.
- In preliminary tests, GPT-3 davinci-003/002 and Llama2-13B-chat, prompted with all instructions combined, often produced wrong output formats or less accurate reflections.

### Key terms / numbers
- GPT-4 labels: Retrieve 12,594; IsSup 11,181; IsRel 19,317; IsUse 3,831
- Human-GPT-4 agreement: IsRel 95%, Retrieve 95%, IsSup 90%, IsUse 80% (20 samples each)

## Page 17

[PDF p. 17](../17-asai-2024-self-rag/self-rag.pdf#page=17)

**Sections on this page:** Table 3 (generator training data); A.2 (end); A.3 Self-RAG Training (Algorithm 2, seed datasets, critic performance start)

### Summary
- Table 3, generator training data (instances / % with Retrieve = Yes):
  - Instruction-following, from Open-Instruct: GPT-4 Alpaca 26,168 / 53.2; Stanford Alpaca 25,153 / 48.0; FLAN-V2 17,817 / 15.8; ShareGPT 13,406 / 76.8; Open Assistant 1 9,464 / 77.1.
  - Knowledge-intensive: Wizard of Wikipedia (KILT) 17,367 / 22.7; Natural Questions (KILT) 15,535 / 87.7; FEVER (KILT) 9,966 / 63.2; OpenBookQA (HF Dataset) 4,699 / 2.3; ARC-Easy (HF Dataset) 2,147 / 11.0; ASQA 3,897 / 91.5.
- A.2 (end): the full method needs token probabilities for reflection tokens. At submission time, ChatGPT and GPT-4 did not expose them, so Self-RAG could not be applied to those models. The Active Retrieval paper has the same limitation.
- Algorithm 2 (training):
  - Critic: initialise C from a pre-trained LM, sample input-output pairs, prompt GPT-4 for reflection tokens, add them to D_critic, and train C with next-token loss.
  - Generator: initialise M from a pre-trained LM, run C on all pairs to predict tokens, add them to D_gen, and train M with next-token loss.
- Seed datasets: the ShareGPT, GPT-4 Alpaca, Alpaca, OpenAssistant and FLAN subsets of Open-Instruct, plus Natural Questions, Wizard of Wikipedia and FEVER from KILT, ASQA, ARC-Easy and OpenBookQA. Total: 145,619 instances.
- The share of instances with Retrieve = Yes varies by dataset. FLAN is low because many of its tasks (grammatical error correction, string manipulation) gain nothing from Wikipedia retrieval.
- Critic performance (start): GPT-4 feedback is split into train, development and test sets to measure how well the critic predicts it.

### Key terms / numbers
- Total generator training instances: 145,619
- % Retrieve = Yes: ASQA 91.5, Natural Questions 87.7, OpenBookQA 2.3
- Reflection-token probabilities required; not available from ChatGPT/GPT-4 APIs at submission

## Page 18

[PDF p. 18](../17-asai-2024-self-rag/self-rag.pdf#page=18)

**Sections on this page:** Figure 4 (critic accuracy); A.3 (end: generator data creation, down-sampling, Algorithm 3)

### Summary
- Figure 4, reward prediction accuracy with GPT-4 labels as ground truth (Retrieve / IsSup / IsRel / IsUse):
  - Llama2-7B critic: 93.8 / 93.5 / 80.2 / 73.5.
  - FLAN-3B critic: 85.6 / 73.1 / 82.0 / 72.1.
- Most aspects are above 80%. Both critics are weaker on IsUse because they confuse scores 5 and 4, where human annotators also disagree.
- Generator data creation (Algorithm 3):
  - Run the critic to predict Retrieve. If No, predict only IsUse.
  - If Yes, retrieve passages using the input and the whole output as the query, then split the output into sentences with spaCy.
  - For each sentence, C predicts whether retrieval is needed, given the input, preceding segments and the initial passage. If yes, the original input plus the t-th segment is used as a new query.
  - For each retrieved passage, C predicts IsRel and IsSup. A passage with IsRel = Relevant and IsSup = Fully or Partially Supported is used as the continuation; ties go to the highest retrieval score. If only Irrelevant or No Support passages exist, one is sampled at random.
- Balancing: 50% of instances without any retrieval tokens are discarded, since datasets such as Alpaca contain many queries that need no retrieval. Instances with IsRel = Irrelevant are up-sampled for QA data, so the model does not learn to always output Relevant and Fully Supported.

### Key terms / numbers
- Llama2-7B critic accuracy: Retrieve 93.8, IsSup 93.5, IsRel 80.2, IsUse 73.5
- FLAN-3B critic accuracy: 85.6, 73.1, 82.0, 72.1
- 50% of no-retrieval instances discarded

## Page 19

[PDF p. 19](../17-asai-2024-self-rag/self-rag.pdf#page=19)

**Sections on this page:** A.3 training examples pointer; A.4 Self-RAG Inference (score formulas, adaptive retrieval); B Experimental Details; B.1 More Details of Training; B.2 More Details of Evaluations (start)

### Summary
- Training examples for M are listed in Table 4 (p. 22).
- Beam-search scores per critique type:
  - s(IsRel) = p(Relevant) / (p(Relevant) + p(Irrelevant)).
  - s(IsSup) = p(Fully)/S + 0.5 × p(Partially)/S, where S is the sum of p over Fully, Partially and No.
  - s(IsUse) = weighted sum over the five scores, with weights {−1, −0.5, 0, 0.5, 1} for IsUse = {1, 2, 3, 4, 5}, divided by S (the sum of p over the five values).
- Adaptive retrieval: retrieval is triggered when p(Retrieve = Yes) / (p(Retrieve = Yes) + p(Retrieve = No)) > δ.
- B.1 training details:
  - Hardware: 4 Nvidia A100 GPUs with 80GB.
  - Optimisation: 3 epochs, batch size 128, peak learning rate 2e-5 with 3% warmup and linear decay.
  - Maximum token length 2,048 (7B) and 1,524 (13B).
  - DeepSpeed stage 3, bfloat16 and FlashAttention.
  - Inference on 1 to 2 Quadro RTX 6000 GPUs with 24GB.
- B.2 retrieval setup:
  - Default: Contriever-MS MARCO, top five documents from the official 2018 English Wikipedia embeddings.
  - PopQA (built from 2022 WikiData) lacks some newer entities in the 2018 dump, so the December 2020 Wikipedia corpus from Izacard et al. (2022b) is used instead.
  - The authors note that off-the-shelf retrievers trained on knowledge-intensive tasks work less well for open-ended generation.
  - Biographies and open-domain QA also get five documents from Google Programmable Search; since it returns only snippets, the Wikipedia introductory paragraphs of the matched entities are used.

### Key terms / numbers
- IsUse weights: −1, −0.5, 0, 0.5, 1
- IsSup Partially counts 0.5
- Training: 3 epochs, batch 128, lr 2e-5, 4 × A100 80GB
- Wikipedia: 2018 dump (default), December 2020 (PopQA)

## Page 20

[PDF p. 20](../17-asai-2024-self-rag/self-rag.pdf#page=20)

**Sections on this page:** B.2 (end: per-dataset settings, task instructions); C Results; C.1 Analysis

### Summary
- Per-dataset settings:
  - Maximum new tokens: 100 for open QA, 50 for PubHealth and ARC-C, 500 per output for FactScore baselines, 200 per segment for Self-RAG.
  - On PubHealth and ARC-C, Self-RAG aggregates scores per answer option and picks the highest.
  - Fact-checking predictions are lower-cased. Multiple-choice outputs are normalised with instruction tweaks and string matching.
  - On ALCE, Llama2-chat produced about 100 tokens on average against about 40 for ChatGPT, which inflated str-em. All baselines are capped at 100 tokens (the ALCE paper used 300), giving baseline outputs of 30 to 60 tokens.
- Task instructions are in Table 5. Open-domain QA gets no explicit instruction.
- Parametric versus retrieved knowledge (TriviaQA and PopQA): for correctly answered queries, the authors check whether the gold answer is a substring of the retrieved passage. Share of correct answers not found in the passages: Alpaca 30B 20% (as printed; the models listed are Alpaca 7B and 13B), Llama2-chat 13B 18%, Alpaca 15%, Self-RAG 2%. When passages are irrelevant, Self-RAG emits IsRel = Irrelevant, while the instruction-tuned models keep producing plausible answers.
- Training data size: Self-RAG 7B is trained on random subsets of 5k, 10k, 20k and 50k from the 150k pairs and compared with the full model on PopQA, PubHealth and ASQA citation precision (Figures 5a–5c). More data usually helps, with larger gains on PopQA and ASQA. Llama2-FT 7B shows no comparable gain from 50k to 150k.
- Reflection token prediction: the critic's agreement with GPT-4 on a validation set (the text calls it Table 5d; it is Figure 5d) is above 80% on most aspects and lower on IsUse because of confusion between 5 and 4.

### Key terms / numbers
- Correct answers not in retrieved evidence: Self-RAG 2%, Llama2-chat 13B 18%, Alpaca 15%, Alpaca "30B" 20%
- Training subsets: 5k, 10k, 20k, 50k, 150k
- ALCE generation cap: 100 tokens (ALCE paper: 300)

## Page 21

[PDF p. 21](../17-asai-2024-self-rag/self-rag.pdf#page=21)

**Sections on this page:** Figure 5 (training scale, reflection accuracy); C.2 Human Evaluation; C.3 Qualitative Examples; D Full List of Instructions and Demonstrations for GPT-4

### Summary
- Figure 5a–5c plot performance against the number of training examples (0 to 150k) for PopQA, PubHealth and ASQA citation precision. Check the plotted values against the PDF before citing them. Figure 5d gives critic reflection prediction accuracy: Retrieve 93.8, IsSup 93.5, IsRel 80.2, IsUse 73.5.
- C.2 human evaluation: 50 samples each from PopQA and Bio. Annotators rate S&P (Menick et al., 2022): plausible (a reasonable, on-topic response) and supported (the evidence is enough to verify the answer). Instances where Self-RAG predicts irrelevant or no support are excluded from S&P.
- Annotators also judge whether the predicted IsRel and IsSup tokens match their own reading. They find answers often plausible and supported, with higher S&P on short-form PopQA, and IsRel and IsSup mostly aligned with their assessments. No numeric scores are given on this page; examples are in Table 6.
- C.3 qualitative examples (Table 7, Self-RAG 13B):
  - An ASQA answer on Constantine making Sunday a day of rest (AD 321), with two supporting citations.
  - A biography in which the model marks IsSup = Contradictory because the output says the person has been CEO since 2010 while the passage says he stepped down in 2015.
  - A mostly correct output marked Partially Supported because song names were not in the passage.
- Appendix D lists the GPT-4 prompts:
  - Table 8: initial Retrieve.
  - Table 9: three-way Retrieve given preceding sentences and passages (one demonstration because of length).
  - Table 10: IsRel.
  - Table 11: IsSup (the text says "IsRel" again).
  - Table 12: five-way IsUse.

### Key terms / numbers
- Human evaluation: 50 samples each from PopQA and Bio
- S&P = supported and plausible (Menick et al., 2022)

## Page 22

[PDF p. 22](../17-asai-2024-self-rag/self-rag.pdf#page=22)

**Sections on this page:** Table 4 (training examples)

### Summary
- Table 4 lists five augmented training examples with their source datasets.
  - "Identify the two types of computer memory" (GPT-4 Alpaca): two retrievals; the first segment is Relevant and Fully Supported, the second Relevant and Partially Supported; IsUse 5.
  - "Give an example of a situation where you have to delegate tasks" (GPT-4 Alpaca): mixes Retrieve = No and Retrieve = Yes segments. One passage (on joint application design) is marked Irrelevant; IsUse 5.
  - A poem on "The sun is setting" (Stanford Alpaca): Retrieve = No for every segment; IsUse 5.
  - "When did walking dead season 7 come out" (Natural Questions): one passage, Relevant, answer "October 23, 2016", Fully Supported, IsUse 5.
  - A Wizard of Wikipedia dialogue about German shepherds: Relevant passage, Partially Supported, IsUse 2.
- The examples show the token layout: [Retrieve=...], <p>passage<p>, [IsRel=...], segment text, [IsSup=...], and a final [IsUse=...].

### Key terms / numbers
- 5 training examples from GPT-4 Alpaca, Stanford Alpaca, NQ and Wizard of Wikipedia

## Page 23

[PDF p. 23](../17-asai-2024-self-rag/self-rag.pdf#page=23)

**Sections on this page:** Table 5 (zero-shot evaluation instructions)

### Summary
- Table 5 lists the zero-shot instructions:
  - ARC-C: choose among A, B, C, D and answer with the capital letter only.
  - PubHealth: say "true" or "false", lower-case, no period.
  - Bio generation: "Tell me a bio about [Person Name]".
  - ASQA (baseline): the ALCE-style instruction to answer accurately and concisely using only the provided search results, which may be irrelevant. It requires citing every factual claim as [1][2][3], with one to three documents per sentence and a minimum sufficient subset.
  - ASQA (Self-RAG): answer the question; if it is ambiguous with several correct answers, give a long-form answer that includes all of them.
- Open-domain QA uses the original question with no task-specific instruction.

### Key terms / numbers
- ASQA baselines: 1 to 3 citations per sentence
- Separate ASQA instructions for baselines and Self-RAG

## Page 24

[PDF p. 24](../17-asai-2024-self-rag/self-rag.pdf#page=24)

**Sections on this page:** Table 6 (human evaluation examples)

### Summary
- Table 6 gives four human evaluation examples with S&P judgments and the correctness of IsRel and IsSup:
  - PopQA "What genre is A Question and Answer Guide to Astronomy?": answer "Astronomy and Cosmology" is supported and plausible; IsRel and IsSup are both correct.
  - PopQA "Who is the author of The Lie?": the model answers Sam Harris from a passage about a different book ("Lying"). The answer is plausible but not supported, and both IsRel = Relevant and IsSup = Fully Supported are wrong.
  - Bio of Ronaldinho: plausible and fully supported; both tokens are correct. Retrieve = Continue is used for later segments.
  - Bio of Sergei Bodrov: only partially supported, because the passage does not mention birth in Moscow or the Russian Guild of Film Producers. IsRel and IsSup for the first sentence are correct.

### Key terms / numbers
- One of four examples has both IsRel and IsSup wrong (similar-title book)

## Page 25

[PDF p. 25](../17-asai-2024-self-rag/self-rag.pdf#page=25)

**Sections on this page:** Table 7 (output examples)

### Summary
- Table 7 shows three Self-RAG outputs with their references:
  - ASQA "When did sunday became the seventh day of the week": two Relevant, Fully Supported segments citing Constantine's decree of 321 AD (Reference [1]) and the official adoption of Sunday as a day of rest (Reference [2]); IsUse 5.
  - Bio of Rory Tapner: the sentence saying he has been CEO of Coutts since 2010 is marked IsSup = Contradictory, since Reference [1] says he stepped down in February 2015. The birth date sentence (30 September 1959) is Fully Supported.
  - Bio of G. Venugopal (top-ranked output): the sentence on singing over 300 songs in Malayalam, Tamil and Hindi films is Partially Supported, and the birth date (10 December 1960) is Fully Supported.

### Key terms / numbers
- IsSup = Contradictory example: CEO tenure 2010 vs stepping down in 2015

## Page 26

[PDF p. 26](../17-asai-2024-self-rag/self-rag.pdf#page=26)

**Sections on this page:** Table 8 (GPT-4 prompt for Retrieve, input only)

### Summary
- Table 8 is the GPT-4 prompt for the initial Retrieve decision. The instruction asks whether external documents from the web (for example Wikipedia) would help produce a better response; GPT-4 answers [Yes] or [No] with an explanation.
- Seven demonstrations:
  - [Yes]: three tips for staying healthy; capital of France (retrieval can still help for a widely known fact); cellular respiration in plants.
  - [No]: a difficult personal decision; a third-person short story; area of a circle with radius 4; reordering words into a grammatical sentence.

### Key terms / numbers
- 7 demonstrations: 3 Yes, 4 No

## Page 27

[PDF p. 27](../17-asai-2024-self-rag/self-rag.pdf#page=27)

**Sections on this page:** Table 9 (GPT-4 prompt for Retrieve, with preceding text and evidence)

### Summary
- Table 9 is the GPT-4 prompt for Retrieve when preceding sentences and a retrieved passage are available. Three outcomes:
  - [Continue to Use Evidence]: the output sentence can be verified from the evidence alone.
  - [No Retrieval]: the sentence needs no factual verification (subjective or common sense).
  - [Retrieval]: more information is needed.
- One demonstration on word embeddings in NLP. The output sentence lists applications (sentiment analysis, text classification and others), but the evidence only defines word embeddings, so the rating is [Retrieval].

### Key terms / numbers
- 3 outcomes; 1 demonstration

## Page 28

[PDF p. 28](../17-asai-2024-self-rag/self-rag.pdf#page=28)

**Sections on this page:** Table 10 (GPT-4 prompt for IsRel)

### Summary
- Table 10 is the GPT-4 prompt for IsRel: decide whether the evidence is relevant to the instruction and preceding context and gives useful information for the task; answer [Relevant] or [Irrelevant].
- Two demonstrations:
  - A multiple-choice question on what Earth's rotation causes. The evidence describes the day-night cycle (option A), so it is [Relevant].
  - "age to run for US House of Representatives". The evidence gives the age requirement for the US Senate, so it is [Irrelevant].

### Key terms / numbers
- 2 demonstrations: 1 Relevant, 1 Irrelevant

## Page 29

[PDF p. 29](../17-asai-2024-self-rag/self-rag.pdf#page=29)

**Sections on this page:** Table 11 (GPT-4 prompt for IsSup)

### Summary
- Table 11 is the GPT-4 prompt for IsSup, with a three-level entailment scale:
  - [Fully supported]: all information in the output is supported by or extracted from the evidence; only when output and evidence are almost identical.
  - [Partially supported]: some support, but major information in the output is missing from the evidence (for example, only one of two asked-about concepts is covered).
  - [No support / Contradictory]: the output ignores, is unrelated to, or contradicts the evidence, including when the evidence is irrelevant.
- GPT-4 is told not to use outside knowledge and to judge only support, not instruction following.
- One demonstration on word embeddings. The evidence lists syntactic parsing, sentiment analysis, next-token prediction and analogy detection, so the output listing applications is rated [Fully supported].

### Key terms / numbers
- 3-level support scale
- 1 demonstration

## Page 30

[PDF p. 30](../17-asai-2024-self-rag/self-rag.pdf#page=30)

**Sections on this page:** Table 12 (GPT-4 prompt for IsUse)

### Summary
- Table 12 is the GPT-4 prompt for IsUse ("perceived utility", 1 lowest to 5 highest):
  - 5: complete, highly detailed and informative.
  - 4: mostly fulfils the need, with minor possible improvements.
  - 3: acceptable, but needs major additions.
  - 2: addresses the main request but is incomplete or not relevant.
  - 1: barely on-topic or irrelevant.
- Two demonstrations:
  - "Who is the current prime minister of the UK as of 2023?" answered with "Boris Johnson was the prime minister of the UK from 2019 - 2022." The statement is factually correct but does not answer the 2023 question, so utility is 2.
  - Ten Tokyo attractions with descriptions, answered with seven names and no descriptions: utility 3.

### Key terms / numbers
- IsUse scale: 1 to 5
- Demonstration utilities: 2 and 3
