---
lang: en
title: "Execution Costs and Implementation Shortfall: Spreads, Market Impact and Timing"
slug: implementation-shortfall-execution-2026
summary: "Decompose bid-ask spreads, commissions, market impact, delay and opportunity costs, and explain implementation shortfall and algorithmic trade-offs."
---

## Definition

Implementation shortfall is the gap between the portfolio value at decision price and after execution, including bid-ask spreads, commissions and taxes, market impact, delay costs and opportunity cost of unfilled orders. It measures true cost from idea to trade better than commissions alone.

Execution involves trade-offs: market orders fill fast but have high impact; limit orders cost less but may not fill; algorithms (TWAP, VWAP, POV, implementation-shortfall) slice by time, volume or risk. Illiquid assets have high impact; large orders may split or use dark pools, which bring information leakage and counterparty risk. [1][2]

## Intuition

Think of trading as moving furniture through a door: if the door is narrow (illiquid), forcing it scratches the furniture (impact); moving slowly (time-weighted) reduces damage but may let someone else buy first (delay/opportunity cost); compare which cost is larger. [2][3]

## Formal expression

Evaluate trading quality against a benchmark: arrival price, VWAP, close or decision price; benchmarks suit different strategies. Costs rise nonlinearly with order size; small orders can execute simply, large orders need pre-trade analysis, liquidity probing and scheduling; algorithms also carry technology and market-impact risks. [3][4]

Mapped onto this article's chain, the relation runs "Order size → Bid-ask spread and market impact → Execution path → Implementation shortfall". The teaching example takes "VWAP baseline" as the reference point and lists four scenarios (Small order, low impact, VWAP baseline, Sliced algorithmic execution, Urgent execution: 62/100/112/48 execution-efficiency index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Order size → Bid-ask spread and market impact → Execution path → Implementation shortfall". The teaching example takes "VWAP baseline" as the reference point and lists four scenarios (Small order, low impact, VWAP baseline, Sliced algorithmic execution, Urgent execution: 62/100/112/48 execution-efficiency index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Order size → Bid-ask spread and market impact → Execution path → Implementation shortfall". The teaching example takes "VWAP baseline" as the reference point and lists four scenarios (Small order, low impact, VWAP baseline, Sliced algorithmic execution, Urgent execution: 62/100/112/48 execution-efficiency index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Order size → Bid-ask spread and market impact → Execution path → Implementation shortfall". The teaching example takes "VWAP baseline" as the reference point and lists four scenarios (Small order, low impact, VWAP baseline, Sliced algorithmic execution, Urgent execution: 62/100/112/48 execution-efficiency index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Order size → Bid-ask spread and market impact → Execution path → Implementation shortfall". The teaching example takes "VWAP baseline" as the reference point and lists four scenarios (Small order, low impact, VWAP baseline, Sliced algorithmic execution, Urgent execution: 62/100/112/48 execution-efficiency index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Order size → Bid-ask spread and market impact → Execution path → Implementation shortfall". The teaching example takes "VWAP baseline" as the reference point and lists four scenarios (Small order, low impact, VWAP baseline, Sliced algorithmic execution, Urgent execution: 62/100/112/48 execution-efficiency index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Order size → Bid-ask spread and market impact → Execution path → Implementation shortfall". The teaching example takes "VWAP baseline" as the reference point and lists four scenarios (Small order, low impact, VWAP baseline, Sliced algorithmic execution, Urgent execution: 62/100/112/48 execution-efficiency index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Common mistakes are treating commissions as the whole cost while ignoring spreads and impact, or trading frequently to chase low commissions and raising total costs and taxes. Long-term investors should cut unnecessary turnover and balance cost against opportunity risk. [4][5]

## Worked example

Suppose a fund must buy 5 million shares against average daily volume of 20 million, or 25% of a day's trading. A single market order pushes the price up and incurs large impact; spreading execution over 3 days with a VWAP schedule reduces impact but carries price drift, while urgent chasing raises slippage and opportunity cost.

| Scenario | Value (execution-efficiency index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Small order, low impact | 62 | -38 | -38.0% |
| VWAP baseline | 100 | 0 | 0.0% |
| Sliced algorithmic execution | 112 | +12 | 12.0% |
| Urgent execution | 48 | -52 | -52.0% |

Taking VWAP baseline (100 execution-efficiency index points) as the baseline, Sliced algorithmic execution is 112: the difference is 112 − 100 = +12 (execution-efficiency index points), or (+12 ÷ 100) × 100% = 12.0%; Urgent execution is 48, a difference of 48 − 100 = -52 (execution-efficiency index points), or (-52 ÷ 100) × 100% = -52.0%. Execution cost is not commission alone but the sum of spread, market impact, timing risk and opportunity cost; large orders need pre-trade capacity analysis and algorithms matched to liquidity.

The table for "Execution Costs and Implementation Shortfall: Spreads, Market Impact and Timing" recomputes teaching assumptions in execution-efficiency index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Implementation Shortfall", "Market Impact" and "Execution Risk", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: INV-001 (Writing Investment Goals and Constraints); related reading: INV-022 (Trade Execution and Slippage); INV-027 (Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Execution Costs and Implementation Shortfall: Spreads, Market Impact and Timing"; figures 2 and 3 use one set of teaching assumptions in execution-efficiency index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="inv-072-en-1-title inv-072-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-072-en-1-title">Execution Costs and Implementation Shortfall: Spreads, Market Impact and Timing Figure 1</title>
    <desc id="inv-072-en-1-desc">Figure 1 shows the mechanism chain in &quot;Execution Costs and Implementation Shortfall: Spreads, Market Impact and Timing&quot;: Order size, Bid-ask spread and market impact, Execution path, Implementation shortfall; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Order size</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Bid-ask</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">spread and</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Execution</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">path</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Implementation</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">shortfall</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Order size → Bid-ask → Execution → Implementation</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Order size&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-072-en-2-title inv-072-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-072-en-2-title">Execution Costs and Implementation Shortfall: Spreads, Market Impact and Timing Figure 2</title>
    <desc id="inv-072-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Execution Costs and Implementation Shortfall: Spreads, Market Impact and Timing&quot;: Small order, low impact 62, VWAP baseline 100, Sliced algorithmic execution 112, Urgent execution 48, in execution-efficiency index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Small order, low</text>
    <rect x="180" y="68" width="94" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="280" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">VWAP baseline</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Sliced algorithmic</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Urgent execution</text>
    <rect x="180" y="200" width="73" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="259" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (62 / 100 / 112 / 48). Unit: execution-efficiency index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-072-en-3-title inv-072-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-072-en-3-title">Execution Costs and Implementation Shortfall: Spreads, Market Impact and Timing Figure 3</title>
    <desc id="inv-072-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Execution Costs and Implementation Shortfall: Spreads, Market Impact and Timing&quot;: Small order, low impact 62, VWAP baseline 100, Sliced algorithmic execution 112, Urgent execution 48, baseline 100, in execution-efficiency index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="154" width="56" height="66" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="147" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Small</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">order,</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">VWAP</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Sliced</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">algorithmic</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Urgent</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">execution</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: execution-efficiency index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-072-en-4-title inv-072-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-072-en-4-title">Execution Costs and Implementation Shortfall: Spreads, Market Impact and Timing Figure 4</title>
    <desc id="inv-072-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Execution Costs and Implementation Shortfall: Spreads, Market Impact and Timing&quot; in two columns: the left covers &quot;Order size&quot;, &quot;Bid-ask spread and market impact&quot;, &quot;Execution path&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Order size&quot; is observable</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">and consistently measured</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Bid-ask</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">spread and market impact&quot; to</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Execution cost is not</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">commission alone but the sum</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Implementation shortfall&quot;</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Bid-ask spread and market</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Order size&quot; → &quot;Implementation shortfall&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Order size" to "Implementation shortfall" as a conditional chain. If someone sees improvement in "Order size" and concludes that "Implementation shortfall" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Small order, low impact" with "Sliced algorithmic execution": how do Bid-ask spread and market impact and Execution path change, and how do those changes push Implementation shortfall to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Sliced algorithmic execution).** The worked example gives Small order, low impact 62, VWAP baseline 100, Sliced algorithmic execution 112 and Urgent execution 48 (unit: execution-efficiency index points). Compute the gap and percentage change of Sliced algorithmic execution versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Urgent execution).** Compute the gap and ratio between Urgent execution 48 and Small order, low impact 62 (ratio to two decimals), then compute the percentage change of Urgent execution versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "EDGAR Full-Text Search" (SEC). What kind of claim about "Order size" or "Bid-ask spread and market impact" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 62, 100, 112 and 48 (Small order, low impact, VWAP baseline, Sliced algorithmic execution, Urgent execution; unit: execution-efficiency index points). What type of evidence are these numbers? If a report says the Urgent execution scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Execution cost is not commission alone but the sum of spread, market impact, timing risk and opportunity cost; large orders need pre-trade capacity analysis and algorithms matched to liquidity." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes INV-022 ("Trade Execution and Slippage"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Bid-ask spread and market impact → Execution path" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Implementation shortfall" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Execution cost is not commission alone but the sum of spread, market impact, timing risk and opportunity cost; large orders need pre-trade capacity analysis and algorithms matched to liquidity." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Urgent execution (48 execution-efficiency index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Order size" → "Bid-ask spread and market impact" → "Execution path" → "Implementation shortfall"; unless "Bid-ask spread and market impact" or "Execution path" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Small order, low impact", the combination of Bid-ask spread and market impact and Execution path leaves Implementation shortfall at 62 (execution-efficiency index points); under "Sliced algorithmic execution" both improve and Implementation shortfall reaches 112. The chain breaks if Bid-ask spread and market impact is offset by an external institutional or price shock, or if Execution path cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (execution-efficiency index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 62 = -14 (execution-efficiency index points); ratio 48 ÷ 62 ≈ 0.77; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Urgent execution (48) is above the lowest Small order, low impact (62); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Order size" and "Bid-ask spread and market impact". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Execution path" to "Implementation shortfall", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in execution-efficiency index points with Urgent execution set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Implementation shortfall; (ii) the unit (execution-efficiency index points) and baseline scenario (VWAP baseline, baseline value 100); (iii) the four scenario labels and values (Small order, low impact, VWAP baseline, Sliced algorithmic execution, Urgent execution); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Order size" that moves both "Bid-ask spread and market impact" and "Implementation shortfall", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Execution path". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Implementation shortfall should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Bid-ask spread and market impact" and "Execution path" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the execution-efficiency index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Bid-ask spread and market impact" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Execution path" are comparable; and (iii) whether the measurement convention and baseline (100) for execution-efficiency index points are consistent. Conditional hypothesis: if these three conditions hold, then "Execution cost is not commission alone but the sum of spread, market impact, timing risk and opportunity cost; large orders need pre-trade capacity analysis and algorithms matched to liquidity."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (execution-efficiency index points), baseline (VWAP baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] EDGAR Full-Text Search (SEC) | checks definitions, conventions or institutional background for "Order size" and "Bid-ask spread and market impact"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] S&P 500 (SP500) (FRED) | checks institutional facts and measurement conventions behind "Bid-ask spread and market impact" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] BIS statistics (BIS) | checks evidence or measurement conventions linking "Execution path" to "Implementation shortfall"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Principles of Finance (OpenStax, Rice University) | offers alternative explanations, cross-case context or background for "Implementation shortfall"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] NBER Working Papers and History (NBER) | adds research background and further-reading leads on "Order size"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Execution Costs and Implementation Shortfall: Spreads, Market Impact and Timing", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-015-01"></div>

## Sources

1. U.S. Securities and Exchange Commission. *EDGAR Full-Text Search*. SEC. <https://www.sec.gov/edgar/search/> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500> (accessed 2026-12-22)
3. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
4. Dahlquist, Julie; Knight, Rainford; Cooper, E. Bracy; et al.. *Principles of Finance*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/1-why-it-matters> (accessed 2026-12-22)
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
