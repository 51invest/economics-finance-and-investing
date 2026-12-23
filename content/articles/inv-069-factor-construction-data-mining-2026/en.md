---
lang: en
title: "Factor Construction and Data Mining: Standardisation, Orthogonalisation and Multiple Testing"
slug: factor-construction-data-mining-2026
summary: "Explain factor definition, standardisation, orthogonalisation and portfolios, and data mining, the factor zoo and out-of-sample decay."
---

## Definition

Factors are characteristics or exposures explaining common variation in asset returns, such as value, momentum, size, quality, low volatility and profitability. Construction involves defining metrics (book-to-market, past 12-month return), winsorising, standardising, neutralising industry and size, sorting or estimating exposures, then building long-short portfolios.

The biggest risk is data mining: among many candidate factors, some appear significant by chance, especially with short samples, short histories and no trading costs. The “factor zoo” contains many published factors, and many decay or disappear out-of-sample; pre-registration, multiple-testing corrections, economic mechanisms and independent samples are needed. [1][2]

## Intuition

Think of factors as seasonings: try hundreds of recipes and some will taste good by luck, but without knowing ingredients and heat, they may fail another day. A factor needs a risk-compensation or behavioural explanation, not just a backtest. [2][3]

## Formal expression

Factor correlation, turnover, capacity and crowding determine investability; multi-factor blends diversify single-factor failure, but if factors are highly correlated or share one style, diversification is limited. Trading costs, short-sale constraints and impact can eat paper returns; factor timing is hard. [3][4]

Mapped onto this article's chain, the relation runs "Factor definition → Preprocessing and orthogonalisation → Multiple testing → Out-of-sample factor returns". The teaching example takes "Single-factor baseline" as the reference point and lists four scenarios (Data-mined overfit, Single-factor baseline, Pre-registration with economics, Unadjusted multiple testing: 58/100/112/46 factor-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Factor definition → Preprocessing and orthogonalisation → Multiple testing → Out-of-sample factor returns". The teaching example takes "Single-factor baseline" as the reference point and lists four scenarios (Data-mined overfit, Single-factor baseline, Pre-registration with economics, Unadjusted multiple testing: 58/100/112/46 factor-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Factor definition → Preprocessing and orthogonalisation → Multiple testing → Out-of-sample factor returns". The teaching example takes "Single-factor baseline" as the reference point and lists four scenarios (Data-mined overfit, Single-factor baseline, Pre-registration with economics, Unadjusted multiple testing: 58/100/112/46 factor-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Factor definition → Preprocessing and orthogonalisation → Multiple testing → Out-of-sample factor returns". The teaching example takes "Single-factor baseline" as the reference point and lists four scenarios (Data-mined overfit, Single-factor baseline, Pre-registration with economics, Unadjusted multiple testing: 58/100/112/46 factor-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Factor definition → Preprocessing and orthogonalisation → Multiple testing → Out-of-sample factor returns". The teaching example takes "Single-factor baseline" as the reference point and lists four scenarios (Data-mined overfit, Single-factor baseline, Pre-registration with economics, Unadjusted multiple testing: 58/100/112/46 factor-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Factor definition → Preprocessing and orthogonalisation → Multiple testing → Out-of-sample factor returns". The teaching example takes "Single-factor baseline" as the reference point and lists four scenarios (Data-mined overfit, Single-factor baseline, Pre-registration with economics, Unadjusted multiple testing: 58/100/112/46 factor-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Factor definition → Preprocessing and orthogonalisation → Multiple testing → Out-of-sample factor returns". The teaching example takes "Single-factor baseline" as the reference point and lists four scenarios (Data-mined overfit, Single-factor baseline, Pre-registration with economics, Unadjusted multiple testing: 58/100/112/46 factor-credibility index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Common mistakes are treating a significant backtest factor as a stable return source or confusing factor exposure with stock-picking skill. Use out-of-sample tests, disclose multiple testing, control exposures and costs, and understand factor behaviour across macro regimes. [4][5]

## Worked example

Suppose a researcher tests 200 factor combinations over 10 years and reports the highest Sharpe ratio. Even without a true factor, 200 trials can produce an apparently significant result; credibility rises with an economic mechanism, pre-registration and independent replication, while unadjusted multiple testing is likely to decay out of sample.

| Scenario | Value (factor-credibility index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Data-mined overfit | 58 | -42 | -42.0% |
| Single-factor baseline | 100 | 0 | 0.0% |
| Pre-registration with economics | 112 | +12 | 12.0% |
| Unadjusted multiple testing | 46 | -54 | -54.0% |

Taking Single-factor baseline (100 factor-credibility index points) as the baseline, Pre-registration with economics is 112: the difference is 112 − 100 = +12 (factor-credibility index points), or (+12 ÷ 100) × 100% = 12.0%; Unadjusted multiple testing is 46, a difference of 46 − 100 = -54 (factor-credibility index points), or (-54 ÷ 100) × 100% = -54.0%. Factor research easily mistakes data mining for discovery; credibility requires economic logic, pre-registration, multiple-testing correction and out-of-sample replication, not backtest Sharpe alone.

The table for "Factor Construction and Data Mining: Standardisation, Orthogonalisation and Multiple Testing" recomputes teaching assumptions in factor-credibility index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Factor Construction", "Orthogonalisation" and "Factor Zoo", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: INV-040 (Factor Crowding: When the Same Alpha Becomes Collective Risk); related reading: INV-015 (Economic Interpretation of Factor Strategies); INV-016 (Interpreting Backtest Results).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Factor Construction and Data Mining: Standardisation, Orthogonalisation and Multiple Testing"; figures 2 and 3 use one set of teaching assumptions in factor-credibility index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="inv-069-en-1-title inv-069-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-069-en-1-title">Factor Construction and Data Mining: Standardisation, Orthogonalisation and Multiple Testing Figure 1</title>
    <desc id="inv-069-en-1-desc">Figure 1 shows the mechanism chain in &quot;Factor Construction and Data Mining: Standardisation, Orthogonalisation and Multiple Testing&quot;: Factor definition, Preprocessing and orthogonalisation, Multiple testing, Out-of-sample factor returns; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Factor</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">definition</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Preprocessing</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Multiple</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">testing</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Out-of-sample</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">factor</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Factor → Preprocessing → Multiple → Out-of-sample</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Factor definition&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-069-en-2-title inv-069-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-069-en-2-title">Factor Construction and Data Mining: Standardisation, Orthogonalisation and Multiple Testing Figure 2</title>
    <desc id="inv-069-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Factor Construction and Data Mining: Standardisation, Orthogonalisation and Multiple Testing&quot;: Data-mined overfit 58, Single-factor baseline 100, Pre-registration with economics 112, Unadjusted multiple testing 46, in factor-credibility index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Data-mined overfit</text>
    <rect x="180" y="68" width="88" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="274" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">58</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Single-factor</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Pre-registration</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Unadjusted multiple</text>
    <rect x="180" y="200" width="70" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="256" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">46</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (58 / 100 / 112 / 46). Unit: factor-credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-069-en-3-title inv-069-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-069-en-3-title">Factor Construction and Data Mining: Standardisation, Orthogonalisation and Multiple Testing Figure 3</title>
    <desc id="inv-069-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Factor Construction and Data Mining: Standardisation, Orthogonalisation and Multiple Testing&quot;: Data-mined overfit 58, Single-factor baseline 100, Pre-registration with economics 112, Unadjusted multiple testing 46, baseline 100, in factor-credibility index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="158" width="56" height="62" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="151" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">58</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Data-mined</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">overfit</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Single-factor</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Pre-registration</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">with</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">46</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Unadjusted</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">multiple</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: factor-credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-069-en-4-title inv-069-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-069-en-4-title">Factor Construction and Data Mining: Standardisation, Orthogonalisation and Multiple Testing Figure 4</title>
    <desc id="inv-069-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Factor Construction and Data Mining: Standardisation, Orthogonalisation and Multiple Testing&quot; in two columns: the left covers &quot;Factor definition&quot;, &quot;Preprocessing and orthogonalisation&quot;, &quot;Multiple testing&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Factor definition&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">&quot;Preprocessing and</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Factor research easily</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">mistakes data mining for</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Out-of-sample factor returns&quot;</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Preprocessing and</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Factor definition&quot; → &quot;Out-of-sample factor returns&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Factor definition" to "Out-of-sample factor returns" as a conditional chain. If someone sees improvement in "Factor definition" and concludes that "Out-of-sample factor returns" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Data-mined overfit" with "Pre-registration with economics": how do Preprocessing and orthogonalisation and Multiple testing change, and how do those changes push Out-of-sample factor returns to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Pre-registration with economics).** The worked example gives Data-mined overfit 58, Single-factor baseline 100, Pre-registration with economics 112 and Unadjusted multiple testing 46 (unit: factor-credibility index points). Compute the gap and percentage change of Pre-registration with economics versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Unadjusted multiple testing).** Compute the gap and ratio between Unadjusted multiple testing 46 and Data-mined overfit 58 (ratio to two decimals), then compute the percentage change of Unadjusted multiple testing versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "S&P 500 (SP500)" (FRED). What kind of claim about "Factor definition" or "Preprocessing and orthogonalisation" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 58, 100, 112 and 46 (Data-mined overfit, Single-factor baseline, Pre-registration with economics, Unadjusted multiple testing; unit: factor-credibility index points). What type of evidence are these numbers? If a report says the Unadjusted multiple testing scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Factor research easily mistakes data mining for discovery; credibility requires economic logic, pre-registration, multiple-testing correction and out-of-sample replication, not backtest Sharpe alone." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes INV-015 ("Economic Interpretation of Factor Strategies"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Preprocessing and orthogonalisation → Multiple testing" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Out-of-sample factor returns" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Factor research easily mistakes data mining for discovery; credibility requires economic logic, pre-registration, multiple-testing correction and out-of-sample replication, not backtest Sharpe alone." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Unadjusted multiple testing (46 factor-credibility index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Factor definition" → "Preprocessing and orthogonalisation" → "Multiple testing" → "Out-of-sample factor returns"; unless "Preprocessing and orthogonalisation" or "Multiple testing" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Data-mined overfit", the combination of Preprocessing and orthogonalisation and Multiple testing leaves Out-of-sample factor returns at 58 (factor-credibility index points); under "Pre-registration with economics" both improve and Out-of-sample factor returns reaches 112. The chain breaks if Preprocessing and orthogonalisation is offset by an external institutional or price shock, or if Multiple testing cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (factor-credibility index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 46 − 58 = -12 (factor-credibility index points); ratio 46 ÷ 58 ≈ 0.79; versus baseline (46 − 100) ÷ 100 × 100% = -54.0%. Unadjusted multiple testing (46) is above the lowest Data-mined overfit (58); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Factor definition" and "Preprocessing and orthogonalisation". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Multiple testing" to "Out-of-sample factor returns", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in factor-credibility index points with Unadjusted multiple testing set to 46, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Out-of-sample factor returns; (ii) the unit (factor-credibility index points) and baseline scenario (Single-factor baseline, baseline value 100); (iii) the four scenario labels and values (Data-mined overfit, Single-factor baseline, Pre-registration with economics, Unadjusted multiple testing); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Factor definition" that moves both "Preprocessing and orthogonalisation" and "Out-of-sample factor returns", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Multiple testing". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Out-of-sample factor returns should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Preprocessing and orthogonalisation" and "Multiple testing" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the factor-credibility index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Preprocessing and orthogonalisation" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Multiple testing" are comparable; and (iii) whether the measurement convention and baseline (100) for factor-credibility index points are consistent. Conditional hypothesis: if these three conditions hold, then "Factor research easily mistakes data mining for discovery; credibility requires economic logic, pre-registration, multiple-testing correction and out-of-sample replication, not backtest Sharpe alone."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (factor-credibility index points), baseline (Single-factor baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] S&P 500 (SP500) (FRED) | checks definitions, conventions or institutional background for "Factor definition" and "Preprocessing and orthogonalisation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] NBER Working Papers and History (NBER) | checks institutional facts and measurement conventions behind "Preprocessing and orthogonalisation" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] EDGAR Full-Text Search (SEC) | checks evidence or measurement conventions linking "Multiple testing" to "Out-of-sample factor returns"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Principles of Finance (OpenStax, Rice University) | offers alternative explanations, cross-case context or background for "Out-of-sample factor returns"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] World Bank Open Data (World Bank) | adds research background and further-reading leads on "Factor definition"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Factor Construction and Data Mining: Standardisation, Orthogonalisation and Multiple Testing", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-046-02"></div>

## Sources

1. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500> (accessed 2026-12-22)
2. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
3. U.S. Securities and Exchange Commission. *EDGAR Full-Text Search*. SEC. <https://www.sec.gov/edgar/search/> (accessed 2026-12-22)
4. Dahlquist, Julie; Knight, Rainford; Cooper, E. Bracy; et al.. *Principles of Finance*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/1-why-it-matters> (accessed 2026-12-22)
5. World Bank. *World Bank Open Data*. World Bank. <https://data.worldbank.org/> (accessed 2026-12-22)
