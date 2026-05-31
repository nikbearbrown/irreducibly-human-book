# Tier 5 — Causal & Counterfactual
## Research Synthesis: How this tier is taught, where machines fail, and what the confusion costs

---

## The central framing: the gap between prediction and intervention

The defining structural fact for Tier 5 is Pearl's Ladder of Causation: association (what is correlated?), intervention (what happens if we do X?), and counterfactual (what would have happened if we had done Y instead?). Current AI — including the most capable LLMs — operates primarily at the first rung. It is architecturally optimized for pattern recognition and prediction from observational data. It cannot reliably perform the identification layer: determining which variables matter causally, which paths are confounded, which interventions are valid, and which counterfactuals are estimable from available data.

This is not a gap that closes with scale. The "causal parrots" paper (Zečević et al., 2023, accepted TMLR) establishes the theoretical argument: LLMs can recite causal-sounding language because their training data contains causal claims expressed in natural language, but this is pattern-matching on the surface of causal discourse, not causal reasoning. The formal proof underlying this — that the kernel architecture of LLMs cannot perform genuine causal discovery — is now being established in the mathematical literature (arXiv, May 2026).

The series argument at Tier 5 is the most technically specific in the taxonomy: the identification layer of causal inference — the judgment about whether a given causal claim can be estimated from given data, under given assumptions — currently requires domain judgment that machines cannot supply.

---

## How causal reasoning is currently taught

### The dominant approach: RCT hierarchy and correlation/causation distinction

The primary way causal reasoning is taught in higher education is through the research methods hierarchy, with the randomized controlled trial (RCT) at the top. This is the standard pedagogy in psychology, education, medicine, public health, and social science. Students learn: RCTs allow causal inference; observational studies do not (or do so with caveats).

This pedagogy is well-intentioned and partially correct. It is also systematically incomplete in ways that matter for AI-assisted practice.

Frontiers in Psychology (2025) identifies a specific failure mode: teaching "correlation does not equal causation" causes over 30% of introductory psychology students to conclude that "correlation cannot mean causation" — the opposite error. The heuristic that was designed to prevent one type of causal error produces a different one. Students leave with a binary rule (experiments = causal, observational = not causal) rather than a framework for reasoning about when and how causal claims can be established.

The European Heart Journal Open (May 2025) documents the professional version of the same failure: a common misunderstanding among researchers is that prediction model coefficients can be interpreted causally. They cannot. Prediction models are not designed to eliminate confounding, avoid collider bias, or keep causal paths open. Interpreting a prediction model's coefficients as causal effects is a category error that produces systematically wrong conclusions about interventions.

### The causal inference revolution — arriving slowly

A parallel development, largely confined to epidemiology, economics, and data science, is the causal inference framework built around DAGs (directed acyclic graphs), potential outcomes, the backdoor criterion, and the do-calculus. This represents a genuine intellectual advance: it provides a formal language for expressing causal assumptions, identifying what can be estimated from observational data, and distinguishing prediction from causal effect estimation.

Miguel Hernán's *Causal Inference* textbook and his edX course ("Causal Diagrams: Draw Your Assumptions Before Your Conclusions") are the most accessible entry points. PMC (2024) tutorial on DAGs, European Evolutionary Biology tutorial (2024): the framework is now well-documented and teachable. But it remains confined to specialist training. It is not standard in medical education, law, engineering, or business programs. Nursing graduate programs are being explicitly called to adopt DAG-based methods as a matter of professional progress. The fact that this call needs to be made signals how far the gap is from being closed.

What the causal inference curriculum looks like where it exists:
- Formal identification of causal estimands before data collection
- DAG construction to make causal assumptions explicit and checkable
- Confounder identification vs. collider identification (conditioning on colliders creates bias)
- Sensitivity analysis for unmeasured confounders
- Distinction between prediction estimand and causal estimand
- Pre-specification of counterfactual contrasts

What it looks like where it doesn't exist: a vague warning about correlation and causation followed by regression analysis whose outputs are interpreted causally anyway.

### Counterfactual reasoning: present in pockets, absent as curriculum

Counterfactual reasoning — reasoning about what would have happened under different conditions — appears in professional training in specific high-stakes contexts:

**Medicine:** Mortality and morbidity (M&M) review uses implicit counterfactual reasoning: given what happened, what would have happened if we had made different clinical decisions? ScienceDirect (International Journal of Medical Informatics, 2025) documents a formal framework using causal Bayesian networks to structure counterfactual analysis in healthcare governance — allowing systematic assessment of alternative treatment strategies after outcomes are known. This is the most rigorous form of institutional counterfactual reasoning currently practiced.

**Law:** Tort law rests on counterfactual causation — "but for the defendant's action, would the harm have occurred?" This is the legal test for causation in negligence cases. Law students learn it as a doctrinal rule without formal causal inference training to evaluate it systematically.

**Strategic planning and military decision-making:** Scenario planning, war-gaming, and after-action reviews are all forms of counterfactual reasoning, though they are not usually named as such. The capacity being exercised — imagining alternative decision paths and evaluating their likely consequences — is Tier 5 in practice.

**Psychology education (emerging):** Scholarship of Teaching and Learning in Psychology (2024, advance publication) reports a structured counterfactual exercise in psychology education — asking students to reason about "what if" scenarios involving important field events. Students respond positively; the exercise builds causal reasoning skills. This is a promising pedagogy. It is not yet standard.

**What is absent everywhere:** A systematic curriculum that teaches counterfactual reasoning as a transferable cognitive skill — how to construct valid counterfactuals, what assumptions they require, where they are estimable, where they require causal models, and how to evaluate them under uncertainty. This does not exist in any mainstream professional education program.

---

## The causal parrot problem: what LLMs actually do

The empirical evidence on LLM causal reasoning is now substantial and consistent.

**The Corr2Cause benchmark (Jin et al., 2024)** tested 17 LLMs on the ability to infer causation from correlational statements. All 17 performed near random-guess baseline. GPT-4 achieved F1 score 29.08 — barely above chance. Fine-tuned models achieved high accuracy on the training distribution but collapsed under simple perturbations like variable renaming. The benchmark directly measures whether models can perform the identification step: given these correlational observations, what causal conclusions are warranted? The answer is: essentially nothing beyond memorized causal facts.

**The mechanistic explanation:** LLMs succeed at retrieving memorized causal relations (Zhang et al., 2023) but fail at inferring novel causal relationships from statistical evidence. When a model correctly states that smoking causes lung cancer, it is retrieving a causal fact that was stated thousands of times in training data. When asked to evaluate causal claims in a novel domain — where the answer isn't in the training data — performance collapses to near chance.

**The superficial heuristic problem:** LLMs rely on event order as a causal heuristic — if A precedes B, A probably caused B. This is a reasonable default that produces correct answers in many familiar domains. It is not causal reasoning; it is temporal pattern-matching that mimics causal reasoning at the surface. Under perturbations — reversed order, renamed variables, novel domain — it fails.

**The formal result:** The May 2026 paper establishing a kernel obstruction theorem for causal discovery by LLMs provides the theoretical foundation: LLMs should be restricted to non-decisional support in causal discovery and inference, "never determining the existence or directionality of causal relationships." This is a mathematical constraint, not a practical limitation awaiting better training.

**What LLMs can do at Tier 5:**
- Retrieve memorized causal claims from training data
- Generate causal-sounding language that passes surface review
- Assist with DAG notation and causal inference code (R/Python)
- Explain causal inference concepts at a textbook level
- Help structure causal arguments written by a human with domain knowledge

**What LLMs cannot do at Tier 5:**
- Identify whether a causal effect is estimable from given data
- Determine variable selection for causal (vs. predictive) analysis
- Detect unmeasured confounders in a novel domain
- Distinguish collider bias from confounding bias in a novel causal structure
- Evaluate whether a counterfactual contrast is valid under the assumed causal model
- Assess whether a proposed intervention would replicate the observational association

---

## The consequences of causal confusion in AI-assisted practice

This is where the series argument becomes most concrete. The costs of confusing prediction with causation are documented, large, and growing as AI-generated predictive outputs are increasingly used to inform interventions.

### The readmission model failure (documented pattern)

Towards Data Science (March 2026) synthesizes documented patterns from production deployments: a health-tech company ships a readmission-prediction model with 94% accuracy. The operations team uses it to prioritize follow-up calls for high-risk patients. Readmission rates go up. The model correctly captured every correlation in the data. When the team acted on predictions — intervening on the correlates — the relationships shifted. Patients who received extra follow-up calls didn't improve because being flagged as high-risk by the model didn't share a mechanism with the outcome. The model was predicting, not identifying causes of, readmission.

This failure pattern is not rare. It is the predictable consequence of using a predictive model to guide interventions without performing the causal identification step first.

### The prediction-to-intervention error

European Heart Journal Open (May 2025) on risk assessment in medicine: when prediction models are used to inform treatment decisions, confounders, colliders, and mediators create systematically misinformed decision-making. The paper documents five causal structural errors that occur when prediction models are used causally:
1. Confounding (third variable causes both predictor and outcome — not in model)
2. Reverse causation (outcome causes predictor, not vice versa)
3. Collider conditioning (model conditions on a variable caused by both predictor and outcome — creates spurious association)
4. Mediation (model adjusts for the mechanism, blocking the causal path)
5. Selection bias (treatment included as predictor, conflating prediction under current treatment with prediction under intervention)

Each of these errors produces a model that is predictively accurate and causally wrong. Each produces interventions that fail or cause harm.

The paper's conclusion: "Predictions under interventions need causal reasoning and inference techniques during development and validation." This is not optional. The causal identification layer is required for any use of a model to inform action.

### The policy failure mode

Stanford Social Innovation Review on causal AI: using AI to predict behavior can lead to devastating policy mistakes. The example is development policy: a predictive model identifies correlates of poverty, these correlates are targeted for intervention, the intervention fails because the correlates were not causes. Expert domain knowledge is required to identify unmeasured confounders, to assess whether known confounding variables are missing from the data, and to constrain the causal model.

The global Causal AI market is valued at $81.4 billion in 2025 and projected to reach $116 billion in 2026 (42.5% CAGR). This growth reflects industrial recognition that predictive AI alone is insufficient for intervention design. The adoption is happening. The curriculum that would allow practitioners to evaluate causal AI outputs has not been built.

---

## The curriculum gap

The mismatch between where the field is and what professional curricula teach:

| What curricula teach | What practitioners need |
|---|---|
| Correlation ≠ causation (binary heuristic) | Formal identification: when can observational data support causal claims? |
| RCT as gold standard | When RCTs are impossible, how do we reason causally from observational data? |
| Regression coefficients | Which coefficients are causal estimates vs. predictive associations? |
| Model accuracy metrics | Does accuracy on held-out data imply validity for intervention? |
| Feature importance | Which features are causes vs. correlates? |
| Prediction under current distribution | Prediction under intervention (do-calculus) |

The DAG-based causal inference framework provides the tools to close this gap. It is not widely taught outside of epidemiology, econometrics, and specialized data science programs. It requires exactly the human judgment layer that AI cannot supply: choosing which variables to include, determining the assumed causal structure, deciding what assumptions to defend, and evaluating whether unmeasured confounders could invalidate the analysis.

This is precisely the identification layer the series taxonomy describes as "currently requiring domain judgment" that machines cannot supply. The research confirms it is not being taught.

---

## What this tier's structure reveals for the series

Tier 5 is where the gap between what AI does well (prediction, pattern recognition, association) and what it cannot do (causal identification, counterfactual estimation under assumptions) is most formally established.

The series argument:
1. AI produces predictive models and causal-sounding language with equal fluency
2. The identification layer — determining whether a causal claim is warranted — requires domain judgment and formal reasoning that machines cannot supply
3. The curriculum teaches a binary heuristic (RCTs = causal, observational = not) rather than the formal tools for causal reasoning
4. The consequences of the gap are documented in production deployments: interventions that fail, policies that backfire, clinical decisions that harm
5. The causal AI market is growing precisely because the predictive-only layer is demonstrably insufficient for intervention — but the curriculum that would allow practitioners to evaluate causal AI outputs doesn't exist

The recursive structure appears here again: identifying when you are in Tier 5 territory — when a question requires causal reasoning rather than predictive modeling — is itself a causal judgment that requires the very capability the series is teaching.

---

## Key sources

- Zečević et al., *Causal Parrots: LLMs May Talk Causality But Are Not Causal* (TMLR, 2023/2024) — formal argument; meta-SCM framing
- Jin et al., *Corr2Cause Benchmark* (2024) — 17 LLMs near chance on causal inference from correlational data; GPT-4 F1 = 29.08
- arXiv, *Why LLMs Fail at Causal Discovery and How Interventional Agents Escape* (May 2026) — kernel obstruction theorem; restriction to non-decisional support
- Zhang et al. (2023) — LLMs retrieve memorized causal relations but fail on novel inference
- Yamin et al. (2024) — LLMs rely on temporal order heuristics, not causal reasoning
- European Heart Journal Open, *Variable Selection for Causal Inference, Prediction, and Descriptive Research* (May 2025) — prediction-to-causal misinterpretation; five structural error types
- arXiv, *The Risks of Risk Assessment: Causal Blind Spots* (2024) — confounder, collider, mediator errors in prediction-guided treatment
- Towards Data Science, *Causal Inference Is Eating Machine Learning* (March 2026) — readmission model failure pattern; causal AI market data ($81.4B, 2025)
- PMC / Evolutionary Human Sciences, *Methods in Causal Inference: Causal Diagrams and Confounding* (2024) — DAG tutorial; identification workflows
- Stanford Social Innovation Review, *The Case for Causal AI* — policy failure mode; expert knowledge requirements
- Frontiers in Psychology, *Improving the Teaching of Correlation Does Not Equal Causation* (2025) — 30%+ error rate; over-correction failure mode
- ScienceDirect / IJMI, *Counterfactual Reasoning Using Causal Bayesian Networks as Healthcare Governance Tool* (2025) — institutional counterfactual reasoning in M&M review
- Scholarship of Teaching and Learning in Psychology, Innes & Morrison (2024 advance) — counterfactual exercise in psychology education
- arXiv, *Causality for Large Language Models* (October 2024) — survey of causal integration efforts; persistent shortfalls

---

## Additions from Google Deep Research

### The Causal Tongue-Tie finding

The most disturbing empirical result for Tier 5 is not that LLMs fail at causal reasoning — it is the mechanism by which they fail. Research on the CLadder benchmark identifies what the Google synthesis calls "Causal Tongue-Tie": when models are evaluated on anti-commonsense causal questions (where the correct answer runs counter to standard human assumptions), their verbal output degrades to near chance (~50% accuracy). But linear probes applied directly to the model's internal hidden states reveal that the evidence-consistent causal direction is represented with near-perfect accuracy (~97% probe accuracy).

The model possesses the internal signal required to resolve the causal query. It cannot translate that representation into its spoken output. The failure is architectural — located in the autoregressive token generation process, not in the representational layer. This is sharper than "LLMs fail at causal reasoning." It means the failure cannot be fixed by better training on more causal data; the bottleneck is in how the model converts internal states into tokens.

### The CausaLab quantitative result

The CausaLab benchmark — an interactive laboratory where a model must discover a hidden structural causal model by running budgeted physical interventions — provides the cleanest quantitative demonstration of the prediction/causation dissociation. Under purely observational settings, GPT-5.2-high achieves 92% accuracy on downstream value prediction. Its structural mechanism recovery yields an all-edge F1 score of 0.471 — barely above chance for the causal structure.

92% predictive accuracy. 0.471 causal structure recovery. These are nearly orthogonal. The file's readmission case illustrates this qualitatively; CausaLab quantifies it. Predictive success in AI environments can coexist with near-total failure to comprehend the actual causal mechanisms of the system. The Causal Hierarchy Theorem explains why this is not surprising: information at higher rungs of the causal ladder cannot be derived from observational data alone, regardless of scale.

### The four documented consequence cases

**Case 1: Obermeyer healthcare algorithm (2019, 200+ million patients).** A commercial risk-prediction algorithm used by major US health systems predicted future healthcare costs as a proxy for clinical need. The algorithm was highly accurate. It was also causally blind to a critical confounder: systemic barriers (lower income, lack of insurance, institutional bias) mean less money is spent on Black patients even at equivalent illness severity. The algorithm interpreted lower spending as lower need. At any given risk score, Black patients were systematically sicker than White patients. The algorithm denied care management resources to Black patients based on a confounded correlation. This is the canonical documented case of causal blindness causing systematic racial harm at scale through a purely predictive system.

**Case 2: Indication confounding in pharmacovigilance.** Predictive models mining electronic health records for adverse drug reactions assign high feature weights to co-prescribing patterns without distinguishing drug-drug interactions from indication confounding. A model might flag Drug B as a top predictor of an ADR associated with Drug A — not because Drug B causes the ADR, but because patients taking Drug A are sicker and naturally receive Drug B, which is the actual cause. Acting on this predictive weight to restrict co-prescribing denies patients essential therapies based on a statistical illusion. The causal diagram would reveal the confounder immediately; the predictive model cannot represent it.

**Case 3: PredPol and runaway feedback loops.** Predictive policing software trained on historical arrest records inherits historical over-policing patterns as a causal signal. The algorithm flags neighborhoods with high historical arrest density as high future crime risk. Increased patrol in those neighborhoods produces more arrests, which feed back into the training data as confirmation of the prediction. Ensign et al. mathematically proved this runaway escalation using simulated hotspot deployments. A 2026 Baltimore simulation demonstrated that while geographic models show short-term predictive accuracy gains, they accelerate long-term racial disparities. The feedback loop is not a bug — it is the predictable consequence of a causally blind system operating in a domain where its outputs influence its inputs.

**Case 4: Financial factor models.** Industry estimates attribute approximately $250 billion annually in poor strategic decisions by Fortune 500 companies to confusion of correlation with causation in risk models. Traditional correlation-matrix-based factor models fail during structural breaks precisely because the correlations they capture are not causally invariant — they hold under the historical distribution and break under novel interventions (regulatory changes, interest rate shocks, market structure changes). A model optimized for predictive accuracy on historical data has no mechanism for distinguishing a causal driver from a spurious correlation that happened to co-vary during the training period.

### The "becausal" reasoning debate

The Google synthesis surfaces a pedagogical tension in the social sciences worth noting for the series: education theory increasingly resists mechanistic causal frameworks borrowed from the physical sciences, advocating instead for "becausal" reasoning — focused on human agency, values, and deliberation rather than generalizable causal laws. This is not anti-causal reasoning; it is a claim that the relevant causal questions in education are about intentional action in open, meaning-making systems, not about treatment effects in closed experimental systems. The series should acknowledge this tension rather than assume the formal causal inference framework is universally applicable. The identification layer judgment — knowing which causal framework is appropriate for which question — is itself a Tier 5 skill.

### Updated key sources

- Google Deep Research synthesis — Causal Tongue-Tie; CLadder anti-commonsense performance; CausaLab F1 quantitative results; Obermeyer case; PredPol feedback loop (Ensign et al.); pharmacovigilance indication confounding; FinCARE financial causal framework; "becausal" reasoning debate; CDCR-SFT fine-tuning results (95.33% CLadder accuracy); counterfactual development trajectory
- Obermeyer et al. (2019) — healthcare algorithm racial bias; label bias via causal blindness
- Ensign et al. — mathematical proof of runaway escalation in predictive policing
- CausaLab benchmark — 92% prediction accuracy vs. 0.471 causal structure recovery F1
- CLadder benchmark — Causal Tongue-Tie; 97% probe accuracy vs. ~50% verbal output on anti-commonsense splits
