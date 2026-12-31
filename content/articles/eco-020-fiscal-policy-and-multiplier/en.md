---
lang: en
title: Fiscal Policy and the Multiplier
slug: fiscal-policy-and-multiplier
summary: Fiscal policy affects aggregate demand through spending and taxes; the multiplier magnifies an initial change in spending, but leakages, crowding out, and supply limits constrain it.
---


## Definition

**Fiscal policy** is the use of government spending and taxation to influence the economy [1][3]. A **multiplier** is the equilibrium-output change from a one-unit change in autonomous spending [2]. The government-purchase multiplier (also called the expenditure multiplier) is `k_G = 1 ÷ (1 - MPC)`, and the lump-sum tax multiplier is `k_T = -MPC ÷ (1 - MPC)`, where MPC is the marginal propensity to consume. Fiscal policy includes both discretionary changes and automatic stabilizers, which move with the cycle without new action [3].

## Intuition

Government purchases of 100 units add demand directly; recipients spend a fraction, MPC, of that income, and the firms receiving that spending spend again. With MPC = 0.6, the rounds are 100, 60, 36, ... and total `100 ÷ (1 - 0.6) = 250`. This round-by-round income-spending chain is the multiplier effect [2]. A tax cut raises disposable income first and then raises consumption by the MPC fraction, so it is usually smaller than a purchase of the same size [3].

## Formal expression

`MPC + MPS = 1`, where MPS is the marginal propensity to save.

`k_G = 1 ÷ (1 - MPC) = 1 ÷ MPS`; `ΔY = k_G × ΔG`.

`k_T = -MPC ÷ (1 - MPC)`; `ΔY = k_T × ΔT`.

If `ΔG = ΔT`, the balanced-budget multiplier is 1, so `ΔY = ΔG`. The model assumes fixed prices, spare capacity, constant interest rates, a closed economy, lump-sum taxes, and no Ricardian response.

## When it applies

1. **Crowding out.** Government borrowing can raise interest rates and reduce private investment, shrinking the multiplier [3].
2. **Import leakage.** Some demand leaks to imports, so multipliers are typically smaller in small open economies [3].
3. **Ricardian equivalence.** Households expecting future tax increases may save a tax cut instead of spending it.
4. **Supply constraints.** Near full employment, expansion raises prices more than output [3].
5. **Lags and politics.** The spending-versus-tax choice often carries a political preference [1]; recognition, legislation, and implementation take time.
6. **No single multiplier.** Estimates vary by country, period, instrument, and state of the economy, and are shaped by monetary conditions and fiscal sustainability [3]; spending multipliers are often larger than tax or transfer multipliers, but not always.

Scope note: the tax-multiplier formula, the balanced-budget multiplier equal to one, Ricardian equivalence, and the three policy lags are all outside the supports of the registered sources. This article presents them as textbook convention and model assumptions — a methodological statement, not a conclusion quoted from the registered sources.

## Worked example

Suppose MPC = 0.6 (the marginal propensity to consume is a dimensionless ratio) and government purchases rise by 100 units; below, "units" means one and the same unspecified currency unit, and no country's fiscal data are used:

`k_G = 1 ÷ (1 - 0.6) = 2.5`; `ΔY = 2.5 × 100 = 250` units.

A lump-sum tax cut of 100 units:

`k_T = -0.6 ÷ 0.4 = -1.5`; `ΔY = -1.5 × (-100) = +150` units.

With `ΔG = ΔT = 100`, the balanced-budget case is `ΔY = 2.5 × 100 + (-1.5) × 100 = 100` units.

| Measure | Assumed change (units) | Multiplier | Output change (units) |
| --- | ---: | ---: | ---: |
| Government purchases | +100 | 2.5 | +250 |
| Lump-sum tax cut | -100 | -1.5 | +150 |
| Balanced budget | +100 spending, +100 taxes | — | +100 |

All figures are teaching assumptions: closed economy, fixed prices, no crowding out, lump-sum taxes; real-world multipliers generally differ.

<figure>
  <svg role="img" aria-labelledby="fig-mult-title fig-mult-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-mult-title">Output effects of fiscal measures of the same size</title>
    <desc id="fig-mult-desc">Three zero-based bars at 0.5 pixels per unit: government purchases up 100 raise equilibrium output by 250, a bar 125 pixels tall; a lump-sum tax cut of 100 raises output by 150, a bar 75 pixels tall; a balanced-budget move of 100 spending against 100 taxes raises output by 100, a bar 50 pixels tall.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="55" width="60" height="125" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="190" y="105" width="60" height="75" fill="var(--accent)" opacity="0.6"></rect>
    <rect x="290" y="130" width="60" height="50" fill="var(--gold)" opacity="0.85"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Change in equilibrium output (zero baseline, 0.5 px per unit)</text>
      <text x="106" y="50">+250</text>
      <text x="206" y="100">+150</text>
      <text x="306" y="125">+100</text>
      <text x="60" y="200" font-size="10.2">purchases +100 (×2.5)</text>
      <text x="170" y="200" font-size="10.2">tax cut of 100 (×1.5)</text>
      <text x="270" y="200" font-size="10.2">balanced budget (×1.0)</text>
    </g>
  </svg>
  <figcaption>Figure 1: for the same 100 units of fiscal action, equilibrium output changes by +250 (purchases multiplier 2.5), +150 (tax-cut multiplier 1.5) and +100 (balanced-budget multiplier 1.0). Bars start at zero at 0.5 pixels per unit; the three values are exactly the measure × multiplier products in the table above, and are teaching assumptions.</figcaption>
</figure>

## Diagram: how 100 becomes 250

<figure id="figure-multiplier-rounds">
  <svg role="img" aria-labelledby="fig-mult-rounds-title-en fig-mult-rounds-desc-en" viewBox="0 0 380 300" width="100%">
    <title id="fig-mult-rounds-title-en">The five segments of the multiplier: 100 becomes 250</title>
    <desc id="fig-mult-rounds-desc-en">A 300-pixel stacked bar divided into 100, 60, 36, 21.6 and 32.4 in later rounds; the first four segments are each 60% of the previous one, and the last segment is the sum of round 5 onward; the five parts total 250.</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Government purchases of 100, entering income round by round</text>
    <text x="20" y="43" font-size="9.5" fill="var(--muted)" font-family="inherit">MPC = 0.6 | each round carries only 60% into the next</text>
    <text x="20" y="58" font-size="9.5" fill="var(--muted)" font-family="inherit">Amount per segment</text>
    <rect x="40" y="82" width="120" height="46" fill="var(--accent)" opacity="0.9" stroke="var(--surface)" stroke-width="0.8"/>
    <rect x="160" y="82" width="72" height="46" fill="var(--accent)" opacity="0.72" stroke="var(--surface)" stroke-width="0.8"/>
    <rect x="232" y="82" width="43.2" height="46" fill="var(--accent)" opacity="0.55" stroke="var(--surface)" stroke-width="0.8"/>
    <rect x="275.2" y="82" width="25.92" height="46" fill="var(--accent)" opacity="0.4" stroke="var(--surface)" stroke-width="0.8"/>
    <rect x="301.12" y="82" width="38.88" height="46" fill="var(--gold)" opacity="0.55" stroke="var(--surface)" stroke-width="0.8"/>
    <g fill="var(--secondary)" font-size="10" font-weight="600" text-anchor="middle" font-family="inherit">
      <text x="100" y="74">100</text>
      <text x="196" y="74">60</text>
      <text x="253.6" y="74">36</text>
      <text x="288.2" y="74">21.6</text>
      <text x="320.6" y="74">32.4</text>
    </g>
    <line x1="40" y1="143" x2="340" y2="143" stroke="var(--border)" stroke-width="1"/>
    <g fill="var(--muted)" font-size="9" text-anchor="middle" font-family="inherit">
      <text x="100" y="158">Round 1</text>
      <text x="196" y="158">Round 2</text>
      <text x="253.6" y="158">Round 3</text>
      <text x="288.2" y="158">Round 4</text>
      <text x="320.6" y="158">Later</text>
    </g>
    <text x="340" y="176" font-size="10.5" font-weight="650" fill="var(--text)" text-anchor="end" font-family="inherit">Total 250</text>
    <text x="190" y="204" font-size="11" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">100 + 60 + 36 + 21.6 + 32.4 = 250</text>
    <text x="190" y="225" font-size="10.5" fill="var(--accent)" text-anchor="middle" font-family="inherit">100 ÷ (1 − 0.6) = 250</text>
    <text x="20" y="250" font-size="9.2" fill="var(--muted)" font-family="inherit">40% does not enter the next round; this example includes saving leakage only.</text>
    <text x="20" y="268" font-size="9.2" fill="var(--muted)" font-family="inherit">“Later rounds, 32.4” is the sum from round 5 onward, not a single round.</text>
  </svg>
  <figcaption>Figure 2: with government purchases of 100 and MPC = 0.6, spending accumulates as 100, 60, 36, 21.6 and 32.4 in later rounds, totalling 250. The first four rounds carry 60% of the previous round forward, and the remaining 32.4 is the sum of round 5 onward; 40% leaks out. This is a closed-economy, fixed-price, no-crowding-out teaching example, not fiscal data.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Common mistakes

**The multiplier is always greater than one.** With imports, crowding out, supply limits, or confidence effects, it can be below one or negative [3].

**Government purchases and tax cuts have the same multiplier.** Purchases enter demand directly; tax cuts leak into saving first, so they are usually smaller [3].

**The multiplier is fixed.** It depends on the model, spare capacity, interest-rate responses, imports, and expectations [3].

**Fiscal policy is only about spending.** Taxes, transfers, and automatic stabilizers matter too [1][3].

<!-- kp-supplement:start -->
## Knowledge-point review

### taxation

**Definition**: Taxation is compulsory government revenue for public spending, redistribution and stabilisation; the tax base and rate together determine the burden.

**Mechanism**: Taxes change work, investment, consumption and location incentives; progressive, regressive and proportional taxes distribute burdens differently, and incidence depends on elasticities.

**Example**: For example, a sugar tax may be passed to consumers through higher prices, with the demand fall depending on elasticity.

**Boundary**: Taxes are not free revenue; administration costs, avoidance, capital mobility and informal activity erode the base, and very high rates can reduce output.

### government spending

**Definition**: Government spending covers public consumption, investment, transfers and interest, providing public goods, social insurance and demand support.

**Mechanism**: Spending affects demand and supply through purchases, household transfers and infrastructure; composition matters more than the total for long-run results.

**Example**: For example, building a metro adds current demand and lowers commuting costs, widening labour markets and adding supply capacity.

**Boundary**: More spending is not automatically better; low-return projects, corruption, crowding out and interest costs reduce returns, and transfers need targeting and incentive design.

### multiplier

**Definition**: The multiplier is the total output change per unit of fiscal spending or tax cut, reflecting re-spending effects.

**Mechanism**: Its size depends on marginal propensity to consume, idle capacity, taxes, imports and interest-rate responses; it is usually larger in a slump.

**Example**: For example, road-building wages are spent at local shops, whose owners restock, generating further rounds of spending.

**Boundary**: The multiplier is not a constant; supply bottlenecks, inflation, debt concerns and monetary offset can push it toward zero or even negative.

### public debt

**Definition**: Public debt is the stock of government borrowing outstanding; bond issuance finances deficits and links current spending to future taxes.

**Mechanism**: Sustainability depends on interest rates, growth, the primary deficit and maturity structure; domestic versus foreign and local versus foreign-currency debt carry different risks.

**Example**: For example, debt-financed schools may raise productivity and the tax base, while borrowing for recurrent spending creates more pressure.

**Boundary**: Public debt is not simply household debt; sovereigns can tax, roll over and monetise, but also face default, inflation and crowding out of private finance.

### social insurance

**Definition**: Social insurance pools pension, health, unemployment and poverty risks, financed by contributions or taxes.

**Mechanism**: Pay-as-you-go uses current contributions for current benefits, while funded schemes invest contributions; demographics, wage growth and returns determine sustainability.

**Example**: For example, ageing reduces contributors and raises beneficiaries, forcing higher contributions, later retirement or lower replacement rates in a PAYG system.

**Boundary**: Social insurance is not pure saving; intergenerational contracts, redistribution and work incentives interact, and eligibility, portability and governance shape outcomes.

### fiscal-monetary interaction and public choice

**Definition**: Fiscal-monetary interaction concerns how budgets, debt management and central-bank operations affect each other; public choice studies how political rules shape fiscal decisions.

**Mechanism**: Fiscal expansion may force central-bank accommodation or raise rates; bond purchases, overdrafts and lender-of-last-resort roles blur boundaries, making rules and independence crucial.

**Example**: For example, if the central bank buys bonds while the government borrows heavily, markets may fear monetisation and inflation expectations rise.

**Boundary**: No single institution is optimal; election cycles, interest groups and soft budget constraints produce procyclical spending, and central-bank independence cannot remove fiscal risk.
### Data and institutional check: fiscal policy

Before using "fiscal policy" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns expenditure multiplier.

Third, the institutional boundary. tax multiplier is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: fiscal policy

Learning "fiscal policy" should not stop at a definition. The real exercise is to separate it from "expenditure multiplier": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "tax multiplier" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of fiscal policy still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind expenditure multiplier reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "fiscal policy" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "expenditure multiplier" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

### Review questions: fiscal policy

1. State the numerator, denominator and unit of "fiscal policy" in one sentence, then explain why it is not the same metric as "expenditure multiplier".
2. Give an example where a change in "tax multiplier" reverses the conclusion, and name the rule that changed.
3. Find a time series and show how seasonal adjustment, base period or revision changes its direction.
4. Design a transfer test: from firm to household, or bank to fund; which parameters must be re-estimated?
5. Write a falsifiable claim: which observable signal would make you abandon this article's conclusion?

Short answers are enough, but each must leave a number, date or source location. If you cannot answer, the module is still at the noun level; if you can, you have the minimum condition for transferring the concept to new data.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (ECO-M12)

This module registers 6 knowledge points: taxation; government spending; multiplier; public debt; social insurance; fiscal-monetary interaction and public choice. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- taxation (linked articles: ECO-020, ECO-040): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- government spending (linked articles: ECO-020, ECO-040): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- multiplier (linked articles: ECO-020, ECO-040): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- public debt (linked articles: ECO-020, ECO-040): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- social insurance (linked articles: ECO-020, ECO-040): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- fiscal-monetary interaction and public choice (linked articles: ECO-020, ECO-040): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Automatic stabilizers and local finance: institutional boundaries of multipliers (ECO-065), Automatic Stabilisers and Debt Sustainability: Deficits, Growth and Interest-Rate Dynamics (ECO-088), Fiscal–Monetary Interaction and Debt Sustainability: The Interest–Growth–Inflation Triangle (ECO-099).
- Required prerequisite: GDP and National Accounts (ECO-011), The Business Cycle (ECO-018).
- Related reading: Monetary Policy Transmission (ECO-019), Macro Scenario Analysis (INV-006), Consumption and Saving (ECO-015).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Fiscal Policy and the Multiplier: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Fiscal Policy and the Multiplier — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fiscal Policy and the Multiplier: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fiscal policy</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">affects aggregate…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Fiscal policy</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">affects aggregat</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">e demand through</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> spending and</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">taxes; the…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fiscal policy is…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Fiscal policy</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is the use of</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">government</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">spending and…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose MPC =</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">0.6 (the marginal…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose MPC =</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0.6 (the margina</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">l propensity to</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">consume is a</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">dimensionless…</text>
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
  <figcaption>Figure 3: Fiscal Policy and the Multiplier — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Fiscal Policy and the Multiplier: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fiscal Policy and the Multiplier: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Fiscal policy is the use of</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">government spending and</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">taxation to influence the</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">economy .…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The multiplier is always</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">greater than one.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Fiscal Policy and the Multiplier — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Fiscal Policy and the Multiplier: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fiscal Policy and the Multiplier: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Fiscal policy</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">affects aggregate…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Fiscal policy is the</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">use of government…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The multiplier is always</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">greater than one.…</text>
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
  <figcaption>Figure 5: Fiscal Policy and the Multiplier — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-020-govcons-6-en-t wbf-eco-020-govcons-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-020-govcons-6-en-t">General government final consumption expenditure (% of GDP, 1990–2024)</title>
<desc id="wbf-eco-020-govcons-6-en-d">World Bank annual general government final consumption expenditure as a share of GDP; complete annual observations for five countries from 1990 to 2024 (35 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,136.7 53.2,131.4 64.4,134.4 75.5,140.0 86.7,145.7 97.9,149.1 109.1,154.4 120.2,158.3 131.4,161.4 142.6,160.8 153.8,160.9 164.9,154.3 176.1,147.6 187.3,145.2 198.5,146.3 209.6,147.7 220.8,148.3 232.0,145.9 243.2,136.3 254.4,125.1 265.5,126.6 276.7,134.2 287.9,142.2 299.1,148.4 310.2,154.1 321.4,158.2 332.6,159.8 343.8,163.2 354.9,163.2 366.1,161.4 377.3,149.9 388.5,158.3 399.6,165.4 410.8,167.1 422.0,166.1"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,93.7 53.2,99.2 64.4,92.2 75.5,90.0 86.7,90.7 97.9,88.6 109.1,85.4 120.2,89.7 131.4,93.3 142.6,88.8 153.8,91.2 164.9,93.6 176.1,89.9 187.3,89.4 198.5,96.2 209.6,97.7 220.8,103.8 232.0,110.0 243.2,105.1 254.4,83.9 265.5,89.4 276.7,96.1 287.9,93.7 299.1,89.3 310.2,90.0 321.4,89.3 332.6,86.8 343.8,88.2 354.9,87.5 366.1,81.8 377.3,56.7 388.5,58.0 399.6,62.9 410.8,69.5 422.0,61.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,173.7 53.2,173.2 64.4,168.3 75.5,160.7 86.7,155.7 97.9,150.8 109.1,150.2 120.2,148.6 131.4,142.7 142.6,135.5 153.8,131.6 164.9,122.7 176.1,115.8 187.3,114.8 198.5,116.1 209.6,115.9 220.8,118.3 232.0,118.3 243.2,113.8 254.4,96.2 265.5,97.4 276.7,88.1 287.9,87.4 299.1,88.7 310.2,89.5 321.4,94.7 332.6,94.3 343.8,97.0 354.9,95.5 366.1,91.1 377.3,78.3 388.5,77.1 399.6,74.8 410.8,82.7 422.0,82.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,163.5 53.2,159.1 64.4,153.6 75.5,154.7 86.7,158.1 97.9,168.3 109.1,169.7 120.2,162.4 131.4,147.1 142.6,128.9 153.8,122.8 164.9,128.2 176.1,132.6 187.3,142.4 198.5,151.2 209.6,148.6 220.8,147.9 232.0,150.4 243.2,151.8 254.4,148.4 265.5,150.4 276.7,141.7 287.9,136.7 299.1,136.2 310.2,137.0 321.4,132.1 332.6,130.3 343.8,129.0 354.9,124.7 366.1,120.6 377.3,114.8 388.5,130.9 399.6,126.9 410.8,120.1 422.0,126.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,196.2 53.2,198.9 64.4,201.0 75.5,199.8 86.7,207.1 97.9,205.8 109.1,208.5 120.2,199.5 131.4,188.2 142.6,184.7 153.8,187.7 164.9,190.1 176.1,195.8 187.3,201.5 198.5,207.5 209.6,208.1 220.8,215.3 232.0,214.5 243.2,205.8 254.4,194.0 265.5,199.8 276.7,198.8 287.9,204.0 299.1,209.0 310.2,207.1 321.4,207.3 332.6,208.8 343.8,202.9 354.9,202.2 366.1,199.8 377.3,192.0 388.5,206.6 399.6,197.2 410.8,203.3 422.0,202.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">23.1 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">8.8 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">United States</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">Germany</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">China</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: General government final consumption expenditure (% of GDP, 1990–2024). Unit: % of GDP; sample: 5 countries, complete annual series from 1990 to 2024, 35 annual observations (United States, Germany, Japan, China, India); Source: World Bank Open Data (NE.CON.GOVT.ZS), see source [13]; reproducible data table: docs/data-verification/wb-eco-020-govcons.csv.</figcaption>
</figure>

## Exercises

1. **Concept check.** If MPC = 0.75, what are the government-purchase and lump-sum tax multipliers?
2. **Calculation.** If MPC = 0.8 and purchases rise by 50 units, what is the simple-model output gain? What if crowding out cuts the multiplier to 3?
3. **Conditions.** Why might the real-world fiscal multiplier be smaller than the simple model predicts?
4. In 100 words, state the core metric in "Fiscal Policy and the Multiplier", including its denominator and unit.
5. Write "fiscal policy" and "expenditure multiplier" as observable variables and name the time gap between them.
6. Find one rule change in "tax multiplier" and explain how it changes sample coverage.
7. In "Fiscal Policy and the Multiplier": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Fiscal Policy and the Multiplier": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Fiscal Policy and the Multiplier": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Misreading repair.** Choose one common misreading about "fiscal policy" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
11. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "fiscal policy" really supports the sentence, and one checks whether a counterfactual is falsifiable.
12. **Source check (advanced).** In "Fiscal Policy and the Multiplier", which claim does registered core source [1] ("Principles of Economics 3e, 30.4 Using Fiscal Policy to Fight Recession, Unemployment, and Infl…") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: GDP and National Accounts (ECO-011), The Business Cycle (ECO-018). Using the core concepts of "Fiscal Policy and the Multiplier", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** `k_G = 1 ÷ (1 - 0.75) = 4`; `k_T = -0.75 ÷ 0.25 = -3`.

**2.** Simple model: `k_G = 1 ÷ (1 - 0.8) = 5`, so `ΔY = 5 × 50 = 250` units; with the multiplier cut to 3, `ΔY = 3 × 50 = 150` units.

**3.** Crowding out, import leakage, Ricardian equivalence, supply constraints, lags, and uncertainty.

**12.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 30.4 Using Fiscal Policy to Fight Recession, Unemployment, and Inflation" (https://openstax.org/books/principles-economics-3e/pages/30-4-using-fiscal-policy-to-fight-recession-unemployment-and-inflation, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: GDP and National Accounts (ECO-011), The Business Cycle (ECO-018). In light of the article's core idea: Fiscal policy is the use of government spending and taxation to influence the economy [1][3].  Also state the boundary or counterexample: Scope note: the tax-multiplier formula, the balanced-budget multiplier equal to one, Ricardian equivalence, and the three policy lags are all outside the supports of the registered sources.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-020-01"></div>

<div data-photo="PH-ECO-020-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Fiscal policy is the use of government spending and tax policy to influence the path of the economy; expansionary policy shifts aggregate demand outward through higher spending or tax cuts, while contractionary policy shifts it inward; the choice between spending and tax tools often has a political dimension. |
| [2] OpenStax | The expenditure multiplier means a change in spending causes a more than proportionate change in GDP; one person's spending becomes another's income and leads to further spending and income; the multiplier works in both directions, and some expenditure multipliers can be less than one. |
| [3] International Monetary Fund | Fiscal policy is the use of government spending and taxation to influence the economy; GDP = C + I + G + NX, with government controlling G directly and influencing C, I, and NX through taxes, transfers, and spending; automatic stabilizers act without new legislation; multipliers depend on savings and import leakages, monetary conditions, and fiscal sustainability, tend to be larger for spending than for tax cuts or transfers, and are lower in small open economies; constraints include inflation concerns, reserves, exchange-rate pressure, and crowding out; multipliers can be below one or even negative if expansion raises concerns about fiscal sustainability, in which case the private sector may offset the stimulus by saving more or moving funds offshore. |
| [4] OECD | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Adjusted savings: education expenditure (% of GNI)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Proportion of population facing financial hardship due to out-of-pocket health expenditure (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Proportion of population further impoverished due to out-of-pocket health expenditure, based on the societal poverty line (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Proportion of population facing impoverishing out-of-pocket health expenditure, based on the societal poverty line (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Proportion of population facing large (but non-impoverishing) out-of-pocket health expenditure (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Military expenditure (current USD)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show cross-country differences in direct government consumption; it excludes transfers and public investment and is not a full measure of the fiscal size. |

## Sources

The bracketed numbers in the text refer to the sources below.

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "30.4 Using Fiscal Policy to Fight Recession, Unemployment, and Inflation." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/30-4-using-fiscal-policy-to-fight-recession-unemployment-and-inflation> (accessed 2026-10-30)
2. Same book, "25.2 The Building Blocks of Keynesian Analysis." <https://openstax.org/books/principles-economics-3e/pages/25-2-the-building-blocks-of-keynesian-analysis> (accessed 2026-10-30)
3. Horton, Mark, and Asmaa El-Ganainy. "Fiscal Policy: Taking and Giving Away." International Monetary Fund. <https://www.imf.org/en/Publications/fandd/issues/Series/Back-to-Basics/Fiscal-Policy> (accessed 2026-10-30)
4. OECD. *GDP and spending*. OECD. <https://www.oecd.org/en/topics/sub-issues/gdp-and-spending.html> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Adjusted savings: education expenditure (% of GNI) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.AEDU.GN.ZS> (accessed 2026-12-19)
8. World Bank. *Proportion of population facing financial hardship due to out-of-pocket health expenditure (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH_UHC_FH40> (accessed 2026-12-19)
9. World Bank. *Proportion of population further impoverished due to out-of-pocket health expenditure, based on the societal poverty line (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH_UHC_FH40_FURTHER> (accessed 2026-12-19)
10. World Bank. *Proportion of population facing impoverishing out-of-pocket health expenditure, based on the societal poverty line (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH_UHC_FH40_IMPOV> (accessed 2026-12-19)
11. World Bank. *Proportion of population facing large (but non-impoverishing) out-of-pocket health expenditure (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH_UHC_FH40_LARGE> (accessed 2026-12-19)
12. World Bank. *Military expenditure (current USD) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/MS.MIL.XPND.CD> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator NE.CON.GOVT.ZS: General government final consumption expenditure (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/NE.CON.GOVT.ZS> (accessed 2026-12-21)
