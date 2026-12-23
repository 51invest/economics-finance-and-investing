---
lang: en
title: "Feature Leakage and Cross-Validation: Common Pitfalls in Time-Series Machine Learning"
slug: feature-leakage-cross-validation-2026
summary: "Spot feature leakage, future information and data snooping, and compare random K-fold with time-series validation, nested CV and test-set discipline."
---

## Definition

Feature leakage means the model sees information unavailable at prediction time during training, such as future revised values, full-sample standardisation, ratios computed with target-period data or labels known only afterwards. Leakage makes validation look excellent while live performance fails.

Time series must not be randomly shuffled into K-folds, because future observations leak into training; use rolling-origin, expanding-window or blocked cross-validation and keep a fully isolated test period. Preprocessing (scaling, imputation, feature selection) must fit inside each training fold; tune hyperparameters with nested validation. [1][2]

## Intuition

Think of leakage as seeing exam answers in advance: practice scores look high but the real exam fails. Time-series validation is sequential mock exams using only information available so far; random shuffling mixes final-exam questions into the workbook. [2][3]

## Formal expression

Data snooping means trying models, features and samples until something is significant, causing multiple testing and overfitting; pre-register hypotheses, record attempts, validate out-of-sample and report failures. Use the test set once; any change afterwards needs new data. [3][4]

Mapped onto this article's chain, the relation runs "Time-series structure → Feature construction → Cross-validation splits → Feature leakage and forecast evaluation". The teaching example takes "Time-ordered split baseline" as the reference point and lists four scenarios (Random K-fold split, Time-ordered split baseline, Walk-forward with pipeline, Full-sample scaling leakage: 62/100/112/46 ML-forecast credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Time-series structure → Feature construction → Cross-validation splits → Feature leakage and forecast evaluation". The teaching example takes "Time-ordered split baseline" as the reference point and lists four scenarios (Random K-fold split, Time-ordered split baseline, Walk-forward with pipeline, Full-sample scaling leakage: 62/100/112/46 ML-forecast credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Time-series structure → Feature construction → Cross-validation splits → Feature leakage and forecast evaluation". The teaching example takes "Time-ordered split baseline" as the reference point and lists four scenarios (Random K-fold split, Time-ordered split baseline, Walk-forward with pipeline, Full-sample scaling leakage: 62/100/112/46 ML-forecast credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Time-series structure → Feature construction → Cross-validation splits → Feature leakage and forecast evaluation". The teaching example takes "Time-ordered split baseline" as the reference point and lists four scenarios (Random K-fold split, Time-ordered split baseline, Walk-forward with pipeline, Full-sample scaling leakage: 62/100/112/46 ML-forecast credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Time-series structure → Feature construction → Cross-validation splits → Feature leakage and forecast evaluation". The teaching example takes "Time-ordered split baseline" as the reference point and lists four scenarios (Random K-fold split, Time-ordered split baseline, Walk-forward with pipeline, Full-sample scaling leakage: 62/100/112/46 ML-forecast credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Time-series structure → Feature construction → Cross-validation splits → Feature leakage and forecast evaluation". The teaching example takes "Time-ordered split baseline" as the reference point and lists four scenarios (Random K-fold split, Time-ordered split baseline, Walk-forward with pipeline, Full-sample scaling leakage: 62/100/112/46 ML-forecast credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Time-series structure → Feature construction → Cross-validation splits → Feature leakage and forecast evaluation". The teaching example takes "Time-ordered split baseline" as the reference point and lists four scenarios (Random K-fold split, Time-ordered split baseline, Walk-forward with pipeline, Full-sample scaling leakage: 62/100/112/46 ML-forecast credibility index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Common mistakes are treating high validation accuracy as proof of a useful model or assuming complex CV is more reliable. Validation must match the real prediction time, labels must be clear, and features must be available then; simple baselines such as a random walk are often more robust. [4][5]

## Worked example

Suppose a stock-return model is validated with random K-fold splits, mixing future observations into training, while features are standardised using full-sample means; performance looks excellent but collapses in live trading because future data is unavailable—this is leakage. Time-ordered splits with scaling and feature selection fitted inside each training window give a realistic evaluation.

| Scenario | Value (ML-forecast credibility index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Random K-fold split | 62 | -38 | -38.0% |
| Time-ordered split baseline | 100 | 0 | 0.0% |
| Walk-forward with pipeline | 112 | +12 | 12.0% |
| Full-sample scaling leakage | 46 | -54 | -54.0% |

Taking Time-ordered split baseline (100 ML-forecast credibility index points) as the baseline, Walk-forward with pipeline is 112: the difference is 112 − 100 = +12 (ML-forecast credibility index points), or (+12 ÷ 100) × 100% = 12.0%; Full-sample scaling leakage is 46, a difference of 46 − 100 = -54 (ML-forecast credibility index points), or (-54 ÷ 100) × 100% = -54.0%. The first discipline of time-series machine learning is preventing look-ahead leakage: splitting, scaling, feature selection and hyperparameter tuning must all be fitted inside the training window.

The table for "Feature Leakage and Cross-Validation: Common Pitfalls in Time-Series Machine Learning" recomputes teaching assumptions in ML-forecast credibility index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Feature Leakage", "Time-Series Validation" and "Data Snooping", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: RES-026 (Forecasting and Machine Learning); related reading: RES-026 (Forecasting and Machine Learning); RES-032 (Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Feature Leakage and Cross-Validation: Common Pitfalls in Time-Series Machine Learning"; figures 2 and 3 use one set of teaching assumptions in ML-forecast credibility index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-070-en-1-title res-070-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-070-en-1-title">Feature Leakage and Cross-Validation: Common Pitfalls in Time-Series Machine Learning Figure 1</title>
    <desc id="res-070-en-1-desc">Figure 1 shows the mechanism chain in &quot;Feature Leakage and Cross-Validation: Common Pitfalls in Time-Series Machine Learning&quot;: Time-series structure, Feature construction, Cross-validation splits, Feature leakage and forecast evaluation; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Time-series</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">structure</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Feature</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">construction</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Cross-validation</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">splits</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Feature</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">leakage and</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Time-series → Feature → Cross-validation → Feature</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Time-series structure&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-070-en-2-title res-070-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-070-en-2-title">Feature Leakage and Cross-Validation: Common Pitfalls in Time-Series Machine Learning Figure 2</title>
    <desc id="res-070-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Feature Leakage and Cross-Validation: Common Pitfalls in Time-Series Machine Learning&quot;: Random K-fold split 62, Time-ordered split baseline 100, Walk-forward with pipeline 112, Full-sample scaling leakage 46, in ML-forecast credibility index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Random K-fold split</text>
    <rect x="180" y="68" width="94" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="280" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Time-ordered split</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Walk-forward with</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Full-sample scaling</text>
    <rect x="180" y="200" width="70" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="256" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">46</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (62 / 100 / 112 / 46). Unit: ML-forecast credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-070-en-3-title res-070-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-070-en-3-title">Feature Leakage and Cross-Validation: Common Pitfalls in Time-Series Machine Learning Figure 3</title>
    <desc id="res-070-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Feature Leakage and Cross-Validation: Common Pitfalls in Time-Series Machine Learning&quot;: Random K-fold split 62, Time-ordered split baseline 100, Walk-forward with pipeline 112, Full-sample scaling leakage 46, baseline 100, in ML-forecast credibility index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="151" width="56" height="69" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="144" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Random</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">K-fold</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Time-ordered</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">split</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Walk-forward</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">with</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">46</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Full-sample</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">scaling</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: ML-forecast credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-070-en-4-title res-070-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-070-en-4-title">Feature Leakage and Cross-Validation: Common Pitfalls in Time-Series Machine Learning Figure 4</title>
    <desc id="res-070-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Feature Leakage and Cross-Validation: Common Pitfalls in Time-Series Machine Learning&quot; in two columns: the left covers &quot;Time-series structure&quot;, &quot;Feature construction&quot;, &quot;Cross-validation splits&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Time-series structure&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Feature</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">construction&quot; to</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. The first discipline of</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">time-series machine learning</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Feature leakage and forecast</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Feature construction&quot;, so</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Time-series structure&quot; → &quot;Feature leakage and forecast evaluation&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Time-series structure" to "Feature leakage and forecast evaluation" as a conditional chain. If someone sees improvement in "Time-series structure" and concludes that "Feature leakage and forecast evaluation" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Random K-fold split" with "Walk-forward with pipeline": how do Feature construction and Cross-validation splits change, and how do those changes push Feature leakage and forecast evaluation to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Walk-forward with pipeline).** The worked example gives Random K-fold split 62, Time-ordered split baseline 100, Walk-forward with pipeline 112 and Full-sample scaling leakage 46 (unit: ML-forecast credibility index points). Compute the gap and percentage change of Walk-forward with pipeline versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Full-sample scaling leakage).** Compute the gap and ratio between Full-sample scaling leakage 46 and Random K-fold split 62 (ratio to two decimals), then compute the percentage change of Full-sample scaling leakage versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Introductory Statistics 2e" (OpenStax, Rice University). What kind of claim about "Time-series structure" or "Feature construction" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 62, 100, 112 and 46 (Random K-fold split, Time-ordered split baseline, Walk-forward with pipeline, Full-sample scaling leakage; unit: ML-forecast credibility index points). What type of evidence are these numbers? If a report says the Full-sample scaling leakage scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "The first discipline of time-series machine learning is preventing look-ahead leakage: splitting, scaling, feature selection and hyperparameter tuning must all be fitted inside the training window." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-026 ("Forecasting and Machine Learning"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Feature construction → Cross-validation splits" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Feature leakage and forecast evaluation" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "The first discipline of time-series machine learning is preventing look-ahead leakage: splitting, scaling, feature selection and hyperparameter tuning must all be fitted inside the training window." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Full-sample scaling leakage (46 ML-forecast credibility index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Time-series structure" → "Feature construction" → "Cross-validation splits" → "Feature leakage and forecast evaluation"; unless "Feature construction" or "Cross-validation splits" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Random K-fold split", the combination of Feature construction and Cross-validation splits leaves Feature leakage and forecast evaluation at 62 (ML-forecast credibility index points); under "Walk-forward with pipeline" both improve and Feature leakage and forecast evaluation reaches 112. The chain breaks if Feature construction is offset by an external institutional or price shock, or if Cross-validation splits cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (ML-forecast credibility index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 46 − 62 = -16 (ML-forecast credibility index points); ratio 46 ÷ 62 ≈ 0.74; versus baseline (46 − 100) ÷ 100 × 100% = -54.0%. Full-sample scaling leakage (46) is above the lowest Random K-fold split (62); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Time-series structure" and "Feature construction". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Cross-validation splits" to "Feature leakage and forecast evaluation", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in ML-forecast credibility index points with Full-sample scaling leakage set to 46, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Feature leakage and forecast evaluation; (ii) the unit (ML-forecast credibility index points) and baseline scenario (Time-ordered split baseline, baseline value 100); (iii) the four scenario labels and values (Random K-fold split, Time-ordered split baseline, Walk-forward with pipeline, Full-sample scaling leakage); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Time-series structure" that moves both "Feature construction" and "Feature leakage and forecast evaluation", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Cross-validation splits". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Feature leakage and forecast evaluation should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Feature construction" and "Cross-validation splits" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the ML-forecast credibility index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Feature construction" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Cross-validation splits" are comparable; and (iii) whether the measurement convention and baseline (100) for ML-forecast credibility index points are consistent. Conditional hypothesis: if these three conditions hold, then "The first discipline of time-series machine learning is preventing look-ahead leakage: splitting, scaling, feature selection and hyperparameter tuning must all be fitted inside the training window."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (ML-forecast credibility index points), baseline (Time-ordered split baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Introductory Statistics 2e (OpenStax, Rice University) | checks definitions, conventions or institutional background for "Time-series structure" and "Feature construction"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Gross Domestic Product (GDP) (FRED) | checks institutional facts and measurement conventions behind "Feature construction" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Consumer Price Index for All Urban Consumers: All Items (CPIAUCSL) (FRED) | checks evidence or measurement conventions linking "Cross-validation splits" to "Feature leakage and forecast evaluation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] S&P 500 (SP500) (FRED) | offers alternative explanations, cross-case context or background for "Feature leakage and forecast evaluation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] NBER Working Papers and History (NBER) | adds research background and further-reading leads on "Time-series structure"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Feature Leakage and Cross-Validation: Common Pitfalls in Time-Series Machine Learning", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-074-01"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP> (accessed 2026-12-22)
3. Federal Reserve Bank of St. Louis. *Consumer Price Index for All Urban Consumers: All Items (CPIAUCSL)*. FRED. <https://fred.stlouisfed.org/series/CPIAUCSL> (accessed 2026-12-22)
4. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500> (accessed 2026-12-22)
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
