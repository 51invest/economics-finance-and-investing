---
lang: en
title: "Interest-Rate Types and Conventions: Case Study on \"Nominal and Real Rates\" and \"Maturity\""
slug: fin-m07-case-2026
summary: "This case compares nominal and real rates, spot and forward rates, term premia and default risk premia, explaining how the yield curve reflects expectations and risk compensation."
---

## Definition

A nominal interest rate is the contractual money return on a loan; the real rate subtracts expected inflation, and the Fisher relation approximates nominal rate as real rate plus expected inflation. The term structure links spot rates across maturities into a yield curve, and forward rates are market-implied future short rates. [1][2]

## Intuition

Lending 100 yuan for a year and getting 105 back raises purchasing power by only about 1% if prices rise 4%. Corporate yields exceed government yields not only because maturity is longer but because default and illiquidity worry investors; the curve mixes expectations of future rates with compensation for uncertainty. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Inflation expectations → Real interest rate → Term and risk premia → Nominal rates and bond prices. Across the four teaching scenarios (High inflation expectations, Baseline rate structure, Low inflation, rate cuts expected, Liquidity premium spike), Nominal rates and bond prices takes 66 / 100 / 112 / 50 (bond-pricing efficiency index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

Rate decomposition fits liquid, comparable bond markets and requires consistent credit, tax, liquidity and currency conventions. Under financial repression, capital controls, negative rates or de-anchored inflation expectations, Fisher relations and parallel term-structure assumptions fail and institutions matter. [3][4]

## Worked example

Suppose a 1-year government bond yields 4% and expected inflation is 2.5%, leaving a real rate near 1.5%; a 10-year yield of 6% sits above it with roughly 1 percentage point of term premium and 0.5 percentage point of credit and liquidity compensation. If expected inflation rises from 2.5% to 4%, nominal yields climb and bond prices fall, while safe-haven buying that lifts long bonds flattens the curve. [4][5]

| Scenario | Value (bond-pricing efficiency index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| High inflation expectations | 66 | -34 | -34.0% |
| Baseline rate structure | 100 | 0 | 0.0% |
| Low inflation, rate cuts expected | 112 | +12 | 12.0% |
| Liquidity premium spike | 50 | -50 | -50.0% |

Taking Baseline rate structure (100 bond-pricing efficiency index points) as the baseline, Low inflation, rate cuts expected is 112: the difference is 112 − 100 = +12 (bond-pricing efficiency index points), or (+12 ÷ 100) × 100% = 12.0%; Liquidity premium spike is 50, a difference of 50 − 100 = -50 (bond-pricing efficiency index points), or (-50 ÷ 100) × 100% = -50.0%. Interest rates combine inflation expectations, real rates, term premia and risk premia; reading bond-market signals requires separating these components rather than compressing them into one nominal rate.

The table for "Interest-Rate Types and Conventions: Case Study on "Nominal and Real Rates" and "Maturity"" recomputes teaching assumptions in bond-pricing efficiency index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

A common misreading compares rates across currencies directly, or attributes every rise in long yields to inflation expectations. Cross-country comparison needs real rates, inflation expectations, term premia and risk premia, while asset purchases and safe-haven demand can also depress long yields. [1][5]

## Related

- Prerequisite: FIN-012 (Interest-Rate Types and Conventions); related reading: FIN-012 (Interest-Rate Types and Conventions); FIN-034 (Rate Conventions and Credit Spreads: Different Labels for the Same Price of Money).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Interest-Rate Types and Conventions: Case Study on "Nominal and Real Rates" and "Maturity""; figures 2 and 3 use one set of teaching assumptions in bond-pricing efficiency index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="fin-065-en-1-title fin-065-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-065-en-1-title">Interest-Rate Types and Conventions: Case Study on &quot;Nominal and Real Rates&quot; and &quot;Maturity&quot; Figure 1</title>
    <desc id="fin-065-en-1-desc">Figure 1 shows the mechanism chain in &quot;Interest-Rate Types and Conventions: Case Study on &quot;Nominal and Real Rates&quot; and &quot;Maturity&quot;&quot;: Inflation expectations, Real interest rate, Term and risk premia, Nominal rates and bond prices; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Inflation</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">expectations</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Real interest</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">rate</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Term and risk</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">premia</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Nominal rates</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and bond</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Inflation → Real interest → Term and risk → Nominal rates</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Inflation expectations&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-065-en-2-title fin-065-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-065-en-2-title">Interest-Rate Types and Conventions: Case Study on &quot;Nominal and Real Rates&quot; and &quot;Maturity&quot; Figure 2</title>
    <desc id="fin-065-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Interest-Rate Types and Conventions: Case Study on &quot;Nominal and Real Rates&quot; and &quot;Maturity&quot;&quot;: High inflation expectations 66, Baseline rate structure 100, Low inflation, rate cuts expected 112, Liquidity premium spike 50, in bond-pricing efficiency index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">High inflation</text>
    <rect x="180" y="68" width="100" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="286" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">66</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline rate</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Low inflation, rate</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Liquidity premium</text>
    <rect x="180" y="200" width="76" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="262" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">50</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (66 / 100 / 112 / 50). Unit: bond-pricing efficiency index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-065-en-3-title fin-065-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-065-en-3-title">Interest-Rate Types and Conventions: Case Study on &quot;Nominal and Real Rates&quot; and &quot;Maturity&quot; Figure 3</title>
    <desc id="fin-065-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Interest-Rate Types and Conventions: Case Study on &quot;Nominal and Real Rates&quot; and &quot;Maturity&quot;&quot;: High inflation expectations 66, Baseline rate structure 100, Low inflation, rate cuts expected 112, Liquidity premium spike 50, baseline 100, in bond-pricing efficiency index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="149" width="56" height="71" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="142" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">66</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">High</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">inflation</text>
    <rect x="145" y="83" width="56" height="137" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="76" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">rate</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Low</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">inflation,</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">50</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Liquidity</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">premium</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: bond-pricing efficiency index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-065-en-4-title fin-065-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-065-en-4-title">Interest-Rate Types and Conventions: Case Study on &quot;Nominal and Real Rates&quot; and &quot;Maturity&quot; Figure 4</title>
    <desc id="fin-065-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Interest-Rate Types and Conventions: Case Study on &quot;Nominal and Real Rates&quot; and &quot;Maturity&quot;&quot; in two columns: the left covers &quot;Inflation expectations&quot;, &quot;Real interest rate&quot;, &quot;Term and risk premia&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Inflation expectations&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Real</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">interest rate&quot; to &quot;Term and</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Interest rates combine</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">inflation expectations, real</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Nominal rates and bond</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Real interest rate&quot;, so &quot;Term</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Inflation expectations&quot; → &quot;Nominal rates and bond prices&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Inflation expectations" to "Nominal rates and bond prices" as a conditional chain. If someone sees improvement in "Inflation expectations" and concludes that "Nominal rates and bond prices" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "High inflation expectations" with "Low inflation, rate cuts expected": how do Real interest rate and Term and risk premia change, and how do those changes push Nominal rates and bond prices to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Low inflation, rate cuts expected).** The worked example gives High inflation expectations 66, Baseline rate structure 100, Low inflation, rate cuts expected 112 and Liquidity premium spike 50 (unit: bond-pricing efficiency index points). Compute the gap and percentage change of Low inflation, rate cuts expected versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Liquidity premium spike).** Compute the gap and ratio between Liquidity premium spike 50 and High inflation expectations 66 (ratio to two decimals), then compute the percentage change of Liquidity premium spike versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Principles of Finance 2e, 3.4 Interest Rates" (OpenStax). What kind of claim about "Inflation expectations" or "Real interest rate" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 66, 100, 112 and 50 (High inflation expectations, Baseline rate structure, Low inflation, rate cuts expected, Liquidity premium spike; unit: bond-pricing efficiency index points). What type of evidence are these numbers? If a report says the Liquidity premium spike scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Interest rates combine inflation expectations, real rates, term premia and risk premia; reading bond-market signals requires separating these components rather than compressing them into one nominal rate." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes FIN-012 ("Interest-Rate Types and Conventions"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Real interest rate → Term and risk premia" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Nominal rates and bond prices" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Interest rates combine inflation expectations, real rates, term premia and risk premia; reading bond-market signals requires separating these components rather than compressing them into one nominal rate." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Liquidity premium spike (50 bond-pricing efficiency index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show High inflation expectations, Baseline rate structure, Low inflation, rate cuts expected and Liquidity premium spike at 66 / 100 / 112 / 50 (bond-pricing efficiency index points). If a report cites only Low inflation, rate cuts expected (112) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "Nominal rates and bond prices", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Inflation expectations → Real interest rate → Term and risk premia → Nominal rates and bond prices" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Inflation expectations" → "Real interest rate" → "Term and risk premia" → "Nominal rates and bond prices"; unless "Real interest rate" or "Term and risk premia" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "High inflation expectations", the combination of Real interest rate and Term and risk premia leaves Nominal rates and bond prices at 66 (bond-pricing efficiency index points); under "Low inflation, rate cuts expected" both improve and Nominal rates and bond prices reaches 112. The chain breaks if Real interest rate is offset by an external institutional or price shock, or if Term and risk premia cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (bond-pricing efficiency index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 50 − 66 = -16 (bond-pricing efficiency index points); ratio 50 ÷ 66 ≈ 0.76; versus baseline (50 − 100) ÷ 100 × 100% = -50.0%. Liquidity premium spike (50) is above the lowest High inflation expectations (66); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Inflation expectations" and "Real interest rate". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Term and risk premia" to "Nominal rates and bond prices", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in bond-pricing efficiency index points with Liquidity premium spike set to 50, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Nominal rates and bond prices; (ii) the unit (bond-pricing efficiency index points) and baseline scenario (Baseline rate structure, baseline value 100); (iii) the four scenario labels and values (High inflation expectations, Baseline rate structure, Low inflation, rate cuts expected, Liquidity premium spike); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Inflation expectations" that moves both "Real interest rate" and "Nominal rates and bond prices", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Term and risk premia". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Nominal rates and bond prices should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Real interest rate" and "Term and risk premia" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the bond-pricing efficiency index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Real interest rate" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Term and risk premia" are comparable; and (iii) whether the measurement convention and baseline (100) for bond-pricing efficiency index points are consistent. Conditional hypothesis: if these three conditions hold, then "Interest rates combine inflation expectations, real rates, term premia and risk premia; reading bond-market signals requires separating these components rather than compressing them into one nominal rate."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (bond-pricing efficiency index points), baseline (Baseline rate structure, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline Baseline rate structure (100) and the other scenarios High inflation expectations and Liquidity premium spike. Accurate version: under teaching assumptions in bond-pricing efficiency index points, Low inflation, rate cuts expected is 112, used to show the "Real interest rate → Term and risk premia" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on Term and risk premia and Nominal rates and bond prices rules out the misreading that a change in "Inflation expectations" alone implies the outcome. Second, comparative or counterfactual evidence where "Real interest rate" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "Baseline rate structure" as the baseline, observe (1) a change indicator for "Inflation expectations"; (2) intermediate indicators for "Real interest rate" and "Term and risk premia"; and (3) an outcome indicator for "Nominal rates and bond prices" measured in bond-pricing efficiency index points or a compatible convention. Boundary: Interest rates combine inflation expectations, real rates, term premia and risk premia; reading bond-market signals requires separating these components rather than compressing them into one nominal rate.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Principles of Finance 2e, 3.4 Interest Rates (OpenStax) | checks definitions, conventions or institutional background for "Inflation expectations" and "Real interest rate"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Principles of Finance 2e, 8.4 Stated versus Effective Rates (OpenStax) | checks institutional facts and measurement conventions behind "Real interest rate" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] H.15 Selected Interest Rates (Board of Governors of the Federal Reserve System) | checks evidence or measurement conventions linking "Term and risk premia" to "Nominal rates and bond prices"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] 12 CFR §1026.22 Determination of annual percentage rate (eCFR (Electronic Code of Federal Regulations)) | offers alternative explanations, cross-case context or background for "Nominal rates and bond prices"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] 12 CFR §1026.4 Finance charge (eCFR (Electronic Code of Federal Regulations)) | adds research background and further-reading leads on "Inflation expectations"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] Investor.gov (SEC) | checks definitions, conventions or institutional background for "Inflation expectations" and "Real interest rate"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] What is money? (European Central Bank) | checks institutional facts and measurement conventions behind "Real interest rate" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] What is collateral? (European Central Bank) | checks evidence or measurement conventions linking "Term and risk premia" to "Nominal rates and bond prices"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] Lending interest rate (%) — World Development Indicators (World Bank) | offers alternative explanations, cross-case context or background for "Nominal rates and bond prices"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] 160100:CHANGES IN INVENTORIES — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Inflation expectations"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] 160200:ACQUISITIONS LESS DISPOSALS OF VALUABLES — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Inflation expectations" and "Real interest rate"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] Coverage: Sanitation — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Real interest rate" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [13] Coverage: School Enrollment — World Bank Open Data indicator (World Bank) | checks evidence or measurement conventions linking "Term and risk premia" to "Nominal rates and bond prices"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [14] World Bank Open Data indicator FP.CPI.TOTL.ZG: Inflation, consumer prices (annual %) (World Bank) | offers alternative explanations, cross-case context or background for "Nominal rates and bond prices"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Interest-Rate Types and Conventions: Case Study on "Nominal and Real Rates" and "Maturity"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-FIN-012-01"></div>

<div data-photo="PH-FIN-065-01"></div>

## Sources

1. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 3.4 Interest Rates*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates> (accessed: 2026-10-30)
2. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 8.4 Stated versus Effective Rates*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/8-4-stated-versus-effective-rates> (accessed: 2026-10-30)
3. Board of Governors of the Federal Reserve System. *H.15 Selected Interest Rates*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/releases/h15/default.htm> (accessed: 2026-10-30)
4. Consumer Financial Protection Bureau. *12 CFR §1026.22 Determination of annual percentage rate*. eCFR (Electronic Code of Federal Regulations). <https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-A/section-1026.22> (accessed: 2026-11-03)
5. Consumer Financial Protection Bureau. *12 CFR §1026.4 Finance charge*. eCFR (Electronic Code of Federal Regulations). <https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-A/section-1026.4> (accessed: 2026-11-03)
6. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed: 2026-11-25)
7. European Central Bank. *What is money?*. European Central Bank. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html> (accessed: 2026-10-30)
8. European Central Bank. *What is collateral?*. European Central Bank. <https://www.ecb.europa.eu/ecb-and-you/explainers/tell-me/html/collateral.en.html> (accessed: 2026-10-30)
9. World Bank. *Lending interest rate (%) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FR.INR.LEND> (accessed 2026-12-19)
10. World Bank. *160100:CHANGES IN INVENTORIES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/160100> (accessed 2026-12-19)
11. World Bank. *160200:ACQUISITIONS LESS DISPOSALS OF VALUABLES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/160200> (accessed 2026-12-19)
12. World Bank. *Coverage: Sanitation — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.San> (accessed 2026-12-19)
13. World Bank. *Coverage: School Enrollment — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Sch> (accessed 2026-12-19)
14. World Bank. *World Bank Open Data indicator FP.CPI.TOTL.ZG: Inflation, consumer prices (annual %)*. World Bank. <https://data.worldbank.org/indicator/FP.CPI.TOTL.ZG> (accessed 2026-12-21)
