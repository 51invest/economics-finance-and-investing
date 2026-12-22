---
lang: en
title: Real Returns and Purchasing Power
slug: real-returns-and-purchasing-power
summary: >-
  Convert net nominal return into real return with the Fisher relation, and put
  fees, taxes and inflation in one calculation chain; all example numbers are
  hypothetical.
---


## Problem and output

Nominal return grows the account balance; real return grows what you can buy. The general nominal-versus-real distinction is defined in the main article Nominal and Real Values (ECO-012) and is not restated here; this article applies it to investment returns. The question it answers is: given a nominal return, inflation, fees and taxes, how do you calculate the change in purchasing power, and what can the result not tell you? The output is a set of reproducible formulas, one example and a list of limitations.

## Inputs and data requirements

- nominal return and compounding frequency
- inflation: a price index for the same period and economy, stating whether it is year-over-year, an annual average or cumulative
- fees: charged on assets, transactions or returns
- tax rate, tax base and payment timing
- holding period
- data source and index definition

Nominal return, inflation and fees must cover the same period. The definition of a price index, its base period and the year-on-year, annual-average or cumulative conventions belong to the main article Price Indices and Inflation (ECO-013) and are not repeated here; this article keeps only one conclusion from it: a price index is built on an average consumption basket [3], not on any individual’s.

## Assumptions

The example assumes a starting amount of 100,000 yuan (CNY), a one-year holding period, an 8.0% gross nominal return, a 0.5% annual fee charged on the pre-fee ending assets (108,000 yuan), 20% tax on the nominal gain, and 3.0% inflation; it ignores extra tax on inflation adjustments, deferred accounts and local taxes. Amounts below are in yuan. The return, inflation, tax and fee figures are all teaching assumptions, not data published by any product or any country; actual tax and fee rules vary by jurisdiction and account. The Fisher relation uses expected inflation [1]; an ex post calculation uses realized inflation.

## Steps

1. Pre-fee ending value: `100,000 × 1.08 = 108,000` yuan.
2. Deduct the fee: `108,000 × 0.5% = 540`; the after-fee value is 107,460 yuan.
3. Taxable nominal gain: `107,460 - 100,000 = 7,460` yuan; tax `7,460 × 20% = 1,492` yuan; after-tax value 105,968 yuan.
4. Net nominal return: `105,968 / 100,000 - 1 = 5.968%`.
5. Exact Fisher relation: `(1 + r_net) = (1 + r_real)(1 + π)`, so `r_real = (1 + r_net) / (1 + π) - 1`. The identity, the approximation `r_real ≈ r_net - π` and the cross term the approximation drops are defined in the main article Interest-Rate Types and Conventions (FIN-012); this article uses those results rather than redefining them. Here `1.05968 / 1.03 - 1 = 2.88%` [1].
6. Check with the approximation: `5.968%-3.0% = 2.97%`, about 0.09 percentage point above the exact value.
7. Purchasing power: `105,968 / 1.03 = 102,881.55` yuan in today’s money.
8. Tax as a share of the real gain: the real gain is `102,881.55 - 100,000 = 2,881.55` yuan, so `1,492 / 2,881.55 = 51.8%`. The nominal tax rate is only 20%, but this denominator is the after-fee, after-tax increase in purchasing power; the same tax is 20.0% of the pre-tax nominal gain of 7,460 yuan and 25.0% of the after-tax nominal gain of 5,968 yuan, so the denominator has to be named.

Without fees and taxes, `1.08 / 1.03 - 1 = 4.85%`; the approximation is 5.0%, an overstatement of about 0.15 percentage point. Fees, taxes and inflation together reduce an 8.0% gross nominal return to a 2.88% real return.

For multiple years with constant inflation, a future nominal amount V_t is worth `V_t / (1 + π)^t` in today’s purchasing power. The general deflation-by-index formula (`nominal value ÷ (index ÷ 100)`) is set out in the main article Nominal and Real Values (ECO-012); when the index base period is the same as the period you convert back to, the index ratio equals the product of the `(1 + π)` terms, so the two formulas give the same result. At 3.0% inflation, 100,000 yuan today needs `100,000 × 1.03^10 = 134,391.64` yuan in 10 years to preserve purchasing power; if only 100,000 yuan remains after 10 years, it is worth `100,000 / 1.03^10 = 74,409.39` yuan in today’s money.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-003-chain-title fig-inv-003-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-003-chain-title">INV-003: three-stage chain</title>
    <desc id="fig-inv-003-chain-desc">End value: Principal times gross return; Net nominal: The nominal return actually received; Purchasing power: Divide by the price index</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">End value</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Principal times gross return</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Net nominal</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">The nominal return actually received</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Purchasing power</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Divide by the price index</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in INV-003 — End value → Net nominal → Purchasing power. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting the result

Real return answers how much purchasing power grew; nominal return answers how much the account balance grew. When taxes are levied on nominal gains, tax paid as a share of the real gain can exceed the nominal tax rate; with high inflation, an investor can earn a nominal gain and still lose purchasing power. The order of fees and taxes in the calculation matters and must be stated. U.S. TIPS adjust principal by CPI and pay interest on the adjusted principal [2], but taxes, index definition and holding period still change the final purchasing power.

The calculation also has limits: it measures purchasing power in terms of the index you chose, not your own cost of living. The gap between an average basket and individual consumption, along with substitution, index weights and coverage, is treated in the main article Price Indices and Inflation (ECO-013) and is not developed here.

## Failure conditions

- subtracting inflation from nominal return before deducting fees and taxes
- using CPI or HICP as a personal basket without explaining the difference
- treating an annual inflation rate as cumulative inflation
- using the approximation with high inflation or high returns
- ignoring that the tax base is the nominal gain, or ignoring payment timing
- comparing nominal returns across currencies or horizons
- treating historical real returns as a guarantee

## Verification and reproduction

1. Recalculate the example with the exact formula and record approximation error.
2. Shift inflation by 1 percentage point and check the direction and size of the result.
3. Vary the tax rate, fee basis and holding period in a sensitivity analysis.
4. Check the index definition, base period and source; confirm the applicable tax rules.
5. Keep formulas, inputs and dates so another person can reproduce the result.

## Purchasing-power statement: nominal, inflation, fees and tax

Start with a 6% nominal return, 2.5% inflation, a 1% fee and a 20% nominal tax rate. The Fisher real return is 1.06÷1.025−1=3.41%. After the fee and tax, net nominal is about 6%×0.8−1%=3.8%, and the after-tax real return is about 1.038÷1.025−1=1.27%.

Change inflation to 4%. With the same 6% nominal return and 1% fee, the after-fee real return is about 0.96%, and after tax about -0.19%. The account still shows a 6% gain while purchasing power falls. Nominal and real returns cannot share one comparison table without labels.

The statement needs four lines: nominal, inflation, fees and tax, each with its convention and horizon. Whether the tax base is indexed and whether fees are charged on assets or returns changes the last line. When nominal returns are low, asset-based fees drag more.

Refutation: if the tax base is indexed to inflation and fees are charged on real returns, the after-tax real return is higher than the example. If nominal returns rise but inflation and fees rise too, real returns need not improve. The residual risk is that a personal consumption basket differs from CPI.

CPI is not every household's consumption basket. Rents, education, medical care and imported goods carry different weights, so personal inflation can be above or below CPI. The 3.41% computed from CPI is one convention, not a direct measure of your purchasing power. Record the basket difference.

Horizons must also match. A one-year real return and a ten-year real return are not directly comparable: the first is hit by short-run inflation, the second by compounding and accumulated tax. Put horizon, fees, tax and inflation on one sheet before deciding whether a positive real return holds.

## Boundary case: With 6% nominal, 4% inflation and a 1% fee, what real return remains?

At a 6% nominal return and 2.5% inflation, the Fisher real return is 1.06 ÷ 1.025 - 1 = 3.41%. After a 1% fee and a 20% tax on the nominal return, net nominal is about 6% × 0.8 − 1% = 3.8%, and the after-tax real return is about 1.038 ÷ 1.025 − 1 = 1.27%. If inflation rises to 4%, the same 6% nominal return and 1% fee leave about 0.96% real before tax and about -0.19% after tax. The account still shows a 6% gain, but purchasing power barely rises.

The conclusion reverses when tax is levied on real rather than nominal returns: with an inflation-indexed tax base, the after-tax real return is higher; if fees are charged on assets, they drag more when nominal returns are low. The boundary is that real return is a purchasing-power measure, not an account balance. Comparing nominal returns across inflation regimes treats inflation as return.

All numbers are teaching assumptions, not investment performance.

## Related

- Required prerequisite: Return, Risk and Cost Trade-offs (INV-002).
- Related reading: The Time Value of Money (FIN-009), Data Units and Statistical Definitions (RES-001), Diversification and Common Risk (INV-017), Price Indices and Inflation (ECO-013).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Real Returns and Purchasing Power: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Real Returns and Purchasing Power — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Real Returns and Purchasing Power: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Convert net</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">nominal return…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Convert net</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nominal return</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">into real</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return with the</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Fisher relation…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Verification and reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Verification and</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">reproduction: 1.…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Verification</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and reproduction</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">: 1.</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">nominal return</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">and compounding…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nominal return</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and compounding</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">frequency</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">inflation: a</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">price index for…</text>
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
  <figcaption>Figure 2: Real Returns and Purchasing Power — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Real Returns and Purchasing Power: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Real Returns and Purchasing Power: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">subtracting inflation from</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nominal return before</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">deducting fees and taxes</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">using CPI or HICP as a…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal return grows the</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">account balance; real</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return grows what you can</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">buy.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Real Returns and Purchasing Power — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Real Returns and Purchasing Power: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Real Returns and Purchasing Power: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Convert net nominal</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return into real…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">subtracting inflation</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> from nominal return…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Nominal return grows the</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">account balance; real return…</text>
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
  <figcaption>Figure 4: Real Returns and Purchasing Power — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-inv-003-title p7-inv-003-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-inv-003-title">Real return on a 6% nominal gain under inflation and tax</title>
    <desc id="p7-inv-003-desc">Fisher real return, after-fee-and-tax return and after-tax real return at 4% inflation; teaching assumptions.</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">% real return</text>
    <line x1="191.1" y1="44" x2="191.1" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">Fisher real</text>
      <rect x="191.1" y="60" width="198.9" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">3.41</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">After fee/tax</text>
      <rect x="191.1" y="114" width="74.1" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="273.2" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">1.27</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">4% inflation</text>
      <rect x="180.0" y="168" width="11.1" height="24" rx="4" fill="var(--danger, #b3261e)"></rect>
      <text x="199.1" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">-0.19</text>
    </g>
    <text x="191.1" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>Figure 5: real return on a 6% nominal gain under inflation and tax. 3.41%, 1.27% and -0.19%; teaching example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-inv-003-cpi-inflation-6-en-t wbf-inv-003-cpi-inflation-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-inv-003-cpi-inflation-6-en-t">Consumer price inflation: five countries (1987–2024)</title>
<desc id="wbf-inv-003-cpi-inflation-6-en-d">World Bank annual consumer price inflation; complete annual observations for five countries from 1987 to 2024 (38 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,184.0 52.3,181.4 62.5,176.8 72.8,173.3 83.1,180.5 93.4,187.9 103.6,188.4 113.9,190.5 124.2,189.3 134.4,188.5 144.7,192.2 155.0,197.0 165.2,193.1 175.5,185.8 185.8,189.2 196.1,196.8 206.3,192.6 216.6,190.1 226.9,185.7 237.1,186.7 247.4,189.0 257.7,182.9 267.9,208.8 278.2,196.5 288.5,187.1 298.8,193.9 309.0,197.6 319.3,196.6 329.6,205.9 339.8,198.8 350.1,193.5 360.4,191.5 370.6,195.4 380.9,199.0 391.2,177.6 401.5,157.2 411.7,181.2 422.0,188.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,161.9 52.3,90.4 62.5,93.8 72.8,187.8 83.1,184.7 93.4,167.4 103.6,116.3 113.9,56.7 124.2,102.8 134.4,155.3 144.7,189.4 155.0,211.4 165.2,215.3 175.5,204.5 185.8,202.2 196.1,211.2 206.3,199.7 216.6,183.0 226.9,195.7 237.1,196.4 247.4,176.9 257.7,170.0 267.9,211.1 278.2,187.0 288.5,172.3 298.8,190.5 309.0,190.4 319.3,194.8 329.6,197.8 339.8,194.3 350.1,196.8 360.4,193.8 370.6,188.7 380.9,191.7 391.2,200.6 401.5,194.4 411.7,205.2 422.0,205.3"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,205.1 52.3,198.8 62.5,189.5 72.8,190.0 83.1,181.6 93.4,175.4 103.6,179.0 113.9,190.0 124.2,196.1 134.4,197.7 144.7,194.7 155.0,201.0 165.2,203.0 175.5,197.7 185.8,194.4 196.1,197.9 206.3,200.3 216.6,196.3 226.9,197.1 237.1,196.9 247.4,192.4 257.7,190.4 267.9,204.7 278.2,199.8 288.5,193.8 298.8,194.2 309.0,197.3 319.3,201.0 329.6,203.5 339.8,203.6 350.1,197.3 360.4,195.9 370.6,197.7 380.9,205.8 391.2,187.7 401.5,164.2 411.7,169.9 422.0,192.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,205.9 52.3,202.5 62.5,192.6 72.8,187.6 83.1,186.5 93.4,195.8 103.6,199.0 113.9,202.3 124.2,207.4 134.4,205.8 144.7,195.8 155.0,202.6 165.2,208.8 175.5,210.8 185.8,211.2 196.1,212.4 206.3,208.2 216.6,206.7 226.9,208.4 237.1,205.1 247.4,206.3 257.7,198.1 267.9,215.0 278.2,211.1 288.5,208.3 298.8,206.9 309.0,204.6 319.3,189.6 329.6,201.7 339.8,207.4 350.1,203.7 360.4,200.5 370.6,203.7 380.9,206.8 391.2,208.1 401.5,191.2 411.7,186.4 422.0,189.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,181.0 52.3,181.0 62.5,171.0 72.8,156.8 83.1,160.5 93.4,178.3 103.6,190.8 113.9,192.9 124.2,190.0 134.4,189.0 144.7,193.0 155.0,195.4 165.2,195.8 175.5,199.3 185.8,197.2 196.1,197.2 206.3,198.1 216.6,198.1 226.9,193.7 237.1,191.5 247.4,191.9 257.7,184.9 267.9,194.5 278.2,191.2 288.5,182.8 298.8,190.7 309.0,192.5 319.3,197.7 329.6,204.4 339.8,200.4 350.1,190.8 360.4,192.5 370.6,195.9 380.9,200.5 391.2,191.1 401.5,157.7 411.7,164.6 422.0,186.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">26.3 % per year</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-3.5 % per year</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1987</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">United States</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">China</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Germany</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Japan</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">United Kingdom</text>
</svg>
  <figcaption>Figure 6: Consumer price inflation: five countries (1987–2024). Unit: % per year; sample: 5 countries, complete annual series from 1987 to 2024, 38 annual observations (United States, China, Germany, Japan, United Kingdom); Source: World Bank Open Data (FP.CPI.TOTL.ZG), see source [12]; reproducible data table: docs/data-verification/wb-inv-003-cpi-inflation.csv.</figcaption>
</figure>



## Exercises

1. **Fisher relation.** Nominal return 6.0%, inflation 2.0%. What are the approximate and exact real returns?
2. **Purchasing power.** You hold 100,000 yuan today and inflation runs at 3.0% for 10 years. How much is needed to preserve purchasing power? If only 100,000 yuan remains, what is it worth in today’s money?
3. **Tax and inflation.** Nominal return 5.0%, inflation 4.0%, tax rate 25%. What is the after-tax real return, and why can it be negative?
4. In 100 words, state the core metric in "Real Returns and Purchasing Power", including its denominator and unit.
5. Write "real return" and "purchasing power" as observable variables and name the time gap between them.
6. Find one rule change in "inflation" and explain how it changes sample coverage.
7. In "Real Returns and Purchasing Power": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Real Returns and Purchasing Power": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Real Returns and Purchasing Power": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Concept check.** Explain "real return" in no more than three sentences and give a small case where it does not apply.
11. **Mechanism chain.** Write the transmission from "real return" to "purchasing power" in three steps and name the step most dependent on an unstated assumption.
12. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "real return" really supports the sentence, and one checks whether a counterfactual is falsifiable.
13. **Source comparison.** Compare source [1], Principles of Finance 2e, 7.4 Applications of TVM in Finance, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
14. **Source check (advanced).** In "Real Returns and Purchasing Power", which claim does registered core source [1] ("Principles of Finance 2e, 7.4 Applications of TVM in Finance") support? State the claim and give two checks for the source's currency and definition.
15. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Return, Risk and Cost Trade-offs (INV-002). Using the core concepts of "Real Returns and Purchasing Power", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Approximate `6.0%-2.0% = 4.0%`; exact `1.06 / 1.02 - 1 = 3.92%`.

**2.** `100,000 × 1.03^10 = 134,391.64` yuan; 100,000 yuan is worth `100,000 / 1.03^10 = 74,409.39` yuan in today’s money.

**3.** After-tax nominal return `5.0% × (1-25%) = 3.75%`; exact real return `1.0375 / 1.04 - 1 = -0.24%`. Tax is levied on the nominal gain while inflation exceeds the after-tax nominal return, so purchasing power falls.

**14.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 7.4 Applications of TVM in Finance" (https://openstax.org/books/principles-finance-2e/pages/7-4-applications-of-tvm-in-finance, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**15.** Reference answer: Required prerequisite: Return, Risk and Cost Trade-offs (INV-002). In light of the article's core idea: Convert net nominal return into real return with the Fisher relation, and put fees, taxes and inflation in one calculation chain; all example numbers are hypothetical. Also state the boundary or counterexample: Convert net nominal return into real return with the Fisher relation, and put fees, taxes and inflation in one calculation chain; all example numbers are hypothetical. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-003-01"></div>

<div data-photo="PH-INV-003-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | The nominal rate is stated and unadjusted, while the real rate is adjusted for inflation; the Fisher relation is 1+i=(1+R)(1+h), e.g., 6% real and 2% expected inflation imply 8.12% nominal. |
| [2] U.S. Department of the Treasury | TIPS principal is adjusted by CPI, interest is paid on the adjusted principal, and at maturity the adjusted principal is paid but not less than the original principal. |
| [3] European Central Bank | The HICP collects prices for a basket of goods and services under a common methodology to measure consumer price inflation in the euro area. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Customs and other import duties (% of tax revenue)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Taxes on exports (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Taxes on goods and services (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Taxes on goods and services (% of revenue)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Other taxes (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show the inflation environment behind real-return calculations; subtracting CPI inflation from nominal returns approximates the Fisher relation, and long-run real returns also depend on taxes, fees and compounding. |

## Sources

1. Julie Dahlquist; Rainford Knight. “Principles of Finance 2e, 7.4 Applications of TVM in Finance.” OpenStax. <https://openstax.org/books/principles-finance-2e/pages/7-4-applications-of-tvm-in-finance> (accessed 2026-10-30)
2. U.S. Department of the Treasury, Bureau of the Fiscal Service. “Treasury Inflation-Protected Securities (TIPS).” <https://www.treasurydirect.gov/marketable-securities/tips/> (accessed 2026-10-30)
3. European Central Bank. “Measuring inflation and consumer prices.” <https://www.ecb.europa.eu/stats/macroeconomic_and_sectoral/hicp/html/index.en.html> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *Customs and other import duties (% of tax revenue) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.IMPT.ZS> (accessed 2026-12-19)
8. World Bank. *Taxes on exports (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.EXPT.CN> (accessed 2026-12-19)
9. World Bank. *Taxes on goods and services (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.GSRV.CN> (accessed 2026-12-19)
10. World Bank. *Taxes on goods and services (% of revenue) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.GSRV.RV.ZS> (accessed 2026-12-19)
11. World Bank. *Other taxes (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.OTHR.CN> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator FP.CPI.TOTL.ZG: Inflation, consumer prices (annual %)*. World Bank. <https://data.worldbank.org/indicator/FP.CPI.TOTL.ZG> (accessed 2026-12-21)
