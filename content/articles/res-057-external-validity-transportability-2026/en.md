---
lang: en
title: "External Validity and Transportability: From Experimental Samples to Target Populations"
slug: external-validity-transportability-2026
summary: "Distinguish internal from external validity and explain how sample selection, treatment versions, institutional context and general-equilibrium effects limit transportability."
---

## Definition

Internal validity asks whether the causal effect is credible for this sample under the identification assumptions; external validity asks whether it holds for other populations, places, periods or scales. A well-designed randomised experiment can have high internal validity yet be hard to generalise because the sample is special, the treatment version differs or institutions change [1][2].

Transportability requires describing effect heterogeneity in the target: who gains, who loses, dose and duration, implementation intensity, complementary institutions and general-equilibrium feedback. If an experiment covers volunteers while policy covers everyone, or a small pilot changes prices and wages in ways a large rollout does not, external validity is challenged [2][4]. [1][2]

## Intuition

Think of an experimental result as a map tested at one altitude: the map is precise in the test area, but at a different altitude air pressure, route length and supply points change; reusing it without stating test conditions mistakes local experience for a universal rule. [2][3]

## Formal expression

If the experimental effect is $\tau_{sample}$ and the target population is described by observable covariates $X$, then under additive conditional effects and selection on $X$, the target effect can be written $\tau_{target} = \sum_x P_{target}(x) \tau(x)$. If the distribution of a moderator $x$ differs from the experiment, the average effect changes even when every $\tau(x)$ is identified; the teaching indices here (base 100, low 84, high 115, stress 74) only illustrate changing target weights, not real experimental data [1][3][5]. [3][4]

Write the core relationship as a conditional expression: $R = B(1+r)$, where $B$ is the base state, $r$ the relative change and $R$ the resulting value. In the teaching example, the low scenario is 84, the base is 100, the high scenario is 115 and the stress scenario is 74, all in index points. The numbers only show how to substitute, compare and recompute; they are not measured data.

## When it applies

Conditions include differences between sample and target captured by observables, a consistent treatment version, no spillovers or general-equilibrium shifts, and comparable implementation fidelity. Policy evaluation should use heterogeneity analysis, dose response, replication in other regions and mechanism checks; when unobserved selection or macro feedback matters, external validity is only a conditional inference [2][4]. [4][5]

The expression holds only when definitions agree, units agree and the sample covers the target population. If coverage, base period or institutional constraints change, direct comparison mistakes a definitional difference for behavioural change. When conditions fail, downgrade the claim to a conditional statement saying for which definition, period and population it holds, add a comparison or robustness check, and label inferences beyond registered sources as hypotheses to test.

Note also that policy or market changes usually move several variables at once: treating other simultaneous shocks as the result of the mechanism here overstates the estimate, while selecting only samples or periods that support a conclusion can make it fail to replicate. A robust approach reports the baseline, alternative specifications and failure conditions together, so readers can retrace sources, definitions, data and calculations rather than remembering one precise-looking conclusion.

## Worked example

Use the same teaching assumptions: base 100, low 84, high 115 and stress 74, in index points. Check that these numbers match figures 1, 2 and 3, then recompute: high minus base is 115 − 100 = 15 index points, and the percentage change is (15 ÷ 100) × 100% ≈ 15.0%; stress minus base is 74 − 100 = -26 index points, about -26.0%.

| Scenario | Value (index points) | Difference vs base | Percent vs base |
| --- | --- | --- | --- |
| Low | 84 | -16 | -16.0% |
| Base | 100 | 0 | 0.0% |
| High | 115 | 15 | 15.0% |
| Stress | 74 | -26 | -26.0% |

The point is not memorising four results but seeing why each step is set up: $B$ is the base, $r$ the relative change and $R$ the result. When one condition changes, say whether it is a definition, sample or institutional change before comparing numbers.

## Common mistakes

Common mistakes are treating statistical significance as universal validity or assuming randomisation automatically generalises. Randomisation addresses assignment, not representativeness; another mistake is comparing only average effects while ignoring distributional effects, since averages may hide losers. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "External Validity", "Transportability" and "Treatment Version", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

When reviewing "External Validity and Transportability: From Experimental Samples to Target Populations", turn each step into a checkable question: does the definition match a registered source? What are the unit, base period and denominator? Which link in the mechanism is only the author's inference? Would the conclusion hold under another sample, period or institutional setting? Registered sources can be updated or revised, so keep access dates and versions; judgements beyond the five registered sources should be stated as hypotheses rather than hidden behind "research shows".

## Related

- Suggested reading: RES-014 (Control Variables and Confounding).

## Figures

The three figures check the mechanism, comparison and numeric review of External Validity and Transportability: From Experimental Samples to Target Populations; all numbers are one set of teaching assumptions, not measured data.

<figure>
  <svg role="img" aria-labelledby="res-057-en-1-title res-057-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-057-en-1-title">External Validity and Transportability: From Experimental Samples to Target Populations Figure 1</title>
    <desc id="res-057-en-1-desc">Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <rect x="24" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.25"/><text x="67" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Start</text><text x="67" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">84</text><line x1="110" y1="125" x2="146" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="146" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.42"/><text x="189" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Mechanism</text><text x="189" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><line x1="232" y1="125" x2="268" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="268" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.6"/><text x="311" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Transmission</text><text x="311" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">115</text><line x1="354" y1="125" x2="390" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="390" y="96" width="50" height="58" rx="8" fill="var(--border)" opacity="0.5"/><text x="415" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Outcome</text><text x="415" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">74</text><text x="230" y="188" font-size="10" text-anchor="middle" fill="var(--muted)" font-family="inherit">Start 84 → Mechanism 100 → Transmission 115 → Outcome 74</text>
  </svg>
  <figcaption>Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-057-en-2-title res-057-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-057-en-2-title">External Validity and Transportability: From Experimental Samples to Target Populations Figure 2</title>
    <desc id="res-057-en-2-desc">Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <text x="26" y="84" font-size="10" fill="var(--text)" font-family="inherit">Scenario 1 84</text><rect x="150" y="72" width="159" height="18" rx="4" fill="var(--accent)" opacity="0.35"/><text x="313" y="86" font-size="10" fill="var(--muted)" font-family="inherit">84 index points</text><text x="26" y="128" font-size="10" fill="var(--text)" font-family="inherit">Base 100</text><rect x="150" y="116" width="190" height="18" rx="4" fill="var(--accent)" opacity="0.50"/><text x="344" y="130" font-size="10" fill="var(--muted)" font-family="inherit">100 index points</text><text x="26" y="172" font-size="10" fill="var(--text)" font-family="inherit">Scenario 2 115</text><rect x="150" y="160" width="218" height="18" rx="4" fill="var(--accent)" opacity="0.65"/><text x="372" y="174" font-size="10" fill="var(--muted)" font-family="inherit">115 index points</text><text x="26" y="216" font-size="10" fill="var(--text)" font-family="inherit">Stress 74</text><rect x="150" y="204" width="140" height="18" rx="4" fill="var(--accent)" opacity="0.80"/><text x="294" y="218" font-size="10" fill="var(--muted)" font-family="inherit">74 index points</text><text x="230" y="264" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Read base first, then deviations and stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-057-en-3-title res-057-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-057-en-3-title">External Validity and Transportability: From Experimental Samples to Target Populations Figure 3</title>
    <desc id="res-057-en-3-desc">Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <line x1="36" y1="220" x2="424" y2="220" stroke="var(--border)" stroke-width="1"/><rect x="60" y="120" width="50" height="100" rx="4" fill="var(--accent)" opacity="0.72"/><text x="85" y="112" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">84</text><text x="85" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 1 84</text><rect x="152" y="101" width="50" height="119" rx="4" fill="var(--accent)" opacity="0.72"/><text x="177" y="93" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><text x="177" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Base 100</text><rect x="244" y="84" width="50" height="136" rx="4" fill="var(--accent)" opacity="0.72"/><text x="269" y="76" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">115</text><text x="269" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 2 115</text><rect x="336" y="132" width="50" height="88" rx="4" fill="var(--accent)" opacity="0.72"/><text x="361" y="124" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">74</text><text x="361" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Stress 74</text><text x="230" y="268" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Check order: definition → unit → scenario → source</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

## Exercises

1. **Concept check.** Define "External Validity" and "Transportability" in two sentences each, and explain why "Treatment Version" is introduced as a boundary condition.
2. **Mechanism chain.** Using condition–mechanism–outcome–boundary, trace "External Validity" through "Transportability" to "Treatment Version", and add one counterexample that could break the chain.
3. **Calculation (high scenario).** The teaching example uses base 100, low 84, high 115 and stress 74 (unit: index points). Compute the high-versus-base difference and percentage change (one decimal), and explain why it is not measured growth.
4. **Calculation (stress scenario).** Compute stress 74 minus low 84 and the stress-to-low ratio (two decimals), then the stress-versus-base percentage change (one decimal).
5. **Role of sources.** What function does source [1], "Introductory Statistics 2e", serve in this article? Can it alone prove every causal or historical claim?
6. **Chart check.** Figures 2 and 3 show 84, 100, 115 and 74. What type of evidence are these numbers, and how would you correct a claim that the stress scenario is a forecast?
7. **Definition checklist.** To verify any key number in this article, which four definition items must be recorded? State one evidence limit made explicit here.
8. **Alternative explanations.** Around "Transportability", give two alternative explanations that could make the observed relationship vanish or reverse, each with a testable implication.
9. **Related reading.** When comparing this article with related article RES-014, if one discusses nominal values and the other real values, what conversion is needed before comparison and why?
10. **Transfer boundary.** Before moving the conclusion about "Treatment Version" to another institutional setting, which three conditions must be checked? Rewrite the conclusion as a conditional hypothesis.
11. **Verification workflow.** Design a minimal four-step workflow from primary material to chart, and identify where a teaching example is most likely to be miswritten as measured data.

## Answers and scoring guide

1. **Reference answer:** "External Validity" fixes the object and definition, "Transportability" links conditions to outcomes, and "Treatment Version" bounds applicability; they are not interchangeable (4 points). Common mistake: treating the first two as synonyms. **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
2. **Reference answer:** Condition change → "Transportability" alters incentives, prices or information → directional outcome → "Treatment Version" bounds the range; the counterexample must name a specific failing link (5 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
3. **Reference answer:** Difference 115 − 100 = 15 index points; percentage (15 ÷ 100) × 100% ≈ 15.0%. These are teaching assumptions, not measured growth (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
4. **Reference answer:** Difference 74 − 84 = -10 index points; ratio 74 ÷ 84 ≈ 0.88; versus base (74 − 100) ÷ 100 × 100% ≈ -26.0% (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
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
| [1] Introductory Statistics 2e (OpenStax, Rice University) | Checks definitions, measurement conventions or background for External Validity; not an endorsement of every conclusion. |
| [2] NBER Working Papers and History (NBER) | Checks definitions, measurement conventions or background for Transportability; not an endorsement of every conclusion. |
| [3] World Bank Open Data (World Bank) | Checks definitions, measurement conventions or background for Treatment Version; not an endorsement of every conclusion. |
| [4] About the IMF (IMF) | Checks definitions, measurement conventions or background for External Validity; not an endorsement of every conclusion. |
| [5] BIS statistics (BIS) | Checks definitions, measurement conventions or background for Transportability; not an endorsement of every conclusion. |

Each source is used only for the definitions, measures and background it covers; teaching examples and inferences are labelled in the text and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-028-01"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
2. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
3. World Bank. *World Bank Open Data*. World Bank. <https://data.worldbank.org/> (accessed 2026-12-22)
4. International Monetary Fund. *About the IMF*. IMF. <https://www.imf.org/en/About> (accessed 2026-12-22)
5. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
