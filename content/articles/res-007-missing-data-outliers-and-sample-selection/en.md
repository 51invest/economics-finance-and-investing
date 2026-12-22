---
lang: en
title: 'Missing Data, Outliers and Sample Selection'
slug: missing-data-outliers-and-sample-selection
summary: >-
  The same average growth rate changes with who is sampled, who responds, how
  missing values are filled and how outliers are treated; reporting the rule and
  a sensitivity range is more honest than reporting one precise number.
---


## Research question

A survey samples 100 firms from a population of 1,000; 80 respond. The respondent mean growth rate is 6.0%, and the non-respondent mean is assumed to be -2.0%. Looking only at respondents gives 6.0%; weighting 80% and 20% gives 4.4%, a difference of 1.6 percentage points. The question is how missing data, outliers and sample selection change a descriptive statistic, and what to report so readers can judge the evidence. All numbers are hypothetical, and non-respondent values are unobserved in practice.

## Data

Suppose an annual firm-growth survey with a target population of 1,000 firms and a sample of 100.

| Item | Definition | Unit | Frequency | Period | Example (hypothetical) | License |
| --- | --- | --- | --- | --- | --- | --- |
| Population / sample / respondents | Covered, drawn, completed | Firms | Annual | Year t | 1,000 / 100 / 80 | Not applicable (teaching example) |
| Response rate | Respondents ÷ sample | % | Annual | Year t | 80.0 | Not applicable (teaching example) |
| Respondent mean growth | Mean of respondents | % | Annual | Year t | 6.0 | Not applicable (teaching example) |
| Non-respondent mean growth | Unobserved assumed value | % | Annual | Year t | -2.0 | Not applicable (teaching example) |
| Weighted mean | 0.8 × 6.0 + 0.2 × (-2.0) | % | Annual | Year t | 4.4 | Not applicable (teaching example) |

Two smaller examples: five firms with growth rates 4.0, 5.0, 6.0, 5.0 and 60.0 (%); ten firms with a profit margin, eight observed values averaging 6.0% and two missing.

An outlier is an observation that lies abnormally far from the other observations in a sample; it may arise from coding error or from genuine variation, and it may only be discarded once an error is confirmed — the NIST/SEMATECH handbook definition [1].

## Method and assumptions

Define the population, frame, design and weights; probability sampling gives each unit a known selection chance, and weights scale the sample to the population. Non-response is either unit-level (whole case) or item-level (one variable). Complete-case analysis keeps cases with no missing values; it is simple but can change sample composition. Applied to a time series or a paired panel, it keeps only the periods every series has and drops the other periods outright instead of interpolating them; the dropped periods must be recorded and shown as a gap in the chart, and the cost is that usable observations from the other series in those periods are discarded too while the comparable window shortens. Weighting adjusts the respondent mix using observed characteristics; imputation fills missing values from similar units or a model, adding assumptions. An outlier deviates markedly; check for coding, unit and merge errors first, then decide whether the value is genuine, and set the identification rule before looking at the results instead of choosing it afterwards. Grubbs, ESD and box plots help identify outliers; masking and swamping make a single test miss a real outlier or flag a normal point, so tests should be combined with graphics. Do not delete outliers automatically; use the median, trimmed mean or robust regression, and report results with and without those observations. The key assumption: respondents are comparable with non-respondents given covariates; if missingness depends on the unobserved outcome, weighting and imputation cannot guarantee unbiasedness.

One in-house case is checkable against the same repository: two multi-series monthly panels in this project (both in the project chart register) use complete-case handling, dropping 2025-10 outright because the source has no value. CHART-002 spans 2024-01 to 2026-09 (33 months), leaving 32 observations; CHART-010 spans 2024-01 to 2025-12 (24 months), leaving 23 (see the entries in docs/chart-register.json). This is not an imputation question: dropping the period preserves the period-by-period alignment but shortens the common window and leaves a gap in the chart, so the excluded period has to be recorded in the notes and the figure caption, not merely visible in the plot.

For missing values caused by non-response the ONS imputes, using responses from similar businesses, and states that imputation is preferable to dropping every case with a missing value [2].

## Results

In the survey example, the respondent mean is 6.0%; weighting gives `0.8 × 6.0 + 0.2 × (-2.0) = 4.4%`, a difference of 1.6 percentage points.

In the five-firm example, mean growth is `(4.0 + 5.0 + 6.0 + 5.0 + 60.0) ÷ 5 = 16.0%`, the median is 5.0%, and the mean without 60.0% is 5.0%; one observation raises the mean by 11.0 percentage points while the median is unchanged. In the ten-firm example, the eight observed values average 6.0%; if both missing values are 0.0%, the full mean is `(8 × 6.0 + 2 × 0.0) ÷ 10 = 4.8%`; if both are 12.0%, it is `(8 × 6.0 + 2 × 12.0) ÷ 10 = 7.2%`. The complete-case 6.0% is only one scenario: the full mean `(48.0 + v1 + v2) ÷ 10` rises monotonically with both missing values, so as long as each of them lies between 0.0% and 12.0% the mean must fall between 4.8% and 7.2%, and that range lapses as soon as the assumption changes. A fair report gives the range together with the assumption behind it rather than the single 6.0%.

<figure>
  <svg role="img" aria-labelledby="fig-nr-title fig-nr-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-nr-title">Respondents, non-respondents and the weighted population</title>
    <desc id="fig-nr-desc">Three bars measured from a zero line at fifteen pixels per percentage point. Respondents (80 firms) average +6.0 percent, rising 90 pixels; the assumed non-respondents (20 firms) average -2.0 percent, falling 30 pixels; the 80/20 weighted population mean is +4.4 percent, rising 66 pixels.</desc>
    <line x1="60" y1="120" x2="380" y2="120" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="30" width="60" height="90" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="190" y="120" width="60" height="30" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="290" y="54" width="60" height="66" fill="var(--accent)" opacity="0.5"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="13">Mean growth (%, zero line, 15 px per point)</text>
      <text x="96" y="26">+6.0</text>
      <text x="196" y="166">−2.0</text>
      <text x="296" y="50">+4.4</text>
      <text x="68" y="200">80 respondents</text>
      <text x="162" y="212">20 non-respondents (assumed)</text>
      <text x="278" y="200">weighted mean (80/20)</text>
    </g>
  </svg>
  <figcaption>Figure 1: 80 of 100 sampled firms (from a population of 1,000) respond (an 80% response rate). Respondents average +6.0%; if non-respondents were really -2.0%, the weighted population mean is 0.8 × 6.0 + 0.2 × (−2.0) = 4.4%, 1.6 points lower than the respondent-only figure (zero-line basis, 15 pixels per point). The non-response mean is assumed here, and in real work it is exactly what cannot be observed - which is the sample-selection risk.</figcaption>
</figure>

## Robustness

Replace the mean with the median, a trimmed mean or robust regression; use sampling, response or post-stratification weights; compare respondents with the frame on size, industry and region; use best/worst-case scenarios and multiple imputation; change the outlier rule and report results with and without extreme observations; recompute by subgroup. If a claim holds only under one assumption, say so. Failure conditions: missingness related to the unobserved outcome, weights from a wrong frame, a genuine important outlier, and a sample too small for a stable median.

## Limitations

Non-respondents' true values are unobserved; weighting adjusts only observed characteristics, and a wrong imputation model gives wrong filled values. An outlier may be a data error or a real structural change, and a statistical rule alone cannot decide. Medians and trimmed means are unstable in small samples. The numbers are hypothetical, not estimates for any survey or population.

Convenience sampling uses results that are readily available and can be highly biased; sampling bias arises when some members of the population are less likely to be selected, which leads to wrong conclusions about the population — the OpenStax framing used in the sample-selection discussion here [3].

## Reproduction

Record the frame version, design, field dates, response status, weights, missingness indicators, including any period dropped outright, outlier rules, imputation model and software version; provide a missingness table, an outlier log and a sensitivity range; recompute 6.0%, 4.4%, 16.0%, 5.0%, 4.8% and 7.2% from the raw data, and label hypothetical scenarios.

## Strength of conclusions

These are descriptive sensitivity results: the respondent mean is 6.0%, the weighted estimate is 4.4%, one outlier raises the mean by 11.0 percentage points, and, under the assumption that both missing values lie between 0.0% and 12.0%, the full-sample mean falls between 4.8% and 7.2%. It is not fair to say the population growth rate is 4.4%, or that a cause explains the difference.

### Decision sheet: missing data, outliers and sample selection on one table

This research sheet starts with whether the question can be falsified. For “Missing Data, Outliers and Sample Selection”, write “missing data”, “outliers” and “sample selection” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of missing data: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and outliers sit at the same level.

Next, the scope relationship between outliers and sample selection: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-007: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-007: Finally, the refutation: if sample selection disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-007: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-007: If only one line can survive, keep the reproduction condition for sample selection: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-007: This sheet is not a one-off exercise. Whenever a new number appears, return to the missing data or sample selection cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-007: When archiving the sheet for “Missing Data, Outliers and Sample Selection”, write the missing data and sample selection headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-007: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Related

- Required prerequisite: Data Units and Statistical Definitions (RES-001).
- Related reading: Frequency and Time Alignment (RES-003), Seasonal Adjustment and Revisions (RES-004), Survivorship Bias and Trading Costs (RES-021).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Missing Data, Outliers and Sample Selection: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Missing Data, Outliers and Sample Selection — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Missing Data, Outliers and Sample Selection: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The same average</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">growth rate…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The same average</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> growth rate</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">changes with</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">who is sampled,</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">who responds…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Record the frame…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Record the</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">frame version,</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">design, field</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">dates, response…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Data</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">annual firm-growt…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">annual firm-grow</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">th survey with</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a target populat</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ion of 1,000…</text>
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
  <figcaption>Figure 2: Missing Data, Outliers and Sample Selection — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Missing Data, Outliers and Sample Selection: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Missing Data, Outliers and Sample Selection: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Non-respondents' true</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">values are unobserved;</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">weighting adjusts only</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">observed characteristics…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A survey samples 100 firms</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">from a population of 1,000;</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">80 respond.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Missing Data, Outliers and Sample Selection — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Missing Data, Outliers and Sample Selection: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Missing Data, Outliers and Sample Selection: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The same average</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">growth rate changes…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Non-respondents'</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">true values are…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A survey samples 100 firms from</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a population of 1,000; 80…</text>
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
  <figcaption>Figure 4: Missing Data, Outliers and Sample Selection — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-res-007-poverty-3usd-5-en-t wbf-res-007-poverty-3usd-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-res-007-poverty-3usd-5-en-t">Poverty headcount at $3.00 a day (2021 PPP): five countries (2003–2022)</title>
<desc id="wbf-res-007-poverty-3usd-5-en-d">World Bank poverty headcount ratio at $3.00 a day (2021 PPP); complete annual observations for five countries from 2003 to 2022 (20 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,209.6 62.0,209.6 82.0,209.6 102.0,215.3 122.0,209.6 142.0,209.6 162.0,209.6 182.0,209.6 202.0,209.6 222.0,209.6 242.0,209.6 262.0,209.6 282.0,209.6 302.0,209.6 322.0,204.0 342.0,209.6 362.0,204.0 382.0,198.3 402.0,181.3 422.0,175.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,204.0 62.0,209.6 82.0,209.6 102.0,215.3 122.0,215.3 142.0,215.3 162.0,209.6 182.0,209.6 202.0,215.3 222.0,209.6 242.0,209.6 262.0,215.3 282.0,209.6 302.0,209.6 322.0,215.3 342.0,215.3 362.0,209.6 382.0,209.6 402.0,209.6 422.0,209.6"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,164.3 62.0,170.0 82.0,170.0 102.0,170.0 122.0,170.0 142.0,164.3 162.0,153.0 182.0,136.0 202.0,141.7 222.0,136.0 242.0,124.7 262.0,136.0 282.0,96.3 302.0,113.3 322.0,130.3 342.0,119.0 362.0,158.7 382.0,164.3 402.0,164.3 422.0,175.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,164.3 62.0,158.7 82.0,164.3 102.0,164.3 122.0,181.3 142.0,181.3 162.0,164.3 182.0,175.7 202.0,141.7 222.0,158.7 242.0,141.7 262.0,164.3 282.0,153.0 302.0,141.7 322.0,170.0 342.0,158.7 362.0,164.3 382.0,153.0 402.0,175.7 422.0,170.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,204.0 62.0,56.7 82.0,136.0 102.0,164.3 122.0,181.3 142.0,198.3 162.0,181.3 182.0,181.3 202.0,181.3 222.0,192.7 242.0,181.3 262.0,181.3 282.0,187.0 302.0,192.7 322.0,192.7 342.0,198.3 362.0,209.6 382.0,204.0 402.0,209.6 422.0,198.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">3 % of population</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.2 % of population</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2003</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2022</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">Germany</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">France</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Italy</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Spain</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Poland</text>
</svg>
  <figcaption>Figure 5: Poverty headcount at $3.00 a day (2021 PPP): five countries (2003–2022). Unit: % of population; sample: 5 countries, complete annual series from 2003 to 2022, 20 annual observations (Germany, France, Italy, Spain, Poland); Source: World Bank Open Data (SI.POV.DDAY), see source [12]; reproducible data table: docs/data-verification/wb-res-007-poverty-3usd.csv.</figcaption>
</figure>

## Exercises

1. Of 100 firms, 80 respond; the respondent mean is 6.0% and the non-respondent mean is assumed to be -2.0%. What is the weighted mean?
2. Five firms have growth rates 4.0, 5.0, 6.0, 5.0 and 60.0 (%). What are the mean, median and mean without 60.0?
3. Eight of ten firms have an observed mean of 6.0% and two are missing. What is the full-sample mean if the missing values are 0.0% or 12.0%?
4. In 100 words, state the core metric in "Missing Data, Outliers and Sample Selection", including its denominator and unit.
5. Write "missing data" and "outliers" as observable variables and name the time gap between them.
6. Find one rule change in "sample selection" and explain how it changes sample coverage.
7. In "Missing Data, Outliers and Sample Selection": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Missing Data, Outliers and Sample Selection": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Missing Data, Outliers and Sample Selection": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Three-sentence explanation.** Explain the central conclusion of "Missing Data, Outliers and Sample Selection" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
11. **Counterfactual arithmetic.** Choose one key parameter in "Missing Data, Outliers and Sample Selection", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Missing Data, Outliers and Sample Selection", which claim does registered core source [1] ("e-Handbook of Statistical Methods, 1.3.5.17 Detection of Outliers") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Data Units and Statistical Definitions (RES-001). Using the core concepts of "Missing Data, Outliers and Sample Selection", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** `0.8 × 6.0 + 0.2 × (-2.0) = 4.4%`.

**2.** Mean `80.0 ÷ 5 = 16.0%`; median 5.0%; without 60.0, `20.0 ÷ 4 = 5.0%`.

**3.** At 0.0%: `(8 × 6.0 + 2 × 0.0) ÷ 10 = 4.8%`; at 12.0%: `(8 × 6.0 + 2 × 12.0) ÷ 10 = 7.2%`.

**12.** Reference answer: source [1] is National Institute of Standards and Technology, "e-Handbook of Statistical Methods, 1.3.5.17 Detection of Outliers" (https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Data Units and Statistical Definitions (RES-001). In light of the article's core idea: The same average growth rate changes with who is sampled, who responds, how missing values are filled and how outliers are treated; reporting the rule and a sensitivity range is more honest… Also state the boundary or counterexample: The same average growth rate changes with who is sampled, who responds, how missing values are filled and how outliers are treated; reporting the rule and a sensitivity range is more honest… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] National Institute of Standards and Technology | An outlier is an observation that appears to deviate markedly from other observations in the sample; it may be bad data or a genuine rare value; an erroneous point can be corrected or deleted, but otherwise the observation should not simply be deleted and robust methods should be considered; Grubbs, ESD and box plots help identify outliers, and masking and swamping call for graphical checks. |
| [2] Office for National Statistics (UK) | Missing values due to non-response are imputed using returns from similar businesses; imputation gives better results than deletion, which omits every subject with any missing value; official estimates require minimum response rates (64% by end-August and 74% by end-December). |
| [3] OpenStax | Convenience sampling uses results that are readily available and may be highly biased; sampling bias occurs when some members of the population are less likely to be chosen, leading to incorrect conclusions about the population; non-response or refusal can make respondents unrepresentative of the population. |
| [4] World Bank | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Chemicals (% of value added in manufacturing)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid to basic education executed by UNESCO in Madagascar (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, WFP to Mauritania (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, KfW to Malawi (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, DFID to Niger (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show how survey samples and definitions shape estimates: poverty headcounts depend on survey years, PPP updates and poverty-line choices, and missing years must not be filled with zero. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-007-01"></div>

## Sources

1. NIST/SEMATECH. “e-Handbook of Statistical Methods, 1.3.5.17 Detection of Outliers.” License unknown. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm> (accessed 2026-10-30)
2. Office for National Statistics. “Annual Business Survey technical report: August 2018.” Open Government Licence v3.0. <https://www.ons.gov.uk/businessindustryandtrade/business/businessservices/methodologies/annualbusinesssurveytechnicalreportaugust2018> (accessed 2026-10-30)
3. OpenStax. “Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/1-2-data-sampling-and-variation-in-data-and-sampling> (accessed 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Chemicals (% of value added in manufacturing) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NV.MNF.CHEM.ZS.UN> (accessed 2026-12-19)
8. World Bank. *International aid to basic education executed by UNESCO in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_MDG.BAS.AID.UNESCO> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, WFP to Mauritania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_MRT.BAS.AID.WFP> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, KfW to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_MWI.BAS.AID.KFW> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, DFID to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_NER.BAS.AID.DFID> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator SI.POV.DDAY: Poverty headcount ratio at $3.00 a day (2021 PPP) (% of population)*. World Bank. <https://data.worldbank.org/indicator/SI.POV.DDAY> (accessed 2026-12-21)
