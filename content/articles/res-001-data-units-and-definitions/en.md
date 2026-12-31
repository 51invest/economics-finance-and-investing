---
lang: en
title: Data Units and Statistical Definitions
slug: data-units-and-definitions
summary: Similar labels can hide different denominators, units, frequencies and seasonal adjustments; check definitions before comparing, and never fill missing values with zero.
---


## Research question

Why can two numbers both called “unemployment” or “inflation” fail to be comparable? Data are not pure numbers detached from definitions. Units, denominators, frequency, seasonal adjustment, revisions, geography and price bases change meaning. This article provides a pre-comparison checklist and uses unemployment, price indices, GDP and debt to illustrate common errors.

## Data and definitions

### Units and denominators

- **Levels:** persons, currency amounts, index points.
- **Rates:** unemployment, interest, growth; the denominator must be stated.
- **Indices:** set to 100 at a base period; the level has no direct economic unit.
- **Stocks:** balances at a point in time, such as debt or assets.
- **Flows:** amounts over a period, such as GDP, income or investment.

Suppose 8.5 million people are unemployed and the labor force is 170 million. The unemployment rate is `8.5 / 170 = 5.0%`. That is a share of the labor force, not of the total population. Dividing 8.5 million by a population of 340 million gives about 2.5%, but that is a different indicator and should not be called the unemployment rate.

If a price index rises from 120 to 125, the increase is `125/120 - 1 ≈ 4.17%`, not 5 percentage points and not 5%. The difference of 5 is an index-point change; only a growth-rate conversion gives a percentage change.

GDP is an annual or quarterly flow, while government debt is a stock at a point in time. “Debt rose by 2 trillion this year” (currency unstated in the quote; assume US dollars and an annual flow) must distinguish new borrowing during the year from the change in the outstanding balance. A debt-to-GDP ratio must state the period and definitions of both numerator and denominator.

The variable, population and sample conventions come from OpenStax: data are the values of variables, a population is the set of objects studied, a sample is a subset of the population, and variables are qualitative (categorical) or quantitative (numerical) [1].

## Frequency, seasonal adjustment and revisions

- **Frequency:** monthly, quarterly and annual values are not interchangeable; interpolating a quarterly value to monthly does not create new information.
- **Seasonal adjustment:** adjusted series remove recurring calendar and seasonal variation to reveal trends [3]; unadjusted series retain seasonal movement. Do not mix them, and do not treat a seasonally adjusted monthly change as an annual rate.
- **Revisions:** first releases may be revised. Record the data vintage, access time and release date. Using the latest revision in a historical backtest can introduce look-ahead bias.
- **Missing versus zero:** missing means unknown and must not be filled with zero; zero can be a real observation. Missing values, discontinued series, non-disclosure and true zeros are different states.
- **Nominal versus real:** nominal values are not adjusted for prices; real values use a price index or deflator. If nominal wages rise 5% and CPI rises 3%, real wages rise by about `1.05/1.03 - 1 ≈ 1.94%`, not 2 percentage points.
- **Currency direction:** `USD/JPY` means yen per dollar, while `JPY/USD` means dollars per yen; they are reciprocals. Record the quote direction, date and source.
- **Geography and institutions:** borders, coverage, seasonal-adjustment methods and definitions change; cross-country comparisons cannot rely on labels alone.

What the ONS page states is that seasonal adjustment removes systematic calendar-related variation associated with the time of year so that consecutive periods can be compared [3] (verbatim in source 3's registration). The rule that adjusted and unadjusted series must not be mixed comes from this site's terminology register entry TERM-SEASONAL-ADJUSTMENT (seasonal adjustment; its disambiguation states the prohibition on mixing adjusted and unadjusted series). It is this site's own convention, not a sentence from the ONS page; the same applies to reading a seasonally adjusted monthly change as a year-on-year rate.

## Examples

The four calculations used in this article (hypothetical figures, computed on the definitions stated here): the unemployment rate takes the labor force as denominator, `8.5 / 170 = 5.0%`, while `8.5 / 340 = 2.5%` using the population is a different indicator; index points are not percentages, so a CPI move from 120 to 125 is `125 / 120 - 1 = 4.17%`, not 5 percentage points; a seasonally adjusted index moving from 1.03 to 1.05 is a `1.05 / 1.03 - 1 = 1.94%` month-on-month change; and annualising a monthly 0.3% gives `0.3% x 12 = 3.6%` on a simple basis but `(1.003)^12 - 1 = 3.66%` compounded - both are arithmetically correct, so the text must say which one it uses. These are this article's own calculations and are not taken from any registered source.

| Statement | Problem | Better statement |
| --- | --- | --- |
| “Unemployment is 5%, so 5% of the population is unemployed” | Wrong denominator | 5% of the labor force |
| “CPI rose from 120 to 125, so inflation is 5%” | Index points treated as percent | About 4.17% |
| “Debt increased by 2 trillion this year” (currency unstated) | Stock and flow mixed | State whether this is the balance change or new borrowing |
| “Seasonally adjusted monthly rise of 0.3% means 3.6% for the year” | Mechanical annualization | State the adjustment and use a year-over-year or explicit annualization method |
| “Fill missing values with zero” | Unknown treated as a real value | Keep missing and document the rule |

<figure>
  <svg role="img" aria-labelledby="fig-unit-title fig-unit-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-unit-title">Index points are not percentage points</title>
    <desc id="fig-unit-desc">Two zero-based bars at twenty-four pixels per percentage point. The left bar is the mistaken reading of a CPI move from 120 to 125 as 5 percent, 120 pixels tall; the right bar is the correct 4.17 percent, about 100.1 pixels. They differ by 0.83 percentage points.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="120" y="60" width="80" height="120" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="250" y="79.9" width="80" height="100.1" fill="var(--accent)" opacity="0.85"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Inflation (%, zero baseline, 24 px per point)</text>
      <text x="140" y="56">5.00</text>
      <text x="270" y="76">4.17</text>
      <text x="96" y="200">mistake: points as %</text>
      <text x="228" y="200">correct: 125 ÷ 120 − 1</text>
      <text x="60" y="36" font-size="10">same class of error: "5% unemployment" is of the labour force, not population</text>
    </g>
  </svg>
  <figcaption>Figure 1: two readings of the same CPI move (120 → 125) - treating the 5 index points as 5% (wrong) against 125 ÷ 120 − 1 = 4.17% (right), on a zero baseline at 24 pixels per percentage point. A 0.83-point gap is enough to change policy and real-return conclusions in a low-inflation year; the note below lists a comparable denominator error. Numbers are teaching assumptions.</figcaption>
</figure>

## Robustness and failure conditions

- Splicing series after a definition change can turn a measurement change into an apparent economic change.
- Comparing index levels without checking the base and weighting method can produce wrong growth rates.
- Mixing first releases with later revisions can create look-ahead bias and non-reproducible results.
- Ignoring seasonal, working-day and leap-year effects can turn calendar effects into trends.
- Currency, unit and rounding errors amplify cross-country comparison errors.
- Selection, survivorship and missing-data mechanisms can make descriptive statistics unrepresentative.

## Reproduction checklist

1. Record the source, series code, definition and denominator.
2. State units, currency, price base and scale.
3. Confirm frequency, observation period, release date and access time.
4. Check seasonal adjustment, working-day adjustment and annualization.
5. Distinguish nominal from real, stock from flow, and level from growth rate.
6. Verify geography, institutional definitions and revision vintage.
7. Mark missing values, zeros, discontinued series and estimates.
8. Preserve raw data and transformations so others can reproduce the result.

Stating units explicitly is what makes numbers comparable: the International System of Units defines measurement through seven base units, as described by the NIST Physical Measurement Laboratory [2].

## Strength of conclusions

Only after these checks can two numbers be described as comparable in a stated sense. Consistent definitions support descriptive comparison; they do not establish causation, predictive power or policy effects. If definitions differ, adjust them or state the limitation rather than treating the difference as an economic finding.

<!-- kp-supplement:start -->
## Knowledge-point review

### units

**Definition**: Units are standards of measurement such as yuan, tonnes, kilowatt-hours, percentages and index points, defining meaning and comparability.

**Mechanism**: Conversion, dimensions and pricing basis affect calculations; mixed units cause order-of-magnitude errors, and real versus nominal and total versus per-capita must differ.

**Example**: For example, treating 100 million yuan as 10,000 yuan inflates a thousandfold, and treating a percentage as a decimal changes results.

**Boundary**: Units are not labels; hidden units, FX and index bases mislead, missing axis labels cause misreads, and dimensional checks belong before calculation.

### currencies

**Definition**: A currency is the unit of denomination, and data in different currencies must be converted or FX-adjusted for comparison.

**Mechanism**: Exchange rates, timing and nominal versus real values matter; local currency, dollar and SDR bases differ and conversion adds volatility.

**Example**: For example, comparing GDP at market rates or PPP gives very different results.

**Boundary**: Currency is not simple conversion; FX timing, inflation and controls bias results, PPP does not suit all comparisons, and cross-border data need source and date.

### stocks and flows

**Definition**: A stock is a quantity at a point in time, and a flow is a change over a period; flows accumulate into stocks, and stock change equals inflow minus outflow.

**Mechanism**: GDP and income are flows, while debt, assets and population are stocks; ratios such as debt/GDP mix stock and flow and need horizon and valuation care.

**Example**: For example, annual investment is a flow and the accumulated capital stock is a point value; a deficit is a flow and debt a stock.

**Boundary**: Stocks and flows must not be mixed; treating a flow as a stock misjudges scale, revaluation, FX and depreciation break simple accumulation, and ratios need numerator and denominator definitions.

### data frequency

**Definition**: Frequency is the observation interval, such as daily, monthly, quarterly or annual, affecting volatility, sample size and comparability.

**Mechanism**: High-frequency data have more observations but noise and microstructure bias, low-frequency data are smooth but hide turns, and mixed frequencies need alignment or models.

**Example**: For example, daily return volatility exceeds annualised monthly volatility, and quarterly GDP is smoother than monthly indicators.

**Boundary**: Higher frequency is not always better; daily data have weekend and holiday gaps, low-frequency data are revised, and conversion adds interpolation and aggregation error, so direct comparison fails.

### seasonal adjustment

**Definition**: Seasonal adjustment removes seasonal factors such as weather, holidays and production cycles to reveal trend and cycle.

**Mechanism**: Methods such as X-13ARIMA-SEATS estimate seasonal factors; adjusted data suit month-on-month analysis, while raw data suit year-on-year or specific work.

**Example**: For example, retail swings around Spring Festival, and adjusted data show the underlying trend better.

**Boundary**: Adjustment is not deleting reality; methods, samples and revisions change results, adjusted data can be misread as levels, and abnormal seasons and structural change break factors.

### release dates and timing

**Definition**: Release date is when data first become public, determining when markets can see information, often with calendars and embargoes.

**Mechanism**: Data have preliminary, revised and final values, and release timing differs from the reference period; reactions depend on surprises and revisions.

**Example**: For example, GDP advance estimates come weeks after the quarter and are revised later, and traders watch timing, not just the number.

**Boundary**: Release date is not the data date; time zones, delays and leaks create information advantage, preliminary values are noisy, and using final values in backtests causes look-ahead bias.

### data revisions

**Definition**: Revisions update published data with new information, method changes or rebasing.

**Mechanism**: Revisions affect history, growth rates and model parameters; preliminary and final values can differ greatly and revisions can be systematic.

**Example**: For example, an initial employment estimate later revised down sharply, changing the cyclical read.

**Boundary**: Revisions are not just error fixes; method changes and rebasing create breaks, real-time and final data differ, and backtests should use data available then, not the final vintage.

### missing data and outliers

**Definition**: Missing data are absent observations, and outliers are values far from the distribution or mechanism, due to error, extreme events or structural change.

**Mechanism**: Missingness can be random, conditional or non-random; outliers may be errors or real extremes, handled by deletion, imputation, trimming or robust statistics.

**Example**: For example, survey nonresponse and sensor failures create missing data, while crisis returns are real tails, not errors.

**Boundary**: Missing and outliers must not be deleted blindly; deletion biases samples, imputation invents information, outliers can be the key signal, and handling needs mechanisms and sensitivity.
### Data and institutional check: data units

Before using "data units" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns statistical definitions.

Third, the institutional boundary. stocks and flows is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: data units

Learning "data units" should not stop at a definition. The real exercise is to separate it from "statistical definitions": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "stocks and flows" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of data units still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind statistical definitions reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "data units" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "statistical definitions" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (RES-M04)

This module registers 8 knowledge points: units; currencies; stocks and flows; data frequency; seasonal adjustment; release dates and timing; data revisions; missing data and outliers. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- units (linked articles: RES-001, RES-002, RES-003, RES-004, RES-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- currencies (linked articles: RES-001, RES-002, RES-003, RES-004, RES-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- stocks and flows (linked articles: RES-001, RES-002, RES-003, RES-004, RES-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- data frequency (linked articles: RES-001, RES-002, RES-003, RES-004, RES-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- seasonal adjustment (linked articles: RES-001, RES-002, RES-003, RES-004, RES-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- release dates and timing (linked articles: RES-001, RES-002, RES-003, RES-004, RES-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- data revisions (linked articles: RES-001, RES-002, RES-003, RES-004, RES-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- missing data and outliers (linked articles: RES-001, RES-002, RES-003, RES-004, RES-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Data Revisions, Vintages and Real-Time Information Sets (RES-080).
- Related reading (this article sets no required prerequisites): Stocks and Flows (RES-002), Frequency and Time Alignment (RES-003), Seasonal Adjustment and Revisions (RES-004).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Data Units and Statistical Definitions: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Data Units and Statistical Definitions — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Data Units and Statistical Definitions: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Similar labels</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">can hide differen…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Similar labels</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">can hide differe</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nt denominators,</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> units, frequenc</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ies and seasonal…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Data and definitions</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Data and definiti</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ons: ### Units…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Data and definit</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ions: ### Units</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and denominators</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> Levels: persons</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">, currency…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Data and definitions</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Units and denomin</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ators Levels…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Units and</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">denominators</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Levels: persons,</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> currency</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">amounts, index…</text>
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
  <figcaption>Figure 2: Data Units and Statistical Definitions — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Data Units and Statistical Definitions: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Data Units and Statistical Definitions: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Splicing series after a</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">definition change can turn</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a measurement change into</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">an apparent economic change.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Why can two numbers both</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">called “unemployment” or</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">“inflation” fail to be</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">comparable?…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Data Units and Statistical Definitions — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Data Units and Statistical Definitions: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Data Units and Statistical Definitions: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Similar labels can</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hide different…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Splicing series</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">after a definition…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Why can two numbers both called</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">“unemployment” or “inflation”…</text>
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
  <figcaption>Figure 4: Data Units and Statistical Definitions — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-res-001-gdp-pc-current-5-en-t wbf-res-001-gdp-pc-current-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-res-001-gdp-pc-current-5-en-t">GDP per capita (current US$): five countries (1960–2025)</title>
<desc id="wbf-res-001-gdp-pc-current-5-en-d">World Bank GDP per capita in current US dollars, converted to thousands; complete annual observations for five countries from 1960 to 2025 (66 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 47.8,215.3 53.7,215.3 59.5,215.3 65.4,215.3 71.2,215.3 77.1,215.3 82.9,215.3 88.8,215.3 94.6,215.3 100.5,215.2 106.3,215.2 112.2,215.2 118.0,215.2 123.8,215.2 129.7,215.1 135.5,215.1 141.4,215.1 147.2,215.2 153.1,215.1 158.9,215.1 164.8,215.1 170.6,215.1 176.5,215.0 182.3,215.0 188.2,214.9 194.0,214.9 199.8,215.0 205.7,214.9 211.5,214.9 217.4,214.9 223.2,214.8 229.1,214.8 234.9,214.8 240.8,214.6 246.6,214.4 252.5,214.2 258.3,214.0 264.2,214.0 270.0,213.9 275.8,213.7 281.7,213.6 287.5,213.4 293.4,213.1 299.2,212.7 305.1,212.3 310.9,211.7 316.8,210.6 322.6,209.2 328.5,208.6 334.3,207.3 340.2,205.4 346.0,204.1 351.8,202.8 357.7,201.7 363.5,201.0 369.4,200.9 375.2,199.6 381.1,197.7 386.9,197.2 392.8,196.7 398.6,192.7 404.5,192.6 410.3,192.6 416.2,192.0 422.0,191.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,210.1 47.8,210.0 53.7,209.7 59.5,209.5 65.4,209.1 71.2,208.7 77.1,208.1 82.9,207.8 88.8,207.2 94.6,206.6 100.5,206.2 106.3,205.5 112.2,204.7 118.0,203.6 123.8,202.7 129.7,201.7 135.5,200.3 141.4,198.8 147.2,196.8 153.1,194.9 158.9,193.3 164.8,190.8 170.6,190.0 176.5,188.0 182.3,185.2 188.2,183.3 194.0,181.8 199.8,180.1 205.7,177.7 211.5,175.1 217.4,173.3 223.2,172.5 229.1,170.6 234.9,168.9 240.8,166.6 246.6,164.8 252.5,162.6 258.3,160.0 264.2,157.5 270.0,154.6 275.8,151.4 281.7,150.0 287.5,148.4 293.4,145.8 299.2,141.9 305.1,137.6 310.9,133.8 316.8,130.7 322.6,129.8 328.5,132.2 334.3,129.7 340.2,127.2 346.0,124.3 351.8,121.5 357.7,118.2 363.5,115.2 369.4,113.2 375.2,109.6 381.1,104.6 386.9,100.4 392.8,101.8 398.6,89.5 404.5,77.9 410.3,69.8 416.2,63.5 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,214.5 47.8,214.3 53.7,214.2 59.5,214.0 65.4,213.8 71.2,213.6 77.1,213.4 82.9,213.0 88.8,212.6 94.6,212.2 100.5,211.7 106.3,211.3 112.2,210.0 118.0,208.1 123.8,207.4 129.7,206.8 135.5,205.9 141.4,203.8 147.2,199.2 153.1,198.7 158.9,198.0 164.8,196.4 170.6,197.8 176.5,196.3 182.3,195.3 188.2,194.2 194.0,184.0 199.8,177.4 205.7,169.5 211.5,169.9 217.4,169.0 223.2,162.5 229.1,157.8 234.9,150.0 240.8,143.5 246.6,136.2 252.5,145.0 258.3,151.4 264.2,157.5 270.0,150.1 275.8,145.3 281.7,153.9 287.5,156.7 293.4,152.3 299.2,147.2 305.1,148.1 310.9,151.3 316.8,151.7 322.6,144.4 328.5,141.9 334.3,135.4 340.2,128.8 346.0,127.9 351.8,142.5 357.7,146.4 363.5,152.5 369.4,144.5 375.2,145.5 381.1,143.8 386.9,142.4 392.8,143.0 398.6,142.1 404.5,152.8 410.3,153.3 416.2,155.8 422.0,152.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,213.4 47.8,213.1 53.7,212.9 59.5,212.8 65.4,212.5 71.2,212.3 77.1,212.1 82.9,212.1 88.8,211.9 94.6,211.4 100.5,210.5 106.3,209.8 112.2,208.7 118.0,206.5 123.8,205.5 129.7,204.4 135.5,203.7 141.4,201.8 147.2,198.7 153.1,195.5 158.9,194.0 164.8,197.4 170.6,197.9 176.5,198.0 182.3,199.0 188.2,198.7 194.0,191.6 199.8,185.9 205.7,183.7 211.5,184.0 217.4,176.0 223.2,174.1 229.1,168.6 234.9,170.3 240.8,167.5 246.6,159.5 252.5,161.5 258.3,167.7 264.2,167.1 270.0,167.9 275.8,173.2 281.7,173.3 287.5,170.5 293.4,161.3 299.2,154.5 305.1,153.6 310.9,150.2 316.8,140.8 322.6,133.7 328.5,140.5 334.3,140.7 340.2,131.4 346.0,136.5 351.8,132.1 357.7,129.0 363.5,141.3 369.4,139.5 375.2,134.8 381.1,128.8 386.9,130.9 392.8,131.2 398.6,122.4 404.5,125.9 410.3,118.0 416.2,115.2 422.0,107.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 47.8,215.3 53.7,215.3 59.5,215.3 65.4,215.2 71.2,215.2 77.1,215.3 82.9,215.3 88.8,215.3 94.6,215.2 100.5,215.2 106.3,215.2 112.2,215.2 118.0,215.2 123.8,215.1 129.7,215.2 135.5,215.1 141.4,215.1 147.2,215.1 153.1,215.0 158.9,215.0 164.8,215.0 170.6,214.9 176.5,214.9 182.3,214.9 188.2,214.9 194.0,214.9 199.8,214.8 205.7,214.8 211.5,214.8 217.4,214.8 223.2,214.9 229.1,214.9 234.9,214.9 240.8,214.8 246.6,214.8 252.5,214.7 258.3,214.7 264.2,214.7 270.0,214.7 275.8,214.7 281.7,214.6 287.5,214.6 293.4,214.5 299.2,214.3 305.1,214.2 310.9,214.0 316.8,213.6 322.6,213.7 328.5,213.5 334.3,213.1 340.2,212.9 346.0,212.9 351.8,212.9 357.7,212.7 363.5,212.6 369.4,212.4 375.2,212.0 381.1,212.0 386.9,211.8 392.8,212.1 398.6,211.5 404.5,211.4 410.3,211.1 416.2,210.9 422.0,210.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">97.2 thousand USD (current)</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-7.1 thousand USD (current)</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: GDP per capita (current US$): five countries (1960–2025). Unit: thousand USD (current); sample: 5 countries, complete annual series from 1960 to 2025, 66 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (NY.GDP.PCAP.CD), see source [12]; reproducible data table: docs/data-verification/wb-res-001-gdp-pc-current.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-res-001-gni-pc-ppp-6-en-t wbf-res-001-gni-pc-ppp-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-res-001-gni-pc-ppp-6-en-t">GNI per capita (PPP, current international $): five countries (1990–2025)</title>
<desc id="wbf-res-001-gni-pc-ppp-6-en-d">World Bank GNI per capita in purchasing-power-parity current international dollars, converted to thousands; complete annual observations for five countries from 1990 to 2025 (36 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 52.9,215.1 63.7,214.8 74.6,214.5 85.4,214.1 96.3,213.8 107.1,213.4 118.0,213.0 128.9,212.7 139.7,212.3 150.6,211.8 161.4,211.3 172.3,210.7 183.1,210.0 194.0,209.1 204.9,208.0 215.7,206.5 226.6,204.7 237.4,203.2 248.3,202.0 259.1,200.4 270.0,198.6 280.9,196.8 291.7,195.4 302.6,194.0 313.4,193.2 324.3,191.9 335.1,190.3 346.0,188.1 356.9,185.8 367.7,184.7 378.6,180.1 389.4,176.3 400.3,172.4 411.1,168.9 422.0,165.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,174.9 52.9,174.1 63.7,172.3 74.6,170.8 85.4,168.5 96.3,166.3 107.1,163.8 118.0,160.9 128.9,158.0 139.7,155.1 150.6,151.4 161.4,149.8 172.3,148.5 183.1,146.1 194.0,142.0 204.9,137.6 215.7,132.9 226.6,130.8 237.4,130.7 248.3,133.1 259.1,129.5 270.0,126.3 280.9,122.6 291.7,120.5 302.6,116.6 313.4,113.9 324.3,112.6 335.1,108.7 346.0,103.7 356.9,99.5 367.7,101.6 378.6,89.0 389.4,77.1 400.3,71.0 411.1,64.9 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,180.4 52.9,178.2 63.7,177.1 74.6,176.2 85.4,175.2 96.3,173.4 107.1,171.0 118.0,169.9 128.9,170.4 139.7,170.1 150.6,167.0 161.4,165.7 172.3,164.5 183.1,163.2 194.0,160.5 204.9,157.9 215.7,154.9 226.6,152.1 237.4,151.8 248.3,155.2 259.1,151.8 270.0,150.1 280.9,147.5 291.7,143.5 302.6,142.6 313.4,139.8 324.3,140.6 335.1,138.8 346.0,137.3 356.9,136.0 367.7,136.6 378.6,131.2 389.4,124.0 400.3,117.6 411.1,114.6 422.0,111.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,182.0 52.9,179.5 63.7,178.2 74.6,178.0 85.4,176.4 96.3,175.0 107.1,174.0 118.0,173.2 128.9,171.9 139.7,170.1 150.6,168.3 161.4,166.3 172.3,165.0 183.1,163.6 194.0,160.1 204.9,158.9 215.7,154.1 226.6,150.3 237.4,147.8 248.3,148.6 259.1,144.8 270.0,137.7 280.9,136.3 291.7,133.3 302.6,129.8 313.4,128.7 324.3,122.5 335.1,118.0 346.0,112.6 356.9,107.3 367.7,109.7 378.6,101.6 389.4,89.1 400.3,84.0 411.1,80.6 422.0,77.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.0 52.9,215.0 63.7,214.8 74.6,214.7 85.4,214.6 96.3,214.4 107.1,214.2 118.0,214.1 128.9,213.9 139.7,213.6 150.6,213.5 161.4,213.3 172.3,213.2 183.1,212.8 194.0,212.5 204.9,212.0 215.7,211.5 226.6,211.0 237.4,210.8 248.3,210.4 259.1,209.9 270.0,209.4 280.9,208.8 291.7,208.5 302.6,208.2 313.4,207.8 324.3,207.1 335.1,206.5 346.0,205.6 356.9,204.8 367.7,205.2 378.6,203.3 389.4,201.3 400.3,199.7 411.1,198.1 422.0,196.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">97 thousand international $ (PPP, current)</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-6.1 thousand international $ (PPP, current)</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: GNI per capita (PPP, current international $): five countries (1990–2025). Unit: thousand international $ (PPP, current); sample: 5 countries, complete annual series from 1990 to 2025, 36 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (NY.GNP.PCAP.PP.CD), see source [13]; reproducible data table: docs/data-verification/wb-res-001-gni-pc-ppp.csv.</figcaption>
</figure>

## Exercises

1. **Index growth.** A price index rises from 120 to 125. What is the growth rate, and why is “5%” wrong?
2. **Denominator.** Unemployment is 8.5 million, the labor force is 170 million and the population is 340 million. What is the unemployment rate, and why not divide by population?
3. **Missing and zero.** A monthly series is not published for one month. What happens if it is filled with zero, and how should it be recorded?
4. In 100 words, state the core metric in "Data Units and Statistical Definitions", including its denominator and unit.
5. Write "data units" and "statistical definitions" as observable variables and name the time gap between them.
6. Find one rule change in "stocks and flows" and explain how it changes sample coverage.
7. In "Data Units and Statistical Definitions": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Data Units and Statistical Definitions": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Data Units and Statistical Definitions": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Three-sentence explanation.** Explain the central conclusion of "Data Units and Statistical Definitions" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
11. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "data units" really supports the sentence, and one checks whether a counterfactual is falsifiable.
12. **Source check (advanced).** In "Data Units and Statistical Definitions", which claim does registered core source [1] ("Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** Using the core concepts of "Data Units and Statistical Definitions", state one difference in question, evidence or boundary between this article and another article in the same module, and give one condition under which the conclusion would fail to travel.

<details>
<summary>Suggested answers</summary>

**1.** The growth rate is `125/120 - 1 ≈ 4.17%`. The 5 is an index-point difference; index levels are not percentages and cannot be treated as a growth rate.

**2.** The rate is `8.5 / 170 = 5.0%`; the denominator is the labor force, not the total population. Dividing by population gives a different indicator, not the unemployment rate.

**3.** Filling zero turns “unknown” into “nothing happened,” biasing means, growth rates and correlations. Keep the value missing, record why it was not published, and state the treatment in the analysis.

**12.** Reference answer: source [1] is OpenStax, "Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms" (https://openstax.org/books/introductory-statistics-2e/pages/1-1-definitions-of-statistics-probability-and-key-terms, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: in light of the article's core idea: Example: For example, treating 100 million yuan as 10,000 yuan inflates a thousandfold, and treating a percentage as a decimal changes results. Also state the boundary or counterexample: Example: For example, treating 100 million yuan as 10,000 yuan inflates a thousandfold, and treating a percentage as a decimal changes results. The difference from another article in the module can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-001-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Data are values of variables; a population is the collection of interest, a sample is a subset, and variables are qualitative or quantitative. |
| [2] NIST Physical Measurement Laboratory | The International System of Units defines measurement through seven base units; stating units is a precondition for comparable values. |
| [3] Office for National Statistics (UK) | Seasonal adjustment removes recurring calendar and seasonal variation to reveal trends; adjusted and unadjusted series should not be mixed. Verbatim from the page retrieved 2026-11-04: "The purpose of seasonal adjustment is to remove systematic calendar-related variation associated with the time of the year, that is, seasonal effects. This facilitates comparisons between consecutive time periods." This sentence states only that seasonal adjustment removes systematic calendar-related variation and facilitates comparison between consecutive periods; it does not prohibit mixing adjusted and unadjusted series. |
| [4] NIST | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “B-READY: Utility Services: Overall Score” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Ireland (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Iceland (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Italy (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Japan (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to illustrate unit and price definitions of a single indicator: the current-dollar series mixes real output, inflation and exchange rates and cannot be read as real growth. |
| [13] World Bank | Used alongside GDP per capita in current US dollars to show two definitional gaps, GNI versus GDP and PPP versus market exchange rates: similar names carry different values and meanings. |

## Sources

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “1.1 Definitions of Statistics, Probability, and Key Terms.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/1-1-definitions-of-statistics-probability-and-key-terms> (accessed 2026-10-30)
2. National Institute of Standards and Technology. “SI Units.” <https://www.nist.gov/pml/owm/metric-si/si-units> (accessed 2026-10-30)
3. Office for National Statistics. “Seasonal adjustment.” Open Government Licence v3.0. <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment> (accessed 2026-10-30)
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *B-READY: Utility Services: Overall Score — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.US.OS> (accessed 2026-12-19)
8. World Bank. *Net bilateral aid flows from DAC donors, Ireland (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.IRLL.CD> (accessed 2026-12-19)
9. World Bank. *Net bilateral aid flows from DAC donors, Iceland (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.ISLL.CD> (accessed 2026-12-19)
10. World Bank. *Net bilateral aid flows from DAC donors, Italy (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.ITAL.CD> (accessed 2026-12-19)
11. World Bank. *Net bilateral aid flows from DAC donors, Japan (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.JPNL.CD> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator NY.GDP.PCAP.CD: GDP per capita (current US$)*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.PCAP.CD> (accessed 2026-12-21)
13. World Bank. *World Bank Open Data indicator NY.GNP.PCAP.PP.CD: GNI per capita, PPP (current international $)*. World Bank. <https://data.worldbank.org/indicator/NY.GNP.PCAP.PP.CD> (accessed 2026-12-21)
