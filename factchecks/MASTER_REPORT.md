# Fact-Check Master Report — Irreducibly Human (flagship monograph)
**Date:** 2026-05-31 · **Scope:** all 9 chapters (Introduction + 7 Tier chapters + Conclusion) + back matter · **Method:** 7-step pass (extract → classify → web-verify → verdict → per-chapter assertion file → fix/flag → report), three parallel checkers.

## Headline
The manuscript is **factually sound and unusually well-disciplined** — the corrections caught during the research pass were applied faithfully, so the draft arrived with most hazards already neutralized. Across ~110 load-bearing assertions: **~96 CONFIRMED**, **2 CONTRADICTED and fixed**, **0 invented sources**. Every AI Wayback anchor (Hume, Rosenblatt, Moravec, Baudrillard, Flavell, Pearl, Hayek, Aristotle, Wiener) verified. Ten assertion tables in `factchecks/`.

This book carried the highest factual risk of the series — citation-dense, many 2025–26 preprints, several secondary/industry figures — and it came through clean because the unverifiable claims were *omitted or labeled at draft time* rather than asserted.

---

## The two contradictions (both fixed)
1. **Conclusion — Wiener quote.** The verbatim line from *The Human Use of Human Beings* (1950) is "an **even** more demanding struggle against the limitations of our intelligence" — the draft had "ever." Fixed.
2. **Tier 7 — Jubilee Centre figure.** "4,136 professionals across six professions" could not be corroborated; the Centre's cross-profession report is **3,502 across five professions** (law, medicine, teaching, business, nursing), with policing studied separately (~406 officers). Softened to "several thousand across six fields" with an inline note to pin the exact N against a single source. (The TIKTOC Ch 7 entry repeats "4,136" and should be updated too.)

---

## The high-risk claims — verified or correctly omitted
- **Tier 4 confidence inversion:** the unverifiable "34% / MIT / Jan 2025" figure was **kept out**; the verifiable result is attributed to **Carnegie Mellon (Cash et al., *Memory & Cognition* 2025)**. ✓
- **Tier 4 legal hallucinations:** kept as **two distinct Stanford RegLab studies** — Dahl et al., *Large Legal Fictions* (69–88%) and Magesh/Surani/Dahl, *Hallucination-Free?* (17–34%); no Yale. ✓
- **Tier 4 hallucination inevitability:** phrased "cannot be driven to zero in principle" under current training+eval regimes (Kalai et al., OpenAI Sept 2025), never "cannot be reduced." ✓
- **Tier 5 unverified numbers all confirmed ABSENT from prose** (grep-checked): the "CausaLab 92% / 0.471," the "$250B/yr Fortune 500," the "Causal Tongue-Tie 97%/50%," and the "kernel obstruction theorem (May 2026)." The argument stands on verified results instead: Corr2Cause (GPT-4 F1 = 29.08 vs ~20 baseline), *Causal Parrots* (TMLR 2023), the Causal Hierarchy Theorem (Bareinboim 2022), Obermeyer 2019 (re-phrased: a class of algorithms touching ~200M people; the study itself ~50k; ~26% sicker at equal risk score), PredPol/Ensign (FAT* 2018). ✓
- **Tier 3 Turing 73%:** carries the persona caveat (73% with a humanlike-persona prompt; ~36% without) — Jones & Bergen, arXiv:2503.23674. ✓
- **Tier 3 companion RCT:** Fang et al. (MIT Media Lab × OpenAI, 981, 4 wk) framed as correlational (voluntary heavy use); experimental manipulations null. ✓
- **Tier 3 sycophancy ~49%:** Cheng et al., *Science* (11 models). ✓ (journal year reads 2026; the chapter's "2025" is the preprint year — harmless; normalize book-wide if desired.)
- **Tier 7 Ratté/Comerica Park case:** Leo, **age 7** (not 11), ~3 days foster care, reunified after the father agreed to move out + supervised contact; the uncorroborated "motel for two weeks" detail correctly omitted. ✓
- **Tier 7 reckoning vs. judgment:** attributed to **Brian Cantwell Smith (2019)** as primary. ✓

## Citations pinned during the pass (now in the source lists)
- Tier 5: EHJ Open five-error paper — Dyer, *EHJ Open* 5(3):oeaf070 (2025); Frontiers over-correction "over 30%" — Stevens, Witkow & Isbell (2025).
- Tier 6: Woolley c-factor coefficients **confirmed exact** (turn-taking r=−0.41 P=.01; social sensitivity r=+0.26 P=.002; avg IQ non-significant) with the replication/general-factor critique footnoted; algorithmic monoculture — Kleinberg & Raghavan (PNAS 2021), Bommasani et al. (NeurIPS 2022); Habermas critique — Hammond, *J. Deliberative Democracy* 21(1) (2025); belief-offloading C1/C2/C3 — arXiv:2602.08754. Navajas confirmed *Nature Human Behaviour* (2018, N=5,180), **not Science**; Habermas Machine confirmed N=5,734.

---

## Remaining items for the author (notes, not errors)
Inline `<!-- FACT-CHECK FLAG -->` or `[verify]` markers retained where a claim is a genuinely-unresolvable secondary estimate or an author-owned decision:

1. **Jubilee Centre N** (Tier 7) — pin the exact number/profession-count, or keep "several thousand across six fields." Update the TIKTOC's "4,136" too.
2. **Companion-list inconsistency** — the back matter lists "Causal Reasoning" among companions; the Conclusion lists "Intelligence? (natural-history backbone)." Both are defensible (one is a course volume, one the applied backbone); reconcile which list is canonical.
3. **EIN 33-1984805 / 2025 founding** (back matter) — author-supplied; the org's IRS Form 990 is not yet on ProPublica (new org). Verify against IRS TEOS before final. (501(c)(3) status, Boston base, and Brown's Founder/CEO role are independently confirmed.)
4. **"Invisible groupthink" / "beneficial-drift"** (Tier 6) — preprint/speculative; framed as tagged hypotheses [Low], not findings. The specific *Invisible Groupthink* SSRN preprint could not be located.
5. **Qualitative-by-design illustrations** — Tier 3 (hollow-echo, Ivey microskills, forensic r≈0.55/β≈0.28, the 5.7-pt empathy CI), Tier 5 (the readmission opener as a documented composite; the "becausal" debate framing; finance/pharmacovigilance illustrations). All derive from the upstream "Google Deep Research" synthesis and are kept qualitative with author notes.
6. **A handful of secondary/commercial figures** flagged in place: the legal sanction ladder ($1K→$5K→$10K→~$86K), the $67.4B hallucination-cost and 38%-of-executives figures, and the companion user-counts (700% / Replika 30M / Character.AI 20M) — all presented as industry estimates / "tens of millions," not audited counts.

---

## Cross-cutting note
The book's central philosophical claim — that the highest tiers (especially Tier 7 wisdom) are **constitutively** beyond AI, not merely beyond current AI — is the author's argued thesis, **correctly tagged [Contested]** and presented with its strongest support (Smith's reckoning/judgment; the moral-responsibility gap), not as field consensus. That framing is the right call and should be preserved through editing.

## Status
**0 contradictions open.** All Wayback anchors verified. The remaining markers are author decisions and unresolvable secondary estimates, each labeled in place.
