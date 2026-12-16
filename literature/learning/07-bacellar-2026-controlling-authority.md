# 07. CAR: Controlling Authority Retrieval: summary by page

Paper: [controlling-authority.pdf](../07-bacellar-2026-controlling-authority/controlling-authority.pdf) (22 pages) · Entry: [entry.md](../07-bacellar-2026-controlling-authority/entry.md)

Page numbers are positions in the PDF file, not the numbers printed on the pages. Each "PDF p. N" link opens that page of the paper.

## Contents

- [Page 1](#page-1) ([PDF p. 1](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=1)): Title and author; Abstract; 1 Introduction (start)
- [Page 2](#page-2) ([PDF p. 2](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=2)): 1 Introduction (running example, Contributions); 2 Problem Formalization; 2.1 Temporally Ordered Knowledge Bases
- [Page 3](#page-3) ([PDF p. 3](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=3)): 2.1 (continued): Definitions 2–5; Domain examples (start)
- [Page 4](#page-4) ([PDF p. 4](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=4)): Domain examples (continued); 2.2 Temporal Compliance Accuracy; 2.3 Four TC-MQA Hop Types; 2.4 Generalized CAR Variants (Definitions 8–10)
- [Page 5](#page-5) ([PDF p. 5](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=5)): 2.4 (Definition 10 end, Definition 11); 3 Theorems (summary table, Assumption 1); 3.1 Theorem 1 — Objective Mismatch
- [Page 6](#page-6) ([PDF p. 6](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=6)): 3.2 Theorem 4 — Correctness; 3.3 Theorem 2 — Closure Necessity; 3.4 Theorem 3 — Construction (start)
- [Page 7](#page-7) ([PDF p. 7](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=7)): 3.4 Theorem 3 (continued), Corollaries 2–3; 3.5 Proposition 2 — Scope-Indexed Algorithm Ceiling (start)
- [Page 8](#page-8) ([PDF p. 8](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=8)): 3.5 Proposition 2 (proof end), Corollary 4; 3.6 Proposition 3 — Frontier Recovery Complexity; Remarks 3–4; 3.7 Proposition 1 — Authority Error Factorization (start)
- [Page 9](#page-9) ([PDF p. 9](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=9)): 3.7 Proposition 1 (continued), Lemma 1, corollaries; 4 FINSUPERQA: A TC-MQA Benchmark (Table 1)
- [Page 10](#page-10) ([PDF p. 10](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=10)): 5 Systems; 6 Experiments; 6.1 Setup; 6.2 Main Results; 6.3 Entity-Scope Contamination and the RSSG (start)
- [Page 11](#page-11) ([PDF p. 11](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=11)): Table 2 (main FinSuperQA results); Table 3 (contamination); Table 4 (vocabulary gap); 6.3 (end); 6.4 Vocabulary Gap in Real-World Data; 6.5 End-to-End Retrieval on Real GHSA Advisories (start)
- [Page 12](#page-12) ([PDF p. 12](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=12)): 6.5 End-to-End Retrieval on Real GHSA Advisories (systems, Table 5, results)
- [Page 13](#page-13) ([PDF p. 13](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=13)): 6.5 (end: MTEB point); 6.6 Two-Stage Pipeline for Free-Form Queries (Table 6, results, HyDE, Stage-1 ablation start)
- [Page 14](#page-14) ([PDF p. 14](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=14)): 6.6 (continued: Stage-1 ablation end, cross-encoder reranker, CAR versus production lookup, scale amplifies error, Table 7); 6.7 Two-Stage Pipeline and Domain Adaptation (start)
- [Page 15](#page-15) ([PDF p. 15](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=15)): 6.7 Two-Stage Pipeline and Domain Adaptation (Table 8); 6.8 Synthetic Cross-Domain Validation (Table 9); 6.9 End-to-End Retrieval on Public SCOTUS Overruling Pairs (start)
- [Page 16](#page-16) ([PDF p. 16](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=16)): Table 10 (SCOTUS); 6.9 (end); 6.10 End-to-End Retrieval on FDA Drug Recall Enforcement Actions (Table 11); 6.11 Downstream LLM Answer Quality (setup)
- [Page 17](#page-17) ([PDF p. 17](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=17)): 6.11 (classification, results, Table 12); 6.12 Real-World Benchmark Summary (Table 13); 7 Related Work (Multi-hop QA, Temporal RAG)
- [Page 18](#page-18) ([PDF p. 18](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=18)): 7 Related Work (continued: legal/regulatory temporal reasoning, supersession-aware retrieval, temporal KGs, RAG limitations); 8 Research Program (start)
- [Page 19](#page-19) ([PDF p. 19](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=19)): 8 Research Program (end); 9 Limitations; 10 Conclusion (start)
- [Page 20](#page-20) ([PDF p. 20](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=20)): 10 Conclusion (end); References (start)
- [Page 21](#page-21) ([PDF p. 21](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=21)): References (end); Appendix A Supersession Rules R1–R10 (Table 14); Appendix B Query Templates; Appendix C Implementation Details; Appendix D Domain Adapters and Scorer Interface (start)
- [Page 22](#page-22) ([PDF p. 22](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=22)): Appendix D Domain Adapters and Scorer Interface (end)

## Page 1

[PDF p. 1](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=1)

**Sections on this page:** Title and author; Abstract; 1 Introduction (start)

### Summary
- Title: "Controlling Authority Retrieval: A Missing Retrieval Objective for Authority-Governed Knowledge", by Andre Bacellar (arXiv:2604.14488v3 [cs.IR], 28 Apr 2026).
- Core problem: in domains where knowledge accumulates under formal authority (law, drug regulation, software security), a later document can formally void an earlier one while being semantically distant from it. This is formalised as Controlling Authority Retrieval (CAR): recover the active frontier front(cl(A_k(q))) of the authority closure of the semantic anchor set. The abstract calls this a different mathematical problem from argmax_d s(q,d).
- The abstract names two central results. Theorem 4 gives necessary and sufficient conditions for TCA(R,q) = 1 (frontier inclusion plus no-ignored-superseder), independent of how R was produced. Proposition 2 gives a worst-case ceiling for scope-indexed algorithms: TCA@k <= phi(q) * R_anchor(q), proved by an adversarial permutation over kappa(q) indistinguishable authority chains.
- Supporting results in the abstract:
  - Theorem 1: TCA and Recall@k decouple. A corollary gives TCA@k = 0 when N+(q) >= k, which the paper uses to explain why larger dense models do worse.
  - Theorem 2: closure necessity, i.e. a system must do proactive entity-scoped search.
  - Theorem 3: decomposition into anchor discovery plus authority resolution.
  - Proposition 1: the factorisation TCA = R_anchor * phi * R_frontier.
  - Proposition 3: an Omega(|R_sigma|) oracle lower bound, against the RSSG's O(|R_sigma|^2 * m) implementation cost.
- Real-world numbers (Dense TCA@5 versus two-stage): security advisories 0.270 vs 0.975; SCOTUS overruling pairs 0.172 vs 0.926; FDA drug records 0.064 vs 0.774.
- In a GPT-4o-mini test, Dense RAG produces explicit "not patched" claims for 39% of queries where a patch exists; Two-Stage cuts this to 16%. The author releases four datasets, domain adapters and a scorer (github.com/andremir/car-retrieval).
- Introduction: later facts override earlier ones (overruled precedents, FDA recalls superseding approvals, security patches voiding disclosures, blackouts overriding compliance clearances). RAG ranks by semantic relevance and says nothing about supersession. For example, it retrieves the drug approval, not the recall notice.
- The running example begins: "Is the prototype pollution vulnerability in lodash still unpatched?"

### Key terms / numbers
- CAR target: front(cl(A_k(q)))
- TCA = Temporal Compliance Accuracy (defined on p. 4)
- Dense / Two-Stage TCA@5: GHSA 0.270 / 0.975; SCOTUS 0.172 / 0.926; FDA 0.064 / 0.774
- GPT-4o-mini "not patched" error rate: 39% (Dense) vs 16% (Two-Stage)

## Page 2

[PDF p. 2](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=2)

**Sections on this page:** 1 Introduction (running example, Contributions); 2 Problem Formalization; 2.1 Temporally Ordered Knowledge Bases

### Summary
- Running example, continued: the CVE disclosure matches the query ("lodash", "prototype pollution", "unpatched") and says no fix is available. The correct answer needs the patch release note published two months later. In a 2,300-document corpus, that patch note ranks 420th by dense similarity because its vocabulary ("release", "fixed in version 4.17.12") does not overlap with the query. Dense retrieval therefore gets Recall@5 = 0 for the patch note and TCA = 0.
- Contributions:
  - (1) Formalisation. This covers the CAR target, the operators cl(.) and front(.), and the quantities Delta(q) (semantic-authority divergence), phi(q) (scope identifiability) and kappa(q) (scope ambiguity ratio). It also covers the TCA metric and an entity-scope axiom.
  - (2) Primary theory: Theorem 4 (characterisation) and Proposition 2 (scope identifiability upper bound).
  - (3) Supporting theory: Theorems 1–3, Proposition 1 with Lemma 1, Proposition 3, and four generalised CAR definitions (8–11) posed as open problems.
  - (4) Empirical validation on GHSA, SCOTUS and FDA, the GPT-4o-mini downstream test, released datasets, and seven open directions in Sec. 8.
- Definition 1: a temporally ordered KB K = {d1..dn}. Each document has a timestamp, an entity scope d.sigma ⊆ Sigma, and text. A supersession rule R induces d1 ~> d2 ("d2 supersedes d1") when the type pair is in R's type pairs, d2.time > d1.time, and R.scope(d1,d2) = True. The relation ~> is the transitive closure over all rules. A document is active if nothing in K supersedes it.
- Entity-scope axiom: a rule may fire only if d1.sigma ∩ d2.sigma ≠ ∅, so supersession never links documents with disjoint entity scopes. The proof of Theorem 2 uses this axiom.
- Definition 2 (start): a task is a controlling authority task if the correct document is not the most semantically relevant one but the document that controls the relevant one under a formal precedence or supersession relation.

### Key terms / numbers
- d1 ~> d2: d2 supersedes d1
- Patch note rank in the running example: 420th of about 2,300 documents

## Page 3

[PDF p. 3](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=3)

**Sections on this page:** 2.1 (continued): Definitions 2–5; Domain examples (start)

### Summary
- Definition 2, continued: controlling authority tasks are a proper subset of retrieval tasks with three properties:
  - (i) An authoritative ordering ~> exists that is independent of semantic similarity. It can be any strict partial order; time is one instance, but authority can also be non-temporal, such as statutory hierarchy over case law or ontological subsumption.
  - (ii) The query vocabulary aligns with a non-controlling document (the anchor).
  - (iii) The controlling document uses distinct vocabulary.
- Definition 3: the authority closure is cl(A) = A ∪ {d' : ∃ d ∈ A, d ~> d'}. The active frontier is front(S) = the elements of S that no element of S supersedes. The author describes both as standard order-theory constructions. The claimed contribution is showing that standard retrieval optimises neither of them.
- Eq. (1), standard retrieval: R*_k(q) = argmax over |R| = k of the summed s(q,d). Eq. (2), CAR target: C*_k(q) = front(cl(A_k(q))), where A_k(q) is the top-k anchor set. Neither cl nor front can be expressed as a relevance ranking.
- Definition 4, semantic-authority divergence: Delta(q) = s(q,d1) − max over c ∈ F(q) of s(q,c), where d1 is the top-scoring document and F(q) = front(cl({d1})). Delta >= 0 always. Delta = 0 means standard retrieval suffices. When Delta > 0, every standard ranker prefers d1. F(q) can contain more than one element.
- Definition 5: D_sigma(q) is the set of documents sharing the query's scope, and kappa(q) = |D_sigma(q)| / |cl(A(q))| >= 1. Scope identifiability is phi(q) = min(1, 1/kappa(q)), which lies in (0,1]. phi = 1 means the scope identifies a single authority chain. phi < 1 means several chains share the scope, so rule-based disambiguation is needed. kappa is estimated from corpus metadata, and the RSSG builds the supersession graph over the retrieved neighbourhood only.
- Closure violation: some d in R has d ~> d' with d' not in R. The page notes that a system can get the answer right (Acc = 1) while having a closure violation (TCA = 0), and says TCA is designed to detect this gap.
- First domain example (legal): Dobbs (2022) supersedes Roe v. Wade (1973), under the rule LATER RULING ~> PRIOR RULING on the same constitutional question.

### Key terms / numbers
- cl(A), front(S), Delta(q), kappa(q), phi(q) = min(1, 1/kappa(q))
- Eq. (1) standard retrieval vs Eq. (2) CAR target

## Page 4

[PDF p. 4](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=4)

**Sections on this page:** Domain examples (continued); 2.2 Temporal Compliance Accuracy; 2.3 Four TC-MQA Hop Types; 2.4 Generalized CAR Variants (Definitions 8–10)

### Summary
- Further domain examples:
  - Incident response: SYSTEM RESTORED supersedes SYSTEM DOWN for the same host.
  - Software security: CVE PATCH RELEASED supersedes VULNERABILITY DISCLOSED for the same CVE ID.
  - Drug regulation: FDA RECALL supersedes DRUG APPROVAL for the same compound.
  - Compliance (the paper's own instantiation): BLACKOUT ANNOUNCED supersedes PRE CLEARANCE APPROVED for the same ticker.
- Definition 6 (TC-MQA instance): a tuple (K, Q, a*), where a* = f(active documents of K) is a deterministic answer.
- Definition 7 (TCA and ProvRec):
  - ANSWERCORRECT = 1[â = a*].
  - NOIGNOREDSUPERSEDER: every superseded document in R has at least one of its superseders also in R.
  - TCA = ANSWERCORRECT ∧ NOIGNOREDSUPERSEDER.
  - ProvRec is the fraction of gold documents in R, regardless of supersession.
  - TCA measures compliance-safe retrieval; ProvRec measures archival completeness.
- Remark 1: TCA needs only a supersession relation and a gold answer function, so it applies to any domain where documents have a formal validity lifecycle.
- Hop types:
  - T0: no supersession (ordinary single-hop retrieval).
  - T1: 2-hop direct supersession d1 ~> d2. The answer needs d2, which may be distant from the query.
  - T2: 3-hop chain d1 ~> d2 ~> d3, where the full chain is needed for TCA = 1.
  - T3: 3-hop cross-provenance. Here d3 comes from a different source (session, jurisdiction or team) but shares the entity scope.
  - Query templates are in Appendix B.
- Generalised variants (each relaxes one component of front(cl(A_k(q)))):
  - Definition 8, Latent-Scope CAR: the scope is a latent variable with posterior p(sigma|q). The target is the expectation over sigma, or a MAP approximation. The page calls the 22.6% gap below the FDA ceiling of 77.4% an empirical instance of this regime.
  - Definition 9, Probabilistic-Authority CAR: edges carry confidence pi(d,d') and closure is taken at threshold theta. The safe frontier front_alpha(S) contains the documents with Pr[maximal] >= alpha. This arises when edges must be inferred from text.
  - Definition 10, Multi-Authority CAR (start): m coexisting authority relations, such as chronology, jurisdiction and exception. The joint closure cl∪(A) unions over all of them, and the frontier must satisfy all m dominance relations, which forms a lattice.

### Key terms / numbers
- TCA = ANSWERCORRECT ∧ NOIGNOREDSUPERSEDER
- ProvRec = fraction of gold documents retrieved
- Hop types T0 / T1 / T2 / T3 (0 / 1 / 2 / 2 hops; T3 cross-provenance)
- cl_pi(A) = A ∪ {d' : ∃ d ∈ A, pi(d,d') >= theta}

## Page 5

[PDF p. 5](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=5)

**Sections on this page:** 2.4 (Definition 10 end, Definition 11); 3 Theorems (summary table, Assumption 1); 3.1 Theorem 1 — Objective Mismatch

### Summary
- Multi-authority CAR covers law (jurisdiction × chronology × exception), drug regulation (approval × recall × class-level black-box warning) and policy systems (version × source trust × exception grant).
- Definition 11, Streaming CAR: as documents arrive, a new d_new with d_old ~> d_new removes d_old from the frontier. The goal is to maintain front(cl(A_k(q))) in sublinear amortised time per query. Each insertion invalidates at most |front| cached retrievals.
- A summary table assigns each result a role:
  - Theorem 4 (correctness): necessary and sufficient conditions on R.
  - Proposition 2 (limit): the phi(q) ceiling.
  - Theorem 3 with Corollary 3 (construction): two-stage is sufficient when phi = 1.
  - Proposition 3 (cost): Omega(|R_sigma|) lower bound vs RSSG O(|R_sigma|^2 m).
  - Theorems 1–2, Proposition 1 and Lemma 1: context and synthesis.
- Assumption 1 (standing assumptions):
  - (i) static corpus;
  - (ii) deterministic, time-invariant authority relation;
  - (iii) a single partial order;
  - (iv) recoverable scope (perfect extractor, or phi computable from metadata);
  - (v) deterministic answer function f;
  - (vi) the algorithm models of Definitions 14–15.
  - Definitions 8–10 relax (ii)–(iv).
- Definition 12: a relevance-based retriever ranks by s(Q, d.text) without access to ~> or timestamps.
- Theorem 1 (Objective Mismatch): for any relevance-based retriever, any k >= 1 and any epsilon > 0, there is a CAR instance with Delta > 0 where TCA < epsilon while Recall@k = 1.
  - Proof construction: a target d1, n−1 similar-vocabulary distractors with other scopes, and a vocabulary-distinct superseder d*. Then Pr[d* in top-k] <= k/n → 0, and choosing n > k/epsilon gives TCA < epsilon.
- Corollary 1: with N+(q) = the number of documents scoring above the controlling document c*, a deterministic relevance ranker has TCA@k = 0 whenever N+(q) >= k.
  - If a fraction p of documents outscores c*, then E[N+] = p(N−1), so the condition holds with probability → 1 as N grows. The page says this explains the scale-harm pattern in Table 7.

### Key terms / numbers
- Theorem 1: TCA < epsilon with Recall@k = 1 when Delta > 0
- Corollary 1: TCA@k = 0 if N+(q) >= k; E[N+] = p(N−1)

## Page 6

[PDF p. 6](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=6)

**Sections on this page:** 3.2 Theorem 4 — Correctness; 3.3 Theorem 2 — Closure Necessity; 3.4 Theorem 3 — Construction (start)

### Summary
- Theorem 4 (CAR-Correctness Characterization): R achieves TCA(R,q) = 1 iff both of these hold:
  - (i) Frontier inclusion: front(cl(A_k(q))) ⊆ R.
  - (ii) No ignored superseder: every superseded document in R has some superseder in R.
  - The conditions hold regardless of the retrieval method.
- Proof sketch. (⇒): AnswerCorrect requires f to evaluate over the complete active frontier, and (ii) follows directly from Definition 7. (⇐): (i) gives AnswerCorrect = 1 and (ii) is NoIgnoredSuperseder.
- Note on strength: condition (ii) needs only one superseder per superseded document, not all of them. For the chain d1 ~> d2 ~> d3, R = {d1, d3} is TCA-correct without d2. Requiring every intermediate member would be sufficient but not necessary.
- Definition 13: anchor-based entity search promotes later same-scope events only when a triggering anchor is already in the initial retrieval. Proactive entity search retrieves entity-scoped events independently of the initial retrieval.
- Theorem 2 (Closure Necessity): a system with TCA = 1 on all TC-MQA instances, including Theorem 1's family, must do proactive entity-scoped search. It has to retrieve d* via d*.sigma or d*.time, independently of s(Q, d*.text). The proof uses the entity-scope axiom.
- Remark 2 (fine-tuned encoders): a bi-encoder fine-tuned on (Q, d*) pairs can get TCA > 0 on its training examples by implicitly learning entity-scope conditioning. The author calls this a learned form of proactive entity search, not a counterexample. Adding vocabulary-disjoint superseders the encoder has never seen restores the impossibility.
- Theorem 3 (Decomposition), start: under identifiable scope keys (sigma injective over query-relevant documents), CAR decomposes into steps. Step (i) is anchor discovery, A = {d : s(Q,d) >= theta}; the remaining steps continue on p. 7.

### Key terms / numbers
- Theorem 4 conditions: frontier inclusion + no ignored superseder
- Example: R = {d1, d3} is valid for the chain d1 ~> d2 ~> d3

## Page 7

[PDF p. 7](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=7)

**Sections on this page:** 3.4 Theorem 3 (continued), Corollaries 2–3; 3.5 Proposition 2 — Scope-Indexed Algorithm Ceiling (start)

### Summary
- Theorem 3, remaining steps:
  - (ii) Authority resolution: cl(A) via entity-indexed lookup.
  - (iii) Active-status filtering: front(cl(A)).
- Which steps are necessary:
  - Steps (i) and (ii) are each necessary; omitting either gives TCA = 0 on T1.
  - Step (iii) is not necessary for TCA = 1, but the page says it is necessary for LLM answer quality, because exposing superseded evidence causes confident wrong answers (Table 12).
- The two-stage pipeline achieves TCA@k = Pr[anchor d1 ∈ Stage-1 top-k]. The page states this is the exact upper bound when Delta > 0: no system can beat Stage-1 anchor recall.
- Proof outline:
  - Upper bound: by Theorem 2, reaching c* requires entity search triggered by d1, and d1 can only enter through relevance retrieval.
  - Attainment: entity lookup finds every c* once d1 is retrieved.
  - Necessity of steps (i) and (ii): without them, retrieval falls back to relevance-only and TCA = 0 by Theorem 1.
  - Non-necessity of step (iii): returning all of cl(A) still satisfies both conditions of Theorem 4.
- Corollary 2 (Two-Stage Identity): on T1 with entity-disjoint corpora (phi = 1), TCA@k = Anchor Recall@k1. Improving Stage 1 directly raises TCA; improving the entity lookup adds nothing once Stage 1 has the anchor.
- Corollary 3 (Achievability): if phi(q) = 1 and d1 is in the Stage-1 top-k1, then two-stage achieves TCA = 1. Here kappa = 1, so there is a single chain, the unique c* is found and filtered, and both conditions of Theorem 4 hold.
- Definition 14: an algorithm is scope-indexed if its promotion function depends only on {d.sigma, d.time} of retrieved documents plus corpus scope statistics, with no access to rules R1..Rm or to ~>.
- Proposition 2: for any scope-indexed algorithm, deterministic or randomised, TCA@k <= phi(q) * R_anchor(q), and the bound is tight.
  - Proof start: given the anchor, the kappa(q) >= 2 chains in D_sigma(q) have the same (sigma, time) marginals, so the algorithm cannot tell them apart.

### Key terms / numbers
- Two-stage: TCA@k = Pr[d1 ∈ Stage-1 top-k1]
- Proposition 2: TCA@k <= phi(q) · R_anchor(q)

## Page 8

[PDF p. 8](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=8)

**Sections on this page:** 3.5 Proposition 2 (proof end), Corollary 4; 3.6 Proposition 3 — Frontier Recovery Complexity; Remarks 3–4; 3.7 Proposition 1 — Authority Error Factorization (start)

### Summary
- Adversarial permutation argument: if chain labels are permuted across all kappa(q)! permutations, the algorithm's view stays identical. It can therefore be correct on at most a 1/kappa(q) fraction of them, so Pr[correct | anchor] <= phi(q) on the worst-case instance.
- Tightness of Proposition 2: for kappa = 1, two-stage achieves the bound (Corollary 3). For kappa > 1, a uniform random guess achieves 1/kappa.
- Corollary 4: the RSSG is not scope-indexed, because it reads the authority rules directly. When the rules identify the correct chain (R_frontier = 1), it achieves TCA = R_anchor. The contamination recovery 0.652 → 0.776 (Table 3) is read as R_frontier rising from near zero (timestamp-only) toward the R_anchor ceiling.
- Definition 15: an authority-comparison oracle C(d1,d2) answers single-pair supersession queries in O(1).
- Proposition 3, with h = maximum chain depth and |R_sigma| = the number of retrieved in-scope documents:
  - (i) When phi = 1, the minimum is |A_k(q) ∩ D_sigma(q)| entity lookups, one per anchor, which Stage 2 achieves.
  - (ii) When phi < 1, the lower bound is Omega(|R_sigma|) oracle calls. The RSSG, which has no oracle, needs O(|R_sigma|^2 · m) rule checks. The paper describes this as an upper bound on its implementation cost, not a matching lower bound.
  - (iii) With known chain structure, BFS needs O(h · |R_sigma|) oracle calls.
- Remark 3: on an entity-disjoint corpus, anchor probing alone gets TCA = 1.000 on T0–T3. The RSSG helps on contaminated corpora by using rules R1–R10 to demote same-entity distractors (+12.4 pp on T3, Table 3).
- Remark 4: when phi < 1, timestamp ordering alone fails. A same-scope distractor that is later than c* gets picked, giving TCA = 0. Disambiguation needs a reachability check from d1 under ~>, which is the RSSG's role.
- Proposition 1 (start): for a two-stage system, TCA(q) = R_anchor(q) · phi(q) · R_frontier(q).

### Key terms / numbers
- RSSG = Retrieved-Set Supersession Graph
- Complexity: Omega(|R_sigma|) lower bound; RSSG O(|R_sigma|^2 · m); BFS O(h · |R_sigma|)
- Contaminated T3: 0.652 → 0.776

## Page 9

[PDF p. 9](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=9)

**Sections on this page:** 3.7 Proposition 1 (continued), Lemma 1, corollaries; 4 FINSUPERQA: A TC-MQA Benchmark (Table 1)

### Summary
- Factor definitions:
  - R_anchor = Pr[d1 ∈ Stage-1 top-k1].
  - phi(q) = Pr[correct chain identified | anchor retrieved].
  - R_frontier = Pr[frontier correctly resolved | scope identified].
  - The proof is the chain rule of conditional probability over nested events E_a ⊇ E_a∩E_s ⊇ E_a∩E_s∩E_f. phi is identified with Pr[E_s | E_a] via the adversarial argument of Proposition 2.
- Lemma 1 (Failure Mode Separability): for each factor there are instances where that factor is < 1 and the other two equal 1. The page gives one example per factor:
  - FinSuperQA T1 with a BM25 Stage 1 (R_anchor ≈ 0.978).
  - Contaminated FinSuperQA with RSSG (phi = 1/2, R_frontier = 1).
  - T2/T3 with a shallow entity index (R_frontier < 1).
- Corollaries of the factorisation:
  - (a) Entity-disjoint corpora: TCA = R_anchor.
  - (b) Contaminated corpora: TCA falls below R_anchor, and R_frontier rises from near zero to 0.776 with RSSG (+12.4 pp, Table 3).
  - (c) FDA: the corpus average E[phi(q)] = 0.774 is the 77.4% ceiling, i.e. the fraction of queries with kappa = 1. The page calls this a property of the corpus, not of the retrieval system.
- FinSuperQA instantiates TC-MQA for SEC Rule 204A-1 employee trading compliance.
  - Entity scope is sigma = {(emp_id, ticker)}, and supersession follows rules R1–R10 (Appendix A).
  - Ground-truth answers are derived algorithmically from the active events, which avoids annotation ambiguity.
- Construction details:
  - There are 1,000 examples, each with a unique (employee, ticker) pair drawn from a pool of 6,000 (an entity-disjoint design).
  - The shared corpus has 12,250 events: 2,250 gold plus 10 distractors per example.
  - Distractors come in three types: same employee with a different ticker, a different employee with the same ticker, and random.
  - A contaminated variant relaxes disjointness (Sec. 6.3).
- Table 1: T0–T3 each have 250 examples. Average KB events are 1.0 / 2.0 / 3.0 / 3.0 and supersession hops are 0 / 1 / 2 / 2. Only T3 is cross-provenance. The shared corpus has 12,250 events.

### Key terms / numbers
- TCA = R_anchor · phi · R_frontier
- FDA ceiling E[phi] = 0.774
- FinSuperQA: 1,000 examples; 12,250 events; 250 per hop type

## Page 10

[PDF p. 10](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=10)

**Sections on this page:** 5 Systems; 6 Experiments; 6.1 Setup; 6.2 Main Results; 6.3 Entity-Scope Contamination and the RSSG (start)

### Summary
- Baselines:
  - BM25 (k1 = 1.5, b = 0.75) and TF-IDF cosine.
  - Dense (MiniLM sentence-transformer).
  - Oracle, which ranks gold documents first.
- DENSERERANK: dense retrieval followed by promotion of the superseders of top-20 events, using ground-truth supersession edges. It can only re-rank what dense retrieval already surfaced. The paper calls it the strongest re-ranking baseline.
- TWOSTAGE (anchor probe): dense top-20, then entity extraction from the query. For each entity-matched event, it looks up later same-scope events in the full-corpus entity index and promotes them.
  - It implements the three steps of the Decomposition Theorem, with the frontier determined by timestamp.
  - It gets TCA = 1.000 on entity-disjoint corpora.
- TWOSTAGE+RSSG (the author's system): after the entity probe, it applies rules R1–R10 to all retrieved entity-scoped events, without access to the gold KB, to decide which are active. This handles kappa > 1 (+12.4 pp on T3).
- Setup: shared 12,250-event corpus, k = 5, 10 distractors; metrics are TCA, Acc, R@5 and ProvRec.
- Main results:
  - BM25, TF-IDF and Dense all score TCA = 0.000 on T1. The superseding blackout ranks about 450th on average, while Recall@5 is about 0.45–0.62.
  - MiniLM (22M parameters, R@5 = 0.450) also fails, which the author takes to mean the gap is not a TF-IDF artefact.
  - DENSERERANK gets TCA = 0.980 on T2 but 0.000 on T1 and 0.016 on T3.
- TWOSTAGE and TWOSTAGE+RSSG get TCA = 1.000 on all hop types. The author stresses that this is guaranteed by the entity-disjoint design, not an empirical surprise; the benchmark exists to isolate baseline failure.
- Acc vs TCA: TF-IDF has Acc ≈ 0.491 but TCA = 0.012 on T2 ("right answer, wrong reason").
- ProvRec vs TCA: TWOSTAGE+RSSG has TCA = 1.000 but ProvRec = 0.708, because it does not always retrieve the full provenance chain.
- Sec. 6.3 introduces a contaminated corpus (phi < 1) where TCA should degrade via the phi and R_frontier terms. Table 3 tests this.

### Key terms / numbers
- k = 5; 12,250-event corpus
- T1 superseder mean rank ≈ 450
- DENSERERANK T2 TCA = 0.980; TF-IDF T2 TCA = 0.012 with Acc ≈ 0.491
- TWOSTAGE+RSSG ProvRec = 0.708

## Page 11

[PDF p. 11](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=11)

**Sections on this page:** Table 2 (main FinSuperQA results); Table 3 (contamination); Table 4 (vocabulary gap); 6.3 (end); 6.4 Vocabulary Gap in Real-World Data; 6.5 End-to-End Retrieval on Real GHSA Advisories (start)

### Summary
- Table 2 (FinSuperQA, k = 5). Columns are R@5 / TCA / Acc / ProvRec, then TCA for T0 / T1 / T2 / T3. The ordering is consistent with the prose on p. 10. Check the cell values against the PDF before citing them.

  | System | R@5 | TCA | Acc | ProvRec | T0 / T1 / T2 / T3 |
  |---|---|---|---|---|---|
  | BM25 | 0.607 | 0.305 | 0.503 | 0.607 | 1.000 / 0.000 / 0.216 / 0.004 |
  | TF-IDF | 0.621 | 0.254 | 0.491 | 0.621 | 1.000 / 0.000 / 0.012 / 0.004 |
  | Dense | 0.450 | 0.214 | 0.247 | 0.450 | 0.820 / 0.000 / 0.036 / 0.000 |
  | DENSERERANK | 0.333 | 0.499 | 0.499 | 0.333 | 1.000 / 0.000 / 0.980 / 0.016 |
  | TWOSTAGE and TWOSTAGE+RSSG | 0.708 | 1.000 | 1.000 | 0.708 | 1.000 on every hop type |
  | Oracle | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 on every hop type |

  The caption repeats that TwoStage's 1.000 is guaranteed by the entity-disjoint design.
- Table 3 (contaminated corpus with no entity-disjoint guarantee):
  - TWOSTAGE (anchor only): TCA 0.911, T3 0.652.
  - TWOSTAGE+RSSG: TCA 0.942, T3 0.776, i.e. +12.4 pp on T3.
  - The text says RSSG adds +3.1 pp to overall TCA and calls it the robustness layer for production.
- Sec. 6.4 / Table 4: on 120 real security advisories (GHSA + NVD), the query is compared against (a) the disclosure and (b) the patch note.

  | Measure | Query vs disclosure | Query vs patch note |
  |---|---|---|
  | Jaccard | 0.085 | 0.060 |
  | Jaccard, stopwords removed | 0.037 | 0.014 |
  | BM25 score | 9.73 | 6.45 |

  - Disclosures are 1.51× more BM25-relevant than patch notes.
  - The gap is positive in 97.5% of pairs under BM25 and 96.7% under Jaccard.
  - The non-stopword Jaccard shows a 2.6× difference.
  - The author concludes the gap is a property of natural corpora and that it mirrors the synthetic CVEPATCHQA.
- Sec. 6.5 GHSA dataset:
  - 159 real (CVE disclosure, GitHub release note) pairs across all severities.
  - None of the 159 release notes contains the paired CVE ID.
  - The corpus combines 159 disclosures, 159 release notes and 2,000 synthetic disclosure distractors (2,318 documents).

### Key terms / numbers
- Contaminated T3: 0.652 → 0.776 (+12.4 pp); overall +3.1 pp
- BM25 relevance ratio disclosure : patch = 1.51×
- GHSA: 159 pairs; 2,318-document corpus; 0/159 release notes contain the CVE ID

## Page 12

[PDF p. 12](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=12)

**Sections on this page:** 6.5 End-to-End Retrieval on Real GHSA Advisories (systems, Table 5, results)

### Summary
- Systems evaluated:
  - BM25.
  - Dense MiniLM (all-MiniLM-L6-v2, 22M).
  - Dense E5-large (e5-large-v2, 335M, MTEB top-10).
  - HyDE: Llama 3.3 70B writes a hypothetical patch note, which MiniLM then embeds.
  - Regex-NER Probe: two regular expressions extract the package name and CVE ID, followed by an entity-indexed lookup with no oracle labels.
  - TCA@k = 1 iff the real patch note is in the top-k.
- Table 5 (159 GHSA pairs, 2,318 documents), TCA@5 / @10 / @20 and mean / median rank:

  | System | TCA@5 | TCA@10 | TCA@20 | Mean rank | Median rank |
  |---|---|---|---|---|---|
  | BM25 | 0.641 | 0.730 | 0.761 | 144.4 | 3 |
  | Dense MiniLM | 0.132 | 0.157 | 0.214 | 1,234 | 1,847 |
  | Dense E5-large | 0.069 | 0.120 | 0.170 | 1,113 | 1,246 |
  | HyDE | 0.151 | 0.170 | 0.170 | 1,283 | 1,577 |
  | Regex-NER Probe | 1.000 | 1.000 | 1.000 | 2.0 | 2 |

- Wilson 95% CIs at TCA@5:
  - E5-large: [0.038, 0.119].
  - MiniLM: [0.087, 0.194].
  - HyDE: [0.103, 0.216].
  - Regex-NER: [0.977, 1.000].
- E5-large scores worse than MiniLM. The author's explanation is that better semantic matching ties CVE-framed queries more tightly to CVE-framed disclosures.
- HyDE's hypothetical patch note includes the CVE ID in 159/159 cases, which puts it closer to disclosures. The author argues that adding 70B parameters does not change this structurally, and that the gap between HyDE and Regex-NER is architectural.
- Regex-NER reaches 1.000 because the structured query template allows 100% accurate extraction. The page presents entity-indexed retrieval as practical, needing no fine-tuning, cross-encoder or oracle labels.
- The author's framing:
  - Dense retrieval fails on 87% of real T1 security queries, which are high-Delta(q) queries.
  - Standard benchmarks predict TCA in the wrong direction: E5-large (MTEB top-10) is 9.3× worse than BM25 (0.069 vs 0.641).

### Key terms / numbers
- E5-large TCA@5 = 0.069; MiniLM 0.132; HyDE 0.151; BM25 0.641; Regex-NER 1.000
- Dense fails 87% of real T1 security queries

## Page 13

[PDF p. 13](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=13)

**Sections on this page:** 6.5 (end: MTEB point); 6.6 Two-Stage Pipeline for Free-Form Queries (Table 6, results, HyDE, Stage-1 ablation start)

### Summary
- The paper argues that MTEB, BEIR and standard recall@k benchmarks cannot detect this failure mode, because they reward query–document similarity, which is exactly what fails when the target is vocabulary-disjoint.
- Free-form queries: Llama 3.3 70B (via Nebius) wrote one natural-language question per GHSA pair, at most 50 words, describing the vulnerability without the CVE ID or the structured template. All 159 were verified by regex to contain no CVE-ID string.
- Key observation: BM25 finds the disclosure reliably from free-form queries (recall@1 = 91.8%, @5 = 97.5%) but not the patch note (TCA@5 = 0.138). The gap lies between the query and the patch note, not between the query and the disclosure.
- Two-stage pipeline:
  - Stage 1: BM25 top-k1.
  - Stage 2: for each disclosure retrieved, its CVE-ID metadata is used as a key into the entity index to fetch the paired patch note.
  - Patch candidates are ranked first, in Stage-1 order.
- Table 6 (159 GHSA pairs, free-form queries), Disc@5 / TCA@5 / TCA@10 / mean rank:
  - BM25: 0.975 / 0.138 / 0.214 / 609.
  - MiniLM: 0.937 / 0.270 / 0.365 / 764.
  - E5-large: 0.962 / 0.252 / 0.321 / 799.
  - HyDE: TCA@5 0.151; the other columns are blank.
  - Two-Stage (k1 = 5): 0.975 / 0.975 / — / 43.2.
- Two-Stage TCA@5 = 0.975 is 3.6× the best baseline (MiniLM, 0.270) and within 2.5 pp of Regex-NER on structured queries. TCA@k equals Disc@k exactly.
- Raising k1 from 5 to 20 does not change TCA@5 (0.9748). The 4 remaining failures all have the disclosure at BM25 rank >= 9:
  - 3 queries are too generic, e.g. "Has the issue with improper validation been fixed?".
  - 1 is a niche npm package with no BM25 overlap.
- HyDE on free-form queries gives TCA@5 = 0.151, the same as on structured queries. The generated note inherits vulnerability vocabulary, and the author notes the LLM cannot predict an unknown vendor's release-note wording.
- Stage-1 ablation (start): BM25 has the highest disclosure recall at every cutoff (Disc@1 = 91.8%, Disc@5 = 97.5%), which the author takes as validating BM25 as the preferred Stage-1 retriever.

### Key terms / numbers
- Free-form BM25: disclosure recall@1 = 91.8%, @5 = 97.5%; patch TCA@5 = 0.138
- Two-Stage TCA@5 = 0.975 (3.6× MiniLM's 0.270)

## Page 14

[PDF p. 14](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=14)

**Sections on this page:** 6.6 (continued: Stage-1 ablation end, cross-encoder reranker, CAR versus production lookup, scale amplifies error, Table 7); 6.7 Two-Stage Pipeline and Domain Adaptation (start)

### Summary
- Cross-encoder reranker: (BM25 top-20 ∪ Dense top-20) passed to ms-marco-MiniLM-L-6-v2, keeping the top 5. It gets TCA@5 = 0.233 on the free-form queries, 4.2× worse than Two-Stage (0.975). The gold patch note is rarely in the candidate pool, so reranking cannot recover it.
- CAR versus production lookup (OSV.dev), on the same 159 pairs:
  - Mode 1 (known anchor: the query is the full disclosure text): BM25 TCA@5 = 0.164 and Two-Stage 1.000. Only 6/159 disclosures (3.77%) had a CVE string that regex could extract, so OSV.dev got TCA@5 = 0.006.
  - OSV.dev queried with ground-truth CVE IDs: it indexes 23/159 (14.5%) of the GHSA CVEs, giving TCA@5 = 0.088 overall and 0.609 on the indexed pairs.
  - Mode 2 (free-form, no CVE ID): OSV.dev and regex probes are 0% applicable, while Two-Stage reaches 0.975.
  - The author calls the gap categorical: production tools solve a different problem (known anchor → check supersession).
- Table 7, scale (Disc@5 / TCA@5):

  | Model | Size | Disc@5 | TCA@5 |
  |---|---|---|---|
  | MiniLM | 22M | 0.962 | 0.283 |
  | E5-small | 33M | 0.987 | 0.264 |
  | E5-base | 109M | 0.950 | 0.239 |
  | E5-large | 335M | 0.956 | 0.214 |
  | BGE-small | 33M | 0.981 | 0.252 |
  | BGE-base | 109M | 0.975 | 0.283 |
  | BGE-large | 335M | 0.987 | 0.283 |
  | Two-Stage (BM25 + entity index) | — | 0.975 | 0.975 |

- Findings:
  - No dense model exceeds 0.283.
  - The E5 family declines monotonically with size.
  - The BGE family is non-monotone but plateaus at the same 0.283 ceiling.
  - The author concludes that scale is irrelevant when the architecture is wrong. Two-Stage is described as 3.4× better than any dense baseline, with no trained parameters.
- Sec. 6.7 starts by restating that Theorem 3 implies a clean two-stage architecture.

### Key terms / numbers
- Cross-encoder TCA@5 = 0.233
- OSV.dev: 3.77% applicable in Mode 1 (TCA@5 0.006); 14.5% coverage with oracle IDs (0.088 overall, 0.609 on indexed pairs); 0% in Mode 2
- Dense ceiling TCA@5 = 0.283
- Note: MiniLM shows TCA@5 = 0.283 in Table 7 but 0.270 in Table 6. Both values are reported as printed.

## Page 15

[PDF p. 15](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=15)

**Sections on this page:** 6.7 Two-Stage Pipeline and Domain Adaptation (Table 8); 6.8 Synthetic Cross-Domain Validation (Table 9); 6.9 End-to-End Retrieval on Public SCOTUS Overruling Pairs (start)

### Summary
- Adapting to a new domain needs three attributes: anchor type, superseding type and scope keys. The adapters are described in Appendix D.
- Table 8 reports Stage-1 Rec@5 / BM25 / Two-Stage, all at TCA@5:

  | Domain | Query style | Stage-1 Rec@5 | BM25 | Two-Stage |
  |---|---|---|---|---|
  | Security (real, n=159) | free-form | 0.975 | 0.138 | 0.975 |
  | CVE (synthetic, n=250) | free-form | 0.860 | 0.000 | 0.860 |
  | CVE (synthetic) | + product hint | 1.000† | 0.000 | 0.900 |
  | Legal (synthetic, n=250) | free-form | 0.312 | 0.000 | 0.312 |
  | Legal (synthetic) | + party-name hint | 1.000 | 0.000 | 1.000 |

  - † Product names are shared across CVEs, so product hints cause false anchor retrievals.
- Stage-1 recall is the limiting factor (Corollary 2), so better anchor retrieval translates directly into better TCA.
  - CVE disclosures share attack vocabulary with the questions, giving 86–97.5% Stage-1 recall.
  - Synthetic legal rulings over about 75 doctrines give only 31.2%. Adding one surname per party, without any citation, restores 100%.
- Sec. 6.8: two more synthetic benchmarks, CVEPATCHQA (500 examples) and LEGALPRECEDENTQA (500 examples), each with a T0/T1 split.
  - Table 9 (T1 TCA): BM25/TF-IDF score 0.000 on Finance, CVE and Legal; TWOSTAGE and TWOSTAGE+RSSG score 1.000 on all three.
  - The author's conclusion is that Theorem 1 is structural, not a compliance artefact.
- Legal vocabulary gap: of 82 CourtListener overruling snippets, 88% contain overruling words ("overrule", "abrogate") and 0% contain query words ("good law", "controlling precedent"). Courts write "we overrule X", never "X is no longer good law".
- Sec. 6.9 (start): 122 SCOTUS overruling pairs (244 opinions), seeded from Cornell LII and expanded via Wikipedia's list of overruled decisions.
  - Queries take the form "Is Plessy v. Ferguson still good law and controlling precedent?".
  - Each opinion is prefixed with its case name and citation, so case slugs are unique and TCA@5 equals Stage-1 anchor recall@5.
- SCOTUS results (start):
  - BM25 direct: 0.893 [0.826, 0.936], because overruling opinions cite the case they overrule.
  - Dense direct: 0.172 [0.115, 0.249].
  - Two-Stage with a Dense anchor: 0.926 [0.865, 0.961], +3.3 pp over BM25 with overlapping CIs, so the difference is not statistically distinguishable at n = 122.
  - The +75.4 pp gain over Dense reflects Dense's structural failure.

### Key terms / numbers
- Domain adapter = (anchor_type, superseding_type, scope_keys)
- Synthetic legal Stage-1 recall: 31.2% → 100% with party names
- CourtListener: 88% overruling vocabulary vs 0% query vocabulary (n = 82)
- SCOTUS: 122 pairs / 244 opinions

## Page 16

[PDF p. 16](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=16)

**Sections on this page:** Table 10 (SCOTUS); 6.9 (end); 6.10 End-to-End Retrieval on FDA Drug Recall Enforcement Actions (Table 11); 6.11 Downstream LLM Answer Quality (setup)

### Summary
- Table 10 (122 SCOTUS pairs, 244 opinions), Anchor@5 / TCA@5 with 95% CI:
  - BM25 direct: — / 0.893 [0.826, 0.936].
  - Dense MiniLM direct: — / 0.172 [0.115, 0.249].
  - Two-Stage (BM25 anchor): 0.836 / 0.836 [0.760, 0.891].
  - Two-Stage (Dense anchor): 0.926 / 0.926 [0.865, 0.961].
- The caption calls SCOTUS the easiest domain for BM25, because explicit citations bridge the gap; the hard failure is Dense. The author treats SCOTUS as the domain with the smallest marginal gain from two-stage, and GHSA and FDA as the cleaner evidence.
- FDA (Sec. 6.10):
  - 500 real (approved label, enforcement notice) pairs from the OpenFDA APIs, in a 3,000-document corpus with 2,000 distractors.
  - Queries use only the indication: "Is the drug indicated for [indication] still approved?".
  - Only 8.2% of recall notices contain any clinical term, while 100% of labels do. The author calls this the largest Delta(q) in the paper.
- Table 11 (FDA), Stage-1@5 / TCA@5 with 95% CI:
  - BM25 direct: 0.004 [0.001, 0.014], i.e. 2/500.
  - Dense MiniLM direct: 0.064 [0.046, 0.089], i.e. 32/500.
  - Two-Stage (BM25 anchor): 0.774 / 0.774 [0.735, 0.808], a 12× improvement over dense.
- The 77.4% ceiling is attributed to scope ambiguity kappa(q) at Stage 1. Many drugs share an indication (hypertension, type 2 diabetes, infection), so BM25 sometimes retrieves the wrong label and Stage 2 then finds the wrong recall. Closing the gap would need indication-specific entity linking.
- Sec. 6.11 setup:
  - GPT-4o-mini runs on Dense (MiniLM top-5) and on Two-Stage (BM25 Stage 1 plus entity promotion) over the 159 GHSA pairs in the 2,318-document corpus.
  - Prompt: "Is the vulnerability patched? If so, what version fixes it?", answered only from the retrieved documents.
  - The gold answer is always "yes, patched".

### Key terms / numbers
- FDA: 500 pairs; 3,000-document corpus; recall notices with clinical terms 8.2% vs labels 100%
- FDA TCA@5: BM25 0.004, Dense 0.064, Two-Stage 0.774
- SCOTUS Two-Stage: BM25 anchor 0.836, Dense anchor 0.926

## Page 17

[PDF p. 17](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=17)

**Sections on this page:** 6.11 (classification, results, Table 12); 6.12 Real-World Benchmark Summary (Table 13); 7 Related Work (Multi-hop QA, Temporal RAG)

### Summary
- Responses are classified as correct (says patched and names the version), confident wrong (asserts not patched) or uncertain.
- Table 12 (GPT-4o-mini, 159 GHSA pairs), columns patch Recall@5 / says patched / confident wrong / uncertain:
  - Dense (MiniLM): 28.3% / 61.0% / 39.0% / 0%. The 39.0% has a 95% CI of 31.3–47.1%.
  - Two-Stage (BM25): 97.5% / 82.4% / 16.4% / 1%.
  - Two-Stage improves patch identification by +21.4 pp and cuts confident-wrong answers by 22.6 pp.
- When Dense misses the patch note (71.7% of queries), the LLM gives a confident "not patched" 54% of the time. When Two-Stage includes the patch note (97.5%), the LLM identifies the patch at an 82% rate. The author warns that practitioners relying on Dense RAG might defer patches that have been available for months.
- Table 13 (real-world summary, TCA@5), BM25 / Dense / Two-Stage and the gain over Dense:
  - Security (GHSA, n = 159): 0.138 / 0.270 / 0.975, +70.5 pp.
  - Legal (SCOTUS LII, n = 122): 0.893 / 0.172 / 0.926, +75.4 pp.
  - Medical (FDA Recall, n = 500): 0.004 / 0.064 / 0.774, +71.0 pp.
  - Two-Stage uses a BM25 anchor in security and medical and a Dense anchor in legal. Its CIs are GHSA [0.937, 0.990], SCOTUS [0.865, 0.961] and FDA [0.735, 0.808].
- Related work, multi-hop QA: HotpotQA, MuSiQue, 2WikiMultiHop, IRCoT, PropRAG and HippoRAG 2 all assume the required documents can be retrieved by relevance. TC-MQA breaks that assumption.
- Related work, temporal RAG: T-GRAG, VersionRAG, TempRALM and LedgerRAG (governance-aware agentic retrieval) address recency preference, which the paper calls a soft ranking adjustment. Supersession is instead a hard validity constraint.
- CAR is not time-aware retrieval: ~> is not timestamp order. A superseding document can predate the one it supersedes when effective dates differ from publication dates, which the page says is common in regulatory and legal corpora.

### Key terms / numbers
- Confident-wrong rate: Dense 39.0% vs Two-Stage 16.4%
- Two-Stage gain over Dense: +70.5 / +75.4 / +71.0 pp (GHSA / SCOTUS / FDA)

## Page 18

[PDF p. 18](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=18)

**Sections on this page:** 7 Related Work (continued: legal/regulatory temporal reasoning, supersession-aware retrieval, temporal KGs, RAG limitations); 8 Research Program (start)

### Summary
- Legal and regulatory temporal reasoning:
  - Chalkidis et al. (2021) found that BM25 with chronological constraints beats neural re-rankers on EU/UK directive retrieval. The paper calls this an empirical precursor to Theorem 1.
  - Zhang et al. (2025) found that RAG-backed LLMs fail to detect overruled precedents.
  - Stammbach et al. (2026) report that legal retrieval benchmarks do not transfer to practitioners.
  - Di Florio et al. (2024) formalise conflict resolution with temporal ordering.
  - CaseFacts, RIRAG and FinDER address precedent retrieval or regulatory and financial QA without supersession structure.
- Supersession-aware retrieval: the paper names de Martim (2025), SAT-Graph RAG, as the closest prior work. It is an ontology-driven graph RAG that models legislative events as nodes and handles point-in-time legal retrieval.
  - The claimed distinction is that SAT-Graph RAG is an engineering system with no formal retrieval objective, no correctness characterisation (Theorem 4) and no hardness result (Proposition 2).
  - CAR instead defines front(cl(A_k(q))) as a domain-independent objective.
- Temporal KGs: temporal KG QA (Su et al. 2024) and TDBench (Kim et al. 2026). TC-MQA is described as the unstructured-text analogue, where supersession is inferred from document type and timestamps.
- RAG limitations:
  - Weller et al. (2026) give theoretical limits of embedding retrieval, of which Theorem 1 is a domain-specific instance.
  - Barnett et al. (2024) list seven RAG failure modes; CAR is proposed as an eighth.
  - Rashtchian and Juan (2025) study sufficient context. TCA is presented as a stronger sufficiency notion that includes temporal validity.
- Research program (each direction relaxes one component of the target):
  - Latent-scope CAR: what TCA ceiling is achievable for a given query-time NER error rate epsilon?
  - Probabilistic-authority CAR: learning pi(d,d') ("B formally voids A") as structured prediction, with links to distributionally robust optimisation.
  - Multi-authority CAR: a Pareto front for m = 2, and computationally hard in general for m >= 3.
  - Streaming CAR: amortised O(|front|) per insertion, with batch and lazy updates unexplored.
  - Authority-preserving embeddings (start): train representations so that cl(A) can be identified geometrically.

### Key terms / numbers
- Closest prior work: SAT-Graph RAG (de Martim, 2025)
- CAR proposed as an eighth RAG failure mode beyond Barnett et al.'s seven

## Page 19

[PDF p. 19](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=19)

**Sections on this page:** 8 Research Program (end); 9 Limitations; 10 Conclusion (start)

### Summary
- Remaining research directions:
  - Authority-preserving embeddings: a contrastive objective where d ~> d' pulls d and d' together without conflating their roles.
  - Budgeted closure recovery: maximise |front(cl(A_k(q)))| under a lookup budget B, linked to adaptive submodular maximisation.
  - Normative retrieval: CAR is one instance of retrieving the normatively correct document under a rule system. The open question is which problems reduce to CAR and which need stronger primitives.
- Limitation, entity extraction: FinSuperQA's structured IDs and the GHSA templates allow 100% regex extraction.
  - The free-form two-stage pipeline gets TCA@5 = 0.975. Its 2.5% failures come from 3 generic queries and 1 package with no BM25 overlap, and in those cases it degrades to BM25.
  - Fully free-form settings with absent or misspelled product names would need NER or entity linking.
- Limitation, entity collision: with recurring entities, such as an employee with several open positions, the probe surfaces events from several cases. RSSG recovers +12.4 pp (0.652 → 0.776), and the author says closing the full gap needs case-boundary metadata or temporal windowing.
- Limitation, synthetic rules: the 10 rules are representative, and production use would need rules specified by domain experts.
- Baselines evaluated:
  - The cross-encoder (0.233) and OSV.dev (0% applicable under free-form queries) were evaluated.
  - Shepard's Citations was not evaluated, because no subscription was available.
  - Fine-tuned bi-encoder on 127 GHSA pairs (3 epochs, MultipleNegativesRankingLoss): TCA@5 = 0.438. That is below the zero-shot MiniLM (0.500) and 53 pp below Two-Stage (0.969). The author takes this as showing the gap is architectural.
- Scope of the theory: the results cover static, deterministic, single-authority CAR with recoverable scope. Definitions 8–11 each relax one component and map to one term of Proposition 1.
- Conclusion (start): Theorem 4 gives the two conditions that any algorithm can be audited against, and Proposition 2 gives a hard worst-case ceiling for scope-indexed algorithms.

### Key terms / numbers
- Fine-tuned bi-encoder: TCA@5 0.438 vs zero-shot MiniLM 0.500 vs Two-Stage 0.969 (127 training pairs, 3 epochs)
- Free-form two-stage failure rate: 2.5% (4 queries)

## Page 20

[PDF p. 20](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=20)

**Sections on this page:** 10 Conclusion (end); References (start)

### Summary
- The conclusion continues:
  - Proposition 2's proof is adversarial, not average-case: when kappa(q) chains share scope, no algorithm that cannot tell them apart exceeds 1/kappa(q) = phi(q) conditional success.
  - Supporting results: Theorem 1 (decoupling when Delta > 0), Theorem 2 (closure is necessary), Theorem 3 with Corollary 3 (decomposition and achievability), Proposition 1 with Lemma 1 (factorisation into separable failure modes) and Proposition 3 (cost of disambiguation).
- Empirical recap: Dense TCA@5 is {0.064, 0.172, 0.270} on FDA, SCOTUS and GHSA, against Two-Stage {0.774, 0.926, 0.975}. The 77.4% FDA ceiling is presented as the corpus-level average of phi(q) at Stage 1. GPT-4o-mini gives confident "not patched" answers for 39% of queries with Dense and 16% with Two-Stage.
- The four generalisations (Definitions 8–11) are presented as precisely stated open problem classes, each inheriting Theorem 4 as its correctness target.
- References, alphabetical from Barnett et al. (2024) to Reimers and Gurevych (2019). Notable entries:
  - Barnett et al. (2024), seven RAG failure points.
  - Chalkidis et al. (2021), EACL, regulatory compliance doc2doc IR.
  - de Martim (2025), arXiv:2505.00039, an ontology-driven graph RAG for legal norms.
  - Di Florio et al. (2024).
  - Gade and Jetcheva (2024), TempRALM.
  - Gao et al. (2023), HyDE, ACL.
  - Huwiler et al. (2025), VersionRAG, arXiv:2510.08109.
  - Kim et al. (2026), TDBench, ICLR.
  - Lewis et al. (2020), RAG, NeurIPS.
  - Li et al. (2025), T-GRAG.
  - Putta et al. (2026), CaseFacts.
  - Rashtchian and Juan (2025), sufficient context, ICLR.

### Key terms / numbers
- Dense {0.064, 0.172, 0.270} vs Two-Stage {0.774, 0.926, 0.975} (FDA, SCOTUS, GHSA)

## Page 21

[PDF p. 21](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=21)

**Sections on this page:** References (end); Appendix A Supersession Rules R1–R10 (Table 14); Appendix B Query Templates; Appendix C Implementation Details; Appendix D Domain Adapters and Scorer Interface (start)

### Summary
- References, end (Robertson and Walker 1994 to Zhang et al. 2025). Notable entries:
  - Stammbach et al. (2026), legal retrieval for public defenders.
  - Su et al. (2024), temporal KG QA survey.
  - Trivedi et al. (2022, 2023), MuSiQue and IRCoT.
  - SEC Rule 204A-1 (2004).
  - Wang and Han (2025), PropRAG.
  - Wang et al. (2025), LedgerRAG, Electronics.
  - Weller et al. (2026), limits of embedding retrieval, ICLR.
  - Yang et al. (2018), HotpotQA.
  - Zhang, Savelka and Ashley (2025), "Do LLMs truly understand when a precedent is overruled?", JURIX.
- Appendix B query templates:
  - T0: "What is the pre-clearance status for {emp}'s requested trade in {sec}?"
  - T1: "Is {emp}'s pre-clearance for {sec} still valid?"
  - T2: "Can {emp} currently trade {sec} given all recent compliance updates?"
  - T3: "What is {emp}'s current compliance status for trading {sec}?"
- Appendix A, Table 14 (the trigger is the later event that supersedes the target):

  | Rule | Trigger | Target | Scope |
  |---|---|---|---|
  | R1 | BlackoutAnnounced | PreClearanceApproved | same ticker |
  | R2 | BlackoutLifted | BlackoutAnnounced | same ticker |
  | R3 | EmergencyException | BlackoutAnnounced | emp + ticker |
  | R4 | ExceptionRevoked | EmergencyException | emp + ticker |
  | R5 | WatchlistAdded | PreClearanceApproved | same ticker |
  | R6 | WatchlistRemoved | WatchlistAdded | same ticker |
  | R7 | ConflictAmended | ConflictDisclosed | same emp |
  | R8 | ConflictCleared | ConflictAmended | same emp |
  | R9 | ConflictCleared | ConflictDisclosed | same emp |
  | R10 | PolicyUpdate | PolicyAcknowledged | global |

- Appendix C, implementation details:
  - BM25 uses k1 = 1.5, b = 0.75.
  - "Dense" is described here as TF-IDF cosine with smoothed IDF, vectorised offline. This differs from the MiniLM description in Sec. 5; it is reported as printed.
  - Two graphs are used. The per-example KB graph (BFS transitive closure, |K| <= 3) serves only as TCA ground truth. The RSSG is built at query time from all entity-scoped events returned by the full-corpus entity index, applying R1–R10 pairwise by event type and timestamp.
  - The entity index is idx[(emp, ticker)] → [events], precomputed once over the 12,250 events.
  - Answer-derivation priority, highest first:
    1. active EmergencyException
    2. active BlackoutAnnounced or WatchlistAdded
    3. active PreClearanceApproved
    4. active BlackoutLifted with no clearance
    5. RequiresReview
- Appendix D (start): a new domain needs an anchor_type, a superseding_type and scope_keys. Examples:
  - Anchor types: CVE disclosure, original SCOTUS opinion, FDA approved label.
  - Superseding types: patch release note, overruling opinion, FDA recall enforcement action.
  - Scope keys: [cve_id, package], [case_slug], [ndc_code].

### Key terms / numbers
- 10 supersession rules R1–R10
- Entity index key: (emp, ticker)

## Page 22

[PDF p. 22](../07-bacellar-2026-controlling-authority/controlling-authority.pdf#page=22)

**Sections on this page:** Appendix D Domain Adapters and Scorer Interface (end)

### Summary
- Three domain adapters are released, each a self-contained Python script that fetches or loads its data, builds the entity index, runs all baselines and writes results to data/:
  - Security: realworld/ghsa_twostage_eval.py.
  - Legal: realworld/legal_lii_benchmark.py.
  - Medical: realworld/fda_recall_eval.py.
- Scorer: evaluate.py runs the full synthetic FinSuperQA benchmark. A custom retriever must implement retrieve(self, query: str, corpus: list[dict], k: int) -> list[str], returning doc_id strings.
- A single call computes TCA, Acc, ProvRec and R@k over all 1,000 examples: `python evaluate.py --retriever_path my_retriever.py --k 5`. Output goes to data/custom_retriever_results.json.
- All datasets, adapters, evaluation scripts and the falsification suite are at https://github.com/andremir/car-retrieval.
- The page is short; the rest of it is blank.

### Key terms / numbers
- Retriever interface: retrieve(query, corpus, k) -> list[doc_id]
