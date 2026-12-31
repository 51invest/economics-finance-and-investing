---
lang: en
title: "Household Wealth and Retirement Planning"
slug: household-wealth-and-retirement-planning
summary: "Use a hypothetical 40-year-old couple's balance sheet to convert a 70% replacement rate, 2.5% inflation and 25-year retirement into CNY 4.64 million of required assets, compare it with CNY 5.53 million projected, and show why a 119% funding ratio is not secure under return and longevity stress."
---


## Problem and output

Household wealth planning links goals, the balance sheet and cash flows to answer how much to save now, how to allocate assets and how much can be spent in retirement. The outputs are a saving rate, projected retirement assets, sustainable spending, funding ratio and gap, plus stress-test results, not a specific product recommendation.

## Inputs and data requirements

Inputs include household assets and liabilities, income and expenses, an emergency fund, insurance, pensions and retirement accounts, tax rates, investment horizon, expected returns, inflation and longevity. The example is a hypothetical couple: age 40, retirement at 65 (25 years of accumulation), 25 years in retirement; CNY 800,000 of investable assets and CNY 120,000 of annual saving (adjusted for inflation), a saving rate of `120,000/300,000 = 40%` of pre-retirement income; pre-retirement income CNY 300,000, a 70% replacement target, or CNY 210,000 a year in today's money; inflation 2.5%; nominal returns 5.0% before retirement and 3.5% after. Amounts are in CNY as a teaching unit and do not correspond to any jurisdiction's tax rules, social insurance or retirement-account rules; the example contains no real statistics.

The CFPB frames retirement readiness as a balance of debt, income and assets, and flags the risks of products such as pension advances and reverse mortgages [1].

## Assumptions

Saving is adjusted for inflation, so real saving is constant; returns are constant annual rates before fees; taxes, public pensions and bequests are excluded; the primary residence is excluded from investable assets; all numbers are teaching assumptions.

The composition of the household balance sheet here is calibrated against the Federal Reserve survey, which accounts for household net worth by assets and liabilities and provides pension wealth and income data [3].

## Steps

1. Target spending is CNY 210,000 today; at age 65 the nominal value is about `210,000×1.025^25 ≈ CNY 389,000` a year.
2. Real returns: before retirement `(1.05/1.025)-1 ≈ 2.44%`; after retirement `(1.035/1.025)-1 ≈ 0.98%`; the Fisher relation and the definition of a real return are covered in the Real Returns and Purchasing Power article (INV-003) and are not repeated here.
3. Projected real assets at 65: `800,000×1.0244^25 + 120,000×[(1.0244^25-1)/0.0244] ≈ CNY 5.53 million`.
4. Required assets: `210,000×[1-1.0098^-25]/0.0098 ≈ CNY 4.64 million`.
5. Funding ratio `CNY 5.53 million/CNY 4.64 million ≈ 119%` (both expressed at age 65 in today's money), a surplus of about `CNY 890,000`.
6. Reverse check on sustainable spending: `CNY 5.53 million/22.08 ≈ CNY 250,000 a year` in today's money, where `22.08` is the `[1-1.0098^-25]/0.0098` factor from step 4, above the `CNY 210,000` target.
7. Stress test one: if the pre-retirement return falls to 4.0%, assets are about `CNY 4.74 million` and the funding ratio is `102%`.
8. Stress test two: if retirement lasts 30 years, required assets are about `CNY 5.44 million` and the funding ratio is `102%`.

Per the SEC investor guide, investment objectives and the time horizon determine risk tolerance and asset allocation, diversification reduces the risk of any single asset, and rebalancing brings the portfolio back to the target allocation [2].

## Interpreting the result

A 119% funding ratio is only 19% above target, and either stress test almost exhausts the buffer; if lower returns and longer life occur together, the plan may become underfunded. Retirement planning turns on real returns, saving, fees and longevity, not a single return assumption. Allocation should shift with the horizon, reducing volatility near retirement; an emergency fund and insurance come before investing; the home counts only if downsizing is a firm plan. The plan should be recomputed at least annually, adjusting the saving rate and allocation when income, costs or rates change. For the record: "reduce volatility near retirement", "an emergency fund and insurance come before investing" and "the home counts only if downsizing is a firm plan" are this article's normative rules of thumb (value judgements), not empirical findings from the three registered sources; the 70% replacement rate is only an input target of this example, and the article does not claim it as a universal rule of thumb - realised replacement depends on after-tax income structure, public pensions and spending.

## Failure conditions

- treating average returns as a certain outcome and ignoring the sequence of returns
- ignoring inflation, taxes, fees and health costs
- double-counting the home or an unrealised pension
- an emergency fund too small, forcing sales at a low point
- omitting longevity, disability and care risks
- never updating the plan after income or spending changes
- a liquidity mismatch that funds short-term goals with long-term assets
- over-concentration in employer stock or a single asset

## Verification

Build a three-way sensitivity table over returns, inflation and longevity; use historical ranges or Monte Carlo simulation; reconcile actual assets with the plan each year; stress-test a 20% fall two years before retirement; recompute after fees and taxes; confirm pension eligibility rules and the replacement-rate definition.

## Reproduction

`real return=(1+nominal)/(1+inflation)-1`; `terminal assets=A₀(1+r)^n+S[((1+r)^n-1)/r]`; `required assets=spending×[1-(1+r)^-n]/r`. Example: `2.44%`; `CNY 5.53 million`; `CNY 4.64 million`; `119%`.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-household-wealth-and-retirement-planning-title fig-household-wealth-and-retirement-planning-desc" viewBox="0 0 470 184" width="100%">
<title id="fig-household-wealth-and-retirement-planning-title">Household Wealth and Retirement Planning: magnitude comparison</title>
<desc id="fig-household-wealth-and-retirement-planning-desc">Required: CNY 4.64m; projected: CNY 5.53m; stress: CNY 4.74m</desc>
<rect x="0.5" y="0.5" width="469" height="183" rx="12" fill="var(--surface)" stroke="var(--border)"/><line x1="126" y1="24" x2="126" y2="168" stroke="var(--border)" stroke-width="1"/>
      <text x="20" y="52" font-size="11.5" fill="var(--secondary)" font-family="inherit">Required</text>
      <rect x="126" y="39" width="224.74812709894084" height="22" rx="3" fill="var(--accent)"/>
      <line x1="126" y1="36" x2="126" y2="65" stroke="var(--muted)" stroke-width="1"/>
      <text x="357.7481270989408" y="55" font-size="11" font-weight="600" fill="var(--text)" font-family="inherit">CNY 4.64m</text>
      <text x="20" y="96" font-size="11.5" fill="var(--secondary)" font-family="inherit">Projected</text>
      <rect x="126" y="83" width="267.85714285714283" height="22" rx="3" fill="var(--accent)"/>
      <line x1="126" y1="80" x2="126" y2="109" stroke="var(--muted)" stroke-width="1"/>
      <text x="400.85714285714283" y="99" font-size="11" font-weight="600" fill="var(--text)" font-family="inherit">CNY 5.53m</text>
      <text x="20" y="140" font-size="11.5" fill="var(--secondary)" font-family="inherit">Stress</text>
      <rect x="126" y="127" width="229.59183673469386" height="22" rx="3" fill="var(--accent)"/>
      <line x1="126" y1="124" x2="126" y2="153" stroke="var(--muted)" stroke-width="1"/>
      <text x="362.59183673469386" y="143" font-size="11" font-weight="600" fill="var(--text)" font-family="inherit">CNY 4.74m</text>
</svg>
  <figcaption>Figure 1: Required assets at 65, projected assets, and the stress value after lower returns (today’s money). Bars start at zero; values come from the article and the figure adds no further inference.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

<!-- kp-supplement:start -->
## Knowledge-point review

### personal balance sheet

**Definition**: A personal balance sheet lists assets, liabilities and net worth, reflecting financial health and liquidity.

**Mechanism**: Assets are classified by realisable value, liabilities by rate, maturity and payment; net worth is assets minus liabilities but illiquid assets cannot fund emergencies.

**Example**: For example, a home may be valuable but slow to sell, while card and consumer debt are costly, leaving positive net worth but tight cash flow.

**Boundary**: Net worth is not security; valuations, debt costs and liquidity change, a primary home is not disposable investment, and hidden liabilities count.

### emergency fund

**Definition**: An emergency fund is liquid savings for job loss, medical or repair shocks, usually three to twelve months of essential spending.

**Mechanism**: Size depends on income stability, debt, dependants and insurance; it belongs in low-risk, quickly accessible accounts.

**Example**: For example, a dual-income debt-free household may need three months, while a single earner with a mortgage may need twelve.

**Boundary**: More emergency cash is not always better; excess drags long-term returns, too little forces distressed sales or high-cost borrowing, and inflation erodes cash.

### insurance protection

**Definition**: Insurance transfers low-frequency, high-severity risks such as death, illness, disability, property and liability for a premium, focused on protection not investment.

**Mechanism**: Cover should address income loss, debt, medical costs and family duties; deductibles, waiting periods, exclusions and insurer credit determine payouts.

**Example**: For example, term life covers a mortgage and children's education, and medical insurance covers large hospital bills.

**Boundary**: More insurance is not better; over-insurance wastes premiums, under-insurance bankrupts on a shock, and investment-linked policies can be costly with weak cover.

### housing and education

**Definition**: Housing is shelter and an asset, and education is human-capital investment; both are large, long-term commitments affecting cash flow.

**Mechanism**: Housing involves down payment, mortgage, rates, liquidity and opportunity cost; education involves fees, time, returns and risk, and both should fit the life cycle.

**Example**: For example, buying a home adds leverage and stability, while education raises earning capacity with uncertain returns.

**Boundary**: Housing is not a guaranteed investment; leverage, upkeep, policy and illiquidity cause losses, education does not ensure high returns, and overspending squeezes retirement saving.

### life cycle planning

**Definition**: Life-cycle planning incorporates changing income, spending, risk and responsibilities across youth, family formation, midlife and retirement.

**Mechanism**: Human capital, debt, dependants and capacity differ by stage; saving, insurance, investing and withdrawals should adapt.

**Example**: For example, youth with strong human capital can bear more equity, while retirement needs stable cash flow and medical cover.

**Boundary**: The life cycle is not a fixed template; health, career, family and legacy needs differ, transition timing and policy change, and age alone is not a plan.

### withdrawal and inheritance basics

**Definition**: Withdrawal funds retirement and living costs from assets, and inheritance transfers assets according to wishes and tax efficiency.

**Mechanism**: Withdrawal rate, order, inflation and longevity determine asset life; inheritance involves wills, trusts, gifts, taxes and family communication.

**Example**: For example, a retiree withdraws 4 percent with a cash buffer, and a trust reduces disputes and tax.

**Boundary**: Withdrawal is not simple selling; return order, taxes and longevity create pressure, and inheritance is more than a will because law, tax and family conflict can defeat it.
### Data and institutional check: household balance sheet

Before using "household balance sheet" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns retirement planning.

Third, the institutional boundary. saving rate is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: household balance sheet

Learning "household balance sheet" should not stop at a definition. The real exercise is to separate it from "retirement planning": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "saving rate" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of household balance sheet still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind retirement planning reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "household balance sheet" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "retirement planning" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: personal balance sheet, emergency fund, insurance protection

| Check | Question | Failure signal |
| --- | --- | --- |
| personal balance sheet | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| emergency fund | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| insurance protection | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (INV-M15)

This module registers 6 knowledge points: personal balance sheet; emergency fund; insurance protection; housing and education; life cycle planning; withdrawal and inheritance basics. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- personal balance sheet (linked articles: INV-024, INV-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- emergency fund (linked articles: INV-024, INV-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- insurance protection (linked articles: INV-024, INV-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- housing and education (linked articles: INV-024, INV-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- life cycle planning (linked articles: INV-024, INV-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- withdrawal and inheritance basics (linked articles: INV-024, INV-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Long-term care and household cash flow: The tail end of longevity risk (INV-049), Human Capital and Insurance Needs: Income Risk, Household Liabilities and Protection Gaps (INV-077), Education Funding: Horizon, Target-Date Glide Paths and 529-Style Account Assumptions (INV-078).
- Required prerequisite: Writing Investment Goals and Constraints (INV-001), Asset Allocation and Risk Budgeting (INV-018).
- Related reading: Writing Investment Goals and Constraints (INV-001), Asset Allocation and Risk Budgeting (INV-018), The Time Value of Money (FIN-009), Position Sizing and Rebalancing (INV-019), Real Returns and Purchasing Power (INV-003).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Household Wealth and Retirement Planning: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Household Wealth and Retirement Planning — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Household Wealth and Retirement Planning: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetica</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">l 40-year-old…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetic</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">al 40-year-old</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">couple's balance</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> sheet to</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">convert a 70%…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">real return=(1+no…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">real return=(1+n</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ominal)/(1+infla</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">tion)-1; termina</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">l assets=A₀(1+r)…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Inputs include</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">household assets…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Inputs include</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">household</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assets and</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">liabilities,</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">income and…</text>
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
  <figcaption>Figure 2: Household Wealth and Retirement Planning — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Household Wealth and Retirement Planning: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Household Wealth and Retirement Planning: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">treating average returns as</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a certain outcome and</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ignoring the sequence of</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">returns ignoring inflation…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Household wealth planning</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">links goals, the balance</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sheet and cash flows to</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">answer how much to save…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Household Wealth and Retirement Planning — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Household Wealth and Retirement Planning: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Household Wealth and Retirement Planning: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetical</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">40-year-old couple's…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">treating average</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">returns as a certain…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Household wealth planning links</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">goals, the balance sheet and…</text>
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
  <figcaption>Figure 4: Household Wealth and Retirement Planning — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-inv-024-fertility-5-en-t wbf-inv-024-fertility-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-inv-024-fertility-5-en-t">Total fertility rate: five countries (1960–2024)</title>
<desc id="wbf-inv-024-fertility-5-en-d">World Bank total fertility rate (births per woman); complete annual observations for five countries from 1960 to 2024 (65 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,131.3 47.9,145.6 53.9,91.5 59.8,56.7 65.8,77.2 71.7,78.8 77.6,86.1 83.6,98.3 89.5,81.2 95.4,89.3 101.4,91.5 107.3,105.1 113.3,115.2 119.2,124.6 125.1,138.1 131.1,152.7 137.0,160.9 142.9,170.4 148.9,173.5 154.8,172.8 160.8,172.9 166.7,171.6 172.6,167.3 178.6,177.3 184.5,176.2 190.4,175.5 196.4,173.4 202.3,172.4 208.3,177.8 214.2,178.3 220.1,178.4 226.1,192.5 232.0,196.4 237.9,198.5 243.9,200.0 249.8,201.0 255.8,201.8 261.7,202.5 267.6,202.6 273.6,202.4 279.5,200.0 285.4,201.6 291.4,201.5 297.3,201.4 303.3,200.6 309.2,200.1 315.1,199.6 321.1,199.1 327.0,198.2 332.9,197.9 338.9,198.6 344.8,199.0 350.8,195.9 356.7,197.9 362.6,196.6 368.6,199.0 374.5,196.5 380.4,195.9 386.4,202.2 392.3,203.2 398.3,209.5 404.2,212.4 410.1,214.5 416.1,215.3 422.0,215.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,150.7 47.9,151.5 53.9,155.4 59.8,158.8 65.8,162.0 71.7,168.7 77.6,173.4 83.6,177.3 89.5,179.6 95.4,179.8 101.4,179.2 107.3,184.5 113.3,190.7 119.2,193.9 125.1,195.0 131.1,196.4 137.0,197.3 142.9,196.0 148.9,196.8 154.8,195.6 160.8,194.8 166.7,195.5 172.6,195.1 178.6,195.8 184.5,195.6 190.4,194.7 196.4,194.9 202.3,194.1 208.3,192.5 214.2,190.6 220.1,189.0 226.1,189.4 232.0,189.8 237.9,190.5 243.9,190.9 249.8,191.5 255.8,191.5 261.7,191.6 267.6,191.0 273.6,190.8 279.5,189.6 285.4,190.2 291.4,190.4 297.3,189.8 303.3,189.7 309.2,189.5 315.1,188.3 321.1,188.0 327.0,189.2 332.9,190.9 338.9,192.6 344.8,193.5 350.8,193.8 356.7,194.4 362.6,194.3 368.6,194.7 374.5,195.3 380.4,196.6 386.4,197.5 392.3,198.1 398.3,199.7 404.2,199.1 410.1,199.3 416.1,200.3 422.0,200.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,190.9 47.9,191.9 53.9,191.4 59.8,190.9 65.8,189.7 71.7,187.5 77.6,201.2 83.6,185.3 89.5,187.8 95.4,187.8 101.4,187.8 107.3,187.0 113.3,187.5 119.2,187.5 125.1,189.7 131.1,193.1 137.0,194.6 142.9,195.8 148.9,196.0 154.8,196.5 160.8,197.0 166.7,197.3 172.6,196.5 178.6,195.8 184.5,195.6 190.4,196.8 196.4,197.8 202.3,198.5 208.3,199.2 214.2,201.4 220.1,202.1 226.1,202.4 232.0,203.1 237.9,204.1 243.9,203.1 249.8,205.1 255.8,204.8 261.7,205.8 267.6,206.0 273.6,207.0 279.5,206.5 285.4,207.3 291.4,207.5 297.3,208.2 303.3,208.2 309.2,209.0 315.1,207.5 321.1,207.0 327.0,206.3 332.9,206.3 338.9,205.8 344.8,205.8 350.8,205.3 356.7,204.8 362.6,205.1 368.6,204.3 374.5,204.6 380.4,204.8 386.4,205.1 392.3,206.5 398.3,207.3 404.2,208.0 410.1,209.0 416.1,210.4 422.0,211.6"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,181.9 47.9,180.0 53.9,180.2 59.8,178.5 65.8,177.8 71.7,178.8 77.6,178.0 83.6,179.2 89.5,181.7 95.4,185.8 101.4,190.2 107.3,192.9 113.3,198.0 119.2,202.1 125.1,202.9 131.1,204.3 137.0,204.3 142.9,205.5 148.9,206.0 154.8,206.0 160.8,204.6 166.7,204.8 172.6,205.3 178.6,207.3 184.5,208.2 190.4,206.3 196.4,204.8 202.3,204.8 208.3,204.1 214.2,205.1 220.1,204.3 226.1,207.3 232.0,208.2 237.9,208.5 243.9,209.4 249.8,209.2 255.8,208.0 261.7,206.8 267.6,206.5 273.6,206.5 279.5,206.0 285.4,206.8 291.4,207.0 297.3,207.0 303.3,206.5 309.2,207.0 315.1,207.3 321.1,206.3 327.0,206.0 332.9,206.5 338.9,205.8 344.8,205.8 350.8,205.3 356.7,205.1 362.6,203.8 368.6,203.1 374.5,200.7 380.4,201.4 386.4,201.4 392.3,202.1 398.3,202.4 404.2,201.2 410.1,204.2 416.1,205.8 422.0,206.5"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,95.5 47.9,95.1 53.9,94.7 59.8,94.3 65.8,94.0 71.7,95.0 77.6,96.4 83.6,97.8 89.5,99.4 95.4,101.2 101.4,102.7 107.3,104.1 113.3,106.1 119.2,108.1 125.1,110.0 131.1,113.1 137.0,114.7 142.9,117.7 148.9,120.6 154.8,122.6 160.8,123.4 166.7,125.2 172.6,127.1 178.6,128.5 184.5,129.7 190.4,131.7 196.4,132.5 202.3,134.7 208.3,136.8 214.2,139.0 220.1,141.1 226.1,143.2 232.0,145.2 237.9,147.1 243.9,149.0 249.8,150.7 255.8,152.4 261.7,154.1 267.6,155.7 273.6,157.3 279.5,158.1 285.4,159.2 291.4,161.3 297.3,163.6 303.3,165.5 309.2,167.6 315.1,169.8 321.1,172.1 327.0,173.6 332.9,174.5 338.9,176.4 344.8,178.0 350.8,179.5 356.7,181.2 362.6,183.8 368.6,183.9 374.5,184.0 380.4,186.2 386.4,186.5 392.3,188.0 398.3,189.8 404.2,190.6 410.1,191.1 416.1,191.5 422.0,191.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">8 births per woman</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.5 births per woman</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: Total fertility rate: five countries (1960–2024). Unit: births per woman; sample: 5 countries, complete annual series from 1960 to 2024, 65 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SP.DYN.TFRT.IN), see source [12]; reproducible data table: docs/data-verification/wb-inv-024-fertility.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-inv-024-children-share-6-en-t wbf-inv-024-children-share-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-inv-024-children-share-6-en-t">Population aged 0–14 (% of total): five countries (1960–2025)</title>
<desc id="wbf-inv-024-children-share-6-en-d">World Bank population aged 0–14 as a share of total population; complete annual observations for five countries from 1960 to 2025 (66 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,63.6 47.8,65.6 53.7,65.6 59.5,62.3 65.4,59.1 71.2,57.8 77.1,57.5 82.9,58.7 88.8,60.0 94.6,60.4 100.5,61.3 106.3,62.0 112.2,63.3 118.0,64.6 123.8,64.5 129.7,64.1 135.5,63.9 141.4,66.3 147.2,72.9 153.1,79.9 158.9,85.7 164.8,91.1 170.6,95.3 176.5,100.1 182.3,105.9 188.2,111.0 194.0,115.4 199.8,118.5 205.7,121.0 211.5,123.0 217.4,123.8 223.2,124.6 229.1,125.8 234.9,127.1 240.8,128.8 246.6,130.9 252.5,133.4 258.3,136.6 264.2,139.7 270.0,142.7 275.8,146.0 281.7,149.8 287.5,154.4 293.4,159.0 299.2,163.5 305.1,168.1 310.9,171.8 316.8,174.0 322.6,175.5 328.5,176.7 334.3,177.6 340.2,178.3 346.0,178.5 351.8,178.5 357.7,178.3 363.5,178.4 369.4,178.5 375.2,178.2 381.1,178.4 386.9,179.0 392.8,180.3 398.6,182.2 404.5,184.6 410.3,187.4 416.2,190.4 422.0,193.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,110.9 47.8,110.2 53.7,110.8 59.5,111.7 65.4,112.6 71.2,113.8 77.1,115.5 82.9,117.6 88.8,120.0 94.6,122.6 100.5,125.1 106.3,127.8 112.2,131.2 118.0,135.0 123.8,138.9 129.7,142.7 135.5,146.5 141.4,149.8 147.2,152.7 153.1,155.2 158.9,157.1 164.8,158.4 170.6,159.3 176.5,160.0 182.3,160.8 188.2,161.8 194.0,162.6 199.8,162.9 205.7,162.6 211.5,162.0 217.4,161.4 223.2,160.7 229.1,160.1 234.9,159.9 240.8,159.9 246.6,160.3 252.5,160.9 258.3,161.6 264.2,162.3 270.0,162.9 275.8,163.6 281.7,164.3 287.5,165.0 293.4,165.9 299.2,166.8 305.1,167.8 310.9,168.8 316.8,169.5 322.6,170.1 328.5,170.6 334.3,171.2 340.2,171.7 346.0,172.2 351.8,172.7 357.7,173.3 363.5,173.9 369.4,174.5 375.2,175.2 381.1,176.0 386.9,176.9 392.8,178.0 398.6,179.3 404.5,180.7 410.3,182.2 416.2,183.6 422.0,184.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,118.4 47.8,122.0 53.7,128.0 59.5,134.1 65.4,139.3 71.2,143.1 77.1,147.0 82.9,149.9 88.8,151.2 94.6,152.1 100.5,152.7 106.3,152.7 112.2,151.9 118.0,150.9 123.8,150.1 129.7,149.6 135.5,149.4 141.4,149.5 147.2,149.9 153.1,150.6 158.9,151.7 164.8,152.5 170.6,153.7 176.5,155.9 182.3,158.2 188.2,160.9 194.0,164.2 199.8,168.0 205.7,172.0 211.5,176.1 217.4,180.0 223.2,183.2 229.1,186.0 234.9,188.4 240.8,190.5 246.6,192.4 252.5,194.0 258.3,195.4 264.2,196.7 270.0,197.9 275.8,198.9 281.7,199.8 287.5,200.5 293.4,201.2 299.2,201.7 305.1,202.2 310.9,202.6 316.8,203.0 322.6,203.3 328.5,203.7 334.3,204.2 340.2,204.6 346.0,205.1 351.8,205.7 357.7,206.3 363.5,206.9 369.4,207.6 375.2,208.2 381.1,208.8 386.9,209.4 392.8,210.2 398.6,211.1 404.5,212.1 410.3,213.2 416.2,214.3 422.0,215.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,162.9 47.8,160.7 53.7,159.0 59.5,157.4 65.4,156.0 71.2,155.1 77.1,154.2 82.9,153.3 88.8,152.6 94.6,152.7 100.5,153.2 106.3,153.9 112.2,155.2 118.0,157.2 123.8,159.4 129.7,161.9 135.5,164.9 141.4,168.0 147.2,171.2 153.1,174.6 158.9,177.7 164.8,180.5 170.6,183.3 176.5,186.0 182.3,188.5 188.2,190.4 194.0,191.7 199.8,192.4 205.7,192.2 211.5,191.2 217.4,190.0 223.2,189.1 229.1,188.8 234.9,188.7 240.8,188.8 246.6,189.2 252.5,189.7 258.3,190.1 264.2,190.8 270.0,191.7 275.8,192.3 281.7,193.2 287.5,194.3 293.4,195.6 299.2,197.0 305.1,198.3 310.9,199.8 316.8,201.0 322.6,201.7 328.5,202.2 334.3,202.5 340.2,203.1 346.0,204.1 351.8,204.9 357.7,205.2 363.5,205.0 369.4,204.4 375.2,203.7 381.1,203.2 386.9,202.7 392.8,202.2 398.6,201.7 404.5,201.4 410.3,201.4 416.2,201.4 422.0,201.5"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,62.4 47.8,60.8 53.7,59.3 59.5,57.8 65.4,56.9 71.2,56.7 77.1,56.7 82.9,57.0 88.8,57.3 94.6,57.6 100.5,58.3 106.3,59.0 112.2,59.6 118.0,60.3 123.8,61.0 129.7,61.9 135.5,62.8 141.4,63.8 147.2,64.7 153.1,65.6 158.9,66.4 164.8,67.0 170.6,67.6 176.5,68.1 182.3,68.7 188.2,69.2 194.0,69.7 199.8,70.3 205.7,71.0 211.5,71.9 217.4,72.9 223.2,74.0 229.1,75.2 234.9,76.4 240.8,77.7 246.6,79.2 252.5,80.9 258.3,82.7 264.2,84.6 270.0,86.6 275.8,88.6 281.7,90.6 287.5,92.6 293.4,94.6 299.2,96.8 305.1,98.9 310.9,101.2 316.8,103.5 322.6,105.8 328.5,108.1 334.3,110.5 340.2,112.9 346.0,115.4 351.8,117.8 357.7,120.4 363.5,123.2 369.4,125.9 375.2,128.7 381.1,131.4 386.9,134.0 392.8,136.6 398.6,138.9 404.5,141.0 410.3,143.3 416.2,145.5 422.0,147.8"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">44.1 % of total population</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">8.8 % of total population</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: Population aged 0–14 (% of total): five countries (1960–2025). Unit: % of total population; sample: 5 countries, complete annual series from 1960 to 2025, 66 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SP.POP.0014.TO.ZS), see source [13]; reproducible data table: docs/data-verification/wb-inv-024-children-share.csv.</figcaption>
</figure>

## Exercises

1. **Calculation.** What is the pre-retirement real return?
2. **Projection.** What are the projected and required assets at 65?
3. **Judgement.** Does a 119% funding ratio mean no further adjustment is needed?
4. In 100 words, state the core metric in "Household Wealth and Retirement Planning", including its denominator and unit.
5. Write "household balance sheet" and "retirement planning" as observable variables and name the time gap between them.
6. Find one rule change in "saving rate" and explain how it changes sample coverage.
7. In "Household Wealth and Retirement Planning": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Household Wealth and Retirement Planning": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Household Wealth and Retirement Planning": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "household balance sheet" from "Household Wealth and Retirement Planning" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "household balance sheet".
12. **Source check (advanced).** In "Household Wealth and Retirement Planning", which claim does registered core source [1] ("Planning for retirement") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Writing Investment Goals and Constraints (INV-001), Asset Allocation and Risk Budgeting (INV-018). Using the core concepts of "Household Wealth and Retirement Planning", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** `(1.05/1.025)-1 ≈ 2.44%`.

**2.** About `CNY 5.53 million` and `CNY 4.64 million`.

**3.** No; if the return falls to 4.0% or retirement lasts 30 years, the funding ratio drops to about `102%`.

**12.** Reference answer: source [1] is Consumer Financial Protection Bureau, "Planning for retirement" (https://www.consumerfinance.gov/consumer-tools/retirement/, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Writing Investment Goals and Constraints (INV-001), Asset Allocation and Risk Budgeting (INV-018). In light of the article's core idea: Example: For example, a home may be valuable but slow to sell, while card and consumer debt are costly, leaving positive net worth but tight cash flow. Also state the boundary or counterexample: Example: For example, a home may be valuable but slow to sell, while card and consumer debt are costly, leaving positive net worth but tight cash flow. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-024-01"></div>

<div data-photo="PH-INV-024-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Consumer Financial Protection Bureau | The page frames retirement preparation as balancing debt, income and assets, and warns about the risks of pension advances and reverse mortgages. |
| [2] U.S. Securities and Exchange Commission | The guide explains that goals and time horizon shape risk tolerance and asset allocation, that diversification reduces single-asset risk, and that rebalancing returns a portfolio to its target allocation. |
| [3] Board of Governors of the Federal Reserve System | The survey measures household net worth from assets and liabilities and provides data on pension entitlements and income, which can be used to calibrate the composition of a household balance sheet. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Real interest rate (%)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, USAID to Liberia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid to total education executed by ILO in Madagascar (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, DANIDA to Mozambique (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, IsDB to Mauritania (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show how falling fertility changes household retirement and wealth planning; the total fertility rate is a period measure and is not the completed fertility of any cohort. |
| [13] World Bank | Used to show long-run changes in the dependency structure and demographic dividend; a falling child share eases current education spending but usually comes with a smaller future labour force. |

## Sources

1. Consumer Financial Protection Bureau. “Planning for retirement.” <https://www.consumerfinance.gov/consumer-tools/retirement/> (accessed 2026-10-30)
2. U.S. Securities and Exchange Commission. “Beginners' Guide to Asset Allocation, Diversification, and Rebalancing.” <https://www.sec.gov/about/reports-publications/investorpubsassetallocationhtm> (accessed 2026-10-30)
3. Board of Governors of the Federal Reserve System. “Survey of Consumer Finances (SCF).” <https://www.federalreserve.gov/econres/scfindex.htm> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *Real interest rate (%) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FR.INR.RINR> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, USAID to Liberia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_LBR.TOTA.AID.USAID> (accessed 2026-12-19)
9. World Bank. *International aid to total education executed by ILO in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_MDG.TOTA.AID.ILO> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, DANIDA to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_MOZ.TOTA.AID.DANIDA> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, IsDB to Mauritania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_MRT.TOTA.AID.ISDB> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator SP.DYN.TFRT.IN: Fertility rate, total (births per woman)*. World Bank. <https://data.worldbank.org/indicator/SP.DYN.TFRT.IN> (accessed 2026-12-21)
13. World Bank. *World Bank Open Data indicator SP.POP.0014.TO.ZS: Population ages 0-14 (% of total population)*. World Bank. <https://data.worldbank.org/indicator/SP.POP.0014.TO.ZS> (accessed 2026-12-21)
