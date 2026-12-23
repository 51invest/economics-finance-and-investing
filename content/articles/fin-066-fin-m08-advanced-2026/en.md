---
lang: en
title: "The Time Value of Money: Advanced Topic on \"Simple and Compound Interest\" and \"Present and Future Value\""
slug: fin-m08-advanced-2026
summary: "Using time-value formulas, this advanced case compares simple and compound interest, present and future value, annuities and perpetuities, and how compounding frequency, inflation and taxes alter real returns."
---

## Definition

The time value of money means sums dated at different times cannot be added directly: money today can earn interest while future receipts must be discounted. Future value is FV = PV(1+r)^n and present value is PV = FV/(1+r)^n; an annuity is a stream of equal payments for a fixed period, a perpetuity an infinite stream. [1][2]

## Intuition

At an 8% annual rate, simple interest turns one unit into 1.8 over 10 years while compounding reaches about 2.16, because interest earns interest. Discounting runs the other way: the present value of 100 yuan due in the future depends on the wait and the rate; longer horizons and higher rates lower present value. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Cash-flow timing → Interest rate and discounting → Compounding or annuity formula → Present and future value comparison. Across the four teaching scenarios (High discount rate, 8% baseline, Low rate, Inflation erosion), Present and future value comparison takes 92 / 100 / 108 / 64 (present-value index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

Time-value formulas fit predictable rates and cash flows with stable tax and inflation conditions. With stochastic rates, prepayment or default, and volatile inflation, fixed-rate formulas are only a starting point and should give way to spot curves, scenario analysis or stochastic models. [3][4]

## Worked example

Suppose a 100-yuan zero-coupon bond matures in ten years with an 8% discount rate; its present value is 100/(1.08)^10 ≈ 46.3 yuan. At 5% it rises to about 61.4, at 12% it falls to about 32.2. If the bond also pays 6 yuan a year, add the annuity present value rather than discounting principal alone. [4][5]

| Scenario | Value (present-value index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| High discount rate | 92 | -8 | -8.0% |
| 8% baseline | 100 | 0 | 0.0% |
| Low rate | 108 | +8 | 8.0% |
| Inflation erosion | 64 | -36 | -36.0% |

Taking 8% baseline (100 present-value index points) as the baseline, Low rate is 108: the difference is 108 − 100 = +8 (present-value index points), or (+8 ÷ 100) × 100% = 8.0%; Inflation erosion is 64, a difference of 64 − 100 = -36 (present-value index points), or (-36 ÷ 100) × 100% = -36.0%. Time value requires matching cash-flow timing with the discount rate; compare alternatives on a common cash-flow, frequency, inflation and after-tax basis rather than nominal totals.

The table for "The Time Value of Money: Advanced Topic on "Simple and Compound Interest" and "Present and Future Value"" recomputes teaching assumptions in present-value index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

A common misreading looks only at nominal rates, ignores compounding frequency and inflation, or applies a perpetuity formula to finite cash flows. Monthly compounding exceeds annual compounding, and with 4% inflation an 8% nominal return buys roughly 3.8% real, not 8%. [1][5]

## Related

- Prerequisite: FIN-009 (The Time Value of Money); related reading: FIN-009 (The Time Value of Money); FIN-010 (Simple and Compound Interest).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "The Time Value of Money: Advanced Topic on "Simple and Compound Interest" and "Present and Future Value""; figures 2 and 3 use one set of teaching assumptions in present-value index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="fin-066-en-1-title fin-066-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-066-en-1-title">The Time Value of Money: Advanced Topic on &quot;Simple and Compound Interest&quot; and &quot;Present and Future Value&quot; Figure 1</title>
    <desc id="fin-066-en-1-desc">Figure 1 shows the mechanism chain in &quot;The Time Value of Money: Advanced Topic on &quot;Simple and Compound Interest&quot; and &quot;Present and Future Value&quot;&quot;: Cash-flow timing, Interest rate and discounting, Compounding or annuity formula, Present and future value comparison; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Cash-flow</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">timing</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Interest rate</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Compounding</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">or annuity</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Present and</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">future value</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Cash-flow → Interest rate → Compounding → Present and</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Cash-flow timing&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-066-en-2-title fin-066-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-066-en-2-title">The Time Value of Money: Advanced Topic on &quot;Simple and Compound Interest&quot; and &quot;Present and Future Value&quot; Figure 2</title>
    <desc id="fin-066-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;The Time Value of Money: Advanced Topic on &quot;Simple and Compound Interest&quot; and &quot;Present and Future Value&quot;&quot;: High discount rate 92, 8% baseline 100, Low rate 108, Inflation erosion 64, in present-value index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">High discount rate</text>
    <rect x="180" y="68" width="145" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="331" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">92</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">8% baseline</text>
    <rect x="180" y="112" width="157" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="343" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Low rate</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">108</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Inflation erosion</text>
    <rect x="180" y="200" width="101" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="287" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (92 / 100 / 108 / 64). Unit: present-value index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-066-en-3-title fin-066-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-066-en-3-title">The Time Value of Money: Advanced Topic on &quot;Simple and Compound Interest&quot; and &quot;Present and Future Value&quot; Figure 3</title>
    <desc id="fin-066-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;The Time Value of Money: Advanced Topic on &quot;Simple and Compound Interest&quot; and &quot;Present and Future Value&quot;&quot;: High discount rate 92, 8% baseline 100, Low rate 108, Inflation erosion 64, baseline 100, in present-value index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="104" width="56" height="116" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="97" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">92</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">High</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">discount</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">8%</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">108</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Low rate</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Inflation</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">erosion</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: present-value index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-066-en-4-title fin-066-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-066-en-4-title">The Time Value of Money: Advanced Topic on &quot;Simple and Compound Interest&quot; and &quot;Present and Future Value&quot; Figure 4</title>
    <desc id="fin-066-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;The Time Value of Money: Advanced Topic on &quot;Simple and Compound Interest&quot; and &quot;Present and Future Value&quot;&quot; in two columns: the left covers &quot;Cash-flow timing&quot;, &quot;Interest rate and discounting&quot;, &quot;Compounding or annuity formula&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Cash-flow timing&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Interest</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">rate and discounting&quot; to</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Time value requires</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">matching cash-flow timing with</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Present and future value</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Interest rate and</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Cash-flow timing&quot; → &quot;Present and future value comparison&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Cash-flow timing" to "Present and future value comparison" as a conditional chain. If someone sees improvement in "Cash-flow timing" and concludes that "Present and future value comparison" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "High discount rate" with "Low rate": how do Interest rate and discounting and Compounding or annuity formula change, and how do those changes push Present and future value comparison to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Low rate).** The worked example gives High discount rate 92, 8% baseline 100, Low rate 108 and Inflation erosion 64 (unit: present-value index points). Compute the gap and percentage change of Low rate versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Inflation erosion).** Compute the gap and ratio between Inflation erosion 64 and High discount rate 92 (ratio to two decimals), then compute the percentage change of Inflation erosion versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Principles of Finance 2e, 1.8 Concepts of Time and Value" (OpenStax). What kind of claim about "Cash-flow timing" or "Interest rate and discounting" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 92, 100, 108 and 64 (High discount rate, 8% baseline, Low rate, Inflation erosion; unit: present-value index points). What type of evidence are these numbers? If a report says the Inflation erosion scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Time value requires matching cash-flow timing with the discount rate; compare alternatives on a common cash-flow, frequency, inflation and after-tax basis rather than nominal totals." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes FIN-009 ("The Time Value of Money"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Interest rate and discounting → Compounding or annuity formula" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Present and future value comparison" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Time value requires matching cash-flow timing with the discount rate; compare alternatives on a common cash-flow, frequency, inflation and after-tax basis rather than nominal totals." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Inflation erosion (64 present-value index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show High discount rate, 8% baseline, Low rate and Inflation erosion at 92 / 100 / 108 / 64 (present-value index points). If a report cites only Low rate (108) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "Present and future value comparison", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Cash-flow timing → Interest rate and discounting → Compounding or annuity formula → Present and future value comparison" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Cash-flow timing" → "Interest rate and discounting" → "Compounding or annuity formula" → "Present and future value comparison"; unless "Interest rate and discounting" or "Compounding or annuity formula" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "High discount rate", the combination of Interest rate and discounting and Compounding or annuity formula leaves Present and future value comparison at 92 (present-value index points); under "Low rate" both improve and Present and future value comparison reaches 108. The chain breaks if Interest rate and discounting is offset by an external institutional or price shock, or if Compounding or annuity formula cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 108 − 100 = +8 (present-value index points); percentage change (+8 ÷ 100) × 100% = 8.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 64 − 92 = -28 (present-value index points); ratio 64 ÷ 92 ≈ 0.70; versus baseline (64 − 100) ÷ 100 × 100% = -36.0%. Inflation erosion (64) is above the lowest High discount rate (92); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Cash-flow timing" and "Interest rate and discounting". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Compounding or annuity formula" to "Present and future value comparison", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in present-value index points with Inflation erosion set to 64, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Present and future value comparison; (ii) the unit (present-value index points) and baseline scenario (8% baseline, baseline value 100); (iii) the four scenario labels and values (High discount rate, 8% baseline, Low rate, Inflation erosion); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Cash-flow timing" that moves both "Interest rate and discounting" and "Present and future value comparison", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Compounding or annuity formula". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Present and future value comparison should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Interest rate and discounting" and "Compounding or annuity formula" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the present-value index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Interest rate and discounting" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Compounding or annuity formula" are comparable; and (iii) whether the measurement convention and baseline (100) for present-value index points are consistent. Conditional hypothesis: if these three conditions hold, then "Time value requires matching cash-flow timing with the discount rate; compare alternatives on a common cash-flow, frequency, inflation and after-tax basis rather than nominal totals."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (present-value index points), baseline (8% baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 108 − 100 = +8, 8.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline 8% baseline (100) and the other scenarios High discount rate and Inflation erosion. Accurate version: under teaching assumptions in present-value index points, Low rate is 108, used to show the "Interest rate and discounting → Compounding or annuity formula" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on Compounding or annuity formula and Present and future value comparison rules out the misreading that a change in "Cash-flow timing" alone implies the outcome. Second, comparative or counterfactual evidence where "Interest rate and discounting" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "8% baseline" as the baseline, observe (1) a change indicator for "Cash-flow timing"; (2) intermediate indicators for "Interest rate and discounting" and "Compounding or annuity formula"; and (3) an outcome indicator for "Present and future value comparison" measured in present-value index points or a compatible convention. Boundary: Time value requires matching cash-flow timing with the discount rate; compare alternatives on a common cash-flow, frequency, inflation and after-tax basis rather than nominal totals.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Principles of Finance 2e, 1.8 Concepts of Time and Value (OpenStax) | checks definitions, conventions or institutional background for "Cash-flow timing" and "Interest rate and discounting"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Principles of Finance 2e, 1 Why It Matters (OpenStax) | checks institutional facts and measurement conventions behind "Interest rate and discounting" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Principles of Finance 2e, 16.2 The Net Present Value (NPV) Method (OpenStax) | checks evidence or measurement conventions linking "Compounding or annuity formula" to "Present and future value comparison"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Principles of Finance 2e, 16.3 The Internal Rate of Return (IRR) Method (OpenStax) | offers alternative explanations, cross-case context or background for "Present and future value comparison"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Time Value of Money (CFA Institute) | adds research background and further-reading leads on "Cash-flow timing"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] Federal Reserve data (Federal Reserve) | checks definitions, conventions or institutional background for "Cash-flow timing" and "Interest rate and discounting"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] Investor.gov (SEC) | checks institutional facts and measurement conventions behind "Interest rate and discounting" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] 12 CFR §1026.4 Finance charge (eCFR (Electronic Code of Federal Regulations)) | checks evidence or measurement conventions linking "Compounding or annuity formula" to "Present and future value comparison"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] Claims on private sector (annual growth as % of broad money) — World Development Indicators (World Bank) | offers alternative explanations, cross-case context or background for "Present and future value comparison"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] Time spent dealing with the requirements of government regulations (% of senior management time) — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Cash-flow timing"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] Proportion of time spent on unpaid domestic and care work, female (% of 24 hour day) — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Cash-flow timing" and "Interest rate and discounting"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] Proportion of time spent on unpaid domestic and care work, male (% of 24 hour day) — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Interest rate and discounting" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [13] Labor force with advanced education (% of total working-age population with advanced education) — World Bank Open Data indicator (World Bank) | checks evidence or measurement conventions linking "Compounding or annuity formula" to "Present and future value comparison"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "The Time Value of Money: Advanced Topic on "Simple and Compound Interest" and "Present and Future Value"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-FIN-009-01"></div>

## Sources

1. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 1.8 Concepts of Time and Value*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/1-8-concepts-of-time-and-value> (accessed: 2026-10-30)
2. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 1 Why It Matters*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/1-why-it-matters> (accessed: 2026-10-30)
3. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 16.2 The Net Present Value (NPV) Method*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/16-2-net-present-value-npv-method> (accessed: 2026-11-03)
4. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 16.3 The Internal Rate of Return (IRR) Method*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/16-3-internal-rate-of-return-irr-method> (accessed: 2026-11-03)
5. CFA Institute. *Time Value of Money*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings/time-value-money> (accessed: 2026-11-25)
6. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed: 2026-11-25)
7. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed: 2026-11-25)
8. Consumer Financial Protection Bureau. *12 CFR §1026.4 Finance charge*. eCFR (Electronic Code of Federal Regulations). <https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-A/section-1026.4> (accessed: 2026-11-03)
9. World Bank. *Claims on private sector (annual growth as % of broad money) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.AST.PRVT.ZG.M3> (accessed 2026-12-19)
10. World Bank. *Time spent dealing with the requirements of government regulations (% of senior management time) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.GOV.DURS.ZS> (accessed 2026-12-19)
11. World Bank. *Proportion of time spent on unpaid domestic and care work, female (% of 24 hour day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SG.TIM.UWRK.FE> (accessed 2026-12-19)
12. World Bank. *Proportion of time spent on unpaid domestic and care work, male (% of 24 hour day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SG.TIM.UWRK.MA> (accessed 2026-12-19)
13. World Bank. *Labor force with advanced education (% of total working-age population with advanced education) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SL.TLF.ADVN.ZS> (accessed 2026-12-19)
