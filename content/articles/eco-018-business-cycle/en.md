---
lang: en
title: The Business Cycle
slug: business-cycle
summary: >-
  The business cycle alternates expansion and contraction; a recession runs from
  peak to trough, and the dates are usually assigned after the fact.
---

## Definition

The **business cycle** is the alternation of expansion and contraction in overall economic activity. A **recession** is a significant decline in real GDP; a **depression** is an especially lengthy and deep recession [1]. A **peak** is the high point before a recession, and a **trough** is the low point before recovery. A recession runs from peak to trough, and an expansion runs from trough to peak [1].

## Intuition

The economy does not grow in a straight line. Demand shocks, supply shocks, financial conditions, and policy changes spread through income, employment, and investment, pushing output around its potential level. In a recession, firms cut production and hiring and unemployment rises; in an expansion, the reverse occurs. Cycle length and depth vary, so historical averages are not a timetable.

## Formal expression

`g_t = (Y_t ÷ Y_{t-1} - 1) × 100%`, where `Y_t` is real GDP, that is, output already adjusted for price changes and measured as a flow in the statistic's own currency per year; `g_t` is in % per year.

`output gap = (Y - Y*) ÷ Y* × 100%`, where `Y*` is estimated potential output; the denominator is potential output, not actual output, so a negative gap means actual output sits below potential.

Recession depth = `Y_trough ÷ Y_peak - 1`; the gain needed to regain the peak = `Y_peak ÷ Y_trough - 1`. The two use different denominators, so their absolute values are not equal.

The National Bureau of Economic Research (NBER) is a private research organization that tracks U.S. business cycles and announces peak and trough dates [1]. Recession effects can persist after the official end date.

## When it applies

1. **Real GDP is revised.** First estimates are not final [2], and two quarterly declines do not automatically make an official recession; dates are assigned after the fact.
2. **Potential output is unobservable.** The output gap depends on models and estimates and can be revised.
3. **Cycles are irregular.** Expansions and recessions differ in length and depth, so a fixed cycle cannot forecast the next turning point.
4. **Aggregates hide differences.** National GDP can rise while some regions, industries, or households are still contracting.
5. **Slower growth is not a recession.** Lower positive growth is still expansion; a recession requires a significant decline in activity.

Scope note: potential output and the output gap, the "two consecutive quarters" rule of thumb, the NBER’s multi-indicator determination, and the tendency of equity markets to lead the real economy are all outside the supports of the registered sources (the OpenStax 19.3 review confirms it contains neither "output gap" nor "two quarters"). This article presents them as textbook convention and empirical practice — a methodological statement, not a conclusion quoted from the registered sources.

## Worked example

Suppose an economy's real GDP follows this hypothetical path, stated as a constant-price teaching index with year 1 equal to 100 and not converted into any currency; only its ratios are used:

| Year | Real GDP (teaching index) | Annual growth | Phase |
| --- | ---: | ---: | --- |
| 1 | 100.0 | — | Expansion |
| 2 | 102.0 | +2.00% | Peak |
| 3 | 100.5 | -1.47% | Trough |
| 4 | 101.5 | +1.00% | Recovery |
| 5 | 104.0 | +2.46% | Expansion |

The year-3 decline is `100.5 ÷ 102.0 - 1 ≈ -1.47%`; regaining the year-2 peak requires `102.0 ÷ 100.5 - 1 ≈ +1.49%`. If potential output in year 3 is 103.0 on the same index, the output gap is `(100.5 - 103.0) ÷ 103.0 ≈ -2.43%`. Annual growth in the table is measured against the previous year and rounded to two decimal places; all figures are teaching assumptions, not data.

## Figure

<figure>
  <svg role="img" aria-labelledby="cycle-title cycle-desc" viewBox="0 0 460 240" width="100%">
    <title id="cycle-title">Hypothetical five-year real GDP path</title>
    <desc id="cycle-desc">A line joins the assumed real GDP values for years 1 through 5: 100.0, 102.0, 100.5, 101.5 and 104.0. Year 2 is the peak and year 3 the trough; the assumed potential output of 103.0 for year 3 is marked with a dashed hollow circle above that year's point. Vertical axis ticks are 99, 101, 103 and 105 and the axis does not start at zero.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="50" y1="20" x2="50" y2="190"></line>
      <line x1="50" y1="190" x2="430" y2="190"></line>
      <line x1="50" y1="133.3" x2="430" y2="133.3" stroke-dasharray="3 4"></line>
      <line x1="50" y1="76.7" x2="430" y2="76.7" stroke-dasharray="3 4"></line>
      <line x1="50" y1="20" x2="430" y2="20" stroke-dasharray="3 4"></line>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit" text-anchor="end">
      <text x="44" y="194">99</text>
      <text x="44" y="137">101</text>
      <text x="44" y="81">103</text>
      <text x="44" y="24">105</text>
    </g>
    <polyline fill="none" stroke="var(--secondary)" stroke-width="2.2" points="50,161.7 145,105 240,147.5 335,119.2 430,48.3"></polyline>
    <g fill="var(--secondary)">
      <circle cx="50" cy="161.7" r="3.4"></circle>
      <circle cx="145" cy="105" r="3.4"></circle>
      <circle cx="240" cy="147.5" r="3.4"></circle>
      <circle cx="335" cy="119.2" r="3.4"></circle>
      <circle cx="430" cy="48.3" r="3.4"></circle>
    </g>
    <circle cx="240" cy="76.7" r="4.5" fill="none" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="2 2"></circle>
    <g fill="var(--text)" font-size="11" font-family="inherit" text-anchor="middle">
      <text x="145" y="88">Peak</text>
      <text x="240" y="170">Trough</text>
      <text x="240" y="62">Potential output</text>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit" text-anchor="middle">
      <text x="50" y="208">Year 1</text>
      <text x="145" y="208">Year 2</text>
      <text x="240" y="208">Year 3</text>
      <text x="335" y="208">Year 4</text>
      <text x="430" y="208">Year 5</text>
      <text x="240" y="229">Vertical axis starts at 99, not zero</text>
    </g>
  </svg>
  <figcaption>Figure 1: the hypothetical real GDP path, with the peak in year 2, the trough in year 3, and a dashed circle for the potential output assumed for year 3. The values match the table in &quot;Worked example&quot;; this is a schematic, not real statistics.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Common mistakes

**Two consecutive quarters of decline mean an official recession.** That is a common rule of thumb, not the only criterion; dates are assigned after a broader assessment.

**A recession is a depression.** A depression is an especially lengthy and deep recession, with no fixed threshold.

**Growth below trend is a recession.** Positive growth is still expansion, only slower.

**A stock-market fall is a recession.** Equity prices reflect expectations and discount rates and can move independently of real activity.

## Connections

Prerequisites ECO-011 (GDP and national accounts) and ECO-014 (employment and unemployment). Continue with ECO-019 (monetary policy transmission) and ECO-020 (fiscal policy and the multiplier). For the long-run trend, see ECO-017 (growth and productivity).

### Decision sheet: business cycle, recession and output gap on one table

This sheet does not repeat the definition of “The Business Cycle”. It puts “business cycle”, “recession” and “output gap” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in business cycle would move output gap? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of business cycle first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between business cycle and recession? “Two consecutive quarters of decline mean an official recession.” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from recession to output gap. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-018: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-018: Write the refutation. If business cycle rises and output gap does not move as expected, recession may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-018: Bring the institution back. business cycle is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-018: If only one line can survive, keep the threshold for output gap: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-018: This sheet is not a one-off exercise. Whenever a new number appears, return to the business cycle or output gap cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-018: When archiving the sheet for “The Business Cycle”, write the business cycle and output gap headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-018: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Boundary case: How much rebound from the trough counts as recovery?

A real GDP index falls from 102.0 to 100.5, a decline of 1.47%. Returning to the previous peak requires 102.0 ÷ 100.5 - 1 = 1.49%, not 1.47%. If potential output in year three is 103.0, the output gap is (100.5 - 103.0) ÷ 103.0 = -2.43%; even a return to 102.0 remains about one percentage point below potential. If a recession is defined as two consecutive quarters of contraction, but revised data show only one negative quarter, the label is withdrawn.

The conclusion reverses when potential output is revised down: if potential falls from 103 to 101, the same 100.5 leaves a gap of only -0.5%, and the policy reading shifts from “deep recession” to “near normal”. The boundary is that cycle dates are ex-post markers of peaks and troughs, not real-time forecasts. Using year-on-year growth instead of peak-to-trough analysis confuses a slowdown in trend with a cyclical contraction.

All numbers are teaching assumptions, not official statistics.

Cycle analysis must also separate level from speed. Output returning to its previous peak does not mean capacity use, employment and credit have returned; some indicators lag, and others shift permanently after structural change. Splitting recovery into output, income, investment and confidence avoids replacing the whole cycle with one aggregate.

Cycle policy must also account for data revisions and publication lags; real-time judgment is harder than ex-post reconstruction.

## Related

- Required prerequisite: GDP and National Accounts (ECO-011), Employment and Unemployment (ECO-014).
- Related reading: Monetary Policy Transmission (ECO-019), Fiscal Policy and the Multiplier (ECO-020).
- See also: Growth and Productivity (ECO-017).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

The business cycle is not a mechanical rule that a boom must be followed by a bust; it is the joint movement of output, employment, income and prices around potential. Recession start and end dates are assigned after the fact and real-time data are revised; the output gap is an estimate, not an observation. Judge the cycle with production, employment, orders, inventories and credit together, not one quarter of GDP. Policy responses also change cycle length, so historical averages lose predictive force. Public references for the institutional definitions are cited [3][4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">The Business Cycle: mechanism chain</title>
    <desc id="fig-batch-chain-desc">The Business Cycle — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Business Cycle: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The business</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">cycle alternates…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The business</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cycle alternates</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> expansion and</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">contraction; a</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">recession runs…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">business cycle…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">business cycle</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is the alternati</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">on of expansion</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and contraction…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">economy's real…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">economy's real</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP follows</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">this hypothetica</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">l path, stated…</text>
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
  <figcaption>Figure 2: The Business Cycle — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">The Business Cycle: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Business Cycle: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The business cycle is the</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">alternation of expansion</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and contraction in overall</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">economic activity.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Two consecutive quarters of</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">decline mean an official</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">recession.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: The Business Cycle — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">The Business Cycle: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Business Cycle: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The business cycle</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">alternates expansion…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The business cycle</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is the alternation…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Two consecutive quarters of</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">decline mean an official…</text>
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
  <figcaption>Figure 4: The Business Cycle — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-018-gdpgr-5-en-t wbf-eco-018-gdpgr-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-018-gdpgr-5-en-t">Real GDP growth: five countries (1990–2024)</title>
<desc id="wbf-eco-018-gdpgr-5-en-d">World Bank annual real GDP growth; complete annual observations for five countries from 1990 to 2024 (35 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,154.0 53.2,169.6 64.4,141.2 75.5,147.2 86.7,137.2 97.9,147.7 109.1,139.2 120.2,133.9 131.4,133.6 142.6,131.2 153.8,136.8 164.9,161.3 176.1,155.4 187.3,146.9 198.5,138.6 209.6,141.5 220.8,146.9 232.0,153.1 243.2,167.9 254.4,189.0 265.5,147.6 276.7,156.5 287.9,150.8 299.1,152.2 310.2,149.0 321.4,145.7 332.6,154.5 343.8,149.5 354.9,145.5 366.1,148.5 377.3,185.1 388.5,120.5 399.6,149.0 410.8,145.8 422.0,146.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,138.0 53.2,95.3 64.4,56.7 75.5,59.6 86.7,66.2 97.9,82.4 109.1,90.6 120.2,95.9 131.4,106.7 142.6,108.1 153.8,101.6 164.9,103.5 176.1,96.4 187.3,89.5 198.5,89.3 209.6,79.0 220.8,69.4 232.0,57.8 243.2,93.0 254.4,95.0 265.5,85.7 276.7,94.6 287.9,107.2 299.1,107.8 310.2,110.3 321.4,114.0 332.6,115.7 343.8,114.8 354.9,115.8 366.1,121.2 377.3,150.4 388.5,101.6 399.6,144.2 410.8,126.3 422.0,129.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,127.6 53.2,128.7 64.4,153.0 75.5,176.5 86.7,148.4 97.9,156.9 109.1,160.7 120.2,154.2 131.4,152.3 142.6,152.1 153.8,146.3 164.9,155.9 176.1,170.6 187.3,173.0 198.5,159.6 209.6,161.9 220.8,138.5 232.0,146.1 243.2,161.8 254.4,212.3 265.5,136.3 276.7,139.2 287.9,164.9 299.1,165.1 310.2,151.2 321.4,154.8 332.6,150.9 343.8,146.0 354.9,159.1 366.1,160.3 377.3,200.4 388.5,137.7 399.6,154.1 410.8,176.7 422.0,168.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,130.4 53.2,142.0 64.4,162.1 75.5,172.8 86.7,161.0 97.9,150.4 109.1,144.7 120.2,158.1 131.4,182.7 142.6,171.5 153.8,145.4 164.9,166.5 176.1,168.1 187.3,158.0 198.5,152.2 209.6,154.3 220.8,156.7 232.0,155.2 243.2,177.9 254.4,215.3 265.5,136.3 276.7,170.3 287.9,155.9 299.1,153.1 310.2,161.7 321.4,154.7 332.6,163.3 343.8,156.0 354.9,162.2 366.1,171.2 377.3,202.4 388.5,140.8 399.6,158.3 410.8,163.1 422.0,170.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,202.9 53.2,160.7 64.4,173.0 75.5,130.2 86.7,122.9 97.9,135.7 109.1,151.5 120.2,142.2 131.4,166.1 142.6,165.1 153.8,134.4 164.9,157.9 176.1,144.8 187.3,159.8 198.5,123.6 209.6,143.7 220.8,137.7 232.0,121.2 243.2,128.8 254.4,169.8 265.5,109.8 276.7,137.6 287.9,153.7 299.1,145.2 310.2,164.8 321.4,196.6 332.6,194.5 343.8,158.4 354.9,154.8 366.1,159.2 377.3,194.5 388.5,131.4 399.6,145.1 410.8,143.4 422.0,142.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">15.9 % per year</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-7.6 % per year</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">United States</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">China</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Germany</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Japan</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Brazil</text>
</svg>
  <figcaption>Figure 5: Real GDP growth: five countries (1990–2024). Unit: % per year; sample: 5 countries, complete annual series from 1990 to 2024, 35 annual observations (United States, China, Germany, Japan, Brazil); Source: World Bank Open Data (NY.GDP.MKTP.KD.ZG), see source [13]; reproducible data table: docs/data-verification/wb-eco-018-gdpgr.csv.</figcaption>
</figure>

## Exercises

1. **Concept check.** Define peak, trough, recession, and expansion.
2. **Calculation.** On the same kind of hypothetical constant-price index, with no currency conversion, real GDP falls from 200 to 190 and then rises to 193. Find the recession decline, the rebound, and how far output still trails the prior peak.
3. **Conditions.** Why are two quarters of initial GDP data insufficient to establish a recession?
4. Explain the causal chain between “business cycle” and “recession” with the article's framework, and name one observable indicator.
5. In "The Business Cycle": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "business cycle" really supports the sentence, and one checks whether a counterfactual is falsifiable.
7. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
8. **Source check (advanced).** In "The Business Cycle", which claim does registered core source [1] ("Principles of Economics 3e, 19.3 Tracking Real GDP over Time") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: GDP and National Accounts (ECO-011), Employment and Unemployment (ECO-014). Using the core concepts of "The Business Cycle", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "The Business Cycle" and state one assumption or boundary.
11. **Condition check.** Condition 1 in the "when it applies" section of "The Business Cycle" is: Real GDP is revised. First estimates are not final [2], and two quarterly declines do not automatically make an official recession; dates are assigned Explain why it is necessary and give a counterexample or consequence when it fails.

<details>
<summary>Suggested answers</summary>

**1.** The peak is the high point before a recession; the trough is the low point before recovery; a recession runs from peak to trough; an expansion runs from trough to peak.

**2.** The decline is `190 ÷ 200 - 1 = -5.00%`; the rebound is `193 ÷ 190 - 1 ≈ +1.58%`; output remains `193 ÷ 200 - 1 = -3.50%` below the prior peak.

**3.** GDP estimates are revised, and dating also relies on a range of indicators such as employment and is settled after the fact; two quarters of initial readings can mislead.

**8.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 19.3 Tracking Real GDP over Time" (https://openstax.org/books/principles-economics-3e/pages/19-3-tracking-real-gdp-over-time, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: GDP and National Accounts (ECO-011), Employment and Unemployment (ECO-014). In light of the article's core idea: The business cycle is the alternation of expansion and contraction in overall economic activity.  Also state the boundary or counterexample: Real GDP is revised.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: The business cycle is the alternation of expansion and contraction in overall economic activity.  Boundary or assumption: Real GDP is revised. 

**11.** Reference answer: Real GDP is revised. First estimates are not final [2], and two quarterly declines do not automatically make an official recession; dates are assigned after the fact. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-018-01"></div>

<div data-photo="PH-ECO-018-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | A significant decline in real GDP is a recession, while an especially lengthy and deep recession is a depression; the peak is the high point before a recession and the trough the low point before recovery; a recession runs from peak to trough and an expansion from trough to peak; the NBER is a private research organization that tracks U.S. business cycles. |
| [2] U.S. Bureau of Economic Analysis | GDP is a comprehensive measure of U.S. economic activity, valuing final goods and services without double counting intermediate inputs; changes in GDP are a popular indicator of overall economic health; real GDP is adjusted for price changes, and historical estimates are revised. |
| [3] OpenStax | Used to check the public definition or institutional background for “business cycle” and “recession”; all worked numbers remain teaching assumptions. |
| [4] OpenStax | Used to check the public definition or institutional background for “business cycle” and “recession”; all worked numbers remain teaching assumptions. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Claims on central government, etc. (% GDP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Poverty Gap ($1.90 a day)-Rural” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Poverty Gap ($2.50 a day)-Rural” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Poverty Gap ($4 a day)-Rural” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Poverty Gap ($1.90 a day)-Urban” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Poverty gap at $3.00 a day (2021 PPP) (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show growth fluctuations and common shocks across five countries; annual real growth mixes cycle and trend and is not the output gap. |

## Sources

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "19.3 Tracking Real GDP over Time." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/19-3-tracking-real-gdp-over-time> (accessed 2026-10-30)
2. U.S. Bureau of Economic Analysis. "Gross Domestic Product." <https://www.bea.gov/data/gdp/gross-domestic-product> (accessed 2026-10-30)
3. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.2 Microeconomics and Macroeconomics*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-2-microeconomics-and-macroeconomics
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Claims on central government, etc. (% GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FS.AST.CGOV.GD.ZS> (accessed 2026-12-19)
8. World Bank. *Poverty Gap ($1.90 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.PGap.1.90usd> (accessed 2026-12-19)
9. World Bank. *Poverty Gap ($2.50 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.PGap.2.5usd> (accessed 2026-12-19)
10. World Bank. *Poverty Gap ($4 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.PGap.Poor4uds> (accessed 2026-12-19)
11. World Bank. *Poverty Gap ($1.90 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.PGap.1.90usd> (accessed 2026-12-19)
12. World Bank. *Poverty gap at $3.00 a day (2021 PPP) (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.POV.GAPS> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator NY.GDP.MKTP.KD.ZG: GDP growth (annual %)*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.MKTP.KD.ZG> (accessed 2026-12-21)
