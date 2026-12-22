---
lang: en
title: 'Constraints on Credit Creation: Capital, Liquidity and Loan Demand'
slug: credit-creation-constraints-capital-liquidity-loan-demand
summary: >-
  Banks do not simply 'take deposits and lend'; they create credit under three
  constraints: capital, liquidity and loan demand. This article uses a T-account
  and a capital-ratio example to explain why the same deposit lets one bank lend
  90 yuan and another only 60.
---


## Definition and intuition

**Credit creation** means banks create deposits when they lend. A 100-yuan loan adds 100 yuan to the borrower's deposit account: a loan on the asset side and a deposit on the liability side, without needing 100 yuan of deposits first.

Banks cannot create credit without limit. Three constraints bind: **capital** (loss absorption and capital adequacy), **liquidity** (withdrawals and settlement, liquidity coverage) and **loan demand** (whether firms and households want to borrow). Capital and liquidity are supply constraints; loan demand is a demand constraint. When both are tight, the credit gap is largest[1][2].

**Capital adequacy** = capital / risk-weighted assets. Higher risk weights mean less lending per unit of capital. **Liquidity coverage** = high-quality liquid assets / 30-day net outflow; it constrains a bank's ability to withstand withdrawals under stress.

## T-account

Suppose a bank starts with 10 yuan of capital, 90 yuan of deposits and 100 yuan of cash. It makes an 80-yuan loan: assets gain 80 of loans and lose 80 of cash; liabilities gain 80 of deposits. The balance sheet becomes 80 loans, 20 cash, 170 deposits and 10 capital.

With a 100% risk weight, capital adequacy is 10/80 = 12.5%, above the 10% requirement, so the bank can lend more. Another 20 yuan of lending brings loans to 100 and capital adequacy to 10%, exactly at the limit; more lending breaches it.

Liquidity coverage also matters: if 30-day net outflow is 20 yuan, high-quality liquid assets must be at least 20; the 20 yuan of cash just covers it. Whichever constraint binds first sets the lending ceiling. All numbers are teaching assumptions.

## Formal expression and worked example

Two banks each have 100 yuan of deposits and 10 yuan of capital. Bank A has a 50% risk weight and a 10% capital requirement, so its theoretical loan ceiling is `10/(0.10×0.50)=200 yuan`; Bank B has a 100% risk weight, so its ceiling is `10/(0.10×1.00)=100 yuan`. With the same capital, A can lend more low-risk loans.

If A's loan demand is only 80 yuan, its 200-yuan supply ceiling is irrelevant; if B's demand is 150 yuan but capital supports only 100, the 50-yuan gap is a supply constraint. To judge a credit gap, read demand first, then capital and liquidity.

In a downturn, expected defaults rise and banks tighten standards; even with adequate capital, supply falls. That is the difference between a **capital constraint** (regulatory floor) and **risk appetite** (the bank's own choice)[3][4].

## Figures

A practical test is to compare credit growth with loan demand surveys and collateral prices. If supply is easy but demand is weak, credit growth is not evidence of a healthy cycle.

<figure>
<svg role="img" aria-labelledby="fig-credit-creation-constraints-capital-liquidity-loan-demand-1-title fig-credit-creation-constraints-capital-liquidity-loan-demand-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-credit-creation-constraints-capital-liquidity-loan-demand-1-title">Constraint chain of bank credit creation</title>
<desc id="fig-credit-creation-constraints-capital-liquidity-loan-demand-1-desc">Four steps: deposits, loans, capital constraint, liquidity constraint.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Three constraints on credit creation</text>
<text x="24" y="54" font-size="11" text-anchor="start">Deposits, loans, capital, liquidit</text>
<text x="24" y="68" font-size="11" text-anchor="start">y; capital and liquidity set the s</text>
<text x="24" y="82" font-size="11" text-anchor="start">upply ceiling.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Deposits</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">90 yuan</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Loans</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">80 yuan</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Capital</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">10 yuan</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Liquidity</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">20 yuan</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: constraint chain of bank credit creation; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-credit-creation-constraints-capital-liquidity-loan-demand-2-title fig-credit-creation-constraints-capital-liquidity-loan-demand-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-credit-creation-constraints-capital-liquidity-loan-demand-2-title">Capital and risk weights set the ceiling</title>
<desc id="fig-credit-creation-constraints-capital-liquidity-loan-demand-2-desc">With the same 10 yuan of capital, 50% and 100% risk weights give 200 and 100 yuan ceilings.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Loan ceilings for two banks</text>
<text x="24" y="54" font-size="11" text-anchor="start">Bank A has a 50% risk weight and a</text>
<text x="24" y="68" font-size="11" text-anchor="start"> 200-yuan ceiling; B has 100% and </text>
<text x="24" y="82" font-size="11" text-anchor="start">a 100-yuan ceiling.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">A ceiling</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">200</text>
<text x="20" y="145" font-size="12">A demand</text>
<rect x="178" y="126" width="144" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">80</text>
<text x="20" y="193" font-size="12">B ceiling</text>
<rect x="178" y="174" width="180" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">100</text>
<text x="20" y="241" font-size="12">B demand</text>
<rect x="178" y="222" width="270" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">150</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: yuan.</text>
</g>
</svg>
<figcaption>Figure 2: capital and risk weights set the ceiling; teaching assumptions, unit yuan.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-credit-creation-constraints-capital-liquidity-loan-demand-3-title fig-credit-creation-constraints-capital-liquidity-loan-demand-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-credit-creation-constraints-capital-liquidity-loan-demand-3-title">Two-dimensional matrix of credit states</title>
<desc id="fig-credit-creation-constraints-capital-liquidity-loan-demand-3-desc">Axes: capital adequacy and loan demand; quadrants map to asset shortage, normal, supply gap and demand gap.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four credit states by capital and demand</text>
<text x="24" y="54" font-size="11" text-anchor="start">Ample capital with weak demand is </text>
<text x="24" y="68" font-size="11" text-anchor="start">an asset shortage; tight capital w</text>
<text x="24" y="82" font-size="11" text-anchor="start">ith strong demand is a credit gap.</text>
<text x="40" y="68" font-size="11">Ample capital</text>
<text x="40" y="286" font-size="11">Tight capital</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Weak demand</text>
<text x="500" y="314" font-size="11" text-anchor="middle">Strong demand</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Asset shortage</text>
<text x="108" y="130" font-size="11" text-anchor="start">Ample capital, weak demand</text>
<text x="108" y="170" font-size="11" font-weight="700">Cannot lend out</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Normal</text>
<text x="350" y="130" font-size="11" text-anchor="start">Ample capital, strong demand</text>
<text x="350" y="170" font-size="11" font-weight="700">Equilibrium</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Supply gap</text>
<text x="108" y="244" font-size="11" text-anchor="start">Tight capital, strong demand</text>
<text x="108" y="284" font-size="11" font-weight="700">Credit rationing</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Demand gap</text>
<text x="350" y="244" font-size="11" text-anchor="start">Tight capital, weak demand</text>
<text x="350" y="284" font-size="11" font-weight="700">Both cold</text>
</g>
</svg>
<figcaption>Figure 3: two-dimensional matrix of credit states; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links deposits, loans, capital and liquidity into credit creation. Figure 2 compares loan ceilings for two banks with the same capital. Figure 3 uses capital adequacy and loan demand axes to mark four credit states. All numbers are teaching assumptions.

## Conditions and boundaries

**Boundary 1: capital is not the only constraint.** Liquidity coverage, leverage ratios, large-exposure limits and provisioning also restrict lending; different banks bind on different constraints.

**Boundary 2: loan demand can disappear.** If firms do not invest and households do not buy homes, banks cannot lend even with ample funds; monetary easing cannot force borrowing.

**Boundary 3: shadow banking bypasses some constraints.** Off-balance-sheet vehicles, wealth products and other channels relocate credit creation, but bring new maturity and liquidity risks.

**Boundary 4: capital definitions differ.** Common equity, additional Tier 1 and Tier 2 capital have different loss-absorption capacity; comparing banks on one ratio is not enough.

## Common mistakes

**Mistake 1: deposits come before loans.** Lending creates deposits; capital and liquidity, not deposits, are the prior constraint.

**Mistake 2: a higher capital ratio means more lending.** High capital with weak loan demand may not lend more; risk weights and liquidity also bind.

**Mistake 3: central-bank liquidity means bank lending.** The central bank supplies reserves, but banks face capital, liquidity and risk appetite; monetary easing is not credit easing.

## Deeper note: which constraint binds first when all three tighten

Capital, liquidity and loan demand are not parallel lines; they take turns as the binding constraint. In expansions, demand is strong and defaults low, so capital usually binds first; under stress, liquidity tightens first and banks with adequate capital still refuse to lend; in recessions, demand disappears and a high supply ceiling is irrelevant. To analyse a credit gap, first identify which line is active.

**Capital has a numerator and a denominator.** The denominator is risk-weighted assets: the same capital supports more loans when risk weights are low, and banks can 'save' capital by securitising loans or shifting to lower-risk assets. The numerator is the capital ratio: retained profits, issuance or dividend cuts add capital, but slowly. In crises both worsen at once and banks shrink balance sheets.

**Liquidity is about maturity mismatch.** LCR requires high-quality liquid assets to cover 30-day net outflows; NSFR requires stable funding for assets over one year. Deposit outflows, wholesale funding rollover stress or triggered off-balance-sheet commitments can tighten liquidity suddenly. The 2023 regional-bank problem was not insufficient capital but uninsured deposit outflows and bond losses that turned liquidity overnight.

**Loan demand is the forgotten constraint.** Bank surveys often show 'tighter standards' and 'weaker demand' together; if demand is the main driver, relaxing capital and liquidity may not restore credit. Japan in the 1990s and the euro area in the 2010s both had 'banks with money, firms not borrowing'.

**Policy implication**: capital instruments repair solvency, liquidity instruments buy time, and demand-side tools (fiscal transfers, guarantees, rate cuts) restore willingness to borrow. Mismatching the three produces 'liquidity injected, credit still flat'.

## Measurement and policy sequencing

**Credit gaps** are judged by three cross-checks: the credit-to-GDP gap, bank lending-standard surveys, and the relative move in corporate bond versus loan rates. If credit growth lags nominal GDP, standards tighten and the bond market closes to low-rated issuers, supply constraints are active; if standards are unchanged and rates fall but credit stays weak, demand is the problem.

**Look at capital quality, not just the ratio.** Common equity tier 1, additional tier 1 and tier 2 have different loss-absorbing capacity; the same headline ratio with large deferred-tax assets or goodwill is weaker in truth. Compare CET1 and leverage ratios, not only total capital.

**Liquidity metrics have maturity blind spots.** LCR covers 30 days and NSFR one year, but a run can happen in hours; with concentrated or uninsured funding, a passing LCR can deteriorate fast under stress. Liquidity management needs concentration, collateral availability and intraday funding.

**Policy sequencing**: repair solvency first (capital injection, restructuring), then provide liquidity (discount window, repo facilities), then address demand (fiscal transfers, guarantees, rate cuts). Reversing the order sends liquidity to insolvent institutions or asks demand policy to work with unwilling banks.

**A common misuse** equates a reserve-requirement cut with credit expansion. A cut releases reserves, but with capital, risk appetite or demand constraints, credit need not grow; it lowers funding cost rather than creating loans directly.

## Further reading

Bernanke's 1983 paper brought financial frictions into credit-contraction analysis: deteriorating bank asset quality raises external finance costs and amplifies investment cuts. Kashyap and Stein's work on bank capital and lending extends the capital constraint from regulation to market funding conditions: a undercapitalised bank may be constrained by funding markets even if it wants to lend.

Bernanke and Gertler's financial-accelerator model adds that falling collateral values raise risk premia, and the resulting credit contraction pushes collateral values down further, creating negative feedback. Read these works with the three constraints - capital, liquidity, demand - and each channel's crisis amplification becomes visible. One caution: these models describe mechanisms, not magnitudes; the size of amplification depends on the banking structure, deposit insurance and policy response in each episode, so calibrate before applying them to a specific country or crisis.

## What would change the conclusion

Credit-creation conclusions depend on which constraint binds first:

1. **Capital binds first.** If bank capital is short, ample reserves do not expand credit; the constraint is capital, not reserves.
2. **Liquidity binds first.** If LCR/NSFR tighten, banks hold more high-quality liquid assets and lend less.
3. **Shadow banking bypasses.** If credit is created through non-banks and off-balance vehicles, reserve requirements do not bind directly and the monitoring perimeter must widen.

## Reading supplement

Credit creation has a demand side. Capital and liquidity do not force firms to borrow; if expected returns are low and inventories high, easier bank standards create low-quality credit. Read the credit cycle with bank supply, firm demand, household income and collateral prices together; reserves or capital ratios alone mislead.

<figure>
  <svg role="img" aria-labelledby="fig-fin-041-4-boundary-title fig-fin-041-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-fin-041-4-boundary-title">Four boundary conditions</title>
    <desc id="fig-fin-041-4-boundary-desc">At least three of four conditions—Bank credit creation, Capital and liquidity constraints, Data definition, Time window—must hold before extending the conclusion; with fewer than three it remains a hypothesis. Teaching illustration; unit: conditions.</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Boundary check: at least 3 of 4 conditions</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Bank credit creation</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Capital and liquidity constraints</text>
    <text x="254" y="122" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="14" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">03</text>
    <text x="26" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Data definition</text>
    <text x="26" y="204" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="242" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">04</text>
    <text x="254" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Time window</text>
    <text x="254" y="204" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="14" y="238" width="432" height="40" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="26" y="263" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Count: 0–2 = hypothesis; 3–4 = extendable</text>
    <text x="14" y="312" font-size="8.6" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary: 3/4 conditions must hold (illustrative); sample: teaching assumption; units: conditions</text>
</svg>
  <figcaption>Figure 4:At least three of four conditions—Bank credit creation, Capital and liquidity constraints, Data definition, Time window—must hold before extending the conclusion; with fewer than three it remains a hypothesis. Teaching illustration; unit: conditions.; sample: teaching assumption (FIN-041); units: as labelled in the figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-041-claims-govt-5-en-t wbf-fin-041-claims-govt-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-041-claims-govt-5-en-t">Claims on central government (% of GDP): five countries (2001–2023)</title>
<desc id="wbf-fin-041-claims-govt-5-en-d">World Bank claims on central government and other government sectors as a share of GDP; complete annual observations for five countries from 2001 to 2023 (23 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,204.7 59.3,203.6 76.5,205.1 93.8,205.0 111.1,206.6 128.4,207.8 145.6,204.2 162.9,205.5 180.2,205.4 197.5,206.3 214.7,206.0 232.0,205.3 249.3,206.5 266.5,206.2 283.8,200.3 301.1,192.6 318.4,189.5 335.6,186.7 352.9,184.6 370.2,180.4 387.5,180.4 404.7,176.6 422.0,172.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,194.2 59.3,192.6 76.5,193.2 93.8,194.4 111.1,195.2 128.4,195.4 145.6,195.2 162.9,196.0 180.2,191.6 197.5,189.7 214.7,180.5 232.0,180.0 249.3,179.0 266.5,177.5 283.8,177.9 301.1,175.0 318.4,173.7 335.6,174.1 352.9,171.8 370.2,160.7 387.5,150.7 404.7,161.2 422.0,162.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,159.9 59.3,150.6 76.5,139.9 93.8,134.8 111.1,136.3 128.4,138.7 145.6,140.1 162.9,130.8 180.2,113.3 197.5,106.1 214.7,96.7 232.0,89.4 249.3,82.6 266.5,74.8 283.8,75.7 301.1,70.7 318.4,69.7 335.6,70.0 352.9,66.3 370.2,56.7 387.5,60.5 404.7,64.9 422.0,66.6"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,211.4 59.3,211.9 76.5,212.6 93.8,211.8 111.1,213.0 128.4,214.1 145.6,214.9 162.9,215.3 180.2,214.8 197.5,211.3 214.7,214.2 232.0,213.9 249.3,213.8 266.5,213.6 283.8,210.9 301.1,207.4 318.4,206.3 335.6,206.1 352.9,205.9 370.2,205.1 387.5,201.2 404.7,203.6 422.0,202.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,189.4 59.3,188.5 76.5,188.9 93.8,191.7 111.1,194.9 128.4,196.4 145.6,197.9 162.9,194.5 180.2,190.6 197.5,191.0 214.7,188.9 232.0,188.4 249.3,188.2 266.5,189.8 283.8,190.1 301.1,193.8 318.4,195.5 335.6,195.8 352.9,193.6 370.2,190.9 387.5,193.6 404.7,193.9 422.0,194.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">162.2 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-12.3 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2001</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: Claims on central government (% of GDP): five countries (2001–2023). Unit: % of GDP; sample: 5 countries, complete annual series from 2001 to 2023, 23 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (FS.AST.CGOV.GD.ZS), see source [12]; reproducible data table: docs/data-verification/wb-fin-041-claims-govt.csv.</figcaption>
</figure>

## Exercises

1. Draw the balance sheet after an 80-yuan loan using a T-account.
2. Capital 10, risk weight 50%, capital requirement 10%: what is the loan ceiling?
3. If the risk weight rises to 100%, recalculate the ceiling.
4. Distinguish capital, liquidity and loan-demand constraints.
5. Why does central-bank reserve supply not guarantee bank lending?
6. How does shadow banking bypass some constraints, and what new risks does it create?
7. True or false: a bank with 15% capital adequacy always lends more than one with 12%. State two conditions.
8. In expansion, stress and recession, which constraint is most likely to bind first?
9. What are the numerator and denominator of the capital constraint, and how can a bank relax the denominator?
10. What do credit growth, lending-standard surveys and the bond market each tell you about a credit gap?
11. Why does a reserve-requirement cut not necessarily expand credit?
12. How does the financial accelerator create negative feedback through collateral values?
13. Why is the capital constraint not only a regulatory requirement but also a market funding condition?
14. **Source check.** Return to source [1], Principles of Economics 3e, 27.3 The Role of Banks, and locate one checkable fact about "Bank credit creation" used in "Constraints on Credit Creation: Capital, Liquidity and Loan Demand". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
15. **Transfer.** Apply the mechanism of "Bank credit creation" from "Constraints on Credit Creation: Capital, Liquidity and Loan Demand" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
16. **Source check (advanced).** In "Constraints on Credit Creation: Capital, Liquidity and Loan Demand", which claim does registered core source [1] ("Principles of Economics 3e, 27.3 The Role of Banks") support? State the claim and give two checks for the source's currency and definition.
17. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite FIN-003; compare FIN-004; neighbours FIN-034 and FIN-033. Using the core concepts of "Constraints on Credit Creation: Capital, Liquidity and Loan Demand", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**16.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 27.3 The Role of Banks" (https://openstax.org/books/principles-economics-3e/pages/27-3-the-role-of-banks, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**17.** Reference answer: Prerequisite FIN-003; compare FIN-004; neighbours FIN-034 and FIN-033. In light of the article's core idea: Credit creation means banks create deposits when they lend.  Also state the boundary or counterexample: Mistake 1: deposits come before loans.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

Prerequisite FIN-003; compare FIN-004; neighbours FIN-034 and FIN-033.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-041-01"></div>

<div data-photo="PH-FIN-041-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Supports the basic mechanism of bank balance sheets, deposits, loans and credit creation. |
| [2] Board of Governors of the Federal Reserve System | Supports the statistical convention of U.S. bank assets, liabilities and loans. |
| [3] Bank for International Settlements | Supports the international framework of capital adequacy, leverage and liquidity regulation. |
| [4] European Central Bank | Supports euro-area bank lending surveys and evidence on loan supply and demand. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Firms that are partially credit constrained (% of firms)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank to Cambodia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank to Malawi (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show the scale of government claims in bank assets; government borrowing absorbs lendable funds and a rising share may crowd out private credit or reflect crisis-period countercyclical financing. |

## Sources

1. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 27.3 The Role of Banks*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/27-3-the-role-of-banks>
2. Board of Governors of the Federal Reserve System, *Assets and Liabilities of Commercial Banks in the United States (H.8)*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/releases/h8/current/default.htm>
3. Basel Committee on Banking Supervision, Bank for International Settlements, *Basel III: international regulatory framework for banks*. Bank for International Settlements, accessed 2026-10-30. <https://www.bis.org/bcbs/basel3.htm>
4. European Central Bank, *Bank Lending Survey*. European Central Bank, accessed 2026-10-30. <https://www.ecb.europa.eu/stats/ecb_surveys/bank_lending_survey/html/index.en.html>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Firms that are partially credit constrained (% of firms) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.CRDC.PT.ZS> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, World Bank to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.11_KHM.BAS.AID.WB> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, World Bank to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.11_MWI.BAS.AID.WB> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, World Bank to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.13_AFG.BAS.AID.WB> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, World Bank to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.18_ETH.BAS.AID.WB> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator FS.AST.CGOV.GD.ZS: Claims on central government, etc. (% GDP)*. World Bank. <https://data.worldbank.org/indicator/FS.AST.CGOV.GD.ZS> (accessed 2026-12-21)
