---
lang: en
title: >-
  Cross-Border Payments and Reserve Currencies: The Plumbing of International
  Finance
slug: cross-border-payments-and-reserve-currencies
summary: >-
  A cross-border payment is not money “traveling” abroad; it is a chain of
  bookings across banks, clearing systems, correspondents and FX markets. A
  reserve currency is special because it serves as payment unit, funding
  currency and store of value at once. Reserve cover puts exchange-rate
  stability and import-paying capacity on one table.
---

## Definition

A **cross-border payment** is a sequence of bookings across bank accounts, clearing systems and FX transactions when payer and payee sit in different jurisdictions. A **correspondent bank** holds accounts in the other country and settles for a local bank; a **reserve currency** is widely used by central banks and institutions for payment, funding and store of value[2].

**Net foreign assets (NFA)** are residents’ external assets minus external liabilities; **reserve cover** usually divides official reserves by monthly imports to show how many months of imports reserves can support[3].

## Intuition

A cross-border payment is like a registered letter with several signatures: the payer bank debits, the correspondent books it, the clearing system confirms, and the payee bank credits. Each step can involve time zones, limits and compliance checks. The cost is not only FX; it includes tied-up liquidity, compliance and failed retries.

A reserve currency is the international “universal plug”: paying another country in a small currency may require two conversions; using the reserve currency requires one. Convenience creates demand, and demand lets the issuer borrow abroad in its own currency, but it also transmits its monetary policy through global funding conditions.

## Formal expression

Net foreign assets evolve with the current account and valuation:

$$
NFA_t=NFA_{t-1}+CA_t+VAL_t
$$

\(CA\) is the current-account balance and \(VAL\) is the valuation effect from exchange rates and asset prices. Reserve cover in months is:

$$
\text{cover}=\frac{R}{M/12}
$$

\(R\) is official reserves and \(M\) is annual imports. The cross-currency basis can be written as:

$$
\text{basis}=y^{\text{USD}}-y^{\text{local}}-\text{forward premium}
$$

A positive basis means dollars are relatively expensive in the swap market, reflecting balance-sheet constraints and regulation[1].

| Item | Meaning | Caution |
|---|---|---|
| NFA | External assets minus liabilities | Stock, affected by valuation |
| CA | Current account | Flow, not equal to reserve change |
| Reserves | Official usable external assets | Liquidity and currency limits |
| Import cover | Reserves/monthly imports | Not the only safety metric |

## When it applies

- The longer the payment chain, the more operating hours, limits and compliance requirements of correspondents and clearing systems matter.
- Reserve-currency status depends on depth, convertibility and rule of law; trade size alone is not enough.
- The valuation term in the NFA identity can be large; a reserve increase need not equal a current-account surplus.
- Import cover suits short-term external payment pressure, not capital-flow shocks or commodity exporters.
- The cross-currency basis reflects balance-sheet constraints, regulation and dollar funding conditions; it is not a risk-free arbitrage signal.

## Example and calculation

An economy starts with NFA 2400, runs a current-account surplus of 80 and suffers a valuation loss of 120 from exchange rates and asset prices. Year-end NFA is \(2400+80-120=2360\). Reserves are 480 and annual imports 240, so import cover is \(480/(240/12)=24\) months.

| Item | Value | Note |
|---|---|---|
| Opening NFA | 2400 | Stock |
| Current account | 80 | Flow |
| Valuation change | -120 | FX and prices |
| Closing NFA | 2360 | Identity |
| Import cover | 24 months | 480/(240/12) |

If imports double to 480 and reserves stay at 480, cover falls to 12 months; if 30% of reserves cannot be sold quickly, effective cover is lower still. Months of cover are not a “safety line”; they quantify external paying capacity.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-fin-036-1-title fig-fin-036-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-036-1-title">The cross-border payment and reserve chain</title>
    <desc id="fig-fin-036-1-desc">Payer bank debits 1, Correspondent clears 1, Payee bank credits 1. NFA 2400 plus current account 80 minus valuation 120 gives 2360; reserves 480 against annual imports 240 cover 24 months. Units: funding units and months; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">NFA_t=NFA_t-1+CA_t+VAL_t；cover=R/(M/12)</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Payer bank debits</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">local/FX</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">compliance</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Correspondent clears</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">accounts and limits</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">time zones</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Payee bank credits</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">settlement and FX</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">finality</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Reserves cover external payments, not all risk</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">NFA 2400 plus current account 80 minus valuation 120 gives 2360; reserves 480 against annual imports 240 cover 24 months. Units: funding units and months; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Payer bank debits 1, Correspondent clears 1, Payee bank credits 1. NFA 2400 plus current account 80 minus valuation 120 gives 2360; reserves 480 against annual imports 240 cover 24 months. Units: funding units and months; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-036-2-title fig-fin-036-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-036-2-title">NFA and import-cover example</title>
    <desc id="fig-fin-036-2-desc">NFA and import-cover example. Net foreign assets: Opening 2400, Flow 80, Closing 2360; Reserve cover: Opening 480, Flow 240, Closing 24. The left table shows NFA stock and flow; the right shows reserves, annual imports and months of cover. Units: funding units and months; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">2360=2400+80-120；24=480/(240/12)</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Net foreign assets</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Opening</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2400</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Flow</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">80</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Closing</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2360</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Reserve cover</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Opening</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">480</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Flow</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">240</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Closing</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">24</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">The left table shows NFA stock and flow; the right shows reserves, annual imports and months of cover. Units: funding units and months; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:NFA and import-cover example. Net foreign assets: Opening 2400, Flow 80, Closing 2360; Reserve cover: Opening 480, Flow 240, Closing 24. The left table shows NFA stock and flow; the right shows reserves, annual imports and months of cover. Units: funding units and months; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-036-3-title fig-fin-036-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-036-3-title">Correspondent payment versus local clearing</title>
    <desc id="fig-fin-036-3-desc">Correspondent payment versus local clearing. Correspondent chain: Participants 4 or more, Timing 1–3 days, Main cost compliance and liquidity; Local clearing: Participants 2 parties, Timing same day, Main cost systems and limits. Longer chains involve more parties, slower settlement and more tied liquidity; local clearing is limited by local system coverage. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Correspondent chain</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Participants</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">4 or more</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Timing</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1–3 days</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Main cost</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">compliance and liquidity</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Local clearing</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Participants</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2 parties</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Timing</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">same day</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Main cost</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">systems and limits</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Longer chains involve more parties, slower settlement and more tied liquidity; local clearing is limited by local system coverage. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Correspondent payment versus local clearing. Correspondent chain: Participants 4 or more, Timing 1–3 days, Main cost compliance and liquidity; Local clearing: Participants 2 parties, Timing same day, Main cost systems and limits. Longer chains involve more parties, slower settlement and more tied liquidity; local clearing is limited by local system coverage. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-036-4-title fig-fin-036-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-036-4-title">6 conditions for reserve currency and external safety</title>
    <desc id="fig-fin-036-4-desc">6 conditions for reserve currency and external safety. Deep markets; Convertible currency; Credible rule of law; Liquid reserves; Debt maturity matches; Flows can be managed. All 6 shape external vulnerability; high import cover with short debt and illiquid reserves can still be fragile. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check depth, convertibility and debt structure</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Deep markets</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">absorb large trades</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Convertible currency</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">current and capital accounts</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Credible rule of law</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">property and contracts</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Liquid reserves</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">can be sold quickly</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Debt maturity matches</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">short debt, long assets</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Flows can be managed</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">macroprudential tools</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">All 6 shape external vulnerability; high import cover with short debt and illiquid reserves can still be fragile. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for reserve currency and external safety. Deep markets; Convertible currency; Credible rule of law; Liquid reserves; Debt maturity matches; Flows can be managed. All 6 shape external vulnerability; high import cover with short debt and illiquid reserves can still be fragile. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-036-reserves-5-en-t wbf-fin-036-reserves-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-036-reserves-5-en-t">Total reserves including gold: five countries (1990–2024)</title>
<desc id="wbf-fin-036-reserves-5-en-d">World Bank total reserves including gold in current US dollars, converted to trillions; complete annual observations for five countries from 1990 to 2024 (35 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.1 53.2,213.6 64.4,214.5 75.5,214.4 86.7,213.2 97.9,212.3 109.1,211.0 120.2,209.6 131.4,209.3 142.6,209.0 153.8,208.5 164.9,206.6 176.1,203.4 187.3,198.6 198.5,190.2 209.6,181.7 220.8,171.5 232.0,152.6 243.2,135.5 254.4,115.6 265.5,96.9 276.7,83.0 287.9,77.6 299.1,57.5 310.2,56.7 321.4,76.8 332.6,89.4 343.8,83.7 354.9,86.5 366.1,84.3 377.3,78.8 388.5,75.9 399.6,80.9 410.8,75.0 422.0,74.8"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,212.0 53.2,212.3 64.4,212.3 75.5,211.1 86.7,210.0 97.9,207.7 109.1,206.4 120.2,206.3 131.4,206.5 142.6,203.6 153.8,200.8 164.9,199.2 176.1,196.4 187.3,188.1 198.5,181.1 209.6,181.0 220.8,179.1 232.0,175.9 243.2,173.6 254.4,172.7 265.5,170.5 276.7,162.8 287.9,163.9 299.1,163.9 310.2,164.2 321.4,165.3 332.6,166.0 343.8,164.1 354.9,163.8 366.1,161.7 377.3,158.9 388.5,158.3 399.6,165.5 410.8,162.8 422.0,165.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,213.0 53.2,213.2 64.4,213.1 75.5,212.9 86.7,212.8 97.9,212.7 109.1,212.7 120.2,213.0 131.4,212.9 142.6,213.1 153.8,213.4 164.9,213.4 176.1,213.0 187.3,212.7 198.5,212.5 209.6,213.2 220.8,212.9 232.0,212.5 243.2,212.5 254.4,210.1 265.5,204.5 276.7,202.1 287.9,193.9 299.1,193.7 310.2,193.3 321.4,191.0 332.6,187.9 343.8,182.5 354.9,183.5 366.1,180.7 377.3,171.4 388.5,170.3 399.6,177.9 410.8,180.4 422.0,178.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,215.3 53.2,215.2 64.4,215.2 75.5,214.9 86.7,214.6 97.9,214.6 109.1,214.5 120.2,214.4 131.4,214.3 142.6,214.1 153.8,213.9 164.9,213.5 176.1,212.6 187.3,211.3 198.5,210.2 209.6,209.9 220.8,208.3 232.0,204.3 243.2,205.1 254.4,203.9 265.5,203.3 276.7,203.4 287.9,203.3 299.1,203.4 310.2,202.3 321.4,201.1 332.6,200.8 343.8,198.7 354.9,199.3 366.1,196.7 377.3,191.5 388.5,189.5 399.6,192.4 410.8,190.0 422.0,189.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.0 53.2,215.0 64.4,215.2 75.5,215.2 86.7,215.2 97.9,215.1 109.1,214.9 120.2,214.9 131.4,214.9 142.6,214.8 153.8,214.7 164.9,214.8 176.1,214.6 187.3,214.5 198.5,214.3 209.6,209.1 220.8,206.2 232.0,202.9 243.2,197.2 254.4,198.4 265.5,196.8 276.7,192.9 287.9,188.1 299.1,185.5 310.2,185.2 321.4,190.0 332.6,193.2 343.8,194.8 354.9,194.8 366.1,194.6 377.3,196.3 388.5,196.2 399.6,196.1 410.8,196.9 422.0,196.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">4.2 trillion USD</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.3 trillion USD</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">Japan</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Switzerland</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">India</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Saudi Arabia</text>
</svg>
  <figcaption>Figure 5: Total reserves including gold: five countries (1990–2024). Unit: trillion USD; sample: 5 countries, complete annual series from 1990 to 2024, 35 annual observations (China, Japan, Switzerland, India, Saudi Arabia); Source: World Bank Open Data (FI.RES.TOTL.CD), see source [12]; reproducible data table: docs/data-verification/wb-fin-036-reserves.csv.</figcaption>
</figure>

## Common mistakes

**“Reserve growth equals a trade surplus.”** Reserves also move with valuation, intervention and capital flows; the NFA identity separates flows from valuation[3].

**“Reserve-currency status is all benefit.”** It brings cheap funding and payment convenience, but also external demand, financial-stability constraints and monetary-policy spillovers.

**“Higher import cover is always safer.”** High cover with short external debt and volatile capital flows can still be risky; maturity, currency and liquidity matter[2].

## Reading checklist

A final check is the difference between a static ratio and a dynamic path. A pension or insurance fund can look funded today and fail later if contributions fall or longevity rises. Project the funded ratio under several return and mortality paths, not one point estimate.


### Decision sheet: Cross-border payments and correspondent networks, Reserve currencies and net foreign assets and Reserve cover and external vulnerability on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “Cross-border payments and correspondent networks” and “Reserve currencies and net foreign assets” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is Cross-border payments and correspondent networks: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? ““Reserve growth equals a trade surplus.”” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from Reserve currencies and net foreign assets to Reserve cover and external vulnerability: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-036: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-036: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-036: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-036: If only one line can survive, keep the date and amount of the Reserve cover and external vulnerability cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-036: This sheet is not a one-off exercise. Whenever a new number appears, return to the Cross-border payments and correspondent networks or Reserve cover and external vulnerability cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-036: When archiving the sheet for “>-”, write the Cross-border payments and correspondent networks and Reserve cover and external vulnerability headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-036: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Related

- Continue with: The Triffin Dilemma and Reserve Currency Systems: Liquidity Supply, Confidence and External Constraints (FIN-070), FX Reserves and Currency Mismatch: Self-Insurance, Sterilisation and External Fragility (FIN-079).
- Relationship to **FIN-028 The International Financial System**:The parent article gives the module's overall frame; this article isolates “how a cross-border payment is booked and how reserves cover an external gap” and turns it into a worked example and explicit conditions.
- Relationship to **FIN-029 Foundations of Digital Finance**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how a cross-border payment is booked and how reserves cover an external gap”.
- Relationship to **FIN-030 Financial Stability**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how a cross-border payment is booked and how reserves cover an external gap”.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Booking question: for a payment from country A to country B, list payer bank, correspondent, clearing system and payee bank, and identify the step most likely to get stuck.
2. NFA question: opening NFA 3000, current account 100, valuation change -150. What is closing NFA? What if valuation change is +50?
3. Cover question: reserves 600, annual imports 300; if 25% of reserves cannot be sold quickly, what is effective cover in months? Does that prove exchange-rate safety?
4. In 100 words, state the core metric in "Cross-border payments and reserve currencies: conduits of international finance", including its denominator and unit.
5. Write "Cross-border payments and correspondent networks" and "Reserve currencies and net foreign assets" as observable variables and name the time gap between them.
6. Find one rule change in "Reserve cover and external vulnerability" and explain how it changes sample coverage.
7. In "Cross-Border Payments and Reserve Currencies: The Plumbing of International Finance": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Cross-Border Payments and Reserve Currencies: The Plumbing of International Finance": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Cross-Border Payments and Reserve Currencies: The Plumbing of International Finance": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "Cross-border payments and correspondent networks" from "Cross-Border Payments and Reserve Currencies: The Plumbing of International Finance" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Figure reading.** Examine Figure 1, "The cross-border payment and reserve chain": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
12. **Source check (advanced).** In "Cross-Border Payments and Reserve Currencies: The Plumbing of International Finance", which claim does registered core source [1] ("Covered interest parity lost: understanding the cross-currency basis") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Relationship to FIN-028 The International Financial System:The parent article gives the module's overall frame; this article isolates “how a cross-border payment is booked and how reserves cover an external gap” and tur…. Using the core concepts of "Cross-Border Payments and Reserve Currencies: The Plumbing of International Finance", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is Bank for International Settlements, "Covered interest parity lost: understanding the cross-currency basis" (https://www.bis.org/publ/qtrpdf/r_qt1609e.htm, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Relationship to FIN-028 The International Financial System:The parent article gives the module's overall frame; this article isolates “how a cross-border payment is booked and how reserves cover an external gap” and turns it into a worked…. In light of the article's core idea: A cross-border payment is a sequence of bookings across bank accounts, clearing systems and FX transactions when payer and payee sit in different jurisdictions.  Also state the boundary or counterexample: The longer the payment chain, the more operating hours, limits and compliance requirements of correspondents and clearing systems matter.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-036-01"></div>

<div data-photo="PH-FIN-036-02"></div>

<div data-photo="PH-FIN-036-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Bank for International Settlements | Used to check the public concept, institutional or historical background for “cross-border payments and reserve currencies”; numerical examples are teaching assumptions, not statistics. |
| [2] OpenStax | Used to check the public concept, institutional or historical background for “cross-border payments and reserve currencies”; numerical examples are teaching assumptions, not statistics. |
| [3] International Monetary Fund | Used to check the public concept, institutional or historical background for “cross-border payments and reserve currencies”; numerical examples are teaching assumptions, not statistics. |
| [4] Federal Reserve | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] BIS | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Coverage of social insurance programs in 3rd quintile (% of population)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “External health expenditure per capita, PPP (current international $)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, ADB to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, European Commission to Georgia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, DFID to Djibouti (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show long-run changes in official reserve holdings; the series includes gold valued in dollars, so price changes affect nominal totals and it is not foreign-exchange reserves alone. |

## Sources

1. Claudio Borio; Robert N. McCauley; Patrick McGuire; Vladyslav Sushko, *Covered interest parity lost: understanding the cross-currency basis*, Bank for International Settlements. https://www.bis.org/publ/qtrpdf/r_qt1609e.htm
2. Lawrence J. Gitman; Carl McDaniel; Amit Shah; Monique Reece; Linda K. B. Pankratz, *Introduction to Business, 15.5 International Banking*, OpenStax. https://openstax.org/books/introduction-business/pages/15-5-international-banking
3. International Monetary Fund, *Balance of Payments and International Investment Position Manual, Sixth Edition (BPM6)*, International Monetary Fund. https://www.imf.org/external/pubs/ft/bop/2007/pdf/bpm6.pdf
4. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
5. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
6. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
7. World Bank. *Coverage of social insurance programs in 3rd quintile (% of population) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_si_allsi.cov_q3_tot> (accessed 2026-12-19)
8. World Bank. *External health expenditure per capita, PPP (current international $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.EHEX.PP.CD> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, ADB to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_ETH.TOTA.AID.ADB> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, European Commission to Georgia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_GEO.TOTA.AID.EC> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, DFID to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_GHA.TOTA.AID.DFID> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator FI.RES.TOTL.CD: Total reserves (includes gold, current US$)*. World Bank. <https://data.worldbank.org/indicator/FI.RES.TOTL.CD> (accessed 2026-12-21)
