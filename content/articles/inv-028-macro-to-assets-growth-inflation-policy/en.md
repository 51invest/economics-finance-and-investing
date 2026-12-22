---
lang: en
title: 'From Macro to Assets: Pricing Growth, Inflation and Policy'
slug: macro-to-assets-growth-inflation-policy
summary: >-
  Macro research is not forecasting one GDP number; it links growth, inflation,
  policy rates and risk premia into an asset-pricing chain. Real rates, earnings
  expectations and discount rates move separately, and asset prices rearrange;
  the same macro data mean different things for different assets.
---

## Problem

Given a set of macro data, how do we judge what it means for equities, bonds and cash separately? A common error is to read “good growth” as “stocks up” or “high inflation” as “bonds down”. This article splits macro variables into three channels: earnings, discount rates and risk premia, then discusses their weights across assets[1].

## Inputs

Four inputs are needed: nominal growth (or the output gap), inflation (CPI or PPI), policy and long-end yields, and risk premia or credit spreads. Data must carry frequency, seasonal adjustment and revision history; the first macro release and the final revision can differ a lot, and revised data must not be passed off as real-time information[2].

## Assumptions

First, asset prices react to expected changes, not realised data; second, growth and inflation shocks can be identified separately; third, policy-rate changes transmit through the yield curve and discount rates; fourth, risk premia are not constant and move with uncertainty and liquidity. If these assumptions fail, the macro-to-asset mapping distorts[3].

## Steps

Step 1, decompose the real rate: \(r \approx i - \pi\). Step 2, classify the shock: demand expansion, supply contraction or policy shift. Step 3, map to earnings expectations: growth helps earnings, but higher costs can offset. Step 4, map to discount rates: higher rates depress long-duration valuations. Step 5, map to risk premia: uncertainty widens credit spreads and equity risk premia. Step 6, compare asset duration and cash-flow stability.

## Interpreting results

The same “rate cut” is bullish for bonds through a lower discount rate, possibly bearish for banks through net-interest margin compression, and more bullish for long-duration growth stocks. Ask: is the change real or inflation expectations? Level or curve shape? Temporary shock or rule change? Only after splitting channels can direction and size be judged.

## Failure conditions

First, data revisions or definition changes; second, growth and inflation co-move too closely to separate; third, policy is replaced by administrative controls or quantity tools; fourth, risk premia are driven by a liquidity crisis; fifth, asset cash flows are insensitive to macro; sixth, the market has already priced it. Under these conditions, single-variable macro signals are unreliable.

## Reproduction

Use one dataset to compute real rates, earnings growth and credit spreads separately, then regress the three asset returns on the channels; check signs, lags and out-of-sample stability. Record data versions and release dates; do not use only final revisions.

## Reading and review

Before macro data reach asset prices, separate a change in real rates from a change in inflation expectations. A higher nominal rate can come from either; the first compresses all long-duration assets, the second affects stocks and bonds differently. Then split earnings from risk premia: growth beats expectations help revenue, but costs may keep margins flat; higher uncertainty widens credit spreads and equity risk premia. Only after separating the three channels can one explain why the same data move different assets in opposite directions. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures

<figure>
  <svg role="img" aria-labelledby="fig-inv-028-1-title fig-inv-028-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-028-1-title">The macro-to-asset transmission chain</title>
    <desc id="fig-inv-028-1-desc">Growth shock earnings, Inflation shock discount rate, Risk premia valuation. With nominal 5% and inflation 3%, the real rate is about 2%; with inflation 1%, it is about 4%. Units: percent; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">r≈i-π；5%-3%=2%</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Growth shock</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">earnings</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">revenue</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">expectations</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Inflation shock</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">discount rate</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">real rate</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">policy</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Risk premia</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">valuation</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">uncertainty</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">spreads</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">One data point, three channels</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">With nominal 5% and inflation 3%, the real rate is about 2%; with inflation 1%, it is about 4%. Units: percent; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Growth shock earnings, Inflation shock discount rate, Risk premia valuation. With nominal 5% and inflation 3%, the real rate is about 2%; with inflation 1%, it is about 4%. Units: percent; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-028-2-title fig-inv-028-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-028-2-title">Real rate and expected return</title>
    <desc id="fig-inv-028-2-desc">Real rate and expected return. Real rate: Risk-free 5%, Inflation 3%, Result 2%; Equity expected: Risk-free 2%, Inflation 4% premium, Result 6.8%. With risk-free 2%, beta 1.2 and equity risk premium 4%, CAPM expected return is about 6.8%. Units: percent; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">r=5%-3%=2%；E[R]=2%+1.2×4%=6.8%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Real rate</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Risk-free</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">5%</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Inflation</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">3%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Result</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Equity expected</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Risk-free</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2%</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Inflation</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">4% premium</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Result</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.8%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">With risk-free 2%, beta 1.2 and equity risk premium 4%, CAPM expected return is about 6.8%. Units: percent; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Real rate and expected return. Real rate: Risk-free 5%, Inflation 3%, Result 2%; Equity expected: Risk-free 2%, Inflation 4% premium, Result 6.8%. With risk-free 2%, beta 1.2 and equity risk premium 4%, CAPM expected return is about 6.8%. Units: percent; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-028-3-title fig-inv-028-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-028-3-title">Equity versus bond rate sensitivity</title>
    <desc id="fig-inv-028-3-desc">Equity versus bond rate sensitivity. Equities: Duration long, Cash flow growth, Inflation pass-through; Bonds: Duration fixed, Cash flow coupon, Inflation purchasing power eroded. Equity cash flows can adjust to inflation; bond coupons are fixed; their sensitivity to real rates differs. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Equities</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Duration</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">long</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Cash flow</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">growth</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Inflation</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">pass-through</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Bonds</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Duration</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">fixed</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Cash flow</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">coupon</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Inflation</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">purchasing power eroded</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Equity cash flows can adjust to inflation; bond coupons are fixed; their sensitivity to real rates differs. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Equity versus bond rate sensitivity. Equities: Duration long, Cash flow growth, Inflation pass-through; Bonds: Duration fixed, Cash flow coupon, Inflation purchasing power eroded. Equity cash flows can adjust to inflation; bond coupons are fixed; their sensitivity to real rates differs. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-028-4-title fig-inv-028-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-028-4-title">6 conditions for macro-to-asset analysis</title>
    <desc id="fig-inv-028-4-desc">6 conditions for macro-to-asset analysis. Consistent data; Separable shocks; Policy transmits; Measurable premia; Not already priced; Cash flows sensitive. If one of the 6 conditions fails, the macro signal may become noise; usability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check data, shock and pricing</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Consistent data</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">frequency and adjustment</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Separable shocks</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">growth/inflation</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Policy transmits</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">rates to discount</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Measurable premia</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">spreads and volatility</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Not already priced</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">expectation gap</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Cash flows sensitive</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">earnings elasticity</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If one of the 6 conditions fails, the macro signal may become noise; usability depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for macro-to-asset analysis. Consistent data; Separable shocks; Policy transmits; Measurable premia; Not already priced; Cash flows sensitive. If one of the 6 conditions fails, the macro signal may become noise; usability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="snap-inv-028-us-inflation-policy-5-en-t snap-inv-028-us-inflation-policy-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="snap-inv-028-us-inflation-policy-5-en-t">U.S. inflation and the effective federal funds rate (2024–2026)</title>
<desc id="snap-inv-028-us-inflation-policy-5-en-d">Monthly U.S. CPI inflation and the monthly average effective federal funds rate, aligned on common months with missing months excluded.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,174.3 54.3,171.1 66.5,154.0 78.8,160.3 91.0,165.0 103.3,180.6 115.5,184.6 127.8,203.8 140.1,208.5 152.3,200.3 164.6,192.3 176.8,185.0 189.1,179.1 201.4,188.5 213.6,211.1 225.9,215.3 238.1,213.0 250.4,196.5 262.6,194.6 274.9,183.5 287.2,178.5 299.4,193.0 311.7,196.1 323.9,211.4 336.2,209.9 348.5,165.6 360.7,136.5 373.0,113.5 385.2,151.2 397.5,160.0 409.7,158.3 422.0,140.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,56.7 54.3,56.7 66.5,56.7 78.8,56.7 91.0,56.7 103.3,56.7 115.5,56.7 127.8,56.7 140.1,67.2 152.3,83.0 164.6,92.6 176.8,101.1 189.1,109.2 201.4,109.2 213.6,109.2 225.9,109.2 238.1,109.2 250.4,109.2 262.6,109.2 274.9,109.2 287.2,114.7 299.4,133.1 311.7,140.7 323.9,145.5 336.2,145.5 348.5,145.5 360.7,145.5 373.0,146.1 385.2,146.3 397.5,146.1 409.7,146.0 422.0,139.8"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">5.6 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">2.1 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2024-01</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026-09</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">US CPI inflation</text>
<text x="158" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">Effective federal funds rate</text>
</svg>
  <figcaption>Figure 5: U.S. inflation and the effective federal funds rate (2024–2026). Unit: %; sample: 32 monthly observations from 2024-01 to 2026-09 after excluding months without source values; Source: BIS long CPI statistics and the Federal Reserve Bank of New York EFFR, see source [12] [13]; reproducible data table: data/snapshots/2026-10-30/us-inflation-policy-rate.json.</figcaption>
</figure>

## Reading checklist

A practical warning: the same macro print can move assets in opposite directions because the channels have different weights. Before trading the headline, write the expected path for real rates, earnings and risk premia separately, then ask which channel dominates the asset’s duration. If you cannot name the channel, the signal is not yet an investment case.

## Further check

Before applying “From Macro to Assets: Pricing Growth, Inflation and Policy”, test the weakest link between “Decomposing growth and inflation” and “Real rates and discount rates”. Write down the observable proxy, the direction of the causal link and the condition under which the link reverses. Then ask whether the data are measured at the same frequency and definition as the decision, and whether a cost or lag sits between the signal and the outcome. If the chain cannot be stated without hand-waving, the result is a description, not a usable claim. Run one counterexample and one stress case before extending the conclusion to another market, period or population.


### Decision sheet: Decomposing growth and inflation, Real rates and discount rates and Cross-asset transmission and risk premia on one table

This portfolio sheet starts with constraints, not views. For “From Macro to Assets: Pricing Growth, Inflation and Policy”, ask what the liabilities, horizon, tax base and tradable universe are, and in which account and horizon “Decomposing growth and inflation” and “Real rates and discount rates” are compared. This is a method article: write the inputs, steps and failure conditions in full.

First, the scope of Decomposing growth and inflation: total return or price return, before or after tax, local currency or foreign currency? “treating correlation as causation” usually puts returns from different accounts and horizons into one table. Align currency, fees and rebalancing frequency before ranking.

Next, the relationship between Real rates and discount rates and Cross-asset transmission and risk premia: how much risk budget, correlation, liquidity and trading cost change, and which portfolio line absorbs the effect. If a link is only an assumption, mark it; do not present it as a realised fact.

INV-028: Then, the worked example: copy the currency, fees, rebalancing frequency and original values into one table and recompute, then change one parameter to see whether the result flips. If the result holds only under one assumption, put that assumption in the header; a conclusion that flips with the assumption is a scenario, not an allocation rule.

INV-028: Finally, the refutation: if correlation rises, liquidity falls or after-tax return is eaten by fees, does the advantage of Decomposing growth and inflation survive? Write the switch condition into the sheet, so you know when to trim, switch or do nothing.

INV-028: Bring liabilities and horizon back. Long liabilities with short-duration assets, or floating liabilities with fixed income, can make an “average return” fail at the wrong moment. The sheet needs a cash-flow maturity ladder, not only expected return and volatility.

INV-028: If only one line can survive, keep the rebalancing rule for Cross-asset transmission and risk premia: which signal triggers, how often to check, and the trading-cost cap. Compress the rest, but not this line; it decides whether the allocation can be executed consistently.

INV-028: This sheet is not a one-off exercise. Whenever a new number appears, return to the Decomposing growth and inflation or Cross-asset transmission and risk premia cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

INV-028: When archiving the sheet for “From Macro to Assets: Pricing Growth, Inflation and Policy”, write the Decomposing growth and inflation and Cross-asset transmission and risk premia headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

INV-028: How to use the source: see the full citation at the end of the article. It supports the method or scope, not an investment recommendation. Cite author, title, year and access date in full, and do not treat a historical example as future return.

## Boundary case: Growth 4%, inflation 3%, policy rate 2%: a negative real rate

With a 2% nominal policy rate and 3% inflation, the real rate is about -1%. If growth is 4% and earnings expectations rise 5%, but risk premium pushes the discount rate up one point, asset prices can move in opposite directions. If inflation rises to 5% and the policy rate to 4%, the real rate is still -1%, but the nominal discount rate is higher and long-duration assets face more valuation pressure. If growth falls to 1% and earnings expectations are cut 3%, numerator and denominator worsen together.

The conclusion reverses depending on whether the shock is supply or demand: demand expansion lifts earnings, while supply contraction lowers earnings and raises inflation, so the same “growth plus inflation” mix has opposite asset implications. The boundary is that macro-to-asset mapping is not single-variable. Real rates, earnings expectations and risk premium are three separate chains that must be combined.

All numbers are teaching assumptions, not macro forecasts.

## Related

- Relationship to **INV-006 Macro Scenario Analysis**:The parent article gives the module's overall frame; this article isolates “how growth, inflation and policy rates enter asset prices separately” and turns it into a worked example and explicit conditions.
- Relationship to **INV-007 Industry Competition and Business Models**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how growth, inflation and policy rates enter asset prices separately”.
- Relationship to **INV-025 Investment Strategies**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how growth, inflation and policy rates enter asset prices separately”.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Rate question: nominal rate 5%, inflation 3%. What is the real rate? If inflation falls to 1%, how does the real rate change?
2. Channel question: growth beats expectations but inflation also beats. What might that mean for stocks and bonds? Write by channel.
3. Conditions question: list three failure conditions for macro-to-asset analysis and explain how each changes the conclusion.
4. Explain the causal chain between “Decomposing growth and inflation” and “Real rates and discount rates” with the article's framework, and name one observable indicator.
5. In "From Macro to Assets: Pricing Growth, Inflation and Policy": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. In "From Macro to Assets: Pricing Growth, Inflation and Policy": List at least three boundary conditions and say which one is most often ignored.
7. In "From Macro to Assets: Pricing Growth, Inflation and Policy": Construct a counterexample in which the article's conclusion fails; state the conditions it needs.
8. In "From Macro to Assets: Pricing Growth, Inflation and Policy": If you could keep only one check, which would it be, and how does it prevent the worst error?
9. **Three-sentence explanation.** Explain the central conclusion of "From Macro to Assets: Pricing Growth, Inflation and Policy" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
10. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Decomposing growth and inflation".
11. **Source check (advanced).** In "From Macro to Assets: Pricing Growth, Inflation and Policy", which claim does registered core source [1] ("2026 Stress Test Scenarios") support? State the claim and give two checks for the source's currency and definition.
12. **Cross-article synthesis (advanced).** The Related section notes: Relationship to INV-006 Macro Scenario Analysis:The parent article gives the module's overall frame; this article isolates “how growth, inflation and policy rates enter asset prices separately” and turns it into a worke…. Using the core concepts of "From Macro to Assets: Pricing Growth, Inflation and Policy", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**11.** Reference answer: source [1] is Board of Governors of the Federal Reserve System, "2026 Stress Test Scenarios" (https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**12.** Reference answer: Relationship to INV-006 Macro Scenario Analysis:The parent article gives the module's overall frame; this article isolates “how growth, inflation and policy rates enter asset prices separately” and turns it into a worked example and explic…. In light of the article's core idea: Macro research is not forecasting one GDP number; it links growth, inflation, policy rates and risk premia into an asset-pricing chain.  Also state the boundary or counterexample: Macro research is not forecasting one GDP number; it links growth, inflation, policy rates and risk premia into an asset-pricing chain.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-028-01"></div>

<div data-photo="PH-INV-028-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | Used to check the public concept, institutional or historical background for “macro-to-asset transmission”; numerical examples are teaching assumptions, not statistics. |
| [2] International Monetary Fund | Used to check the public concept, institutional or historical background for “macro-to-asset transmission”; numerical examples are teaching assumptions, not statistics. |
| [3] OpenStax | Used to check the public concept, institutional or historical background for “macro-to-asset transmission”; numerical examples are teaching assumptions, not statistics. |
| [4] OpenStax | Used to check the public definition or institutional background for “Decomposing growth and inflation” and “Real rates and discount rates”; all worked numbers remain teaching assumptions. |
| [5] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Expense (% of GDP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Manufacturing, value added (annual % growth)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Services, value added (annual % growth)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Adjusted net national income (annual % growth)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “GDP growth (annual %)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] Bank for International Settlements | Used to check the monthly U.S. CPI inflation measure and months; shown alongside the policy rate without making forecasts. |
| [13] Federal Reserve Bank of New York | Used to check the monthly average effective federal funds rate; it is a market rate, not the target range. |

## Sources

1. Board of Governors of the Federal Reserve System, *2026 Stress Test Scenarios*, Board of Governors of the Federal Reserve System. https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm
2. International Monetary Fund, *World Economic Outlook (WEO) Database: Assumptions and Data Conventions*, International Monetary Fund. https://www.imf.org/en/Publications/WEO/weo-database/assumptions-and-data-conventions
3. OpenStax, *Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth*, OpenStax. https://openstax.org/books/principles-finance-2e/pages/18-5-forecasting-cash-flow-and-assessing-the-value-of-growth
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/> (accessed 2026-11-25)
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
7. World Bank. *Expense (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.TOTL.GD.ZS> (accessed 2026-12-19)
8. World Bank. *Manufacturing, value added (annual % growth) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NV.IND.MANF.KD.ZG> (accessed 2026-12-19)
9. World Bank. *Services, value added (annual % growth) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NV.SRV.TOTL.KD.ZG> (accessed 2026-12-19)
10. World Bank. *Adjusted net national income (annual % growth) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.NNTY.KD.ZG> (accessed 2026-12-19)
11. World Bank. *GDP growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.MKTP.KD.ZG> (accessed 2026-12-19)
12. Bank for International Settlements. *Consumer price indices (CPIs) — BIS statistics*. Bank for International Settlements. <https://www.bis.org/statistics/cpi.htm> (accessed 2026-10-30)
13. Federal Reserve Bank of New York. *Effective federal funds rate (EFFR)*. Federal Reserve Bank of New York. <https://markets.newyorkfed.org/api/rates/unsecured/effr/search.json> (accessed 2026-10-30)
