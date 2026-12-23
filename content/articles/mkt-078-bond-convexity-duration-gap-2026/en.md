---
lang: en
title: "Bond Convexity and Duration Gaps: Price–Yield Non-linearity, Immunisation and Limits"
slug: bond-convexity-duration-gap-2026
summary: "Explain the duration and convexity approximation to bond price changes, the value of convexity for large rate moves, and the assumptions and failure conditions of portfolio immunisation."
---

## Definition

Bond prices move inversely with yield to maturity, but not in a straight line: the price gain from a fall in yield is usually larger than the loss from an equal rise. Modified duration measures first-order sensitivity to yield, while convexity measures curvature, the bend of the price–yield curve [1][2].

Plain fixed-coupon bonds without options have positive convexity; callable or putable bonds can have negative convexity near exercise. Portfolio immunisation tries to match asset and liability duration and convexity so that small rate changes roughly offset in net value; it relies on assumptions about reinvestment yields, cash-flow timing and parallel yield-curve shifts [2][4]. [1][2]

## Intuition

Think of the price–yield curve as a slide: duration is its slope at the current point and convexity its curvature; a steeper slope carries you farther when yields fall, and curvature makes the uphill loss smaller than the downhill gain, creating asymmetric protection. [2][3]

## Formal expression

A second-order approximation is $\frac{\Delta P}{P} \approx -D^* \Delta y + \frac{1}{2} C (\Delta y)^2$, where $D^*$ is modified duration, $C$ convexity and $\Delta y$ the yield change. With $D^*=5$, $C=0.6$ and $\Delta y=+1\%$, the linear term is −5.0% and the convexity term +0.03%, giving about −4.97%; for $\Delta y=-1\%$ it is about +5.03%. These are teaching assumptions, not observed values for any bond [1][3][5]. [3][4]

Mapped onto this article's chain, the relation runs "Yield change → Duration approximation → Convexity correction → Bond price & immunisation". The teaching example takes "Baseline small move" as the reference point and lists four scenarios (Sharp yield rise, Baseline small move, Yield fall, convexity gain, Immunisation fails: 68/100/108/52 bond-price index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Yield change → Duration approximation → Convexity correction → Bond price & immunisation". The teaching example takes "Baseline small move" as the reference point and lists four scenarios (Sharp yield rise, Baseline small move, Yield fall, convexity gain, Immunisation fails: 68/100/108/52 bond-price index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Yield change → Duration approximation → Convexity correction → Bond price & immunisation". The teaching example takes "Baseline small move" as the reference point and lists four scenarios (Sharp yield rise, Baseline small move, Yield fall, convexity gain, Immunisation fails: 68/100/108/52 bond-price index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Yield change → Duration approximation → Convexity correction → Bond price & immunisation". The teaching example takes "Baseline small move" as the reference point and lists four scenarios (Sharp yield rise, Baseline small move, Yield fall, convexity gain, Immunisation fails: 68/100/108/52 bond-price index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Yield change → Duration approximation → Convexity correction → Bond price & immunisation". The teaching example takes "Baseline small move" as the reference point and lists four scenarios (Sharp yield rise, Baseline small move, Yield fall, convexity gain, Immunisation fails: 68/100/108/52 bond-price index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Yield change → Duration approximation → Convexity correction → Bond price & immunisation". The teaching example takes "Baseline small move" as the reference point and lists four scenarios (Sharp yield rise, Baseline small move, Yield fall, convexity gain, Immunisation fails: 68/100/108/52 bond-price index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Yield change → Duration approximation → Convexity correction → Bond price & immunisation". The teaching example takes "Baseline small move" as the reference point and lists four scenarios (Sharp yield rise, Baseline small move, Yield fall, convexity gain, Immunisation fails: 68/100/108/52 bond-price index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Conditions include parallel yield-curve shifts, fixed cash flows, no credit or liquidity shocks and reinvestment at the same yield. If the curve twists, credit spreads widen, embedded options alter cash flows or inflation rises, duration–convexity matching fails; long duration and high convexity can still bring material net-value drawdowns when rates rise quickly [3][4]. [4][5]

## Worked example

Suppose a 10-year bond has a modified duration of 8 and convexity of 70. A 100-basis-point yield rise lowers price by about 8% under duration, with convexity making the actual fall slightly smaller; a 100-point fall produces a slightly larger gain. If asset-liability matching stops at first-order duration, large rate moves or cash-flow shifts break immunisation.

| Scenario | Value (bond-price index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Sharp yield rise | 68 | -32 | -32.0% |
| Baseline small move | 100 | 0 | 0.0% |
| Yield fall, convexity gain | 108 | +8 | 8.0% |
| Immunisation fails | 52 | -48 | -48.0% |

Taking Baseline small move (100 bond-price index points) as the baseline, Yield fall, convexity gain is 108: the difference is 108 − 100 = +8 (bond-price index points), or (+8 ÷ 100) × 100% = 8.0%; Immunisation fails is 52, a difference of 52 − 100 = -48 (bond-price index points), or (-48 ÷ 100) × 100% = -48.0%. Duration is first-order rate sensitivity while convexity captures non-linearity in large moves; bond portfolio management must weigh cash-flow matching, reinvestment risk and the cost of convexity.

The table for "Bond Convexity and Duration Gaps: Price–Yield Non-linearity, Immunisation and Limits" recomputes teaching assumptions in bond-price index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are assuming “same duration means same risk” or “more convexity always wins with no cost”. Convexity protection costs a higher price or lower yield, and bonds differ in yield definition, accrued interest, credit and liquidity; one duration number is not enough to compare them. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Convexity", "Modified Duration" and "Immunisation", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: FIN-010 (Simple and Compound Interest); related reading: MKT-004 (Bond Rights and Cash Flows); MKT-038 (Credit Spreads, Duration and Recovery).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Bond Convexity and Duration Gaps: Price–Yield Non-linearity, Immunisation and Limits"; figures 2 and 3 use one set of teaching assumptions in bond-price index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="mkt-078-en-1-title mkt-078-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-078-en-1-title">Bond Convexity and Duration Gaps: Price–Yield Non-linearity, Immunisation and Limits Figure 1</title>
    <desc id="mkt-078-en-1-desc">Figure 1 shows the mechanism chain in &quot;Bond Convexity and Duration Gaps: Price–Yield Non-linearity, Immunisation and Limits&quot;: Yield change, Duration approximation, Convexity correction, Bond price &amp; immunisation; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Yield change</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Duration</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">approximation</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Convexity</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">correction</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Bond price &amp;</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">immunisation</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Yield change → Duration → Convexity → Bond price &amp;</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Yield change&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-078-en-2-title mkt-078-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-078-en-2-title">Bond Convexity and Duration Gaps: Price–Yield Non-linearity, Immunisation and Limits Figure 2</title>
    <desc id="mkt-078-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Bond Convexity and Duration Gaps: Price–Yield Non-linearity, Immunisation and Limits&quot;: Sharp yield rise 68, Baseline small move 100, Yield fall, convexity gain 108, Immunisation fails 52, in bond-price index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Sharp yield rise</text>
    <rect x="180" y="68" width="107" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="293" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">68</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline small move</text>
    <rect x="180" y="112" width="157" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="343" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Yield fall,</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">108</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Immunisation fails</text>
    <rect x="180" y="200" width="82" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="268" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">52</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (68 / 100 / 108 / 52). Unit: bond-price index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-078-en-3-title mkt-078-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-078-en-3-title">Bond Convexity and Duration Gaps: Price–Yield Non-linearity, Immunisation and Limits Figure 3</title>
    <desc id="mkt-078-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Bond Convexity and Duration Gaps: Price–Yield Non-linearity, Immunisation and Limits&quot;: Sharp yield rise 68, Baseline small move 100, Yield fall, convexity gain 108, Immunisation fails 52, baseline 100, in bond-price index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="146" width="56" height="74" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="139" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Sharp</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">yield</text>
    <rect x="145" y="77" width="56" height="143" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="70" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">small</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">108</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Yield</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">fall,</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">52</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Immunisation</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">fails</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: bond-price index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-078-en-4-title mkt-078-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-078-en-4-title">Bond Convexity and Duration Gaps: Price–Yield Non-linearity, Immunisation and Limits Figure 4</title>
    <desc id="mkt-078-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Bond Convexity and Duration Gaps: Price–Yield Non-linearity, Immunisation and Limits&quot; in two columns: the left covers &quot;Yield change&quot;, &quot;Duration approximation&quot;, &quot;Convexity correction&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Yield change&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Duration</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">approximation&quot; to &quot;Convexity</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Duration is first-order</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">rate sensitivity while</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Bond price &amp; immunisation&quot;</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Duration approximation&quot;, so</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Yield change&quot; → &quot;Bond price &amp; immunisation&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Yield change" to "Bond price & immunisation" as a conditional chain. If someone sees improvement in "Yield change" and concludes that "Bond price & immunisation" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Sharp yield rise" with "Yield fall, convexity gain": how do Duration approximation and Convexity correction change, and how do those changes push Bond price & immunisation to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Yield fall, convexity gain).** The worked example gives Sharp yield rise 68, Baseline small move 100, Yield fall, convexity gain 108 and Immunisation fails 52 (unit: bond-price index points). Compute the gap and percentage change of Yield fall, convexity gain versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Immunisation fails).** Compute the gap and ratio between Immunisation fails 52 and Sharp yield rise 68 (ratio to two decimals), then compute the percentage change of Immunisation fails versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Principles of Finance" (OpenStax, Rice University). What kind of claim about "Yield change" or "Duration approximation" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 68, 100, 108 and 52 (Sharp yield rise, Baseline small move, Yield fall, convexity gain, Immunisation fails; unit: bond-price index points). What type of evidence are these numbers? If a report says the Immunisation fails scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Duration is first-order rate sensitivity while convexity captures non-linearity in large moves; bond portfolio management must weigh cash-flow matching, reinvestment risk and the cost of convexity." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes MKT-004 ("Bond Rights and Cash Flows"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Duration approximation → Convexity correction" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Bond price & immunisation" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Duration is first-order rate sensitivity while convexity captures non-linearity in large moves; bond portfolio management must weigh cash-flow matching, reinvestment risk and the cost of convexity." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Immunisation fails (52 bond-price index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Yield change" → "Duration approximation" → "Convexity correction" → "Bond price & immunisation"; unless "Duration approximation" or "Convexity correction" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Sharp yield rise", the combination of Duration approximation and Convexity correction leaves Bond price & immunisation at 68 (bond-price index points); under "Yield fall, convexity gain" both improve and Bond price & immunisation reaches 108. The chain breaks if Duration approximation is offset by an external institutional or price shock, or if Convexity correction cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 108 − 100 = +8 (bond-price index points); percentage change (+8 ÷ 100) × 100% = 8.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 52 − 68 = -16 (bond-price index points); ratio 52 ÷ 68 ≈ 0.76; versus baseline (52 − 100) ÷ 100 × 100% = -48.0%. Immunisation fails (52) is above the lowest Sharp yield rise (68); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Yield change" and "Duration approximation". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Convexity correction" to "Bond price & immunisation", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in bond-price index points with Immunisation fails set to 52, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Bond price & immunisation; (ii) the unit (bond-price index points) and baseline scenario (Baseline small move, baseline value 100); (iii) the four scenario labels and values (Sharp yield rise, Baseline small move, Yield fall, convexity gain, Immunisation fails); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Yield change" that moves both "Duration approximation" and "Bond price & immunisation", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Convexity correction". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Bond price & immunisation should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Duration approximation" and "Convexity correction" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the bond-price index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Duration approximation" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Convexity correction" are comparable; and (iii) whether the measurement convention and baseline (100) for bond-price index points are consistent. Conditional hypothesis: if these three conditions hold, then "Duration is first-order rate sensitivity while convexity captures non-linearity in large moves; bond portfolio management must weigh cash-flow matching, reinvestment risk and the cost of convexity."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (bond-price index points), baseline (Baseline small move, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 108 − 100 = +8, 8.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Principles of Finance (OpenStax, Rice University) | checks definitions, conventions or institutional background for "Yield change" and "Duration approximation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10) (FRED) | checks institutional facts and measurement conventions behind "Duration approximation" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] 10-Year minus 2-Year Treasury Constant Maturity (T10Y2Y) (FRED) | checks evidence or measurement conventions linking "Convexity correction" to "Bond price & immunisation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] History of the Treasury (U.S. Department of the Treasury) | offers alternative explanations, cross-case context or background for "Bond price & immunisation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] BIS statistics (BIS) | adds research background and further-reading leads on "Yield change"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Bond Convexity and Duration Gaps: Price–Yield Non-linearity, Immunisation and Limits", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-005-01"></div>

## Sources

1. Dahlquist, Julie; Knight, Rainford; Cooper, E. Bracy; et al.. *Principles of Finance*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/1-why-it-matters> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10> (accessed 2026-12-22)
3. Federal Reserve Bank of St. Louis. *10-Year minus 2-Year Treasury Constant Maturity (T10Y2Y)*. FRED. <https://fred.stlouisfed.org/series/T10Y2Y> (accessed 2026-12-22)
4. U.S. Department of the Treasury. *History of the Treasury*. U.S. Department of the Treasury. <https://home.treasury.gov/about/general-information/history> (accessed 2026-12-22)
5. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
