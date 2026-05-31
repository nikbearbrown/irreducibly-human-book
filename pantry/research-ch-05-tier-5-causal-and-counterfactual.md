# Research File — Chapter 5 / Tier 5: Causal & Counterfactual
*(prediction is not identification)*

Research pass for *Irreducibly Human* (Nik Bear Brown). Verification status flagged throughout: **[VERIFIED]**, **[PARTIAL]**, **[UNVERIFIED]**, **[PREPRINT]**, **[INDUSTRY ESTIMATE]**. Verified May 2026.

---

## 1. Primary Sources

**Foundational / settled:**
- **Pearl, J. (2000).** *Causality: Models, Reasoning, and Inference.* Cambridge University Press. (2nd ed. 2009.) The ladder of causation and the do-calculus. **[VERIFIED]** — Pearl systematized the three-level hierarchy in work from 1995, 2000, and 2018.
- **Pearl, J., & Mackenzie, D. (2018).** *The Book of Why: The New Science of Cause and Effect.* Basic Books. The popular statement of the ladder (association / intervention / counterfactual). **[VERIFIED]**
- **Bareinboim, Correa, Ibeling & Icard.** *On Pearl's Hierarchy and the Foundations of Causal Inference* (causalai.net r60). The Causal Hierarchy Theorem — higher rungs are not identifiable from lower-rung data alone. **[VERIFIED]** — this is the rigorous backing for "no amount of curve-fitting climbs the ladder."

**LLM causal-reasoning evidence:**
- **Zečević, Willig, Dhami & Kersting (2023).** *Causal Parrots: Large Language Models May Talk Causality But Are Not Causal.* TMLR (08/2023). Meta-SCM framing. **[VERIFIED]** — authors, venue, and the "weak causal parrots" conclusion all confirmed.
- **Jin et al. (2024).** *Can Large Language Models Infer Causation from Correlation?* (Corr2Cause). **[VERIFIED]** — GPT-4 F1 = 29.08; near the random-uniform baseline (F1 ≈ 20.38); best fine-tuned baseline (BART-MNLI) ≈ 33.38; models collapse under perturbation. The "17 LLMs" figure is consistent with the paper's evaluation set.
- **Jin, Chen et al.** *CLadder: Assessing Causal Reasoning in Language Models* (NeurIPS 2023). 10K samples across associational/interventional/counterfactual queries with an oracle engine; "anti-commonsense" split exists. **[VERIFIED]** as a benchmark. See §5/§8 for the disputed "Causal Tongue-Tie" probe result.
- **Obermeyer, Powers, Vogeli & Mullainathan (2019).** *Dissecting racial bias in an algorithm used to manage the health of populations.* *Science*, 366(6464). **[VERIFIED]** — cost-as-proxy mechanism; at the same risk score Black patients had ~26% more chronic conditions (97th percentile); see §5 for the "200M patients" scale caveat.
- **Ensign, Friedler, Neville, Scheidegger & Venkatasubramanian (2018).** *Runaway Feedback Loops in Predictive Policing.* PMLR (FAT* 2018); arXiv:1706.09847. **[VERIFIED]** — mathematical (urn-model) proof of runaway escalation; PredPol's earthquake-aftershock assumption named.

**Pedagogy / professional practice:**
- Frontiers in Psychology (2025) on teaching "correlation ≠ causation" — **[PARTIAL]**, see §8.
- European Heart Journal Open (May 2025), *Variable Selection for Causal Inference, Prediction, and Descriptive Research* — five structural error types. **[PARTIAL]** (title/exact wording not independently confirmed this pass).
- Hernán & Robins, *Causal Inference: What If* (open textbook); Hernán's edX "Causal Diagrams." **[VERIFIED as standard references.]**

---

## 2. The Core Concept — State of the Field

**Settled.** Pearl's three-rung hierarchy is canonical and the Causal Hierarchy Theorem gives it formal teeth: counterfactual and interventional quantities are generally *not* identifiable from observational (rung-1) data without additional structural assumptions. This is a theorem, not an empirical tendency, and it is the spine of the chapter's "not a gap that closes with scale" claim.

**Settled.** That current LLMs operate primarily at rung 1 and succeed largely by retrieving memorized causal claims is now well-supported (Corr2Cause, Causal Parrots, and the broader 2024–2025 literature). The dissociation between predictive accuracy and causal-structure recovery is the empirically robust core.

**Disputed / evolving (2025–2026).** Whether the limitation is *architectural and permanent* or *engineerable away* remains contested. Fine-tuning results (e.g., CDCR-SFT reportedly reaching 95.33% on CLadder, above the ~94.8% human baseline) show that benchmark performance can be pushed high — which cuts against a strong "permanent obstruction" reading and supports the "memorization/pattern-fit on the benchmark distribution" reading instead. The author should frame the boundary as **distributional and identification-layer**, not as a clean impossibility proof for all architectures.

**Flag.** The file's "kernel obstruction theorem (arXiv, May 2026)" is described as establishing a mathematical impossibility. I could not verify a specific, citable May-2026 paper with that result this pass. Treat as **[UNVERIFIED / possibly forthcoming]**. The *defensible* formal claim is the Bareinboim et al. Causal Hierarchy Theorem; lean on that rather than the unverified kernel result.

---

## 3. Application Domain Examples

- **Healthcare (canonical):** Obermeyer et al. — cost used as proxy for need; confounding by differential spending produced systematic racial bias at population scale. **[VERIFIED.]** This is the cleanest real-world "predictively accurate, causally wrong, harmful" case in the literature.
- **Predictive policing:** PredPol / Ensign et al. — arrest-density feedback loop, mathematically proven. **[VERIFIED.]**
- **Clinical prediction → treatment:** prediction-model coefficients misread as causal effects; confounding, reverse causation, collider conditioning, mediation, selection bias. **[PARTIAL]** — the five-error taxonomy is sound methodologically; the specific EHJ-Open framing is unconfirmed.
- **Pharmacovigilance:** indication confounding (Drug B flagged because Drug-A patients are sicker). **[PLAUSIBLE / textbook-style illustration]** — a standard epidemiology example; I found no single source assigning it to a named study. Present as an illustration, not a cited case.
- **Finance:** correlation-matrix factor models breaking under structural breaks. **[CONCEPTUALLY SOUND]**; the $250B figure is **[INDUSTRY ESTIMATE — UNVERIFIED]**, see §5/§8.

---

## 4. The Book's Thesis Connection

Tier 5 is where the **deprioritize / supervise / protect** trichotomy is sharpest:
- **Deprioritize:** rote pattern-fitting, regression mechanics, retrieval of textbook causal claims — machines do this fluently.
- **Supervise:** the *identification layer* — choosing variables, asserting and defending a causal structure, judging estimability, distinguishing confounders from colliders, validating counterfactual contrasts. This is the human's territory by formal result, not preference.
- **Protect:** the disposition to *ask whether a question is causal at all* before reaching for a predictive tool.

**Recursive thesis:** recognizing that you are in Tier 5 territory — that a question demands intervention/counterfactual reasoning, not association — is itself a Tier 5 causal judgment. The taxonomy folds back: the capacity to place a task on Pearl's ladder is one of the rungs.

The chapter also earns the **"prediction ≠ identification"** one-liner with a concrete mechanism: a model can capture every correlation (high accuracy) and still recover near-chance causal structure, so acting on its predictions as if they were interventions backfires.

---

## 5. The "AI Wayback / Lineage" Candidate

**TIKTOC figure:** *Judea Pearl, Causality (2000) / The Book of Why (2018)* — the ladder of causation and do-calculus; "no amount of curve-fitting climbs the ladder; you need a model, and the model needs a modeler."

**Verdict: STRONG. Keep as-is.** **[VERIFIED]** — Pearl is the correct and uncontested lineage anchor. Both books, both dates, and the three-rung framing are accurate. The "model needs a modeler" gloss is faithful to Pearl's repeated argument that causal assumptions must come from outside the data. No alternate needed.

**Caveats on the supporting numbers the chapter leans on:**
- **Obermeyer "~200M patients":** **[PARTIAL — correct as category, not as study sample].** The *study* analyzed ~50,000 individuals from one health system. The "~200 million people a year" figure refers to the scale at which algorithms of this *type* are applied across the US health system (widely quoted alongside the paper). Phrase as "algorithms of this kind touch on the order of 200 million people a year," not "the study examined 200M patients." The ~26%-more-chronic-illness and cost-proxy findings are solid.
- **CausaLab "92% prediction / 0.471 causal-structure F1":** **[UNVERIFIED — and name-collision risk].** I could not locate a benchmark named "CausaLab" reporting these GPT-5.2 numbers. Note the collision with Harvard's **CAUSALab** (Miguel Hernán's epidemiology group), which is a different thing entirely — using the name risks reader confusion and a miscitation. **Recommendation:** either source it precisely (it may be a late-2025/2026 preprint under a different name) or replace the headline central-claim number with a verified dissociation result and keep the qualitative point (high prediction, low structure recovery), which *is* well established.
- **CLadder "Causal Tongue-Tie" (97% probe vs ~50% verbal output, anti-commonsense):** **[UNVERIFIED as stated].** The CLadder benchmark and its anti-commonsense split are real; the specific linear-probe-vs-output dissociation with those exact numbers does not appear in the original CLadder paper and I could not confirm it. The verifiable CLadder number is CDCR-SFT ≈ 95.33% (which actually complicates the "permanent failure" story). **Flag the probe claim as a secondary/synthesis assertion needing its own citation before it goes in the book.**
- **"~$250B/yr Fortune 500 correlation-causation losses":** **[INDUSTRY ESTIMATE — UNVERIFIED].** No primary source found. Present explicitly as an unsourced industry estimate or cut it. The defensible version is qualitative: correlation-based factor models fail under structural breaks because the correlations aren't causally invariant.

---

## 6. Pedagogical / Rhetorical Delivery

**Opening:** the 94%-accurate readmission model that *raised* readmissions when acted on. Excellent hook — it makes "prediction ≠ identification" visceral before any formal apparatus. Keep it but present the readmission case as a *documented pattern / composite* rather than a single named deployment unless a citable case is found (the file sources it to a Towards Data Science synthesis, which is secondary).

**Misconceptions to target:**
1. *"Correlation cannot mean causation."* The over-correction: students taught the slogan conclude observational data can *never* support causal claims — itself wrong. (Frontiers 2025; the "30%+" magnitude is **[PARTIAL]** — keep the phenomenon, soften the precise percentage unless reconfirmed.)
2. *"High accuracy on held-out data means the model is safe to act on."* The readmission/Obermeyer counter.
3. *"Feature importance = causal importance."* Distinct concepts; importance can be pure confounding.
4. *"RCT is the only path to causation."* The DAG/do-calculus framework shows when observational data *can* identify effects.

**Tone:** the chapter should resist over-claiming a hard impossibility theorem. The honest, stronger position: the limitation is at the identification layer and is distributional — and that is *exactly* the layer requiring human judgment.

---

## 7. Representation and Display Research

- **Figure: Pearl's Ladder** — three rungs (Seeing / Doing / Imagining), with an example question and the type of data each requires. Anchor figure.
- **Table: The five prediction-to-intervention errors** — confounding, reverse causation, collider conditioning, mediation, selection bias — each with a one-line mechanism and a one-line consequence.
- **Diagram: A simple DAG showing confounder vs. collider** — the single most clarifying visual; conditioning on a collider *creates* spurious association.
- **Side-by-side bar: "predictive accuracy vs. causal-structure recovery"** — only if a verified number (not CausaLab) can be sourced; otherwise render schematically and label as illustrative.
- **Case strip:** Obermeyer (healthcare) / PredPol (policing) as the two fully-verified anchor cases.

---

## 8. Open Questions and Research Gaps

- **Architectural permanence (low confidence).** Is the LLM causal limit a hard obstruction or a distributional/training artifact? Fine-tuning results (CDCR-SFT 95.33% on CLadder) argue against a clean impossibility. **Flag: the chapter's strongest claim should be the Causal Hierarchy Theorem (about data, not architectures), not an unverified kernel theorem.**
- **CausaLab figures (low confidence).** Source or replace; name-collision with Harvard CAUSALab.
- **Causal Tongue-Tie probe result (low confidence).** Needs a primary citation; not in the base CLadder paper.
- **$250B finance figure (very low confidence).** Treat as unsourced industry estimate.
- **EHJ-Open five-error paper (medium confidence).** Methodologically sound; exact citation unconfirmed.
- **"Becausal" reasoning debate (medium confidence).** The education-theory tension (human agency vs. mechanistic causal laws) is real and worth a paragraph; verify the specific framing before attributing.
- **Readmission case (medium confidence).** Strong as a pattern; weak as a single cited deployment.

---

## 9. Sourcing Notes

**Solid to cite directly:** Pearl 2000 & 2018; Bareinboim et al. Causal Hierarchy Theorem; Zečević et al. *Causal Parrots* (TMLR 2023); Jin et al. *Corr2Cause* (GPT-4 F1 = 29.08, verified); Jin et al. *CLadder* (NeurIPS 2023); Obermeyer et al. *Science* 2019 (cost-proxy mechanism, ~26% figure); Ensign et al. FAT* 2018 (PredPol feedback proof); Hernán & Robins *Causal Inference: What If*.

**Cite with a caveat:** Obermeyer "200M" (rephrase as scale-of-class, not study sample).

**Verify or replace before publication:** CausaLab 92%/0.471 numbers (name collision + unverified); Causal Tongue-Tie 97%/50% probe result; the May-2026 "kernel obstruction theorem"; EHJ-Open five-error citation; Frontiers 30%+ magnitude.

**Label as estimate / illustration:** the $250B/yr finance figure (industry estimate); pharmacovigilance indication-confounding example (textbook illustration); readmission model (documented pattern / composite).

**Author must know:** the chapter's central-claim numeric ("92% prediction, 0.471 F1") currently rests on an unverifiable and confusingly-named source. The *argument* survives without it — the prediction/identification dissociation is well established — but the headline number should be sourced or swapped before it appears in the central-claim box.
