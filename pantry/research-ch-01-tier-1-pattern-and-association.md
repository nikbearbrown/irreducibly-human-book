# Research File — Chapter 1: Tier 1 — Pattern & Association

*Research pass for* Irreducibly Human*. Built on the existing Tier 1 synthesis, with the load-bearing claims verified by web search (May 2026). Where the synthesis overstates, this file says so.*

**One-line:** Where AI outperforms humans on a pattern task, adding human judgment can *degrade* the result — and the teachable skill is knowing when your intervention is a contaminant, not a check. Deprioritize; don't delete.

---

## 1. Primary Sources

**Verified, load-bearing:**

- **Jakob Nielsen, "When Humans Add Negative Value: AI Alone vs. Human–AI Synergy"** (UX Tigers / jakobnielsenphd.substack.com, **Nov 2025**). Source of the "AI > human ⇒ AI + human < AI" framing and the malpractice line. **VERIFIED — but with an important correction (see §5/§9):** Nielsen's malpractice claim is **forward-looking**, not present-tense. He writes that in many areas of medicine it is *already* malpractice if a doctor *does not consult* AI, and that "in a few more years, it will likely be considered malpractice if humans *override* the recommendations of medical AI." The synthesis's phrasing — "it is *already* approaching malpractice to override AI recommendations" — **overstates** Nielsen. The book must use his actual tense: overriding-as-malpractice is a *prediction*, consulting-as-malpractice is the present claim.
- **Agrawal, Gans & Goldfarb, *Prediction Machines*** (2018; prediction-vs-judgment). **VERIFIED** (see Intro file §1). Cheap prediction → judgment is the scarce complement.
- **WEF, *Future of Jobs Report 2025*** (Jan 2025). **VERIFIED.** Confirmed figures: employers expect **39% of core skills to change by 2030** (down from 44% in 2023); the fastest-growing categories are **Cognitive** (analytical thinking) and **Socio-Emotional** (resilience, flexibility, leadership); by 2030 **8 of the 10 most important skills are "durable."** *Caution:* the exact phrase "perishable vs. durable skills" is **not WEF's own framing** — WEF talks about "core skills," "skills disruption," and "skill stability." "Durable skills" is the vocabulary of **America Succeeds** (a separate org) that maps onto WEF data. The synthesis's "perishable vs. durable" is a defensible gloss but should be attributed correctly, not put in WEF's mouth.
- **Brynjolfsson, *The Turing Trap*** (2022) — augmentation vs. replacement (see Intro file).
- **MIT Media Lab, "Your Brain on ChatGPT: Accumulation of Cognitive Debt when Using an AI Assistant for Essay Writing Task"** (arXiv:2506.08872, June 2025; Kosmyna et al.). The EEG / "cognitive debt" evidence. **VERIFIED — and this is the most important reliability flag in the chapter (see §9).**

**Cited in synthesis, plausible but lower-priority to verify individually:**
- UNESCO *AI Competency Framework for Students* (2024) — verified in Intro file.
- Anthropic 4D Fluency (2025) — verified in Intro file.
- UTS / Network for Quality Digital Education, *AI Cognitive Offloading* (March 2026) — beneficial vs. detrimental offloading; performance paradox. *Not independently verified; treat as secondary synthesis.*
- Cell/Patterns, *Recalibrating Academic Expertise* (Jan 2026) — reallocation case (citations, transcription → freed capacity for conceptual work); KPMG audit-internship example. *Not independently verified; flag.*
- Frontiers in Psychology, *Cognitive Paradox of AI in Education* (March 2025). *Not independently verified; flag.*
- "Google Deep Research synthesis (2026)" — the source of the **cognitive-debt construct and its symptom list**. This is an **internal/secondary synthesis, not a primary peer-reviewed source.** The symptom taxonomy (blank-page freeze, homogenized output, etc.) is a useful framework but is **not itself an empirical finding** — see §9.

---

## 2. The Core Concept — State of the Field

**Settled.** That AI matches or beats humans on bounded pattern/prediction/classification tasks (image recognition, retrieval, transcription, boilerplate generation, statistical forecasting) is uncontroversial in 2026.

**Well-supported but narrower than the headline.** The "AI + human < AI" result is real but **task- and pairing-specific**, not universal. Nielsen's own framing is conditional: the duo underperforms the algorithm *when the human lacks specific additional insight* and injects noise (gut-feel overrides of statistical forecasts; non-complementary radiologists). The clean inequality "AI > human ⇒ AI + human < AI" is a **rhetorical compression of a conditional finding.** The book should present it as "in documented cases, under these conditions," not as a law. The strongest real supports: (a) **forecasting/judgmental override** literature (human overrides of statistical forecasts often add noise — well-established, pre-dates AI); (b) **medical imaging** where non-complementary human review degrades a superhuman model; (c) **content moderation** at scale. These are genuine and citable.

**Disputed / changed 2025–2026.** The cognitive-debt literature is **new, fast-moving, and methodologically thin.** The headline "AI use measurably reduces neural engagement and worsens performance when the tool is removed" comes essentially from **one small preprint** (see §9). The construct is plausible and resonant; the evidence base is not yet robust. This is the chapter's biggest "need-verify / flag" zone.

**Disputed.** Whether offloading is net-beneficial or net-detrimental is genuinely contested — the field has both "frees capacity for judgment" (positive) and "atrophies the capacity" (negative) results, and the resolution depends on *what* is offloaded (peripheral task vs. judgment itself) and *whether* foundational knowledge is retained. The book's beneficial/detrimental distinction is a fair reading of an unsettled literature.

---

## 3. Application Domain Examples

- **Medical imaging override (the malpractice case).** A well-validated AI read overridden without specific clinical justification. Use Nielsen's *actual* tense (see §1). Pair with **npj Digital Medicine, "Distinct visual biases affect humans and AI in medical imaging diagnoses" (2025)** — a real, citable paper showing human and AI errors are differently distributed, which is *why* a non-complementary human can degrade the ensemble.
- **Dental 3D anatomical segmentation** (deep learning does in seconds what took 15–18 min of manual drafting) → freed time reallocated to treatment planning, risk, patient communication. The *beneficial-offloading* counterpoint. (Figures from synthesis; not independently re-verified — flag as illustrative.)
- **Judgmental forecast override** (business/finance): the cleanest pre-AI evidence that human overrides of a good statistical model add noise. Strong, citable, and decades-old (forecasting literature).
- **KPMG audit internship redesign** — juniors trained earlier for sensemaking as AI absorbs routine analysis (opportunity-cost-in-practice). From synthesis; flag as secondary.

---

## 4. The Book's Thesis Connection

- **Tier 1 = the floor of the ladder.** Machine wins; the correct relationship is **deprioritize.** The human role collapses to **audit** — which requires retained domain knowledge. This is where **"deprioritization ≠ deletion"** does its heaviest lifting: you cannot audit what you never learned.
- **The two failure modes, both introduced here:** *opportunity cost* (Agrawal/Gans/Goldfarb economic argument — time competing on cheap prediction is time stolen from scarce judgment) and *cognitive debt* (the degradation argument). The chapter must keep them distinct: one is about *allocation*, the other about *capacity erosion.*
- **The recursion, first instance:** knowing you are in Tier 1 territory (let the machine win) is *itself* a Tier 4 metacognitive act. The chapter is where the recursive thesis first becomes visible — flag it explicitly.
- **Foreshadow never-skilling** (the Tier 6 failure mode) — cognitive debt in the student who never built the capacity, not just the professional who lost it.

---

## 5. The "AI Wayback / Lineage" Candidate

**TIKTOC anchor: Frank Rosenblatt, the Perceptron (1958).** **VERIFIED and STRONG.** Rosenblatt unveiled the Perceptron at the Cornell Aeronautical Laboratory in **1958** (press demo July 1958; the Mark I Perceptron hardware followed). It was the first artificial system to **learn a pattern from examples** rather than being programmed with the rule — genuinely "the first machine that learned a pattern without being programmed with it," as the synthesis says. The rhetorical point ("humanity spent sixty years treating pattern-matching as the proof of intelligence — exactly the work it should now hand over") is historically sound and lands well.

*Writer's caution:* the 1958 press hype ("first machine capable of original thought," New York Times) is famous and should be cited *as hype* — it is itself a nice illustration of mistaking pattern-matching for intelligence, which is the chapter's whole point. Don't repeat the hype as fact; use it as exhibit.

*No alternate needed* — Rosenblatt is the correct and vivid anchor.

---

## 6. Pedagogical/Rhetorical Delivery

- **Open on the two-outcome contrast** (imaging override as net-negative vs. dental reallocation as net-positive) — *same deprioritization, opposite results; the difference is what you do with the recovered capacity.* This is the chapter's best teaching device. Keep it.
- **Forestall the central misread aggressively:** the chapter most at risk of being read as "stop learning, let AI do it." Hammer the baseline-knowledge condition.
- **Be honest about the evidence asymmetry:** the malpractice/opportunity-cost side is well-supported; the cognitive-debt side rests on a thin, exciting, unreplicated base. A monograph that overcites the EEG study will be attacked. Present cognitive debt as a *plausible, named, partially-evidenced hazard*, not a proven law. This honesty *strengthens* the book's credibility with the skeptical-practitioner reader.
- **Misconception to forestall:** "AI + human is always better than either alone" (the intuitive synergy assumption). The chapter's job is to show this is false in a specific, important class of tasks.

---

## 7. Representation and Display Research

- **The performance-paradox curve:** immediate task performance ↑ while underlying skill ↓ over time — a two-line chart. (Conceptual; label as illustrative, not from a single dataset.)
- **Beneficial vs. detrimental offloading table:** what you offload (peripheral task vs. judgment) × what happens to capacity. Two-by-two.
- **Cognitive-debt symptom list** as a sidebar/table — but **labeled as a diagnostic framework, not a validated instrument** (see §9).
- **The "contaminant vs. check" diagram:** when the human input is a check (raises accuracy) vs. a contaminant (adds noise) — gated on whether the human has complementary insight.

---

## 8. Open Questions and Research Gaps

- **HIGH-CONFIDENCE GAP: the cognitive-debt evidence base is thin.** One small preprint (N=54, only 18 in the key session 4), not peer-reviewed, carries most of the weight. The symptom taxonomy is a synthesis construct, not measured. *Flag prominently.*
- **The malpractice threshold is undefined.** Nobody (including Nielsen) names *at what point* human involvement becomes net-negative in a given domain — it's asserted directionally. The book identifies this as a gap it fills; it should be honest that it is *proposing* the threshold question, not citing a settled answer.
- **WEF "perishable/durable" attribution** — gloss vs. source (see §1). Low stakes, easy fix.
- **Secondary-synthesis reliance:** UTS, Cell/Patterns, Frontiers, and the "Google Deep Research synthesis" are not independently verified here; the load-bearing numbers in them (15–18 min dental drafting, KPMG internship details) should be checked against primaries before final.

---

## 9. Sourcing Notes — Reliability

**MUST-FLAG corrections for the author:**

1. **The "Your Brain on ChatGPT" study is a PREPRINT, not peer-reviewed (as of its posting), with a small N.** Full cite: Kosmyna et al., *Your Brain on ChatGPT: Accumulation of Cognitive Debt when Using an AI Assistant for Essay Writing Task*, **arXiv:2506.08872 (June 2025)**, MIT Media Lab. Design: 3 groups (LLM / Search Engine / Brain-only), **N=54 across sessions 1–3, only 18 completed session 4**, EEG-based connectivity. Findings: LLM group showed weakest neural connectivity, lowest essay ownership, and struggled to quote their own work; over 4 months LLM users "consistently underperformed." **Limitations the book MUST state:** not peer-reviewed; small and attriting sample; essay-writing-specific; EEG connectivity is a proxy, not a measure of "thinking"; correlational over a short horizon. The authors themselves cautioned against overinterpretation and the media wildly overstated it ("AI makes you dumber"). **The synthesis's bare phrase "EEG evidence — students using conversational AI show measurably reduced neural activity" is true to the preprint but must carry the preprint/small-N caveat or it becomes the book's most attackable single claim.**

2. **The malpractice claim is overstated in the synthesis (tense error).** Nielsen says override-as-malpractice is a *prediction* ("in a few more years"); only *failure to consult* AI is his present-tense claim. Correct the tense.

3. **"AI + human < AI" is a conditional, compressed into a slogan.** Present it as documented-in-cases-under-conditions, not a law.

4. **"Perishable vs. durable skills" is not WEF's own terminology** — attribute the gloss (America Succeeds uses "durable skills"; WEF uses "core skills"/"skill disruption"). WEF's *numbers* (39%, 8-of-10 durable by 2030) are verified and solid.

5. **Solid / high-confidence:** Rosenblatt 1958 (Wayback); Agrawal-Gans-Goldfarb prediction-vs-judgment; Brynjolfsson Turing Trap; WEF 39%/durable-skills figures; the existence of differently-distributed human/AI errors in imaging (npj Digital Medicine 2025).

6. **Secondary, verify-before-final:** UTS offloading report, Cell/Patterns reallocation paper, Frontiers cognitive-paradox paper, and especially the "Google Deep Research synthesis" (the origin of the cognitive-debt symptom taxonomy — a framework, not a primary study).
