---
lang: en
title: "Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias"
slug: missing-data-vintages-pit-2026
summary: "Distinguish MCAR, MAR and MNAR, and explain how revisions, release timing and point-in-time datasets affect backtests and research conclusions."
---

## Definition

Missing data have three common mechanisms: missing completely at random (MCAR, missingness unrelated to any variable), missing at random (MAR, missingness explained by observed variables) and missing not at random (MNAR, missingness related to the unobserved value itself). Dropping incomplete rows is acceptable under MCAR but causes selection bias under MAR or MNAR, where multiple imputation or sensitivity analysis is needed [1][2].

Macro data are revised: initial, final and benchmarked values can differ materially, and release timing determines what was visible at the time. Point-in-time (PIT) or vintage datasets store the value available on each release date to avoid look-ahead bias. Backtesting a past trading rule on today’s revised GDP or unemployment overstates performance, because the market did not know those final values then [2][4]. [1][2]

## Intuition

Think of data as a news story rewritten over time: the first draft is what readers saw then, the final version is corrected years later; testing past decisions on the final version is like grading an exam with answers unavailable at exam time—accurate-looking but not replicable. [2][3]

## Formal expression

Let $Y$ be the value and $M$ the missing indicator. If $P(M=1|Y_{obs},Y_{miss}) = P(M=1|Y_{obs})$, data are MAR and imputation can use observed covariates; if missingness depends on $Y_{miss}$ itself, data are MNAR and need bounds or selection models. Revision bias can be measured by mean and mean-squared differences between first-release and latest values; the teaching indices (base 100, low 90, high 108, stress 84) only illustrate version differences, not actual revision magnitudes [1][3][5]. [3][4]

Write the core relationship as a conditional expression: $R = B(1+r)$, where $B$ is the base state, $r$ the relative change and $R$ the resulting value. In the teaching example, the low scenario is 90, the base is 100, the high scenario is 108 and the stress scenario is 84, all in index points. The numbers only show how to substitute, compare and recompute; they are not measured data.

## When it applies

Conditions include a defensible missingness assumption, a correctly specified imputation model, manageable sample size and missing share, and an accurate release calendar. When missingness is extensive or related to outcomes, imputation creates false precision; when series have benchmark revisions, seasonal adjustment or redefinitions, fix the vintage date, record release timing and run sensitivity checks [2][4]. [4][5]

The expression holds only when definitions agree, units agree and the sample covers the target population. If coverage, base period or institutional constraints change, direct comparison mistakes a definitional difference for behavioural change. When conditions fail, downgrade the claim to a conditional statement saying for which definition, period and population it holds, add a comparison or robustness check, and label inferences beyond registered sources as hypotheses to test.

Note also that policy or market changes usually move several variables at once: treating other simultaneous shocks as the result of the mechanism here overstates the estimate, while selecting only samples or periods that support a conclusion can make it fail to replicate. A robust approach reports the baseline, alternative specifications and failure conditions together, so readers can retrace sources, definitions, data and calculations rather than remembering one precise-looking conclusion.

## Worked example

Use the same teaching assumptions: base 100, low 90, high 108 and stress 84, in index points. Check that these numbers match figures 1, 2 and 3, then recompute: high minus base is 108 − 100 = 8 index points, and the percentage change is (8 ÷ 100) × 100% ≈ 8.0%; stress minus base is 84 − 100 = -16 index points, about -16.0%.

| Scenario | Value (index points) | Difference vs base | Percent vs base |
| --- | --- | --- | --- |
| Low | 90 | -10 | -10.0% |
| Base | 100 | 0 | 0.0% |
| High | 108 | 8 | 8.0% |
| Stress | 84 | -16 | -16.0% |

The point is not memorising four results but seeing why each step is set up: $B$ is the base, $r$ the relative change and $R$ the result. When one condition changes, say whether it is a definition, sample or institutional change before comparing numbers.

## Common mistakes

Common mistakes are treating complete-case deletion as “clean data” or assuming the latest revision equals what was known historically. Another is ignoring release dates: even without revisions, late publication creates look-ahead bias. Report raw missing shares, imputation methods, vintage dates and sensitivity of main results. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Missing Mechanism", "Data Revision" and "Point-in-Time Data", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

When reviewing "Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias", turn each step into a checkable question: does the definition match a registered source? What are the unit, base period and denominator? Which link in the mechanism is only the author's inference? Would the conclusion hold under another sample, period or institutional setting? Registered sources can be updated or revised, so keep access dates and versions; judgements beyond the five registered sources should be stated as hypotheses rather than hidden behind "research shows".

## Related

- Suggested reading: RES-001 (Data Units and Statistical Definitions).

## Figures

The three figures check the mechanism, comparison and numeric review of Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias; all numbers are one set of teaching assumptions, not measured data.

<figure>
  <svg role="img" aria-labelledby="res-060-en-1-title res-060-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-060-en-1-title">Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias Figure 1</title>
    <desc id="res-060-en-1-desc">Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <rect x="24" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.25"/><text x="67" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Start</text><text x="67" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">90</text><line x1="110" y1="125" x2="146" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="146" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.42"/><text x="189" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Mechanism</text><text x="189" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><line x1="232" y1="125" x2="268" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="268" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.6"/><text x="311" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Transmission</text><text x="311" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">108</text><line x1="354" y1="125" x2="390" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="390" y="96" width="50" height="58" rx="8" fill="var(--border)" opacity="0.5"/><text x="415" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Outcome</text><text x="415" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">84</text><text x="230" y="188" font-size="10" text-anchor="middle" fill="var(--muted)" font-family="inherit">Start 90 → Mechanism 100 → Transmission 108 → Outcome 84</text>
  </svg>
  <figcaption>Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-060-en-2-title res-060-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-060-en-2-title">Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias Figure 2</title>
    <desc id="res-060-en-2-desc">Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <text x="26" y="84" font-size="10" fill="var(--text)" font-family="inherit">Scenario 1 90</text><rect x="150" y="72" width="182" height="18" rx="4" fill="var(--accent)" opacity="0.35"/><text x="336" y="86" font-size="10" fill="var(--muted)" font-family="inherit">90 index points</text><text x="26" y="128" font-size="10" fill="var(--text)" font-family="inherit">Base 100</text><rect x="150" y="116" width="202" height="18" rx="4" fill="var(--accent)" opacity="0.50"/><text x="356" y="130" font-size="10" fill="var(--muted)" font-family="inherit">100 index points</text><text x="26" y="172" font-size="10" fill="var(--text)" font-family="inherit">Scenario 2 108</text><rect x="150" y="160" width="218" height="18" rx="4" fill="var(--accent)" opacity="0.65"/><text x="372" y="174" font-size="10" fill="var(--muted)" font-family="inherit">108 index points</text><text x="26" y="216" font-size="10" fill="var(--text)" font-family="inherit">Stress 84</text><rect x="150" y="204" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.80"/><text x="324" y="218" font-size="10" fill="var(--muted)" font-family="inherit">84 index points</text><text x="230" y="264" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Read base first, then deviations and stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-060-en-3-title res-060-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-060-en-3-title">Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias Figure 3</title>
    <desc id="res-060-en-3-desc">Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <line x1="36" y1="220" x2="424" y2="220" stroke="var(--border)" stroke-width="1"/><rect x="60" y="106" width="50" height="114" rx="4" fill="var(--accent)" opacity="0.72"/><text x="85" y="98" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">90</text><text x="85" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 1 90</text><rect x="152" y="94" width="50" height="126" rx="4" fill="var(--accent)" opacity="0.72"/><text x="177" y="86" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><text x="177" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Base 100</text><rect x="244" y="84" width="50" height="136" rx="4" fill="var(--accent)" opacity="0.72"/><text x="269" y="76" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">108</text><text x="269" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 2 108</text><rect x="336" y="114" width="50" height="106" rx="4" fill="var(--accent)" opacity="0.72"/><text x="361" y="106" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">84</text><text x="361" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Stress 84</text><text x="230" y="268" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Check order: definition → unit → scenario → source</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

## Exercises

1. **Concept check.** Define "Missing Mechanism" and "Data Revision" in two sentences each, and explain why "Point-in-Time Data" is introduced as a boundary condition.
2. **Mechanism chain.** Using condition–mechanism–outcome–boundary, trace "Missing Mechanism" through "Data Revision" to "Point-in-Time Data", and add one counterexample that could break the chain.
3. **Calculation (high scenario).** The teaching example uses base 100, low 90, high 108 and stress 84 (unit: index points). Compute the high-versus-base difference and percentage change (one decimal), and explain why it is not measured growth.
4. **Calculation (stress scenario).** Compute stress 84 minus low 90 and the stress-to-low ratio (two decimals), then the stress-versus-base percentage change (one decimal).
5. **Role of sources.** What function does source [1], "Introductory Statistics 2e", serve in this article? Can it alone prove every causal or historical claim?
6. **Chart check.** Figures 2 and 3 show 90, 100, 108 and 84. What type of evidence are these numbers, and how would you correct a claim that the stress scenario is a forecast?
7. **Definition checklist.** To verify any key number in this article, which four definition items must be recorded? State one evidence limit made explicit here.
8. **Alternative explanations.** Around "Data Revision", give two alternative explanations that could make the observed relationship vanish or reverse, each with a testable implication.
9. **Related reading.** When comparing this article with related article RES-001, if one discusses nominal values and the other real values, what conversion is needed before comparison and why?
10. **Transfer boundary.** Before moving the conclusion about "Point-in-Time Data" to another institutional setting, which three conditions must be checked? Rewrite the conclusion as a conditional hypothesis.
11. **Verification workflow.** Design a minimal four-step workflow from primary material to chart, and identify where a teaching example is most likely to be miswritten as measured data.

## Answers and scoring guide

1. **Reference answer:** "Missing Mechanism" fixes the object and definition, "Data Revision" links conditions to outcomes, and "Point-in-Time Data" bounds applicability; they are not interchangeable (4 points). Common mistake: treating the first two as synonyms. **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
2. **Reference answer:** Condition change → "Data Revision" alters incentives, prices or information → directional outcome → "Point-in-Time Data" bounds the range; the counterexample must name a specific failing link (5 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
3. **Reference answer:** Difference 108 − 100 = 8 index points; percentage (8 ÷ 100) × 100% ≈ 8.0%. These are teaching assumptions, not measured growth (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
4. **Reference answer:** Difference 84 − 90 = -6 index points; ratio 84 ÷ 90 ≈ 0.93; versus base (84 − 100) ÷ 100 × 100% ≈ -16.0% (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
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
| [1] Introductory Statistics 2e (OpenStax, Rice University) | Checks definitions, measurement conventions or background for Missing Mechanism; not an endorsement of every conclusion. |
| [2] Gross Domestic Product (GDP) (FRED) | Checks definitions, measurement conventions or background for Data Revision; not an endorsement of every conclusion. |
| [3] Unemployment Rate (UNRATE) (FRED) | Checks definitions, measurement conventions or background for Point-in-Time Data; not an endorsement of every conclusion. |
| [4] Gross Domestic Product (BEA) | Checks definitions, measurement conventions or background for Missing Mechanism; not an endorsement of every conclusion. |
| [5] Employment Situation (BLS) | Checks definitions, measurement conventions or background for Data Revision; not an endorsement of every conclusion. |

Each source is used only for the definitions, measures and background it covers; teaching examples and inferences are labelled in the text and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-054-02"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP> (accessed 2026-12-22)
3. Federal Reserve Bank of St. Louis. *Unemployment Rate (UNRATE)*. FRED. <https://fred.stlouisfed.org/series/UNRATE> (accessed 2026-12-22)
4. U.S. Bureau of Economic Analysis. *Gross Domestic Product*. BEA. <https://www.bea.gov/data/gdp/gross-domestic-product> (accessed 2026-12-22)
5. U.S. Bureau of Labor Statistics. *Employment Situation*. BLS. <https://www.bls.gov/ces/> (accessed 2026-12-22)
