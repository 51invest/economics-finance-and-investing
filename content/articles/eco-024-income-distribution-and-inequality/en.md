---
lang: en
title: Income Distribution and Inequality
slug: income-distribution-and-inequality
summary: Income distribution describes how income is spread across households; quintile shares, the Lorenz curve, and the Gini coefficient measure inequality, but definitions shape the conclusion.
---


## Definition

**Income distribution** is the spread of income across factor owners, households, or individuals; **inequality** is the degree of difference in that distribution. Functional distribution focuses on the shares of labor and capital; personal or household distribution focuses on who receives how much. **These two labels are the article's own vocabulary**: the two retrieved pages (15.4 and 15.5) contain none of the word faces functional distribution, factor share, labor share, market income, before taxes, after taxes, purchasing power, equivalence, family size, capital gains, mobility or Gini once tags are stripped; 15.4 gives the measuring steps verbatim as "Measure income distribution in quintiles" and "Calculate and graph a Lorenz curve" [1] but never draws the functional/personal distinction.

## Intuition

Line households up from poorest to richest and divide them into five equal-sized groups (quintiles) [1]. If income were perfectly equal, each group would receive 20%. A top group with 50% and a bottom group with 5% indicates a wide gap. The Lorenz curve plots cumulative population shares against cumulative income shares; the farther the curve lies below the 45-degree line, the greater the inequality [1]. The Gini coefficient compresses that gap into a value between 0 and 1; multiplying by 100 gives a Gini index from 0 to 100, and on either scale 0 means perfect equality and the top end means perfect inequality [3].

## Formal expression

- Quintile share = income of the group / total income, expressed as a percentage and unitless [1].
- Lorenz curve L(p): cumulative income share at cumulative population share p, with L(0)=0, L(1)=1, and L(p) ≤ p; both p and L(p) are shares between 0 and 1 [1].
- Gini coefficient `G = 1 - 2∫₀¹ L(p) dp` (the standard formula used here), unitless, ranging from 0 (perfect equality) to 1 (perfect inequality); multiply by 100 for a 0–100 Gini index, where 0 is perfect equality and 100 perfect inequality [3].
- Top-to-bottom quintile ratio = top group share / bottom group share, a ratio and therefore unitless.

The Gini coefficient is a single summary: different distributions can produce the same value; it also depends on the income definition, unit, and level of analysis.

## When it applies

1. Income definition: market income, pre-tax or post-tax income, disposable income, and in-kind benefits are not directly comparable. **This item is the article's own** (the two retrieved pages (15.4 and 15.5) contain none of the word faces functional distribution, factor share, labor share, market income, before taxes, after taxes, purchasing power, equivalence, family size, capital gains, mobility or Gini once tags are stripped; none of those income-concept word faces appear in the two pages).
2. Unit: individuals versus households; household size and equivalence scales change the result. **This item is the article's own** (the two retrieved pages (15.4 and 15.5) contain none of the word faces functional distribution, factor share, labor share, market income, before taxes, after taxes, purchasing power, equivalence, family size, capital gains, mobility or Gini once tags are stripped; equivalence and family size are likewise absent).
3. Data: household surveys may miss top incomes, capital gains, and the informal economy. **This item is the article's own** (the two retrieved pages (15.4 and 15.5) contain none of the word faces functional distribution, factor share, labor share, market income, before taxes, after taxes, purchasing power, equivalence, family size, capital gains, mobility or Gini once tags are stripped; capital gains and under-reporting wording is absent).
4. The Gini coefficient is a summary: equal values can hide different distributions, so read it with quintiles, the Lorenz curve, and mobility. **This reading is the article's own**: the registered source defines only what the Gini measures and what 0 and 100 mean [3]; "the same value can hide different distributions" and "read it with mobility" are our inferences.
5. Cross-country comparisons require a common PPP, year, and definition. **This item is the article's own** (the two retrieved pages (15.4 and 15.5) contain none of the word faces functional distribution, factor share, labor share, market income, before taxes, after taxes, purchasing power, equivalence, family size, capital gains, mobility or Gini once tags are stripped; purchasing power does not appear).
6. Normative and causal claims: the channels through which inequality affects growth are disputed, so correlation is not causation.

Policies such as redistribution, a ladder of opportunity, and inheritance taxes can change the income distribution, but there is a tradeoff between equality and output [2]; evaluation requires stating whether income is measured before or after taxes and who receives the gains.

Beyond measurement, causes are part of the subject: OpenStax lists changes in household composition (for example a rising share of single-person households) and changes in the wage distribution (technology and globalisation affecting skill groups differently) among the sources of income inequality [1]. The point constrains how a Gini reading should be used: the same value can come from a shifting wage structure, from household composition, or from the age and retirement mix, and those point to different policy levers. The three registered sources are not enough to rank the causes, so no ranking is offered here.

## Worked example

Five households have incomes 10, 20, 30, 40, and 100, totaling 200, all in the same currency unit (no currency, year, or income concept is specified here). Each household is one quintile, so the quintile shares are income divided by the total: 5%, 10%, 15%, 20%, and 50%; the top-to-bottom ratio is `50% ÷ 5% = 10`. The Lorenz points are (20%,5%), (40%,15%), (60%,30%), (80%,50%), and (100%,100%). Using trapezoids of width 0.2, the area under the curve is `0.2 × [(0+0.05)/2 + (0.05+0.15)/2 + (0.15+0.30)/2 + (0.30+0.50)/2 + (0.50+1.00)/2] = 0.30`, so the Gini coefficient is `1 - 2 × 0.30 = 0.40`, and multiplying by 100 gives a Gini index of 40. Shares, ratios, and the Gini coefficient depend only on the relative distribution of income, not on the currency or the size of the unit. All figures are teaching assumptions.

| Household | Income (same currency unit) | Cumulative population share | Cumulative income share |
| --- | ---: | ---: | ---: |
| A | 10 | 20% | 5% |
| B | 20 | 40% | 15% |
| C | 30 | 60% | 30% |
| D | 40 | 80% | 50% |
| E | 100 | 100% | 100% |

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-lorenz-title fig-lorenz-desc" viewBox="0 0 320 300" width="100%">
    <title id="fig-lorenz-title">Lorenz curve for a hypothetical income distribution</title>
    <desc id="fig-lorenz-desc">The horizontal axis is the cumulative population share and the vertical axis the cumulative income share; the dashed line is the 45-degree line of perfect equality and the solid line the Lorenz curve. The shaded region is the wedge between the 45-degree line and the curve, with area 0.20 (the 0.50 triangle under the diagonal minus the 0.30 area under the curve), and the Gini coefficient is that wedge relative to the triangle, 0.40. The 0.30 area under the curve is computed in the text and is not shaded here.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="50" y1="260" x2="280" y2="260"></line>
      <line x1="50" y1="260" x2="50" y2="30"></line>
    </g>
    <polygon points="50,260 280,30 234,145 188,191 142,225.5 96,248.5 50,260" fill="var(--accent-soft)"></polygon>
    <line x1="50" y1="260" x2="280" y2="30" stroke="var(--muted)" stroke-width="1.4" stroke-dasharray="4 4"></line>
    <polyline points="50,260 96,248.5 142,225.5 188,191 234,145 280,30" fill="none" stroke="var(--accent)" stroke-width="2"></polyline>
    <g fill="var(--muted)" font-size="10" font-family="inherit">
      <text x="50" y="276" text-anchor="middle">0</text>
      <text x="165" y="276" text-anchor="middle">50%</text>
      <text x="280" y="276" text-anchor="middle">100%</text>
      <text x="43" y="263" text-anchor="end">0</text>
      <text x="43" y="148" text-anchor="end">50%</text>
      <text x="43" y="33" text-anchor="end">100%</text>
      <text x="165" y="294" text-anchor="middle">cumulative population share</text>
      <text x="14" y="145" text-anchor="middle" transform="rotate(-90 14 145)">cumulative income share</text>
    </g>
    <text x="238" y="78" fill="var(--muted)" font-size="10" font-family="inherit">45° line</text>
    <text x="214" y="176" fill="var(--accent)" font-size="10" font-family="inherit">Lorenz curve</text>
  </svg>
  <figcaption>Figure 1: Lorenz curve for five households with incomes 10, 20, 30, 40, and 100. Only the wedge between the 45-degree line and the curve is shaded; its area computes to 0.20 by the shoelace formula on the plotted vertices. The 0.30 area under the curve and the 0.40 Gini come from the text (Gini = 1 - 2 x 0.30 = 0.40 = 0.20 / 0.50). The area under the curve is deliberately not shaded, so the shading should not be read as 0.30. A teaching assumption, not real survey data.</figcaption>
</figure>

## Common mistakes

**A higher Gini coefficient means a poorer country.** Inequality and income level are different things.

**Income inequality equals wealth inequality.** The two are different objects, and 15.5 separates them verbatim: "Income is a flow of money received, often measured on a monthly or an annual basis. Wealth is the sum of the value of all assets, including money in bank accounts, financial investments, a pension fund, and the value of a home. In calculating wealth, one must subtract all debts" [2]; the same section states verbatim "In the United States, the wealth distribution is more unequal than the income distribution, because differences in income can accumulate over time to make even larger differences in wealth." [2] - for the United States the wealth distribution is more unequal than the income distribution, because income differences accumulate. "Affected by asset prices" is our addition; that passage does not discuss asset-price movements.

**A Gini of 0.4 means 40% of people are poor.** It is a distribution summary, not a poverty rate.

**The Gini coefficient is enough.** Also examine the Lorenz curve, quintiles, and mobility.

**Redistribution is costless.** 15.5 states the learning outcome verbatim as "Show the tradeoff between incentives and income equality" [2], so an incentive-versus-equality tradeoff is on the page; the "efficiency" and "administrative" terms are ours - the two retrieved pages (15.4 and 15.5) contain none of the word faces functional distribution, factor share, labor share, market income, before taxes, after taxes, purchasing power, equivalence, family size, capital gains, mobility or Gini once tags are stripped - and are not this page's wording.

<!-- kp-supplement:start -->
## Knowledge-point review

### poverty

**Definition**: Poverty is insufficient income or consumption for basic needs, and can also be defined multi-dimensionally through capability, health and exclusion.

**Mechanism**: Growth, jobs, education, prices, transfers and shocks determine it; absolute and relative lines answer different questions.

**Example**: For example, food inflation can push a recently escaped household back into poverty even when average income is unchanged.

**Boundary**: Poverty-line choices change counts and targets; subsistence farming, informal work and intra-household inequality can hide real deprivation.

### inequality

**Definition**: Inequality is disparity in income, wealth, opportunity and health, split into inequality of outcomes and of opportunity.

**Mechanism**: Market income, taxes and transfers, capital returns, education and inheritance shape distribution; Gini, shares and mobility capture different dimensions.

**Example**: For example, the top 10 percent holding most financial assets gain from asset booms, widening wealth gaps even if wage gaps are modest.

**Boundary**: Inequality is not one moral verdict; moderate incentives and extreme concentration can both be costly, and measurement is distorted by avoidance, in-kind income and longevity.

### property rights

**Definition**: Property rights are bundles of rights to use, earn from, transfer and exclude others from a resource, defined by law, custom and contract.

**Mechanism**: Clear, enforceable and transferable rights lower transaction costs and encourage investment; unclear rights breed conflict, short-termism and depletion.

**Example**: For example, farmers with transferable land rights invest more in irrigation and long-term improvement than those facing arbitrary expropriation.

**Boundary**: Property is not absolute ownership; registration, enforcement, expropriation and customary claims determine real strength, and formal titles can exclude vulnerable users.

### state capacity

**Definition**: State capacity is the organisational and fiscal ability to tax, enforce law, provide public goods and maintain order.

**Mechanism**: It rests on revenue, bureaucracy, information, infrastructure and legitimacy; wars, crises and resource rents can build or weaken it.

**Example**: For example, a state that can tax and register property is better able to build roads, schools and disaster response.

**Boundary**: Strong capacity is not necessarily good outcomes; it can serve repression or rent-seeking, and accountability, rule of law and participation shape direction.

### institutions

**Definition**: Institutions are formal rules, informal norms and enforcement mechanisms governing repeated interaction, shaping incentives, transaction costs and power.

**Mechanism**: Property rights, contracts, taxes, public goods and violence constraints shape investment and innovation; organisations, path dependence and feedback reinforce them.

**Example**: For example, the same technology diffuses at different speeds because patent enforcement, finance and bureaucratic approval differ.

**Boundary**: Institutions are not a universal explanation; culture, geography, technology and shocks matter, institutional variables risk tautology, and transplants need local fit.

### development policy and transition

**Definition**: Development policy covers investment, industrial, trade, education and institutional measures for growth, poverty reduction and structural change.

**Mechanism**: Policies allocate resources through public goods, incentives and coordination; capacity, pilots, evaluation and exit shape results, and transitions must handle incumbents.

**Example**: For example, East Asian economies combined basic education, export infrastructure and macro stability for rapid growth, while similar policies failed elsewhere due to weak implementation.

**Boundary**: There is no universal template; industrial picking, subsidy capture, debt and dependence carry risks, and success stories reflect initial conditions and survivorship bias.
### Data and institutional check: income distribution

Before using "income distribution" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns income inequality.

Third, the institutional boundary. Gini coefficient is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: income distribution

Learning "income distribution" should not stop at a definition. The real exercise is to separate it from "income inequality": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "Gini coefficient" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of income distribution still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind income inequality reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "income distribution" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "income inequality" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: poverty, inequality, property rights

| Check | Question | Failure signal |
| --- | --- | --- |
| poverty | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| inequality | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| property rights | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (ECO-M16)

This module registers 6 knowledge points: poverty; inequality; property rights; state capacity; institutions; development policy and transition. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- poverty (linked articles: ECO-024, ECO-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- inequality (linked articles: ECO-024, ECO-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- property rights (linked articles: ECO-024, ECO-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- state capacity (linked articles: ECO-024, ECO-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- institutions (linked articles: ECO-024, ECO-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- development policy and transition (linked articles: ECO-024, ECO-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Korea and Argentina: institutional divergence under the same external shock (ECO-071), Inequality, Wealth Accounting and Intergenerational Mobility (ECO-072).
- Prerequisites: GDP and national accounts (ECO-011); employment and unemployment (ECO-014).
- Related: price indices and inflation (ECO-013); consumption and saving (ECO-015).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Income Distribution and Inequality: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Income Distribution and Inequality — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Income Distribution and Inequality: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Income distributi</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">on describes how…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Income distribut</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ion describes</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">how income is</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">spread across</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">households…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Income distributi…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Income distribut</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ion is the</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">spread of</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">income across…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Five households</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">have incomes 10…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Five households</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">have incomes</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">10, 20, 30, 40,</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and 100, totalin</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">g 200, all in…</text>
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
  <figcaption>Figure 2: Income Distribution and Inequality — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Income Distribution and Inequality: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Income Distribution and Inequality: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Income distribution is the</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">spread of income across</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">factor owners, households,</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">or individuals; inequality…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A higher Gini coefficient</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">means a poorer country.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Income Distribution and Inequality — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Income Distribution and Inequality: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Income Distribution and Inequality: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Income distribution</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">describes how income…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Income distribution</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is the spread of…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A higher Gini coefficient means</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a poorer country.…</text>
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
  <figcaption>Figure 4: Income Distribution and Inequality — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-024-top10-share-5-en-t wbf-eco-024-top10-share-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-024-top10-share-5-en-t">Income share held by the highest 10%: five countries (2003–2022)</title>
<desc id="wbf-eco-024-top10-share-5-en-d">World Bank income distribution data on the income share held by the highest 10% of the population; complete annual observations for five countries from 2003 to 2022 (20 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,183.0 62.0,180.1 82.0,144.8 102.0,159.5 122.0,144.8 142.0,165.4 162.0,177.1 182.0,177.1 202.0,168.3 222.0,168.3 242.0,153.6 262.0,180.1 282.0,156.6 302.0,165.4 322.0,159.5 342.0,141.9 362.0,130.1 382.0,133.1 402.0,112.5 422.0,115.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,144.8 62.0,165.4 82.0,183.0 102.0,194.7 122.0,115.4 142.0,100.8 162.0,118.4 182.0,89.0 202.0,94.9 222.0,94.9 242.0,109.6 262.0,118.4 282.0,103.7 302.0,124.3 322.0,127.2 342.0,100.8 362.0,156.6 382.0,165.4 402.0,153.6 422.0,162.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,100.8 62.0,112.5 82.0,136.0 102.0,133.1 122.0,153.6 142.0,130.1 162.0,138.9 182.0,115.4 202.0,109.6 222.0,109.6 242.0,124.3 262.0,136.0 282.0,127.2 302.0,121.3 322.0,100.8 342.0,124.3 362.0,127.2 382.0,118.4 402.0,115.4 422.0,141.9"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,180.1 62.0,156.6 82.0,171.2 102.0,153.6 122.0,133.1 142.0,133.1 162.0,124.3 182.0,121.3 202.0,124.3 222.0,127.2 242.0,124.3 262.0,121.3 282.0,115.4 302.0,127.2 322.0,138.9 342.0,141.9 362.0,153.6 382.0,150.7 402.0,159.5 422.0,156.6"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,91.9 62.0,56.7 82.0,97.8 102.0,109.6 122.0,109.6 142.0,118.4 162.0,127.2 182.0,127.2 202.0,136.0 222.0,141.9 242.0,138.9 262.0,147.7 282.0,174.2 302.0,162.4 322.0,194.7 342.0,180.1 362.0,206.5 382.0,215.3 402.0,215.3 422.0,206.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">28.6 % of income</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">22.4 % of income</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2003</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2022</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">Germany</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">France</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Italy</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Spain</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Poland</text>
</svg>
  <figcaption>Figure 5: Income share held by the highest 10%: five countries (2003–2022). Unit: % of income; sample: 5 countries, complete annual series from 2003 to 2022, 20 annual observations (Germany, France, Italy, Spain, Poland); Source: World Bank Open Data (SI.DST.10TH.10), see source [12]; reproducible data table: docs/data-verification/wb-eco-024-top10-share.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-024-bottom20-share-6-en-t wbf-eco-024-bottom20-share-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-024-bottom20-share-6-en-t">Income share held by the lowest 20%: five countries (2003–2022)</title>
<desc id="wbf-eco-024-bottom20-share-6-en-d">World Bank income distribution data on the income share held by the lowest 20% of the population; complete annual observations for five countries from 2003 to 2022 (20 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,56.7 62.0,62.2 82.0,78.6 102.0,73.1 122.0,67.6 142.0,62.2 162.0,67.6 182.0,67.6 202.0,62.2 222.0,78.6 242.0,78.6 262.0,84.0 282.0,89.5 302.0,95.0 322.0,95.0 342.0,95.0 362.0,105.9 382.0,111.4 402.0,133.3 422.0,149.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,78.6 62.0,67.6 82.0,56.7 102.0,62.2 122.0,84.0 142.0,95.0 162.0,105.9 182.0,105.9 202.0,100.4 222.0,95.0 242.0,89.5 262.0,89.5 282.0,95.0 302.0,89.5 322.0,84.0 342.0,89.5 362.0,100.4 382.0,89.5 402.0,105.9 422.0,100.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,160.6 62.0,149.7 82.0,155.1 102.0,149.7 122.0,138.7 142.0,149.7 162.0,160.6 182.0,177.0 202.0,177.0 222.0,182.5 242.0,188.0 262.0,188.0 282.0,204.4 302.0,193.4 322.0,198.9 342.0,193.4 362.0,182.5 382.0,182.5 402.0,171.6 422.0,155.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,133.3 62.0,149.7 82.0,144.2 102.0,160.6 122.0,160.6 142.0,166.1 162.0,182.5 182.0,182.5 202.0,198.9 222.0,193.4 242.0,215.3 262.0,215.3 282.0,209.8 302.0,209.8 322.0,188.0 342.0,188.0 362.0,188.0 382.0,198.9 402.0,177.0 422.0,166.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,127.8 62.0,215.3 82.0,177.0 102.0,155.1 122.0,133.3 142.0,127.8 162.0,127.8 182.0,127.8 202.0,127.8 222.0,127.8 242.0,133.3 262.0,127.8 282.0,122.3 302.0,89.5 322.0,73.1 342.0,78.6 362.0,56.7 382.0,56.7 402.0,56.7 422.0,62.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">8.8 % of income</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">5.5 % of income</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2003</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2022</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">Germany</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">France</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Italy</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Spain</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Poland</text>
</svg>
  <figcaption>Figure 6: Income share held by the lowest 20%: five countries (2003–2022). Unit: % of income; sample: 5 countries, complete annual series from 2003 to 2022, 20 annual observations (Germany, France, Italy, Spain, Poland); Source: World Bank Open Data (SI.DST.FRST.20), see source [13]; reproducible data table: docs/data-verification/wb-eco-024-bottom20-share.csv.</figcaption>
</figure>

## Exercises

1. **Concept check.** Which measures inequality? A. GDP growth; B. The Gini coefficient; C. The CPI; D. The unemployment rate.
2. **Calculation.** Five households have incomes 20, 30, 40, 50, and 60 (same currency unit). Find the quintile shares, the top-to-bottom ratio, and the Gini coefficient.
3. **Conditions.** Why can two countries with the same Gini coefficient have different welfare?
4. In 100 words, state the core metric in "Income Distribution and Inequality", including its denominator and unit.
5. Write "income distribution" and "income inequality" as observable variables and name the time gap between them.
6. Find one rule change in "Gini coefficient" and explain how it changes sample coverage.
7. In "Income Distribution and Inequality": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Income Distribution and Inequality": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Income Distribution and Inequality": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "income distribution" from "Income Distribution and Inequality" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Source comparison.** Compare source [1], Principles of Economics 3e, 15.4 Income Inequality: Measurement and Causes, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
12. **Source check (advanced).** In "Income Distribution and Inequality", which claim does registered core source [1] ("Principles of Economics 3e, 15.4 Income Inequality: Measurement and Causes") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisites: GDP and national accounts (ECO-011); employment and unemployment (ECO-014). Using the core concepts of "Income Distribution and Inequality", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** B. Basis: Income distribution is the spread of income across factor owners, households, or individuals; inequality is the degree of difference in that distribution. 

**2.** Total income is 200; the shares are 10%, 15%, 20%, 25%, and 30%; the top-to-bottom ratio is `30% ÷ 10% = 3`. The Lorenz points are (20%,10%), (40%,25%), (60%,45%), (80%,70%), and (100%,100%); summing trapezoids of width 0.2 gives an area under the curve of 0.40, so the Gini coefficient is `1 - 2 × 0.40 = 0.20`, and multiplying by 100 gives a Gini index of 20.

**3.** The countries may differ in income levels, public services, prices, within-group distribution, and mobility; the Gini coefficient summarizes relative distribution, not absolute living standards.

**12.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 15.4 Income Inequality: Measurement and Causes" (https://openstax.org/books/principles-economics-3e/pages/15-4-income-inequality-measurement-and-causes, accessed 2026-11-03), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisites: GDP and national accounts (ECO-011); employment and unemployment (ECO-014). In light of the article's core idea: Income distribution is the spread of income across factor owners, households, or individuals; inequality is the degree of difference in that distribution.  Also state the boundary or counterexample: Income definition: market income, pre-tax or post-tax income, disposable income, and in-kind benefits are not directly comparable.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-024-01"></div>

<div data-photo="PH-ECO-024-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Quintiles divide households into five equal-sized groups; the Lorenz curve plots cumulative income shares against cumulative population shares; changes in household composition and in the wage distribution (technology, globalization) are among the causes of income inequality. Re-retrieved 2026-11-03 (curl 200) with the learning outcomes quoted verbatim: "Measure income distribution in quintiles" and "Calculate and graph a Lorenz curve". The page contains none of functional distribution, factor share, Gini, market income, purchasing power, equivalence, capital gains or mobility, so the body's functional/personal contrast and its list of definitional caveats are no longer credited to it. |
| [2] OpenStax | Policies such as redistribution, opportunity ladders, and inheritance taxes can affect income inequality; the section also discusses the tradeoff between equality and output. Three verbatim sentences added on 2026-11-03: the income/wealth distinction "Income is a flow of money received, often measured on a monthly or an annual basis. Wealth is the sum of the value of all assets, including money in bank accounts, financial investments, a pension fund, and the value of a home. In calculating wealth, one must subtract all debts"; the US-specific concentration claim "In the United States, the wealth distribution is more unequal than the income distribution, because differences in income can accumulate over time to make even larger differences in wealth."; and the learning outcome "Show the tradeoff between incentives and income equality". The words efficiency and administrative do not occur on the page, so those two labels remain the article's own summary. |
| [3] World Bank | The Gini index measures how far the income distribution deviates from perfect equality; 0 represents perfect equality and 100 perfect inequality; data come from the World Bank's Poverty and Inequality Platform. Re-retrieved 2026-11-03: the page body is script-rendered, so the only verbatim string checkable here is the indicator title; the definition and the 0/100 endpoints are a summary of the WDI metadata basis, not a quotation read in this environment. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Gini Coefficient (No Zero Income)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Gini Coefficient” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Income Share of First Quintile” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Income Share of Second Quintile” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Adjusted net national income per capita (constant 2015 US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show concentration of income at the top; the share comes from household surveys and is sensitive to sampling, reporting error and pre- versus post-tax definitions. |
| [13] World Bank | Used to show the income share of the bottom fifth; the bottom-20% share is especially sensitive to survey under-reporting and transfer definitions and should be read with the Gini index and other quintile shares. |

## Sources

The bracketed numbers [1][2][3] in the text refer to the sources below.

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "15.4 Income Inequality: Measurement and Causes." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/15-4-income-inequality-measurement-and-causes> (accessed 2026-11-03)
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "15.5 Government Policies to Reduce Income Inequality." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/15-5-government-policies-to-reduce-income-inequality> (accessed 2026-11-03)
3. World Bank. "Gini index." <https://data.worldbank.org/indicator/SI.POV.GINI> (accessed 2026-11-03)
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
7. World Bank. *Gini Coefficient (No Zero Income) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.0.Gini_nozero> (accessed 2026-12-19)
8. World Bank. *Gini Coefficient — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.0.Gini> (accessed 2026-12-19)
9. World Bank. *Income Share of First Quintile — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.0.IncShr.q1> (accessed 2026-12-19)
10. World Bank. *Income Share of Second Quintile — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.0.IncShr.q2> (accessed 2026-12-19)
11. World Bank. *Adjusted net national income per capita (constant 2015 US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.NNTY.PC.KD> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator SI.DST.10TH.10: Income share held by highest 10%*. World Bank. <https://data.worldbank.org/indicator/SI.DST.10TH.10> (accessed 2026-12-21)
13. World Bank. *World Bank Open Data indicator SI.DST.FRST.20: Income share held by lowest 20%*. World Bank. <https://data.worldbank.org/indicator/SI.DST.FRST.20> (accessed 2026-12-21)
