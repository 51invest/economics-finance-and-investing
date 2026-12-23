---
lang: en
title: "Seasonality and Seasonal Adjustment: YoY, MoM and Moving Holidays"
slug: seasonality-seasonal-adjustment-2026
summary: "Explain sources of seasonality, methods such as X-13, the YoY versus MoM trade-off, and effects of moving holidays and pandemics on adjustment."
---

## Definition

Seasonality is regular within-year variation from weather, calendars, holidays and production cycles, such as year-end retail, summer electricity and harvest seasons. Seasonal adjustment removes predictable variation to make monthly or quarterly changes comparable, but depends on models and revisions.

Common methods include X-13ARIMA-SEATS, moving averages and holiday regressions, producing adjusted values, trend and irregular components. YoY differences remove much seasonality but lag; MoM is timelier but sensitive to noise and adjustment; annualised monthly rates can overstate one-month moves. [1][2]

## Intuition

Think of seasonality as tides: you need the water level after removing tides to judge whether the sea is rising; if the tidal model misses the Spring Festival, leap years or pandemic calendar shifts, it mistakes holiday moves for turning points. [2][3]

## Formal expression

Moving holidays such as the Spring Festival matter in China and Asian data; adjustment must estimate holiday effects and changing weights over years. Pandemics, lockdowns and extreme weather create outliers that need treatment and disclosure. Seasonally adjusted data are revised as new observations arrive, so fix the release vintage in research. [3][4]

Mapped onto this article's chain, the relation runs "Raw monthly data → Seasonality and holiday effects → Seasonal adjustment → Year-on-year and month-on-month reading". The teaching example takes "Seasonally adjusted baseline" as the reference point and lists four scenarios (Unadjusted year-on-year, Seasonally adjusted baseline, Moving-holiday and trading-day adjustment, Over-smoothed model: 64/100/112/48 seasonal-adjustment credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Raw monthly data → Seasonality and holiday effects → Seasonal adjustment → Year-on-year and month-on-month reading". The teaching example takes "Seasonally adjusted baseline" as the reference point and lists four scenarios (Unadjusted year-on-year, Seasonally adjusted baseline, Moving-holiday and trading-day adjustment, Over-smoothed model: 64/100/112/48 seasonal-adjustment credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Raw monthly data → Seasonality and holiday effects → Seasonal adjustment → Year-on-year and month-on-month reading". The teaching example takes "Seasonally adjusted baseline" as the reference point and lists four scenarios (Unadjusted year-on-year, Seasonally adjusted baseline, Moving-holiday and trading-day adjustment, Over-smoothed model: 64/100/112/48 seasonal-adjustment credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Raw monthly data → Seasonality and holiday effects → Seasonal adjustment → Year-on-year and month-on-month reading". The teaching example takes "Seasonally adjusted baseline" as the reference point and lists four scenarios (Unadjusted year-on-year, Seasonally adjusted baseline, Moving-holiday and trading-day adjustment, Over-smoothed model: 64/100/112/48 seasonal-adjustment credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Raw monthly data → Seasonality and holiday effects → Seasonal adjustment → Year-on-year and month-on-month reading". The teaching example takes "Seasonally adjusted baseline" as the reference point and lists four scenarios (Unadjusted year-on-year, Seasonally adjusted baseline, Moving-holiday and trading-day adjustment, Over-smoothed model: 64/100/112/48 seasonal-adjustment credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Raw monthly data → Seasonality and holiday effects → Seasonal adjustment → Year-on-year and month-on-month reading". The teaching example takes "Seasonally adjusted baseline" as the reference point and lists four scenarios (Unadjusted year-on-year, Seasonally adjusted baseline, Moving-holiday and trading-day adjustment, Over-smoothed model: 64/100/112/48 seasonal-adjustment credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Raw monthly data → Seasonality and holiday effects → Seasonal adjustment → Year-on-year and month-on-month reading". The teaching example takes "Seasonally adjusted baseline" as the reference point and lists four scenarios (Unadjusted year-on-year, Seasonally adjusted baseline, Moving-holiday and trading-day adjustment, Over-smoothed model: 64/100/112/48 seasonal-adjustment credibility index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Common mistakes are treating an unadjusted MoM fall as weakening or a single adjusted month as a trend. Compare YoY, MoM, moving averages and method notes, and check revisions and outlier treatment. [4][5]

## Worked example

Suppose February retail sales fall 5% year on year because the Spring Festival shifts, while calendar-adjusted change is only 1%. Reading raw year-on-year data mistakes a moving holiday for weaker demand; a seasonal model that over-smooths the festival effect can erase genuine variation. Compare months using year-on-year, seasonally adjusted month-on-month and moving-holiday adjustments.

| Scenario | Value (seasonal-adjustment credibility index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Unadjusted year-on-year | 64 | -36 | -36.0% |
| Seasonally adjusted baseline | 100 | 0 | 0.0% |
| Moving-holiday and trading-day adjustment | 112 | +12 | 12.0% |
| Over-smoothed model | 48 | -52 | -52.0% |

Taking Seasonally adjusted baseline (100 seasonal-adjustment credibility index points) as the baseline, Moving-holiday and trading-day adjustment is 112: the difference is 112 − 100 = +12 (seasonal-adjustment credibility index points), or (+12 ÷ 100) × 100% = 12.0%; Over-smoothed model is 48, a difference of 48 − 100 = -52 (seasonal-adjustment credibility index points), or (-52 ÷ 100) × 100% = -52.0%. Seasonal adjustment is not cosmetic: year-on-year, seasonally adjusted month-on-month and moving-holiday adjustments each have blind spots, so cross-check and watch for revisions and model changes.

The table for "Seasonality and Seasonal Adjustment: YoY, MoM and Moving Holidays" recomputes teaching assumptions in seasonal-adjustment credibility index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Seasonality", "Seasonal Adjustment" and "Moving Holidays", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: RES-001 (Data Units and Statistical Definitions); related reading: RES-016 (Trends, Nonstationarity and Spurious Regression); RES-017 (Leads, Lags and Forecasting).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Seasonality and Seasonal Adjustment: YoY, MoM and Moving Holidays"; figures 2 and 3 use one set of teaching assumptions in seasonal-adjustment credibility index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-069-en-1-title res-069-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-069-en-1-title">Seasonality and Seasonal Adjustment: YoY, MoM and Moving Holidays Figure 1</title>
    <desc id="res-069-en-1-desc">Figure 1 shows the mechanism chain in &quot;Seasonality and Seasonal Adjustment: YoY, MoM and Moving Holidays&quot;: Raw monthly data, Seasonality and holiday effects, Seasonal adjustment, Year-on-year and month-on-month reading; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Raw monthly</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">data</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Seasonality</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and holiday</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Seasonal</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">adjustment</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Year-on-year</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Raw monthly → Seasonality → Seasonal → Year-on-year</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Raw monthly data&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-069-en-2-title res-069-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-069-en-2-title">Seasonality and Seasonal Adjustment: YoY, MoM and Moving Holidays Figure 2</title>
    <desc id="res-069-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Seasonality and Seasonal Adjustment: YoY, MoM and Moving Holidays&quot;: Unadjusted year-on-year 64, Seasonally adjusted baseline 100, Moving-holiday and trading-day adjustment 112, Over-smoothed model 48, in seasonal-adjustment credibility index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Unadjusted</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Seasonally adjusted</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Moving-holiday and</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Over-smoothed model</text>
    <rect x="180" y="200" width="73" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="259" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 100 / 112 / 48). Unit: seasonal-adjustment credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-069-en-3-title res-069-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-069-en-3-title">Seasonality and Seasonal Adjustment: YoY, MoM and Moving Holidays Figure 3</title>
    <desc id="res-069-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Seasonality and Seasonal Adjustment: YoY, MoM and Moving Holidays&quot;: Unadjusted year-on-year 64, Seasonally adjusted baseline 100, Moving-holiday and trading-day adjustment 112, Over-smoothed model 48, baseline 100, in seasonal-adjustment credibility index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="150" width="56" height="70" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="143" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Unadjusted</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">year-on-year</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Seasonally</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">adjusted</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Moving-holiday</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">and</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Over-smoothed</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">model</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: seasonal-adjustment credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-069-en-4-title res-069-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-069-en-4-title">Seasonality and Seasonal Adjustment: YoY, MoM and Moving Holidays Figure 4</title>
    <desc id="res-069-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Seasonality and Seasonal Adjustment: YoY, MoM and Moving Holidays&quot; in two columns: the left covers &quot;Raw monthly data&quot;, &quot;Seasonality and holiday effects&quot;, &quot;Seasonal adjustment&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Raw monthly data&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Seasonality</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">and holiday effects&quot; to</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Seasonal adjustment is not</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">cosmetic: year-on-year,</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Year-on-year and</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Seasonality and holiday</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Raw monthly data&quot; → &quot;Year-on-year and month-on-month reading&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Raw monthly data" to "Year-on-year and month-on-month reading" as a conditional chain. If someone sees improvement in "Raw monthly data" and concludes that "Year-on-year and month-on-month reading" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Unadjusted year-on-year" with "Moving-holiday and trading-day adjustment": how do Seasonality and holiday effects and Seasonal adjustment change, and how do those changes push Year-on-year and month-on-month reading to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Moving-holiday and trading-day adjustment).** The worked example gives Unadjusted year-on-year 64, Seasonally adjusted baseline 100, Moving-holiday and trading-day adjustment 112 and Over-smoothed model 48 (unit: seasonal-adjustment credibility index points). Compute the gap and percentage change of Moving-holiday and trading-day adjustment versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Over-smoothed model).** Compute the gap and ratio between Over-smoothed model 48 and Unadjusted year-on-year 64 (ratio to two decimals), then compute the percentage change of Over-smoothed model versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Consumer Price Index for All Urban Consumers: All Items (CPIAUCSL)" (FRED). What kind of claim about "Raw monthly data" or "Seasonality and holiday effects" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 100, 112 and 48 (Unadjusted year-on-year, Seasonally adjusted baseline, Moving-holiday and trading-day adjustment, Over-smoothed model; unit: seasonal-adjustment credibility index points). What type of evidence are these numbers? If a report says the Over-smoothed model scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Seasonal adjustment is not cosmetic: year-on-year, seasonally adjusted month-on-month and moving-holiday adjustments each have blind spots, so cross-check and watch for revisions and model changes." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-016 ("Trends, Nonstationarity and Spurious Regression"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Seasonality and holiday effects → Seasonal adjustment" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Year-on-year and month-on-month reading" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Seasonal adjustment is not cosmetic: year-on-year, seasonally adjusted month-on-month and moving-holiday adjustments each have blind spots, so cross-check and watch for revisions and model changes." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Over-smoothed model (48 seasonal-adjustment credibility index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Raw monthly data" → "Seasonality and holiday effects" → "Seasonal adjustment" → "Year-on-year and month-on-month reading"; unless "Seasonality and holiday effects" or "Seasonal adjustment" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Unadjusted year-on-year", the combination of Seasonality and holiday effects and Seasonal adjustment leaves Year-on-year and month-on-month reading at 64 (seasonal-adjustment credibility index points); under "Moving-holiday and trading-day adjustment" both improve and Year-on-year and month-on-month reading reaches 112. The chain breaks if Seasonality and holiday effects is offset by an external institutional or price shock, or if Seasonal adjustment cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (seasonal-adjustment credibility index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 64 = -16 (seasonal-adjustment credibility index points); ratio 48 ÷ 64 ≈ 0.75; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Over-smoothed model (48) is above the lowest Unadjusted year-on-year (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Raw monthly data" and "Seasonality and holiday effects". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Seasonal adjustment" to "Year-on-year and month-on-month reading", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in seasonal-adjustment credibility index points with Over-smoothed model set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Year-on-year and month-on-month reading; (ii) the unit (seasonal-adjustment credibility index points) and baseline scenario (Seasonally adjusted baseline, baseline value 100); (iii) the four scenario labels and values (Unadjusted year-on-year, Seasonally adjusted baseline, Moving-holiday and trading-day adjustment, Over-smoothed model); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Raw monthly data" that moves both "Seasonality and holiday effects" and "Year-on-year and month-on-month reading", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Seasonal adjustment". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Year-on-year and month-on-month reading should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Seasonality and holiday effects" and "Seasonal adjustment" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the seasonal-adjustment credibility index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Seasonality and holiday effects" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Seasonal adjustment" are comparable; and (iii) whether the measurement convention and baseline (100) for seasonal-adjustment credibility index points are consistent. Conditional hypothesis: if these three conditions hold, then "Seasonal adjustment is not cosmetic: year-on-year, seasonally adjusted month-on-month and moving-holiday adjustments each have blind spots, so cross-check and watch for revisions and model changes."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (seasonal-adjustment credibility index points), baseline (Seasonally adjusted baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Consumer Price Index for All Urban Consumers: All Items (CPIAUCSL) (FRED) | checks definitions, conventions or institutional background for "Raw monthly data" and "Seasonality and holiday effects"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Gross Domestic Product (GDP) (FRED) | checks institutional facts and measurement conventions behind "Seasonality and holiday effects" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Gross Domestic Product (BEA) | checks evidence or measurement conventions linking "Seasonal adjustment" to "Year-on-year and month-on-month reading"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Employment Situation (BLS) | offers alternative explanations, cross-case context or background for "Year-on-year and month-on-month reading"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] National Bureau of Statistics of China (NBS) | adds research background and further-reading leads on "Raw monthly data"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Seasonality and Seasonal Adjustment: YoY, MoM and Moving Holidays", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-035-02"></div>

## Sources

1. Federal Reserve Bank of St. Louis. *Consumer Price Index for All Urban Consumers: All Items (CPIAUCSL)*. FRED. <https://fred.stlouisfed.org/series/CPIAUCSL> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP> (accessed 2026-12-22)
3. U.S. Bureau of Economic Analysis. *Gross Domestic Product*. BEA. <https://www.bea.gov/data/gdp/gross-domestic-product> (accessed 2026-12-22)
4. U.S. Bureau of Labor Statistics. *Employment Situation*. BLS. <https://www.bls.gov/ces/> (accessed 2026-12-22)
5. National Bureau of Statistics of China. *National Bureau of Statistics of China*. NBS. <https://www.stats.gov.cn/> (accessed 2026-12-22)
