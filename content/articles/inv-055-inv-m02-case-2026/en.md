---
lang: en
title: "Return, Risk and Cost Trade-offs: Case Study on \"Holding Period and Compound Returns\" and \"Real Purchasing Power\""
slug: inv-m02-case-2026
summary: "Centred on holding-period return, compounding and real purchasing power, this case shows how fees, taxes and inflation change real returns across horizons."
---

## Definition

Holding-period return sums price change and reinvested income over the period; annualisation must match the horizon, so a 20% two-year gain is not 20% a year. Real return subtracts inflation, and after fees and taxes the remainder is the purchasing power an investor can spend. [1][2]

## Intuition

With 10% nominal return, 4% inflation, a 1.5% fee and 2% tax, real take-home may be only about 2%. Small fee gaps look trivial in one year, but over 20 years compounding makes a 0.5 percentage point difference costly, while high turnover accelerates taxes and trading costs. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Prices and income → Holding-period total return → Fees, taxes and inflation → After-tax real purchasing power. Across the four teaching scenarios (High fees and turnover, Baseline portfolio, Low-cost index, Inflation shock), After-tax real purchasing power takes 68 / 100 / 116 / 62 (real purchasing-power index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

Holding-period and annualised returns fit comparable cash-flow and reinvestment assumptions. With large deposits or withdrawals, irregular distributions, tax-deferred accounts or volatile inflation, simple annualisation misleads and money-weighted after-tax real cash flows are better. [3][4]

## Worked example

Suppose a portfolio earns 8% nominal a year with 3% inflation and 1.2% total fees, leaving roughly 3.5% real after tax; a 0.2% index fund adds about 1 percentage point under the same conditions. If inflation rises to 6%, the unchanged nominal return turns real return negative and cash or long fixed-rate bonds lose purchasing power. [4][5]

| Scenario | Value (real purchasing-power index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| High fees and turnover | 68 | -32 | -32.0% |
| Baseline portfolio | 100 | 0 | 0.0% |
| Low-cost index | 116 | +16 | 16.0% |
| Inflation shock | 62 | -38 | -38.0% |

Taking Baseline portfolio (100 real purchasing-power index points) as the baseline, Low-cost index is 116: the difference is 116 − 100 = +16 (real purchasing-power index points), or (+16 ÷ 100) × 100% = 16.0%; Inflation shock is 62, a difference of 62 − 100 = -38 (real purchasing-power index points), or (-38 ÷ 100) × 100% = -38.0%. Compare investments on after-tax real purchasing power rather than nominal return; fees, turnover and inflation are the most controllable and most easily overlooked variables in long-run compounding.

The table for "Return, Risk and Cost Trade-offs: Case Study on "Holding Period and Compound Returns" and "Real Purchasing Power"" recomputes teaching assumptions in real purchasing-power index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

A common misreading mixes cumulative and annualised returns or looks only at pre-tax nominal returns. A 21% two-year gain compounds to roughly 10% a year, not 10.5%, and the same nominal rate can be negative in real terms under high inflation or taxes; coupon is not the total return to maturity. [1][5]

## Related

- Prerequisite: INV-002 (Return, Risk and Cost Trade-offs); related reading: INV-002 (Return, Risk and Cost Trade-offs); INV-003 (Real Returns and Purchasing Power).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Return, Risk and Cost Trade-offs: Case Study on "Holding Period and Compound Returns" and "Real Purchasing Power""; figures 2 and 3 use one set of teaching assumptions in real purchasing-power index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="inv-055-en-1-title inv-055-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-055-en-1-title">Return, Risk and Cost Trade-offs: Case Study on &quot;Holding Period and Compound Returns&quot; and &quot;Real Purchasing Power&quot; Figure 1</title>
    <desc id="inv-055-en-1-desc">Figure 1 shows the mechanism chain in &quot;Return, Risk and Cost Trade-offs: Case Study on &quot;Holding Period and Compound Returns&quot; and &quot;Real Purchasing Power&quot;&quot;: Prices and income, Holding-period total return, Fees, taxes and inflation, After-tax real purchasing power; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Prices and</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">income</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Holding-period</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">total return</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Fees, taxes</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and inflation</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">After-tax</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">real</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Prices and → Holding-period → Fees, taxes → After-tax</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Prices and income&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-055-en-2-title inv-055-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-055-en-2-title">Return, Risk and Cost Trade-offs: Case Study on &quot;Holding Period and Compound Returns&quot; and &quot;Real Purchasing Power&quot; Figure 2</title>
    <desc id="inv-055-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Return, Risk and Cost Trade-offs: Case Study on &quot;Holding Period and Compound Returns&quot; and &quot;Real Purchasing Power&quot;&quot;: High fees and turnover 68, Baseline portfolio 100, Low-cost index 116, Inflation shock 62, in real purchasing-power index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">High fees and</text>
    <rect x="180" y="68" width="100" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="286" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">68</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline portfolio</text>
    <rect x="180" y="112" width="147" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="333" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Low-cost index</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">116</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Inflation shock</text>
    <rect x="180" y="200" width="91" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="277" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (68 / 100 / 116 / 62). Unit: real purchasing-power index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-055-en-3-title inv-055-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-055-en-3-title">Return, Risk and Cost Trade-offs: Case Study on &quot;Holding Period and Compound Returns&quot; and &quot;Real Purchasing Power&quot; Figure 3</title>
    <desc id="inv-055-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Return, Risk and Cost Trade-offs: Case Study on &quot;Holding Period and Compound Returns&quot; and &quot;Real Purchasing Power&quot;&quot;: High fees and turnover 68, Baseline portfolio 100, Low-cost index 116, Inflation shock 62, baseline 100, in real purchasing-power index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="167" width="56" height="53" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="160" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">High fees</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">and</text>
    <rect x="145" y="96" width="56" height="124" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="89" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">portfolio</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">116</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Low-cost</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">index</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Inflation</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">shock</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: real purchasing-power index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-055-en-4-title inv-055-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-055-en-4-title">Return, Risk and Cost Trade-offs: Case Study on &quot;Holding Period and Compound Returns&quot; and &quot;Real Purchasing Power&quot; Figure 4</title>
    <desc id="inv-055-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Return, Risk and Cost Trade-offs: Case Study on &quot;Holding Period and Compound Returns&quot; and &quot;Real Purchasing Power&quot;&quot; in two columns: the left covers &quot;Prices and income&quot;, &quot;Holding-period total return&quot;, &quot;Fees, taxes and inflation&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Prices and income&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">&quot;Holding-period total return&quot;</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Compare investments on</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">after-tax real purchasing</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;After-tax real purchasing</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Holding-period total return&quot;,</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Prices and income&quot; → &quot;After-tax real purchasing power&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Prices and income" to "After-tax real purchasing power" as a conditional chain. If someone sees improvement in "Prices and income" and concludes that "After-tax real purchasing power" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "High fees and turnover" with "Low-cost index": how do Holding-period total return and Fees, taxes and inflation change, and how do those changes push After-tax real purchasing power to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Low-cost index).** The worked example gives High fees and turnover 68, Baseline portfolio 100, Low-cost index 116 and Inflation shock 62 (unit: real purchasing-power index points). Compute the gap and percentage change of Low-cost index versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Inflation shock).** Compute the gap and ratio between Inflation shock 62 and High fees and turnover 68 (ratio to two decimals), then compute the percentage change of Inflation shock versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Beginners' Guide to Asset Allocation, Diversification, and Rebalancing" (U.S. Securities and Exchange Commission). What kind of claim about "Prices and income" or "Holding-period total return" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 68, 100, 116 and 62 (High fees and turnover, Baseline portfolio, Low-cost index, Inflation shock; unit: real purchasing-power index points). What type of evidence are these numbers? If a report says the Inflation shock scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Compare investments on after-tax real purchasing power rather than nominal return; fees, turnover and inflation are the most controllable and most easily overlooked variables in long-run compounding." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes INV-002 ("Return, Risk and Cost Trade-offs"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Holding-period total return → Fees, taxes and inflation" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "After-tax real purchasing power" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Compare investments on after-tax real purchasing power rather than nominal return; fees, turnover and inflation are the most controllable and most easily overlooked variables in long-run compounding." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Inflation shock (62 real purchasing-power index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show High fees and turnover, Baseline portfolio, Low-cost index and Inflation shock at 68 / 100 / 116 / 62 (real purchasing-power index points). If a report cites only Low-cost index (116) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "After-tax real purchasing power", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Prices and income → Holding-period total return → Fees, taxes and inflation → After-tax real purchasing power" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Prices and income" → "Holding-period total return" → "Fees, taxes and inflation" → "After-tax real purchasing power"; unless "Holding-period total return" or "Fees, taxes and inflation" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "High fees and turnover", the combination of Holding-period total return and Fees, taxes and inflation leaves After-tax real purchasing power at 68 (real purchasing-power index points); under "Low-cost index" both improve and After-tax real purchasing power reaches 116. The chain breaks if Holding-period total return is offset by an external institutional or price shock, or if Fees, taxes and inflation cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 116 − 100 = +16 (real purchasing-power index points); percentage change (+16 ÷ 100) × 100% = 16.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 62 − 68 = -6 (real purchasing-power index points); ratio 62 ÷ 68 ≈ 0.91; versus baseline (62 − 100) ÷ 100 × 100% = -38.0%. Inflation shock (62) is above the lowest High fees and turnover (68); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Prices and income" and "Holding-period total return". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Fees, taxes and inflation" to "After-tax real purchasing power", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in real purchasing-power index points with Inflation shock set to 62, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of After-tax real purchasing power; (ii) the unit (real purchasing-power index points) and baseline scenario (Baseline portfolio, baseline value 100); (iii) the four scenario labels and values (High fees and turnover, Baseline portfolio, Low-cost index, Inflation shock); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Prices and income" that moves both "Holding-period total return" and "After-tax real purchasing power", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Fees, taxes and inflation". Testable implications: after controlling for the external shock or using a consistent definition, the difference in After-tax real purchasing power should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Holding-period total return" and "Fees, taxes and inflation" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the real purchasing-power index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Holding-period total return" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Fees, taxes and inflation" are comparable; and (iii) whether the measurement convention and baseline (100) for real purchasing-power index points are consistent. Conditional hypothesis: if these three conditions hold, then "Compare investments on after-tax real purchasing power rather than nominal return; fees, turnover and inflation are the most controllable and most easily overlooked variables in long-run compounding."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (real purchasing-power index points), baseline (Baseline portfolio, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 116 − 100 = +16, 16.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline Baseline portfolio (100) and the other scenarios High fees and turnover and Inflation shock. Accurate version: under teaching assumptions in real purchasing-power index points, Low-cost index is 116, used to show the "Holding-period total return → Fees, taxes and inflation" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on Fees, taxes and inflation and After-tax real purchasing power rules out the misreading that a change in "Prices and income" alone implies the outcome. Second, comparative or counterfactual evidence where "Holding-period total return" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "Baseline portfolio" as the baseline, observe (1) a change indicator for "Prices and income"; (2) intermediate indicators for "Holding-period total return" and "Fees, taxes and inflation"; and (3) an outcome indicator for "After-tax real purchasing power" measured in real purchasing-power index points or a compatible convention. Boundary: Compare investments on after-tax real purchasing power rather than nominal return; fees, turnover and inflation are the most controllable and most easily overlooked variables in long-run compounding.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Beginners' Guide to Asset Allocation, Diversification, and Rebalancing (U.S. Securities and Exchange Commission) | checks definitions, conventions or institutional background for "Prices and income" and "Holding-period total return"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Principles of Finance 2e, 15.1 Risk and Return to an Individual Asset (OpenStax) | checks institutional facts and measurement conventions behind "Holding-period total return" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Principles of Finance 2e, 12.4 Historical Picture of Returns to Stocks (OpenStax) | checks evidence or measurement conventions linking "Fees, taxes and inflation" to "After-tax real purchasing power"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Investor.gov (SEC) | offers alternative explanations, cross-case context or background for "After-tax real purchasing power"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Refresher readings (CFA Institute) | adds research background and further-reading leads on "Prices and income"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] FINRA investor education (FINRA) | checks definitions, conventions or institutional background for "Prices and income" and "Holding-period total return"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] Treasury Inflation-Protected Securities (TIPS) (TreasuryDirect) | checks institutional facts and measurement conventions behind "Holding-period total return" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] Measuring inflation and consumer prices (European Central Bank) | checks evidence or measurement conventions linking "Fees, taxes and inflation" to "After-tax real purchasing power"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] Exports of goods and services (BoP, current US$) — World Development Indicators (World Bank) | offers alternative explanations, cross-case context or background for "After-tax real purchasing power"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] International aid disbursed to total education, Japan's MoFA to Afghanistan (USD million) — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Prices and income"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] International aid disbursed to total education, Netherlands to Burkina Faso (USD million) — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Prices and income" and "Holding-period total return"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] International aid disbursed to total education, KfW to Côte d'Ivoire (USD million) — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Holding-period total return" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [13] International aid disbursed to total education, UNICEF to Cameroun (USD million) — World Bank Open Data indicator (World Bank) | checks evidence or measurement conventions linking "Fees, taxes and inflation" to "After-tax real purchasing power"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Return, Risk and Cost Trade-offs: Case Study on "Holding Period and Compound Returns" and "Real Purchasing Power"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-INV-002-01"></div>

## Sources

1. U.S. Securities and Exchange Commission. *Beginners' Guide to Asset Allocation, Diversification, and Rebalancing*. U.S. Securities and Exchange Commission. <https://www.sec.gov/investor/pubs/assetallocation.htm> (accessed: 2026-10-30)
2. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 15.1 Risk and Return to an Individual Asset*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/15-1-risk-and-return-to-an-individual-asset> (accessed: 2026-10-30)
3. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 12.4 Historical Picture of Returns to Stocks*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/12-4-historical-picture-of-returns-to-stocks> (accessed: 2026-11-03)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed: 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed: 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed: 2026-11-25)
7. U.S. Department of the Treasury. *Treasury Inflation-Protected Securities (TIPS)*. TreasuryDirect. <https://www.treasurydirect.gov/marketable-securities/tips/> (accessed: 2026-11-24)
8. European Central Bank. *Measuring inflation and consumer prices*. European Central Bank. <https://www.ecb.europa.eu/stats/macroeconomic_and_sectoral/hicp/html/index.en.html> (accessed: 2026-10-30)
9. World Bank. *Exports of goods and services (BoP, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/BX.GSR.GNFS.CD> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, Japan's MoFA to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_AFG.TOTA.AID.JPN> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, Netherlands to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_BFA.TOTA.AID.NLD> (accessed 2026-12-19)
12. World Bank. *International aid disbursed to total education, KfW to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_CIV.TOTA.AID.KFW> (accessed 2026-12-19)
13. World Bank. *International aid disbursed to total education, UNICEF to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_CMR.TOTA.AID.UNICEF> (accessed 2026-12-19)
