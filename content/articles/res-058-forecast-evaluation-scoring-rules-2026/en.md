---
lang: en
title: "Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration"
slug: forecast-evaluation-scoring-rules-2026
summary: "Introduce proper scoring rules, probability calibration, baseline models and rolling out-of-sample evaluation, explaining why accuracy alone is insufficient for probabilistic forecasts."
---

## Definition

Forecast evaluation must consider discrimination (ranking or direction), calibration (whether a stated 70% event occurs about 70% of the time) and economic value under decision costs. Hit rates or mean squared error alone can reward extreme calls or ignore the distribution, so probabilistic forecasts need proper scoring rules [1][2].

A proper scoring rule is optimised in expectation by reporting the true probability, such as the Brier score for binary events or log loss; continuous forecasts use quantile loss and interval coverage. Baseline models should come before complex ones: random walk, historical mean, seasonal naive and simple linear models are hard to beat, and high accuracy without a baseline is not credible [2][4]. [1][2]

## Intuition

Think of forecast evaluation as weather forecasting: saying “it will rain tomorrow” is not enough; check whether “70% chance” really implies rain about seven times in ten, and whether a city should carry umbrellas or cancel outdoor events. Scoring rules measure probability accuracy and decision value together. [2][3]

## Formal expression

The Brier score is $BS = \frac{1}{N} \sum_{t=1}^N (p_t - o_t)^2$, where $p_t$ is the forecast probability and $o_t \in \{0,1\}$ the outcome; lower is better, and the true probability is the optimal report. Between a model that always says 50% and one that says 70% on 100 occasions and 30% on 30 others with good calibration, the latter has a lower Brier score; actual values depend on outcomes, not average probability alone [1][3][5]. [3][4]

Write the core relationship as a conditional expression: $R = B(1+r)$, where $B$ is the base state, $r$ the relative change and $R$ the resulting value. In the teaching example, the low scenario is 88, the base is 100, the high scenario is 112 and the stress scenario is 78, all in index points. The numbers only show how to substitute, compare and recompute; they are not measured data.

## When it applies

Conditions include separating evaluation from training, no look-ahead or survivorship bias, clear event definitions, sufficient sample size and inclusion of decision costs. Structural breaks, data revisions or selection bias cause drift; use rolling windows, multiple time-series folds and calibration plots, and record baselines and failures [2][4]. [4][5]

The expression holds only when definitions agree, units agree and the sample covers the target population. If coverage, base period or institutional constraints change, direct comparison mistakes a definitional difference for behavioural change. When conditions fail, downgrade the claim to a conditional statement saying for which definition, period and population it holds, add a comparison or robustness check, and label inferences beyond registered sources as hypotheses to test.

Note also that policy or market changes usually move several variables at once: treating other simultaneous shocks as the result of the mechanism here overstates the estimate, while selecting only samples or periods that support a conclusion can make it fail to replicate. A robust approach reports the baseline, alternative specifications and failure conditions together, so readers can retrace sources, definitions, data and calculations rather than remembering one precise-looking conclusion.

## Worked example

Use the same teaching assumptions: base 100, low 88, high 112 and stress 78, in index points. Check that these numbers match figures 1, 2 and 3, then recompute: high minus base is 112 − 100 = 12 index points, and the percentage change is (12 ÷ 100) × 100% ≈ 12.0%; stress minus base is 78 − 100 = -22 index points, about -22.0%.

| Scenario | Value (index points) | Difference vs base | Percent vs base |
| --- | --- | --- | --- |
| Low | 88 | -12 | -12.0% |
| Base | 100 | 0 | 0.0% |
| High | 112 | 12 | 12.0% |
| Stress | 78 | -22 | -22.0% |

The point is not memorising four results but seeing why each step is set up: $B$ is the base, $r$ the relative change and $R$ the result. When one condition changes, say whether it is a definition, sample or institutional change before comparing numbers.

## Common mistakes

Common mistakes are treating “direction was right” as a good forecast while ignoring magnitude and probability, or looking only at a single backtest mean while ignoring tails, regime shifts and calibration. Report calibration curves, interval coverage, scores and baseline differences, and state when the model fails. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Proper Scoring Rule", "Probability Calibration" and "Out-of-Sample Evaluation", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

When reviewing "Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration", turn each step into a checkable question: does the definition match a registered source? What are the unit, base period and denominator? Which link in the mechanism is only the author's inference? Would the conclusion hold under another sample, period or institutional setting? Registered sources can be updated or revised, so keep access dates and versions; judgements beyond the five registered sources should be stated as hypotheses rather than hidden behind "research shows".

## Related

- Suggested reading: RES-026 (Forecasting and Machine Learning).

## Figures

The three figures check the mechanism, comparison and numeric review of Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration; all numbers are one set of teaching assumptions, not measured data.

<figure>
  <svg role="img" aria-labelledby="res-058-en-1-title res-058-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-058-en-1-title">Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration Figure 1</title>
    <desc id="res-058-en-1-desc">Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <rect x="24" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.25"/><text x="67" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Start</text><text x="67" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">88</text><line x1="110" y1="125" x2="146" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="146" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.42"/><text x="189" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Mechanism</text><text x="189" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><line x1="232" y1="125" x2="268" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="268" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.6"/><text x="311" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Transmission</text><text x="311" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text><line x1="354" y1="125" x2="390" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="390" y="96" width="50" height="58" rx="8" fill="var(--border)" opacity="0.5"/><text x="415" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Outcome</text><text x="415" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">78</text><text x="230" y="188" font-size="10" text-anchor="middle" fill="var(--muted)" font-family="inherit">Start 88 → Mechanism 100 → Transmission 112 → Outcome 78</text>
  </svg>
  <figcaption>Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-058-en-2-title res-058-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-058-en-2-title">Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration Figure 2</title>
    <desc id="res-058-en-2-desc">Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <text x="26" y="84" font-size="10" fill="var(--text)" font-family="inherit">Scenario 1 88</text><rect x="150" y="72" width="171" height="18" rx="4" fill="var(--accent)" opacity="0.35"/><text x="325" y="86" font-size="10" fill="var(--muted)" font-family="inherit">88 index points</text><text x="26" y="128" font-size="10" fill="var(--text)" font-family="inherit">Base 100</text><rect x="150" y="116" width="195" height="18" rx="4" fill="var(--accent)" opacity="0.50"/><text x="349" y="130" font-size="10" fill="var(--muted)" font-family="inherit">100 index points</text><text x="26" y="172" font-size="10" fill="var(--text)" font-family="inherit">Scenario 2 112</text><rect x="150" y="160" width="218" height="18" rx="4" fill="var(--accent)" opacity="0.65"/><text x="372" y="174" font-size="10" fill="var(--muted)" font-family="inherit">112 index points</text><text x="26" y="216" font-size="10" fill="var(--text)" font-family="inherit">Stress 78</text><rect x="150" y="204" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.80"/><text x="306" y="218" font-size="10" fill="var(--muted)" font-family="inherit">78 index points</text><text x="230" y="264" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Read base first, then deviations and stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-058-en-3-title res-058-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-058-en-3-title">Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration Figure 3</title>
    <desc id="res-058-en-3-desc">Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <line x1="36" y1="220" x2="424" y2="220" stroke="var(--border)" stroke-width="1"/><rect x="60" y="113" width="50" height="107" rx="4" fill="var(--accent)" opacity="0.72"/><text x="85" y="105" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">88</text><text x="85" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 1 88</text><rect x="152" y="98" width="50" height="122" rx="4" fill="var(--accent)" opacity="0.72"/><text x="177" y="90" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><text x="177" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Base 100</text><rect x="244" y="84" width="50" height="136" rx="4" fill="var(--accent)" opacity="0.72"/><text x="269" y="76" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text><text x="269" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 2 112</text><rect x="336" y="125" width="50" height="95" rx="4" fill="var(--accent)" opacity="0.72"/><text x="361" y="117" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">78</text><text x="361" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Stress 78</text><text x="230" y="268" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Check order: definition → unit → scenario → source</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

## Exercises

1. **Concept check.** Define "Proper Scoring Rule" and "Probability Calibration" in two sentences each, and explain why "Out-of-Sample Evaluation" is introduced as a boundary condition.
2. **Mechanism chain.** Using condition–mechanism–outcome–boundary, trace "Proper Scoring Rule" through "Probability Calibration" to "Out-of-Sample Evaluation", and add one counterexample that could break the chain.
3. **Calculation (high scenario).** The teaching example uses base 100, low 88, high 112 and stress 78 (unit: index points). Compute the high-versus-base difference and percentage change (one decimal), and explain why it is not measured growth.
4. **Calculation (stress scenario).** Compute stress 78 minus low 88 and the stress-to-low ratio (two decimals), then the stress-versus-base percentage change (one decimal).
5. **Role of sources.** What function does source [1], "Introductory Statistics 2e", serve in this article? Can it alone prove every causal or historical claim?
6. **Chart check.** Figures 2 and 3 show 88, 100, 112 and 78. What type of evidence are these numbers, and how would you correct a claim that the stress scenario is a forecast?
7. **Definition checklist.** To verify any key number in this article, which four definition items must be recorded? State one evidence limit made explicit here.
8. **Alternative explanations.** Around "Probability Calibration", give two alternative explanations that could make the observed relationship vanish or reverse, each with a testable implication.
9. **Related reading.** When comparing this article with related article RES-026, if one discusses nominal values and the other real values, what conversion is needed before comparison and why?
10. **Transfer boundary.** Before moving the conclusion about "Out-of-Sample Evaluation" to another institutional setting, which three conditions must be checked? Rewrite the conclusion as a conditional hypothesis.
11. **Verification workflow.** Design a minimal four-step workflow from primary material to chart, and identify where a teaching example is most likely to be miswritten as measured data.

## Answers and scoring guide

1. **Reference answer:** "Proper Scoring Rule" fixes the object and definition, "Probability Calibration" links conditions to outcomes, and "Out-of-Sample Evaluation" bounds applicability; they are not interchangeable (4 points). Common mistake: treating the first two as synonyms. **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
2. **Reference answer:** Condition change → "Probability Calibration" alters incentives, prices or information → directional outcome → "Out-of-Sample Evaluation" bounds the range; the counterexample must name a specific failing link (5 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
3. **Reference answer:** Difference 112 − 100 = 12 index points; percentage (12 ÷ 100) × 100% ≈ 12.0%. These are teaching assumptions, not measured growth (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
4. **Reference answer:** Difference 78 − 88 = -10 index points; ratio 78 ÷ 88 ≈ 0.89; versus base (78 − 100) ÷ 100 × 100% ≈ -22.0% (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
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
| [1] Introductory Statistics 2e (OpenStax, Rice University) | Checks definitions, measurement conventions or background for Proper Scoring Rule; not an endorsement of every conclusion. |
| [2] Gross Domestic Product (GDP) (FRED) | Checks definitions, measurement conventions or background for Probability Calibration; not an endorsement of every conclusion. |
| [3] Unemployment Rate (UNRATE) (FRED) | Checks definitions, measurement conventions or background for Out-of-Sample Evaluation; not an endorsement of every conclusion. |
| [4] S&P 500 (SP500) (FRED) | Checks definitions, measurement conventions or background for Proper Scoring Rule; not an endorsement of every conclusion. |
| [5] NBER Working Papers and History (NBER) | Checks definitions, measurement conventions or background for Probability Calibration; not an endorsement of every conclusion. |

Each source is used only for the definitions, measures and background it covers; teaching examples and inferences are labelled in the text and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-029-02"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP> (accessed 2026-12-22)
3. Federal Reserve Bank of St. Louis. *Unemployment Rate (UNRATE)*. FRED. <https://fred.stlouisfed.org/series/UNRATE> (accessed 2026-12-22)
4. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500> (accessed 2026-12-22)
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
