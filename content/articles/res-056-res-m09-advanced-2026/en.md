---
lang: en
title: "Forecasting and Machine Learning: Advanced Topic on \"Forecasting Tasks\" and \"Baselines\""
slug: res-m09-advanced-2026
summary: "This advanced case covers prediction tasks, baseline models, train-validation splits, overfitting and feature leakage, setting the boundaries of machine learning in economic and financial forecasting."
---

## Definition

A prediction task first defines the target, horizon, sample and loss function, then a model maps features to outcomes. A baseline supplies a simple reference such as historical mean, random walk or logistic regression; training fits parameters, validation tunes them and a held-out test set is used once at the end to limit overfitting. [1][2]

## Intuition

If a model could forecast tomorrow's stock return it should first beat the naive random-walk baseline easily; if it cannot, a complex neural network adds no value. Random splits let the model peek at the future, and full-sample scaling leaks information—most impressive backtests that fail live come from such details. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Prediction target and information set → Features and baseline → Training, validation and time split → Overfitting and out-of-sample performance. Across the four teaching scenarios (Random-split leakage, Random-walk baseline, Time split with pipeline, Too many features overfit), Overfitting and out-of-sample performance takes 62 / 100 / 114 / 48 (forecast-deployability index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

Machine-learning forecasting fits large samples, stably available features and slowly changing data-generating processes. Financial data are noisy, nonstationary, small-sample and regime-dependent, so flexible models overfit; without strict time splits, costs and capacity analysis, predictive accuracy does not imply profit. [3][4]

## Worked example

Suppose a model predicts next-month returns over 10 years and random K-fold cross-validation reports an out-of-sample R² of 0.12; random folds mix future months into training and neighbouring months leak information, inflating results. Walk-forward splits with scaling fitted only inside training may cut R² to 0.01, and turnover costs can erase the excess return. [4][5]

| Scenario | Value (forecast-deployability index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Random-split leakage | 62 | -38 | -38.0% |
| Random-walk baseline | 100 | 0 | 0.0% |
| Time split with pipeline | 114 | +14 | 14.0% |
| Too many features overfit | 48 | -52 | -52.0% |

Taking Random-walk baseline (100 forecast-deployability index points) as the baseline, Time split with pipeline is 114: the difference is 114 − 100 = +14 (forecast-deployability index points), or (+14 ÷ 100) × 100% = 14.0%; Too many features overfit is 48, a difference of 48 − 100 = -52 (forecast-deployability index points), or (-52 ÷ 100) × 100% = -52.0%. Machine learning adds value in finance only with strict time splits, robust baselines and economic logic; first ask how much it beats a random walk and what survives costs before adopting complex algorithms.

The table for "Forecasting and Machine Learning: Advanced Topic on "Forecasting Tasks" and "Baselines"" recomputes teaching assumptions in forecast-deployability index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

A common misreading treats complex models and more features as superior while ignoring baselines, or equates predictive accuracy with investment return. High accuracy may come from predicting the majority class, and trading costs, slippage and tail losses pull live results far below backtests. [1][5]

## Related

- Prerequisite: RES-026 (Forecasting and Machine Learning); related reading: RES-026 (Forecasting and Machine Learning); RES-032 (Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Forecasting and Machine Learning: Advanced Topic on "Forecasting Tasks" and "Baselines""; figures 2 and 3 use one set of teaching assumptions in forecast-deployability index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-056-en-1-title res-056-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-056-en-1-title">Forecasting and Machine Learning: Advanced Topic on &quot;Forecasting Tasks&quot; and &quot;Baselines&quot; Figure 1</title>
    <desc id="res-056-en-1-desc">Figure 1 shows the mechanism chain in &quot;Forecasting and Machine Learning: Advanced Topic on &quot;Forecasting Tasks&quot; and &quot;Baselines&quot;&quot;: Prediction target and information set, Features and baseline, Training, validation and time split, Overfitting and out-of-sample performance; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Prediction</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">target and</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Features and</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">baseline</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Training,</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">validation</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Overfitting</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Prediction → Features and → Training, → Overfitting</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Prediction target and information set&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-056-en-2-title res-056-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-056-en-2-title">Forecasting and Machine Learning: Advanced Topic on &quot;Forecasting Tasks&quot; and &quot;Baselines&quot; Figure 2</title>
    <desc id="res-056-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Forecasting and Machine Learning: Advanced Topic on &quot;Forecasting Tasks&quot; and &quot;Baselines&quot;&quot;: Random-split leakage 62, Random-walk baseline 100, Time split with pipeline 114, Too many features overfit 48, in forecast-deployability index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Random-split leakage</text>
    <rect x="180" y="68" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="278" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Random-walk baseline</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Time split with</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Too many features</text>
    <rect x="180" y="200" width="72" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="258" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (62 / 100 / 114 / 48). Unit: forecast-deployability index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-056-en-3-title res-056-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-056-en-3-title">Forecasting and Machine Learning: Advanced Topic on &quot;Forecasting Tasks&quot; and &quot;Baselines&quot; Figure 3</title>
    <desc id="res-056-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Forecasting and Machine Learning: Advanced Topic on &quot;Forecasting Tasks&quot; and &quot;Baselines&quot;&quot;: Random-split leakage 62, Random-walk baseline 100, Time split with pipeline 114, Too many features overfit 48, baseline 100, in forecast-deployability index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="155" width="56" height="65" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="148" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Random-split</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">leakage</text>
    <rect x="145" y="85" width="56" height="135" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="78" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Random-walk</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Time</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">split</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Too many</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">features</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: forecast-deployability index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-056-en-4-title res-056-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-056-en-4-title">Forecasting and Machine Learning: Advanced Topic on &quot;Forecasting Tasks&quot; and &quot;Baselines&quot; Figure 4</title>
    <desc id="res-056-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Forecasting and Machine Learning: Advanced Topic on &quot;Forecasting Tasks&quot; and &quot;Baselines&quot;&quot; in two columns: the left covers &quot;Prediction target and information set&quot;, &quot;Features and baseline&quot;, &quot;Training, validation and time split&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Prediction target and</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">information set&quot; is observable</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Features and</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">baseline&quot; to &quot;Training,</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Machine learning adds value</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">in finance only with strict</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Overfitting and out-of-sample</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Features and baseline&quot;, so</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Prediction target and information set&quot; → &quot;Overfitting and out-of-sample performance&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Prediction target and information set" to "Overfitting and out-of-sample performance" as a conditional chain. If someone sees improvement in "Prediction target and information set" and concludes that "Overfitting and out-of-sample performance" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Random-split leakage" with "Time split with pipeline": how do Features and baseline and Training, validation and time split change, and how do those changes push Overfitting and out-of-sample performance to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Time split with pipeline).** The worked example gives Random-split leakage 62, Random-walk baseline 100, Time split with pipeline 114 and Too many features overfit 48 (unit: forecast-deployability index points). Compute the gap and percentage change of Time split with pipeline versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Too many features overfit).** Compute the gap and ratio between Too many features overfit 48 and Random-split leakage 62 (ratio to two decimals), then compute the percentage change of Too many features overfit versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Introductory Statistics 2e, 12.5 Prediction" (OpenStax, Rice University). What kind of claim about "Prediction target and information set" or "Features and baseline" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 62, 100, 114 and 48 (Random-split leakage, Random-walk baseline, Time split with pipeline, Too many features overfit; unit: forecast-deployability index points). What type of evidence are these numbers? If a report says the Too many features overfit scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Machine learning adds value in finance only with strict time splits, robust baselines and economic logic; first ask how much it beats a random walk and what survives costs before adopting complex algorithms." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-026 ("Forecasting and Machine Learning"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Features and baseline → Training, validation and time split" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Overfitting and out-of-sample performance" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Machine learning adds value in finance only with strict time splits, robust baselines and economic logic; first ask how much it beats a random walk and what survives costs before adopting complex algorithms." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Too many features overfit (48 forecast-deployability index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show Random-split leakage, Random-walk baseline, Time split with pipeline and Too many features overfit at 62 / 100 / 114 / 48 (forecast-deployability index points). If a report cites only Time split with pipeline (114) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "Overfitting and out-of-sample performance", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Prediction target and information set → Features and baseline → Training, validation and time split → Overfitting and out-of-sample performance" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Prediction target and information set" → "Features and baseline" → "Training, validation and time split" → "Overfitting and out-of-sample performance"; unless "Features and baseline" or "Training, validation and time split" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Random-split leakage", the combination of Features and baseline and Training, validation and time split leaves Overfitting and out-of-sample performance at 62 (forecast-deployability index points); under "Time split with pipeline" both improve and Overfitting and out-of-sample performance reaches 114. The chain breaks if Features and baseline is offset by an external institutional or price shock, or if Training, validation and time split cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 114 − 100 = +14 (forecast-deployability index points); percentage change (+14 ÷ 100) × 100% = 14.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 62 = -14 (forecast-deployability index points); ratio 48 ÷ 62 ≈ 0.77; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Too many features overfit (48) is above the lowest Random-split leakage (62); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Prediction target and information set" and "Features and baseline". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Training, validation and time split" to "Overfitting and out-of-sample performance", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in forecast-deployability index points with Too many features overfit set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Overfitting and out-of-sample performance; (ii) the unit (forecast-deployability index points) and baseline scenario (Random-walk baseline, baseline value 100); (iii) the four scenario labels and values (Random-split leakage, Random-walk baseline, Time split with pipeline, Too many features overfit); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Prediction target and information set" that moves both "Features and baseline" and "Overfitting and out-of-sample performance", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Training, validation and time split". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Overfitting and out-of-sample performance should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Features and baseline" and "Training, validation and time split" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the forecast-deployability index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Features and baseline" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Training, validation and time split" are comparable; and (iii) whether the measurement convention and baseline (100) for forecast-deployability index points are consistent. Conditional hypothesis: if these three conditions hold, then "Machine learning adds value in finance only with strict time splits, robust baselines and economic logic; first ask how much it beats a random walk and what survives costs before adopting complex algorithms."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (forecast-deployability index points), baseline (Random-walk baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 114 − 100 = +14, 14.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline Random-walk baseline (100) and the other scenarios Random-split leakage and Too many features overfit. Accurate version: under teaching assumptions in forecast-deployability index points, Time split with pipeline is 114, used to show the "Features and baseline → Training, validation and time split" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on Training, validation and time split and Overfitting and out-of-sample performance rules out the misreading that a change in "Prediction target and information set" alone implies the outcome. Second, comparative or counterfactual evidence where "Features and baseline" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "Random-walk baseline" as the baseline, observe (1) a change indicator for "Prediction target and information set"; (2) intermediate indicators for "Features and baseline" and "Training, validation and time split"; and (3) an outcome indicator for "Overfitting and out-of-sample performance" measured in forecast-deployability index points or a compatible convention. Boundary: Machine learning adds value in finance only with strict time splits, robust baselines and economic logic; first ask how much it beats a random walk and what survives costs before adopting complex algorithms.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Introductory Statistics 2e, 12.5 Prediction (OpenStax, Rice University) | checks definitions, conventions or institutional background for "Prediction target and information set" and "Features and baseline"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] The ABC recommendations for validation of supervised machine learning results in biomedical sciences (Frontiers in Big Data 5, 979465) | checks institutional facts and measurement conventions behind "Features and baseline" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Forecasting: Principles and Practice, 3rd edition (OTexts, 2021) | checks evidence or measurement conventions linking "Training, validation and time split" to "Overfitting and out-of-sample performance"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Common pitfalls and recommended practices (scikit-learn documentation) | offers alternative explanations, cross-case context or background for "Overfitting and out-of-sample performance"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Machine Learning: The High-Interest Credit Card of Technical Debt (Google Research, 2014) | adds research background and further-reading leads on "Prediction target and information set"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] NIST data and standards (NIST) | checks definitions, conventions or institutional background for "Prediction target and information set" and "Features and baseline"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] OECD data (OECD) | checks institutional facts and measurement conventions behind "Features and baseline" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] Seasonal adjustment (Office for National Statistics (UK)) | checks evidence or measurement conventions linking "Training, validation and time split" to "Overfitting and out-of-sample performance"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] Adolescents out of school, female (% of female lower secondary school age) — World Development Indicators (World Bank) | offers alternative explanations, cross-case context or background for "Overfitting and out-of-sample performance"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] Employees-Bottom 40 Percent (%) — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Prediction target and information set"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] Employees-Top 60 Percent (%) — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Prediction target and information set" and "Features and baseline"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] Employers (%) — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Features and baseline" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [13] Employers-Bottom 40 Percent (%) — World Bank Open Data indicator (World Bank) | checks evidence or measurement conventions linking "Training, validation and time split" to "Overfitting and out-of-sample performance"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Forecasting and Machine Learning: Advanced Topic on "Forecasting Tasks" and "Baselines"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-RES-026-01"></div>

## Sources

1. OpenStax. *Introductory Statistics 2e, 12.5 Prediction*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction> (accessed: 2026-11-21)
2. Davide Chicco and Giuseppe Jurman. *The ABC recommendations for validation of supervised machine learning results in biomedical sciences*. Frontiers in Big Data 5, 979465. <https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2022.979465/full> (accessed: 2026-11-21)
3. Rob J. Hyndman and George Athanasopoulos. *Forecasting: Principles and Practice, 3rd edition*. OTexts, 2021. <https://otexts.com/fpp3/> (accessed: 2026-11-21)
4. scikit-learn developers. *Common pitfalls and recommended practices*. scikit-learn documentation. <https://scikit-learn.org/stable/common_pitfalls.html> (accessed: 2026-11-21)
5. D. Sculley, Gary Holt, Daniel Golovin, Eugene Davydov, Todd Phillips, Dietmar Ebner, Vinay Chaudhary, Michael Young, Jean-François Crespo and Dan Dennison. *Machine Learning: The High-Interest Credit Card of Technical Debt*. Google Research, 2014. <https://research.google/pubs/machine-learning-the-high-interest-credit-card-of-technical-debt/> (accessed: 2026-11-21)
6. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed: 2026-11-25)
7. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed: 2026-11-25)
8. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment> (accessed: 2026-11-25)
9. World Bank. *Adolescents out of school, female (% of female lower secondary school age) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.UNER.LO.FE.ZS> (accessed 2026-12-19)
10. World Bank. *Employees-Bottom 40 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Employee.B40> (accessed 2026-12-19)
11. World Bank. *Employees-Top 60 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Employee.T60> (accessed 2026-12-19)
12. World Bank. *Employers (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Employer.All> (accessed 2026-12-19)
13. World Bank. *Employers-Bottom 40 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Employer.B40> (accessed 2026-12-19)
