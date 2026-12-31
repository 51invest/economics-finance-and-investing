---
lang: en
title: "Insurance and Pension Systems"
slug: insurance-and-pension-systems
summary: "Insurance and pensions are both intertemporal risk arrangements: one pools uncertain individual losses into a priceable pool, the other moves income from working life to retirement."
---


## Definition

**Insurance** pools many individuals' uncertain losses into a fund and exchanges premiums for payouts on specified risks; **pension systems** move income from working life to retirement and allocate longevity and investment risk through contributions, investment and benefit rules[4]. Common life-insurance forms include term, whole, universal, indexed and variable structures, with premiums, cash values and guarantees differing by product[1]. Both are intertemporal risk arrangements: insurance focuses on event risk, pensions on longevity and income risk.

## Intuition

Suppose each of 1,000 people faces a 1% annual chance of a 100,000 yuan loss. No individual knows whether they will be hit, but the pool expects about 10 claims and 1 million yuan of total loss. A premium of 1,000 yuan per person covers expected loss; adding expenses and a risk buffer gives the outline of a premium.

## Formal expression

### Risk pooling

**Risk pooling** combines independent or weakly correlated risks so that the relative volatility of total losses falls. A larger, more independent pool gives more stable average loss; systemic risks such as pandemics or earthquakes cannot be diversified away by pooling and require reinsurance, capital or public support.

### Insurance pricing intuition

A premium has three parts: **expected loss**, **risk loading** and **expenses**. Expected loss = probability of claim × average loss; risk loading compensates capital for tail risk; expenses cover acquisition, underwriting, claims and compliance.

### Reserves

**Reserves** are liabilities and assets held for incurred or expected claims. Estimates depend on incidence, claim duration, discount rate and expense assumptions; changes in assumptions can materially alter solvency.

### Reinsurance

**Reinsurance** transfers part of the risk to another insurer, often through proportional or excess-of-loss treaties. It reduces the ceding insurer's tail risk but adds counterparty risk and cost; ceding insurers should integrate reinsurance into capital adequacy and risk management[3].

### Pension systems and liabilities

Pensions are **pay-as-you-go** or **funded**; benefits are **defined benefit** or **defined contribution**. Pay-as-you-go pays current retirees from current contributions and allocates risk across generations; funding invests contributions and allocates risk within accounts[4]. Pension liabilities must state discount rate, mortality, wage growth and indexation assumptions. In the United States, tax-advantaged retirement plans include IRAs, 401(k)s, SEPs and SIMPLEs, with required minimum distributions generally beginning at age 73[2]; rules and limits depend on plan type and year.

## Conditions and limits

1. Pooling works with independent risks and a sufficient base; systemic risk and adverse selection undermine it.
2. Premium calculation needs reliable loss data; missing data or sample bias understates expected loss.
3. Reserve and solvency assessment is sensitive to discount, mortality and expense assumptions; disclose them and run sensitivities.
4. Pension sustainability depends on demography, productivity, contribution rates and benefit rules; one scenario is not a guarantee.

## Worked example

Suppose 1,000 insureds each have a 1% annual claim probability and an average loss of 100,000 yuan; expenses are 150 yuan and risk loading 100 yuan per person. These are teaching assumptions.

| Item | Calculation | Amount (yuan/person) |
| --- | --- | ---: |
| Expected loss | 1% × 100,000 | 1,000 |
| Expenses | Given | 150 |
| Risk loading | Given | 100 |
| Gross premium | 1,000 + 150 + 100 | 1,250 |

Premium income is 1.25 million; expected claims are 1 million, expenses 150,000 and the risk loading 100,000. If the actual claim rate is 1.5%, claims reach 1.5 million—500,000 above expected claims. After paying 150,000 of expenses, the insurer has 1.1 million available for claims; the 100,000 risk loading covers 100,000 of the adverse deviation, leaving a 400,000 gap—exactly why capital and reinsurance exist.

## Chart

<figure>
  <svg role="img" aria-labelledby="fig-fin-027-chain-title fig-fin-027-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-fin-027-chain-title">Insurance and Pension Systems: three-stage chain</title>
    <desc id="fig-fin-027-chain-desc">Expected loss: The first block of a premium is average payout; Risk loading and expenses: Tail risk, capital use and operating cost are added; Reserves, reinsurance and pensions: Intertemporal and longevity risks are shared</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Expected loss</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">The first block of a premium is average payout</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Risk loading and expenses</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Tail risk, capital use and operating cost are added</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Reserves, reinsurance and pensions</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Intertemporal and longevity risks are shared</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Insurance and Pension Systems — Expected loss → Risk loading and expenses → Reserves, reinsurance and pensions. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Common mistakes

**Insurance is just saving.** Its core is pooling and pricing, not saving; without a pool and underwriting, saving alone cannot handle low-probability large losses.

**A high return alone makes a pension sustainable.** Sustainability also depends on demography, contribution base, benefit promises and discount assumptions; high return brings high risk and cannot replace reform.

<!-- kp-supplement:start -->
## Knowledge-point review

### risk pooling

**Definition**: Risk pooling combines many independent or weakly correlated risks so premiums and capital absorb individual losses.

**Mechanism**: The law of large numbers reduces relative volatility, but correlation, adverse selection and moral hazard determine sustainability; capital and reinsurance add buffers.

**Example**: For example, auto insurance pools many drivers' collision risks and pays the few claims from premiums and reserves.

**Boundary**: Pooling does not eliminate risk; systemic catastrophes, long-tail liabilities and rising correlation hit the pool together, and cross-group subsidies raise fairness disputes.

### insurance pricing

**Definition**: Insurance pricing combines expected claims, expenses, capital cost and a risk buffer, based on loss frequency and severity.

**Mechanism**: Pure premium is expected claims' present value; loadings cover expenses and profit, and experience, models and reinsurance shape price, while adverse selection raises rates.

**Example**: For example, if a car-damage class averages 800 yuan of claims and 200 of expenses, premiums must cover at least 1,000 plus a capital buffer.

**Boundary**: Premiums are not actuarial truth; thin data, catastrophe model error and regulation cause underpricing, and price wars and cross-subsidies distort signals.

### insurance reserves

**Definition**: Insurance reserves are liabilities set aside for incurred or expected claims, including unearned premium and outstanding claim reserves.

**Mechanism**: They are discounted under actuarial assumptions about mortality, morbidity, lapse and investment returns; capital and reinsurance support solvency.

**Example**: For example, an open accident claim needs an outstanding-loss reserve, and long-term life cover needs longevity and interest assumptions.

**Boundary**: Reserves are not cash deposits; assumption error, discount rates and long-tail liabilities can make them inadequate, and reserve releases can flatter profit while weakening future solvency.

### reinsurance

**Definition**: Reinsurance transfers part of an insurer's underwriting risk to a reinsurer in exchange for premiums and claim recoveries.

**Mechanism**: Proportional treaties share premiums and losses, while non-proportional cover protects above a retention or limit; reinsurance cuts volatility and capital use.

**Example**: For example, catastrophe reinsurance covers a storm loss above 100 million yuan, with the insurer retaining the deductible.

**Boundary**: Reinsurance does not remove risk; counterparty default, basis mismatch and clause disputes leave residual risk, and dependence can weaken primary underwriting discipline.

### pension systems and liabilities

**Definition**: Pension liabilities are the present value of promised benefits, sensitive to discount rates, longevity, wage growth and asset returns.

**Mechanism**: DB funding gaps drive contributions and capital, while DC shifts investment risk to individuals but still faces fees and longevity risk.

**Example**: For example, lower interest rates raise the present value of DB liabilities and require higher contributions or benefit changes.

**Boundary**: Pension liabilities are not exact; discount rates and demographic assumptions are disputed, and intergenerational contracts and implicit guarantees can hide fiscal risk.
### Data and institutional check: insurance

Before using "insurance" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns risk pooling.

Third, the institutional boundary. pensions is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: insurance

Learning "insurance" should not stop at a definition. The real exercise is to separate it from "risk pooling": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "pensions" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of insurance still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind risk pooling reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "insurance" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "risk pooling" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: risk pooling, insurance pricing, insurance reserves

| Check | Question | Failure signal |
| --- | --- | --- |
| risk pooling | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| insurance pricing | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| insurance reserves | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (FIN-M14)

This module registers 5 knowledge points: risk pooling; insurance pricing; insurance reserves; reinsurance; pension systems and liabilities. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- risk pooling (linked articles: FIN-027, FIN-035, FIN-047): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- insurance pricing (linked articles: FIN-027, FIN-035, FIN-047): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- insurance reserves (linked articles: FIN-027, FIN-035, FIN-047): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- reinsurance (linked articles: FIN-027, FIN-035, FIN-047): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- pension systems and liabilities (linked articles: FIN-027, FIN-035, FIN-047): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Annuities and Longevity Risk: Pricing, Inflation and Pension Horizon Matching (FIN-078), Insurance Solvency and Longevity Risk Transfer (FIN-089).
| Knowledge ID | Title | Relation |
| --- | --- | --- |
| FIN-002 | Credit Relationships | Prerequisite |
| FIN-009 | The Time Value of Money | Recommended |
| FIN-013 | Risk Premium | Recommended |
| FIN-024 | Corporate Governance and Conflicts of Interest | Recommended |
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Insurance and Pension Systems: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Insurance and Pension Systems — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Insurance and Pension Systems: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Insurance and</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">pensions are…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Insurance and</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">pensions are</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">both intertempor</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">al risk arrangem</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ents: one pools…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Insurance pools…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Insurance pools</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">many individuals</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">' uncertain</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">losses into a…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose 1,000</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">insureds each…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose 1,000</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">insureds each</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">have a 1%</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">annual claim</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">probability and…</text>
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
  <figcaption>Figure 2: Insurance and Pension Systems — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Insurance and Pension Systems: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Insurance and Pension Systems: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Pooling works with</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">independent risks and a</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sufficient base; systemic</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">risk and adverse selection…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Insurance is just saving.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Insurance and Pension Systems — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Insurance and Pension Systems: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Insurance and Pension Systems: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Insurance and</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">pensions are both…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Pooling works with</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">independent risks…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Insurance is just saving.</text>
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
  <figcaption>Figure 4: Insurance and Pension Systems — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-027-en-key-num-5-title fin-027-en-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-027-en-key-num-5-title">Key-number check for &quot;Insurance and Pension Systems&quot;</title>
    <desc id="fin-027-en-key-num-5-desc">Values taken from the article text and captions for recomputation and definition checks; teaching example, not official statistics. Figure values: 1%, 1.5%, 10%.</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">Key-number check for &quot;Insurance and Pension Systems&quot;</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">Shared values from text and captions · units shown on cards</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 1</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">1%</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">ople faces a </text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit">1% annual cha</text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 2</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">1.5%</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">, claims reac</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit">h 1.5 million</text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 3</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">10%</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">font-size=&quot;12</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit">&quot; font-weight</text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">Check: confirm units, denominators and base periods, then recompute from the worked example.</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">Source: article text and captions; assumption: as stated in the article; teaching example, not official statistics.</text>
  </svg>
  <figcaption>Figure 5: Key-number check for "Insurance and Pension Systems". Values come from the article text and captions; units are shown on the cards (percent, currency, or index points); teaching example, not official statistics; source: article text and captions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-027-age65-share-6-en-t wbf-fin-027-age65-share-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-027-age65-share-6-en-t">Population aged 65 and above (% of total): five countries (1960–2025)</title>
<desc id="wbf-fin-027-age65-share-6-en-d">World Bank population aged 65 and above as a share of total population; complete annual observations for five countries from 1960 to 2025 (66 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,211.3 47.8,211.8 53.7,212.2 59.5,212.6 65.4,213.0 71.2,213.3 77.1,213.3 82.9,213.3 88.8,213.2 94.6,213.0 100.5,212.9 106.3,212.7 112.2,212.5 118.0,212.2 123.8,211.9 129.7,211.4 135.5,211.0 141.4,210.6 147.2,210.1 153.1,209.4 158.9,208.8 164.8,208.2 170.6,207.7 176.5,207.2 182.3,206.7 188.2,206.1 194.0,205.5 199.8,205.0 205.7,204.5 211.5,203.8 217.4,203.2 223.2,202.5 229.1,201.8 234.9,200.9 240.8,199.9 246.6,198.9 252.5,197.9 258.3,196.9 264.2,195.7 270.0,194.4 275.8,193.2 281.7,192.1 287.5,190.9 293.4,189.9 299.2,188.9 305.1,188.0 310.9,187.1 316.8,186.1 322.6,185.3 328.5,184.4 334.3,183.4 340.2,182.3 346.0,180.9 351.8,179.3 357.7,177.5 363.5,175.2 369.4,172.6 375.2,169.7 381.1,166.5 386.9,163.2 392.8,159.8 398.6,156.4 404.5,153.0 410.3,149.8 416.2,147.8 422.0,146.3"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,182.4 47.8,181.8 53.7,181.4 59.5,181.0 65.4,180.6 71.2,179.9 77.1,179.2 82.9,178.8 88.8,178.3 94.6,177.8 100.5,177.2 106.3,176.6 112.2,176.1 118.0,175.5 123.8,174.7 129.7,173.9 135.5,173.0 141.4,172.0 147.2,171.1 153.1,170.0 158.9,169.1 164.8,168.3 170.6,167.6 176.5,166.8 182.3,166.0 188.2,165.3 194.0,164.5 199.8,163.7 205.7,163.0 211.5,162.3 217.4,161.8 223.2,161.5 229.1,161.3 234.9,161.2 240.8,161.2 246.6,161.2 252.5,161.3 258.3,161.5 264.2,161.8 270.0,162.2 275.8,162.5 281.7,162.8 287.5,162.9 293.4,163.0 299.2,163.0 305.1,162.8 310.9,162.5 316.8,161.8 322.6,160.7 328.5,159.6 334.3,158.6 340.2,157.3 346.0,155.4 351.8,153.5 357.7,151.7 363.5,149.9 369.4,148.1 375.2,146.1 381.1,144.1 386.9,141.8 392.8,139.4 398.6,137.0 404.5,134.4 410.3,131.3 416.2,128.4 422.0,125.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,200.8 47.8,200.2 53.7,199.5 59.5,198.9 65.4,198.1 71.2,197.3 77.1,196.3 82.9,195.2 88.8,194.4 94.6,193.6 100.5,192.9 106.3,192.1 112.2,191.0 118.0,189.9 123.8,188.9 129.7,187.8 135.5,186.6 141.4,185.2 147.2,183.8 153.1,182.4 158.9,181.0 164.8,179.6 170.6,178.2 176.5,176.9 182.3,175.3 188.2,173.4 194.0,171.7 199.8,169.8 205.7,167.7 211.5,165.3 217.4,162.7 223.2,159.8 229.1,156.8 234.9,153.8 240.8,150.9 246.6,147.8 252.5,144.6 258.3,141.2 264.2,137.9 270.0,134.7 275.8,131.3 281.7,127.8 287.5,124.4 293.4,121.5 299.2,118.3 305.1,114.4 310.9,110.3 316.8,106.4 322.6,102.7 328.5,99.7 334.3,97.7 340.2,94.4 346.0,89.3 351.8,83.9 357.7,79.1 363.5,74.9 369.4,71.4 375.2,68.7 381.1,66.5 386.9,64.8 392.8,63.1 398.6,61.3 404.5,60.2 410.3,59.3 416.2,58.0 422.0,56.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,166.7 47.8,165.5 53.7,164.2 59.5,163.1 65.4,161.9 71.2,160.6 77.1,159.2 82.9,157.4 88.8,155.9 94.6,155.0 100.5,153.7 106.3,152.3 112.2,151.1 118.0,149.8 123.8,148.3 129.7,146.7 135.5,145.4 141.4,144.1 147.2,142.8 153.1,142.0 158.9,142.2 164.8,143.8 170.6,145.9 176.5,148.0 182.3,149.1 188.2,148.6 194.0,147.6 199.8,146.7 205.7,146.3 211.5,146.5 217.4,146.6 223.2,146.4 229.1,146.1 234.9,145.5 240.8,144.5 246.6,143.4 252.5,142.6 258.3,141.9 264.2,140.9 270.0,139.2 275.8,137.1 281.7,134.8 287.5,132.3 293.4,129.6 299.2,126.4 305.1,122.9 310.9,119.1 316.8,116.1 322.6,114.4 328.5,113.0 334.3,112.7 340.2,113.0 346.0,112.3 351.8,111.2 357.7,110.4 363.5,109.8 369.4,109.3 375.2,108.4 381.1,107.5 386.9,106.4 392.8,105.1 398.6,103.4 404.5,101.5 410.3,99.5 416.2,97.1 422.0,94.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 47.8,215.1 53.7,214.7 59.5,214.4 65.4,214.0 71.2,213.8 77.1,213.6 82.9,213.6 88.8,213.5 94.6,213.3 100.5,213.2 106.3,213.0 112.2,212.7 118.0,212.5 123.8,212.2 129.7,212.1 135.5,211.9 141.4,211.8 147.2,211.6 153.1,211.5 158.9,211.5 164.8,211.4 170.6,211.3 176.5,211.3 182.3,211.2 188.2,211.2 194.0,211.2 199.8,211.1 205.7,211.1 211.5,211.0 217.4,210.9 223.2,210.8 229.1,210.7 234.9,210.5 240.8,210.3 246.6,210.1 252.5,209.8 258.3,209.6 264.2,209.3 270.0,209.0 275.8,208.7 281.7,208.4 287.5,208.1 293.4,207.7 299.2,207.4 305.1,207.1 310.9,206.9 316.8,206.6 322.6,206.3 328.5,205.9 334.3,205.6 340.2,205.1 346.0,204.6 351.8,204.1 357.7,203.4 363.5,202.4 369.4,201.4 375.2,200.3 381.1,199.1 386.9,197.9 392.8,196.8 398.6,196.0 404.5,195.1 410.3,193.8 416.2,192.4 422.0,191.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">32.1 % of total population</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">1.2 % of total population</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: Population aged 65 and above (% of total): five countries (1960–2025). Unit: % of total population; sample: 5 countries, complete annual series from 1960 to 2025, 66 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SP.POP.65UP.TO.ZS), see source [12]; reproducible data table: docs/data-verification/wb-fin-027-age65-share.csv.</figcaption>
</figure>

## Exercises

1. Concept check: distinguish pay-as-you-go from funded pensions and state who bears the risk in each.
2. Calculation: if average loss rises to 120,000 with other items unchanged, what is the gross premium?
3. Conditions: explain why pandemic risk is hard to diversify through an insurance pool alone.
4. In "Insurance and Pension Systems": **Boundary test.** List two conditions that would invalidate the article's conclusion and the data you would use to detect them.
5. In "Insurance and Pension Systems": **Comparison.** Against the other main article in this module, what question does this piece answer better, and what does it leave out?
6. In "Insurance and Pension Systems": **Decision case.** Take a real situation you know; list three data checks and one counterexample required before deciding.
7. **Concept check.** Explain "insurance" in no more than three sentences and give a small case where it does not apply.
8. **Mechanism chain.** Write the transmission from "insurance" to "risk pooling" in three steps and name the step most dependent on an unstated assumption.
9. **Counterfactual arithmetic.** Choose one key parameter in "Insurance and Pension Systems", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
10. In "Insurance and Pension Systems": **Source comparison.** Compare source [1], Insurance, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
11. **Source check (advanced).** In "Insurance and Pension Systems", which claim does registered core source [1] ("Insurance") support? State the claim and give two checks for the source's currency and definition.
12. **Cross-article synthesis (advanced).** The Related section notes: | FIN-002 | Credit Relationships | Prerequisite |. Using the core concepts of "Insurance and Pension Systems", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**11.** Reference answer: source [1] is FINRA, "Insurance" (https://www.finra.org/investors/investing/investment-products/insurance, accessed 2026-11-05), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**12.** Reference answer: | FIN-002 | Credit Relationships | Prerequisite |. In light of the article's core idea: Insurance pools many individuals' uncertain losses into a fund and exchanges premiums for payouts on specified risks; pension systems move income from working life to retirement and allocat… Also state the boundary or counterexample: Insurance is just saving.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-027-01"></div>

<div data-photo="PH-FIN-027-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] FINRA | Life insurance includes term, whole, universal, indexed and variable structures; premiums, cash values and guarantees differ, and variable-product cash values fluctuate without guarantees. Coverage note (re-read 2026-11-05, HTTP 200, 96,430 bytes; tag-stripped text 11,709 characters, cached at .scratch/pages/m023-finra-insurance.html): cash value appears 3 times, surrender 1 time, annuit 1 time and indexed 3 times, while policy loan, exclusion and waiting period each appear 0 times, so this page supports the structure and cash-value points but not the policy-loan, exclusion or waiting-period items, which the article labels as its own enumeration. |
| [2] Internal Revenue Service | Retirement plans include IRAs, 401(k)s, SEPs and SIMPLEs; U.S. required minimum distributions generally begin at age 73, with rules and limits depending on plan type and year. Coverage note (re-read 2026-11-05, HTTP 200, 107,907 bytes; tag-stripped text 6,990 characters, cached at .scratch/pages/m023-irs-retirement.htm): 'required minimum' occurs 2 times and 'age 73' exactly once, so the age used in this article is on the page; the number 75 occurs 0 times, so this page carries no birth-year tier for age 75 and the article states no such tier. Penalt* occurs 2 times but the string 10% occurs 0 times, so the article mentions early-withdrawal penalties without attaching a percentage. |
| [3] International Association of Insurance Supervisors | The supervisor requires insurers to manage effectively their use of reinsurance and other risk transfer; ceding insurers should integrate reinsurance into risk management and internal controls, reflect reinsurer credit risk in capital adequacy, and the degree of risk transfer affects regulatory capital. |
| [4] OECD Publishing | Second-tier pensions include defined benefit, points and defined contribution schemes; defined benefit schemes can be funded, pay-as-you-go or a combination; defined contribution schemes accumulate contributions in individual accounts, with funded defined contribution invested in financial assets and notional defined contribution recorded as notional capital. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Coverage of social insurance programs (% of population)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Coverage of social insurance programs (% of population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Generosity of social insurance programs (% of total welfare of beneficiary households)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Total reserves (includes gold, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Total reserves (% of total external debt)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show how population ageing expands pension and insurance needs; the 65+ share is demographic and does not capture effective retirement ages or years of annuity receipt. |

## Sources

1. FINRA. *Insurance*. FINRA. https://www.finra.org/investors/investing/investment-products/insurance (accessed 2026-11-05)
2. U.S. Internal Revenue Service. *Retirement plans*. Internal Revenue Service. https://www.irs.gov/retirement-plans (accessed 2026-11-05)
3. International Association of Insurance Supervisors. *Insurance Core Principles, ICP 13: Reinsurance and Other Forms of Risk Transfer*. International Association of Insurance Supervisors. https://www.iais.org/uploads/2022/01/171102-Revised-ICP-13-adopted.pdf (accessed 2026-11-21)
4. OECD. *Pensions at a Glance 2025: Architecture of national pension systems*. OECD Publishing. https://www.oecd.org/en/publications/pensions-at-a-glance-2025_e40274c1-en/full-report/architecture-of-national-pension-systems_2850d0fe.html (accessed 2026-11-21)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Coverage of social insurance programs (% of population) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_si_allsi.cov_pop_tot> (accessed 2026-12-19)
8. World Bank. *Coverage of social insurance programs (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/allsi.cov_pop> (accessed 2026-12-19)
9. World Bank. *Generosity of social insurance programs (% of total welfare of beneficiary households) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/allsi.gen_pop> (accessed 2026-12-19)
10. World Bank. *Total reserves (includes gold, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FI.RES.TOTL.CD> (accessed 2026-12-19)
11. World Bank. *Total reserves (% of total external debt) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FI.RES.TOTL.DT.ZS> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator SP.POP.65UP.TO.ZS: Population ages 65 and above (% of total population)*. World Bank. <https://data.worldbank.org/indicator/SP.POP.65UP.TO.ZS> (accessed 2026-12-21)
