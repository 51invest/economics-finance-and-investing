---
lang: en
title: "Multiple Testing, Deflated Sharpe Ratios and False Discovery"
slug: multiple-testing-deflated-sharpe-false-discovery-2026
summary: "Try enough strategies, parameters and samples and a backtest with an attractive Sharpe ratio will appear without genuine alpha."
---

## Definition

Try enough strategies, parameters and samples and a backtest with an attractive Sharpe ratio will appear without genuine alpha. This article explains how multiple testing inflates the best result and reviews deflated Sharpe ratios, false-discovery control and pre-registration.

The analysis connects Multiple Testing, Deflated Sharpe Ratio and False Discovery. When researchers compare many strategies or many parameter values of one strategy, the maximum Sharpe ratio rises with the number of trials; without recording trials and adjusting, significance tests mistake data mining for discovery. [1][2]

## Intuition

A researcher tries dozens of strategies on one dataset and reports the best Sharpe ratio, which looks impressive. But every test has a chance of a lucky outcome, so the more tests run, the more spurious findings appear; without multiple-testing correction, noise gets mistaken for skill. Pre-registering hypotheses, recording how many trials were run and adjusting Sharpe ratios or controlling the false-discovery rate makes a finding credible.

## Formal expression

Writing the relation as a conditional function gives False discoveries = F(Number of trials, Maximum Sharpe, Multiple-testing correction; other conditions). Comparative statics depend on the marginal response at each link; the teaching scenarios in the worked example (Unadjusted/Baseline/Pre-registered correction/Data mining: 58/74/96/46 credible-discovery index points) only illustrate this relation and are not measured data.

## Conditions

If all trials are not reported, adjustment still understates multiplicity; trial counts cannot be pooled naively across assets, frequencies and strategy families, and fat tails plus serial correlation affect significance.

A deflated Sharpe ratio adjusts the hurdle for skewness, kurtosis, sample length and the number of trials; it shows how much of the best result reflects selection but still relies on trial records and return-distribution assumptions. [2][3]

## Worked example

Suppose a researcher tests 50 strategy variants and selects one with a Sharpe ratio of 1.8. Without recording the number of trials or adjusting significance, the credible-discovery index is 46; halving the statistic gives 58; the baseline is 74; pre-registering a small set of hypotheses and using deflated Sharpe or false-discovery-rate corrections reaches 96. More trials make a high maximum Sharpe easier to obtain by luck.

| Scenario | Value (credible-discovery index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Unadjusted | 58 | -16 | -21.6% |
| Baseline | 74 | 0 | 0.0% |
| Pre-registered correction | 96 | +22 | 29.7% |
| Data mining | 46 | -28 | -37.8% |

Taking Baseline (74 credible-discovery index points) as the baseline, Pre-registered correction is 96: the difference is 96 − 74 = +22 (credible-discovery index points), or (+22 ÷ 74) × 100% = 29.7%; Data mining is 46, a difference of 46 − 74 = -28 (credible-discovery index points), or (-28 ÷ 74) × 100% = -37.8%. Disclose the number of trials, parameter grid and sample splits; deflated Sharpe, false-discovery control and pre-registration turn a best backtest into testable evidence.

The table for "Multiple Testing, Deflated Sharpe Ratios and False Discovery" recomputes teaching assumptions in credible-discovery index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common misreadings

Treating a single high-Sharpe backtest as proof of efficacy, or treating the best point of an in-sample parameter sweep as a tradable signal.

More robust practice pre-registers the primary hypothesis, reports all trials and failures, keeps a genuinely unseen test set, and replicates on new samples or markets; only when multiple-testing adjustment, out-of-sample evidence and mechanism all pass is further investment justified. [4][5]

## Related

- Prerequisite: RES-001 (Data Units and Statistical Definitions); related reading: RES-020 (Backtesting and Look-Ahead Bias); RES-021 (Survivorship Bias and Trading Costs).

## Figures

The three figures show the mechanism chain, scenario comparison and numeric review for "Multiple Testing, Deflated Sharpe Ratios and False Discovery"; figures 2 and 3 use one set of teaching assumptions in credible-discovery index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-074-en-1-title res-074-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-074-en-1-title">Multiple Testing, Deflated Sharpe Ratios and False Discovery Figure 1</title>
    <desc id="res-074-en-1-desc">Figure 1 shows the mechanism chain in &quot;Multiple Testing, Deflated Sharpe Ratios and False Discovery&quot;: Number of trials, Maximum Sharpe, Multiple-testing correction, False discoveries; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Number of</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">trials</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Maximum</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Sharpe</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Multiple-testing</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">correction</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">False</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">discoveries</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Number of → Maximum → Multiple-testing → False</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Number of trials&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-074-en-2-title res-074-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-074-en-2-title">Multiple Testing, Deflated Sharpe Ratios and False Discovery Figure 2</title>
    <desc id="res-074-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Multiple Testing, Deflated Sharpe Ratios and False Discovery&quot;: Unadjusted 58, Baseline 74, Pre-registered correction 96, Data mining 46, in credible-discovery index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Unadjusted</text>
    <rect x="180" y="68" width="103" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="289" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">58</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="131" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="317" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">74</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Pre-registered</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Data mining</text>
    <rect x="180" y="200" width="81" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="267" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">46</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (58 / 74 / 96 / 46). Unit: credible-discovery index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-074-en-3-title res-074-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-074-en-3-title">Multiple Testing, Deflated Sharpe Ratios and False Discovery Figure 3</title>
    <desc id="res-074-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Multiple Testing, Deflated Sharpe Ratios and False Discovery&quot;: Unadjusted 58, Baseline 74, Pre-registered correction 96, Data mining 46, baseline 74, in credible-discovery index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="151" width="56" height="69" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="144" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">58</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Unadjuste</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">d</text>
    <rect x="145" y="113" width="56" height="107" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="106" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">74</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Pre-registered</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">correction</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">46</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Data</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">mining</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 74; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 74). Unit: credible-discovery index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Number of trials" to "False discoveries" as a conditional chain. If someone sees improvement in "Number of trials" and concludes that "False discoveries" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Unadjusted" with "Pre-registered correction": how do Maximum Sharpe and Multiple-testing correction change, and how do those changes push False discoveries to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Pre-registered correction).** The worked example gives Unadjusted 58, Baseline 74, Pre-registered correction 96 and Data mining 46 (unit: credible-discovery index points). Compute the gap and percentage change of Pre-registered correction versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Data mining).** Compute the gap and ratio between Data mining 46 and Unadjusted 58 (ratio to two decimals), then compute the percentage change of Data mining versus baseline 74 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms" (OpenStax). What kind of claim about "Number of trials" or "Maximum Sharpe" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 58, 74, 96 and 46 (Unadjusted, Baseline, Pre-registered correction, Data mining; unit: credible-discovery index points). What type of evidence are these numbers? If a report says the Data mining scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Disclose the number of trials, parameter grid and sample splits; deflated Sharpe, false-discovery control and pre-registration turn a best backtest into testable evidence." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-020 ("Backtesting and Look-Ahead Bias"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Maximum Sharpe → Multiple-testing correction" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "False discoveries" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Disclose the number of trials, parameter grid and sample splits; deflated Sharpe, false-discovery control and pre-registration turn a best backtest into testable evidence." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Data mining (46 credible-discovery index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Number of trials" → "Maximum Sharpe" → "Multiple-testing correction" → "False discoveries"; unless "Maximum Sharpe" or "Multiple-testing correction" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Unadjusted", the combination of Maximum Sharpe and Multiple-testing correction leaves False discoveries at 58 (credible-discovery index points); under "Pre-registered correction" both improve and False discoveries reaches 96. The chain breaks if Maximum Sharpe is offset by an external institutional or price shock, or if Multiple-testing correction cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 96 − 74 = +22 (credible-discovery index points); percentage change (+22 ÷ 74) × 100% = 29.7%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 46 − 58 = -12 (credible-discovery index points); ratio 46 ÷ 58 ≈ 0.79; versus baseline (46 − 74) ÷ 74 × 100% = -37.8%. Data mining (46) is above the lowest Unadjusted (58); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Number of trials" and "Maximum Sharpe". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Multiple-testing correction" to "False discoveries", and the teaching value 74 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 74. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in credible-discovery index points with Data mining set to 46, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of False discoveries; (ii) the unit (credible-discovery index points) and baseline scenario (Baseline, baseline value 74); (iii) the four scenario labels and values (Unadjusted, Baseline, Pre-registered correction, Data mining); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Number of trials" that moves both "Maximum Sharpe" and "False discoveries", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Multiple-testing correction". Testable implications: after controlling for the external shock or using a consistent definition, the difference in False discoveries should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Maximum Sharpe" and "Multiple-testing correction" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the credible-discovery index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Maximum Sharpe" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Multiple-testing correction" are comparable; and (iii) whether the measurement convention and baseline (74) for credible-discovery index points are consistent. Conditional hypothesis: if these three conditions hold, then "Disclose the number of trials, parameter grid and sample splits; deflated Sharpe, false-discovery control and pre-registration turn a best backtest into testable evidence."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (credible-discovery index points), baseline (Baseline, baseline value 74) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 96 − 74 = +22, 29.7%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms (OpenStax) | checks definitions, conventions or institutional background for "Number of trials" and "Maximum Sharpe"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Engineering Statistics Handbook (NIST) | checks institutional facts and measurement conventions behind "Maximum Sharpe" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot (National Institute of Standards and Technology) | checks evidence or measurement conventions linking "Multiple-testing correction" to "False discoveries"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] NBER Working Papers and History (NBER) | offers alternative explanations, cross-case context or background for "False discoveries"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] OECD data (OECD) | adds research background and further-reading leads on "Number of trials"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Multiple Testing, Deflated Sharpe Ratios and False Discovery", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures.

<div data-photo="PH-RES-010-01"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/1-1-definitions-of-statistics-probability-and-key-terms> (accessed 2026-12-22)
2. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-12-22)
3. National Institute of Standards and Technology; SEMATECH. *NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda33q.htm> (accessed 2026-12-22)
4. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
5. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-12-22)
