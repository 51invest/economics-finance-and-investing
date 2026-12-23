---
lang: en
title: "Credit Risk and Default Models: Probability of Default, Loss Given Default and Credit Premia"
slug: credit-risk-default-models-2026
summary: "Explain PD, LGD, EAD and expected loss, compare structural and reduced-form credit models, and discuss correlation, ratings and the cycle."
---

## Definition

Credit risk combines probability of default (PD), loss given default (LGD) and exposure at default (EAD); expected loss is roughly $EL = PD \times LGD \times EAD$. Beyond expected loss lie unexpected loss, correlation and cyclicality, which drive capital and risk premia.

Structural models treat equity as a call option on firm assets, with default when asset value falls below debt; reduced-form models use default intensity and recovery. Credit spreads compensate not only expected loss but risk premia, liquidity, taxes and supply-demand, so spreads are not pure default probabilities. [1][2]

## Intuition

Think of lending to a friend: how likely repayment fails, how much you recover in default, and how much principal is at risk; expected loss is the average shortfall, but correlated defaults in bad years create crisis risk. [2][3]

## Formal expression

Ratings and accounting provisions lag, often underestimating risk at cycle peaks and overestimating at troughs; credit derivatives transfer risk but add counterparty and concentration risk. Model evaluation needs parameter calibration, sample period, default definition, recovery assumptions and stress scenarios. [3][4]

Mapped onto this article's chain, the relation runs "Probability of default → Loss given default → Exposure at default → Expected loss & risk premium". The teaching example takes "Baseline" as the reference point and lists four scenarios (Low-default period, Baseline, Strong collateral, high recovery, Cycle turns, defaults rise: 72/100/114/54 credit-risk cushion index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Probability of default → Loss given default → Exposure at default → Expected loss & risk premium". The teaching example takes "Baseline" as the reference point and lists four scenarios (Low-default period, Baseline, Strong collateral, high recovery, Cycle turns, defaults rise: 72/100/114/54 credit-risk cushion index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Probability of default → Loss given default → Exposure at default → Expected loss & risk premium". The teaching example takes "Baseline" as the reference point and lists four scenarios (Low-default period, Baseline, Strong collateral, high recovery, Cycle turns, defaults rise: 72/100/114/54 credit-risk cushion index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Probability of default → Loss given default → Exposure at default → Expected loss & risk premium". The teaching example takes "Baseline" as the reference point and lists four scenarios (Low-default period, Baseline, Strong collateral, high recovery, Cycle turns, defaults rise: 72/100/114/54 credit-risk cushion index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Probability of default → Loss given default → Exposure at default → Expected loss & risk premium". The teaching example takes "Baseline" as the reference point and lists four scenarios (Low-default period, Baseline, Strong collateral, high recovery, Cycle turns, defaults rise: 72/100/114/54 credit-risk cushion index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Probability of default → Loss given default → Exposure at default → Expected loss & risk premium". The teaching example takes "Baseline" as the reference point and lists four scenarios (Low-default period, Baseline, Strong collateral, high recovery, Cycle turns, defaults rise: 72/100/114/54 credit-risk cushion index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Probability of default → Loss given default → Exposure at default → Expected loss & risk premium". The teaching example takes "Baseline" as the reference point and lists four scenarios (Low-default period, Baseline, Strong collateral, high recovery, Cycle turns, defaults rise: 72/100/114/54 credit-risk cushion index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Common mistakes are treating high-yield spreads as simply “expensive” or ratings as guarantees. Spreads may reflect liquidity or risk appetite; ratings are opinions. Credit analysis combines cash flow, leverage, maturity structure and stress scenarios, not one metric. [4][5]

## Worked example

Suppose a loan has a 2% probability of default, a 45% loss given default and exposure of 100 yuan, giving an expected loss of 0.9 yuan. In a downturn, a 6% default rate and lower recovery lift expected loss to roughly 4 yuan; higher risk premia and provisions help the bank absorb the loss ahead of time.

| Scenario | Value (credit-risk cushion index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Low-default period | 72 | -28 | -28.0% |
| Baseline | 100 | 0 | 0.0% |
| Strong collateral, high recovery | 114 | +14 | 14.0% |
| Cycle turns, defaults rise | 54 | -46 | -46.0% |

Taking Baseline (100 credit-risk cushion index points) as the baseline, Strong collateral, high recovery is 114: the difference is 114 − 100 = +14 (credit-risk cushion index points), or (+14 ÷ 100) × 100% = 14.0%; Cycle turns, defaults rise is 54, a difference of 54 − 100 = -46 (credit-risk cushion index points), or (-46 ÷ 100) × 100% = -46.0%. Credit risk should be read as expected loss from the product of PD, LGD and EAD, plus cyclical risk premium and uncertainty; default rates or ratings alone understate losses in a downturn.

The table for "Credit Risk and Default Models: Probability of Default, Loss Given Default and Credit Premia" recomputes teaching assumptions in credit-risk cushion index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Probability of Default", "Loss Given Default" and "Credit Risk Premium", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: FIN-030 (Financial Stability); related reading: FIN-013 (Risk Premium); FIN-014 (The Law of One Price and No-Arbitrage).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Credit Risk and Default Models: Probability of Default, Loss Given Default and Credit Premia"; figures 2 and 3 use one set of teaching assumptions in credit-risk cushion index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="fin-074-en-1-title fin-074-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-074-en-1-title">Credit Risk and Default Models: Probability of Default, Loss Given Default and Credit Premia Figure 1</title>
    <desc id="fin-074-en-1-desc">Figure 1 shows the mechanism chain in &quot;Credit Risk and Default Models: Probability of Default, Loss Given Default and Credit Premia&quot;: Probability of default, Loss given default, Exposure at default, Expected loss &amp; risk premium; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Probability</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">of default</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Loss given</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">default</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Exposure at</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">default</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Expected loss</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">&amp; risk</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Probability → Loss given → Exposure at → Expected loss</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Probability of default&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-074-en-2-title fin-074-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-074-en-2-title">Credit Risk and Default Models: Probability of Default, Loss Given Default and Credit Premia Figure 2</title>
    <desc id="fin-074-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Credit Risk and Default Models: Probability of Default, Loss Given Default and Credit Premia&quot;: Low-default period 72, Baseline 100, Strong collateral, high recovery 114, Cycle turns, defaults rise 54, in credit-risk cushion index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Low-default period</text>
    <rect x="180" y="68" width="107" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="293" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">72</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Strong collateral,</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Cycle turns,</text>
    <rect x="180" y="200" width="81" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="267" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">54</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (72 / 100 / 114 / 54). Unit: credit-risk cushion index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-074-en-3-title fin-074-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-074-en-3-title">Credit Risk and Default Models: Probability of Default, Loss Given Default and Credit Premia Figure 3</title>
    <desc id="fin-074-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Credit Risk and Default Models: Probability of Default, Loss Given Default and Credit Premia&quot;: Low-default period 72, Baseline 100, Strong collateral, high recovery 114, Cycle turns, defaults rise 54, baseline 100, in credit-risk cushion index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="144" width="56" height="76" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="137" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">72</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Low-default</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">period</text>
    <rect x="145" y="88" width="56" height="132" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="81" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Strong</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">collateral,</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">54</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Cycle</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">turns,</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: credit-risk cushion index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-074-en-4-title fin-074-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-074-en-4-title">Credit Risk and Default Models: Probability of Default, Loss Given Default and Credit Premia Figure 4</title>
    <desc id="fin-074-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Credit Risk and Default Models: Probability of Default, Loss Given Default and Credit Premia&quot; in two columns: the left covers &quot;Probability of default&quot;, &quot;Loss given default&quot;, &quot;Exposure at default&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Probability of default&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Loss given</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">default&quot; to &quot;Exposure at</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Credit risk should be read</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">as expected loss from the</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Expected loss &amp; risk premium&quot;</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Loss given default&quot;, so</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Probability of default&quot; → &quot;Expected loss &amp; risk premium&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Probability of default" to "Expected loss & risk premium" as a conditional chain. If someone sees improvement in "Probability of default" and concludes that "Expected loss & risk premium" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Low-default period" with "Strong collateral, high recovery": how do Loss given default and Exposure at default change, and how do those changes push Expected loss & risk premium to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Strong collateral, high recovery).** The worked example gives Low-default period 72, Baseline 100, Strong collateral, high recovery 114 and Cycle turns, defaults rise 54 (unit: credit-risk cushion index points). Compute the gap and percentage change of Strong collateral, high recovery versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Cycle turns, defaults rise).** Compute the gap and ratio between Cycle turns, defaults rise 54 and Low-default period 72 (ratio to two decimals), then compute the percentage change of Cycle turns, defaults rise versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "BIS statistics" (BIS). What kind of claim about "Probability of default" or "Loss given default" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 72, 100, 114 and 54 (Low-default period, Baseline, Strong collateral, high recovery, Cycle turns, defaults rise; unit: credit-risk cushion index points). What type of evidence are these numbers? If a report says the Cycle turns, defaults rise scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Credit risk should be read as expected loss from the product of PD, LGD and EAD, plus cyclical risk premium and uncertainty; default rates or ratings alone understate losses in a downturn." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes FIN-013 ("Risk Premium"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Loss given default → Exposure at default" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Expected loss & risk premium" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Credit risk should be read as expected loss from the product of PD, LGD and EAD, plus cyclical risk premium and uncertainty; default rates or ratings alone understate losses in a downturn." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Cycle turns, defaults rise (54 credit-risk cushion index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Probability of default" → "Loss given default" → "Exposure at default" → "Expected loss & risk premium"; unless "Loss given default" or "Exposure at default" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Low-default period", the combination of Loss given default and Exposure at default leaves Expected loss & risk premium at 72 (credit-risk cushion index points); under "Strong collateral, high recovery" both improve and Expected loss & risk premium reaches 114. The chain breaks if Loss given default is offset by an external institutional or price shock, or if Exposure at default cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 114 − 100 = +14 (credit-risk cushion index points); percentage change (+14 ÷ 100) × 100% = 14.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 54 − 72 = -18 (credit-risk cushion index points); ratio 54 ÷ 72 ≈ 0.75; versus baseline (54 − 100) ÷ 100 × 100% = -46.0%. Cycle turns, defaults rise (54) is above the lowest Low-default period (72); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Probability of default" and "Loss given default". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Exposure at default" to "Expected loss & risk premium", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in credit-risk cushion index points with Cycle turns, defaults rise set to 54, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Expected loss & risk premium; (ii) the unit (credit-risk cushion index points) and baseline scenario (Baseline, baseline value 100); (iii) the four scenario labels and values (Low-default period, Baseline, Strong collateral, high recovery, Cycle turns, defaults rise); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Probability of default" that moves both "Loss given default" and "Expected loss & risk premium", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Exposure at default". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Expected loss & risk premium should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Loss given default" and "Exposure at default" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the credit-risk cushion index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Loss given default" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Exposure at default" are comparable; and (iii) whether the measurement convention and baseline (100) for credit-risk cushion index points are consistent. Conditional hypothesis: if these three conditions hold, then "Credit risk should be read as expected loss from the product of PD, LGD and EAD, plus cyclical risk premium and uncertainty; default rates or ratings alone understate losses in a downturn."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (credit-risk cushion index points), baseline (Baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 114 − 100 = +14, 14.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] BIS statistics (BIS) | checks definitions, conventions or institutional background for "Probability of default" and "Loss given default"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10) (FRED) | checks institutional facts and measurement conventions behind "Loss given default" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Principles of Finance (OpenStax, Rice University) | checks evidence or measurement conventions linking "Exposure at default" to "Expected loss & risk premium"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] 10-Year minus 2-Year Treasury Constant Maturity (T10Y2Y) (FRED) | offers alternative explanations, cross-case context or background for "Expected loss & risk premium"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] About the IMF (IMF) | adds research background and further-reading leads on "Probability of default"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Credit Risk and Default Models: Probability of Default, Loss Given Default and Credit Premia", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-002-01"></div>

## Sources

1. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10> (accessed 2026-12-22)
3. Dahlquist, Julie; Knight, Rainford; Cooper, E. Bracy; et al.. *Principles of Finance*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/1-why-it-matters> (accessed 2026-12-22)
4. Federal Reserve Bank of St. Louis. *10-Year minus 2-Year Treasury Constant Maturity (T10Y2Y)*. FRED. <https://fred.stlouisfed.org/series/T10Y2Y> (accessed 2026-12-22)
5. International Monetary Fund. *About the IMF*. IMF. <https://www.imf.org/en/About> (accessed 2026-12-22)
