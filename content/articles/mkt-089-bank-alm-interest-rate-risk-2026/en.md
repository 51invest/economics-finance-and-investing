---
lang: en
title: "Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers"
slug: bank-alm-interest-rate-risk-2026
summary: "Explain bank ALM rate-repricing gaps, economic-value sensitivity, liquidity coverage and stress testing, and the role of deposit behaviour."
---

## Definition

Bank asset–liability management (ALM) coordinates asset and liability maturity, rate and liquidity profiles to control net interest margin volatility and net worth risk. The repricing gap compares assets and liabilities repricing within a period; the duration gap measures differences in duration, with rate moves magnified through the economic value of equity.

Deposit behaviour is central: core deposits are stable and reprice slowly, while demand and time deposits differ in maturity; if deposits leave or costs rise, banks turn to wholesale funding or asset sales. The liquidity coverage ratio (LCR) requires enough high-quality liquid assets for a 30-day stress, and the net stable funding ratio (NSFR) constrains long-term funding match. [1][2]

## Intuition

Think of bank ALM as a household with a fixed-rate mortgage and floating deposits: long fixed assets and short floating liabilities mean funding costs rise faster than asset yields when rates rise, compressing margins; if depositors also withdraw, assets must be sold, so duration gap and liquidity risk erupt together. [2][3]

## Formal expression

Stress tests should cover large rate moves, deposit outflows, asset discounts, frozen wholesale funding and credit losses; models need prepayment, deposit repricing and behavioural assumptions. Higher rates do not always help banks—it depends on repricing speed and market pricing; unrealised losses on held-to-maturity bonds can hit capital and confidence. [3][4]

Mapped onto this article's chain, the relation runs "Interest-rate risk → Duration gap → Liquidity buffer → Bank NIM and capital". The teaching example takes "ALM baseline" as the reference point and lists four scenarios (Sharp rate rise, ALM baseline, Short-end hedge plus buffer, Deposit outflow overlap: 64/100/112/48 bank-ALM resilience index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Interest-rate risk → Duration gap → Liquidity buffer → Bank NIM and capital". The teaching example takes "ALM baseline" as the reference point and lists four scenarios (Sharp rate rise, ALM baseline, Short-end hedge plus buffer, Deposit outflow overlap: 64/100/112/48 bank-ALM resilience index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Interest-rate risk → Duration gap → Liquidity buffer → Bank NIM and capital". The teaching example takes "ALM baseline" as the reference point and lists four scenarios (Sharp rate rise, ALM baseline, Short-end hedge plus buffer, Deposit outflow overlap: 64/100/112/48 bank-ALM resilience index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Interest-rate risk → Duration gap → Liquidity buffer → Bank NIM and capital". The teaching example takes "ALM baseline" as the reference point and lists four scenarios (Sharp rate rise, ALM baseline, Short-end hedge plus buffer, Deposit outflow overlap: 64/100/112/48 bank-ALM resilience index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Interest-rate risk → Duration gap → Liquidity buffer → Bank NIM and capital". The teaching example takes "ALM baseline" as the reference point and lists four scenarios (Sharp rate rise, ALM baseline, Short-end hedge plus buffer, Deposit outflow overlap: 64/100/112/48 bank-ALM resilience index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Interest-rate risk → Duration gap → Liquidity buffer → Bank NIM and capital". The teaching example takes "ALM baseline" as the reference point and lists four scenarios (Sharp rate rise, ALM baseline, Short-end hedge plus buffer, Deposit outflow overlap: 64/100/112/48 bank-ALM resilience index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Interest-rate risk → Duration gap → Liquidity buffer → Bank NIM and capital". The teaching example takes "ALM baseline" as the reference point and lists four scenarios (Sharp rate rise, ALM baseline, Short-end hedge plus buffer, Deposit outflow overlap: 64/100/112/48 bank-ALM resilience index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Common mistakes are assuming banks benefit from every rate rise or treating held-to-maturity book values as risk-free. Margin effects depend on the repricing gap, capital effects on AOCI and duration; liquidity risk can erupt while capital ratios still look adequate. [4][5]

## Worked example

Suppose a bank has asset duration of 5 years and liability duration of 2, a duration gap of 3 years. A 150-basis-point rate rise lowers asset values more than liabilities and erodes equity; interest-rate swaps shorten asset duration and liquid buffers help, but simultaneous deposit outflows can still strain liquidity.

| Scenario | Value (bank-ALM resilience index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Sharp rate rise | 64 | -36 | -36.0% |
| ALM baseline | 100 | 0 | 0.0% |
| Short-end hedge plus buffer | 112 | +12 | 12.0% |
| Deposit outflow overlap | 48 | -52 | -52.0% |

Taking ALM baseline (100 bank-ALM resilience index points) as the baseline, Short-end hedge plus buffer is 112: the difference is 112 − 100 = +12 (bank-ALM resilience index points), or (+12 ÷ 100) × 100% = 12.0%; Deposit outflow overlap is 48, a difference of 48 − 100 = -52 (bank-ALM resilience index points), or (-52 ÷ 100) × 100% = -52.0%. Bank asset-liability management must address duration gap, liquidity buffers and deposit stability together; interest-rate and liquidity risks reinforce each other and cannot be captured by a single duration or ratio metric.

The table for "Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers" recomputes teaching assumptions in bank-ALM resilience index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Asset–Liability Management", "Repricing Gap" and "Liquidity Buffer", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: FIN-030 (Financial Stability); related reading: MKT-008 (Bank Wealth-Management and Trust Products); MKT-023 (Insurance and Retirement Products).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers"; figures 2 and 3 use one set of teaching assumptions in bank-ALM resilience index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="mkt-089-en-1-title mkt-089-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-089-en-1-title">Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers Figure 1</title>
    <desc id="mkt-089-en-1-desc">Figure 1 shows the mechanism chain in &quot;Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers&quot;: Interest-rate risk, Duration gap, Liquidity buffer, Bank NIM and capital; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Interest-rate</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">risk</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Duration gap</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Liquidity</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">buffer</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Bank NIM and</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">capital</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Interest-rate → Duration gap → Liquidity → Bank NIM and</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Interest-rate risk&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-089-en-2-title mkt-089-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-089-en-2-title">Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers Figure 2</title>
    <desc id="mkt-089-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers&quot;: Sharp rate rise 64, ALM baseline 100, Short-end hedge plus buffer 112, Deposit outflow overlap 48, in bank-ALM resilience index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Sharp rate rise</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">ALM baseline</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Short-end hedge plus</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Deposit outflow</text>
    <rect x="180" y="200" width="73" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="259" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 100 / 112 / 48). Unit: bank-ALM resilience index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-089-en-3-title mkt-089-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-089-en-3-title">Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers Figure 3</title>
    <desc id="mkt-089-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers&quot;: Sharp rate rise 64, ALM baseline 100, Short-end hedge plus buffer 112, Deposit outflow overlap 48, baseline 100, in bank-ALM resilience index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="150" width="56" height="70" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="143" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Sharp</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">rate rise</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">ALM</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Short-end</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">hedge</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Deposit</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">outflow</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: bank-ALM resilience index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-089-en-4-title mkt-089-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-089-en-4-title">Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers Figure 4</title>
    <desc id="mkt-089-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers&quot; in two columns: the left covers &quot;Interest-rate risk&quot;, &quot;Duration gap&quot;, &quot;Liquidity buffer&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Interest-rate risk&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Duration</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">gap&quot; to &quot;Liquidity buffer&quot; is</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Bank asset-liability</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">management must address</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Bank NIM and capital&quot; changes</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Duration gap&quot;, so &quot;Liquidity</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Interest-rate risk&quot; → &quot;Bank NIM and capital&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Interest-rate risk" to "Bank NIM and capital" as a conditional chain. If someone sees improvement in "Interest-rate risk" and concludes that "Bank NIM and capital" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Sharp rate rise" with "Short-end hedge plus buffer": how do Duration gap and Liquidity buffer change, and how do those changes push Bank NIM and capital to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Short-end hedge plus buffer).** The worked example gives Sharp rate rise 64, ALM baseline 100, Short-end hedge plus buffer 112 and Deposit outflow overlap 48 (unit: bank-ALM resilience index points). Compute the gap and percentage change of Short-end hedge plus buffer versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Deposit outflow overlap).** Compute the gap and ratio between Deposit outflow overlap 48 and Sharp rate rise 64 (ratio to two decimals), then compute the percentage change of Deposit outflow overlap versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "BIS statistics" (BIS). What kind of claim about "Interest-rate risk" or "Duration gap" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 100, 112 and 48 (Sharp rate rise, ALM baseline, Short-end hedge plus buffer, Deposit outflow overlap; unit: bank-ALM resilience index points). What type of evidence are these numbers? If a report says the Deposit outflow overlap scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Bank asset-liability management must address duration gap, liquidity buffers and deposit stability together; interest-rate and liquidity risks reinforce each other and cannot be captured by a single duration or ratio metric." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes MKT-008 ("Bank Wealth-Management and Trust Products"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Duration gap → Liquidity buffer" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Bank NIM and capital" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Bank asset-liability management must address duration gap, liquidity buffers and deposit stability together; interest-rate and liquidity risks reinforce each other and cannot be captured by a single duration or ratio metric." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Deposit outflow overlap (48 bank-ALM resilience index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Interest-rate risk" → "Duration gap" → "Liquidity buffer" → "Bank NIM and capital"; unless "Duration gap" or "Liquidity buffer" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Sharp rate rise", the combination of Duration gap and Liquidity buffer leaves Bank NIM and capital at 64 (bank-ALM resilience index points); under "Short-end hedge plus buffer" both improve and Bank NIM and capital reaches 112. The chain breaks if Duration gap is offset by an external institutional or price shock, or if Liquidity buffer cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (bank-ALM resilience index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 64 = -16 (bank-ALM resilience index points); ratio 48 ÷ 64 ≈ 0.75; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Deposit outflow overlap (48) is above the lowest Sharp rate rise (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Interest-rate risk" and "Duration gap". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Liquidity buffer" to "Bank NIM and capital", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in bank-ALM resilience index points with Deposit outflow overlap set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Bank NIM and capital; (ii) the unit (bank-ALM resilience index points) and baseline scenario (ALM baseline, baseline value 100); (iii) the four scenario labels and values (Sharp rate rise, ALM baseline, Short-end hedge plus buffer, Deposit outflow overlap); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Interest-rate risk" that moves both "Duration gap" and "Bank NIM and capital", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Liquidity buffer". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Bank NIM and capital should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Duration gap" and "Liquidity buffer" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the bank-ALM resilience index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Duration gap" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Liquidity buffer" are comparable; and (iii) whether the measurement convention and baseline (100) for bank-ALM resilience index points are consistent. Conditional hypothesis: if these three conditions hold, then "Bank asset-liability management must address duration gap, liquidity buffers and deposit stability together; interest-rate and liquidity risks reinforce each other and cannot be captured by a single duration or ratio metric."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (bank-ALM resilience index points), baseline (ALM baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] BIS statistics (BIS) | checks definitions, conventions or institutional background for "Interest-rate risk" and "Duration gap"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] FDIC: Historical Timeline (FDIC) | checks institutional facts and measurement conventions behind "Duration gap" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] History of the Federal Reserve System (Federal Reserve Board) | checks evidence or measurement conventions linking "Liquidity buffer" to "Bank NIM and capital"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10) (FRED) | offers alternative explanations, cross-case context or background for "Bank NIM and capital"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] European Central Bank (ECB) | adds research background and further-reading leads on "Interest-rate risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-006-02"></div>

## Sources

1. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
2. Federal Deposit Insurance Corporation. *FDIC: Historical Timeline*. FDIC. <https://www.fdic.gov/about/history/> (accessed 2026-12-22)
3. Board of Governors of the Federal Reserve System. *History of the Federal Reserve System*. Federal Reserve Board. <https://www.federalreserve.gov/aboutthefed/history.htm> (accessed 2026-12-22)
4. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10> (accessed 2026-12-22)
5. European Central Bank. *European Central Bank*. ECB. <https://www.ecb.europa.eu/home/html/index.en.html> (accessed 2026-12-22)
