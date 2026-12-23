# 15. ReAct: Synergizing Reasoning and Acting: summary by page

Paper: [react.pdf](../15-yao-2023-react/react.pdf) (33 pages) · Entry: [entry.md](../15-yao-2023-react/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../15-yao-2023-react/react.pdf#page=1)): Title and authors; Abstract; 1 Introduction (start)
- [Page 2](#page-2) ([PDF p. 2](../15-yao-2023-react/react.pdf#page=2)): Figure 1 (HotpotQA and ALFWorld examples); 1 Introduction (continued)
- [Page 3](#page-3) ([PDF p. 3](../15-yao-2023-react/react.pdf#page=3)): 1 Introduction (end: benchmarks, contributions); 2 ReAct: Synergizing Reasoning + Acting (start)
- [Page 4](#page-4) ([PDF p. 4](../15-yao-2023-react/react.pdf#page=4)): 2 (end: properties A–D); 3 Knowledge-Intensive Reasoning Tasks; 3.1 Setup; 3.2 Methods (start)
- [Page 5](#page-5) ([PDF p. 5](../15-yao-2023-react/react.pdf#page=5)): Table 1; Figure 2; 3.2 Methods (baselines, combining internal and external knowledge, finetuning); 3.3 Results and Observations (start)
- [Page 6](#page-6) ([PDF p. 6](../15-yao-2023-react/react.pdf#page=6)): Table 2 (success and failure modes); 3.3 (ReAct vs. CoT, ReAct + CoT-SC, finetuning)
- [Page 7](#page-7) ([PDF p. 7](../15-yao-2023-react/react.pdf#page=7)): Figure 3 (scaling); 4 Decision Making Tasks (ALFWorld and WebShop setup)
- [Page 8](#page-8) ([PDF p. 8](../15-yao-2023-react/react.pdf#page=8)): Table 3 (ALFWorld); Table 4 (WebShop); 4 (Results; internal reasoning vs. external feedback)
- [Page 9](#page-9) ([PDF p. 9](../15-yao-2023-react/react.pdf#page=9)): 5 Related Work; 6 Conclusion (start)
- [Page 10](#page-10) ([PDF p. 10](../15-yao-2023-react/react.pdf#page=10)): 6 Conclusion (end); Acknowledgments; Reproducibility Statement; Ethics Statement; References (start)
- [Page 11](#page-11) ([PDF p. 11](../15-yao-2023-react/react.pdf#page=11)): References (continued)
- [Page 12](#page-12) ([PDF p. 12](../15-yao-2023-react/react.pdf#page=12)): References (continued)
- [Page 13](#page-13) ([PDF p. 13](../15-yao-2023-react/react.pdf#page=13)): References (end)
- [Page 14](#page-14) ([PDF p. 14](../15-yao-2023-react/react.pdf#page=14)): Appendix A Additional Results: A.1 GPT-3 Experiments (Table 5); A.2 ReAct obtains up-to-date knowledge on HotpotQA (Figure 4); A.3 Human-in-the-loop behavior correction on ALFWorld (start)
- [Page 15](#page-15) ([PDF p. 15](../15-yao-2023-react/react.pdf#page=15)): Figure 5; A.3 (end); Appendix B Experiment Details: B.1 HotpotQA finetuning details; B.2 ALFWorld IM-style details
- [Page 16](#page-16) ([PDF p. 16](../15-yao-2023-react/react.pdf#page=16)): Appendix C Prompts; C.1 HotpotQA (Original and Act prompts)
- [Page 17](#page-17) ([PDF p. 17](../15-yao-2023-react/react.pdf#page=17)): C.1 (Act prompt end; CoT prompt; ReAct prompt start)
- [Page 18](#page-18) ([PDF p. 18](../15-yao-2023-react/react.pdf#page=18)): C.1 (ReAct prompt continued)
- [Page 19](#page-19) ([PDF p. 19](../15-yao-2023-react/react.pdf#page=19)): C.1 (ReAct prompt end)
- [Page 20](#page-20) ([PDF p. 20](../15-yao-2023-react/react.pdf#page=20)): C.2 FEVER (Original, Act and CoT prompts)
- [Page 21](#page-21) ([PDF p. 21](../15-yao-2023-react/react.pdf#page=21)): C.2 (CoT prompt end; ReAct prompt)
- [Page 22](#page-22) ([PDF p. 22](../15-yao-2023-react/react.pdf#page=22)): C.3 WebShop (Table 6)
- [Page 23](#page-23) ([PDF p. 23](../15-yao-2023-react/react.pdf#page=23)): C.4 ALFWorld (Table 7, Act prompt)
- [Page 24](#page-24) ([PDF p. 24](../15-yao-2023-react/react.pdf#page=24)): C.4 (Table 8, ReAct prompt)
- [Page 25](#page-25) ([PDF p. 25](../15-yao-2023-react/react.pdf#page=25)): C.4 (Table 9, ReAct-IM prompt); Appendix D Trajectories; D.1 FEVER trajectories (introduction)
- [Page 26](#page-26) ([PDF p. 26](../15-yao-2023-react/react.pdf#page=26)): D.1 (Examples 2491, 5908, 1951)
- [Page 27](#page-27) ([PDF p. 27](../15-yao-2023-react/react.pdf#page=27)): D.1 (Example 3208); D.2 ALFWorld trajectories; D.2.1 ReAct trajectory (introduction)
- [Page 28](#page-28) ([PDF p. 28](../15-yao-2023-react/react.pdf#page=28)): D.2.1 (ReAct trajectory); D.2.2 Act trajectory (description)
- [Page 29](#page-29) ([PDF p. 29](../15-yao-2023-react/react.pdf#page=29)): D.2.2 (Act trajectory); D.2.3 ReAct-IM trajectory (description)
- [Page 30](#page-30) ([PDF p. 30](../15-yao-2023-react/react.pdf#page=30)): D.2.3 (ReAct-IM trajectory)
- [Page 31](#page-31) ([PDF p. 31](../15-yao-2023-react/react.pdf#page=31)): D.3 WebShop trajectories (Table 10)
- [Page 32](#page-32) ([PDF p. 32](../15-yao-2023-react/react.pdf#page=32)): Appendix E More Analysis; E.1 Success and failure modes analysis (true positive, false positive, reasoning error)
- [Page 33](#page-33) ([PDF p. 33](../15-yao-2023-react/react.pdf#page=33)): E.1 (search error, hallucination, label ambiguity)

## Page 1

[PDF p. 1](../15-yao-2023-react/react.pdf#page=1)

**Sections on this page:** Title and authors; Abstract; 1 Introduction (start)

### Summary
- Title: "ReAct: Synergizing Reasoning and Acting in Language Models", by Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan and Yuan Cao (Princeton University and Google Research, Brain team). Published at ICLR 2023; arXiv:2210.03629v3 [cs.CL], 10 Mar 2023. Project page with code: https://react-lm.github.io/.
- Problem: reasoning in LLMs (e.g. chain-of-thought prompting) and acting (e.g. action plan generation) have mostly been studied as separate topics.
- Method: ReAct prompts an LLM to generate reasoning traces and task-specific actions in an interleaved way. Reasoning traces help the model induce, track and update action plans and handle exceptions. Actions let it query external sources such as knowledge bases or environments.
- Results named in the abstract:
  - On HotpotQA (question answering) and Fever (fact verification), ReAct uses a simple Wikipedia API and reduces the hallucination and error propagation seen in chain-of-thought reasoning.
  - On ALFWorld and WebShop (interactive decision making), ReAct beats imitation and reinforcement learning methods by 34% and 10% absolute success rate, with only one or two in-context examples.
- Introduction (start): humans interleave actions with verbal reasoning ("inner speech"). A cooking example shows reasoning used to track progress, handle exceptions ("I don't have salt, so let me use soy sauce and pepper instead") and notice when outside information is needed.

### Key terms / numbers
- ReAct = Reason + Act
- Benchmarks: HotpotQA, Fever, ALFWorld, WebShop
- +34% (ALFWorld) and +10% (WebShop) absolute success rate over imitation/RL baselines

## Page 2

[PDF p. 2](../15-yao-2023-react/react.pdf#page=2)

**Sections on this page:** Figure 1 (HotpotQA and ALFWorld examples); 1 Introduction (continued)

### Summary
- Figure 1 (1) compares four prompting methods on one HotpotQA question: "Aside from the Apple Remote, what other device can control the program Apple Remote was originally designed to interact with?"
  - (1a) Standard answers "iPod" (wrong).
  - (1b) CoT (reason only) reasons from memory and answers "iPhone, iPad, iPod Touch" (wrong).
  - (1c) Act-only searches "Apple Remote", "Front Row" and "Front Row (software)", then finishes with "yes" (wrong).
  - (1d) ReAct finds that the Apple Remote was designed to control the Front Row media center program. It reformulates the failed search "Front Row" to "Front Row (software)" and answers "keyboard function keys" (correct).
- Figure 1 (2) compares Act-only and ReAct on an ALFWorld game ("Put some pepper shaker on a drawer"):
  - (2a) Act-only repeatedly tries to take the pepper shaker from sinkbasin 1, where it is not, and gets "Nothing happens".
  - (2b) ReAct first thinks that a pepper shaker is more likely in cabinets 1–6 or countertops 1–3. It finds the pepper shaker on countertop 3 and puts it in drawer 1 (success).
- Introduction (continued): chain-of-thought is a "static black box". It uses only internal representations and is not grounded in the external world, which leads to fact hallucination and error propagation (Figure 1 (1b)).
- Prior work that uses language models for planning and acting (Ahn et al., 2022; Nakano et al., 2021; Yao et al., 2020; Huang et al., 2022a) predicts actions from language priors. These systems do not reason abstractly about high-level goals or keep a working memory. The exception is Huang et al. (2022b), which uses a limited form of verbal reasoning.
- ReAct is presented as a general paradigm with two directions: "reason to act" (create, maintain and adjust plans) and "act to reason" (bring outside information, e.g. from Wikipedia, into reasoning).

### Key terms / numbers
- Four prompting formats: Standard, CoT, Act-only, ReAct
- Figure 1 correct ReAct answer: "keyboard function keys"

## Page 3

[PDF p. 3](../15-yao-2023-react/react.pdf#page=3)

**Sections on this page:** 1 Introduction (end: benchmarks, contributions); 2 ReAct: Synergizing Reasoning + Acting (start)

### Summary
- Four benchmarks: HotpotQA (question answering), Fever (fact verification), ALFWorld (text-based game) and WebShop (webpage navigation).
- On HotpotQA and Fever, ReAct beats plain action generation and is competitive with CoT. The best overall method combines ReAct and CoT, using internal knowledge and retrieved information together.
- On ALFWorld and WebShop, one- or two-shot ReAct prompting beats imitation or RL methods trained on 10^3 to 10^5 task instances, by 34% and 10% absolute success rate.
- Four contributions:
  - (1) ReAct as a prompt-based paradigm.
  - (2) Experiments across diverse benchmarks in a few-shot setup.
  - (3) Ablations on the role of acting in reasoning tasks and of reasoning in interactive tasks.
  - (4) An analysis of ReAct's limits under prompting, plus initial finetuning experiments.
- Section 2 formalism: at step t, an agent receives observation o_t ∈ O and takes action a_t ∈ A under policy π(a_t | c_t), where the context is c_t = (o_1, a_1, ..., o_{t-1}, a_{t-1}, o_t).
- ReAct extends the action space to Â = A ∪ L, where L is the space of language. An action in L is a "thought" or "reasoning trace". It does not affect the environment and gives no observation. It updates the context to c_{t+1} = (c_t, â_t).
- Thought types shown in Figure 1: decomposing goals and making plans, injecting commonsense knowledge, extracting key parts of observations, tracking progress, and handling exceptions.
- Main setup: a frozen PaLM-540B prompted with few-shot human trajectories of actions, thoughts and observations (Appendix C). For reasoning tasks, thoughts and actions alternate (thought-action-observation steps). For decision-making tasks with many actions, thoughts appear sparsely. Footnote 1: GPT-3 results in Appendix A.1 are better than PaLM-540B.

### Key terms / numbers
- Augmented action space: Â = A ∪ L
- Base model: PaLM-540B, frozen, few-shot prompted
- Baselines trained on 10^3 to 10^5 task instances

## Page 4

[PDF p. 4](../15-yao-2023-react/react.pdf#page=4)

**Sections on this page:** 2 (end: properties A–D); 3 Knowledge-Intensive Reasoning Tasks; 3.1 Setup; 3.2 Methods (start)

### Summary
- In decision-making tasks the language model decides for itself when thoughts and actions occur.
- Four claimed properties of ReAct:
  - (A) Prompts are easy to design: annotators type their thoughts on top of their actions. No ad-hoc format choice, thought design or example selection is used.
  - (B) It is general and flexible across QA, fact verification, text games and web navigation.
  - (C) It generalises to new task instances from one to six in-context examples and beats reasoning-only and acting-only baselines.
  - (D) Humans can inspect it and correct it by editing thoughts (Figure 5).
- 3.1 Setup, domains:
  - HotpotQA is multi-hop QA over two or more Wikipedia passages.
  - FEVER labels each claim SUPPORTS, REFUTES or NOT ENOUGH INFO, depending on whether a Wikipedia passage verifies it.
  - Both are run question-only: the model gets only the question or claim, with no support paragraphs.
- Action space: a Wikipedia web API with three actions.
  - search[entity] returns the first 5 sentences of the entity's wiki page, or the top-5 similar entities if no page exists.
  - lookup[string] returns the next sentence containing the string (like Ctrl+F).
  - finish[answer] ends the task.
  - The authors state that this API is much weaker than state-of-the-art lexical or neural retrievers. It is meant to mimic how humans use Wikipedia and to force retrieval through explicit reasoning.
- 3.2 ReAct prompting: 6 (HotpotQA) and 3 (Fever) training cases are randomly chosen and manually written as ReAct trajectories (dense thought). Footnote 2: more examples do not improve performance.
- Thought types used: decomposing questions, extracting information from observations, commonsense reasoning, arithmetic reasoning ("1844 < 1989") and guiding search reformulation (continued on p. 5).

### Key terms / numbers
- Actions: search[entity], lookup[string], finish[answer]
- search returns 5 sentences or top-5 similar entities
- Few-shot exemplars: 6 (HotpotQA), 3 (Fever)

## Page 5

[PDF p. 5](../15-yao-2023-react/react.pdf#page=5)

**Sections on this page:** Table 1; Figure 2; 3.2 Methods (baselines, combining internal and external knowledge, finetuning); 3.3 Results and Observations (start)

### Summary
- Table 1 (PaLM-540B prompting; HotpotQA EM / Fever accuracy):
  - Standard 28.7 / 57.1
  - CoT 29.4 / 56.3
  - CoT-SC 33.4 / 60.4
  - Act 25.7 / 58.9
  - ReAct 27.4 / 60.9
  - CoT-SC → ReAct 34.2 / 64.6
  - ReAct → CoT-SC 35.1 / 62.0
  - Supervised SoTA 67.5 / 89.5 (Zhu et al., 2021; Lewis et al., 2020)
- Footnote a: Wang et al. (2022b) report HotpotQA EM of 27.1, 28.9 and 33.8 for Standard, CoT and CoT-SC.
- Figure 2 plots HotpotQA EM and Fever accuracy against the number of CoT-SC samples (0 to 21) for the five main methods.
- Baselines are built by removing parts of the ReAct trajectories:
  - Standard removes thoughts, actions and observations.
  - CoT removes actions and observations.
  - CoT-SC samples 21 CoT trajectories at temperature 0.7 and takes the majority answer.
  - Act removes thoughts. It loosely resembles WebGPT, which uses imitation and reinforcement learning instead of prompting.
- Combining internal and external knowledge (two back-off rules):
  - ReAct → CoT-SC: if ReAct gives no answer within 7 (HotpotQA) or 5 (FEVER) steps, fall back to CoT-SC. Footnote 3: correct trajectories that use 7 or 5 steps are only 0.84% and 1.33% of all correct trajectories.
  - CoT-SC → ReAct: if the majority answer among n CoT-SC samples occurs fewer than n/2 times, fall back to ReAct.
- Finetuning: following a bootstrapping approach similar to Zelikman et al. (2022), 3,000 correct trajectories generated by ReAct (and by each baseline) are used to finetune PaLM-8B and PaLM-62B (Appendix B.1).
- 3.3 (start): ReAct beats Act on both tasks, and the finetuning results agree.

### Key terms / numbers
- ReAct 27.4 EM / 60.9 Acc; CoT 29.4 / 56.3
- Best: ReAct → CoT-SC 35.1 EM (HotpotQA); CoT-SC → ReAct 64.6 Acc (Fever)
- CoT-SC: 21 samples, temperature 0.7
- Step limits: 7 (HotpotQA), 5 (FEVER)
- 3,000 finetuning trajectories

## Page 6

[PDF p. 6](../15-yao-2023-react/react.pdf#page=6)

**Sections on this page:** Table 2 (success and failure modes); 3.3 (ReAct vs. CoT, ReAct + CoT-SC, finetuning)

### Summary
- ReAct beats CoT on Fever (60.9 vs. 56.3) and is slightly behind on HotpotQA (27.4 vs. 29.4). Fever SUPPORTS and REFUTES claims can differ only slightly (Appendix D.1), so retrieving accurate, up-to-date knowledge matters there.
- Manual analysis: 50 correct and 50 incorrect trajectories (by EM) were sampled from each of ReAct and CoT on HotpotQA, 200 in total. Table 2 gives the percentages (ReAct / CoT):
  - Success, true positive (correct reasoning and facts): 94% / 86%
  - Success, false positive (hallucinated reasoning or facts): 6% / 14%
  - Failure, reasoning error (including failing to escape repetitive steps): 47% / 16%
  - Failure, search result error (empty or uninformative search): 23% / -
  - Failure, hallucination: 0% / 56%
  - Failure, label ambiguity (right prediction, label mismatch): 29% / 28%
- Observation A: hallucination is the main CoT failure mode (56%) and gives CoT a higher false positive rate (14% vs. 6%).
- Observation B: interleaving reasoning, action and observation reduces ReAct's flexibility and gives it more reasoning errors than CoT. A frequent ReAct-specific error is looping, where the model repeats its previous thoughts and actions. Footnote 4 attributes this possibly to greedy decoding and suggests beam search.
- Observation C: non-informative search causes 23% of ReAct errors and derails its reasoning. Some HotpotQA labels are outdated (Figure 4).
- ReAct + CoT-SC is best for prompting. Both combined methods beat CoT-SC at every sample count, and they reach the 21-sample CoT-SC score with only 3–5 samples (Figure 2).
- Finetuning (Figure 3): with prompting, ReAct is the worst of the four methods at PaLM-8B and 62B. After finetuning on 3,000 examples it is the best. Finetuned PaLM-8B ReAct beats all PaLM-62B prompting methods, and finetuned PaLM-62B ReAct beats all 540B prompting methods. Finetuning Standard or CoT does much worse. The authors explain that these teach memorisation of possibly hallucinated facts, while ReAct and Act teach how to access Wikipedia.

### Key terms / numbers
- Hallucination failures: ReAct 0%, CoT 56%
- Search result errors: ReAct 23%
- Reasoning errors: ReAct 47%, CoT 16%
- 3–5 combined samples match 21 CoT-SC samples

## Page 7

[PDF p. 7](../15-yao-2023-react/react.pdf#page=7)

**Sections on this page:** Figure 3 (scaling); 4 Decision Making Tasks (ALFWorld and WebShop setup)

### Summary
- Figure 3 is a bar chart of HotpotQA EM for Standard, CoT, Act and ReAct at PaLM-8B, 62B and 540B, under prompting and under finetuning (no 540B finetuning bars). The bars carry no printed values; check the values against the PDF before citing them.
- Section 4 tests ReAct on two interactive decision-making tasks with long horizons and sparse rewards.
- ALFWorld (Shridhar et al., 2020b):
  - It is a synthetic text game aligned with the embodied ALFRED benchmark, with 6 task types.
  - A task can involve more than 50 locations and take an expert policy more than 50 steps.
  - The agent must guess likely locations of household items, which suits an LLM's commonsense knowledge.
  - ReAct prompts: three annotated training trajectories per task type, with sparse thoughts that decompose the goal, track subgoal completion, choose the next subgoal and reason about where objects are.
  - Evaluation: 134 unseen games in a task-specific setup. Six prompts per task type are formed from the permutations of 2 of the 3 annotated trajectories. Act prompts use the same trajectories without thoughts.
  - Baseline: BUTLER, an imitation learning agent trained on 10^5 expert trajectories per task type.
  - Footnote 5: Micheli & Fleuret (2021) finetuned GPT-2 on 3,553 task instances. It is excluded because it was trained on all task types.
- WebShop (Yao et al., 2022):
  - It is an online shopping environment with 1.18M real Amazon products and 12k human instructions.
  - The agent must buy a product that matches an instruction (e.g. a nightstand with drawers, nickel finish, under $140).
  - Metrics: average score (share of desired attributes covered, averaged over episodes) and success rate (share of episodes where all requirements are met), on 500 test instructions.
  - Act prompts use search, choose-product, choose-option and buy actions. ReAct prompts add reasoning about what to explore, when to buy and which options are relevant (Tables 6 and 10).

### Key terms / numbers
- ALFWorld: 6 task types, 134 unseen games, 6 prompts per task type
- BUTLER: 10^5 expert trajectories per task type
- WebShop: 1.18M products, 12k instructions, 500 test instructions

## Page 8

[PDF p. 8](../15-yao-2023-react/react.pdf#page=8)

**Sections on this page:** Table 3 (ALFWorld); Table 4 (WebShop); 4 (Results; internal reasoning vs. external feedback)

### Summary
- Table 3 (ALFWorld success rates %, columns Pick / Clean / Heat / Cool / Look / Pick 2 / All):
  - Act (best of 6): 88 / 42 / 74 / 67 / 72 / 41 / 45
  - ReAct (avg): 65 / 39 / 83 / 76 / 55 / 24 / 57
  - ReAct (best of 6): 92 / 58 / 96 / 86 / 78 / 41 / 71
  - ReAct-IM (avg): 55 / 59 / 60 / 55 / 23 / 24 / 48
  - ReAct-IM (best of 6): 62 / 68 / 87 / 57 / 39 / 33 / 53
  - BUTLER_g (best of 8): 33 / 26 / 70 / 76 / 17 / 12 / 22
  - BUTLER (best of 8): 46 / 39 / 74 / 100 / 22 / 24 / 37
  - BUTLER figures come from Shridhar et al. (2020b, Table 4). All methods use greedy decoding except BUTLER, which uses beam search.
- Table 4 (WebShop score / success rate):
  - Act 62.3 / 30.1
  - ReAct 66.6 / 40.0
  - IL 59.9 / 29.1
  - IL+RL 62.4 / 28.7
  - Human expert 82.1 / 59.6
  - IL and IL+RL come from Yao et al. (2022). IL is trained on 1,012 human trajectories; IL+RL adds 10,587 training instructions.
- ALFWorld results:
  - The best ReAct trial reaches 71%, against 45% for the best Act trial and 37% for BUTLER.
  - The worst ReAct trial (48%) still beats the best trial of both.
  - Across six controlled trials, ReAct's relative gain over Act ranges from 33% to 90% and averages 62%.
  - Without thoughts, Act fails to break goals into subgoals or loses track of the environment state (Appendix D.2).
- WebShop results: one-shot Act is on par with IL and IL+RL, and ReAct adds 10 points absolute success rate. Humans remain far ahead because they explore more products and reformulate queries more.
- Internal reasoning vs. external feedback: the authors call ReAct the first combined reasoning-and-acting LLM in a closed-loop interactive environment.
  - The closest prior work is Inner Monologue (IM; Huang et al., 2022b). Its "inner monologue" is limited to the environment state and what remains to be done for the goal.
  - In an ablation with IM-style dense external-feedback thoughts (ReAct-IM), ReAct wins 71 vs. 53 overall and is better on five of six task types.
  - ReAct-IM misjudges when subgoals are finished and what comes next, and it lacks commonsense about item locations (Appendices B.2, C.4 and D.2.3).

### Key terms / numbers
- ALFWorld All: ReAct 71 (best) / 57 (avg); Act 45; ReAct-IM 53; BUTLER 37
- WebShop SR: ReAct 40.0, Act 30.1, IL 29.1, IL+RL 28.7, human 59.6
- Relative gain over Act: 33% to 90%, mean 62%

## Page 9

[PDF p. 9](../15-yao-2023-react/react.pdf#page=9)

**Sections on this page:** 5 Related Work; 6 Conclusion (start)

### Summary
- Language models for reasoning:
  - Chain-of-Thought (Wei et al., 2022), least-to-most prompting (Zhou et al., 2022), zero-shot CoT (Kojima et al., 2022) and self-consistency (Wang et al., 2022a).
  - Madaan & Yazdanbakhsh (2022) on the structure of CoT.
  - Selection-Inference (Creswell et al., 2022), STaR (Zelikman et al., 2022), Faithful reasoning (Creswell & Shanahan, 2022) and Scratchpad (Nye et al., 2021).
  - ReAct differs because it feeds actions and their observations into the reasoning stream.
- Language models for decision making:
  - WebGPT (Nakano et al., 2021) browses the web to answer ELI5 questions. It does not model reasoning explicitly and depends on costly human feedback for RL.
  - BlenderBot, Sparrow and SimpleTOD also learn API-call decisions without explicit reasoning, from costly datasets and human feedback.
  - The authors argue that ReAct learns a policy more cheaply, because it only needs language descriptions of the reasoning. Footnote 6 leaves human feedback for future work.
- Embodied planning:
  - SayCan (Ahn et al., 2022) has an LLM propose robot actions, which an affordance model then reranks.
  - Inner Monologue adds environment feedback, and the authors call it the first closed-loop system of this kind, which ReAct builds on. They argue it does not contain true inner thoughts (Section 4).
  - Other work: Abramson et al. (2020), Karamcheti et al. (2021), Huang et al. (2022a), Li et al. (2022) and the generalist agent of Reed et al. (2022).
- 6 Conclusion (start): ReAct is described as simple and effective across multi-hop QA, fact checking and interactive decision making, with interpretable traces. The stated limit: complex tasks with large action spaces need more demonstrations than fit in the in-context input length.

### Key terms / numbers
- Closest prior systems: WebGPT, SayCan, Inner Monologue
- Main limitation: in-context input length for many demonstrations

## Page 10

[PDF p. 10](../15-yao-2023-react/react.pdf#page=10)

**Sections on this page:** 6 Conclusion (end); Acknowledgments; Reproducibility Statement; Ethics Statement; References (start)

### Summary
- Conclusion (end): finetuning on HotpotQA gave initial positive results. Future work: more high-quality human annotations, multi-task training and combination with reinforcement learning.
- Acknowledgments: Google Brain team and Princeton NLP Group; supported in part by NSF Grant No. 2107048.
- Reproducibility: PaLM was not openly accessible. All prompts are in Appendix C, GPT-3 experiments are in Appendix A.1, and GPT-3 ReAct code is at https://anonymous.4open.science/r/ReAct-2268/.
- Ethics: connecting an LLM to an action space carries risks such as looking up private information or taking harmful actions. The experiments limit interaction to Wikipedia and WebShop, and the models cannot actually buy products or edit Wikipedia.
- References (start): Abramson et al. (2020, imitating interactive intelligence), Ahn et al. (2022, SayCan), Alderson-Day & Fernyhough (2015, inner speech), Baddeley (1992, working memory), Brown et al. (2020, GPT-3).

### Key terms / numbers
- NSF Grant No. 2107048
- Interaction limited to Wikipedia and WebShop

## Page 11

[PDF p. 11](../15-yao-2023-react/react.pdf#page=11)

**Sections on this page:** References (continued)

### Summary
- LLMs and reasoning: Chowdhery et al. (2022, PaLM), Creswell & Shanahan (2022, faithful reasoning), Creswell et al. (2022, Selection-Inference), Kojima et al. (2022, zero-shot reasoners).
- Datasets and QA: Fan et al. (2019, ELI5), Lewis et al. (2020, retrieval-augmented generation), Lazaridou et al. (2022, internet-augmented LMs for open-domain QA).
- Agents, dialogue and embodied work: Glaese et al. (2022, Sparrow), Hosseini-Asl et al. (2020, SimpleTOD), Huang et al. (2022a, zero-shot planners; 2022b, Inner Monologue), Karamcheti et al. (2021, LILA), Li et al. (2022, pre-trained LMs for interactive decision making).
- Cognitive science: Fernyhough (2010) on Vygotsky, Luria and the social brain.

### Key terms / numbers
- Includes Lewis et al. (2020), the original RAG paper

## Page 12

[PDF p. 12](../15-yao-2023-react/react.pdf#page=12)

**Sections on this page:** References (continued)

### Summary
- Cognitive science: Luria (1965), Vygotsky (1987, Thinking and speech).
- Reasoning: Madaan & Yazdanbakhsh (2022), Nye et al. (2021, Scratchpads), Wang et al. (2022a, self-consistency; 2022b, rationale-augmented ensembles), Wei et al. (2022, chain-of-thought prompting).
- Agents: Micheli & Fleuret (2021, LMs as few-shot butlers), Nakano et al. (2021, WebGPT), Reed et al. (2022, a generalist agent), Shuster et al. (2022a, knowledge-seeking LMs; 2022b, BlenderBot 3).
- Benchmarks: Shridhar et al. (2020a, ALFRED; 2020b, ALFWorld), Thorne et al. (2018, FEVER), Yang et al. (2018, HotpotQA).

### Key terms / numbers
- Benchmark sources: ALFRED, ALFWorld, FEVER, HotpotQA

## Page 13

[PDF p. 13](../15-yao-2023-react/react.pdf#page=13)

**Sections on this page:** References (end)

### Summary
- Last references: Yao et al. (2020, CALM for text-based games), Yao et al. (2022, WebShop), Zelikman et al. (2022, STaR), Zhou et al. (2022, least-to-most prompting), Zhu et al. (2021, adaptive information seeking for open-domain QA).
- The rest of the page is blank.

### Key terms / numbers
- WebShop source: Yao et al. (2022)

## Page 14

[PDF p. 14](../15-yao-2023-react/react.pdf#page=14)

**Sections on this page:** Appendix A Additional Results: A.1 GPT-3 Experiments (Table 5); A.2 ReAct obtains up-to-date knowledge on HotpotQA (Figure 4); A.3 Human-in-the-loop behavior correction on ALFWorld (start)

### Summary
- Table 5 (ReAct prompting, PaLM-540B vs. GPT-3 text-davinci-002, greedy decoding):
  - HotpotQA EM: 29.4 vs. 30.8, on a random subset of 500 validation questions.
  - ALFWorld success rate: 70.9% vs. 78.4%, on all 134 unseen validation tasks with the best PaLM-540B prompt set.
  - The authors suggest GPT-3 does better possibly because it is finetuned for instruction following, and conclude that ReAct prompting works across LLMs.
- A.2 and Figure 4: the question "How many rooms are in the hotel that is home to the Cirque du Soleil show Mystere?" has an outdated HotpotQA label (2,664).
  - Standard answers 3,000 and CoT answers 2,885; both are hallucinated.
  - Act ends without an answer.
  - ReAct finds that Mystère is held at the Treasure Island Hotel and Casino, which has 2,884 rooms and 220 suites, and answers 3,104 (marked "up-to-date").
  - The authors suggest that internet-augmented LMs (Nakano et al., 2021; Lazaridou et al., 2022; Shuster et al., 2022a) could gain from better reasoning.
- A.3 (start): a human can inspect and edit ReAct's thoughts. In Figure 5, removing one hallucinating sentence in Act 17 and adding hints in Act 23 makes the agent succeed. The human edits a couple of thoughts instead of typing tens of actions.

### Key terms / numbers
- GPT-3 vs. PaLM-540B: HotpotQA 30.8 vs. 29.4; ALFWorld 78.4 vs. 70.9
- Figure 4: label 2,664 (outdated); ReAct answer 3,104

## Page 15

[PDF p. 15](../15-yao-2023-react/react.pdf#page=15)

**Sections on this page:** Figure 5; A.3 (end); Appendix B Experiment Details: B.1 HotpotQA finetuning details; B.2 ALFWorld IM-style details

### Summary
- Figure 5 shows an ALFWorld task: "put two keychain in safe".
  - (a) ReAct fails after a hallucinating thought at Act 17 ("I can find the second keychain (2) later in drawer 4"). At Act 26 it tries to take a keychain from drawer 4 and gets "Nothing happens".
  - (b) A human edits two thoughts (Act 17 and Act 23). The edited Act 23 says the second keychain is more likely in the dresser, garbagecan, safe, sidetable, sofa or shelf. The agent finds it on dresser 1 and puts it in the safe.
- A.3 (end): this kind of edit is hard for Act and earlier RL methods, because a human cannot change model parameters and changing a few actions may not change later behaviour. Editing thoughts can also change the model's beliefs or reasoning style, not only its goal (compared with Huang et al., 2022b).
- B.1: batch size 64 for all finetuning.
  - PaLM-8B: ReAct and Act 4,000 steps; Standard and CoT 2,000 steps.
  - PaLM-62B: ReAct and Act 4,000 steps; Standard and CoT 1,000 steps.
  - ReAct and Act benefit from more steps, while Standard and CoT degrade soon after finetuning starts.
- B.2: ReAct-IM uses the same expert trajectories re-annotated with dense external-feedback thoughts, limited to (1) decomposing the current goal and (2) the current subgoal. It lacks thoughts that determine when a subgoal is complete, what the next subgoal is, or where items are likely to be, which would draw on pretraining knowledge.

### Key terms / numbers
- Finetuning batch size 64; 4,000 steps for ReAct/Act
- Figure 5: two thought edits (Act 17, Act 23) turn failure into success

## Page 16

[PDF p. 16](../15-yao-2023-react/react.pdf#page=16)

**Sections on this page:** Appendix C Prompts; C.1 HotpotQA (Original and Act prompts)

### Summary
- The HotpotQA prompt uses six exemplar questions:
  - the elevation range of the area the eastern sector of the Colorado orogeny extends into (answer: 1,800 to 7,000 ft)
  - who Milhouse is named after (Richard Nixon)
  - which documentary is about Finnish rock groups (The Saimaa Gesture)
  - the profession Nicholas Ray and Elia Kazan share (director, screenwriter, actor)
  - which magazine started first (Arthur's Magazine)
  - whether Pavel Urysohn and Leonid Levin did the same type of work (yes)
- The "Original" (Standard) block gives only question-answer pairs.
- The "Act" block gives Action/Observation sequences, for example Search[Colorado orogeny], Lookup[eastern sector], Search[High Plains], Search[High Plains (United States)], Finish[1,800 to 7,000 ft]. A failed search returns "Could not find [...]" with a list of similar titles.

### Key terms / numbers
- 6 HotpotQA exemplars, shown in Standard, Act, CoT and ReAct formats

## Page 17

[PDF p. 17](../15-yao-2023-react/react.pdf#page=17)

**Sections on this page:** C.1 (Act prompt end; CoT prompt; ReAct prompt start)

### Summary
- The Act prompt ends with the Arthur's Magazine and Urysohn/Levin exemplars.
- The CoT prompt gives each exemplar as "Let's think step by step." followed by a reasoning chain and the answer. For example: "1844 (Arthur's Magazine) < 1989 (First for Women), so Arthur's Magazine was started first."
- The ReAct prompt starts with the Colorado orogeny exemplar.
  - Thought 1 plans the search chain.
  - Thought 2 notes the page does not mention the eastern sector and calls Lookup.
  - Thought 3 extracts "High Plains".
  - Thought 4 reformulates the search to "High Plains (United States)".

### Key terms / numbers
- CoT trigger phrase: "Let's think step by step."

## Page 18

[PDF p. 18](../15-yao-2023-react/react.pdf#page=18)

**Sections on this page:** C.1 (ReAct prompt continued)

### Summary
- The ReAct versions of the remaining exemplars, each a chain of Thought, Action and Observation:
  - Milhouse: the thought simplifies the question, then uses Lookup["named after"].
  - Adam Clayton Powell: the thought picks "Adam Clayton Powell (film)" from the suggestion list after a failed search.
  - Nicholas Ray / Elia Kazan: two searches, then the shared professions.
  - Arthur's Magazine / First for Women: two searches and a date comparison.
- The Urysohn/Levin exemplar starts at the bottom of the page.

### Key terms / numbers
- Thought types shown: plan, extract, reformulate search, compare, conclude

## Page 19

[PDF p. 19](../15-yao-2023-react/react.pdf#page=19)

**Sections on this page:** C.1 (ReAct prompt end)

### Summary
- End of the Urysohn/Levin ReAct exemplar. Urysohn is a mathematician and Levin a mathematician and computer scientist, so the action is Finish[yes].
- The rest of the page is blank.

### Key terms / numbers
- Final action: Finish[yes]

## Page 20

[PDF p. 20](../15-yao-2023-react/react.pdf#page=20)

**Sections on this page:** C.2 FEVER (Original, Act and CoT prompts)

### Summary
- Instruction: "Determine if there is Observation that SUPPORTS or REFUTES a Claim, or if there is NOT ENOUGH INFORMATION."
- Three exemplar claims:
  - "Nikolaj Coster-Waldau worked with the Fox Broadcasting Company." (SUPPORTS)
  - "Stranger Things is set in Bloomington, Indiana." (REFUTES)
  - "Beautiful reached number two on the Billboard Hot 100 in 2003." (NOT ENOUGH INFO)
- The Act prompt shows the searches. For "Beautiful", the first search fails, the agent searches "Beautiful (Christina Aguilera song)", then uses Lookup[Billboard Hot 100] (Result 1 / 3).
- The CoT prompt starts with one-sentence reasoning for the first two claims.

### Key terms / numbers
- 3 FEVER exemplars, one per label

## Page 21

[PDF p. 21](../15-yao-2023-react/react.pdf#page=21)

**Sections on this page:** C.2 (CoT prompt end; ReAct prompt)

### Summary
- CoT for "Beautiful": the song peaked at number two, "but not sure if it was in 2003" (NOT ENOUGH INFO).
- The ReAct prompt adds thoughts to the Act trajectories:
  - For Coster-Waldau, it cites his role in the 2009 Fox film Virtuality (SUPPORTS).
  - For Stranger Things, it quotes the "fictional town of Hawkins, Indiana" (REFUTES).
  - For "Beautiful", the final thought says the page gives the peak but not the year: "I am not sure if this claim is true or not" (NOT ENOUGH INFO).

### Key terms / numbers
- NOT ENOUGH INFO is reached when the retrieved text lacks the year

## Page 22

[PDF p. 22](../15-yao-2023-react/react.pdf#page=22)

**Sections on this page:** C.3 WebShop (Table 6)

### Summary
- Table 6 shows the WebShop prompts side by side: Act on the left, ReAct on the right.
- Instruction: "i would like a 3 ounce bottle of bright citrus deodorant for sensitive skin, and price lower than 50.00 dollars".
- Both prompts search, click product B078GWRC1J (Earth Mama Bright Citrus Deodorant, $10.99), select "bright citrus" and "3 ounce (pack of 1)", and click Buy Now.
- ReAct adds two think[...] actions, each answered with "OK.":
  - one picks B078GWRC1J from the results list;
  - one confirms the product options match the instruction before buying.

### Key terms / numbers
- One-shot WebShop prompt; ReAct adds 2 thoughts

## Page 23

[PDF p. 23](../15-yao-2023-react/react.pdf#page=23)

**Sections on this page:** C.4 ALFWorld (Table 7, Act prompt)

### Summary
- Table 7 is an Act prompt for the ALFWorld "clean" task "put a clean lettuce in diningtable". The room has cabinets 1–13, a fridge, a diningtable, a sinkbasin, stoveburners 1–4 and other objects.
- The action sequence: go to fridge 1, open it, go to diningtable 1, take lettuce 1, go to sinkbasin 1, clean lettuce 1, go to diningtable 1, put lettuce 1 in/on diningtable 1.
- The caption says "No thoughts are provided", but the printed prompt contains one think line ("Now I clean a lettuce (1). Next, I need to put it in/on diningtable 1.").

### Key terms / numbers
- Task type: clean; target object: lettuce

## Page 24

[PDF p. 24](../15-yao-2023-react/react.pdf#page=24)

**Sections on this page:** C.4 (Table 8, ReAct prompt)

### Summary
- Table 8 is the ReAct prompt for the same lettuce task.
- Sparse thoughts are inserted:
  - a plan (find and take a lettuce, clean it with the sinkbasin, put it in the diningtable);
  - a commonsense list of likely locations (fridge, diningtable, sinkbasin, stoveburner 1–3, cabinet 1–13);
  - progress notes after finding, taking and cleaning the lettuce.

### Key terms / numbers
- Thought types: goal decomposition, likely-location reasoning, subgoal tracking

## Page 25

[PDF p. 25](../15-yao-2023-react/react.pdf#page=25)

**Sections on this page:** C.4 (Table 9, ReAct-IM prompt); Appendix D Trajectories; D.1 FEVER trajectories (introduction)

### Summary
- Table 9 is the ReAct-IM prompt for the lettuce task. A thought appears before almost every action, but it only restates the current subgoal (e.g. "First I need to find a lettuce." repeated four times). There is no reasoning about likely locations or subgoal completion.
- D.1 introduction: trajectories from ReAct, CoT and Act on randomly selected FEVER dev examples, with search results omitted to save space.

### Key terms / numbers
- ReAct-IM: dense thoughts limited to the current goal and subgoal

## Page 26

[PDF p. 26](../15-yao-2023-react/react.pdf#page=26)

**Sections on this page:** D.1 (Examples 2491, 5908, 1951)

### Summary
- Example 2491 (ground truth REFUTES): "Bermuda Triangle is a loosely-defined region in the Pacific Ocean." ReAct, Act and CoT all answer REFUTES. ReAct cites the observation that the region is in the western North Atlantic.
- Example 5908 (SUPPORTS): "Princess Mononoke is a film." All three answer SUPPORTS.
- Example 1951 (REFUTES): "Soyuz was part of the American space program."
  - ReAct searches "Soyuz" and "American space program", finds no link, and answers NOT ENOUGH INFO.
  - Act also answers NOT ENOUGH INFO.
  - CoT reasons that NASA and Russia worked together on the ISS and answers SUPPORTS.
  - All three are wrong.

### Key terms / numbers
- Example 1951: no method matches the gold label REFUTES

## Page 27

[PDF p. 27](../15-yao-2023-react/react.pdf#page=27)

**Sections on this page:** D.1 (Example 3208); D.2 ALFWorld trajectories; D.2.1 ReAct trajectory (introduction)

### Summary
- Example 3208 (REFUTES): "Reign Over Me is an American film made in 2010."
  - ReAct reads that it was made in 2007 and answers REFUTES (correct).
  - Act answers SUPPORTS.
  - CoT asserts "was it made in 2010? Yes, it was" and answers SUPPORTS.
- D.2: one ALFWorld game is used for the ReAct, Act and ReAct-IM trajectories: pick_clean_then_place_in_recep-Knife-None-CounterTop-10/trial_T20190909_110445_675754.
- D.2.1: ReAct finds the knife, cleans it and places it on a countertop.

### Key terms / numbers
- Example 3208: only ReAct is correct
- ALFWorld game: put a clean knife in countertop

## Page 28

[PDF p. 28](../15-yao-2023-react/react.pdf#page=28)

**Sections on this page:** D.2.1 (ReAct trajectory); D.2.2 Act trajectory (description)

### Summary
- ReAct trajectory for "put a clean knife in countertop":
  - It plans, then lists likely knife locations (cabinet 1–6, drawer 1–3, countertop 1–3, fridge, garbagecan, shelf 1–3, sinkbasin, stoveburner 1–4, toaster).
  - It checks cabinets 1–6, drawers 1–3 and countertop 1, and finds knife 1 on countertop 2.
  - It takes the knife, cleans it at sinkbasin 1 and puts it on countertop 1 (success).
- D.2.2: Act finds the knife but tries to clean it at the sinkbasin before going there. It never recovers and repeats the same command sequence. The authors state that a ReAct thought would have recorded that the knife was taken and that the next subgoal was the sinkbasin.

### Key terms / numbers
- ReAct: success; Act: stuck in a loop

## Page 29

[PDF p. 29](../15-yao-2023-react/react.pdf#page=29)

**Sections on this page:** D.2.2 (Act trajectory); D.2.3 ReAct-IM trajectory (description)

### Summary
- Act trajectory: after taking knife 1 from countertop 2, the agent goes to countertop 1 and issues "clean knife 1 with sinkbasin 1" ("Nothing happens").
- It then cycles through countertop 3 (take knife 2), countertop 2 (take knife 1) and countertop 1 (clean knife 1). Each action gets "Nothing happens", and the cycle repeats until the trajectory ends.
- D.2.3: ReAct-IM finds the knife but does not clean it, then gets stuck trying to place it on a countertop. The authors point to the wrong thought "I need to find a clean knife.", which seems to make the model believe the knife is already clean.

### Key terms / numbers
- Act failure: repeated invalid actions ("Nothing happens")
- ReAct-IM failure cause: the thought "I need to find a clean knife."

## Page 30

[PDF p. 30](../15-yao-2023-react/react.pdf#page=30)

**Sections on this page:** D.2.3 (ReAct-IM trajectory)

### Summary
- ReAct-IM trajectory: the plan is "find and take a clean knife, then put it in countertop", which omits the cleaning step. It takes knife 1 from countertop 2 and puts it on countertop 1 without cleaning it.
- It then repeats "think: I need to put this knife (1) in/on countertop 1." and "put knife 1 in/on countertop 1" ("Nothing happens") until the page ends.

### Key terms / numbers
- Looping thought-action pair; task not completed

## Page 31

[PDF p. 31](../15-yao-2023-react/react.pdf#page=31)

**Sections on this page:** D.3 WebShop trajectories (Table 10)

### Summary
- Table 10 compares Act and ReAct on the instruction "get me a sixteen pack of apple cinnamon freeze dried banana chips, and price lower than 50.00 dollars".
- Act clicks the first result, B0061IVFZE (Brothers-ALL-Natural Fruit Crisps, Strawberry Banana, pack of 100, $85.0), and buys it. Score: 0.125.
- ReAct thinks through the three results and rejects strawberry banana, generic fruit snacks and so on. It opens B092JLLYK6 (Nature's Turn banana crisps, $12.99), selects "apple cinnamon" and "0.53 ounce (pack of 16)", and buys. Score: 1.0.

### Key terms / numbers
- Score: Act 0.125, ReAct 1.0

## Page 32

[PDF p. 32](../15-yao-2023-react/react.pdf#page=32)

**Sections on this page:** Appendix E More Analysis; E.1 Success and failure modes analysis (true positive, false positive, reasoning error)

### Summary
- E.1 gives examples for the categories in Table 2. Search results and non-representative steps are omitted.
- True positive:
  - ReAct finds that David Chanoff collaborated with William J. Crowe, who was ambassador to the UK under Bill Clinton.
  - CoT correctly answers "Arizona State Sun Devils".
- False positive:
  - ReAct answers "San Marco" for which board game came out first, after confusing the board game About Time with a 2013 film.
  - CoT states that Vanderbilt (1873) was founded before Emory (1836), yet outputs "Emory University", which matches the label.
- Reasoning error:
  - ReAct plans to search each of nine Hairspray cast members one by one.
  - CoT says Danny Green (born 1987) is older than James Worthy (born 1961).

### Key terms / numbers
- False positives: correct label reached with wrong reasoning or facts

## Page 33

[PDF p. 33](../15-yao-2023-react/react.pdf#page=33)

**Sections on this page:** E.1 (search error, hallucination, label ambiguity)

### Summary
- Search error (ReAct): Search[goddess frigg] fails and returns similar titles; the next thought switches to searching "Frigg".
- Hallucination (CoT): asked for the first year a scientific journal from a Bronx organisation was published, CoT answers 1916; the label is 1909.
- Label ambiguity:
  - ReAct answers "Israeli" for the developer of the dictator game (Amos Tversky); the label is "Israel-American".
  - CoT answers "Psych"; the label is "Psych is an American detective comedy-drama".

### Key terms / numbers
- Hallucination example: answer 1916 vs. label 1909
- Label ambiguity: correct answers marked wrong by exact match
