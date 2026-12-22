---
lang: en
title: 'Financial Intermediation and Direct Financing: How Savings Become Investment'
slug: financial-intermediation-and-funding-flows
summary: >-
  Finance is not money breeding money. It rearranges scattered savings, risks
  and maturities and sends them to projects that need funding. Direct financing
  puts users of funds in front of investors; indirect financing has banks and
  other intermediaries collect deposits first and lend afterwards. The two
  routes allocate cost, information and risk differently.
---


## Definition

**Financial intermediation** is the process that turns savings in surplus units into funds that deficit units can use. Households, firms and governments can be surplus and deficit units at the same time; the financial system repackages maturity, size, credit and risk so that “I do not need the money now” can meet “I need it now”[1]. **Direct financing** has the user of funds issue shares, bonds or fund units directly to investors. **Indirect financing** has banks, insurers or funds raise money from savers first and then deploy it to users.

This article does not rank one route above the other. It puts both on one flow table: who supplies the funds, who bears credit risk, who earns the spread, and when an intermediary is cheaper than a direct match.

## Intuition

Think of the financial system as a water network. Savings are water scattered across thousands of households; investment is a factory that needs steady pressure. Direct financing is the factory connecting a pipe to each household: it removes the pumping station but must judge every household’s volume and quality. Indirect financing is a pumping station that collects the water, then sends it through the factory’s pipe: the station bears leakage and mismatch cost.

The intermediary is not there to “add a fee”. It does three things a direct match struggles to do: aggregate small savings into large amounts, convert short deposits into long loans, and use specialist review to reduce information asymmetry. Its spread is a charge for these three services and a payment for bearing risk[2].

## Formal expression

Let saving by surplus units be \(S\), investment by deficit units be \(I\), the intermediary’s operating and credit cost be \(c\), the deposit rate be \(r_D\) and the lending rate be \(r_L\). The net spread is:

$$
s = r_L - r_D - c
$$

Here \(c\) includes customer acquisition, systems, staff, bad debt and capital use. If credit loss is shown separately:

$$
s = r_L - r_D - c_{op} - p\,L
$$

\(c_{op}\) is operating cost, \(p\) is default probability and \(L\) is loss given default. Spread is not the same as profit; it must cover cost first, and only the remainder is a return on capital.

| Symbol | Meaning | Convention in this article |
|---|---|---|
| \(S\) | Saving flow | Funds available from surplus units |
| \(I\) | Investment flow | Funds used by deficit units |
| \(r_L-r_D\) | Gross spread | Before operating and credit cost |
| \(c\) | Intermediary cost | Operations, acquisition, capital and bad debt |

## When it applies

- Intermediation adds value when savers and users cannot directly match maturity, size and risk.
- The intermediary needs stable, relatively cheap funding; otherwise maturity mismatch becomes liquidity risk.
- The higher the information asymmetry, the more valuable specialist review and monitoring become; review changes risk sharing but does not remove all risk.
- Direct financing fits standardised assets whose investors can price the risk; complex or relationship-based assets usually still need intermediaries.
- Capital rules, deposit insurance and lender-of-last-resort arrangements change intermediary cost, so book spread alone is incomplete.

## Example and calculation

Suppose a bank raises 100 units of deposits at 2.0%, lends 100 units at 6.0%, and incurs 1.0 unit of operating cost and 0.8 unit of expected credit loss. Gross spread is \(6.0\%-2.0\%=4.0\%\); after operating and credit cost, net spread is \(4.0\%-1.0\%-0.8\%=2.2\%\).

| Item | Value | Note |
|---|---|---|
| Deposit rate | 2.0% | Price paid to savers |
| Lending rate | 6.0% | Price paid by borrowers |
| Operating and credit cost | 1.8% | 1.0% operations + 0.8% expected loss |
| Net spread | 2.2% | What remains after cost |

If default probability rises from 2% to 5% and loss given default stays at 40%, expected credit loss rises from 0.8% to 2.0%, and net spread falls to 1.0%. At the same lending rate, higher risk eats the intermediary’s buffer first; it is not automatically pushed onto depositors.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-fin-033-1-title fig-fin-033-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-033-1-title">The intermediation chain from saving to investment</title>
    <desc id="fig-fin-033-1-desc">Household saving 30 30, Intermediary converts 28 28, Firm investment 28 28. A 4.0% gross spread minus 1.0% operations and 0.8% credit loss leaves 2.2%. If loss rises to 2.0%, only 1.0% remains. Units: percent and funding units; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">S = 30; I = 28; net spread s = rL − rD − c</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Household saving 30</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">30</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">scattered, short-term</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">safety-seeking</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Intermediary converts 28</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">28</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">aggregation, maturity</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">review and pricing</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Firm investment 28</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">28</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">long-term, concentrated</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">project risk</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Spread covers cost before capital return</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">A 4.0% gross spread minus 1.0% operations and 0.8% credit loss leaves 2.2%. If loss rises to 2.0%, only 1.0% remains. Units: percent and funding units; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Household saving 30, Intermediary converts 28, Firm investment 28. A 4.0% gross spread minus 1.0% operations and 0.8% credit loss leaves 2.2%. If loss rises to 2.0%, only 1.0% remains. Units: percent and funding units; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-033-2-title fig-fin-033-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-033-2-title">Deposit-lending spread example: 100 units</title>
    <desc id="fig-fin-033-2-desc">Deposit-lending spread example: 100 units. Depositor side: Deposit 100, Deposit rate 2.0%, Depositor return 2.0; Borrower side: Loan 100, Loan rate 6.0%, Borrower cost 6.0. Operating cost 1.0 and expected credit loss 0.8; net spread 2.2 equals a 4.0 gross spread minus 1.8 cost. Units: funding units and percent; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">net spread = 6.0% − 2.0% − 1.0% − 0.8% = 2.2%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Depositor side</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Deposit</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">100</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Deposit rate</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2.0%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Depositor return</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2.0</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Borrower side</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Loan</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">100</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Loan rate</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.0%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Borrower cost</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.0</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Operating cost 1.0 and expected credit loss 0.8; net spread 2.2 equals a 4.0 gross spread minus 1.8 cost. Units: funding units and percent; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Deposit-lending spread example: 100 units. Depositor side: Deposit 100, Deposit rate 2.0%, Depositor return 2.0; Borrower side: Loan 100, Loan rate 6.0%, Borrower cost 6.0. Operating cost 1.0 and expected credit loss 0.8; net spread 2.2 equals a 4.0 gross spread minus 1.8 cost. Units: funding units and percent; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-033-3-title fig-fin-033-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-033-3-title">Direct versus indirect financing</title>
    <desc id="fig-fin-033-3-desc">Direct versus indirect financing. Direct financing: Funding source investor, Risk bearing investor, Key cost disclosure and underwriting; Indirect financing: Funding source depositor, Risk bearing intermediary capital, Key cost screening and capital. Either route can be cheaper; it depends on transparency, standardisation and who prices the risk. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Direct financing</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Funding source</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">investor</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Risk bearing</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">investor</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Key cost</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">disclosure and underwriting</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Indirect financing</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Funding source</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">depositor</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Risk bearing</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">intermediary capital</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Key cost</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">screening and capital</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Either route can be cheaper; it depends on transparency, standardisation and who prices the risk. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Direct versus indirect financing. Direct financing: Funding source investor, Risk bearing investor, Key cost disclosure and underwriting; Indirect financing: Funding source depositor, Risk bearing intermediary capital, Key cost screening and capital. Either route can be cheaper; it depends on transparency, standardisation and who prices the risk. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-033-4-title fig-fin-033-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-033-4-title">6 conditions for financial intermediation</title>
    <desc id="fig-fin-033-4-desc">6 conditions for financial intermediation. Maturity mismatch; Size mismatch; High information asymmetry; Risk needs diversification; Stable funding base; Regulation is bearable. If any condition fails, direct trading or a non-intermediated structure may fit better; whether to use an intermediary is not an ideological choice. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check these 6 before deciding whether an intermediary is needed</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Maturity mismatch</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">short deposits, long loans</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Size mismatch</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">small savings into large pools</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">High information asymmetry</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">review and monitoring add value</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Risk needs diversification</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">pooling lowers single exposure</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Stable funding base</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">otherwise mismatch becomes a run</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Regulation is bearable</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">capital, insurance and access</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If any condition fails, direct trading or a non-intermediated structure may fit better; whether to use an intermediary is not an ideological choice. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for financial intermediation. Maturity mismatch; Size mismatch; High information asymmetry; Risk needs diversification; Stable funding base; Regulation is bearable. If any condition fails, direct trading or a non-intermediated structure may fit better; whether to use an intermediary is not an ideological choice. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-033-turnover-ratio-5-en-t wbf-fin-033-turnover-ratio-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-033-turnover-ratio-5-en-t">Stock market turnover ratio: five countries (2003–2024)</title>
<desc id="wbf-fin-033-turnover-ratio-5-en-d">World Bank stocks traded turnover ratio of domestic shares (value traded as a share of average market capitalisation); complete annual observations for five countries from 2003 to 2024 (22 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,199.4 60.1,185.8 78.2,191.6 96.3,190.4 114.4,176.4 132.5,148.6 150.6,148.8 168.7,153.7 186.8,157.1 204.9,178.1 223.0,157.3 241.0,155.8 259.1,56.7 277.2,137.9 295.3,156.3 313.4,153.2 331.5,150.9 349.6,135.3 367.7,127.5 385.8,126.2 403.9,129.9 422.0,121.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,186.4 60.1,184.8 78.2,172.5 96.3,170.9 114.4,150.2 132.5,82.3 150.6,145.8 168.7,152.5 186.8,133.5 204.9,164.9 223.0,177.3 241.0,173.8 259.1,167.8 277.2,192.6 295.3,185.1 313.4,169.2 331.5,188.4 349.6,191.2 367.7,192.7 385.8,187.3 403.9,199.2 422.0,201.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,198.2 60.1,191.8 78.2,192.6 96.3,184.0 114.4,172.4 132.5,155.8 150.6,184.8 168.7,186.7 186.8,180.3 204.9,192.1 223.0,178.8 241.0,187.0 259.1,185.9 277.2,188.9 295.3,193.3 313.4,184.1 331.5,197.0 349.6,192.8 367.7,191.9 385.8,187.6 403.9,189.5 422.0,184.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,192.8 60.1,191.2 78.2,188.3 96.3,184.0 114.4,171.5 132.5,93.0 150.6,177.3 168.7,189.2 186.8,179.2 204.9,196.4 223.0,202.1 241.0,200.3 259.1,196.4 277.2,199.6 295.3,203.6 313.4,193.3 331.5,203.1 349.6,197.7 367.7,204.5 385.8,201.9 403.9,209.2 422.0,210.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,193.8 60.1,194.0 78.2,199.3 96.3,200.9 114.4,206.4 132.5,179.8 150.6,198.9 168.7,204.8 186.8,205.1 204.9,209.9 223.0,210.1 241.0,210.1 259.1,209.8 277.2,209.7 295.3,209.4 313.4,215.3 331.5,206.4 349.6,200.6 367.7,203.2 385.8,208.5 403.9,210.2 422.0,203.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">516.3 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-5.6 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2003</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: Stock market turnover ratio: five countries (2003–2024). Unit: %; sample: 5 countries, complete annual series from 2003 to 2024, 22 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (CM.MKT.TRNR), see source [12]; reproducible data table: docs/data-verification/wb-fin-033-turnover-ratio.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-033-bank-credit-private-6-en-t wbf-fin-033-bank-credit-private-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-033-bank-credit-private-6-en-t">Domestic credit to private sector by banks (% of GDP): five countries (2001–2023)</title>
<desc id="wbf-fin-033-bank-credit-private-6-en-d">World Bank annual domestic credit to the private sector by banks as a share of GDP; complete annual observations for five countries from 2001 to 2023 (23 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,136.5 59.3,129.4 76.5,121.6 93.8,128.4 111.1,134.9 128.4,137.5 145.6,140.9 162.9,144.6 180.2,123.0 197.5,120.9 214.7,124.1 232.0,118.6 249.3,113.5 266.5,107.9 283.8,96.1 301.1,92.6 318.4,93.7 335.6,90.8 352.9,83.7 370.2,67.0 387.5,72.5 404.7,64.4 422.0,56.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,194.1 59.3,193.9 76.5,192.8 93.8,191.0 111.1,189.1 128.4,187.2 145.6,185.0 162.9,184.8 180.2,190.4 197.5,192.0 214.7,193.6 232.0,194.3 249.3,195.2 266.5,194.7 283.8,193.4 301.1,192.3 318.4,192.2 335.6,192.5 352.9,192.1 370.2,190.6 387.5,194.1 404.7,193.2 422.0,195.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,140.9 59.3,147.7 76.5,151.3 93.8,153.9 111.1,150.6 128.4,149.7 145.6,149.6 162.9,149.3 180.2,144.3 197.5,147.6 214.7,146.8 232.0,146.2 249.3,143.5 266.5,143.8 283.8,145.4 301.1,143.6 318.4,141.6 335.6,141.3 352.9,137.6 370.2,127.8 387.5,129.5 404.7,128.8 422.0,130.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,133.9 59.3,135.0 76.5,136.6 93.8,140.0 111.1,141.3 128.4,144.6 145.6,149.4 162.9,149.5 180.2,148.1 197.5,158.0 214.7,161.5 232.0,162.6 249.3,164.1 266.5,167.0 283.8,168.2 301.1,169.0 318.4,169.3 335.6,168.8 352.9,167.6 370.2,162.4 387.5,163.7 404.7,164.9 422.0,168.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 59.3,211.7 76.5,212.3 93.8,207.8 111.1,204.0 128.4,200.5 145.6,198.6 162.9,194.7 180.2,196.1 197.5,193.7 214.7,193.0 232.0,192.4 249.3,191.9 266.5,192.4 283.8,192.4 301.1,205.9 318.4,205.9 335.6,205.2 352.9,205.3 370.2,203.3 387.5,207.2 404.7,206.0 422.0,203.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">202.5 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">15.7 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2001</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: Domestic credit to private sector by banks (% of GDP): five countries (2001–2023). Unit: % of GDP; sample: 5 countries, complete annual series from 2001 to 2023, 23 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (FD.AST.PRVT.GD.ZS), see source [13]; reproducible data table: docs/data-verification/wb-fin-033-bank-credit-private.csv.</figcaption>
</figure>

## Common mistakes

**“An intermediary is just an extra fee.”** The fee pays for aggregation, maturity transformation and risk review. If a platform or fund performs those functions, the cost changes its name; it does not disappear[2].

**“Direct financing is always cheaper.”** It removes the bank spread, but the issuer bears underwriting, rating, investor-relations and disclosure cost. The less transparent the asset, the higher those costs[3].

**“Deposits carry no risk.”** Deposit insurance and supervision reduce run risk, but real purchasing power still depends on rates, inflation and the institution’s soundness. What is protected is the nominal claim, not its purchasing power.

### Decision sheet: Financial functions and surplus/deficit units, Direct and indirect financing and Intermediary spread, information and risk bearing on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “Financial functions and surplus/deficit units” and “Direct and indirect financing” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is Financial functions and surplus/deficit units: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? ““An intermediary is just an extra fee.”” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from Direct and indirect financing to Intermediary spread, information and risk bearing: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-033: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-033: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-033: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-033: If only one line can survive, keep the date and amount of the Intermediary spread, information and risk bearing cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-033: This sheet is not a one-off exercise. Whenever a new number appears, return to the Financial functions and surplus/deficit units or Intermediary spread, information and risk bearing cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-033: When archiving the sheet for “Financial Intermediation and Direct Financing: How Savings Become Investment”, write the Financial functions and surplus/deficit units and Intermediary spread, information and risk bearing headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-033: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Related

- Relationship to **FIN-025 Introduction to Finance**:The parent article gives the module's overall frame; this article isolates “how savings pass through intermediaries into investment, and who bears the spread” and turns it into a worked example and explicit conditions.
- Relationship to **FIN-012 Interest-Rate Types and Conventions**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how savings pass through intermediaries into investment, and who bears the spread”.
- Relationship to **FIN-027 Insurance and Pension Systems**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how savings pass through intermediaries into investment, and who bears the spread”.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Flow question: an economy has household saving of 30 and firm investment of 28. Using this article’s convention, who supplies the 2 gap, and is that 2 equal to “intermediary profit”?
2. Spread question: deposit rate 1.5%, lending rate 5.5%, operating cost 0.9% and expected credit loss 0.6%. What is the net spread? What happens if credit loss doubles?
3. Conditions question: an opaque small firm wants to issue bonds directly and bypass banks. List three factors that would raise its direct financing cost, and explain where an intermediary remains hard to replace.
4. In 100 words, state the core metric in "Financial intermediation and direct financing: how savings turn into investments", including its denominator and unit.
5. Write "Financial functions and surplus/deficit units" and "Direct and indirect financing" as observable variables and name the time gap between them.
6. Find one rule change in "Intermediary spread, information and risk bearing" and explain how it changes sample coverage.
7. In "Financial Intermediation and Direct Financing: How Savings Become Investment": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Financial Intermediation and Direct Financing: How Savings Become Investment": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Financial Intermediation and Direct Financing: How Savings Become Investment": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Source check.** Return to source [1], Principles of Finance 2e, 1 Why It Matters, and locate one checkable fact about "Financial functions and surplus/deficit units" used in "Financial Intermediation and Direct Financing: How Savings Become Investment". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
11. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Financial functions and surplus/deficit units".
12. **Source check (advanced).** In "Financial Intermediation and Direct Financing: How Savings Become Investment", which claim does registered core source [1] ("Principles of Finance 2e, 1 Why It Matters") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Relationship to FIN-025 Introduction to Finance:The parent article gives the module's overall frame; this article isolates “how savings pass through intermediaries into investment, and who bears the spread” and turns it…. Using the core concepts of "Financial Intermediation and Direct Financing: How Savings Become Investment", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 1 Why It Matters" (https://openstax.org/books/principles-finance-2e/pages/1-why-it-matters, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Relationship to FIN-025 Introduction to Finance:The parent article gives the module's overall frame; this article isolates “how savings pass through intermediaries into investment, and who bears the spread” and turns it into a worked examp…. In light of the article's core idea: Financial intermediation is the process that turns savings in surplus units into funds that deficit units can use.  Also state the boundary or counterexample: Intermediation adds value when savers and users cannot directly match maturity, size and risk.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-033-01"></div>

<div data-photo="PH-FIN-033-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Used to check the public concept, institutional or historical background for “financial intermediation and funding flows”; numerical examples are teaching assumptions, not statistics. |
| [2] OpenStax | Used to check the public concept, institutional or historical background for “financial intermediation and funding flows”; numerical examples are teaching assumptions, not statistics. |
| [3] OpenStax | Used to check the public concept, institutional or historical background for “financial intermediation and funding flows”; numerical examples are teaching assumptions, not statistics. |
| [4] BIS | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “B-READY: Financial Services Pillar 2: Accessibility of Information in Credit Infrastructure” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Number of parallel implementation units, education sector” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Portfolio Investment, net (BoP, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Switzerland (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Czechia (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show trading activity and direct-finance participation; high turnover can reflect speculation and high-frequency trading and does not imply more efficient financing or higher investor returns. |
| [13] World Bank | Used to show bank credit to the private sector as a share of GDP in five countries as context for the scale of financial intermediation; it is not the share of direct finance or a measure of savings-conversion efficiency. |

## Sources

1. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 1 Why It Matters*, OpenStax. https://openstax.org/books/principles-finance-2e/pages/1-why-it-matters
2. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 1.5 Markets and Participants*, OpenStax. https://openstax.org/books/principles-finance-2e/pages/1-5-markets-and-participants
3. Lawrence J. Gitman; Carl McDaniel; Amit Shah; Monique Reece; Linda K. B. Pankratz, *Introduction to Business, 15.3 U.S. Financial Institutions*, OpenStax. https://openstax.org/books/introduction-business/pages/15-3-u-s-financial-institutions
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *B-READY: Financial Services Pillar 2: Accessibility of Information in Credit Infrastructure — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.FS.P2> (accessed 2026-12-19)
8. World Bank. *Number of parallel implementation units, education sector — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.5_PIU> (accessed 2026-12-19)
9. World Bank. *Portfolio Investment, net (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BN.KLT.PTXL.CD> (accessed 2026-12-19)
10. World Bank. *Net bilateral aid flows from DAC donors, Switzerland (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.CHEL.CD> (accessed 2026-12-19)
11. World Bank. *Net bilateral aid flows from DAC donors, Czechia (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.CZEL.CD> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator CM.MKT.TRNR: Stocks traded, turnover ratio of domestic shares (%)*. World Bank. <https://data.worldbank.org/indicator/CM.MKT.TRNR> (accessed 2026-12-21)
13. World Bank. *World Bank Open Data indicator FD.AST.PRVT.GD.ZS: Domestic credit to private sector by banks (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/FD.AST.PRVT.GD.ZS> (accessed 2026-12-21)
