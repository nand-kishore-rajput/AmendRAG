# 20. Automatic legislative text consolidation: summary by page

Paper: [consolidation.pdf](../20-etcheverry-2024-consolidation/consolidation.pdf) (10 pages) · Entry: [entry.md](../20-etcheverry-2024-consolidation/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../20-etcheverry-2024-consolidation/consolidation.pdf#page=1)): Title and authors; Abstract; 1 Introduction (start, Example 1)
- [Page 2](#page-2) ([PDF p. 2](../20-etcheverry-2024-consolidation/consolidation.pdf#page=2)): Example 2; Figure 1; 1 Introduction (end); 2 Related works; 2.1 Information extraction approaches; 2.2 Generative approaches (start)
- [Page 3](#page-3) ([PDF p. 3](../20-etcheverry-2024-consolidation/consolidation.pdf#page=3)): 2.2 Generative approaches (continued: Instruction tuning, Finetuning); 3 Dataset (Figure 2)
- [Page 4](#page-4) ([PDF p. 4](../20-etcheverry-2024-consolidation/consolidation.pdf#page=4)): 3 Dataset (end, Example 3); 4 Approaches & developped methods; 4.1 Baseline: span extraction through question answering (Labeling and input format, Example 4)
- [Page 5](#page-5) ([PDF p. 5](../20-etcheverry-2024-consolidation/consolidation.pdf#page=5)): 4.1 (end: Test set and metrics); 4.2 Text generation; 4.2.1 Fune-tuning & Instruction tuning (Example 5); 4.2.2 Training on the modified article only (start)
- [Page 6](#page-6) ([PDF p. 6](../20-etcheverry-2024-consolidation/consolidation.pdf#page=6)): 4.2.2 (end, Table 1); 4.2.3 Influence of cleaning the dataset (Table 2); 4.2.4 Influence of the size of the low rank matrix (Table 3); 4.2.5 Influence of the size of the PLLM (start)
- [Page 7](#page-7) ([PDF p. 7](../20-etcheverry-2024-consolidation/consolidation.pdf#page=7)): Table 4; 4.3 Comparing all methods (Table 5); 5 Application on a bill; 5.1 Pipeline (5.1.1 Section splitter, 5.1.2 Entity recognition, 5.1.3 Our consolidation algorithm); 5.2 Results (start)
- [Page 8](#page-8) ([PDF p. 8](../20-etcheverry-2024-consolidation/consolidation.pdf#page=8)): Figure 3; Figure 4; 5.2 Results (continued, Table 6); 6 Conclusion (start)
- [Page 9](#page-9) ([PDF p. 9](../20-etcheverry-2024-consolidation/consolidation.pdf#page=9)): Figure 5; 6 Conclusion (end); References (start)
- [Page 10](#page-10) ([PDF p. 10](../20-etcheverry-2024-consolidation/consolidation.pdf#page=10)): References (end)

## Page 1

[PDF p. 1](../20-etcheverry-2024-consolidation/consolidation.pdf#page=1)

**Sections on this page:** Title and authors; Abstract; 1 Introduction (start, Example 1)

### Summary
- Title: "Algorithm for Automatic Legislative Text Consolidation", by Matias Etcheverry (Doctrine; Ecole Nationale Supérieure Paris-Saclay), Thibaud Real and Pauline Chavallard (both Doctrine). Proceedings of the Natural Legal Language Processing Workshop 2024, pages 166–175, 16 November 2024, ACL.
- Abstract: the authors apply amendments to legislative texts with a light, quantized generative model fine-tuned with LoRA. They state that this is, to their knowledge, the first use of generative models for legislative text consolidation. The dataset is public on HuggingFace (footnote 1). A fully automated consolidation pipeline runs in a few hours, with a success rate of more than 63% on a difficult bill.
- Introduction: every year the French *Projet de Loi Finance* (PLF, "finance bill") brings many changes to the General Tax Code (484 in 2024). Consolidation is defined as combining the changes in a `modification section` of the PLF with an `existing article` to produce a `modified article`.
- Example 1 is a toy consolidation. Existing article "Paris is the capital of France." Modification section: "I.- Replace the word « is » with « has been »" and "II.- Add « since the late 10th century » at the end of the sentence". Modified article: "Paris has been the capital of France since the late 10th century."
- Footnote 3: all examples in the paper are translated from French into English.
- Conventions of Figure 1:
  - A bill has several articles. Footnote 4 says a French article corresponds to a section of a bill in common-law countries.
  - An article has several sections. A section is a group of paragraphs that change one target article.
  - A section makes one change or several. In Example 2, section A.- makes one change and section B.- makes four.
- Three modification types are defined. A deletion removes a word, sentence or paragraph. An addition inserts one. A substitution replaces one with another. Example 2 has one addition and four substitutions.

### Key terms / numbers
- PLF: *Projet de Loi Finance* (finance bill)
- 484 changes to the General Tax Code in the 2024 PLF
- Triplet roles: existing article, modification section, modified article
- Modification types: deletion, addition, substitution
- Abstract claim: more than 63% success on a difficult bill

## Page 2

[PDF p. 2](../20-etcheverry-2024-consolidation/consolidation.pdf#page=2)

**Sections on this page:** Example 2; Figure 1; 1 Introduction (end); 2 Related works; 2.1 Information extraction approaches; 2.2 Generative approaches (start)

### Summary
- Example 2 is an extract of article 79 of the 2024 PLF, translated into English:
  - Section A.- adds the words « , as it stood prior to Finance Act 2023-1322 of 29 December 2023 for 2024 » to the first sentence of the second paragraph of 1 of II of Article 1586 ter.
  - Section B.- amends Article 1586 quater with four rate substitutions: 0.125% to 0.094%, 0.094% to 0.063%, 0.225% to 0.169% and 0.113% to 0.056%.
- Figure 1 shows the general structure of the PLF with colour-coded boxes for article, modification section and single modification. In the illustration, Article 1 has two modification sections. The first, on Article 92 of the General Tax Code, replaces the year « 2024 » by « 2025 » and the rate « 0.92% » by « 0.78% ». The second, on Article 93, replaces the rate « 3.98% » by « 4.98% ». Articles 2 and 3 are placeholders.
- The introduction ends with the stated use: faster updates of legal documents after enactment, and possibly before it.
- 2.1 Information extraction approaches:
  - Modification sections follow a consistent lexical structure. Arnold-Moore (1995, 1997) and Mazzei et al. (2009) use this regularity to extract amendments into a structured tree.
  - Information extraction methods divide into tagging-based ones (token-based or span-based classification) and generative ones that produce relation triplets.
  - Shi and Lin (2019) adapt BERT for question answering. Josifoski et al. (2022) generate triplets with GenIE, a BART-based model.
  - Text-editing models: LaserTagger (Malmi et al., 2019) tags tokens with KEEP, DELETE, SWAP or PRONOMINALIZE. Mallinson et al. (2020) use two stages, a tagging model followed by a model that reorders the tagged tokens.
- 2.2 Generative approaches (start): Raffel et al. (2019) recast extraction, classification and editing tasks as text generation. Chung et al. (2022) fine-tune such models on a broad set of human instructions.

### Key terms / numbers
- Example 2: article 79 of the 2024 PLF, targets Articles 1586 ter and 1586 quater of the General Tax Code
- Figure 1 levels: article, modification section, single modification
- Tagging-based vs generative information extraction

## Page 3

[PDF p. 3](../20-etcheverry-2024-consolidation/consolidation.pdf#page=3)

**Sections on this page:** 2.2 Generative approaches (continued: Instruction tuning, Finetuning); 3 Dataset (Figure 2)

### Summary
- Instruction tuning: the authors cite Brown et al. (2020) and Wei et al. (2022) for fine-tuning a model to a specific task. They use instruction tuning so that the pretrained large language model (PLLM) consolidates the given legal text in all cases.
- Finetuning (parameter-efficient methods):
  - He et al. (2022): parameter-efficient methods lag behind full fine-tuning on high-resource, hard tasks but often work on simple tasks. The authors place consolidation among the simple tasks. These methods allow training on low-cost GPUs.
  - Prompt tuning concatenates the input embeddings with a trainable tensor. It matches full fine-tuning while training only 0.1% of the parameters (Li and Liang, 2021; Liu et al., 2021).
  - Adapter methods insert fully connected layers into transformer blocks (Houlsby et al., 2019). They perform like prompt tuning with slightly more parameters. He et al. (2022) describe adapter tuning as prompt tuning in series.
  - LoRA (Hu et al., 2021) adds low-rank matrices to selected weight matrices of the PLLM. Combined with quantization, it allows fine-tuning of many PLLMs (Dettmers et al., 2023).
- 3 Dataset:
  - Each sample is a triplet (existing article, modification section, modified article). The scope is national consolidation, where laws, decrees and regulations revise existing rules.
  - Figure 2 is a bar chart of the number of modification sections published per year in France, by emission date of the modifying article, from 1937 to 2023. Counts stay low until about the 1970s, rise steeply after the 1990s and peak near 25,000 per year in the late 2010s.
  - In 2022, 17,487 modifying texts came from 2,512 laws.
  - The authors "create a dataset of 5000 triplets" and keep only existing articles modified once, so that no article is changed by two modification sections at the same time.
  - The links between the three texts of a triplet are public on the Légifrance platform. The final dataset has 3,124 triplets.

### Key terms / numbers
- Prompt tuning: about 0.1% of parameters trained
- 2022: 17,487 modifying texts from 2,512 laws
- 5,000 triplets created; 3,124 triplets in the final dataset
- Filter: existing article modified only once
- Source of triplet links: Légifrance

## Page 4

[PDF p. 4](../20-etcheverry-2024-consolidation/consolidation.pdf#page=4)

**Sections on this page:** 3 Dataset (end, Example 3); 4 Approaches & developped methods; 4.1 Baseline: span extraction through question answering (Labeling and input format, Example 4)

### Summary
- Example 3 is a full dataset sample. Existing article (Article 10): "Appointments are made each year in the last week of August. The general meeting of the order meets at the courthouse." Modification section (Article 5): 1° replaces « in the last week of August » by « during the month of December », and 2° deletes the second sentence. Modified article: "Appointments are made each year during the month of December."
- Section 4 sets out two methods: a span extraction baseline, and fine-tuning of a pretrained language model.
- 4.1 Baseline, following Shi and Lin (2019):
  - Two question-answering models are used. The first extracts the span to insert from the modification section. The second finds the span in the existing article to delete. The span found by the second model is overwritten with the span from the first.
  - Both use CamemBERT with a span classification head, a linear layer over the hidden states that outputs span start and span end logits. The model has 110M parameters.
  - Training settings: batch size 16, Adam learning rate 2 × 10^-5, 15 epochs.
- Labeling and input format: in Example 4, red spans (from the existing article) are overwritten by green spans (from the modification section). An addition is handled as the substitution of an empty span. A [NL] (new line) token is inserted before every paragraph and at the end of each text, because consolidation instructions often refer to paragraphs.
- Example 4 shows a substitution. The modification section replaces the second paragraph of Article 1 of an Order of 4 May 2007 with "Assistant to the Deputy Director of Real Estate Operations." The red span in the existing article is the old paragraph, which starts "Charged with the duties of Deputy Director of Real Estate Operations".
- The page ends as the input format begins: the existing article and the modification section are concatenated.

### Key terms / numbers
- CamemBERT span classification, 110M parameters
- Batch 16, learning rate 2 × 10^-5, 15 epochs
- [NL] token marks paragraph boundaries
- Two models: span to insert (first) and span to overwrite (second)

## Page 5

[PDF p. 5](../20-etcheverry-2024-consolidation/consolidation.pdf#page=5)

**Sections on this page:** 4.1 (end: Test set and metrics); 4.2 Text generation; 4.2.1 Fune-tuning & Instruction tuning (Example 5); 4.2.2 Training on the modified article only (start)

### Summary
- Input format, continued: the two texts are joined with a [SEP] token. The modification section is the "Question" and the existing article is the "Paragraph".
- Test set and metrics: the test set has 302 triplets. After span prediction, the consolidated text is rebuilt. The metric is word error, taken from speech-to-text evaluation: the number of word errors in the predicted consolidated text against the expected text.
- 4.2 Text generation: generative models predict the consolidated text directly. The authors argue that span extraction can give linguistically nonsensical output when a span is wrong, while generated text stays grammatical.
- 4.2.1 Fine-tuning and instruction tuning:
  - LoRA is used (citing Dettmers et al., 2023). Prompt tuning was not chosen because it suits datasets with many instruction types, and this work has one task.
  - LoRA is applied to the query, key and value projection layers, about 3% of the original model's parameters.
  - Prompt format (Example 5): "### Instruction:" holds the modification section, "### Input:" the existing article and "### Response:" the modified article. At inference the Response field is empty and the model generates it.
  - Base model: OpenLLaMA, an open replication of LLaMA with a less restrictive licence and the same pretraining, in sizes from 3 to 13 billion parameters. Training uses Nvidia T4 (16GB) or A10G (24GB) GPUs depending on model size.
  - Fixed settings in all runs: learning rate 3 × 10^-4, LoRA dropout 5%, 4-bit quantization, only prompts under 1,024 tokens, micro batch size 4, gradient checkpointing every 128 samples, 2 epochs.
- 4.2.2 Training on the modified article only (start): two models receive the same full prompt. One is trained to predict the whole prompt (Instruction, Input and Response), the other only the Response field. One hypothesis is that predicting the whole prompt teaches legislative semantics. The other is that predicting only the Response removes constraints. Both models are OpenLLaMA with 3 billion parameters (continued on p. 6).

### Key terms / numbers
- Test set: 302 triplets
- Metric: word error
- LoRA on query, key and value projections, about 3% of parameters
- Learning rate 3 × 10^-4, dropout 5%, 4-bit, prompts under 1,024 tokens, micro batch 4, 2 epochs
- OpenLLaMA 3b to 13b; T4 16GB or A10G 24GB GPUs

## Page 6

[PDF p. 6](../20-etcheverry-2024-consolidation/consolidation.pdf#page=6)

**Sections on this page:** 4.2.2 (end, Table 1); 4.2.3 Influence of cleaning the dataset (Table 2); 4.2.4 Influence of the size of the low rank matrix (Table 3); 4.2.5 Influence of the size of the PLLM (start)

### Summary
- Table 1 (OpenLLaMA 3b, average / median word error): trained on the whole prompt 18.6 / 10.5; trained on the modified article only 17.0 / 7.0. The text reports this as a +9.4% improvement for Response-only training.
- 4.2.3 Influence of cleaning the dataset: two OpenLLaMA 3b models are trained on the full open dataset and on a cleaned version. The cleaned version drops every case with no modification or with tables and has 1,784 triplets.
- Table 2 (average / median word error): full dataset 17.0 / 7.0; curated dataset 12.0 / 4.0. The authors conclude that the smaller, cleaner dataset gives better results than the larger one.
- 4.2.4 Influence of the rank of the LoRA matrices:
  - LoRA has two hyperparameters, the rank r and the multiplier alpha. Alpha acts as a learning rate for the added matrices and has little effect once it is high enough. It is set to 2r.
  - A small r means limited adaptation. A large r is close to retraining from scratch.
  - Table 3 (average / median word error): r = 16 gives 12.0 / 4.0; r = 64 gives 11.7 / 4.0. The higher-rank model trains faster but converges to a similar value.
- 4.2.5 Influence of PLLM size: OpenLLaMA 3b, 7b and 13b are trained on the curated dataset with a large r, and compared with a 13b model already fine-tuned on an instruction dataset. Results are in Table 4 (p. 7).
  - The 3b model has a lower average error than the 7b model but a higher median error. The authors explain this by the 7b model's larger generative capacity: on hard cases it "hallucinates" interpretations, while the 3b model tends to return the unconsolidated existing article.
  - The effect disappears with the 13b model. The instruction pre-fine-tuned 13b model is better again.

### Key terms / numbers
- Table 1: whole prompt 18.6 / 10.5; modified article only 17.0 / 7.0
- Curated dataset: 1,784 triplets (no-change and table cases removed)
- Table 2: full 17.0 / 7.0; curated 12.0 / 4.0
- Table 3: r = 16 12.0 / 4.0; r = 64 11.7 / 4.0; alpha = 2r

## Page 7

[PDF p. 7](../20-etcheverry-2024-consolidation/consolidation.pdf#page=7)

**Sections on this page:** Table 4; 4.3 Comparing all methods (Table 5); 5 Application on a bill; 5.1 Pipeline (5.1.1 Section splitter, 5.1.2 Entity recognition, 5.1.3 Our consolidation algorithm); 5.2 Results (start)

### Summary
- Table 4 (average / median word error by model size): 3b 10.0 / 2.0; 7b 13.5 / 0.5; 13b 6.07 / 0; 13b pre-finetuned 5.09 / 0.
- 4.3 Comparing all methods:
  - The models could not be told apart well on the first test set, so a second, harder test set is built from the provisions of the previous year's PLF.
  - GPT-3.5 and GPT-4 are added for comparison.
- Table 5 gives prompt size and average word error, with the 95% CI in parentheses:
  - Span extraction: prompt size 512, error 36.2 (31.4). This value covers single modifications only.
  - OpenLLaMA 3b: 1,024, 65.5 (29.2).
  - OpenLLaMA 13b: 1,024, 20.7 (7.79).
  - GPT-3.5-turbo-0613: 4k, 44.8 (27.5).
  - GPT-4-0613: 8k, 9.41 (3.58).
- The generative models do best overall, but some outputs are aberrant: hallucinated or overly long texts with large word errors. Figure 3 (p. 8) gives the error distributions by model and modification type. GPT-4 is best, and the best fine-tuned model (OpenLLaMA 13b) falls between GPT-3.5 and GPT-4.
- 5 Application on a bill: the authors consolidated the *Projet de Loi de Finance 2024* live from September to December 2023. The bill was proposed on 26 September 2023 with 60 articles and promulgated on 29 December 2023 with 264 articles.
- 5.1 Pipeline (Figure 4), running for the four months of the bill's passage. Pre-processing has three steps:
  - 5.1.1 Section splitter: regular expressions use the hierarchical structure of each bill article to split it into sections, since one bill article can change many laws.
  - 5.1.2 Entity recognition: an existing fine-tuned entity recognition model identifies the law articles each section targets, and their text is retrieved.
  - 5.1.3 The best model generates the consolidated text.
- 5.2 Results (start):
  - As of 16 December 2023 the bill had 271 articles. Splitting gave 1,399 simple modifications to 606 law articles.
  - Two human verification steps (hand icons in Figure 4) check the output; they are not labelling steps.
  - Law article detection with the existing entity recognition component had an 82.0% success rate.

### Key terms / numbers
- Table 4: 3b 10.0 / 2.0; 7b 13.5 / 0.5; 13b 6.07 / 0; 13b pre-finetuned 5.09 / 0
- Table 5: span extraction 36.2 (single modifications only); OpenLLaMA 3b 65.5; OpenLLaMA 13b 20.7; GPT-3.5 44.8; GPT-4 9.41
- PLF 2024: 60 articles proposed (26 Sep 2023), 264 promulgated (29 Dec 2023), 271 on 16 Dec 2023
- 1,399 simple modifications to 606 law articles
- Article detection success: 82.0%

## Page 8

[PDF p. 8](../20-etcheverry-2024-consolidation/consolidation.pdf#page=8)

**Sections on this page:** Figure 3; Figure 4; 5.2 Results (continued, Table 6); 6 Conclusion (start)

### Summary
- Figure 3 has three panels of horizontal box plots of word error, one each for substitution, addition and deletion. The rows are span extraction, OpenLLaMA 3b, OpenLLaMA 13b, GPT-3.5 and GPT-4. The axis labels and individual values are small; check the values against the PDF before citing them. In all three panels the GPT-4 boxes sit closest to zero and the span extraction boxes are among the widest.
- Figure 4 shows the full pipeline. (1) A section splitter turns a *Projet de Loi de Finance* article into sections. (2) Entity recognition detects the impacted article and retrieves its text, while a modification splitter yields single modifications. (3) The consolidation algorithm outputs the modified impacted article. Hand icons mark human checks after impacted article retrieval and after the modified article.
- 5.2 Results, continued:
  - The bill was consolidated with both GPT-4 and OpenLLaMA 13b. The GPT-4 predictions were then reviewed and corrected by hand to make a third set, used as the human annotation.
  - Before comparison, special characters (accents, commas, line breaks) were removed from prediction and annotation.
  - Consolidation is impossible in two cases: tables and over-long prompts.
- Table 6:
  - OpenLLaMA 13b ("our model"): 49.8% of cases possible, 63.2% correct among those.
  - GPT-4-0613: 91.3% possible, 61.4% correct.
  - OpenLLaMA 13b is limited by its context size. GPT-4 fails on 8.7% of cases, all with tables.
  - The authors note that their model's higher correctness rate comes from far fewer samples with much shorter prompts.
- On the subset OpenLLaMA 13b can handle (Figure 5, p. 9), GPT-4 is correct in 73.6% of cases. GPT-4 prompts are slightly longer because they include few-shot examples. OpenLLaMA 13b peaks for full prompt lengths below 1,000 tokens and declines on longer prompts. GPT-4 stays stable across prompt lengths.
- 6 Conclusion (start): dataset quality and pretrained model size had the largest effect on consolidation performance. GPT-4 performed very well, but the authors prefer an open-source model because legal data is sensitive. The live run on the bill worked, with occasional nonsensical generated consolidations.

### Key terms / numbers
- Table 6: OpenLLaMA 13b 49.8% possible / 63.2% correct; GPT-4 91.3% possible / 61.4% correct
- GPT-4 failures: 8.7% of cases, all with tables
- GPT-4 on the OpenLLaMA-feasible subset: 73.6% correct
- OpenLLaMA 13b best below about 1,000 tokens full prompt length

## Page 9

[PDF p. 9](../20-etcheverry-2024-consolidation/consolidation.pdf#page=9)

**Sections on this page:** Figure 5; 6 Conclusion (end); References (start)

### Summary
- Figure 5 plots correctness rate against full prompt length (Input, Instruction and generated Response), in two panels: OpenLLaMA 13b (top) and GPT-4 (bottom). Both use the same samples, the 49.8% of the PLF that OpenLLaMA 13b can process. Each dot is one sample, marked correct or incorrect. The curve at length i is the correctness rate over samples shorter than i. The top curve peaks early and then drifts down. The bottom curve rises and then levels off. Check the exact values against the PDF before citing them.
- Conclusion, end: future work covers newer commercially licensed models with larger context windows, such as LLaMA 3.1, which would allow more samples to be consolidated. It also covers new fine-tuning methods such as Mixture of LoRA Experts, which fine-tunes each expert in a Mixture of Experts.
- References (start), alphabetical:
  - Amendment processing: Arnold-Moore (1995, ICAIL, automatic processing of amendments; 1997, automatic generation of amendment legislation).
  - Language models and instruction tuning: Brown et al. (2020, GPT-3 few-shot learners); Chung et al. (2022, instruction-finetuned scaling).
  - Parameter-efficient fine-tuning: Dettmers et al. (2023, QLoRA); He et al. (2022, unified view of parameter-efficient transfer learning); Houlsby et al. (2019, adapters); Hu et al. (2021, LoRA); Li and Liang (2021, prefix-tuning); Liu et al. (2021, "GPT understands, too").
  - Generative information extraction: Josifoski et al. (2022, GenIE).
  - Text editing by tagging: Mallinson et al. (2020, Felix); Malmi et al. (2019, LaserTagger: "Encode, tag, realize").

### Key terms / numbers
- Figure 5 sample set: 49.8% of the PLF consolidation cases
- Future work: LLaMA 3.1, Mixture of LoRA Experts

## Page 10

[PDF p. 10](../20-etcheverry-2024-consolidation/consolidation.pdf#page=10)

**Sections on this page:** References (end)

### Summary
- The reference list ends with four entries:
  - Mazzei, Radicioni and Brighi (2009): NLP-based extraction of the semantics of modificatory provisions.
  - Raffel et al. (2019): T5, the unified text-to-text transformer.
  - Shi and Lin (2019): simple BERT models for relation extraction and semantic role labelling.
  - Wei et al. (2022): finetuned language models are zero-shot learners (FLAN).
- The rest of the page is blank.

### Key terms / numbers
- 17 references in total
