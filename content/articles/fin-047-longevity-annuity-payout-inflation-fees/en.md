---
lang: en
title: 'Longevity Risk and Annuities: Converting Savings into Lifetime Income'
slug: longevity-annuity-payout-inflation-fees
summary: >-
  The point of an annuity is not high return but converting uncertain lifespan
  into certain income. It pools mortality risk across survivors but shifts
  inflation, fee and counterparty risk to the policyholder.
---


## Definition and intuition

**Longevity risk** is the risk that a person outlives their savings. An **annuity** exchanges a principal for lifetime or fixed-term income from an insurer; **annuitisation** is the process of converting savings into an annuity.

The core mechanism is **mortality pooling**: long-lived people receive longer, short-lived people shorter, and the insurer spreads risk across survivors. For an individual, an annuity turns 'I may live to 95 with too little money' into 'a fixed income until death'.

Annuities are not free: fixed annuities do not hedge inflation, variable annuities carry market risk, indexed annuities have caps and participation rates, and all have fees and counterparty risk. Buying an annuity is buying insurance, not high yield[1][2].

## Formal expression and worked example

Suppose a 60-year-old pays 1 million yuan, the assumed rate is 3%, life expectancy is 25 years and fees are ignored. Using the annuity present-value formula, `PMT = PV × r / [1 − (1+r)^(−n)]`, the annual payout is `100×0.03/[1−1.03^(−25)] ≈ 57,000 yuan`.

With a 1% fee, the payout falls to about 54,000; with 2% inflation adjustment, the first-year payout is lower (about 43,000) but rises each year. If the person lives to 95, a fixed annuity pays about 2.0 million in total; if only to 75, about 860,000.

The value of the annuity is insurance against living long, not arithmetic at average life expectancy; judging it by average lifespan ignores tail risk. All numbers are teaching assumptions.

## Three trade-offs

**Trade-off 1: fixed versus inflation-adjusted.** Fixed annuities pay more upfront but lose purchasing power; inflation-adjusted annuities pay less upfront but preserve purchasing power.

**Trade-off 2: lifetime versus fixed term.** Lifetime annuities insure longevity but leave less inheritance; fixed-term annuities preserve inheritance potential but do not insure longevity.

**Trade-off 3: fees and counterparty.** Annuity fees include administration, mortality charges, rider fees and surrender charges; insurer insolvency is backstopped by guarantee associations or regulation, but with limits.

Choose an annuity based on the cash-flow gap, other income (social security, rent) and risk tolerance, not headline yield[3][4].

## Figures

<figure>
<svg role="img" aria-labelledby="fig-longevity-annuity-payout-inflation-fees-1-title fig-longevity-annuity-payout-inflation-fees-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-longevity-annuity-payout-inflation-fees-1-title">Converting savings into lifetime income</title>
<desc id="fig-longevity-annuity-payout-inflation-fees-1-desc">Four steps: principal, annuitisation, lifetime income, longevity risk.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Annuitisation transmission chain</text>
<text x="24" y="54" font-size="11" text-anchor="start">Principal, annuitisation, lifetime</text>
<text x="24" y="68" font-size="11" text-anchor="start"> income and longevity risk.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Principal</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">1m</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Annuitise</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">Purchase</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Lifetime income</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">57k/yr</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Longevity risk</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">Transferred</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: converting savings into lifetime income; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-longevity-annuity-payout-inflation-fees-2-title fig-longevity-annuity-payout-inflation-fees-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-longevity-annuity-payout-inflation-fees-2-title">Fixed, fee-loaded and inflation-adjusted</title>
<desc id="fig-longevity-annuity-payout-inflation-fees-2-desc">Compare annual payouts across three designs.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Three annuity payouts</text>
<text x="24" y="54" font-size="11" text-anchor="start">Fixed 57k; with 1% fee 54k; 2% inf</text>
<text x="24" y="68" font-size="11" text-anchor="start">lation-adjusted first year 43k.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">Fixed</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">57k</text>
<text x="20" y="145" font-size="12">With fee</text>
<rect x="178" y="126" width="341.0526315789474" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">54k</text>
<text x="20" y="193" font-size="12">Inflation-adj</text>
<rect x="178" y="174" width="271.57894736842104" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">43k</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: 10k yuan/year.</text>
</g>
</svg>
<figcaption>Figure 2: fixed, fee-loaded and inflation-adjusted; teaching assumptions.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-longevity-annuity-payout-inflation-fees-3-title fig-longevity-annuity-payout-inflation-fees-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-longevity-annuity-payout-inflation-fees-3-title">Two-dimensional matrix of retirement adequacy</title>
<desc id="fig-longevity-annuity-payout-inflation-fees-3-desc">Axes: lifespan and savings; quadrants map to gap, adequate, inheritance and basic.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four retirement states by lifespan and</text>
<text x="24" y="49" font-size="16" text-anchor="start">savings</text>
<text x="24" y="54" font-size="11" text-anchor="start">Long life with ample savings is sa</text>
<text x="24" y="68" font-size="11" text-anchor="start">fest; long life with low savings c</text>
<text x="24" y="82" font-size="11" text-anchor="start">alls for annuities or delayed reti</text>
<text x="24" y="96" font-size="11" text-anchor="start">rement.</text>
<text x="40" y="68" font-size="11">Long life</text>
<text x="40" y="286" font-size="11">Short life</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Low savings</text>
<text x="500" y="314" font-size="11" text-anchor="middle">High savings</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Gap</text>
<text x="108" y="130" font-size="11" text-anchor="start">Long life, low savings</text>
<text x="108" y="170" font-size="11" font-weight="700">Annuity/delay</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Adequate</text>
<text x="350" y="130" font-size="11" text-anchor="start">Long life, high savings</text>
<text x="350" y="170" font-size="11" font-weight="700">Solid</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Inheritance</text>
<text x="108" y="244" font-size="11" text-anchor="start">Short life, high savings</text>
<text x="108" y="284" font-size="11" font-weight="700">Transferable</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Basic</text>
<text x="350" y="244" font-size="11" text-anchor="start">Short life, low savings</text>
<text x="350" y="284" font-size="11" font-weight="700">Social security</text>
</g>
</svg>
<figcaption>Figure 3: two-dimensional matrix of retirement adequacy; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links principal, annuitisation, lifetime income and longevity risk. Figure 2 compares fixed, inflation-adjusted and fee-loaded payouts. Figure 3 uses lifespan and savings axes to mark four retirement states. All numbers are teaching assumptions.

## Conditions, boundaries and common mistakes

**Boundary 1: an annuity is not an investment substitute.** Its core is insurance and cash flow, not capital growth; treating it as a high-yield product disappoints.

**Boundary 2: mortality improvement raises cost.** Longer lifespans raise annuity cost and insurers reprice; today's quote does not guarantee tomorrow's price.

**Boundary 3: tax and inheritance rules.** Annuity income may be taxed as ordinary income and inheritance planning is constrained; integrate tax and estate planning.

**Mistake 1: annuities are always a bad deal.** For people with high longevity probability and a large cash-flow gap, annuities provide insurance value; for short life expectancy and high inheritance needs, they may not fit.

**Mistake 2: variable annuities are just funds.** Variable annuities include insurance features, fees and riders; risk and return differ from direct fund ownership.

## Deeper note: payout math and sensitivity of annuities

**Annuity payout starts from a pool plus mortality.** Take 65-year-olds buying an immediate annuity with 100,000; at a 3% annuity factor the annual payout is about 3,000, at 5% about 5,000. A higher payout rate means higher assumed mortality, higher rates, lower fees, or more risk borne by the insurer. There is no free lunch.

**Money's worth** is the core comparison: the present value of expected payouts divided by the premium. If the present value is only 85% of the premium, 15% is consumed by fees, profit and adverse selection; near 100% is better for long-lived buyers. The calculation needs mortality tables, a discount rate and fee assumptions, and different assumptions give different answers.

**Inflation adjustment** cuts the initial payout sharply. A fully indexed annuity typically starts 25-35% below a level annuity because the insurer reserves for inflation. If inflation runs above assumptions, the level annuity's purchasing power falls fast; if below, the indexed annuity looks expensive. The choice depends on other inflation hedges.

**Fee sensitivity**: raising the management fee from 0.5% to 1.5% can consume more than 10% of present value over a 20-year payout; front-end sales loads, surrender charges and contract fees also count. Compare the payout rate after all fees, not the headline gross rate.

**Longevity pooling** is the annuity's biggest advantage over personal savings. Individuals do not know how long they will live; the pool redistributes from short-lived to long-lived participants, creating a mortality credit. But payouts depend heavily on the pool's age structure and adverse selection.

**Deferred annuities** are another design: no income at 65, starting at 80 or 85, can pay much more because the insurer pays only survivors. They work as longevity insurance, not as a replacement for all retirement income.

**Compared with drawdown**: drawdown faces sequence and longevity risk and may run out; annuities provide lifetime income but are illiquid and leave little estate value. A common approach is social security plus partial annuity coverage of essential spending plus a portfolio for discretionary spending, rather than full annuitisation.

**Insurer risk**: annuities are long-dated liabilities and insurers must match duration and rates; inadequate reserves or investment losses can affect payouts. Check solvency regulation, state guarantee funds and contract terms.

**Finally**, an annuity is not a single arithmetic 'is it worth it' question but an insurance decision: trading liquidity for lifetime protection. Calculate the essential-spending gap, compare payout rates, inflation protection and fees, then decide on partial annuitisation.

## Decision checklist: how much and which type

**First calculate the essential-spending gap**: add stable income such as social security, pensions and rent, subtract basic living, medical and care costs; only a positive gap calls for an annuity. A negative gap means an annuity is not essential.

**Then cover in two layers**: the first layer uses immediate or deferred annuities for spending that must happen regardless; the second uses a portfolio for travel, gifts and discretionary items. Do not annuitise all savings or you lose liquidity for medical and unexpected costs.

**Compare three designs**: level annuities pay more but leave inflation risk with the buyer; indexed annuities start lower but preserve purchasing power; deferred annuities concentrate payouts at advanced ages and work as longevity insurance. They can be combined, not chosen one-or-the-other.

**Watch four numbers**: payout rate after all fees, money's worth, insurer solvency, and the contract's inflation and survivor terms. A high payout may mean low fees or aggressive assumptions; low money's worth means heavy fees or adverse selection.

**Stress test**: living to 95, 4% inflation, rising fees and an insurer downgrade; check income adequacy under each. If the gap remains large, buy more or defer; if there is surplus, buy less and keep liquidity.

**Boundary**: annuities solve longevity risk, not inflation risk, medical risk or insurer credit risk; they are not an estate-planning tool. Define the goal before choosing the product.

## Annuity allocation checklist

Before deciding how much annuity, which type and when to buy, check five things:

1. **Is the payout nominal or inflation-linked?** Nominal income loses purchasing power in inflation; inflation-linked cover costs more but matches longevity spending better.
2. **Are fees front-loaded or annual?** Commissions, management charges and surrender penalties materially change effective yield; put all fees on one basis.
3. **Who bears longevity risk?** The insurer takes individual longevity risk, but insolvency, regulatory guarantees and reinsurance still need checking.
4. **Can you bear the liquidity loss?** Annuities are usually irreversible; keep emergency and medical reserves rather than annuitising all savings.
5. **How do tax brackets and drawdown order interact?** Deferred tax, RMDs, Social Security and annuity timing change lifetime tax; model cash flow before tax rates.

The advantage is converting uncertain longevity into budgetable income; the cost is lost flexibility and some inheritance. The allocation depends on the spending gap, asset base and risk tolerance, not a single yield comparison.

## What would change the conclusion

Annuity conclusions depend on longevity, fees and inflation:

1. **Persistent high inflation.** If nominal payouts lose purchasing power quickly, inflation-linked or partial allocation is worth more.
2. **Higher-than-expected fees.** If commissions and charges erode yield, the break-even age rises.
3. **Insurer credit risk.** If capital is thin or guarantees are limited, the credit discount on the promise must be priced.
4. **Liquidity needs rise.** If medical or care spending surprises, over-annuitisation limits response capacity.

**Practical implication:** the annuity share should follow the spending gap, longevity risk and liquidity buffer; comparing annuities as yield products ignores their insurance value.

**Data note:** compare annuities with the same mortality table and fee basis; insurers use different mortality assumptions.

<figure>
  <svg role="img" aria-labelledby="fin-047-en-fig4-title fin-047-en-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-047-en-fig4-title">Boundary check card</title>
    <desc id="fin-047-en-fig4-desc">Four conditions check Longevity risk, Annuitisation, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting.</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">At least three of four before extrapolating</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Longevity risk</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Annuitisation</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Consistent definitions</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Enough time window</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Boundary check card。 Four conditions check Longevity risk, Annuitisation, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting. Teaching decision diagram.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-047-life-expectancy-5-en-t wbf-fin-047-life-expectancy-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-047-life-expectancy-5-en-t">Life expectancy at birth: five countries (1960–2024)</title>
<desc id="wbf-fin-047-life-expectancy-5-en-d">World Bank life expectancy at birth in years; complete annual observations for five countries from 1960 to 2024 (65 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 47.9,194.4 53.9,160.9 59.8,158.7 65.8,156.6 71.7,154.6 77.6,152.5 83.6,150.2 89.5,147.8 95.4,145.3 101.4,142.7 107.3,139.9 113.3,137.3 119.2,134.4 125.1,132.1 131.1,129.9 137.0,129.1 142.9,125.2 148.9,123.2 154.8,121.4 160.8,119.7 166.7,118.0 172.6,116.6 178.6,115.1 184.5,113.8 190.4,112.6 196.4,111.5 202.3,110.3 208.3,109.3 214.2,108.3 220.1,107.6 226.1,106.2 232.0,104.8 237.9,103.4 243.9,102.4 249.8,100.7 255.8,99.3 261.7,98.0 267.6,96.9 273.6,95.8 279.5,94.8 285.4,93.6 291.4,92.4 297.3,91.4 303.3,90.3 309.2,89.2 315.1,88.2 321.1,87.0 327.0,86.9 332.9,85.4 338.9,84.3 344.8,83.6 350.8,82.6 356.7,81.8 362.6,81.0 368.6,80.2 374.5,79.5 380.4,79.4 386.4,77.9 392.3,77.2 398.3,77.0 404.2,76.7 410.1,76.4 416.1,77.2 422.0,77.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,102.6 47.9,101.0 53.9,101.5 59.8,102.1 65.8,101.3 71.7,101.2 77.6,101.2 83.6,100.1 89.5,102.0 95.4,100.3 101.4,99.3 107.3,98.4 113.3,98.3 119.2,97.6 125.1,95.8 131.1,93.8 137.0,93.0 142.9,91.8 148.9,91.4 154.8,90.0 160.8,90.7 166.7,89.4 172.6,88.3 178.6,88.0 184.5,87.7 190.4,87.7 196.4,87.5 202.3,87.1 208.3,87.1 214.2,86.3 220.1,85.7 226.1,85.2 232.0,84.4 237.9,85.0 243.9,84.4 249.8,84.4 255.8,83.2 261.7,81.9 267.6,81.4 273.6,81.4 279.5,81.3 285.4,80.6 291.4,80.3 297.3,80.0 303.3,78.6 309.2,78.6 315.1,78.0 321.1,77.1 327.0,76.9 332.9,75.8 338.9,75.4 344.8,75.0 350.8,74.7 356.7,74.7 362.6,74.4 368.6,74.9 374.5,75.4 380.4,75.4 386.4,75.1 392.3,74.6 398.3,80.2 404.2,82.2 410.1,78.8 416.1,75.8 422.0,74.3"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,109.0 47.9,107.0 53.9,106.1 59.8,102.7 65.8,101.2 71.7,101.0 77.6,99.0 83.6,97.3 89.5,96.9 95.4,96.1 101.4,95.9 107.3,93.1 113.3,92.1 119.2,91.6 125.1,90.5 131.1,88.7 137.0,87.3 142.9,85.5 148.9,84.5 154.8,82.9 160.8,83.3 166.7,82.0 172.6,80.5 178.6,80.4 184.5,79.2 190.4,78.4 196.4,77.0 202.3,75.7 208.3,76.0 214.2,74.7 220.1,74.4 226.1,73.8 232.0,73.7 237.9,73.0 243.9,71.8 249.8,72.3 255.8,70.2 261.7,69.5 267.6,69.3 273.6,69.4 279.5,67.5 285.4,66.4 291.4,65.6 297.3,65.4 303.3,64.5 309.2,64.8 315.1,63.6 321.1,63.1 327.0,62.8 332.9,61.7 338.9,62.0 344.8,62.8 350.8,61.2 356.7,60.5 362.6,59.7 368.6,59.1 374.5,58.5 380.4,58.1 386.4,57.8 392.3,57.3 398.3,56.7 404.2,57.0 410.1,58.4 416.1,58.3 422.0,58.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,104.8 47.9,103.0 53.9,102.5 59.8,102.1 65.8,100.5 71.7,100.6 77.6,100.2 83.6,99.6 89.5,100.7 95.4,101.1 101.4,100.5 107.3,99.7 113.3,99.0 119.2,98.4 125.1,97.4 131.1,97.9 137.0,96.5 142.9,94.7 148.9,94.7 154.8,93.7 160.8,93.2 166.7,92.4 172.6,91.5 178.6,90.6 184.5,89.2 190.4,88.9 196.4,88.2 202.3,86.9 208.3,86.3 214.2,85.7 220.1,86.1 226.1,85.3 232.0,83.8 237.9,83.6 243.9,82.4 249.8,81.9 255.8,81.2 261.7,79.9 267.6,78.7 273.6,77.9 279.5,77.3 285.4,76.0 291.4,76.3 297.3,75.9 303.3,74.9 309.2,74.1 315.1,73.5 321.1,72.3 327.0,71.6 332.9,71.3 338.9,70.9 344.8,69.5 350.8,69.2 356.7,69.3 362.6,67.5 368.6,68.8 374.5,67.8 380.4,67.8 386.4,68.1 392.3,66.8 398.3,67.6 404.2,68.4 410.1,68.9 416.1,67.6 422.0,68.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,177.5 47.9,176.8 53.9,175.9 59.8,174.9 65.8,174.0 71.7,177.7 77.6,176.6 83.6,175.7 89.5,170.3 95.4,169.3 101.4,168.3 107.3,167.3 113.3,166.3 119.2,165.0 125.1,163.1 131.1,161.5 137.0,159.8 142.9,158.2 148.9,156.4 154.8,154.5 160.8,152.7 166.7,150.9 172.6,149.2 178.6,147.5 184.5,145.9 190.4,144.3 196.4,142.7 202.3,141.3 208.3,139.9 214.2,138.5 220.1,137.2 226.1,135.9 232.0,134.6 237.9,133.4 243.9,132.1 249.8,130.9 255.8,129.7 261.7,128.4 267.6,127.1 273.6,125.8 279.5,124.3 285.4,123.1 291.4,121.5 297.3,120.2 303.3,119.0 309.2,117.5 315.1,116.2 321.1,114.9 327.0,113.5 332.9,112.1 338.9,110.7 344.8,109.2 350.8,107.8 356.7,106.5 362.6,105.2 368.6,103.9 374.5,102.8 380.4,101.6 386.4,100.6 392.3,99.5 398.3,101.4 404.2,110.3 410.1,96.6 416.1,95.6 422.0,94.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">88.7 years</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">29.3 years</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: Life expectancy at birth: five countries (1960–2024). Unit: years; sample: 5 countries, complete annual series from 1960 to 2024, 65 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SP.DYN.LE00.IN), see source [12]; reproducible data table: docs/data-verification/wb-fin-047-life-expectancy.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-047-life-expectancy-female-6-en-t wbf-fin-047-life-expectancy-female-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-047-life-expectancy-female-6-en-t">Female life expectancy at birth: five countries (1960–2024)</title>
<desc id="wbf-fin-047-life-expectancy-female-6-en-d">World Bank female life expectancy at birth in years; complete annual observations for five countries from 1960 to 2024 (65 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 47.9,194.2 53.9,160.3 59.8,158.3 65.8,156.3 71.7,154.2 77.6,152.4 83.6,150.4 89.5,148.2 95.4,145.9 101.4,143.5 107.3,141.0 113.3,138.4 119.2,135.4 125.1,132.8 131.1,130.5 137.0,130.0 142.9,125.8 148.9,123.9 154.8,122.0 160.8,120.3 166.7,118.6 172.6,117.1 178.6,115.6 184.5,114.3 190.4,113.1 196.4,111.9 202.3,110.6 208.3,109.5 214.2,108.6 220.1,108.2 226.1,106.7 232.0,105.4 237.9,103.8 243.9,102.6 249.8,100.8 255.8,99.4 261.7,98.2 267.6,97.1 273.6,96.2 279.5,95.2 285.4,94.0 291.4,92.9 297.3,91.8 303.3,90.7 309.2,89.5 315.1,88.5 321.1,87.5 327.0,87.3 332.9,85.7 338.9,84.8 344.8,83.9 350.8,82.9 356.7,82.2 362.6,81.3 368.6,80.5 374.5,79.7 380.4,79.0 386.4,78.1 392.3,77.6 398.3,76.8 404.2,77.1 410.1,76.4 416.1,77.0 422.0,76.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,100.5 47.9,99.0 53.9,99.3 59.8,99.6 65.8,98.7 71.7,98.4 77.6,98.1 83.6,96.9 89.5,97.5 95.4,96.6 101.4,95.7 107.3,94.8 113.3,94.5 119.2,93.9 125.1,92.1 131.1,90.0 137.0,89.4 142.9,88.2 148.9,87.9 154.8,86.4 160.8,87.6 166.7,86.4 172.6,85.5 178.6,85.5 184.5,85.2 190.4,85.2 196.4,85.2 202.3,84.9 208.3,84.9 214.2,84.3 220.1,83.4 226.1,83.1 232.0,82.5 237.9,83.4 243.9,82.8 249.8,83.1 255.8,82.5 261.7,81.6 267.6,81.3 273.6,81.6 279.5,81.9 285.4,81.3 291.4,81.0 297.3,80.7 303.3,79.5 309.2,79.5 315.1,78.9 321.1,78.0 327.0,78.0 332.9,77.1 338.9,76.8 344.8,76.5 350.8,76.2 356.7,76.2 362.6,75.9 368.6,76.2 374.5,76.5 380.4,76.5 386.4,76.2 392.3,75.6 398.3,80.1 404.2,81.9 410.1,79.2 416.1,76.5 422.0,75.6"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,109.3 47.9,107.5 53.9,106.4 59.8,102.8 65.8,101.2 71.7,101.1 77.6,99.0 83.6,97.4 89.5,96.9 95.4,95.8 101.4,95.9 107.3,93.1 113.3,92.0 119.2,91.8 125.1,90.9 131.1,89.2 137.0,87.8 142.9,86.0 148.9,84.8 154.8,83.2 160.8,83.6 166.7,82.4 172.6,80.8 178.6,80.5 184.5,79.3 190.4,78.4 196.4,77.0 202.3,75.7 208.3,75.9 214.2,74.5 220.1,74.1 226.1,73.5 232.0,73.2 237.9,72.3 243.9,70.9 249.8,71.3 255.8,69.1 261.7,68.4 267.6,67.8 273.6,67.9 279.5,66.0 285.4,65.0 291.4,64.1 297.3,63.8 303.3,63.1 309.2,63.3 315.1,62.4 321.1,61.9 327.0,61.7 332.9,60.5 338.9,60.9 344.8,62.1 350.8,60.6 356.7,60.0 362.6,59.3 368.6,58.9 374.5,58.4 380.4,58.0 386.4,57.9 392.3,57.5 398.3,56.7 404.2,57.1 410.1,58.6 416.1,58.4 422.0,58.4"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,104.6 47.9,102.7 53.9,102.1 59.8,101.7 65.8,99.8 71.7,100.0 77.6,99.5 83.6,98.7 89.5,99.8 95.4,99.9 101.4,99.2 107.3,98.5 113.3,97.5 119.2,96.8 125.1,96.1 131.1,96.3 137.0,95.0 142.9,93.0 148.9,92.9 154.8,91.9 160.8,91.4 166.7,90.8 172.6,89.9 178.6,89.0 184.5,87.8 190.4,87.4 196.4,86.9 202.3,85.5 208.3,85.0 214.2,84.4 220.1,84.6 226.1,83.7 232.0,82.2 237.9,82.2 243.9,81.0 249.8,80.7 255.8,80.1 261.7,78.9 267.6,78.0 273.6,77.4 279.5,76.8 285.4,75.9 291.4,76.2 297.3,75.9 303.3,75.0 309.2,74.4 315.1,73.8 321.1,72.9 327.0,72.6 332.9,72.3 338.9,72.0 344.8,70.5 350.8,70.5 356.7,70.8 362.6,69.0 368.6,70.5 374.5,69.3 380.4,69.6 386.4,69.9 392.3,68.7 398.3,69.3 404.2,69.9 410.1,70.8 416.1,69.3 422.0,70.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,185.2 47.9,184.5 53.9,183.5 59.8,182.5 65.8,181.6 71.7,184.9 77.6,183.9 83.6,183.0 89.5,177.9 95.4,176.8 101.4,175.8 107.3,174.9 113.3,173.9 119.2,172.5 125.1,170.6 131.1,169.0 137.0,167.3 142.9,165.5 148.9,163.5 154.8,161.4 160.8,159.4 166.7,157.4 172.6,155.3 178.6,153.4 184.5,151.5 190.4,149.6 196.4,147.9 202.3,146.3 208.3,144.7 214.2,143.2 220.1,141.8 226.1,140.4 232.0,139.1 237.9,138.0 243.9,136.7 249.8,135.5 255.8,134.3 261.7,133.0 267.6,131.6 273.6,130.1 279.5,128.5 285.4,127.0 291.4,125.3 297.3,123.7 303.3,122.3 309.2,120.7 315.1,119.2 321.1,117.8 327.0,116.3 332.9,114.9 338.9,113.4 344.8,112.0 350.8,110.6 356.7,109.4 362.6,108.1 368.6,107.0 374.5,105.9 380.4,104.9 386.4,103.9 392.3,103.0 398.3,104.0 404.2,113.3 410.1,100.0 416.1,99.0 422.0,98.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">91.9 years</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">30.6 years</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: Female life expectancy at birth: five countries (1960–2024). Unit: years; sample: 5 countries, complete annual series from 1960 to 2024, 65 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SP.DYN.LE00.FE.IN), see source [13]; reproducible data table: docs/data-verification/wb-fin-047-life-expectancy-female.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-047-life-expectancy-male-7-en-t wbf-fin-047-life-expectancy-male-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-047-life-expectancy-male-7-en-t">Male life expectancy at birth: five countries (1960–2024)</title>
<desc id="wbf-fin-047-life-expectancy-male-7-en-d">World Bank male life expectancy at birth in years; complete annual observations for five countries from 1960 to 2024 (65 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 47.9,194.6 53.9,161.4 59.8,159.1 65.8,157.0 71.7,155.0 77.6,152.7 83.6,150.2 89.5,147.6 95.4,144.9 101.4,142.2 107.3,139.1 113.3,136.4 119.2,133.8 125.1,131.7 131.1,129.6 137.0,128.4 142.9,124.9 148.9,122.9 154.8,121.0 160.8,119.3 166.7,117.7 172.6,116.3 178.6,114.8 184.5,113.5 190.4,112.3 196.4,111.3 202.3,110.2 208.3,109.2 214.2,108.1 220.1,107.1 226.1,105.7 232.0,104.2 237.9,103.1 243.9,102.1 249.8,100.7 255.8,99.2 261.7,97.9 267.6,96.6 273.6,95.3 279.5,94.3 285.4,93.1 291.4,91.9 297.3,90.8 303.3,89.7 309.2,88.7 315.1,87.7 321.1,86.3 327.0,86.2 332.9,84.8 338.9,83.6 344.8,83.1 350.8,82.2 356.7,81.3 362.6,80.6 368.6,79.8 374.5,79.1 380.4,79.5 386.4,77.6 392.3,76.8 398.3,77.0 404.2,76.2 410.1,76.3 416.1,77.1 422.0,77.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,104.7 47.9,103.1 53.9,103.8 59.8,104.7 65.8,104.1 71.7,104.1 77.6,104.4 83.6,103.4 89.5,106.7 95.4,104.1 101.4,103.1 107.3,102.2 113.3,102.2 119.2,101.5 125.1,99.6 131.1,97.7 137.0,96.7 142.9,95.4 148.9,95.1 154.8,93.8 160.8,93.8 166.7,92.5 172.6,91.2 178.6,90.6 184.5,90.3 190.4,90.3 196.4,90.0 202.3,89.3 208.3,89.3 214.2,88.4 220.1,88.0 226.1,87.4 232.0,86.4 237.9,86.7 243.9,86.1 249.8,85.8 255.8,83.9 261.7,82.3 267.6,81.6 273.6,81.3 279.5,80.6 285.4,80.0 291.4,79.7 297.3,79.4 303.3,77.8 309.2,77.8 315.1,77.1 321.1,76.2 327.0,75.8 332.9,74.5 338.9,73.9 344.8,73.6 350.8,73.3 356.7,73.3 362.6,72.9 368.6,73.6 374.5,74.2 380.4,74.2 386.4,73.9 392.3,73.6 398.3,80.3 404.2,82.6 410.1,78.4 416.1,75.2 422.0,72.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,108.8 47.9,106.6 53.9,105.9 59.8,102.8 65.8,101.3 71.7,101.1 77.6,99.1 83.6,97.3 89.5,96.9 95.4,96.4 101.4,96.0 107.3,93.3 113.3,92.2 119.2,91.6 125.1,90.1 131.1,88.3 137.0,86.9 142.9,85.2 148.9,84.3 154.8,82.7 160.8,83.1 166.7,81.6 172.6,80.3 178.6,80.3 184.5,79.2 190.4,78.5 196.4,77.0 202.3,75.8 208.3,76.0 214.2,74.8 220.1,74.8 226.1,74.2 232.0,74.3 237.9,73.7 243.9,72.7 249.8,73.3 255.8,71.3 261.7,70.7 267.6,70.8 273.6,71.0 279.5,69.0 285.4,67.9 291.4,67.1 297.3,67.0 303.3,66.1 309.2,66.3 315.1,64.9 321.1,64.3 327.0,64.0 332.9,63.0 338.9,63.1 344.8,63.5 350.8,61.9 356.7,61.0 362.6,60.1 368.6,59.3 374.5,58.6 380.4,58.2 386.4,57.7 392.3,57.2 398.3,56.7 404.2,57.0 410.1,58.3 416.1,58.2 422.0,58.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,105.0 47.9,103.3 53.9,103.0 59.8,102.7 65.8,101.3 71.7,101.3 77.6,101.1 83.6,100.6 89.5,101.7 95.4,102.5 101.4,101.9 107.3,101.2 113.3,100.7 119.2,100.1 125.1,99.0 131.1,99.7 137.0,98.2 142.9,96.5 148.9,96.7 154.8,95.6 160.8,95.1 166.7,94.2 172.6,93.2 178.6,92.3 184.5,90.8 190.4,90.4 196.4,89.6 202.3,88.5 208.3,87.8 214.2,87.2 220.1,87.7 226.1,87.1 232.0,85.5 237.9,85.1 243.9,83.9 249.8,83.2 255.8,82.3 261.7,81.0 267.6,79.4 273.6,78.4 279.5,77.8 285.4,76.2 291.4,76.5 297.3,75.8 303.3,74.9 309.2,73.9 315.1,73.3 321.1,71.7 327.0,70.7 332.9,70.4 338.9,69.7 344.8,68.4 350.8,67.8 356.7,67.8 362.6,65.9 368.6,67.2 374.5,66.2 380.4,65.9 386.4,66.2 392.3,64.9 398.3,65.9 404.2,66.8 410.1,67.1 416.1,65.9 422.0,66.5"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,169.9 47.9,169.3 53.9,168.4 59.8,167.4 65.8,166.6 71.7,170.6 77.6,169.6 83.6,168.6 89.5,162.9 95.4,161.9 101.4,160.9 107.3,159.9 113.3,158.9 119.2,157.6 125.1,155.7 131.1,154.2 137.0,152.6 142.9,151.0 148.9,149.4 154.8,147.7 160.8,146.2 166.7,144.6 172.6,143.1 178.6,141.6 184.5,140.2 190.4,138.9 196.4,137.5 202.3,136.2 208.3,135.0 214.2,133.7 220.1,132.5 226.1,131.3 232.0,130.0 237.9,128.8 243.9,127.6 249.8,126.3 255.8,125.1 261.7,123.9 267.6,122.7 273.6,121.5 279.5,120.3 285.4,119.2 291.4,117.8 297.3,116.7 303.3,115.6 309.2,114.3 315.1,113.1 321.1,111.9 327.0,110.6 332.9,109.2 338.9,107.8 344.8,106.4 350.8,104.9 356.7,103.5 362.6,102.1 368.6,100.8 374.5,99.5 380.4,98.3 386.4,97.1 392.3,96.0 398.3,98.5 404.2,107.1 410.1,93.1 416.1,92.1 422.0,91.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">85.5 years</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">28.2 years</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 7: Male life expectancy at birth: five countries (1960–2024). Unit: years; sample: 5 countries, complete annual series from 1960 to 2024, 65 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SP.DYN.LE00.MA.IN), see source [14]; reproducible data table: docs/data-verification/wb-fin-047-life-expectancy-male.csv.</figcaption>
</figure>

## Exercises

1. Define longevity risk and annuitisation.
2. Principal 1 million, rate 3%, 25 years: what is the annual payout?
3. With a 1% fee, what is the payout?
4. How do you weigh fixed and inflation-adjusted annuities?
5. What risks do lifetime and fixed-term annuities each insure?
6. What fees and counterparty risks do annuities carry?
7. True or false: judging an annuity by average life expectancy ignores what?
8. What assumptions or risk transfers can produce a higher annuity payout rate?
9. Why does a fully inflation-indexed annuity usually start with a lower payout?
10. Why should annuities cover only the essential-spending gap rather than all retirement spending?
11. What does each of level, indexed and deferred annuities solve?
12. **Figure reading.** Examine Figure 1, "Converting savings into lifetime income": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
13. **Misreading repair.** Choose one common misreading about "Longevity risk" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
14. **Source check (advanced).** In "Longevity Risk and Annuities: Converting Savings into Lifetime Income", which claim does registered core source [1] ("Principles of Finance 2e, 8.2 Annuities") support? State the claim and give two checks for the source's currency and definition.
15. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite FIN-031; compare FIN-030; neighbours FIN-036 and FIN-032. Using the core concepts of "Longevity Risk and Annuities: Converting Savings into Lifetime Income", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**14.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 8.2 Annuities" (https://openstax.org/books/principles-finance-2e/pages/8-2-annuities, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**15.** Reference answer: Prerequisite FIN-031; compare FIN-030; neighbours FIN-036 and FIN-032. In light of the article's core idea: Longevity risk is the risk that a person outlives their savings.  Also state the boundary or counterexample: Longevity risk is the risk that a person outlives their savings.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

Prerequisite FIN-031; compare FIN-030; neighbours FIN-036 and FIN-032.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-047-01"></div>

<div data-photo="PH-FIN-047-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Supports annuity definitions, present value and payout formulas. |
| [2] FINRA | Supports fixed, variable and indexed annuity types and fees. |
| [3] Consumer Financial Protection Bureau | Supports retirement planning, Social Security and personal savings. |
| [4] OECD Publishing | Supports national pension architecture and longevity-risk sharing. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Average time to clear imports through customs (days)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Secondary income receipts (BoP, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Net ODA received (% of imports of goods, services and primary income)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Adjusted savings: mineral depletion (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Adjusted savings: mineral depletion (% of GNI)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show how rising longevity enlarges annuity and longevity risk; period life expectancy at birth is not the remaining life expectancy of today’s 65-year-olds. |
| [13] World Bank | Used to show the long-run female longevity trend; longer female life expectancy raises widowhood and care periods, yet individual lifetimes remain highly uncertain. |
| [14] World Bank | Used to show relative changes in male and female longevity; the gender gap is an important annuity-pricing and retirement parameter, but group averages cannot predict an individual lifetime. |

## Sources

1. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 8.2 Annuities*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/8-2-annuities>
2. FINRA, *Annuities*. FINRA, accessed 2026-11-21. <https://www.finra.org/investors/investing/investment-products/annuities>
3. Consumer Financial Protection Bureau, *Planning for retirement*. Consumer Financial Protection Bureau, accessed 2026-10-30. <https://www.consumerfinance.gov/consumer-tools/retirement/>
4. OECD, *Pensions at a Glance 2025: Architecture of national pension systems*. OECD Publishing, accessed 2026-11-21. <https://www.oecd.org/en/publications/pensions-at-a-glance-2025_e40274c1-en/full-report/architecture-of-national-pension-systems_2850d0fe.html>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Average time to clear imports through customs (days) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.CUS.DURS.IM> (accessed 2026-12-19)
8. World Bank. *Secondary income receipts (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BX.TRF.CURR.CD> (accessed 2026-12-19)
9. World Bank. *Net ODA received (% of imports of goods, services and primary income) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.ODA.ODAT.MP.ZS> (accessed 2026-12-19)
10. World Bank. *Adjusted savings: mineral depletion (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.DMIN.CD> (accessed 2026-12-19)
11. World Bank. *Adjusted savings: mineral depletion (% of GNI) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.DMIN.GN.ZS> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator SP.DYN.LE00.IN: Life expectancy at birth, total (years)*. World Bank. <https://data.worldbank.org/indicator/SP.DYN.LE00.IN> (accessed 2026-12-21)
13. World Bank. *World Bank Open Data indicator SP.DYN.LE00.FE.IN: Life expectancy at birth, female (years)*. World Bank. <https://data.worldbank.org/indicator/SP.DYN.LE00.FE.IN> (accessed 2026-12-21)
14. World Bank. *World Bank Open Data indicator SP.DYN.LE00.MA.IN: Life expectancy at birth, male (years)*. World Bank. <https://data.worldbank.org/indicator/SP.DYN.LE00.MA.IN> (accessed 2026-12-21)
