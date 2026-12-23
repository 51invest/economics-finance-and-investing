---
lang: en
title: "Hedging: Advanced Topic on \"Risk Exposure\" and \"Instrument Choice\""
slug: inv-m12-advanced-2026
summary: "From exposure identification to stress scenarios and hedge-instrument choice, this advanced case compares options, futures, duration matching and cash buffers in terms of cost, basis and tail limits."
---

## Definition

Hedging starts by decomposing portfolio sensitivity to rates, credit, currencies, commodities and volatility, then choosing instruments that offset the target exposure. Futures carry basis and margin risk, options cost a premium but retain upside, duration or cash-flow matching reduces rate risk, and cash or low-volatility assets add liquidity and emergency capacity. [1][2]

## Intuition

Hedging does not eliminate risk; it swaps unwanted risk for another cost. Buying options is like insurance—premiums in calm times, payoff in a crisis—while short futures lock price but can trigger margin calls if the rally continues. If basis widens or correlations shift in a crisis, a seemingly matched hedge loses money. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Exposure identification → Stress scenarios and correlations → Instrument choice and cost → Residual risk and margin. Across the four teaching scenarios (Single-factor shock, Baseline hedge, Joint multi-factor stress, Liquidity drought), Residual risk and margin takes 64 / 100 / 112 / 46 (post-hedge portfolio resilience index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

Hedge effectiveness depends on liquidity, margin, counterparty credit and basis stability. Under price limits, dried-up liquidity or regulatory constraints futures may be untradable and option implied volatility spikes; hedge ratios must be dynamic and residual tail risk disclosed. [3][4]

## Worked example

Suppose a portfolio holds 70% equities and sells index futures to cut net exposure to 40%. If equities fall 10%, futures gains offset the 30% hedge but basis widening or future discounts create slippage; puts insure the downside for an annual premium but cap gains in a rally, and joint stress demands cash for margin calls. [4][5]

| Scenario | Value (post-hedge portfolio resilience index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Single-factor shock | 64 | -36 | -36.0% |
| Baseline hedge | 100 | 0 | 0.0% |
| Joint multi-factor stress | 112 | +12 | 12.0% |
| Liquidity drought | 46 | -54 | -54.0% |

Taking Baseline hedge (100 post-hedge portfolio resilience index points) as the baseline, Joint multi-factor stress is 112: the difference is 112 − 100 = +12 (post-hedge portfolio resilience index points), or (+12 ÷ 100) × 100% = 12.0%; Liquidity drought is 46, a difference of 46 − 100 = -54 (post-hedge portfolio resilience index points), or (-54 ÷ 100) × 100% = -54.0%. Hedging begins with exposures and stress tests, not product labels; the choice among futures, options, duration matching and cash should compare cost, basis, margin and residual risk in extreme scenarios.

The table for "Hedging: Advanced Topic on "Risk Exposure" and "Instrument Choice"" recomputes teaching assumptions in post-hedge portfolio resilience index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

A common misreading treats a “fully hedged” book as riskless or assumes complex instruments are safer. Full hedges cover tradable factors but leave basis, margin, counterparty and regulatory risks, while complex structures can hide tail losses and valuation difficulty. [1][5]

## Related

- Prerequisite: INV-020 (Hedging: Purpose and Cost); related reading: INV-020 (Hedging: Purpose and Cost); INV-032 (Hedging and Stress Testing: The Cost of Protection).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Hedging: Advanced Topic on "Risk Exposure" and "Instrument Choice""; figures 2 and 3 use one set of teaching assumptions in post-hedge portfolio resilience index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="inv-060-en-1-title inv-060-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-060-en-1-title">Hedging: Advanced Topic on &quot;Risk Exposure&quot; and &quot;Instrument Choice&quot; Figure 1</title>
    <desc id="inv-060-en-1-desc">Figure 1 shows the mechanism chain in &quot;Hedging: Advanced Topic on &quot;Risk Exposure&quot; and &quot;Instrument Choice&quot;&quot;: Exposure identification, Stress scenarios and correlations, Instrument choice and cost, Residual risk and margin; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Exposure</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">identification</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Stress</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">scenarios and</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Instrument</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">choice and</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Residual risk</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and margin</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Exposure → Stress → Instrument → Residual risk</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Exposure identification&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-060-en-2-title inv-060-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-060-en-2-title">Hedging: Advanced Topic on &quot;Risk Exposure&quot; and &quot;Instrument Choice&quot; Figure 2</title>
    <desc id="inv-060-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Hedging: Advanced Topic on &quot;Risk Exposure&quot; and &quot;Instrument Choice&quot;&quot;: Single-factor shock 64, Baseline hedge 100, Joint multi-factor stress 112, Liquidity drought 46, in post-hedge portfolio resilience index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Single-factor shock</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline hedge</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Joint multi-factor</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Liquidity drought</text>
    <rect x="180" y="200" width="70" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="256" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">46</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 100 / 112 / 46). Unit: post-hedge portfolio resilience index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-060-en-3-title inv-060-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-060-en-3-title">Hedging: Advanced Topic on &quot;Risk Exposure&quot; and &quot;Instrument Choice&quot; Figure 3</title>
    <desc id="inv-060-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Hedging: Advanced Topic on &quot;Risk Exposure&quot; and &quot;Instrument Choice&quot;&quot;: Single-factor shock 64, Baseline hedge 100, Joint multi-factor stress 112, Liquidity drought 46, baseline 100, in post-hedge portfolio resilience index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="147" width="56" height="73" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="140" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Single-factor</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">shock</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">hedge</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Joint</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">multi-factor</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">46</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Liquidity</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">drought</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: post-hedge portfolio resilience index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-060-en-4-title inv-060-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-060-en-4-title">Hedging: Advanced Topic on &quot;Risk Exposure&quot; and &quot;Instrument Choice&quot; Figure 4</title>
    <desc id="inv-060-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Hedging: Advanced Topic on &quot;Risk Exposure&quot; and &quot;Instrument Choice&quot;&quot; in two columns: the left covers &quot;Exposure identification&quot;, &quot;Stress scenarios and correlations&quot;, &quot;Instrument choice and cost&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Exposure identification&quot;</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">is observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Stress</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">scenarios and correlations&quot; to</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Hedging begins with</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">exposures and stress tests,</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Residual risk and margin&quot;</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Stress scenarios and</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Exposure identification&quot; → &quot;Residual risk and margin&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Exposure identification" to "Residual risk and margin" as a conditional chain. If someone sees improvement in "Exposure identification" and concludes that "Residual risk and margin" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Single-factor shock" with "Joint multi-factor stress": how do Stress scenarios and correlations and Instrument choice and cost change, and how do those changes push Residual risk and margin to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Joint multi-factor stress).** The worked example gives Single-factor shock 64, Baseline hedge 100, Joint multi-factor stress 112 and Liquidity drought 46 (unit: post-hedge portfolio resilience index points). Compute the gap and percentage change of Joint multi-factor stress versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Liquidity drought).** Compute the gap and ratio between Liquidity drought 46 and Single-factor shock 64 (ratio to two decimals), then compute the percentage change of Liquidity drought versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Principles of Finance, 20.1 The Importance of Risk Management" (OpenStax, Rice University). What kind of claim about "Exposure identification" or "Stress scenarios and correlations" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 100, 112 and 46 (Single-factor shock, Baseline hedge, Joint multi-factor stress, Liquidity drought; unit: post-hedge portfolio resilience index points). What type of evidence are these numbers? If a report says the Liquidity drought scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Hedging begins with exposures and stress tests, not product labels; the choice among futures, options, duration matching and cash should compare cost, basis, margin and residual risk in extreme scenarios." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes INV-020 ("Hedging: Purpose and Cost"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Stress scenarios and correlations → Instrument choice and cost" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Residual risk and margin" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Hedging begins with exposures and stress tests, not product labels; the choice among futures, options, duration matching and cash should compare cost, basis, margin and residual risk in extreme scenarios." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Liquidity drought (46 post-hedge portfolio resilience index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show Single-factor shock, Baseline hedge, Joint multi-factor stress and Liquidity drought at 64 / 100 / 112 / 46 (post-hedge portfolio resilience index points). If a report cites only Joint multi-factor stress (112) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "Residual risk and margin", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Exposure identification → Stress scenarios and correlations → Instrument choice and cost → Residual risk and margin" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Exposure identification" → "Stress scenarios and correlations" → "Instrument choice and cost" → "Residual risk and margin"; unless "Stress scenarios and correlations" or "Instrument choice and cost" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Single-factor shock", the combination of Stress scenarios and correlations and Instrument choice and cost leaves Residual risk and margin at 64 (post-hedge portfolio resilience index points); under "Joint multi-factor stress" both improve and Residual risk and margin reaches 112. The chain breaks if Stress scenarios and correlations is offset by an external institutional or price shock, or if Instrument choice and cost cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (post-hedge portfolio resilience index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 46 − 64 = -18 (post-hedge portfolio resilience index points); ratio 46 ÷ 64 ≈ 0.72; versus baseline (46 − 100) ÷ 100 × 100% = -54.0%. Liquidity drought (46) is above the lowest Single-factor shock (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Exposure identification" and "Stress scenarios and correlations". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Instrument choice and cost" to "Residual risk and margin", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in post-hedge portfolio resilience index points with Liquidity drought set to 46, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Residual risk and margin; (ii) the unit (post-hedge portfolio resilience index points) and baseline scenario (Baseline hedge, baseline value 100); (iii) the four scenario labels and values (Single-factor shock, Baseline hedge, Joint multi-factor stress, Liquidity drought); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Exposure identification" that moves both "Stress scenarios and correlations" and "Residual risk and margin", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Instrument choice and cost". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Residual risk and margin should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Stress scenarios and correlations" and "Instrument choice and cost" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the post-hedge portfolio resilience index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Stress scenarios and correlations" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Instrument choice and cost" are comparable; and (iii) whether the measurement convention and baseline (100) for post-hedge portfolio resilience index points are consistent. Conditional hypothesis: if these three conditions hold, then "Hedging begins with exposures and stress tests, not product labels; the choice among futures, options, duration matching and cash should compare cost, basis, margin and residual risk in extreme scenarios."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (post-hedge portfolio resilience index points), baseline (Baseline hedge, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline Baseline hedge (100) and the other scenarios Single-factor shock and Liquidity drought. Accurate version: under teaching assumptions in post-hedge portfolio resilience index points, Joint multi-factor stress is 112, used to show the "Stress scenarios and correlations → Instrument choice and cost" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on Instrument choice and cost and Residual risk and margin rules out the misreading that a change in "Exposure identification" alone implies the outcome. Second, comparative or counterfactual evidence where "Stress scenarios and correlations" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "Baseline hedge" as the baseline, observe (1) a change indicator for "Exposure identification"; (2) intermediate indicators for "Stress scenarios and correlations" and "Instrument choice and cost"; and (3) an outcome indicator for "Residual risk and margin" measured in post-hedge portfolio resilience index points or a compatible convention. Boundary: Hedging begins with exposures and stress tests, not product labels; the choice among futures, options, duration matching and cash should compare cost, basis, margin and residual risk in extreme scenarios.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Principles of Finance, 20.1 The Importance of Risk Management (OpenStax, Rice University) | checks definitions, conventions or institutional background for "Exposure identification" and "Stress scenarios and correlations"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Principles of Finance, 20.2 Commodity Price Risk (OpenStax, Rice University) | checks institutional facts and measurement conventions behind "Stress scenarios and correlations" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Principles of Finance, 20.3 Exchange Rates and Risk (OpenStax, Rice University) | checks evidence or measurement conventions linking "Instrument choice and cost" to "Residual risk and margin"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Investor.gov (SEC) | offers alternative explanations, cross-case context or background for "Residual risk and margin"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Refresher readings (CFA Institute) | adds research background and further-reading leads on "Exposure identification"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] FINRA investor education (FINRA) | checks definitions, conventions or institutional background for "Exposure identification" and "Stress scenarios and correlations"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] BIS statistics: global liquidity and cross-border credit (BIS) | checks institutional facts and measurement conventions behind "Stress scenarios and correlations" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] OTC derivatives statistics at end-June 2025 (Bank for International Settlements) | checks evidence or measurement conventions linking "Instrument choice and cost" to "Residual risk and margin"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] PM2.5 air pollution, mean annual exposure (micrograms per cubic meter) — World Bank Open Data indicator (World Bank) | offers alternative explanations, cross-case context or background for "Residual risk and margin"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] International aid disbursed to total education, UNICEF to Vietnam (USD million) — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Exposure identification"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] International aid disbursed to total education, UNICEF to Zambia (USD million) — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Exposure identification" and "Stress scenarios and correlations"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] International aid disbursed to total education, JICA to Afghanistan (USD million) — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Stress scenarios and correlations" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Hedging: Advanced Topic on "Risk Exposure" and "Instrument Choice"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-INV-020-01"></div>

## Sources

1. Julie Dahlquist; Rainford Knight. *Principles of Finance, 20.1 The Importance of Risk Management*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/20-1-the-importance-of-risk-management> (accessed: 2026-10-30)
2. Julie Dahlquist; Rainford Knight. *Principles of Finance, 20.2 Commodity Price Risk*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/20-2-commodity-price-risk> (accessed: 2026-10-30)
3. Julie Dahlquist; Rainford Knight. *Principles of Finance, 20.3 Exchange Rates and Risk*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/20-3-exchange-rates-and-risk> (accessed: 2026-10-30)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed: 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed: 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed: 2026-11-25)
7. Bank for International Settlements. *BIS statistics: global liquidity and cross-border credit*. BIS. <https://www.bis.org/statistics/> (accessed: 2026-11-26)
8. Bank for International Settlements. *OTC derivatives statistics at end-June 2025*. Bank for International Settlements. <https://www.bis.org/publ/otc_hy2512.htm> (accessed: 2026-11-05)
9. World Bank. *PM2.5 air pollution, mean annual exposure (micrograms per cubic meter) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.ATM.PM25.MC.M3> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, UNICEF to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_VNM.TOTA.AID.UNICEF> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, UNICEF to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_ZMB.TOTA.AID.UNICEF> (accessed 2026-12-19)
12. World Bank. *International aid disbursed to total education, JICA to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.7_AFG.TOTA.AID.JICA> (accessed 2026-12-19)
