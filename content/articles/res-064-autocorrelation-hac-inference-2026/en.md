---
lang: en
title: "Autocorrelation and HAC Inference: Time-Series Standard Errors, Lags and Unit Roots"
slug: autocorrelation-hac-inference-2026
summary: "Explain how residual autocorrelation affects regression inference, compare Newey–West and clustering, and discuss spurious significance and lag choice."
---

## Definition

Autocorrelation means a variable or regression residual is correlated across periods, common in slow-moving macro and financial data. Positive autocorrelation makes the effective sample smaller than the observation count, understating conventional standard errors and inflating t-statistics; negative autocorrelation can overstate errors and reduce power.

Newey–West/HAC standard errors correct inference by weighting lagged residual covariances, suitable for stationary, weakly dependent series; if variables have unit roots, test and difference or test cointegration first. Panels often use clustered or Driscoll–Kraay errors. Lag length can use rules of thumb or information criteria with sensitivity checks. [1][2]

## Intuition

Think of autocorrelation as an echo: a sentence keeps sounding for seconds; treating echoes as independent witnesses overstates the evidence, so confidence intervals should be wider. [2][3]

## Formal expression

Autocorrelation can also come from omitted variables, wrong functional form or untreated seasonality and trends. Order of work: plot series and ACF/PACF, check trend and seasonality, run unit-root/cointegration tests, choose differences or dynamic models, then use HAC or clustered errors and report robustness across lags. [3][4]

Mapped onto this article's chain, the relation runs "Serial correlation → Lags and autocorrelation → HAC standard errors → Unit roots and inference". The teaching example takes "Lag selection baseline" as the reference point and lists four scenarios (Ignoring autocorrelation, Lag selection baseline, Newey-West plus unit-root test, Spurious unit-root significance: 64/100/112/48 time-series inference index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Serial correlation → Lags and autocorrelation → HAC standard errors → Unit roots and inference". The teaching example takes "Lag selection baseline" as the reference point and lists four scenarios (Ignoring autocorrelation, Lag selection baseline, Newey-West plus unit-root test, Spurious unit-root significance: 64/100/112/48 time-series inference index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Serial correlation → Lags and autocorrelation → HAC standard errors → Unit roots and inference". The teaching example takes "Lag selection baseline" as the reference point and lists four scenarios (Ignoring autocorrelation, Lag selection baseline, Newey-West plus unit-root test, Spurious unit-root significance: 64/100/112/48 time-series inference index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Serial correlation → Lags and autocorrelation → HAC standard errors → Unit roots and inference". The teaching example takes "Lag selection baseline" as the reference point and lists four scenarios (Ignoring autocorrelation, Lag selection baseline, Newey-West plus unit-root test, Spurious unit-root significance: 64/100/112/48 time-series inference index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Serial correlation → Lags and autocorrelation → HAC standard errors → Unit roots and inference". The teaching example takes "Lag selection baseline" as the reference point and lists four scenarios (Ignoring autocorrelation, Lag selection baseline, Newey-West plus unit-root test, Spurious unit-root significance: 64/100/112/48 time-series inference index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Serial correlation → Lags and autocorrelation → HAC standard errors → Unit roots and inference". The teaching example takes "Lag selection baseline" as the reference point and lists four scenarios (Ignoring autocorrelation, Lag selection baseline, Newey-West plus unit-root test, Spurious unit-root significance: 64/100/112/48 time-series inference index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Serial correlation → Lags and autocorrelation → HAC standard errors → Unit roots and inference". The teaching example takes "Lag selection baseline" as the reference point and lists four scenarios (Ignoring autocorrelation, Lag selection baseline, Newey-West plus unit-root test, Spurious unit-root significance: 64/100/112/48 time-series inference index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Common mistakes are treating HAC as a cure for all time-series problems; it only fixes inference, not non-stationarity, omitted variables or structural breaks. Another is relying on the Durbin–Watson statistic alone, which fails with higher-order autocorrelation and lagged dependent variables. [4][5]

## Worked example

Suppose quarterly consumption is strongly autocorrelated; ordinary OLS standard errors overstate t-statistics. Newey-West HAC errors with lag length matched to frequency correct inference. When two series both have unit roots and are not cointegrated, even a significant regression may be spurious and should be tested first.

| Scenario | Value (time-series inference index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Ignoring autocorrelation | 64 | -36 | -36.0% |
| Lag selection baseline | 100 | 0 | 0.0% |
| Newey-West plus unit-root test | 112 | +12 | 12.0% |
| Spurious unit-root significance | 48 | -52 | -52.0% |

Taking Lag selection baseline (100 time-series inference index points) as the baseline, Newey-West plus unit-root test is 112: the difference is 112 − 100 = +12 (time-series inference index points), or (+12 ÷ 100) × 100% = 12.0%; Spurious unit-root significance is 48, a difference of 48 − 100 = -52 (time-series inference index points), or (-52 ÷ 100) × 100% = -52.0%. Time-series regressions must address autocorrelation and unit roots; HAC errors fix significance tests but not spurious regression, while differencing and cointegration follow economic meaning.

The table for "Autocorrelation and HAC Inference: Time-Series Standard Errors, Lags and Unit Roots" recomputes teaching assumptions in time-series inference index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Autocorrelation", "HAC Standard Errors" and "Spurious Significance", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: RES-010 (Covariance and Correlation); related reading: RES-013 (Introduction to Linear Regression); RES-031 (Regression and Econometrics: Coefficients, Standard Errors and Causality).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Autocorrelation and HAC Inference: Time-Series Standard Errors, Lags and Unit Roots"; figures 2 and 3 use one set of teaching assumptions in time-series inference index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-064-en-1-title res-064-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-064-en-1-title">Autocorrelation and HAC Inference: Time-Series Standard Errors, Lags and Unit Roots Figure 1</title>
    <desc id="res-064-en-1-desc">Figure 1 shows the mechanism chain in &quot;Autocorrelation and HAC Inference: Time-Series Standard Errors, Lags and Unit Roots&quot;: Serial correlation, Lags and autocorrelation, HAC standard errors, Unit roots and inference; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Serial</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">correlation</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Lags and</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">autocorrelation</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">HAC standard</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">errors</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Unit roots</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and inference</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Serial → Lags and → HAC standard → Unit roots</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Serial correlation&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-064-en-2-title res-064-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-064-en-2-title">Autocorrelation and HAC Inference: Time-Series Standard Errors, Lags and Unit Roots Figure 2</title>
    <desc id="res-064-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Autocorrelation and HAC Inference: Time-Series Standard Errors, Lags and Unit Roots&quot;: Ignoring autocorrelation 64, Lag selection baseline 100, Newey-West plus unit-root test 112, Spurious unit-root significance 48, in time-series inference index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Ignoring</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Lag selection</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Newey-West plus</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Spurious unit-root</text>
    <rect x="180" y="200" width="73" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="259" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 100 / 112 / 48). Unit: time-series inference index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-064-en-3-title res-064-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-064-en-3-title">Autocorrelation and HAC Inference: Time-Series Standard Errors, Lags and Unit Roots Figure 3</title>
    <desc id="res-064-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Autocorrelation and HAC Inference: Time-Series Standard Errors, Lags and Unit Roots&quot;: Ignoring autocorrelation 64, Lag selection baseline 100, Newey-West plus unit-root test 112, Spurious unit-root significance 48, baseline 100, in time-series inference index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="150" width="56" height="70" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="143" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Ignoring</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">autocorrelation</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Lag</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">selection</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Newey-West</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">plus</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Spurious</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">unit-root</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: time-series inference index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-064-en-4-title res-064-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-064-en-4-title">Autocorrelation and HAC Inference: Time-Series Standard Errors, Lags and Unit Roots Figure 4</title>
    <desc id="res-064-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Autocorrelation and HAC Inference: Time-Series Standard Errors, Lags and Unit Roots&quot; in two columns: the left covers &quot;Serial correlation&quot;, &quot;Lags and autocorrelation&quot;, &quot;HAC standard errors&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Serial correlation&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Lags and</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">autocorrelation&quot; to &quot;HAC</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Time-series regressions</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">must address autocorrelation</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Unit roots and inference&quot;</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Lags and autocorrelation&quot;, so</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Serial correlation&quot; → &quot;Unit roots and inference&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Serial correlation" to "Unit roots and inference" as a conditional chain. If someone sees improvement in "Serial correlation" and concludes that "Unit roots and inference" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Ignoring autocorrelation" with "Newey-West plus unit-root test": how do Lags and autocorrelation and HAC standard errors change, and how do those changes push Unit roots and inference to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Newey-West plus unit-root test).** The worked example gives Ignoring autocorrelation 64, Lag selection baseline 100, Newey-West plus unit-root test 112 and Spurious unit-root significance 48 (unit: time-series inference index points). Compute the gap and percentage change of Newey-West plus unit-root test versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Spurious unit-root significance).** Compute the gap and ratio between Spurious unit-root significance 48 and Ignoring autocorrelation 64 (ratio to two decimals), then compute the percentage change of Spurious unit-root significance versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Gross Domestic Product (GDP)" (FRED). What kind of claim about "Serial correlation" or "Lags and autocorrelation" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 100, 112 and 48 (Ignoring autocorrelation, Lag selection baseline, Newey-West plus unit-root test, Spurious unit-root significance; unit: time-series inference index points). What type of evidence are these numbers? If a report says the Spurious unit-root significance scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Time-series regressions must address autocorrelation and unit roots; HAC errors fix significance tests but not spurious regression, while differencing and cointegration follow economic meaning." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-013 ("Introduction to Linear Regression"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Lags and autocorrelation → HAC standard errors" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Unit roots and inference" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Time-series regressions must address autocorrelation and unit roots; HAC errors fix significance tests but not spurious regression, while differencing and cointegration follow economic meaning." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Spurious unit-root significance (48 time-series inference index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Serial correlation" → "Lags and autocorrelation" → "HAC standard errors" → "Unit roots and inference"; unless "Lags and autocorrelation" or "HAC standard errors" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Ignoring autocorrelation", the combination of Lags and autocorrelation and HAC standard errors leaves Unit roots and inference at 64 (time-series inference index points); under "Newey-West plus unit-root test" both improve and Unit roots and inference reaches 112. The chain breaks if Lags and autocorrelation is offset by an external institutional or price shock, or if HAC standard errors cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (time-series inference index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 64 = -16 (time-series inference index points); ratio 48 ÷ 64 ≈ 0.75; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Spurious unit-root significance (48) is above the lowest Ignoring autocorrelation (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Serial correlation" and "Lags and autocorrelation". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "HAC standard errors" to "Unit roots and inference", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in time-series inference index points with Spurious unit-root significance set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Unit roots and inference; (ii) the unit (time-series inference index points) and baseline scenario (Lag selection baseline, baseline value 100); (iii) the four scenario labels and values (Ignoring autocorrelation, Lag selection baseline, Newey-West plus unit-root test, Spurious unit-root significance); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Serial correlation" that moves both "Lags and autocorrelation" and "Unit roots and inference", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "HAC standard errors". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Unit roots and inference should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Lags and autocorrelation" and "HAC standard errors" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the time-series inference index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Lags and autocorrelation" operates in the same way in the target setting; (ii) whether the constraints or costs behind "HAC standard errors" are comparable; and (iii) whether the measurement convention and baseline (100) for time-series inference index points are consistent. Conditional hypothesis: if these three conditions hold, then "Time-series regressions must address autocorrelation and unit roots; HAC errors fix significance tests but not spurious regression, while differencing and cointegration follow economic meaning."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (time-series inference index points), baseline (Lag selection baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Gross Domestic Product (GDP) (FRED) | checks definitions, conventions or institutional background for "Serial correlation" and "Lags and autocorrelation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Consumer Price Index for All Urban Consumers: All Items (CPIAUCSL) (FRED) | checks institutional facts and measurement conventions behind "Lags and autocorrelation" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10) (FRED) | checks evidence or measurement conventions linking "HAC standard errors" to "Unit roots and inference"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Introductory Statistics 2e (OpenStax, Rice University) | offers alternative explanations, cross-case context or background for "Unit roots and inference"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] NBER Working Papers and History (NBER) | adds research background and further-reading leads on "Serial correlation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Autocorrelation and HAC Inference: Time-Series Standard Errors, Lags and Unit Roots", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-032-02"></div>

## Sources

1. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Consumer Price Index for All Urban Consumers: All Items (CPIAUCSL)*. FRED. <https://fred.stlouisfed.org/series/CPIAUCSL> (accessed 2026-12-22)
3. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10> (accessed 2026-12-22)
4. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
