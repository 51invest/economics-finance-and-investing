---
lang: en
title: 'Wholesale Funding Runs: LCR, NSFR and Fire Sales'
slug: wholesale-funding-run-lcr-nsfr-fire-sale
summary: >-
  Wholesale funding is not deposits, but it is more sensitive: repos, interbank
  certificates, commercial paper and bonds can stop rolling instantly under
  stress. LCR covers 30-day survival and NSFR the one-year structure; a bank can
  pass both and still run on collateral discounts and concentration.
---


## Definition and intuition

**Wholesale funding** is non-deposit liabilities from interbank markets, money funds, insurers, corporates and institutional investors: repos, interbank certificates, commercial paper, bonds and securitisations. It is usually collateralised, short-dated and concentrated.

A **run** is creditors simultaneously redeeming or refusing to roll. Deposit runs are slowed by branches, withdrawal limits and insurance; wholesale runs can happen in hours: counterparties stop repo, certificates are not rolled and commercial paper finds no buyer.

**LCR** = high-quality liquid assets / 30-day net outflow, ensuring a 30-day survival horizon; **NSFR** = available stable funding / required stable funding, ensuring a stable one-year structure. Passing both does not eliminate run risk[1][2].

## Formal expression and worked example

Suppose a bank has 100 billion yuan of wholesale funding, 30 billion maturing within seven days; high-quality liquid assets are 20 billion and 30-day net outflow is 25 billion, so LCR = 80%, below the 100% requirement.

If the 30 billion is not rolled, the bank must sell assets. A 5% discount costs 1.5 billion; a 15% discount costs 4.5 billion and may erode capital. Fire sales depress prices, impair other banks' collateral and create a negative feedback loop.

If NSFR is 95%, stable funding is insufficient; even with an adequate LCR, the long-term structure is fragile. The bank can shorten assets, issue longer debt or hold more HQLA, at the cost of yield. All numbers are teaching assumptions.

## Three amplifiers

**Amplifier 1: collateral discounts.** Repo funding is collateralised by bonds; when bond prices fall, haircuts rise and the bank must post more collateral or repay early.

**Amplifier 2: concentration.** A few counterparties provide most funding; one exit creates a gap. Money funds, securities lenders and sovereign funds are especially sensitive.

**Amplifier 3: accounting and ratings.** A rating downgrade triggers contract terms, collateral calls and investor redemptions; fair-value accounting exposes losses earlier.

Regulation can require LCR/NSFR, limit concentration and provide standing repo, but cannot eliminate fire sales; banks must manage maturity and collateral buffers[3][4].

## Figures

<figure>
<svg role="img" aria-labelledby="fig-wholesale-funding-run-lcr-nsfr-fire-sale-1-title fig-wholesale-funding-run-lcr-nsfr-fire-sale-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-wholesale-funding-run-lcr-nsfr-fire-sale-1-title">From maturity to fire sale</title>
<desc id="fig-wholesale-funding-run-lcr-nsfr-fire-sale-1-desc">Four steps: wholesale funding, failed rollover, HQLA drawdown, fire sale.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Wholesale run chain</text>
<text x="24" y="54" font-size="11" text-anchor="start">Wholesale funding, maturities, HQL</text>
<text x="24" y="68" font-size="11" text-anchor="start">A and fire sales.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Wholesale</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">100bn</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Due in 7d</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">30bn</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">HQLA</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">20bn</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Fire sale</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">Discount</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: from maturity to fire sale; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-wholesale-funding-run-lcr-nsfr-fire-sale-2-title fig-wholesale-funding-run-lcr-nsfr-fire-sale-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-wholesale-funding-run-lcr-nsfr-fire-sale-2-title">Discounts and losses</title>
<desc id="fig-wholesale-funding-run-lcr-nsfr-fire-sale-2-desc">Capital losses under two discounts.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Capital losses under discounts</text>
<text x="24" y="54" font-size="11" text-anchor="start">A 5% discount costs 1.5 billion; 1</text>
<text x="24" y="68" font-size="11" text-anchor="start">5% costs 4.5 billion.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">5% discount</text>
<rect x="178" y="78" width="120" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">1.5bn</text>
<text x="20" y="145" font-size="12">15% discount</text>
<rect x="178" y="126" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">4.5bn</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: billion yuan.</text>
</g>
</svg>
<figcaption>Figure 2: discounts and losses; teaching assumptions.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-wholesale-funding-run-lcr-nsfr-fire-sale-3-title fig-wholesale-funding-run-lcr-nsfr-fire-sale-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-wholesale-funding-run-lcr-nsfr-fire-sale-3-title">Two-dimensional matrix of liquidity regulation</title>
<desc id="fig-wholesale-funding-run-lcr-nsfr-fire-sale-3-desc">Axes: LCR and NSFR; quadrants map to solid, short-term stress, structural stress and double stress.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four LCR/NSFR states</text>
<text x="24" y="54" font-size="11" text-anchor="start">Both high is safest; low LCR with </text>
<text x="24" y="68" font-size="11" text-anchor="start">high NSFR is short-term stress; bo</text>
<text x="24" y="82" font-size="11" text-anchor="start">th low is most dangerous.</text>
<text x="40" y="68" font-size="11">High LCR</text>
<text x="40" y="286" font-size="11">Low LCR</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Low NSFR</text>
<text x="500" y="314" font-size="11" text-anchor="middle">High NSFR</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Structural stress</text>
<text x="108" y="130" font-size="11" text-anchor="start">High LCR, low NSFR</text>
<text x="108" y="170" font-size="11" font-weight="700">Long-term fragile</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Solid</text>
<text x="350" y="130" font-size="11" text-anchor="start">Both high</text>
<text x="350" y="170" font-size="11" font-weight="700">Ample buffer</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Short-term stress</text>
<text x="108" y="244" font-size="11" text-anchor="start">Low LCR, high NSFR</text>
<text x="108" y="284" font-size="11" font-weight="700">30-day gap</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Double stress</text>
<text x="350" y="244" font-size="11" text-anchor="start">Both low</text>
<text x="350" y="284" font-size="11" font-weight="700">Most dangerous</text>
</g>
</svg>
<figcaption>Figure 3: two-dimensional matrix of liquidity regulation; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links wholesale funding, maturities, HQLA and fire sales. Figure 2 compares capital losses under different discounts. Figure 3 uses LCR and NSFR axes to mark four liquidity states. All numbers are teaching assumptions.

## Conditions, boundaries and common mistakes

**Boundary 1: LCR is a stress assumption, not a forecast.** Net outflow is a regulatory scenario; real runs can be faster and more concentrated.

**Boundary 2: HQLA also face discounts.** Treasuries can trade at discounts under stress, and central-bank haircuts widen.

**Boundary 3: deposit insurance changes speed.** Insured deposits run more slowly; uninsured wholesale funding runs fast, and coverage above the limit still runs.

**Mistake 1: an adequate LCR prevents runs.** It only passes a 30-day stress test; concentration, collateral and confidence can still trigger a run.

**Mistake 2: wholesale funding is more stable than deposits.** It is short-dated and held by professional counterparties, who exit faster under stress.

## Deeper note: the run timeline and the fire-sale spiral

**A wholesale funding run** is usually faster than a deposit run. Deposits are insured, branch-bound and withdrawal-limited; wholesale funding is institution-to-institution and can stop rolling within hours. First a downgrade or rumour, then counterparties demand larger haircuts or shorter terms, then repo fails to roll and commercial paper cannot be sold, then the bank is forced to sell assets.

**LCR's 30-day assumptions** can be optimistic in a real run. LCR assumes some deposits leave and some wholesale funding rolls; with concentrated counterparties and a high share of uninsured deposits, actual outflows can far exceed assumptions. LCR is a floor, not a stress forecast.

**NSFR** requires stable funding over one year and prevents over-reliance on short-term funding, but it cannot prevent assets from being sold at a discount under stress. A passing NSFR can still end in a fire sale if assets are illiquid.

**The fire-sale spiral** works like this: forced sales push prices down, collateral values fall, margin calls rise, more sales follow. 2008 structured investment vehicles and the March 2020 Treasury market both showed it. Destructive power depends on market depth, leverage and holder concentration.

**The sequence of tools**: private funding first (equity issuance, asset sales), then central-bank liquidity (discount window, repo), then resolution (receivership, bail-in). Reversing the order invites moral hazard; moving too slowly lets the run spread.

**The 2023 regional-bank case** shows that adequate capital with duration mismatch and concentrated uninsured deposits can still fail within days. The fix is not watching LCR alone but uninsured deposit share, bond losses, wholesale funding reliance and eligible collateral.

**Monitoring indicators**: wholesale funding share, weighted average maturity, counterparty concentration, uninsured deposit ratio, LCR/NSFR buffers, collateral haircuts, CDS and equity. Combine them; one alone misses the 'maturity mismatch plus concentration' mix.

**Finally**, wholesale funding is not 'bad': it lowers funding cost and deepens markets. The risk is too short a term, too concentrated counterparties and too illiquid assets. Regulation and bank management should target those three dimensions rather than banning wholesale funding.

## Stress scenarios: from haircuts to receivership

**Scenario one, haircuts rise**: repo counterparties raise haircuts from 2% to 10%, so the bank must post more collateral or shrink repo. With insufficient eligible collateral it sells assets or turns to the central bank. LCR may still pass while actual liquidity has tightened.

**Scenario two, wholesale funding stops rolling**: commercial paper cannot be rolled and replacement funding is needed within days. If interbank markets are also tight, rates spike; backup credit lines may be drawn at the same time.

**Scenario three, deposit outflows at the same time**: uninsured deposits can move within hours in the social-media age; the bank faces wholesale and deposit outflows together, maximising fire-sale pressure. Silicon Valley Bank in 2023 was this scenario.

**Policy sequence**: central-bank liquidity first (discount window, repo), deposit insurance to stabilise deposits next, capital and resolution last. Talking about 'rescuing shareholders' first invites moral hazard and political resistance; delaying liquidity turns it into a systemic event.

**Recovery plans** should state in advance which assets can be sold, which liabilities extended, which businesses divested and when resolution starts. Decisions made under stress usually miss the window.

## Key takeaways

- A wholesale run unfolds as rating/rumour, wider haircuts, failed rollover and fire sales, within hours.
- LCR's 30-day assumptions can be too optimistic, especially with high uninsured deposits and counterparty concentration.
- NSFR covers one-year stable funding but cannot prevent asset discounts; passing it does not rule out fire sales.
- The fire-sale spiral runs from sales to lower prices, lower collateral, margin calls and more sales; damage depends on market depth and leverage.
- Policy order: private funding, central-bank liquidity, resolution; reversing it invites moral hazard or spreads the run.
- Monitor wholesale share, maturity, concentration, uninsured deposits, LCR/NSFR buffers and collateral haircuts together.

## Wholesale-funding run checklist

To judge a wholesale-funding run, do not stop at LCR and NSFR ratios. Split six questions:

1. **What are the liability maturities and collateral?** Overnight repo, 30-day certificates and one-year bonds roll differently; haircuts and valuation frequency set run speed.
2. **How concentrated are counterparties?** A few money funds, dealers or offshore institutions withdrawing can break refinancing; diversification matters more than the total.
3. **Are LCR outflow assumptions conservative?** Stress scenarios may understate correlated withdrawals; check composition, haircuts and time to liquidate.
4. **Does NSFR hide a structural mismatch?** A passing one-year stable-funding ratio does not mean overnight liabilities roll in stress.
5. **How fast is the fire-sale spiral?** Price discount - margin call - forced sale - deeper discount can amplify losses within days.
6. **Are the central-bank and resolution sequence clear?** Discount window, BTFP-type facilities, deposit insurance and resolution decide who absorbs losses first.

A funding run is a speed problem, not a capital-adequacy problem; a passing liquidity ratio can lose refinancing within hours.

## What would change the conclusion

Wholesale-run conclusions depend on the quality of liquid assets:

1. **LCR buffers lose value in stress.** If high-quality assets discount or become hard to sell, LCR overstates liquidity.
2. **Counterparties are insured deposits.** If funding comes mainly from insured deposits, runs are slower than wholesale runs.
3. **Central-bank tools are broad enough.** If the discount window and emergency facilities cover all eligible collateral, the fire-sale spiral is truncated.

<figure>
  <svg role="img" aria-labelledby="fin-050-en-fig4-title fin-050-en-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-050-en-fig4-title">Boundary check card</title>
    <desc id="fin-050-en-fig4-desc">Four conditions check Wholesale funding, Liquidity regulation, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting.</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">At least three of four before extrapolating</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Wholesale funding</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Liquidity regulation</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Consistent definitions</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Enough time window</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Boundary check card。 Four conditions check Wholesale funding, Liquidity regulation, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting. Teaching decision diagram.</figcaption>
</figure>

## Exercises

1. Distinguish deposit and wholesale funding runs.
2. Wholesale funding 100 billion, 30 billion due in seven days: how large is the near-term pressure?
3. HQLA 20 billion, net outflow 25 billion: what is LCR?
4. Asset discounts of 5% and 15%: what are the losses?
5. What does an NSFR of 95% indicate?
6. How do collateral discounts amplify fire sales?
7. True or false: an adequate LCR prevents runs. Explain.
8. In what order does a wholesale funding run typically unfold, and why is it faster than a deposit run?
9. Why can a fire sale happen even with a passing LCR?
10. Why can LCR still pass while liquidity tightens when repo haircuts rise?
11. Why is fire-sale pressure greatest when deposit and wholesale outflows coincide?
12. What are the four stages of a wholesale funding run?
13. Why does a passing NSFR not rule out a fire sale?
14. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Wholesale funding".
15. **Misreading repair.** Choose one common misreading about "Wholesale funding" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
16. **Source check (advanced).** In "Wholesale Funding Runs: LCR, NSFR and Fire Sales", which claim does registered core source [1] ("Basel III: international regulatory framework for banks") support? State the claim and give two checks for the source's currency and definition.
17. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite FIN-034; compare FIN-036; neighbours FIN-048 and ECO-051. Using the core concepts of "Wholesale Funding Runs: LCR, NSFR and Fire Sales", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**16.** Reference answer: source [1] is Bank for International Settlements, "Basel III: international regulatory framework for banks" (https://www.bis.org/bcbs/basel3.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**17.** Reference answer: Prerequisite FIN-034; compare FIN-036; neighbours FIN-048 and ECO-051. In light of the article's core idea: Wholesale funding is non-deposit liabilities from interbank markets, money funds, insurers, corporates and institutional investors: repos, interbank certificates, commercial paper, bonds an… Also state the boundary or counterexample: Wholesale funding is non-deposit liabilities from interbank markets, money funds, insurers, corporates and institutional investors: repos, interbank certificates, commercial paper, bonds an… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

Prerequisite FIN-034; compare FIN-036; neighbours FIN-048 and ECO-051.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-050-01"></div>

<div data-photo="PH-FIN-050-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Bank for International Settlements | Supports the Basel III capital, leverage and liquidity framework. |
| [2] Bank for International Settlements | Supports the LCR's 30-day net outflow and high-quality liquid asset definitions. |
| [3] Board of Governors of the Federal Reserve System | Supports the evolution of Fed reserves and the balance sheet. |
| [4] European Central Bank | Supports the Eurosystem balance sheet as a comparison for bank funding structures. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Firms exporting directly at least 10% of sales (% of firms)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Value lost due to electrical outages (% of sales for affected firms)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “1105000:FURNISHINGS, HOUSEHOLD EQUIPMENT AND ROUTINE HOUSEHOLD MAINTENANCE” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “110700:TRANSPORT” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Basel Committee on Banking Supervision, Bank for International Settlements, *Basel III: international regulatory framework for banks*. Bank for International Settlements, accessed 2026-10-30. <https://www.bis.org/bcbs/basel3.htm>
2. Basel Committee on Banking Supervision, Bank for International Settlements, *Basel III: The Liquidity Coverage Ratio and liquidity risk monitoring tools*. Bank for International Settlements, accessed 2026-10-30. <https://www.bis.org/publ/bcbs238.htm>
3. Board of Governors of the Federal Reserve System, *H.4.1 Factors Affecting Reserve Balances*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/releases/h41/current/default.htm>
4. European Central Bank, *Eurosystem balance sheet*. European Central Bank, accessed 2026-10-30. <https://www.ecb.europa.eu/pub/annual/balance/html/index.en.html>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Firms exporting directly at least 10% of sales (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.EXS.ZS> (accessed 2026-12-19)
8. World Bank. *Value lost due to electrical outages (% of sales for affected firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.OUTG.ZS> (accessed 2026-12-19)
9. World Bank. *1105000:FURNISHINGS, HOUSEHOLD EQUIPMENT AND ROUTINE HOUSEHOLD MAINTENANCE — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1105000> (accessed 2026-12-19)
10. World Bank. *110700:TRANSPORT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110700> (accessed 2026-12-19)
