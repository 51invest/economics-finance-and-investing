---
lang: en
title: >-
  Rate Conventions and Credit Spreads: Different Labels for the Same Price of
  Money
slug: rate-conventions-and-credit-spreads
summary: >-
  The same 5% can be a nominal rate, a real rate, a coupon, a yield to maturity
  or an annual percentage rate. The difference is not a decimal point. Separate
  inflation, compounding frequency, credit and liquidity premia before comparing
  the cost of two funding options.
---


## Definition

A **nominal interest rate** is the rate written in a contract or quote, before inflation. A **real interest rate** is the rate that raises purchasing power after inflation. The **effective annual rate (EAR)** converts compounding within the year into a comparable annual figure. A **credit premium** compensates default risk; a **liquidity premium** compensates an asset that is hard to sell or finance quickly[1].

This article does not ask which rate is “most real”. It separates the rate into three layers: purchasing power (nominal and real), time (maturity and compounding), and risk (credit and liquidity). Two rates are comparable only when all three layers match.

## Intuition

A rate is like a price tag: the nominal rate is the number on the label, the real rate is the net content after removing the packaging, and the effective annual rate converts different package sizes into a price per kilogram. A 5% label can mean very different burdens under 2% inflation, 12 compounding periods and a 3% credit premium.

Compounding frequency is how often interest rolls back into principal. Once a year, 5% is 5%; monthly, the year-end amount is slightly more; the more frequent the roll, the higher the effective annual rate. The gap is small at short horizons but becomes real money over long periods and large balances[2].

## Formal expression

The Fisher equation links nominal rate \(i\), real rate \(r\) and inflation \(\pi\):

$$
(1+i)=(1+r)(1+\pi)
$$

The approximation is \(i \approx r+\pi\); with high inflation it overstates the real rate. The effective annual rate is:

$$
EAR=\left(1+\frac{i}{m}\right)^m-1
$$

where \(m\) is the number of compounding periods per year. For simple interest, \(EAR=i\).

| Convention | Meaning | Common misread |
|---|---|---|
| Nominal rate | Contract label | Treating it as real return |
| Real rate | Purchasing-power return | Ignoring inflation and tax |
| Effective annual rate | Comparable compounding | Mixing it with the nominal rate |
| Credit premium | Default compensation | Treating it as risk-free yield |

## When it applies

- Before comparing two rates, align maturity, compounding, day-count basis and tax treatment.
- The Fisher equation assumes inflation is the only change in purchasing power; tax, fees and default change the result again.
- EAR is suitable for products in the same currency and maturity; cross-currency comparisons also need exchange rates and capital controls.
- A credit premium can be priced only when default probability and recovery are estimable; a liquidity premium depends on market depth and financing arrangements.
- The benchmark must match the asset’s maturity and cash flows; an overnight rate cannot price a thirty-year liability.

## Example and calculation

Nominal rate 5.0%, inflation 2.0%. The exact real rate is \((1.05/1.02)-1=2.94\%\); the approximation gives \(5.0\%-2.0\%=3.0\%\), about 0.06 percentage points too high. With monthly compounding, EAR is \((1+5.0\%/12)^{12}-1=5.12\%\).

| Item | Value | Note |
|---|---|---|
| Nominal rate | 5.0% | Contract label |
| Inflation | 2.0% | Change in purchasing power |
| Exact real rate | 2.94% | Fisher equation |
| Effective annual rate | 5.12% | Monthly compounding |

If 4.0% after-tax interest is taxed at 20%, the after-tax nominal rate is 4.0%, and the after-tax real rate is \((1.04/1.02)-1=1.96\%\). Tax and inflation both eat purchasing power; the nominal rate alone overstates the return.

## Reading and review

The “rate” on one loan has at least three measures: nominal, real and effective annual. With 5% nominal and 3% inflation, the real rate is about 2%; monthly compounding lifts the EAR to about 5.12%; credit and liquidity premia can make the borrower pay far more than the benchmark. Compare quotes on one compounding frequency, fee and risk basis; the headline coupon hides compounding and fees. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-fin-034-1-title fig-fin-034-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-034-1-title">From nominal to real rate</title>
    <desc id="fig-fin-034-1-desc">Nominal quote 5.0% 5.0%, Inflation 2.0% 2.0%, Real 2.94% 2.94%. Monthly compounding gives an EAR of 5.12%; a 20% tax cuts the after-tax real rate to 1.96%. Units: percent; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">(1+i)=(1+r)(1+π)；i=5.0%；π=2.0%</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Nominal quote 5.0%</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">5.0%</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">contract label</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">before inflation</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Inflation 2.0%</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">2.0%</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">purchasing power</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">price level</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Real 2.94%</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">2.94%</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">exact Fisher</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">approx 3.0%</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Compounding lifts 5.0% to 5.12%</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">Monthly compounding gives an EAR of 5.12%; a 20% tax cuts the after-tax real rate to 1.96%. Units: percent; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Nominal quote 5.0%, Inflation 2.0%, Real 2.94%. Monthly compounding gives an EAR of 5.12%; a 20% tax cuts the after-tax real rate to 1.96%. Units: percent; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-034-2-title fig-fin-034-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-034-2-title">Three readings of a 5.0% nominal rate</title>
    <desc id="fig-fin-034-2-desc">Three readings of a 5.0% nominal rate. Before tax: Nominal rate 5.0%, Exact real 2.94%, EAR 5.12%; After tax: After-tax nominal 4.0%, After-tax real 1.96%, Tax rate 20%. For the same 5.0% quote, the before-tax real rate is 2.94% and the after-tax real rate is 1.96%; inflation and tax drive the gap. Units: percent; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">real 2.94%; EAR 5.12%; after-tax real 1.96%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Before tax</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Nominal rate</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">5.0%</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Exact real</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2.94%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">EAR</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">5.12%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">After tax</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">After-tax nominal</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">4.0%</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">After-tax real</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1.96%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Tax rate</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">20%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">For the same 5.0% quote, the before-tax real rate is 2.94% and the after-tax real rate is 1.96%; inflation and tax drive the gap. Units: percent; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Three readings of a 5.0% nominal rate. Before tax: Nominal rate 5.0%, Exact real 2.94%, EAR 5.12%; After tax: After-tax nominal 4.0%, After-tax real 1.96%, Tax rate 20%. For the same 5.0% quote, the before-tax real rate is 2.94% and the after-tax real rate is 1.96%; inflation and tax drive the gap. Units: percent; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-034-3-title fig-fin-034-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-034-3-title">Simple versus compound EAR</title>
    <desc id="fig-fin-034-3-desc">Simple versus compound EAR. Simple interest: Quoted rate 6.0%, Interest periods 1, EAR 6.0%; Monthly compounding: Quoted rate 6.0%, Interest periods 12, EAR 6.17%. A 6.0% rate compounded monthly has an EAR of 6.17%; more frequent compounding raises the effective burden above the label. Units: percent; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Simple interest</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Quoted rate</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.0%</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Interest periods</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">EAR</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.0%</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Monthly compounding</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Quoted rate</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.0%</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Interest periods</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">12</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">EAR</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.17%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">A 6.0% rate compounded monthly has an EAR of 6.17%; more frequent compounding raises the effective burden above the label. Units: percent; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Simple versus compound EAR. Simple interest: Quoted rate 6.0%, Interest periods 1, EAR 6.0%; Monthly compounding: Quoted rate 6.0%, Interest periods 12, EAR 6.17%. A 6.0% rate compounded monthly has an EAR of 6.17%; more frequent compounding raises the effective burden above the label. Units: percent; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-034-4-title fig-fin-034-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-034-4-title">6 conditions for comparing rates</title>
    <desc id="fig-fin-034-4-desc">6 conditions for comparing rates. Same maturity; Same compounding; Same day count; Same tax basis; Credit risk measurable; Liquidity measurable. If any item differs, the rate gap may be a convention gap; whether a direct comparison is valid depends on these 6 items. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Only when all 6 align are two rates comparable</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Same maturity</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">overnight is not thirty years</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Same compounding</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">annual, quarterly, monthly</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Same day count</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">actual/360 versus actual/365</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Same tax basis</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">pre-tax and after-tax differ</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Credit risk measurable</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">default and recovery</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Liquidity measurable</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">depth and financing haircut</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If any item differs, the rate gap may be a convention gap; whether a direct comparison is valid depends on these 6 items. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for comparing rates. Same maturity; Same compounding; Same day count; Same tax basis; Credit risk measurable; Liquidity measurable. If any item differs, the rate gap may be a convention gap; whether a direct comparison is valid depends on these 6 items. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-034-rate-spread-5-en-t wbf-fin-034-rate-spread-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-034-rate-spread-5-en-t">Interest rate spread (lending minus deposit rate): five countries (1993–2024)</title>
<desc id="wbf-fin-034-rate-spread-5-en-d">World Bank interest rate spread (lending rate minus deposit rate); complete annual observations for five countries from 1993 to 2024 (32 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,174.0 54.3,174.0 66.5,167.5 78.8,158.4 91.0,156.2 103.3,158.4 115.5,152.4 127.8,152.4 140.1,152.4 152.3,154.1 164.6,154.1 176.8,154.1 189.1,154.1 201.4,152.4 213.6,154.1 225.9,155.7 238.1,155.7 250.4,155.7 262.6,155.7 274.9,156.0 287.2,156.0 299.4,156.9 311.7,156.9 323.9,156.9 336.2,156.9 348.5,156.9 360.7,156.9 373.0,156.9 385.2,156.9 397.5,156.9 409.7,156.9 422.0,156.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,137.8 54.3,142.7 66.5,161.2 78.8,162.2 91.0,163.2 103.3,215.3 115.5,162.5 127.8,138.4 140.1,155.6 152.3,153.4 164.6,136.0 176.8,128.0 189.1,138.3 201.4,146.6 213.6,138.8 225.9,143.4 238.1,142.7 250.4,136.7 262.6,141.2 274.9,139.0 287.2,141.7 299.4,150.9 311.7,148.1 323.9,145.7 336.2,146.7 348.5,147.6 360.7,152.0 373.0,149.8 385.2,142.5 397.5,142.2 409.7,148.3 422.0,153.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,164.8 54.3,148.4 66.5,56.7 78.8,114.3 91.0,139.4 103.3,108.8 115.5,101.4 127.8,122.1 140.1,134.7 152.3,147.3 164.6,150.4 176.8,145.6 189.1,136.7 201.4,148.8 213.6,147.9 225.9,140.1 238.1,143.7 250.4,149.6 262.6,150.3 274.9,152.4 287.2,156.4 299.4,157.7 311.7,156.9 323.9,153.2 336.2,146.2 348.5,145.4 360.7,144.6 373.0,144.8 385.2,148.6 397.5,140.4 409.7,133.2 422.0,134.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,156.0 54.3,150.8 66.5,157.2 78.8,156.9 91.0,156.9 103.3,152.3 115.5,147.4 127.8,148.2 140.1,151.5 152.3,154.1 164.6,154.6 176.8,155.8 189.1,156.3 201.4,154.0 213.6,154.6 225.9,156.3 238.1,156.0 250.4,159.0 262.6,162.0 274.9,163.2 287.2,163.9 299.4,164.8 311.7,165.4 323.9,165.0 336.2,163.9 348.5,163.3 360.7,162.6 373.0,162.1 385.2,162.7 397.5,162.3 409.7,158.0 422.0,158.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,123.7 54.3,129.8 66.5,133.9 78.8,133.4 91.0,110.4 103.3,125.7 115.5,129.2 127.8,116.7 140.1,125.0 152.3,125.5 164.6,135.1 176.8,141.2 189.1,129.6 201.4,131.3 213.6,134.2 225.9,154.4 238.1,137.9 250.4,107.8 262.6,112.2 274.9,123.8 287.2,121.5 299.4,130.8 311.7,127.9 323.9,117.9 336.2,126.1 348.5,130.9 360.7,135.2 373.0,120.2 385.2,130.4 397.5,135.9 409.7,137.1 422.0,146.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">21.7 percentage points</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-9 percentage points</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1993</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">Indonesia</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Mexico</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Malaysia</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Nigeria</text>
</svg>
  <figcaption>Figure 5: Interest rate spread (lending minus deposit rate): five countries (1993–2024). Unit: percentage points; sample: 5 countries, complete annual series from 1993 to 2024, 32 annual observations (China, Indonesia, Mexico, Malaysia, Nigeria); Source: World Bank Open Data (FR.INR.LNDP), see source [12]; reproducible data table: docs/data-verification/wb-fin-034-rate-spread.csv.</figcaption>
</figure>

## Common mistakes

**“5% is 5%.”** Nominal, real, effective annual and coupon rates are four conventions; 5% with different compounding is not directly comparable[2].

**“The real rate is nominal minus inflation.”** That is an approximation; the error grows with inflation and the rate level. The exact form is \((1+i)/(1+\pi)-1\).

**“Credit premium is extra profit.”** It must cover default loss first; if default probability is underestimated, the premium consumes principal[3].

### Decision sheet: Nominal rates, real rates and inflation, Compounding frequency and effective annual rate and Credit and liquidity premia on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “Nominal rates, real rates and inflation” and “Compounding frequency and effective annual rate” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is Nominal rates, real rates and inflation: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? ““5% is 5%.”” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from Compounding frequency and effective annual rate to Credit and liquidity premia: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-034: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-034: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-034: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-034: If only one line can survive, keep the date and amount of the Credit and liquidity premia cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-034: This sheet is not a one-off exercise. Whenever a new number appears, return to the Nominal rates, real rates and inflation or Credit and liquidity premia cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-034: When archiving the sheet for “>-”, write the Nominal rates, real rates and inflation and Credit and liquidity premia headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-034: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Boundary case: A 5% nominal rate is not the same price under different conventions

A 5% nominal rate with 2% inflation gives a Fisher real rate of about 2.94%. With a 20% tax and a 1% fee, net nominal is about 3.0% and the real rate about 1.03 ÷ 1.02 − 1 = 0.98%. Monthly compounding gives an effective annual rate of about 5.12%. A 3% credit spread adds three points to yield, but expected loss and recovery change the realised return.

The conclusion reverses when inflation or fees change: at 4% inflation, the same 5% leaves only about 0.96% real; if fees are charged on assets rather than returns, the drag is larger in a low-return environment. The boundary is that nominal, real, coupon, yield-to-maturity and annual-percentage labels are different. Comparing two funding costs requires aligning maturity, compounding, day-count, tax and credit assumptions first.

All numbers are teaching assumptions, not quotes.

## Related

- Continue with: Three Messages in the Yield Curve: Expectations, Risk and Liquidity (FIN-043), Interest-Rate Types and Conventions: Case Study on "Nominal and Real Rates" and "Maturity" (FIN-065), The Yield Curve and Term Premia: Expectations Hypothesis, Segmentation and What Inversion Means (FIN-073).
- Relationship to **FIN-012 Interest-Rate Types and Conventions**:The parent article gives the module's overall frame; this article isolates “how the same rate number changes under different conventions” and turns it into a worked example and explicit conditions.
- Relationship to **FIN-025 Introduction to Finance**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how the same rate number changes under different conventions”.
- Relationship to **FIN-030 Financial Stability**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how the same rate number changes under different conventions”.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Convention question: nominal rate 4.0%, inflation 3.0%. Compute the real rate with the exact and approximate formulas, and state the direction of the error.
2. Compounding question: nominal rate 6.0%, compounded annually, quarterly and monthly. What is the effective annual rate in each case?
3. Spread question: a government bond yields 3.0% and a corporate bond of the same maturity yields 6.5%. If expected default loss is 2.0%, can the remainder be attributed entirely to a liquidity premium? What else is missing?
4. Explain the causal chain between “Nominal rates, real rates and inflation” and “Compounding frequency and effective annual rate” with the article's framework, and name one observable indicator.
5. In "Rate Conventions and Credit Spreads: Different Labels for the Same Price of Money": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. In "Rate Conventions and Credit Spreads: Different Labels for the Same Price of Money": List at least three boundary conditions and say which one is most often ignored.
7. In "Rate Conventions and Credit Spreads: Different Labels for the Same Price of Money": Construct a counterexample in which the article's conclusion fails; state the conditions it needs.
8. In "Rate Conventions and Credit Spreads: Different Labels for the Same Price of Money": If you could keep only one check, which would it be, and how does it prevent the worst error?
9. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Nominal rates, real rates and inflation".
10. **Counterfactual arithmetic.** Choose one key parameter in "Rate Conventions and Credit Spreads: Different Labels for the Same Price of Money", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
11. **Source check (advanced).** In "Rate Conventions and Credit Spreads: Different Labels for the Same Price of Money", which claim does registered core source [1] ("Principles of Finance 2e, 3.4 Interest Rates") support? State the claim and give two checks for the source's currency and definition.
12. **Cross-article synthesis (advanced).** The Related section notes: Relationship to FIN-012 Interest-Rate Types and Conventions:The parent article gives the module's overall frame; this article isolates “how the same rate number changes under different conventions” and turns it into a w…. Using the core concepts of "Rate Conventions and Credit Spreads: Different Labels for the Same Price of Money", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**11.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 3.4 Interest Rates" (https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**12.** Reference answer: Relationship to FIN-012 Interest-Rate Types and Conventions:The parent article gives the module's overall frame; this article isolates “how the same rate number changes under different conventions” and turns it into a worked example and ex…. In light of the article's core idea: A nominal interest rate is the rate written in a contract or quote, before inflation.  Also state the boundary or counterexample: Before comparing two rates, align maturity, compounding, day-count basis and tax treatment.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-034-01"></div>

<div data-photo="PH-FIN-034-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Used to check the public concept, institutional or historical background for “interest-rate conventions and spreads”; numerical examples are teaching assumptions, not statistics. |
| [2] OpenStax | Used to check the public concept, institutional or historical background for “interest-rate conventions and spreads”; numerical examples are teaching assumptions, not statistics. |
| [3] Board of Governors of the Federal Reserve System | Used to check the public concept, institutional or historical background for “interest-rate conventions and spreads”; numerical examples are teaching assumptions, not statistics. |
| [4] OpenStax | Used to check the public definition or institutional background for “Nominal rates, real rates and inflation” and “Compounding frequency and effective annual rate”; all worked numbers remain teaching assumptions. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Broad money growth (annual %)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Producer Price for Sorghum (per tonne, current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Producer Price for Wheat (per tonne, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Producer Price for Wheat (per tonne, current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Wholesale price index (2010 = 100)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show long-run bank interest-rate spreads; the spread combines credit risk, maturity mismatch, reserve costs and market power and is not bank profit on its own. |

## Sources

1. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 3.4 Interest Rates*, OpenStax. https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates
2. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 8.4 Stated versus Effective Rates*, OpenStax. https://openstax.org/books/principles-finance-2e/pages/8-4-stated-versus-effective-rates
3. Board of Governors of the Federal Reserve System, *H.15 Selected Interest Rates*, Board of Governors of the Federal Reserve System. https://www.federalreserve.gov/releases/h15/default.htm
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Broad money growth (annual %) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.LBL.BMNY.ZG> (accessed 2026-12-19)
8. World Bank. *Producer Price for Sorghum (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.SGM.CN> (accessed 2026-12-19)
9. World Bank. *Producer Price for Wheat (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.WHT.CD> (accessed 2026-12-19)
10. World Bank. *Producer Price for Wheat (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.WHT.CN> (accessed 2026-12-19)
11. World Bank. *Wholesale price index (2010 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FP.WPI.TOTL> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator FR.INR.LNDP: Interest rate spread (lending rate minus deposit rate, %)*. World Bank. <https://data.worldbank.org/indicator/FR.INR.LNDP> (accessed 2026-12-21)
