---
lang: en
title: 'Balance-Sheet Runoff and the Rate Corridor: How Central-Bank Assets Transmit'
slug: balance-sheet-runoff-and-rate-corridor
summary: >-
  Quantitative tightening is not simply withdrawing liquidity. Bond runoff on
  the asset side, reserves and overnight reverse repos on the liability side,
  and the corridor's floor and ceiling jointly determine whether short rates
  stay controlled. This article separates the T-account, reserve supply and
  demand, and the three corridor segments, then calculates a runoff shock.
---


## Definition and intuition

**Balance-sheet runoff** means letting assets mature without full reinvestment, shrinking the central bank's balance sheet[1]. When a Treasury security on the asset side falls, a liability must fall too: reserves, overnight reverse repos (ON RRP), or Treasury deposits.

The **rate corridor** is the floor and ceiling the central bank sets for short-term rates. The floor is usually supported by the reserve rate or the ON RRP rate; the ceiling by a standing lending or repo facility[2]. The corridor does not administer a rate; it lets interbank rates fluctuate inside the band, with arbitrage forcing them back when they hit the edges.

Runoff and the corridor are not separate issues. Runoff changes how scarce reserves are; the corridor determines how that scarcity becomes a rate. Looking only at the asset side and ignoring which liability absorbs the decline misreads the shock.

## Transmission

Let the banking system's minimum reserve need be `R_min`, actual reserves `R`, and the ON RRP balance `RRP`. When maturing bonds are not reinvested, assets fall by `ΔA` and liabilities absorb it in sequence: first `RRP`, then reserves `R`. As long as `RRP` is positive, runoff mainly pushes reverse-repo cash back into the market and has little effect on reserves or short rates.

Once `RRP` approaches zero, further runoff directly drains reserves. Reserves move from abundant to ample to scarce, and banks compete for cash in the repo market to meet settlement, regulatory and liquidity needs, pushing short rates up. The corridor floor (the reserve rate) is no longer the anchor; market rates may sit near the ceiling, and if the ceiling facility carries stigma, they can briefly overshoot.

The sequence is: `ΔA ↓ → RRP ↓ → R ↓ → repo rate ↑ → corridor position changes`. That is why the same runoff had a small effect in the first half of 2022–2024 and a larger effect later: the first phase had an `RRP` buffer, the second exhausted it.

## Formal expression and worked example

Suppose the central bank holds 400 billion yuan of government bonds, with liabilities of 240 billion reserves, 100 billion ON RRP and 60 billion Treasury deposits. It lets 50 billion of bonds mature without reinvestment.

Round one: `RRP` falls from 100 to 50 billion and reserves stay at 240. Assets and liabilities both fall by 50 billion; short rates barely move.

Round two: another 50 billion matures. `RRP` is now zero, so reserves fall from 240 to 190 billion. If the minimum reserve need `R_min` is 200 billion, the gap is 10 billion. Banks borrow in repo, the repo rate rises; with a corridor floor of 4.50% and ceiling of 4.75%, the equilibrium rate rises from 4.55% to 4.72%, close to the ceiling.

Round three: another 30 billion of runoff takes reserves to 160 billion and the gap to 40 billion; the repo rate may break the ceiling. The central bank must slow runoff, activate the standing repo facility, or adjust reserve requirements. All numbers are teaching assumptions, not an actual balance sheet.

## Historical comparison

The 2013 taper tantrum showed that a runoff shock can arrive before the actual runoff: the Fed only signalled slower purchases, yet emerging-market flows and long rates moved first. The September 2019 repo spike showed that once reserves approach scarcity, overnight rates can jump within hours; the central bank had to restart temporary repo operations. The post-2020 quantitative easing pushed reserves back into abundance, and the runoff that began in 2022 again relied on the ON RRP buffer first.

The common lesson: **read runoff through the liability buffer, corridor credibility and changing reserve demand, not through the asset size alone.** The balance sheet is a stock and the repo market is a flow; a blockage anywhere in between shows up first in short rates[4].

## Reading the data

Read at least four stocks: the maturity profile of Treasuries and MBS on the asset side, reserve balances, ON RRP balances and Treasury deposits. Then read three prices: the reserve rate, the ON RRP rate and SOFR.

If reserves and ON RRP fall together, runoff is consuming the buffer. If reserves fall while ON RRP is unchanged, Treasury deposits or other liabilities may be absorbing the decline. If SOFR rises persistently relative to the corridor floor, reserve distribution or settlement demand is tightening. One number is not enough; four stocks and three prices must be read together, and the Eurosystem balance sheet offers a cross-check[3].

## Figures

<figure>
<svg role="img" aria-labelledby="fig-balance-sheet-runoff-and-rate-corridor-1-title fig-balance-sheet-runoff-and-rate-corridor-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-balance-sheet-runoff-and-rate-corridor-1-title">Liability absorption order in runoff</title>
<desc id="fig-balance-sheet-runoff-and-rate-corridor-1-desc">Four-step chain: asset runoff, ON RRP falls, reserves fall, repo rate rises.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Which liability absorbs runoff first</text>
<text x="24" y="54" font-size="11" text-anchor="start">Maturing assets drain ON RRP befor</text>
<text x="24" y="68" font-size="11" text-anchor="start">e reserves; rates rise only after </text>
<text x="24" y="82" font-size="11" text-anchor="start">the buffer is gone.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Asset runoff</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">ΔA=500</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">ON RRP</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">1000→500</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Reserves</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">2400→1900</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Repo rate</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">4.55→4.72</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: liability absorption order in runoff; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-balance-sheet-runoff-and-rate-corridor-2-title fig-balance-sheet-runoff-and-rate-corridor-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-balance-sheet-runoff-and-rate-corridor-2-title">Reserve gap widens with runoff</title>
<desc id="fig-balance-sheet-runoff-and-rate-corridor-2-desc">Reserves are 240, 190 and 160 billion yuan across three rounds; minimum requirement is 200 billion.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Reserve gap across three runoff rounds</text>
<text x="24" y="54" font-size="11" text-anchor="start">Gap is 0 in round 1, 10 billion in</text>
<text x="24" y="68" font-size="11" text-anchor="start"> round 2, 40 billion in round 3.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">Round 1</text>
<rect x="178" y="78" width="8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">0</text>
<text x="20" y="145" font-size="12">Round 2</text>
<rect x="178" y="126" width="18" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">10 bn</text>
<text x="20" y="193" font-size="12">Round 3</text>
<rect x="178" y="174" width="72" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">40 bn</text>
<text x="20" y="241" font-size="12">Minimum</text>
<rect x="178" y="222" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">200 bn</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: 100 million yuan.</text>
</g>
</svg>
<figcaption>Figure 2: reserve gap across three runoff rounds; teaching assumptions, unit 100 million yuan.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-balance-sheet-runoff-and-rate-corridor-3-title fig-balance-sheet-runoff-and-rate-corridor-3-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-balance-sheet-runoff-and-rate-corridor-3-title">Decision boundary for runoff pace</title>
<desc id="fig-balance-sheet-runoff-and-rate-corridor-3-desc">Three zones: continue at zero gap; slow below 10% of reserves; stop and use standing facilities above 10%.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Three-zone runoff decision</text>
<text x="24" y="54" font-size="11" text-anchor="start">By reserve gap: continue at zero, </text>
<text x="24" y="68" font-size="11" text-anchor="start">slow below 10%, stop and use facil</text>
<text x="24" y="82" font-size="11" text-anchor="start">ities above 10%.</text>
<line x1="40" y1="190" x2="600" y2="190" stroke="currentColor" stroke-width="1.2" opacity=".55"/>
<rect x="40" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.06" stroke="currentColor" stroke-width="1"/>
<text x="133.33333333333331" y="182" font-size="12" text-anchor="middle">Continue</text>
<text x="133.33333333333331" y="206" font-size="10" text-anchor="middle">Gap = 0</text>
<rect x="226.66666666666666" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.1" stroke="currentColor" stroke-width="1"/>
<text x="320" y="182" font-size="12" text-anchor="middle">Slow</text>
<text x="320" y="206" font-size="10" text-anchor="middle">Gap &lt; 10%</text>
<rect x="413.3333333333333" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.14" stroke="currentColor" stroke-width="1"/>
<text x="506.66666666666663" y="182" font-size="12" text-anchor="middle">Stop + tools</text>
<text x="506.66666666666663" y="206" font-size="10" text-anchor="middle">Gap &gt; 10%</text>
<line x1="226.66666666666666" y1="148" x2="226.66666666666666" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="226.66666666666666" y="252" font-size="11" text-anchor="middle">0</text>
<line x1="413.3333333333333" y1="148" x2="413.3333333333333" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="413.3333333333333" y="252" font-size="11" text-anchor="middle">10%</text>
<text x="24" y="286" font-size="11" text-anchor="start">The 10% line is a teaching threshold, not a regulatory</text>
<text x="24" y="300" font-size="11" text-anchor="start">standard.</text>
</g>
</svg>
<figcaption>Figure 3: decision boundary for runoff pace; teaching diagram.</figcaption>
</figure>

Figure 1 shows how asset runoff absorbs ON RRP and then reserves. Figure 2 uses three runoff rounds to show the reserve gap and corridor position. Figure 3 separates continue, slow down, and stop-and-use-facilities into three decision zones. All numbers are teaching assumptions.

## Conditions, boundaries and common mistakes

**Boundary 1: liability structure drives the shock.** If the liability side holds large ON RRP or Treasury deposits, runoff can absorb those non-reserve liabilities first and delay the shock. If reserves are already near the minimum, runoff quickly becomes a rate shock.

**Boundary 2: credibility of corridor tools.** If the ceiling facility carries stigma, banks avoid it and market rates can overshoot. If the floor facility covers too few institutions, non-banks can push rates below the floor.

**Boundary 3: regulation and settlement demand.** Reserve demand is not constant; quarter-ends, tax dates and Treasury settlement temporarily raise it, so the same reserve level implies different rates on different days.

**Mistake 1: runoff equals a rate hike.** Runoff changes reserve supply; a hike changes corridor parameters. They can move together or in opposite directions.

**Mistake 2: a smaller balance sheet is always better.** Runoff that is too fast can break short-term funding markets; the central bank must balance exit from accommodation against keeping reserves ample.

## Deeper note: the sequencing of runoff, reserves and the corridor

**Runoff is not simply 'selling assets'.** The central bank lets maturing bonds run off without reinvestment, the balance sheet shrinks and bank reserves fall; if the Treasury is also issuing debt and tax receipts rise, reserves fall faster. The pace depends on the maturity profile, reinvestment rules and Treasury balances.

**As reserves move from ample to scarce**, the corridor operates differently. When ample, short rates are anchored by IORB and ON RRP; when scarce, open-market operations and reserve demand matter again and repo rates are more volatile. The September 2019 repo spike was falling reserves meeting quarter-end and tax dates.

**Runoff and rate hikes** should be read separately. Hikes change the price, runoff changes the quantity; tightening both at once amplifies the shock. With high inflation and stable growth, both can run; with weakening growth, stop hiking first and run down slowly to avoid double tightening.

**Communication order**: give the market the runoff path and endpoint before executing; when funding tightens, adjust reinvestment or use repo facilities rather than stopping abruptly. The sequence and transparency of tools determine whether runoff is predictable or a shock.

**Monitoring indicators**: reserve balances, ON RRP, Treasury balances, repo-IORB spread, and the quarter-end and tax calendar. Read all five to judge whether reserves are ample or near scarce.

**Common misuses**: treating runoff as 'necessarily recessionary'; treating falling reserves as 'liquidity disappearing'; ignoring Treasury balances and quarter-end. Runoff is a quantity tool whose impact depends on the starting point, speed and buffers.

## Balance-sheet runoff checklist

When a headline says 'runoff' or 'falling reserves', separate five things before treating the balance-sheet size as the policy stance:

1. **Active sales or passive run-off?** Active sales hit market prices harder; passive run-off decays naturally but affects MBS duration and mortgage rates differently.
2. **Are reserves falling because of runoff or Treasury draining?** Tax payments, issuance and repo all move reserves around; the asset side alone misreads interbank liquidity.
3. **Which side of the corridor binds?** With ample reserves, IOER/ON RRP-like tools anchor the floor; with scarce reserves, open-market operations and the discount window matter again.
4. **Who bears rate volatility?** Money funds, banks, dealers and offshore dollar borrowers have different sensitivities; a wider or narrower corridor has distributional effects.
5. **Are the operational details sustainable?** Reserve demand shifts with regulation, payments and bank behaviour; a 'sufficient' level can become insufficient in stress.

The checklist keeps size, price and distribution separate; a conclusion missing any one of them is only half an answer.

<figure>
  <svg role="img" aria-labelledby="eco-051-en-fig4-title eco-051-en-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-051-en-fig4-title">Boundary check card</title>
    <desc id="eco-051-en-fig4-desc">Four conditions check Central-bank balance sheet, Rate corridor and balance-sheet runoff, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting.</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">At least three of four before extrapolating</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Central-bank balance sheet</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Rate corridor and balance-sheet runoff</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Consistent definitions</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Enough time window</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Boundary check card。 Four conditions check Central-bank balance sheet, Rate corridor and balance-sheet runoff, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting. Teaching decision diagram.</figcaption>
</figure>

## Exercises

1. Draw a simplified central-bank T-account showing government bonds on the asset side and reserves plus reverse repos on the liability side.
2. If assets fall by 40 billion yuan and the ON RRP balance is 60 billion, how much do reserves fall?
3. Using the worked example, change the second runoff round to 30 billion and recalculate the reserve gap and corridor position.
4. Explain why runoff with an ON RRP buffer has a smaller effect on short rates.
5. Compare the sources of credibility for the corridor floor and ceiling facilities.
6. Give an example of quarter-end reserve demand rising and explain how it affects repo rates.
7. True or false: 1 trillion yuan of runoff equals a 1 percentage-point hike. Give two counterexample conditions.
8. Why does runoff make repo rates more volatile?
9. Why does tightening through both hikes and runoff amplify the shock?
10. **Transfer.** Apply the mechanism of "Central-bank balance sheet" from "Balance-Sheet Runoff and the Rate Corridor: How Central-Bank Assets Transmit" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Balance-Sheet Runoff and the Rate Corridor: How Central-Bank Assets Transmit". Explain what evidence each type of claim would need to stand.
12. **Source check (advanced).** In "Balance-Sheet Runoff and the Rate Corridor: How Central-Bank Assets Transmit", which claim does registered core source [1] ("H.4.1 Factors Affecting Reserve Balances") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite ECO-019; compare ECO-039; neighbours FIN-005 and FIN-006. Using the core concepts of "Balance-Sheet Runoff and the Rate Corridor: How Central-Bank Assets Transmit", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is Board of Governors of the Federal Reserve System, "H.4.1 Factors Affecting Reserve Balances" (https://www.federalreserve.gov/releases/h41/current/default.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisite ECO-019; compare ECO-039; neighbours FIN-005 and FIN-006. In light of the article's core idea: Balance-sheet runoff means letting assets mature without full reinvestment, shrinking the central bank's balance sheet[1].  Also state the boundary or counterexample: Balance-sheet runoff means letting assets mature without full reinvestment, shrinking the central bank's balance sheet[1].  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

Prerequisite ECO-019; compare ECO-039; neighbours FIN-005 and FIN-006.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-051-01"></div>

<div data-photo="PH-ECO-051-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | Supports the Federal Reserve H.4.1 balance-sheet items and the reserve convention. |
| [2] Board of Governors of the Federal Reserve System | Supports open-market operations, reserve supply and the short-rate operating framework. |
| [3] European Central Bank | Supports the Eurosystem balance sheet and monetary-policy operations as a comparison. |
| [4] Bank for International Settlements | Supports international experience with runoff, reserve abundance and rate corridors. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Commercial bank branches (per 100,000 adults)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Albania (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank (IDA) to Djibouti (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid to total education executed by World Bank (including GPE funds) in Madagascar (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Laos (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Employers-Top 60 Percent (%), Male” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Board of Governors of the Federal Reserve System, *H.4.1 Factors Affecting Reserve Balances*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/releases/h41/current/default.htm>
2. Board of Governors of the Federal Reserve System, *Open Market Operations*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/monetarypolicy/openmarket.htm>
3. European Central Bank, *Eurosystem balance sheet*. European Central Bank, accessed 2026-10-30. <https://www.ecb.europa.eu/pub/annual/balance/html/index.en.html>
4. Bank for International Settlements, *Annual Economic Report 2024, II. Monetary policy in the 21st century: lessons learned and challenges ahead*. Bank for International Settlements, accessed 2026-11-23. <https://www.bis.org/publications/aer-2024/monetary-policy-21st-century-lessons-learned-challenges-ahead>
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Commercial bank branches (per 100,000 adults) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FB.CBK.BRCH.P5> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, World Bank to Albania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_ALB.TOTA.AID.WB> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, World Bank (IDA) to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_DJI.TOTA.AID.WB> (accessed 2026-12-19)
10. World Bank. *International aid to total education executed by World Bank (including GPE funds) in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_MDG.TOTA.AID.WB> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, World Bank to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_LAO.TOTA.AID.WB> (accessed 2026-12-19)
12. World Bank. *Employers-Top 60 Percent (%), Male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1.Employer.T60> (accessed 2026-12-19)
