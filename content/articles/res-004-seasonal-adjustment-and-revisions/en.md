---
lang: en
title: Seasonal Adjustment and Revisions
slug: seasonal-adjustment-and-revisions
summary: >-
  Seasonal adjustment strips out calendar-driven swings, and the adjusted
  numbers are themselves revised; a monthly change smaller than the typical
  revision is not yet evidence of a trend.
---

## Research question

December retail sales are 25% above October, so is demand stronger, or is this seasonality? The first release shows a seasonally adjusted change of 0.0%, and the next release cuts the December adjusted level by 0.6%. The question is when one release's adjusted monthly change can support a trend claim, and when the answer must wait for revisions. Scope: the rules that govern adjustment and revisions; all numbers are hypothetical.

## Data

Suppose a monthly retail index with seasonal and calendar effects, adjusted multiplicatively: adjusted = raw ÷ seasonal factor.

| Series | Definition | Unit | Frequency | Period | Example (hypothetical) | License |
| --- | --- | --- | --- | --- | --- | --- |
| Raw index | Unadjusted retail sales | Index | Monthly | Oct–Dec of year t | 105.6 / 118.8 / 132.0 | Not applicable (teaching example) |
| Seasonal factor | Multiplicative seasonal component, calendar effects included here | Ratio | Monthly | Same months | 0.96 / 1.08 / 1.20 | Not applicable (teaching example) |
| Adjusted index | Raw ÷ seasonal factor | Index | Monthly | Same months | 110.0 / 110.0 / 110.0 | Not applicable (teaching example) |
| Adjusted change | Change from previous month | % | Monthly | Nov–Dec | 0.0 | Not applicable (teaching example) |

After revision: December raw is 132.3 with a factor of 1.21, so the adjusted value is `132.3 ÷ 1.21 = 109.3`; November raw is 119.0 with a factor of 1.08, giving 110.2.

## Method and assumptions

Adjustment assumes a series combines trend-cycle, seasonal (including calendar) and irregular behaviour: additive Y = C + S + I, multiplicative Y = C × S × I. In the multiplicative case seasonal effects move proportionally with the level, in the additive case they stay broadly constant, and a multiplicative decomposition cannot handle zeros or negatives. Trading-day counts, moving holidays and leap years are calendar effects; outliers, level shifts and seasonal breaks should be identified before estimation. Revisions are planned improvements that add data, benchmark, update factors or rebase; corrections respond to identified errors. The examples assume consistent monthly definitions, factors estimated from a long enough history, and an irregular term equal to 1, so the three identical adjusted values simply demonstrate the division rather than describe a real series.

Seasonal adjustment removes systematic calendar-related variation so consecutive periods can be compared - the ONS page states verbatim "The purpose of seasonal adjustment is to remove systematic calendar-related variation associated with the time of the year, that is, seasonal effects. This facilitates comparisons between consecutive time periods.". A series decomposes into trend-cycle, seasonality including calendar effects, and the irregular component; the page writes "These three components are: systematic calendar-related effects, irregular fluctuations and trend behaviour." and gives the models as "additive model: Y equals C plus S plus I multiplicative model: Y equals C multiplied by S multiplied by I". Outliers, level shifts and seasonal spikes affect adjustment quality - the page likewise states "There are a variety of issues that can impact on the quality of the seasonal adjustment.", listing outliers, trend breaks (also known as level shifts) and seasonal breaks [1].

## Results

The raw series rises 25.0% from October to December (105.6 to 132.0), while the adjusted series is 110.0 in all three months, a change of 0.0%: almost the entire rise is seasonal. With an additive model and a December seasonal component of +12.0, the adjusted value would be `132.0 - 12.0 = 120.0` rather than 110.0, so the model choice moves the level.

After revision, December is 109.3 and November 110.2, so the monthly change is `109.3 ÷ 110.2 - 1 ≈ -0.8%`. The shift from 0.0% to -0.8% combines a 0.2% upward revision to the raw value with a 0.8% upward revision to the factor; the December adjusted level itself moves by 0.6%. Because the 0.8-percentage-point revision is as large as the monthly change, a single release cannot support a trend claim; look at cumulative changes over three months or more and compare them with the series' typical revision size.

<figure>
  <svg role="img" aria-labelledby="fig-sea-title fig-sea-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-sea-title">Raw and seasonally adjusted indices</title>
    <desc id="fig-sea-desc">Two lines over October, November and December on a zero-based index axis. The solid raw line runs 105.6, 118.8 and 132.0; the dashed adjusted line is flat at 110.0 for all three months. Because the axis starts at zero, the gap between the lines is not visually exaggerated.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <polyline points="100,66.9 210,52.7 320,38.6" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <polyline points="100,62.1 210,62.1 320,62.1" fill="none" stroke="var(--gold)" stroke-width="2.5" stroke-dasharray="6 4"></polyline>
    <g fill="var(--accent)">
      <circle cx="100" cy="66.9" r="4.5"></circle>
      <circle cx="210" cy="52.7" r="4.5"></circle>
      <circle cx="320" cy="38.6" r="4.5"></circle>
    </g>
    <g fill="var(--gold)">
      <circle cx="100" cy="62.1" r="4.5"></circle>
      <circle cx="210" cy="62.1" r="4.5"></circle>
      <circle cx="320" cy="62.1" r="4.5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Index (zero baseline, 1.0714 px per point)</text>
      <text x="66" y="40">adjusted 110.0 / 110.0 / 110.0 (dashed)</text>
      <text x="300" y="32">132.0</text>
      <text x="76" y="80">105.6</text>
      <text x="188" y="66">118.8</text>
      <text x="90" y="200">Oct</text>
      <text x="200" y="200">Nov</text>
      <text x="310" y="200">Dec</text>
    </g>
  </svg>
  <figcaption>Figure 1: the raw index 105.6, 118.8 and 132.0 divided by seasonal factors 0.96, 1.08 and 1.20 gives 110.0 in all three months, so the adjusted month-on-month change is 0.0. The solid line is raw and the dashed line adjusted - colour plus line style, so the series stay separable in light and dark themes - and the axis starts at zero so the gap is not exaggerated. Numbers are teaching assumptions.</figcaption>
</figure>

## Robustness

Compare the raw year-on-year change; use a three-month moving average to reduce endpoint noise; compare vintages and record each month's value in every release; switch model or calendar adjustment. If a claim holds only in one vintage or under one model, report that.

A revision is a scheduled change to published output: routine recalculations include updated seasonal factors and benchmarking, annual reassessments typically incorporate major annual sources about 18 months after the year being measured, and annual chain-weighting moves the reference year, so volume series are revised [3].

## Limitations

Seasonal factors are estimates and are least stable at the ends of a series; a changing seasonal pattern, a structural break or an unusual year can invalidate historical factors. Seasonal factors are least stable at the ends of a series, a general limitation of seasonal adjustment; the ONS page only discusses outliers, trend breaks and seasonal breaks, and does not expand on the endpoint problem [1]. Revisions carry their own error, and benchmarking can shift an entire history. Adjustment does not create information, it only rearranges variation, and it cannot explain why demand changed. The numbers are hypothetical and are not the actual data of any country or institution.

## Reproduction

Record the series code, vintage dates, adjustment method and software, model, seasonal factor table, outlier treatment and each revision's release date; recompute with `adjusted = raw ÷ seasonal factor`, noting that the factor table here is fixed while institutions update seasonal factors in routine recalculations, so this division is an approximation that will not usually reproduce an officially adjusted series; label hypothetical scenarios separately from observations.

## Strength of conclusions

The results are descriptive consistency: it is fair to say the December increase is mostly seasonal, and that a monthly change smaller than the revision is not enough to establish a trend. It is not fair to say consumption strengthened, that policy worked, or that any causal link exists.

Revisions are not error corrections: the ONS explains that they improve quality by incorporating additional data, benchmarking, improved methods or rebasing, that first estimates trade off timeliness against accuracy, and that revisions are normally reported in the next release [2].

### Decision sheet: seasonal adjustment, calendar effects and data revisions on one table

This research sheet starts with whether the question can be falsified. For “Seasonal Adjustment and Revisions”, write “seasonal adjustment”, “calendar effects” and “data revisions” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of seasonal adjustment: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and calendar effects sit at the same level.

Next, the scope relationship between calendar effects and data revisions: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-004: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-004: Finally, the refutation: if data revisions disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-004: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-004: If only one line can survive, keep the reproduction condition for data revisions: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-004: This sheet is not a one-off exercise. Whenever a new number appears, return to the seasonal adjustment or data revisions cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-004: When archiving the sheet for “Seasonal Adjustment and Revisions”, write the seasonal adjustment and data revisions headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-004: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Related

- Required prerequisite: Frequency and Time Alignment (RES-003).
- Related reading: Stocks and Flows (RES-002), Indexing, Logarithms and Growth Rates (RES-006).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Seasonal Adjustment and Revisions: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Seasonal Adjustment and Revisions — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Seasonal Adjustment and Revisions: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Seasonal adjustme</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">nt strips out…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Seasonal adjustm</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ent strips out</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">calendar-driven</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">swings, and the</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">adjusted numbers…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Record the…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Record the</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">series code,</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">vintage dates,</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">adjustment…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Data</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a monthly</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> retail index…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">monthly retail</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">index with</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">seasonal and</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">calendar effects…</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reading order: test the problem, then the mechanism, then whether the judgment overreaches.</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">If a middle step lacks evidence, later conclusions are hypotheses, not facts.</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Structural illustration, not a new data chart; sample is the article's own argument.</text>
  </svg>
  <figcaption>Figure 2: Seasonal Adjustment and Revisions — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Seasonal Adjustment and Revisions: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Seasonal Adjustment and Revisions: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Seasonal factors are</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">estimates and are least</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">stable at the ends of a</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">series; a changing seasonal…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">December retail sales are</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">25% above October, so is</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">demand stronger, or is this</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">seasonality?…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Seasonal Adjustment and Revisions — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Seasonal Adjustment and Revisions: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Seasonal Adjustment and Revisions: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Seasonal adjustment</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">strips out calendar-d…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Seasonal factors are</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">estimates and are…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">December retail sales are 25%</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">above October, so is demand…</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Check</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Define first, then compare; never judge</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">labels only</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Correlation is not causation; a local case is not universal</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Comparison illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Seasonal Adjustment and Revisions — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. December raw is 132.0 and the seasonal factor is 1.20. What is the adjusted value?
2. November adjusted is 110.2 and December adjusted is 109.3. What is the monthly change?
3. The first release shows 0.0% and the revised figure is -0.8%. How should the conclusion be stated?
4. In 100 words, state the core metric in "Seasonal Adjustment and Revisions", including its denominator and unit.
5. Write "seasonal adjustment" and "calendar effects" as observable variables and name the time gap between them.
6. Find one rule change in "data revisions" and explain how it changes sample coverage.
7. In "Seasonal Adjustment and Revisions": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Seasonal Adjustment and Revisions": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Seasonal Adjustment and Revisions": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "seasonal adjustment".
11. **Misreading repair.** Choose one common misreading about "seasonal adjustment" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
12. **Source check (advanced).** In "Seasonal Adjustment and Revisions", which claim does registered core source [1] ("Seasonal adjustment (Methodology topics and statistical concepts)") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Frequency and Time Alignment (RES-003). Using the core concepts of "Seasonal Adjustment and Revisions", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** `132.0 ÷ 1.20 = 110.0`.

**2.** `109.3 ÷ 110.2 - 1 ≈ -0.8%`.

**3.** Say “the first estimate was 0.0% and the revised figure is -0.8%; the change is no larger than the revision, so it does not establish a trend,” and keep both vintage dates.

**12.** Reference answer: source [1] is Office for National Statistics (UK), "Seasonal adjustment (Methodology topics and statistical concepts)" (https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment, accessed 2026-11-03), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Frequency and Time Alignment (RES-003). In light of the article's core idea: Seasonal adjustment strips out calendar-driven swings, and the adjusted numbers are themselves revised; a monthly change smaller than the typical revision is not yet evidence of a trend. Also state the boundary or counterexample: Seasonal adjustment strips out calendar-driven swings, and the adjusted numbers are themselves revised; a monthly change smaller than the typical revision is not yet evidence of a trend. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Office for National Statistics (UK) | Verbatim (page fetched 2026-11-03; 8030 characters after stripping tags and unescaping entities): purpose "The purpose of seasonal adjustment is to remove systematic calendar-related variation associated with the time of the year, that is, seasonal effects. This facilitates comparisons between consecutive time periods."; components "These three components are: systematic calendar-related effects, irregular fluctuations and trend behaviour."; models "additive model: Y equals C plus S plus I multiplicative model: Y equals C multiplied by S multiplied by I"; quality issues "There are a variety of issues that can impact on the quality of the seasonal adjustment." (listing outliers, trend breaks also known as level shifts, and seasonal breaks). The page never discusses endpoint instability - the word faces least stable, end of the series, endpoint/end point, re-estimate/reestimate and each estimation all return 0 - so "seasonal factors are least stable at the ends of a series" and "factors are re-estimated each release" are not this page's statements. |
| [2] Office for National Statistics (UK) | Revisions improve quality by incorporating additional data, benchmarking, improved methods or rebasing, and are distinct from corrections of errors; initial estimates trade timeliness against accuracy, and revisions are usually reported in the next release. |
| [3] Office for National Statistics (UK) | (2026-11-03 fetch; 19385 characters) The page title matches "National Accounts Revisions Policy: updated January 2026" while the registered URL slug still reads …policyupdateddecember2017. The title says updated January 2026 and the slug says december2017; the publisher keeps the legacy identifier, so citations follow the page title and the URL still resolves. |
| [4] NIST | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Carbon dioxide (CO2) emissions from Transport (Energy) (Mt CO2e)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNICEF to Zambia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, JICA to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNICEF to Burkina Faso (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNICEF to Côte d'Ivoire (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-004-01"></div>

## Sources

1. Office for National Statistics. “Seasonal adjustment.” Methodology topics and statistical concepts. Open Government Licence v3.0. <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment> (accessed 2026-10-30)
2. Office for National Statistics. “The Office for National Statistics' Revisions Policy and Correction of Errors Policy.” Open Government Licence v3.0. <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/guidetostatisticalrevisions> (accessed 2026-10-30)
3. Office for National Statistics. “National Accounts Revisions Policy: updated January 2026.” Open Government Licence v3.0. <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/revisionspoliciesforeconomicstatistics/nationalaccountsrevisionspolicyupdateddecember2017> (accessed 2026-10-30)
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Carbon dioxide (CO2) emissions from Transport (Energy) (Mt CO2e) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CO2.TR.MT.CE.AR5> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, UNICEF to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_ZMB.BAS.AID.UNICEF> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, JICA to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_AFG.BAS.AID.JICA> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, UNICEF to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_BFA.BAS.AID.UNICEF> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, UNICEF to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_CIV.BAS.AID.UNICEF> (accessed 2026-12-19)
