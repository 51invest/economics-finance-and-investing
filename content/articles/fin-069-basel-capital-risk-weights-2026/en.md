---
lang: en
title: "Basel Capital Regulation: Risk-Weighted Assets, Leverage Ratios and Procyclicality"
slug: basel-capital-risk-weights-2026
summary: "Explain capital adequacy, risk-weighted assets, leverage ratios and countercyclical buffers, and analyse internal models, regulatory arbitrage and procyclicality."
---

## Definition

The Basel framework is built on three tiers of capital (CET1, additional tier 1 and tier 2) and risk-weighted assets (RWA), requiring banks to hold minimum capital against risk-adjusted assets plus capital conservation, countercyclical and systemically important buffers. The aim is for shareholders to absorb losses first and reduce risk borne by taxpayers and depositors [1][2].

Risk weights vary across sovereign, mortgage, corporate and trading-book exposures. Internal ratings-based models let large banks estimate default probabilities and loss rates, potentially more finely, but bring model risk, parameter procyclicality and RWA dispersion; regulators therefore add a leverage ratio (tier 1 capital / total exposure) as a floor independent of risk weights [3][5]. [1][2]

## Intuition

Think of capital rules as fire codes: risk-weighted capital is like specifying extinguishers by room use, precise but dependent on the blueprint; the leverage ratio is like a mandatory fire exit regardless of use, crude but hard to evade. Using both stops “blueprint beautification”. [2][3]

## Formal expression

Capital adequacy can be written $\text{CAR} = E / RWA$, where $E$ is eligible capital and $RWA$ risk-weighted assets; the leverage ratio is $LR = E_{T1} / Exposure$. In the teaching example (base 100, low 80, high 120, stress 68), if lower risk weights cut RWA from 100 to 80 with capital unchanged, CAR mechanically rises 25.0%; this is a denominator effect, not real improvement [1][4]. [3][4]

Write the core relationship as a conditional expression: $R = B(1+r)$, where $B$ is the base state, $r$ the relative change and $R$ the resulting value. In the teaching example, the low scenario is 80, the base is 100, the high scenario is 120 and the stress scenario is 68, all in index points. The numbers only show how to substitute, compare and recompute; they are not measured data.

## When it applies

Conditions include clear capital definitions, comparable risk weights, full inclusion of off-balance-sheet and derivative exposures, and independent supervisory resolution powers. Procyclicality arises because credit conditions and risk weights move together: in booms RWA falls and capital looks ample, while in downturns RWA rises and banks cut lending; countercyclical buffers and stress tests offset the amplification [2][5]. [4][5]

The expression holds only when definitions agree, units agree and the sample covers the target population. If coverage, base period or institutional constraints change, direct comparison mistakes a definitional difference for behavioural change. When conditions fail, downgrade the claim to a conditional statement saying for which definition, period and population it holds, add a comparison or robustness check, and label inferences beyond registered sources as hypotheses to test.

Note also that policy or market changes usually move several variables at once: treating other simultaneous shocks as the result of the mechanism here overstates the estimate, while selecting only samples or periods that support a conclusion can make it fail to replicate. A robust approach reports the baseline, alternative specifications and failure conditions together, so readers can retrace sources, definitions, data and calculations rather than remembering one precise-looking conclusion.

## Worked example

Use the same teaching assumptions: base 100, low 80, high 120 and stress 68, in index points. Check that these numbers match figures 1, 2 and 3, then recompute: high minus base is 120 − 100 = 20 index points, and the percentage change is (20 ÷ 100) × 100% ≈ 20.0%; stress minus base is 68 − 100 = -32 index points, about -32.0%.

| Scenario | Value (index points) | Difference vs base | Percent vs base |
| --- | --- | --- | --- |
| Low | 80 | -20 | -20.0% |
| Base | 100 | 0 | 0.0% |
| High | 120 | 20 | 20.0% |
| Stress | 68 | -32 | -32.0% |

The point is not memorising four results but seeing why each step is set up: $B$ is the base, $r$ the relative change and $R$ the result. When one condition changes, say whether it is a definition, sample or institutional change before comparing numbers.

## Common mistakes

Common mistakes are equating higher capital ratios with “less money to lend” or treating internal models as precise physical measurement. Capital is a funding and loss-absorption buffer, not cash reserves; risk weights can be gamed through arbitrage, model underestimation or securitisation, so leverage and liquidity metrics plus consolidated supervision are needed. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Risk-Weighted Assets", "Capital Adequacy Ratio" and "Procyclicality", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

When reviewing "Basel Capital Regulation: Risk-Weighted Assets, Leverage Ratios and Procyclicality", turn each step into a checkable question: does the definition match a registered source? What are the unit, base period and denominator? Which link in the mechanism is only the author's inference? Would the conclusion hold under another sample, period or institutional setting? Registered sources can be updated or revised, so keep access dates and versions; judgements beyond the five registered sources should be stated as hypotheses rather than hidden behind "research shows".

## Related

- Suggested reading: FIN-030 (Financial Stability).

## Figures

The three figures check the mechanism, comparison and numeric review of Basel Capital Regulation: Risk-Weighted Assets, Leverage Ratios and Procyclicality; all numbers are one set of teaching assumptions, not measured data.

<figure>
  <svg role="img" aria-labelledby="fin-069-en-1-title fin-069-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-069-en-1-title">Basel Capital Regulation: Risk-Weighted Assets, Leverage Ratios and Procyclicality Figure 1</title>
    <desc id="fin-069-en-1-desc">Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <rect x="24" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.25"/><text x="67" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Start</text><text x="67" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">80</text><line x1="110" y1="125" x2="146" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="146" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.42"/><text x="189" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Mechanism</text><text x="189" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><line x1="232" y1="125" x2="268" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="268" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.6"/><text x="311" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Transmission</text><text x="311" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">120</text><line x1="354" y1="125" x2="390" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="390" y="96" width="50" height="58" rx="8" fill="var(--border)" opacity="0.5"/><text x="415" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Outcome</text><text x="415" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text><text x="230" y="188" font-size="10" text-anchor="middle" fill="var(--muted)" font-family="inherit">Start 80 → Mechanism 100 → Transmission 120 → Outcome 68</text>
  </svg>
  <figcaption>Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-069-en-2-title fin-069-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-069-en-2-title">Basel Capital Regulation: Risk-Weighted Assets, Leverage Ratios and Procyclicality Figure 2</title>
    <desc id="fin-069-en-2-desc">Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <text x="26" y="84" font-size="10" fill="var(--text)" font-family="inherit">Scenario 1 80</text><rect x="150" y="72" width="145" height="18" rx="4" fill="var(--accent)" opacity="0.35"/><text x="299" y="86" font-size="10" fill="var(--muted)" font-family="inherit">80 index points</text><text x="26" y="128" font-size="10" fill="var(--text)" font-family="inherit">Base 100</text><rect x="150" y="116" width="182" height="18" rx="4" fill="var(--accent)" opacity="0.50"/><text x="336" y="130" font-size="10" fill="var(--muted)" font-family="inherit">100 index points</text><text x="26" y="172" font-size="10" fill="var(--text)" font-family="inherit">Scenario 2 120</text><rect x="150" y="160" width="218" height="18" rx="4" fill="var(--accent)" opacity="0.65"/><text x="372" y="174" font-size="10" fill="var(--muted)" font-family="inherit">120 index points</text><text x="26" y="216" font-size="10" fill="var(--text)" font-family="inherit">Stress 68</text><rect x="150" y="204" width="124" height="18" rx="4" fill="var(--accent)" opacity="0.80"/><text x="278" y="218" font-size="10" fill="var(--muted)" font-family="inherit">68 index points</text><text x="230" y="264" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Read base first, then deviations and stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-069-en-3-title fin-069-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-069-en-3-title">Basel Capital Regulation: Risk-Weighted Assets, Leverage Ratios and Procyclicality Figure 3</title>
    <desc id="fin-069-en-3-desc">Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <line x1="36" y1="220" x2="424" y2="220" stroke="var(--border)" stroke-width="1"/><rect x="60" y="129" width="50" height="91" rx="4" fill="var(--accent)" opacity="0.72"/><text x="85" y="121" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">80</text><text x="85" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 1 80</text><rect x="152" y="106" width="50" height="114" rx="4" fill="var(--accent)" opacity="0.72"/><text x="177" y="98" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><text x="177" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Base 100</text><rect x="244" y="84" width="50" height="136" rx="4" fill="var(--accent)" opacity="0.72"/><text x="269" y="76" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">120</text><text x="269" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 2 120</text><rect x="336" y="143" width="50" height="77" rx="4" fill="var(--accent)" opacity="0.72"/><text x="361" y="135" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text><text x="361" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Stress 68</text><text x="230" y="268" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Check order: definition → unit → scenario → source</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

## Exercises

1. **Concept check.** Define "Risk-Weighted Assets" and "Capital Adequacy Ratio" in two sentences each, and explain why "Procyclicality" is introduced as a boundary condition.
2. **Mechanism chain.** Using condition–mechanism–outcome–boundary, trace "Risk-Weighted Assets" through "Capital Adequacy Ratio" to "Procyclicality", and add one counterexample that could break the chain.
3. **Calculation (high scenario).** The teaching example uses base 100, low 80, high 120 and stress 68 (unit: index points). Compute the high-versus-base difference and percentage change (one decimal), and explain why it is not measured growth.
4. **Calculation (stress scenario).** Compute stress 68 minus low 80 and the stress-to-low ratio (two decimals), then the stress-versus-base percentage change (one decimal).
5. **Role of sources.** What function does source [1], "BIS statistics", serve in this article? Can it alone prove every causal or historical claim?
6. **Chart check.** Figures 2 and 3 show 80, 100, 120 and 68. What type of evidence are these numbers, and how would you correct a claim that the stress scenario is a forecast?
7. **Definition checklist.** To verify any key number in this article, which four definition items must be recorded? State one evidence limit made explicit here.
8. **Alternative explanations.** Around "Capital Adequacy Ratio", give two alternative explanations that could make the observed relationship vanish or reverse, each with a testable implication.
9. **Related reading.** When comparing this article with related article FIN-030, if one discusses nominal values and the other real values, what conversion is needed before comparison and why?
10. **Transfer boundary.** Before moving the conclusion about "Procyclicality" to another institutional setting, which three conditions must be checked? Rewrite the conclusion as a conditional hypothesis.
11. **Verification workflow.** Design a minimal four-step workflow from primary material to chart, and identify where a teaching example is most likely to be miswritten as measured data.

## Answers and scoring guide

1. **Reference answer:** "Risk-Weighted Assets" fixes the object and definition, "Capital Adequacy Ratio" links conditions to outcomes, and "Procyclicality" bounds applicability; they are not interchangeable (4 points). Common mistake: treating the first two as synonyms. **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
2. **Reference answer:** Condition change → "Capital Adequacy Ratio" alters incentives, prices or information → directional outcome → "Procyclicality" bounds the range; the counterexample must name a specific failing link (5 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
3. **Reference answer:** Difference 120 − 100 = 20 index points; percentage (20 ÷ 100) × 100% ≈ 20.0%. These are teaching assumptions, not measured growth (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
4. **Reference answer:** Difference 68 − 80 = -12 index points; ratio 68 ÷ 80 ≈ 0.85; versus base (68 − 100) ÷ 100 × 100% ≈ -32.0% (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
5. **Reference answer:** Source [1] checks definitions, measurement or institutional background; it cannot alone prove every causal or historical claim and needs primary data, counterfactuals and cross-sources (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
6. **Reference answer:** The figures are one set of teaching assumptions (unit: index points), not official statistics or forecasts; rewrite as a stress-scenario teaching assumption with unit and base stated (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
7. **Reference answer:** Four definition items: unit (index points), denominator or base (100), time range and frequency, and coverage; the stated limit is that figures are teaching assumptions (5 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
8. **Reference answer:** Alternatives can be definition change or sample selection/reverse causality, each with a testable implication such as a smaller gap after unifying definitions or instability after an external shock (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
9. **Reference answer:** Convert nominal values to real values with the same price index or to one base period, and state the index and base; direct comparison mistakes price change for volume change (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
10. **Reference answer:** Check information availability, comparable incentives and rule enforcement/institutional setting, then rewrite as "under conditions X, Y may follow" (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
11. **Reference answer:** Workflow: source and claim → definition/unit/denominator → recompute four scenarios → compare caption and source table → record version; caption/text labelling is most error-prone (5 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.

## Source-to-claim map

| Source | Main claim supported |
| --- | --- |
| [1] BIS statistics (BIS) | Checks definitions, measurement conventions or background for Risk-Weighted Assets; not an endorsement of every conclusion. |
| [2] About the BIS: history (BIS) | Checks definitions, measurement conventions or background for Capital Adequacy Ratio; not an endorsement of every conclusion. |
| [3] Principles of Finance (OpenStax, Rice University) | Checks definitions, measurement conventions or background for Procyclicality; not an endorsement of every conclusion. |
| [4] The Global Financial Crisis (Federal Reserve History) | Checks definitions, measurement conventions or background for Risk-Weighted Assets; not an endorsement of every conclusion. |
| [5] European Central Bank (ECB) | Checks definitions, measurement conventions or background for Capital Adequacy Ratio; not an endorsement of every conclusion. |

Each source is used only for the definitions, measures and background it covers; teaching examples and inferences are labelled in the text and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-001-02"></div>

## Sources

1. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
2. Bank for International Settlements. *About the BIS: history*. BIS. <https://www.bis.org/about/history.htm> (accessed 2026-12-22)
3. Dahlquist, Julie; Knight, Rainford; Cooper, E. Bracy; et al.. *Principles of Finance*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/1-why-it-matters> (accessed 2026-12-22)
4. Federal Reserve History. *The Global Financial Crisis*. Federal Reserve History. <https://www.federalreservehistory.org/essays/global-financial-crisis> (accessed 2026-12-22)
5. European Central Bank. *European Central Bank*. ECB. <https://www.ecb.europa.eu/home/html/index.en.html> (accessed 2026-12-22)
