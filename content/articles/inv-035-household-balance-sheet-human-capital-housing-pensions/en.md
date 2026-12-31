---
lang: en
title: 'The Household Balance Sheet: Human Capital, Housing and Pensions'
slug: household-balance-sheet-human-capital-housing-pensions
summary: >-
  A household is not just “how much money it has”; it also has future wages,
  housing, pensions and liabilities. Human capital resembles a bond, housing a
  local asset, pensions a long-horizon fund; putting them on one sheet shows
  whether risk is concentrated.
---


## Problem

Is a household with 1 million in financial assets “wealthy”? If 800k is owner-occupied housing, 200k is stock, and the future pension gap is 300k, the answer is not simple. The household balance sheet puts future income, housing, pensions, liabilities and liquidity together to see where risk is concentrated[1].

## Inputs

Household members’ ages, income stability, occupation, home value and mortgage, financial assets, pension entitlements, expected retirement spending, debt rates and maturities. Data can come from account statements, pension plan documents, social-security records and household surveys[2].

## Assumptions

First, human capital can be estimated as the present value of future income; second, home value correlates with the local economy; third, pension entitlements follow plan rules; fourth, liabilities are split by fixed or floating rates; fifth, the household goal is intertemporal consumption and security, not return maximisation alone[3].

## Steps

Step 1, list assets: financial assets, home equity, pension present value, human capital. Step 2, list liabilities: mortgage, consumer loans, other obligations. Step 3, compute net worth. Step 4, compute the pension funded ratio: \(Assets / PV(Liabilities)\). Step 5, check concentration: are housing, stocks and human capital correlated? Step 6, stress test: job loss, rate rises, home-price falls.

## Interpreting results

With pension assets 800 and present value of future spending 1000, the funded ratio is 80% and the gap 200. If the household holds high equity and works in the same industry, human capital and financial assets may move together. When housing is 80% of net worth, the household is more sensitive to local prices and rates.

## Failure conditions

First, income assumptions are too optimistic; second, pension rules change; third, housing is illiquid; fourth, debt rates float; fifth, household structure changes; sixth, medical and long-term-care costs are ignored.

## Reproduction

Recompute net worth and funded ratio with the same assumptions, reporting financial assets, housing, pensions and liabilities separately; run sensitivity on income, home prices and rates; check whether the result matches actual household cash flow.

## Reading and review

The household balance sheet most often omits future cash flows. A 35-year-old household with 800k of financial assets, a 2m home and a 300k mortgage looks like 2.5m of net worth; if the present value of future wages is 6m and the pension gap is 1m, the true risk budget is different. Wages behave like a long-duration bond, but job loss and industry downturns can make them co-move with equities; housing is a local, inflation-sensitive and illiquid asset; pensions are long-term claims with rule risk. To judge concentration, split the three by industry, region and rate sensitivity, then stress job loss, a 20% home-price fall and a two-point rate rise together rather than reading the account balance alone. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.

## Putting the model to work

This section does not repeat the definition. It turns "household balance sheet：human capital、Housing and elderly care" into a judgement sheet a colleague can audit. First, the household balance sheet is divided into three parts: human capital, housing and financial assets, and liabilities and pension obligations. The liquidity and duration of the three blocks are completely different.

1. **Fix the object and the convention.** First, the household balance sheet is divided into three parts: human capital, housing and financial assets, and liabilities and pension obligations. The liquidity and duration of the three blocks are completely different. Write the entity, period, unit and control group at the top; every later number must trace back to those four fields.
2. **Keep the middle of the chain.** Retesting income shocks: Unemployment, illness, and longevity all change the present value of human capital, and current wages alone cannot reflect risks. Do not keep only the final value; list each multiplier, haircut and timing separately and cite [5][6] here. List each multiplier, haircut and timing separately so the sensitive step is visible.
3. **Stress the assumptions.** Finally, do a liquidity stress test: put the necessary expenses, debt maturities and emergency cash in a table for the next 12 months and calculate the shortfall. Change at least one price, one time window and one institutional assumption, then record whether the conclusion flips.

## Data and institutional check

Before comparing "Human capital and income risk" with "Housing, liabilities and liquidity", check four things: whether units and denominators match; whether nominal and real, adjusted and unadjusted series have been reconciled; whether the sample is bound by one legal and accounting regime; and whether an independent source can reproduce the order of magnitude.

## Three counterexamples

1. **Counterexample 1.** Think of housing market value as readily liquidable savings: transaction costs, lending constraints and regional price shocks can discount paper wealth in times of need. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.
2. **Counterexample 2.** Only pension account balances are counted, not benefit commitments and funded ratios; it is determined that the gap in benefit-based plans may not be on personal bills. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.
3. **Counterexample 3.** Use average lifespan for retirement planning and ignore longevity risks, the tail of medical expenses and the erosion of fixed pensions by inflation. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.

All three point to the same thing: the model is a conditional statement, not an unconditional forecast. State the conditions and the reader knows when to use it and when to stop.

## Decision checklist

The checklist does not replace judgement, but it stops an abstract conclusion from being pasted into a different setting.

## Interfaces with other articles

- Read in conjunction with INV-017, it puts household asset allocation, diversification, and shared risks in the same framework.
- Read together with ECO-024 to understand that income distribution and wealth distribution are not the same table.
- Read alongside FIN-042 to understand how interest rate changes can hit home loans, pension discounts and bond portfolios simultaneously.

Write these interfaces into your notes. A module's knowledge points should cross-check one another, not each hold in isolation and contradict each other when read together.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-inv-035-1-title fig-inv-035-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-035-1-title">Building the household balance sheet</title>
    <desc id="fig-inv-035-1-desc">Human capital wages, Housing and assets net value, Pensions 80%. With pension assets 800 and PV spending 1000, the funded ratio is 80% and the gap 200. Units: funding units and percent; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">funded ratio=Assets/PV(Liabilities)</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Human capital</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">wages</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">future income</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">PV</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Housing and assets</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">net value</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">local</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">liquidity</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Pensions</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">80%</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">assets 800</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">spending 1000</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Household risk often concentrates in one factor</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">With pension assets 800 and PV spending 1000, the funded ratio is 80% and the gap 200. Units: funding units and percent; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Human capital wages, Housing and assets net value, Pensions 80%. With pension assets 800 and PV spending 1000, the funded ratio is 80% and the gap 200. Units: funding units and percent; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-035-2-title fig-inv-035-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-035-2-title">Pension-gap example</title>
    <desc id="fig-inv-035-2-desc">Pension-gap example. Assets: PV 800, Ratio 80%, Gap 200; Liabilities: PV 1000, Ratio 100%, Gap 0. Assets 800, liabilities PV 1000, gap 200; more saving or later retirement can close it. Units: funding units and percent; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">800/1000 = 80%; gap 200</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Assets</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">PV</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">800</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Ratio</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">80%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Gap</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">200</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Liabilities</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">PV</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1000</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Ratio</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">100%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Gap</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Assets 800, liabilities PV 1000, gap 200; more saving or later retirement can close it. Units: funding units and percent; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Pension-gap example. Assets: PV 800, Ratio 80%, Gap 200; Liabilities: PV 1000, Ratio 100%, Gap 0. Assets 800, liabilities PV 1000, gap 200; more saving or later retirement can close it. Units: funding units and percent; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-035-3-title fig-inv-035-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-035-3-title">Human capital versus financial assets</title>
    <desc id="fig-inv-035-3-desc">Human capital versus financial assets. Human capital: Liquidity low, Risk career/health, Horizon long term; Financial assets: Liquidity high, Risk market, Horizon adjustable. Human capital is illiquid and tied to career risk; financial assets diversify but fluctuate. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Human capital</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Liquidity</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">low</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Risk</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">career/health</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Horizon</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">long term</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Financial assets</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Liquidity</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">high</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Risk</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">market</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Horizon</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">adjustable</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Human capital is illiquid and tied to career risk; financial assets diversify but fluctuate. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Human capital versus financial assets. Human capital: Liquidity low, Risk career/health, Horizon long term; Financial assets: Liquidity high, Risk market, Horizon adjustable. Human capital is illiquid and tied to career risk; financial assets diversify but fluctuate. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-035-4-title fig-inv-035-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-035-4-title">6 conditions for household allocation</title>
    <desc id="fig-inv-035-4-desc">6 conditions for household allocation. Conservative income; Sustainable debt; Horizon match; Liquidity buffer; Controlled concentration; Insurance covered. If one of the 6 conditions fails, household allocation may chase return and ignore safety; applicability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check income, debt, horizon and liquidity</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Conservative income</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">job loss/pay cut</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Sustainable debt</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">rate rises</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Horizon match</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">retirement/education</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Liquidity buffer</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">emergency fund</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Controlled concentration</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">housing/sector</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Insurance covered</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">medical/long-term care</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If one of the 6 conditions fails, household allocation may chase return and ignore safety; applicability depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for household allocation. Conservative income; Sustainable debt; Horizon match; Liquidity buffer; Controlled concentration; Insurance covered. If one of the 6 conditions fails, household allocation may chase return and ignore safety; applicability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

## Reading checklist

A household balance sheet also needs a risk-bearer map: the correlation of spousal incomes, the industry of the home town, pension rules and care obligations all change true risk. Layer assets by controllability (liquid financial assets, illiquid home equity, non-tradable pension claims), then stress job loss, illness and long-term care together. Net worth alone is not a decision input.

## Further check

Before applying “The Household Balance Sheet: Human Capital, Housing and Pensions”, test the weakest link between “Human capital and income risk” and “Housing, liabilities and liquidity”. Write down the observable proxy, the direction of the causal link and the condition under which the link reverses. Then ask whether the data are measured at the same frequency and definition as the decision, and whether a cost or lag sits between the signal and the outcome. If the chain cannot be stated without hand-waving, the result is a description, not a usable claim. Run one counterexample and one stress case before extending the conclusion to another market, period or population.

<figure>
  <svg role="img" aria-labelledby="inv-035-en-fig5-title inv-035-en-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="inv-035-en-fig5-title">Sensitivity to parameter changes</title>
    <desc id="inv-035-en-fig5-desc">Four teaching scenarios for Human capital and income risk: base 100, higher haircut, higher cost and longer lag reduce the result to 74, 88 and 61. Numbers are teaching assumptions, not measurements.</desc>
    <rect x="14" y="10" width="432" height="30" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">One model, four assumptions</text>
    <line x1="40" y1="236" x2="430" y2="236" stroke="var(--border)"></line>
    <rect x="54" y="94" width="58" height="142" fill="var(--accent)" opacity="0.55"></rect>
    <text x="83" y="86" text-anchor="middle" font-size="10" fill="var(--text)">100</text>
    <text x="83" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Base</text>
    <rect x="152" y="131" width="58" height="105" fill="var(--accent)" opacity="0.65"></rect>
    <text x="181" y="123" text-anchor="middle" font-size="10" fill="var(--text)">74</text>
    <text x="181" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Haircut +10%</text>
    <rect x="250" y="111" width="58" height="125" fill="var(--accent)" opacity="0.75"></rect>
    <text x="279" y="103" text-anchor="middle" font-size="10" fill="var(--text)">88</text>
    <text x="279" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Cost +10%</text>
    <rect x="348" y="150" width="58" height="86" fill="var(--accent)" opacity="0.8500000000000001"></rect>
    <text x="377" y="142" text-anchor="middle" font-size="10" fill="var(--text)">61</text>
    <text x="377" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Lag +2q</text>
  </svg>
  <figcaption>Figure 5：Sensitivity to parameter changes。 Four scenarios share one teaching model; bar heights show direction and scale, not statistical estimates.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-035-en-fig6-title inv-035-en-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="inv-035-en-fig6-title">Usability matrix for the conclusion</title>
    <desc id="inv-035-en-fig6-desc">Four boundary conditions: Think of housing market value as readily liquidabl…; Only pension account balances are counted, not ben…; Use average lifespan for retirement planning and i…. Extrapolate only when most hold; otherwise downgrade to scenario analysis.</desc>
    <text x="230" y="40" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">Boundaries before conclusions</text>
    <rect x="24" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">Mostly holds</text>
    <foreignObject x="34" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Extend, record version</div></foreignObject>
    <rect x="238" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">One key gap</text>
    <foreignObject x="248" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Downgrade to scenario</div></foreignObject>
    <rect x="24" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">Definitions differ</text>
    <foreignObject x="34" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Recalculate first</div></foreignObject>
    <rect x="238" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">Mechanism reverses</text>
    <foreignObject x="248" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Conclusion unusable</div></foreignObject>
  </svg>
  <figcaption>Figure 6：Usability matrix for the conclusion。 The matrix is a decision tool, not a probability estimate; any cell in the right or bottom row sends you back to the data check.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-inv-035-dependency-ratio-7-en-t wbf-inv-035-dependency-ratio-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-inv-035-dependency-ratio-7-en-t">Age dependency ratio: five countries (1960–2025)</title>
<desc id="wbf-inv-035-dependency-ratio-7-en-d">World Bank age dependency ratio (non-working-age population as a share of the working-age population); complete annual observations for five countries from 1960 to 2025 (66 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,67.5 47.8,72.7 53.7,73.2 59.5,66.9 65.4,60.8 71.2,58.3 77.1,57.8 82.9,60.5 88.8,62.9 94.6,63.7 100.5,65.2 106.3,66.4 112.2,68.9 118.0,71.2 123.8,70.4 129.7,68.7 135.5,67.5 141.4,71.9 147.2,84.5 153.1,97.4 158.9,107.6 164.8,116.7 170.6,123.5 176.5,131.3 182.3,140.3 188.2,148.1 194.0,154.3 199.8,158.5 205.7,161.8 211.5,164.0 217.4,164.3 223.2,164.6 229.1,165.6 234.9,166.4 240.8,167.7 246.6,169.5 252.5,171.9 258.3,175.3 264.2,178.4 270.0,181.1 275.8,184.3 281.7,188.3 287.5,193.3 293.4,198.4 299.2,203.2 305.1,208.3 310.9,211.9 316.8,213.7 322.6,214.7 328.5,215.3 334.3,215.3 340.2,214.9 346.0,213.7 351.8,211.8 357.7,209.6 363.5,207.0 369.4,204.1 375.2,200.4 381.1,196.8 386.9,193.8 392.8,191.4 398.6,190.0 404.5,189.1 410.3,189.1 416.2,190.8 422.0,193.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,111.5 47.8,109.2 53.7,109.5 59.5,110.7 65.4,111.7 71.2,112.8 77.1,114.8 82.9,117.9 88.8,121.5 94.6,125.3 100.5,128.8 106.3,132.8 112.2,137.8 118.0,143.3 123.8,148.7 129.7,153.7 135.5,158.3 141.4,162.3 147.2,165.5 153.1,168.0 158.9,169.6 164.8,170.5 170.6,170.9 176.5,171.0 182.3,171.1 188.2,171.5 194.0,171.7 199.8,171.1 205.7,169.7 211.5,168.0 217.4,166.4 223.2,164.9 229.1,163.7 234.9,163.2 240.8,163.2 246.6,163.8 252.5,164.9 258.3,166.2 264.2,167.7 270.0,169.2 275.8,170.6 281.7,172.0 287.5,173.3 293.4,174.6 299.2,176.0 305.1,177.4 310.9,178.4 316.8,178.5 322.6,178.0 328.5,177.4 334.3,176.8 340.2,175.9 346.0,174.2 351.8,172.5 357.7,170.9 363.5,169.4 369.4,168.0 375.2,166.4 381.1,164.8 386.9,163.2 392.8,161.7 398.6,160.4 404.5,158.9 410.3,157.1 416.2,155.2 422.0,153.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,152.5 47.8,157.4 53.7,165.8 59.5,174.2 65.4,180.9 71.2,185.4 77.1,189.5 82.9,192.2 88.8,193.1 94.6,193.4 100.5,193.4 106.3,192.4 112.2,189.9 118.0,187.2 123.8,184.8 129.7,182.8 135.5,180.9 141.4,179.3 147.2,178.0 153.1,177.2 158.9,177.2 164.8,176.5 170.6,176.4 176.5,177.9 182.3,179.2 188.2,180.8 194.0,183.4 199.8,186.4 205.7,189.5 211.5,192.4 217.4,194.4 223.2,195.4 229.1,195.6 234.9,195.4 240.8,194.7 246.6,193.5 252.5,191.9 258.3,189.7 264.2,187.5 270.0,185.1 275.8,182.3 281.7,179.1 287.5,175.8 293.4,173.0 299.2,169.7 305.1,165.1 310.9,160.2 316.8,155.4 322.6,150.7 328.5,147.0 334.3,144.8 340.2,140.7 346.0,133.9 351.8,126.7 357.7,120.2 363.5,114.7 369.4,110.2 375.2,106.7 381.1,104.2 386.9,102.6 392.8,101.2 398.6,99.9 404.5,100.0 410.3,100.5 416.2,100.4 422.0,100.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,175.2 47.8,170.3 53.7,165.9 59.5,162.0 65.4,158.0 71.2,154.7 77.1,151.4 82.9,147.3 88.8,144.1 94.6,142.8 100.5,141.8 106.3,140.9 112.2,141.3 118.0,142.7 123.8,144.3 129.7,146.2 135.5,149.0 141.4,152.2 147.2,155.7 153.1,159.9 158.9,165.0 164.8,171.4 170.6,178.3 176.5,184.8 182.3,189.7 188.2,191.8 194.0,192.3 199.8,192.2 205.7,191.5 211.5,190.3 217.4,188.8 223.2,187.3 229.1,186.5 234.9,185.6 240.8,184.4 246.6,183.6 252.5,183.3 258.3,183.0 264.2,182.8 270.0,181.9 275.8,180.1 281.7,178.4 287.5,177.0 293.4,175.4 299.2,173.2 305.1,170.6 310.9,167.8 316.8,165.6 322.6,164.4 328.5,163.2 334.3,163.3 340.2,164.6 346.0,165.2 351.8,165.1 357.7,164.3 363.5,163.3 369.4,161.7 375.2,159.3 381.1,157.2 386.9,154.9 392.8,152.2 398.6,148.9 404.5,145.7 410.3,142.8 416.2,139.3 422.0,135.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,72.2 47.8,68.5 53.7,64.6 59.5,60.6 65.4,57.9 71.2,56.9 77.1,56.7 82.9,57.1 88.8,57.7 94.6,58.1 100.5,59.3 106.3,60.4 112.2,61.3 118.0,62.4 123.8,63.5 129.7,65.1 135.5,66.8 141.4,68.6 147.2,70.4 153.1,72.1 158.9,73.7 164.8,74.8 170.6,75.8 176.5,76.9 182.3,78.0 188.2,78.9 194.0,79.9 199.8,81.1 205.7,82.5 211.5,84.2 217.4,86.1 223.2,88.1 229.1,90.2 234.9,92.4 240.8,94.6 246.6,97.2 252.5,100.1 258.3,103.1 264.2,106.3 270.0,109.5 275.8,112.8 281.7,116.1 287.5,119.2 293.4,122.4 299.2,125.7 305.1,129.1 310.9,132.6 316.8,136.2 322.6,139.6 328.5,143.0 334.3,146.4 340.2,149.8 346.0,153.0 351.8,156.3 357.7,159.4 363.5,162.3 369.4,165.2 375.2,168.0 381.1,170.6 386.9,172.9 392.8,175.2 398.6,177.6 404.5,179.6 410.3,181.2 416.2,182.7 422.0,184.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">86.3 % of working-age population</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">33.6 % of working-age population</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 7: Age dependency ratio: five countries (1960–2025). Unit: % of working-age population; sample: 5 countries, complete annual series from 1960 to 2025, 66 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SP.POP.DPND), see source [12]; reproducible data table: docs/data-verification/wb-inv-035-dependency-ratio.csv.</figcaption>
</figure>

<!-- flagship-topup-2026-11-25 -->
## Evidence grades: who can check this claim

For "Human capital and income risk", the source can usually support what it is, who publishes it and how it is measured. It cannot automatically support "the same happens in another market". Pull out the third-layer sentences and the reader can see where the risk sits.

For replication, give one person the raw numbers and assumptions and ask them to reach the same order of magnitude. If they cannot, the article is missing a step, not the reader.

<!-- flagship-topup-2026-11-25 -->
## Timeline and actors: a traceable chain

<!-- flagship-topup-2026-11-25 -->
## Orders of magnitude: rule out arithmetic error first

Before the mechanism, run three checks. First, convert ratios into absolute amounts: 5% of 1,000 and 5% of a trillion are different objects. Second, convert annualised figures into period values: multiplying a quarterly number by four amplifies seasonality and one-offs. Third, convert nominal into real: high inflation can hide a real contraction behind nominal growth.

None of these needs a complex model, only paper and a calculator. They block the common failure of a plausible story with a wrong order of magnitude. Teaching numbers in the article are labelled assumptions; formal citation follows the date, unit and footnote of the source.

<!-- flagship-topup-2026-11-25 -->
## Compress the conclusion into three lines

Line one is the conclusion: one sentence with the entity, direction and condition. Line two is the condition: which assumption must hold. Line three is the counterevidence: what data would make you abandon it.

If the three lines cannot be written, the article is still wrapped in background, significance and implications rather than a testable judgement. Hand it to a reader who disagrees and ask them to attack only lines two and three; that is more useful than asking them to repeat the whole text.

This is the house style: checkable facts first, conditional judgement second, and the unknown left on the table rather than covered by a longer explanation.

<!-- flagship-topup-2026-11-25 -->
## Related

- Continue with: Retirement Decumulation and Sequence-of-Returns Risk: Moving from Accumulation to Spending (INV-088).
- Relationship to **INV-024 Household Wealth and Retirement Planning**:The parent article gives the module's overall frame; this article isolates “how human capital, housing and pensions jointly determine household risk” and turns it into a worked example and explicit conditions.
- Relationship to **INV-023 Behavioral Biases and an Investment Journal**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how human capital, housing and pensions jointly determine household risk”.
- Relationship to **INV-034 Behavioral Biases and Investment Discipline: Knowing Is Not Doing**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how human capital, housing and pensions jointly determine household risk”.

## Exercises

1. Gap question: pension assets 800, present value of future spending 1000. What is the funded ratio and the gap?
2. Concentration question: 80% of net worth is in the home and the job is in local real estate. Where is the risk?
3. Conditions question: list three failure conditions for household allocation and explain how each affects the conclusion.
4. Explain the causal chain between “Human capital and income risk” and “Housing, liabilities and liquidity” with the article's framework, and name one observable indicator.
5. In "The Household Balance Sheet: Human Capital, Housing and Pensions": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. In "The Household Balance Sheet: Human Capital, Housing and Pensions": List at least three boundary conditions and say which one is most often ignored.
7. In "The Household Balance Sheet: Human Capital, Housing and Pensions": Construct a counterexample in which the article's conclusion fails; state the conditions it needs.
8. In "The Household Balance Sheet: Human Capital, Housing and Pensions": If you could keep only one check, which would it be, and how does it prevent the worst error?
9. **Convention stress test.** Replace "Human capital and income risk" with another source's definition, list two differences and say whether the conclusion still holds.
10. **Counterfactual.** If Housing, liabilities and liquidity moved in the opposite direction, which intermediate quantity changes first and what happens to the conclusion?
11. In "The Household Balance Sheet: Human Capital, Housing and Pensions": **Data check.** Take one number, find its denominator and base period; if the source omits them, say how you would handle the gap.
12. In "The Household Balance Sheet: Human Capital, Housing and Pensions": **Writing exercise.** Explain the conclusion to a non-specialist in three sentences, with one condition and one counterexample.
13. **Transfer.** Apply the mechanism of "Human capital and income risk" from "The Household Balance Sheet: Human Capital, Housing and Pensions" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
14. **Source check.** Return to source [1], Planning for retirement, and locate one checkable fact about "Human capital and income risk" used in "The Household Balance Sheet: Human Capital, Housing and Pensions". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
15. **Source check (advanced).** In "The Household Balance Sheet: Human Capital, Housing and Pensions", which claim does registered core source [1] ("Planning for retirement") support? State the claim and give two checks for the source's currency and definition.
16. **Cross-article synthesis (advanced).** The Related section notes: Relationship to INV-024 Household Wealth and Retirement Planning:The parent article gives the module's overall frame; this article isolates “how human capital, housing and pensions jointly determine household risk” and…. Using the core concepts of "The Household Balance Sheet: Human Capital, Housing and Pensions", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**15.** Reference answer: source [1] is Consumer Financial Protection Bureau, "Planning for retirement" (https://www.consumerfinance.gov/consumer-tools/retirement/, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**16.** Reference answer: Relationship to INV-024 Household Wealth and Retirement Planning:The parent article gives the module's overall frame; this article isolates “how human capital, housing and pensions jointly determine household risk” and turns it into a work…. In light of the article's core idea: A household is not just “how much money it has”; it also has future wages, housing, pensions and liabilities.  Also state the boundary or counterexample: A household is not just “how much money it has”; it also has future wages, housing, pensions and liabilities.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-035-01"></div>

<div data-photo="PH-INV-035-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Consumer Financial Protection Bureau | Used to check the public concept, institutional or historical background for “the household balance sheet”; numerical examples are teaching assumptions, not statistics. |
| [2] U.S. Securities and Exchange Commission | Used to check the public concept, institutional or historical background for “the household balance sheet”; numerical examples are teaching assumptions, not statistics. |
| [3] Board of Governors of the Federal Reserve System | Used to check the public concept, institutional or historical background for “the household balance sheet”; numerical examples are teaching assumptions, not statistics. |
| [4] OpenStax | Used to check the public definition or institutional background for “Human capital and income risk” and “Housing, liabilities and liquidity”; all worked numbers remain teaching assumptions. |
| [5] FINRA | Background check for "Human capital and income risk"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [6] SEC | Background check for "Human capital and income risk"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [7] World Bank | The World Bank World Development Indicators series “Firms using banks to finance working capital (% of firms)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Persons aged 30 to 44 years with adequate housing (% of persons aged 30 to 44 years with disability i.e. at least a lot of functional difficulty)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Persons aged 45 to 64 years with adequate housing (% of persons aged 45 to 64 years with disability i.e. at least a lot of functional difficulty)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Persons aged 65 or older with adequate housing (% of persons aged 65 or older with disability i.e. at least a lot of functional difficulty)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Persons with adequate housing (% of persons with disability i.e. at least a lot of functional difficulty)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show the dependency burden on the working-age population; the ratio is demographic, while actual household balance sheets depend on assets, liabilities and intergenerational transfers. |

## Sources

1. Consumer Financial Protection Bureau, *Planning for retirement*, Consumer Financial Protection Bureau. https://www.consumerfinance.gov/consumer-tools/retirement/
2. U.S. Securities and Exchange Commission, *Beginners' Guide to Asset Allocation, Diversification, and Rebalancing*, U.S. Securities and Exchange Commission. https://www.sec.gov/about/reports-publications/investorpubsassetallocationhtm
3. Board of Governors of the Federal Reserve System, *Survey of Consumer Finances (SCF)*, Board of Governors of the Federal Reserve System. https://www.federalreserve.gov/econres/scfindex.htm
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. FINRA. *For Investors*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Firms using banks to finance working capital (% of firms) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.BKWC.ZS> (accessed 2026-12-19)
8. World Bank. *Persons aged 30 to 44 years with adequate housing (% of persons aged 30 to 44 years with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_3044> (accessed 2026-12-19)
9. World Bank. *Persons aged 45 to 64 years with adequate housing (% of persons aged 45 to 64 years with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_4564> (accessed 2026-12-19)
10. World Bank. *Persons aged 65 or older with adequate housing (% of persons aged 65 or older with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_65up> (accessed 2026-12-19)
11. World Bank. *Persons with adequate housing (% of persons with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_all> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator SP.POP.DPND: Age dependency ratio (% of working-age population)*. World Bank. <https://data.worldbank.org/indicator/SP.POP.DPND> (accessed 2026-12-21)
