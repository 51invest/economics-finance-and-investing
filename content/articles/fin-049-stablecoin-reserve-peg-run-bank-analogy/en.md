---
lang: en
title: 'Stablecoin Reserves, Pegs and Runs: Is It a Bank?'
slug: stablecoin-reserve-peg-run-bank-analogy
summary: >-
  A stablecoin promises one coin for one dollar and holds reserves to defend the
  peg. It compresses deposit-reserve-redemption into an on-chain liability but
  lacks deposit insurance and a lender of last resort; reserve quality, maturity
  mismatch and redemption speed decide whether it runs.
---


## Definition and intuition

A **stablecoin** is a crypto token that tries to peg to a fiat currency, usually the dollar. It promises one token for one dollar and holds reserves to defend the peg. Reserves can be bank deposits, short Treasuries, commercial paper, repos or crypto assets.

Its balance sheet resembles a bank: liabilities are redeemable tokens, assets are reserves. But it usually lacks deposit insurance, a discount window and a lender of last resort; capital and liquidity requirements are also weaker.

The peg relies on three designs: **full reserves** (1:1 assets), **over-collateralisation** (assets exceed liabilities), and **algorithmic adjustment** (protocol and token incentives). Full reserves are the most stable; algorithmic stablecoins de-peg most easily under stress[1][2].

## Formal expression and worked example

Suppose a stablecoin issues 10 billion dollars, backed by 6 billion of short Treasuries, 3 billion of bank deposits and 1 billion of commercial paper. If confidence breaks and 3 billion is redeemed in one day, the issuer must convert assets quickly.

Treasuries can settle T+1 but may face a 1% haircut; bank deposits can be withdrawn immediately; commercial paper may be unsellable or discounted 5% under stress. If the reserves realise only 2.97 billion, coverage falls from 100% to 99.7% and the peg starts to slip.

If 6 billion is redeemed, the issuer must sell longer assets, discounts widen and a self-reinforcing run may start. The '1:1' promise holds only in normal markets; under stress, reserve liquidity and maturity set the discount. All numbers are teaching assumptions.

## Bank analogy

**Like a bank**: short liabilities, long assets, redeemable, confidence-driven; asset discounts transmit runs.

**Unlike a bank**: no deposit insurance, no central-bank lender of last resort, inconsistent reserve disclosure and audits, and fragmented cross-border regulation.

**Like a money-market fund**: a 1-dollar peg, short assets and redemption-driven liquidity risk; but money funds face SEC rules while stablecoin regulation is still forming.

Stablecoin risk is not only 'code bugs'; reserve quality, maturity mismatch, redemption rights and regulatory coverage matter equally[3][4].

## Figures

<figure>
<svg role="img" aria-labelledby="fig-stablecoin-reserve-peg-run-bank-analogy-1-title fig-stablecoin-reserve-peg-run-bank-analogy-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-stablecoin-reserve-peg-run-bank-analogy-1-title">Stablecoin liabilities and reserves</title>
<desc id="fig-stablecoin-reserve-peg-run-bank-analogy-1-desc">Four steps: token issuance, reserve assets, redemption, peg.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Stablecoin peg chain</text>
<text x="24" y="54" font-size="11" text-anchor="start">Tokens, reserves, redemption and t</text>
<text x="24" y="68" font-size="11" text-anchor="start">he peg.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Tokens</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">10bn</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Reserves</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">10bn</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Redemption</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">3bn</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Peg</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">1:1</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: stablecoin liabilities and reserves; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-stablecoin-reserve-peg-run-bank-analogy-2-title fig-stablecoin-reserve-peg-run-bank-analogy-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-stablecoin-reserve-peg-run-bank-analogy-2-title">Redemption and reserve coverage</title>
<desc id="fig-stablecoin-reserve-peg-run-bank-analogy-2-desc">Three redemption ratios map to three coverage levels.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Coverage under redemption ratios</text>
<text x="24" y="54" font-size="11" text-anchor="start">0%, 30% and 60% redemption map to </text>
<text x="24" y="68" font-size="11" text-anchor="start">100%, 99.7% and about 98% coverage</text>
<text x="24" y="82" font-size="11" text-anchor="start">.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">0%</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">100%</text>
<text x="20" y="145" font-size="12">30%</text>
<rect x="178" y="126" width="358.92" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">99.7%</text>
<text x="20" y="193" font-size="12">60%</text>
<rect x="178" y="174" width="352.8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">98%</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: %.</text>
</g>
</svg>
<figcaption>Figure 2: redemption and reserve coverage; teaching assumptions.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-stablecoin-reserve-peg-run-bank-analogy-3-title fig-stablecoin-reserve-peg-run-bank-analogy-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-stablecoin-reserve-peg-run-bank-analogy-3-title">Two-dimensional matrix of stablecoins</title>
<desc id="fig-stablecoin-reserve-peg-run-bank-analogy-3-desc">Axes: reserve quality and redemption pressure; quadrants map to stable, stressed, buffered and dangerous.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four stablecoin states by reserve quality</text>
<text x="24" y="49" font-size="16" text-anchor="start">and redemption pressure</text>
<text x="24" y="54" font-size="11" text-anchor="start">High-quality reserves with low pre</text>
<text x="24" y="68" font-size="11" text-anchor="start">ssure is safest; low quality with </text>
<text x="24" y="82" font-size="11" text-anchor="start">high pressure de-pegs most easily.</text>
<text x="40" y="68" font-size="11">High-quality reserves</text>
<text x="40" y="286" font-size="11">Low-quality reserves</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Low redemption pressure</text>
<text x="500" y="314" font-size="11" text-anchor="middle">High redemption pressure</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Stable</text>
<text x="108" y="130" font-size="11" text-anchor="start">High quality, low pressure</text>
<text x="108" y="170" font-size="11" font-weight="700">Peg holds</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Stressed</text>
<text x="350" y="130" font-size="11" text-anchor="start">High quality, high pressure</text>
<text x="350" y="170" font-size="11" font-weight="700">Discount</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Buffered</text>
<text x="108" y="244" font-size="11" text-anchor="start">Low quality, low pressure</text>
<text x="108" y="284" font-size="11" font-weight="700">Watch</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Dangerous</text>
<text x="350" y="244" font-size="11" text-anchor="start">Low quality, high pressure</text>
<text x="350" y="284" font-size="11" font-weight="700">De-peg</text>
</g>
</svg>
<figcaption>Figure 3: two-dimensional matrix of stablecoins; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links tokens, reserves, redemption and the peg. Figure 2 shows reserve coverage under different redemption ratios. Figure 3 uses reserve quality and redemption pressure axes to mark four stablecoin states. All numbers are teaching assumptions.

## Conditions, boundaries and common mistakes

**Boundary 1: a peg is not risk-free.** The 1:1 promise depends on reserve authenticity and liquidity; audits, disclosure and custody determine credibility.

**Boundary 2: algorithmic stablecoins are not deposits.** They rely on arbitrage and incentives, not full reserves; stress can trigger a death spiral.

**Boundary 3: regulation differs widely.** Reserve, redemption and licensing rules vary by jurisdiction; cross-border use creates arbitrage.

**Mistake 1: a stablecoin is a digital dollar.** It is private liability, not a Fed liability; credit and liquidity risk remain.

**Mistake 2: enough reserves prevent runs.** Runs depend on redemption speed and asset liquidity; ample but slow reserves can still de-peg.

## Deeper note: reserve structure, runs and the quasi-bank boundary

**A stablecoin issuer's balance sheet** resembles a narrow bank: liabilities are tokens in circulation, assets are reserves (cash, short Treasuries, repo, bank deposits). Whether the peg holds depends on whether reserve value, liquidity and maturity match redemption speed. If reserves include long bonds or low-rated commercial paper, rate rises cut market value and redemption pressure forces sales at a discount.

**Run triggers** are not only a price de-peg. When users doubt reserves, they redeem at once; if the issuer sets thresholds, delays or limits, doubt becomes self-fulfilling. Algorithmic stablecoins have no hard reserves and rely on arbitrage and confidence; once confidence breaks, the death spiral is faster than a bank run.

**Key differences from bank deposits**: stablecoins usually have no deposit insurance and no lender of last resort; issuers are not subject to bank-style capital and liquidity rules, and reserve disclosure and audit scope are limited. It is not a deposit, yet performs deposit-like liquidity functions - the quasi-bank risk.

**Reserve quality has four dimensions**: the share of cash and overnight assets, Treasury duration, repo counterparties, and concentration of bank deposits. Short Treasuries are stable in value but still subject to haircuts; repo may not roll under stress; bank deposits can fail with the bank. 'Diversified' reserves are not automatically 'safe'.

**Redemption mechanics** are the core stress test. T+0, no threshold and no fee sounds user-friendly but leaves the issuer no buffer; T+1, limits or fees slow runs but weaken peg credibility. Design trades off stability against redeemability.

**Regulatory trends** require reserve assets, disclosure, capital buffers and redemption rules; regulation cannot eliminate runs, only reduce probability. Issuers also need liquidity backstops, stress tests and recovery plans.

**Common misuses**: equating 'pegged to the dollar' with 'equal to the dollar', ignoring issuer and reserve risk; equating '100% reserved' with 'absolutely safe', ignoring duration and liquidity; treating algorithmic arbitrage as 'risk-free', ignoring tail risk.

**Finally**, stablecoin stability is the joint result of promise, reserves and redemption mechanics, not code or slogans. Reserve composition, duration, redemption terms and governance matter more than the daily peg price.

## Stress scenarios: three stages of a de-peg

**Stage one, discount appears**: the market sees long reserve duration or a fall in some asset value and tokens trade at a 1-2% discount. Arbitrageurs should buy the discount and redeem, but if redemption has thresholds or delays the chain breaks and the discount widens.

**Stage two, redemption queue**: users redeem en masse and the issuer sells reserves. Short Treasuries suffer limited haircuts; long bonds or commercial paper realise losses and weaken reserves further. Redemption limits or fees may then amplify panic.

**Stage three, confidence collapse**: the peg breaks 5%, payment venues refuse the token and a death spiral begins. Without deposit insurance, a lender of last resort or outside capital, the issuer restructures or fails. Algorithmic stablecoins usually move faster because arbitrage depends on collateral value.

**Buffer design**: short reserves, overcollateralisation, liquidity backstops, transparent disclosure and tiered redemption. Buffers reduce probability, not eliminate runs; the key is market confidence that reserves cover stress redemptions.

**Regulatory stress tests** should assume rates up 200 basis points, 20% of tokens redeemed in one day and a 10% haircut on one reserve asset. If the issuer cannot answer whether the peg survives all three, it should not call itself stable.

## Key takeaways

- A stablecoin issuer is a narrow bank: tokens are liabilities, reserves are assets, and the peg depends on reserve value, liquidity and maturity matching.
- Runs do not start only at a price de-peg; redemption thresholds, delays and limits make doubt self-fulfilling.
- The key differences from bank deposits are no deposit insurance, no lender of last resort and weaker capital and liquidity rules.
- Reserve quality depends on cash share, Treasury duration, repo counterparties and bank-deposit concentration; '100% reserved' is not absolute safety.
- Redemption mechanics trade stability against redeemability; T+0 with no threshold amplifies runs.
- Regulation reduces probability, not eliminates runs; issuers still need liquidity backstops and recovery plans.

## What would change the conclusion

The stablecoin-as-bank analogy depends on reserves and redemption rules:

1. **Reserves are short-term Treasuries.** Credit risk is low, but discounts and liquidity can still gap in stress.
2. **Redemption gates.** If limits or delays are imposed, runs slow but confidence discounts rise.
3. **Bank-like regulation.** If stablecoins face bank capital and liquidity rules, disintermediation and run transmission change.
4. **Payments use expands.** If stablecoins become daily payment tools, deposit substitution and money velocity affect bank funding.
5. **Algorithmic designs.** If reserves are insufficient and rely on algorithms, death-spiral risk in stress is far higher than full reserve.

**Practical implication:** stablecoin stability depends on reserve composition, redemption rules and the regulator; full reserve lowers credit risk but does not remove discounts, runs or settlement breaks. Treating it as a bank deposit misses the absence of a lender of last resort and deposit insurance.

**Data note:** check reserve maturity, custodian and valuation frequency; short Treasuries are not instant cash, and discounts and settlement delays count.

**Scope note:** disclose reserve composition, maturity and custodian daily; otherwise holders cannot verify the peg and discounts widen in an information vacuum. Distinguish redemption suspension from insolvency, which allocate losses differently.

**Final note:** a peg is a promise about reserves, not the price itself; disclosure frequency and reserve quality decide whether the promise can be verified.

**Check:** verify reserve composition and redemption terms every day; the peg is a promise, not a price.

<figure>
  <svg role="img" aria-labelledby="fin-049-en-fig4-title fin-049-en-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-049-en-fig4-title">Boundary check card</title>
    <desc id="fin-049-en-fig4-desc">Four conditions check Stablecoins, Reserves and redemption, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting.</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">At least three of four before extrapolating</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Stablecoins</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Reserves and redemption</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Consistent definitions</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Enough time window</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Boundary check card。 Four conditions check Stablecoins, Reserves and redemption, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting. Teaching decision diagram.</figcaption>
</figure>

## Exercises

1. Explain the three stablecoin peg designs.
2. Issue 10 billion, reserves 10 billion: what is coverage?
3. Redeem 3 billion with a 1% haircut: what reserves remain?
4. Why does commercial paper face larger discounts under stress?
5. How are stablecoins like banks and money funds?
6. Why are algorithmic stablecoins prone to death spirals?
7. True or false: ample reserves prevent runs. Explain.
8. Why does a stablecoin issuer's balance sheet resemble a narrow bank?
9. Why can T+0, no-threshold redemption amplify run risk?
10. What characterises each of the three stages of a stablecoin de-peg?
11. Which three conditions should a regulatory stress test assume together?
12. Why is '100% reserved' not absolute safety?
13. What are the three key safety-net differences between stablecoins and bank deposits?
14. **Source comparison.** Compare source [1], Crypto-assets and Global Stablecoins, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
15. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Stablecoins".
16. **Source check (advanced).** In "Stablecoin Reserves, Pegs and Runs: Is It a Bank?", which claim does registered core source [1] ("Crypto-assets and Global Stablecoins") support? State the claim and give two checks for the source's currency and definition.
17. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite FIN-034; compare FIN-035; neighbours FIN-050 and ECO-054. Using the core concepts of "Stablecoin Reserves, Pegs and Runs: Is It a Bank?", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**16.** Reference answer: source [1] is Financial Stability Board, "Crypto-assets and Global Stablecoins" (https://www.fsb.org/work-of-the-fsb/financial-innovation-and-structural-change/crypto-assets-and-global-stablecoins/, accessed 2026-11-05), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**17.** Reference answer: Prerequisite FIN-034; compare FIN-035; neighbours FIN-050 and ECO-054. In light of the article's core idea: A stablecoin is a crypto token that tries to peg to a fiat currency, usually the dollar.  Also state the boundary or counterexample: A stablecoin is a crypto token that tries to peg to a fiat currency, usually the dollar.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

Prerequisite FIN-034; compare FIN-035; neighbours FIN-050 and ECO-054.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-049-01"></div>

<div data-photo="PH-FIN-049-02"></div>

<div data-photo="PH-FIN-049-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Financial Stability Board | Supports the risks, reserves and regulatory framework of global stablecoins. |
| [2] Financial Stability Board | Supports regulation, supervision and cross-border cooperation for crypto-asset activities. |
| [3] International Monetary Fund, Finance & Development | Supports crypto-asset definitions, risks and macro effects. |
| [4] U.S. Securities and Exchange Commission | Supports U.S. securities regulation and investor warnings on crypto assets. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Net financial flows, IMF nonconcessional (NFL, current US$)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank to Cameroun (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank to Moldova (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, AusAID (World Bank) to Timor-Leste (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank to Côte d'Ivoire (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Financial Stability Board, *Crypto-assets and Global Stablecoins*. Financial Stability Board, accessed 2026-11-05. <https://www.fsb.org/work-of-the-fsb/financial-innovation-and-structural-change/crypto-assets-and-global-stablecoins/>
2. Financial Stability Board, *Regulation, Supervision and Oversight of Crypto-Asset Activities and Markets*. Financial Stability Board, accessed 2026-11-21. <https://fsb.org/wp-content/uploads/P111022-3.pdf>
3. Ravi Menon, *Making Sense of Crypto*. International Monetary Fund, Finance & Development, accessed 2026-11-22. <https://www.imf.org/en/Publications/fandd/issues/2022/09/Making-sense-of-crypto-Ravi-Menon>
4. U.S. Securities and Exchange Commission, *Crypto Assets*. U.S. Securities and Exchange Commission, accessed 2026-10-30. <https://www.sec.gov/securities-topics/crypto-assets>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Net financial flows, IMF nonconcessional (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.IMFN.CD> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, World Bank to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_CMR.BAS.AID.WB> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, World Bank to Moldova (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_MDA.BAS.AID.WB> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, AusAID (World Bank) to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_TLS.TOT.AID.AUSAID.WB> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, World Bank to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.3_CIV.BAS.AID.WB> (accessed 2026-12-19)
