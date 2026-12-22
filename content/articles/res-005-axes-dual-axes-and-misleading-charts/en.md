---
lang: en
title: Axes, Dual Axes and Misleading Charts
slug: axes-dual-axes-and-misleading-charts
summary: Axes map values to positions, so changing an axis range or adding a second vertical axis can manufacture crossings and co-movement without touching the data.
---


> By the end of this article, you can see how much a truncated axis or a dual axis magnifies a “change” or a “crossing,” and redraw the data in one unit so a scale choice is not read as an economic fact.

## Research question

Why can the same numbers support opposite conclusions in two charts? Using two hypothetical series, this article tests whether changing the vertical range, or plotting each line against its own axis, moves the crossing point and the visual relationship, and when a crossing carries information. The scope is positional encoding, not errors in the underlying data.

## Data

| Series | Definition | Unit | Frequency | Period | Example (hypothetical) | License |
| --- | --- | --- | --- | --- | --- | --- |
| Revenue | Monthly operating revenue | CNY 100 million | Monthly | Jan–Jun | 100 / 102 / 105 / 107 / 110 / 112 | Not applicable (teaching example) |
| Margin | Net profit ÷ revenue | % | Monthly | Jan–Jun | 8.0 / 7.8 / 7.5 / 7.3 / 7.1 / 7.0 | Not applicable (teaching example) |

## Method and assumptions

A vertical axis maps a value to a position: `p = (v - min) ÷ (max - min)`, so the height per unit is `H ÷ (max - min)`. The same value sits in different places under different ranges, which means slopes and crossings depend on the axis. A dual-axis chart maps the series to two separate scales, so the crossing is set by the data together with both scales, not by the data alone; where the scales differ and overlap, no quantity can be read off the intersection. The examples assume linear axes, a shared horizontal time axis and readers who read the tick labels.

## Results

With the left axis at 95–115 and the right axis at 6.5–8.5 (revenue on the left, margin on the right), revenue in January sits at `(100 - 95) ÷ 20 = 0.25` and margin at `(8.0 - 6.5) ÷ 2 = 0.75`; in March both are 0.50, so the lines cross exactly in March.

Move the right axis to 6.5–8.0 and the margin's position rises to 0.67 in March and is 0.53 in April, while revenue is 0.60 in April; the crossing moves to between late March and early April (about month 3.7, reading the straight segment drawn between the March and April points, which adds no data value). The data did not change.

Truncating the axis changes the impression too: revenue rises from 100 to 112, a 12% increase. On a 0–120 axis that change covers 10% of the height; on 95–115 it covers 60%, so the same increase looks six times steeper.

Indexing both series to January = 100 and plotting them on one axis gives revenue 100→112 and margin 100→87.5, one rising and one falling, with no crossing. Indexing compares relative change, not levels.

<figure>
  <svg role="img" aria-labelledby="fig-axis-title fig-axis-desc" viewBox="0 0 440 230" width="100%">
    <title id="fig-axis-title">The same revenue series under two vertical scales</title>
    <desc id="fig-axis-desc">Two panels plot identical six-month data (100, 102, 105, 107, 110 and 112 hundred-million yuan). The left panel starts its axis at zero and the line looks flat; the right panel truncates the axis to 95-115 and the same line looks steep. The data points are the same in both.</desc>
    <line x1="60" y1="180" x2="235" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="250" y1="180" x2="425" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <polyline points="65,80 98,78 131,75 164,73 197,70 230,68" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <polyline points="255,150 286,138 317,120 348,108 379,90 410,78" fill="none" stroke="var(--accent)" stroke-width="2.5" stroke-dasharray="7 4"></polyline>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Monthly revenue (hundred-million yuan; same data)</text>
      <text x="62" y="200">left: axis 0-120 (zero baseline)</text>
      <text x="252" y="200">right: axis 95-115 (truncated)</text>
      <text x="62" y="222">Jan 100 → Jun 112: a 12% rise</text>
      <text x="252" y="222" font-size="10">same 12%, slope about six times steeper</text>
      <text x="60" y="55" fill="var(--gold)">the steep look is the axis, not the data</text>
    </g>
  </svg>
  <figcaption>Figure 1: one six-month revenue series (100/102/105/107/110/112 hundred-million yuan, teaching assumptions) drawn on a zero baseline (left) and on a truncated 95-115 axis (right). The left panel uses 1 pixel per unit over a 120-unit span, the right 6 pixels per unit over a 20-unit span, so the apparent slope is about six times larger. The data did not change; the axis range changed how big the change looks, and both panels must state their ranges.</figcaption>
</figure>

<figure id="figure-dual-axis-cross">
  <svg role="img" aria-labelledby="fig-dual-title-en fig-dual-desc-en" viewBox="0 0 440 255" width="100%">
    <title id="fig-dual-title-en">The same two series cross in a different month when the right axis changes</title>
    <desc id="fig-dual-desc-en">Two panels show the same revenue and margin data. In the left panel revenue uses the left axis 95 to 115 and margin the right axis 6.5 to 8.5; the lines cross in March. The right panel tightens the margin axis to 6.5 to 8.0; the data are unchanged but the crossing moves to about April.</desc>
    <text x="60" y="18" font-size="10.5" fill="var(--muted)">Left: revenue axis 95–115; margin axis 6.5–8.5</text>
    <text x="430" y="18" font-size="10.5" fill="var(--muted)" text-anchor="end">Right: revenue 95–115; margin 6.5–8.0</text>
    <line x1="60" y1="180" x2="220" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="250" y1="180" x2="410" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <polyline points="60,150 92,138 124,120 156,108 188,90 220,78" fill="none" stroke="var(--accent)" stroke-width="2.2"></polyline>
    <polyline points="60,60 92,72 124,90 156,102 188,114 220,126" fill="none" stroke="var(--gold)" stroke-width="2.2" stroke-dasharray="6 4"></polyline>
    <polyline points="250,150 282,138 314,120 346,108 378,90 410,78" fill="none" stroke="var(--accent)" stroke-width="2.2"></polyline>
    <polyline points="250,40 282,55 314,77 346,91 378,106 410,113" fill="none" stroke="var(--gold)" stroke-width="2.2" stroke-dasharray="6 4"></polyline>
    <circle cx="124" cy="90" r="5" fill="var(--text)"></circle>
    <circle cx="360" cy="99" r="5" fill="var(--text)"></circle>
    <g fill="var(--muted)" font-size="9.5">
      <text x="60" y="200">Jan</text><text x="92" y="200">Feb</text><text x="124" y="200">Mar</text><text x="156" y="200">Apr</text><text x="188" y="200">May</text><text x="220" y="200">Jun</text>
      <text x="250" y="200">Jan</text><text x="282" y="200">Feb</text><text x="314" y="200">Mar</text><text x="346" y="200">Apr</text><text x="378" y="200">May</text><text x="410" y="200">Jun</text>
      <text x="60" y="230">Solid: revenue (left axis); dashed: margin (right axis)</text>
      <text x="60" y="246">Same numbers; another right-axis range moves the crossing from March to April.</text>
    </g>
  </svg>
  <figcaption>Figure 2: the same revenue and margin data mapped to two vertical axes. With a 6.5–8.5 margin axis the lines cross in March; tightening it to 6.5–8.0 moves the crossing to about April. The data do not change, only the scale, so a dual-axis crossing is not an economic event.</figcaption>
</figure>

## Figures in plain language

The first two figures show how a truncated axis and a dual axis change what the eye sees; the next two give two alternatives: index different units to a common base, or answer whether the series really must share one frame before drawing a dual axis.

<figure>
  <svg role="img" aria-labelledby="fig-indexed-lines-title-en fig-indexed-lines-desc-en" viewBox="0 0 440 250" width="100%">
    <title id="fig-indexed-lines-title-en">Revenue and margin both indexed to 100 on one vertical axis</title>
    <desc id="fig-indexed-lines-desc-en">Revenue rises from 100 to 112 (+12%); the margin falls from 8.0% to 7.0%, which is 100 to 87.5 after indexing (−12.5%). Both lines share an 80–115 index axis, so no left-right dual axis or false crossing is needed. Data are illustrative.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Both start at 100: revenue +12%, margin −12.5%</text>
    <rect x="60" y="38" width="12" height="10" fill="var(--accent)"/><text x="78" y="47" font-size="9" fill="var(--muted)" font-family="inherit">Revenue index</text>
    <rect x="150" y="38" width="12" height="10" fill="var(--gold)"/><text x="168" y="47" font-size="9" fill="var(--muted)" font-family="inherit">Margin index</text>
    <line x1="50" y1="200" x2="410" y2="200" stroke="var(--border)" stroke-width="1.2"/>
    <line x1="50" y1="80" x2="50" y2="200" stroke="var(--border)" stroke-width="1.2"/>
    <text x="42" y="84" font-size="8" text-anchor="end" fill="var(--muted)" font-family="inherit">115</text>
    <text x="42" y="204" font-size="8" text-anchor="end" fill="var(--muted)" font-family="inherit">80</text>
    <polyline points="50,131.4 120,124.6 190,114.3 260,107.4 330,97.1 400,90.3" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
    <polyline points="50,131.4 120,140 190,149.6 260,158.6 330,167.1 400,174.3" fill="none" stroke="var(--gold)" stroke-width="2.2" stroke-dasharray="4 3"/>
    <g font-family="inherit" font-size="9" fill="var(--muted)" text-anchor="middle">
      <text x="50" y="222">Jan</text><text x="120" y="222">Feb</text><text x="190" y="222">Mar</text><text x="260" y="222">Apr</text><text x="330" y="222">May</text><text x="400" y="222">Jun</text>
      <text x="400" y="84" text-anchor="end" fill="var(--accent)">112</text>
      <text x="400" y="188" text-anchor="end" fill="var(--gold)">87.5</text>
    </g>
    <text x="20" y="244" font-size="8.5" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: index with start = 100; revenue 100→112 and margin 8.0%→7.0% are illustrative.</text>
  </svg>
  <figcaption>Figure 3: Revenue rises from 100 to 112 (+12%); the margin falls from 8.0% to 7.0%, or 100 to 87.5 after indexing (−12.5%). Both lines share an 80–115 index axis, so no left-right dual axis or false crossing is needed. Unit: index with start = 100; data are illustrative.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-dual-axis-tree-title-en fig-dual-axis-tree-desc-en" viewBox="0 0 440 270" width="100%">
    <title id="fig-dual-axis-tree-title-en">A decision tree before drawing a dual axis</title>
    <desc id="fig-dual-axis-tree-desc-en">First ask whether the two series share a unit: if yes, use one axis; if not, ask whether their co-movement really must be seen together: if not, use side-by-side panels or separate charts; even if they must share a frame, label both axes and do not use a crossing as proof of causation or timing. A dual axis is not the default.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Dual axis is not the default: ask unit first, then shared frame</text>
    <rect x="130" y="44" width="180" height="40" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="220" y="62" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">Do the two series share a unit?</text>
    <line x1="220" y1="84" x2="220" y2="102" stroke="var(--border)" stroke-width="1.2"/>
    <text x="220" y="98" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">No</text>
    <rect x="130" y="104" width="180" height="40" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="220" y="122" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">Must their co-movement be seen together?</text>
    <line x1="130" y1="124" x2="70" y2="124" stroke="var(--border)" stroke-width="1.2"/>
    <text x="100" y="118" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Yes</text>
    <rect x="20" y="140" width="150" height="54" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="95" y="160" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">One axis / index</text>
    <text x="95" y="178" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">same unit or start = 100</text>
    <line x1="310" y1="124" x2="370" y2="124" stroke="var(--border)" stroke-width="1.2"/>
    <text x="340" y="118" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">No</text>
    <rect x="320" y="140" width="110" height="54" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="375" y="160" font-size="8.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Side-by-side panels</text>
    <text x="375" y="178" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">or separate charts</text>
    <rect x="80" y="212" width="280" height="42" rx="7" fill="var(--surface)" stroke="var(--border)"/>
    <text x="220" y="230" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">If they must share a frame: label both axes, units, and ranges</text>
    <text x="220" y="246" font-size="8" text-anchor="middle" fill="var(--gold)" font-family="inherit">Do not read the crossing as cause, turning point, or a trade signal</text>
    <text x="20" y="266" font-size="8" fill="var(--muted)" font-family="inherit" text-anchor="start">A judgment process, not a single rule; if dual axes are required, label both ranges.</text>
  </svg>
  <figcaption>Figure 4: First ask whether the two series share a unit, then whether their co-movement must be seen together; if not, use side-by-side panels or separate charts. Even if they must share a frame, label both axes, units, and ranges, and do not read a crossing as cause, a turning point, or a trade signal. A judgment process, not a single rule.</figcaption>
</figure>

## Robustness

A log axis makes equal percentage changes equal heights and stops high bases from looking steeper, but a log axis and a base-of-100 transform both require every value to be positive; rebasing to June = 100 leaves the direction unchanged; splitting the chart into two stacked panels with a shared time axis and one vertical axis each is safer than overlapping scales. Growth rates give revenue +2.0%, +2.9%, +1.9%, +2.8%, +1.8%. The margin is already a percentage, so its "growth rates" of -2.5%, -3.8%, -2.7%, -2.7%, -1.4% are relative changes of that percentage, not percentage-point differences, which readers often misread; percentage-point changes are the safer framing. The two directions are opposite and the magnitudes differ. If a conclusion changes with the axis range, what changed is the picture, not the data. This project's own transformation rule is stricter: docs/03-data-and-technology.md allows a start-of-period value of 100 only for prices and positive-valued indices, forbids the transform when the start is zero or negative, and keeps rate series in raw percentage points, basis-point changes or an explicit standardisation rather than a base-of-100 or growth-of-growth reading. Rebasing the margin to 100 and reading its "growth" above is therefore a demonstration of the misleading device, not a recommended construction here.

The number and width of classes are themselves a choice: OpenStax states that a histogram labels the horizontal axis with what the data represent and the vertical axis with frequency or relative frequency, and that bars or classes must be selected, commonly five to fifteen [3].

## Limitations

Reading a chart depends on habit and colour, and this article only covers position and scale. Dual axes are not always wrong: when units differ and both series must be shown, keep them, but label both units, state why the ranges were chosen and avoid reading a crossing as an event. Truncating a line chart can be defensible; truncating a bar chart breaks the length encoding. The numbers are hypothetical, and the analysis says nothing about the chart maker's intent. The confirmed site convention overrides the general practice: verification charts here do not use dual axes — series of different units go into stacked panels sharing one horizontal axis, and only series of the same unit may share a vertical axis or be indexed to a common start (see the preview-chart conventions in HANDOFF). The geometric analysis of dual axes above explains how they manufacture a misreadable crossing; it is not permission to use them in this site's charts.

A histogram splits the data range into equal-sized classes that the user may set arbitrarily or by a rule, with frequency on the vertical axis and the measured variable on the horizontal, which is why it shows centre, spread, skewness, outliers and modes — the NIST/SEMATECH handbook wording [2].

## Reproduction

Record the data table, each axis minimum and maximum, any indexing or log transform, and the plotting code and version; recompute key positions with `p`; report the interval where the lines cross rather than saying only that they cross.

## Strength of conclusions

The results are descriptive: the axis choice changes the picture, the crossing follows from the data and the two scales together, and a crossing does not show which series leads, prove causation, or establish correlation. It is fair to say a chart crosses under a stated axis range; it is not fair to say the crossing is an economic event.

A scatter plot places Y on the vertical axis and X on the horizontal to show the relationship between two variables, and no statistical procedure can prove causation from it; the same limit stated in the NIST/SEMATECH handbook applies to the dual-axis charts here [1]. Our judgements about axis mapping, truncated axes, log axes and dual axes are geometric derivations and our own framing. The three sources support the scatter-plot convention and histogram definition and binning; they are not cited as backing for these chart-drawing conclusions.

<!-- kp-supplement:start -->
## Knowledge-point review

### chart coordinates

**Definition**: Coordinates map values to positions and scales, using Cartesian axes, time axes and categorical axes.

**Mechanism**: Axis range, origin and tick spacing determine visual slopes; truncated axes exaggerate or compress changes, and zero and negative handling affect reading.

**Example**: For example, the same price series can look very different under different axis ranges.

**Boundary**: Coordinates are not neutral; truncation, non-zero origins and unequal ticks mislead, irregular time axes and point density affect perception, and units and ranges must be labelled.

### dual axes

**Definition**: Dual axes use left and right vertical scales for two quantities of different units or magnitudes on one chart.

**Mechanism**: They show correlation but scale choice can create or hide relationships; alignment, colour and labels determine readability.

**Example**: For example, GDP and unemployment with different units can use dual axes, but scaling can make them look synchronised or divergent.

**Boundary**: Dual axes are not a default; scale manipulation misleads, readers misread crossings, comparisons should standardise or facet, and dual axes need clear labels and caution.

### indexing

**Definition**: Indexing rebases a series to 100 or 1 at a base date for comparing relative changes across different scales.

**Mechanism**: It preserves growth rates but loses absolute levels; base choice, chaining and year-on-year matter, and series need a common base.

**Example**: For example, setting two stocks to 100 at the start compares cumulative gains rather than price levels.

**Boundary**: Indexing is not raw data; base manipulation exaggerates differences, absolute scale and volatility are hidden, and dividends, FX and composition can make indices incomparable.

### logarithmic scales

**Definition**: A logarithmic scale shows proportional rather than absolute differences, with equal distances representing equal percentage changes.

**Mechanism**: Log axes suit long-run growth, multiple orders of magnitude and heavy tails; zero and negatives cannot be shown, and readers may misread absolute gaps.

**Example**: For example, 10 to 20 and 100 to 200 are equally spaced on a log axis.

**Boundary**: Log is not a default; it compresses large values, changes visual slopes, readers may underrate absolute changes, zero and extreme handling is limited, and labelling is essential.

### facets and small multiples

**Definition**: Faceting splits data into small multiples by category on shared or independent scales for comparing patterns without dual axes.

**Mechanism**: Shared or independent coordinates affect comparability; small multiples suit many categories, trend comparison and avoiding overplotting.

**Example**: For example, inflation faceted by country reveals common trends and local differences.

**Boundary**: Faceting is not simple slicing; too many categories fragment, independent scales hide absolute gaps, sparse groups are noisy, and facet choice can hide aggregate patterns.

### scatter plots

**Definition**: A scatter plot shows the joint distribution of observations on two axes, revealing correlation, clusters, outliers and nonlinearity.

**Mechanism**: Point size, transparency and fitted lines add information; overplotting obscures, and a correlation coefficient does not replace visual pattern.

**Example**: For example, income versus consumption can show nonlinear saturation and outliers.

**Boundary**: Scatter is not causal; correlation can come from a third variable, axis truncation and density mislead, and fitted lines can overread noise.

### heatmaps

**Definition**: A heatmap uses colour to represent values in a matrix, common for correlation, geography, time and group comparisons.

**Mechanism**: Colour scale, ordering and missing values determine reading; clustering reveals patterns but can create visual groups.

**Example**: For example, a correlation heatmap shows asset co-movement with colour intensity.

**Boundary**: Heatmaps are not precise reading; colour blindness, printing and scale choice mislead, clustering order can be manipulated, colour is poor for exact comparison, and values and legends are needed.

### distribution charts

**Definition**: Distribution charts show frequencies, densities, quantiles or tails via histograms, box plots, density plots and Q-Q plots.

**Mechanism**: Box plots show median and quartiles, histograms frequencies, density plots smooth; tails and multimodality need specific checks.

**Example**: For example, a return histogram shows fat tails and skew, and box plots compare group medians and dispersion.

**Boundary**: Distribution charts are not just averages; binning, smoothing and axes change shape, box plots hide multimodality, and means can mask tails and subgroups.

### misleading charts and accessibility

**Definition**: Misleading charts distort conclusions through truncated axes, cherry-picking, wrong proportions, dual axes and missing baselines; accessibility makes charts readable for colour-blind, low-vision and device-diverse users.

**Mechanism**: Distortion comes from axis manipulation, area-value mismatch, selective periods and causal hints; accessibility needs contrast, colour redundancy, alt text and scaling.

**Example**: For example, a truncated axis makes a tiny difference look huge, and red-green contrast fails colour-blind readers.

**Boundary**: Charts are not decoration; distortion can be intentional or accidental, accessibility is not an add-on, and colour-only, animated and low-contrast designs exclude users, so design must include it.
### Data and institutional check: axes

Before using "axes" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns dual axes.

Third, the institutional boundary. visual encoding is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: axes

Learning "axes" should not stop at a definition. The real exercise is to separate it from "dual axes": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "visual encoding" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of axes still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind dual axes reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "axes" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "dual axes" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

## Related

- Required prerequisite: Data Units and Statistical Definitions (RES-001).
- Related reading: Stocks and Flows (RES-002), Covariance and Correlation (RES-010).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. On an axis of 95–115, what is the position of 107?
2. With the left axis at 95–115 and the right at 6.5–8.5, in which month do the lines cross?
3. Why do the lines stop crossing after indexing?
4. In 100 words, state the core metric in "Axes, Dual Axes and Misleading Charts", including its denominator and unit.
5. Write "axes" and "dual axes" as observable variables and name the time gap between them.
6. Find one rule change in "visual encoding" and explain how it changes sample coverage.
7. In "Axes, Dual Axes and Misleading Charts": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Axes, Dual Axes and Misleading Charts": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Axes, Dual Axes and Misleading Charts": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "axes" from "Axes, Dual Axes and Misleading Charts" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Counterfactual arithmetic.** Choose one key parameter in "Axes, Dual Axes and Misleading Charts", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Axes, Dual Axes and Misleading Charts", which claim does registered core source [1] ("NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Data Units and Statistical Definitions (RES-001). Using the core concepts of "Axes, Dual Axes and Misleading Charts", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** `(107 - 95) ÷ 20 = 0.60`.

**2.** March: revenue `(105 - 95) ÷ 20 = 0.50` and margin `(7.5 - 6.5) ÷ 2 = 0.50`.

**3.** Both series share one unit (January = 100), so positions are comparable, and one series rises while the other falls.

**12.** Reference answer: source [1] is National Institute of Standards and Technology, "NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot" (https://www.itl.nist.gov/div898/handbook/eda/section3/eda33q.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Data Units and Statistical Definitions (RES-001). In light of the article's core idea: Example: For example, the same price series can look very different under different axis ranges. Also state the boundary or counterexample: Example: For example, the same price series can look very different under different axis ranges. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-005-01"></div>

<div data-photo="PH-RES-005-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] National Institute of Standards and Technology | A scatter plot places variable Y on the vertical axis and variable X on the horizontal axis to show the relationship between two variables; it reveals association, but no statistical procedure proves cause and effect. |
| [2] National Institute of Standards and Technology | A histogram splits the data range into equal-sized bins (classes) that the user may define arbitrarily or by a rule; the vertical axis is frequency and the horizontal axis the response variable, and it shows centre, spread, skewness, outliers and multiple modes. |
| [3] OpenStax | A histogram has a horizontal axis labelled with what the data represent and a vertical axis labelled frequency or relative frequency; the number of bars or classes must be chosen, commonly between five and fifteen. |
| [4] World Bank | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Statistical performance indicators (SPI): Pillar 1 data use score (scale 0-100)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Adjusted prevalence of persons aged 15 to 24 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 15 to 24 years)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Adjusted prevalence of persons aged 25 to 34 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 25 to 34 years)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Adjusted prevalence of persons aged 35 to 44 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 35 to 44 years)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Adjusted prevalence of persons aged 45 to 54 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 45 to 54 years)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. National Institute of Standards and Technology; SEMATECH. “Scatter Plot.” *NIST/SEMATECH e-Handbook of Statistical Methods*, 1.3.3.26. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda33q.htm> (accessed 2026-10-30)
2. National Institute of Standards and Technology; SEMATECH. “Histogram.” *NIST/SEMATECH e-Handbook of Statistical Methods*, 1.3.3.14. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda33e.htm> (accessed 2026-10-30)
3. Illowsky, B. and Dean, S. “Histograms, Frequency Polygons, and Time Series Graphs.” *Introductory Statistics 2e*, OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/2-2-histograms-frequency-polygons-and-time-series-graphs> (accessed 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Statistical performance indicators (SPI): Pillar 1 data use score (scale 0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.SPI.PIL1> (accessed 2026-12-19)
8. World Bank. *Adjusted prevalence of persons aged 15 to 24 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 15 to 24 years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/adj_al_alot_dfcl_seeing_1524> (accessed 2026-12-19)
9. World Bank. *Adjusted prevalence of persons aged 25 to 34 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 25 to 34 years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/adj_al_alot_dfcl_seeing_2534> (accessed 2026-12-19)
10. World Bank. *Adjusted prevalence of persons aged 35 to 44 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 35 to 44 years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/adj_al_alot_dfcl_seeing_3544> (accessed 2026-12-19)
11. World Bank. *Adjusted prevalence of persons aged 45 to 54 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 45 to 54 years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/adj_al_alot_dfcl_seeing_4554> (accessed 2026-12-19)
