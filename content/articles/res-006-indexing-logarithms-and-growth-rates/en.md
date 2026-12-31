---
lang: en
title: 'Indexing, Logarithms and Growth Rates'
slug: indexing-logarithms-and-growth-rates
summary: >-
  An index turns a level into a ratio to a base period, and a logarithm turns
  that ratio into additive changes; growth rates, compound annual growth and
  doubling times are comparable only when definitions, base periods and price
  bases match.
---

## Research question

The same numbers can be read as an index with a base year of 100, as period growth rates, or as the slope of a logged series. If year 0 has index 100.00 and year 4 has 146.41, the four-year increase is 46.41%; compounding gives 10.00% a year, while the annualized log difference is 9.53%. The question is what each answers, when they can be substituted, and when they mislead. Scope: the arithmetic of indexing and growth rates; all numbers are hypothetical.

## Data

Suppose an annual index equals 100.00 in base year 0 and grows 10.00% each year.

| Series | Definition | Unit | Frequency | Period | Example (hypothetical) | License |
| --- | --- | --- | --- | --- | --- | --- |
| Index | Base year = 100; current value ÷ base value × 100 | Index | Annual | Years 0–4 | 100.00 / 110.00 / 121.00 / 133.10 / 146.41 | Not applicable (teaching example) |
| Annual growth | Change from previous year | % | Annual | Years 1–4 | 10.00 / 10.00 / 10.00 / 10.00 | Not applicable (teaching example) |
| CAGR | Constant annual rate linking endpoints | %/year | Annual | Years 0–4 | 10.00 | Not applicable (teaching example) |
| Log difference | ln(year 4 ÷ year 0) | Log points | Annual | Years 0–4 | 0.3812 | Not applicable (teaching example) |

Quarterly real GDP growth is annualized by multiplying by four, and only real GDP is used for comparisons across periods — the annualization convention taken from OpenStax [2].

## Method and assumptions

Indexing sets `I_t = 100 × V_t ÷ V_0`, so the base year is always 100; rebasing changes the level, `I_t = 100 × V_t ÷ V_b`. When two series are compared side by side, first keep the periods both of them have, then rebase both to the same date = 100; the shared starting point is a result of rebasing, not a property of the data. The period growth rate is `g_t = V_t ÷ V_{t-1} - 1`; the compound annual growth rate is `g = (V_T ÷ V_0)^(1/T) - 1`, which assumes the same rate compounds every year. The log difference is `ln(V_T) - ln(V_0) = ln(V_T ÷ V_0)`, which equals the sum of period `ln(1+g_t)` terms; for small annual growth `ln(1+g) ≈ g`, so annualized log growth is close to the geometric mean. A log scale plots `ln(V_t)`: constant growth is a straight line with slope `ln(1+g)`; equal vertical distances represent equal proportional, not absolute, changes. Doubling time is `ln 2 ÷ ln(1+g)`, approximated by 70 ÷ the percentage growth rate. The examples assume consistent definitions, frequency and price basis; for nominal values, deflate with a price index first.

A price index follows OpenStax: the cost of the base-year basket is set to 100, the current index equals current cost divided by base-year cost times 100, and inflation is (new − old) ÷ old × 100 [1].

## Results

The index rises from 100.00 to 146.41, a total increase of 46.41%, and the CAGR is `(1.4641)^(1/4) - 1 = 10.00%`. The log difference is `ln(1.4641) = 0.3812`; annualized, `0.3812 ÷ 4 = 0.0953`, or 9.53%, which is 0.47 percentage points below 10.00% because of compounding and the log approximation; the gap widens with growth. Rebasing to year 2 gives 82.64 for year 0 and 121.00 for year 4; every level changes, but the year-4-to-year-0 ratio and the period growth rates do not, because rebasing multiplies all levels by the same constant. At 10.00%, the exact doubling time is `ln 2 ÷ ln 1.10 = 7.27` years; the rule of 70 gives 7.0 years, a difference of 0.27 years. On a linear axis the annual increment rises from 10.00 to 13.31 and looks larger each year; on a log axis every year adds 0.0953, so the slope is constant.

<figure>
  <svg role="img" aria-labelledby="fig-log-title fig-log-desc" viewBox="0 0 420 230" width="100%">
    <title id="fig-log-title">A geometrically growing index looks convex</title>
    <desc id="fig-log-desc">A zero-based line chart from year 0 to year 4, one pixel per index point. The five values are 100, 110, 121, 133.1 and 146.41, each year growing by ten percent.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <polyline points="70,80 140,70 210,59 280,46.9 350,33.6" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <g fill="var(--gold)">
      <circle cx="70" cy="80" r="4.5"></circle>
      <circle cx="140" cy="70" r="4.5"></circle>
      <circle cx="210" cy="59" r="4.5"></circle>
      <circle cx="280" cy="46.9" r="4.5"></circle>
      <circle cx="350" cy="33.6" r="4.5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Index (base year = 100, zero baseline, 1 px per point)</text>
      <text x="58" y="92">100.00</text>
      <text x="128" y="82">110.00</text>
      <text x="198" y="71">121.00</text>
      <text x="262" y="59">133.10</text>
      <text x="330" y="46">146.41</text>
      <text x="64" y="200">year 0</text>
      <text x="200" y="200">year 2</text>
      <text x="336" y="200">year 4</text>
      <text x="60" y="214">growth 10.00% every year; CAGR 10.00%</text>
      <text x="60" y="226">log gap ln(146.41/100) = 0.3812 = 4 × ln(1.10)</text>
    </g>
  </svg>
  <figcaption>Figure 1: the index rises from 100.00 to 146.41 and looks convex on a zero-based axis, yet every year grows by exactly 10.00% and the compound annual rate is also 10.00%. The curve bends because the absolute increment of geometric growth widens each year, not because the rate is accelerating; the log difference of 0.3812 equals 4 × ln(1.10), which is why this is a straight line on a log scale. Numbers are teaching assumptions.</figcaption>
</figure>

<figure id="figure-log-axis-line">
  <svg role="img" aria-labelledby="fig-logline-title-en fig-logline-desc-en" viewBox="0 0 420 220" width="100%">
    <title id="fig-logline-title-en">The same index series is a straight line on a log axis</title>
    <desc id="fig-logline-desc-en">Years zero to four on the horizontal axis and natural logarithms on the vertical axis, with ticks at index values 100, 110, 121, 133.1 and 146.41. The five points lie on one straight line and rise by equal vertical distances each year.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="60" y1="180" x2="60" y2="30" stroke="var(--border)" stroke-width="1"></line>
    <polyline points="70,170 140,137.5 210,105 280,72.5 350,40" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <g fill="var(--gold)">
      <circle cx="70" cy="170" r="4.5"></circle><circle cx="140" cy="137.5" r="4.5"></circle><circle cx="210" cy="105" r="4.5"></circle><circle cx="280" cy="72.5" r="4.5"></circle><circle cx="350" cy="40" r="4.5"></circle>
    </g>
    <g fill="var(--muted)" font-size="10.5" font-family="inherit">
      <text x="60" y="18">Log axis: equal proportional changes take equal vertical distances</text>
      <text x="66" y="186">Year 0: 100.00</text><text x="136" y="154">110.00</text><text x="206" y="122">121.00</text><text x="276" y="90">133.10</text><text x="342" y="58">146.41</text>
      <text x="60" y="206">Each step = ln(1.10) ≈ 0.0953; the slope is constant</text>
    </g>
  </svg>
  <figcaption>Figure 2: the same index series on a log vertical axis. The values 100, 110, 121, 133.10 and 146.41 grow at a constant ratio, so each step is ln(1.10) ≈ 0.0953 and the five points fall on a straight line. The convexity on a linear axis is growing absolute increments, not a rising growth rate.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Robustness

Rebase, change the endpoints and recompute with quarterly or monthly data; compare log differences with simple growth rates; deflate nominal series before comparing; if the series has a break, definition change or reweighting, split the sample and document it. If a claim holds only for one base period or one segment, report that. Failure conditions include zeros or negative values (the log is undefined), a changed basket, reweighting, and splicing indices with different definitions.

The natural logarithm is defined by an integral, logarithms to any base satisfy log_a z = ln z ÷ ln a, and log differences can be used to express proportional change; the log conventions here follow the NIST/SEMATECH handbook [3].

## Limitations

Index levels depend on the base period and basket, so levels from different bases are not comparable; a fixed basket has substitution bias, and quality change and coverage affect the reading. CAGR links only the endpoints and hides the path; the same endpoints can come from very different paths. Log differences are symmetric: a 100% rise is +0.693 log points and a 50% fall is -0.693 log points, equal in size but opposite in sign, so readers can mistake log changes for percentages. A log axis cannot show zero or negative values and compresses large values. The numbers are hypothetical and describe no country, market or institution.

## Reproduction

Record the series code, base period, units, frequency, price basis, deflator, formula, software version and rounding; keep the raw values and script; check `1.10^4 = 1.4641` and `ln(1.4641) = 0.3812`; label teaching assumptions separately from observations.

## Strength of conclusions

These are index arithmetic and descriptive conversions: the index rose 46.41%, the CAGR was 10.00% and annualized log growth was 9.53%. It is not fair to say growth was steady, that the rate can be extrapolated forward, or that any factor caused it. CAGR is the constant rate connecting two points, not proof about the path; a log axis changes the presentation, not the data.

### Decision sheet: indexing, logarithms and growth rates on one table

This research sheet starts with whether the question can be falsified. For “Indexing, Logarithms and Growth Rates”, write “indexing”, “logarithms” and “growth rates” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of indexing: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and logarithms sit at the same level.

Next, the scope relationship between logarithms and growth rates: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-006: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-006: Finally, the refutation: if growth rates disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-006: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-006: If only one line can survive, keep the reproduction condition for growth rates: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-006: This sheet is not a one-off exercise. Whenever a new number appears, return to the indexing or growth rates cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-006: When archiving the sheet for “Indexing, Logarithms and Growth Rates”, write the indexing and growth rates headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-006: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Boundary case: From 100 to 200 in ten years: CAGR 7.18%, doubling time 9.66 years

A value rises from 100 to 200. The ten-year compound annual growth rate is (200 ÷ 100)^(1/10) - 1 = 7.18%. The log difference is ln(200) - ln(100) = 0.693, and doubling time is ln2 ÷ ln1.0718 = 9.66 years; the rule of 70 gives 70 ÷ 7.18 ≈ 9.75 years, close enough. Over only five years, CAGR is 2^(1/5) - 1 = 14.87%, while doubling time is still five years; the same “doubling” implies a different annual speed.

The conclusion reverses when the base or price convention changes: moving the base from 100 to 150 changes the index level but not the growth rate; using nominal values without deflating lets inflation lift CAGR. The boundary is that indexing changes only the level, log differences can be added, and CAGR assumes constant compounding. The three are not substitutes.

All numbers are teaching assumptions, not statistics.

Growth comparisons also require consistent conventions. Nominal versus real, arithmetic versus geometric averages, and start-versus-end bases all change the number; mixing conventions can distort ranking. Align prices, base periods and compounding assumptions before asking which series grew faster.

## Related

- Continue with: Units and Dimensions: Scale Traps in Charts (RES-038), Axes, Dual Axes and Misleading Charts: Case Study on "Coordinates" and "Dual Axes" (RES-054), Chart Integrity: Dual Axes, Log Scales, Truncated Y-Axes and Misleading Risks (RES-062).
- Required prerequisite: Data Units and Statistical Definitions (RES-001).
- Related reading: Frequency and Time Alignment (RES-003), Axes, Dual Axes and Misleading Charts (RES-005).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Indexing, Logarithms and Growth Rates: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Indexing, Logarithms and Growth Rates — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Indexing, Logarithms and Growth Rates: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">An index turns a</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">level into a…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An index turns</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a level into a</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ratio to a base</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">period, and a</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">logarithm turns…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Record the…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Record the</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">series code,</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">base period,</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">units, frequency…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Data</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">annual index…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">annual index</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">equals 100.00</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">in base year 0</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and grows…</text>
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
  <figcaption>Figure 3: Indexing, Logarithms and Growth Rates — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Indexing, Logarithms and Growth Rates: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Indexing, Logarithms and Growth Rates: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Index levels depend on the</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">base period and basket, so</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">levels from different bases</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are not comparable; a fixed…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The same numbers can be</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">read as an index with a</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">base year of 100, as period</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">growth rates, or as the…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Indexing, Logarithms and Growth Rates — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Indexing, Logarithms and Growth Rates: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Indexing, Logarithms and Growth Rates: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An index turns a</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">level into a ratio…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Index levels depend</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">on the base period…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The same numbers can be read as</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">an index with a base year of…</text>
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
  <figcaption>Figure 5: Indexing, Logarithms and Growth Rates — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-res-006-cpi-index-em-6-en-t wbf-res-006-cpi-index-em-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-res-006-cpi-index-em-6-en-t">Consumer price index (2010 = 100): five emerging economies (1986–2025)</title>
<desc id="wbf-res-006-cpi-index-em-6-en-d">World Bank consumer price index (2010 = 100); complete annual observations for five countries from 1986 to 2025 (40 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,197.7 51.7,196.4 61.5,192.9 71.2,188.8 81.0,187.9 90.7,187.0 100.5,185.2 110.2,180.8 119.9,172.4 129.7,165.2 139.4,161.0 149.2,159.5 158.9,159.9 168.7,160.7 178.4,160.5 188.2,160.1 197.9,160.5 207.6,159.9 217.4,157.8 227.1,156.8 236.9,155.8 246.6,152.9 256.4,149.2 266.1,149.7 275.8,147.6 285.6,143.9 295.3,142.0 305.1,140.1 314.8,138.6 324.6,137.5 334.3,136.0 344.1,134.7 353.8,133.1 363.5,130.7 373.3,128.6 383.0,127.8 392.8,126.0 402.5,125.8 412.3,125.6 422.0,125.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,204.1 51.7,203.1 61.5,202.0 71.2,201.1 81.0,199.8 90.7,197.6 100.5,195.5 110.2,194.3 119.9,192.1 129.7,189.8 139.4,187.5 149.2,185.5 158.9,181.5 168.7,180.0 178.4,178.5 188.2,177.2 197.9,175.5 207.6,174.0 217.4,172.4 227.1,170.6 236.9,168.0 246.6,165.0 256.4,160.8 266.1,154.9 275.8,147.6 285.6,141.6 295.3,134.6 305.1,126.5 314.8,120.6 324.6,116.0 334.3,111.1 344.1,107.6 353.8,103.4 363.5,99.2 373.3,91.5 383.0,85.1 392.8,76.4 402.5,68.6 412.3,61.3 422.0,57.6"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,215.3 51.7,215.3 61.5,215.3 71.2,215.3 81.0,215.3 90.7,215.3 100.5,215.3 110.2,214.6 119.9,200.4 129.7,190.5 139.4,186.6 149.2,184.6 158.9,183.6 168.7,182.1 178.4,179.8 188.2,177.3 197.9,174.1 207.6,168.1 217.4,164.9 227.1,161.5 236.9,159.2 246.6,157.2 256.4,153.9 266.1,150.9 275.8,147.6 285.6,143.1 295.3,139.3 305.1,134.5 314.8,129.4 324.6,121.7 334.3,113.5 344.1,110.0 353.8,106.1 363.5,102.0 373.3,98.4 383.0,88.7 392.8,76.9 402.5,70.6 412.3,64.3 422.0,56.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,209.0 51.7,208.4 61.5,207.8 71.2,207.4 81.0,206.7 90.7,205.9 100.5,205.2 110.2,204.3 119.9,203.3 129.7,202.2 139.4,201.1 149.2,200.3 158.9,191.5 168.7,186.6 178.4,185.5 188.2,182.1 197.9,178.1 207.6,175.6 217.4,173.2 227.1,168.8 236.9,162.7 246.6,159.4 256.4,153.7 266.1,150.9 275.8,147.6 285.6,144.0 295.3,141.0 305.1,136.2 314.8,131.1 324.6,125.8 334.3,122.6 344.1,119.1 353.8,116.0 363.5,113.0 373.3,111.0 383.0,109.4 392.8,105.0 402.5,100.9 412.3,98.4 422.0,96.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,214.3 51.7,212.9 61.5,210.1 71.2,209.0 81.0,207.4 90.7,205.6 100.5,204.0 110.2,202.9 119.9,202.1 129.7,197.5 139.4,191.3 149.2,186.4 158.9,181.7 168.7,176.2 178.4,172.5 188.2,169.7 197.9,167.4 207.6,165.3 217.4,162.9 227.1,160.8 236.9,158.9 246.6,156.6 256.4,153.6 266.1,150.3 275.8,147.6 285.6,145.3 295.3,142.5 305.1,139.7 314.8,136.6 324.6,134.5 334.3,132.2 344.1,127.2 353.8,122.9 363.5,119.5 373.3,116.3 383.0,110.6 392.8,102.4 402.5,96.1 412.3,90.5 422.0,85.8"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">253.2 index (2010 = 100)</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-18.8 index (2010 = 100)</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1986</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">India</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Brazil</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Indonesia</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Mexico</text>
</svg>
  <figcaption>Figure 6: Consumer price index (2010 = 100): five emerging economies (1986–2025). Unit: index (2010 = 100); sample: 5 countries, complete annual series from 1986 to 2025, 40 annual observations (China, India, Brazil, Indonesia, Mexico); Source: World Bank Open Data (FP.CPI.TOTL), see source [12]; reproducible data table: docs/data-verification/wb-res-006-cpi-index-em.csv.</figcaption>
</figure>

## Exercises

1. An index rises from 100.00 to 146.41 over four years. What are the total increase and the CAGR?
2. What is `ln(146.41 ÷ 100)`, and what is the annualized log growth?
3. At 10.00% growth, what are the exact doubling time and the rule-of-70 estimate?
4. With year 4 as the base (=100), what is the year-0 index?
5. **Source check (advanced).** In "Indexing, Logarithms and Growth Rates", which claim does registered core source [1] ("Principles of Economics 3e, 22.1 Tracking Inflation") support? State the claim and give two checks for the source's currency and definition.
6. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Data Units and Statistical Definitions (RES-001). Using the core concepts of "Indexing, Logarithms and Growth Rates", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
7. **Concept check.** In 2–3 sentences, explain the core concept of "Indexing, Logarithms and Growth Rates" and state one assumption or boundary.
8. **Figure check.** Read Figure 1 of "Indexing, Logarithms and Growth Rates": A geometrically growing index looks convex. Describe what it shows (object, unit or sample) and one relationship visible in it.
9. **Summary check (1).** In 2–3 sentences, restate the central question and conclusion of "Indexing, Logarithms and Growth Rates", and note one limitation.
10. **Summary check (2).** In 2–3 sentences, restate the central question and conclusion of "Indexing, Logarithms and Growth Rates", and note one limitation.
11. **Summary check (3).** In 2–3 sentences, restate the central question and conclusion of "Indexing, Logarithms and Growth Rates", and note one limitation.

<details>
<summary>Suggested answers</summary>

**1.** Total increase `146.41 ÷ 100 - 1 = 46.41%`; CAGR `(1.4641)^(1/4) - 1 = 10.00%`.

**2.** `ln(1.4641) = 0.3812`; annualized `0.3812 ÷ 4 = 0.0953 = 9.53%`.

**3.** Exact `ln 2 ÷ ln 1.10 = 7.27` years; rule of 70 `70 ÷ 10 = 7.0` years.

**4.** `100 ÷ 1.4641 = 68.30`.

**5.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 22.1 Tracking Inflation" (https://openstax.org/books/principles-economics-3e/pages/22-1-tracking-inflation, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**6.** Reference answer: Required prerequisite: Data Units and Statistical Definitions (RES-001). In light of the article's core idea: An index turns a level into a ratio to a base period, and a logarithm turns that ratio into additive changes; growth rates, compound annual growth and doubling times are comparable only whe… Also state the boundary or counterexample: An index turns a level into a ratio to a base period, and a logarithm turns that ratio into additive changes; growth rates, compound annual growth and doubling times are comparable only whe… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**7.** Reference answer: An index turns a level into a ratio to a base period, and a logarithm turns that ratio into additive changes; growth rates, compound annual growth and doubling times are comparable only whe…

**8.** Reference answer — Figure 1, "A geometrically growing index looks convex". Caption: Figure 1: the index rises from 100.00 to 146.41 and looks convex on a zero-based axis, yet every year grows by exactly 10.00% and the compound annual rate is also 10.00%. The curve bends because the absolute increment of geometric growth widens each year, not because the rate is accelerating; the log difference of 0.3812 equals 4 × ln(1.10), which is why this is a straight line on a log scale. Numbers are teaching assumptions.

**9.** Reference answer: An index turns a level into a ratio to a base period, and a logarithm turns that ratio into additive changes; growth rates, compound annual growth and doubling times are comparable only when definitions, base periods and price bases match.

**10.** Reference answer: An index turns a level into a ratio to a base period, and a logarithm turns that ratio into additive changes; growth rates, compound annual growth and doubling times are comparable only when definitions, base periods and price bases match.

**11.** Reference answer: An index turns a level into a ratio to a base period, and a logarithm turns that ratio into additive changes; growth rates, compound annual growth and doubling times are comparable only when definitions, base periods and price bases match.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-006-01"></div>

<div data-photo="PH-RES-006-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | A price index sets the base-year basket cost equal to 100, and the index for another period equals its basket cost divided by the base-year cost times 100; the inflation rate is (new value − old value) ÷ old value × 100. |
| [2] OpenStax | Quarterly real GDP growth is annualized by multiplying the quarterly change by four; real GDP is used to compare output over time. |
| [3] National Institute of Standards and Technology | The natural logarithm is defined by an integral; a logarithm to a general base satisfies log_a z = ln z ÷ ln a; log differences can express proportional changes. |
| [4] NIST | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Fertilizer consumption (kilograms per hectare of arable land)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, GIZ/BMZ to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNICEF to Guinea (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNESCO to Cambodia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNESCO to Laos (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to illustrate indexing and base-year choice: rebasing an index changes its scale but not its growth rates, and cross-country index levels still reflect national base prices and weights. |

## Sources

1. OpenStax. “Principles of Economics 3e, 22.1 Tracking Inflation.” CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/22-1-tracking-inflation> (accessed 2026-10-30)
2. OpenStax. “Principles of Economics 3e, 19.3 Tracking Real GDP over Time.” CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/19-3-tracking-real-gdp-over-time> (accessed 2026-10-30)
3. National Institute of Standards and Technology. “NIST Digital Library of Mathematical Functions, 4.2 Logarithm.” U.S. Government work (public domain, 17 U.S.C. §105). <https://dlmf.nist.gov/4.2> (accessed 2026-10-30)
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Fertilizer consumption (kilograms per hectare of arable land) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/AG.CON.FERT.ZS> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, GIZ/BMZ to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_ETH.BAS.AID.GIZ> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, UNICEF to Guinea (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_GIN.BAS.AID.ADPP.UNICEF> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, UNESCO to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_KHM.BAS.AID.UNESCO> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, UNESCO to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_LAO.BAS.AID.UNESCO> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator FP.CPI.TOTL: Consumer price index (2010 = 100)*. World Bank. <https://data.worldbank.org/indicator/FP.CPI.TOTL> (accessed 2026-12-21)
