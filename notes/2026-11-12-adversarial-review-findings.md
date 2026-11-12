# Adversarial review findings — 2026-11-12

Banked during a bounded editing pass. **Finding 1 (cross-panel fusion in the headline
ceiling claim) has been FIXED** in `ARTICLE-are-your-llm-juries-independent.md` (the
headline no longer fuses Kohli's n_eff = 2.18 with the ChaosNLI 1/φ̄ ≈ 2.06 saturation, and
no longer asserts the universal "no panel size buys more than about two"). The two findings
below are **deferred for a future write session** — do NOT fix them in the same pass.

---

## FINDING 2 (MED-HIGH) — Rung-1 "different brand buys ≈ nothing" overstates its design authority

**Where:** "The instinct is to buy different vendors" section, Rung 1 (currently ~line 222:
"different brand ... buys ≈ nothing" / "vendor behaves like a *registered null*").

**The problem:** The evidence cited is the Frontier Paradox study (arXiv 2609.22512), which
reports a **range overlap** — cross-provider ρ̄ ≈ 0.42–0.56 sitting on top of within-Gemini
≈ 0.40. That is an **observational** comparison of correlation ranges, NOT a matched
same-items / same-rubric, swap-only-the-provider paired contrast. Calling vendor a
"registered null" borrows experimental-design authority (the language of a pre-registered
null variable deliberately tested and found inert) that observational range-overlap data does
not earn. The article already concedes the study is observational ("measured associations, not
a demonstrated cause"), but then still leans on the "registered null" framing, which is in
tension with that concession.

**Future fix (pick one):**
- Downgrade "buys ≈ nothing" / "registered null" to the weaker, defensible claim:
  "cross-provider error correlation is not obviously lower than within-provider" — a range
  overlap, not a demonstrated no-op.
- OR, if one exists, add a **matched within-study paired-Δρ contrast** (same items, same
  rubric, same everything except provider) that actually isolates the provider effect, and
  cite that as the warrant for the stronger claim.

---

## FINDING 3 (MED) — "difficulty inflates φ̄ ⇒ n_eff is conservative" shield does NOT cleanly transfer to the spectral (ESDOF) estimand

**Where:** The difficulty-confound shield is stated for the **Kish** variance effective-n
(e.g. the Jo–Garg–Raghavan passage, ~line 392: "difficulty *inflates* raw φ̄, so the n_eff
computed from it *understates* ... conservative with respect to the difficulty objection").
But the article ALSO recommends **ESDOF / spectral participation-ratio** (Σλ)²/Σλ² as a
design-time screen (the "ESDOF / participation ratio" recipe, ~line 470+).

**The problem:** For a **fixed mean correlation**, the spectral count is **maximized by
equicorrelation** and **reduced by heterogeneity** (the article itself notes this in the
"Which '2'?" box: equicorrelation has the most spectral independence; heterogeneous pairs
have less). Difficulty-induced correlation is **heterogeneous** across judge pairs (judges
differ in how strongly their errors track item difficulty). Therefore the "conservative
direction" argument that holds for Kish (where only the mean φ̄ enters, so inflating it can
only push n_eff down = cautious) does NOT transfer cleanly to the spectral estimand: adding
heterogeneous difficulty structure can move the spectral number in a direction that is not
obviously "cautious." The article flags that "the arrow can reverse" (end of the JGR passage)
but **never signs the bias for ESDOF** — it leaves the reader without a direction.

**Future fix:** At the ESDOF recipe, state **explicitly** whether difficulty inflation makes
the spectral (participation-ratio) number **optimistic or pessimistic** — i.e. sign the bias
for ESDOF the way the article signs it ("conservative / understates") for Kish. If the sign is
genuinely ambiguous (depends on the heterogeneity pattern), say that outright rather than
leaving the Kish-only shield standing next to an ESDOF recommendation that it does not cover.
