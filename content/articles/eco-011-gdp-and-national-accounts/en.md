---
lang: en
title: GDP and National Accounts
slug: gdp-and-national-accounts
summary: GDP is the market value of final goods and services produced within a country in a period; production, income, and expenditure measures should give the same total.
---


## Definition

**Gross domestic product (GDP)** is the market value of all final goods and services produced within a country or territory in a given period [1]. It can be measured through production (value added), income (factor payments plus production taxes net of subsidies and depreciation), or expenditure (final uses), and the three approaches should agree in theory; OpenStax 19.1 presents the production-side, demand-side and income-side measures as views of the same total[1]. BEA calls GDP a comprehensive measure of U.S. economic activity that measures the value of the final goods and services produced in the United States [2].

## Intuition

Consider a bread chain: a farmer sells wheat for 100 yuan, a mill sells flour for 180 yuan, a bakery sells bread for 300 yuan, and a retailer sells it to consumers for 360 yuan. Summing the four sales gives 940 yuan, but wheat, flour, and bread are intermediate inputs, so direct addition double counts. GDP counts only the final sale of 360 yuan. Value added gives 100 + 80 + 120 + 60 = 360 yuan, the same total.

## Formal expression

The expenditure approach is

`Y = C + I + G + (X - M)`,

where C is household consumption, I is business investment and inventory change, G is government purchases, and X - M is net exports [1]. The income approach adds wages, rents, interest, and profits [1]; standard national accounts also include production taxes net of subsidies and depreciation (a standard presentation added here, not attributed to [1]); the production approach adds value added across industries. GDP per capita = GDP ÷ population. GDP is a flow measured in currency per period; comparisons must state nominal or real and whether the data are seasonally adjusted.

## When it applies

1. **Only final goods count.** Intermediate inputs are excluded to avoid double counting.
2. **Production occurs inside the territory.** Under the domestic principle, foreign-owned firms producing locally count, while residents producing abroad do not.
3. **Only market production is counted.** The textbook states verbatim: "The entire underground economy of services paid “under the table” and illegal sales should be counted, but is not, because it is impossible to track these sales."[1] and "Also, production of some goods—such as home production as when you make your breakfast—is not counted because these goods are not sold in the marketplace."[1]. This site did not retrieve the SNA text on estimating own-account production of goods, so no claim about that convention is made here; readers working within SNA should consult its provisions directly.
4. **GDP is a period flow.** It does not measure wealth stocks, distribution, environmental costs, or leisure.
5. **Revisions and conventions matter.** The publishing agency states verbatim "Previously published estimates contain historical data and have since been revised."[2]. For cross-country comparison the conversion basis must be declared: the World Bank keeps "GDP (current US$)" and "GDP, PPP (constant 2021 international $)" as two distinct series[3].

## Worked example

Suppose an economy has C = 600, I = 150, G = 200, X = 120, and M = 170, all in 100 million yuan. Then

`GDP = 600 + 150 + 200 + (120 - 170) = 900` (100 million yuan),

and net exports are -50. The shares are shown below. With a population of 30 million, GDP per capita is 900 × 100 million ÷ 30 million = 3,000 yuan. All figures are teaching assumptions.

| Item | 100 million yuan | Share of GDP |
| --- | ---: | ---: |
| Household consumption C | 600 | 66.7% |
| Investment I | 150 | 16.7% |
| Government purchases G | 200 | 22.2% |
| Net exports X - M | -50 | -5.6% |
| GDP | 900 | 100% |

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-gdp-title fig-gdp-desc" viewBox="0 0 460 230" width="100%">
    <title id="fig-gdp-title">Production, income, and expenditure views of GDP</title>
    <desc id="fig-gdp-desc">Three boxes show production, income, and expenditure, each with GDP of 900 (100 million yuan). Arrows link them in a loop, showing that the same output can be measured as value added, factor income, or final expenditure.</desc>
    <defs>
      <marker id="gdp-arrow" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
        <path d="M0,0 L6,3 L0,6 Z" fill="var(--muted)"></path>
      </marker>
    </defs>
    <g fill="var(--surface-2)" stroke="var(--border)" stroke-width="1.2">
      <rect x="20" y="64" width="120" height="70" rx="6"></rect>
      <rect x="170" y="64" width="120" height="70" rx="6"></rect>
      <rect x="320" y="64" width="120" height="70" rx="6"></rect>
    </g>
    <g fill="none" stroke="var(--muted)" stroke-width="1.6" marker-end="url(#gdp-arrow)">
      <line x1="140" y1="92" x2="168" y2="92"></line>
      <line x1="290" y1="92" x2="318" y2="92"></line>
      <path d="M380,134 L380,180 L80,180 L80,136"></path>
    </g>
    <g fill="var(--text)" font-size="12" font-family="inherit" text-anchor="middle">
      <text x="80" y="88">production</text>
      <text x="80" y="106" fill="var(--muted)">value added 900</text>
      <text x="230" y="84">income</text>
      <text x="230" y="102" fill="var(--muted)" font-size="8">wages, interest, rents, profits</text>
      <text x="230" y="120" fill="var(--muted)">900</text>
      <text x="380" y="88">expenditure</text>
      <text x="380" y="106" fill="var(--muted)">C+I+G+NX 900</text>
      <text x="230" y="205" fill="var(--muted)" font-size="11">three views of the same output (hypothetical)</text>
    </g>
  </svg>
  <figcaption>Figure 1： in this hypothetical economy GDP is 900 (100 million yuan), and the production, income, and expenditure views give the same total. The income box lists factor incomes only; production taxes net of subsidies and depreciation are not itemised. A teaching diagram, not real statistics.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Common mistakes

**GDP is wealth.** GDP is a period flow; wealth is a stock. Disaster reconstruction can raise GDP without raising welfare.

**Intermediate goods are included.** Only final output or value added is counted.

**Used homes and stock trades count.** Only the associated commissions and services count, not the asset transfer [1].

**GDP growth equals a proportional rise in living standards.** Population, distribution, home production, environment, and leisure also matter.

<!-- kp-supplement:start -->
## Knowledge-point review

### GDP

**Definition**: GDP is the market value of final goods and services produced within a country in a period, measured by location rather than ownership nationality.

**Mechanism**: The expenditure approach sums consumption, investment, government spending and net exports; production sums value added, and income sums factor payments, all of which should reconcile.

**Example**: For example, a foreign-owned factory producing and exporting locally adds to local GDP, while profit repatriation does not change the location basis.

**Boundary**: GDP excludes household work, the informal economy, environmental depletion and distribution; real GDP also removes price effects, so it is not a welfare total.

### income and expenditure

**Definition**: National accounts record the same economic flow from production, income and expenditure sides, which should balance in theory.

**Mechanism**: Firm value added becomes wages, profits, rents and taxes; households then consume, save or pay taxes, and saving returns to spending through finance and investment.

**Example**: For example, workers consume part of wages and save the rest; banks lend the saving to firms for investment, closing the aggregate flow.

**Boundary**: Statistical discrepancies, inventories and transfers prevent exact equality; income differs from disposable income, and taxes and transfers must be handled separately.

### price index

**Definition**: A price index tracks the weighted price of a basket of goods and services over time and is used to strip out inflation.

**Mechanism**: Laspeyres uses base-period quantities and Paasche current quantities; weights, substitution and quality adjustment determine index bias.

**Example**: For example, food has a large CPI weight, so food inflation lifts the index while cheaper electronics offset only part.

**Boundary**: A price index is not a single cost of living; household baskets, regional prices and quality change create different experiences, and chained weighting and hedonic adjustment are imperfect.

### nominal and real

**Definition**: Nominal values use current prices, while real values use constant prices or purchasing power; real equals nominal adjusted by a price index.

**Mechanism**: Real growth removes inflation and the real interest rate is approximately the nominal rate minus inflation; comparisons require a common base and definition.

**Example**: For example, a 5 percent nominal wage rise with 6 percent inflation cuts purchasing power by about 1 percent, so a raise is not necessarily better living.

**Boundary**: The nominal-real split does not settle distribution or quality; different indices, after-tax income and regions can produce different adjusted conclusions.

### employment

**Definition**: Employment counts people with paid work or self-employment during a reference period, while unemployment counts those able to work, seeking work and without a job.

**Mechanism**: The unemployment rate divides unemployed by the labour force; participation, hours, temporary work and hidden unemployment add context.

**Example**: For example, working one hour a week can count as employed, yet low pay and short hours mean poor job quality.

**Boundary**: Definitions vary by survey, age, informal work and leave rules; a falling unemployment rate may reflect falling participation, not necessarily stronger demand.

### sector accounts

**Definition**: Sector accounts record flows and balance sheets separately for households, firms, government, finance and the external sector, showing who saves and who borrows.

**Mechanism**: A sector's net saving and investment gap is financed through financial transactions; government deficits, household saving and current-account deficits are accounting-linked.

**Example**: For example, household saving flows into banks, which buy government bonds, linking the deficit to the surplus through finance.

**Boundary**: Sector accounts are accounting identities, not causal proof; within-sector heterogeneity and valuation changes hide risk, and timing and consolidation matter.
### Data and institutional check: gross domestic product

Before using "gross domestic product" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns expenditure approach.

Third, the institutional boundary. value added is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: gross domestic product

Learning "gross domestic product" should not stop at a definition. The real exercise is to separate it from "expenditure approach": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "value added" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of gross domestic product still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind expenditure approach reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "gross domestic product" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "expenditure approach" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: GDP, income and expenditure, price index

| Check | Question | Failure signal |
| --- | --- | --- |
| GDP | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| income and expenditure | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| price index | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

<figure>
  <svg role="img" aria-labelledby="eco-011-en-fig5-title eco-011-en-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-011-en-fig5-title">Sensitivity to parameter changes</title>
    <desc id="eco-011-en-fig5-desc">Four teaching scenarios for gross domestic product: base 100, higher haircut, higher cost and longer lag reduce the result to 74, 88 and 61. Numbers are teaching assumptions, not measurements.</desc>
    <rect x="14" y="10" width="432" height="30" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">One model, four assumptions</text>
    <line x1="40" y1="236" x2="430" y2="236" stroke="var(--border)"></line>
    <rect x="54" y="94" width="58" height="142" fill="var(--accent)" opacity="0.55"></rect>
    <text x="83" y="86" text-anchor="middle" font-size="10" fill="var(--text)">100</text>
    <text x="83" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Base</text>
    <rect x="152" y="131" width="58" height="105" fill="var(--accent)" opacity="0.65"></rect>
    <text x="181" y="123" text-anchor="middle" font-size="10" fill="var(--text)">74</text>
    <text x="181" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Haircut +10%</text>
    <rect x="250" y="111" width="58" height="125" fill="var(--accent)" opacity="0.75"></rect>
    <text x="279" y="103" text-anchor="middle" font-size="10" fill="var(--text)">88</text>
    <text x="279" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Cost +10%</text>
    <rect x="348" y="150" width="58" height="86" fill="var(--accent)" opacity="0.8500000000000001"></rect>
    <text x="377" y="142" text-anchor="middle" font-size="10" fill="var(--text)">61</text>
    <text x="377" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Lag +2q</text>
  </svg>
  <figcaption>Figure 2： Sensitivity to parameter changes。 Four scenarios share one teaching model; bar heights show direction and scale, not statistical estimates.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-011-en-fig6-title eco-011-en-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-011-en-fig6-title">Usability matrix for the conclusion</title>
    <desc id="eco-011-en-fig6-desc">Four boundary conditions: Treat GDP growth directly as household income grow…; Use expenditure method residuals to prove "statist…; Take the nominal dollar GDP ratio of two countries…. Extrapolate only when most hold; otherwise downgrade to scenario analysis.</desc>
    <text x="230" y="40" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">Boundaries before conclusions</text>
    <rect x="24" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">Mostly holds</text>
    <foreignObject x="34" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Extend, record version</div></foreignObject>
    <rect x="238" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">One key gap</text>
    <foreignObject x="248" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Downgrade to scenario</div></foreignObject>
    <rect x="24" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">Definitions differ</text>
    <foreignObject x="34" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Recalculate first</div></foreignObject>
    <rect x="238" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">Mechanism reverses</text>
    <foreignObject x="248" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Conclusion unusable</div></foreignObject>
  </svg>
  <figcaption>Figure 3： Usability matrix for the conclusion。 The matrix is a decision tool, not a probability estimate; any cell in the right or bottom row sends you back to the data check.</figcaption>
</figure>

### Point-by-point knowledge check (ECO-M07)

This module registers 6 knowledge points: GDP; income and expenditure; price index; nominal and real; employment; sector accounts. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- GDP (linked articles: ECO-011, ECO-012): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- income and expenditure (linked articles: ECO-011, ECO-012): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- price index (linked articles: ECO-011, ECO-012): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- nominal and real (linked articles: ECO-011, ECO-012): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- employment (linked articles: ECO-011, ECO-012): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- sector accounts (linked articles: ECO-011, ECO-012): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Put the model into real judgment

This section does not repeat the definition, but turns "ECO-011" into a judgment form that can be given to colleagues for review. First determine whether you are counting the production side, the expenditure side, or the income side. The three are equal in theory, but in actual statistics there are differences due to import, inventory and statistical errors. The differences themselves are information.

1. **Determine the target and caliber first. ** First determine whether you are counting the production side, the expenditure side, or the income side. The three are equal in theory, but in actual statistics there are differences due to import, inventory and statistical errors. The differences themselves are information. Write the subject, time, unit, and control group at the beginning of the table, and each subsequent number must be traceable to these four fields.
2. **And then count the intermediate chains. ** Then split the nominal increment into price and quantity. Use the deflator instead of CPI to deflate because GDP covers investment, government spending and exports, while CPI only covers the household consumption basket. Don't just keep the final value; list each multiplier, discount rate and timing in a separate column and cite it here [5][6]. By listing each multiplier, discount rate and time point in separate columns, you can see which step the conclusion is most sensitive to.
3. **Finally do a stress test. ** Finally, make a conversion between per capita and actual caliber: population growth will cause the total to rise but per capita to stagnate, and exchange rate conversion will cause cross-country comparisons to fluctuate with the cycle of the U.S. dollar. Change at least one price, one time window and one institutional assumption, and record whether the conclusion is reversed.

<!-- flagship-topup-2026-11-25 -->
## Evidence grades: who can check this claim

For "gross domestic product", the source can usually support what it is, who publishes it and how it is measured. It cannot automatically support "the same happens in another market". Pull out the third-layer sentences and the reader can see where the risk sits.

For replication, give one person the raw numbers and assumptions and ask them to reach the same order of magnitude. If they cannot, the article is missing a step, not the reader.

<!-- flagship-topup-2026-11-25 -->
## Related

- Continue with: GDP Revisions and Quarterly Noise: Initial Values, Final Values ​​and Revision Bias (ECO-063), GDP and National Accounts: Advanced Topic on "GDP" and "Income and Expenditure" (ECO-079), GDP Accounting and the Digital Economy: Production Boundaries, Free Services and Quality Adjustment (ECO-085).
- Prerequisites: none.
- Related: nominal and real values (ECO-012); stocks and flows (RES-002).

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">GDP and National Accounts: mechanism chain</title>
    <desc id="fig-batch-chain-desc">GDP and National Accounts — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">GDP and National Accounts: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">GDP is the</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">market value of…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP is the</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">market value of</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">final goods and</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">services produce</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">d within a…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Gross domestic…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Gross domestic</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">product (GDP)</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is the market</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">value of all…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">economy has C =…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">economy has C =</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">600, I = 150, G</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">= 200, X = 120,</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and M = 170…</text>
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
  <figcaption>Figure 4： GDP and National Accounts — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">GDP and National Accounts: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">GDP and National Accounts: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Gross domestic product</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">(GDP) is the market value</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of all final goods and</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">services produced within a…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP is wealth.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 5： GDP and National Accounts — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">GDP and National Accounts: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">GDP and National Accounts: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP is the market</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">value of final goods…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Gross domestic</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">product (GDP) is the…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP is wealth.</text>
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
  <figcaption>Figure 6： GDP and National Accounts — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-011-gdp-7-en-t wbf-eco-011-gdp-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-011-gdp-7-en-t">World Bank GDP (current US$): five economies (1990–2024)</title>
<desc id="wbf-eco-011-gdp-7-en-d">World Bank annual GDP in current US dollars, converted to trillions; complete annual observations for five economies from 1990 to 2024 (35 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.8 53.2,214.7 64.4,214.4 75.5,214.3 86.7,213.7 97.9,212.8 109.1,212.0 120.2,211.5 131.4,211.1 142.6,210.8 153.8,210.1 164.9,209.4 176.1,208.6 187.3,207.6 198.5,205.9 209.6,204.1 220.8,201.5 232.0,197.1 243.2,191.3 254.4,188.4 265.5,182.9 276.7,174.9 287.9,169.4 299.1,163.5 310.2,158.5 321.4,155.1 332.6,154.2 343.8,148.3 354.9,139.5 366.1,137.2 377.3,134.8 388.5,117.3 399.6,116.7 410.8,117.0 422.0,114.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,184.2 53.2,183.1 64.4,181.2 75.5,179.3 86.7,177.0 97.9,175.0 109.1,172.7 120.2,169.9 131.4,167.3 142.6,164.2 153.8,160.8 164.9,159.0 176.1,157.1 187.3,154.2 198.5,150.0 209.6,145.5 220.8,141.3 232.0,137.7 243.2,136.1 254.4,137.7 265.5,134.6 276.7,131.5 287.9,128.0 299.1,124.5 310.2,120.6 321.4,116.8 332.6,114.0 343.8,109.6 354.9,103.9 366.1,99.1 377.3,100.0 388.5,87.1 399.6,74.4 410.8,64.8 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,199.0 53.2,196.4 64.4,194.6 75.5,191.5 86.7,188.9 97.9,186.0 109.1,189.3 120.2,191.8 131.4,194.1 142.6,191.2 153.8,189.2 164.9,192.5 176.1,193.6 187.3,191.8 198.5,189.8 209.6,190.1 220.8,191.4 232.0,191.5 243.2,188.6 254.4,187.6 265.5,185.0 276.7,182.5 287.9,182.2 299.1,188.0 310.2,189.5 321.4,192.0 332.6,188.9 343.8,189.3 354.9,188.6 366.1,188.1 377.3,188.4 388.5,188.2 399.6,192.5 410.8,192.8 422.0,193.9"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,207.1 53.2,206.5 64.4,205.1 75.5,205.4 86.7,204.7 97.9,202.6 109.1,203.1 120.2,204.7 131.4,204.5 142.6,204.7 153.8,206.0 164.9,206.0 176.1,205.3 187.3,202.9 198.5,201.2 209.6,201.0 220.8,200.1 232.0,197.7 243.2,196.0 254.4,197.8 265.5,197.8 276.7,195.9 287.9,197.1 299.1,196.0 310.2,195.1 321.4,198.0 332.6,197.4 343.8,196.1 354.9,194.5 366.1,195.0 377.3,195.1 388.5,192.8 399.6,193.7 410.8,191.6 422.0,190.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.0 53.2,215.3 64.4,215.2 75.5,215.3 86.7,215.0 97.9,214.8 109.1,214.6 120.2,214.5 131.4,214.5 142.6,214.3 153.8,214.2 164.9,214.1 176.1,214.0 187.3,213.5 198.5,212.9 209.6,212.3 220.8,211.6 232.0,210.1 243.2,210.2 254.4,209.5 265.5,207.6 276.7,206.8 287.9,206.8 299.1,206.6 310.2,205.6 321.4,205.3 332.6,204.2 343.8,202.3 354.9,202.0 366.1,201.3 377.3,202.2 388.5,199.5 399.6,199.0 410.8,197.6 422.0,196.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">31.6 trillion USD</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.1 trillion USD</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 7: World Bank GDP (current US$): five economies (1990–2024). Unit: trillion USD; sample: 5 countries, complete annual series from 1990 to 2024, 35 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (NY.GDP.MKTP.CD), see source [3]; reproducible data table: docs/data-verification/wb-eco-011-gdp.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-011-gdp-ppp-8-en-t wbf-eco-011-gdp-ppp-8-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-011-gdp-ppp-8-en-t">GDP, PPP (current international $): five countries (1990–2025)</title>
<desc id="wbf-eco-011-gdp-ppp-8-en-d">World Bank GDP at purchasing power parity in current international dollars, converted to trillions; complete annual observations for five countries from 1990 to 2025 (36 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.9 52.9,214.3 63.7,213.5 74.6,212.5 85.4,211.4 96.3,210.4 107.1,209.3 118.0,208.2 128.9,207.2 139.7,206.0 150.6,204.6 161.4,203.0 172.3,201.2 183.1,199.0 194.0,196.3 204.9,192.9 215.7,188.6 226.6,183.3 237.4,179.1 248.3,175.0 259.1,169.7 270.0,163.9 280.9,158.4 291.7,153.6 302.6,149.3 313.4,146.1 324.3,141.9 335.1,136.6 346.0,129.2 356.9,121.7 367.7,117.7 378.6,103.3 389.4,91.1 400.3,79.2 411.1,68.6 422.0,56.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,195.8 52.9,195.1 63.7,193.6 74.6,192.3 85.4,190.6 96.3,189.2 107.1,187.5 118.0,185.5 128.9,183.6 139.7,181.4 150.6,178.9 161.4,177.6 172.3,176.2 183.1,174.2 194.0,171.2 204.9,167.9 215.7,164.9 226.6,162.3 237.4,161.1 248.3,162.3 259.1,160.0 270.0,157.8 280.9,155.3 291.7,152.8 302.6,149.9 313.4,147.2 324.3,145.2 335.1,142.0 346.0,137.9 356.9,134.4 367.7,135.1 378.6,125.8 389.4,116.6 400.3,109.7 411.1,103.8 422.0,98.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,209.4 52.9,208.7 63.7,208.4 74.6,208.2 85.4,207.8 96.3,207.3 107.1,206.7 118.0,206.3 128.9,206.5 139.7,206.3 150.6,205.5 161.4,205.1 172.3,204.7 183.1,204.4 194.0,203.6 204.9,203.0 215.7,202.2 226.6,201.5 237.4,201.3 248.3,202.2 259.1,201.3 270.0,200.9 280.9,200.2 291.7,199.3 302.6,199.1 313.4,198.4 324.3,198.6 335.1,198.1 346.0,197.8 356.9,197.5 367.7,197.6 378.6,196.5 389.4,195.0 400.3,193.4 411.1,192.9 422.0,192.4"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,213.2 52.9,212.7 63.7,212.4 74.6,212.3 85.4,212.0 96.3,211.7 107.1,211.5 118.0,211.4 128.9,211.1 139.7,210.7 150.6,210.4 161.4,210.0 172.3,209.7 183.1,209.5 194.0,209.0 204.9,208.8 215.7,208.0 226.6,207.4 237.4,206.9 248.3,207.2 259.1,206.5 270.0,205.6 280.9,205.3 291.7,204.7 302.6,204.0 313.4,203.6 324.3,202.5 335.1,201.6 346.0,200.8 356.9,199.8 367.7,199.9 378.6,198.6 389.4,196.4 400.3,195.4 411.1,194.7 422.0,194.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 52.9,215.1 63.7,214.8 74.6,214.5 85.4,214.0 96.3,213.5 107.1,213.0 118.0,212.6 128.9,212.1 139.7,211.3 150.6,210.9 161.4,210.2 172.3,209.8 183.1,208.8 194.0,207.7 204.9,206.3 215.7,204.9 226.6,203.3 237.4,202.5 248.3,201.1 259.1,199.3 270.0,197.8 280.9,195.7 291.7,194.4 302.6,193.2 313.4,191.7 324.3,189.5 335.1,187.3 346.0,184.0 356.9,181.3 367.7,181.9 378.6,175.7 389.4,169.0 400.3,163.3 411.1,157.8 422.0,151.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">44.5 trillion international dollars</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.2 trillion international dollars</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 8: GDP, PPP (current international $): five countries (1990–2025). Unit: trillion international dollars; sample: 5 countries, complete annual series from 1990 to 2025, 36 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (NY.GDP.MKTP.PP.CD), see source [12]; reproducible data table: docs/data-verification/wb-eco-011-gdp-ppp.csv.</figcaption>
</figure>

## Exercises

1. **Concept check.** Which counts in GDP? A. A used car purchase; B. A broker's commission; C. A government transfer; D. Home production kept out of the market.
2. **Calculation.** If C = 800, I = 200, G = 250, X = 150, and M = 200 (100 million yuan), what are GDP, net exports, and the consumption share?
3. **Conditions.** Why can GDP not measure social welfare directly?
4. **Convention stress test.** Replace "gross domestic product" with another source's definition, list two differences and say whether the conclusion still holds.
5. **Counterfactual.** If expenditure approach moved in the opposite direction, which intermediate quantity changes first and what happens to the conclusion?
6. In "GDP and National Accounts": **Data check.** Take one number, find its denominator and base period; if the source omits them, say how you would handle the gap.
7. In "GDP and National Accounts": **Writing exercise.** Explain the conclusion to a non-specialist in three sentences, with one condition and one counterexample.
8. **Source check (advanced).** In "GDP and National Accounts", which claim does registered core source [1] ("Principles of Economics 3e, 19.1 Measuring the Size of the Economy: Gross Domestic Product") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Related: nominal and real values (ECO-012); stocks and flows (RES-002). Using the core concepts of "GDP and National Accounts", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Key-point check.** In "GDP and National Accounts", what is the definition of the knowledge point "GDP", and what mechanism does it describe?
11. **Boundary check.** How does "GDP and National Accounts" describe the boundary of the knowledge point "GDP"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** B. The commission is a current service. The used car (produced in an earlier period) and the transfer (no current production) are excluded. D is excluded under the market boundary this article adopts: the textbook lists non-market home production as not counted[1]. Under the SNA convention for own-account production of goods the answer would differ; this site did not retrieve that text, so the question is answered on the textbook boundary — the same basis as condition 3 above, so the two no longer conflict.

**2.** `GDP = 800 + 200 + 250 + (150 - 200) = 1,200` (100 million yuan); net exports are -50; consumption is `800 ÷ 1,200 ≈ 66.7%`.

**3.** GDP omits distribution, home production, environmental costs, and leisure, and it is not a wealth stock; per capita and real values are supplements, not welfare measures.

**8.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 19.1 Measuring the Size of the Economy: Gross Domestic Product" (https://openstax.org/books/principles-economics-3e/pages/19-1-measuring-the-size-of-the-economy-gross-domestic-product, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Related: nominal and real values (ECO-012); stocks and flows (RES-002). In light of the article's core idea: Gross domestic product (GDP) is the market value of all final goods and services produced within a country or territory in a given period [1].  Also state the boundary or counterexample: Only final goods count.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer — Definition: GDP is the market value of final goods and services produced within a country in a period, measured by location rather than ownership nationality. Mechanism: The expenditure approach sums consumption, investment, government spending and net exports; production sums value added, and income sums factor payments, all of which should reconcile.

**11.** Reference answer — Boundary: GDP excludes household work, the informal economy, environmental depletion and distribution; real GDP also removes price effects, so it is not a welfare total. Example: For example, a foreign-owned factory producing and exporting locally adds to local GDP, while profit repatriation does not change the location basis.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-011-01"></div>

<div data-photo="PH-ECO-011-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | The same page's market boundary reads verbatim "The entire underground economy of services paid “under the table” and illegal sales should be counted, but is not, because it is impossible to track these sales." and "Also, production of some goods—such as home production as when you make your breakfast—is not counted because these goods are not sold in the marketplace." |
| [2] U.S. Bureau of Economic Analysis | The same page states verbatim "Previously published estimates contain historical data and have since been revised.", with entries for Information on Updates and Previously Published Estimates. |
| [3] World Bank | The indicator switcher on the same page lists "GDP (current US$)", converted at market exchange rates, and "GDP, PPP (constant 2021 international $)", converted at purchasing power parity, as two distinct series, so a cross-country comparison must state which conversion it uses. The page's descriptive text is script-rendered and no PPP definition was retrieved, so this article does not assert how PPP conversion works. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve Bank of St. Louis (FRED) | Background check for "gross domestic product"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [6] The Concise Encyclopedia of Economics, Liberty Fund (Econlib) | Background check for "gross domestic product"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [7] World Bank | The World Bank Open Data indicator “Gross national expenditure (% of GDP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Gross national expenditure deflator (base year varies by country)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Gross national expenditure (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Gross national expenditure (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Gross domestic savings (% of GDP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show GDP at purchasing power parity in current international dollars in five countries; PPP is not the market-exchange-rate measure and does not directly measure welfare. |

## Sources

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "19.1 Measuring the Size of the Economy: Gross Domestic Product." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/19-1-measuring-the-size-of-the-economy-gross-domestic-product> (accessed 2026-10-30)
2. U.S. Bureau of Economic Analysis. "Gross Domestic Product." <https://www.bea.gov/data/gdp/gross-domestic-product> (accessed 2026-10-30)
3. World Bank. "GDP (current US$)." <https://data.worldbank.org/indicator/NY.GDP.MKTP.CD> (accessed 2026-10-30)
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *Real Potential Gross Domestic Product (GDPPOT), series notes*. Federal Reserve Bank of St. Louis (FRED). <https://fred.stlouisfed.org/series/GDPPOT> (accessed 2026-11-25)
6. David R. Henderson. *Opportunity Cost*. The Concise Encyclopedia of Economics, Liberty Fund (Econlib). <https://www.econlib.org/library/Enc/OpportunityCost.html> (accessed 2026-11-25)
7. World Bank. *Gross national expenditure (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.DAB.TOTL.ZS> (accessed 2026-12-19)
8. World Bank. *Gross national expenditure deflator (base year varies by country) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.DAB.DEFL.ZS> (accessed 2026-12-19)
9. World Bank. *Gross national expenditure (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.DAB.TOTL.CD> (accessed 2026-12-19)
10. World Bank. *Gross national expenditure (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.DAB.TOTL.CN> (accessed 2026-12-19)
11. World Bank. *Gross domestic savings (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDS.TOTL.ZS> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator NY.GDP.MKTP.PP.CD: GDP, PPP (current international $)*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.MKTP.PP.CD> (accessed 2026-12-21)
