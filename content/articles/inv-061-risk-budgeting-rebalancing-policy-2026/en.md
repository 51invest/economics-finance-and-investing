---
lang: en
title: "Risk Budgeting and Rebalancing Policy: Target Volatility, Thresholds and Behavioural Constraints"
slug: risk-budgeting-rebalancing-policy-2026
summary: "Compare risk budgeting, target volatility and fixed-weight rebalancing, and examine threshold rules, transaction costs, valuation gaps and behavioural discipline."
---

## Definition

Risk budgeting first decides how much “risk allowance” the portfolio grants to each type of risk, then chooses assets and instruments. It allocates by volatility, correlation, drawdown or factor exposure rather than by money weight. Common variants include equal risk contribution, target volatility and maximum-drawdown constraints, all making risk concentration explicit [1][2].

A rebalancing policy sets target weights, allowed drift bands, review frequency and execution method. Calendar rebalancing (monthly or quarterly) is simple but may trade unnecessarily; threshold rebalancing triggers when drift exceeds a band, cutting turnover and taxes; the two can be combined, directing cash flows first to underweight assets [2][4]. [1][2]

## Intuition

Think of risk budgeting as household electrical circuits: you do not put equal lighting in every room but allocate circuits by load and capacity; rebalancing is the periodic check of circuit loads, adjusting when a threshold is breached rather than switching the main breaker daily. [2][3]

## Formal expression

With two asset weights $w_1+w_2=1$, risk contribution can be written $RC_i = w_i (\Sigma w)_i / \sigma_p$, where $\Sigma$ is the covariance matrix and $\sigma_p$ portfolio volatility. If volatilities are 20% and 10% with zero correlation, equal risk contribution requires a weight ratio near 1:2 rather than 50:50, showing that risk budgets differ from money weights (a teaching example, not real asset data) [1][3][5]. [3][4]

Mapped onto this article's chain, the relation runs "Risk budgeting → Target volatility and weights → Rebalancing thresholds → Portfolio risk and behaviour". The teaching example takes "Quarterly baseline" as the reference point and lists four scenarios (No bands, frequent trading, Quarterly baseline, Risk budget with bands, One-way trend concentration: 62/100/114/48 portfolio risk-efficiency index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Risk budgeting → Target volatility and weights → Rebalancing thresholds → Portfolio risk and behaviour". The teaching example takes "Quarterly baseline" as the reference point and lists four scenarios (No bands, frequent trading, Quarterly baseline, Risk budget with bands, One-way trend concentration: 62/100/114/48 portfolio risk-efficiency index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Risk budgeting → Target volatility and weights → Rebalancing thresholds → Portfolio risk and behaviour". The teaching example takes "Quarterly baseline" as the reference point and lists four scenarios (No bands, frequent trading, Quarterly baseline, Risk budget with bands, One-way trend concentration: 62/100/114/48 portfolio risk-efficiency index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Risk budgeting → Target volatility and weights → Rebalancing thresholds → Portfolio risk and behaviour". The teaching example takes "Quarterly baseline" as the reference point and lists four scenarios (No bands, frequent trading, Quarterly baseline, Risk budget with bands, One-way trend concentration: 62/100/114/48 portfolio risk-efficiency index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Risk budgeting → Target volatility and weights → Rebalancing thresholds → Portfolio risk and behaviour". The teaching example takes "Quarterly baseline" as the reference point and lists four scenarios (No bands, frequent trading, Quarterly baseline, Risk budget with bands, One-way trend concentration: 62/100/114/48 portfolio risk-efficiency index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Risk budgeting → Target volatility and weights → Rebalancing thresholds → Portfolio risk and behaviour". The teaching example takes "Quarterly baseline" as the reference point and lists four scenarios (No bands, frequent trading, Quarterly baseline, Risk budget with bands, One-way trend concentration: 62/100/114/48 portfolio risk-efficiency index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Risk budgeting → Target volatility and weights → Rebalancing thresholds → Portfolio risk and behaviour". The teaching example takes "Quarterly baseline" as the reference point and lists four scenarios (No bands, frequent trading, Quarterly baseline, Risk budget with bands, One-way trend concentration: 62/100/114/48 portfolio risk-efficiency index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Conditions include stable covariance estimates, controllable trading costs, no liquidity lockups, clear tax and account constraints, and an investor able to follow the rule. Risk budgeting relies on historical volatility and correlation, which rise in crises while liquidity falls; target-volatility strategies forced to cut exposure when volatility spikes may sell low and buy high, so buffers and human review triggers are needed [3][4]. [4][5]

## Worked example

Suppose equities and bonds each have a 50% risk budget and a rally lifts equities to 65% of the portfolio. Daily rebalancing keeps risk exact but incurs high costs and taxes; a ±5% rebalancing band controls drift with less turnover; doing nothing lets one-way equity exposure dominate the risk budget.

| Scenario | Value (portfolio risk-efficiency index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| No bands, frequent trading | 62 | -38 | -38.0% |
| Quarterly baseline | 100 | 0 | 0.0% |
| Risk budget with bands | 114 | +14 | 14.0% |
| One-way trend concentration | 48 | -52 | -52.0% |

Taking Quarterly baseline (100 portfolio risk-efficiency index points) as the baseline, Risk budget with bands is 114: the difference is 114 − 100 = +14 (portfolio risk-efficiency index points), or (+14 ÷ 100) × 100% = 14.0%; One-way trend concentration is 48, a difference of 48 − 100 = -52 (portfolio risk-efficiency index points), or (-52 ÷ 100) × 100% = -52.0%. Risk budgeting and rebalancing aim to keep volatility and concentration within tolerance rather than forecast markets; thresholds, transaction costs and taxes determine how often to rebalance.

The table for "Risk Budgeting and Rebalancing Policy: Target Volatility, Thresholds and Behavioural Constraints" recomputes teaching assumptions in portfolio risk-efficiency index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are assuming rebalancing always raises returns or treating risk budgeting as a return forecast. Its main role is controlling risk drift and behaviour; it may help in choppy markets and drag in one-way trends. Rules should specify thresholds, frequency, cost caps and exceptions in advance, not be changed after the fact. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Risk Budgeting", "Rebalancing Threshold" and "Behavioural Constraints", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: INV-001 (Writing Investment Goals and Constraints); related reading: INV-025 (Investment Strategies); INV-031 (Where Strategy Returns Come From: Beta, Factors and Capacity).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Risk Budgeting and Rebalancing Policy: Target Volatility, Thresholds and Behavioural Constraints"; figures 2 and 3 use one set of teaching assumptions in portfolio risk-efficiency index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="inv-061-en-1-title inv-061-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-061-en-1-title">Risk Budgeting and Rebalancing Policy: Target Volatility, Thresholds and Behavioural Constraints Figure 1</title>
    <desc id="inv-061-en-1-desc">Figure 1 shows the mechanism chain in &quot;Risk Budgeting and Rebalancing Policy: Target Volatility, Thresholds and Behavioural Constraints&quot;: Risk budgeting, Target volatility and weights, Rebalancing thresholds, Portfolio risk and behaviour; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Risk</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">budgeting</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Target</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">volatility</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Rebalancing</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">thresholds</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Portfolio</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">risk and</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Risk → Target → Rebalancing → Portfolio</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Risk budgeting&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-061-en-2-title inv-061-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-061-en-2-title">Risk Budgeting and Rebalancing Policy: Target Volatility, Thresholds and Behavioural Constraints Figure 2</title>
    <desc id="inv-061-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Risk Budgeting and Rebalancing Policy: Target Volatility, Thresholds and Behavioural Constraints&quot;: No bands, frequent trading 62, Quarterly baseline 100, Risk budget with bands 114, One-way trend concentration 48, in portfolio risk-efficiency index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">No bands, frequent</text>
    <rect x="180" y="68" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="278" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Quarterly baseline</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Risk budget with</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">One-way trend</text>
    <rect x="180" y="200" width="72" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="258" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (62 / 100 / 114 / 48). Unit: portfolio risk-efficiency index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-061-en-3-title inv-061-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-061-en-3-title">Risk Budgeting and Rebalancing Policy: Target Volatility, Thresholds and Behavioural Constraints Figure 3</title>
    <desc id="inv-061-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Risk Budgeting and Rebalancing Policy: Target Volatility, Thresholds and Behavioural Constraints&quot;: No bands, frequent trading 62, Quarterly baseline 100, Risk budget with bands 114, One-way trend concentration 48, baseline 100, in portfolio risk-efficiency index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="155" width="56" height="65" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="148" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">No bands,</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">frequent</text>
    <rect x="145" y="85" width="56" height="135" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="78" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Quarterly</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Risk</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">budget</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">One-way</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">trend</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: portfolio risk-efficiency index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-061-en-4-title inv-061-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-061-en-4-title">Risk Budgeting and Rebalancing Policy: Target Volatility, Thresholds and Behavioural Constraints Figure 4</title>
    <desc id="inv-061-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Risk Budgeting and Rebalancing Policy: Target Volatility, Thresholds and Behavioural Constraints&quot; in two columns: the left covers &quot;Risk budgeting&quot;, &quot;Target volatility and weights&quot;, &quot;Rebalancing thresholds&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Risk budgeting&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Target</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">volatility and weights&quot; to</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Risk budgeting and</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">rebalancing aim to keep</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Portfolio risk and behaviour&quot;</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Target volatility and</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Risk budgeting&quot; → &quot;Portfolio risk and behaviour&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Risk budgeting" to "Portfolio risk and behaviour" as a conditional chain. If someone sees improvement in "Risk budgeting" and concludes that "Portfolio risk and behaviour" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "No bands, frequent trading" with "Risk budget with bands": how do Target volatility and weights and Rebalancing thresholds change, and how do those changes push Portfolio risk and behaviour to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Risk budget with bands).** The worked example gives No bands, frequent trading 62, Quarterly baseline 100, Risk budget with bands 114 and One-way trend concentration 48 (unit: portfolio risk-efficiency index points). Compute the gap and percentage change of Risk budget with bands versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (One-way trend concentration).** Compute the gap and ratio between One-way trend concentration 48 and No bands, frequent trading 62 (ratio to two decimals), then compute the percentage change of One-way trend concentration versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Principles of Finance" (OpenStax, Rice University). What kind of claim about "Risk budgeting" or "Target volatility and weights" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 62, 100, 114 and 48 (No bands, frequent trading, Quarterly baseline, Risk budget with bands, One-way trend concentration; unit: portfolio risk-efficiency index points). What type of evidence are these numbers? If a report says the One-way trend concentration scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Risk budgeting and rebalancing aim to keep volatility and concentration within tolerance rather than forecast markets; thresholds, transaction costs and taxes determine how often to rebalance." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes INV-025 ("Investment Strategies"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Target volatility and weights → Rebalancing thresholds" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Portfolio risk and behaviour" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Risk budgeting and rebalancing aim to keep volatility and concentration within tolerance rather than forecast markets; thresholds, transaction costs and taxes determine how often to rebalance." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario One-way trend concentration (48 portfolio risk-efficiency index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Risk budgeting" → "Target volatility and weights" → "Rebalancing thresholds" → "Portfolio risk and behaviour"; unless "Target volatility and weights" or "Rebalancing thresholds" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "No bands, frequent trading", the combination of Target volatility and weights and Rebalancing thresholds leaves Portfolio risk and behaviour at 62 (portfolio risk-efficiency index points); under "Risk budget with bands" both improve and Portfolio risk and behaviour reaches 114. The chain breaks if Target volatility and weights is offset by an external institutional or price shock, or if Rebalancing thresholds cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 114 − 100 = +14 (portfolio risk-efficiency index points); percentage change (+14 ÷ 100) × 100% = 14.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 62 = -14 (portfolio risk-efficiency index points); ratio 48 ÷ 62 ≈ 0.77; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. One-way trend concentration (48) is above the lowest No bands, frequent trading (62); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Risk budgeting" and "Target volatility and weights". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Rebalancing thresholds" to "Portfolio risk and behaviour", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in portfolio risk-efficiency index points with One-way trend concentration set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Portfolio risk and behaviour; (ii) the unit (portfolio risk-efficiency index points) and baseline scenario (Quarterly baseline, baseline value 100); (iii) the four scenario labels and values (No bands, frequent trading, Quarterly baseline, Risk budget with bands, One-way trend concentration); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Risk budgeting" that moves both "Target volatility and weights" and "Portfolio risk and behaviour", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Rebalancing thresholds". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Portfolio risk and behaviour should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Target volatility and weights" and "Rebalancing thresholds" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the portfolio risk-efficiency index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Target volatility and weights" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Rebalancing thresholds" are comparable; and (iii) whether the measurement convention and baseline (100) for portfolio risk-efficiency index points are consistent. Conditional hypothesis: if these three conditions hold, then "Risk budgeting and rebalancing aim to keep volatility and concentration within tolerance rather than forecast markets; thresholds, transaction costs and taxes determine how often to rebalance."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (portfolio risk-efficiency index points), baseline (Quarterly baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 114 − 100 = +14, 14.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Principles of Finance (OpenStax, Rice University) | checks definitions, conventions or institutional background for "Risk budgeting" and "Target volatility and weights"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] S&P 500 (SP500) (FRED) | checks institutional facts and measurement conventions behind "Target volatility and weights" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10) (FRED) | checks evidence or measurement conventions linking "Rebalancing thresholds" to "Portfolio risk and behaviour"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] 10-Year minus 2-Year Treasury Constant Maturity (T10Y2Y) (FRED) | offers alternative explanations, cross-case context or background for "Portfolio risk and behaviour"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] World Bank Open Data (World Bank) | adds research background and further-reading leads on "Risk budgeting"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Risk Budgeting and Rebalancing Policy: Target Volatility, Thresholds and Behavioural Constraints", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-004-01"></div>

## Sources

1. Dahlquist, Julie; Knight, Rainford; Cooper, E. Bracy; et al.. *Principles of Finance*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/1-why-it-matters> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500> (accessed 2026-12-22)
3. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10> (accessed 2026-12-22)
4. Federal Reserve Bank of St. Louis. *10-Year minus 2-Year Treasury Constant Maturity (T10Y2Y)*. FRED. <https://fred.stlouisfed.org/series/T10Y2Y> (accessed 2026-12-22)
5. World Bank. *World Bank Open Data*. World Bank. <https://data.worldbank.org/> (accessed 2026-12-22)
