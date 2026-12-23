---
lang: en
title: "FX Options and the Volatility Smile: Strikes, Skew and Tail Risk"
slug: fx-options-volatility-smile-2026
summary: "Explain FX option pricing, the implied-volatility smile and risk reversals, and how skew reflects tail risk and sentiment."
---

## Definition

FX options give the buyer the right to buy or sell currency at a set rate on expiry, priced from spot, strike, volatility, interest differentials and time to maturity. Implied volatility reflects expected future volatility, but markets do not use one number: implied vols across strikes and maturities form smiles or skews.

The volatility smile means deep out-of-the-money and in-the-money options have higher implied volatility than at-the-money, reflecting tail moves more likely than lognormal assumptions; the risk reversal (difference between call and put implied vols) prices directional tail risk and often tracks capital flows, intervention expectations and safe-haven demand. [1][2]

## Intuition

Think of FX options as insurance on exchange rates: at-the-money cover pays for normal volatility, deep out-of-the-money cover pays for black swans; when markets fear sudden depreciation in one direction, insurance on that side becomes more expensive, creating skew. [2][3]

## Formal expression

Option prices are sensitive to volatility, rate differentials and time; Greeks (delta, gamma, vega, theta) describe exposures, and dealer hedging can move spot. Implied volatility is not a forecast but a market price under liquidity, supply-demand and risk appetite; in crises bid-ask spreads widen and quotes can distort. [3][4]

Mapped onto this article's chain, the relation runs "Spot exchange rate → Strike & exercise probability → Implied volatility → Skew & tail risk". The teaching example takes "Baseline smile" as the reference point and lists four scenarios (Near-the-money, Baseline smile, Haven demand for puts, Risk reversal inversion: 86/100/108/68 implied-volatility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Spot exchange rate → Strike & exercise probability → Implied volatility → Skew & tail risk". The teaching example takes "Baseline smile" as the reference point and lists four scenarios (Near-the-money, Baseline smile, Haven demand for puts, Risk reversal inversion: 86/100/108/68 implied-volatility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Spot exchange rate → Strike & exercise probability → Implied volatility → Skew & tail risk". The teaching example takes "Baseline smile" as the reference point and lists four scenarios (Near-the-money, Baseline smile, Haven demand for puts, Risk reversal inversion: 86/100/108/68 implied-volatility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Spot exchange rate → Strike & exercise probability → Implied volatility → Skew & tail risk". The teaching example takes "Baseline smile" as the reference point and lists four scenarios (Near-the-money, Baseline smile, Haven demand for puts, Risk reversal inversion: 86/100/108/68 implied-volatility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Spot exchange rate → Strike & exercise probability → Implied volatility → Skew & tail risk". The teaching example takes "Baseline smile" as the reference point and lists four scenarios (Near-the-money, Baseline smile, Haven demand for puts, Risk reversal inversion: 86/100/108/68 implied-volatility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Spot exchange rate → Strike & exercise probability → Implied volatility → Skew & tail risk". The teaching example takes "Baseline smile" as the reference point and lists four scenarios (Near-the-money, Baseline smile, Haven demand for puts, Risk reversal inversion: 86/100/108/68 implied-volatility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Spot exchange rate → Strike & exercise probability → Implied volatility → Skew & tail risk". The teaching example takes "Baseline smile" as the reference point and lists four scenarios (Near-the-money, Baseline smile, Haven demand for puts, Risk reversal inversion: 86/100/108/68 implied-volatility index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Common mistakes are treating implied volatility as an unbiased forecast of realised volatility or assuming option prices depend only on history. Read options with risk reversals, forward points, liquidity and event calendars, distinguishing hedging demand from speculative positioning. [4][5]

## Worked example

Suppose the exchange rate is 1 and at-the-money implied volatility is 8%. If investors hedge against a sharp currency drop, demand for out-of-the-money puts lifts low-strike implied volatility to 10%, creating skew; looking only at at-the-money volatility understates tail depreciation risk.

| Scenario | Value (implied-volatility index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Near-the-money | 86 | -14 | -14.0% |
| Baseline smile | 100 | 0 | 0.0% |
| Haven demand for puts | 108 | +8 | 8.0% |
| Risk reversal inversion | 68 | -32 | -32.0% |

Taking Baseline smile (100 implied-volatility index points) as the baseline, Haven demand for puts is 108: the difference is 108 − 100 = +8 (implied-volatility index points), or (+8 ÷ 100) × 100% = 8.0%; Risk reversal inversion is 68, a difference of 68 − 100 = -32 (implied-volatility index points), or (-32 ÷ 100) × 100% = -32.0%. The volatility smile and skew price tail risk across strikes; FX options cannot be summarised by one at-the-money volatility and should be read with risk reversals and hedging cost.

The table for "FX Options and the Volatility Smile: Strikes, Skew and Tail Risk" recomputes teaching assumptions in implied-volatility index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "FX Options", "Volatility Smile" and "Risk Reversal", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: FIN-001 (Functions of Money); related reading: MKT-017 (FX Quotes and Trading Instruments); MKT-033 (FX Regimes, NDFs and Cross-Border Hedging).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "FX Options and the Volatility Smile: Strikes, Skew and Tail Risk"; figures 2 and 3 use one set of teaching assumptions in implied-volatility index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="mkt-081-en-1-title mkt-081-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-081-en-1-title">FX Options and the Volatility Smile: Strikes, Skew and Tail Risk Figure 1</title>
    <desc id="mkt-081-en-1-desc">Figure 1 shows the mechanism chain in &quot;FX Options and the Volatility Smile: Strikes, Skew and Tail Risk&quot;: Spot exchange rate, Strike &amp; exercise probability, Implied volatility, Skew &amp; tail risk; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Spot exchange</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">rate</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Strike &amp;</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">exercise</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Implied</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">volatility</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Skew &amp; tail</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">risk</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Spot exchange → Strike &amp; → Implied → Skew &amp; tail</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Spot exchange rate&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-081-en-2-title mkt-081-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-081-en-2-title">FX Options and the Volatility Smile: Strikes, Skew and Tail Risk Figure 2</title>
    <desc id="mkt-081-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;FX Options and the Volatility Smile: Strikes, Skew and Tail Risk&quot;: Near-the-money 86, Baseline smile 100, Haven demand for puts 108, Risk reversal inversion 68, in implied-volatility index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Near-the-money</text>
    <rect x="180" y="68" width="135" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="321" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">86</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline smile</text>
    <rect x="180" y="112" width="157" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="343" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Haven demand for</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">108</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Risk reversal</text>
    <rect x="180" y="200" width="107" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="293" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">68</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (86 / 100 / 108 / 68). Unit: implied-volatility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-081-en-3-title mkt-081-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-081-en-3-title">FX Options and the Volatility Smile: Strikes, Skew and Tail Risk Figure 3</title>
    <desc id="mkt-081-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;FX Options and the Volatility Smile: Strikes, Skew and Tail Risk&quot;: Near-the-money 86, Baseline smile 100, Haven demand for puts 108, Risk reversal inversion 68, baseline 100, in implied-volatility index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="126" width="56" height="94" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="119" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">86</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Near-the-</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">money</text>
    <rect x="145" y="84" width="56" height="136" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="77" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">smile</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">108</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Haven</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">demand</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Risk</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">reversal</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: implied-volatility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-081-en-4-title mkt-081-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-081-en-4-title">FX Options and the Volatility Smile: Strikes, Skew and Tail Risk Figure 4</title>
    <desc id="mkt-081-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;FX Options and the Volatility Smile: Strikes, Skew and Tail Risk&quot; in two columns: the left covers &quot;Spot exchange rate&quot;, &quot;Strike &amp; exercise probability&quot;, &quot;Implied volatility&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Spot exchange rate&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Strike &amp;</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">exercise probability&quot; to</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. The volatility smile and</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">skew price tail risk across</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Skew &amp; tail risk&quot; changes</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Strike &amp; exercise</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Spot exchange rate&quot; → &quot;Skew &amp; tail risk&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Spot exchange rate" to "Skew & tail risk" as a conditional chain. If someone sees improvement in "Spot exchange rate" and concludes that "Skew & tail risk" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Near-the-money" with "Haven demand for puts": how do Strike & exercise probability and Implied volatility change, and how do those changes push Skew & tail risk to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Haven demand for puts).** The worked example gives Near-the-money 86, Baseline smile 100, Haven demand for puts 108 and Risk reversal inversion 68 (unit: implied-volatility index points). Compute the gap and percentage change of Haven demand for puts versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Risk reversal inversion).** Compute the gap and ratio between Risk reversal inversion 68 and Near-the-money 86 (ratio to two decimals), then compute the percentage change of Risk reversal inversion versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "BIS statistics" (BIS). What kind of claim about "Spot exchange rate" or "Strike & exercise probability" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 86, 100, 108 and 68 (Near-the-money, Baseline smile, Haven demand for puts, Risk reversal inversion; unit: implied-volatility index points). What type of evidence are these numbers? If a report says the Risk reversal inversion scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "The volatility smile and skew price tail risk across strikes; FX options cannot be summarised by one at-the-money volatility and should be read with risk reversals and hedging cost." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes MKT-017 ("FX Quotes and Trading Instruments"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Strike & exercise probability → Implied volatility" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Skew & tail risk" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "The volatility smile and skew price tail risk across strikes; FX options cannot be summarised by one at-the-money volatility and should be read with risk reversals and hedging cost." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Risk reversal inversion (68 implied-volatility index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Spot exchange rate" → "Strike & exercise probability" → "Implied volatility" → "Skew & tail risk"; unless "Strike & exercise probability" or "Implied volatility" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Near-the-money", the combination of Strike & exercise probability and Implied volatility leaves Skew & tail risk at 86 (implied-volatility index points); under "Haven demand for puts" both improve and Skew & tail risk reaches 108. The chain breaks if Strike & exercise probability is offset by an external institutional or price shock, or if Implied volatility cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 108 − 100 = +8 (implied-volatility index points); percentage change (+8 ÷ 100) × 100% = 8.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 68 − 86 = -18 (implied-volatility index points); ratio 68 ÷ 86 ≈ 0.79; versus baseline (68 − 100) ÷ 100 × 100% = -32.0%. Risk reversal inversion (68) is above the lowest Near-the-money (86); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Spot exchange rate" and "Strike & exercise probability". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Implied volatility" to "Skew & tail risk", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in implied-volatility index points with Risk reversal inversion set to 68, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Skew & tail risk; (ii) the unit (implied-volatility index points) and baseline scenario (Baseline smile, baseline value 100); (iii) the four scenario labels and values (Near-the-money, Baseline smile, Haven demand for puts, Risk reversal inversion); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Spot exchange rate" that moves both "Strike & exercise probability" and "Skew & tail risk", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Implied volatility". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Skew & tail risk should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Strike & exercise probability" and "Implied volatility" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the implied-volatility index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Strike & exercise probability" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Implied volatility" are comparable; and (iii) whether the measurement convention and baseline (100) for implied-volatility index points are consistent. Conditional hypothesis: if these three conditions hold, then "The volatility smile and skew price tail risk across strikes; FX options cannot be summarised by one at-the-money volatility and should be read with risk reversals and hedging cost."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (implied-volatility index points), baseline (Baseline smile, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 108 − 100 = +8, 8.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] BIS statistics (BIS) | checks definitions, conventions or institutional background for "Spot exchange rate" and "Strike & exercise probability"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] About the IMF (IMF) | checks institutional facts and measurement conventions behind "Strike & exercise probability" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10) (FRED) | checks evidence or measurement conventions linking "Implied volatility" to "Skew & tail risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] European Central Bank (ECB) | offers alternative explanations, cross-case context or background for "Skew & tail risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] World Bank Open Data (World Bank) | adds research background and further-reading leads on "Spot exchange rate"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "FX Options and the Volatility Smile: Strikes, Skew and Tail Risk", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-020-02"></div>

## Sources

1. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
2. International Monetary Fund. *About the IMF*. IMF. <https://www.imf.org/en/About> (accessed 2026-12-22)
3. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10> (accessed 2026-12-22)
4. European Central Bank. *European Central Bank*. ECB. <https://www.ecb.europa.eu/home/html/index.en.html> (accessed 2026-12-22)
5. World Bank. *World Bank Open Data*. World Bank. <https://data.worldbank.org/> (accessed 2026-12-22)
