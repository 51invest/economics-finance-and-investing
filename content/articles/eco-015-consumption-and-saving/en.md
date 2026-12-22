---
lang: en
title: Consumption and Saving
slug: consumption-and-saving
summary: Consumption is household spending on final goods and services, and saving is disposable income not consumed; the saving rate measures that split, not a bank balance at a point in time.
---


## Definition

**Consumption** is household spending on final goods and services [1]. **Saving** is the part of disposable income not spent on consumption. The two add up to **disposable income** (Yd), so `Yd = C + S`. The **saving rate** is saving as a percentage of disposable income [3], and the **average propensity to consume** (APC) is consumption as a percentage of disposable income.

## Intuition

A household earns 10,000 yuan a month, consumes 8,000 yuan, and saves 2,000 yuan, a 20% saving rate. When income rises to 12,000 yuan and consumption rises by only 1,200 yuan, saving rises by 800 yuan and the saving rate becomes `2,800 ÷ 12,000 ≈ 23.33%`. Part of the extra income was not spent, so the saving rate rises. Saving is a flow over a period, not an account balance at a point in time.

## Formal expression

`Yd = C + S`;

`saving rate s = S ÷ Yd`;

`APC = C ÷ Yd = 1 - s` (a definition this article states: `s` is the saving rate, and the identity follows directly from `Yd = C + S`).

Splitting a change in income gives the **marginal propensity to consume** (MPC), `MPC = ΔC ÷ ΔYd`, and the **marginal propensity to save** (MPS), `MPS = ΔS ÷ ΔYd`; because `Yd = C + S`, `MPC + MPS = 1`. The linear consumption function `C = a + b · Yd` is a teaching model in which `b` is the MPC. The intertemporal budget constraint is `C_1 + C_2 ÷ (1 + r) = Y_1 + Y_2 ÷ (1 + r)` when there is no initial wealth and the household can borrow or lend at the rate `r`, so consuming more today requires consuming less later.

## When it applies

1. **Income definition.** Disposable income is after-tax income including transfers, not gross wages; official personal saving also subtracts personal outlays, so its definition differs from the formula here [2].
2. **Durable goods count when purchased.** Cars and appliances enter consumption at purchase; later use is not counted again [1]. Housing is its own CPI category, and homeowner housing cost is measured within it[2]. The specific owner-equivalent-rent imputation never appears in the cited page, so this article does not present it as verified.
3. **Saving is a flow.** Moving deposits into shares is a portfolio shift, not saving.
4. **Household saving is not national saving.** The textbook identity reads verbatim "Total savings = Private savings (S) + Public savings (T – G)"[4]: total saving equals private plus public saving, public saving being taxes minus purchases. Whether private saving splits further into household saving and retained earnings is not addressed there, so no such claim is made here.
5. **Use real values across periods.** A rise in nominal saving may only reflect inflation, so deflate before comparing.
6. **Life cycle and permanent income.** In the sense of these frameworks a transitory income change goes mostly to saving and moves current consumption little, while a persistent change is what moves consumption. The earlier wording invited the opposite reading, so it is restated. This site did not retrieve the original statement of the hypothesis, so the sentence is the article’s paraphrase and not an empirical result, and the worked example uses none of its parameters.

## Worked example

Suppose disposable income rises from 10,000 yuan to 12,000 yuan and consumption from 8,000 yuan to 9,200 yuan. Saving rises from 2,000 yuan to 2,800 yuan; the saving rate rises from 20% to `2,800 ÷ 12,000 ≈ 23.33%`; the APC falls from 80% to `9,200 ÷ 12,000 ≈ 76.67%`; `MPC = 1,200 ÷ 2,000 = 0.6` and `MPS = 0.4`. All figures are teaching assumptions.

| Item | Income 10,000 yuan | Income 12,000 yuan |
| --- | ---: | ---: |
| Consumption | 8,000 | 9,200 |
| Saving | 2,000 | 2,800 |
| Saving rate | 20.00% | 23.33% |
| APC | 80.00% | 76.67% |

<figure>
  <svg role="img" aria-labelledby="fig-cons-title fig-cons-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-cons-title">Consumption and saving at two income levels</title>
    <desc id="fig-cons-desc">Two clusters of zero-based bars at 0.015 pixels per yuan. Left cluster, income 10,000: consumption 8,000 is 120 pixels tall and saving 2,000 is 30 pixels. Right cluster, income 12,000: consumption 9,200 is 138 pixels and saving 2,800 is 42 pixels.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="80" y="60" width="54" height="120" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="142" y="150" width="54" height="30" fill="var(--gold)" opacity="0.85"></rect>
    <rect x="230" y="42" width="54" height="138" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="292" y="138" width="54" height="42" fill="var(--gold)" opacity="0.85"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Yuan (zero baseline, 0.015 px per yuan)</text>
      <text x="86" y="56">8,000</text>
      <text x="148" y="146">2,000</text>
      <text x="236" y="38">9,200</text>
      <text x="298" y="134">2,800</text>
      <text x="76" y="200">income 10,000</text>
      <text x="226" y="200">income 12,000</text>
      <text x="54" y="212" font-size="10">APC 80.00% → 76.67%; saving rate 20.00% → 23.33%; MPC = 1,200 ÷ 2,000 = 60%</text>
    </g>
  </svg>
  <figcaption>Figure 1: when income rises from 10,000 to 12,000 yuan, consumption rises by 1,200 and saving by 800, giving a marginal propensity to consume of 60% and an average propensity that falls from 80.00% to 76.67%. Bars start at zero at 0.015 pixels per yuan, dark for consumption and gold for saving; the amounts are teaching assumptions.</figcaption>
</figure>

## Common mistakes

**Saving means putting money in a bank.** Saving is income minus consumption over a period; deposits, fund purchases, and debt repayment are uses of that saving.

**Buying shares is investment, so it is not saving.** Buying an existing financial asset creates no new capital [1] and does not change saving; it is an asset exchange.

**A higher saving rate is always better.** A rising rate may reflect uncertainty or weaker consumption, so read it in context.

**Higher nominal saving means higher real saving.** Inflation erodes purchasing power, so adjust with a price index before comparing (see ECO-012).

<!-- kp-supplement:start -->
## Knowledge-point review

### consumption and saving

**Definition**: Consumption is household spending on goods and services; saving is income not consumed, funding future consumption or investment.

**Mechanism**: Permanent-income and life-cycle models smooth consumption over a lifetime; transitory shocks go more to saving, while credit limits and precautionary motives alter the path.

**Example**: For example, a one-off bonus is often mostly saved, whereas a permanent salary rise may lift spending sooner.

**Boundary**: Consumption and saving are not moral choices; wealth effects, interest rates, uncertainty and social insurance change marginal propensities, and aggregate data reflect demographics.

### capital formation

**Definition**: Capital formation is investment in new or improved fixed assets, equipment and inventories that raises future productive capacity.

**Mechanism**: Firms invest according to expected returns, capital costs and financing; public infrastructure can lower transport and transaction costs for private investment.

**Example**: For example, a factory buying an automated line records current investment and recovers the cost through higher future output.

**Boundary**: Capital formation is not financial investment or property trading; depreciation, maintenance, bubbles and low-return projects can separate book investment from real capacity.

### inventories

**Definition**: Inventories are firms' holdings of materials, work in progress and finished goods, buffering timing gaps between supply and demand.

**Mechanism**: Inventory change is part of investment; a demand slump creates unwanted stock, and voluntary restocking versus passive accumulation has opposite cyclical meanings.

**Example**: For example, a car dealer stocks up before a promotion; if sales disappoint, rising inventory forces discounts and output cuts.

**Boundary**: More inventory is not automatically safer; capital tie-up, spoilage, obsolescence and rapid technology change raise costs, and just-in-time depends on stable supply chains.

### demand and supply

**Definition**: Aggregate demand is planned real spending by households, firms, government and foreigners; aggregate supply is real output feasible under prices and capacity.

**Mechanism**: Short-run demand shocks move output and prices, while long-run supply depends on productivity, labour and capital; inventories, imports and prices absorb gaps.

**Example**: For example, fiscal stimulus raises demand and output when capacity is idle, but near full capacity it shows up more in prices and imports.

**Boundary**: Aggregate demand and supply are not single curves; expectations, bottlenecks, energy shocks and global supply chains make gaps hard to measure, and policy lags matter.

### expectations

**Definition**: Expectations are households' and firms' views of future prices, incomes, policy and risk, shaping current spending, investment and pricing.

**Mechanism**: Adaptive expectations extrapolate the past, while rational expectations use all available information; either way, expectations propagate through wages, prices and financial conditions.

**Example**: For example, firms expecting weaker demand may delay investment, and households expecting inflation may buy earlier, amplifying the outcome.

**Boundary**: Expectations are unobservable; surveys, market pricing and experiments each have biases, and central-bank communication can guide but not guarantee accurate or uniform beliefs.

### shocks and cycles

**Definition**: A shock is an exogenous change in demand, supply, finance or institutions; a cycle is the expansion and contraction of activity around trend.

**Mechanism**: Shocks amplify through credit, inventories, employment and expectations; countercyclical policy can buffer them but may arrive late or build debt.

**Example**: For example, a pandemic hits supply and demand together, and lost tourism income feeds into jobs and spending, prolonging the contraction.

**Boundary**: Cycles are not regular oscillations; each shock has a different origin, persistence and transmission, and extrapolating short swings into long trends is a common error.
### Data and institutional check: consumption

Before using "consumption" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns saving.

Third, the institutional boundary. disposable income is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: consumption

Learning "consumption" should not stop at a definition. The real exercise is to separate it from "saving": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "disposable income" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of consumption still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind saving reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "consumption" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "saving" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

### Review questions: consumption

1. State the numerator, denominator and unit of "consumption" in one sentence, then explain why it is not the same metric as "saving".
2. Give an example where a change in "disposable income" reverses the conclusion, and name the rule that changed.
3. Find a time series and show how seasonal adjustment, base period or revision changes its direction.
4. Design a transfer test: from firm to household, or bank to fund; which parameters must be re-estimated?
5. Write a falsifiable claim: which observable signal would make you abandon this article's conclusion?

Short answers are enough, but each must leave a number, date or source location. If you cannot answer, the module is still at the noun level; if you can, you have the minimum condition for transferring the concept to new data.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (ECO-M08)

This module registers 6 knowledge points: consumption and saving; capital formation; inventories; demand and supply; expectations; shocks and cycles. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- consumption and saving (linked articles: ECO-015, ECO-016, ECO-018): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- capital formation (linked articles: ECO-015, ECO-016, ECO-018): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- inventories (linked articles: ECO-015, ECO-016, ECO-018): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- demand and supply (linked articles: ECO-015, ECO-016, ECO-018): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- expectations (linked articles: ECO-015, ECO-016, ECO-018): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- shocks and cycles (linked articles: ECO-015, ECO-016, ECO-018): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Prerequisites: GDP and National Accounts (ECO-011).
- Read on: investment and capital formation (ECO-016), household wealth and retirement planning (INV-024).
- Related conventions: nominal and real values (ECO-012), stocks and flows (RES-002).
- Policy use: Fiscal Policy and the Multiplier (ECO-020) takes this article's marginal propensity to consume as its multiplier premise.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Consumption and Saving: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Consumption and Saving — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Consumption and Saving: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Consumption is</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">household spendin…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Consumption is</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">household</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">spending on</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">final goods and</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">services, and…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Consumption is…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Consumption is</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">household</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">spending on</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">final goods and…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose disposabl</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">e income rises…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose disposab</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">le income rises</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">from 10,000</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">yuan to 12,000</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">yuan and consump…</text>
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
  <figcaption>Figure 2: Consumption and Saving — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Consumption and Saving: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Consumption and Saving: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Consumption is household</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">spending on final goods and</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">services .</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Saving means putting money</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">in a bank.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Consumption and Saving — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Consumption and Saving: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Consumption and Saving: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Consumption is</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">household spending…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Consumption is</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">household spending…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Saving means putting money in a</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">bank.…</text>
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
  <figcaption>Figure 4: Consumption and Saving — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-015-hhcons-5-en-t wbf-eco-015-hhcons-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-015-hhcons-5-en-t">Household final consumption expenditure (% of GDP): five countries (1970–2024)</title>
<desc id="wbf-eco-015-hhcons-5-en-d">World Bank households and NPISHs final consumption expenditure as a share of GDP; complete annual observations for five countries from 1970 to 2024 (55 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,153.7 49.0,159.0 56.1,156.0 63.1,157.0 70.1,157.3 77.2,162.6 84.2,153.0 91.3,161.3 98.3,171.0 105.3,166.6 112.4,160.5 119.4,152.7 126.4,152.3 133.5,151.9 140.5,161.3 147.6,160.8 154.6,160.2 161.6,164.7 168.7,164.9 175.7,159.9 182.7,163.7 189.8,170.7 196.8,179.5 203.9,183.8 210.9,183.4 217.9,177.6 225.0,173.9 232.0,177.0 239.0,178.4 246.1,176.1 253.1,174.3 260.1,178.3 267.2,180.3 274.2,187.6 281.3,194.6 288.3,197.7 295.3,203.8 302.4,208.5 309.4,212.1 316.4,212.0 323.5,215.3 330.5,213.1 337.6,211.6 344.6,210.2 351.6,207.3 358.7,203.6 365.7,199.9 372.7,200.6 379.8,200.7 386.8,199.3 393.9,203.3 400.9,202.6 407.9,204.6 415.0,198.6 422.0,197.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,128.7 49.0,129.3 56.1,129.4 63.1,130.9 70.1,128.9 77.2,125.7 84.2,125.3 91.3,125.6 98.3,128.0 105.3,128.4 112.4,125.3 119.4,128.6 126.4,123.0 133.5,120.2 140.5,123.8 147.6,121.1 154.6,119.4 161.6,118.2 168.7,117.5 175.7,118.1 182.7,116.5 189.8,116.0 196.8,114.8 203.9,113.0 210.9,113.4 217.9,112.9 225.0,112.8 232.0,114.2 239.0,113.2 246.1,111.9 253.1,109.3 260.1,106.5 267.2,105.1 274.2,104.0 281.3,104.7 288.3,105.1 295.3,105.5 302.4,104.8 309.4,102.4 316.4,101.5 323.5,102.0 330.5,100.6 337.6,102.7 344.6,104.4 351.6,104.5 358.7,105.2 365.7,103.7 372.7,103.4 379.8,104.4 386.8,105.9 393.9,107.4 400.9,102.8 407.9,102.9 415.0,103.5 422.0,102.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,181.7 49.0,177.9 56.1,176.7 63.1,177.8 70.1,175.8 77.2,167.7 84.2,166.6 91.3,166.1 98.3,166.1 105.3,163.1 112.4,162.7 119.4,164.1 126.4,160.4 133.5,159.1 140.5,160.9 147.6,162.0 154.6,163.1 161.6,162.9 168.7,165.6 175.7,165.8 182.7,165.9 189.8,167.6 196.8,165.1 203.9,161.5 210.9,158.4 217.9,157.7 225.0,159.1 232.0,158.6 239.0,156.1 246.1,152.3 253.1,154.2 260.1,151.8 267.2,149.7 274.2,149.8 281.3,150.0 288.3,149.5 295.3,148.8 302.4,149.4 309.4,146.4 316.4,140.2 323.5,142.6 330.5,141.4 337.6,140.0 344.6,138.4 351.6,141.0 358.7,147.0 365.7,150.6 372.7,151.1 379.8,150.7 386.8,151.5 393.9,153.4 400.9,154.4 407.9,148.0 415.0,151.2 422.0,153.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,146.5 49.0,145.8 56.1,143.7 63.1,145.2 70.1,145.9 77.2,137.7 84.2,138.0 91.3,137.1 98.3,139.0 105.3,138.0 112.4,135.5 119.4,133.6 126.4,133.9 133.5,133.6 140.5,134.2 147.6,136.3 154.6,141.2 161.6,139.8 168.7,141.4 175.7,141.2 182.7,143.9 189.8,144.9 196.8,144.8 203.9,142.0 210.9,143.6 217.9,144.7 225.0,143.1 232.0,143.0 239.0,144.8 246.1,142.8 253.1,141.6 260.1,141.7 267.2,142.2 274.2,138.9 281.3,139.8 288.3,138.4 295.3,141.5 302.4,147.0 309.4,146.5 316.4,139.0 323.5,143.8 330.5,147.0 337.6,145.6 344.6,146.9 351.6,150.3 358.7,151.3 365.7,151.9 372.7,153.5 379.8,152.9 386.8,152.4 393.9,158.8 400.9,160.8 407.9,152.1 415.0,151.7 422.0,150.6"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,63.1 49.0,61.1 56.1,61.2 63.1,63.7 70.1,56.7 77.2,69.7 84.2,78.9 91.3,74.8 98.3,73.7 105.3,76.3 112.4,69.4 119.4,75.1 126.4,78.5 133.5,77.1 140.5,80.3 147.6,85.8 154.6,85.2 161.6,90.9 168.7,95.4 175.7,102.0 182.7,105.7 189.8,105.9 196.8,110.2 203.9,111.2 210.9,113.2 217.9,117.1 225.0,114.2 232.0,116.4 239.0,116.7 246.1,116.1 253.1,117.0 260.1,115.6 267.2,119.4 274.2,124.5 281.3,135.2 288.3,138.4 295.3,142.7 302.4,143.9 309.4,140.8 316.4,143.2 323.5,147.4 330.5,142.4 337.6,141.5 344.6,137.5 351.6,135.9 358.7,132.9 365.7,132.0 372.7,133.9 379.8,132.0 386.8,126.5 393.9,125.9 400.9,126.4 407.9,139.5 415.0,141.5 422.0,140.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">85.4 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">30.8 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1970</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: Household final consumption expenditure (% of GDP): five countries (1970–2024). Unit: % of GDP; sample: 5 countries, complete annual series from 1970 to 2024, 55 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (NE.CON.PRVT.ZS), see source [13]; reproducible data table: docs/data-verification/wb-eco-015-hhcons.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-015-savings-6-en-t wbf-eco-015-savings-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-015-savings-6-en-t">Gross savings (% of GDP): five countries (1996–2024)</title>
<desc id="wbf-eco-015-savings-6-en-d">World Bank gross national savings as a share of GDP; complete annual observations for five countries from 1996 to 2024 (29 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,110.5 55.6,106.4 69.1,112.2 82.7,119.8 96.3,123.2 109.9,116.9 123.4,110.2 137.0,95.3 150.6,81.7 164.1,81.0 177.7,71.4 191.3,62.9 204.9,56.7 218.4,62.6 232.0,58.7 245.6,67.8 259.1,69.7 272.7,74.6 286.3,73.6 299.9,82.8 313.4,88.1 327.0,86.2 340.6,88.5 354.1,90.5 367.7,89.6 381.3,84.6 394.9,84.0 408.4,93.6 422.0,92.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,190.9 55.6,185.8 69.1,183.5 82.7,185.5 96.3,185.9 109.9,190.8 123.4,196.3 137.0,200.3 150.6,199.0 164.1,197.4 177.7,192.8 191.3,200.3 204.9,210.4 218.4,215.3 232.0,209.0 245.6,205.0 259.1,196.3 272.7,195.5 286.3,190.9 299.9,190.7 313.4,195.5 327.0,193.7 340.6,192.7 354.1,191.5 367.7,196.3 381.3,199.2 394.9,196.7 408.4,201.7 422.0,203.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,126.1 55.6,126.9 69.1,132.3 82.7,139.8 96.3,137.5 109.9,142.9 123.4,147.9 137.0,147.7 150.6,145.6 164.1,145.1 177.7,143.6 191.3,141.3 204.9,148.2 218.4,162.4 232.0,158.3 245.6,161.9 259.1,164.5 272.7,163.1 286.3,159.4 299.9,149.0 313.4,146.7 327.0,144.3 340.6,144.6 354.1,144.3 367.7,148.1 381.3,142.6 394.9,146.0 408.4,141.1 422.0,138.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,177.9 55.6,177.5 69.1,175.6 82.7,179.7 96.3,180.3 109.9,179.7 123.4,181.6 137.0,186.0 150.6,175.5 164.1,176.1 177.7,166.4 191.3,158.5 204.9,162.7 218.4,174.2 232.0,167.9 245.6,158.1 259.1,162.1 272.7,163.0 286.3,158.9 299.9,158.3 313.4,154.6 327.0,155.3 340.6,150.4 354.1,154.2 367.7,160.7 381.3,154.9 394.9,164.8 408.4,162.9 422.0,168.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,159.5 55.6,157.3 69.1,164.4 82.7,165.4 96.3,163.4 109.9,162.8 123.4,155.0 137.0,144.9 150.6,132.8 164.1,128.2 177.7,119.9 191.3,117.2 204.9,120.4 218.4,123.1 232.0,120.2 245.6,125.2 259.1,124.6 272.7,128.7 286.3,132.2 299.9,136.5 313.4,139.6 327.0,139.7 340.6,141.0 354.1,148.2 367.7,152.5 381.3,147.5 394.9,133.0 408.4,128.7 422.0,129.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">54.3 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">10.9 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1996</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: Gross savings (% of GDP): five countries (1996–2024). Unit: % of GDP; sample: 5 countries, complete annual series from 1996 to 2024, 29 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (NY.GNS.ICTR.ZS), see source [14]; reproducible data table: docs/data-verification/wb-eco-015-savings.csv.</figcaption>
</figure>

## Exercises

1. **Concept check.** Is a household purchase of a newly built house consumption or investment in the national accounts?
2. **Calculation.** Disposable income is 8,000 yuan with consumption of 6,800 yuan; income then rises to 9,000 yuan with consumption of 7,400 yuan. Find the saving rate in both periods and the MPC.
3. **Conditions.** Why should saving rates of households with different incomes be compared carefully?
4. **Source check (advanced).** In "Consumption and Saving", which claim does registered core source [1] ("Principles of Economics 3e, 19.1 Measuring the Size of the Economy: Gross Domestic Product") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: Prerequisites: GDP and National Accounts (ECO-011). Using the core concepts of "Consumption and Saving", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Key-point check.** In "Consumption and Saving", what is the definition of the knowledge point "consumption and saving", and what mechanism does it describe?
7. **Boundary check.** How does "Consumption and Saving" describe the boundary of the knowledge point "consumption and saving"? Give one example or counterexample from the article.
8. **Key-point check.** In "Consumption and Saving", what is the definition of the knowledge point "capital formation", and what mechanism does it describe?
9. **Boundary check.** How does "Consumption and Saving" describe the boundary of the knowledge point "capital formation"? Give one example or counterexample from the article.
10. **Key-point check.** In "Consumption and Saving", what is the definition of the knowledge point "inventories", and what mechanism does it describe?
11. **Boundary check.** How does "Consumption and Saving" describe the boundary of the knowledge point "inventories"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** Investment. New housing counts as residential fixed investment, not consumption [1].

**2.** Saving is 1,200 yuan and 1,600 yuan; the saving rates are 15% and `1,600 ÷ 9,000 ≈ 17.78%`; `MPC = 600 ÷ 1,000 = 0.6`.

**3.** Income, household size, life-cycle stage, and social insurance differ, so the same rate means different things; temporary income also distorts the current-period saving rate.

**4.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 19.1 Measuring the Size of the Economy: Gross Domestic Product" (https://openstax.org/books/principles-economics-3e/pages/19-1-measuring-the-size-of-the-economy-gross-domestic-product, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: Prerequisites: GDP and National Accounts (ECO-011). In light of the article's core idea: Consumption is household spending on final goods and services [1].  Also state the boundary or counterexample: Income definition.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer — Definition: Consumption is household spending on goods and services; saving is income not consumed, funding future consumption or investment. Mechanism: Permanent-income and life-cycle models smooth consumption over a lifetime; transitory shocks go more to saving, while credit limits and precautionary motives alter the path.

**7.** Reference answer — Boundary: Consumption and saving are not moral choices; wealth effects, interest rates, uncertainty and social insurance change marginal propensities, and aggregate data reflect demographics. Example: For example, a one-off bonus is often mostly saved, whereas a permanent salary rise may lift spending sooner.

**8.** Reference answer — Definition: Capital formation is investment in new or improved fixed assets, equipment and inventories that raises future productive capacity. Mechanism: Firms invest according to expected returns, capital costs and financing; public infrastructure can lower transport and transaction costs for private investment.

**9.** Reference answer — Boundary: Capital formation is not financial investment or property trading; depreciation, maintenance, bubbles and low-return projects can separate book investment from real capacity. Example: For example, a factory buying an automated line records current investment and recovers the cost through higher future output.

**10.** Reference answer — Definition: Inventories are firms' holdings of materials, work in progress and finished goods, buffering timing gaps between supply and demand. Mechanism: Inventory change is part of investment; a demand slump creates unwanted stock, and voluntary restocking versus passive accumulation has opposite cyclical meanings.

**11.** Reference answer — Boundary: More inventory is not automatically safer; capital tie-up, spoilage, obsolescence and rapid technology change raise costs, and just-in-time depends on stable supply chains. Example: For example, a car dealer stocks up before a promotion; if sales disappoint, rising inventory forces discounts and output cuts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-015-01"></div>

<div data-photo="PH-ECO-015-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | In the expenditure approach, consumption is consumption expenditure by households; investment refers to purchasing new capital goods, so new housing is investment rather than consumption. |
| [2] U.S. Bureau of Economic Analysis | The same page lists the CPI's eight categories, with housing verbatim "Housing (renter’s cost of housing, homeowner’s cost of housing, fuel oil, bedroom furniture", so homeowner housing cost enters under that category. The page never uses owner-equivalent rent or imputed rent, so the imputation mechanism is not supported by this source. |
| [3] U.S. Bureau of Economic Analysis | The personal saving rate is personal saving as a percentage of disposable personal income. |
| [4] OpenStax | The composition of national saving reads verbatim "The U.S. economy has two main sources for financial capital: private savings from inside the U.S. economy and public savings. Total savings = Private savings (S) + Public savings (T – G)": total saving equals private plus public saving (taxes minus purchases). Retained earnings never appear on the page, so the household-versus-business split inside private saving is not this source's point. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Adjusted savings: consumption of fixed capital (current US$)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Survey mean consumption or income per capita, bottom 40% of population (2021 PPP $ per day)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Annualized average growth rate in per capita real survey mean consumption or income, bottom 40% of population (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Survey mean consumption or income per capita, total population (2021 PPP $ per day)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Annualized average growth rate in per capita real survey mean consumption or income, total population (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Pesticide consumption (kg per hectare)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show the share of household consumption in total output and its long-run movement; a high consumption share does not by itself mean higher welfare and must be read with investment, government spending and net exports. |
| [14] World Bank | Used to show long-run national saving rates; gross national savings is a national-accounts concept and is not the same as household deposits or the household saving rate. |

## Sources

The bracketed numbers in the text refer to the sources below.

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "19.1 Measuring the Size of the Economy: Gross Domestic Product." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/19-1-measuring-the-size-of-the-economy-gross-domestic-product> (accessed 2026-10-30)
2. U.S. Bureau of Economic Analysis. "Personal Income and Outlays." <https://www.bea.gov/data/income-saving/personal-income> (accessed 2026-10-30)
3. U.S. Bureau of Economic Analysis. "Personal Saving Rate." <https://www.bea.gov/data/income-saving/personal-saving-rate> (accessed 2026-10-30)
4. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "31.1 How Government Borrowing Affects Investment and the Trade Balance." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/31-1-how-government-borrowing-affects-investment-and-the-trade-balance> (accessed 2026-11-03)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Adjusted savings: consumption of fixed capital (current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.DKAP.CD> (accessed 2026-12-19)
8. World Bank. *Survey mean consumption or income per capita, bottom 40% of population (2021 PPP $ per day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.SPR.PC40> (accessed 2026-12-19)
9. World Bank. *Annualized average growth rate in per capita real survey mean consumption or income, bottom 40% of population (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.SPR.PC40.ZG> (accessed 2026-12-19)
10. World Bank. *Survey mean consumption or income per capita, total population (2021 PPP $ per day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.SPR.PCAP> (accessed 2026-12-19)
11. World Bank. *Annualized average growth rate in per capita real survey mean consumption or income, total population (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.SPR.PCAP.ZG> (accessed 2026-12-19)
12. World Bank. *Pesticide consumption (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.USE.PEST.ZS> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator NE.CON.PRVT.ZS: Households and NPISHs final consumption expenditure (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/NE.CON.PRVT.ZS> (accessed 2026-12-21)
14. World Bank. *World Bank Open Data indicator NY.GNS.ICTR.ZS: Gross savings (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/NY.GNS.ICTR.ZS> (accessed 2026-12-21)
