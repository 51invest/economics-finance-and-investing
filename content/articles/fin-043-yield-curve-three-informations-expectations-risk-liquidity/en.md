---
lang: en
title: 'Three Messages in the Yield Curve: Expectations, Risk and Liquidity'
slug: yield-curve-three-informations-expectations-risk-liquidity
summary: >-
  An inverted yield curve is often read as a recession signal, but the curve
  carries at least three messages: future rate expectations, term risk premium
  and liquidity premium. Separating them tells whether inversion reflects tight
  policy or risk repricing.
---


## Definition and intuition

The **yield curve** plots yields across maturities. It carries at least three messages:

**Expectations**: long rates are the average of expected future short rates; if the market expects rate cuts, long rates can fall below short rates and the curve inverts.

**Term premium**: investors demand compensation for holding long bonds through repricing and inflation uncertainty; a higher premium steepens the curve.

**Liquidity premium**: long bonds differ in market depth, bid-ask spreads and collateral treatment; less liquidity means higher yield.

Mixing the three misreads 'expected cuts' as 'recession' or 'risk premium up' as 'policy easing'[1][2].

## Formal expression and worked example

Suppose the 2-year yield is 4.8%, the 10-year 4.2%, so the `10y−2y` spread is −0.6 points and the curve is inverted.

Using the expectations hypothesis, if the expected average short rate over the next eight years is 3.8% and the term premium is 0.4%, the 10-year yield is about `3.8+0.4=4.2%`; the 2-year 4.8% reflects high current policy and expected cuts. Inversion comes from 'high now, low later', not necessarily recession.

If the term premium rises from 0.4% to 1.2%, the 10-year yield rises to 5.0% even with unchanged rate expectations, and the curve steepens. Inversion ending may reflect higher risk premium, not better growth. All numbers are teaching assumptions.

## Three signals

**Recession signal**: inversion persists for months alongside wider credit spreads, weaker PMI and higher jobless claims; the curve alone is insufficient.

**Policy signal**: the short end is anchored by policy; the long end falls on expected cuts. If inflation is high and the central bank is hawkish, the short end rises and inversion deepens.

**Risk signal**: long yields can rise from term or liquidity premium rather than growth expectations; the curve steepens but risk assets may not benefit.

Ask which end is moving: short-end moves are mostly policy; long-end moves can be expectations, risk or liquidity. The shape is the result; decomposing drivers is the analysis[3][4].

## Figures

<figure>
<svg role="img" aria-labelledby="fig-yield-curve-three-informations-expectations-risk-liquidity-1-title fig-yield-curve-three-informations-expectations-risk-liquidity-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-yield-curve-three-informations-expectations-risk-liquidity-1-title">Information chain of the yield curve</title>
<desc id="fig-yield-curve-three-informations-expectations-risk-liquidity-1-desc">Three steps: rate expectations, term premium, liquidity premium.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Three messages in the yield curve</text>
<text x="24" y="54" font-size="11" text-anchor="start">Expectations, term premium and liq</text>
<text x="24" y="68" font-size="11" text-anchor="start">uidity premium set the shape.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Rate expectations</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">Cuts/hikes</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Term premium</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">+0.4%</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Liquidity premium</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">Market depth</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Curve shape</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">Inverted/steep</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: information chain of the yield curve; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-yield-curve-three-informations-expectations-risk-liquidity-2-title fig-yield-curve-three-informations-expectations-risk-liquidity-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-yield-curve-three-informations-expectations-risk-liquidity-2-title">2-year and 10-year yields</title>
<desc id="fig-yield-curve-three-informations-expectations-risk-liquidity-2-desc">Two shapes, inverted and steep, compared on 2-year and 10-year yields.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Inverted and steep curves</text>
<text x="24" y="54" font-size="11" text-anchor="start">Inverted: 2-year 4.8%, 10-year 4.2</text>
<text x="24" y="68" font-size="11" text-anchor="start">%; steep: 2-year 3.0%, 10-year 4.5</text>
<text x="24" y="82" font-size="11" text-anchor="start">%.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">Inverted 2y</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">4.8%</text>
<text x="20" y="145" font-size="12">Inverted 10y</text>
<rect x="178" y="126" width="315.00000000000006" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">4.2%</text>
<text x="20" y="193" font-size="12">Steep 2y</text>
<rect x="178" y="174" width="225" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">3.0%</text>
<text x="20" y="241" font-size="12">Steep 10y</text>
<rect x="178" y="222" width="337.5" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">4.5%</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: %.</text>
</g>
</svg>
<figcaption>Figure 2: 2-year and 10-year yields; teaching assumptions, unit %.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-yield-curve-three-informations-expectations-risk-liquidity-3-title fig-yield-curve-three-informations-expectations-risk-liquidity-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-yield-curve-three-informations-expectations-risk-liquidity-3-title">Four quadrants of curve changes</title>
<desc id="fig-yield-curve-three-informations-expectations-risk-liquidity-3-desc">Axes: short-end and long-end direction; quadrants map to tightening, risk repricing, growth expectations and easing.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four curve changes by short- and long-end</text>
<text x="24" y="49" font-size="16" text-anchor="start">drivers</text>
<text x="24" y="54" font-size="11" text-anchor="start">Short up, long down is tightening;</text>
<text x="24" y="68" font-size="11" text-anchor="start"> short down, long up is risk repri</text>
<text x="24" y="82" font-size="11" text-anchor="start">cing.</text>
<text x="40" y="68" font-size="11">Short end up</text>
<text x="40" y="286" font-size="11">Short end down</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Long end down</text>
<text x="500" y="314" font-size="11" text-anchor="middle">Long end up</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Tightening</text>
<text x="108" y="130" font-size="11" text-anchor="start">Short up, long down</text>
<text x="108" y="170" font-size="11" font-weight="700">Deeper inversion</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Risk repricing</text>
<text x="350" y="130" font-size="11" text-anchor="start">Short up, long up</text>
<text x="350" y="170" font-size="11" font-weight="700">Bear steepener</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Growth expectations</text>
<text x="108" y="244" font-size="11" text-anchor="start">Short down, long up</text>
<text x="108" y="284" font-size="11" font-weight="700">Bull steepener</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Easing</text>
<text x="350" y="244" font-size="11" text-anchor="start">Short down, long down</text>
<text x="350" y="284" font-size="11" font-weight="700">Bull flattener</text>
</g>
</svg>
<figcaption>Figure 3: four quadrants of curve changes; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links expectations, term premium and liquidity premium into the curve. Figure 2 shows inverted and steep shapes using 2-year and 10-year rates. Figure 3 uses short-end and long-end drivers to mark four curve changes. All numbers are teaching assumptions.

## Conditions, boundaries and common mistakes

**Boundary 1: term premium is unobservable.** It is model-estimated; different models give different answers, and residuals are not facts.

**Boundary 2: the term spread is not the only indicator.** The 3-month/10-year spread, futures, credit spreads and bank lending surveys all add information.

**Boundary 3: central-bank purchases compress the term premium.** QE and QT change the curve; inversion may reflect the policy mix, not market expectations.

**Mistake 1: inversion guarantees recession.** It is a probability signal, not a guarantee; credit, employment and earnings matter.

**Mistake 2: a steep curve means a strong economy.** Steepness can come from a higher term premium, fiscal risk or inflation uncertainty, not growth.

## Deeper note: split the curve into level, slope and curvature

Curve analysis should not fixate on the 10y-2y spread alone. A fuller approach splits the curve into three factors: **level** (parallel moves), **slope** (long-short spread) and **curvature** (the belly versus the wings). Level shifts usually reflect policy rates or inflation expectations; slope changes reflect term premia and the expected policy path; curvature changes often appear around policy turns or rising recession odds.

**Term-premium estimation** is the key. Academic and practitioner models such as ACM and KW decompose long yields into the average expected short rate and the term premium. If the 10-year yield rises 0.5 points but the model shows the premium up 0.7 and expected rates down 0.2, the move is mainly risk compensation, not growth optimism. Without the decomposition, 'risk repricing' is misread as 'overheating'.

**Four curve shapes** need separate readings: bear steepening (long end rises faster) usually means a higher term premium or inflation worry; bear flattening (short end rises faster) usually means central-bank hikes; bull steepening (short end falls faster) usually means rate-cut expectations; bull flattening (long end falls faster) usually means growth fear. The same word 'steeper' can mean opposite things.

**Real versus nominal** must be separated. If nominal yields rise while breakeven inflation falls, real rates rise, which is worse for growth and risk assets; if the rise is mostly inflation expectations, real rates may be unchanged. TIPS or inflation swaps are more reliable than the nominal curve alone.

**Signals lag and are noisy.** Inversions have led recessions by months to two years on average, but each cycle differs; timing on inversion alone can be early or late. Combine the curve with credit spreads, jobless claims, PMI and bank lending standards rather than using one spread as a switch.

## Trading implications and signal limits

**Curve trades** typically express a view through duration-neutral portfolios: expect steepening, go long the short end and short the long end; expect flattening, the reverse. But the trade is relative value, not direction; if the curve steepens as expected while rates rise overall, the portfolio can still lose. Curve trades must manage duration, convexity and liquidity together.

**The inversion-recession signal has preconditions.** It needs a sustained inversion, rising real rates and wider credit spreads; if inversion comes from a compressed term premium, the signal is weaker. The US inverted in 2019 and recession came in 2020, but the 2022-2023 inversion persisted with strong growth, showing that a single indicator cannot be used mechanically.

**Real rates** explain growth better than the nominal curve. If the 10-year nominal rises 0.6 points with breakeven inflation up 0.4, the real rate rises only 0.2 and the growth drag is limited; if nominal rises 0.6 with unchanged inflation expectations, the real rise is 0.6 and the drag is stronger. Split nominal and real.

**Liquidity premia** amplify under stress. In a crisis, long-bond bid-ask spreads widen and collateral haircuts rise, pushing yields up; this is falling market depth, not better growth. Verify with volumes, spreads and repo haircuts rather than yields alone.

**Signal limits**: the curve sums market expectations, and expectations are wrong; policy, term premia and liquidity premia interfere; curve shapes across countries and maturities are not directly comparable. Treat the curve as a probability hint, not a certain forecast.

## Further reading

Campbell and Shiller's term-structure work decomposes long yields into expected short rates and a term premium; the ACM model of Ang, Piazzesi and Wei provides an operational term-premium estimate. Local studies often use central-bank working papers and academic journals with different methods and data conventions; harmonise them before comparing.

Read with this article's three layers: expectations, term premium and liquidity premium. Any model explains only part; before calling the residual 'market sentiment', check the data and specification. A final caution: the term premium is an estimate, not an observable; when models disagree, report the range and assumptions rather than picking the number that fits the narrative. Backtest each model update instead of keeping only the version with the best hindsight fit, and state how much of the curve move remains unexplained.

## What would change the conclusion

The three yield-curve signals depend on decomposition:

1. **Term premium is model-based.** If the model is wrong, expectations and risk premium cannot be separated and the signal is overstated.
2. **Foreign demand dominates.** If foreign central banks and institutions hold large shares, the curve reflects global term premium rather than domestic policy expectations.
3. **Yield-curve control.** If the central bank pins a segment, the shape is administrative and not a market forecast.
4. **Inflation expectations de-anchor.** If expectations stop being anchored, the meaning of steepening or inversion changes.

**Practical implication:** treat the curve as a bundle of information, not a forecasting machine: level for policy path, slope for cycle, curvature for tails; when they disagree, check liquidity premia and foreign demand first.

**Data note:** compare constant-maturity, same-liquidity buckets; on-the-run and off-the-run liquidity premia differ and distort the slope.

**Scope note:** use consistent maturity and liquidity buckets; curve segments of different maturities cannot be stitched into one signal.

<figure>
  <svg role="img" aria-labelledby="fin-043-en-fig4-title fin-043-en-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-043-en-fig4-title">Boundary check card</title>
    <desc id="fin-043-en-fig4-desc">Four conditions check Yield curve, Term and liquidity premia, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting.</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">At least three of four before extrapolating</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Yield curve</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Term and liquidity premia</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Consistent definitions</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Enough time window</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Boundary check card。 Four conditions check Yield curve, Term and liquidity premia, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting. Teaching decision diagram.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-fin-043-ust2024-5-en-t df-fin-043-ust2024-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="df-fin-043-ust2024-5-en-t">U.S. Treasury par yield curve (12/31/2024)</title>
<desc id="df-fin-043-ust2024-5-en-d">U.S. Treasury daily par yield curve on 12/31/2024, covering maturities from 1 Mo to 30 Yr.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,160.9 73.7,163.2 105.3,167.7 137.0,179.1 168.7,197.2 200.3,215.3 232.0,194.9 263.7,190.4 295.3,165.5 327.0,142.8 358.7,120.1 390.3,56.7 422.0,74.8"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">4.9 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">4.1 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1 Mo</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">30 Yr</text>
</svg>
  <figcaption>Figure 5: U.S. Treasury par yield curve (12/31/2024). Unit: %; sample: 13 maturity points on 12/31/2024; Source: U.S. Department of the Treasury, Daily Treasury Par Yield Curve Rates, see source [7]; reproducible data table: data/raw/treasury-yield-curve/2024.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-fin-043-ust2025-6-en-t df-fin-043-ust2025-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="df-fin-043-ust2025-6-en-t">U.S. Treasury par yield curve (12/31/2025)</title>
<desc id="df-fin-043-ust2025-6-en-d">U.S. Treasury daily par yield curve on 12/31/2025, covering maturities from 1 Mo to 30 Yr.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,184.0 71.2,182.9 100.5,192.2 129.7,192.2 158.9,196.8 188.2,201.4 217.4,214.2 246.6,215.3 275.8,206.0 305.1,185.2 334.3,160.9 363.5,133.1 392.8,62.5 422.0,56.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">4.9 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">3.4 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1 Mo</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">30 Yr</text>
</svg>
  <figcaption>Figure 6: U.S. Treasury par yield curve (12/31/2025). Unit: %; sample: 14 maturity points on 12/31/2025; Source: U.S. Department of the Treasury, Daily Treasury Par Yield Curve Rates, see source [7]; reproducible data table: data/raw/treasury-yield-curve/2025.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-fin-043-ust2026-7-en-t df-fin-043-ust2026-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="df-fin-043-ust2026-7-en-t">U.S. Treasury par yield curve (10/29/2026)</title>
<desc id="df-fin-043-ust2026-7-en-d">U.S. Treasury daily par yield curve on 10/29/2026, covering maturities from 1 Mo to 30 Yr.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 71.2,212.9 100.5,201.8 129.7,200.6 158.9,196.9 188.2,188.3 217.4,171.0 246.6,147.7 275.8,132.9 305.1,126.8 334.3,115.7 363.5,102.2 392.8,56.7 422.0,60.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">5.5 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">4 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1 Mo</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">30 Yr</text>
</svg>
  <figcaption>Figure 7: U.S. Treasury par yield curve (10/29/2026). Unit: %; sample: 14 maturity points on 10/29/2026; Source: U.S. Department of the Treasury, Daily Treasury Par Yield Curve Rates, see source [7]; reproducible data table: data/raw/treasury-yield-curve/2026.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-fin-043-real2024-8-en-t df-fin-043-real2024-8-en-d" viewBox="0 0 460 280" width="100%">
<title id="df-fin-043-real2024-8-en-t">U.S. Treasury real yield curve (12/31/2024)</title>
<desc id="df-fin-043-real2024-8-en-d">U.S. Treasury daily real yield curve on 12/31/2024, covering maturities from 5 YR to 30 YR.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 137.0,172.4 232.0,136.0 327.0,79.8 422.0,56.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">2.5 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">2 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">5 YR</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">30 YR</text>
</svg>
  <figcaption>Figure 8: U.S. Treasury real yield curve (12/31/2024). Unit: %; sample: 5 maturity points on 12/31/2024; Source: U.S. Department of the Treasury, Daily Treasury Real Yield Curve Rates, see source [8]; reproducible data table: data/raw/treasury-real-yield/2024.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-fin-043-real2026-9-en-t df-fin-043-real2026-9-en-d" viewBox="0 0 460 280" width="100%">
<title id="df-fin-043-real2026-9-en-t">U.S. Treasury real yield curve (10/29/2026)</title>
<desc id="df-fin-043-real2026-9-en-d">U.S. Treasury daily real yield curve on 10/29/2026, covering maturities from 5 YR to 30 YR.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 137.0,184.0 232.0,148.5 327.0,88.0 422.0,56.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">3.1 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">2.2 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">5 YR</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">30 YR</text>
</svg>
  <figcaption>Figure 9: U.S. Treasury real yield curve (10/29/2026). Unit: %; sample: 5 maturity points on 10/29/2026; Source: U.S. Department of the Treasury, Daily Treasury Real Yield Curve Rates, see source [8]; reproducible data table: data/raw/treasury-real-yield/2026.csv.</figcaption>
</figure>

## Exercises

1. Decompose the curve into expectations, term premium and liquidity premium; write one sentence each.
2. 2-year 4.8%, 10-year 4.2%: what is the term spread?
3. If the term premium rises from 0.4% to 1.0%, roughly calculate the 10-year yield.
4. How do you read persistent inversion with narrowing credit spreads?
5. Why does quantitative easing change the curve shape?
6. What do short-end and long-end moves each reflect?
7. True or false: a steeper curve always means better growth expectations. Give two counterexamples.
8. What do level, slope and curvature each reflect, and why do bear steepening and bull steepening mean opposite things?
9. The 10-year yield rises 0.5 points: how do you tell whether expectations or the term premium drove it?
10. Why is a curve trade relative value rather than directional?
11. When the nominal yield rises 0.6 points, how do breakevens tell you what happened to the real rate?
12. Can a term-premium decomposition explain all curve moves, and how should the residual be treated?
13. Why must data conventions be harmonised before comparing term-premium estimates across studies?
14. **Source check.** Return to source [1], Principles of Finance 2e, 3.4 Interest Rates, and locate one checkable fact about "Yield curve" used in "Three Messages in the Yield Curve: Expectations, Risk and Liquidity". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
15. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Yield curve".
16. **Source check (advanced).** In "Three Messages in the Yield Curve: Expectations, Risk and Liquidity", which claim does registered core source [1] ("Principles of Finance 2e, 3.4 Interest Rates") support? State the claim and give two checks for the source's currency and definition.
17. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite FIN-012; compare FIN-034; neighbours ECO-039 and INV-006. Using the core concepts of "Three Messages in the Yield Curve: Expectations, Risk and Liquidity", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**16.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 3.4 Interest Rates" (https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**17.** Reference answer: Prerequisite FIN-012; compare FIN-034; neighbours ECO-039 and INV-006. In light of the article's core idea: The yield curve plots yields across maturities.  Also state the boundary or counterexample: The yield curve plots yields across maturities.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

Prerequisite FIN-012; compare FIN-034; neighbours ECO-039 and INV-006.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-043-01"></div>

<div data-photo="PH-FIN-043-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Supports the basics of interest rates, nominal/real rates, compounding and discounting. |
| [2] OpenStax | Supports the yield curve, term structure and expectations hypothesis. |
| [3] Board of Governors of the Federal Reserve System | Supports the statistical convention of U.S. Treasury yields and term spreads. |
| [4] OpenStax | Supports interest-rate risk, repricing and duration management. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] U.S. Department of the Treasury | Used to check daily par yield curve observations for U.S. Treasury securities; teaching inferences are separated from source facts. |
| [8] U.S. Department of the Treasury | Used to check daily real yield curve observations for U.S. Treasury inflation-protected securities; teaching inferences are separated from source facts. |
| [9] World Bank | The World Bank Open Data indicator “Barley yield (kg per hectare)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Cereal yield (kg per hectare)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Fonio yield (kg per hectare)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Millet yield (kg per hectare)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 3.4 Interest Rates*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates>
2. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 10.3 Using the Yield Curve*. OpenStax, accessed 2026-11-03. <https://openstax.org/books/principles-finance-2e/pages/10-3-using-the-yield-curve>
3. Board of Governors of the Federal Reserve System, *H.15 Selected Interest Rates*. Board of Governors of the Federal Reserve System, accessed 2026-11-03. <https://www.federalreserve.gov/releases/h15/default.htm>
4. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 10.4 Risks of Interest Rates and Default*. OpenStax, accessed 2026-11-03. <https://openstax.org/books/principles-finance-2e/pages/10-4-risks-of-interest-rates-and-default>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. U.S. Department of the Treasury. *Daily Treasury Par Yield Curve Rates*. U.S. Department of the Treasury. <https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve> (accessed 2026-12-19)
8. U.S. Department of the Treasury. *Daily Treasury Real Yield Curve Rates*. U.S. Department of the Treasury. <https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_real_yield_curve> (accessed 2026-12-19)
9. World Bank. *Barley yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.BLY.KG> (accessed 2026-12-19)
10. World Bank. *Cereal yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.CREL.KG> (accessed 2026-12-19)
11. World Bank. *Fonio yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.FNO.KG> (accessed 2026-12-19)
12. World Bank. *Millet yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.MLT.KG> (accessed 2026-12-19)
