---
lang: en
title: Nominal and Real Values
slug: nominal-and-real-values
summary: >-
  Nominal values use current prices, while real values are adjusted with a price
  index; only real values support comparisons of quantities across periods.
---

## Definition

**Nominal values** are measured at current prices. **Real values** are adjusted for inflation with a price index and reflect changes in quantities or purchasing power. The relationship is

`real value = nominal value ÷ (price index ÷ 100)` [1].

The GDP deflator is nominal GDP divided by real GDP, multiplied by 100 [1]. A price index equals 100 in its base year and shows the price level relative to that base. Nominal GDP from different years is not directly comparable; only after removing price change can real output be compared [3]. Purchasing-power comparisons require a price index that matches the consumption basket.

## Intuition

A monthly salary rises from 5,000 yuan to 5,250 yuan, a nominal increase of 5%. Over the same period the CPI rises from 100 to 107, so prices are up 7%. The real wage is `5,250 ÷ 1.07 ≈ 4,906.54` yuan, down about 1.87%. The nominal number is larger, but it buys less. A price index measures the price level of a basket, not the price of a single item. To judge whether income, output, or asset value really grew, separate price change from quantity change.

## Formal expression

`real value_t = nominal value_t ÷ (P_t ÷ 100)`, where P_t is the price index.

`GDP deflator = (nominal GDP ÷ real GDP) × 100`.

Inflation is `π_t = (P_t ÷ P_{t-1} - 1) × 100%`; real growth is `g_t = (real value_t ÷ real value_{t-1} - 1) × 100%`. The base-year index is 100. Rebasing changes the level of a real series but usually not its growth rate. The real interest rate is approximately the nominal rate minus inflation.

## When it applies

1. **The index matches the value.** The CPI covers a household consumption basket, while the GDP deflator covers all domestic final output; they are not interchangeable [2].
2. **Base year and weights matter.** Base years are updated, and basket weights or chain weighting affect the result.
3. **Quality and new goods matter.** Quality improvements, new products, and substitution can make an index overstate the rise in the cost of living.
4. **Relative prices change.** Deflating everything with one aggregate index hides differences across sectors.
5. **Real values are estimates.** Different indexes produce different real values; there is no single correct one.

Scope note: the approximation “real rate ≈ nominal rate − inflation” and the point that the CPI can overstate inflation are not within the supports of the registered sources; where the article says “GDP deflator”, the registered source wording is “GDP price index”, and this article treats them as different names for the same measure rather than as the source’s own term. These are textbook convention and naming convention: a methodological statement, not a conclusion quoted from the registered sources.

## Worked example

Suppose nominal GDP is 1,200 in year 1 and 1,500 in year 2, both in 100 million yuan, with GDP deflators of 100 and 125.

Real GDP is 1,200 in year 1 and `1,500 ÷ 1.25 = 1,200` in year 2, in 100 million yuan. Nominal growth is `1,500 ÷ 1,200 - 1 = 25%`, while real growth is 0%. Using the CPI instead of the deflator could give a different result. All figures are teaching assumptions.

| Year | Nominal GDP (100 million yuan) | Deflator | Real GDP (100 million yuan) |
| --- | ---: | ---: | ---: |
| Year 1 | 1,200 | 100 | 1,200 |
| Year 2 | 1,500 | 125 | 1,200 |

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-nominal-title fig-nominal-desc" viewBox="0 0 440 250" width="100%">
    <title id="fig-nominal-title">Nominal and real GDP compared</title>
    <desc id="fig-nominal-desc">Bars compare two hypothetical years. Nominal GDP rises from 1,200 to 1,500 (100 million yuan), while real GDP is 1,200 in both years; the deflator rises from 100 to 125, so all nominal growth comes from prices.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="70" y1="230" x2="400" y2="230"></line>
      <line x1="70" y1="230" x2="70" y2="50"></line>
      <line x1="70" y1="174" x2="400" y2="174" stroke-dasharray="3 3"></line>
      <line x1="70" y1="118" x2="400" y2="118" stroke-dasharray="3 3"></line>
      <line x1="70" y1="61" x2="400" y2="61" stroke-dasharray="3 3"></line>
    </g>
    <rect x="110" y="95" width="40" height="135" fill="var(--accent)"></rect>
    <rect x="155" y="95" width="40" height="135" fill="var(--gold)"></rect>
    <rect x="250" y="61" width="40" height="169" fill="var(--accent)"></rect>
    <rect x="295" y="95" width="40" height="135" fill="var(--gold)"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="55" y="234">0</text>
      <text x="40" y="178">500</text>
      <text x="34" y="122">1,000</text>
      <text x="34" y="65">1,500</text>
      <text x="130" y="244">year 1</text>
      <text x="270" y="244">year 2</text>
      <text x="110" y="88" fill="var(--accent)">1,200</text>
      <text x="250" y="54" fill="var(--accent)">1,500</text>
      <text x="155" y="88" fill="var(--gold)">1,200</text>
      <text x="295" y="88" fill="var(--gold)">1,200</text>
      <rect x="300" y="30" width="10" height="10" fill="var(--accent)"></rect>
      <text x="315" y="39">nominal</text>
      <rect x="370" y="30" width="10" height="10" fill="var(--gold)"></rect>
      <text x="385" y="39">real</text>
    </g>
  </svg>
  <figcaption>Figure 1: nominal GDP rises from 1,200 to 1,500 (100 million yuan), but with a deflator of 125 real GDP is 1,200 in both years. Teaching assumptions, not real statistics.</figcaption>
</figure>

## Diagram: why a 5% raise cuts purchasing power

<figure id="figure-real-wage-gap">
  <svg role="img" aria-labelledby="fig-real-wage-title-en fig-real-wage-desc-en" viewBox="0 0 380 300" width="100%">
    <title id="fig-real-wage-title-en">Nominal pay, prices and real pay</title>
    <desc id="fig-real-wage-desc-en">Measured from a zero line: nominal pay rises from 5,000 to 5,250, up 5%; CPI rises from 100 to 107, up 7%; real pay is 5,250 divided by 1.07, or 4,906.54, a fall of 1.87%.</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Pay up 5%, purchasing power down 1.87%</text>
    <text x="20" y="43" font-size="9.5" fill="var(--muted)" font-family="inherit">Monthly pay 5,000 → 5,250 | CPI 100 → 107</text>
    <line x1="110" y1="70" x2="110" y2="238" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 4"/>
    <rect x="110" y="92" width="100" height="24" fill="var(--accent)" opacity="0.82"/>
    <rect x="110" y="152" width="140" height="24" fill="var(--gold)" opacity="0.62"/>
    <rect x="72.6" y="212" width="37.4" height="24" fill="var(--down)" opacity="0.72"/>
    <g font-size="9.5" fill="var(--secondary)" font-family="inherit">
      <text x="20" y="84">Nominal pay +5.00%</text>
      <text x="20" y="144">Prices (CPI) +7.00%</text>
      <text x="20" y="204">Real pay −1.87%</text>
    </g>
    <g font-size="10" font-weight="600" fill="var(--text)" font-family="inherit">
      <text x="218" y="108">5,250</text>
      <text x="258" y="168">CPI 107</text>
      <text x="120" y="228">4,906.54</text>
    </g>
    <text x="20" y="252" font-size="9.5" fill="var(--muted)" font-family="inherit">Real pay = 5,250 ÷ 1.07 = 4,906.54; against 5,000, the change is −1.87%.</text>
    <text x="20" y="272" font-size="9.2" fill="var(--muted)" font-family="inherit">Nominal pay rose 5% while prices rose 7%, so purchasing power fell.</text>
  </svg>
  <figcaption>Figure 2: pay rises from 5,000 to 5,250, a 5% nominal gain; CPI rises from 100 to 107, a 7% price gain. Real pay is 5,250 ÷ 1.07 ≈ 4,906.54, down about 1.87% from the 5,000 base. These are teaching figures, not actual wage or CPI data.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Common mistakes

**Nominal growth equals real growth.** They are equal only when the price index is unchanged.

**Real values are always below nominal values.** That holds only when the price index exceeds 100.

**The CPI and the GDP deflator are the same.** Their coverage and weights differ.

**Deflating wages by the CPI fully restores purchasing power.** Taxes, housing, and a household's own basket also matter.

## Reading checklist

A final check is the base year: changing it can change the measured growth path even when the underlying output is unchanged. Always report the base, the weighting method and the deflator with the real value.


### Decision sheet: nominal value, real value and price index on one table

This sheet does not repeat the definition of “Nominal and Real Values”. It puts “nominal value”, “real value” and “price index” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in nominal value would move price index? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of nominal value first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between nominal value and real value? “Nominal growth equals real growth.” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from real value to price index. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-012: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-012: Write the refutation. If nominal value rises and price index does not move as expected, real value may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-012: Bring the institution back. nominal value is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-012: If only one line can survive, keep the threshold for price index: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-012: This sheet is not a one-off exercise. Whenever a new number appears, return to the nominal value or price index cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-012: When archiving the sheet for “Nominal and Real Values”, write the nominal value and price index headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-012: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Boundary case: The same nominal growth can hide opposite real growth

Region A's nominal GDP rises from 1,200 to 1,500 billion yuan, while its deflator rises from 100 to 125. Real GDP stays at 1,200 billion, so real growth is 0%. Region B's nominal GDP rises from 1,400 to 1,650 billion, while its deflator rises from 100 to 150. Real GDP is 1,100 billion, so real growth is -21.4% (1,100 ÷ 1,400 - 1). Nominal growth in B is 17.9%, but real output contracts; ranking by nominal growth would put B ahead of A and reverse the conclusion.

The conclusion reverses when the price indices are not comparable: if A uses a GDP deflator and B uses CPI, and B's import prices rise faster, the two real values cannot be compared directly. The boundary is that real values remove price changes, not quality changes; new products, specification upgrades and free services change the basket itself.

All numbers are teaching assumptions; the indices only illustrate the accounting convention.

## Related

- Prerequisite: GDP and national accounts (ECO-011).
- Related: real returns and purchasing power (INV-003); Indexing, Logarithms and Growth Rates (RES-006).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

Nominal versus real is not merely “subtract inflation”; it is “which price index, applied to whom”. The GDP deflator covers all domestic output, CPI covers a household consumption basket and PPI covers factory-gate prices; the same 8% nominal growth can produce very different real growth under different deflators. Cross-period comparisons also need base year, chain weighting and product-mix changes. A reproducible routine states the object first, chooses the matching deflator, then reports nominal value, real value and the deflator used, rather than one “real” label. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Nominal and Real Values: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Nominal and Real Values — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal and Real Values: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal values</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">use current…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal values</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">use current</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prices, while</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">real values are</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">adjusted with a…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal values…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal values</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are measured at</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">current prices.</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose nominal</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">GDP is 1,200 in…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose nominal</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP is 1,200 in</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">year 1 and</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1,500 in year</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">2, both in 100…</text>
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
  <figcaption>Figure 3: Nominal and Real Values — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Nominal and Real Values: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal and Real Values: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal values are measured</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">at current prices.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal growth equals real</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">growth.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Nominal and Real Values — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Nominal and Real Values: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal and Real Values: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal values use</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">current prices…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal values are</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">measured at current…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal growth equals real</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">growth.…</text>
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
  <figcaption>Figure 5: Nominal and Real Values — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-012-deflator-6-en-t wbf-eco-012-deflator-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-012-deflator-6-en-t">GDP deflator inflation: five countries (1961–2025)</title>
<desc id="wbf-eco-012-deflator-6-en-d">World Bank annual change in the GDP deflator; complete annual observations for five countries from 1961 to 2025 (65 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,92.5 47.9,191.5 53.9,207.7 59.8,193.2 65.8,185.2 71.7,200.9 77.6,185.5 83.6,181.9 89.5,215.3 95.4,207.8 101.4,186.5 107.3,190.3 113.3,189.5 119.2,189.0 125.1,198.1 131.1,191.4 137.0,183.8 142.9,180.0 148.9,167.6 154.8,166.6 160.8,175.6 166.7,191.7 172.6,183.3 178.6,159.0 184.5,125.0 190.4,160.7 196.4,158.1 202.3,112.8 208.3,135.3 214.2,153.9 220.1,147.5 226.1,137.9 232.0,92.9 237.9,57.8 243.9,102.8 249.8,148.9 255.8,180.2 261.7,196.1 267.6,198.7 273.6,177.2 279.5,176.6 285.4,186.6 291.4,173.7 297.3,145.8 303.3,166.6 309.2,164.9 315.1,139.8 321.1,140.2 327.0,191.4 332.9,146.1 338.9,139.1 344.8,175.3 350.8,176.0 356.7,183.8 362.6,189.9 368.6,181.3 374.5,164.1 380.4,168.5 386.4,182.3 392.3,187.4 398.3,162.0 404.2,178.3 410.1,194.1 416.1,195.7 422.0,196.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,182.1 47.9,182.8 53.9,183.8 59.8,181.1 65.8,178.4 71.7,172.1 77.6,170.5 83.6,162.7 89.5,158.8 95.4,156.9 101.4,158.1 107.3,162.9 113.3,155.5 119.2,132.8 125.1,131.1 131.1,155.3 137.0,150.8 142.9,145.5 148.9,137.3 154.8,132.6 160.8,129.8 166.7,151.0 172.6,165.6 178.6,167.6 184.5,170.4 190.4,177.8 196.4,174.8 202.3,168.1 208.3,165.5 214.2,166.7 220.1,169.0 226.1,176.1 232.0,175.5 237.9,177.0 243.9,177.3 249.8,179.0 255.8,179.7 261.7,183.6 267.6,181.7 273.6,176.2 279.5,176.3 285.4,180.8 291.4,178.1 297.3,173.5 303.3,170.6 309.2,170.9 315.1,173.3 321.1,178.4 327.0,186.8 332.9,183.0 338.9,177.5 344.8,178.8 350.8,179.8 356.7,179.6 362.6,184.8 368.6,184.7 374.5,179.3 380.4,176.0 386.4,180.2 392.3,182.1 398.3,161.4 404.2,145.0 410.1,167.0 416.1,174.8 422.0,172.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,140.6 47.9,163.7 53.9,155.3 59.8,156.5 65.8,157.7 71.7,158.8 77.6,155.4 83.6,159.1 89.5,162.2 95.4,78.7 101.4,158.0 107.3,154.7 113.3,108.9 119.2,56.7 125.1,144.5 131.1,139.2 137.0,147.3 142.9,161.1 148.9,173.1 154.8,155.8 160.8,172.1 166.7,179.7 172.6,184.2 178.6,182.2 184.5,183.1 190.4,180.6 196.4,192.4 202.3,187.6 208.3,177.0 214.2,174.6 220.1,171.4 226.1,179.7 232.0,187.0 237.9,189.0 243.9,194.9 249.8,191.4 255.8,190.3 261.7,192.0 267.6,199.5 273.6,198.6 279.5,197.3 285.4,199.8 291.4,202.2 297.3,198.9 303.3,199.2 309.2,196.9 315.1,197.1 321.1,196.6 327.0,193.8 332.9,203.0 338.9,200.9 344.8,195.9 350.8,191.9 356.7,179.6 362.6,177.4 368.6,187.0 374.5,190.7 380.4,191.6 386.4,185.8 392.3,182.9 398.3,191.1 404.2,186.7 410.1,161.4 416.1,170.2 422.0,168.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,158.2 47.9,165.3 53.9,170.4 59.8,171.2 65.8,166.1 71.7,168.8 77.6,180.6 83.6,177.3 89.5,163.7 95.4,141.6 101.4,141.7 107.3,161.6 113.3,150.2 119.2,143.9 125.1,154.3 131.1,169.5 137.0,170.8 142.9,168.0 148.9,163.2 154.8,155.7 160.8,163.9 166.7,161.3 172.6,172.7 178.6,178.0 184.5,177.1 190.4,171.5 196.4,182.6 202.3,179.9 208.3,172.2 214.2,168.9 220.1,170.9 226.1,156.6 232.0,166.4 237.9,178.3 243.9,179.0 249.8,187.8 255.8,189.9 261.7,186.4 267.6,187.1 273.6,193.0 279.5,181.6 285.4,181.1 291.4,182.3 297.3,183.4 303.3,187.3 309.2,188.0 315.1,178.9 321.1,184.7 327.0,178.0 332.9,186.3 338.9,182.9 344.8,181.5 350.8,178.0 356.7,178.8 362.6,179.7 368.6,182.7 374.5,181.4 380.4,178.8 386.4,178.0 392.3,178.8 398.3,173.4 404.2,151.9 410.1,144.6 416.1,170.8 422.0,171.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,177.0 47.9,162.4 53.9,137.0 59.8,135.7 65.8,137.3 71.7,105.3 77.6,135.3 83.6,175.2 89.5,169.3 95.4,180.7 101.4,156.5 107.3,120.9 113.3,75.9 119.2,83.4 125.1,201.4 131.1,152.3 137.0,154.5 142.9,174.9 148.9,89.4 154.8,116.6 160.8,121.0 166.7,138.6 172.6,135.7 178.6,139.7 184.5,144.4 190.4,147.0 196.4,130.7 202.3,137.7 208.3,136.4 214.2,122.1 220.1,102.2 226.1,133.0 232.0,127.2 237.9,126.5 243.9,132.4 249.8,142.0 255.8,149.1 261.7,139.2 267.6,171.0 273.6,167.3 279.5,170.1 285.4,166.9 291.4,165.9 297.3,153.9 303.3,154.6 309.2,136.7 315.1,146.0 321.1,131.6 327.0,145.4 332.9,123.0 338.9,134.5 344.8,139.7 350.8,150.9 356.7,169.3 362.6,176.1 368.6,169.9 374.5,165.2 380.4,165.8 386.4,175.3 392.3,159.8 398.3,137.0 404.2,172.4 410.1,168.3 416.1,177.7 422.0,186.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">22.8 % per year</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-5.8 % per year</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1961</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: GDP deflator inflation: five countries (1961–2025). Unit: % per year; sample: 5 countries, complete annual series from 1961 to 2025, 65 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (NY.GDP.DEFL.KD.ZG), see source [7]; reproducible data table: docs/data-verification/wb-eco-012-deflator.csv.</figcaption>
</figure>

## Exercises

1. **Concept check.** Which is measured at current prices? A. Nominal GDP; B. Real GDP; C. Constant-price GDP; D. The real wage.
2. **Calculation.** A nominal wage rises from 6,000 yuan to 6,300 yuan while the CPI rises from 100 to 108. What are the real wage and its percentage change?
3. **Conditions.** Why might the CPI overstate the rise in the cost of living?
4. Explain the causal chain between “nominal value” and “real value” with the article's framework, and name one observable indicator.
5. In "Nominal and Real Values": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Transfer.** Apply the mechanism of "nominal value" from "Nominal and Real Values" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
7. **Source check.** Return to source [1], Principles of Economics 3e, 19.2 Adjusting Nominal Values to Real Values, and locate one checkable fact about "nominal value" used in "Nominal and Real Values". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
8. **Source check (advanced).** In "Nominal and Real Values", which claim does registered core source [1] ("Principles of Economics 3e, 19.2 Adjusting Nominal Values to Real Values") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: GDP and national accounts (ECO-011). Using the core concepts of "Nominal and Real Values", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Nominal and Real Values" and state one assumption or boundary.
11. **Condition check.** Condition 1 in the "when it applies" section of "Nominal and Real Values" is: The index matches the value. The CPI covers a household consumption basket, while the GDP deflator covers all domestic final output; they are not inte Explain why it is necessary and give a counterexample or consequence when it fails.

<details>
<summary>Suggested answers</summary>

**1.** A. The other three are adjusted with a price index.

**2.** The real wage is `6,300 ÷ 1.08 ≈ 5,833.33` yuan; the change is `5,833.33 ÷ 6,000 - 1 ≈ -2.78%`.

**3.** Consumers substitute toward goods that become cheaper, new products enter the basket with a lag, and quality improvements are hard to price; these can make a fixed-basket index overstate the rise in the cost of living.

**8.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 19.2 Adjusting Nominal Values to Real Values" (https://openstax.org/books/principles-economics-3e/pages/19-2-adjusting-nominal-values-to-real-values, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Prerequisite: GDP and national accounts (ECO-011). In light of the article's core idea: Nominal values are measured at current prices.  Also state the boundary or counterexample: The index matches the value.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Nominal values are measured at current prices.  Boundary or assumption: The index matches the value. 

**11.** Reference answer: The index matches the value. The CPI covers a household consumption basket, while the GDP deflator covers all domestic final output; they are not interchangeable [2]. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-012-01"></div>

<div data-photo="PH-ECO-012-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Nominal values use actual prices at the time, while real values are adjusted for inflation; real GDP = nominal GDP ÷ (price index ÷ 100); the GDP deflator = nominal GDP ÷ real GDP × 100. |
| [2] U.S. Bureau of Economic Analysis | The GDP price index measures changes in prices paid for goods and services produced in the United States; the GDP deflator is a price measure very similar to that index. |
| [3] World Bank | GDP expressed in constant prices has been adjusted for price changes and is used to compare real output across periods rather than nominal size at current prices. |
| [4] OpenStax | Used to check the public definition or institutional background for “nominal value” and “real value”; all worked numbers remain teaching assumptions. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Inflation, GDP deflator (annual %)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Inflation, GDP deflator: linked series (annual %)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “GDP deflator (base year varies by country)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “GDP deflator: linked series (base year varies by country)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Imports of goods and services (% of GDP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "19.2 Adjusting Nominal Values to Real Values." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/19-2-adjusting-nominal-values-to-real-values> (accessed 2026-10-30)
2. U.S. Bureau of Economic Analysis. "Prices & Inflation." <https://www.bea.gov/data/prices-inflation> (accessed 2026-10-30)
3. World Bank. "GDP (constant 2015 US$)." <https://data.worldbank.org/indicator/NY.GDP.MKTP.KD> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
7. World Bank. *Inflation, GDP deflator (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.DEFL.KD.ZG> (accessed 2026-12-19)
8. World Bank. *Inflation, GDP deflator: linked series (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.DEFL.KD.ZG.AD> (accessed 2026-12-19)
9. World Bank. *GDP deflator (base year varies by country) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.DEFL.ZS> (accessed 2026-12-19)
10. World Bank. *GDP deflator: linked series (base year varies by country) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.DEFL.ZS.AD> (accessed 2026-12-19)
11. World Bank. *Imports of goods and services (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.IMP.GNFS.ZS> (accessed 2026-12-19)
