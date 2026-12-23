---
lang: en
title: "Structural Breaks, Rolling Windows and Spurious Regression: A Testing Workflow for Non-stationary Data"
slug: structural-breaks-rolling-windows-2026
summary: "Explain trend versus difference stationarity, spurious regression, structural breaks and rolling windows, and set out a testing order for unit roots, cointegration and break tests."
---

## Definition

Many macroeconomic and financial series contain trends or unit roots, so non-stationary variables with no economic relation can still show a high $R^2$ and significant t-statistics: spurious regression. The first step is inspecting plots, autocorrelation and unit-root tests rather than running regressions on levels [1][2].

A structural break is a shift in the mean, trend, variance or relationship of the data-generating process, such as a policy change, financial crisis or statistical redefinition. Breaks make full-sample coefficients an average across regimes and bias unit-root tests toward non-rejection; rolling windows reveal parameter drift, but window length trades bias against variance [2][4]. [1][2]

## Intuition

Think of a time series as a river: a trend is continuous upstream flow, a structural break is a dam that changes direction, and using the average slope of the whole river to predict downstream fails. Rolling windows measure different stretches and show where the channel moved. [2][3]

## Formal expression

A common setup is $y_t = \alpha + \beta x_t + \varepsilon_t$. If $y_t$ and $x_t$ both have unit roots and are not cointegrated, $\hat\beta$ may look significant while residuals remain non-stationary, so the regression is spurious. A usual order is: test trends and unit roots → difference or detrend → if variables share an integration order, test cointegration → test breaks and use segments or interactions → robust standard errors and out-of-sample checks. The teaching indices (base 100, low 86, high 118, stress 72) illustrate regime change, not any real series [1][3][5]. [3][4]

Mapped onto this article's chain, the relation runs "Nonstationary data → Structural breaks and windows → Spurious regression tests → Robust forecasting and inference". The teaching example takes "Rolling-window baseline" as the reference point and lists four scenarios (Fixed full-sample model, Rolling-window baseline, Break tests applied, Unit root ignored: 64/100/112/48 inference-robustness index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Nonstationary data → Structural breaks and windows → Spurious regression tests → Robust forecasting and inference". The teaching example takes "Rolling-window baseline" as the reference point and lists four scenarios (Fixed full-sample model, Rolling-window baseline, Break tests applied, Unit root ignored: 64/100/112/48 inference-robustness index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Nonstationary data → Structural breaks and windows → Spurious regression tests → Robust forecasting and inference". The teaching example takes "Rolling-window baseline" as the reference point and lists four scenarios (Fixed full-sample model, Rolling-window baseline, Break tests applied, Unit root ignored: 64/100/112/48 inference-robustness index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Nonstationary data → Structural breaks and windows → Spurious regression tests → Robust forecasting and inference". The teaching example takes "Rolling-window baseline" as the reference point and lists four scenarios (Fixed full-sample model, Rolling-window baseline, Break tests applied, Unit root ignored: 64/100/112/48 inference-robustness index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Nonstationary data → Structural breaks and windows → Spurious regression tests → Robust forecasting and inference". The teaching example takes "Rolling-window baseline" as the reference point and lists four scenarios (Fixed full-sample model, Rolling-window baseline, Break tests applied, Unit root ignored: 64/100/112/48 inference-robustness index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Nonstationary data → Structural breaks and windows → Spurious regression tests → Robust forecasting and inference". The teaching example takes "Rolling-window baseline" as the reference point and lists four scenarios (Fixed full-sample model, Rolling-window baseline, Break tests applied, Unit root ignored: 64/100/112/48 inference-robustness index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Nonstationary data → Structural breaks and windows → Spurious regression tests → Robust forecasting and inference". The teaching example takes "Rolling-window baseline" as the reference point and lists four scenarios (Fixed full-sample model, Rolling-window baseline, Break tests applied, Unit root ignored: 64/100/112/48 inference-robustness index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Conditions include enough observations across cycles, adequate test power, break dates not chosen purely after seeing the data, and consistent definitions. If breaks come from announced policy or redefinitions, use known-break tests and control contemporaneous macro shocks; rolling regressions are diagnostics, not causal identification [3][4]. [4][5]

## Worked example

Suppose two unrelated series both trend upward over 30 years; regressing one on the other yields a high R-squared and significant coefficient, but nonstationary residuals point to spurious regression. Unit-root and cointegration tests, break checks and rolling-window stability tests reveal whether a relationship is real; ignoring breaks makes models fail after crises.

| Scenario | Value (inference-robustness index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Fixed full-sample model | 64 | -36 | -36.0% |
| Rolling-window baseline | 100 | 0 | 0.0% |
| Break tests applied | 112 | +12 | 12.0% |
| Unit root ignored | 48 | -52 | -52.0% |

Taking Rolling-window baseline (100 inference-robustness index points) as the baseline, Break tests applied is 112: the difference is 112 − 100 = +12 (inference-robustness index points), or (+12 ÷ 100) × 100% = 12.0%; Unit root ignored is 48, a difference of 48 − 100 = -52 (inference-robustness index points), or (-52 ÷ 100) × 100% = -52.0%. Regressions on nonstationary series require trend, unit-root and break diagnostics; spurious regressions produce impressive but useless coefficients, while rolling windows test parameter stability.

The table for "Structural Breaks, Rolling Windows and Spurious Regression: A Testing Workflow for Non-stationary Data" recomputes teaching assumptions in inference-robustness index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating high correlation or $R^2$ as a discovered law or using full-sample coefficients after a break is found. Another is overusing short rolling windows that destabilise estimates. Report full-sample, segmented and recursive estimates, and show sensitivity to window length. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Structural Break", "Spurious Regression" and "Rolling Window", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: RES-010 (Covariance and Correlation); related reading: RES-016 (Trends, Nonstationarity and Spurious Regression); RES-017 (Leads, Lags and Forecasting).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Structural Breaks, Rolling Windows and Spurious Regression: A Testing Workflow for Non-stationary Data"; figures 2 and 3 use one set of teaching assumptions in inference-robustness index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-059-en-1-title res-059-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-059-en-1-title">Structural Breaks, Rolling Windows and Spurious Regression: A Testing Workflow for Non-stationary Data Figure 1</title>
    <desc id="res-059-en-1-desc">Figure 1 shows the mechanism chain in &quot;Structural Breaks, Rolling Windows and Spurious Regression: A Testing Workflow for Non-stationary Data&quot;: Nonstationary data, Structural breaks and windows, Spurious regression tests, Robust forecasting and inference; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Nonstationary</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">data</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Structural</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">breaks and</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Spurious</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">regression</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Robust</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">forecasting</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Nonstationary → Structural → Spurious → Robust</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Nonstationary data&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-059-en-2-title res-059-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-059-en-2-title">Structural Breaks, Rolling Windows and Spurious Regression: A Testing Workflow for Non-stationary Data Figure 2</title>
    <desc id="res-059-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Structural Breaks, Rolling Windows and Spurious Regression: A Testing Workflow for Non-stationary Data&quot;: Fixed full-sample model 64, Rolling-window baseline 100, Break tests applied 112, Unit root ignored 48, in inference-robustness index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Fixed full-sample</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Rolling-window</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Break tests applied</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Unit root ignored</text>
    <rect x="180" y="200" width="73" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="259" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 100 / 112 / 48). Unit: inference-robustness index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-059-en-3-title res-059-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-059-en-3-title">Structural Breaks, Rolling Windows and Spurious Regression: A Testing Workflow for Non-stationary Data Figure 3</title>
    <desc id="res-059-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Structural Breaks, Rolling Windows and Spurious Regression: A Testing Workflow for Non-stationary Data&quot;: Fixed full-sample model 64, Rolling-window baseline 100, Break tests applied 112, Unit root ignored 48, baseline 100, in inference-robustness index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="150" width="56" height="70" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="143" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Fixed</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">full-sample</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Rolling-window</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Break</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">tests</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Unit root</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">ignored</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: inference-robustness index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-059-en-4-title res-059-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-059-en-4-title">Structural Breaks, Rolling Windows and Spurious Regression: A Testing Workflow for Non-stationary Data Figure 4</title>
    <desc id="res-059-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Structural Breaks, Rolling Windows and Spurious Regression: A Testing Workflow for Non-stationary Data&quot; in two columns: the left covers &quot;Nonstationary data&quot;, &quot;Structural breaks and windows&quot;, &quot;Spurious regression tests&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Nonstationary data&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Structural</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">breaks and windows&quot; to</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Regressions on</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">nonstationary series require</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Robust forecasting and</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Structural breaks and</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Nonstationary data&quot; → &quot;Robust forecasting and inference&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Nonstationary data" to "Robust forecasting and inference" as a conditional chain. If someone sees improvement in "Nonstationary data" and concludes that "Robust forecasting and inference" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Fixed full-sample model" with "Break tests applied": how do Structural breaks and windows and Spurious regression tests change, and how do those changes push Robust forecasting and inference to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Break tests applied).** The worked example gives Fixed full-sample model 64, Rolling-window baseline 100, Break tests applied 112 and Unit root ignored 48 (unit: inference-robustness index points). Compute the gap and percentage change of Break tests applied versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Unit root ignored).** Compute the gap and ratio between Unit root ignored 48 and Fixed full-sample model 64 (ratio to two decimals), then compute the percentage change of Unit root ignored versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Introductory Statistics 2e" (OpenStax, Rice University). What kind of claim about "Nonstationary data" or "Structural breaks and windows" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 100, 112 and 48 (Fixed full-sample model, Rolling-window baseline, Break tests applied, Unit root ignored; unit: inference-robustness index points). What type of evidence are these numbers? If a report says the Unit root ignored scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Regressions on nonstationary series require trend, unit-root and break diagnostics; spurious regressions produce impressive but useless coefficients, while rolling windows test parameter stability." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-016 ("Trends, Nonstationarity and Spurious Regression"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Structural breaks and windows → Spurious regression tests" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Robust forecasting and inference" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Regressions on nonstationary series require trend, unit-root and break diagnostics; spurious regressions produce impressive but useless coefficients, while rolling windows test parameter stability." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Unit root ignored (48 inference-robustness index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Nonstationary data" → "Structural breaks and windows" → "Spurious regression tests" → "Robust forecasting and inference"; unless "Structural breaks and windows" or "Spurious regression tests" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Fixed full-sample model", the combination of Structural breaks and windows and Spurious regression tests leaves Robust forecasting and inference at 64 (inference-robustness index points); under "Break tests applied" both improve and Robust forecasting and inference reaches 112. The chain breaks if Structural breaks and windows is offset by an external institutional or price shock, or if Spurious regression tests cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (inference-robustness index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 64 = -16 (inference-robustness index points); ratio 48 ÷ 64 ≈ 0.75; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Unit root ignored (48) is above the lowest Fixed full-sample model (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Nonstationary data" and "Structural breaks and windows". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Spurious regression tests" to "Robust forecasting and inference", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in inference-robustness index points with Unit root ignored set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Robust forecasting and inference; (ii) the unit (inference-robustness index points) and baseline scenario (Rolling-window baseline, baseline value 100); (iii) the four scenario labels and values (Fixed full-sample model, Rolling-window baseline, Break tests applied, Unit root ignored); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Nonstationary data" that moves both "Structural breaks and windows" and "Robust forecasting and inference", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Spurious regression tests". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Robust forecasting and inference should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Structural breaks and windows" and "Spurious regression tests" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the inference-robustness index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Structural breaks and windows" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Spurious regression tests" are comparable; and (iii) whether the measurement convention and baseline (100) for inference-robustness index points are consistent. Conditional hypothesis: if these three conditions hold, then "Regressions on nonstationary series require trend, unit-root and break diagnostics; spurious regressions produce impressive but useless coefficients, while rolling windows test parameter stability."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (inference-robustness index points), baseline (Rolling-window baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Introductory Statistics 2e (OpenStax, Rice University) | checks definitions, conventions or institutional background for "Nonstationary data" and "Structural breaks and windows"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Gross Domestic Product (GDP) (FRED) | checks institutional facts and measurement conventions behind "Structural breaks and windows" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Consumer Price Index for All Urban Consumers: All Items (CPIAUCSL) (FRED) | checks evidence or measurement conventions linking "Spurious regression tests" to "Robust forecasting and inference"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10) (FRED) | offers alternative explanations, cross-case context or background for "Robust forecasting and inference"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] S&P 500 (SP500) (FRED) | adds research background and further-reading leads on "Nonstationary data"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Structural Breaks, Rolling Windows and Spurious Regression: A Testing Workflow for Non-stationary Data", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-054-01"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP> (accessed 2026-12-22)
3. Federal Reserve Bank of St. Louis. *Consumer Price Index for All Urban Consumers: All Items (CPIAUCSL)*. FRED. <https://fred.stlouisfed.org/series/CPIAUCSL> (accessed 2026-12-22)
4. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10> (accessed 2026-12-22)
5. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500> (accessed 2026-12-22)
