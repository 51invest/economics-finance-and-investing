---
lang: en
title: Employment and Unemployment
slug: employment-and-unemployment
summary: >-
  The unemployment rate divides the unemployed by the labor force, not by the
  whole population; it misses people who stop looking and people who want more
  hours.
---

## Definition

The **employed** are people currently working for pay [1]. The **unemployed** are people without work, available for work, and actively looking for a job [1][3]. Together they make up the **labor force** [1]. People who neither work nor actively look for work are **out of the labor force**. The **unemployment rate** is the unemployed as a percentage of the labor force, and the **labor force participation rate** is the labor force as a percentage of the adult population [1].

## Intuition

Suppose there are 100 adults: 60 employed, 4 unemployed, and 36 out of the labor force. The labor force is 64, so the unemployment rate is `4 ÷ 64 × 100% = 6.25%` and the participation rate is `64 ÷ 100 × 100% = 64%`. The denominator here is the labor force, not the total population. Full-time students and retirees are outside the labor force; they are not counted as unemployed.

## Formal expression

`labor force = employed + unemployed`, with both counts measured in people [1];

`unemployment rate = unemployed ÷ labor force × 100%`, in percent, with the labor force as the denominator [1];

`participation rate = labor force ÷ adult population × 100%`, in percent, with the adult population defined by the survey as the denominator [1].

Over the long run, the unemployment rate fluctuates around the **natural rate of unemployment** [2]. The natural rate consists of **frictional unemployment** (time needed to move between jobs and match workers with vacancies) and **structural unemployment** (a mismatch between skills and the jobs available) [2]. The difference between the actual and the natural rate is called **cyclical unemployment**, and it is linked to short-run swings in aggregate demand; the difference turns negative when the actual rate falls below the natural rate [2].

## When it applies

1. **Survey definitions.** A person counts as unemployed only if, during the survey period, they had no job, were available, and were actively looking [1][3].
2. **Discouraged workers.** People who stop looking after long spells leave the labor force, so the rate understates idle capacity [1].
3. **Insufficient hours.** People who want full-time work but only find part-time work count as employed; the unemployment rate does not capture this [1].
4. **Cross-country comparisons.** Survey questions, coverage, and model-based estimates differ; the World Bank indicator uses ILO definitions [3].
5. **The natural rate is estimated.** It shifts with demographics, institutions, and matching efficiency and cannot be observed directly [2].

Scope note: this article sets no specific age threshold for “adult population” — surveys and organisations define the adult population and “available to work” differently, so any figure must be read against its own definition; discouraged workers, insufficient hours, and the frictional/structural/natural/cyclical classification of unemployment are used here as textbook convention, and the supports of the registered sources do not cover them item by item. These are methodological and naming conventions: a methodological statement, not a conclusion quoted from the registered sources.

## Worked example

Using the figures above: 60 employed, 4 unemployed, and 36 out of the labor force. The labor force is `60 + 4 = 64` people, so the unemployment rate is `4 ÷ 64 × 100% = 6.25%` and the participation rate is `64 ÷ 100 × 100% = 64%`. If the frictional rate is 3% and the structural rate 2% (like the actual rate, both are percentages of the labor force), the natural rate is their sum, 5%. The actual rate then exceeds the natural rate by `6.25% - 5% = 1.25` percentage points, a gap read as cyclical unemployment. All figures are teaching assumptions, not statistics.

| Item | Value (people or percent) |
| --- | ---: |
| Adult population | 100 people |
| Employed | 60 people |
| Unemployed | 4 people |
| Out of the labor force | 36 people |
| Labor force | 64 people |
| Unemployment rate | 6.25% |
| Participation rate | 64% |

<figure>
  <svg role="img" aria-labelledby="fig-lab-title fig-lab-desc" viewBox="0 0 420 200" width="100%">
    <title id="fig-lab-title">Adult population split into employed, unemployed and not in the labour force</title>
    <desc id="fig-lab-desc">A single horizontal stacked bar representing 100 people: 60 employed in the first segment, 4 unemployed as a very narrow middle segment, and 36 not in the labour force in the last segment. The first two segments together are labelled labour force 64.</desc>
    <line x1="60" y1="140" x2="380" y2="140" stroke="var(--border)" stroke-width="2"></line>
    <rect x="60" y="80" width="192" height="44" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="252" y="80" width="12.8" height="44" fill="var(--gold)"></rect>
    <rect x="264.8" y="80" width="115.2" height="44" fill="var(--accent)" opacity="0.3"></rect>
    <line x1="60" y1="66" x2="264.8" y2="66" stroke="var(--muted)" stroke-width="1.5"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Adult population = 100 people (teaching example, 3.2 px per person)</text>
      <text x="72" y="106">employed 60</text>
      <text x="206" y="58">labour force 64</text>
      <text x="270" y="106">not in labour force 36</text>
      <text x="240" y="170">unemployed 4 (gold)</text>
      <text x="60" y="190">unemployment rate = 4 ÷ 64 = 6.25%; participation = 64 ÷ 100 = 64%</text>
    </g>
  </svg>
  <figcaption>Figure 1: 100 adults split into 60 employed, 4 unemployed and 36 outside the labour force; the first two segments form the labour force of 64. Segment lengths are drawn strictly at 3.2 pixels per person, so the four unemployed are barely visible - which is what happens when the unemployment rate uses the labour force rather than the whole population as its denominator. The counts are a teaching example.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Common mistakes

**No job means unemployed.** Only people who are available and actively looking count as unemployed; others are outside the labor force [1][3].

**A falling unemployment rate means employment is improving.** It can also mean job seekers stopped looking and left the labor force, shrinking the denominator [1].

**The unemployment rate can reach zero.** Frictional and structural unemployment persist, so the natural rate is above zero [2].

**Unemployment rates are directly comparable across countries.** Definitions, survey methods, and coverage differ, so the figures cannot simply be placed side by side [3].

### Decision sheet: unemployment rate, labor force and labor force participation rate on one table

This sheet does not repeat the definition of “Employment and Unemployment”. It puts “unemployment rate”, “labor force” and “labor force participation rate” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in unemployment rate would move labor force participation rate? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of unemployment rate first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between unemployment rate and labor force? “No job means unemployed.” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from labor force to labor force participation rate. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-014: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-014: Write the refutation. If unemployment rate rises and labor force participation rate does not move as expected, labor force may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-014: Bring the institution back. unemployment rate is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-014: If only one line can survive, keep the threshold for labor force participation rate: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-014: This sheet is not a one-off exercise. Whenever a new number appears, return to the unemployment rate or labor force participation rate cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-014: When archiving the sheet for “Employment and Unemployment”, write the unemployment rate and labor force participation rate headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-014: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Boundary case: Can people leaving the labour force lower the unemployment rate?

An adult population of 100 has 60 employed, 4 unemployed and 36 outside the labour force. The unemployment rate is 4 ÷ 64 = 6.25%, and the participation rate is 64%. If two unemployed people give up looking and leave the labour force, employment and unemployment become 60 and 2, the labour force falls to 62, the unemployment rate falls to 3.23%, and participation falls to 62%. The rate falls not because two people found work, but because the denominator shrank. If those two re-enter and keep looking, the rate rises to 6 ÷ 66 = 9.09%.

The conclusion reverses when the exit is temporary: if the leavers were only briefly discouraged and later return to work, the current low rate will be revised away. The boundary is that U-3 counts only people actively looking and unable to find work; U-6 also includes involuntary part-time workers and marginally attached people. Using a falling U-3 to claim a broad labour-market improvement turns “exit” into “better employment”.

All numbers are teaching assumptions, not official statistics.

## Related

- Prerequisites: GDP and National Accounts (ECO-011).
- Read on: Data Units and Statistical Definitions (RES-001), macro scenario analysis (INV-006).
- The glossary points the definition of "unemployment rate" to this article; its denominator (the labor force, not the whole population) is the point made in "Intuition" above.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

The unemployment rate divides by the labour force, not the population; people leaving the labour force lower the rate without improving employment. Read participation, the employment-population ratio and broader U-6 measures together. The natural rate is an estimate, not a constant; structural mismatch, skill decay and deficient demand can coexist. Judge policy by duration, wage growth and vacancies, not one monthly unemployment print. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Employment and Unemployment: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Employment and Unemployment — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Employment and Unemployment: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The unemployment</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">rate divides the…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The unemployment</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> rate divides</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the unemployed</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">by the labor</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">force, not by…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">employed are…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">employed are</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">people currently</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> working for</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">pay .…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Using the figures</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> above: 60…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Using the</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">figures above:</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">60 employed, 4</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">unemployed, and</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">36 out of the…</text>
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
  <figcaption>Figure 2: Employment and Unemployment — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Employment and Unemployment: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Employment and Unemployment: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The employed are people</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">currently working for pay .</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">No job means unemployed.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Employment and Unemployment — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Employment and Unemployment: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Employment and Unemployment: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The unemployment</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rate divides the…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The employed are</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">people currently…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">No job means unemployed.</text>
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
  <figcaption>Figure 4: Employment and Unemployment — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-014-unemployment-5-en-t wbf-eco-014-unemployment-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-014-unemployment-5-en-t">Unemployment rate (ILO modelled estimate): five countries (1991–2025)</title>
<desc id="wbf-eco-014-unemployment-5-en-d">ILO modelled unemployment rate as a share of the labour force, as published by the World Bank; complete annual observations for five countries from 1991 to 2025 (35 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 53.2,215.3 64.4,210.8 75.5,207.9 86.7,206.5 97.9,204.8 109.1,203.3 120.2,203.1 131.4,203.0 142.6,202.8 153.8,195.3 164.9,189.1 176.1,184.4 187.3,185.6 198.5,185.2 209.6,186.5 220.8,187.6 232.0,184.2 243.2,182.4 254.4,185.1 265.5,184.8 276.7,184.4 287.9,184.1 299.1,183.7 310.2,183.4 321.4,184.6 332.6,185.9 343.8,188.1 354.9,184.6 366.1,178.5 377.3,184.8 388.5,178.8 399.6,183.1 410.8,184.2 422.0,183.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,153.3 53.2,143.5 64.4,151.9 75.5,162.8 86.7,169.4 97.9,172.2 109.1,178.5 120.2,185.3 131.4,189.4 142.6,192.6 153.8,182.2 164.9,167.5 176.1,164.6 187.3,171.1 198.5,177.3 209.6,183.8 220.8,183.8 232.0,167.5 243.2,118.9 254.4,113.6 265.5,123.2 276.7,135.5 287.9,145.2 299.1,162.1 310.2,174.6 321.4,180.3 332.6,187.5 343.8,193.9 354.9,197.1 366.1,135.7 377.3,173.6 388.5,197.4 399.6,197.6 410.8,192.2 422.0,189.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,174.1 53.2,160.0 64.4,141.0 75.5,126.3 86.7,134.3 97.9,125.0 109.1,110.4 120.2,111.4 131.4,124.5 142.6,137.6 153.8,139.6 164.9,129.7 176.1,111.6 187.3,98.3 198.5,91.8 209.6,104.6 220.8,126.2 232.0,143.4 243.2,138.1 254.4,149.9 265.5,164.9 276.7,173.3 287.9,174.1 299.1,178.8 310.2,183.9 321.4,191.0 332.6,195.6 343.8,201.1 354.9,204.2 366.1,194.2 377.3,198.2 388.5,204.6 399.6,205.5 410.8,200.9 422.0,196.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,141.5 53.2,141.4 64.4,141.2 75.5,142.2 86.7,142.5 97.9,143.0 109.1,142.4 120.2,142.1 131.4,142.3 142.6,142.2 153.8,141.9 164.9,140.9 176.1,141.6 187.3,142.1 198.5,142.8 209.6,142.7 220.8,142.6 232.0,141.7 243.2,141.6 254.4,141.6 265.5,141.9 276.7,141.4 287.9,141.0 299.1,141.3 310.2,141.7 321.4,141.9 332.6,141.7 343.8,141.3 354.9,157.3 366.1,138.4 377.3,159.2 388.5,181.0 399.6,190.1 410.8,190.1 422.0,189.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,152.1 53.2,149.3 64.4,164.1 75.5,156.4 86.7,149.2 97.9,136.0 109.1,122.4 120.2,106.4 131.4,92.7 142.6,96.0 153.8,99.4 164.9,99.5 176.1,92.1 187.3,107.5 198.5,100.7 209.6,112.8 220.8,118.5 232.0,132.7 243.2,116.6 254.4,130.6 265.5,142.4 276.7,147.0 287.9,149.5 299.1,153.9 310.2,128.9 321.4,86.3 332.6,69.4 343.8,75.8 354.9,81.4 366.1,56.7 377.3,64.2 388.5,119.2 399.6,137.2 410.8,153.3 422.0,164.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">14.6 % of labour force</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">1.5 % of labour force</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1991</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Germany</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">India</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Brazil</text>
</svg>
  <figcaption>Figure 5: Unemployment rate (ILO modelled estimate): five countries (1991–2025). Unit: % of labour force; sample: 5 countries, complete annual series from 1991 to 2025, 35 annual observations (China, United States, Germany, India, Brazil); Source: World Bank Open Data (SL.UEM.TOTL.ZS), see source [3]; reproducible data table: docs/data-verification/wb-eco-014-unemployment.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-014-youth-unemployment-6-en-t wbf-eco-014-youth-unemployment-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-014-youth-unemployment-6-en-t">Youth unemployment rate (ages 15–24): five countries (1991–2025)</title>
<desc id="wbf-eco-014-youth-unemployment-6-en-d">ILO modelled youth unemployment rate as published by the World Bank; complete annual observations for five countries from 1991 to 2025 (35 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,210.4 53.2,209.9 64.4,205.0 75.5,201.4 86.7,199.3 97.9,196.9 109.1,194.7 120.2,194.0 131.4,193.3 142.6,192.8 153.8,184.6 164.9,178.0 176.1,173.0 187.3,174.4 198.5,173.9 209.6,175.1 220.8,175.9 232.0,171.7 243.2,169.3 254.4,171.6 265.5,170.5 276.7,169.2 287.9,168.1 299.1,166.7 310.2,165.5 321.4,166.3 332.6,167.3 343.8,172.7 354.9,165.5 366.1,151.5 377.3,153.3 388.5,137.2 399.6,130.8 410.8,134.5 422.0,129.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,145.4 53.2,139.7 64.4,146.0 75.5,152.2 86.7,154.8 97.9,155.5 109.1,160.2 120.2,167.3 131.4,171.1 142.6,175.5 153.8,166.8 164.9,156.6 176.1,153.6 187.3,157.6 198.5,161.5 209.6,167.3 220.8,167.0 232.0,150.7 243.2,117.0 254.4,111.0 265.5,118.7 276.7,126.2 287.9,130.9 299.1,146.1 310.2,158.7 321.4,167.3 332.6,175.8 343.8,180.2 354.9,181.9 366.1,135.6 377.3,172.4 388.5,183.8 399.6,184.9 410.8,178.0 422.0,175.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,209.7 53.2,210.4 64.4,205.1 75.5,202.6 86.7,198.1 97.9,193.5 109.1,194.1 120.2,186.4 131.4,175.3 142.6,175.9 153.8,173.2 164.9,169.9 176.1,168.9 187.3,173.4 198.5,179.5 209.6,182.4 220.8,185.5 232.0,189.4 243.2,176.0 254.4,174.2 265.5,182.2 276.7,182.9 287.9,193.0 299.1,196.6 310.2,202.5 321.4,205.0 332.6,208.6 343.8,215.3 354.9,213.4 366.1,208.1 377.3,207.9 388.5,209.9 399.6,212.1 410.8,213.4 422.0,213.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,202.2 53.2,198.9 64.4,186.9 75.5,177.7 86.7,181.2 97.9,173.0 109.1,165.6 120.2,171.8 131.4,178.3 142.6,180.7 153.8,186.1 164.9,175.4 176.1,163.1 187.3,149.1 198.5,131.5 209.6,146.2 220.8,157.4 232.0,163.7 243.2,161.0 254.4,167.4 265.5,178.0 276.7,183.7 287.9,185.8 299.1,187.3 310.2,189.3 321.4,191.1 332.6,193.3 343.8,197.2 354.9,199.8 366.1,185.5 377.3,194.0 388.5,198.4 399.6,198.6 410.8,194.5 422.0,192.6"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,98.0 53.2,97.5 64.4,96.8 75.5,97.4 86.7,97.9 97.9,98.5 109.1,98.0 120.2,97.7 131.4,98.0 142.6,97.9 153.8,96.3 164.9,93.9 176.1,93.3 187.3,92.3 198.5,91.4 209.6,88.9 220.8,86.1 232.0,82.2 243.2,79.0 254.4,75.9 265.5,73.5 276.7,70.0 287.9,67.6 299.1,65.9 310.2,64.1 321.4,62.2 332.6,59.6 343.8,56.7 354.9,78.4 366.1,66.2 377.3,93.5 388.5,115.4 399.6,130.6 410.8,129.5 422.0,127.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">27.8 % of labour force ages 15–24</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">1.9 % of labour force ages 15–24</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1991</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: Youth unemployment rate (ages 15–24): five countries (1991–2025). Unit: % of labour force ages 15–24; sample: 5 countries, complete annual series from 1991 to 2025, 35 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SL.UEM.1524.ZS), see source [12]; reproducible data table: docs/data-verification/wb-eco-014-youth-unemployment.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-014-female-unemployment-7-en-t wbf-eco-014-female-unemployment-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-014-female-unemployment-7-en-t">Female unemployment rate: five countries (1991–2025)</title>
<desc id="wbf-eco-014-female-unemployment-7-en-d">ILO modelled female unemployment rate as published by the World Bank; complete annual observations for five countries from 1991 to 2025 (35 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 53.2,215.3 64.4,210.3 75.5,207.1 86.7,205.5 97.9,203.7 109.1,202.0 120.2,201.8 131.4,201.7 142.6,201.5 153.8,193.1 164.9,186.3 176.1,181.1 187.3,182.5 198.5,182.0 209.6,183.4 220.8,184.7 232.0,181.0 243.2,179.0 254.4,181.9 265.5,181.6 276.7,181.2 287.9,180.8 299.1,180.4 310.2,180.0 321.4,181.4 332.6,182.8 343.8,185.3 354.9,181.4 366.1,174.6 377.3,181.5 388.5,174.8 399.6,179.6 410.8,180.9 422.0,180.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,138.6 53.2,127.1 64.4,134.8 75.5,144.0 86.7,150.8 97.9,154.4 109.1,161.5 120.2,169.6 131.4,174.6 142.6,178.9 153.8,169.1 164.9,151.9 176.1,151.1 187.3,155.7 198.5,161.1 209.6,169.5 220.8,171.8 232.0,155.4 243.2,108.4 254.4,98.5 265.5,101.1 276.7,111.2 287.9,125.9 299.1,143.9 310.2,159.7 321.4,166.6 332.6,175.2 343.8,183.6 354.9,187.7 366.1,102.9 377.3,159.1 388.5,187.6 399.6,190.5 410.8,182.2 422.0,177.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,212.4 53.2,212.1 64.4,204.1 75.5,199.1 86.7,193.9 97.9,191.0 109.1,192.0 120.2,181.1 131.4,172.4 142.6,171.7 153.8,167.6 164.9,160.7 176.1,164.9 187.3,173.2 198.5,176.8 209.6,182.0 220.8,184.9 232.0,183.3 243.2,166.7 254.4,169.9 265.5,178.0 276.7,179.8 287.9,186.3 299.1,192.0 310.2,196.9 321.4,201.5 332.6,204.9 343.8,212.3 354.9,213.4 366.1,206.9 377.3,207.0 388.5,210.1 399.6,210.6 410.8,210.3 422.0,211.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,135.3 53.2,104.8 64.4,85.4 75.5,67.7 86.7,80.0 97.9,80.7 109.1,63.0 120.2,65.7 131.4,87.2 142.6,104.4 153.8,113.2 164.9,105.4 176.1,86.3 187.3,72.1 198.5,56.7 209.6,68.6 220.8,95.4 232.0,114.2 243.2,118.4 254.4,134.3 265.5,150.2 276.7,158.8 287.9,163.0 299.1,169.4 310.2,177.0 321.4,185.6 332.6,192.9 343.8,200.3 354.9,203.5 366.1,189.8 377.3,196.0 388.5,200.8 399.6,201.1 410.8,196.2 422.0,191.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,114.6 53.2,114.4 64.4,114.2 75.5,115.3 86.7,115.7 97.9,116.2 109.1,115.6 120.2,115.3 131.4,115.5 142.6,115.4 153.8,115.1 164.9,114.0 176.1,114.7 187.3,115.3 198.5,116.0 209.6,116.0 220.8,115.8 232.0,114.8 243.2,114.6 254.4,114.7 265.5,115.0 276.7,114.5 287.9,114.0 299.1,114.3 310.2,114.7 321.4,115.0 332.6,114.8 343.8,114.4 354.9,143.7 366.1,131.6 377.3,155.8 388.5,170.2 399.6,179.7 410.8,179.1 422.0,178.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">11.7 % of female labour force</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">1.4 % of female labour force</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1991</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 7: Female unemployment rate: five countries (1991–2025). Unit: % of female labour force; sample: 5 countries, complete annual series from 1991 to 2025, 35 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SL.UEM.TOTL.FE.ZS), see source [13]; reproducible data table: docs/data-verification/wb-eco-014-female-unemployment.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbd-eco-014-youth-total-ratio-8-en-t wbd-eco-014-youth-total-ratio-8-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbd-eco-014-youth-total-ratio-8-en-t">Youth unemployment rate relative to the total rate: five economies (1991–2025)</title>
<desc id="wbd-eco-014-youth-total-ratio-8-en-d">Youth unemployment rate divided by the total unemployment rate; values above 1 mean youth unemployment exceeds the total. Both series are modeled ILO estimates.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,165.4 53.2,163.9 64.4,162.1 75.5,160.1 86.7,158.1 97.9,156.3 109.1,154.8 120.2,153.4 131.4,152.1 142.6,151.2 153.8,150.9 164.9,150.9 176.1,151.0 187.3,151.0 198.5,151.0 209.6,150.7 220.8,149.9 232.0,149.1 243.2,148.3 254.4,147.3 265.5,145.9 276.7,144.6 287.9,143.1 299.1,141.7 310.2,140.1 321.4,138.9 332.6,138.1 343.8,143.0 354.9,137.6 366.1,127.2 377.3,116.3 388.5,104.0 399.6,82.6 410.8,85.6 422.0,77.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,157.4 53.2,161.8 64.4,159.6 75.5,153.8 86.7,147.9 97.9,144.5 109.1,140.7 120.2,139.3 131.4,137.5 142.6,138.6 153.8,144.5 164.9,153.1 176.1,153.1 187.3,149.3 198.5,144.9 209.6,142.4 220.8,141.9 232.0,145.2 243.2,162.6 254.4,161.8 265.5,160.5 276.7,156.1 287.9,150.5 299.1,146.9 310.2,145.3 321.4,148.7 332.6,149.9 343.8,145.0 354.9,140.9 366.1,165.0 377.3,167.0 388.5,144.4 399.6,146.3 410.8,144.5 422.0,144.1"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,147.3 53.2,155.7 64.4,156.0 75.5,162.9 86.7,160.2 97.9,157.2 109.1,158.2 120.2,162.4 131.4,157.3 142.6,160.0 153.8,161.5 164.9,164.0 176.1,159.8 187.3,155.4 198.5,159.0 209.6,157.7 220.8,155.3 232.0,166.2 243.2,166.8 254.4,164.7 265.5,166.1 276.7,162.7 287.9,174.1 299.1,170.2 310.2,178.0 321.4,176.9 332.6,177.0 343.8,185.2 354.9,174.7 366.1,175.2 377.3,174.6 388.5,173.5 399.6,179.8 410.8,180.4 422.0,179.4"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,210.2 53.2,215.3 64.4,212.2 75.5,210.7 86.7,210.1 97.9,207.1 109.1,207.7 120.2,212.2 131.4,212.0 142.6,207.8 153.8,212.1 164.9,207.0 176.1,205.1 187.3,200.5 198.5,191.0 209.6,195.3 220.8,192.5 232.0,186.9 243.2,188.0 254.4,185.6 265.5,184.6 276.7,183.8 287.9,186.0 299.1,182.8 310.2,179.5 321.4,171.9 332.6,168.3 343.8,165.6 354.9,164.8 366.1,155.2 377.3,164.7 388.5,160.6 399.6,158.8 410.8,159.8 422.0,165.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,121.0 53.2,120.6 64.4,120.2 75.5,119.4 86.7,119.5 97.9,119.4 109.1,119.7 120.2,119.8 131.4,119.8 142.6,119.9 153.8,118.6 164.9,117.6 176.1,115.9 187.3,114.2 198.5,112.3 209.6,109.8 220.8,107.1 232.0,104.5 243.2,101.4 254.4,98.1 265.5,95.1 276.7,92.3 287.9,90.6 299.1,88.4 310.2,85.9 321.4,83.5 332.6,81.3 343.8,78.9 354.9,71.9 366.1,93.3 377.3,86.4 388.5,63.4 399.6,60.0 410.8,58.0 422.0,56.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">4 times</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.7 times</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1991</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 8: Youth unemployment rate relative to the total rate: five economies (1991–2025). Unit: times; sample: 5 countries (China, United States, Japan, Germany, India), complete annual series from 1991 to 2025, 35 annual observations; calculation: youth unemployment rate (SL.UEM.1524.ZS, ages 15–24) divided by the total unemployment rate (SL.UEM.TOTL.ZS); Source: World Bank Open Data (SL.UEM.1524.ZS, SL.UEM.TOTL.ZS), see sources [12] [3]; reproducible data table: docs/data-verification/wb-eco-014-youth-total-ratio.csv; both series are modeled ILO estimates.</figcaption>
</figure>

## Exercises

1. **Concept check.** A full-time student has no job and is not looking for one. How is this person classified?
2. **Calculation.** 90 people are employed, 10 are unemployed, and 50 are out of the labor force, and these three groups make up the whole adult population. Find the unemployment rate and the participation rate.
3. **Conditions.** Why might a falling unemployment rate not indicate an improving labor market?
4. Explain the causal chain between “unemployment rate” and “labor force” with the article's framework, and name one observable indicator.
5. In "Employment and Unemployment": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Transfer.** Apply the mechanism of "unemployment rate" from "Employment and Unemployment" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
7. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "unemployment rate" really supports the sentence, and one checks whether a counterfactual is falsifiable.
8. **Source check (advanced).** In "Employment and Unemployment", which claim does registered core source [1] ("Principles of Economics 3e, 21.1 How Economists Define and Compute Unemployment Rate") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Prerequisites: GDP and National Accounts (ECO-011). Using the core concepts of "Employment and Unemployment", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Employment and Unemployment" and state one assumption or boundary.
11. **Condition check.** Condition 1 in the "when it applies" section of "Employment and Unemployment" is: Survey definitions. A person counts as unemployed only if, during the survey period, they had no job, were available, and were actively looking [1][3] Explain why it is necessary and give a counterexample or consequence when it fails.

<details>
<summary>Suggested answers</summary>

**1.** Out of the labor force. Unemployment requires being available for work and actively looking [1].

**2.** The labor force is `90 + 10 = 100` people and the adult population is `90 + 10 + 50 = 150` people, so the unemployment rate is `10 ÷ 100 × 100% = 10%` and the participation rate is `100 ÷ 150 × 100% ≈ 66.67%`.

**3.** Job seekers may stop looking and leave the labor force, reducing both numerator and denominator; demographic change can also move participation, so read employment counts and participation together with the rate.

**8.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 21.1 How Economists Define and Compute Unemployment Rate" (https://openstax.org/books/principles-economics-3e/pages/21-1-how-economists-define-and-compute-unemployment-rate, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Prerequisites: GDP and National Accounts (ECO-011). In light of the article's core idea: The employed are people currently working for pay [1].  Also state the boundary or counterexample: Survey definitions.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: The employed are people currently working for pay [1].  Boundary or assumption: Survey definitions. 

**11.** Reference answer: Survey definitions. A person counts as unemployed only if, during the survey period, they had no job, were available, and were actively looking [1][3]. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-014-01"></div>

<div data-photo="PH-ECO-014-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | The employed are people currently working for pay; the unemployed are out of work and actively looking; the labor force is employed plus unemployed; the unemployment rate is unemployed ÷ labor force × 100, and the participation rate is labor force ÷ adult population × 100. |
| [2] OpenStax | The natural rate of unemployment persists, the unemployment rate does not fall to zero, and the natural rate includes frictional and structural unemployment. |
| [3] World Bank | The unemployed are working-age persons without work, available, and seeking employment; the indicator is expressed as a percentage of the total labor force and sourced from the ILO. |
| [4] OpenStax | Used to check the public definition or institutional background for “unemployment rate” and “labor force”; all worked numbers remain teaching assumptions. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Labor Force Participation Rate (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Labor Force Participation Rate (%)-Bottom 40 Percent” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Labor Force Participation Rate (%)-Top 60 Percent” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Labor Force Participation Rate (%), Male” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Labor force participation rate for ages 15-24, male (%) (national estimate)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show long-run youth unemployment levels and volatility; youth unemployment usually exceeds the overall rate and its denominator is the youth labour force, not the youth population. |
| [13] World Bank | Used to show long-run female unemployment levels; the rate excludes people outside the labour force and does not capture job quality or changes in female participation. |

## Sources

The bracketed numbers in the text refer to the sources below.

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "21.1 How Economists Define and Compute Unemployment Rate." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/21-1-how-economists-define-and-compute-unemployment-rate> (accessed 2026-10-30)
2. Same book, "21.4 What Causes Changes in Unemployment over the Long Run." <https://openstax.org/books/principles-economics-3e/pages/21-4-what-causes-changes-in-unemployment-over-the-long-run> (accessed 2026-10-30)
3. World Bank. "Unemployment, total (% of total labor force) (modeled ILO estimate)." <https://data.worldbank.org/indicator/SL.UEM.TOTL.ZS> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
7. World Bank. *Labor Force Participation Rate (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Labor.All> (accessed 2026-12-19)
8. World Bank. *Labor Force Participation Rate (%)-Bottom 40 Percent — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Labor.B40> (accessed 2026-12-19)
9. World Bank. *Labor Force Participation Rate (%)-Top 60 Percent — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Labor.T60> (accessed 2026-12-19)
10. World Bank. *Labor Force Participation Rate (%), Male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1.Labor.All> (accessed 2026-12-19)
11. World Bank. *Labor force participation rate for ages 15-24, male (%) (national estimate) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SL.TLF.ACTI.1524.MA.NE.ZS> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator SL.UEM.1524.ZS: Unemployment, youth total (% of total labor force ages 15-24) (modeled ILO estimate)*. World Bank. <https://data.worldbank.org/indicator/SL.UEM.1524.ZS> (accessed 2026-12-21)
13. World Bank. *World Bank Open Data indicator SL.UEM.TOTL.FE.ZS: Unemployment, female (% of female labor force) (modeled ILO estimate)*. World Bank. <https://data.worldbank.org/indicator/SL.UEM.TOTL.FE.ZS> (accessed 2026-12-21)
