---
lang: en
title: 'The Carbon-Market Compliance Cycle: Allowances, MRV and Price Caps'
slug: carbon-market-compliance-cycle-mrv-price-cap
summary: >-
  A carbon market is not simply emissions trading; it is a compliance cycle of
  allowance allocation, emissions monitoring, verification, surrender and
  penalties. Price caps, allowance reserves and stability mechanisms decide
  whether the carbon price fails under stress.
---


## Definition and intuition

A **carbon market** is a system in which the government sets an emissions cap or intensity target, allocates allowances to regulated firms and allows trading. Its price is not an environmental tax but a signal of allowance scarcity.

The **compliance cycle** has five stages: **allocation** (free or auctioned), **emissions monitoring** (MRV: monitoring, reporting, verification), **surrender** (firms submit allowances), **shortfall handling** (buy allowances or use offsets), and **penalties and disclosure**. Weak execution at any stage distorts the price.

Two designs dominate: **cap-and-trade** sets an absolute cap; **baseline-and-credit** sets an intensity baseline and creates tradable credits for outperformance. Their price meanings differ[1][2].

## Formal expression and worked example

Suppose a firm emits 1.2 million tonnes, receives 1.0 million free allowances and faces a 200,000-tonne shortfall. At 80 yuan per tonne, compliance costs 16 million yuan; if abatement costs 60 yuan per tonne and the firm can cut 100,000 tonnes, it buys the other 100,000, for a total cost of `10×60+10×80=14 million yuan`.

At 120 yuan per tonne, the firm abates more; with a 100-yuan price cap, the government releases reserve allowances above the cap and the price is capped. The cap protects firms but weakens abatement incentives; a price floor protects investors but can create surplus allowances.

If MRV finds 100,000 tonnes under-reported, the shortfall rises from 200,000 to 300,000 and compliance cost rises by 8 million; data quality directly changes market supply and demand. All numbers are teaching assumptions.

## Three mechanisms

**Mechanism 1: allowance reserve.** The government holds allowances back, releasing them when prices are high and withdrawing them when low; reserve size and rules determine the stabilisation effect.

**Mechanism 2: price corridor.** A ceiling prevents runaway prices and a floor prevents under-investment; too narrow a corridor weakens the signal, too wide makes it ineffective.

**Mechanism 3: offsets and border adjustment.** Offset credits lower cost but raise quality and additionality concerns; a carbon border adjustment mechanism extends the carbon price to imports.

Effectiveness depends on coverage, cap size, MRV quality and stability mechanisms; the price level alone is insufficient[3][4].

## Figures

A practical test is to check whether the cap was actually hit in the last compliance year and whether banking rules changed the spot-futures spread. If neither happened, the cap is a decoration.

<figure>
<svg role="img" aria-labelledby="fig-carbon-market-compliance-cycle-mrv-price-cap-1-title fig-carbon-market-compliance-cycle-mrv-price-cap-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-carbon-market-compliance-cycle-mrv-price-cap-1-title">Five stages of the compliance cycle</title>
<desc id="fig-carbon-market-compliance-cycle-mrv-price-cap-1-desc">Five steps: allocation, emissions monitoring, verification, surrender, penalties.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Carbon compliance chain</text>
<text x="24" y="54" font-size="11" text-anchor="start">Allocation, emissions, verificatio</text>
<text x="24" y="68" font-size="11" text-anchor="start">n, surrender and penalties.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Allowances</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">1.0m t</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Emissions</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">1.2m t</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Verification</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">MRV</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Surrender</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">Submit</text>
<rect x="502" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="557" y="140" font-size="12" text-anchor="middle">Penalty</text>
<text x="557" y="184" font-size="12" text-anchor="middle" font-weight="700">Breach</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="491" y1="160" x2="501" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: five stages of the compliance cycle; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-carbon-market-compliance-cycle-mrv-price-cap-2-title fig-carbon-market-compliance-cycle-mrv-price-cap-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-carbon-market-compliance-cycle-mrv-price-cap-2-title">Carbon price and compliance cost</title>
<desc id="fig-carbon-market-compliance-cycle-mrv-price-cap-2-desc">Cost for a 200,000-tonne shortfall at two prices.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Compliance cost at different carbon prices</text>
<text x="24" y="54" font-size="11" text-anchor="start">At 80 yuan/tonne cost is 16 millio</text>
<text x="24" y="68" font-size="11" text-anchor="start">n; at 120 yuan it is 24 million.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">80 yuan</text>
<rect x="178" y="78" width="240" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">16m</text>
<text x="20" y="145" font-size="12">120 yuan</text>
<rect x="178" y="126" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">24m</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: million yuan.</text>
</g>
</svg>
<figcaption>Figure 2: carbon price and compliance cost; teaching assumptions.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-carbon-market-compliance-cycle-mrv-price-cap-3-title fig-carbon-market-compliance-cycle-mrv-price-cap-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-carbon-market-compliance-cycle-mrv-price-cap-3-title">Two-dimensional matrix of carbon markets</title>
<desc id="fig-carbon-market-compliance-cycle-mrv-price-cap-3-desc">Axes: allowance tightness and MRV quality; quadrants map to effective, high-but-distorted, weak and surplus.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four carbon-market states by allowance</text>
<text x="24" y="49" font-size="16" text-anchor="start">tightness and MRV quality</text>
<text x="24" y="54" font-size="11" text-anchor="start">Tight cap with high MRV is most ef</text>
<text x="24" y="68" font-size="11" text-anchor="start">fective; loose cap with low MRV is</text>
<text x="24" y="82" font-size="11" text-anchor="start"> most distorted.</text>
<text x="40" y="68" font-size="11">Tight cap</text>
<text x="40" y="286" font-size="11">Loose cap</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Low MRV</text>
<text x="500" y="314" font-size="11" text-anchor="middle">High MRV</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">High but distorted</text>
<text x="108" y="130" font-size="11" text-anchor="start">Tight cap, low MRV</text>
<text x="108" y="170" font-size="11" font-weight="700">Data risk</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Effective</text>
<text x="350" y="130" font-size="11" text-anchor="start">Tight cap, high MRV</text>
<text x="350" y="170" font-size="11" font-weight="700">Strong signal</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Weak market</text>
<text x="108" y="244" font-size="11" text-anchor="start">Loose cap, low MRV</text>
<text x="108" y="284" font-size="11" font-weight="700">Low price</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Surplus</text>
<text x="350" y="244" font-size="11" text-anchor="start">Loose cap, high MRV</text>
<text x="350" y="284" font-size="11" font-weight="700">Allowance build-up</text>
</g>
</svg>
<figcaption>Figure 3: two-dimensional matrix of carbon markets; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links allocation, emissions, verification, surrender and penalties into the compliance chain. Figure 2 compares compliance costs at different carbon prices. Figure 3 uses allowance tightness and MRV quality axes to mark four carbon-market states. All numbers are teaching assumptions.

## Conditions, boundaries and common mistakes

**Boundary 1: higher carbon prices are not always better.** Too high raises costs and carbon leakage; too low fails to abate; coverage and the cap matter.

**Boundary 2: free allowances are not a subsidy.** Free allocation addresses leakage and competitiveness but lowers revenue and can create windfall profits; the auction share affects fiscal and efficiency outcomes.

**Boundary 3: offset quality varies.** Forestry, methane and industrial offsets differ in additionality, permanence and monitoring; offsets are not equivalent to abatement.

**Mistake 1: a carbon market is a tax.** It trades allowances and the price is set by supply and demand; a carbon tax fixes the price. The mechanisms differ.

**Mistake 2: a higher carbon price always cuts emissions.** If the cap is loose or offsets abundant, a higher price may just pass through costs without reducing emissions.

## Deeper note: compliance cycles, MRV and price caps

**The carbon price is not the social cost of carbon** but the marginal abatement cost of compliance entities within the compliance cycle. Cap size, compliance deadlines, borrowing rules, offsets and market supervision decide the price; the same cap curve can produce very different prices under different rules.

**Compliance cycles** create seasonality. Before the deadline, short entities buy and prices rise; after compliance, demand falls and prices drop. Banking smooths prices; without borrowing, short-term shortages can push prices to the cap.

**MRV (monitoring, reporting, verification)** is the foundation. Inaccurate emissions data make allowances meaningless; verifier independence, data frequency and penalties determine compliance quality. MRV costs fall harder on small firms and may force exit or consolidation.

**Price floors and caps** limit extreme volatility. A cap protects costs but may weaken abatement incentives; a floor protects investment but raises burdens. When the cap triggers, governments may release reserves or allow more offsets; when the floor triggers, they may buy back allowances.

**Offset projects** (forestry, methane, industrial efficiency) lower compliance cost but vary in quality; additionality, permanence and leakage are key. Low-quality offsets undermine environmental integrity and depress prices.

**Financialisation** brings liquidity and speculation, plus risk and regulatory need. Carbon futures, options and funds improve price discovery but can amplify volatility; spot and derivative supervision must coordinate.

**Measurement**: cap, compliance gap, price, volume, offset share, MRV coverage and penalties. A single price does not show market health.

**Common misuses**: treating the carbon price as a universal signal, offsets as free abatement, the cap as 'safety', and ignoring MRV and compliance cost.

**Finally**, a carbon market is rules plus data plus finance; price is the result, and design determines whether it delivers abatement.

## Carbon-market checklist

To judge whether a carbon market works, do not look only at the price. Split eight questions:

1. **Does the cap match the abatement target?** Allowance volume, auction share and reserves set scarcity; a loose cap makes any price nominal.
2. **Is MRV independently verifiable?** Monitoring, reporting and verification boundaries, frequency and penalties determine data quality; self-reporting understates emissions.
3. **Does coverage miss large sources?** Sector, installation and gas coverage set leakage risk; power-only systems miss industrial process emissions.
4. **How are allowances allocated?** Free allocation, auctions and benchmarking affect opportunity cost and distribution; free allowances can create windfall profits.
5. **Do price floors and ceilings distort the signal?** A ceiling weakens scarcity, a floor raises compliance cost; state trigger and adjustment rules.
6. **Is banking and borrowing allowed?** Banking smooths prices, borrowing can mortgage future abatement; rules set intertemporal risk.
7. **How good are offset credits?** Additionality, permanence and double counting in forestry, CDM and voluntary credits need separate audit.
8. **How does it interact with power markets and carbon taxes?** Overlapping policies can double-charge or cancel; compute the total marginal cost.

Quality is not a rising price but a credible scarcity signal from cap, MRV, coverage and intertemporal rules.

Finally, test carbon-market effectiveness through behaviour: did covered firms change investment, did abatement occur inside the cap, did the price pass through to power and industrial costs? Price movement without real abatement is not success.

**Minimum action:** pick one covered sector, check the cap, MRV frequency and price-ceiling rules, then use firm investment data to test whether the price changed decisions.

**Record:** timestamp allowance adjustments, MRV penalties and price interventions so policy-event studies are possible.

**In one line:** a carbon price without real abatement is just a number.

**Note:** archive allowance and MRV rules by version.

## What would change the conclusion

Carbon-market effectiveness depends on the cap, MRV and price rules:

1. **The cap is too loose.** If allowances exceed actual emissions, the price falls to the floor and abatement incentives disappear.
2. **MRV is not credible.** If monitoring and verification are captured, under-reported emissions and overstated offsets distort the signal.
3. **Offset quality is poor.** If additionality, permanence and double counting cannot be verified, offsets replace real abatement.
4. **The price ceiling binds.** If the ceiling is triggered for long periods, the market cannot signal scarcity and investment returns to administrative allocation.
5. **Coverage misses large sources.** If industrial processes and imported carbon are excluded, leakage offsets local abatement.

**Practical implication:** carbon markets should be judged by real abatement, not price performance; cap, MRV and coverage decide whether the signal is credible.

## Reading supplement

Read the compliance cycle together with intertemporal storage. If allowances can be banked without limit, current abatement cost competes with expected future prices and the spot price no longer reflects this year’s shortage alone; if borrowing is restricted, near-deadline compliance amplifies volatility. A price cap works only if it actually triggers in scarcity, has an auction or cost-containment reserve, and MRV reveals the gap in time.

<figure>
  <svg role="img" aria-labelledby="fig-mkt-044-4-boundary-title fig-mkt-044-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-mkt-044-4-boundary-title">Four boundary conditions</title>
    <desc id="fig-mkt-044-4-boundary-desc">At least three of four conditions—Carbon markets, Compliance and MRV, Data definition, Time window—must hold before extending the conclusion; with fewer than three it remains a hypothesis. Teaching illustration; unit: conditions.</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Boundary check: at least 3 of 4 conditions</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Carbon markets</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Compliance and MRV</text>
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
  <figcaption>Figure 4:At least three of four conditions—Carbon markets, Compliance and MRV, Data definition, Time window—must hold before extending the conclusion; with fewer than three it remains a hypothesis. Teaching illustration; unit: conditions.; sample: teaching assumption (MKT-044); units: as labelled in the figure.</figcaption>
</figure>

## Exercises

1. List the five stages of the carbon compliance cycle.
2. Emissions 1.2 million tonnes, allowances 1.0 million: what is the shortfall?
3. Carbon price 80 yuan/tonne: what is compliance cost?
4. Abate 100,000 tonnes at 60 yuan/tonne: what is total cost?
5. How does a price cap affect abatement incentives?
6. How does 100,000 tonnes of under-reporting change the shortfall?
7. True or false: a higher carbon price always cuts more emissions. State two conditions.
8. Why is the carbon price the marginal abatement cost of compliance entities rather than the social cost of carbon?
9. Whom do price caps and floors protect, and what side effects do they have?
10. In "The Carbon-Market Compliance Cycle: Allowances, MRV and Price Caps": Mark each of the four boundary conditions 0 or 1; if only two hold, write a counterexample that defeats the conclusion.
11. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "Carbon markets" really supports the sentence, and one checks whether a counterfactual is falsifiable.
12. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "The Carbon-Market Compliance Cycle: Allowances, MRV and Price Caps". Explain what evidence each type of claim would need to stand.
13. **Source check (advanced).** In "The Carbon-Market Compliance Cycle: Allowances, MRV and Price Caps", which claim does registered core source [1] ("AR6 Climate Change 2022: Mitigation of Climate Change, Chapter 13: National and Sub-national Po…") support? State the claim and give two checks for the source's currency and definition.
14. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite MKT-012; compare MKT-013; neighbours ECO-056 and MKT-031. Using the core concepts of "The Carbon-Market Compliance Cycle: Allowances, MRV and Price Caps", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**13.** Reference answer: source [1] is Intergovernmental Panel on Climate Change, "AR6 Climate Change 2022: Mitigation of Climate Change, Chapter 13: National and Sub-national Policies and Institutions" (https://www.ipcc.ch/report/ar6/wg3/chapter/chapter-13/, accessed 2026-11-21), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**14.** Reference answer: Prerequisite MKT-012; compare MKT-013; neighbours ECO-056 and MKT-031. In light of the article's core idea: A carbon market is a system in which the government sets an emissions cap or intensity target, allocates allowances to regulated firms and allows trading.  Also state the boundary or counterexample: A carbon market is a system in which the government sets an emissions cap or intensity target, allocates allowances to regulated firms and allows trading.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Further reading: major carbon markets and evidence

**The EU ETS** is the largest carbon market, using cap-and-trade, auctions and free allocation, with a Market Stability Reserve absorbing surplus allowances; the price cap is indirect through the MSR and offset rules.

**China's national ETS** launched in 2021, initially covering power, with free allocation and a developing MRV and penalty system; price discovery and liquidity are still maturing.

**RGGI** in the US Northeast is a regional power-sector market using auctions and investment rebates; California's cap-and-trade combines with offsets.

**Evidence**: the link between carbon prices, abatement, innovation and fuel switching depends on cap tightness, offset quality and market design; low prices are not necessarily ineffective, high prices not necessarily abating.

**Reading suggestion**: compare ETS, RGGI and California on cap, MSR, offsets and MRV; read the price in institutional context.

## Related

Prerequisite MKT-012; compare MKT-013; neighbours ECO-056 and MKT-031.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-044-01"></div>

<div data-photo="PH-MKT-044-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Intergovernmental Panel on Climate Change | Supports national and subnational climate policies, mitigation instruments and carbon pricing. |
| [2] OECD Publishing | Supports effective carbon rates, emissions trading and sectoral coverage comparisons. |
| [3] World Bank | Supports global carbon-pricing instruments, price levels and revenue use. |
| [4] OpenStax | Supports supply-demand equilibrium, price ceilings and shortage analysis. |
| [5] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Exports of goods and services (constant LCU)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Carbon dioxide (CO2) emissions (total) excluding LULUCF (% change from 1990)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, AfDB to Guinea (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, ADPP (Humana People to People) to Guinea Bissau (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, GIZ to Kyrgyzstan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. IPCC, *AR6 Climate Change 2022: Mitigation of Climate Change, Chapter 13: National and Sub-national Policies and Institutions*. Intergovernmental Panel on Climate Change, accessed 2026-11-21. <https://www.ipcc.ch/report/ar6/wg3/chapter/chapter-13/>
2. OECD, *Effective Carbon Rates 2023: Pricing Greenhouse Gas Emissions through Taxes and Emissions Trading*. OECD Publishing, accessed 2026-11-23. <https://www.oecd.org/en/publications/effective-carbon-rates-2023_b84d5b36-en.html>
3. World Bank, *State and Trends of Carbon Pricing 2024*. World Bank, accessed 2026-11-23. <https://openknowledge.worldbank.org/bitstreams/d14ff4b1-823f-4d70-927c-456449772089/download>
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 3.1 Demand, Supply, and Equilibrium in Markets for Goods and Services*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/3-1-demand-supply-and-equilibrium-in-markets-for-goods-and-services>
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
7. World Bank. *Exports of goods and services (constant LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NE.EXP.GNFS.KN> (accessed 2026-12-19)
8. World Bank. *Carbon dioxide (CO2) emissions (total) excluding LULUCF (% change from 1990) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CO2.ZG.AR5> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, AfDB to Guinea (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_GIN.BAS.AID.ADPP.AFDB> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, ADPP (Humana People to People) to Guinea Bissau (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_GNB.BAS.AID.ADPP.HUM> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, GIZ to Kyrgyzstan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_KGZ.BAS.AID.ADPP.GIZ> (accessed 2026-12-19)
