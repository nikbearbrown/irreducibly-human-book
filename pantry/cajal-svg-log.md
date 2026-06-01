# CAJAL SVG Generation Log — Irreducibly Human (flagship monograph)

## Run: 2026-05-31
Full CAJAL figure pass on the 9 chapters (Introduction + 7 Tier chapters + Conclusion). Planned figures per chapter, wrote per-chapter CAJAL reports (`pantry/<stem>-cajal.md`), generated static SVGs in the series' brutalist house style (EB Garamond / IBM Plex Mono; palette #2a1a0e ink, #C8102E red, #6B3520 brown, #545454, #D4D4D4, #F5EFE8; viewBox 0 0 700 420; shared arrow marker; one red data element per figure; unicode labels, no LaTeX; `&` escaped), inserted figure references (`images/<stem>-fig-NN.png` + italic caption), and rasterized SVG→PNG via Python svglib/reportlab at 2917px.

The stale scaffold (`irreducibly-human-wayback.md` from a defunct chapter structure) was archived to `pantry/_stale-scaffold/` before this pass. As the flagship, tier chapters got 2 figures each; intro 2; conclusion 1.

## Summary
Chapters processed: 9 · SVGs: 17 · PNGs: 17 · figure references inserted: 17.
Consistency: every referenced figure resolves to a real PNG — **zero orphans, zero broken references** (verified programmatically). All SVGs well-formed XML (two early duplicate-attribute `<text>` elements were caught and fixed before validation). House brutalist style throughout; one red accent per figure.
Signature figures: **the master 7-tier ladder** (I.1, deprioritize/supervise/protect bands, red apex) and the recursive-thesis loop (I.2); the negative-value band + two failure curves (Tier 1); Moravec's inversion + the digitize/meaning gap (Tier 2); the hollow echo + simulacrum-vs-genuine (Tier 3); **the confidence inversion** + the volume trap (Tier 4); Pearl's ladder with the machine pinned to rung 1 + prediction-vs-identification dissociation (Tier 5); invisible groupthink + the c-factor predictors (Tier 6); reckoning vs judgment + deinotes→phronesis (Tier 7); and the ascent retraced with the recursive capstone (C.1).
