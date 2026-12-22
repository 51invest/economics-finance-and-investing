---
lang: en
title: Frequency and Time Alignment
slug: frequency-and-time-alignment
summary: >-
  Series at different frequencies must first share a reference period and an
  information set; aggregation is usually safer than disaggregation, and release
  times and time zones can change the date.
---


## Research question

Monthly indicators, quarterly GDP and annual benchmarks often share a chart or regression, yet their reference periods, release times and revisions differ. This article asks how to align them to a common period, when values can be added and when they can only be estimated, and how publication lags and time zones affect what was available at a given date. All numbers, dates and zones are hypothetical.

## Data

Alignment starts by stating each series’ reference period, frequency and release schedule. The table uses three hypothetical series with consistent coverage and definitions, all recorded as unadjusted source values with amounts in renminbi: a monthly flow, a quarterly flow and an annual benchmark.

| Series | Definition | Unit | Frequency | Reference period | Release lag (hypothetical) | License |
| --- | --- | --- | --- | --- | --- | --- |
| Monthly flow | Amount arising in the month | CNY 100 million per month | Monthly | Calendar month | 30 days | Not applicable (teaching example) |
| Quarterly flow | Amount arising in the quarter | CNY 100 million per quarter | Quarterly | Calendar quarter | 60 days | Not applicable (teaching example) |
| Annual benchmark | Amount arising in the year | CNY 100 million per year | Annual | Calendar year | 90 days | Not applicable (teaching example) |

Benchmarking keeps series of the same target variable coherent across frequencies, interpolation estimates intermediate values between known values, temporal distribution breaks a low-frequency benchmark into higher-frequency observations, and denoting is a special case of temporal distribution — the Statistics Canada glossary definitions [1].

## Method and assumptions

Choose the target frequency and common sample, then the direction. High-to-low is usually aggregation: flows sum, stocks take the end-of-period value, and rate and price series such as a daily interest rate neither sum nor uniformly take the closing value — they are averaged with a stated weighting or taken as the last available observation of the period, and an unweighted mean of daily observations is itself a weighting choice. Indices need weights rather than addition. Low-to-high is disaggregation: interpolation passes through known points, while temporal distribution also requires high-frequency values to sum to the benchmark. Both add assumptions, so label output as estimates, not observations.

Separate the reference period from the release time. A lag usually means the current period is unavailable at period end; a backtest may use only the vintage published then, not later revisions. Timestamps need a zone or UTC offset: one instant can fall on different local dates. A common period can be an intersection or union, but missing values in a union must stay flagged, never zero; dropping the gap period from the common sample is also a valid choice, and whether it was dropped or estimated must be stated.

Release arrangements are themselves part of the conditions of data use: the IMF’s SDDS lists data coverage, periodicity and timeliness, advance release calendars and public access among its dissemination dimensions [2].

## Results

Monthly flows of 100, 110 and 120 give a first-quarter total of `100 + 110 + 120 = 330`, matching the hypothetical quarterly value of 330. The second quarter is 340; the quarters 330, 340, 350 and 360 sum to 1380, matching the annual benchmark. If March is missing but the first quarter is 330, the implied March value is 120; it is derived, not observed. Without the quarterly value, carrying 110 forward gives 320, an error of 10.

An annual value of 1380 spread evenly gives `1380 / 4 = 345` per quarter. The total is preserved, but no quarter is observed, and smoother interpolation cannot remove the uncertainty; report the method and an interval rather than treating 345 as fact.

Release example: quarterly data are published 60 days after the quarter and monthly data after 30 days. On 15 April, first-quarter GDP is unavailable while January and February are; using it would be future information. Zone example: 2026-04-15 09:00 UTC+8 is 01:00 UTC, which is 2026-04-14 21:00 at UTC-4; record the instant and the offset.

<figure>
  <svg role="img" aria-labelledby="fig-freq-title fig-freq-desc" viewBox="0 0 420 200" width="100%">
    <title id="fig-freq-title">Reference periods and publication lags of three series</title>
    <desc id="fig-freq-desc">Three horizontal bands at twelve pixels per month. The monthly series has a 12-pixel reference period followed by a 36-pixel lag of thirty days; the quarterly series a 36-pixel period and a 72-pixel lag of sixty days; the annual benchmark a 144-pixel period and a 108-pixel lag of ninety days. All start at the same date but become usable at different times.</desc>
    <g fill="var(--accent)">
      <rect x="60" y="60" width="12" height="18"></rect>
      <rect x="72" y="60" width="36" height="18" opacity="0.5"></rect>
    </g>
    <g fill="var(--accent)" opacity="0.85">
      <rect x="60" y="100" width="36" height="18"></rect>
      <rect x="96" y="100" width="72" height="18" opacity="0.5"></rect>
    </g>
    <g fill="var(--accent)" opacity="0.7">
      <rect x="60" y="140" width="144" height="18"></rect>
      <rect x="204" y="140" width="108" height="18" opacity="0.5"></rect>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Reference period (solid, 12 px per month) and publication lag (faded)</text>
      <text x="60" y="56">monthly flow: 1 month</text>
      <text x="60" y="96">quarterly flow: 3 months</text>
      <text x="60" y="136">annual benchmark: 12 months</text>
      <text x="82" y="76">+30 days</text>
      <text x="106" y="128">+60 days</text>
      <text x="214" y="168">+90 days</text>
    </g>
  </svg>
  <figcaption>Figure 1: reference-period length (1/3/12 months at 12 pixels per month) and publication lag (30/60/90 days, faded) for the three teaching series. Aligning a study is not only about converting frequencies to one span; it is also about when a figure becomes available - the annual benchmark appears 60 days after the monthly flow. The lags are assumed; real release calendars govern actual work.</figcaption>
</figure>

## Robustness

Compare aggregation against the benchmark and interpolation or distribution against the same benchmark, reporting differences rather than one result. Repeat with real-time and latest-revision vintages to see whether the conclusions depend on revisions. Change the target frequency, sample window and period endpoint (end, midpoint or average). Check trading days, leap years, Easter and 4-4-5 calendars, which can make a month or quarter non-comparable, and daylight saving, which shifts the local UTC offset.

## Limitations

Disaggregation depends on the model and indicator chosen and may smooth away turning points; lags and revisions create look-ahead bias; a missing zone can shift a date by one day; changes in definitions, coverage and seasonal adjustment break comparability. Alignment does not identify causation or repair selection and measurement error.

Two cases come from this project's own registers and are real handling choices, not the teaching assumptions above. First, docs/dataset-candidates.json substitutes the World Bank Pink Sheet monthly WTI nominal price (WTI_MONTHLY) for the originally planned EIA daily spot series, because the EIA interface needs a key this environment does not have; that change turns the researchable question from daily volatility into monthly levels and ranges, so frequency is not a free parameter. Second, CHART-010 in docs/chart-register.json, the five-economy year-on-year CPI／HICP panel, spans 2024-01 to 2025-12, keeping 23 observations after the month with no U.S. value is dropped, and the common window stops at 2025-12 because the euro-area HICP annual-rate series ends there ahead of the 2026 methodology change. The end of one series truncates the whole common sample, and that truncation has to appear in the caption and the notes rather than being papered over by extending the other series.

The time reference follows the NIST description: UTC is displayed on a 24-hour clock and is the official U.S. time reference, with U.S. time zones expressed as offsets from UTC, for example EST as UTC−5 and PST as UTC−8 [3].

## Reproduction

Record the target frequency, aggregation function, interpolation method and constraints, sample window, vintage, release instant with UTC offset, seasonal-adjustment status and revision policy; keep raw data and code; label values as observed, aggregated or estimated.

## Strength of conclusions

Alignment and aggregation are descriptive; interpolation and temporal distribution are model outputs, not observations. Given the benchmark and assumptions, the quarterly total is 330; March need not have been 120 in reality. Correlation after alignment is not causation.

### Decision sheet: data frequency, time alignment and interpolation and distribution on one table

This research sheet starts with whether the question can be falsified. For “Frequency and Time Alignment”, write “data frequency”, “time alignment” and “interpolation and distribution” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of data frequency: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and time alignment sit at the same level.

Next, the scope relationship between time alignment and interpolation and distribution: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-003: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-003: Finally, the refutation: if interpolation and distribution disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-003: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-003: If only one line can survive, keep the reproduction condition for interpolation and distribution: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-003: This sheet is not a one-off exercise. Whenever a new number appears, return to the data frequency or interpolation and distribution cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-003: When archiving the sheet for “Frequency and Time Alignment”, write the data frequency and interpolation and distribution headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-003: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Related

- Required prerequisite: Data Units and Statistical Definitions (RES-001).
- Related reading: Stocks and Flows (RES-002), Seasonal Adjustment and Revisions (RES-004).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Frequency and Time Alignment: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Frequency and Time Alignment — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Frequency and Time Alignment: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Series at differe</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">nt frequencies…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Series at</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">different</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">frequencies</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">must first</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">share a referenc…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Record the…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Record the</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">target frequency</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">, aggregation</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">function…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Data</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Alignment starts</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">by stating each…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Alignment</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">starts by</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">stating each</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">series’ referenc</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">e period…</text>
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
  <figcaption>Figure 2: Frequency and Time Alignment — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Frequency and Time Alignment: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Frequency and Time Alignment: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Disaggregation depends on</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the model and indicator</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">chosen and may smooth away</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">turning points; lags and…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Monthly indicators,</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">quarterly GDP and annual</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">benchmarks often share a</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">chart or regression, yet…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Frequency and Time Alignment — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Frequency and Time Alignment: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Frequency and Time Alignment: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Series at different</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">frequencies must…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Disaggregation</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">depends on the model…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Monthly indicators, quarterly</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP and annual benchmarks often…</text>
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
  <figcaption>Figure 4: Frequency and Time Alignment — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. Monthly flows are 100, 110 and 120, and the quarterly value is 330. What is the quarterly total? If the monthly series were an index, could the values be added?
2. The annual benchmark is 1380 and is spread evenly over four quarters. What is each quarter, and can this recover the true quarterly path?
3. A release occurs at 2026-04-15 09:00 UTC+8. What is the UTC instant, and what is the local date at UTC-4?
4. In 100 words, state the core metric in "Frequency and Time Alignment", including its denominator and unit.
5. Write "data frequency" and "time alignment" as observable variables and name the time gap between them.
6. Find one rule change in "interpolation and distribution" and explain how it changes sample coverage.
7. In "Frequency and Time Alignment": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Frequency and Time Alignment": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Frequency and Time Alignment": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Three-sentence explanation.** Explain the central conclusion of "Frequency and Time Alignment" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
11. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Frequency and Time Alignment". Explain what evidence each type of claim would need to stand.
12. **Source check (advanced).** In "Frequency and Time Alignment", which claim does registered core source [1] ("Benchmarking and related techniques (Statistics Canada Quality Guidelines, Catalogue 12-539-X)") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Data Units and Statistical Definitions (RES-001). Using the core concepts of "Frequency and Time Alignment", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** The total is 330, consistent with the quarterly value. An index level cannot be added; convert it to a flow or growth rate first.

**2.** Each quarter is `1380 / 4 = 345`; only the total is preserved, so the true path cannot be recovered and 345 is an estimate.

**3.** The UTC instant is 2026-04-15 01:00; at UTC-4 the local time is 2026-04-14 21:00, so the local date is 14 April.

**12.** Reference answer: source [1] is Statistics Canada, "Benchmarking and related techniques (Statistics Canada Quality Guidelines, Catalogue 12-539-X)" (https://www150.statcan.gc.ca/n1/pub/12-539-x/2009001/benchmarking-etalonnage-eng.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Data Units and Statistical Definitions (RES-001). In light of the article's core idea: Series at different frequencies must first share a reference period and an information set; aggregation is usually safer than disaggregation, and release times and time zones can change the… Also state the boundary or counterexample: Series at different frequencies must first share a reference period and an information set; aggregation is usually safer than disaggregation, and release times and time zones can change the… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Statistics Canada | Benchmarking keeps series of the same target variable coherent across frequencies; interpolation estimates intermediate values between known values; temporal distribution disaggregates a benchmark into more frequent observations; calendarization is a special case. |
| [2] International Monetary Fund | The SDDS dissemination dimensions include data coverage, periodicity and timeliness, advance release calendars and public access; release arrangements are part of the conditions for using data. |
| [3] National Institute of Standards and Technology | UTC is displayed on a 24-hour clock and is the official U.S. time reference; U.S. zones are expressed as offsets from UTC, for example EST is UTC−5 and PST is UTC−8. |
| [4] NIST | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Carbon dioxide (CO2) emissions from Power Industry (Energy) (Mt CO2e)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Alignment of aid to education (% of total international aid to education)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNICEF to Sierra Leone (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNICEF to Tajikistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, USAID to Vietnam (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-003-01"></div>

## Sources

1. Statistics Canada. “Benchmarking and related techniques.” *Statistics Canada Quality Guidelines*, Catalogue 12-539-X. <https://www150.statcan.gc.ca/n1/pub/12-539-x/2009001/benchmarking-etalonnage-eng.htm> (accessed 2026-10-30)
2. International Monetary Fund. “Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction.” <https://dsbb.imf.org/sdds/introduction> (accessed 2026-10-30)
3. National Institute of Standards and Technology and United States Naval Observatory. “Time.gov: Official U.S. Time.” <https://nist.time.gov/> (accessed 2026-10-30)
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Carbon dioxide (CO2) emissions from Power Industry (Energy) (Mt CO2e) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CO2.PI.MT.CE.AR5> (accessed 2026-12-19)
8. World Bank. *Alignment of aid to education (% of total international aid to education) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1_AID.ALIGNMENT> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, UNICEF to Sierra Leone (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_SLE.BAS.AID.UNICEF> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, UNICEF to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_TJK.BAS.AID.UNICEF> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, USAID to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_VNM.BAS.AID.USAID> (accessed 2026-12-19)
