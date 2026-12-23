---
lang: en
title: "Event Studies: Abnormal Returns, Estimation Windows and Leakage"
slug: event-study-abnormal-returns-2026
summary: "Explain normal-return models, estimation and event windows, inference and overlapping events in event studies, and announcement leakage."
---

## Definition

Event studies measure the abnormal price impact of an announcement such as a merger, earnings release or regulatory penalty. A normal-return model (market model or constant mean) is estimated first; actual returns in the event window minus predicted returns give abnormal returns, and cumulative abnormal returns show repricing.

The estimation window is usually before the event, while the event window covers days around the announcement; daily data often use market models, Fama–French factors or market-adjusted returns. If the event is announced after the close, shift to the next trading day; pre-event price and volume anomalies suggest leakage or anticipation. [1][2]

## Intuition

Think of an event study as asking what the stock would have done without the news: use past regularity to predict normal return, then treat the gap from actual as the news shock; if the prediction window includes pre-event rumours, the shock is under- or over-stated. [2][3]

## Formal expression

Inference must handle cross-sectional correlation (many firms on the same day), event-induced variance and long-window bias; overlapping events need clustering or portfolio methods, and long-horizon studies are sensitive to model choice. Insider trading or selective disclosure can create pre-event drift, so check pre-announcement windows and volume. [3][4]

Mapped onto this article's chain, the relation runs "Event and announcement → Expected return from estimation window → Abnormal return → Cumulative abnormal return and tests". The teaching example takes "Market-model baseline" as the reference point and lists four scenarios (Short-window announcement effect, Market-model baseline, Multi-day window with robust errors, Event-window leakage: 64/100/112/54 event-study credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Event and announcement → Expected return from estimation window → Abnormal return → Cumulative abnormal return and tests". The teaching example takes "Market-model baseline" as the reference point and lists four scenarios (Short-window announcement effect, Market-model baseline, Multi-day window with robust errors, Event-window leakage: 64/100/112/54 event-study credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Event and announcement → Expected return from estimation window → Abnormal return → Cumulative abnormal return and tests". The teaching example takes "Market-model baseline" as the reference point and lists four scenarios (Short-window announcement effect, Market-model baseline, Multi-day window with robust errors, Event-window leakage: 64/100/112/54 event-study credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Event and announcement → Expected return from estimation window → Abnormal return → Cumulative abnormal return and tests". The teaching example takes "Market-model baseline" as the reference point and lists four scenarios (Short-window announcement effect, Market-model baseline, Multi-day window with robust errors, Event-window leakage: 64/100/112/54 event-study credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Event and announcement → Expected return from estimation window → Abnormal return → Cumulative abnormal return and tests". The teaching example takes "Market-model baseline" as the reference point and lists four scenarios (Short-window announcement effect, Market-model baseline, Multi-day window with robust errors, Event-window leakage: 64/100/112/54 event-study credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Event and announcement → Expected return from estimation window → Abnormal return → Cumulative abnormal return and tests". The teaching example takes "Market-model baseline" as the reference point and lists four scenarios (Short-window announcement effect, Market-model baseline, Multi-day window with robust errors, Event-window leakage: 64/100/112/54 event-study credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Event and announcement → Expected return from estimation window → Abnormal return → Cumulative abnormal return and tests". The teaching example takes "Market-model baseline" as the reference point and lists four scenarios (Short-window announcement effect, Market-model baseline, Multi-day window with robust errors, Event-window leakage: 64/100/112/54 event-study credibility index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Common mistakes are equating abnormal returns with causal effects while ignoring market, industry and macro shocks; a market model removes only systematic components, so simultaneous industry shocks remain in residuals. Use control firms, industry adjustment and placebo events. [4][5]

## Worked example

Suppose a study estimates a market model on 120 trading days before an earnings announcement and computes the 3-day cumulative abnormal return around it. Errors in event dates or using information released after the event overstate the effect; when events cluster in calendar time, event windows are correlated and standard errors need clustering or robust adjustment.

| Scenario | Value (event-study credibility index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Short-window announcement effect | 64 | -36 | -36.0% |
| Market-model baseline | 100 | 0 | 0.0% |
| Multi-day window with robust errors | 112 | +12 | 12.0% |
| Event-window leakage | 54 | -46 | -46.0% |

Taking Market-model baseline (100 event-study credibility index points) as the baseline, Multi-day window with robust errors is 112: the difference is 112 − 100 = +12 (event-study credibility index points), or (+12 ÷ 100) × 100% = 12.0%; Event-window leakage is 54, a difference of 54 − 100 = -46 (event-study credibility index points), or (-46 ÷ 100) × 100% = -46.0%. Event studies require accurate event dates and estimation windows, a suitable benchmark model and treatment of clustered events and long-window contamination; cumulative abnormal returns are not automatically causal and concurrent shocks must be controlled.

The table for "Event Studies: Abnormal Returns, Estimation Windows and Leakage" recomputes teaching assumptions in event-study credibility index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Abnormal Return", "Event Window" and "Announcement Leakage", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: RES-010 (Covariance and Correlation); related reading: RES-019 (Event-Study Basics); RES-030 (Event Studies: Windows, Abnormal Returns and Inference).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Event Studies: Abnormal Returns, Estimation Windows and Leakage"; figures 2 and 3 use one set of teaching assumptions in event-study credibility index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-071-en-1-title res-071-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-071-en-1-title">Event Studies: Abnormal Returns, Estimation Windows and Leakage Figure 1</title>
    <desc id="res-071-en-1-desc">Figure 1 shows the mechanism chain in &quot;Event Studies: Abnormal Returns, Estimation Windows and Leakage&quot;: Event and announcement, Expected return from estimation window, Abnormal return, Cumulative abnormal return and tests; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Event and</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">announcement</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Expected</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">return from</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Abnormal</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">return</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Cumulative</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">abnormal</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Event and → Expected → Abnormal → Cumulative</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Event and announcement&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-071-en-2-title res-071-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-071-en-2-title">Event Studies: Abnormal Returns, Estimation Windows and Leakage Figure 2</title>
    <desc id="res-071-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Event Studies: Abnormal Returns, Estimation Windows and Leakage&quot;: Short-window announcement effect 64, Market-model baseline 100, Multi-day window with robust errors 112, Event-window leakage 54, in event-study credibility index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Short-window</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Market-model</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Multi-day window</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Event-window leakage</text>
    <rect x="180" y="200" width="82" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="268" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">54</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 100 / 112 / 54). Unit: event-study credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-071-en-3-title res-071-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-071-en-3-title">Event Studies: Abnormal Returns, Estimation Windows and Leakage Figure 3</title>
    <desc id="res-071-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Event Studies: Abnormal Returns, Estimation Windows and Leakage&quot;: Short-window announcement effect 64, Market-model baseline 100, Multi-day window with robust errors 112, Event-window leakage 54, baseline 100, in event-study credibility index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="159" width="56" height="61" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="152" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Short-window</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">announcement</text>
    <rect x="145" y="85" width="56" height="135" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="78" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Market-model</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Multi-day</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">window</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">54</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Event-window</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">leakage</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: event-study credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-071-en-4-title res-071-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-071-en-4-title">Event Studies: Abnormal Returns, Estimation Windows and Leakage Figure 4</title>
    <desc id="res-071-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Event Studies: Abnormal Returns, Estimation Windows and Leakage&quot; in two columns: the left covers &quot;Event and announcement&quot;, &quot;Expected return from estimation window&quot;, &quot;Abnormal return&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Event and announcement&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Expected</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">return from estimation window&quot;</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Event studies require</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">accurate event dates and</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Cumulative abnormal return</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Expected return from</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Event and announcement&quot; → &quot;Cumulative abnormal return and tests&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Event and announcement" to "Cumulative abnormal return and tests" as a conditional chain. If someone sees improvement in "Event and announcement" and concludes that "Cumulative abnormal return and tests" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Short-window announcement effect" with "Multi-day window with robust errors": how do Expected return from estimation window and Abnormal return change, and how do those changes push Cumulative abnormal return and tests to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Multi-day window with robust errors).** The worked example gives Short-window announcement effect 64, Market-model baseline 100, Multi-day window with robust errors 112 and Event-window leakage 54 (unit: event-study credibility index points). Compute the gap and percentage change of Multi-day window with robust errors versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Event-window leakage).** Compute the gap and ratio between Event-window leakage 54 and Short-window announcement effect 64 (ratio to two decimals), then compute the percentage change of Event-window leakage versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "S&P 500 (SP500)" (FRED). What kind of claim about "Event and announcement" or "Expected return from estimation window" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 100, 112 and 54 (Short-window announcement effect, Market-model baseline, Multi-day window with robust errors, Event-window leakage; unit: event-study credibility index points). What type of evidence are these numbers? If a report says the Event-window leakage scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Event studies require accurate event dates and estimation windows, a suitable benchmark model and treatment of clustered events and long-window contamination; cumulative abnormal returns are not automatically causal and concurrent shocks must be controlled." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-019 ("Event-Study Basics"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Expected return from estimation window → Abnormal return" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Cumulative abnormal return and tests" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Event studies require accurate event dates and estimation windows, a suitable benchmark model and treatment of clustered events and long-window contamination; cumulative abnormal returns are not automatically causal and concurrent shocks must be controlled." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Event-window leakage (54 event-study credibility index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Event and announcement" → "Expected return from estimation window" → "Abnormal return" → "Cumulative abnormal return and tests"; unless "Expected return from estimation window" or "Abnormal return" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Short-window announcement effect", the combination of Expected return from estimation window and Abnormal return leaves Cumulative abnormal return and tests at 64 (event-study credibility index points); under "Multi-day window with robust errors" both improve and Cumulative abnormal return and tests reaches 112. The chain breaks if Expected return from estimation window is offset by an external institutional or price shock, or if Abnormal return cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (event-study credibility index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 54 − 64 = -10 (event-study credibility index points); ratio 54 ÷ 64 ≈ 0.84; versus baseline (54 − 100) ÷ 100 × 100% = -46.0%. Event-window leakage (54) is above the lowest Short-window announcement effect (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Event and announcement" and "Expected return from estimation window". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Abnormal return" to "Cumulative abnormal return and tests", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in event-study credibility index points with Event-window leakage set to 54, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Cumulative abnormal return and tests; (ii) the unit (event-study credibility index points) and baseline scenario (Market-model baseline, baseline value 100); (iii) the four scenario labels and values (Short-window announcement effect, Market-model baseline, Multi-day window with robust errors, Event-window leakage); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Event and announcement" that moves both "Expected return from estimation window" and "Cumulative abnormal return and tests", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Abnormal return". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Cumulative abnormal return and tests should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Expected return from estimation window" and "Abnormal return" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the event-study credibility index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Expected return from estimation window" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Abnormal return" are comparable; and (iii) whether the measurement convention and baseline (100) for event-study credibility index points are consistent. Conditional hypothesis: if these three conditions hold, then "Event studies require accurate event dates and estimation windows, a suitable benchmark model and treatment of clustered events and long-window contamination; cumulative abnormal returns are not automatically causal and concurrent shocks must be controlled."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (event-study credibility index points), baseline (Market-model baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] S&P 500 (SP500) (FRED) | checks definitions, conventions or institutional background for "Event and announcement" and "Expected return from estimation window"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10) (FRED) | checks institutional facts and measurement conventions behind "Expected return from estimation window" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] EDGAR Full-Text Search (SEC) | checks evidence or measurement conventions linking "Abnormal return" to "Cumulative abnormal return and tests"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Introductory Statistics 2e (OpenStax, Rice University) | offers alternative explanations, cross-case context or background for "Cumulative abnormal return and tests"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] NBER Working Papers and History (NBER) | adds research background and further-reading leads on "Event and announcement"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Event Studies: Abnormal Returns, Estimation Windows and Leakage", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-037-02"></div>

## Sources

1. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10> (accessed 2026-12-22)
3. U.S. Securities and Exchange Commission. *EDGAR Full-Text Search*. SEC. <https://www.sec.gov/edgar/search/> (accessed 2026-12-22)
4. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
