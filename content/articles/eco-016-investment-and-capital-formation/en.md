---
lang: en
title: Investment and Capital Formation
slug: investment-and-capital-formation
summary: >-
  Capital formation measures acquisitions less disposals of produced assets on a
  gross basis, including fixed capital formation, inventories and valuables;
  only net capital formation equals an increase in the productive capital stock.
  National-accounts investment is fixed investment plus inventory change plus
  net acquisitions of valuables, and net investment subtracts depreciation, so
  positive gross investment does not guarantee a larger capital stock.
---

## Definition

**Capital formation** measures acquisitions less disposals of produced assets on a gross basis, including fixed capital formation, inventories, and valuables[2]. Physical capital includes plant, equipment, and infrastructure such as roads — OpenStax writes verbatim "The category of physical capital includes the plant and equipment that firms use as well as things like roads (also called infrastructure)."[1]. Only net capital formation, after deducting depreciation, equals the increase in the capital stock. In the national accounts, **investment** (gross capital formation) is fixed investment plus inventory change plus net acquisitions of valuables[2]. **Depreciation** is the value of capital used up in production, and **net investment** is gross investment minus depreciation [3]. Under that produced-asset definition, buying shares or bonds creates no new capital and is not investment in this sense [2].

## Intuition

All amounts here are in units of 10,000 yuan. A firm buys a machine for 100 and expects to use it for 10 years. With straight-line depreciation of 10 a year, gross investment is 100 and net investment is 90 in year 1. If the firm buys nothing in year 2, gross investment is 0 and net investment is -10, so the capital stock falls. Gross investment records how much was bought; net investment records how much the capital stock actually grew. This example uses a firm's straight-line depreciation, a business-accounting convention rather than the national-accounts one: BEA's glossary reads verbatim "In business accounting, depreciation is generally measured at historical cost, whereas in the NIPAs, the economic measure of depreciation, “consumption of fixed capital,” is measured at current cost."[4].

## Formal expression

`I_gross = I_fixed + ΔInventories + V`;

`I_net = I_gross - D`;

`K_t = K_{t-1} + I_net`;

`capital formation rate = I_gross ÷ GDP × 100%` [2].

Here D is depreciation, K is the capital stock, and V is net acquisitions of valuables. Inventory change can be positive or negative. Depreciation is an estimate: BEA's handbook footnote 1 writes verbatim of "estimates of the stocks and depreciation of fixed assets"[3] and defines "consumption of fixed capital (CFC), which is a measure of capital used up in production"[3]. Different asset lives or conventions change measured net investment and the capital stock, and the business-accounting and NIPA cost bases differ (see Intuition and [4]), so figures measured on different conventions are not directly comparable. The World Bank's gross capital formation measure also counts acquisitions less disposals of valuables, on top of fixed capital formation and inventories [2], corresponding to V in the formula.

## When it applies

1. **Investment is a flow, capital is a stock.** The capital stock rises significantly only after years of sustained investment.
2. **Only produced assets, net of disposals, count.** The World Bank definition reads verbatim "Gross capital formation includes acquisitions less disposals of produced assets for purposes of fixed capital formation, inventories or valuables."[2] — on that definition shares and bonds are not produced assets and a resale is an acquisition in one set of books against a disposal in another, both of which this article reads as creating no new capital; the page itself never discusses financial assets or second-hand goods. BEA's private fixed investment separately lists "net transactions in used assets"[3], meaning used assets moving between producing units, which is not the same thing as the newly produced capital goods discussed here.
3. **Inventory change can be negative.** An unplanned inventory buildup may signal weak demand rather than stronger investment intentions.
4. **Depreciation is estimated.** Net investment and the capital stock depend on depreciation assumptions, so figures from different conventions are not directly comparable.
5. **Deflate nominal values.** Compare investment across periods using an investment-goods price index.
6. **Capital formation is not growth.** Human capital and technology are separate components of economic growth [1]; allocation efficiency and institutions shape output just as much.

## Worked example

Suppose a firm starts the year with a capital stock of 4,000, spends 500 on equipment, records 380 in depreciation, and has zero inventory change and zero net acquisitions of valuables, all in units of 10,000 yuan. Net investment is `500 - 380 = 120`, so the capital stock ends at `4,000 + 120 = 4,120`. The capital formation rate uses economy-wide totals, not one firm's spending divided by national GDP: if a small economy invests 500 over the year and its GDP is 10,000, the rate is `500 ÷ 10,000 × 100% = 5%`. All figures are teaching assumptions, not statistics.

| Item | Value (10,000 yuan) |
| --- | ---: |
| Opening capital stock | 4,000 |
| Gross investment | 500 |
| Depreciation | 380 |
| Net investment | 120 |
| Closing capital stock | 4,120 |

The table is on the firm's own account; the 5% capital formation rate belongs to the hypothetical small economy above.

<figure>
  <svg role="img" aria-labelledby="fig-cap2-title fig-cap2-desc" viewBox="0 0 420 200" width="100%">
    <title id="fig-cap2-title">Gross investment, depreciation and the change in the capital stock</title>
    <desc id="fig-cap2-desc">A box in the centre represents the capital stock, 40 million yuan at the start of the period and 41.2 million at the end. An inflow arrow on the left is gross investment of 5 million; an outflow arrow on the right is depreciation of 3.8 million. Inventory change and net acquisitions of valuables are zero in this example. Below the box: net investment = 500 − 380 = 120.</desc>
    <rect x="165" y="72" width="140" height="58" fill="var(--accent)" opacity="0.32"></rect>
    <line x1="70" y1="101" x2="155" y2="101" stroke="var(--muted)" stroke-width="2"></line>
    <polygon points="155,93 165,101 155,109" fill="var(--muted)"></polygon>
    <line x1="305" y1="101" x2="380" y2="101" stroke="var(--muted)" stroke-width="2"></line>
    <polygon points="372,93 380,101 372,109" fill="var(--muted)"></polygon>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Unit: ten-thousand yuan (teaching example)</text>
      <text x="178" y="94">capital stock</text>
      <text x="172" y="110">opening 4,000</text>
      <text x="172" y="124">closing 4,120</text>
      <text x="160" y="88" text-anchor="end">gross investment +500</text>
      <text x="308" y="88">depreciation −380</text>
      <text x="70" y="160">net investment = 500 − 380 = 120; closing stock = 4,000 + 120</text>
      <text x="60" y="172">investment and depreciation are period flows;</text>
      <text x="60" y="186">the capital stock is a point-in-time quantity</text>
    </g>
  </svg>
  <figcaption>Figure 1: capital formation - gross investment of 5.0 million yuan (inflow) less depreciation of 3.8 million (outflow) gives net investment of 1.2 million, lifting the capital stock from 40.0 million at the start to 41.2 million at the end; inventory change and net acquisitions of valuables are zero in this example. The box and arrows are schematic and carry no scale; amounts are teaching assumptions.</figcaption>
</figure>

## Common mistakes

**Buying shares is investment.** In the national accounts, buying an existing financial asset creates no capital; only newly produced capital goods count [2].

**Falling gross investment means a smaller capital stock.** As long as gross investment exceeds depreciation, net investment stays positive and the stock keeps growing.

**All home purchases are investment.** New housing counts as residential investment — BEA writes verbatim "In the NIPAs, the construction of a new house (excluding the value of the unimproved land) is treated as an investment"[3]; a resale only transfers ownership.

**A higher investment rate means faster growth.** Returns depend on project quality, allocation, and complementary conditions, and inefficient projects can drag growth down.

### Decision sheet: capital formation, fixed investment and depreciation on one table

This sheet does not repeat the definition of “Investment and Capital Formation”. It puts “capital formation”, “fixed investment” and “depreciation” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in capital formation would move depreciation? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of capital formation first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between capital formation and fixed investment? “Buying shares is investment.” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from fixed investment to depreciation. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-016: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-016: Write the refutation. If capital formation rises and depreciation does not move as expected, fixed investment may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-016: Bring the institution back. capital formation is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-016: If only one line can survive, keep the threshold for depreciation: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-016: This sheet is not a one-off exercise. Whenever a new number appears, return to the capital formation or depreciation cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-016: When archiving the sheet for “Investment and Capital Formation”, write the capital formation and depreciation headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-016: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Boundary case: Positive gross investment can leave net capital formation at zero

Start with a capital stock of 4,000 and buy 500 of equipment during the year, all in units of 10,000 yuan. If depreciation is 380, net investment is 120 and the closing stock is 4,120; with GDP of 10,000, the capital-formation rate is 5%. If depreciation rises to 500, net investment is zero and the closing stock stays at 4,000, while gross investment and the 5% rate are unchanged. One measure says “a lot of investment”; the other says “the capital stock did not grow”.

The conclusion reverses when asset prices or depreciation conventions change: if 100 of the 500 merely replaces worn-out equipment, net investment is only 20; if research spending is capitalised, net formation changes again. The boundary is that gross investment records acquisitions less disposals, while net investment is closer to the change in the capital stock. Using gross investment to infer capacity expansion mistakes replacement for new capacity.

All numbers are teaching assumptions, not company accounts.

Capital formation also depends on composition and efficiency. The same 500 million spent on equipment, buildings or software has different effects on capacity and depreciation; if investment concentrates in low-return projects, a higher capital-formation rate can coexist with weaker productivity. Sustainability requires quantity, composition and returns together.

## Related

- Continue with: Consumption and Saving: Advanced Topic on "Consumption and Saving" and "Capital Formation" (ECO-080), Business Cycles and Output Gaps: Potential Output, Sticky Prices and Policy Lags (ECO-086).
- Prerequisites: GDP and National Accounts (ECO-011), consumption and saving (ECO-015).
- Read on: growth and productivity (ECO-017), cost of capital (FIN-016).
- Related conventions: nominal and real values (ECO-012), stocks and flows (RES-002).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Investment and Capital Formation: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Investment and Capital Formation — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Investment and Capital Formation: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Capital formation</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> measures acquisi…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Capital formatio</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">n measures</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">acquisitions</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">less disposals</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of produced…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Capital formation…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Capital formatio</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">n measures</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">acquisitions</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">less disposals…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a firm</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">starts the year…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a firm</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">starts the year</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">with a capital</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">stock of 4,000,</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">spends 500 on…</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reading order: test the problem, then the mechanism, then whether the judgment overreaches.</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">If a middle step lacks evidence, later conclusions are hypotheses, not facts.</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Structural illustration, not a new data chart; sample is the article's own argument.</text>
  </svg>
  <figcaption>Figure 2: Investment and Capital Formation — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Investment and Capital Formation: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Investment and Capital Formation: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Capital formation measures</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">acquisitions less disposals</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of produced assets on a</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">gross basis, including…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Buying shares is investment.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Investment and Capital Formation — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Investment and Capital Formation: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Investment and Capital Formation: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Capital formation</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">measures acquisitions…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Capital formation</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">measures acquisitions…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Buying shares is investment.</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Check</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Define first, then compare; never judge</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">labels only</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Correlation is not causation; a local case is not universal</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Comparison illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Investment and Capital Formation — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-016-gfcf-total-5-en-t wbf-eco-016-gfcf-total-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-016-gfcf-total-5-en-t">Gross capital formation (% of GDP): five countries (1970–2024)</title>
<desc id="wbf-eco-016-gfcf-total-5-en-d">World Bank gross capital formation as a share of GDP; complete annual observations for five countries from 1970 to 2024 (55 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,131.6 49.0,127.3 56.1,140.6 63.1,131.1 70.1,129.7 77.2,119.5 84.2,129.6 91.3,126.0 98.3,105.3 105.3,112.5 112.4,122.0 119.4,131.2 126.4,136.6 133.5,136.9 140.5,123.2 147.6,97.2 154.6,104.6 161.6,106.9 168.7,97.1 175.7,107.5 182.7,124.5 189.8,116.4 196.8,95.4 203.9,72.2 210.9,90.0 217.9,96.6 225.0,104.0 232.0,115.3 239.0,119.5 246.1,123.7 253.1,127.0 260.1,116.5 267.2,113.5 274.2,94.8 281.3,82.5 288.3,90.6 295.3,93.3 302.4,90.3 309.4,80.7 316.4,64.2 323.5,57.6 330.5,56.7 337.6,59.2 344.6,58.6 351.6,62.0 358.7,76.4 365.7,79.7 372.7,77.4 379.8,73.1 386.8,76.7 393.9,77.3 400.9,76.7 407.9,78.5 415.0,85.3 422.0,88.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,195.0 49.0,192.2 56.1,188.5 63.1,184.3 70.1,187.9 77.2,201.4 84.2,191.6 91.3,183.3 98.3,176.0 105.3,174.4 112.4,184.5 119.4,179.1 126.4,191.4 133.5,190.4 140.5,174.5 147.6,179.6 154.6,182.1 161.6,182.7 168.7,187.2 175.7,188.9 182.7,194.4 189.8,202.3 196.8,202.5 203.9,200.7 210.9,195.8 217.9,195.8 225.0,193.4 232.0,189.5 239.0,186.4 246.1,183.9 253.1,182.4 260.1,190.8 267.2,193.3 274.2,193.2 281.3,188.1 288.3,184.1 295.3,183.2 302.4,188.7 309.4,197.1 316.4,215.3 323.5,210.3 330.5,208.3 337.6,203.2 344.6,200.8 351.6,197.9 358.7,195.0 365.7,198.0 372.7,196.5 379.8,194.2 386.8,193.6 393.9,194.9 400.9,195.1 407.9,191.6 415.0,194.2 422.0,194.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,67.4 49.0,88.1 56.1,89.5 63.1,73.4 70.1,78.2 77.2,106.9 84.2,112.8 91.3,119.1 98.3,118.7 105.3,108.7 112.4,110.3 119.4,116.6 126.4,125.1 133.5,138.6 140.5,138.7 147.6,133.9 154.6,135.9 161.6,133.3 168.7,119.2 175.7,110.6 182.7,105.3 189.8,108.1 196.8,119.1 203.9,126.5 210.9,134.6 217.9,134.4 225.0,127.6 232.0,132.5 239.0,143.3 246.1,151.4 253.1,149.2 260.1,152.8 267.2,162.8 274.2,165.1 281.3,165.8 288.3,163.9 295.3,163.5 302.4,165.0 309.4,164.2 316.4,182.5 323.5,183.0 330.5,178.1 337.6,175.1 344.6,173.0 351.6,167.6 358.7,166.4 365.7,168.2 372.7,166.0 379.8,163.2 386.8,162.1 393.9,164.6 400.9,162.1 407.9,156.6 415.0,159.6 422.0,160.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,129.0 49.0,134.1 56.1,141.0 63.1,148.4 70.1,164.4 77.2,175.9 84.2,169.4 91.3,171.5 98.3,169.8 105.3,158.9 112.4,160.1 119.4,174.9 126.4,183.1 133.5,178.6 140.5,180.0 147.6,183.3 154.6,183.2 161.6,186.5 168.7,182.4 175.7,176.9 182.7,173.6 189.8,168.2 196.8,171.5 203.9,179.8 210.9,177.6 217.9,178.0 225.0,183.6 232.0,183.9 239.0,180.3 246.1,182.0 253.1,180.8 260.1,187.5 267.2,202.0 274.2,205.2 281.3,208.3 288.3,209.9 295.3,203.5 302.4,198.5 309.4,198.0 316.4,214.0 323.5,205.5 330.5,195.9 337.6,205.9 344.6,204.1 351.6,202.3 358.7,205.8 365.7,204.9 372.7,199.6 379.8,194.5 386.8,196.1 393.9,194.3 400.9,189.3 407.9,186.2 415.0,193.0 422.0,197.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,212.9 49.0,207.3 56.1,205.4 63.1,210.1 70.1,188.9 77.2,205.4 84.2,206.1 91.3,196.8 98.3,188.1 105.3,182.9 112.4,205.4 119.4,171.9 126.4,174.3 133.5,197.1 140.5,184.6 147.6,167.0 154.6,169.1 161.6,170.5 168.7,167.9 175.7,164.7 182.7,162.1 189.8,174.3 196.8,161.5 203.9,187.8 210.9,167.8 217.9,152.0 225.0,187.5 232.0,171.2 239.0,175.2 246.1,141.9 253.1,171.3 260.1,147.8 267.2,145.8 274.2,142.6 281.3,118.9 288.3,105.9 295.3,97.2 302.4,80.7 309.4,100.4 316.4,95.7 323.5,92.8 330.5,93.9 337.6,100.8 344.6,124.8 351.6,123.5 358.7,135.5 365.7,146.3 372.7,141.8 379.8,134.2 386.8,146.7 393.9,153.2 400.9,135.5 407.9,123.1 415.0,122.7 422.0,122.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">48.6 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">15.5 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1970</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: Gross capital formation (% of GDP): five countries (1970–2024). Unit: % of GDP; sample: 5 countries, complete annual series from 1970 to 2024, 55 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (NE.GDI.TOTL.ZS), see source [2]; reproducible data table: docs/data-verification/wb-eco-016-gfcf-total.csv.</figcaption>
</figure>

## Exercises

1. **Concept check.** Does buying shares on a secondary market count as investment in GDP?
2. **Calculation.** Gross investment is 600, depreciation is 450, and the opening capital stock is 5,000, all in units of 10,000 yuan. Find net investment and the closing capital stock.
3. **Conditions.** Why should gross investment rates be compared across countries with care?
4. **Source check (advanced).** In "Investment and Capital Formation", which claim does registered core source [1] ("Principles of Economics 3e, 20.3 Components of Economic Growth") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: Prerequisites: GDP and National Accounts (ECO-011), consumption and saving (ECO-015). Using the core concepts of "Investment and Capital Formation", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Concept check.** In 2–3 sentences, explain the core concept of "Investment and Capital Formation" and state one assumption or boundary.
7. **Condition check.** Condition 1 in the "when it applies" section of "Investment and Capital Formation" is: Investment is a flow, capital is a stock. The capital stock rises significantly only after years of sustained investment. Explain why it is necessary and give a counterexample or consequence when it fails.
8. **Condition check.** Condition 2 in the "when it applies" section of "Investment and Capital Formation" is: Only produced assets, net of disposals, count. The World Bank definition reads verbatim "Gross capital formation includes acquisitions less disposals  Explain why it is necessary and give a counterexample or consequence when it fails.
9. **Condition check.** Condition 3 in the "when it applies" section of "Investment and Capital Formation" is: Inventory change can be negative. An unplanned inventory buildup may signal weak demand rather than stronger investment intentions. Explain why it is necessary and give a counterexample or consequence when it fails.
10. **Condition check.** Condition 4 in the "when it applies" section of "Investment and Capital Formation" is: Depreciation is estimated. Net investment and the capital stock depend on depreciation assumptions, so figures from different conventions are not dire Explain why it is necessary and give a counterexample or consequence when it fails.
11. **Condition check.** Condition 5 in the "when it applies" section of "Investment and Capital Formation" is: Deflate nominal values. Compare investment across periods using an investment-goods price index. Explain why it is necessary and give a counterexample or consequence when it fails.

<details>
<summary>Suggested answers</summary>

**1.** No. No new capital good is produced; only ownership of an existing asset changes hands.

**2.** Net investment is `600 - 450 = 150`; the closing capital stock is `5,000 + 150 = 5,150`, in units of 10,000 yuan.

**3.** Relative investment-goods prices, depreciation conventions, the composition of capital, and the structure of GDP all differ; a high investment rate can also reflect low-return projects, so the ratio alone is not enough.

**4.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 20.3 Components of Economic Growth" (https://openstax.org/books/principles-economics-3e/pages/20-3-components-of-economic-growth, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: Prerequisites: GDP and National Accounts (ECO-011), consumption and saving (ECO-015). In light of the article's core idea: Capital formation measures acquisitions less disposals of produced assets on a gross basis, including fixed capital formation, inventories, and valuables[2].  Also state the boundary or counterexample: Investment is a flow, capital is a stock.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer: Capital formation measures acquisitions less disposals of produced assets on a gross basis, including fixed capital formation, inventories, and valuables[2].  Boundary or assumption: Investment is a flow, capital is a stock. 

**7.** Reference answer: Investment is a flow, capital is a stock. The capital stock rises significantly only after years of sustained investment. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

**8.** Reference answer: Only produced assets, net of disposals, count. The World Bank definition reads verbatim "Gross capital formation includes acquisitions less disposals of produced assets for purposes of fixed capital formation, inventories or valuables."[2] — on that definition shares and bonds are not produced assets and a resale is an acquisition in one set of books against a disposal in another, both of which this article reads as creating no new capital; the page itself never discusses financial assets or second-hand goods. BEA's private fixed investment separately lists "net transactions in used assets"[3], meaning used assets moving between producing units, which is not the same thing as the newly produced capital goods discussed here. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

**9.** Reference answer: Inventory change can be negative. An unplanned inventory buildup may signal weak demand rather than stronger investment intentions. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

**10.** Reference answer: Depreciation is estimated. Net investment and the capital stock depend on depreciation assumptions, so figures from different conventions are not directly comparable. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

**11.** Reference answer: Deflate nominal values. Compare investment across periods using an investment-goods price index. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-016-01"></div>

<div data-photo="PH-ECO-016-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Physical capital, human capital, and technology are components of economic growth, and investment in them pays off in higher productivity. Re-retrieved 2026-11-03: the page states verbatim "The category of physical capital includes the plant and equipment that firms use as well as things like roads (also called infrastructure).", so roads count as physical capital. The words residential, depreciation and inventories never appear on it, so residential investment and depreciation measurement are not supported by this source. |
| [2] World Bank | Gross capital formation includes acquisitions less disposals of produced assets for fixed capital formation, inventories, or valuables, expressed as a percentage of GDP. Re-retrieved 2026-11-03: the embedded sourceNote reads verbatim "Gross capital formation includes acquisitions less disposals of produced assets for purposes of fixed capital formation, inventories or valuables.". The page never says financial assets, second-hand or used assets, so how resales and financial assets are treated is this article's reading of that sentence, not the page's wording. |
| [3] U.S. Bureau of Economic Analysis | Private fixed investment includes structures, equipment, and intellectual property products; it measures gross additions to the capital stock before subtracting depreciation, and net investment equals gross investment minus depreciation. Retrieved 2026-11-03 from the PDF text layer (line wraps joined): "In the NIPAs, the construction of a new house (excluding the value of the unimproved land) is treated as an investment"; depreciation as "For a description of the methodology for BEA's estimates of the stocks and depreciation of fixed assets and of the investment flows used to derive them" (footnote 1) and "consumption of fixed capital (CFC), which is a measure of capital used up in production"; and "The bulk of PFI consists of capital expenditures by private business--including expenditures on new structures, equipment, and intellectual property products; net transactions in used assets" (the "--" is this PDF's dash), so net transactions in used assets really do sit inside private fixed investment. The words infrastructure and straight-line never appear in this chapter: infrastructure is carried by the OpenStax source, and straight-line depreciation is a business-accounting convention. |
| [4] U.S. Bureau of Economic Analysis | The entry reads verbatim "In business accounting, depreciation is generally measured at historical cost, whereas in the NIPAs, the economic measure of depreciation, “consumption of fixed capital,” is measured at current cost.", so business accounting uses historical cost while the NIPAs measure consumption of fixed capital at current cost and the two figures are not interchangeable. The words estimate and straight-line never appear on the page, so the estimation method and asset lives are not supported by it. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Gross fixed capital formation, private sector (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Gross fixed capital formation, private sector (% of GDP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Gross fixed capital formation (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Gross fixed capital formation (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Fixed telephone subscriptions (per 100 people)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

The bracketed numbers in the text refer to the sources below.

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "20.3 Components of Economic Growth." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/20-3-components-of-economic-growth> (accessed 2026-10-30)
2. World Bank. "Gross capital formation (% of GDP)." <https://data.worldbank.org/indicator/NE.GDI.TOTL.ZS> (accessed 2026-10-30)
3. U.S. Bureau of Economic Analysis. "NIPA Handbook: Concepts and Methods of the U.S. National Income and Product Accounts, Chapter 6: Private Fixed Investment." <https://www.bea.gov/resources/methodologies/nipa-handbook/pdf/chapter-06.pdf> (accessed 2026-10-30)
4. U.S. Bureau of Economic Analysis. "Glossary entry: Depreciation." <https://www.bea.gov/help/glossary/depreciation> (accessed 2026-11-03)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
7. World Bank. *Gross fixed capital formation, private sector (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.FPRV.CN> (accessed 2026-12-19)
8. World Bank. *Gross fixed capital formation, private sector (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.FPRV.ZS> (accessed 2026-12-19)
9. World Bank. *Gross fixed capital formation (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.FTOT.CD> (accessed 2026-12-19)
10. World Bank. *Gross fixed capital formation (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.FTOT.CN> (accessed 2026-12-19)
11. World Bank. *Fixed telephone subscriptions (per 100 people) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IT.MLT.MAIN.P2> (accessed 2026-12-19)
