---
lang: en
title: "Option Greeks and Implied Volatility: Delta, Gamma, Vega and Time Decay"
slug: option-greeks-implied-vol-2026
summary: "Explain option sensitivities to underlying, volatility, time and rates, comparing dynamic hedging, gamma risk and the volatility surface."
---

## Definition

Option Greeks measure price sensitivity: delta to the underlying, gamma to the change in delta, vega to implied volatility, theta to time passage and rho to interest rates. They are not fixed constants and change with price, time and volatility.

Implied volatility is backed out from option prices and prices future volatility; strikes and maturities form a volatility surface (smile, skew, term structure). Option buyers pay theta and vega; sellers collect premium but bear gamma and tail risk. Dynamic delta hedging reduces directional risk but not volatility or jump risk. [1][2]

## Intuition

Think of an option as car insurance: delta is how the policy value moves with car prices, gamma is non-linearity when accident odds change, vega is premium sensitivity to risk expectations, theta is daily erosion of time value; selling insurance collects steady premiums but pays heavily in a big accident. [2][3]

## Formal expression

Market makers and option sellers manage gamma: near expiry at the money, gamma is high and small underlying moves force frequent hedging, amplifying market moves; the volatility term structure reflects event risk and supply-demand. High implied volatility is not necessarily expensive—it may reflect real tail risk or liquidity premium. [3][4]

Mapped onto this article's chain, the relation runs "Underlying & strike → Delta & Gamma → Implied volatility, Vega → Time decay, Theta". The teaching example takes "At-the-money baseline" as the reference point and lists four scenarios (Deep out-of-the-money, At-the-money baseline, High volatility, Near expiry: 62/100/114/48 option risk-adjusted value index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Underlying & strike → Delta & Gamma → Implied volatility, Vega → Time decay, Theta". The teaching example takes "At-the-money baseline" as the reference point and lists four scenarios (Deep out-of-the-money, At-the-money baseline, High volatility, Near expiry: 62/100/114/48 option risk-adjusted value index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Underlying & strike → Delta & Gamma → Implied volatility, Vega → Time decay, Theta". The teaching example takes "At-the-money baseline" as the reference point and lists four scenarios (Deep out-of-the-money, At-the-money baseline, High volatility, Near expiry: 62/100/114/48 option risk-adjusted value index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Underlying & strike → Delta & Gamma → Implied volatility, Vega → Time decay, Theta". The teaching example takes "At-the-money baseline" as the reference point and lists four scenarios (Deep out-of-the-money, At-the-money baseline, High volatility, Near expiry: 62/100/114/48 option risk-adjusted value index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Underlying & strike → Delta & Gamma → Implied volatility, Vega → Time decay, Theta". The teaching example takes "At-the-money baseline" as the reference point and lists four scenarios (Deep out-of-the-money, At-the-money baseline, High volatility, Near expiry: 62/100/114/48 option risk-adjusted value index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Underlying & strike → Delta & Gamma → Implied volatility, Vega → Time decay, Theta". The teaching example takes "At-the-money baseline" as the reference point and lists four scenarios (Deep out-of-the-money, At-the-money baseline, High volatility, Near expiry: 62/100/114/48 option risk-adjusted value index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Underlying & strike → Delta & Gamma → Implied volatility, Vega → Time decay, Theta". The teaching example takes "At-the-money baseline" as the reference point and lists four scenarios (Deep out-of-the-money, At-the-money baseline, High volatility, Near expiry: 62/100/114/48 option risk-adjusted value index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Common mistakes are treating delta hedging as complete risk removal while ignoring gamma, vega and jumps, or treating implied volatility as a forecast. Option strategies should state maximum loss, time decay and tail scenarios, and avoid leverage beyond capacity. [4][5]

## Worked example

Suppose a call has a 100-yuan underlying and strike with 30 days left. A 1-yuan rise in the underlying moves the option by about 0.5 yuan at a 0.5 delta; rising volatility raises value through positive Vega, while near expiry with the underlying still near 100, negative Theta erodes time value daily and out-of-the-money options can expire worthless.

| Scenario | Value (option risk-adjusted value index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Deep out-of-the-money | 62 | -38 | -38.0% |
| At-the-money baseline | 100 | 0 | 0.0% |
| High volatility | 114 | +14 | 14.0% |
| Near expiry | 48 | -52 | -52.0% |

Taking At-the-money baseline (100 option risk-adjusted value index points) as the baseline, High volatility is 114: the difference is 114 − 100 = +14 (option risk-adjusted value index points), or (+14 ÷ 100) × 100% = 14.0%; Near expiry is 48, a difference of 48 − 100 = -52 (option risk-adjusted value index points), or (-52 ÷ 100) × 100% = -52.0%. Option Greeks interact: delta hedging neutralises only first-order exposure, while gamma, Vega and Theta shape path dependence and tail payoffs.

The table for "Option Greeks and Implied Volatility: Delta, Gamma, Vega and Time Decay" recomputes teaching assumptions in option risk-adjusted value index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Greeks", "Implied Volatility" and "Gamma Risk", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: FIN-010 (Simple and Compound Interest); related reading: MKT-019 (Options: Rights, Obligations and Payoffs); MKT-034 (Option Pricing and the Volatility Surface).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Option Greeks and Implied Volatility: Delta, Gamma, Vega and Time Decay"; figures 2 and 3 use one set of teaching assumptions in option risk-adjusted value index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="mkt-083-en-1-title mkt-083-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-083-en-1-title">Option Greeks and Implied Volatility: Delta, Gamma, Vega and Time Decay Figure 1</title>
    <desc id="mkt-083-en-1-desc">Figure 1 shows the mechanism chain in &quot;Option Greeks and Implied Volatility: Delta, Gamma, Vega and Time Decay&quot;: Underlying &amp; strike, Delta &amp; Gamma, Implied volatility, Vega, Time decay, Theta; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Underlying &amp;</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">strike</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Delta &amp; Gamma</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Implied</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">volatility,</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Time decay,</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Theta</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Underlying &amp; → Delta &amp; Gamma → Implied → Time decay,</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Underlying &amp; strike&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-083-en-2-title mkt-083-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-083-en-2-title">Option Greeks and Implied Volatility: Delta, Gamma, Vega and Time Decay Figure 2</title>
    <desc id="mkt-083-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Option Greeks and Implied Volatility: Delta, Gamma, Vega and Time Decay&quot;: Deep out-of-the-money 62, At-the-money baseline 100, High volatility 114, Near expiry 48, in option risk-adjusted value index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Deep</text>
    <rect x="180" y="68" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="278" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">At-the-money</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">High volatility</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Near expiry</text>
    <rect x="180" y="200" width="72" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="258" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (62 / 100 / 114 / 48). Unit: option risk-adjusted value index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-083-en-3-title mkt-083-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-083-en-3-title">Option Greeks and Implied Volatility: Delta, Gamma, Vega and Time Decay Figure 3</title>
    <desc id="mkt-083-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Option Greeks and Implied Volatility: Delta, Gamma, Vega and Time Decay&quot;: Deep out-of-the-money 62, At-the-money baseline 100, High volatility 114, Near expiry 48, baseline 100, in option risk-adjusted value index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="155" width="56" height="65" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="148" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Deep</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">out-of-the-money</text>
    <rect x="145" y="85" width="56" height="135" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="78" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">At-the-money</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">High</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">volatility</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Near</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">expiry</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: option risk-adjusted value index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-083-en-4-title mkt-083-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-083-en-4-title">Option Greeks and Implied Volatility: Delta, Gamma, Vega and Time Decay Figure 4</title>
    <desc id="mkt-083-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Option Greeks and Implied Volatility: Delta, Gamma, Vega and Time Decay&quot; in two columns: the left covers &quot;Underlying &amp; strike&quot;, &quot;Delta &amp; Gamma&quot;, &quot;Implied volatility, Vega&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Underlying &amp; strike&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Delta &amp;</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">Gamma&quot; to &quot;Implied volatility,</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Option Greeks interact:</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">delta hedging neutralises only</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Time decay, Theta&quot; changes</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Delta &amp; Gamma&quot;, so &quot;Implied</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Underlying &amp; strike&quot; → &quot;Time decay, Theta&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Underlying & strike" to "Time decay, Theta" as a conditional chain. If someone sees improvement in "Underlying & strike" and concludes that "Time decay, Theta" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Deep out-of-the-money" with "High volatility": how do Delta & Gamma and Implied volatility, Vega change, and how do those changes push Time decay, Theta to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (High volatility).** The worked example gives Deep out-of-the-money 62, At-the-money baseline 100, High volatility 114 and Near expiry 48 (unit: option risk-adjusted value index points). Compute the gap and percentage change of High volatility versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Near expiry).** Compute the gap and ratio between Near expiry 48 and Deep out-of-the-money 62 (ratio to two decimals), then compute the percentage change of Near expiry versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "S&P 500 (SP500)" (FRED). What kind of claim about "Underlying & strike" or "Delta & Gamma" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 62, 100, 114 and 48 (Deep out-of-the-money, At-the-money baseline, High volatility, Near expiry; unit: option risk-adjusted value index points). What type of evidence are these numbers? If a report says the Near expiry scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Option Greeks interact: delta hedging neutralises only first-order exposure, while gamma, Vega and Theta shape path dependence and tail payoffs." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes MKT-019 ("Options: Rights, Obligations and Payoffs"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Delta & Gamma → Implied volatility, Vega" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Time decay, Theta" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Option Greeks interact: delta hedging neutralises only first-order exposure, while gamma, Vega and Theta shape path dependence and tail payoffs." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Near expiry (48 option risk-adjusted value index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Underlying & strike" → "Delta & Gamma" → "Implied volatility, Vega" → "Time decay, Theta"; unless "Delta & Gamma" or "Implied volatility, Vega" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Deep out-of-the-money", the combination of Delta & Gamma and Implied volatility, Vega leaves Time decay, Theta at 62 (option risk-adjusted value index points); under "High volatility" both improve and Time decay, Theta reaches 114. The chain breaks if Delta & Gamma is offset by an external institutional or price shock, or if Implied volatility, Vega cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 114 − 100 = +14 (option risk-adjusted value index points); percentage change (+14 ÷ 100) × 100% = 14.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 62 = -14 (option risk-adjusted value index points); ratio 48 ÷ 62 ≈ 0.77; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Near expiry (48) is above the lowest Deep out-of-the-money (62); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Underlying & strike" and "Delta & Gamma". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Implied volatility, Vega" to "Time decay, Theta", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in option risk-adjusted value index points with Near expiry set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Time decay, Theta; (ii) the unit (option risk-adjusted value index points) and baseline scenario (At-the-money baseline, baseline value 100); (iii) the four scenario labels and values (Deep out-of-the-money, At-the-money baseline, High volatility, Near expiry); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Underlying & strike" that moves both "Delta & Gamma" and "Time decay, Theta", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Implied volatility, Vega". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Time decay, Theta should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Delta & Gamma" and "Implied volatility, Vega" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the option risk-adjusted value index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Delta & Gamma" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Implied volatility, Vega" are comparable; and (iii) whether the measurement convention and baseline (100) for option risk-adjusted value index points are consistent. Conditional hypothesis: if these three conditions hold, then "Option Greeks interact: delta hedging neutralises only first-order exposure, while gamma, Vega and Theta shape path dependence and tail payoffs."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (option risk-adjusted value index points), baseline (At-the-money baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 114 − 100 = +14, 14.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] S&P 500 (SP500) (FRED) | checks definitions, conventions or institutional background for "Underlying & strike" and "Delta & Gamma"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10) (FRED) | checks institutional facts and measurement conventions behind "Delta & Gamma" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] BIS statistics (BIS) | checks evidence or measurement conventions linking "Implied volatility, Vega" to "Time decay, Theta"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Principles of Finance (OpenStax, Rice University) | offers alternative explanations, cross-case context or background for "Time decay, Theta"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] NBER Working Papers and History (NBER) | adds research background and further-reading leads on "Underlying & strike"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Option Greeks and Implied Volatility: Delta, Gamma, Vega and Time Decay", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-022-02"></div>

## Sources

1. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10> (accessed 2026-12-22)
3. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
4. Dahlquist, Julie; Knight, Rainford; Cooper, E. Bracy; et al.. *Principles of Finance*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/1-why-it-matters> (accessed 2026-12-22)
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
