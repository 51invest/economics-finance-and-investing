---
lang: en
title: 'Offshore Dollar Funding: Swaps, FX Swaps and Rollover Risk'
slug: offshore-dollar-funding-swap-lines-rollover-risk
summary: >-
  Offshore institutions need dollars but lack U.S. deposit insurance and the
  discount window; they obtain dollars through FX swaps, offshore deposits and
  central-bank swap lines. When dollars tighten, swap basis widens and rollover
  becomes difficult, transmitting stress back onshore.
---


## Definition and intuition

**Offshore dollars** are dollar-denominated deposits and claims circulating outside the United States. They are not created directly by the Fed but by commercial banks, FX swaps and offshore branches.

Offshore institutions obtain dollars through three channels: **FX swaps** (exchange local currency for dollars and agree to reverse later), **offshore dollar deposits** (non-U.S. banks take dollar deposits), and **central-bank dollar swap lines** (the Fed lends dollars to other central banks, which on-lend to local banks).

The key vulnerability is **maturity mismatch**: short liabilities fund long assets and must be rolled over. When dollar funding tightens, rollover costs rise, institutions sell assets and stress transmits back onshore[1][2].

## Formal expression and worked example

Suppose a European bank swaps euros for 100 million dollars for three months. If the spot and swap cost is 0.3% annualised, funding costs 0.3%; if dollars tighten and the swap points widen, the annualised cost rises to 1.2%, 0.9 points above the onshore dollar rate.

That 0.9 point is the **swap basis**: offshore dollars are more expensive than onshore dollars. If the bank's assets yield 1.0% and funding costs 1.2%, it loses 200,000 dollars a year per 100 million and must cut lending or sell assets.

If a central-bank swap line is available, the bank can swap local currency for dollars near the policy rate and compress the basis. Swap lines are crisis tools, not daily funding sources. All numbers are teaching assumptions.

## Three risks

**Risk 1: rollover.** A three-month swap matures; if the dollar market closes, the institution cannot roll funding and must sell assets.

**Risk 2: FX and collateral.** Local-currency depreciation makes swap counterparties demand more collateral, raising funding costs further.

**Risk 3: contagion.** Offshore dollar funds, non-U.S. banks and emerging-market borrowers hold overlapping exposures; deleveraging by one triggers chain selling.

Central-bank swaps, standing repo and regulatory liquidity requirements can ease but not eliminate maturity mismatch; the offshore dollar system remains a weak link in global finance[3][4].

## Figures

<figure>
<svg role="img" aria-labelledby="fig-offshore-dollar-funding-swap-lines-rollover-risk-1-title fig-offshore-dollar-funding-swap-lines-rollover-risk-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-offshore-dollar-funding-swap-lines-rollover-risk-1-title">Offshore dollar funding chain</title>
<desc id="fig-offshore-dollar-funding-swap-lines-rollover-risk-1-desc">Three channels: FX swaps, offshore deposits, central-bank swaps.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Three offshore dollar channels</text>
<text x="24" y="54" font-size="11" text-anchor="start">FX swaps, offshore deposits and ce</text>
<text x="24" y="68" font-size="11" text-anchor="start">ntral-bank swaps feed offshore dol</text>
<text x="24" y="82" font-size="11" text-anchor="start">lars.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">FX swap</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">Local for USD</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Offshore deposit</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">Non-U.S. bank</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Swap line</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">Crisis tool</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Offshore USD</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">Supply</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: offshore dollar funding chain; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-offshore-dollar-funding-swap-lines-rollover-risk-2-title fig-offshore-dollar-funding-swap-lines-rollover-risk-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-offshore-dollar-funding-swap-lines-rollover-risk-2-title">Changes in the swap basis</title>
<desc id="fig-offshore-dollar-funding-swap-lines-rollover-risk-2-desc">Compare the swap basis across two periods.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Swap basis in normal and stressed periods</text>
<text x="24" y="54" font-size="11" text-anchor="start">Normal 0.1 point; stressed 0.9 poi</text>
<text x="24" y="68" font-size="11" text-anchor="start">nt.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">Normal</text>
<rect x="178" y="78" width="36" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">0.1</text>
<text x="20" y="145" font-size="12">Stressed</text>
<rect x="178" y="126" width="324" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">0.9</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: percentage points.</text>
</g>
</svg>
<figcaption>Figure 2: changes in the swap basis; teaching assumptions.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-offshore-dollar-funding-swap-lines-rollover-risk-3-title fig-offshore-dollar-funding-swap-lines-rollover-risk-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-offshore-dollar-funding-swap-lines-rollover-risk-3-title">Two-dimensional matrix of offshore funding</title>
<desc id="fig-offshore-dollar-funding-swap-lines-rollover-risk-3-desc">Axes: dollar supply and rollover demand; quadrants map to easy, tight, crisis and weak demand.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four offshore funding states by supply and</text>
<text x="24" y="49" font-size="16" text-anchor="start">rollover demand</text>
<text x="24" y="54" font-size="11" text-anchor="start">Ample supply with high rollover de</text>
<text x="24" y="68" font-size="11" text-anchor="start">mand is stable; tight supply with </text>
<text x="24" y="82" font-size="11" text-anchor="start">high demand is a crisis.</text>
<text x="40" y="68" font-size="11">Ample supply</text>
<text x="40" y="286" font-size="11">Tight supply</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Low rollover demand</text>
<text x="500" y="314" font-size="11" text-anchor="middle">High rollover demand</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Easy</text>
<text x="108" y="130" font-size="11" text-anchor="start">Ample supply, low demand</text>
<text x="108" y="170" font-size="11" font-weight="700">Low cost</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Tight</text>
<text x="350" y="130" font-size="11" text-anchor="start">Ample supply, high demand</text>
<text x="350" y="170" font-size="11" font-weight="700">Wider basis</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Crisis</text>
<text x="108" y="244" font-size="11" text-anchor="start">Tight supply, high demand</text>
<text x="108" y="284" font-size="11" font-weight="700">Rollover fails</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Weak demand</text>
<text x="350" y="244" font-size="11" text-anchor="start">Tight supply, low demand</text>
<text x="350" y="284" font-size="11" font-weight="700">Wait</text>
</g>
</svg>
<figcaption>Figure 3: two-dimensional matrix of offshore funding; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links the three offshore dollar funding channels. Figure 2 compares the swap basis in normal and stressed periods. Figure 3 uses dollar supply and rollover demand axes to mark four offshore funding states. All numbers are teaching assumptions.

## Conditions, boundaries and common mistakes

**Boundary 1: offshore dollars are not fake dollars.** They are commercial-bank liabilities subject to issuer and host-country regulation, not direct Fed liabilities.

**Boundary 2: swap lines have political and size limits.** Not every central bank has Fed access; size, collateral and tenor are limited.

**Boundary 3: offshore markets serve trade and investment.** They are not only speculative; trade settlement, cross-border loans and bond issuance depend on them.

**Mistake 1: a reserve currency means cheap funding forever.** Offshore dollar premia can spike in crises; reserve status is not unlimited liquidity.

**Mistake 2: swap lines solve everything.** They provide liquidity, not solvency or collateral discounts; banks still need capital and maturity management.

## Deeper note: cross-currency basis and the rollover ladder

**The pricing core of offshore dollar funding is the cross-currency basis.** A European bank needing dollars in New York can borrow directly in the dollar money market or borrow euros and swap them into dollars. The implied dollar cost equals the euro rate plus the swap cost; when direct dollar funding tightens, the cross-currency basis widens and borrowing euros to swap becomes more expensive. The basis is not an abstract indicator; it enters the bank's funding cost directly.

**Three funding channels** need separate reading. First, dollar commercial paper and repo: short-term and sensitive to sentiment. Second, the FX swap market: flexible but constrained by counterparty limits and collateral. Third, central-bank swap lines: cheap but available only to eligible institutions. Under stress the first two tighten and the third backstops, but with stigma and limits.

**The rollover ladder** is the basic risk tool. List dollar liabilities maturing in the next 30, 90 and 365 days by date, marking the amount to roll, the rate and counterparty concentration. If maturities on some days exceed liquid assets, or counterparties are concentrated, rollover risk is high. 2008 and March 2020 both showed 'sound assets, frozen liabilities'.

**Swap lines have boundaries.** They relieve offshore dollar shortages but cannot fix solvency; they move liquidity risk from banks to the central bank's balance sheet and may let institutions delay deleveraging. Users may also be marked as 'needing help', creating stigma.

**Monitoring indicators** include the dollar Libor/SOFR-OIS spread, the cross-currency basis, the maturity structure of commercial paper outstanding, FX swap volumes, and bank CDS and equity. One indicator misleads; a combination separates technical tightness from a credit crisis.

**Policy implications**: lengthen and diversify dollar funding, reduce reliance on short-term wholesale funding; under stress use FX swaps and repo before central-bank facilities; supervise money funds and foreign banks' dollar liabilities because they amplify the offshore dollar chain.

**Common misuses**: treating swap lines as unlimited dollars, ignoring limits, eligible collateral and stigma; treating a wider cross-currency basis only as an arbitrage, ignoring the funding stress it reflects; treating offshore dollar shortages as a purely US problem, ignoring global dollar linkage.

**Finally**, offshore dollar risk is not 'whether dollars exist' but 'whether dollar liabilities can be rolled at tolerable cost when needed'. Read the balance sheet, the rollover ladder and counterparty concentration rather than a single rate.

## Stress scenarios: three levels of dollar funding shock

**Mild shock**: dollar rates rise 50 basis points and the cross-currency basis widens 20. Banks can still roll liabilities but at higher cost; extend some maturities to lock in funding and avoid using swap lines.

**Moderate shock**: commercial paper closes to some issuers and repo haircuts rise 10 points. Banks need replacement funding within 30 days or must sell liquid assets; if liquidity is insufficient, turn to central-bank or swap facilities. Distinguish a liquidity problem from a solvency problem; the latter cannot be funded away.

**Severe shock**: several institutions stop rolling at once, the basis widens beyond 100 points and FX swap counterparties refuse. Banks depend on central-bank facilities and collateral; insufficient collateral forces fire sales. Policy focus shifts to contagion, not single-firm profit.

**Trigger indicators**: dollar Libor/SOFR spread, cross-currency basis, shortening commercial paper tenor, repo haircuts and counterparty CDS. All four worsening means it is not technical tightness.

**Preparedness list**: maturity ladder, collateral inventory, counterparty limits, backup facilities, stress tests and recovery plans. Prepare in calm times or pay the highest price under stress.

## Key takeaways

- The marginal cost of offshore dollar funding is the cross-currency basis, not a single dollar rate.
- The three channels - money market, FX swaps and central-bank facilities - tighten in sequence, and facilities have limits and stigma.
- The rollover ladder lists maturing amounts, rates and counterparty concentration by date, the basic tool for rollover risk.
- Swap lines solve liquidity, not solvency; users may be marked by the market.
- Monitor spreads, basis, CP tenor, repo haircuts and counterparty CDS together; one indicator misleads.

## What would change the conclusion

Offshore-dollar conclusions depend on swap lines and basis:

1. **Larger central-bank swaps.** If facilities are ample and quickly usable, rollover risk falls and rate shocks are buffered.
2. **Narrower basis.** If the cross-currency basis normalises, hedging costs fall and dollar funding pressure eases.
3. **Natural dollar assets.** If borrowers have dollar revenues or assets, currency mismatch is smaller than headline liabilities.
4. **Non-bank intermediation.** If shadow banks supply dollars, risk moves from banks to less-regulated entities.
5. **Global dollar shortage.** If dollars are scarce everywhere in a crisis, swaps and reserves cannot cover all borrowers.

**Practical implication:** offshore-dollar risk depends on swap availability, basis and borrowers' natural dollar assets; headline external debt alone misstates rollover pressure.

**Data note:** consolidate on- and off-balance dollar liabilities by remaining maturity; parent-only foreign bonds miss SPVs and repo.

**Scope note:** separate bank, non-bank and corporate borrowers; their dollar funding channels and run speeds differ, and merging hides risk. Also distinguish drawn liabilities from committed lines, which get drawn in stress.

**Final note:** separate drawn debt from committed lines; undrawn facilities get drawn in stress.

<figure>
  <svg role="img" aria-labelledby="fin-048-en-fig4-title fin-048-en-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-048-en-fig4-title">Boundary check card</title>
    <desc id="fin-048-en-fig4-desc">Four conditions check Offshore dollars, FX swaps and swap lines, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting.</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">At least three of four before extrapolating</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Offshore dollars</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">FX swaps and swap lines</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Consistent definitions</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Enough time window</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Boundary check card。 Four conditions check Offshore dollars, FX swaps and swap lines, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting. Teaching decision diagram.</figcaption>
</figure>

## Exercises

1. List the three offshore dollar funding channels.
2. Swap cost rises from 0.3% to 1.2%; how much does the basis widen?
3. Assets yield 1.0%, funding costs 1.2%: what is the annual loss per 100 million?
4. Why is rollover risk larger when dollars tighten?
5. How do central-bank swaps compress the basis?
6. How does local-currency depreciation affect swap collateral?
7. True or false: because the dollar is a reserve currency, offshore funding is always cheap. Explain.
8. What does a wider cross-currency basis signal, and how does it enter a bank's funding cost?
9. Why can central-bank swap lines not fix a solvency problem?
10. Under a moderate shock, how do you distinguish liquidity from solvency problems?
11. Which indicators worsening together show the dollar funding stress is not technical?
12. Why is the cross-currency basis the marginal cost of offshore dollar funding rather than the dollar rate?
13. Which three types of information should a rollover ladder list at minimum?
14. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Offshore Dollar Funding: Swaps, FX Swaps and Rollover Risk". Explain what evidence each type of claim would need to stand.
15. **Counterfactual arithmetic.** Choose one key parameter in "Offshore Dollar Funding: Swaps, FX Swaps and Rollover Risk", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
16. **Source check (advanced).** In "Offshore Dollar Funding: Swaps, FX Swaps and Rollover Risk", which claim does registered core source [1] ("External Sector Report 2025: External Positions and Policies") support? State the claim and give two checks for the source's currency and definition.
17. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite FIN-013; compare FIN-034; neighbours ECO-053 and FIN-036. Using the core concepts of "Offshore Dollar Funding: Swaps, FX Swaps and Rollover Risk", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**16.** Reference answer: source [1] is International Monetary Fund, "External Sector Report 2025: External Positions and Policies" (https://www.imf.org/-/media/files/publications/esr/2025/english/ch1.pdf, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**17.** Reference answer: Prerequisite FIN-013; compare FIN-034; neighbours ECO-053 and FIN-036. In light of the article's core idea: Offshore dollars are dollar-denominated deposits and claims circulating outside the United States.  Also state the boundary or counterexample: Offshore dollars are dollar-denominated deposits and claims circulating outside the United States.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

Prerequisite FIN-013; compare FIN-034; neighbours ECO-053 and FIN-036.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-048-01"></div>

<div data-photo="PH-FIN-048-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] International Monetary Fund | Supports global external positions, current accounts and cross-border capital flows. |
| [2] Bank for International Settlements | Supports private credit and changes in global funding structures. |
| [3] Board of Governors of the Federal Reserve System | Supports Federal Reserve reserves, the balance sheet and dollar liquidity. |
| [4] European Central Bank | Supports the Eurosystem balance sheet as a comparison for cross-border dollar funding. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Multilateral debt service (TDS, current US$)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Rail lines (total route-km)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Poverty headcount ratio at national poverty lines (% of population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “1103000:CLOTHING AND FOOTWEAR” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “110500:FURNISHING, HOUSEHOLD EQUIPMENT AND ROUTINE MAINTENANCE OF THE HOUSE” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. International Monetary Fund, *External Sector Report 2025: External Positions and Policies*. International Monetary Fund, accessed 2026-11-24. <https://www.imf.org/-/media/files/publications/esr/2025/english/ch1.pdf>
2. Bank for International Settlements, *The global drivers of private credit (BIS Quarterly Review, March 2025)*. Bank for International Settlements, accessed 2026-11-05. <https://www.bis.org/publ/qtrpdf/r_qt2503b.htm>
3. Board of Governors of the Federal Reserve System, *H.4.1 Factors Affecting Reserve Balances*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/releases/h41/current/default.htm>
4. European Central Bank, *Eurosystem balance sheet*. European Central Bank, accessed 2026-10-30. <https://www.ecb.europa.eu/pub/annual/balance/html/index.en.html>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Multilateral debt service (TDS, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.TDS.MLAT.CD> (accessed 2026-12-19)
8. World Bank. *Rail lines (total route-km) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IS.RRS.TOTL.KM> (accessed 2026-12-19)
9. World Bank. *Poverty headcount ratio at national poverty lines (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.POV.NAHC> (accessed 2026-12-19)
10. World Bank. *1103000:CLOTHING AND FOOTWEAR — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1103000> (accessed 2026-12-19)
11. World Bank. *110500:FURNISHING, HOUSEHOLD EQUIPMENT AND ROUTINE MAINTENANCE OF THE HOUSE — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110500> (accessed 2026-12-19)
