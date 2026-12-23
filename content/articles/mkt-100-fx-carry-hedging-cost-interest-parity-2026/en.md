---
lang: en
title: "FX Carry, Hedging Costs and Deviations from Interest Parity"
slug: fx-carry-hedging-cost-interest-parity-2026
summary: "High-yielding currencies are not a free lunch: spot rates, forward points, volatility and tail risk jointly determine risk-adjusted carry returns."
---

## Definition

High-yielding currencies are not a free lunch: spot rates, forward points, volatility and tail risk jointly determine risk-adjusted carry returns. This article explains covered versus uncovered interest parity and why currency hedging matters especially for bond investors.

The analysis connects FX Carry, Hedging Cost and Interest Parity. Covered interest parity links forward points to the interest differential, so a hedged foreign-currency asset should earn close to the home risk-free rate; in practice transaction costs, capital controls and credit risk create deviations. [1][2]

## Intuition

When interest differentials are wide, borrowing in a low-yield currency to buy higher-yielding assets looks like easy money, which is the carry trade. Forward rates already embed the differential, so a fully hedged position earns only a small risk-free margin; unhedged, a sudden depreciation can wipe out years of carry. Leverage makes it worse, because volatility spikes and margin calls force positions to unwind.

## Formal expression

Writing the relation as a conditional function gives Carry risk = F(Rate differential, Forward points, Hedge cost; other conditions). Comparative statics depend on the marginal response at each link; the teaching scenarios in the worked example (High carry/Baseline/Fully hedged/Sharp depreciation: 84/72/90/46 risk-adjusted return index points) only illustrate this relation and are not measured data.

## Conditions

Capital controls, offshore markets and exchange-rate regimes break parity conditions; carry backtests are highly sample-dependent, and low-volatility periods should not turn interest income into a stable forecast.

Uncovered carry trades bear the risk of sudden currency reversals; returns look steady in low-volatility periods while the risk premium is released in crises, and funding currency, leverage and liquidity shape the strategy. [2][3]

## Worked example

High-yielding currencies do not offer free returns: covered interest parity links forward points to the interest differential. Counting only nominal carry without hedging scores 84 on a risk-adjusted return index, the baseline 72, full forward hedging brings returns closer to the risk-free rate and scores 90, and a sudden depreciation with thinner liquidity cuts an unhedged position to 46. Hedge costs and tail risk consume much of the carry.

| Scenario | Value (risk-adjusted return index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| High carry | 84 | +12 | 16.7% |
| Baseline | 72 | 0 | 0.0% |
| Fully hedged | 90 | +18 | 25.0% |
| Sharp depreciation | 46 | -26 | -36.1% |

Taking Baseline (72 risk-adjusted return index points) as the baseline, Fully hedged is 90: the difference is 90 − 72 = +18 (risk-adjusted return index points), or (+18 ÷ 72) × 100% = 25.0%; Sharp depreciation is 46, a difference of 46 − 72 = -26 (risk-adjusted return index points), or (-26 ÷ 72) × 100% = -36.1%. Evaluate carry through covered versus uncovered parity and include forward points, volatility and tail losses; bond investors must separate local-currency yield from unhedged currency risk.

The table for "FX Carry, Hedging Costs and Deviations from Interest Parity" recomputes teaching assumptions in risk-adjusted return index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common misreadings

Treating the interest differential as carry return, or ignoring rolling hedge costs and forward-point changes.

For bond investors holding foreign assets, FX moves often exceed coupon income; hedge ratio, rolling hedge cost and swap basis determine the final return, and neither full nor zero hedging is a default without argument. [4][5]

## Related

- Prerequisite: MKT-001 (Assets and Instruments); related reading: MKT-017 (FX Quotes and Trading Instruments); MKT-033 (FX Regimes, NDFs and Cross-Border Hedging).

## Figures

The three figures show the mechanism chain, scenario comparison and numeric review for "FX Carry, Hedging Costs and Deviations from Interest Parity"; figures 2 and 3 use one set of teaching assumptions in risk-adjusted return index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="mkt-100-en-1-title mkt-100-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-100-en-1-title">FX Carry, Hedging Costs and Deviations from Interest Parity Figure 1</title>
    <desc id="mkt-100-en-1-desc">Figure 1 shows the mechanism chain in &quot;FX Carry, Hedging Costs and Deviations from Interest Parity&quot;: Rate differential, Forward points, Hedge cost, Carry risk; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Rate</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">differential</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Forward</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">points</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Hedge cost</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Carry risk</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Rate → Forward → Hedge cost → Carry risk</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Rate differential&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-100-en-2-title mkt-100-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-100-en-2-title">FX Carry, Hedging Costs and Deviations from Interest Parity Figure 2</title>
    <desc id="mkt-100-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;FX Carry, Hedging Costs and Deviations from Interest Parity&quot;: High carry 84, Baseline 72, Fully hedged 90, Sharp depreciation 46, in risk-adjusted return index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">High carry</text>
    <rect x="180" y="68" width="159" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="345" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">84</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="136" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="322" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">72</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Fully hedged</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">90</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Sharp depreciation</text>
    <rect x="180" y="200" width="87" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="273" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">46</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (84 / 72 / 90 / 46). Unit: risk-adjusted return index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-100-en-3-title mkt-100-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-100-en-3-title">FX Carry, Hedging Costs and Deviations from Interest Parity Figure 3</title>
    <desc id="mkt-100-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;FX Carry, Hedging Costs and Deviations from Interest Parity&quot;: High carry 84, Baseline 72, Fully hedged 90, Sharp depreciation 46, baseline 72, in risk-adjusted return index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="76" width="56" height="144" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="69" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">84</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">High</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">carry</text>
    <rect x="145" y="109" width="56" height="111" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="102" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">72</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">90</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Fully</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">hedged</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">46</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Sharp</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">depreciation</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 72; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 72). Unit: risk-adjusted return index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Rate differential" to "Carry risk" as a conditional chain. If someone sees improvement in "Rate differential" and concludes that "Carry risk" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "High carry" with "Fully hedged": how do Forward points and Hedge cost change, and how do those changes push Carry risk to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Fully hedged).** The worked example gives High carry 84, Baseline 72, Fully hedged 90 and Sharp depreciation 46 (unit: risk-adjusted return index points). Compute the gap and percentage change of Fully hedged versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Sharp depreciation).** Compute the gap and ratio between Sharp depreciation 46 and High carry 84 (ratio to two decimals), then compute the percentage change of Sharp depreciation versus baseline 72 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "BIS statistics" (BIS). What kind of claim about "Rate differential" or "Forward points" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 84, 72, 90 and 46 (High carry, Baseline, Fully hedged, Sharp depreciation; unit: risk-adjusted return index points). What type of evidence are these numbers? If a report says the Sharp depreciation scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Evaluate carry through covered versus uncovered parity and include forward points, volatility and tail losses; bond investors must separate local-currency yield from unhedged currency risk." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes MKT-017 ("FX Quotes and Trading Instruments"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Forward points → Hedge cost" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Carry risk" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Evaluate carry through covered versus uncovered parity and include forward points, volatility and tail losses; bond investors must separate local-currency yield from unhedged currency risk." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Sharp depreciation (46 risk-adjusted return index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Rate differential" → "Forward points" → "Hedge cost" → "Carry risk"; unless "Forward points" or "Hedge cost" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "High carry", the combination of Forward points and Hedge cost leaves Carry risk at 84 (risk-adjusted return index points); under "Fully hedged" both improve and Carry risk reaches 90. The chain breaks if Forward points is offset by an external institutional or price shock, or if Hedge cost cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 90 − 72 = +18 (risk-adjusted return index points); percentage change (+18 ÷ 72) × 100% = 25.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 46 − 84 = -38 (risk-adjusted return index points); ratio 46 ÷ 84 ≈ 0.55; versus baseline (46 − 72) ÷ 72 × 100% = -36.1%. Sharp depreciation (46) is above the lowest High carry (84); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Rate differential" and "Forward points". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Hedge cost" to "Carry risk", and the teaching value 72 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 72. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in risk-adjusted return index points with Sharp depreciation set to 46, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Carry risk; (ii) the unit (risk-adjusted return index points) and baseline scenario (Baseline, baseline value 72); (iii) the four scenario labels and values (High carry, Baseline, Fully hedged, Sharp depreciation); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Rate differential" that moves both "Forward points" and "Carry risk", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Hedge cost". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Carry risk should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Forward points" and "Hedge cost" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the risk-adjusted return index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Forward points" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Hedge cost" are comparable; and (iii) whether the measurement convention and baseline (72) for risk-adjusted return index points are consistent. Conditional hypothesis: if these three conditions hold, then "Evaluate carry through covered versus uncovered parity and include forward points, volatility and tail losses; bond investors must separate local-currency yield from unhedged currency risk."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (risk-adjusted return index points), baseline (Baseline, baseline value 72) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 90 − 72 = +18, 25.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] BIS statistics (BIS) | checks definitions, conventions or institutional background for "Rate differential" and "Forward points"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] FRED economic data (FRED) | checks institutional facts and measurement conventions behind "Forward points" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] World Economic Outlook (WEO) Database: Assumptions and Data Conventions (International Monetary Fund) | checks evidence or measurement conventions linking "Hedge cost" to "Carry risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Daily Treasury Par Yield Curve Rates (U.S. Department of the Treasury) | offers alternative explanations, cross-case context or background for "Carry risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] What is money? (European Central Bank) | adds research background and further-reading leads on "Rate differential"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "FX Carry, Hedging Costs and Deviations from Interest Parity", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures.

<div data-photo="PH-MKT-019-01"></div>

## Sources

1. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-12-22)
3. International Monetary Fund. *World Economic Outlook (WEO) Database: Assumptions and Data Conventions*. International Monetary Fund. <https://www.imf.org/en/Publications/WEO/weo-database/assumptions-and-data-conventions> (accessed 2026-12-22)
4. U.S. Department of the Treasury. *Daily Treasury Par Yield Curve Rates*. U.S. Department of the Treasury. <https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve> (accessed 2026-12-22)
5. European Central Bank. *What is money?*. European Central Bank. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html> (accessed 2026-12-22)
