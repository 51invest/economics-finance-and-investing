---
lang: en
title: Price Indices and Inflation
slug: price-indices-and-inflation
summary: A price index tracks the cost of a fixed basket, and inflation is its percentage change; the index level itself is not the inflation rate.
---


## Definition

A **price index** compares the total cost of the same basket of goods and services in two periods, with the base period set to 100 [1]. **Inflation** is a sustained rise in the price level, measured as the percentage change in a price index [1]. The **consumer price index** (CPI) is built from a household consumption basket [1]. The World Bank carries it as a comparable country series under the labels "Inflation, consumer prices (annual %)" and "International Financial Statistics database, International Monetary Fund (IMF)" (verbatim text sits in source 3's supports), i.e. an **annual, year-on-year** percentage [3]; the `π_t` used in this article is a period-over-period change, so the two bases must not be mixed and a citation of that series has to say it is an annual rate. How the basket and weights are set differs by jurisdiction: the textbook gives the U.S. procedure, where a Consumer Expenditure Survey of about 7,000 households determines the representative basket [2]; this article does not generalise that to every statistical agency. The weights show the relative importance of each spending category.

## Intuition

Suppose a basket of three goods costs 200 yuan in the base period and 214 yuan now. The index is `214 ÷ 200 × 100 = 107`. That means prices are 7% above the base period, not "107% higher." If the previous index was 105, the current inflation rate is `107 ÷ 105 - 1 ≈ 1.90%`. The index answers "how much more expensive than the base period," while the inflation rate answers "how much more expensive than the previous period." The two are not interchangeable.

## Formal expression

`I_t = (basket cost_t ÷ basket cost_0) × 100`; `I_t` is the index level, expressed in index points with the base period equal to 100, so it carries no currency; basket costs are in the currency used here (yuan) [1].

`π_t = (I_t ÷ I_{t-1} - 1) × 100%`; `π_t` is the inflation rate of the current period relative to the previous one, in percent [1].

Deflating a nominal figure gives its value in base-period prices: `real value = nominal value ÷ (I_t ÷ 100)`; the real value is in the same currency as the nominal value, but stated at base-period prices. The CPI uses a fixed-weight basket drawn from consumer expenditure surveys and covers household consumption [2]. The GDP deflator is `nominal GDP ÷ real GDP × 100` and covers all GDP components [2]. Because coverage and weights differ, the two measures usually differ.

## When it applies

1. **The basket must represent the population.** A national average basket does not describe the spending patterns of low-income or elderly households, and the same headline index can feel very different across households.
2. **Fixed weights create substitution bias.** Consumers substitute toward goods whose prices rise less, so fixed weights can overstate the rise in the cost of living [2].
3. **Quality and new goods.** Quality improvements and new products enter the basket with a lag; incomplete adjustment biases the index upward [2].
4. **Level versus rate.** Rebasing changes the index level but usually not the inflation rate.
5. **Prices do not move together.** The index is a weighted average, so it can rise while some individual prices fall [1].

## Worked example

Suppose a basket costs 200 yuan in the base period, 210 yuan in year 1, and 214 yuan in year 2. The index is `210 ÷ 200 × 100 = 105` in year 1 and `214 ÷ 200 × 100 = 107` in year 2. Year-1 inflation is `105 ÷ 100 - 1 = 5.00%` and year-2 inflation is `107 ÷ 105 - 1 ≈ 1.90%`; the cumulative rise relative to the base period is `107 ÷ 100 - 1 = 7%`. Each inflation rate in the table is the change relative to the previous period, in percent. All figures are teaching assumptions, not statistics.

| Period | Basket cost (yuan) | Index (base = 100) | Inflation rate (vs. previous period) |
| --- | ---: | ---: | ---: |
| Base period | 200 | 100 | — |
| Year 1 | 210 | 105 | 5.00% |
| Year 2 | 214 | 107 | 1.90% |

<figure>
  <svg role="img" aria-labelledby="fig-idx-title fig-idx-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-idx-title">Price index rebased to 100 in the base period</title>
    <desc id="fig-idx-desc">Three bars drawn from a zero baseline: base period 100, year 1 105, year 2 107. Bar heights are exactly proportional to the index. The year-on-year inflation rates are 5.00% and 1.90%.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="34.5" width="60" height="145.5" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="190" y="27.3" width="60" height="152.7" fill="var(--accent)" opacity="0.7"></rect>
    <rect x="290" y="24.4" width="60" height="155.6" fill="var(--accent)" opacity="0.9"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="16">Index (base = 100)</text>
      <text x="112" y="30">100</text>
      <text x="212" y="23">105</text>
      <text x="312" y="20">107</text>
      <text x="160" y="60">+5.00%</text>
      <text x="262" y="60">+1.90%</text>
      <text x="100" y="200">Base</text>
      <text x="196" y="200">Year 1</text>
      <text x="296" y="200">Year 2</text>
    </g>
  </svg>
  <figcaption>Figure 1: basket costs of 200, 210 and 214 rebased to a &quot;base = 100&quot; index give 100, 105 and 107, with inflation of +5.00% and +1.90% between consecutive periods. Bars start at zero and their heights are exactly proportional to the index; the amounts are teaching assumptions, not any real index.</figcaption>
</figure>

## Common mistakes

**An index of 107 means prices rose 107%.** It means prices rose 7% relative to the base period [1].

**Falling inflation means falling prices.** Inflation falling from 5% to 2% still means prices are rising, only more slowly; a sustained fall in prices is deflation.

**A higher CPI means every good became more expensive.** The index is a weighted average, and individual prices can fall.

**One index can deflate everything.** Coverage and weights differ, so the index should match the series being deflated.

<!-- kp-supplement:start -->
## Knowledge-point review

### wages and prices

**Definition**: Wages are labour compensation and prices are the level of goods and services; they interact through costs, demand and expectations.

**Mechanism**: Wage growth above productivity raises unit labour costs and may lead firms to price higher, while price inflation feeds back into wage bargaining.

**Example**: For example, a restaurant raises menu prices after a minimum-wage increase, but weaker demand can blunt the wage-to-price pass-through.

**Boundary**: A wage-price spiral is not automatic; bargaining power, productivity, import prices and monetary policy determine pass-through, and real wages depend on inflation.

### unemployment

**Definition**: Unemployment is the state of being able to work, seeking work and lacking a job; the rate divides unemployed people by the labour force.

**Mechanism**: Frictional unemployment reflects matching and turnover, structural unemployment reflects skill-job mismatch, and cyclical unemployment reflects weak demand.

**Example**: For example, after automation, assemblers lacking new skills may stay jobless even when nearby logistics jobs are open.

**Boundary**: Statistics may miss discouraged workers and zero-hour jobs; low unemployment can coexist with poor job quality, so one indicator is not enough.

### inflation expectations

**Definition**: Inflation expectations are households', firms' and markets' views of future price growth, feeding into wages, pricing and financial contracts.

**Mechanism**: Expectations can become self-fulfilling through front-loading purchases, wage indexation and interest pricing; central-bank communication, rules and credibility shape anchoring.

**Example**: For example, a firm expecting 5 percent cost growth writes that increase into contracts, bringing actual inflation closer to the expectation.

**Boundary**: Expectations are unobservable; surveys, market breakevens and models are noisy, and household and market expectations can diverge.

### Phillips curve

**Definition**: The Phillips curve describes a short-run negative relationship between unemployment and wage or price inflation.

**Mechanism**: Expected inflation and supply shocks shift the curve; in the long run, if expectations adjust, unemployment returns to its natural rate and the trade-off weakens.

**Example**: For example, overheating lowers unemployment and firms bid up wages, raising inflation; tightening then lifts unemployment and cools prices.

**Boundary**: The curve is not a stable law; globalisation, energy shocks, productivity and monetary institutions change its slope, and empirical versions are sensitive to sample and definition.

### deflation and stagflation

**Definition**: Deflation is a sustained fall in the general price level; stagflation is the unusual combination of stagnation or high unemployment with inflation.

**Mechanism**: Deflation raises real debt burdens and delays spending, potentially creating a spiral; stagflation often combines supply shocks, wage indexation and loose policy.

**Example**: For example, an energy shock raises costs, cuts output and lifts prices, producing stagflation, while a demand collapse can bring deflation.

**Boundary**: Deflation is not always harmful because technology can lower prices benignly; stagflation cannot be blamed on one policy, and supply versus demand shocks must be separated.
### Data and institutional check: price index

Before using "price index" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns inflation.

Third, the institutional boundary. consumer price index is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: price index

Learning "price index" should not stop at a definition. The real exercise is to separate it from "inflation": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "consumer price index" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of price index still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind inflation reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "price index" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "inflation" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: wages and prices, unemployment, inflation expectations

| Check | Question | Failure signal |
| --- | --- | --- |
| wages and prices | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| unemployment | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| inflation expectations | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (ECO-M10)

This module registers 5 knowledge points: wages and prices; unemployment; inflation expectations; Phillips curve; deflation and stagflation. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- wages and prices (linked articles: ECO-013, ECO-014, ECO-050): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- unemployment (linked articles: ECO-013, ECO-014, ECO-050): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- inflation expectations (linked articles: ECO-013, ECO-014, ECO-050): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- Phillips curve (linked articles: ECO-013, ECO-014, ECO-050): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- deflation and stagflation (linked articles: ECO-013, ECO-014, ECO-050): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Inflation Expectations and Policy Credibility: Anchoring, Indexation and Wage–Price Spirals (ECO-081).
- Prerequisites: GDP and National Accounts (ECO-011), nominal and real values (ECO-012).
- Read on: real returns and purchasing power (INV-003), indexing, logarithms and growth rates (RES-006).
- The glossary points the definition of "consumer price index (CPI)" to this article; the distinction between an index level and an inflation rate is covered under "Common mistakes" above.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Price Indices and Inflation: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Price Indices and Inflation — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Price Indices and Inflation: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A price index</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">tracks the cost…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A price index</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">tracks the cost</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of a fixed</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">basket, and</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">inflation is…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">price index…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">price index</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">distinctions</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the total cost</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of the same…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a basket</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">costs 200 yuan…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">basket costs</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">200 yuan in the</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">base period,</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">210 yuan in…</text>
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
  <figcaption>Figure 2: Price Indices and Inflation — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Price Indices and Inflation: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Price Indices and Inflation: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A price index compares the</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">total cost of the same</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">basket of goods and</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">services in two periods…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An index of 107 means</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prices rose 107%.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Price Indices and Inflation — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Price Indices and Inflation: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Price Indices and Inflation: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A price index tracks</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the cost of a fixed…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A price index</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">compares the total…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An index of 107 means prices</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rose 107%.…</text>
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
  <figcaption>Figure 4: Price Indices and Inflation — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-eco-013-ecbhicp-5-en-t df-eco-013-ecbhicp-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="df-eco-013-ecbhicp-5-en-t">Euro-area HICP annual inflation (1997–2025)</title>
<desc id="df-eco-013-ecbhicp-5-en-d">Euro-area harmonised index of consumer prices annual rate series from 1997-01 to 2025-12, 348 monthly observations.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,178.5 43.1,181.3 44.2,184.2 45.3,188.4 46.4,187.0 47.5,187.0 48.6,185.6 49.7,182.7 50.8,184.2 51.9,185.6 53.0,184.2 54.0,185.6 55.1,191.2 56.2,191.2 57.3,191.2 58.4,187.0 59.5,188.4 60.6,188.4 61.7,188.4 62.8,191.2 63.9,192.7 65.0,194.1 66.1,195.5 67.2,195.5 68.3,195.5 69.4,196.9 70.5,194.1 71.6,191.2 72.7,194.1 73.8,194.1 74.9,192.7 75.9,191.2 77.0,189.8 78.1,188.4 79.2,185.6 80.3,182.7 81.4,179.9 82.5,179.9 83.6,178.5 84.7,182.7 85.8,181.3 86.9,177.1 88.0,177.1 89.1,178.5 90.2,172.8 91.3,172.8 92.4,171.4 93.5,171.4 94.6,178.5 95.7,178.5 96.8,175.7 97.9,168.6 98.9,162.9 100.0,165.7 101.1,171.4 102.2,174.2 103.3,175.7 104.4,175.7 105.5,178.5 106.6,177.1 107.7,170.0 108.8,171.4 109.9,171.4 111.0,172.8 112.1,177.1 113.2,179.9 114.3,178.5 115.4,177.1 116.5,177.1 117.6,174.2 118.7,174.2 119.8,174.2 120.8,177.1 121.9,172.8 123.0,172.8 124.1,177.1 125.2,181.3 126.3,178.5 127.4,179.9 128.5,178.5 129.6,177.1 130.7,178.5 131.8,175.7 132.9,178.5 134.0,181.3 135.1,184.2 136.2,182.7 137.3,177.1 138.4,171.4 139.5,172.8 140.6,174.2 141.7,172.8 142.7,177.1 143.8,172.8 144.9,175.7 146.0,174.2 147.1,179.9 148.2,177.1 149.3,175.7 150.4,177.1 151.5,178.5 152.6,178.5 153.7,177.1 154.8,175.7 155.9,170.0 157.0,171.4 158.1,174.2 159.2,174.2 160.3,172.8 161.4,172.8 162.5,175.7 163.6,172.8 164.7,171.4 165.7,171.4 166.8,172.8 167.9,174.2 169.0,181.3 170.1,184.2 171.2,181.3 172.3,179.9 173.4,181.3 174.5,181.3 175.6,179.9 176.7,179.9 177.8,179.9 178.9,179.9 180.0,181.3 181.1,182.7 182.2,177.1 183.3,171.4 184.4,162.9 185.5,162.9 186.6,161.5 187.6,160.1 188.7,155.8 189.8,160.1 190.9,154.4 192.0,151.6 193.1,148.7 194.2,153.0 195.3,155.8 196.4,161.5 197.5,177.1 198.6,184.2 199.7,191.2 200.8,189.8 201.9,198.3 203.0,198.3 204.1,206.8 205.2,208.2 206.3,215.3 207.4,209.6 208.5,211.1 209.6,208.2 210.6,199.7 211.7,194.1 212.8,194.1 213.9,195.5 215.0,184.2 216.1,184.2 217.2,182.7 218.3,185.6 219.4,182.7 220.5,184.2 221.6,179.9 222.7,179.9 223.8,179.9 224.9,175.7 226.0,174.2 227.1,172.8 228.2,168.6 229.3,167.2 230.4,168.6 231.5,168.6 232.5,170.0 233.6,171.4 234.7,164.3 235.8,164.3 236.9,164.3 238.0,167.2 239.1,168.6 240.2,168.6 241.3,168.6 242.4,170.0 243.5,172.8 244.6,172.8 245.7,172.8 246.8,170.0 247.9,170.0 249.0,171.4 250.1,175.7 251.2,175.7 252.3,178.5 253.4,179.9 254.4,182.7 255.5,189.8 256.6,187.0 257.7,184.2 258.8,184.2 259.9,188.4 261.0,191.2 262.1,196.9 263.2,194.1 264.3,195.5 265.4,195.5 266.5,196.9 267.6,199.7 268.7,196.9 269.8,199.7 270.9,199.7 272.0,201.1 273.1,201.1 274.2,202.6 275.3,201.1 276.4,202.6 277.4,209.6 278.5,215.3 279.6,211.1 280.7,208.2 281.8,204.0 282.9,198.3 284.0,199.7 285.1,199.7 286.2,201.1 287.3,204.0 288.4,201.1 289.5,205.4 290.6,202.6 291.7,202.6 292.8,208.2 293.9,206.8 295.0,211.1 296.1,208.2 297.2,206.8 298.3,204.0 299.3,204.0 300.4,201.1 301.5,199.7 302.6,198.3 303.7,191.2 304.8,182.7 305.9,178.5 307.0,185.6 308.1,179.9 309.2,187.0 310.3,188.4 311.4,188.4 312.5,185.6 313.6,184.2 314.7,187.0 315.8,185.6 316.9,188.4 318.0,188.4 319.1,191.2 320.2,187.0 321.3,189.8 322.3,178.5 323.4,178.5 324.5,175.7 325.6,177.1 326.7,177.1 327.8,174.2 328.9,179.9 330.0,185.6 331.1,187.0 332.2,185.6 333.3,187.0 334.4,182.7 335.5,189.8 336.6,188.4 337.7,192.7 338.8,192.7 339.9,195.5 341.0,196.9 342.1,192.7 343.2,188.4 344.2,187.0 345.3,189.8 346.4,196.9 347.5,202.6 348.6,205.4 349.7,202.6 350.8,201.1 351.9,209.6 353.0,211.1 354.1,211.1 355.2,211.1 356.3,211.1 357.4,194.1 358.5,194.1 359.6,188.4 360.7,184.2 361.8,178.5 362.9,179.9 364.0,175.7 365.1,164.3 366.1,158.7 367.2,148.7 368.3,137.4 369.4,136.0 370.5,134.6 371.6,123.3 372.7,102.0 373.8,102.0 374.9,92.1 376.0,85.0 377.1,80.8 378.2,77.9 379.3,66.6 380.4,56.7 381.5,63.8 382.6,76.5 383.7,85.0 384.8,86.4 385.9,109.1 387.0,107.7 388.1,120.4 389.1,128.9 390.2,131.8 391.3,133.2 392.4,145.9 393.5,165.7 394.6,172.8 395.7,165.7 396.8,167.2 397.9,170.0 399.0,172.8 400.1,172.8 401.2,170.0 402.3,171.4 403.4,170.0 404.5,175.7 405.6,182.7 406.7,178.5 407.8,175.7 408.9,172.8 410.0,171.4 411.0,174.2 412.1,175.7 413.2,175.7 414.3,179.9 415.4,178.5 416.5,178.5 417.6,178.5 418.7,175.7 419.8,177.1 420.9,177.1 422.0,179.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">11.5 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-1.5 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1997</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
</svg>
  <figcaption>Figure 5: Euro-area HICP annual inflation. Unit: %; sample: 348 monthly observations from 1997-01 to 2025-12; Source: European Central Bank HICP, see source [7]; reproducible data table: data/raw/ecb/hicp.csv.</figcaption>
</figure>
<figure>
  <svg role="img" aria-labelledby="df-eco-013-biscpi-6-en-t df-eco-013-biscpi-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="df-eco-013-biscpi-6-en-t">CPI annual inflation in China, the UK, Japan and the US (2021–2026)</title>
<desc id="df-eco-013-biscpi-6-en-d">Monthly long CPI annual-rate series for four economies from 2021-01 to 2026-09 (excluding 2025-10 where the US value is missing).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,203.7 47.7,206.4 53.3,197.2 59.0,189.3 64.7,181.3 70.4,185.3 76.0,189.2 81.7,193.2 87.4,195.8 93.0,182.7 98.7,169.5 104.4,182.7 110.1,190.5 115.7,190.5 121.4,183.9 127.1,174.7 132.7,174.6 138.4,168.3 144.1,165.7 149.8,168.3 155.4,164.4 161.1,173.5 166.8,180.0 172.4,177.4 178.1,173.6 183.8,187.8 189.5,191.7 195.1,199.5 200.8,198.2 206.5,200.8 212.1,204.7 217.8,199.5 223.5,200.8 229.2,203.4 234.8,207.3 240.5,204.7 246.2,211.2 251.9,191.7 257.5,199.5 263.2,196.9 268.9,196.9 274.5,198.2 280.2,194.3 285.9,193.0 291.6,195.6 297.2,196.9 302.9,198.2 308.6,199.5 314.2,194.3 319.9,209.9 325.6,202.1 331.3,202.1 336.9,202.1 342.6,199.5 348.3,200.8 353.9,206.0 359.6,204.7 365.3,191.7 371.0,190.4 376.6,198.2 382.3,183.9 388.0,187.8 393.6,185.2 399.3,185.2 405.0,187.8 410.7,194.3 416.3,190.4 422.0,189.1"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,191.2 47.7,194.8 53.3,191.2 59.0,181.6 64.7,173.3 70.4,168.5 76.0,174.6 81.7,158.9 87.4,161.5 93.0,147.2 98.7,134.0 104.4,130.6 110.1,130.5 115.7,121.0 121.4,109.3 127.1,84.0 132.7,83.5 138.4,78.2 144.1,70.1 149.8,73.3 155.4,69.0 161.1,56.7 166.8,62.4 172.4,64.2 178.1,70.8 183.8,65.0 189.5,69.9 195.1,88.2 200.8,87.9 206.5,97.3 212.1,111.7 217.8,114.2 223.5,114.7 229.2,141.1 234.8,149.5 240.5,149.7 246.2,148.4 251.9,156.1 257.5,159.5 263.2,169.9 268.9,175.1 274.5,175.1 280.2,172.0 285.9,171.1 291.6,179.1 297.2,171.3 302.9,167.3 308.6,167.4 314.2,162.3 319.9,164.5 325.6,166.6 331.3,155.1 336.9,157.1 342.6,154.3 348.3,150.3 353.9,152.4 359.6,151.4 365.3,158.5 371.0,157.7 376.6,161.5 382.3,161.6 388.0,158.0 393.6,164.1 399.3,163.2 405.0,167.1 410.7,164.3 416.3,160.7 422.0,156.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,209.5 47.7,208.0 53.3,206.6 59.0,215.3 64.7,211.0 70.4,206.6 76.0,203.7 81.7,205.2 87.4,197.9 93.0,199.3 98.7,193.5 104.4,190.5 110.1,195.0 115.7,187.7 121.4,184.8 127.1,168.5 132.7,168.6 138.4,170.1 144.1,167.3 149.8,162.9 155.4,161.6 161.1,152.8 166.8,151.4 172.4,148.5 178.1,144.2 183.8,158.9 189.5,157.6 195.1,156.4 200.8,159.4 206.5,158.0 212.1,158.1 217.8,159.7 223.5,161.3 229.2,157.3 234.8,163.0 240.5,167.3 246.2,173.0 251.9,164.4 257.5,166.0 263.2,167.6 268.9,164.8 274.5,164.9 280.2,165.0 285.9,161.0 291.6,167.9 297.2,170.9 302.9,162.7 308.6,153.1 314.2,149.1 319.9,154.5 325.6,154.7 331.3,153.5 336.9,153.7 342.6,156.4 348.3,159.3 353.9,163.5 359.6,163.4 365.3,165.1 371.0,174.5 376.6,181.2 382.3,183.7 388.0,182.5 393.6,183.9 399.3,181.3 405.0,178.7 410.7,176.1 416.3,176.2 422.0,173.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,182.6 47.7,179.0 53.3,166.8 59.0,146.8 64.7,135.9 70.4,130.7 76.0,131.1 81.7,132.6 87.4,130.8 93.0,120.0 98.7,112.3 104.4,109.4 110.1,103.6 115.7,98.5 121.4,89.8 127.1,93.5 132.7,89.3 138.4,83.1 144.1,90.0 149.8,93.4 155.4,94.2 161.1,100.2 166.8,108.4 172.4,116.9 178.1,117.5 183.8,122.4 189.5,136.0 195.1,136.7 200.8,148.2 206.5,162.2 212.1,159.5 217.8,153.2 223.5,152.7 229.2,158.7 234.8,160.0 240.5,157.2 246.2,160.6 251.9,159.8 257.5,155.6 263.2,157.2 268.9,158.3 274.5,162.2 280.2,163.2 285.9,167.9 291.6,169.1 297.2,167.0 302.9,165.1 308.6,163.3 314.2,161.8 319.9,164.1 325.6,169.7 331.3,170.8 336.9,170.2 342.6,166.1 348.3,165.7 353.9,162.9 359.6,161.7 365.3,165.3 371.0,166.0 376.6,169.8 382.3,169.4 388.0,158.5 393.6,151.3 399.3,145.6 405.0,154.9 410.7,157.1 416.3,156.7 422.0,152.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">12.1 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.1 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2021</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="138" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United Kingdom</text>
<text x="228" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="318" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">United States</text>
</svg>
  <figcaption>Figure 6: CPI annual inflation in China, the UK, Japan and the US. Unit: %; sample: 68 common months from 2021-01 to 2026-09 after excluding 2025-10 where the US value is missing; Source: BIS long CPI statistics (monthly annual-rate measure), see source [8]; reproducible data table: data/raw/bis/long-cpi.csv.</figcaption>
</figure>

## Exercises

1. **Concept check.** An index rises from 120 to 126. What is the inflation rate?
2. **Calculation.** Basket cost rises from 250 yuan in the base period to 262.5 yuan in the current period, and the previous index was 102. Find the current index and the current inflation rate.
3. **Conditions.** Why might a fixed-weight CPI overstate the rise in the cost of living?
4. In 100 words, state the core metric in "Price Indices and Inflation", including its denominator and unit.
5. Write "price index" and "inflation" as observable variables and name the time gap between them.
6. Find one rule change in "consumer price index" and explain how it changes sample coverage.
7. In "Price Indices and Inflation": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Price Indices and Inflation": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Price Indices and Inflation": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Counterfactual arithmetic.** Choose one key parameter in "Price Indices and Inflation", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
11. **Misreading repair.** Choose one common misreading about "price index" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
12. **Source check (advanced).** In "Price Indices and Inflation", which claim does registered core source [1] ("Principles of Economics 3e, 22.1 Tracking Inflation") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisites: GDP and National Accounts (ECO-011), nominal and real values (ECO-012). Using the core concepts of "Price Indices and Inflation", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** `126 ÷ 120 - 1 = 5%`. The value 126 is an index level, not an inflation rate.

**2.** The index is `262.5 ÷ 250 × 100 = 105`; inflation is `105 ÷ 102 - 1 ≈ 2.94%`.

**3.** Consumers substitute away from goods that become relatively expensive, new products enter the basket with a lag, and quality improvements are hard to price fully, so fixed weights can overstate the rise in the cost of living.

**12.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 22.1 Tracking Inflation" (https://openstax.org/books/principles-economics-3e/pages/22-1-tracking-inflation, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisites: GDP and National Accounts (ECO-011), nominal and real values (ECO-012). In light of the article's core idea: A price index compares the total cost of the same basket of goods and services in two periods, with the base period set to 100 [1].  Also state the boundary or counterexample: The basket must represent the population.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-013-01"></div>

<div data-photo="PH-ECO-013-02"></div>

<div data-photo="PH-ECO-013-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Inflation is the percentage change in the price level; a price index uses a base year of 100; the CPI is a weighted average of a consumption basket, and the inflation rate is (new level − old level) ÷ old level × 100. |
| [2] OpenStax | The same page states the US procedure verbatim: "We do this by using the Consumer Expenditure Survey, a national survey of about 7,000 households, which provides detailed information on spending habits.", and its learning outcomes are scoped to "By the end of this section, you will be able to: Use the Consumer Price Index (CPI) to calculate U.S. inflation rates" (the US BLS index). It does not claim that every country sets weights from an expenditure survey. |
| [3] World Bank | The page heading and provenance read verbatim "Inflation, consumer prices (annual %) International Financial Statistics database, International Monetary Fund", with "License: CC BY-4.0": the series is an **annual, year-on-year** percentage compiled from the IMF's financial statistics database. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] European Central Bank | Used to check the monthly euro-area HICP annual inflation series and its definitions; teaching inferences are separated from source facts. |
| [8] Bank for International Settlements | Used to check the monthly long CPI annual-rate series for the four economies; teaching inferences are separated from source facts. |
| [9] World Bank | The World Bank Open Data indicator “Price level index (GDP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “GDP (current $)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “GDP growth (annual %)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “GDP (constant 2005 $)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | The World Bank Open Data indicator “Services, value added (% of GDP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

The bracketed numbers in the text refer to the sources below.

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "22.1 Tracking Inflation." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/22-1-tracking-inflation> (accessed 2026-10-30)
2. Same book, "22.2 How to Measure Changes in the Cost of Living." <https://openstax.org/books/principles-economics-3e/pages/22-2-how-to-measure-changes-in-the-cost-of-living> (accessed 2026-10-30)
3. World Bank. "Inflation, consumer prices (annual %)." <https://data.worldbank.org/indicator/FP.CPI.TOTL.ZG> (accessed 2026-10-30)
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
7. European Central Bank. *Harmonised Index of Consumer Prices (HICP)*. European Central Bank. <https://www.ecb.europa.eu/stats/macroeconomic_and_sectoral/hicp/html/index.en.html> (accessed 2026-12-19)
8. Bank for International Settlements. *Consumer price indices (CPIs) - BIS statistics*. Bank for International Settlements. <https://www.bis.org/statistics/cpi.htm> (accessed 2026-12-19)
9. World Bank. *Price level index (GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/PA.NUS.GDP.PLI> (accessed 2026-12-19)
10. World Bank. *GDP (current $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/6.0.GDP_current> (accessed 2026-12-19)
11. World Bank. *GDP growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/6.0.GDP_growth> (accessed 2026-12-19)
12. World Bank. *GDP (constant 2005 $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/6.0.GDP_usd> (accessed 2026-12-19)
13. World Bank. *Services, value added (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NV.SRV.TOTL.ZS> (accessed 2026-12-19)
