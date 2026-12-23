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

Mapped onto this article's chain, the relation runs "Forecast distribution → Scoring rule → Baseline and calibration → Evaluation and decisions". The teaching example takes "Calibrated probability baseline" as the reference point and lists four scenarios (Point forecast only, Calibrated probability baseline, Proper scoring rule, Overconfident forecasts: 64/100/112/46 forecast-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Forecast distribution → Scoring rule → Baseline and calibration → Evaluation and decisions". The teaching example takes "Calibrated probability baseline" as the reference point and lists four scenarios (Point forecast only, Calibrated probability baseline, Proper scoring rule, Overconfident forecasts: 64/100/112/46 forecast-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Forecast distribution → Scoring rule → Baseline and calibration → Evaluation and decisions". The teaching example takes "Calibrated probability baseline" as the reference point and lists four scenarios (Point forecast only, Calibrated probability baseline, Proper scoring rule, Overconfident forecasts: 64/100/112/46 forecast-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Forecast distribution → Scoring rule → Baseline and calibration → Evaluation and decisions". The teaching example takes "Calibrated probability baseline" as the reference point and lists four scenarios (Point forecast only, Calibrated probability baseline, Proper scoring rule, Overconfident forecasts: 64/100/112/46 forecast-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Forecast distribution → Scoring rule → Baseline and calibration → Evaluation and decisions". The teaching example takes "Calibrated probability baseline" as the reference point and lists four scenarios (Point forecast only, Calibrated probability baseline, Proper scoring rule, Overconfident forecasts: 64/100/112/46 forecast-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Forecast distribution → Scoring rule → Baseline and calibration → Evaluation and decisions". The teaching example takes "Calibrated probability baseline" as the reference point and lists four scenarios (Point forecast only, Calibrated probability baseline, Proper scoring rule, Overconfident forecasts: 64/100/112/46 forecast-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Forecast distribution → Scoring rule → Baseline and calibration → Evaluation and decisions". The teaching example takes "Calibrated probability baseline" as the reference point and lists four scenarios (Point forecast only, Calibrated probability baseline, Proper scoring rule, Overconfident forecasts: 64/100/112/46 forecast-credibility index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Conditions include separating evaluation from training, no look-ahead or survivorship bias, clear event definitions, sufficient sample size and inclusion of decision costs. Structural breaks, data revisions or selection bias cause drift; use rolling windows, multiple time-series folds and calibration plots, and record baselines and failures [2][4]. [4][5]

## Worked example

Suppose a model assigns a 70% probability that inflation will be below 3%. If only four of ten such forecasts come true, calibration is poor; reporting only a point forecast of 2.8% hides uncertainty. Proper scoring rules such as the Brier score or log loss, compared with a historical baseline, reveal whether the forecast contains information.

| Scenario | Value (forecast-credibility index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Point forecast only | 64 | -36 | -36.0% |
| Calibrated probability baseline | 100 | 0 | 0.0% |
| Proper scoring rule | 112 | +12 | 12.0% |
| Overconfident forecasts | 46 | -54 | -54.0% |

Taking Calibrated probability baseline (100 forecast-credibility index points) as the baseline, Proper scoring rule is 112: the difference is 112 − 100 = +12 (forecast-credibility index points), or (+12 ÷ 100) × 100% = 12.0%; Overconfident forecasts is 46, a difference of 46 − 100 = -54 (forecast-credibility index points), or (-54 ÷ 100) × 100% = -54.0%. Forecast evaluation needs calibration, resolution and proper scoring rules compared with a simple baseline; point forecasts or directional hit rates alone overstate predictive skill.

The table for "Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration" recomputes teaching assumptions in forecast-credibility index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating “direction was right” as a good forecast while ignoring magnitude and probability, or looking only at a single backtest mean while ignoring tails, regime shifts and calibration. Report calibration curves, interval coverage, scores and baseline differences, and state when the model fails. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Proper Scoring Rule", "Probability Calibration" and "Out-of-Sample Evaluation", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: RES-026 (Forecasting and Machine Learning); related reading: RES-026 (Forecasting and Machine Learning); RES-032 (Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration"; figures 2 and 3 use one set of teaching assumptions in forecast-credibility index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-058-en-1-title res-058-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-058-en-1-title">Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration Figure 1</title>
    <desc id="res-058-en-1-desc">Figure 1 shows the mechanism chain in &quot;Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration&quot;: Forecast distribution, Scoring rule, Baseline and calibration, Evaluation and decisions; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Forecast</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">distribution</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Scoring rule</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Baseline and</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">calibration</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Evaluation</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and choices</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Forecast → Scoring rule → Baseline and → Evaluation</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Forecast distribution&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-058-en-2-title res-058-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-058-en-2-title">Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration Figure 2</title>
    <desc id="res-058-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration&quot;: Point forecast only 64, Calibrated probability baseline 100, Proper scoring rule 112, Overconfident forecasts 46, in forecast-credibility index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Point forecast only</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Calibrated</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Proper scoring rule</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Overconfident</text>
    <rect x="180" y="200" width="70" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="256" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">46</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 100 / 112 / 46). Unit: forecast-credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-058-en-3-title res-058-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-058-en-3-title">Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration Figure 3</title>
    <desc id="res-058-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration&quot;: Point forecast only 64, Calibrated probability baseline 100, Proper scoring rule 112, Overconfident forecasts 46, baseline 100, in forecast-credibility index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="147" width="56" height="73" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="140" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Point</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">forecast</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Calibrated</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">probability</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Proper</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">scoring</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">46</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Overconfident</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">forecasts</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: forecast-credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-058-en-4-title res-058-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-058-en-4-title">Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration Figure 4</title>
    <desc id="res-058-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration&quot; in two columns: the left covers &quot;Forecast distribution&quot;, &quot;Scoring rule&quot;, &quot;Baseline and calibration&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Forecast distribution&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Scoring</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">rule&quot; to &quot;Baseline and</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Forecast evaluation needs</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">calibration, resolution and</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Evaluation and choices&quot;</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Scoring rule&quot;, so &quot;Baseline</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Forecast distribution&quot; → &quot;Evaluation and decisions&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Forecast distribution" to "Evaluation and decisions" as a conditional chain. If someone sees improvement in "Forecast distribution" and concludes that "Evaluation and decisions" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Point forecast only" with "Proper scoring rule": how do Scoring rule and Baseline and calibration change, and how do those changes push Evaluation and decisions to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Proper scoring rule).** The worked example gives Point forecast only 64, Calibrated probability baseline 100, Proper scoring rule 112 and Overconfident forecasts 46 (unit: forecast-credibility index points). Compute the gap and percentage change of Proper scoring rule versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Overconfident forecasts).** Compute the gap and ratio between Overconfident forecasts 46 and Point forecast only 64 (ratio to two decimals), then compute the percentage change of Overconfident forecasts versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Introductory Statistics 2e" (OpenStax, Rice University). What kind of claim about "Forecast distribution" or "Scoring rule" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 100, 112 and 46 (Point forecast only, Calibrated probability baseline, Proper scoring rule, Overconfident forecasts; unit: forecast-credibility index points). What type of evidence are these numbers? If a report says the Overconfident forecasts scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Forecast evaluation needs calibration, resolution and proper scoring rules compared with a simple baseline; point forecasts or directional hit rates alone overstate predictive skill." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-026 ("Forecasting and Machine Learning"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Scoring rule → Baseline and calibration" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Evaluation and decisions" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Forecast evaluation needs calibration, resolution and proper scoring rules compared with a simple baseline; point forecasts or directional hit rates alone overstate predictive skill." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Overconfident forecasts (46 forecast-credibility index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Forecast distribution" → "Scoring rule" → "Baseline and calibration" → "Evaluation and decisions"; unless "Scoring rule" or "Baseline and calibration" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Point forecast only", the combination of Scoring rule and Baseline and calibration leaves Evaluation and decisions at 64 (forecast-credibility index points); under "Proper scoring rule" both improve and Evaluation and decisions reaches 112. The chain breaks if Scoring rule is offset by an external institutional or price shock, or if Baseline and calibration cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (forecast-credibility index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 46 − 64 = -18 (forecast-credibility index points); ratio 46 ÷ 64 ≈ 0.72; versus baseline (46 − 100) ÷ 100 × 100% = -54.0%. Overconfident forecasts (46) is above the lowest Point forecast only (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Forecast distribution" and "Scoring rule". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Baseline and calibration" to "Evaluation and decisions", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in forecast-credibility index points with Overconfident forecasts set to 46, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Evaluation and decisions; (ii) the unit (forecast-credibility index points) and baseline scenario (Calibrated probability baseline, baseline value 100); (iii) the four scenario labels and values (Point forecast only, Calibrated probability baseline, Proper scoring rule, Overconfident forecasts); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Forecast distribution" that moves both "Scoring rule" and "Evaluation and decisions", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Baseline and calibration". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Evaluation and decisions should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Scoring rule" and "Baseline and calibration" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the forecast-credibility index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Scoring rule" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Baseline and calibration" are comparable; and (iii) whether the measurement convention and baseline (100) for forecast-credibility index points are consistent. Conditional hypothesis: if these three conditions hold, then "Forecast evaluation needs calibration, resolution and proper scoring rules compared with a simple baseline; point forecasts or directional hit rates alone overstate predictive skill."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (forecast-credibility index points), baseline (Calibrated probability baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Introductory Statistics 2e (OpenStax, Rice University) | checks definitions, conventions or institutional background for "Forecast distribution" and "Scoring rule"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Gross Domestic Product (GDP) (FRED) | checks institutional facts and measurement conventions behind "Scoring rule" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Unemployment Rate (UNRATE) (FRED) | checks evidence or measurement conventions linking "Baseline and calibration" to "Evaluation and decisions"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] S&P 500 (SP500) (FRED) | offers alternative explanations, cross-case context or background for "Evaluation and decisions"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] NBER Working Papers and History (NBER) | adds research background and further-reading leads on "Forecast distribution"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-029-02"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP> (accessed 2026-12-22)
3. Federal Reserve Bank of St. Louis. *Unemployment Rate (UNRATE)*. FRED. <https://fred.stlouisfed.org/series/UNRATE> (accessed 2026-12-22)
4. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500> (accessed 2026-12-22)
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
